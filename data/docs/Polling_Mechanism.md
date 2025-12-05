
# Polling Mechanism

The Polling Mechanism module provides functionality for retrieving the status of asynchronous operations through polling. This enables clients to check the completion status of long-running processes without blocking their execution.

## Overview

The polling system allows consumers to query the status of asynchronous operations by providing a poll identifier. The system retrieves the current status from Redis and returns it in a structured response format.

## Core Components

### Poll Status Retrieval

The main function `retrieve_poll_status` handles the core polling logic:

```rust
pub async fn retrieve_poll_status(
    state: SessionState,
    req: crate::types::api::PollId,
    platform: domain::Platform,
) -> RouterResponse<PollResponse>
```

This function:
- Establishes a Redis connection from the application state
- Constructs a namespaced poll ID using the merchant account identifier
- Retrieves the poll status from Redis storage
- Returns the status in a structured PollResponse

### Poll ID Structure

The `PollId` struct represents the request payload for polling operations:

```rust
#[derive(Default, Debug, serde::Deserialize, serde::Serialize)]
pub struct PollId {
    pub poll_id: String,
}
```

### Security Considerations

The system implements security through namespaced Redis keys:
- Poll IDs are prefixed with `poll_{merchant_id}_` to ensure isolation
- This prevents cross-merchant data access and restricts polling to authorized operations only

## Data Flow

```mermaid
sequenceDiagram
    participant Client
    participant API Gateway
    participant Poll Service
    participant Redis
    
    Client->>API Gateway: GET /poll/{poll_id}
    API Gateway->>Poll Service: retrieve_poll_status()
    Poll Service->>Redis: Get connection
    Poll Service->>Poll Service: Construct namespaced poll_id
    Poll Service->>Redis: get_key(poll_{merchant_id}_{poll_id})
    Redis-->>Poll Service: Status value or None
    Poll Service->>Poll Service: Parse status enum
    Poll Service-->>API Gateway: PollResponse with status
    API Gateway-->>Client: JSON response with poll_id and status
```

## Response Structure

The system returns a `PollResponse` containing:
- `poll_id`: The original poll identifier requested
- `status`: The current status of the asynchronous operation

## Error Handling

The module provides comprehensive error handling for various scenarios:
- **Internal Server Error**: Redis connection failures or parsing errors
- **Poll Not Found**: When the specified poll ID doesn't exist in Redis

## References

- Core polling implementation: [`hyperswitch/crates/router/src/core/poll.rs`](hyperswitch/crates/router/src/core/poll.rs)
- Poll ID type definitions: [`hyperswitch/crates/router/src/types/api/poll.rs`](hyperswitch/crates/router/src/types/api/poll.rs)