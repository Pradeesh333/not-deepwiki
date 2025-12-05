
# Relay Module

The Relay Module provides a comprehensive framework for handling relay requests, specifically focused on processing refunds and synchronizing their status with payment gateways. This module implements a flexible architecture that supports different types of relay operations while maintaining a consistent interface for validation, processing, and status tracking.

## Core Concepts

The module operates on a trait-based design that allows for extensible relay operations. The primary use case is handling refund relays, which enable the system to process refunds asynchronously and maintain synchronization with external payment gateways.

## Key Components

### RelayInterface Trait

The `RelayInterface` trait defines the contract for all relay operations. It specifies three essential methods:

- **Request Validation**: Ensures incoming relay requests meet business logic requirements
- **Domain Model Conversion**: Transforms request data into internal domain models
- **Processing**: Handles the actual business logic execution with payment gateways
- **Response Generation**: Creates standardized API responses from domain models

```rust
#[async_trait]
pub trait RelayInterface {
    type Request: Validate;
    fn validate_relay_request(req: &Self::Request) -> RouterResult<()>
    fn get_domain_models(relay_request: RelayRequestInner<Self>, ...) -> relay::Relay
    async fn process_relay(...) -> RouterResult<relay::RelayUpdate>
    fn generate_response(value: relay::Relay) -> RouterResult<api_models::relay::RelayResponse>
}
```

### RelayRefund Implementation

The `RelayRefund` struct provides a concrete implementation of the `RelayInterface` trait for refund operations. It handles:

- Amount validation (must be greater than 0)
- Construction of refund domain models with generated relay IDs
- Integration with payment connector systems
- Status tracking and error handling

### Request Validation Framework

The module implements a validation trait that ensures data integrity:

```rust
impl Validate for relay_api_models::RelayRefundRequestData {
    type Error = errors::ApiErrorResponse;
    fn validate(&self) -> Result<(), Self::Error> {
        fp_utils::when(self.amount.get_amount_as_i64() <= 0, || {
            Err(errors::ApiErrorResponse::PreconditionFailed {
                message: "Amount should be greater than 0".to_string(),
            })
        })?;
        Ok(())
    }
}
```

## Data Flow Architecture

```mermaid
flowchart TD
    A[RelayRequest] --> B{relay_flow_decider}
    B -->|Refund| C[RelayRequestInner<RelayRefund>]
    C --> D[validate_relay_request]
    D --> E[get_domain_models]
    E --> F[insert_relay to DB]
    F --> G[process_relay]
    G --> H[Connector Integration]
    H --> I[update_relay in DB]
    I --> J[generate_response]
    J --> K[RelayResponse]
    
    L[RelayRetrieveRequest] --> M[find_relay_by_id]
    M --> N{should_sync?}
    N -->|Yes| O[sync_relay_refund_with_gateway]
    O --> P[update_relay in DB]
    N -->|No| Q[Return existing record]
    P --> R[generate_response]
    Q --> R
```

## Primary Operations

### Relay Processing Flow

The main relay flow (`relay_flow_decider`) orchestrates the entire process:

1. **Request Routing**: Determines the relay type and routes to appropriate handler
2. **Validation**: Applies business rules to validate incoming requests
3. **Domain Model Creation**: Transforms request into internal domain entities
4. **Database Persistence**: Stores initial relay record with `Created` status
5. **Connector Integration**: Processes the request through payment gateways
6. **Status Update**: Updates the relay record with processing results
7. **Response Generation**: Returns standardized API response

### Status Synchronization

The module supports status synchronization with external gateways:

```rust
fn should_call_connector_for_relay_refund_status(relay: &relay::Relay, force_sync: bool) -> bool {
    // Only sync if not in terminal state AND force_sync is enabled
    !matches!(relay.status, RelayStatus::Failure | RelayStatus::Success) && force_sync
}
```

This allows for:
- Manual status synchronization via API calls
- Configurable sync behavior based on relay state
- Prevention of unnecessary gateway calls for completed operations

## Utility Functions

The `utils.rs` module provides helper functions for constructing router data:

### Router Data Construction

The `construct_relay_refund_router_data` function creates the necessary data structure for connector integration:

- Maps relay data to refund router format
- Handles connector authentication and metadata
- Configures webhook URLs for async notifications
- Manages connector API versions for multiple supported gateways

```rust
pub async fn construct_relay_refund_router_data<F>(
    state: &SessionState,
    merchant_id: &id_type::MerchantId,
    connector_account: &domain::MerchantConnectorAccount,
    relay_record: &hyperswitch_domain_models::relay::Relay,
) -> RouterResult<types::RefundsRouterData<F>>
```

## Error Handling

The module implements comprehensive error handling with:

- Context-aware error reporting
- Database operation error tracking
- Connector integration error propagation
- Validation error mapping to API responses

## Configuration Features

The module supports both v1 and v2 API versions through feature flags:

```rust
#[cfg(feature = "v1")]
#[cfg(feature = "v2")]
```

This allows for:
- Backward compatibility with existing integrations
- Migration paths between API versions
- Conditional compilation based on deployment requirements

## References

- Core relay logic: `hyperswitch/crates/router/src/core/relay.rs`
- Utility functions: `hyperswitch/crates/router/src/core/relay/utils.rs`