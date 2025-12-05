
# Database Models (Diesel)

## Overview

The Database Models module provides comprehensive Diesel ORM mappings for the HyperSwitch payment processing system. This module defines the data structures and relationships for all core entities including payments, authentication, merchant configurations, and various auxiliary data structures.

## Core Architecture

The module is organized into several key areas:

- **Core Payment Entities**: Payment intents, attempts, methods, and related structures
- **Configuration Models**: Merchant settings, connectors, and routing configurations  
- **Authentication & Security**: API keys, authorizations, and fraud detection
- **Auxiliary Data**: Address management, metadata, and link handling

## Key Data Relationships

```mermaid
erDiagram
    PaymentIntent ||--o{ PaymentAttempt : attempts
    PaymentAttempt ||--|| PaymentMethod : method
    MerchantAccount ||--o{ MerchantConnectorAccount : connectors
    MerchantAccount ||--o{ ApiKey : keys
    PaymentAttempt ||--o{ FraudCheck : checks
    GenericLink ||--|| PaymentMethodCollectLink : link_types
```

## Core Models

### Payment Intent (`payment_intent.rs`)

The central entity representing a payment transaction:

```rust
pub struct PaymentIntent {
    pub merchant_id: MerchantId,
    pub status: IntentStatus,
    pub amount: MinorUnit,
    pub currency: Currency,
    pub amount_captured: Option<MinorUnit>,
    pub customer_id: Option<GlobalCustomerId>,
    // ... additional fields
}
```

**Key Features**:
- Supports both v1 and v2 schemas through feature flags
- Handles multiple payment attempts per intent
- Tracks authorization counts and incremental authorizations
- Manages tax calculations and surcharges
- Supports split payments and routing algorithms

### Payment Attempt (`payment_attempt.rs`)

Represents individual payment processing attempts:

```rust
pub struct PaymentAttempt {
    pub payment_id: GlobalPaymentId,
    pub attempt_id: GlobalAttemptId,
    pub status: AttemptStatus,
    pub connector: Option<String>,
    pub authentication_type: AuthenticationType,
    pub payment_method_id: Option<GlobalPaymentMethodId>,
    // ... extensive fields for payment processing
}
```

**Key Features**:
- Tracks connector-specific transaction IDs
- Handles 3DS authentication flows
- Manages incremental authorizations
- Supports multiple capture methods
- Tracks routing decisions and fees

### Payment Method (`payment_method.rs`)

Manages customer payment methods:

```rust
pub struct PaymentMethod {
    pub customer_id: GlobalCustomerId,
    pub payment_method_type_v2: Option<PaymentMethod>,
    pub payment_method_data: Option<Encryption>,
    pub status: PaymentMethodStatus,
    pub connector_mandate_details: Option<CommonMandateReference>,
    // ... additional fields
}
```

**Key Features**:
- Encrypted payment method storage
- Network token support
- Mandate management
- Cross-connector token references

## Configuration Models

### Merchant Connector Account (`merchant_connector_account.rs`)

Configurations for payment processor connections:

```rust
pub struct MerchantConnectorAccount {
    pub merchant_id: MerchantId,
    pub connector_name: Connector,
    pub connector_account_details: Encryption,
    pub payment_methods_enabled: Option<Vec<PaymentMethodsEnabled>>,
    pub frm_config: Option<Vec<SecretSerdeValue>>,
    // ... configuration fields
}
```

**Key Features**:
- Encrypted credential storage
- Payment method enablement
- Fraud detection configuration
- Revenue recovery settings

### API Keys (`api_keys.rs`)

Authentication management:

```rust
pub struct ApiKey {
    pub key_id: ApiKeyId,
    pub merchant_id: MerchantId,
    pub name: String,
    pub hashed_api_key: HashedApiKey,
    pub expires_at: Option<PrimitiveDateTime>,
    // ... additional fields
}
```

**Key Features**:
- Secure key hashing
- Expiration tracking
- Usage monitoring
- Merchant-scoped access

## Auxiliary Models

### Generic Links (`generic_link.rs`)

Handles various link types for payment flows:

```rust
pub struct GenericLink {
    pub link_id: String,
    pub link_type: GenericLinkType,
    pub link_status: GenericLinkStatus,
    pub url: Secret<String>,
    pub expiry: PrimitiveDateTime,
    // ... link-specific data
}
```

**Supported Link Types**:
- Payment method collection
- Payout links
- Customer-facing payment flows

### Dynamic Routing Stats (`dynamic_routing_stats.rs`)

Tracks routing decision performance:

```rust
pub struct DynamicRoutingStats {
    pub payment_id: PaymentId,
    pub attempt_id: String,
    pub success_based_routing_connector: String,
    pub conclusive_classification: SuccessBasedRoutingConclusiveState,
    // ... routing metrics
}
```

### Fraud Check (`fraud_check.rs`)

Manages fraud detection workflows:

```rust
pub struct FraudCheck {
    pub frm_id: String,
    pub payment_id: PaymentId,
    pub frm_name: String,
    pub frm_status: FraudCheckStatus,
    pub frm_score: Option<i32>,
    // ... fraud detection data
}
```

## Enumerations (`enums.rs`)

Centralized type definitions for:

- Payment statuses and types
- Connector configurations
- Routing algorithms
- Authentication methods
- Tax and currency codes

## Data Flow Patterns

### Payment Processing Flow

1. **Intent Creation**: Initialize `PaymentIntent` with amount, currency, and metadata
2. **Attempt Execution**: Create `PaymentAttempt` with connector selection
3. **Method Selection**: Retrieve/validate `PaymentMethod` for customer
4. **Processing**: Update attempt status based on connector response
5. **Completion**: Finalize intent status and capture funds

### Configuration Management

1. **Merchant Setup**: Create `MerchantConnectorAccount` for each processor
2. **Key Generation**: Generate `ApiKey` for API access
3. **Routing Configure**: Set up dynamic routing algorithms
4. **Fraud Setup**: Configure fraud detection rules

## Version Compatibility

The module supports both v1 and v2 schemas through feature flags:

- **v1**: Legacy schema with string-based IDs
- **v2**: Global ID system with enhanced relationships

## Security Features

- **Encryption**: Sensitive data encrypted at rest
- **Hashing**: API keys and tokens securely hashed
- **PII Protection**: Personal information masked in logs
- **Audit Trail**: All changes tracked with user attribution

## References

- Core Payment Intent: [payment_intent.rs](hyperswitch/crates/diesel_models/src/payment_intent.rs)
- Payment Attempts: [payment_attempt.rs](hyperswitch/crates/diesel_models/src/payment_attempt.rs)
- Payment Methods: [payment_method.rs](hyperswitch/crates/diesel_models/src/payment_method.rs)
- Merchant Connectors: [merchant_connector_account.rs](hyperswitch/crates/diesel_models/src/merchant_connector_account.rs)
- API Authentication: [api_keys.rs](hyperswitch/crates/diesel_models/src/api_keys.rs)
- Type Definitions: [enums.rs](hyperswitch/crates/diesel_models/src/enums.rs)