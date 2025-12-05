
# Scheduler and Process Tracking Module

The Scheduler and Process Tracking module provides a comprehensive framework for managing scheduled background tasks, process execution workflows, and job queue management in the Hyperswitch payment system. This module enables reliable async task processing with retry mechanisms, status tracking, and distributed coordination through Redis streams.

## Architecture Overview

The module is structured around three main components:

1. **Process Tracker Core** - Manages task lifecycle, persistence, and state transitions
2. **Workflow Engine** - Defines and executes business logic for different task types
3. **Queue Management** - Handles distributed task distribution and consumer coordination

```mermaid
graph TB
    A[Producer] --> B[Redis Stream]
    B --> C[Consumer Groups]
    C --> D[Process Tracker]
    D --> E[Workflow Engine]
    E --> F[Business Logic]
    
    G[Database] --> D
    D --> H[Metrics/Logging]
    
    subgraph "Queue Operations"
        I[Lock Management]
        J[Task Fetching]
        K[Stream Append]
    end
    
    B --> I
    B --> J
    B --> K
```

## Core Components

### Process Tracker

The Process Tracker (`process_tracker.rs`) serves as the central persistence layer for all scheduled tasks. It implements the `ProcessTrackerInterface` trait providing CRUD operations for process management:

**Key Operations:**
- `insert_process()` - Creates new scheduled tasks
- `find_process_by_id()` - Retrieves specific process details
- `update_process()` - Modifies process state and metadata
- `reset_process()` - Resets failed processes to initial state
- `retry_process()` - Increments retry count and reschedules
- `finish_process_with_business_status()` - Marks processes as completed

**Process States:**
- **New** - Initial state for newly created processes
- **Pending** - Process queued for execution
- **Finish** - Process completed (success/failure)
- **Limbo** - Processes stuck in undefined state (recoverable)

### Queue Management

The queue system (`queue.rs`) provides Redis-based distributed task queuing with consumer group support:

**Key Features:**
- **Consumer Groups** - Multiple consumers can process from same queue with load balancing
- **Lock Management** - Prevents concurrent processing of same task
- **Stream Operations** - Efficient task streaming and acknowledgment

```rust
// Example: Fetching consumer tasks
let tasks = store.fetch_consumer_tasks(
    "payment_stream",
    "payment_processors", 
    "worker_1"
).await?;
```

### Workflow Engine

The workflow system (`workflows.rs`) defines the execution patterns for different task types through trait-based architecture:

```rust
#[async_trait]
pub trait ProcessTrackerWorkflow<T>: Send + Sync {
    async fn execute_workflow(
        &self,
        state: &T,
        process: ProcessTracker,
    ) -> Result<(), ProcessTrackerError>;
    
    async fn success_handler(&self, state: &T, process: ProcessTracker);
    async fn error_handler(&self, state: &T, process: ProcessTracker, error: ProcessTrackerError);
}
```

## Data Models

### ProcessTrackerBatch

The `ProcessTrackerBatch` struct (`batch.rs`) manages collections of related processes with metadata:

```rust
pub struct ProcessTrackerBatch {
    pub id: String,
    pub group_name: String,
    pub stream_name: String,
    pub connection_name: String,
    pub created_time: PrimitiveDateTime,
    pub rule: String,
    pub trackers: Vec<ProcessTracker>,
}
```

Provides serialization/deserialization for Redis stream storage with methods:
- `to_redis_field_value_pairs()` - Converts to Redis-compatible format
- `from_redis_stream_entry()` - Reconstructs from Redis stream data

### Retry Configuration Types

The module includes specialized retry configurations for different business contexts (`process_data.rs`):

#### Connector Retry Mapping
```rust
pub struct ConnectorPTMapping {
    pub default_mapping: RetryMapping,
    pub custom_merchant_mapping: HashMap<MerchantId, RetryMapping>,
    pub max_retries_count: i32,
}
```

#### Webhook Retry Configuration
```rust
pub struct OutgoingWebhookRetryProcessTrackerMapping {
    pub default_mapping: RetryMapping, // 1min, 5x5min, 5x10min, 5x60min, 3x6hr
    pub custom_merchant_mapping: HashMap<MerchantId, RetryMapping>,
}
```

#### Revenue Recovery Retry
```rust
pub struct RevenueRecoveryPaymentProcessTrackerMapping {
    pub default_mapping: RetryMapping, // 1min, 2x3hr, 3x6hr, 3x9hr, 3x12hr, 3x18hr
    pub custom_merchant_mapping: HashMap<MerchantId, RetryMapping>,
}
```

## Task Execution Flow

1. **Task Creation**: Producer creates new process via `insert_process()`
2. **Queue Addition**: Task added to Redis stream with metadata
3. **Consumer Assignment**: Consumer group assigns task to available worker
4. **Lock Acquisition**: Worker acquires distributed lock  
5. **Workflow Execution**: Business logic executed via `ProcessTrackerWorkflow`
6. **State Update**: Process status updated based on execution result
7. **Lock Release**: Distributed lock released for other workers

## Retry Mechanisms

The module implements sophisticated retry logic with configurable schedules:

- **Frequency-based retries**: Define intervals and attempt counts per frequency
- **Merchant-specific configs**: Custom retry strategies per merchant
- **Backoff strategies**: Exponential and linear backoff options
- **Max retry limits**: Prevents infinite retry cycles

Example retry schedule: `start_after: 60, frequencies: vec![(300, 5)]`
- Starts retrying after 60 seconds
- Retries 5 times at 300-second (5-minute) intervals

## Error Handling

Comprehensive error handling through `ProcessTrackerError` types:
- **Storage errors** - Database operation failures
- **Redis errors** - Queue and lock management failures  
- **Serialization errors** - Data conversion issues
- **Workflow errors** - Business logic execution failures

Error handlers provide automatic recovery paths including:
- Process status updates
- Retry scheduling
- Metric recording
- Detailed logging

## Integration Points

The module integrates with:
- **PostgreSQL** - Process tracking persistence
- **Redis** - Queue management and distributed locking
- **Metrics System** - Task execution monitoring
- **Logger** - Detailed execution tracking
- **Business Modules** - Payment processing, webhook delivery, revenue recovery

## References

- [Main library definition](hyperswitch/crates/scheduler/src/lib.rs)
- [Batch processing types](hyperswitch/crates/scheduler/src/consumer/types/batch.rs)
- [Process data configurations](hyperswitch/crates/scheduler/src/consumer/types/process_data.rs)
- [Workflow execution traits](hyperswitch/crates/scheduler/src/consumer/workflows.rs)
- [Process tracker interface](hyperswitch/crates/scheduler/src/db/process_tracker.rs)
- [Queue management interface](hyperswitch/crates/scheduler/src/db/queue.rs)