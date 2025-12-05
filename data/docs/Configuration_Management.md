
# Configuration Management

The Configuration Management module is responsible for handling all application settings, connector configurations, payment method configurations, and validation logic within the Hyperswitch payment processing system. This module provides a centralized way to manage configuration across different environments and deployment scenarios.

## Overview

The configuration system is designed to be flexible, secure, and comprehensive, supporting:

- Multi-environment configuration (development, sandbox, production)
- Secure secret management with encryption
- Payment method and connector-specific field requirements
- Database and external service configurations
- Comprehensive validation of all configuration parameters

## Core Components

### Settings Structure

The main configuration is defined in `settings.rs` through the `Settings<S: SecretState>` struct, which contains:

- **Server Configuration**: Host, port, worker count, TLS settings
- **Database Configuration**: Master/replica database connections, pooling
- **External Services**: Redis, locker, key manager, encryption services
- **Payment Processing**: Connector configs, payment methods, routing rules
- **Security**: JWT secrets, API keys, encryption keys
- **Business Logic**: Refund settings, scheduler, webhooks, mandates

```rust
#[derive(Debug, Deserialize, Clone, Default)]
#[serde(default)]
pub struct Settings<S: SecretState> {
    pub server: Server,
    pub master_database: SecretStateContainer<Database, S>,
    pub redis: RedisSettings,
    pub secrets: SecretStateContainer<Secrets, S>,
    pub connectors: Connectors,
    // ... many more configuration fields
}
```

### Configuration Loading Process

The configuration follows this priority order:

1. **Default Values** - Defined in `defaults.rs`
2. **Configuration Files** - Environment-specific TOML files
3. **Environment Variables** - prefixed with `ROUTER__`

```rust
impl Settings<SecuredSecret> {
    pub fn with_config_path(config_path: Option<PathBuf>) -> ApplicationResult<Self> {
        let environment = env::which();
        let config_path = router_env::Config::config_path(&environment.to_string(), config_path);
        
        let config = router_env::Config::builder(&environment.to_string())
            .add_source(File::from(config_path).required(false))
            .add_source(Environment::with_prefix("ROUTER")
                .separator("__")
                .list_separator(","))
            .build()?;
            
        // Deserialization and validation
        serde_path_to_error::deserialize(config)
    }
}
```

### Default Configurations

Default values are provided in `defaults.rs` for all major components:

```rust
impl Default for Server {
    fn default() -> Self {
        Self {
            port: 8080,
            workers: num_cpus::get_physical(),
            host: "localhost".into(),
            request_body_limit: 16 * 1024, // 16KiB POST limit
            shutdown_timeout: 30,
        }
    }
}
```

## Payment Method Configuration

### Required Fields System

The payment required fields system in `payment_connector_required_fields.rs` defines what fields are required for each payment method and connector combination. This is structured hierarchically:

- **Payment Methods**: Card, Wallet, BankRedirect, etc.
- **Payment Method Types**: Debit, Credit, GooglePay, ApplePay, etc.
- **Connectors**: Stripe, Adyen, PayPal, etc.
- **Field Categories**: Mandate, Non-mandate, Common fields

```rust
#[derive(Debug, Deserialize, Clone)]
#[serde(transparent)]
pub struct ConnectorFilters(pub HashMap<String, PaymentMethodFilters>);

#[derive(Debug, Deserialize, Clone)]
#[serde(transparent)]
pub struct PaymentMethodFilters(pub HashMap<PaymentMethodFilterKey, CurrencyCountryFlowFilter>);
```

### Payout Configuration

For payouts, specific field requirements are defined in `payout_required_fields.rs`:

```rust
impl Default for PayoutRequiredFields {
    fn default() -> Self {
        Self(HashMap::from([
            (Card, PaymentMethodTypeInfo(HashMap::from([
                // Adyen card payouts
                get_connector_payment_method_type_fields(
                    PayoutConnectors::Adyenplatform,
                    PaymentMethodType::Debit,
                ),
            ]))),
            // ... other payment methods
        ]))
    }
}
```

## Secret Management

### Secret State Management

The configuration system uses a sophisticated secret management approach with `SecretStateContainer` that transitions between different states:

1. **SecuredSecret** - Encrypted/securely stored secrets
2. **RawSecret** - Decrypted secrets for runtime use

### Secret Transformation

The `secrets_transformers.rs` module handles the conversion from secure to raw secrets:

```rust
#[async_trait::async_trait]
impl SecretsHandler for Database {
    async fn convert_to_raw_secret(
        value: SecretStateContainer<Self, SecuredSecret>,
        secret_management_client: &dyn SecretManagementInterface,
    ) -> CustomResult<SecretStateContainer<Self, RawSecret>, SecretsManagementError> {
        let db = value.get_inner();
        let db_password = secret_management_client
            .get_secret(db.password.clone())
            .await?;
            
        Ok(value.transition_state(|db| Self {
            password: db_password,
            ..db
        }))
    }
}
```

## Validation System

### Comprehensive Validation

All configuration components implement validation in `validations.rs`:

```rust
impl Database {
    pub fn validate(&self) -> Result<(), ApplicationError> {
        when(self.host.is_default_or_empty(), || {
            Err(ApplicationError::InvalidConfigurationValueError(
                "database host must not be empty".into(),
            ))
        })?;
        // ... other validations
    }
}
```

### Validation Categories

- **Security**: JWT secrets, API keys, encryption keys must be non-empty
- **Connectivity**: Database hosts, URLs must be valid
- **Business Logic**: Worker counts, timeouts must be reasonable
- **Dependencies**: Required external services must be configured

## Configuration Flow

```mermaid
graph TD
    A[Application Startup] --> B[Load Defaults]
    B --> C[Read Config File]
    C --> D[Apply Environment Variables]
    D --> E[Deserialize Settings]
    E --> F[Validate Configuration]
    F --> G{Validation Success?}
    G -->|Yes| H[Transform Secrets]
    G -->|No| I[Startup Error]
    H --> J[Ready State]
    
    subgraph "Secret Transformation"
        K[SecuredSecret] --> L[Secret Management Service]
        L --> M[RawSecret]
    end
    
    H --> K
```

## Key Features

### Multi-tenancy Support

The configuration system supports multi-tenant deployments:

```rust
#[derive(Debug, Deserialize, Clone, Default)]
pub struct Multitenancy {
    pub tenants: TenantConfig,
    pub enabled: bool,
    pub global_tenant: GlobalTenant,
}
```

### Connector Flexibility

New payment connectors can be added by extending the configuration:

```rust
#[derive(Debug, Deserialize, Clone)]
pub struct ConnectorFilters {
    // Maps connector names to payment method filters
}
```

### Environment-Specific Behavior

Configuration adapts based on the environment (`development`, `sandbox`, `production`):

```rust
let environment = env::which();
let config_path = router_env::Config::config_path(&environment.to_string(), config_path);
```

## Best Practices

1. **Secret Management**: Never hardcode secrets - use the provided secret management system
2. **Validation**: Always validate configuration before use
3. **Environment Isolation**: Use separate configurations for different environments
4. **Field Requirements**: Clearly define required fields for each payment method/connector
5. **Error Handling**: Use consistent error types for configuration issues

## References

- [`settings.rs`](hyperswitch/crates/router/src/configs/settings.rs) - Main configuration structure
- [`defaults.rs`](hyperswitch/crates/router/src/configs/defaults.rs) - Default configuration values
- [`validations.rs`](hyperswitch/crates/router/src/configs/validations.rs) - Configuration validation logic
- [`secrets_transformers.rs`](hyperswitch/crates/router/src/configs/secrets_transformers.rs) - Secret management
- [`payment_connector_required_fields.rs`](hyperswitch/crates/payment_methods/src/configs/payment_connector_required_fields.rs) - Payment method field requirements
- [`payout_required_fields.rs`](hyperswitch/crates/router/src/configs/defaults/payout_required_fields.rs) - Payout-specific configurations