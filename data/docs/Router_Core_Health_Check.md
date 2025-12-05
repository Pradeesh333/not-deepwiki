
# Router Core Health Check

The Router Core Health Check module provides a comprehensive interface and implementation for performing health checks across various components of the Hyperswitch router system. This module enables monitoring of critical infrastructure components to ensure system reliability and proper functioning.

## Overview

The health check system is designed to verify the operational status of multiple services and dependencies that the router relies on. It implements a trait-based approach where different components can be checked independently, providing granular visibility into the system's health status.

## Core Components

### HealthCheckInterface Trait

The `HealthCheckInterface` trait defines the contract for health check operations across different system components. This trait is implemented by `app::SessionState` and provides the following methods:

- **`health_check_db()`** - Verifies database connectivity and operation
- **`health_check_redis()`** - Tests Redis connection with CRUD operations
- **`health_check_locker()`** - Checks Locker service availability
- **`health_check_outgoing()`** - Validates outgoing HTTP request capability
- **`health_check_analytics()`** - Monitors analytics database (OLAP feature)
- **`health_check_opensearch()`** - Checks OpenSearch connectivity (OLAP feature)
- **`health_check_grpc()`** - Validates gRPC services (dynamic routing feature)
- **`health_check_decision_engine()`** - Monitors decision engine service (dynamic routing feature)
- **`health_check_unified_connector_service()`** - Checks unified connector service availability

### Health State Management

All health check methods return a `HealthState` enumeration that indicates:
- **`Running`** - The component is healthy and operational
- **`NotApplicable`** - The component is not configured or disabled

## Implementation Details

The health check implementation is feature-gated based on compilation flags:
- **OLAP support** (`olap` feature) enables analytics and OpenSearch checks
- **Dynamic routing** (`dynamic_routing` feature) enables gRPC and decision engine checks

### Database Health Check

The database health check performs a deep connection validation to ensure the primary database is accessible and responsive.

### Redis Health Check

Redis health checks perform a complete cycle of operations:
```rust
// Set a test key
redis_conn.serialize_and_set_key_with_expiry(&"test_key".into(), "test_value", 30)

// Retrieve the key
redis_conn.get_key::<()>(&"test_key".into())

// Clean up - delete the test key
redis_conn.delete_key(&"test_key".into())
```

This comprehensive approach ensures Redis is fully functional for both read and write operations.

### Locker Service Health Check

The locker service health check is conditional based on configuration:
- For production environments, it makes an HTTP call to the locker health endpoint
- For mock/demo environments, it returns `NotApplicable`

### Outgoing Request Health Check

Validates the system's ability to make external HTTP requests by calling a predefined URL and checking for a successful response.

### Feature-Specific Checks

#### Analytics Health Check
Supports multiple analytics providers:
- **Sqlx** - Standard SQL database analytics
- **Clickhouse** - ClickHouse analytics database
- **Combined** - Both Sqlx and ClickHouse with dual validation

#### OpenSearch Health Check
Performs a deep health check on the OpenSearch client if configured, otherwise returns `NotApplicable`.

#### gRPC Service Health Check
Returns a `HealthCheckMap` containing the health status of multiple gRPC services, useful for distributed service monitoring.

## Data Flow

```mermaid
graph TD
    A[Health Check Request] --> B[SessionState Implementation]
    
    B --> C[Database Check]
    B --> D[Redis Check]
    B --> E[Locker Check]
    B --> F[Outgoing Request Check]
    
    G[OLAP Feature Enabled] --> H[Analytics Check]
    G --> I[OpenSearch Check]
    
    J[Dynamic Routing Enabled] --> K[gRPC Check]
    J --> L[Decision Engine Check]
    
    B --> M[Unified Connector Service Check]
    
    C --> N[HealthState::Running/NotApplicable]
    D --> N
    E --> N
    F --> N
    H --> N
    I --> N
    K --> O[HealthCheckMap]
    L --> N
    M --> N
```

## Error Handling

Each health check method returns a `CustomResult` with specific error types:
- `HealthCheckDBError` for database-related failures
- `HealthCheckRedisError` for Redis connection issues
- `HealthCheckLockerError` for locker service problems
- `HealthCheckOutGoing` for outgoing request failures
- And other feature-specific error types

## Testing

The module includes a basic test that verifies the overall health check functionality. The test creates a service instance and asserts that the health check returns the expected response "health is good".

## References

- Implementation: `hyperswitch/crates/router/src/core/health_check.rs`
- Tests: `hyperswitch/crates/router/tests/health_check.rs`