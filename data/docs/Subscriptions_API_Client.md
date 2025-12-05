
# Subscriptions API Client

The Subscriptions API Client (`PaymentsApiClient`) provides a comprehensive interface for interacting with the payments microservice to handle subscription-related payment operations. This module serves as the primary gateway for all subscription payment workflows within the Hyperswitch platform.

## Overview

The `PaymentsApiClient` is structured as a stateless utility that handles various payment operations required for subscription management. It provides methods for creating, confirming, updating, and synchronizing payments while abstracting away the complexity of internal API communication and authentication.

## Key Components

### Core Structure

```rust
pub struct PaymentsApiClient;
```

The client is implemented as a struct with no state, providing all functionality through associated methods.

### Error Handling

The module defines comprehensive error handling structures:

```rust
#[derive(Debug, serde::Deserialize)]
pub struct ErrorResponse {
    error: ErrorResponseDetails,
}

#[derive(Debug, serde::Deserialize)]
pub struct ErrorResponseDetails {
    #[serde(rename = "type")]
    error_type: Option<String>,
    code: String,
    message: String,
}
```

These structures parse and standardize error responses from the payments microservice, ensuring consistent error handling across all operations.

## Authentication and Headers

The client implements internal authentication using custom headers:

```rust
fn get_internal_auth_headers(
    state: &SessionState,
    merchant_id: &str,
    profile_id: &str,
) -> Vec<(String, masking::Maskable<String>)>
```

This function generates authentication headers including:
- Internal API key (masked for security)
- Tenant ID
- Merchant ID
- Profile ID

## API Operations

### Payment Creation Methods

#### CIT (Customer Initiated Transaction) Payment
```rust
pub async fn create_cit_payment(
    state: &SessionState,
    request: subscription_types::CreatePaymentsRequestData,
    merchant_id: &str,
    profile_id: &str,
) -> errors::SubscriptionResult<subscription_types::PaymentResponseData>
```

Creates a customer-initiated payment transaction for subscription setup.

#### MIT (Merchant Initiated Transaction) Payment
```rust
pub async fn create_mit_payment(
    state: &SessionState,
    request: subscription_types::CreateMitPaymentRequestData,
    merchant_id: &str,
    profile_id: &str,
) -> errors::SubscriptionResult<subscription_types::PaymentResponseData>
```

Creates a merchant-initiated payment, typically used for recurring subscription charges.

#### Create and Confirm Payment
```rust
pub async fn create_and_confirm_payment(
    state: &SessionState,
    request: subscription_types::CreateAndConfirmPaymentsRequestData,
    merchant_id: &str,
    profile_id: &str,
) -> errors::SubscriptionResult<subscription_types::PaymentResponseData>
```

Combines payment creation and confirmation in a single operation for streamlined processing.

### Payment Management Methods

#### Confirm Payment
```rust
pub async fn confirm_payment(
    state: &SessionState,
    request: subscription_types::ConfirmPaymentsRequestData,
    payment_id: String,
    merchant_id: &str,
    profile_id: &str,
) -> errors::SubscriptionResult<subscription_types::PaymentResponseData>
```

Confirms an existing payment, typically used for 3D Secure verification completion.

#### Update Payment
```rust
pub async fn update_payment(
    state: &SessionState,
    request: subscription_types::CreatePaymentsRequestData,
    payment_id: String,
    merchant_id: &str,
    profile_id: &str,
) -> errors::SubscriptionResult<subscription_types::PaymentResponseData>
```

Updates an existing payment with new parameters or information.

#### Sync Payment
```rust
pub async fn sync_payment(
    state: &SessionState,
    payment_id: String,
    merchant_id: &str,
    profile_id: &str,
) -> errors::SubscriptionResult<subscription_types::PaymentResponseData>
```

Synchronizes payment status with the payment processor, useful for reconciliation.

## Data Flow

```mermaid
graph TD
    A[Subscription Service] --> B[PaymentsApiClient]
    B --> C[Authentication Headers]
    B --> D[Request Builder]
    D --> E[HTTP API Call]
    E --> F[Payments Microservice]
    F --> G[Response Processing]
    G --> H[Success Response]
    G --> I[Error Response]
    H --> J[PaymentResponseData]
    I --> K[ErrorResponse]
    K --> L[ApiErrorResponse]
```

## Implementation Details

### Generic API Call Handler

The core functionality is implemented through the `make_payment_api_call` method, which provides a unified interface for all API operations:

```rust
async fn make_payment_api_call(
    state: &SessionState,
    method: services::Method,
    url: String,
    request_body: Option<common_utils::request::RequestContent>,
    operation_name: &str,
    merchant_id: &str,
    profile_id: &str,
) -> errors::SubscriptionResult<subscription_types::PaymentResponseData>
```

This generic handler:
- Constructs HTTP requests with proper authentication
- Handles both request bodies for POST operations and empty requests for GET operations
- Manages response parsing for both success and error cases
- Provides consistent error context for debugging

### URL Construction

All API endpoints are constructed using the base URL from configuration:
```rust
let base_url = &state.conf.internal_services.payments_base_url;
let url = format!("{}/payments", base_url);
```

This ensures centralized URL management and easy environment switching.

## Error Handling Strategy

The client implements a comprehensive error handling strategy:
1. **Structured Error Parsing**: All error responses are parsed into structured `ErrorResponse` objects
2. **Context Preservation**: Each error includes operation context for debugging
3. **Connector Error Mapping**: External service errors are mapped to internal error types
4. **Status Code Propagation**: HTTP status codes are preserved for proper response handling

## Usage Pattern

The typical usage pattern involves:
1. Obtaining the session state containing configuration
2. Providing merchant and profile identifiers
3. Constructing the appropriate request object
4. Calling the relevant API method
5. Handling the result or error appropriately

## Reference Implementation

This module is located in `hyperswitch/crates/subscriptions/src/core/payments_api_client.rs` and serves as the foundational client for all subscription payment operations within the Hyperswitch platform.