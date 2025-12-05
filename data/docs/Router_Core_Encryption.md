
# Router Core Encryption

The Router Core Encryption module handles the secure transfer of encryption keys between the database and the key management service for both merchant and user data. This module ensures that sensitive encryption keys are properly encoded and transferred to maintain data security and compliance.

## Overview

This module provides functionality to:
- Retrieve encryption key stores from the database
- Encode raw encryption keys using Base64
- Transfer encoded keys to the external key management service
- Handle key transfers for both merchants and users concurrently

## Key Components

### Core Functions

#### `transfer_encryption_key`
Initiates the encryption key transfer process for merchants. This function:
- Retrieves all key stores from the database for a specified merchant
- Supports pagination with `from` and `limit` parameters
- Delegates the actual transfer to `send_request_to_key_service_for_merchant`

```rust
pub async fn transfer_encryption_key(
    state: &SessionState,
    req: MerchantKeyTransferRequest,
) -> errors::CustomResult<usize, errors::ApiErrorResponse>
```

#### `send_request_to_key_service_for_merchant`
Handles the batch transfer of merchant encryption keys to the key management service:
- Encodes each key using Base64 encoding
- Creates an `EncryptionTransferRequest` with merchant identifier
- Transfers each key sequentially to the key manager
- Returns the total count of transferred keys

```rust
pub async fn send_request_to_key_service_for_merchant(
    state: &SessionState,
    keys: Vec<MerchantKeyStore>,
) -> errors::CustomResult<usize, errors::ApiErrorResponse>
```

#### `send_request_to_key_service_for_user`
Manages concurrent transfer of user encryption keys:
- Uses `futures::future::try_join_all` for parallel processing
- Encodes user keys using Base64
- Creates requests with user identifiers
- Transfers all keys concurrently for improved performance

```rust
pub async fn send_request_to_key_service_for_user(
    state: &SessionState,
    keys: Vec<UserKeyStore>,
) -> errors::CustomResult<usize, errors::ApiErrorResponse>
```

## Data Flow

```mermaid
graph TD
    A[MerchantKeyTransferRequest] --> B[transfer_encryption_key]
    B --> C[Get All Key Stores from DB]
    C --> D[send_request_to_key_service_for_merchant]
    D --> E[Encode Key with Base64]
    E --> F[Create EncryptionTransferRequest]
    F --> G[transfer_key_to_key_manager]
    
    H[UserKeyStore Vector] --> I[send_request_to_key_service_for_user]
    I --> J[Concurrent Key Processing]
    J --> K[Encode Each Key]
    K --> L[Create Transfer Requests]
    L --> M[Parallel transfer_key_to_key_manager]
    
    G --> N[Key Manager Service]
    M --> N
```

## Error Handling

The module implements comprehensive error handling using the `error-stack` crate:
- Database errors are converted to `InternalServerError`
- Key manager transfer errors are also mapped to `InternalServerError`
- All functions return `CustomResult` with appropriate error types

## Dependencies

### External Crates
- `api_models`: For `MerchantKeyTransferRequest` type
- `base64`: For key encoding operations
- `common_utils`: Provides key manager integration utilities
- `error_stack`: For structured error handling
- `hyperswitch_domain_models`: Contains merchant key store models
- `masking`: For secure key exposure
- `futures`: For concurrent operations

### Internal Dependencies
- `SessionState`: Application state management
- `MerchantKeyStore` & `UserKeyStore`: Domain models for key storage
- `EncryptionTransferRequest` & `Identifier`: Key manager communication types

## Security Considerations

- All raw encryption keys are exposed through a secure interface before encoding
- Base64 encoding ensures safe transport of binary key data
- Keys are transferred securely to the external key management service
- The module maintains separation between database operations and key management

## References

- [encryption.rs](hyperswitch/crates/router/src/core/encryption.rs) - Source implementation