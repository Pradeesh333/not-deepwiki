
# API Models and Contracts Documentation

## Overview

The API Models and Contracts module defines the data structures for API requests and responses, covering merchant accounts, payment methods, analytics, and other core entities for the Hyperswitch payment platform. This module serves as the foundation for all API communication, providing type-safe structures that ensure data validation and serialization.

## Module Structure

The module is organized into several key areas:

### Core Payment Models (`payments.rs`)

The payment models form the backbone of the API, handling all payment-related operations including:

**Payment Intent Operations:**
```rust
pub struct PaymentsCreateIntentRequest {
    pub amount_details: AmountDetails,
    pub merchant_reference_id: Option<id_type::PaymentReferenceId>,
    pub routing_algorithm_id: Option<id_type::RoutingId>,
    pub capture_method: Option<api_enums::CaptureMethod>,
    // ... additional fields
}
```

**Key Payment Methods:**
- **Card Payments**: `Card` struct with card number, expiry, CVC, and holder details
- **Wallet Payments**: Support for Apple Pay, Google Pay, Samsung Pay, and other digital wallets
- **Bank Transfers**: ACH, SEPA, BACS, and other bank transfer methods
- **Pay Later**: Klarna, Affirm, Afterpay, and other installment payment options
- **Real-time Payments**: FPS, DuitNow, PromptPay, VietQR
- **Vouchers**: Boleto, OXXO, and other cash-based payment methods

**Amount Handling:**
```rust
pub struct AmountDetails {
    pub order_amount: Amount,
    pub currency: common_enums::Currency,
    pub shipping_cost: Option<MinorUnit>,
    pub order_tax_amount: Option<MinorUnit>,
    pub surcharge_amount: Option<MinorUnit>,
}
```

### Analytics Models (`analytics/`)

The analytics module provides structures for monitoring and analyzing payment performance:

**API Event Tracking:**
```rust
pub struct ApiLogsRequest {
    #[serde(flatten)]
    pub query_param: QueryType,
}

pub enum QueryType {
    Payment { payment_id: PaymentId },
    Refund { payment_id: PaymentId, refund_id: String },
    Dispute { payment_id: PaymentId, dispute_id: String },
}
```

**Metrics Collection:**
- **Latency**: Response time measurement
- **API Count**: Request/Response tracking
- **Status Code Count**: Success/failure rate monitoring

### API Key Management (`api_keys.rs`)

Secure authentication management with comprehensive key lifecycle operations:

**Key Creation:**
```rust
pub struct CreateApiKeyRequest {
    pub name: String,
    pub description: Option<String>,
    pub expiration: ApiKeyExpiration,
}

pub struct CreateApiKeyResponse {
    pub key_id: ApiKeyId,
    pub merchant_id: MerchantId,
    pub api_key: StrongSecret<String>,
    pub created: PrimitiveDateTime,
    pub expiration: ApiKeyExpiration,
}
```

**Expiration Handling:**
- Support for time-based expiration
- "never" expiration option for development keys
- Automatic key rotation recommendations

### Event System (`events/`)

Comprehensive event tracking for audit trails and monitoring:

**Payment Events:**
- Payment intent creation, confirmation, and completion
- Payment attempts and captures
- External authentication events
- Manual review events

**Event Types:**
```rust
pub enum ApiEventsType {
    Payment { payment_id: PaymentId },
    PaymentMethod { 
        payment_method_id: String,
        payment_method: Option<PaymentMethod>,
        payment_method_type: Option<PaymentMethodType> 
    },
    Events { merchant_id: MerchantId },
}
```

### Webhook Management (`webhook_events.rs`)

Robust webhook delivery system with retry mechanisms:

**Event Filtering:**
```rust
pub struct EventListConstraints {
    pub created_after: Option<PrimitiveDateTime>,
    pub created_before: Option<PrimitiveDateTime>,
    pub object_id: Option<String>,
    pub event_classes: Option<HashSet<EventClass>>,
    pub event_types: Option<HashSet<EventType>>,
    pub is_delivered: Option<bool>,
}
```

**Delivery Monitoring:**
- Automatic retry on failure
- Delivery attempt tracking
- Response body and headers logging
- Success/failure status tracking

### Enums and Types (`enums.rs`)

Centralized enumeration definitions for consistency across the platform:

**Payment Method Types:**
```rust
pub enum PaymentMethod {
    Card,
    Wallet,
    PayLater,
    BankRedirect,
    BankDebit,
    BankTransfer,
    RealTimePayment,
    Crypto,
    Upi,
    Voucher,
    GiftCard,
}
```

**Connector Types:**
- Payment processors (Stripe, Adyen, PayPal, etc.)
- Tax connectors (Taxjar)
- FRM connectors (Signifyd, Riskified)
- Billing connectors (Chargebee, Recurly)

## Key Features

### Type Safety and Validation

All structs implement comprehensive validation traits:
- **Field validation** with custom error messages
- **Data type validation** for amounts, currencies, and IDs
- **Enum validation** for controlled vocabularies
- **Secret handling** for sensitive data using masking

### Version Support

The module supports multiple API versions:
- **V1**: Legacy API structures
- **V2**: Enhanced API with improved data structures
- Feature flags for conditional compilation

### Serialization

Advanced serialization capabilities:
- **Custom serde implementations** for complex data types
- **Backward compatibility** for API evolution
- **Polymorphic schemas** for flexible data structures
- **Smithy model generation** for API documentation

## Data Flow Architecture

```mermaid
graph TD
    A[Client Request] --> B[API Models Layer]
    B --> C[Validation]
    C --> D[Business Logic]
    D --> E[Database/External APIs]
    E --> F[Response Processing]
    F --> G[API Models Response]
    G --> H[Client Response]
    
    I[Analytics Collection] --> J[Event Tracking]
    B --> I
    J --> K[Metrics Storage]
    
    L[Webhook System] --> M[Event Queuing]
    D --> L
    M --> N[External Webhooks]
```

## Security Considerations

### Data Protection

- **Secret masking** for sensitive fields like card numbers and API keys
- **PII protection** for personal information
- **Encryption support** for data at rest

### Authentication

- **API key management** with expiration policies
- **Role-based access control** through permissions
- **Audit logging** for all operations

## Best Practices

### Error Handling

```rust
pub fn validate_field_and_get<Request>(
    &self,
    request: &Request,
) -> common_utils::errors::CustomResult<Self, ValidationError>
where
    Self: Sized,
{
    // Custom validation logic
}
```

### Metadata Handling

Flexible metadata storage for extensibility:
```rust
pub struct PaymentsRequest {
    pub metadata: Option<pii::SecretSerdeValue>,
    pub connector_metadata: Option<ConnectorMetadata>,
    pub feature_metadata: Option<FeatureMetadata>,
}
```

## References

- **Payment Models**: `hyperswitch/crates/api_models/src/payments.rs`
- **API Keys**: `hyperswitch/crates/api_models/src/api_keys.rs`
- **Analytics**: `hyperswitch/crates/api_models/src/analytics/api_event.rs`
- **Events**: `hyperswitch/crates/api_models/src/events/payment.rs`
- **Webhooks**: `hyperswitch/crates/api_models/src/webhook_events.rs`
- **Enums**: `hyperswitch/crates/api_models/src/enums.rs`

This comprehensive API models and contracts system provides a robust foundation for the Hyperswitch payment platform, ensuring type safety, security, and extensibility while maintaining backward compatibility and supporting multiple API versions.