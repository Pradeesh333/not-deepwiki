
# Connector Credential Verification

This module provides functionality to verify credentials for various payment connectors in the Hyperswitch payment router. The verification process validates connector credentials by attempting test transactions or token exchanges with the respective payment providers.

## Overview

The connector credential verification system allows merchants to validate their payment connector credentials before using them in production. The system currently supports verification for Stripe and PayPal connectors, with a extensible architecture for adding more connectors.

## Key Components

### Core Verification Logic

The main verification logic is implemented in [`verify_connector.rs`](hyperswitch/crates/router/src/core/verify_connector.rs) which orchestrates the credential verification process:

1. Retrieves connector configuration based on the requested connector name
2. Obtains test card details specific to the connector
3. Dispatches verification requests to the appropriate connector implementation
4. Handles connector-specific responses and errors

### Data Types and Structures

The verification system uses several key data structures defined across multiple files:

- **VerifyConnectorRequest**: Input request structure containing connector name and account details
- **VerifyConnectorData**: Internal data structure containing connector instance, authentication data, and test card details
- **ConnectorAuthType**: Generic authentication type that can be converted from connector-specific auth details

### Connector-Specific Implementations

Each connector implements the `VerifyConnector` trait with its specific logic:

#### Stripe Integration ([`stripe.rs`](hyperswitch/crates/router/src/types/api/verify_connector/stripe.rs))

- Overrides error response handling for production environments
- Returns OK status for "card_declined" errors in production when using test cards
- Handles special cases where production keys are used with test data

#### PayPal Integration ([`paypal.rs`](hyperswitch/crates/router/src/types/api/verify_connector/paypal.rs))

- Implements OAuth token retrieval process
- Makes access token requests using connector authentication
- Handles access token flow specific to PayPal's API requirements

## Data Flow

```mermaid
flowchart TD
    A[Verify Connector Request] --> B[Get Connector Configuration]
    B --> C[Get Test Card Details]
    C --> D{Connector Type?}
    D -->|Stripe| E[Stripe Verification]
    D -->|PayPal| F[PayPal Get Access Token]
    E --> G[Make Test Payment Request]
    F --> H[Make Access Token Request]
    G --> I{Payment Response}
    H --> J{Token Response}
    I -->|Success| K[Return OK]
    I -->|Error| L[Handle Stripe Error Logic]
    J -->|Success| K
    J -->|Error| M[Handle PayPal Error Logic]
    L --> N[Return Result]
    M --> N
```

## Verification Process

### Request Processing

The verification process begins with a `VerifyConnectorRequest` containing:

- `connector_name`: The payment connector to verify (Stripe, PayPal, etc.)
- `connector_account_details`: Connector-specific authentication credentials

### Common Verification Steps

1. **Connector Discovery**: The system retrieves the appropriate connector implementation based on the provided connector name

2. **Test Data Generation**: Standardized test card details are obtained for the specific connector to ensure consistent verification

3. **Router Data Creation**: A `RouterData` structure is created with test payment details:
   - Amount: $10.00 USD
   - Test card details specific to the connector
   - Generated attempt ID with "verify_" prefix

4. **Request Building**: The connector integration builds the appropriate API request based on its requirements

5. **API Execution**: The verification request is sent to the connector's API endpoint

### Connector-Specific Logic

#### Stripe Verification
- Attempts a payment authorization with provided credentials
- Uses $10.00 test transaction
- In production, treats "card_declined" errors as successful verification (due to test cards with production keys)
- In development/test environments, requires successful authorization

#### PayPal Verification
- First obtains an OAuth access token using provided credentials
- Successful token retrieval indicates valid credentials
- No actual payment transaction is performed

## Error Handling

The system provides comprehensive error handling:

- **Unsupported Connector**: Clear error message when verification is not implemented for a connector
- **Invalid Credentials**: Connector-specific error messages propagated from the payment provider
- **Network Issues**: Proper handling of API communication failures
- **Invalid Request Data**: Validation of input parameters and structure

## Extensibility

The module is designed to support additional connectors through:

1. **Trait Implementation**: New connectors implement the `VerifyConnector` trait
2. **Error Handling**: Override error response handling as needed for specific connector behaviors
3. **Authentication Flow**: Implement custom authentication flows if required by the connector

## Configuration

The verification process relies on:
- Connector configurations stored in the application state
- Environment-specific behavior (production vs. test modes)
- Test card details maintained in the utilities module

## Security Considerations

- Test transactions are limited to $10.00 to minimize potential charges
- Verification attempts are logged for audit purposes
- Production environment has special handling to prevent false negatives
- All sensitive operations use proper error contexts without exposing internal details

## References

- Core verification logic: [`verify_connector.rs`](hyperswitch/crates/router/src/core/verify_connector.rs)
- Common verification types: [`verify_connector.rs`](hyperswitch/crates/router/src/types/api/verify_connector.rs)
- API models: [`lib.rs`](hyperswitch/crates/api_models/src/lib.rs)
- Stripe implementation: [`stripe.rs`](hyperswitch/crates/router/src/types/api/verify_connector/stripe.rs)
- PayPal implementation: [`paypal.rs`](hyperswitch/crates/router/src/types/api/verify_connector/paypal.rs)