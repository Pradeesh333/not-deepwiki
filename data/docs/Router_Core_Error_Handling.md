
# Router Core Error Handling

The Router Core Error Handling module provides a comprehensive framework for consistent error management across the Hyperswitch router. It defines custom error types, error transformation utilities, and response handlers to ensure standardized error responses and proper error propagation throughout the system.

## Overview

This module serves as the central error handling hub for the router, providing:
- Custom error types for different domains (customers, users, routing, etc.)
- Error transformation utilities for converting between error types
- HTTP response error handling with standardized error responses
- Extensions for common error operations like storage and connector errors

## Core Components

### Main Error Module (`errors.rs`)

The main module defines the foundational error types and type aliases:

```rust
// Type aliases for common error patterns
pub type RouterResult<T> = CustomResult<T, ApiErrorResponse>;
pub type RouterResponse<T> = CustomResult<services::ApplicationResponse<T>, ApiErrorResponse>;
pub type ApplicationResult<T> = error_stack::Result<T, ApplicationError>;
```

#### Key Error Enums

- **`AwsKmsError`**: Handles AWS KMS decryption and encoding failures
- **`WebhooksFlowError`**: Comprehensive webhook delivery and processing errors
- **`RoutingError`**: Payment routing algorithm and configuration errors
- **`ConditionalConfigError`**: Dynamic configuration loading errors
- **`NetworkTokenizationError`**: Network token service integration errors
- **`RevenueRecoveryError`**: Revenue recovery and retry logic errors

#### Payment Method Decryption Errors

Specialized error types for decrypting payment tokens:
- `ApplePayDecryptionError`
- `GooglePayDecryptionError` 
- `PazeDecryptionError`

Each covers certificate parsing, key derivation, and token validation failures.

### Customer Error Response (`customers_error_response.rs`)

Defines customer-specific error responses:

```rust
pub enum CustomersErrorResponse {
    CustomerRedacted,
    InternalServerError,
    InvalidRequestData { message: String },
    MandateActive,
    CustomerNotFound,
    CustomerAlreadyExists,
}
```

These errors implement `ResponseError` for automatic HTTP response conversion.

### User Errors (`user.rs`)

Comprehensive user management error handling:

```rust
pub enum UserErrors {
    InternalServerError,
    InvalidCredentials,
    UserNotFound,
    UserExists,
    LinkInvalid,
    UnverifiedUser,
    // ... extensive user-related errors
}
```

Includes authentication, authorization, role management, and theme-related errors with detailed error messages.

### Error Handlers (`error_handlers.rs`)

Provides middleware for handling HTTP errors:

```rust
pub fn custom_error_handlers<B: body::MessageBody + 'static>(
    res: ServiceResponse<B>,
) -> actix_web::Result<ErrorHandlerResponse<B>>
```

Maps HTTP status codes to appropriate `ApiErrorResponse` types:
- 404 → `InvalidRequestUrl`
- 405 → `InvalidHttpMethod`
- Others → `InternalServerError`

### Error Transformers (`transformers.rs`)

Implements error transformation between different error types using the `ErrorSwitch` trait:

- `CustomersErrorResponse` → `ApiErrorResponse`
- `StorageError` → `CustomersErrorResponse`
- `ApiErrorResponse` → `CustomersErrorResponse`

### Error Utilities (`utils.rs`)

Provides extension traits for common error operations:

#### StorageErrorExt Trait

Extension for storage-related errors with methods:
- `to_not_found_response()` - Convert DB not found errors
- `to_duplicate_response()` - Convert unique violation errors

#### ConnectorErrorExt Trait

Extension for connector errors with specialized response methods:
- `to_payment_failed_response()`
- `to_refund_failed_response()`
- `to_setup_mandate_failed_response()`
- `to_dispute_failed_response()`
- `to_files_failed_response()`
- `to_vault_failed_response()`

Also includes webhook-specific handling with `allow_webhook_event_type_not_found()`.

## Error Flow Architecture

```mermaid
graph TD
    A[Service Layer] --> B[Error Occurs]
    B --> C{Error Type?}
    
    C -->|Storage Error| D[StorageErrorExt::to_*_response]
    C -->|Connector Error| E[ConnectorErrorExt::to_*_response]
    C -->|User Error| F[UserErrors::switch]
    C -->|Customer Error| G[CustomersErrorResponse]
    
    D --> H[ApiErrorResponse]
    E --> H
    F --> H
    G --> H
    
    H --> I[HTTP Response]
    
    J[Error Handlers Middleware] --> K[HTTP Status Code Mapping]
    K --> L[Default Error Response]
```

## Key Features

### 1. Consistent Error Responses

All errors eventually transform into `ApiErrorResponse` ensuring consistent API error format with proper HTTP status codes.

### 2. Domain-Specific Errors

Different domains (customers, users, routing) have their own error types for better error semantics and handling.

### 3. Error Context Preservation

Uses `error_stack` for maintaining error context and chain, preserving debugging information through transformations.

### 4. Macro-Based Error Creation

Convenience macros for common error patterns:
- `capture_method_not_supported!`
- `unimplemented_payment_method!`

### 5. Feature-Gated Errors

Some error types are conditionally compiled based on feature flags:
- `UserErrors` - with `olap` feature
- `RevenueRecoveryError` - with `revenue_recovery` and `v2` features

## Usage Examples

### Handling Storage Errors

```rust
use crate::core::errors::utils::StorageErrorExt;

// Convert storage errors to appropriate responses
result.to_not_found_response(CustomersErrorResponse::CustomerNotFound)
      .to_duplicate_response(CustomersErrorResponse::CustomerAlreadyExists)
```

### Handling Connector Errors

```rust
use crate::core::errors::utils::ConnectorErrorExt;

// Transform connector errors to payment failures
connector_result.to_payment_failed_response()
```

### Creating Custom Errors

```rust
use crate::core_errors;

// Using macros for common patterns
return Err(errors::ConnectorError::NotSupported {
    message: "capture for selected payment method".to_string(),
    connector: "stripe".to_string(),
}.into());
```

## References

- Core error definitions: `hyperswitch/crates/router/src/core/errors.rs`
- Customer error responses: `hyperswitch/crates/router/src/core/errors/customers_error_response.rs`
- User error types: `hyperswitch/crates/router/src/core/errors/user.rs`
- Error transformation utilities: `hyperswitch/crates/router/src/core/errors/transformers.rs`
- Error handling extensions: `hyperswitch/crates/router/src/core/errors/utils.rs`
- HTTP error handlers: `hyperswitch/crates/router/src/core/errors/error_handlers.rs`

This module ensures that all errors across the router are handled consistently, providing clear error messages to clients while maintaining sufficient context for debugging and monitoring.