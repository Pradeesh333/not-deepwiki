
# Router Core Conditional Config

The Router Core Conditional Config module provides functionality for managing conditional configurations and decision manager requests within the Hyperswitch payment routing system. This module handles the creation, retrieval, and deletion of decision manager configurations that determine payment processing logic based on defined conditions.

## Overview

Conditional configurations allow merchants to define programmatic rules using the Euclid programming language for making payment routing decisions. These configurations are stored securely and can be dynamically updated to modify payment processing behavior without system downtime.

## Key Components

### Data Structures

The module works with several key data structures:

- **DecisionManagerRequest**: Contains the conditional configuration details including name and program
- **DecisionManagerRecord**: Stores the complete configuration with timestamps
- **DecisionManagerResponse**: Represents the response structure for configuration queries
- **DecisionManager**: Enum supporting different versions (v0 and v1) of configuration formats

### Core Functions

#### `upsert_conditional_config`

Creates or updates conditional configurations with different implementations for API versions:

**Version 2 Implementation (`feature = "v2"`)**:
- Updates merchant profiles with decision manager configurations
- Uses KeyManagerState for secure key management
- Validates program syntax using Euclid's AST lowering
- Returns updated configuration record

**Version 1 Implementation (`feature = "v1"`)**:
- Handles both DecisionManagerv0 and DecisionManagerv1 variants
- Validates algorithm/program syntax
- Updates database configurations and cache references
- Manages routing algorithm references for merchants

#### `retrieve_conditional_config`

Retrieves existing conditional configurations:

**Version 2**: Fetches configuration from merchant profile
**Version 1**: Queries database using algorithm ID and parses stored configuration

#### `delete_conditional_config`

Removes conditional configurations:

**Version 2**: Currently unimplemented (TODO)
**Version 1**: Deletes configuration from database and clears routing algorithm references

## Data Flow

```mermaid
graph TD
    A[Client Request] --> B{API Version}
    B -->|v2| C2[Merchant Profile Flow]
    B -->|v1| C1[Database Config Flow]
    
    C2 --> D2[Validate Program Syntax]
    C1 --> D1[Validate Algorithm/Program]
    
    D2 --> E2[Update Profile]
    D1 --> E1[Update/Insert DB Record]
    
    E2 --> F2[Return Configuration]
    E1 --> F1[Update Cache & Algo Ref]
    F1 --> F2
```

## Configuration Management Process

### 1. Validation
All conditional configurations undergo syntax validation using Euclid's AST lowering to ensure program correctness before storage.

### 2. Storage
- **Version 2**: Configurations are stored as part of merchant profiles
- **Version 1**: Configurations are stored in a separate configs table with unique keys

### 3. Caching
Version 1 implementations utilize Redis caching through `cache::CacheKind::DecisionManager` for performance optimization.

### 4. Algorithm References
The module maintains routing algorithm references that link merchants to their active conditional configurations, enabling efficient lookup during payment processing.

## Error Handling

The module implements comprehensive error handling with context preservation:
- Invalid request data validation
- Database operation failures
- Missing required field validation
- Serialization/deserialization errors
- Cache update failures

All errors are wrapped with appropriate context using `error_stack` for detailed debugging information.

## Dependencies

This module relies on several external components:
- **Euclid**: For program validation and AST lowering
- **Database Storage**: For persistent configuration storage
- **Redis Cache**: For performance optimization (v1)
- **Key Management**: For secure configuration handling (v2)

## References

- [hyperswitch/crates/router/src/core/conditional_config.rs](hyperswitch/crates/router/src/core/conditional_config.rs)