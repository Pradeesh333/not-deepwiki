
# Reconciliation Module

The Reconciliation Module (`recon.rs`) provides comprehensive functionality for managing reconciliation requests, token generation, merchant account updates, and token verification within the HyperSwitch router system. This module serves as the central hub for reconciliation-related operations, integrating email notifications, database updates, and authentication mechanisms.

## Overview

The reconciliation module handles the complete lifecycle of reconciliation features, from initial requests through activation and verification. It operates with conditional compilation features for email functionality and maintains strict separation of concerns between authentication, data storage, and notification systems.

## Core Components

### 1. Reconciliation Request Handler (`send_recon_request`)

This function processes reconciliation requests from authenticated users and triggers the approval workflow:

```rust
pub async fn send_recon_request(
    state: SessionState,
    auth_data: authentication::AuthenticationDataWithUser,
) -> RouterResponse<recon_api::ReconStatusResponse>
```

**Key Operations:**
- Fetches the most specific theme for the merchant using theme lineage
- Constructs and sends a pro-feature request email notification
- Updates the merchant account's reconciliation status to "Requested"
- Returns the current reconciliation status

**Security Features:**
- Requires authenticated user with valid merchant account
- Implements proper email address PII handling
- Includes theme-specific email configuration

### 2. Token Generation (`generate_recon_token`)

Generates secure reconciliation tokens for authorized users:

```rust
pub async fn generate_recon_token(
    state: SessionState,
    user_with_role: authentication::UserFromTokenWithRoleInfo,
) -> RouterResponse<recon_api::ReconTokenResponse>
```

**Token Components:**
- User ID, Merchant ID, Organization ID
- Profile ID and Tenant ID
- Role information and permissions
- Cryptographic signature using system configuration

### 3. Merchant Account Updates (`recon_merchant_account_update`)

Updates merchant reconciliation status and handles activation notifications:

```rust
pub async fn recon_merchant_account_update(
    state: SessionState,
    auth: authentication::AuthenticationData,
    req: recon_api::ReconUpdateMerchantRequest,
) -> RouterResponse<api_types::MerchantAccountResponse>
```

**Update Process:**
- Validates authentication parameters
- Updates merchant account in database
- Sends activation email when status changes to "Active"
- Returns updated merchant account information

### 4. Token Verification (`verify_recon_token`)

Validates reconciliation tokens and returns user permissions:

```rust
pub async fn verify_recon_token(
    state: SessionState,
    user_with_role: authentication::UserFromTokenWithRoleInfo,
) -> UserResponse<recon_api::VerifyTokenResponse>
```

**Verification Steps:**
- Retrieves user information from database
- Extracts ACL permissions from role information
- Serializes permissions for client consumption
- Returns merchant ID, user email, and permission ACL

## Data Flow and Architecture

```mermaid
graph TD
    A[User Request] --> B{Email Feature Enabled?}
    B -->|No| C[Return NotRequested Status]
    B -->|Yes| D[Fetch Theme Configuration]
    D --> E[Send Pro-Feature Email]
    E --> F[Update Merchant Status to Requested]
    F --> G[Return Status Response]
    
    H[Token Generation] --> I[Create Recon Token]
    I --> J[Include User/Role Data]
    J --> K[Sign with Config]
    K --> L[Return Token]
    
    M[Status Update] --> N[Validate Authorization]
    N --> O[Update Database]
    O -->|Status = Active| P[Send Activation Email]
    P --> Q[Return Updated Account]
    
    R[Token Verification] --> S[Validate Token]
    S --> T[Fetch User from DB]
    T --> U[Extract ACL Permissions]
    U --> V[Return Verification Data]
```

## Enums and Status Types

The module uses the `ReconStatus` enum with the following states:
- `NotRequested`: Initial state
- `Requested`: Pending approval
- `Active`: Approved and activated

## Error Handling

The module implements comprehensive error handling using the `error_stack` crate:
- Internal server errors for database failures
- Email composition and sending errors
- User data conversion errors
- PII (Personally Identifiable Information) handling errors

## Feature Flags

The module uses conditional compilation with the `email` feature flag:
- Core functionality works without email support
- Enhanced notification system available when email feature is enabled
- Graceful degradation when email operations are not available

## Dependencies

- **Authentication**: Uses `authentication` module for token management and user validation
- **Database**: Integrates with storage layer for merchant account updates
- **Email**: Optional email client integration for notifications
- **Theme System**: Retrieves theme configurations for email branding
- **API Models**: Uses `api_models::recon` for request/response types

## Security Considerations

- All operations require proper authentication and authorization
- PII data is handled using masking and secure exposure patterns
- Token generation includes cryptographic signatures
- Email addresses are properly validated and sanitized
- Role-based access control is enforced throughout

## References

- Core implementation: `hyperswitch/crates/router/src/core/recon.rs`
- Authentication module: Provides `AuthenticationDataWithUser` and `ReconToken` types
- Storage layer: Handles `MerchantAccountUpdate` operations
- Email types: Defines `ProFeatureRequest` and `ReconActivation` email templates