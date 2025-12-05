
# Database Interactions Module

The Database Interactions module provides a comprehensive abstraction layer for data persistence and retrieval operations in the Hyperswitch payment processing system. It supports both PostgreSQL and Redis backends, with a unified interface for various entities including payments, users, merchants, and system configurations.

## Overview

The module implements repository pattern with trait-based interfaces that can work with both production databases (`Store`) and in-memory mock implementations (`MockDb`) for testing. The design emphasizes:

- **Multi-storage support**: PostgreSQL for persistent storage, Redis for caching and KV operations
- **Encryption support**: Sensitive data is encrypted at rest using merchant-specific keys
- **Feature flags**: Conditional compilation for different API versions (v1/v2) and features
- **Caching layer**: Redis-based caching with invalidation mechanisms for frequently accessed data

## Core Components

### Storage Abstractions

#### Primary Interfaces
```rust
pub trait Store {
    async fn insert_entity(&self, entity: EntityNew) -> Result<Entity>;
    async fn find_entity(&self, id: &str) -> Result<Option<Entity>>;
    async fn update_entity(&self, entity: Entity, update: EntityUpdate) -> Result<Entity>;
    async fn delete_entity(&self, id: &str) -> Result<bool>;
}
```

#### Mock Database
The `MockDb` implementation provides in-memory storage for testing scenarios, implementing the same interfaces as the production store but using `Arc<Mutex<T>>` for thread-safe in-memory collections.

### Entity-Specific Modules

#### 1. User Management
- **Users**: Core user authentication and profile management ([user.rs](hyperswitch/crates/router/src/db/user.rs))
- **User Roles**: Role-based access control with hierarchical scopes ([user_role.rs](hyperswitch/crates/router/src/db/user_role.rs))
- **Roles**: Fine-grained permission definitions ([role.rs](hyperswitch/crates/router/src/db/role.rs))

Key features:
- TOTP (Time-based One-Time Password) support
- Password management with modification tracking
- Multi-tenant role assignments with organization/merchant/profile hierarchy

#### 2. Merchant & Organization
- ** Organizations**: Top-level entity management ([organization.rs](hyperswitch/crates/router/src/db/organization.rs))
- **Merchant Accounts**: Business entity management ([merchant_account.rs](hyperswitch/crates/router/src/db/merchant_account.rs))
- **Business Profiles**: Configuration subsets for merchants ([business_profile.rs](hyperswitch/crates/router/src/db/business_profile.rs))
- **Merchant Connector Accounts**: Integration with payment processors ([merchant_connector_account.rs](hyperswitch/crates/router/src/db/merchant_connector_account.rs))

#### 3. Payment Processing
- **Authentication**: 3D Secure authentication flow management ([authentication.rs](hyperswitch/crates/router/src/db/authentication.rs))
- **Authorization**: Payment authorization tracking ([authorization.rs](hyperswitch/crates/router/src/db/authorization.rs))
- **Refunds**: Refund processing and tracking ([refund.rs](hyperswitch/crates/router/src/db/refund.rs))
- **Payment Method Sessions**: Secure collection of payment methods ([payment_method_session.rs](hyperswitch/crates/router/src/db/payment_method_session.rs))

#### 4. Data Management
- **Addresses**: Billing and shipping address storage ([address.rs](hyperswitch/crates/router/src/db/address.rs))
- **Customers**: Customer information management ([customers.rs](hyperswitch/crates/router/src/db/customers.rs))
- **Events**: System event logging for auditing and webhooks ([events.rs](hyperswitch/crates/router/src/db/events.rs))
- **Files**: File upload and metadata management ([file.rs](hyperswitch/crates/router/src/db/file.rs))

#### 5. Security & Access Control
- **API Keys**: Authentication key management with rotation support ([api_keys.rs](hyperswitch/crates/router/src/db/api_keys.rs))
- **Blocklist**: Fingerprint and IP-based blocklist management ([blocklist.rs](hyperswitch/crates/router/src/db/blocklist.rs))
- **User Authentication Methods**: Multi-factor authentication configuration ([user_authentication_method.rs](hyperswitch/crates/router/src/db/user_authentication_method.rs))

## Architecture

### Data Flow

```mermaid
graph TB
    A[API Layer] --> B[Service Layer]
    B --> C[Database Interface]
    C --> D{Storage Backend}
    D -->|Primary| E[PostgreSQL]
    D -->|Cache| F[Redis]
    D -->|KV Store| G[Redis KV]
    C --> H[Encryption Layer]
    H --> I[Key Management]
    
    J[MockDB] --> K[In-Memory Storage]
    
    subgraph "Feature Flags"
        M[v1/v2 API]
        N[KV Store]
        O[OLAP Queries]
    end
    
    C -.-> M
    C -.-> N
    C -.-> O
```

### Key Design Patterns

#### 1. Repository Pattern
Each entity has a trait defining the interface (e.g., `UserInterface`, `RefundInterface`) with implementations for both `Store` (production) and `MockDb` (testing).

#### 2. Strategy Pattern
Storage backends are selected at runtime based on configuration:
- `PostgresOnly`: Direct database access
- `RedisKv`: Key-value storage with fallback to database

#### 3. Encrypt-then-MAC
Sensitive data is encrypted using merchant-specific keys before storage, with integrity verification on retrieval.

## Implementation Details

### Connection Management
```rust
// Write operations use primary replica
let conn = connection::pg_connection_write(self).await?;

// Read operations use read replica
let conn = connection::pg_connection_read(self).await?;
```

### Caching Strategy
For frequently accessed entities like API keys and connector accounts:
- Cache-first strategy with Redis
- Write-through cache invalidation
- PubSub-based cache invalidation across nodes

### Error Handling
All database operations use `error_stack` for structured error reporting:
```rust
.map_err(|error| report!(errors::StorageError::from(error)))
```

### Testing Support
The MockDb implementation provides:
- In-memory storage for unit tests
- Deterministic behavior for integration tests
- No external dependencies

## Usage Examples

### Creating a User
```rust
let user_new = storage::UserNew {
    user_id: "user_123".to_string(),
    email: "user@example.com".into(),
    name: "John Doe".into(),
    ..Default::default()
};

let user = store.insert_user(user_new).await?;
```

### Processing a Refund
```rust
let refund_new = diesel_refund::RefundNew {
    refund_id: "refund_456".to_string(),
    payment_id: "pay_789".into(),
    merchant_id: merchant_id.clone(),
    refund_amount: MinorUnit::new(1000),
    ..Default::default()
};

let refund = store.insert_refund(refund_new, storage_scheme).await?;
```

### Finding API Keys with Cache
```rust
let api_key = store
    .find_api_key_by_hash_optional(hashed_key)
    .await?;
```

## References

- [Authentication Interface](hyperswitch/crates/router/src/db/authentication.rs)
- [API Key Management](hyperswitch/crates/router/src/db/api_keys.rs)
- [Address Management](hyperswitch/crates/router/src/db/address.rs)
- [User Management](hyperswitch/crates/router/src/db/user.rs)
- [Event Handling](hyperswitch/crates/router/src/db/events.rs)
- [Refund Processing](hyperswitch/crates/router/src/db/refund.rs)