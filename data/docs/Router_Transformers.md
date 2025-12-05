
# Router Transformers

The Router Transformers module provides a comprehensive set of data transformation utilities that facilitate conversions between different model layers within the HyperSwitch payment router. This module serves as a critical bridge between API models, domain models, and storage models, ensuring seamless data flow throughout the payment processing pipeline.

## Overview

The transformers module implements a robust conversion system using custom traits that enable type-safe transformations between different representations of payment data. These transformations are essential for maintaining data integrity and consistency across various architectural layers.

## Core Traits

### Foreign Conversion Traits

The module defines four primary traits for handling data transformations:

- **`ForeignInto<T>`**: Allows infallible conversion from one type to another
- **`ForeignTryInto<T>`**: Provides fallible conversion with error handling
- **`ForeignFrom<F>`**: Mirror trait of `ForeignInto` for implementing conversions
- **`ForeignTryFrom<F>`**: Mirror trait of `ForeignTryInto` for implementing fallible conversions

```rust
pub trait ForeignInto<T> {
    fn foreign_into(self) -> T;
}

pub trait ForeignTryInto<T> {
    type Error;
    fn foreign_try_into(self) -> Result<T, Self::Error>;
}
```

## Key Transformation Categories

### Payment Method Transformations

The module handles extensive payment method conversions between different type systems:

- **API to Domain Models**: Converting external API payment method data to internal domain representations
- **Payment Method Type Mapping**: Translating between various payment method enums (Card, Wallet, BankTransfer, etc.)
- **Payout Method Support**: Specialized transformations for payout-specific payment methods

```rust
impl ForeignFrom<api_enums::PaymentMethodType> for api_enums::PaymentMethod {
    fn foreign_from(payment_method_type: api_enums::PaymentMethodType) -> Self {
        match payment_method_type {
            api_enums::PaymentMethodType::Credit | api_enums::PaymentMethodType::Debit => Self::Card,
            api_enums::PaymentMethodType::ApplePay | api_enums::PaymentMethodType::GooglePay => Self::Wallet,
            // ... extensive mapping for all payment types
        }
    }
}
```

### Status and Enumeration Conversions

#### Payment Status Transformations

Complex conversions between different status representations:

- **Attempt Status to Capture Status**: Validates and converts payment attempt statuses to appropriate capture statuses
- **Intent Status Mapping**: Converts attempt statuses to intent statuses
- **Refund Status Handling**: Transforms webhook events to refund status enums

```rust
impl ForeignTryFrom<storage_enums::AttemptStatus> for storage_enums::CaptureStatus {
    type Error = error_stack::Report<errors::ApiErrorResponse>;
    
    fn foreign_try_from(attempt_status: storage_enums::AttemptStatus) -> errors::RouterResult<Self> {
        match attempt_status {
            storage_enums::AttemptStatus::Charged
            | storage_enums::AttemptStatus::PartialCharged => Ok(Self::Charged),
            storage_enums::AttemptStatus::Pending => Ok(Self::Pending),
            // ... detailed status mapping with validation
        }
    }
}
```

#### Mandate Data Transformations

Conversions between API and storage representations of mandate data:

```rust
impl ForeignFrom<payments::MandateType> for storage_enums::MandateDataType {
    fn foreign_from(from: payments::MandateType) -> Self {
        match from {
            payments::MandateType::SingleUse(inner) => Self::SingleUse(inner.foreign_into()),
            payments::MandateType::MultiUse(inner) => Self::MultiUse(inner.map(ForeignInto::foreign_into)),
        }
    }
}
```

### Address and Customer Data

#### Address Transformations

Sophisticated address data handling with encryption support:

- **Domain to API Models**: Converting internal address representations to API responses
- **Field Optimization**: Automatically omits empty address details
- **PII Handling**: Properly manages personally identifiable information

```rust
impl ForeignFrom<domain::Address> for api_types::Address {
    fn foreign_from(address: domain::Address) -> Self {
        let address_details = if all_address_fields_are_empty(&address) {
            None
        } else {
            Some(api_types::AddressDetails {
                city: address.city.clone(),
                country: address.country,
                line1: address.line1.clone().map(Encryptable::into_inner),
                // ... other address fields with encryption handling
            })
        };
        // ... phone and email handling
    }
}
```

### Connector Account Transformations

#### Merchant Connector Account Conversions

Complex transformations for connector account data:

- **API Response Generation**: Creates comprehensive connector account responses
- **Authentication Data Masking**: Securely handles sensitive authentication information  
- **Feature Flag Support**: Manages various connector features and configurations

```rust
impl ForeignTryFrom<domain::MerchantConnectorAccount> 
    for api_models::admin::MerchantConnectorResponse {
    type Error = error_stack::Report<errors::ApiErrorResponse>;
    
    fn foreign_try_from(item: domain::MerchantConnectorAccount) -> Result<Self, Self::Error> {
        // Parse and mask connector account details
        let connector_account_details: hyperswitch_domain_models::router_data::ConnectorAuthType = 
            item.connector_account_details.clone().into_inner()
                .parse_value("ConnectorAuthType")?;
        
        let masked_connector_account_details = Secret::new(
            connector_account_details.get_masked_keys()
                .encode_to_value()?
        );
        // ... build comprehensive response
    }
}
```

### Webhook and Event Transformations

#### Incoming Webhook Event Processing

Transforms webhook events to appropriate status enums:

- **Refund Status**: Maps webhook events to refund statuses
- **Payout Status**: Converts events to payout status representations  
- **Dispute Status**: Handles dispute-related webhook transformations

```rust
impl ForeignTryFrom<api_models::webhooks::IncomingWebhookEvent> for storage_enums::RefundStatus {
    type Error = errors::ValidationError;
    
    fn foreign_try_from(value: api_models::webhooks::IncomingWebhookEvent) -> Result<Self, Self::Error> {
        match value {
            api_models::webhooks::IncomingWebhookEvent::RefundSuccess => Ok(Self::Success),
            api_models::webhooks::IncomingWebhookEvent::RefundFailure => Ok(Self::Failure),
            _ => Err(errors::ValidationError::IncorrectValueProvided {
                field_name: "incoming_webhook_event_type",
            }),
        }
    }
}
```

### Configuration and Metadata Transformations

#### Business Profile Conversions

Handles complex business profile configuration transformations:

- **Webhook Details**: Converts webhook configuration between API and storage models
- **Payment Link Config**: Manages payment link UI and behavior settings
- **Authentication Connectors**: Handles 3DS authentication setup
- **Card Testing Guard**: Manages fraud prevention configurations

```rust
impl ForeignFrom<api_models::admin::CardTestingGuardConfig> 
    for diesel_models::business_profile::CardTestingGuardConfig {
    fn foreign_from(item: api_models::admin::CardTestingGuardConfig) -> Self {
        Self {
            is_card_ip_blocking_enabled: match item.card_ip_blocking_status {
                api_models::admin::CardTestingGuardStatus::Enabled => true,
                api_models::admin::CardTestingGuardStatus::Disabled => false,
            },
            // ... other fraud prevention settings
        }
    }
}
```

## Data Flow Architecture

```mermaid
graph TD
    A[API Request/Response] --> B[API Models]
    B --> C[Router Transformers]
    C --> D[Domain Models]
    D --> E[Business Logic]
    E --> F[Storage Models]
    F --> G[Database]
    
    C --> H[Validation Layer]
    H --> I[Error Handling]
    
    J[Webhook Events] --> C
    K[Connector Responses] --> C
    L[External APIs] --> C
    
    subgraph "Transformation Types"
        M[ForeignInto]
        N[ForeignTryInto]
        O[Status Conversions]
        P[Data Masking]
    end
```

## Version-Specific Implementations

The module includes conditional compilation for different API versions:

- **V1 Support**: Legacy API model transformations
- **V2 Support**: Modern API model implementations
- **Feature Flags**: Conditional compilation for payouts and other optional features

```rust
#[cfg(feature = "v1")]
impl ForeignFrom<(Option<payment_methods::CardDetailFromLocker>, domain::PaymentMethod)> 
    for payment_methods::PaymentMethodResponse {
    // V1-specific implementation
}

#[cfg(feature = "v2")]
impl ForeignFrom<(Option<payment_methods::CardDetailFromLocker>, domain::PaymentMethod)> 
    for payment_methods::PaymentMethodResponse {
    // V2-specific implementation
}
```

## Error Handling

The transformers implement comprehensive error handling:

- **Validation Errors**: Type validation for enum conversions
- **Parsing Errors**: JSON and data format parsing failures
- **Security Errors**: Data masking and encryption issues
- **Business Logic Errors**: Domain-specific validation failures

## Security Considerations

The transformers module incorporates several security measures:

1. **Data Masking**: Sensitive authentication data is properly masked
2. **PII Handling**: Personally identifiable information is encrypted
3. **Input Validation**: All transformations include validation
4. **Type Safety**: Compile-time guarantees for type conversions

## References

- `hyperswitch/crates/router/src/types/transformers.rs` - Main transformer implementation file

This comprehensive transformation system ensures that data flows securely and accurately between all layers of the HyperSwitch payment router, maintaining type safety and data integrity while supporting complex business requirements across multiple API versions and feature sets.