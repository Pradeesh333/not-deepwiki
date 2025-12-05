
# Router Core API Locking

The Router Core API Locking module provides a distributed locking mechanism to prevent race conditions and ensure safe concurrent access to critical API endpoints. This implementation uses Redis as the underlying locking store and supports various locking strategies.

## Overview

The API locking system prevents multiple requests from simultaneously accessing the same resource, which is crucial for maintaining data consistency in a distributed environment. The module provides flexible locking actions that can be configured based on the specific requirements of different API endpoints.

## Core Components

### LockStatus

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub enum LockStatus {
    Acquired,  // Lock is acquired by the caller
    Busy,      // Lock is held by another caller
}
```

Represents the current state of a lock attempt.

### LockAction

```rust
#[derive(Clone, Debug)]
pub enum LockAction {
    Hold { input: LockingInput },
    HoldMultiple { inputs: Vec<LockingInput> },
    QueueWithOk,
    Drop,
    NotApplicable,
}
```

Defines the different strategies for handling lock acquisition:

- **Hold**: Blocks until the lock is acquired for a single resource
- **HoldMultiple**: Blocks until all specified locks are acquired (atomic operation)
- **QueueWithOk**: Returns 2xx response immediately (used for webhooks)
- **Drop**: Returns error immediately if lock cannot be acquired
- **NotApplicable**: No locking required

### LockingInput

```rust
#[derive(Clone, Debug)]
pub struct LockingInput {
    pub unique_locking_key: String,
    pub api_identifier: lock_utils::ApiIdentifier,
    pub override_lock_retries: Option<u32>,
}
```

Contains the parameters required for lock acquisition:
- `unique_locking_key`: Unique identifier for the resource to lock
- `api_identifier`: Identifier for the API endpoint
- `override_lock_retries`: Optional override for default retry count

## Data Flow

```mermaid
sequenceDiagram
    participant Client as API Client
    participant Router as Router Service
    participant Redis as Redis Store
    
    Client->>Router: API Request
    Router->>Router: Determine LockAction
    Router->>Redis: Try acquire lock(s)
    alt Lock acquired
        Redis-->>Router: Success
        Router->>Router: Process request
        Router->>Redis: Release lock(s)
        Router-->>Client: Response
    else Lock not available
        Redis-->>Router: Busy
        Router->>Router: Retry attempts
        alt After retries
            Router-->>Client: ResourceBusy error
        else Lock acquired
            Router->>Router: Process request
            Router->>Redis: Release lock(s)
            Router-->>Client: Response
        end
    end
```

## Key Operations

### Lock Acquisition

The `perform_locking_action` method handles lock acquisition with different strategies:

1. **Single Lock Hold**: 
   - Attempts to acquire a Redis lock with `SETNX` operation
   - Retries with configurable delay if lock is busy
   - Returns error after max retries exceeded

2. **Multiple Lock Hold**:
   - Atomically attempts to acquire all specified locks
   - Only succeeds if ALL locks are acquired
   - Ensures no partial acquisition deadlock scenarios

### Lock Release

The `free_lock_action` method ensures secure lock release:

1. Verifies the request ID matches the lock owner
2. Deletes the Redis key(s) for the lock(s)
3. Returns error if verification fails

### Redis Key Format

Lock keys follow this pattern:
```
API_LOCK_{merchant_id}_{api_identifier}_{unique_locking_key}
```

For example: `API_LOCK_merchant_123_PAYMENT_ORDER_456`

## Configuration

The lock behavior is controlled by configuration settings:

- `lock_settings.lock_retries`: Maximum number of retry attempts
- `lock_settings.redis_lock_expiry_seconds`: Lock TTL in Redis
- `lock_settings.delay_between_retries_in_milliseconds`: Delay between retry attempts

## Locking Strategy Implementation

The module uses a trait-based approach for determining locking requirements:

```rust
pub trait GetLockingInput {
    fn get_locking_input<F>(&self, flow: F) -> LockAction
    where
        F: router_env::types::FlowMetric,
        lock_utils::ApiIdentifier: From<F>;
}
```

This allows different request types to define their specific locking strategies.

## Error Handling

The module provides comprehensive error handling for:
- Redis connection failures
- Lock acquisition timeouts
- Lock ownership verification failures
- Invalid lock release attempts

All errors are wrapped in `RouterResult<()`` with appropriate context.

## References

- `hyperswitch/crates/router/src/core/api_locking.rs` - Main implementation file
- Redis interface for distributed locking primitives
- Error handling through `error_stack` crate