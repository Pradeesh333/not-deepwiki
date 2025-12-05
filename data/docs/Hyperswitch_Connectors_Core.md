
# Hyperswitch Connectors (Core)

## Overview

The Hyperswitch Connectors (Core) module serves as the central hub for payment processing connector integrations within the Hyperswitch payment orchestration platform. This module provides a unified interface for communicating with various payment processors, gateways, and financial service providers, abstracting away the complexities of individual connector implementations while maintaining a consistent API surface.

## Architecture

### Core Components

The module consists of several key architectural components:

```mermaid
graph TB
    A[Hyperswitch Router] --> B[Connectors Core Module]
    B --> C[Connector Interface Layer]
    C --> D[Individual Connectors]
    D --> E[Stripe]
    D --> F[Adyen]
    D --> G[ACI]
    D --> H[Others...]
    
    B --> I[Common Types & Constants]
    B --> J[Default Implementations]
    B --> K[Utilities & Helpers]
    
    subgraph "Connector Flow"
        L[Request] --> M[Transformer]
        M --> N[API Call]
        N --> O[Response]
        O --> P[Transformer]
        P --> Q[Router Data]
    end
```

## Key Features

### 1. **Connector Abstraction Layer**

The module implements a common set of traits that all connectors must implement:

- **Payment Operations**: Authorization, Capture, Void, Sync, Refund processing
- **Authentication**: Token management and validation
- **Mandate Handling**: Setup and management of recurring payments
- **Webhook Processing**: Incoming webhook validation and routing
- **File Operations**: Upload and retrieve supporting documents

### 2. **Unified Request/Response Handling**

All connector implementations follow a consistent pattern:

```rust
// Request flow example
impl ConnectorIntegration<Authorize, PaymentsAuthorizeData, PaymentsResponseData> for Stripe {
    fn build_request(&self, req: &PaymentsAuthorizeRouterData, connectors: &Connectors) 
        -> CustomResult<Option<Request>, ConnectorError> {
        // Build HTTP request with headers, URL, and body
    }
    
    fn handle_response(&self, data: &PaymentsAuthorizeRouterData, res: Response) 
        -> CustomResult<PaymentsAuthorizeRouterData, ConnectorError> {
        // Parse and transform connector response
    }
}
```

### 3. **Type Safety and Error Handling**

The module provides robust error handling through the `ConnectorError` enum and ensures type safety with Rust's type system. Each connector operation returns a `CustomResult<ResponseType, ConnectorError>`.

## Connector Implementation Pattern

Each connector follows a standardized structure:

```
connector-name/
├── transformers.rs          # Data transformation logic
├── types.rs                 # Connector-specific types  
├── mod.rs                   # Main connector implementation
└── [additional_modules]     # Specialized functionality
```

### Example: Stripe Structure

The Stripe connector demonstrates the implementation pattern:

```rust
#[derive(Clone)]
pub struct Stripe {
    amount_converter: &'static (dyn AmountConvertor<Output = MinorUnit> + Sync),
    amount_converter_webhooks: &'static (dyn AmountConvertor<Output = StringMinorUnit> + Sync),
}

impl ConnectorIntegration<Authorize, PaymentsAuthorizeData, PaymentsResponseData> for Stripe {
    // Implementation details for payment authorization
}
```

## Common Capabilities

### Supported Payment Methods

Connectors support various payment methods including:
- Credit/Debit Cards
- Digital Wallets (Apple Pay, Google Pay, etc.)
- Bank Transfers and ACH
- Buy Now Pay Later (BNPL) services
- Cryptocurrency payments
- Voucher and gift cards

### Payment Operations

The core supports the complete payment lifecycle:

1. **Authorization**: Initial payment authorization and card validation
2. **Capture**: Post-authorization fund capture
3. **Void/Cancellation**: Reversing pending authorizations
4. **Refunds**: Processing refunds and credit notes
5. **Synchronization**: Status synchronization via webhooks or polling
6. **Mandate Management**: Handling recurring payment mandates

### Advanced Features

- **Multi-currency Support**: Automatic currency conversion using amount converters
- **Environment Configuration**: Separate test/production endpoint handling
- **Rate Limiting**: Built-in rate limiting for connector APIs
- **Idempotency**: Support for idempotent request handling
- **Webhook Verification**: Cryptographic webhook signature validation

## Configuration

### Connector Metadata

Connectors are configured through the `Connectors` struct:

```rust
pub struct Connectors {
    pub stripe: StripeConfig,
    pub adyen: AdyenConfig,
    // ... other connector configs
}
```

### Authentication Methods

Multiple authentication patterns are supported:
- API Key authentication
- HMAC signature authentication  
- OAuth 2.0 token-based authentication
- Certificate-based authentication

## Error Handling

The module provides comprehensive error handling:

```rust
pub enum ConnectorError {
    ValidationError,
    AuthenticationError,
    NetworkError,
    ResponseParsingError,
    ConnectorSpecificError,
    // ... more error variants
}
```

Key error scenarios handled:
- Invalid payment requests
- Authentication failures
- Network timeouts and retries
- Connector-specific error codes and messages
- Unsupported operations

## Extensibility

The module is designed for easy extension:

1. **Adding New Connectors**: Implement the required traits and follow the established patterns
2. **Custom Transformers**: Create domain-specific data transformers
3. **Middleware**: Add custom authentication or validation logic
4. **Validations**: Implement connector-specific payment method validations

## Integration Examples

### Payment Authorization

```rust
let router_data = PaymentsAuthorizeRouterData {
    request: payment_request,
    // ... other fields
};

let response = stripe
    .authorize(&router_data, &connectors)
    .await?;

match response {
    Ok(data) => handle_success(data),
    Err(error) => handle_error(error),
}
```

### Webhook Processing

```rust
impl IncomingWebhook for Stripe {
    fn get_webhook_source_verification_signature(
        &self,
        request: &IncomingWebhookRequestDetails<'_>
    ) -> CustomResult<Vec<u8>, ConnectorError> {
        // Extract and validate webhook signature
    }
    
    fn get_webhook_event_type(
        &self,
        request: &IncomingWebhookRequestDetails<'_>
    ) -> CustomResult<IncomingWebhookEvent, ConnectorError> {
        // Parse webhook event type
    }
}
```

## Constants and Utilities

The module provides shared constants for:

- HTTP headers (`AUTHORIZATION`, `CONTENT_TYPE`, etc.)
- Common error messages
- API versions
- Supported currencies and payment methods
- Connector-specific configurations

## References

- **Main module interface**: [`hyperswitch/crates/hyperswitch_connectors/src/lib.rs`](hyperswitch/crates/hyperswitch_connectors/src/lib.rs)
- **Common constants**: [`hyperswitch/crates/hyperswitch_connectors/src/constants.rs`](hyperswitch/crates/hyperswitch_connectors/src/constants.rs)
- **Default implementations**: [`hyperswitch/crates/hyperswitch_connectors/src/default_implementations.rs`](hyperswitch/crates/hyperswitch_connectors/src/default_implementations.rs)
- **Stripe connector**: [`hyperswitch/crates/hyperswitch_connectors/src/connectors/stripe.rs`](hyperswitch/crates/hyperswitch_connectors/src/connectors/stripe.rs)
- **Adyen connector**: [`hyperswitch/crates/hyperswitch_connectors/src/connectors/adyen.rs`](hyperswitch/crates/hyperswitch_connectors/src/connectors/adyen.rs)
- **Connector template**: [`hyperswitch/connector-template/mod.rs`](hyperswitch/connector-template/mod.rs)