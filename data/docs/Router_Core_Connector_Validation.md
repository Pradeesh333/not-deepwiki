
# Router Core Connector Validation

The Router Core Connector Validation module provides comprehensive validation logic for connector authentication types and metadata within the Hyperswitch payment routing system. This module ensures that connector configurations adhere to the required authentication schemas and metadata specifications before processing payments.

## Overview

The validation system is designed to handle multiple connector types, each with its specific authentication requirements and metadata structures. It performs two main validation layers:

1. **Generic Authentication Type Validation** - Ensures the basic structure and non-empty nature of authentication fields
2. **Connector-Specific Validation** - Validates connector-specific authentication types and metadata using transformer patterns

## Core Components

### ConnectorAuthTypeAndMetadataValidation

The main validation struct that orchestrates the authentication and metadata validation process:

```rust
pub struct ConnectorAuthTypeAndMetadataValidation<'a> {
    pub connector_name: &'a api_models::enums::Connector,
    pub auth_type: &'a types::ConnectorAuthType,
    pub connector_meta_data: &'a Option<pii::SecretSerdeValue>,
}
```

This struct provides:
- **validate_auth_and_metadata_type()** - Public entry point that validates both authentication and metadata with proper error context
- **validate_auth_and_metadata_type_with_connector()** - Internal method that performs connector-specific validation using pattern matching

### ConnectorAuthTypeValidation

A helper struct responsible for validating the structure and content of generic authentication types:

```rust
struct ConnectorAuthTypeValidation<'a> {
    auth_type: &'a types::ConnectorAuthType,
}
```

## Authentication Type Validation

The system supports various authentication methods, each with specific validation rules:

### Supported Authentication Types

1. **TemporaryAuth** - No validation required
2. **HeaderKey** - Validates non-empty API key
3. **BodyKey** - Validates non-empty API key and key1
4. **SignatureKey** - Validates non-empty API key, key1, and API secret
5. **MultiAuthKey** - Validates all four authentication fields
6. **CurrencyAuthKey** - Ensures non-empty authentication key map
7. **CertificateAuth** - Validates certificate and private key using client identity creation
8. **NoKey** - No validation required

### Validation Logic

The validation includes checks for:
- Empty or whitespace-only strings
- Base64 encoded format for certificates
- Valid PEM encoding for certificate and private key pairs
- Non-empty maps for currency-based authentication

## Connector-Specific Validation

The module supports validation for 100+ connectors, including:

### Payment Processors
- Adyen, Stripe, PayPal, Braintree
- Square, Worldpay, Globalpay
- Rapyd, Razorpay, Mollie

### Banking Connectors
- BankofAmerica, Deutschebank, Santander
- Wellsfargo, Jpmorgan, Nordea

### Specialized Services
- Fraud detection (Signifyd, Riskified)
- 3D Secure servers (Juspaythreedsserver, Threedsecureio)
- Billing systems (Billwerk, Chargebee, Recurly)

### Example Validation Pattern

```rust
api_enums::Connector::Adyen => {
    adyen::transformers::AdyenAuthType::try_from(self.auth_type)?;
    adyen::transformers::AdyenConnectorMetadataObject::try_from(
        self.connector_meta_data,
    )?;
    Ok(())
}
```

## Error Handling

The validation system provides comprehensive error handling with context transformation:

1. **ConnectorError::InvalidConnectorName** - Transformed to InvalidRequestData with descriptive message
2. **ConnectorError::InvalidConnectorConfig** - Specific field-level validation errors
3. **ConnectorError::FailedToObtainAuthType** - Authentication type validation failures
4. **Generic errors** - Fallback to generic invalid request data message

## Data Flow

```mermaid
graph TD
    A[Connector Configuration] --> B[ConnectorAuthTypeAndMetadataValidation]
    B --> C[validate_auth_and_metadata_type]
    C --> D[ConnectorAuthTypeValidation]
    C --> E[validate_auth_and_metadata_type_with_connector]
    D --> F[Validate Generic Auth Structure]
    E --> G[Pattern Match on Connector]
    G --> H[Connector-Specific Auth Validation]
    G --> I[Connector-Specific Metadata Validation]
    F --> J[Success]
    H --> J
    I --> J
    F --> K[Error Context]
    H --> K
    I --> K
    J --> L[Validated Configuration]
    K --> M[Error Response]
```

## Implementation Details

The validation relies on:
- **ForeignTryFrom trait** - For type conversion with validation
- **Transformer patterns** - Each connector implements specific validation transformers
- **PII handling** - Sensitive data is properly masked using SecretSerdeValue
- **Error stacking** - Detailed error context preservation

## Usage Example

```rust
let validation = ConnectorAuthTypeAndMetadataValidation {
    connector_name: &api_models::enums::Connector::Adyen,
    auth_type: &types::ConnectorAuthType::HeaderKey { api_key: "your_key".into() },
    connector_meta_data: &Some(pii::SecretSerdeValue::from_json("{}")),
};

match validation.validate_auth_and_metadata_type() {
    Ok(()) => println!("Validation successful"),
    Err(err) => println!("Validation failed: {}", err),
}
```

## References

- [hyperswitch/crates/router/src/core/connector_validation.rs](hyperswitch/crates/router/src/core/connector_validation.rs) - Main implementation file containing all validation logic and connector-specific transformers