
# Connector Utilities

The Connector Utilities module provides essential functionality for handling payment connector operations, including data transformation, error handling, payment method mapping, authentication, and routing data management. This module serves as the backbone for connector-specific implementations, offering standardized interfaces and utilities for payment processing workflows.

## Overview

This module contains utility functions and traits that support payment connector implementations by providing:

- **Data Access Traits**: Standardized interfaces for accessing payment data fields
- **Payment Method Handling**: Card, wallet, and bank transfer data processing
- **Error Handling**: Structured error type mapping and priority-based error selection
- **Authentication Management**: Connector authentication configuration handling
- **Data Conversion**: Amount, address, and payment method data transformations
- **Status Management**: Payment attempt status determination and validation

## Key Components

### RouterData Trait

The `RouterData` trait provides a comprehensive interface for accessing payment-related data structures. It includes methods for:

```rust
pub trait RouterData {
    fn get_billing(&self) -> Result<&hyperswitch_domain_models::address::Address, Error>;
    fn get_billing_country(&self) -> Result<api_models::enums::CountryAlpha2, Error>;
    fn get_payment_method_token(&self) -> Result<types::PaymentMethodToken, Error>;
    fn get_customer_id(&self) -> Result<id_type::CustomerId, Error>;
    // ... many more accessors
}
```

This trait is implemented for `types::RouterData<Flow, Request, Response>` and provides safe access to billing, shipping, payment method, and customer information.

### Payment Method Data Handlers

#### CardData Trait
Handles payment card information including:

```rust
pub trait CardData {
    fn get_card_expiry_year_2_digit(&self) -> Result<Secret<String>, errors::ConnectorError>;
    fn get_card_issuer(&self) -> Result<CardIssuer, Error>;
    fn get_expiry_date_as_yyyymm(&self, delimiter: &str) -> Secret<String>;
    // ... expiry date formatting methods
}
```

#### WalletData Trait
Processes digital wallet information:

```rust
pub trait WalletData {
    fn get_wallet_token(&self) -> Result<Secret<String>, Error>;
    fn get_wallet_token_as_json<T>(&self, wallet_name: String) -> Result<T, Error>;
    fn get_encoded_wallet_token(&self) -> Result<String, Error>;
}
```

### Authentication Configuration

The module includes comprehensive authentication handling for connectors through the test utilities:

- **ConnectorAuthentication**: Structure containing authentication credentials for all supported connectors
- **ConnectorAuthType**: Enum defining different authentication mechanisms (HeaderKey, BodyKey, SignatureKey, MultiAuthKey, CurrencyAuthKey, NoKey)
- **Authentication Map**: Dynamic loading of connector credentials from TOML configuration files

### Payment Status Management

#### PaymentResponseRouterData Trait
Determines payment attempt status based on connector responses:

```rust
pub trait PaymentResponseRouterData {
    fn get_attempt_status_for_db_update<F>(
        &self,
        payment_data: &PaymentData<F>,
        amount_captured: Option<i64>,
        amount_capturable: Option<i64>,
    ) -> CustomResult<enums::AttemptStatus, ApiErrorResponse>
    where
        F: Clone;
}
```

This handles complex status logic including:
- Partial charges and authorizations
- Overcapture validation
- Partial authorization support determination

### Error Handling

#### ConnectorErrorTypeMapping
Provides priority-based error handling:

```rust
#[derive(PartialEq, Eq, PartialOrd, Ord, Clone, Debug)]
pub enum ConnectorErrorType {
    UserError = 2,
    BusinessError = 3,
    TechnicalError = 4,
    UnknownError = 1,
}
```

The `get_error_code_error_message_based_on_priority` function helps connectors select the most appropriate error when multiple errors are returned.

### Payment Method Type Mapping

The module includes comprehensive payment method type mapping:

```rust
#[derive(Debug, strum::Display, Eq, PartialEq, Hash)]
pub enum PaymentMethodDataType {
    Card,
    ApplePay,
    GooglePay,
    // ... 100+ payment method types
}
```

This system maps domain payment method data to standardized types for connector compatibility.

## Data Flow

```mermaid
graph TD
    A[Payment Request] --> B[RouterData Trait]
    B --> C{Payment Method Type}
    C -->|Card| D[CardData Trait]
    C -->|Wallet| E[WalletData Trait]
    C -->|Bank| F[BankTransfer Trait]
    D --> G[Connector Request]
    E --> G
    F --> G
    G --> H[Connector Response]
    H --> I[PaymentResponseRouterData]
    I --> J[Status Determination]
    J --> K[Database Update]
    H --> L[Error Handling]
    L --> M[ConnectorErrorTypeMapping]
    M --> N[Priority Selection]
```

## Key Features

### 1. Secure Data Handling
All sensitive data is wrapped in `Secret` types to prevent accidental exposure:
- Card numbers and expiry dates
- Authentication credentials
- Personal information (emails, phone numbers)

### 2. Flexible Authentication
Support for multiple authentication patterns:
- API key in headers
- Request body authentication
- Signature-based authentication
- Multi-key authentication
- Currency-specific authentication

### 3. Comprehensive Payment Method Support
Handles over 100 payment method types including:
- Credit/Debit cards
- Digital wallets (Apple Pay, Google Pay, PayPal)
- Bank transfers and redirects
- Buy-now-pay-later services
- Cryptocurrency payments
- Voucher systems

### 4. Intelligent Status Management
Complex payment flow status determination:
- Partial authorization support
- Mandate payment handling
- Overcapture validation
- Multi-capture synchronization

### 5. Error Priority System
Sophisticated error handling with:
- Error type categorization
- Priority-based selection
- Connector-specific mapping
- Structured error responses

## References

- [Connector Utilities Implementation](hyperswitch/crates/router/src/connector/utils.rs)
- [Test Utilities and Authentication](hyperswitch/crates/test_utils/src/lib.rs)
- [Connector Authentication Configuration](hyperswitch/crates/test_utils/src/connector_auth.rs)