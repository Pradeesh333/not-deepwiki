
# Surcharge Decision Configuration

This module provides comprehensive management of surcharge decision configurations within the routing system. It handles the creation, updating, deletion, and retrieval of surcharge decision rules that determine how payment method surcharges are applied based on configurable business logic.

## Overview

The Surcharge Decision Configuration module acts as the central management point for surcharge routing algorithms. It stores and manages configuration data that defines the conditions and logic for applying surcharges to different payment methods, supporting dynamic decision-making based on merchant requirements and payment processing rules.

## Core Components

### Data Structures

The module works with several key data structures:

- **SurchargeDecisionConfigReq**: Request payload for creating/updating configurations
- **SurchargeDecisionManagerRecord**: The stored configuration record containing:
  - `name`: Configuration identifier
  - `algorithm`: Business logic for surcharge decisions
  - `merchant_surcharge_configs`: Merchant-specific surcharge settings
  - `created_at`/`modified_at`: Timestamps for tracking changes

### Configuration Storage

Configurations are stored using a key-based system where each platform/account has a unique surcharge configuration key:
```rust
let key = platform
    .get_processor()
    .get_account()
    .get_id()
    .get_payment_method_surcharge_routing_id();
```

## API Operations

### Create/Update Configuration

The `upsert_surcharge_decision_config` function handles both creation and updates of surcharge configurations. It performs the following:

1. **Validation**: Ensures the algorithm field is present and valid using Euclid AST lowering
2. **Database Operations**: 
   - Checks for existing configuration
   - Creates new record if not found
   - Updates existing record with new values while preserving creation timestamp
3. **Cache Management**: Updates Redis cache with the new configuration
4. **Algorithm Reference**: Maintains routing algorithm references for consistency

```rust
euclid::frontend::ast::lowering::lower_program(program.clone())
    .change_context(errors::ApiErrorResponse::InvalidRequestData {
        message: "Invalid Request Data".to_string(),
    })
    .attach_printable("The Request has an Invalid Comparison")?;
```

### Delete Configuration

The `delete_surcharge_decision_config` function removes surcharge configurations by:

1. Clearing the surcharge algorithm reference from the routing configuration
2. Updating the cache to reflect the deletion
3. Removing the configuration from the database

### Retrieve Configuration

The `retrieve_surcharge_decision_config` function fetches existing configurations:

1. Constructs the configuration key based on platform/account
2. Retrieves the configuration from the database
3. Deserializes and returns the configuration record

## Data Flow

```mermaid
graph TD
    A[Client Request] --> B{Operation Type}
    
    B -->|Create/Update| C[Validation]
    C --> D[Check Existing Config]
    D -->|Exists| E[Update Record]
    D -->|Not Found| F[Create New Record]
    
    E --> G[Update Cache]
    F --> G
    G --> H[Update Algorithm Ref]
    H --> I[Return Response]
    
    B -->|Delete| J[Clear Algorithm Ref]
    J --> K[Update Cache]
    K --> L[Delete from DB]
    L --> M[Return Success]
    
    B -->|Retrieve| N[Fetch from DB]
    N --> O[Deserialize Record]
    O --> P[Return Config]
```

## Version Support

The module supports two API versions through feature flags:

- **v1**: Full implementation with all CRUD operations
- **v2**: Placeholder implementation (currently marked as TODO)

## Error Handling

The module implements comprehensive error handling with context preservation:

- **Validation Errors**: Missing required fields, invalid algorithm syntax
- **Database Errors**: Connection issues, serialization failures
- **Cache Errors**: Redis update failures
- **Internal Errors**: Unexpected system failures

Each error is wrapped with appropriate context and printable messages for debugging.

## Cache Strategy

The module uses Redis caching for performance optimization:

1. **Cache Key Generation**: Based on platform/account identifiers
2. **Cache Updates**: Triggered on every configuration change
3. **Cache Invalidation**: Handled during deletions
4. **Algorithm References**: Maintained in cache for quick access

## Key Implementation Details

### Algorithm Validation

The module validates surcharge algorithms using Euclid's AST lowering process to ensure the business logic is syntactically correct and executable:

```rust
euclid::frontend::ast::lowering::lower_program(program.clone())
```

### Timestamp Management

Each configuration record maintains separate created and modified timestamps:
- `created_at`: Preserved during updates
- `modified_at`: Updated on every change
- Uses Unix timestamp format for consistency

### Merchant Configuration Integration

The system integrates with merchant-specific surcharge configurations, allowing for customized surcharge rules per merchant while maintaining a unified decision framework.

## References

- **Source File**: `hyperswitch/crates/router/src/core/surcharge_decision_config.rs`
- **Dependencies**: `api_models::surcharge_decision_configs`, `diesel_models::configs`, `storage_impl::redis::cache`, `euclid::frontend::ast::lowering`