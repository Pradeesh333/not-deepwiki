
# Redis Integration Module

The Redis Integration module provides a comprehensive abstraction layer over Redis functionality, managing client connections, commands, and interfaces for various Redis data structures and operations. This module encapsulates all Redis-related functionality used throughout the application, offering both connection management and high-level command abstractions.

## Overview

The module is structured around two main components:
- **Connection Management** (`lib.rs`): Handles Redis client connections, pooling, and configuration
- **Command Interface** (`commands.rs`): Provides high-level abstractions for Redis operations with serialization/deserialization support

## Architecture

```mermaid
graph TB
    subgraph "Redis Integration Module"
        A[RedisConnectionPool] --> B[RedisPool]
        A --> C[RedisClient]
        A --> D[SubscriberClient]
        A --> E[RedisConfig]
        
        F[Commands] --> G[Key Operations]
        F --> H[Hash Operations]
        F --> I[Stream Operations]
        F --> J[List Operations]
        F --> K[Set Operations]
        F --> L[Script Operations]
        F --> M[Transaction Operations]
    end
    
    subgraph "External Dependencies"
        N[fred::RedisPool]
        O[fred::RedisClient]
        P[fred::SubscriberClient]
    end
    
    B --> N
    C --> O
    D --> P
```

## Key Components

### RedisConnectionPool

The central connection manager that provides access to Redis functionality ([lib.rs](hyperswitch/crates/redis_interface/src/lib.rs)):

```rust
pub struct RedisConnectionPool {
    pub pool: Arc<fred::prelude::RedisPool>,
    pub key_prefix: String,
    pub config: Arc<RedisConfig>,
    pub subscriber: Arc<SubscriberClient>,
    pub publisher: Arc<RedisClient>,
    pub is_redis_available: Arc<atomic::AtomicBool>,
}
```

**Features:**
- Supports both standalone and cluster Redis configurations
- Connection pooling with configurable size
- Automatic reconnection with configurable policies
- Separate publisher/subscriber clients for pub/sub patterns
- Atomic availability tracking
- Key prefixing support for multi-tenancy

### RedisClient & SubscriberClient

Specialized client wrappers:
- **RedisClient**: General-purpose Redis operations
- **SubscriberClient**: Handles Redis pub/sub subscriptions with handler spawning capability

### RedisConfig

Configuration container ([lib.rs](hyperswitch/crates/redis_interface/src/lib.rs)):
```rust
pub struct RedisConfig {
    default_ttl: u32,
    default_stream_read_count: u64,
    default_hash_ttl: u32,
    cluster_enabled: bool,
}
```

## Command Operations

### Key Operations

The commands module provides comprehensive key-value operations with automatic serialization support ([commands.rs](hyperswitch/crates/redis_interface/src/commands.rs)):

#### Basic Operations
```rust
// Set a key with default TTL
pool.set_key(&key, value).await?;

// Set key with custom TTL
pool.set_key_with_expiry(&key, value, 3600).await?;

// Get and deserialize automatically
let data: MyStruct = pool.get_and_deserialize_key(&key, "MyStruct").await?;

// Atomic set-if-not-exists with return value
let result = pool.set_key_if_not_exists_and_get_value(&key, value, None).await?;
```

#### Multi-Key Operations
The module intelligently handles cluster vs standalone modes:
- **Standalone**: Uses `MGET` for performance
- **Cluster**: Uses parallel individual `GET` operations to avoid CROSSSLOT errors

```rust
// Get multiple keys efficiently
let values: Vec<Option<String>> = pool.get_multiple_keys(&keys).await?;

// Set multiple keys atomically
let results = pool.set_multiple_keys_if_not_exist_and_get_values(&key_values, None).await?;
```

### Hash Operations

Redis hashes with field-level operations:

```rust
// Set multiple hash fields
pool.set_hash_fields(&key, hashmap, Some(3600)).await?;

// Set field if not exists
let reply = pool.set_hash_field_if_not_exist(&key, "field", value, None).await?;

// Increment hash fields atomically
let new_values = pool.increment_fields_in_hash(&key, &[("counter", 1)]).await?;

// Scan and deserialize
let results: Vec<MyStruct> = pool.hscan_and_deserialize(&key, "*", Some(100)).await?;
```

### Stream Operations

Comprehensive Redis Streams support for message queuing:

```rust
// Consumer group management
pool.consumer_group_create(&stream, "group", &entry_id).await?;
pool.consumer_group_set_last_id(&stream, "group", &entry_id).await?;

// Stream operations
pool.stream_append_entry(&stream, &entry_id, fields).await?;
pool.stream_acknowledge_entries(&stream, "group", message_ids).await?;

// Read with options (blocking, groups, etc.)
let response = pool.stream_read_with_options(
    streams, 
    ids, 
    Some(100), 
    Some(5000), 
    Some(("group", "consumer"))
).await?;
```

### List Operations

```rust
// Append to list
pool.append_elements_to_list(&key, elements).await?;

// Get range
let elements = pool.get_list_elements(&key, 0, -1).await?;

// Pop elements
let popped = pool.lpop_list_elements(&key, Some(10)).await?;
```

### Script Execution

Lua script evaluation with type safety:

```rust
let result: MyType = pool.evaluate_redis_script(
    script,
    keys,
    args
).await?;
```

### Transaction Support

Atomic operations using Redis transactions:

```rust
// Get transaction client
let tx = pool.get_transaction();

// Use for atomic operations as shown in set_key_if_not_exists_and_get_value
```

## Configuration

The module supports extensive configuration through `RedisSettings`:

- **Cluster Mode**: `cluster_enabled` flag for Redis clusters
- **Performance**: `auto_pipeline`, `max_feed_count`, `default_command_timeout`
- **Connection**: `pool_size`, `reconnect_max_attempts`, `reconnect_delay`
- **Backpressure**: `max_in_flight_commands`, `disable_auto_backpressure`
- **Protocol**: `use_legacy_version` for RESP2/3 selection

## Multi-Tenancy Support

The module provides tenant-aware key management with fallback support (with `multitenancy_fallback` feature):

- Keys are automatically prefixed with tenant information
- Fallback to tenant-unaware keys when tenant-aware keys don't exist
- Implemented through `tenant_aware_key()` and `tenant_unaware_key()` methods

## Error Handling

Comprehensive error handling with custom error types:
- Connection errors
- Serialization/deserialization errors
- Operation-specific errors
- Automatic context attachment for debugging

## Instrumentation

All operations are instrumented with tracing at DEBUG level, providing:
- Operation names and parameters
- Error tracking and logging
- Performance monitoring capabilities

## Usage Example

```rust
use redis_interface::{RedisConnectionPool, RedisSettings};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Initialize connection pool
    let pool = RedisConnectionPool::new(&RedisSettings::default()).await?;
    
    // Clone with custom prefix for isolation
    let tenant_pool = pool.clone("tenant123");
    
    // Set and get serialized data
    #[derive(Serialize, Deserialize)]
    struct Data {
        id: u32,
        name: String
    }
    
    let data = Data { id: 1, name: "test".to_string() };
    pool.serialize_and_set_key(&"user:1".into(), &data).await?;
    let retrieved: Data = pool.get_and_deserialize_key(&"user:1".into(), "Data").await?;
    
    Ok(())
}
```

This module provides a production-ready Redis interface with comprehensive coverage of Redis features, proper error handling, and optimizations for both standalone and cluster deployments.