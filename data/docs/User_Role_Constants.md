
# User Role Constants

This module defines a comprehensive set of constants used for user role management within the Hyperswitch system. It establishes the role identifiers for both merchant-level and profile-level user access, along with supporting constants for internal operations and validation.

## Overview

The user role constants provide a standardized way to identify different permission levels within the system. The roles are organized into two main categories: merchant roles and profile roles, each with varying levels of administrative and operational access.

## Role Categories

### Merchant Roles

Merchant roles define permissions at the merchant organization level:

- `ROLE_ID_MERCHANT_ADMIN` (`"merchant_admin"`) - Full administrative access to merchant account
- `ROLE_ID_MERCHANT_VIEW_ONLY` (`"merchant_view_only"`) - Read-only access to merchant data
- `ROLE_ID_MERCHANT_IAM_ADMIN` (`"merchant_iam_admin"`) - Identity and Access Management administrator
- `ROLE_ID_MERCHANT_DEVELOPER` (`"merchant_developer"`) - Developer access for API integration
- `ROLE_ID_MERCHANT_OPERATOR` (`"merchant_operator"`) - Operational access for day-to-day activities
- `ROLE_ID_MERCHANT_CUSTOMER_SUPPORT` (`"merchant_customer_support"`) - Customer support role

### Profile Roles

Profile roles define permissions at the profile level within a merchant account:

- `ROLE_ID_PROFILE_ADMIN` (`"profile_admin"`) - Full administrative access to profile
- `ROLE_ID_PROFILE_VIEW_ONLY` (`"profile_view_only"`) - Read-only access to profile data
- `ROLE_ID_PROFILE_IAM_ADMIN` (`"profile_iam_admin"`) - Profile-specific IAM administrator
- `ROLE_ID_PROFILE_DEVELOPER` (`"profile_developer"`) - Developer access for profile-specific operations
- `ROLE_ID_PROFILE_OPERATOR` (`"profile_operator"`) - Operational access for profile management
- `ROLE_ID_PROFILE_CUSTOMER_SUPPORT` (`"profile_customer_support"`) - Profile-specific customer support

## Supporting Constants

- `INTERNAL_USER_MERCHANT_ID` (`"juspay000"`) - Identifier for internal system users
- `MAX_ROLE_NAME_LENGTH` (`64`) - Maximum allowed length for role names, used for validation

## Usage Pattern

```rust
// Example role checking
fn check_admin_permission(role_id: &str) -> bool {
    role_id == ROLE_ID_MERCHANT_ADMIN || role_id == ROLE_ID_PROFILE_ADMIN
}

// Example validation
fn validate_role_name(role_name: &str) -> Result<(), Error> {
    if role_name.len() > MAX_ROLE_NAME_LENGTH {
        return Err(Error::InvalidRoleName);
    }
    Ok(())
}
```

## Architecture Flow

```mermaid
graph TD
    A[User Authentication] --> B{Role Assignment}
    B -->|Merchant Level| C[Merchant Roles]
    B -->|Profile Level| D[Profile Roles]
    C --> E[Permission Check]
    D --> E
    E --> F[Access Grant/Deny]
    G[Internal System] --> H[INTERNAL_USER_MERCHANT_ID]
    H --> B
```

## Implementation Details

These constants are used throughout the router component to:
- Validate user role assignments during authentication
- Enforce access control policies
- Support role-based permission checking in API endpoints
- Maintain consistency across the system for role identification

The constants are defined as string slices (`&str`) for efficient usage and zero-copy operations where possible. [Reference: `hyperswitch/crates/router/src/consts/user_role.rs`](hyperswitch/crates/router/src/consts/user_role.rs)