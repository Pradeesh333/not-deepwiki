
</think>
# Drainer Service Documentation

## Overview

The Drainer Service is a core component responsible for processing stream data, executing database queries, and managing the lifecycle of background handlers. It operates as a background worker that continuously processes entries from Redis streams, executes corresponding database operations, and handles graceful shutdowns.

The service follows a multi-partition stream processing architecture with configurable concurrency and error handling capabilities. It supports multi-tenancy and provides both background processing and web server functionality.

## Architecture and Data Flow

```mermaid
graph TD
    A[Start Drainer] --> B[Create Handler]
    B --> C[Spawn Signal Handler]
    B --> D[Spawn Error Handlers]
    B --> E[Spawn Main Loop]
    
    E --> F[Loop Partitions]
    F --> G{Stream Available?}
    G -->|Yes| H[Spawn Drainer Task]
    G -->|No| I[Next Partition]
    
    H --> J[Read Stream Entries]
    J --> K[Parse StreamData]
    K --> L[Execute DB Query]
    L --> M[Trim/Delete Stream Entry]
    
    M --> N[Make Stream Available]
    N --> O[Track Active Tasks]
    O --> I
    
    C --> P{Signal Received?}
    P -->|Yes| Q[Shutdown Listener]
    Q --> R[Wait for Active Tasks]
    R --> S[Graceful Shutdown]
```

## Core Components

### Handler (`handler.rs`)

The `Handler` is the central orchestrator of the drainer service:

- **Lifecycle Management**: Handles spawning and shutdown of drainer processes
- **Stream Processing**: Manages concurrent processing across multiple stream partitions
- **Graceful Shutdown**: Ensures all active tasks complete before termination
- **Error Monitoring**: Spawns handlers for Redis connection failures

Key operations:
```rust
// Main processing loop
pub async fn spawn(&self) -> errors::DrainerResult<()>

// Graceful shutdown handling
pub(crate) async fn shutdown_listener(&self, mut rx: mpsc::Receiver<()>)

// Error handler spawning
pub fn spawn_error_handlers(&self, tx: mpsc::Sender<()>) -> errors::DrainerResult<()>
```

### Stream Management (`stream.rs`)

Handles Redis stream operations with partition-based processing:

- **Stream Locking**: Prevents concurrent processing of the same stream partition
- **Entry Reading**: Reads entries from Redis streams with configurable batch sizes
- **Stream Cleanup**: Trims or deletes processed entries based on configuration

Key methods on `Store`:
```rust
// Check if stream partition is available for processing
pub async fn is_stream_available(&self, stream_index: u8) -> bool

// Read entries from stream
pub async fn read_from_stream(&self, stream_name: &str, max_read_count: u64) -> errors::DrainerResult<StreamReadResult>

// Cleanup processed entries
pub async fn trim_from_stream(&self, stream_name: &str, minimum_entry_id: &str) -> errors::DrainerResult<usize>
```

### Query Execution (`query.rs`)

Provides the abstraction for executing database operations:

- **Operation Execution**: Executes various database operations (INSERT, UPDATE, DELETE)
- **Performance Metrics**: Tracks execution time and delays
- **Error Handling**: Comprehensive error handling for database failures

```rust
#[async_trait::async_trait]
pub trait ExecuteQuery {
    async fn execute_query(self, store: &Arc<Store>, pushed_at: i64) -> CustomResult<(), DatabaseError>;
}
```

### Data Types (`types.rs`)

Defines the core data structure for stream entries:

```rust
#[derive(Deserialize, Serialize)]
pub struct StreamData {
    pub request_id: String,
    pub global_id: String,
    pub typed_sql: kv::DBOperation,
    pub pushed_at: i64,
}
```

### Configuration (`settings.rs`)

Manages comprehensive configuration including:

- **Drainer Settings**: Stream configuration, partition count, intervals
- **Database Configuration**: PostgreSQL connection parameters
- **Redis Settings**: Redis connection and stream configuration
- **Multi-tenancy**: Tenant-specific configurations
- **Server Settings**: HTTP server configuration for health checks

Key configuration structures:
```rust
pub struct DrainerSettings {
    pub stream_name: String,
    pub num_partitions: u8,
    pub max_read_count: u64,
    pub shutdown_interval: u32,
    pub loop_interval: u32,
}
```

## Service Initialization

### Main Drainer Service

The `start_drainer` function initializes the complete service:

```rust
pub async fn start_drainer(
    stores: HashMap<id_type::TenantId, Arc<Store>>,
    conf: DrainerSettings,
) -> errors::DrainerResult<()>
```

Process:
1. Creates handler from configuration
2. Sets up signal handling for graceful shutdown
3. Spawns error handlers for Redis failure monitoring
4. Starts the main processing loop

### Web Server

The `start_web_server` function provides HTTP endpoints for health monitoring:

```rust
pub async fn start_web_server(
    conf: Settings,
    stores: HashMap<id_type::TenantId, Arc<Store>>,
) -> Result<Server, errors::DrainerError>
```

## Error Handling

The service implements comprehensive error handling through the `DrainerError` enum:

- **Configuration Errors**: Invalid configuration parameters
- **Redis Errors**: Stream operation failures
- **Parsing Errors**: Data deserialization failures
- **Signal Errors**: System signal handling failures
- **Unexpected Errors**: Unhandled exceptional conditions

## Multi-tenancy Support

The service supports multi-tenant deployments:

- **Tenant Configuration**: Separate database schemas and Redis prefixes per tenant
- **Isolated Processing**: Each tenant's streams are processed independently
- **Resource Management**: Tenant-specific connection pools and configurations

## Metrics and Monitoring

The service integrates extensive metrics collection:

- **Stream Processing**: Jobs picked, processing times, error rates
- **Database Operations**: Query execution times, success/failure rates
- **System Health**: Redis connectivity, shutdown timing
- **Performance Metrics**: Drainer delay, cleanup duration

## Key Features

### Stream Processing
- Partition-based parallel processing
- Configurable batch sizes for optimal throughput
- Stream locking to prevent duplicate processing
- Support for both legacy and modern Redis stream operations

### Graceful Shutdown
- Waits for active tasks to complete
- Monitors Redis connectivity for automatic shutdown
- Configurable shutdown intervals
- Clean resource cleanup

### Error Recovery
- Automatic retry on transient failures
- Detailed error logging and metrics
- Graceful handling of malformed stream entries
- Redis failure detection and service shutdown

**References:**
- `lib.rs` - Main service entry points
- `handler.rs` - Core handler logic and lifecycle management
- `stream.rs` - Redis stream operations
- `query.rs` - Database query execution
- `types.rs` - Data structures
- `settings.rs` - Configuration management
- `errors.rs` - Error handling definitions