
# Payment Method Authentication (PM Auth)

The Payment Method Authentication (PM Auth) module manages authentication flows for payment methods, particularly focusing on bank account authentication through external services. This module handles the creation of link tokens, token exchange processes, and retrieval of bank account credentials.

## Overview

The PM Auth module provides a unified interface for authenticating payment methods through external connectors like Plaid. It manages the entire authentication workflow from initial link token creation to final storage of authenticated bank account details in the system.

## Core Components

### Main Module (`pm_auth.rs`)

The main module contains the primary business logic for payment method authentication:

#### Link Token Creation
The `create_link_token` function initiates the authentication flow by:
1. Validating the payment ID and retrieving PM auth configurations from Redis
2. Selecting the appropriate connector based on payment method type
3. Creating a link token request with user and billing information
4. Executing the connector-specific authentication flow

```rust
#[cfg(feature = "v1")]
pub async fn create_link_token(
    state: SessionState,
    platform: domain::Platform,
    payload: api_models::pm_auth::LinkTokenCreateRequest,
    headers: Option<hyperswitch_domain_models::payments::HeaderPayload>,
) -> RouterResponse<api_models::pm_auth::LinkTokenCreateResponse>
```

#### Token Exchange
The `exchange_token_core` function handles the token exchange process:
1. Exchanging public tokens for access tokens
2. Retrieving bank account credentials using the access token
3. Storing encrypted bank details in the payment methods table
4. Managing both new and existing payment method entries

```rust
pub async fn exchange_token_core(
    state: SessionState,
    platform: domain::Platform,
    payload: api_models::pm_auth::ExchangeTokenCreateRequest,
) -> RouterResponse<()>
```

### Helpers Module (`helpers.rs`)

Provides utility functions for connector management and authentication type conversion:

#### Connector Data Extension
The `PaymentAuthConnectorDataExt` trait enables:
- Retrieval of connectors by name
- Conversion of connector types to boxed implementations

#### Authentication Type Mapping
The `get_connector_auth_type` function converts between router and PM auth authentication types:

```rust
pub fn get_connector_auth_type(
    merchant_connector_account: domain::MerchantConnectorAccount,
) -> errors::CustomResult<pm_auth_types::ConnectorAuthType, ApiErrorResponse>
```

### Transformers Module (`transformers.rs`)

Handles type conversions between the router and PM auth domains:
- Convert merchant account data between different type systems
- Convert merchant recipient data
- Transform authentication types for connector compatibility

### API Service Types (`auth_service.rs`)

Defines the trait interfaces for authentication services:
- `AuthService`: Main trait combining all authentication capabilities
- `AuthServiceLinkToken`: For link token creation
- `AuthServiceExchangeToken`: For token exchange operations
- `AuthServiceBankAccountCredentials`: For retrieving bank account details
- `PaymentInitiation`: For payment initiation services

### Type Definitions (`pm_auth.rs`)

Implements the `PaymentAuthConnectorDataExt` trait for `PaymentAuthConnectorData`, providing:
- Connector lookup by name
- Connector type conversion methods

## Data Flow

```mermaid
sequenceDiagram
    participant Client
    participant Router
    participant Redis
    participant Connector (e.g., Plaid)
    participant Database

    Client->>Router: Request Link Token
    Router->>Redis: Validate payment_id
    Redis-->>Router: PM Auth Configs
    Router->>Connector: Create Link Token Request
    Connector-->>Router: Link Token Response
    Router-->>Client: Link Token

    Client->>Router: Exchange Public Token
    Router->>Redis: Get PM Auth Config
    Redis-->>Router: Connector Config
    Router->>Connector: Exchange Public Token
    Connector-->>Router: Access Token
    Router->>Connector: Get Bank Account Details
    Connector-->>Router: Bank Account Credentials
    Router->>Database: Store Encrypted Payment Method
    Database-->>Router: Storage Confirmation
    Router-->>Client: Success Response
```

## Authentication Flow

The PM Auth module follows a multi-step authentication process:

1. **Initialization**: Client requests a link token for a specific payment method
2. **Configuration**: Router retrieves connector configurations from Redis
3. **Token Creation**: External connector (e.g., Plaid) generates a link token
4. **User Authentication**: User authenticates with their bank through the connector's UI
5. **Token Exchange**: Public token is exchanged for an access token
6. **Credential Retrieval**: Bank account details are fetched using the access token
7. **Secure Storage**: Encrypted payment method data is stored in the database

## Security Features

- **Token Encryption**: All sensitive tokens are stored using the `Secret<T>` type
- **HMAC Signing**: Bank account details are hashed using HMAC-SHA256 for secure identification
- **Access Token Management**: Access tokens are securely stored and used for API calls
- **Data Encryption**: Payment method data is encrypted before database storage

## Supported Payment Methods

The module supports various bank account types:
- **ACH (US)**: Account number and routing number
- **BACS (UK)**: Account number and sort code
- **SEPA (EU)**: IBAN-based authentication

## Error Handling

The module provides comprehensive error handling with specific error types:
- Invalid request data for incorrect payment IDs
- Connector-specific errors with detailed messages
- Storage errors for database operations
- Authentication failures for invalid tokens

## References

- Core implementation: `hyperswitch/crates/router/src/core/pm_auth.rs` [ref]
- Helper utilities: `hyperswitch/crates/router/src/core/pm_auth/helpers.rs` [ref]
- Type transformers: `hyperswitch/crates/router/src/core/pm_auth/transformers.rs` [ref]
- API service traits: `hyperswitch/crates/pm_auth/src/types/api/auth_service.rs` [ref]
- Type definitions: `hyperswitch/crates/router/src/types/pm_auth.rs` [ref]