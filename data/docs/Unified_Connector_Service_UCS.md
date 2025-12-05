
# Unified Connector Service (UCS)

The Unified Connector Service (UCS) is a centralized service abstraction layer that provides a uniform interface for interacting with various payment connectors. It handles request routing, transformation, and response processing, enabling seamless integration with multiple payment providers while maintaining consistency across the system.

## Overview

UCS serves as the primary gateway for payment operations, providing:

- **Unified Interface**: Single point of interaction for all payment connectors
- **Request Routing**: Intelligent routing to appropriate connector based on configuration
- **Data Transformation**: Standardized conversion between internal and external formats
- **Execution Modes**: Support for direct, unified, and shadow execution paths
- **Rollout Management**: Gradual deployment and testing of new connector integrations

## Core Architecture

```mermaid
graph TB
    subgraph "UCS Layer"
        A[Router Request] --> B{Execution Path Decision}
        B -->|Direct| C[Direct Connector]
        B -->|Unified| D[UCS Gateway]
        B -->|Shadow| E[Shadow Mode]
        
        D --> F[Payment Service]
        D --> G[Refund Service]
        D --> H[Webhook Service]
    end
    
    subgraph "External Services"
        F --> I[Payment Connectors]
        G --> I
        H --> I
        C --> I
        E --> I
    end
    
    subgraph "Support Services"
        J[Auth Service] --> D
        K[Logging Service] --> D
        L[Config Service] --> B
    end
```

## Key Components

### 1. Execution Path Management

The service uses intelligent routing to determine execution paths:

- **Direct Path**: Direct communication with payment connectors
- **Unified Path**: Routing via UCS gateway for unified processing
- **Shadow Path**: Parallel execution for comparison and testing

### 2. Payment Method Support

UCS supports comprehensive payment method types:

```rust
// Payment method transformation example
pub fn build_unified_connector_service_payment_method(
    payment_method_data: PaymentMethodData,
    payment_method_type: Option<PaymentMethodType>,
) -> CustomResult<PaymentMethod, UnifiedConnectorServiceError> {
    match payment_method_data {
        PaymentMethodData::Card(card) => { /* Card handling */ }
        PaymentMethodData::Upi(upi_data) => { /* UPI handling */ }
        PaymentMethodData::BankRedirect(data) => { /* Bank redirect handling */ }
        PaymentMethodData::Wallet(data) => { /* Wallet handling */ }
        PaymentMethodData::Crypto(data) => { /* Cryptocurrency handling */ }
        _ => { /* Error handling for unsupported methods */ }
    }
}
```

### 3. Authentication Management

UCS handles multiple authentication typess:

- **Signature Key**: HMAC-based authentication
- **Body Key**: Request body signing
- **Header Key**: Header-based authentication
- **Currency Auth**: Currency-specific authentication
- **Multi Auth**: Multiple authentication methods

### 4. Webhook Processing

Transforms incoming webhooks from various connectors:

```rust
pub async fn call_unified_connector_service_for_webhook(
    state: &SessionState,
    platform: &Platform,
    connector_name: &str,
    body: &actix_web::web::Bytes,
    request_details: &IncomingWebhookRequestDetails,
    merchant_connector_account: Option<&MerchantConnectorAccount>,
) -> RouterResult<(IncomingWebhookEvent, bool, WebhookTransformData)>
```

## Configuration and Rollout

### Rollout Management

UCS supports sophisticated rollout strategies:

- **Percentage-based Rollouts**: Gradual traffic shifting
- **Shadow Testing**: Safe testing without affecting production
- **Connector-specific Configuration**: Per-connector rollout settings
- **Payment Method Filtering**: Targeted rollouts by payment method

### Configuration Keys

Rollout configurations use hierarchical keys:
- Format: `UCS_merchant_connector_paymentmethod_flow`
- Example: `UCS_merchant123_stripe_card_Authorize`
- Shadow variant: `UCS_merchant123_stripe_card_Authorize_shadow`

## Data Flow

### Request Processing

1. **Path Decision**: Determine execution path based on availability and configuration
2. **Transform**: Convert internal request to UCS-compatible format
3. **Route**: Send to appropriate service (Direct/UCS/Shadow)
4. **Process**: Handle authentication, retries, and error handling
5. **Response**: Transform response back to internal format

### Response Handling

- **Success Responses**: Standardized success response format
- **Error Responses**: Unified error handling and reporting
- **Metadata Extraction**: Preserve connector-specific information
- **Status Mapping**: Connector-agnostic status codes

## Specialized Features

### 1. Access Token Management

Handles OAuth-style token flows:

```rust
pub async fn get_access_token_from_ucs_response(
    session_state: &SessionState,
    platform: &Platform,
    connector_name: &str,
    merchant_connector_id: Option<&MerchantConnectorAccountId>,
    creds_identifier: Option<String>,
    ucs_state: Option<&ConnectorState>,
) -> Option<AccessToken>
```

### 2. External Vault Integration

Supports external vault connectors like VGS:

```rust
#[cfg(feature = "v2")]
pub fn build_unified_connector_service_external_vault_proxy_metadata(
    external_vault_merchant_connector_account: MerchantConnectorAccountTypeDetails,
) -> CustomResult<String, UnifiedConnectorServiceError>
```

### 3. Comparison Service

Shadow mode comparison for validation:

```rust
pub async fn serialize_router_data_and_send_to_comparison_service<F, RouterDReq, RouterDResp>(
    state: &SessionState,
    hyperswitch_router_data: RouterData<F, RouterDReq, RouterDResp>,
    unified_connector_service_router_data: RouterData<F, RouterDReq, RouterDResp>,
) -> RouterResult<()>
```

## Error Handling

UCS provides comprehensive error handling:

- **Standardized Error Format**: Consistent error structure across connectors
- **Grpc Error Mapping**: Translation of gRPC errors to domain errors
- **Retry Logic**: Built-in retry mechanisms for transient failures
- **Circuit Breaking**: Protection against cascading failures

## Logging and Monitoring

### Comprehensive Logging

The `ucs_logging_wrapper` provides detailed logging for all operations:

- Request/Response logging
- Performance metrics
- Error tracking
- External latency measurement

### Metrics Collection

- Connector call counts
- Error response tracking
- External latency measurement
- Shadow mode comparison metrics

## Usage Examples

### Payment Authorization

```rust
pub async fn call_unified_connector_service_for_payment_authorize(
    state: &SessionState,
    platform: &Platform,
    router_data: RouterData<Authorize, PaymentsAuthorizeData, PaymentsResponseData>,
    // ... other parameters
) -> RouterResult<UcsAuthorizeResponseData>
```

### Refund Processing

```rust
pub async fn call_unified_connector_service_for_refund_execute(
    state: &SessionState,
    platform: &Platform,
    router_data: RouterData<refunds::Execute, RefundsData, RefundsResponseData>,
    execution_mode: ExecutionMode,
    merchant_connector_account: MerchantConnectorAccountType,
) -> RouterResult<RouterData<refunds::Execute, RefundsData, RefundsResponseData>>
```

## References

- Core implementation: `hyperswitch/crates/router/src/core/unified_connector_service.rs`
- Data transformers: `hyperswitch/crates/router/src/core/unified_connector_service/transformers.rs`

The UCS module provides a robust, scalable foundation for payment processing with modern features like shadow testing, gradual rollouts, and comprehensive monitoring capabilities.