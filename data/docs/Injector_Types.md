
# Injector Types

This module defines the core data structures and types for the injector service, which handles HTTP request processing with token replacement for external connector integrations. The types provide a comprehensive framework for managing secure communication with third-party payment processors and vault services.

## Core Components

### Enums

#### ContentType
Defines supported HTTP content types for request formatting:
- `ApplicationJson`
- `ApplicationXWwwFormUrlencoded` 
- `ApplicationXml`
- `TextXml`
- `TextPlain`

#### HttpMethod
Enumerates HTTP methods supported by the injector:
- `GET`
- `POST`
- `PUT`
- `PATCH`
- `DELETE`

#### VaultConnectors
Specifies supported vault providers for token management:
- `VGS` (Very Good Security) - Currently the primary supported connector

The enum structure allows for future extensibility to support additional vault providers without breaking API compatibility.

### Key Data Structures

#### TokenData
Contains vault-specific information for secure token replacement:
```rust
pub struct TokenData {
    pub specific_token_data: SecretSerdeValue,
    pub vault_connector: VaultConnectors,
}
```

- `specific_token_data`: Encrypted token data retrieved from the vault
- `vault_connector`: Type of vault connector being used

#### ConnectorPayload
Holds the template to be processed with token references:
```rust
pub struct ConnectorPayload {
    pub template: String,
}
```

The template string contains token references in the format `{{$field_name}}` which get replaced with actual values during processing.

#### ConnectionConfig
Comprehensive HTTP connection configuration for external connectors:
```rust
pub struct ConnectionConfig {
    pub endpoint: String,
    pub http_method: HttpMethod,
    pub headers: HashMap<String, Secret<String>>,
    pub proxy_url: Option<Secret<String>>,
    pub backup_proxy_url: Option<Secret<String>>,
    pub client_cert: Option<Secret<String>>,
    pub client_key: Option<Secret<String>>,
    pub ca_cert: Option<Secret<String>>,
    pub insecure: Option<bool>,
    pub cert_password: Option<Secret<String>>,
    pub cert_format: Option<String>,
    pub max_response_size: Option<usize>,
}
```

Key features include:
- Full URL endpoint configuration
- Comprehensive TLS/mTLS support with client certificates
- Proxy configuration with backup support
- Response size limiting
- Header management with secret handling

#### InjectorRequest
The main request structure that combines all components:
```rust
pub struct InjectorRequest {
    pub token_data: TokenData,
    pub connector_payload: ConnectorPayload,
    pub connection_config: ConnectionConfig,
}
```

Provides a constructor method `new()` that simplifies request creation with sensible defaults.

#### InjectorResponse
Standardized response wrapper:
```rust
pub struct InjectorResponse {
    pub status_code: u16,
    pub headers: Option<HashMap<String, String>>,
    pub response: serde_json::Value,
}
```

### Trait Implementation

#### IntoInjectorResponse
Async trait for converting HTTP responses to standardized `InjectorResponse`:
```rust
#[async_trait]
pub trait IntoInjectorResponse {
    async fn into_injector_response(self) -> Result<InjectorResponse, crate::injector::core::InjectorError>;
}
```

Implemented for `reqwest::Response` to handle:
- Status code extraction
- Header mapping
- Response body parsing (JSON or text fallback)
- Error handling and logging

## Data Flow

```mermaid
graph TD
    A[InjectorRequest] --> B[Token Validation]
    B --> C[Template Processing]
    C --> D[HTTP Request Construction]
    D --> E[External Connector]
    E --> F[reqwest::Response]
    F --> G[IntoInjectorResponse Trait]
    G --> H[InjectorResponse]
    
    subgraph "Security Layer"
        I[VaultConnectors] --> J[TokenData]
        J --> K[Secret Handling]
    end
```

## Security Considerations

The types module emphasizes security through:
- Extensive use of `Secret<T>` wrapper types for sensitive data
- Support for mutual TLS authentication
- Optional certificate verification controls
- Proxy support for traffic routing
- Vault-based token management integration

## Usage Pattern

Typical usage involves creating an `InjectorRequest` with:
1. Token data from vault
2. Template string with token references
3. Connection configuration including endpoints and TLS settings

The request flows through the injector service, which processes tokens, constructs HTTP requests, and returns standardized responses via the `InjectorResponse` structure.

## References

- [hyperswitch/crates/injector/src/types.rs](hyperswitch/crates/injector/src/types.rs) - Complete type definitions and implementations