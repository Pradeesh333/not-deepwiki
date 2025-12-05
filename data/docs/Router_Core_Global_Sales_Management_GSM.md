
# Router Core Global Sales Management (GSM)

The Router Core Global Sales Management (GSM) module provides a comprehensive interface for managing gateway status mapping rules within the payment processing system. This module handles the complete lifecycle of GSM rules, including creation, retrieval, updates, and deletion operations through a well-defined API layer.

## Overview

The GSM module serves as a critical component in the payment routing system, enabling the mapping of connector-specific response codes and messages to unified system-wide statuses and decisions. This allows for consistent handling of various gateway responses across different payment connectors while maintaining flexibility for connector-specific behaviors.

## Key Components

### Core Functions

The module exposes four primary async functions that handle GSM rule operations:

#### `create_gsm_rule`
Creates a new GSM rule in the system. The function accepts a `GsmCreateRequest` and transforms it using the `ForeignInto` trait before persisting it through the `GsmInterface` storage layer. It handles duplicate key scenarios by returning appropriate error responses.

```rust
pub async fn create_gsm_rule(
    state: SessionState,
    gsm_rule: gsm_api_types::GsmCreateRequest,
) -> RouterResponse<gsm_api_types::GsmResponse>
```

#### `retrieve_gsm_rule`
Retrieves an existing GSM rule using connector, flow, sub-flow, code, and message as lookup criteria. The function performs a database lookup and returns the matching rule or a not-found error if no rule exists.

```rust
pub async fn retrieve_gsm_rule(
    state: SessionState,
    gsm_request: gsm_api_types::GsmRetrieveRequest,
) -> RouterResponse<gsm_api_types::GsmResponse>
```

#### `update_gsm_rule`
Updates an existing GSM rule with new values. The operation first retrieves the current rule, then infers feature information from the combination of existing and new data before performing the update. This maintains data integrity while allowing partial updates.

```rust
pub async fn update_gsm_rule(
    state: SessionState,
    gsm_request: gsm_api_types::GsmUpdateRequest,
) -> RouterResponse<gsm_api_types::GsmResponse>
```

#### `delete_gsm_rule`
Removes a GSM rule from the system using the same lookup criteria as retrieval. The function returns a deletion confirmation with the rule identifiers upon successful deletion.

```rust
pub async fn delete_gsm_rule(
    state: SessionState,
    gsm_request: gsm_api_types::GsmDeleteRequest,
) -> RouterResponse<gsm_api_types::GsmDeleteResponse>
```

### Data Structures

The module works with several key data types:

- **GsmCreateRequest**: Contains initial data for creating new GSM rules
- **GsmRetrieveRequest**: Identifies rules through connector, flow, sub-flow, code, and message
- **GsmUpdateRequest**: Contains update data with optional fields for partial updates
- **GsmDeleteRequest**: Same structure as retrieve request for identifying rules to delete
- **GsmResponse**: Complete GSM rule data returned from create, retrieve, and update operations
- **GsmDeleteResponse**: Confirmation response with deletion status and key identifiers

## Data Flow

The GSM module follows a consistent data flow pattern across all operations:

```mermaid
graph TD
    A[API Request] --> B[Function Handler]
    B --> C[Extract Database Connection]
    C --> D[Transform Request Data]
    D --> E[GsmInterface Operation]
    E --> F[Error Handling]
    F --> G[Transform Response]
    G --> H[Return API Response]
    
    subgraph "Error Scenarios"
        I[Duplicate Key Error]
        J[Not Found Error]
        K[Internal Error]
    end
    
    F --> I
    F --> J
    F --> K
```

### Operation Flow Details

1. **Request Processing**: Each function receives a `SessionState` containing database connections and operation-specific request data
2. **Database Access**: Functions extract the database interface from the session state
3. **Data Transformation**: Request data is transformed using `ForeignInto` trait for database compatibility
4. **Database Operations**: Operations are performed through `GsmInterface` methods
5. **Error Handling**: Comprehensive error handling with specific responses for duplicate keys, not found scenarios, and internal errors
6. **Response Transformation**: Database responses are transformed back to API types using the `ForeignFrom` trait
7. **API Response**: Final responses are wrapped in `ApplicationResponse::Json` format

## Error Handling

The module implements robust error handling with specific error responses:

- **Duplicate Error**: Returned when creating a rule with an existing key combination
- **Not Found Error**: Returned when attempting to retrieve, update, or delete non-existent rules
- **Internal Server Error**: Returned for unexpected failures during operations
- **Printable Context**: All errors include printable context for debugging and logging purposes

## Feature Inference

A notable feature of the update operation is the intelligent inference of feature information. The system combines existing rule data with new update values to automatically determine appropriate `GsmFeature` and `GsmFeatureData` values, ensuring consistency and reducing the need for manual feature specification.

## References

- [hyperswitch/crates/router/src/core/gsm.rs](hyperswitch/crates/router/src/core/gsm.rs) - Main implementation file containing all GSM operations