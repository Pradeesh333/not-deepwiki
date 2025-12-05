
# Verification Module

The Verification Module handles the verification processes within the HyperSwitch payment system, with a primary focus on Apple Pay merchant domain verification. This module ensures that merchant domains are properly verified with Apple's systems and maintains a record of verified domains in the database.

## Overview

The verification module provides functionality for:
- Apple Pay merchant domain verification through Apple's APIs
- Managing verified domains in the merchant connector account
- Retrieving previously verified domains for a merchant
- Certificate-based authentication with Apple's verification endpoints

## Core Components

### Main Verification Handler (`verification.rs`)

The main verification logic is implemented in `hyperswitch/crates/router/src/core/verification.rs` and contains:

#### Key Functions

1. **`verify_merchant_creds_for_applepay`**
   - Handles the complete Apple Pay merchant verification flow
   - Constructs and sends requests to Apple's verification endpoint
   - Updates the merchant connector account with newly verified domains
   - Returns a response indicating verification status

2. **`get_verified_apple_domains_with_mid_mca_id`**
   - Retrieves already verified domains for a specific merchant and connector account
   - Supports both v1 and v2 database schema variants

#### Configuration Constants

```rust
const APPLEPAY_INTERNAL_MERCHANT_NAME: &str = "Applepay_merchant";
```

### Utilities (`utils.rs`)

The utility functions in `hyperswitch/crates/router/src/core/verification/utils.rs` provide:

1. **`check_existence_and_add_domain_to_db`**
   - Validates and adds new domains to the merchant connector account
   - Prevents duplicate domain entries
   - Supports both v1 and v2 database schema variants

2. **`log_applepay_verification_response_if_error`**
   - Enhanced error logging for Apple Pay verification responses
   - Provides detailed error context for debugging

3. **`check_if_profile_id_is_present_in_payment_intent`**
   - Profile validation for payment intents (feature-dependent implementation)

### API Models (`api_models/src/lib.rs`, `api_models/src/verifications.rs`)

The API models define the data structures for verification requests and responses:

#### Request/Response Structures

```rust
// Request from merchant with domains to verify
pub struct ApplepayMerchantVerificationRequest {
    pub domain_names: Vec<String>,
    pub merchant_connector_account_id: MerchantConnectorAccountId,
}

// Internal config sent to Apple
pub struct ApplepayMerchantVerificationConfigs {
    pub domain_names: Vec<String>,
    pub encrypt_to: String,
    pub partner_internal_merchant_identifier: String,
    pub partner_merchant_name: String,
}

// Response returned to merchant
pub struct ApplepayMerchantResponse {
    pub status_message: String,
}

// Response with verified domains
pub struct ApplepayVerifiedDomainsResponse {
    pub verified_domains: Vec<String>,
}
```

## Data Flow

```mermaid
sequenceDiagram
    participant Merchant
    participant VerificationModule
    participant AppleAPI
    participant Database

    Merchant->>VerificationModule: Verify domain
    VerificationModule->>Database: Get merchant config
    VerificationModule->>Database: Get merchant key store
    VerificationModule->>VerificationModule: Build Apple verification request
    VerificationModule->>AppleAPI: POST verification request (with certificates)
    AppleAPI-->>VerificationModule: Verification response
    
    alt Verification Success
        VerificationModule->>Database: Update verified domains
        VerificationModule-->>Merchant: Success response
    else Verification Failed
        VerificationModule-->>Merchant: Error response
    end
```

## Key Features

### Certificate-Based Authentication

The module uses mutual TLS authentication when communicating with Apple's verification endpoints:

```rust
let apple_pay_merch_verification_req = services::RequestBuilder::new()
    .add_certificate(Some(cert_data))
    .add_certificate_key(Some(key_data))
    .build();
```

### Domain Deduplication

The system ensures no duplicate domains are stored in the database:

```rust
let mut new_verified_domains: Vec<String> = domain_from_req
    .into_iter()
    .filter(|req_domain| !already_verified_domains.contains(req_domain))
    .collect();
```

### Version-Agnostic Database Operations

The module supports both v1 and v2 database schemas through conditional compilation:

```rust
#[cfg(feature = "v1")]
let merchant_connector_account = state
    .store
    .find_by_merchant_connector_account_merchant_id_merchant_connector_id(/*...*/);

#[cfg(feature = "v2")]
let merchant_connector_account = state
    .store
    .find_merchant_connector_account_by_id(/*...*/);
```

## Error Handling

The module implements comprehensive error handling:
- Logs detailed verification errors for debugging
- Returns appropriate error responses to merchants
- Uses `error_stack` for proper error context propagation

## Configuration Requirements

The module requires the following configuration:
- `applepay_merchant_configs` with:
  - `common_merchant_identifier`
  - `merchant_cert` (certificate data)
  - `merchant_cert_key` (private key)
  - `applepay_endpoint` (Apple's verification API endpoint)

## References

- Core verification logic: [`hyperswitch/crates/router/src/core/verification.rs`](hyperswitch/crates/router/src/core/verification.rs)
- Utility functions: [`hyperswitch/crates/router/src/core/verification/utils.rs`](hyperswitch/crates/router/src/core/verification/utils.rs)
- API models: [`hyperswitch/crates/api_models/src/verifications.rs`](hyperswitch/crates/api_models/src/verifications.rs)