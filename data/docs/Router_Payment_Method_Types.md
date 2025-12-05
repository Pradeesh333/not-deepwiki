
# Router Payment Method Types

This module defines the core types and interfaces for handling payment methods within the Hyperswitch router, with particular focus on vaulting operations and network tokenization. The types provide a structured approach to managing sensitive payment data while maintaining security through proper abstraction and feature gating.

## Core Components

### Vaulting System

The vaulting system provides secure storage and retrieval of payment methods through a unified interface. Key components include:

#### VaultingInterface Trait

```rust
#[cfg(feature = "v2")]
pub trait VaultingInterface {
    fn get_vaulting_request_url() -> &'static str;
    fn get_vaulting_flow_name() -> &'static str;
}
```

This trait defines the contract for vaulting operations, with implementations for different vault types:
- `AddVault` - For adding new payment methods to the vault
- `GetVaultFingerprint` - For retrieving payment method fingerprints
- `VaultRetrieve` - For retrieving vaulted payment methods
- `VaultDelete` - For removing payment methods from the vault

#### Vault Operations Request/Response Types

```rust
pub struct AddVaultRequest<D> {
    pub entity_id: id_type::GlobalCustomerId,
    pub vault_id: domain::VaultId,
    pub data: D,
    pub ttl: i64,
}

pub struct AddVaultResponse {
    pub entity_id: Option<id_type::GlobalCustomerId>,
    pub vault_id: domain::VaultId,
    pub fingerprint_id: Option<String>,
}
```

## Network Tokenization

The module supports comprehensive network tokenization functionality for enhanced payment security:

### Token Generation and Management

```rust
pub struct CardNetworkTokenResponse {
    pub payload: Secret<String>, //encrypted payload
}

pub struct GenerateNetworkTokenResponsePayload {
    pub card_brand: api_enums::CardNetwork,
    pub card_fingerprint: Option<Secret<String>>,
    pub card_reference: String,
    pub correlation_id: String,
    pub customer_id: String,
    pub par: String,
    pub token: NetworkToken,
    pub token_expiry_month: Secret<String>,
    pub token_expiry_year: Secret<String>,
    pub token_isin: String,
    pub token_last_four: String,
    pub token_status: String,
}
```

### Authentication Details

```rust
pub struct AuthenticationDetails {
    pub cryptogram: Secret<String>,
    pub token: NetworkToken, //network token
}
```

## Payment Method Data Structures

### Card Data Representation

```rust
pub struct CardData {
    pub card_number: CardNumber,
    pub exp_month: Secret<String>,
    pub exp_year: Secret<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub card_security_code: Option<Secret<String>>,
}
```

### Order and API Payloads

```rust
pub struct OrderData {
    pub consent_id: String,
    pub customer_id: id_type::GlobalCustomerId,
}

pub struct ApiPayload {
    pub service: String,
    pub card_data: Secret<String>, //encrypted card data
    pub order_data: OrderData,
    pub should_send_token: bool,
}
```

## Token Lifecycle Management

### Token Status Checking

```rust
pub enum TokenStatus {
    Active,
    Inactive,
    Suspended,
    Expired,
    Deleted,
}

pub struct CheckTokenStatusResponsePayload {
    pub token_status: TokenStatus,
    pub token_expiry_month: Option<Secret<String>>,
    pub token_expiry_year: Option<Secret<String>>,
    pub card_last_four: Option<String>,
    pub card_expiry_month: Option<Secret<String>>,
    pub card_expiry_year: Option<Secret<String>>,
    pub token_last_four: Option<String>,
}
```

### Token Deletion

```rust
pub struct DeleteCardToken {
    pub card_reference: String, //network token requestor ref id
    pub customer_id: id_type::GlobalCustomerId,
}

pub enum DeleteNetworkTokenStatus {
    Success,
}
```

## Metadata Updates

The module includes functionality for updating payment method metadata:

```rust
pub struct NetworkTokenRequestorData {
    pub card_reference: String,
    pub customer_id: String,
    pub expiry_year: Secret<String>,
    pub expiry_month: Secret<String>,
}

impl NetworkTokenRequestorData {
    pub fn is_update_required(
        &self,
        data_stored_in_vault: api::payment_methods::CardDetailFromLocker,
    ) -> bool {
        !((data_stored_in_vault.expiry_year.unwrap_or_default() == self.expiry_year)
            && (data_stored_in_vault.expiry_month.unwrap_or_default() == self.expiry_month))
    }
}
```

## Feature-Based Architecture

The module uses Rust's conditional compilation to support different API versions and features:

- **v1 feature**: Supports legacy API structures using `id_type::CustomerId`
- **v2 feature**: Provides enhanced API support with `id_type::GlobalCustomerId` and `NetworkToken` types
- **tokenization_v2 feature**: Enables advanced tokenization capabilities

## Security Considerations

All sensitive data is properly secured using:
- `Secret<T>` wrapper types from the masking crate for sensitive information
- Encrypted payloads for network token operations
- Proper serialization controls with `#[serde(skip_serializing_if = "Option::is_none")]`

## Error Handling

The module includes comprehensive error handling structures:

```rust
pub struct NetworkTokenErrorInfo {
    pub code: String,
    pub developer_message: String,
}

pub struct NetworkTokenErrorResponse {
    pub error_message: Option<String>,
    pub error_info: NetworkTokenErrorInfo,
}
```

## References

- Main implementation: `hyperswitch/crates/router/src/types/payment_methods.rs`
- Depends on external crates: `api_models`, `cards`, `common_types`, `common_utils`, `hyperswitch_domain_models`, `masking`, `serde`