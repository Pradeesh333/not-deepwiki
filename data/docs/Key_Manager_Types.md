
# Key Manager Types

This module provides comprehensive type definitions and interfaces for key management operations, including encryption, decryption, and key lifecycle management within the hyperswitch ecosystem. The types facilitate secure handling of sensitive data through structured requests and responses that integrate with the key management service.

## Core Components

### Key Management State

The `KeyManagerState` struct maintains operational context for key management operations:

```rust
pub struct KeyManagerState {
    pub tenant_id: id_type::TenantId,
    pub global_tenant_id: id_type::TenantId,
    pub enabled: bool,
    pub url: String,
    pub client_idle_timeout: Option<u64>,
    #[cfg(feature = "km_forward_x_request_id")]
    pub request_id: Option<RequestId>,
    #[cfg(feature = "keymanager_mtls")]
    pub ca: Secret<String>,
    #[cfg(feature = "keymanager_mtls")]
    pub cert: Secret<String>,
    pub infra_values: Option<serde_json::Value>,
}
```

This structure encapsulates tenant-specific configurations, service endpoints, and optional features like request ID forwarding and mTLS authentication.

### Data Identifiers

The `Identifier` enum categorizes data contexts for key management operations:

```rust
#[derive(Serialize, Deserialize, Debug, Eq, PartialEq, Clone)]
#[serde(tag = "data_identifier", content = "key_identifier")]
pub enum Identifier {
    User(String),
    Merchant(id_type::MerchantId),
    UserAuth(String),
}
```

- **User**: Handles user-specific encryption contexts
- **Merchant**: Manages merchant-level encryption operations
- **UserAuth**: Dedicated to authentication-related encryption

## Encryption Operations

### Key Creation and Transfer

#### Encryption Creation Request
Used for initializing encryption contexts:
```rust
pub struct EncryptionCreateRequest {
    #[serde(flatten)]
    pub identifier: Identifier,
}
```

#### Key Transfer Request
Facilitates key migration between contexts:
```rust
pub struct EncryptionTransferRequest {
    #[serde(flatten)]
    pub identifier: Identifier,
    pub key: String,
}
```

### Data Encryption

#### Single Data Encryption
```rust
pub struct EncryptDataRequest {
    #[serde(flatten)]
    pub identifier: Identifier,
    pub data: DecryptedData,
}
```

#### Batch Data Encryption
```rust
pub struct BatchEncryptDataRequest {
    #[serde(flatten)]
    pub identifier: Identifier,
    pub data: DecryptedDataGroup,
}
```

The module provides convenient conversions from various secret types to encryption requests:
- `Secret<Vec<u8>, S>` → `EncryptDataRequest`
- `Secret<String, S>` → `EncryptDataRequest`
- `Secret<serde_json::Value, S>` → `EncryptDataRequest`

## Decryption Operations

### Data Decryption Requests

#### Single Data Decryption
```rust
pub struct DecryptDataRequest {
    #[serde(flatten)]
    pub identifier: Identifier,
    pub data: StrongSecret<String>,
}
```

#### Batch Data Decryption
```rust
pub struct BatchDecryptDataRequest {
    #[serde(flatten)]
    pub identifier: Identifier,
    pub data: FxHashMap<String, StrongSecret<String>>,
}
```

#### Transient Decryption (for internal operations)
```rust
pub struct TransientDecryptDataRequest {
    pub identifier: Identifier,
    pub data: StrongSecret<Vec<u8>>,
}
```

## Data Structures

### Protected Data Types

#### DecryptedData
Wraps raw byte data with base64 serialization:
```rust
pub struct DecryptedData(StrongSecret<Vec<u8>>);
```

- Serialized as base64 string for safe transport
- Maintains confidentiality through StrongSecret wrapper

#### EncryptedData
Represents encrypted content:
```rust
pub struct EncryptedData {
    pub data: StrongSecret<Vec<u8>>,
}
```

### Data Groupings

#### DecryptedDataGroup
```rust
pub struct DecryptedDataGroup(pub FxHashMap<String, DecryptedData>);
```

#### EncryptedDataGroup
```rust
pub struct EncryptedDataGroup(pub FxHashMap<String, EncryptedData>);
```

These structures enable batch processing of multiple data items within a single operation.

## Conversion Traits

### Tenant Resolution

The `GetKeymanagerTenant` trait enables automatic tenant resolution based on identifier type:

```rust
pub trait GetKeymanagerTenant {
    fn get_tenant_id(&self, state: &KeyManagerState) -> id_type::TenantId;
}
```

- User/UserAuth identifiers use `global_tenant_id`
- Merchant identifiers use the specific `tenant_id`

### Data Conversion

#### DecryptedDataConversion
Provides type-safe conversion from decrypted bytes to various formats:

```rust
pub trait DecryptedDataConversion<T: Clone, S: Strategy<T> + Send>: Sized {
    fn convert(
        value: &DecryptedData,
        encryption: Encryption,
    ) -> CustomResult<Self, errors::CryptoError>;
}
```

Supported conversions:
- `Vec<u8`> → `Encryptable<Secret<Vec<u8>, S>>`
- `String` → `Encryptable<Secret<String, S>>`
- `serde_json::Value` → `Encryptable<Secret<serde_json::Value, S>>`

#### ToEncryptable
Enables bidirectional conversion between structs and encryptable hashmaps:

```rust
pub trait ToEncryptable<T, S: Clone, E>: Sized {
    fn to_encryptable(self) -> FxHashMap<String, E>;
    fn from_encryptable(
        hashmap: FxHashMap<String, Encryptable<S>>,
    ) -> CustomResult<T, errors::ParsingError>;
}
```

## Response Types

### Encryption Responses
```rust
pub struct EncryptDataResponse {
    pub data: EncryptedData,
}

pub struct BatchEncryptDataResponse {
    pub data: EncryptedDataGroup,
}

pub struct DataKeyCreateResponse {
    #[serde(flatten)]
    pub identifier: Identifier,
    pub key_version: String,
}
```

### Decryption Responses
```rust
pub struct DecryptDataResponse {
    pub data: DecryptedData,
}

pub struct BatchDecryptDataResponse {
    pub data: DecryptedDataGroup,
}
```

## Data Flow

```mermaid
graph TD
    A[Client Application] --> B[Encryption Request]
    B --> C{Identifier Type}
    C -->|User| D[Global Tenant]
    C -->|Merchant| E[Specific Tenant]
    D --> F[Key Manager Service]
    E --> F
    F --> G[Encryption Operation]
    G --> H[Encrypted Response]
    H --> A
    
    A --> I[Decryption Request]
    I --> J{Identifier Type}
    J -->|User| D
    J -->|Merchant| E
    D --> F
    E --> F
    F --> K[Decryption Operation]
    K --> L[Decrypted Response]
    L --> A
```

## Feature Flags

The module conditionally includes functionality based on features:

- **`encryption_service`**: Enables logging for debugging
- **`km_forward_x_request_id`**: Supports request ID forwarding
- **`keymanager_mtls`**: Enables mTLS authentication with CA and certificate management

## Error Handling

The module uses `CustomResult` types for error handling:
- `CryptoError::DecodingFailed` for data conversion issues
- Integration with router's error handling system

## References

- [hyperswitch/crates/common_utils/src/types/keymanager.rs](hyperswitch/crates/common_utils/src/types/keymanager.rs)