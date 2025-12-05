
# Tokenization Module

The tokenization module provides secure storage and retrieval of payment information through vault tokens. It enables merchants to tokenize sensitive payment data, manage token lifecycle, and retrieve stored information securely.

## Overview

The tokenization system implements a secure vault-based approach where sensitive payment information is stored in an encrypted vault, and tokens are generated to reference this data. This compliance-focused architecture ensures that sensitive data never needs to be stored directly in merchant systems while maintaining accessibility through token-based lookups.

## Core Components

### Token Creation

The `create_vault_token_core` function handles the creation of new vault tokens:

```rust
pub async fn create_vault_token_core(
    state: SessionState,
    merchant_account: &domain::MerchantAccount,
    merchant_key_store: &domain::MerchantKeyStore,
    req: api_models::tokenization::GenericTokenizationRequest,
) -> RouterResponse<api_models::tokenization::GenericTokenizationResponse>
```

**Key Process Steps:**
1. Generate a unique `vault_id` using UUID v7
2. Create an `AddVaultRequest` payload with customer ID, vault ID, token data, and TTL
3. Encode and send the payload to the vault service via `pm_vault::call_to_vault`
4. Parse the response to retrieve the stored vault ID
5. Create a tokenization record linking merchant ID, customer ID, and vault ID
6. Store the tokenization record in the database
7. Return token details (ID, creation timestamp, and flag status)

### Token Deletion

The `delete_tokenized_data_core` function manages secure deletion of tokenized payment data:

```rust
pub async fn delete_tokenized_data_core(
    state: SessionState,
    platform: domain::Platform,
    token_id: &id_type::GlobalTokenId,
    payload: api_models::tokenization::DeleteTokenDataRequest,
) -> RouterResponse<api_models::tokenization::DeleteTokenDataResponse>
```

**Validation and Deletion Process:**
1. Retrieve the tokenization record by token ID
2. Validate customer ownership of the token
3. Check if the token is already disabled
4. Delete the payment method data from the vault
5. Update the tokenization record flag to `Disabled`
6. Return confirmation of successful deletion

### Token Data Retrieval

The `get_token_vault_core` function enables secure retrieval of tokenized payment data:

```rust
pub async fn get_token_vault_core(
    state: SessionState,
    merchant_account: &domain::MerchantAccount,
    merchant_key_store: &domain::MerchantKeyStore,
    query: id_type::GlobalTokenId,
) -> CustomResult<serde_json::Value, errors::ApiErrorResponse>
```

**Retrieval Process:**
1. Fetch the tokenization record by token ID
2. Verify the token is not disabled
3. Create a vault retrieval request with customer ID and vault ID
4. Retrieve the encrypted data from the vault
5. Return the decrypted payment data as JSON

## Data Flow

```mermaid
sequenceDiagram
    participant Client
    participant Tokenization
    participant Database
    participant Vault

    Note over Client,Vault: Token Creation Flow
    Client->>Tokenization: create_vault_token_core()
    Tokenization->>Tokenization: Generate vault_id
    Tokenization->>Vault: call_to_vault(AddVaultRequest)
    Vault-->>Tokenization: AddVaultResponse (vault_id)
    Tokenization->>Database: insert_tokenization()
    Tokenization-->>Client: TokenizationResponse

    Note over Client,Vault: Data Retrieval Flow
    Client->>Tokenization: get_token_vault_core(token_id)
    Tokenization->>Database: get_entity_id_vault_id_by_token_id()
    Database-->>Tokenization: TokenizationRecord
    Tokenization->>Vault: retrieve_value_from_vault()
    Vault-->>Tokenization: Encrypted data
    Tokenization-->>Client: Decrypted payment data

    Note over Client,Vault: Token Deletion Flow
    Client->>Tokenization: delete_tokenized_data_core()
    Tokenization->>Database: get_entity_id_vault_id_by_token_id()
    Database-->>Tokenization: TokenizationRecord
    Tokenization->>Vault: delete_payment_method_data_from_vault()
    Tokenization->>Database: update_tokenization_record()
    Tokenization-->>Client: DeleteTokenDataResponse
```

## Security Features

### Encryption and Encoding
- Uses GCM-AES256 encryption for payload encoding and decoding
- Implements secure message encoding traits for data transmission
- TTL-based storage control for vault entries

### Access Controls
- Merchant-specific token isolation through `merchant_id` association
- Customer ownership validation before data operations
- Token status verification (enabled/disabled checks)

### Audit Trail
- Creation and update timestamps for all tokenization records
- Global token ID generation with cell-based uniqueness
- Version tracking (currently supports API V2)

## Error Handling

The module implements comprehensive error handling with specific error types:
- `InternalServerError` for vault communication failures
- `TokenizationRecordNotFound` for invalid token IDs
- `UnprocessableEntity` for customer ownership mismatches
- `GenericNotFoundError` for disabled tokens

## Configuration Requirements

The tokenization module requires:
- `v2` feature flag compilation
- `tokenization_v2` feature flag for full functionality
- Vault service configuration (`state.conf.locker.ttl_for_storage_in_secs`)
- Cell information configuration for token ID generation

## Integration Points

- **Vault Service**: External secure storage service for encrypted payment data
- **Database**: Persistent storage for tokenization metadata and records
- **Authentication**: Integration with merchant key stores for authorization
- **Payment Methods**: Shared types and structures with payment method vault operations

## References

Implementation details available in: [hyperswitch/crates/router/src/core/tokenization.rs](hyperswitch/crates/router/src/core/tokenization.rs)