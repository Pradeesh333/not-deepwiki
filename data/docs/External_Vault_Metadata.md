
# External Vault Metadata

The External Vault Metadata module provides a comprehensive framework for processing metadata from external vault services, with a focus on secure handling of sensitive connection configuration data. This module implements a processor pattern that allows for extensibility while maintaining strict security and validation standards.

## Overview

The module enables secure integration with external vault services by extracting, validating, and applying vault metadata to connection configurations. It currently supports VGS (Very Good Security) as the primary vault connector and provides a robust error handling system for metadata processing failures.

## Key Components

### VaultMetadataProcessor Trait

The core abstraction that defines the interface for all vault metadata processors:

```rust
pub trait VaultMetadataProcessor: Send + Sync {
    fn process_metadata(&self, connection_config: &mut ConnectionConfig) -> Result<(), VaultMetadataError>;
    fn vault_connector(&self) -> VaultConnectors;
}
```

This trait ensures thread-safe processing and requires implementations to specify their supported vault connector type.

### VaultMetadataError Enum

Comprehensive error handling for all vault metadata operations:

```rust
pub enum VaultMetadataError {
    Base64DecodingFailed(String),
    JsonParsingFailed(String),
    UnsupportedVaultConnector(String),
    InvalidUrl(String),
    MissingRequiredField(String),
    InvalidCertificateFormat(String),
    EmptyOrMalformedHeader,
    UrlValidationFailed { field: String, url: String, reason: String },
    CertificateValidationFailed(String),
    ProcessingFailed { connector: String, reason: String },
}
```

### ExternalVaultProxyMetadata Enum

A serde-compatible enum that represents different vault metadata formats:

```rust
#[derive(Debug, Clone, serde::Deserialize, serde::Serialize)]
#[serde(untagged)]
pub enum ExternalVaultProxyMetadata {
    VgsMetadata(VgsMetadata),
}
```

The `#[serde(untagged)]` attribute allows for flexible deserialization from different metadata formats.

### VgsMetadata Structure

Specific implementation for VGS vault metadata:

```rust
pub struct VgsMetadata {
    pub proxy_url: Url,
    pub certificate: Secret<String>,
}
```

This structure handles VGS-specific configuration including proxy URLs and CA certificates.

## Data Flow

```mermaid
graph TD
    A[Incoming Request Headers] --> B[Extract Vault Metadata Header]
    B --> C{Header Present?}
    C -->|No| D[Use Default Configuration]
    C -->|Yes| E[Decode Base64]
    E --> F{Valid Base64?}
    F -->|No| G[Log Error & Continue]
    F -->|Yes| H[Parse JSON]
    H --> I{Valid JSON?}
    I -->|No| J[Log Error & Continue]
    I -->|Yes| K[Create Metadata Processor]
    K --> L[Process Metadata]
    L --> M{Processing Successful?}
    M -->|No| N[Log Warning & Continue]
    M -->|Yes| O[Update Connection Config]
    O --> P[Remove Metadata Header]
    P --> Q[Proceed with Request]
    G --> Q
    J --> Q
    N --> Q
    D --> Q
```

## Core Functions

### VaultMetadataFactory

The factory provides methods to create vault metadata processors from various sources:

#### from_base64_header()

Creates a processor from a base64-encoded metadata header value:

```rust
pub fn from_base64_header(base64_value: &str) -> Result<Box<dyn VaultMetadataProcessor>, VaultMetadataError>
```

This function performs comprehensive validation including:
- Input sanitization and size validation
- Base64 decoding with error context
- JSON parsing with detailed error reporting
- Size limits to prevent DoS attacks (1MB limit)

### VaultMetadataExtractor Trait

Provides methods to extract and apply vault metadata to connection configurations:

#### extract_and_apply_vault_metadata()

```rust
fn extract_and_apply_vault_metadata(&mut self, headers: &HashMap<String, Secret<String>>) -> Result<(), VaultMetadataError>
```

#### extract_and_apply_vault_metadata_with_fallback()

```rust
fn extract_and_apply_vault_metadata_with_fallback(&mut self, headers: &HashMap<String, Secret<String>>) -> bool
```

This method provides graceful error handling by returning a boolean success indicator instead of failing the entire request.

## Certificate Processing

The module includes intelligent certificate handling that supports both raw PEM format and base64-encoded certificates:

```rust
let decoded_cert = if cert_content.starts_with("-----BEGIN") {
    cert_content // Raw PEM format
} else {
    match BASE64_ENGINE.decode(&cert_content) {
        Ok(decoded_bytes) => String::from_utf8(decoded_bytes)?,
        Err(e) => return Err(VaultMetadataError::CertificateValidationFailed(format!("Failed to decode base64 certificate: {e}")))
    }
};
```

## Security Features

1. **Secure Data Handling**: All sensitive data is wrapped in `Secret<T>` types to prevent accidental exposure
2. **Comprehensive Validation**: Multiple layers of validation for URLs, certificates, and metadata structure
3. **Error Sanitization**: Error messages are designed to avoid leaking sensitive information
4. **Size Limits**: Protection against overly large metadata payloads
5. **Input Sanitization**: Trim and validate all input before processing

## Integration Points

The module integrates with the broader injector system through:

- **ConnectionConfig**: The target for applied metadata
- **EXTERNAL_VAULT_METADATA_HEADER**: The header key used to identify metadata
- **VaultConnectors**: Enum defining supported vault types

## Error Handling Strategy

The module employs a multi-layered error handling approach:

1. **Strict Mode**: `extract_and_apply_vault_metadata()` fails fast on errors
2. **Graceful Mode**: `extract_and_apply_vault_metadata_with_fallback()` logs errors but continues processing
3. **Detailed Logging**: Comprehensive logging at different levels for debugging and monitoring
4. **Error Context**: Error messages include relevant context for troubleshooting

## References

- [hyperswitch/crates/injector/src/vault_metadata.rs](hyperswitch/crates/injector/src/vault_metadata.rs) - Main implementation file
- [hyperswitch/crates/injector/src/lib.rs](hyperswitch/crates/injector/src/lib.rs) - Module exports and re-exports