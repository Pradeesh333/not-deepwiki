
# HyperSwitch Domain Models

## Overview

The HyperSwitch Domain Models module serves as the foundational layer for defining core business entities and data structures used throughout the Hyperswitch payment processing system. This module provides type-safe representations of payment flows, methods, configurations, and error handling mechanisms.

## Architecture

```mermaid
graph TB
    A[Domain Models] --> B[Payment Models]
    A --> C[Payment Methods]
    A --> D[Network Tokenization]
    A --> E[Error Handling]
    A --> F[Extensions & Traits]
    
    B --> B1[PaymentIntent]
    B --> B2[PaymentAttempt]
    B --> B3[SplitPayments]
    
    C --> C1[PaymentMethod]
    C --> C2[PaymentMethodSession]
    C --> C3[vault操作]
    
    E --> E1[ApiErrorResponse]
    E --> E2[Custom Error Types]
    
    F --> F1[Conversion Traits]
    F --> F2[Option Extensions]
    F --> F3[Type Conversions]
```

## Core Components

### 1. Payment Models

#### PaymentIntent
Represents a payment transaction's intent and contains:

- **Amount Details**: Order amount, currency, shipping costs, tax details
- **Customer Information**: ID, name, email, phone, address details
- **Configuration**: Capture method, authentication type, return URL
- **Metadata**: Statement descriptors, order details, feature metadata
- **Status Tracking**: Current status, attempt count, active attempt ID

```rust
// Key fields from payment_intent.rs
pub struct PaymentIntent {
    pub merchant_id: id_type::MerchantId,
    pub amount_details: AmountDetails,
    pub status: common_enums::IntentStatus,
    pub customer_id: Option<id_type::CustomerId>,
    pub payment_link_id: Option<String>,
    // ... additional fields
}
```

#### PaymentAttempt
Represents individual attempts to process a payment:

- **Amount Details**: Net amount, capture amount, surcharge details
- **Authentication**: Type applied, 3DS attempt status
- **Connector Information**: Which connector was used, response data
- **Error Handling**: Detailed error information if attempt fails
- **Metadata**: Browser info, payment method data, routing results

```rust
// Key fields from payment_attempt.rs
pub struct PaymentAttempt {
    pub payment_id: id_type::GlobalPaymentId,
    pub status: storage_enums::AttemptStatus,
    pub amount_details: AttemptAmountDetails,
    pub connector: Option<String>,
    pub error: Option<ErrorDetails>,
    // ... additional fields
}
```

### 2. Payment Methods

#### PaymentMethod
Core payment method representation supporting multiple versions:

- **V1 Features**: Traditional payment method storage with locker integration
- **V2 Features**: Enhanced with encryption, external vault support, global IDs
- **Mandate Support**: Both payment and payout mandate references
- **Tokenization**: Network token support and PSP tokenization

```rust
// V2 PaymentMethod structure
pub struct PaymentMethod {
    pub id: id_type::GlobalPaymentMethodId,
    pub customer_id: id_type::GlobalCustomerId,
    pub payment_method_type: Option<storage_enums::PaymentMethod>,
    pub payment_method_data: Option<Encryptable<PaymentMethodsData>>,
    pub network_token_payment_method_data: Option<Encryptable<PaymentMethodsData>>,
    // ... additional fields
}
```

### 3. Network Tokenization

Provides type aliases for network token handling:

```rust
#[cfg(feature = "v1")]
pub type NetworkTokenNumber = CardNumber;

#[cfg(feature = "v2")]
pub type NetworkTokenNumber = NetworkToken;
```

### 4. Error Handling

Comprehensive error response system with categorized error types:

- **Connector Errors (CE)**: Issues from payment processors
- **Hyperswitch Errors (HE)**: Platform-specific issues
- **Invalid Request Errors (IR)**: Client-side validation failures
- **Webhook Errors (WE)**: Webhook processing issues

```rust
pub enum ApiErrorResponse {
    #[error(error_type = ErrorType::ConnectorError)]
    ExternalConnectorError {
        code: String,
        message: String,
        connector: String,
        status_code: u16,
        reason: Option<String>,
    },
    // ... many more error variants
}
```

### 5. Type Conversions & Extensions

The module provides powerful extension traits and conversion utilities:

#### ApiModelToDieselModelConvertor
Automates conversion between API models and database models:

```rust
pub trait ApiModelToDieselModelConvertor<F> {
    fn convert_from(from: F) -> Self;
    fn convert_back(self) -> F;
}
```

#### Option Extensions
Enhanced Option handling with domain-specific utilities:

```rust
pub trait OptionExt<T> {
    fn check_value_present(&self, field_name: &str) -> DomainResult<()>;
    fn get_required_value(self, field_name: &str) -> DomainResult<T>;
    fn parse_enum<E>(self, enum_name: &str) -> CustomResult<E, ParsingError>;
}
```

## Data Flow

1. **Request Processing**: API requests are converted to domain models using converters
2. **Validation**: Extension traits validate required fields and data formats
3. **Storage Conversion**: Domain models convert to diesel models for persistence
4. **Error Handling**: Comprehensive error types ensure proper error propagation
5. **Response Generation**: Results convert back to API models for client responses

## Features

### Version Support
The module supports both V1 and V2 API versions through feature flags:
- `v1`: Legacy API support
- `v2`: Enhanced API with global IDs, encryption, and new features
- `payouts`: Payout-specific functionality
- `olap`: Analytics and reporting features

### Security
- **Encryption**: Sensitive data encryption at rest
- **PII Handling**: Proper masking of personally identifiable information
- **Tokenization**: Support for network and provider tokens

### Extensibility
- **Trait-based Design**: Easy to extend with new payment methods
- **Feature Flags**: Conditional compilation for different deployments
- **Foreign ID References**: Flexible ID handling across systems

## References

- Core module definition: `hyperswitch/crates/hyperswitch_domain_models/src/lib.rs`
- Payment attempt logic: `hyperswitch/crates/hyperswitch_domain_models/src/payments/payment_attempt.rs`
- Payment intent handling: `hyperswitch/crates/hyperswitch_domain_models/src/payments/payment_intent.rs`
- Payment methods: `hyperswitch/crates/hyperswitch_domain_models/src/payment_methods.rs`
- Error definitions: `hyperswitch/crates/hyperswitch_domain_models/src/errors/api_error_response.rs`
- Extension traits: `hyperswitch/crates/hyperswitch_domain_models/src/ext_traits.rs`
- Network tokenization: `hyperswitch/crates/hyperswitch_domain_models/src/network_tokenization.rs`