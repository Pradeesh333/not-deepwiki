
# Unified Authentication Service (UAS)

The Unified Authentication Service (UAS) provides a centralized interface for handling authentication flows in the payment processing system. It supports multiple authentication methods including ClickToPay and external 3DS authentication, abstracting the complexity of various authentication providers.

## Overview

UAS acts as a unified layer between payment processing and authentication services, enabling secure and standardized authentication workflows. The service handles:

- ClickToPay authentication flows
- External 3DS (3-D Secure) authentication
- Pre-authentication, authentication, post-authentication, and confirmation phases
- Integration with multiple authentication connectors

## Architecture

```mermaid
graph TB
    Client[Client Application] --> UAS[Unified Authentication Service]
    UAS --> ClickToPay[ClickToPay Handler]
    UAS --> ExternalAuth[External Authentication Handler]
    
    ClickToPay --> Connector1[Mastercard Connector]
    ClickToPay --> Connector2[Visa Connector]
    
    ExternalAuth --> Connector3[Juspay 3DS Server]
    ExternalAuth --> Connector4[Other 3DS Connectors]
    
    UAS --> Storage[(Authentication Storage)]
    UAS --> Vault[(Payment Vault)]
    
    subgraph "Authentication Flow"
        PreAuth[Pre-Authentication]
        Auth[Authentication]
        PostAuth[Post-Authentication]
        Confirm[Confirmation]
        
        PreAuth --> Auth --> PostAuth --> Confirm
    end
```

## Core Components

### UnifiedAuthenticationService Trait

The central trait that defines the interface for all authentication services. Located in `unified_authentication_service/types.rs` [types.rs](unified_authentication_service/types.rs), it provides methods for:

- `get_pre_authentication_request_data()`: Prepare pre-authentication data
- `pre_authentication()`: Execute pre-authentication flow
- `get_authentication_request_data()`: Prepare authentication data
- `authentication()`: Execute main authentication flow
- `get_post_authentication_request_data()`: Prepare post-authentication data
- `post_authentication()`: Execute post-authentication flow
- `confirmation()`: Confirm authentication results

### Authentication Implementations

#### ClickToPay Handler
Implements the `UnifiedAuthenticationService` trait for ClickToPay flows:

- **Pre-authentication**: Sets up service session IDs, transaction details, and encrypted payloads
- **Post-authentication**: Handles ClickToPay-specific post-authentication logic
- **Confirmation**: Processes transaction completion status for ClickToPay

#### ExternalAuthentication Handler
Handles external 3DS authentication providers:

- **Pre-authentication**: Extracts payment details from payment method data
- **Authentication**: Performs the actual 3DS challenge/verification
- **Post-authentication**: Finalizes authentication and extracts results

### Key Data Structures

#### UasPreAuthenticationRequestData
Contains data needed for pre-authentication:
- Service details (session IDs, correlation IDs)
- Transaction details (amount, currency, device channel)
- Payment details (card information)
- Merchant and billing information

#### UasAuthenticationRequestData
Data for main authentication phase:
- Browser information
- Transaction details
- Pre-authentication data (3DS server transaction ID)
- SDK and webhook information

#### UasPostAuthenticationRequestData
Minimal data for post-authentication:
- 3DS server transaction ID

## Authentication Flow

### 1. Authentication Creation [unified_authentication_service.rs](unified_authentication_service.rs)

```rust
pub async fn create_new_authentication(
    state: &SessionState,
    merchant_id: common_utils::id_type::MerchantId,
    // ... other parameters
) -> RouterResult<Authentication>
```

Creates a new authentication record with:
- Generated authentication ID
- Client secret for security
- Merchant and acquirer details
- Service-specific configurations

### 2. Eligibility Check

The system performs eligibility checks to determine:
- Whether to store eligibility check data in Redis
- ClickToPay enrollment status per card network
- Authentication flow requirements

### 3. Pre-Authentication Phase

For ExternalAuthentication:
- Extracts card details from payment method data
- Constructs transaction details with amount and currency
- Calls authentication connector for pre-auth setup

For ClickToPay:
- Processes service session IDs and encrypted payloads
- Sets up ClickToPay-specific transaction context

### 4. Authentication Phase

 handles the core authentication flow:
```rust
async fn authentication(
    state: &SessionState,
    business_profile: &domain::Profile,
    // ... authentication parameters
) -> RouterResult<UasAuthenticationRouterData>
```

Key responsibilities:
- Browser and device data collection
- 3DS challenge orchestration
- Webhook setup for async notifications
- Authentication state management

### 5. Post-Authentication

Processes authentication results:
- Updates authentication status
- Handles tokenization of payment methods
- Stores authentication values (CAVV, ECI)
- Integrates with external vaults when configured

### 6. Confirmation Flow [utils.rs](utils.rs)

For ClickToPay implementations:
```rust
pub fn get_checkout_event_status_and_reason(
    attempt_status: common_enums::AttemptStatus,
) -> (Option<String>, Option<String>)
```

Maps transaction attempt status to:
- Checkout event status codes
- Confirmation reasons
- Timestamps for audit trail

## Utilities and Helpers

### Connector Integration [utils.rs](utils.rs)

```rust
pub async fn do_auth_connector_call<F, Req, Res>(
    state: &SessionState,
    authentication_connector_name: String,
    router_data: RouterData<F, Req, Res>,
) -> RouterResult<RouterData<F, Req, Res>>
```

Executes calls to authentication connectors with:
- Dynamic connector lookup
- Error handling and response mapping
- Authentication-specific routing

### Router Data Construction

```rust
pub fn construct_uas_router_data<F: Clone, Req, Res>(
    state: &SessionState,
    authentication_connector_name: String,
    // ... other parameters
) -> RouterResult<RouterData<F, Req, Res>>
```

Builds standardized router data structure for:
- Authentication flows
- Connector communication
- State tracking

### Authentication Updates

```rust
pub async fn external_authentication_update_trackers<F: Clone, Req>(
    state: &SessionState,
    router_data: RouterData<F, Req, UasAuthenticationResponseData>,
    authentication: diesel_models::authentication::Authentication,
    // ... update parameters
) -> RouterResult<diesel_models::authentication::Authentication>
```

Updates authentication records based on:
- Pre-authentication responses
- Authentication results
- Post-authentication data
- Error conditions

## Error Handling

The UAS implements comprehensive error handling:

- `NotImplemented` errors for unsupported operations
- Validation errors for missing required fields
- Authentication-specific errors (client secret validation, expiry checks)
- Connector integration errors with detailed context

## Security Features

### Client Secret Validation [utils.rs](utils.rs)

```rust
pub fn authenticate_authentication_client_secret_and_check_expiry(
    req_client_secret: &String,
    authentication: &diesel_models::authentication::Authentication,
) -> RouterResult<()>
```

Validates:
- Client secret matching
- Session expiry based on creation time
- Authentication integrity

### Data Encryption

The service handles sensitive data encryption/decryption for:
- Customer details
- Billing and shipping addresses
- Payment method information
- Browser and device data

## Configuration Constants [types.rs](types.rs)

Important constants used throughout the service:

```rust
pub const CTP_MASTERCARD: &str = "ctp_mastercard";
pub const UNIFIED_AUTHENTICATION_SERVICE: &str = "unified_authentication_service";
pub const IRRELEVANT_ATTEMPT_ID_IN_AUTHENTICATION_FLOW: &str = "irrelevant_attempt_id_in_AUTHENTICATION_flow";
```

These constants ensure consistent identification and routing of authentication requests.

## References

- Main implementation: [unified_authentication_service.rs](unified_authentication_service.rs)
- Type definitions: [types.rs](types.rs)
- Utility functions: [utils.rs](utils.rs)