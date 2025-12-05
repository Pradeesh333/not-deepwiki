
# Router Domain Models

The Router Domain Models module contains the core domain entities that represent the fundamental data structures used throughout the Hyperswitch router system. These models provide the foundation for handling payments, addresses, events, merchant configurations, and other business-critical data.

## Overview

This module defines essential domain models with built-in encryption, conversion capabilities, and data validation. The models are designed to work with the router's type system and provide seamless integration with database operations through async trait implementations.

## Core Components

### Address Management

The address module provides comprehensive address handling capabilities with encryption for sensitive data:

```rust
pub struct Address {
    pub address_id: String,
    pub city: Option<String>,
    pub country: Option<enums::CountryAlpha2>,
    #[encrypt]
    pub line1: Option<Encryptable<Secret<String>>>,
    #[encrypt]
    pub line2: Option<Encryptable<Secret<String>>>,
    #[encrypt]
    pub line3: Option<Encryptable<Secret<String>>>,
    #[encrypt]
    pub state: Option<Encryptable<Secret<String>>>,
    #[encrypt]
    pub zip: Option<Encryptable<Secret<String>>>,
    #[encrypt]
    pub first_name: Option<Encryptable<Secret<String>>>,
    #[encrypt]
    pub last_name: Option<Encryptable<Secret<String>>>,
    #[encrypt]
    pub phone_number: Option<Encryptable<Secret<String>>>,
    pub country_code: Option<String>,
    pub merchant_id: id_type::MerchantId,
    #[encrypt]
    pub email: Option<Encryptable<Secret<String, pii::EmailStrategy>>>,
    // ... additional fields
}
```

The address system supports multiple contexts:
- **PaymentAddress**: Addresses associated with specific payments
- **CustomerAddress**: Addresses linked to customer accounts
- **AddressUpdate**: Structured updates for address modifications

All sensitive fields (PII) are automatically encrypted using the `#[encrypt]` attribute, ensuring compliance with data protection requirements.

### Event System

The event domain model handles webhook events and delivery tracking:

```rust
pub struct Event {
    pub event_id: String,
    pub event_type: EventType,
    pub event_class: EventClass,
    pub is_webhook_notified: bool,
    pub primary_object_id: String,
    pub primary_object_type: EventObjectType,
    pub created_at: time::PrimitiveDateTime,
    pub merchant_id: Option<common_utils::id_type::MerchantId>,
    pub business_profile_id: Option<common_utils::id_type::ProfileId>,
    #[encrypt]
    pub request: Option<Encryptable<Secret<String>>>,
    #[encrypt]
    pub response: Option<Encryptable<Secret<String>>>,
    pub delivery_attempt: Option<WebhookDeliveryAttempt>,
    // ... additional fields
}
```

Features include:
- Webhook delivery tracking
- Encrypted request/response payload storage
- Idempotency support through `idempotent_event_id`
- Retry mechanism support with `initial_attempt_id`

### Payment Methods

The payment domain provides extensive support for various payment methods and tokenization strategies:

```rust
// Re-exported payment method data types
pub use hyperswitch_domain_models::payment_method_data::{
    Card, ApplePayPaymentMethod, GooglePayPaymentMethodInfo,
    BankDebitData, BankRedirectData, BankTransferData,
    CryptoData, WalletData, UpiData, // ... and many more
};
```

This includes support for:
- Traditional card payments with tokenization
- Digital wallets (Apple Pay, Google Pay, Samsung Pay)
- Bank transfers and redirects
- Alternative payment methods (Boleto, GCash, Alipay, etc.)
- Cryptocurrency payments
- Real-time payment systems

### Merchant Connector Accounts

Merchant connector accounts are re-exported from the domain models, providing the interface for managing payment processor connections and configurations.

### Type System and Conversions

The types module provides essential conversion utilities and state management:

```rust
pub struct ConnectorConversionHandler;

impl ConnectorConversionHandler {
    fn get_connector_enum_by_name(
        &self,
        connector: &str,
    ) -> CustomResult<ConnectorEnum, ApiErrorResponse>
}
```

Key features:
- **Key Management**: Integration with key management services for encryption/decryption operations
- **State Conversion**: Automatic conversion between different state representations
- **Connector Handling**: Dynamic connector enumeration and resolution
- **Multi-tenancy Support**: Tenant-aware key management and state handling

## Data Flow Architecture

```mermaid
graph TB
    subgraph "Router Domain Models"
        A[Address] --> B[PaymentAddress]
        A --> C[CustomerAddress]
        D[Event] --> E[EventUpdate]
        F[PaymentMethods] --> G[Card/Wallet/Bank/etc.]
        H[MerchantConnectorAccount] --> I[Connector Configs]
    end
    
    subgraph "Conversion Layer"
        J[Conversion Trait] --> K[To/From Diesel Models]
        J --> L[Encryption/Decryption]
        J --> M[New Type Construction]
    end
    
    subgraph "External Systems"
        N[Database Layer] --> O[Diesel Models]
        P[Key Manager] --> Q[Encryption Service]
        R[Payment Processors] --> S[Connector APIs]
    end
    
    A --> J
    D --> J
    F --> J
    H --> J
    
    K --> N
    L --> P
    I --> R
```

## Security and Encryption

The domain models implement comprehensive security measures:

1. **Field-Level Encryption**: Sensitive fields are marked with `#[encrypt]` attribute
2. **PII Protection**: Personal data is encrypted using specialized strategies (e.g., `pii::EmailStrategy`)
3. **Key Management**: Integration with enterprise key management services
4. **Secure Conversion**: All data conversions maintain encryption integrity

## Conversion Patterns

All major domain models implement the `Conversion` trait, providing:

```rust
#[async_trait]
pub trait Conversion {
    type DstType;
    type NewDstType;
    
    async fn convert(self) -> CustomResult<Self::DstType, ValidationError>;
    async fn convert_back(...) -> CustomResult<Self, ValidationError>;
    async fn construct_new(self) -> CustomResult<Self::NewDstType, ValidationError>;
}
```

This pattern enables:
- Seamless database persistence and retrieval
- Encrypted data handling
- Type-safe conversions between model representations
- Batch operations support

## Feature Flags

The module supports conditional compilation based on features:
- `v1`/`v2`: API version-specific implementations
- `olap`: Analytics and reporting features
- `km_forward_x_request_id`: Request ID forwarding to key manager
- `keymanager_mtls`: Mutual TLS for key manager communication

## References

- [address.rs](hyperswitch/crates/router/src/types/domain/address.rs) - Address management and encryption
- [event.rs](hyperswitch/crates/router/src/types/domain/event.rs) - Event tracking and webhook management
- [payments.rs](hyperswitch/crates/router/src/types/domain/payments.rs) - Payment method definitions
- [types.rs](hyperswitch/crates/router/src/types/domain/types.rs) - Type conversions and key management
- [domain.rs](hyperswitch/crates/router/src/types/domain.rs) - Module organization and exports