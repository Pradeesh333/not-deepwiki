
# Router Fraud Check Types

This module defines the internal types and data structures used for fraud check processing within the Hyperswitch router. It provides type definitions, enums, and structs that enable standardized handling of fraud detection operations across different payment flows.

## Core Components

### Main Data Structures

#### `FrmRouterData`
The primary structure that encapsulates fraud check request/response data:

```rust
pub struct FrmRouterData {
    pub merchant_id: common_utils::id_type::MerchantId,
    pub connector: String,
    pub payment_id: String,
    pub attempt_id: String,
    pub request: FrmRequest,
    pub response: FrmResponse,
}
```

This struct contains:
- **merchant_id**: Unique identifier for the merchant
- **connector**: Name of the payment connector handling the transaction
- **payment_id**: Transaction payment identifier
- **attempt_id**: Unique attempt identifier for the transaction
- **request**: Enum containing the fraud check request data
- **response**: Enum containing the fraud check response data

#### Request Types (`FrmRequest`)

```rust
pub enum FrmRequest {
    Sale(FraudCheckSaleData),
    Checkout(Box<FraudCheckCheckoutData>),
    Transaction(FraudCheckTransactionData),
    Fulfillment(FraudCheckFulfillmentData),
    RecordReturn(FraudCheckRecordReturnData),
}
```

This enum represents different types of fraud check requests:
- **Sale**: Fraud data for direct sale transactions
- **Checkout**: Fraud data for checkout flow (boxed to avoid large stack allocation)
- **Transaction**: Fraud data for general transaction processing
- **Fulfillment**: Fraud data for fulfillment operations
- **RecordReturn**: Fraud data for return/refund processing

#### Response Types (`FrmResponse`)

```rust
pub enum FrmResponse {
    Sale(Result<FraudCheckResponseData, ErrorResponse>),
    Checkout(Result<FraudCheckResponseData, ErrorResponse>),
    Transaction(Result<FraudCheckResponseData, ErrorResponse>),
    Fulfillment(Result<FraudCheckResponseData, ErrorResponse>),
    RecordReturn(Result<FraudCheckResponseData, ErrorResponse>),
}
```

Each variant contains a Result with either successful fraud check response data or an error response.

### Type Aliases for Router Operations

The module provides convenient type aliases for different fraud check operations:

```rust
pub type FrmSaleRouterData = RouterData<api::Sale, FraudCheckSaleData, FraudCheckResponseData>;
pub type FrmCheckoutRouterData = RouterData<api::Checkout, FraudCheckCheckoutData, FraudCheckResponseData>;
pub type FrmTransactionRouterData = RouterData<api::Transaction, FraudCheckTransactionData, FraudCheckResponseData>;
pub type FrmFulfillmentRouterData = RouterData<api::Fulfillment, FraudCheckFulfillmentData, FraudCheckResponseData>;
pub type FrmRecordReturnRouterData = RouterData<api::RecordReturn, FraudCheckRecordReturnData, FraudCheckResponseData>;
```

These aliases combine the specific API operation type with the corresponding request and response data structures.

### Connector Integration Types

For trait implementations, the module defines dynamic trait object types:

```rust
pub type FrmSaleType = dyn services::ConnectorIntegration<api::Sale, FraudCheckSaleData, FraudCheckResponseData>;
pub type FrmCheckoutType = dyn services::ConnectorIntegration<api::Checkout, FraudCheckCheckoutData, FraudCheckResponseData>;
// ... similar types for other operations
```

These types are used when working with connector implementations that handle fraud checks for specific operations.

## Dependencies

The module re-exports several types from `hyperswitch_domain_models`:
- `FraudCheckCheckoutData`: Fraud data structure for checkout operations
- `FraudCheckFulfillmentData`: Fraud data structure for fulfillment operations
- `FraudCheckRecordReturnData`: Fraud data structure for return operations
- `FraudCheckSaleData`: Fraud data structure for sale operations
- `FraudCheckTransactionData`: Fraud data structure for transaction operations
- `FraudCheckResponseData`: Standardized fraud check response structure
- `RefundMethod`: Enumeration of refund method types

## Data Flow

The fraud check types support a consistent flow through the router:

1. **Request Processing**: Incoming fraud check requests are mapped to the appropriate `FrmRequest` variant
2. **Router Data Creation**: Requests are wrapped in operation-specific `RouterData` types (e.g., `FrmSaleRouterData`)
3. **Connector Integration**: The appropriate `ConnectorIntegration` implementation processes the request
4. **Response Handling**: Results are wrapped in `FrmResponse` variants containing either success or error data

## References

- [fraud_check.rs](hyperswitch/crates/router/src/types/fraud_check.rs) - Main module file containing all type definitions
- Domain models for fraud-specific data structures
- Router services for connector integration