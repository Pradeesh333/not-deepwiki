
# Router Core Cache Management

The Router Core Cache Management module provides utilities for invalidating cache entries within the router's caching system. This module is responsible for removing specific cache entries and notifying other services about cache invalidation through a publish-subscribe mechanism.

## Overview

The cache management system operates as a critical component of the router infrastructure, ensuring data consistency across distributed services by coordinating cache invalidation operations. It integrates with Redis-based caching and publishes invalidation events to appropriate channels.

## Key Components

### `invalidate` Function

The primary function in this module is `invalidate`, which handles the process of removing cache entries and broadcasting invalidation events.

```rust
pub async fn invalidate(
    state: SessionState,
    key: &str,
) -> CustomResult<services::api::ApplicationResponse<serde_json::Value>, errors::ApiErrorResponse>
```

**Parameters:**
- `state`: SessionState - Contains the application state including cache store connections
- `key`: &str - The cache key to be invalidated

**Returns:**
- `CustomResult<ApplicationResponse<serde_json::Value>, ApiErrorResponse>` - Returns success status or error response

## Data Flow

The cache invalidation process follows this flow:

```mermaid
flowchart TD
    A[Cache Invalidation Request] --> B[Extract Cache Store from SessionState]
    B --> C[Call redact_from_redis_and_publish]
    C --> D{Publish Successful?}
    D -->|Yes| E[Return StatusOk Response]
    D -->|No| F[Return InternalServerError]
    
    C --> G[Redis Cache Store]
    C --> H[Publish Event to Channels]
    
    style A fill:#e1f5fe
    style E fill:#c8e6c9
    style F fill:#ffcdd2
```

## Implementation Details

The cache invalidation process involves two main operations:

1. **Cache Removal**: The function removes the specified cache entry using `redact_from_redis_and_publish` from the storage implementation
2. **Event Publishing**: Simultaneously publishes an invalidation event to notify other services about the cache change

### Cache Kinds

The invalidation supports `CacheKind::All` which targets all cache entries matching the specified key. This ensures comprehensive cache clearing across different cache types.

### Error Handling

The module implements robust error handling:

- **Success Response**: Returns `ApplicationResponse::StatusOk` when the invalidation message is published to at least one channel
- **Error Response**: Returns `InternalServerError` when the publishing fails to reach any channels

## Integration Points

This module integrates with several external components:

- **Storage Layer**: Uses `storage_impl::redis::cache` for Redis operations
- **Session Management**: Depends on `SessionState` for cache store access
- **Error Handling**: Leverages `error_stack` for error context and propagation
- **Common Utilities**: Uses `common_utils` for standard result types

## Usage Examples

```rust
// Example cache invalidation
let session_state = get_session_state(); // Get application state
let cache_key = "user:12345"; // Key to invalidate

match invalidate(session_state, cache_key).await {
    Ok(_) => println!("Cache invalidated successfully"),
    Err(e) => eprintln!("Cache invalidation failed: {:?}", e),
}
```

## Dependencies

The cache management module depends on the following external crates and modules:

- `common_utils::errors` - Custom error types
- `error_stack` - Error handling and context
- `storage_impl::redis::cache` - Redis cache operations
- `super::errors` - API error response types
- `crate::routes` - Session state management
- `crate::services` - Application response types

## References

- [cache.rs](hyperswitch/crates/router/src/core/cache.rs) - Core implementation file