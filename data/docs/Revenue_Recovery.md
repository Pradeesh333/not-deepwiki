
# Revenue Recovery Module Documentation

## Overview

The Revenue Recovery module is a comprehensive payment retry and recovery system designed to maximize payment success rates for failed transactions. It implements intelligent retry mechanisms with multiple workflow stages, token management, and billing connector integration to recover revenue from declined payments.

## Architecture

The module follows a multi-stage workflow architecture with three main workflows:

```mermaid
graph TD
    A[Payment Failure] --> B[CALCULATE_WORKFLOW]
    B --> C{Token Available?}
    C -->|Yes| D[EXECUTE_WORKFLOW]
    C -->|No| E[Reschedule]
    D --> F{Payment Status}
    F -->|Processing| G[PSYNC_WORKFLOW]
    F -->|Success| H[Record Success]
    F -->|Failure| I[Reopen Calculate]
    G --> F
    I --> B
```

## Core Components

### 1. Main Revenue Recovery Module (`revenue_recovery.rs`)

The central orchestrator that manages the revenue recovery process with three key workflows:

- **CALCULATE_WORKFLOW**: Determines when to retry payments based on token availability and retry algorithms
- **EXECUTE_WORKFLOW**: Executes the payment retry with available tokens
- **PSYNC_WORKFLOW**: Synchronizes payment status with external systems

Key functions:
- `upsert_calculate_pcr_task()`: Creates or updates calculate workflow tasks
- `perform_calculate_workflow()`: Main logic for determining retry timing and strategy
- `perform_execute_payment()`: Executes payment attempts with stored tokens
- `perform_payments_sync()`: Synchronizes payment status with connectors

### 2. API Layer (`api.rs`)

Handles external API interactions for payment operations:

- `call_psync_api()`: Synchronizes payment status with current state
- `call_proxy_api()`: Executes payments through proxy connectors
- `record_internal_attempt_api()`: Records payment attempts internally
- `update_payment_intent_api()`: Updates payment intent metadata

### 3. Types and Decision Logic (`types.rs`)

Defines core data structures and decision-making logic:

#### Decision Engine
The `Decision` enum determines workflow paths based on payment status and connector transmission:
- **Execute**: Proceed with payment retry
- **Psync**: Initiate payment synchronization
- **ReviewForSuccessfulPayment**: Handle successful external payments
- **ReviewForFailedPayment**: Handle failed payments with appropriate action

#### Action Framework
The `Action` enum defines specific operations:
- **SyncPayment**: Synchronize payment with external system
- **RetryPayment**: Schedule payment retry
- **TerminalFailure**: Handle unrecoverable failures
- **SuccessfulPayment**: Process successful payments
- **ReviewPayment**: Mark for manual review
- **ManualReviewAction**: Handle invalid payment statuses

#### Status Management
`RevenueRecoveryPaymentsAttemptStatus` manages payment attempt states:
- **Succeeded**: Payment completed successfully
- **Failed**: Payment attempt failed
- **Processing**: Payment in progress
- **InvalidStatus**: Unrecognized payment status

### 4. Transformers (`transformers.rs`)

Handles data transformation between different formats:

```rust
// Converts payment attempt status to recovery status
impl ForeignFrom<AttemptStatus> for RevenueRecoveryPaymentsAttemptStatus {
    fn foreign_from(status: AttemptStatus) -> Self {
        match status {
            AttemptStatus::Charged | AttemptStatus::Authorized => Self::Succeeded,
            AttemptStatus::Failure => Self::Failed,
            AttemptStatus::Pending | AttemptStatus::Authorizing => Self::Processing,
            // ... other mappings
        }
    }
}
```

### 5. Data Backfill (`revenue_recovery_data_backfill.rs`)

Manages historical data recovery and Redis token management:

- `revenue_recovery_data_backfill()`: Processes bulk historical payment records
- `unlock_connector_customer_status_handler()`: Manages token locks
- `redis_update_additional_details_for_revenue_recovery()`: Updates token metadata
- `get_redis_data()`: Retrieves Redis-stored payment data

## Data Flow

### 1. Initial Payment Failure
When a payment fails, the system:
1. Creates a CALCULATE_WORKFLOW task
2. Extracts connector customer ID and available tokens
3. Determines retry strategy based on algorithm (Smart/Cascading)
4. Schedules execution or reschedules calculation

### 2. Token Management
The system uses Redis for token state management:
- Tokens are locked during payment attempts
- Token status tracks error codes and hard decline flags
- Account updater actions modify token details
- Tokens are unlocked after completion or failure

### 3. Retry Execution
When executing payments:
1. Records internal payment attempt
2. Calls proxy API with payment processor token
3. Handles response (Success/Failure/Processing)
4. Updates token status and Redis state
5. Triggers appropriate actions (Psync/Reopen/Complete)

### 4. Payment Synchronization
For processing payments:
1. Calls PSYNC API to get current status
2. Updates connector status in Redis
3. Publishes events to Kafka
4. Sends webhooks for status changes
5. Records success back to billing connector

## Key Features

### Intelligent Retry Algorithms
- **Smart**: Uses sophisticated scheduling based on token availability
- **Cascading**: Fallback through multiple payment methods
- **Monitoring**: Tracks payment status without active retry

### Comprehensive Error Handling
- Hard decline detection and prevention
- Error categorization and scheduling impact
- Automatic workflow reopening on failures
- Manual review for invalid statuses

### Billing Integration
- Records successful transactions back to billing connectors
- Handles invoice record-back operations
- Maintains merchant reference ID mapping

### Webhook Management
- Outgoing webhooks for payment status changes
- Event publishing to Kafka for audit trails
- Integration with external monitoring systems

## Configuration

The module relies on several configuration parameters:
- `recovery_timestamp.job_schedule_buffer_time_in_seconds`: Scheduling buffer
- `recovery_timestamp.reopen_workflow_buffer_time_in_seconds`: Workflow reopen delay
- Retry thresholds and algorithm settings per merchant connector

## API Endpoints

### Management Endpoints
- `/revenue-recovery/{id}`: Retrieve recovery status
- `/revenue-recovery/{id}/resume`: Resume or retrigger recovery

### Data Backfill Endpoints
- `/revenue-recovery/backfill`: Bulk data backfill
- `/revenue-recovery/redis-data`: Retrieve Redis token data
- `/revenue-recovery/token-status`: Update token status
- `/revenue-recovery/unlock`: Unlock connector status

## Error Handling

The module implements comprehensive error handling:
- Process tracker state management
- Retry logic with exponential backoff
- Fallback mechanisms for API failures
- Logging and monitoring integration

## Monitoring and Observability

Extensive logging is implemented throughout:
- Workflow state transitions
- Token status changes
- Payment attempt outcomes
- Error conditions and resolutions

Metrics are tracked for:
- Task creation and completion
- Payment success/failure rates
- Retry counts and patterns
- Token utilization

## References

- **Core Module**: `hyperswitch/crates/router/src/core/revenue_recovery.rs`
- **API Layer**: `hyperswitch/crates/router/src/core/revenue_recovery/api.rs`
- **Types**: `hyperswitch/crates/router/src/core/revenue_recovery/types.rs`
- **Transformers**: `hyperswitch/crates/router/src/core/revenue_recovery/transformers.rs`
- **Data Backfill**: `hyperswitch/crates/router/src/core/revenue_recovery_data_backfill.rs`