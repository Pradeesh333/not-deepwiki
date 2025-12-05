
# Router Utilities Module

The Router Utilities module provides a comprehensive collection of helper functions and utilities that support various operations within the Hyperswitch router system. This module serves as a foundational toolkit for handling common tasks such as currency conversion, database operations, user management, connector onboarding, and more.

## Module Structure

The utilities are organized into several sub-modules, each focusing on specific functionality:

- **Chat utilities** (`chat.rs`) - Handles AI interaction and chat functionality
- **Connector onboarding** (`connector_onboarding/`) - Manages payment connector setup and authentication
- **Currency conversion** (`currency.rs`) - Provides forex rate management and currency conversion
- **Database utilities** (`db_utils.rs`) - Offers database access patterns and helper functions
- **Extension traits** (`ext_traits.rs`) - Defines additional behavior for existing types
- **Storage partitioning** (`storage_partitioning.rs`) - Manages data distribution across storage
- **User management** (`user/`) - Comprehensive user-related utilities
- **User role management** (`user_role.rs`) - Handles role-based access control
- **Connector verification** (`verify_connector.rs`) - Provides test card utilities

## Core Components

### Currency Conversion System

The currency conversion utilities provide a robust forex rate management system with the following features:

```rust
// Retrieves current forex rates with caching
pub async fn get_forex_rates(
    state: &SessionState,
    data_expiration_delay: u32,
) -> CustomResult<FxExchangeRatesCacheEntry, ForexError>

// Converts currency amounts using real-time rates
pub async fn convert_currency(
    state: SessionState,
    amount: i64,
    to_currency: String,
    from_currency: String,
) -> CustomResult<api_models::currency::CurrencyConversionResponse, ForexError>
```

The system implements a multi-layer caching strategy:
- **Local in-memory cache** for fast access
- **Redis cache** for distributed scenarios
- **Primary API fallback** to external forex providers
- **Secondary API fallback** for redundancy

### Database Utilities

Database operations are streamlined through helper functions that implement common patterns:

```rust
// Retry pattern for Redis-first, database-fallback operations
pub async fn try_redis_get_else_try_database_get<F, RFut, DFut, T>(
    redis_fut: RFut,
    database_call_closure: F,
) -> error_stack::Result<T, errors::StorageError>

// HScan pattern generator for efficient Redis queries
pub fn generate_hscan_pattern_for_refund(sk: &str) -> String
```

### User Management System

The user utilities provide comprehensive functionality for:

#### Password Management
- Secure password hashing using Argon2
- Temporary password generation
- Recovery code validation

#### Two-Factor Authentication
- TOTP (Time-based One-Time Password) generation and validation
- Redis-based session management
- Attempt tracking and rate limiting

#### Theme Management
- Hierarchical theme inheritance (Tenant → Organization → Merchant → Profile)
- File storage integration for theme assets
- Access control based on user entity type

#### Dashboard Metadata
- Scoped metadata storage (user-level vs merchant-level)
- Production intent validation
- IP address tracking for compliance

### Connector Onboarding

The connector onboarding utilities streamline the process of integrating new payment connectors:

```rust
// Retrieves connector-specific authentication details
pub fn get_connector_auth(
    connector: enums::Connector,
    connector_data: &settings::ConnectorOnboarding,
) -> RouterResult<types::ConnectorAuthType>

// Validates connector existence
pub async fn check_if_connector_exists(
    state: &SessionState,
    connector_id: &common_utils::id_type::MerchantConnectorAccountId,
    merchant_id: &common_utils::id_type::MerchantId,
) -> RouterResult<()>
```

## Data Flow Architecture

```mermaid
graph TD
    A[Client Request] --> B{Request Type}
    
    B -->|Currency Conversion| C[Currency Utils]
    B -->|User Operations| D[User Utils]
    B -->|Database Access| E[DB Utils]
    B -->|Connector Ops| F[Connector Onboarding]
    
    C --> C1[Local Cache Check]
    C1 -->|Miss| C2[Redis Cache Check]
    C2 -->|Miss| C3[API Call]
    C3 --> C4[Cache Update]
    
    D --> D1[Authentication]
    D1 --> D2[Authorization]
    D2 --> D3[Business Logic]
    
    E --> E1[Redis Attempt]
    E1 -->|Failure| E2[Database Fallback]
    
    F --> F1[Connector Auth]
    F1 --> F2[Validation]
    F2 --> F3[Configuration]
    
    C4 --> G[Response]
    D3 --> G
    E2 --> G
    F3 --> G
```

## Key Features

### 1. Forex Rate Management
- Real-time rate fetching from multiple providers
- Intelligent caching with expiration policies
- Fallback mechanisms for high availability
- Support for 150+ currencies

### 2. Security Features
- AES-GCM encryption for sensitive data
- Argon2 password hashing
- TOTP-based 2FA with configurable parameters
- Rate limiting and attempt tracking

### 3. Multi-Tenant Architecture
- Hierarchical data access controls
- Scoped configuration management
- Theme inheritance across organizational levels
- Metadata isolation between entities

### 4. Performance Optimization
- Multi-level caching strategies
- Async/await patterns throughout
- Database connection pooling
- Efficient Redis patterns

### 5. Error Handling
- Comprehensive error types for each domain
- Context-aware error messaging
- Graceful degradation strategies
- Detailed logging for debugging

## Extension Traits

The module extends standard library and external types with additional functionality:

```rust
// Validates optional values with custom closure
impl<T, F> ValidateCall<T, F> for Option<&T>
where
    F: Fn(&T) -> CustomResult<(), errors::ValidationError>,
{
    fn validate_opt(self, func: F) -> CustomResult<(), errors::ValidationError>
}

// Option extensions for better error handling
pub use hyperswitch_domain_models::ext_traits::OptionExt;
```

## Configuration Examples

### Forex Configuration
```rust
pub struct ForexConfig {
    pub api_key: Secret<String>,
    pub fallback_api_key: Secret<String>,
    pub redis_ttl_in_seconds: u32,
    pub redis_lock_timeout_in_seconds: u32,
    pub data_expiration_delay_in_seconds: u32,
}
```

### User Configuration
```rust
pub struct UserConfig {
    pub two_factor_auth_expiry_in_secs: i64,
    pub password_reset_expiry_in_secs: i64,
    pub max_login_attempts: u8,
}

pub struct ChatConfig {
    pub encryption_key: Secret<String>,
}
```

## Best Practices

1. **Cache Management**: Always check local cache first before Redis, then fall back to database operations
2. **Error Handling**: Use context-appropriate error types and provide actionable error messages
3. **Security**: Encrypt sensitive data before storage and use secure hashing algorithms
4. **Performance**: Leverage async patterns and avoid blocking operations in request paths
5. **Multi-Tenancy**: Respect data isolation boundaries and implement proper access controls

## References

- Main utilities module: [hyperswitch/crates/router/src/utils.rs](hyperswitch/crates/router/src/utils.rs)
- Currency conversion: [hyperswitch/crates/router/src/utils/currency.rs](hyperswitch/crates/router/src/utils/currency.rs)
- Database utilities: [hyperswitch/crates/router/src/utils/db_utils.rs](hyperswitch/crates/router/src/utils/db_utils.rs)
- User management: [hyperswitch/crates/router/src/utils/user/](hyperswitch/crates/router/src/utils/user/)
- Connector onboarding: [hyperswitch/crates/router/src/utils/connector_onboarding.rs](hyperswitch/crates/router/src/utils/connector_onboarding.rs)