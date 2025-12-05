
# User Constants Module

The User Constants module defines all the static configuration values used throughout the user management system in Hyperswitch. These constants govern validation rules, authentication parameters, pagination limits, and Redis key configurations for user-related operations.

## Overview

This module serves as a centralized location for user-related constants, ensuring consistency across the application and providing a single source of truth for user management configurations. The constants are primarily used for input validation, security controls, and caching mechanisms.

## Key Constants Categories

### User Name and Company Name Validation

```rust
pub const MAX_NAME_LENGTH: usize = 70;
pub const MAX_COMPANY_NAME_LENGTH: usize = MAX_ALLOWED_MERCHANT_NAME_LENGTH;
```

- **MAX_NAME_LENGTH**: Sets the maximum allowed length for user names at 70 characters
- **MAX_COMPANY_NAME_LENGTH**: Inherits the maximum merchant name length, maintaining consistency between company and merchant name validation since merchant names are derived from company names

### Password Security

```rust
pub const MAX_PASSWORD_LENGTH: usize = 70;
pub const MIN_PASSWORD_LENGTH: usize = 8;
```

Enforces password complexity requirements:
- Passwords must be between 8 and 70 characters in length
- These constants are used throughout the authentication system to validate user passwords

### Two-Factor Authentication (2FA) Configuration

#### TOTP (Time-based One-Time Password)
```rust
pub const TOTP_DIGITS: usize = 6;
pub const TOTP_VALIDITY_DURATION_IN_SECONDS: u64 = 30;
pub const TOTP_TOLERANCE: u8 = 1;
pub const TOTP_MAX_ATTEMPTS: u8 = 4;
```

- **TOTP_DIGITS**: 6-digit authentication codes
- **TOTP_VALIDITY_DURATION_IN_SECONDS**: Each TOTP code remains valid for 30 seconds
- **TOTP_TOLERANCE**: Allows one TOTP before and after the current time for network delays
- **TOTP_MAX_ATTEMPTS**: Users have maximum 4 attempts to enter a correct TOTP code

#### Recovery Codes
```rust
pub const RECOVERY_CODES_COUNT: usize = 8;
pub const RECOVERY_CODE_LENGTH: usize = 8; // Excludes hyphens
pub const RECOVERY_CODE_MAX_ATTEMPTS: u8 = 4;
```

- **RECOVERY_CODES_COUNT**: Generates 8 recovery codes per user
- **RECOVERY_CODE_LENGTH**: Each recovery code is 8 characters long
- **RECOVERY_CODE_MAX_ATTEMPTS**: Maximum 4 attempts for recovery code authentication

### Redis Caching Configuration

#### Redis Key Prefixes
```rust
pub const REDIS_TOTP_PREFIX: &str = "TOTP_";
pub const REDIS_RECOVERY_CODE_PREFIX: &str = "RC_";
pub const REDIS_TOTP_SECRET_PREFIX: &str = "TOTP_SEC_";
pub const REDIS_TOTP_ATTEMPTS_PREFIX: &str = "TOTP_ATTEMPTS_";
pub const REDIS_RECOVERY_CODE_ATTEMPTS_PREFIX: &str = "RC_ATTEMPTS_";
pub const REDIS_SSO_PREFIX: &str = "SSO_";
```

These prefixes are used to create unique Redis keys for caching:
- TOTP codes and secrets
- Recovery codes
- Authentication attempt tracking
- Single Sign-On (SSO) sessions

#### TTL (Time-To-Live) Settings
```rust
pub const REDIS_TOTP_SECRET_TTL_IN_SECS: i64 = 15 * 60; // 15 minutes
pub const REDIS_TOTP_ATTEMPTS_TTL_IN_SECS: i64 = 5 * 60; // 5 minutes
pub const REDIS_RECOVERY_CODE_ATTEMPTS_TTL_IN_SECS: i64 = 10 * 60; // 10 minutes
pub const REDIS_SSO_TTL: i64 = 5 * 60; // 5 minutes
```

Defines cache expiration periods for different types of data stored in Redis, balancing security with user experience.

### Organization and Profile Management

```rust
pub const ORG_LIST_LIMIT_FOR_TENANT: u32 = 20;
pub const DEFAULT_PROFILE_NAME: &str = "default";
pub const DEFAULT_PRODUCT_TYPE: common_enums::MerchantProductType = 
    common_enums::MerchantProductType::Orchestration;
```

- **ORG_LIST_LIMIT_FOR_TENANT}: Limits organization list results to 20 for tenant-level users
- **DEFAULT_PROFILE_NAME**: Sets the default profile name to "default"
- **DEFAULT_PRODUCT_TYPE**: Configures the default merchant product type as Orchestration

## Security and Rate Limiting

The module implements several security measures through these constants:

1. **Brute Force Protection**: Attempt limits for TOTP (4) and recovery codes (4) prevent exhaustive attacks
2. **Session Management**: Redis TTL values ensure temporary authentication data expires appropriately
3. **Input Validation**: Length constraints prevent buffer overflow attacks and ensure data integrity
4. **Network Tolerance**: TOTP tolerance accommodates clock skew and network delays without compromising security

## Data Flow Integration

These constants are integrated into various authentication and user management flows:

1. **Registration Flow**: Validates name, company, and password inputs against length constraints
2. **2FA Setup**: Configures TOTP parameters and generates recovery codes based on defined counts and lengths
3. **Authentication**: Enforces attempt limits and TTL values during login attempts
4. **SSO Integration**: Manages single sign-on sessions with appropriate Redis prefix and TTL configurations
5. **Organization Management**: Controls pagination for tenant-level organization listings

## Reference

These constants are defined in `hyperswitch/crates/router/src/consts/user.rs` and are imported by various user management modules throughout the Hyperswitch application.