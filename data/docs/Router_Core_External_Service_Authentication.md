
# Router Core External Service Authentication

The router core external service authentication module provides comprehensive token management functionality for external services within the Hyperswitch payment platform. This module handles the complete lifecycle of external service tokens including generation, signing out, and verification.

## Overview

This authentication system enables secure interaction between external services and the platform by issuing JWT-based tokens that contain user and merchant identification information. The tokens are cryptographically signed and can be validated to ensure they haven't been tampered with or revoked.

## Core Components

### Token Types and Structures

The module works with several key data structures:

- **`ExternalServiceType`**: Enumeration defining different types of external services that can request authentication
- **`ExternalToken`**: JWT token containing user_id, merchant_id, and service type information
- **`UserFromToken`**: User context extracted from existing authentication tokens

### Authentication Flow

```mermaid
graph TD
    A[External Service Request] --> B[Generate Token]
    B --> C[Create ExternalToken]
    C --> D[Sign JWT with platform keys]
    D --> E[Return token to service]
    
    F[Service Access Attempt] --> G[Verify Token]
    G --> H[Decode JWT]
    H --> I[Check blacklist status]
    I --> J[Validate service type]
    J --> K[Verify user exists in DB]
    K --> L[Grant access]
```

## API Endpoints

### Token Generation

**`generate_external_token`**

Creates a new external service token for authenticated users.

**Parameters:**
- `state`: Application session state containing configuration and database connections
- `user`: Authenticated user information (user_id, merchant_id)
- `external_service_type`: Type of external service requesting the token

**Process:**
1. Creates a new `ExternalToken` with user identity and service type
2. Signs the token using platform's JWT configuration
3. Returns the signed token in a JSON response

**Response Structure:**
```rust
ExternalTokenResponse {
    token: String
}
```

### Token Signout

**`signout_external_token`**

Revokes an external service token by blacklisting the associated user.

**Parameters:**
- `state`: Application session state
- `json_payload`: Request containing the token to revoke

**Process:**
1. Decodes the JWT to extract user information
2. Adds the user_id to the blacklist database
3. Returns success status

### Token Verification

**`verify_external_token`**

Validates an external service token and returns user information.

**Parameters:**
- `state`: Application session state
- `json_payload`: Request containing the token to verify
- `external_service_type`: Expected service type for validation

**Process:**
1. Decodes and validates the JWT signature
2. Checks if the user is blacklisted (token revoked)
3. Validates that the token matches the expected service type
4. Retrieves user information from the database
5. Returns user details if all validations pass

**Response Structure:**
```rust
ExternalVerifyTokenResponse::Hypersense {
    user_id: String,
    merchant_id: String,
    name: Option<String>,
    email: String
}
```

## Error Handling

The module implements comprehensive error handling through the `error_stack` crate:

- **InternalServerError**: Returned when token generation or user lookup fails
- **Unauthorized**: Invalid JWT token or signature verification failure  
- **InvalidJwtToken**: Token is blacklisted or has been revoked

All errors include contextual information to aid in debugging and logging.

## Security Features

1. **JWT Signing**: Tokens are cryptographically signed using platform keys
2. **Blacklisting**: Revoked tokens cannot be used even if not expired
3. **Service Type Validation**: Tokens are restricted to specific service types
4. **User Verification**: Ensures the user exists in the database before granting access
5. **Token Expiration**: Built-in expiration time prevents long-lived token misuse

## Dependencies

The module integrates with several core system components:

- **Authentication services** (`authentication`): Provides JWT token handling and blacklist management
- **Database layer** (`global_store`): User information retrieval and storage
- **Configuration** (`state.conf`): JWT signing keys and platform settings
- **API models** (`external_service_auth_api`): Request/response structure definitions

## References

This implementation is located in `hyperswitch/crates/router/src/core/external_service_auth.rs` and forms part of the router's core authentication infrastructure, enabling secure external service integration within the Hyperswitch payment platform.