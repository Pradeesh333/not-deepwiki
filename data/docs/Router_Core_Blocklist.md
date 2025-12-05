
# Router Core Blocklist Module

The Router Core Blocklist module provides comprehensive blocklist management functionality within the Hyperswitch payment router. It enables merchants to block specific payment methods, card BINs, and fingerprints to prevent fraudulent transactions and manage payment risks effectively.

## Core Components

### Main Module (`blocklist.rs`)

The main blocklist module orchestrates all blocklist operations through four primary API endpoints:

```rust
// Add entries to blocklist
pub async fn add_entry_to_blocklist(
    state: SessionState,
    platform: domain::Platform,
    body: api_blocklist::AddToBlocklistRequest,
) -> RouterResponse<api_blocklist::AddToBlocklistResponse>

// Remove entries from blocklist  
pub async fn remove_entry_from_blocklist(
    state: SessionState,
    platform: domain::Platform,
    body: api_blocklist::DeleteFromBlocklistRequest,
) -> RouterResponse<api_blocklist::DeleteFromBlocklistResponse>

// List all blocklist entries
pub async fn list_blocklist_entries(
    state: SessionState,
    platform: domain::Platform,
    query: api_blocklist::ListBlocklistQuery,
) -> RouterResponse<Vec<api_blocklist::BlocklistResponse>>

// Toggle blocklist guard status
pub async fn toggle_blocklist_guard(
    state: SessionState,
    platform: domain::Platform,
    query: api_blocklist::ToggleBlocklistQuery,
) -> RouterResponse<api_blocklist::ToggleBlocklistResponse>
```

Each function extracts the merchant ID from the platform context and delegates to utility functions for the actual implementation [^1].

### Utility Functions (`utils.rs`)

The utilities module contains the core business logic for blocklist operations:

#### Blocklist Entry Management

- **`insert_entry_into_blocklist`**: Handles adding new entries with validation for different blocklist types:
  - Card BIN (6 digits)
  - Extended Card BIN (8 digits) 
  - Payment method fingerprints

- **`delete_entry_from_blocklist`**: Removes entries from the blocklist by fingerprint ID or BIN

- **`list_blocklist_entries_for_merchant`**: Retrieves paginated blocklist entries filtered by data kind

- **`duplicate_check_insert_bin`**: Validates BIN format and prevents duplicate entries

#### Payment Validation

The critical function `should_payment_be_blocked` validates incoming payments against the blocklist:

```rust
pub async fn should_payment_be_blocked(
    state: &SessionState,
    platform: &domain::Platform,
    payment_method_data: &Option<domain::PaymentMethodData>,
) -> CustomResult<bool, errors::ApiErrorResponse>
```

This function:
1. Retrieves merchant-specific fingerprint secret
2. Generates fingerprints for card numbers, card BINs, and extended BINs
3. Performs concurrent database lookups against all blocklist types
4. Returns `true` if any match is found

#### Payment Processing Integration

The `validate_data_for_blocklist` function integrates blocklist validation into the payment flow by:
1. Checking if payment should be blocked
2. Updating payment intent and attempt status if blocked
3. Generating payment fingerprints if not blocked

### Fingerprint Generation (`transformers.rs`)

The transformers module handles secure fingerprint generation through the vault service:

#### Key Functions

- **`generate_fingerprint`**: Creates cryptographic fingerprints for card numbers using JWE/JWS encryption
- **`generate_fingerprint_request`**: Builds encrypted requests for the vault service
- **`decrypt_generate_fingerprint_response_payload`**: Decrypts and verifies vault responses

The fingerprint generation process uses a sophisticated encryption flow:
1. Signs the payload with JWS using the merchant's private key
2. Encrypts the signed payload with JWE using the vault's public key
3. Sends to vault service for fingerprint generation
4. Decrypts and verifies the response

## Data Flow

```mermaid
graph TD
    A[Payment Request] --> B{Blocklist Guard Enabled?}
    B -->|No| C[Process Payment]
    B -->|Yes| D[Generate Fingerprints]
    D --> E[Check Blocklist Database]
    E --> F{Match Found?}
    F -->|Yes| G[Block Payment - Update Status]
    F -->|No| H[Continue Processing]
    G --> I[Return Block Response]
    
    J[Admin Request] --> K{Operation Type}
    K -->|Add| L[Validate & Insert Entry]
    K -->|Remove| M[Delete Entry]
    K -->|List| N[Query Entries]
    K -->|Toggle| O[Update Guard Status]
    
    L --> P[Database Update]
    M --> P
    O --> P
    N --> Q[Return Results]
```

## Blocklist Types

The system supports three types of blocklist entries:

1. **Card BIN**: First 6 digits of card number
2. **Extended Card BIN**: First 8 digits of card number  
3. **Payment Method Fingerprint**: Cryptographic hash of full card number

Each type is validated separately before insertion:
- Card BIN must be exactly 6 numeric digits
- Extended Card BIN must be exactly 8 numeric digits
- Fingerprints are validated against existing entries to prevent duplicates

## Configuration Management

The module uses merchant-specific configuration keys for:

- **Blocklist Guard Status**: `blocklist_guard_{merchant_id}`
- **Fingerprint Secret**: `merchant_fingerprint_secret_{merchant_id}`

Fingerprint secrets are auto-generated on first use if not present, stored securely in the database.

## Error Handling

The module implements comprehensive error handling with specific error types:
- **PreconditionFailed**: Attempting to add duplicate entries
- **InvalidDataFormat**: Malformed BIN numbers
- **GenericNotFoundError**: Non-existent entries
- **InternalServerError**: Database or vault service failures

All functions properly propagate errors with contextual information for debugging.

## Security Considerations

- All fingerprint operations use encrypted communication with the vault service
- Merchant-specific secrets ensure isolation between tenants
- JWE/JWS encryption provides end-to-end security for sensitive card data
- Database operations use proper transaction handling

---

## References

[^1]: Main module functions in `hyperswitch/crates/router/src/core/blocklist.rs`

[^2]: Utility functions and validation logic in `hyperswitch/crates/router/src/core/blocklist/utils.rs`

[^3]: Fingerprint generation and vault integration in `hyperswitch/crates/router/src/core/blocklist/transformers.rs`