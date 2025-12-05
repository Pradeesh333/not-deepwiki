
# Router Core Admin

The Router Core Admin module provides the core administrative functionality for managing merchants, connectors, and profiles within the Hyperswitch payment router system. This module handles the creation, update, retrieval, and deletion operations for various entities while ensuring proper validation, encryption, and routing configuration.

## Core Components

### Merchant Account Management

The module provides comprehensive merchant account management with support for different account types:

- **Standard Merchants**: Regular merchant accounts for processing payments
- **Connected Merchants**: Sub-merchant accounts under a platform
- **Platform Accounts**: Main accounts that can have connected merchants

#### Key Features:
- Merchant creation with automatic key generation and encryption
- Validation of merchant account types based on organization type
- Support for sub-merchant hierarchies
- KV storage scheme management (Redis/Postgres)
- Profile creation and management per merchant

```rust
// Merchant account creation flow
pub async fn create_merchant_account(
    state: SessionState,
    req: api::MerchantAccountCreate,
    org_data_from_auth: Option<authentication::AuthenticationDataWithOrg>,
) -> RouterResponse<api::MerchantAccountResponse>
```

### Organization Management

Organizations serve as containers for merchant accounts:

- **Standard Organizations**: Contain only standard merchants
- **Platform Organizations**: Can have platform and connected merchants

```rust
// Organization operations
pub async fn create_organization(
    state: SessionState,
    req: api::OrganizationCreateRequest,
) -> RouterResponse<api::OrganizationResponse>
```

### Connector Management

The module manages payment connector configurations with extensive validation:

#### Connector Types Supported:
- Payment Processors (Stripe, Adyen, etc.)
- Payment Method Auth processors
- Vault processors
- Authentication processors
- Tax processors
- Billing processors

#### Key Features:
- Connector account details encryption
- Payment method configuration
- Status and disable/enable controls
- Routing algorithm integration
- Apple Pay certificate validation
- Open Banking recipient creation

```rust
// Connector creation with validation
pub async fn create_connector(
    state: SessionState,
    req: api::MerchantConnectorCreate,
    platform: domain::Platform,
    auth_profile_id: Option<id_type::ProfileId>,
) -> RouterResponse<api_models::admin::MerchantConnectorResponse>
```

### Profile Management

Profiles define payment processing configurations for merchants:

#### Profile Features:
- Routing algorithm configuration
- Payment method settings
- Webhook configuration
- Fraud and retry management
- 3DS and network tokenization
- Card testing guard configuration

```rust
// Profile creation bridge implementation
#[async_trait::async_trait]
trait ProfileCreateBridge {
    async fn create_domain_model_from_request(
        self,
        state: &SessionState,
        key: &domain::MerchantKeyStore,
        merchant_id: &id_type::MerchantId,
    ) -> RouterResult<domain::Profile>;
}
```

## Data Flow Architecture

```mermaid
graph TB
    subgraph "Admin Operations"
        A[Create/Update Request] --> B{Validation}
        B -->|Valid| C[Encryption]
        B -->|Invalid| D[Error Response]
        C --> E[Database Storage]
        E --> F[Cache Update]
        F --> G[Response]
    end
    
    subgraph "Validation Layer"
        H[Auth Validation] --> I[Business Rules]
        I --> J[Format Validation]
        J --> K[Connector Config]
    end
    
    subgraph "Storage Layer"
        L[PostgreSQL] --> M[Redis Cache]
        M --> N[Key Manager]
    end
    
    B --> H
    E --> L
    F --> M
    C --> N
```

## Validation Framework

The module implements comprehensive validation through specialized structs:

### Connector Validation
- **ConnectorStatusAndDisabledValidation**: Validates status transitions
- **ConnectorMetadata**: Validates Apple Pay certificates
- **PMAuthConfigValidation**: Validates payment method auth configurations
- **ConnectorTypeAndConnectorName**: Validates connector type consistency

### Merchant Validation
- **PaymentMethodsEnabled**: Validates payment method configurations
- **MerchantDefaultConfigUpdate**: Manages default routing configurations

## Encryption and Security

All sensitive data is encrypted using:

```rust
// Example of connector account encryption
let encrypted_data = domain_types::crypto_operation(
    key_manager_state,
    type_name!(domain::MerchantConnectorAccount),
    domain_types::CryptoOperation::BatchEncrypt(
        FromRequestEncryptableMerchantConnectorAccount::to_encryptable(data),
    ),
    identifier,
    key_store.key.peek(),
).await
```

## Cache Management

The module implements intelligent cache invalidation:

- Routing graph cache redaction on connector changes
- Merchant configuration cache updates
- Profile routing cache management

```rust
// Cache invalidation on connector changes
redact_cgraph_cache(&state, merchant_id, business_profile.get_id()).await?;
```

## Routing Integration

Connector management integrates deeply with the routing system:

- Automatic addition of new connectors to default routing
- Removal of disabled connectors from routing
- Debit routing support
- Revenue recovery algorithm configuration

## Feature Flags

The module supports various feature toggles:

- **KV Storage**: Switch between Redis and Postgres
- **Sub-merchants**: Enable/disable merchant hierarchies
- **Card Testing**: Fraud prevention features
- **Network Tokenization**: Token replacement support
- **3DS Decision Manager**: 3DS configuration

## Error Handling

Comprehensive error handling with proper context:

```rust
// Example error with context
.to_not_found_response(errors::ApiErrorResponse::MerchantAccountNotFound)
    .attach_printable("Failed to find merchant account")
```

## API Version Support

The module supports both V1 and V2 API versions with backward compatibility:

- V1: Full feature set with advanced configurations
- V2: Simplified API focused on standard merchants

## References

- [Source: hyperswitch/crates/router/src/core/admin.rs](hyperswitch/crates/router/src/core/admin.rs)