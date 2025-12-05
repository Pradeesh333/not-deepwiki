
# External Service Integrations

This module provides comprehensive integration capabilities with various external services essential for the payment processing platform. It handles interactions with cloud services, email providers, file storage systems, gRPC services, and secret management solutions through a unified, configurable interface.

## Architecture Overview

The external services module follows a modular architecture where each integration type is encapsulated in its own submodule with standardized interfaces for configuration, client creation, and operation execution. The design supports multiple implementations for the same service type (e.g., multiple email providers or storage backends) through trait-based abstractions.

```mermaid
graph TB
    APP[Application Layer] --> Managers[Service Managers]
    Managers --> Encryption[Encryption Management]
    Managers --> Secrets[Secrets Management]
    Managers --> Storage[File Storage]
    Managers --> Email[Email Services]
    Managers --> GRPC[gRPC Clients]
    Managers --> HTTP[HTTP Client]
    
    Encryption --> AWKMS[AWS KMS]
    Encryption --> NoEnc[No Encryption]
    
    Secrets --> HCVault[HashiCorp Vault]
    
    Storage --> S3[AWS S3]
    Storage --> FileSystem[Local FileSystem]
    
    Email --> SES[AWS SES]
    Email --> SMTP[SMTP]
    Email --> NoEmail[No Email]
    
    GRPC --> UCS[Unified Connector Service]
    GRPC --> DynamicRouting[Dynamic Routing]
    GRPC --> Recovery[Revenue Recovery]
    GRPC --> Health[Health Check]
```

## Core Components

### Service Managers

The managers module provides unified interfaces for managing different service implementations:

#### Encryption Management

Located in [`managers/encryption_management.rs`](hyperswitch/crates/external_services/src/managers/encryption_management.rs), this module handles encryption service selection and configuration.

**Configuration Options:**
- **AWS KMS**: Production-grade encryption using AWS Key Management Service
- **No Encryption**: Development/testing mode without encryption

```rust
#[derive(Debug, Clone, Default, serde::Deserialize)]
#[serde(tag = "encryption_manager")]
#[serde(rename_all = "snake_case")]
pub enum EncryptionManagementConfig {
    #[cfg(feature = "aws_kms")]
    AwsKms {
        aws_kms: aws_kms::core::AwsKmsConfig,
    },
    #[default]
    NoEncryption,
}
```

**Key Features:**
- Configuration validation for all encryption types
- Dynamic client instantiation based on configuration
- Unified interface trait `EncryptionManagementInterface`

#### Secrets Management

The secrets management system provides secure access to sensitive configuration and credentials from external vault systems.

### AWS KMS Integration

The AWS KMS module ([`aws_kms/core.rs`](hyperswitch/crates/external_services/src/aws_kms/core.rs)) provides comprehensive encryption and decryption capabilities using AWS Key Management Service.

**Core Client Operations:**

```rust
pub struct AwsKmsClient {
    inner_client: Client,
    key_id: Option<String>,
}

impl AwsKmsClient {
    // Encrypt data with optional key specification
    pub async fn encrypt(&self, data: impl AsRef<[u8]>) -> CustomResult<String, AwsKmsError>
    
    // Decrypt base64-encoded data
    pub async fn decrypt(&self, data: impl AsRef<[u8]>) -> CustomResult<String, AwsKmsError>
}
```

**Configuration:**
```rust
pub struct AwsKmsConfig {
    pub key_id: Option<String>,  // Optional KMS key identifier
    pub region: String,          // AWS region
}
```

**Monitoring & Metrics:**
- Encryption/decryption operation timing
- Failure counters for error tracking
- Base64 encoding/decoding error handling

### HashiCorp Vault Integration

The HashiCorp Vault module ([`hashicorp_vault/core.rs`](hyperswitch/crates/external_services/src/hashicorp_vault/core.rs)) enables secure secret management with support for different vault engines.

**Core Architecture:**
```rust
pub struct HashiCorpVault {
    client: VaultClient,
}

// Generic engine trait for different vault backends
pub trait Engine {
    type ReturnType<'b, T> where T: 'b, Self: 'b;
    fn read(client: &HashiCorpVault, location: String) -> Self::ReturnType<'_, String>;
}

// KV2 engine implementation
pub enum Kv2 {}
impl Engine for Kv2 {
    // Reads from KV2 store at mount:path:key format
    fn read(client: &HashiCorpVault, location: String) -> Self::ReturnType<'_, String>
}
```

**Configuration:**
```rust
pub struct HashiCorpVaultConfig {
    pub url: String,              // Vault server URL
    pub token: Secret<String>,    // Authentication token
}
```

**Data Retrieval:**
- Generic `fetch<En, I>()` method for type-safe secret retrieval
- Support for `Secret<String>` and `Vec<u8>` encoded data
- Automatic hex decoding for binary secrets

### Email Services

The email module provides multiple email delivery implementations with a unified interface.

#### AWS SES Implementation

The SES client ([`email/ses.rs`](hyperswitch/crates/external_services/src/email/ses.rs)) handles email delivery through Amazon Simple Email Service with advanced features:

**Key Features:**
- STS role-based authentication for enhanced security
- Proxy support for network environments
- Automatic credential refreshing
- HTML email content support

```rust
pub struct AwsSes {
    sender: String,
    ses_config: SESConfig,
    settings: EmailSettings,
}

pub struct SESConfig {
    pub email_role_arn: String,           // IAM role for email operations
    pub sts_role_session_name: String,    // STS session identifier
}
```

**Email Sending Process:**
1. Assume STS role for temporary credentials
2. Create SES client with proxy support if configured
3. Construct email message with HTML content
4. Send via SES API with proper error handling

#### SMTP and No-Email Implementations
- **SMTP**: Traditional SMTP server integration
- **No-Email**: Development/testing implementation that logs instead of sending

### File Storage Services

The file storage module ([`file_storage.rs`](hyperswitch/crates/external_services/src/file_storage.rs)) abstracts different storage backends behind a common interface.

**Storage Options:**
- **AWS S3**: Cloud object storage with full CRUD operations
- **FileSystem**: Local file system storage for development/testing

**Unified Interface:**
```rust
#[async_trait]
pub trait FileStorageInterface {
    async fn upload_file(&self, file_key: &str, file: Vec<u8>) -> CustomResult<(), FileStorageError>;
    async fn delete_file(&self, file_key: &str) -> CustomResult<(), FileStorageError>;
    async fn retrieve_file(&self, file_key: &str) -> CustomResult<Vec<u8>, FileStorageError>;
}
```

**AWS S3 Implementation:**
Located in [`file_storage/aws_s3.rs`](hyperswitch/crates/external_services/src/file_storage/aws_s3.rs):

```rust
pub struct AwsFileStorageConfig {
    pub region: String,        // AWS region
    pub bucket_name: String,   // S3 bucket name
}

pub struct AwsFileStorageClient {
    inner_client: Client,
    bucket_name: String,
}
```

### gRPC Services

The gRPC client module ([`grpc_client.rs`](hyperswitch/crates/external_services/src/grpc_client.rs)) provides communication with various microservices.

#### Unified Connector Service (UCS)

The UCS client ([`grpc_client/unified_connector_service.rs`](hyperswitch/crates/external_services/src/grpc_client/unified_connector_service.rs)) handles payment processing operations through external connector services.

**Core Operations:**
- Payment method token creation
- Payment authorization (granular and full)
- Customer creation
- Order creation
- Session token management
- Payment capture/cancel/repeat
- Webhook transformation
- Refund processing

**Authentication & Headers:**
```rust
pub struct ConnectorAuthMetadata {
    pub connector_name: String,
    pub auth_type: String,
    pub api_key: Option<Secret<String>>,
    pub key1: Option<Secret<String>>,
    pub key2: Option<Secret<String>>,
    pub api_secret: Option<Secret<String>>,
    pub auth_key_map: Option<HashMap<Currency, SecretSerdeValue>>,
    pub merchant_id: Secret<String>,
}
```

**Header Management:**
The system injects comprehensive metadata into gRPC requests including:
- Connector identification and authentication
- Merchant and lineage information
- External vault proxy metadata
- Request tracking IDs
- Shadow mode flags

#### Dynamic Routing & Health Check

Conditional modules for intelligent routing decisions based on service health and performance metrics.

#### Revenue Recovery

Automated retry and recovery logic for failed payment transactions with configurable strategies.

### HTTP Client Infrastructure

The HTTP client module ([`http_client/client.rs`](hyperswitch/crates/external_services/src/http_client/client.rs)) provides a robust foundation for external API communication.

**Key Features:**
- **Proxy Support**: HTTP/HTTPS proxy configuration with bypass rules
- **TLS/Mutual TLS**: Certificate-based authentication support
- **Connection Pooling**: Optimized connection reuse and management
- **Caching**: Proxy client caching for performance
- **Metrics**: Request tracking and performance monitoring

**Client Creation Logic:**
```rust
// Three-tier client creation:
// 1. Mutual TLS (client cert + key)
// 2. One-way TLS (CA certificate only)  
// 3. Default client (no certificates)
pub fn create_client(
    proxy_config: &Proxy,
    client_certificate: Option<Secret<String>>,
    client_certificate_key: Option<Secret<String>>,
    ca_certificate: Option<Secret<String>>,
) -> CustomResult<reqwest::Client, HttpClientError>
```

### Utility Functions

The utils module ([`utils.rs`](hyperswitch/crates/external_services/src/utils.rs)) provides helper functions for configuration parsing and data transformation.

**HashSet Deserialization:**
Custom deserializer for comma-separated configuration values into typed HashSets:

```rust
pub(crate) fn deserialize_hashset<'a, D, T>(deserializer: D) -> Result<HashSet<T>, D::Error>
where
    D: serde::Deserializer<'a>,
    T: Eq + std::str::FromStr + std::hash::Hash,
    <T as std::str::FromStr>::Err: std::fmt::Display,
```

## Configuration Patterns

All external service configurations follow consistent patterns:

1. **Feature-gated implementations** using Rust's `#[cfg(feature = "...")]`
2. **Validation methods** for runtime configuration verification
3. **Default variants** for development/testing scenarios
4. **Serde integration** for configuration file parsing
5. **Error handling** with detailed context and logging

## Error Handling

The module implements comprehensive error handling with:
- Specific error types for each service integration
- Context preservation through error stacks
- Structured logging for debugging
- Graceful degradation where possible

## Security Considerations

- **Credential Management**: Integration with secret management systems
- **Encryption**: Support for multiple encryption backends
- **Secure Communication**: TLS/mTLS for all external communications
- **Token Management**: Automatic credential refreshing where applicable
- **Audit Logging**: Comprehensive logging for security-relevant operations

## References

- [Core Module Structure](hyperswitch/crates/external_services/src/lib.rs)
- [AWS KMS Implementation](hyperswitch/crates/external_services/src/aws_kms/core.rs)
- [Email Services](hyperswitch/crates/external_services/src/email/ses.rs)
- [File Storage Interface](hyperswitch/crates/external_services/src/file_storage.rs)
- [gRPC Client Management](hyperswitch/crates/external_services/src/grpc_client.rs)
- [HTTP Client Infrastructure](hyperswitch/crates/external_services/src/http_client/client.rs)
- [HashiCorp Vault Integration](hyperswitch/crates/external_services/src/hashicorp_vault/core.rs)
- [Utility Functions](hyperswitch/crates/external_services/src/utils.rs)