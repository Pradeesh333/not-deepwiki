
# Storage Implementation (General)

The Storage Implementation module provides the core storage abstraction layer for the Hyperswitch payment processing system. It implements a unified interface for data persistence across multiple storage backends while handling encryption, key management, and multi-tenant concerns.

## Overview

This module serves as the foundational storage layer that abstracts away the complexity of different storage systems (PostgreSQL, Redis, in-memory) and provides a consistent API for domain models to interact with data. It implements the repository pattern with support for master encryption keys, multi-schema tenant isolation, and both synchronous and asynchronous operations.

## Core Architecture

### RouterStore<T>

The central component is the `RouterStore<T>` struct, which implements the primary storage interface:

```rust
pub struct RouterStore<T: DatabaseStore> {
    db_store: T,
    cache_store: Arc<RedisStore>,
    master_encryption_key: StrongSecret<Vec<u8>>,
    pub request_id: Option<String>,
    key_manager_state: Option<KeyManagerState>,
}
```

**Key Features:**
- **Generic Storage Backend**: `T: DatabaseStore` allows plugging different database implementations
- **Master Encryption**: All sensitive data is encrypted using a master encryption key
- **Redis Caching**: Integrated caching layer for performance optimization
- **Key Management**: Integration with external key management systems
- **Request Tracing**: Built-in request ID tracking for debugging

### Database Abstraction

The module defines two main database store implementations:

#### Store (Single Database)
```rust
pub struct Store {
    pub master_pool: PgPool,
    pub accounts_pool: PgPool,
}
```
- Uses a single PostgreSQL instance
- Separates operational data (master_pool) from accounts data (accounts_pool)
- Suitable for simpler deployments

#### ReplicaStore (Master-Replica)
```rust
pub struct ReplicaStore {
    pub master_pool: PgPool,
    pub replica_pool: PgPool,
    pub accounts_master_pool: PgPool,
    pub accounts_replica_pool: PgPool,
}
```
- Supports read replicas for improved read performance
- Separates write operations (master) from read operations (replica)
- Ideal for high-traffic production environments

## Data Flow Architecture

```mermaid
graph TD
    A[Domain Layer] --> B[RouterStore]
    B --> C[DatabaseStore Trait]
    C --> D{Storage Backend}
    D --> E[PostgreSQL Primary]
    D --> F[PostgreSQL Replica]
    D --> G[Redis KV Store]
    B --> H[Encryption Layer]
    H --> I[Master Encryption Key]
    H --> J[Key Manager State]
    B --> K[Caching Layer]
    K --> L[Redis Cache]
    B --> M[MockDB for Testing]
```

## Key Features

### 1. Multi-Schema Support

The storage layer implements tenant isolation through PostgreSQL schemas:

```rust
pub async fn diesel_make_pg_pool(
    database: &Database,
    schema: &str,
    test_transaction: bool,
) -> StorageResult<PgPool>
```

Each tenant gets their own schema (`tenant_config.get_schema()`) ensuring data isolation.

### 2. Encryption & Key Management

All sensitive data is automatically encrypted/decrypted:

```rust
pub async fn call_database<D, R, M>(
    &self,
    key_store: &MerchantKeyStore,
    execute_query: R,
) -> error_stack::Result<D, StorageError>
```

- Uses merchant-specific keys for encryption
- Integrates with external key managers
- Supports key rotation without data migration

### 3. Storage Schemes

The module supports flexible storage strategies:

- **PostgresOnly**: Traditional database storage
- **RedisKv**: Redis-based key-value storage
- **Hybrid**: Dynamic selection based on operation type

### 4. Connection Pooling

Efficient connection management with customizable parameters:

```rust
pool = bb8::Pool::builder()
    .max_size(database.pool_size)
    .min_idle(database.min_idle)
    .queue_strategy(database.queue_strategy.into())
    .connection_timeout(std::time::Duration::from_secs(database.connection_timeout))
    .max_lifetime(database.max_lifetime.map(std::time::Duration::from_secs));
```

## Interface Implementations

The module implements storage interfaces for various domain entities:

### Customer Storage (`customers.rs`)

Provides complete CRUD operations for customer data:

```rust
#[async_trait::async_trait]
impl<T: DatabaseStore> domain::CustomerInterface for RouterStore<T>
```

**Features:**
- Multi-version support (v1 and v2 schemas)
- Redaction handling for privacy compliance
- Pagination and filtering
- Redis caching with fallback to PostgreSQL

### Payment Attempt Storage (`payments/payment_attempt.rs`)

Handles payment attempt lifecycle management:

```rust
#[async_trait::async_trait]
impl<T: DatabaseStore> PaymentAttemptInterface for RouterStore<T>
```

**Capabilities:**
- Transaction tracking with attempt IDs
- Connector transaction ID mapping
- Status-based filtering
- OLAP support for analytics

### MockDB (`mock_db/`)

In-memory implementation for testing:

```rust
pub struct MockDb {
    pub customers: Arc<Mutex<Vec<diesel_models::Customer>>>,
    pub payment_attempts: Arc<Mutex<Vec<PaymentAttempt>>>,
    pub payment_intents: Arc<Mutex<Vec<PaymentIntent>>>,
    // ... other collections
}
```

**Use Cases:**
- Unit testing without database dependencies
- Integration test setup
- Development environment simulation

## Error Handling

The module provides comprehensive error handling with specific error types:

```rust
pub enum StorageError {
    InitializationError,
    DatabaseConnectionError,
    ValueNotFound(String),
    DuplicateValue { entity: &'static str, key: Option<String> },
    EncryptionError,
    DecryptionError,
    KVError,
    MockDbError,
    CustomerRedacted,
}
```

## Performance Optimizations

### 1. Connection Pool Tuning
- Configurable pool sizes based on workload
- Connection timeout management
- Idle connection handling

### 2. Caching Strategy
- Redis-based caching for frequently accessed data
- Cache-aside pattern implementation
- Automatic cache invalidation

### 3. Batch Operations
- Bulk insert/update operations
- Parallel processing for multiple records
- Transaction batching

## Configuration

Database configuration supports comprehensive settings:

```rust
pub struct Database {
    pub host: String,
    pub port: u16,
    pub dbname: String,
    pub username: String,
    pub password: Secret<String>,
    pub pool_size: u32,
    pub min_idle: Option<u32>,
    pub connection_timeout: u64,
    pub max_lifetime: Option<u64>,
    pub queue_strategy: QueueStrategy,
}
```

## Testing Support

The module provides robust testing infrastructure:

1. **MockDB**: In-memory storage for unit tests
2. **Test Transactions**: Automatic rollback for test isolation
3. **Test Configuration**: Special configurations for test environments
4. **Fixtures**: Pre-built test data helpers

## References

- **Core Storage Interface**: `hyperswitch/crates/storage_impl/src/lib.rs`
- **Database Store Implementation**: `hyperswitch/crates/storage_impl/src/database/store.rs`
- **Customer Storage**: `hyperswitch/crates/storage_impl/src/customers.rs`
- **Payment Attempt Storage**: `hyperswitch/crates/storage_impl/src/payments/payment_attempt.rs`
- **Mock Implementation**: `hyperswitch/crates/storage_impl/src/mock_db/`

This storage implementation provides a robust, scalable foundation for the Hyperswitch payment platform, ensuring data security, performance, and reliability across all storage operations.