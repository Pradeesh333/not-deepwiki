
# Plaid Payment Method Authentication

## Overview

The Plaid Payment Method Authentication module implements integration with Plaid's API for bank account authentication and payment method verification. This module provides comprehensive support for linking bank accounts, exchanging tokens, retrieving bank account credentials, and creating payment recipients through Plaid's secure authentication flow.

## Architecture

The Plaid connector is structured into two main components:
- **Core connector implementation** (`plaid.rs`) - Handles API communication, authentication, and request/response orchestration
- **Data transformers** (`transformers.rs`) - Manages conversion between internal types and Plaid-specific API formats

```mermaid
graph TD
    A[Client Request] --> B[Plaid Connector]
    B --> C{Request Type}
    
    C -->|Link Token| D[Link Token Flow]
    C -->|Exchange Token| E[Token Exchange]
    C -->|Bank Credentials| F[Auth Get]
    C -->|Recipient| G[Recipient Create]
    
    D --> H[Transformers]
    E --> H
    F --> H
    G --> H
    
    H --> I[Plaid API]
    I --> J[Response Handling]
    J --> K[Transform Response]
    K --> L[Client Response]
```

## Core Components

### Plaid Connector

The main `Plaid` struct implements several trait interfaces to provide different authentication services:

- **ConnectorCommon**: Defines basic connector properties like base URL, content type, and authentication
- **ConnectorIntegration**: Implements specific API operations for different flow types
- **AuthService**: Marker trait for authentication services

#### Configuration

```rust
#[derive(Debug, Clone)]
pub struct Plaid;
```

The connector uses Plaid's sandbox environment by default: `https://sandbox.plaid.com`

#### Authentication

Authentication is handled through custom headers:
- `PLAID-CLIENT-ID`: Client identifier
- `PLAID-SECRET`: Secret key for API access

```rust
// Reference: plaid.rs
fn get_auth_header(&self, auth_type: &auth_types::ConnectorAuthType) 
    -> errors::CustomResult<Vec<(String, Maskable<String>)>, errors::ConnectorError>
```

### Supported Operations

#### 1. Link Token Generation

Initiates the Plaid Link flow by creating a temporary link token.

**Endpoint**: `POST /link/token/create`

**Request Structure**:
```rust
pub struct PlaidLinkTokenRequest {
    client_name: String,
    country_codes: Vec<String>,
    language: String,
    products: Vec<String>,
    user: User,
    android_package_name: Option<String>,
    redirect_uri: Option<String>,
}
```

**Response**:
```rust
pub struct PlaidLinkTokenResponse {
    link_token: String,
}
```

#### 2. Token Exchange

Exchanges a public token from Plaid Link for a permanent access token.

**Endpoint**: `POST /item/public_token/exchange`

**Request Structure**:
```rust
pub struct PlaidExchangeTokenRequest {
    public_token: String,
}
```

**Response**:
```rust
pub struct PlaidExchangeTokenResponse {
    pub access_token: String,
}
```

#### 3. Bank Account Credentials

Retrieves bank account numbers and routing information using an access token.

**Endpoint**: `POST /auth/get`

**Request Structure**:
```rust
pub struct PlaidBankAccountCredentialsRequest {
    access_token: String,
    options: Option<BankAccountCredentialsOptions>,
}
```

**Response**: Contains detailed account information including:
- ACH (US bank accounts)
- EFT (Canadian electronic funds)
- BACS (UK bank accounts)
- International (IBAN/BIC)

#### 4. Recipient Creation

Creates a payment recipient for payment initiation.

**Endpoint**: `POST /payment_initiation/recipient/create`

**Request Structure**:
```rust
pub struct PlaidRecipientCreateRequest {
    pub name: String,
    #[serde(flatten)]
    pub account_data: PlaidRecipientAccountData,
    pub address: Option<PlaidRecipientCreateAddress>,
}
```

**Supported Account Types**:
- IBAN (International)
- BACS (UK) with sort code and account number

## Data Flow

### 1. Authentication Flow

1. Client requests a link token → Plaid returns temporary token
2. User completes Plaid Link flow → Receives public token
3. Client exchanges public token → Receives permanent access token
4. Use access token to retrieve bank account credentials

### 2. Request Processing

Each request follows this pattern:
1. **Request Building**: Headers, URL, and body are constructed
2. **Authentication**: Client ID and secret are added to headers
3. **API Call**: HTTP request is sent to Plaid
4. **Response Parsing**: JSON response is deserialized
5. **Data Transformation**: Response is converted to internal types

### 3. Error Handling

All API responses are wrapped in error handling that:
- Parses Plaid error responses
- Maps error types to internal error enums
- Provides appropriate status codes and messages

```rust
// Reference: transformers.rs
#[derive(Debug, Deserialize, PartialEq, Eq)]
pub struct PlaidErrorResponse {
    pub display_message: Option<String>,
    pub error_code: Option<String>,
    pub error_message: String,
    pub error_type: Option<String>,
}
```

## Implementation Details

### Trait Implementations

The connector implements multiple `ConnectorIntegration` traits for different flow types:

- `LinkToken` - Link token creation
- `ExchangeToken` - Token exchange
- `BankAccountCredentials` - Bank account retrieval
- `RecipientCreate` - Payment recipient creation

Each implementation provides:
- HTTP method (typically POST)
- Endpoint URL construction
- Request body transformation
- Response handling
- Error processing

### Type Transformations

The transformers module handles conversion between internal types and Plaid-specific formats:

- **Request Conversion**: Internal types → Plaid API types
- **Response Conversion**: Plaid API types → Internal response types
- **Authentication**: Converts connector auth type to Plaid headers

Important transformations include:
- Payment method type mapping (ACH, BACS, SEPA)
- Address formatting for recipients
- Account details serialization/deserialization

### Security Considerations

- All sensitive data (account numbers, tokens) is marked as `Secret`
- Authentication headers are masked in logs
- Access tokens and secrets are securely handled
- TLS is enforced for all API communications

## References

- Core connector implementation: `hyperswitch/crates/pm_auth/src/connector/plaid.rs`
- Data transformers: `hyperswitch/crates/pm_auth/src/connector/plaid/transformers.rs`