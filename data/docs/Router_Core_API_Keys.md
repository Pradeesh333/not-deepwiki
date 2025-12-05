
# Router Core API Keys

This module provides the core functionality for managing API keys within the Hyperswitch router system. It handles the complete lifecycle of API keys including creation, retrieval, updates, revocation, and expiry management with automated notifications.

## Overview

The API key management system employs several security measures:
- **Hashed Storage**: API keys are never stored in plaintext - only BLAKE3 keyed hashes are persisted
- **Secure Generation**: Cryptographically secure random strings with environment prefixes
- **Expiry Management**: Automated email reminders for expiring keys (with `email` feature)
- **Authentication Integration**: Seamless integration with the authentication decision system

## Core Components

### Key Types

#### PlaintextApiKey
Represents an API key in its raw, unhashed form. Used only during key generation and immediately before returning to the user.

```rust
pub struct PlaintextApiKey(StrongSecret<String>);
```

Key methods:
- `new(length)`: Generates a new cryptographically secure API key with environment prefix
- `new_key_id()`: Creates a unique key identifier with environment prefix
- `prefix()`: Returns the first 12 characters for identification
- `keyed_hash(key)`: Creates a BLAKE3 keyed hash for secure storage

#### HashedApiKey
Represents the securely hashed version of an API key for storage in the database.

```rust
#[derive(Debug, PartialEq, Eq)]
pub struct HashedApiKey(String);
```

### Hash Key Management

The system uses a singleton pattern to manage the global hash key:

```rust
static HASH_KEY: OnceCell<StrongSecret<[u8; PlaintextApiKey::HASH_KEY_LEN]>>>
```

The hash key is initialized from configuration and must be a 32-byte hex-encoded string. BLAKE3 was chosen over password hashing algorithms for performance reasons, as API key verification happens on every request.

## API Operations

### Create API Key

```rust
pub async fn create_api_key(
    state: SessionState,
    api_key: api::CreateApiKeyRequest,
    key_store: domain::MerchantKeyStore,
) -> RouterResponse<api::CreateApiKeyResponse>
```

**Process Flow:**
1. Generate new plaintext API key and key ID
2. Create BLAKE3 hash of the key using the global hash key
3. Store hashed key with metadata in database
4. Register key with authentication decision system
5. Schedule expiry reminder emails (if expiry is set)
6. Return the plaintext key (only time it's exposed)

### Retrieve API Key

```rust
pub async fn retrieve_api_key(
    state: SessionState,
    merchant_id: MerchantId,
    key_id: ApiKeyId,
) -> RouterResponse<api::RetrieveApiKeyResponse>
```

Retrieves API key metadata without exposing the actual key value.

### Update API Key

```rust
pub async fn update_api_key(
    state: SessionState,
    api_key: api::UpdateApiKeyRequest,
) -> RouterResponse<api::RetrieveApiKeyResponse>
```

Updates API key metadata and manages expiry reminder tasks:
- Updates existing expiry reminders if key still has an expiry
- Creates new expiry reminder if previously set to never expire
- Revokes expiry reminder if expiry is removed

### Revoke API Key

```rust
pub async fn revoke_api_key(
    state: SessionState,
    merchant_id: MerchantId,
    key_id: &ApiKeyId,
) -> RouterResponse<api::RevokeApiKeyResponse>
```

Permanently revokes an API key:
- Marks key as revoked in database
- Removes key from authentication decision system
- Cancels any pending expiry reminder tasks

### List API Keys

```rust
pub async fn list_api_keys(
    state: SessionState,
    merchant_id: MerchantId,
    limit: Option<i64>,
    offset: Option<i64>,
) -> RouterResponse<Vec<api::RetrieveApiKeyResponse>>
```

Paginated listing of all API keys for a merchant.

## Expiry Management (Email Feature)

When the `email` feature is enabled, the system provides automated expiry notifications:

### Process Tracker Integration

Each API key with an expiry date creates a process tracker entry that schedules reminder emails. The system:

1. Calculates initial reminder time using configured `expiry_reminder_days`
2. Tracks retry attempts for failed notifications
3. Updates schedule times for subsequent reminders
4. Cleans up tasks when keys are revoked or updated

### Key Functions

- `add_api_key_expiry_task`: Creates new expiry reminder task
- `update_api_key_expiry_task`: Updates existing task with new expiry
- `revoke_api_key_expiry_task`: Cancels reminder task for revoked keys

## Security Considerations

### Hash Algorithm Choice

The system uses BLAKE3 keyed hashing instead of password hashing algorithms (like Argon2id or PBKDF2) because:
- API key verification happens on every request, requiring fast hashing
- Generated keys are guaranteed to be unique across the system
- We control key generation, eliminating brute force concerns

### Key Generation

API keys follow the format: `{environment}_{random_string}`
- Environment prefix ensures no conflicts across deployments
- Cryptographically secure random generation ensures uniqueness
- Keys are generated with a configurable length (`API_KEY_LENGTH` constant)

### Memory Safety

- Plaintext keys are wrapped in `StrongSecret` type
- Hash keys use `OnceCell` for thread-safe initialization
- Keys are only exposed once during creation response

## Data Flow

```mermaid
graph TD
    A[Client Request] --> B{Operation Type}
    B -->|Create| C[Generate Plaintext Key]
    C --> D[Generate BLAKE3 Hash]
    D --> E[Store Hashed Key]
    E --> F[Register with Auth System]
    F --> G[Schedule Expiry Reminders]
    G --> H[Return Plaintext Key to Client]
    
    B -->|Update| I[Update Key Metadata]
    I --> J[Update Auth System]
    J --> K[Manage Expiry Tasks]
    
    B -->|Revoke| L[Mark as Revoked]
    L --> M[Remove from Auth System]
    M --> N[Cancel Expiry Tasks]
    
    B -->|Retrieve/List| O[Query Database]
    O --> P[Return Key Metadata]
```

## Error Handling

The module uses structured error handling with:
- `RouterResponse<T>` for operation results
- `errors::ApiErrorResponse` for consistent error types
- Detailed error context and printable attachments
- Specific handling for storage failures and not found cases

## Metrics

The system tracks key operations through metrics:
- `API_KEY_CREATED`: Counts successful key creation
- `API_KEY_REVOKED`: Counts key revocations
- `TASKS_ADDED_COUNT`: Tracks expiry reminder tasks created

## References

- File: [`hyperswitch/crates/router/src/core/api_keys.rs`](hyperswitch/crates/router/src/core/api_keys.rs)