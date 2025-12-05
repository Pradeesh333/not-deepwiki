
# Router Core Subscriptions Billing

The Router Core Subscriptions Billing module handles billing processing for subscriptions within the Hyperswitch platform. This module provides a comprehensive interface for managing subscription-related operations including customer creation, subscription lifecycle management, and financial record keeping with external billing processors.

## Core Component: BillingHandler

The `BillingHandler` struct serves as the central component for managing billing operations with external payment processors and billing systems. It encapsulates all necessary configuration and authentication details required to communicate with connector services.

### Structure

```rust
pub struct BillingHandler {
    pub auth_type: hyperswitch_domain_models::router_data::ConnectorAuthType,
    pub connector_name: connector_enums::Connector,
    pub connector_enum: connector_integration_interface::ConnectorEnum,
    pub connector_params: hyperswitch_domain_models::connector_endpoints::ConnectorParams,
    pub connector_metadata: Option<pii::SecretSerdeValue>,
    pub merchant_connector_id: common_utils::id_type::MerchantConnectorAccountId,
}
```

### Initialization

The `BillingHandler` is created through the `create` method, which retrieves merchant connector account details from the database and validates connector configuration:

- Fetches billing processor ID from merchant profile
- Validates connector account details and authentication
- Retrieves connector parameters and metadata
- Ensures proper connector mapping and configuration

## Key Operations

### Customer Management

#### Create Customer on Connector
Creates a customer record on the external billing processor if they don't already exist:

```rust
pub async fn create_customer_on_connector(
    &self,
    state: &SessionState,
    customer: hyperswitch_domain_models::customer::Customer,
    customer_id: common_utils::id_type::CustomerId,
    billing_address: Option<api_models::payments::Address>,
    payment_method_data: Option<api_models::payments::PaymentMethodData>,
) -> SubscriptionResult<Option<ConnectorCustomerResponseData>>
```

The method checks if the customer already exists in the connector's customer map before attempting creation, avoiding duplicate entries.

### Subscription Lifecycle Management

#### Create Subscription
Creates a new subscription on the billing processor with specified items and configuration:

```rust
pub async fn create_subscription_on_connector(
    &self,
    state: &SessionState,
    subscription: hyperswitch_domain_models::subscription::Subscription,
    item_price_id: Option<String>,
    billing_address: Option<api_models::payments::Address>,
) -> SubscriptionResult<subscription_response_types::SubscriptionCreateResponse>
```

#### Pause Subscription
Temporarily pauses an active subscription with configurable pause options:

```rust
pub async fn pause_subscription_on_connector(
    &self,
    state: &SessionState,
    subscription: &hyperswitch_domain_models::subscription::Subscription,
    request: &subscription_types::PauseSubscriptionRequest,
) -> SubscriptionResult<subscription_response_types::SubscriptionPauseResponse>
```

#### Resume Subscription
Resumes a paused subscription with handling for unpaid charges:

```rust
pub async fn resume_subscription_on_connector(
    &self,
    state: &SessionState,
    subscription: &hyperswitch_domain_models::subscription::Subscription,
    request: &subscription_types::ResumeSubscriptionRequest,
) -> SubscriptionResult<subscription_response_types::SubscriptionResumeResponse>
```

#### Cancel Subscription
Permanently cancels a subscription with various options for handling remaining charges:

```rust
pub async fn cancel_subscription_on_connector(
    &self,
    state: &SessionState,
    subscription: &hyperswitch_domain_models::subscription::Subscription,
    request: &subscription_types::CancelSubscriptionRequest,
) -> SubscriptionResult<subscription_response_types::SubscriptionCancelResponse>
```

### Financial Operations

#### Invoice Record Back
Records payment information back to the billing processor after payment completion:

```rust
pub async fn record_back_to_billing_processor(
    &self,
    state: &SessionState,
    invoice_id: common_utils::id_type::InvoiceId,
    payment_id: common_utils::id_type::PaymentId,
    payment_status: common_enums::AttemptStatus,
    amount: common_utils::types::MinorUnit,
    currency: common_enums::Currency,
    payment_method_type: Option<common_enums::PaymentMethodType>,
) -> SubscriptionResult<InvoiceRecordBackResponse>
```

This operation is crucial for maintaining synchronization between the payment system and billing processor.

### Information Retrieval

#### Subscription Estimates
Retrieves pricing estimates for subscription configurations:

```rust
pub async fn get_subscription_estimate(
    &self,
    state: &SessionState,
    estimate_request: subscription_types::EstimateSubscriptionQuery,
) -> SubscriptionResult<subscription_response_types::GetSubscriptionEstimateResponse>
```

#### Subscription Items and Prices
Fetches available subscription items and their pricing details:

```rust
pub async fn get_subscription_items(
    &self,
    state: &SessionState,
    limit: Option<u32>,
    offset: Option<u32>,
    item_type: subscription_types::SubscriptionItemType,
) -> SubscriptionResult<subscription_response_types::GetSubscriptionItemsResponse>

pub async fn get_subscription_item_prices(
    &self,
    state: &SessionState,
    item_price_id: String,
) -> SubscriptionResult<subscription_response_types::GetSubscriptionItemPricesResponse>
```

## Internal Architecture

### Data Flow Pattern

```mermaid
graph TD
    A[Client Request] --> B[BillingHandler]
    B --> C[Build Router Data]
    C --> D[Get Connector Integration]
    D --> E[Call Connector API]
    E --> F[Process Response]
    F --> G[Return Result]
    
    H[Merchant Account] --> I[Profile Config]
    I --> J[Billing Processor ID]
    J --> B
    
    K[Connector Config] --> L[Auth Type]
    L --> C
    M[Connector Metadata] --> N[Router Data]
    N --> C
```

### Router Data Construction

The module uses a consistent pattern for building router data that flows through the connector interface:

1. **Authentication**: Uses connector-specific authentication types
2. **Metadata**: Includes connector-specific configuration
3. **Request Transformation**: Converts domain models to connector-specific formats
4. **Response Handling**: Standardized error handling and response processing

### Error Handling

The module implements comprehensive error handling with specific error types for different failure scenarios:

- **MerchantConnectorAccountNotFound**: When billing processor configuration is missing
- **InvalidDataFormat**: For malformed authentication or configuration data
- **IncorrectConnectorNameGiven**: When connector name validation fails
- **ExternalConnectorError**: For API call failures with detailed error information
- **SubscriptionError**: For operation-specific failures

### Connector Interface Abstraction

The billing processor uses a unified connector interface that allows for:

- **Pluggable Connectors**: Easy addition of new billing processors
- **Standardized Operations**: Common API patterns across different connectors
- **Configuration Management**: Centralized connector parameter handling
- **Response Normalization**: Consistent response formats regardless of underlying connector

## Security and Privacy

The module handles sensitive data with appropriate security measures:

- **PII Protection**: Uses `pii::SecretSerdeValue` for sensitive metadata
- **Authentication Management**: Secure storage and retrieval of connector credentials
- **Data Masking**: Proper handling of customer and payment information
- **Connector Isolation**: Separation of data between different billing processors

## References

This implementation is primarily located in:
- `hyperswitch/crates/subscriptions/src/core/billing_processor_handler.rs`

The module integrates with various domain models and API types from the broader Hyperswitch ecosystem, ensuring consistent data structures and error handling across the subscription billing functionality.