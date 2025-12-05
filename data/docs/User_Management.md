
# User Management Module Documentation

## Overview

The User Management module provides a comprehensive system for managing user accounts, authentication, roles, and profiles within the Hyperswitch payment platform. This module handles user lifecycle operations including registration, authentication, role-based access control, two-factor authentication, and user metadata management.

## Key Components

### 1. User Account Management

The user management system provides complete lifecycle management for user accounts:

```rust
// Core user types
pub struct UserEmail(pii::Email);
pub struct UserName(Secret<String>);
pub struct UserPassword(Secret<String>);
pub struct NewUser {
    user_id: String,
    name: UserName,
    email: UserEmail,
    password: Option<NewUserPassword>,
    new_merchant: NewUserMerchant,
}
```

**Key Features:**
- Email validation with blocked domain checking
- Password strength validation (uppercase, lowercase, numbers, special characters)
- User profile management with name and contact information
- Merchant account association during user creation

### 2. Authentication Flows

The system supports multiple authentication methods:

#### Password-Based Authentication
```rust
pub async fn signin_token_only_flow(
    state: SessionState,
    request: user_api::SignInRequest,
) -> UserResponse<user_api::TokenResponse>
```

#### Magic Link Authentication
```rust
pub async fn connect_account(
    state: SessionState,
    request: user_api::ConnectAccountRequest,
    auth_id: Option<String>,
    theme_id: Option<String>,
) -> UserResponse<user_api::ConnectAccountResponse>
```

#### SSO/OpenID Connect
```rust
pub async fn sso_sign(
    state: SessionState,
    request: user_api::SsoSignInRequest,
    user_from_single_purpose_token: Option<auth::UserFromSinglePurposeToken>,
) -> UserResponse<user_api::TokenResponse>
```

## Architecture & Data Flow

```mermaid
graph TD
    A[Client Request] --> B{Authentication Type}
    B -->|Password| C[Validate Credentials]
    B -->|Magic Link| D[Send Email Token]
    B -->|SSO| E[OpenID Connect Flow]
    C --> F[Generate JWT Token]
    D --> G[Verify Email Token]
    E --> F
    G --> F
    F --> H[User Verification]
    H --> I[Role Assignment]
    I --> J[Permission Check]
    J --> K[Access Granted]
    
    L[User Management] --> M[Role Management]
    L --> N[Organization Hierarchy]
    M --> O[Permission Groups]
    N --> P[Tenant → Org → Merchant → Profile]
```

### 3. Role-Based Access Control (RBAC)

The system implements a hierarchical RBAC model with three entity levels:

```rust
pub enum EntityType {
    Tenant,
    Organization,
    Merchant,
    Profile,
}

pub struct NewUserRole<E: Clone> {
    pub user_id: String,
    pub role_id: String,
    pub status: UserStatus,
    pub entity: E, // Can be TenantLevel, OrganizationLevel, MerchantLevel, or ProfileLevel
}
```

**Role Hierarchy:**
- **Tenant Level**: Highest level access across all organizations
- **Organization Level**: Access to a specific organization and its merchants
- **Merchant Level**: Access to specific merchant accounts
- **Profile Level**: Granular access to specific business profiles

### 4. Two-Factor Authentication (2FA)

The system includes robust 2FA support:

```rust
pub async fn begin_totp(
    state: SessionState,
    user_token: auth::UserFromSinglePurposeToken,
) -> UserResponse<user_api::BeginTotpResponse>

pub async fn generate_recovery_codes(
    state: SessionState,
    user_token: auth::UserIdFromAuth,
) -> UserResponse<user_api::RecoveryCodes>
```

**Features:**
- TOTP (Time-based One-Time Password) generation
- Recovery code generation and validation
- Retry limit enforcement
- Redis-based session management

### 5. User Management Operations

#### User Invitation System
```rust
pub async fn invite_multiple_user(
    state: SessionState,
    user_from_token: auth::UserFromToken,
    requests: Vec<user_api::InviteUserRequest>,
    req_state: ReqState,
    auth_id: Option<String>,
) -> UserResponse<Vec<InviteMultipleUserResponse>>
```

#### User Role Management
```rust
pub async fn update_user_role(
    state: SessionState,
    user_from_token: auth::UserFromToken,
    req: user_role_api::UpdateUserRoleRequest,
    _req_state: ReqState,
) -> UserResponse<()>
```

### 6. User Metadata & Dashboard

The system tracks user-specific metadata for onboarding and feature usage:

```rust
// Metadata types include:
// - ProductionAgreement
// - SetupProcessor
// - ConfigureEndpoint
// - TestPayment
// - IntegrationMethod
// - Feedback
// - OnboardingSurvey
```

### 7. Organization & Merchant Switching

Users can switch between different contexts:

```rust
pub async fn switch_org_for_user(
    state: SessionState,
    request: user_api::SwitchOrganizationRequest,
    user_from_token: auth::UserFromToken,
) -> UserResponse<user_api::TokenResponse>
```

## Security Features

### 1. Password Policy
- Minimum 8 characters, maximum 128 characters
- Must contain uppercase, lowercase, numbers, and special characters
- No whitespace allowed

### 2. Email Security
- Blocked domain checking
- Email validation using validator crate
- PII (Personally Identifiable Information) handling

### 3. Token Management
- JWT-based authentication
- Token blacklisting for logout
- Single-purpose tokens for specific operations
- Cookie-based session management

### 4. Encryption
- User key store with AES-256 encryption
- Integration with key management service
- Encrypted storage of sensitive data

## Database Schema

The module uses several key database tables:

### Users Table
- Stores user credentials and profile information
- Includes TOTP secrets and recovery codes
- Tracks verification status

### User Roles Table
- Maps users to roles at different entity levels
- Supports both V1 and V2 role schemas
- Tracks role status and lineage

### Roles Table
- Defines custom roles with permission groups
- Supports hierarchical permissions
- Entity-level scoping

### Dashboard Metadata
- Tracks user onboarding progress
- Stores feature usage information
- Supports both user and merchant-scoped metadata

## Error Handling

The module implements comprehensive error handling:

```rust
#[derive(Debug)]
pub enum UserErrors {
    InvalidCredentials,
    UserNotFound,
    UserExists,
    InvalidRoleOperation,
    TwoFactorAuthRequired,
    MaxTotpAttemptsReached,
    EmailParsingError,
    PasswordParsingError,
    // ... more error types
}
```

## Configuration

The system supports various configuration options:
- Password validity duration
- TOTP issuer name
- Email settings for notifications
- Authentication method configurations
- Feature flags for different auth flows

## Integration Points

### Email Service
- Sends verification emails
- Password reset notifications
- Invitation emails
- Magic link authentication

### CRM Integration
- HubSpot integration for user data
- Business information tracking

### Key Management
- AWS KMS or custom key manager integration
- User key encryption and decryption

## Best Practices

1. **Security First**: All sensitive operations require proper authentication and authorization
2. **Audit Trail**: Role changes and user operations are tracked
3. **Rate Limiting**: Retry limits for TOTP and password attempts
4. **PII Protection**: Email and personal data are properly masked
5. **Backwards Compatibility**: V1 and V2 role schemas supported during migration

## References

- Core user logic: `hyperswitch/crates/router/src/core/user.rs` [1]
- Domain types: `hyperswitch/crates/router/src/types/domain/user.rs` [2]
- User role management: `hyperswitch/crates/router/src/core/user_role.rs` [3]
- Role definitions: `hyperswitch/crates/router/src/core/user_role/role.rs` [4]
- Dashboard metadata: `hyperswitch/crates/router/src/core/user/dashboard_metadata.rs` [5]
- User key store: `hyperswitch/crates/router/src/types/domain/user_key_store.rs` [6]