
# Router Core Configurations

The Router Core Configurations module provides a comprehensive set of functions for managing application configurations with support for both database persistence and superposition-based configuration management. This module implements CRUD operations for configurations and offers intelligent fallback mechanisms with type-safe retrieval methods.

## Overview

This module serves as the central configuration management system for the router, handling both static configurations stored in the database and dynamic configurations retrieved from the superposition service. The design prioritizes flexibility by allowing runtime configuration changes while maintaining backward compatibility through fallback mechanisms.

## Key Components

### Core CRUD Operations

The module provides four primary configuration management functions:

#### `set_config`
Creates and stores a new configuration in the database. Each configuration consists of a key-value pair where the key is a unique identifier and the value can be any valid configuration data.

```rust
pub async fn set_config(state: SessionState, config: api::Config) -> RouterResponse<api::Config>
```

#### `read_config`
Retrieves a configuration by its key from the database.

```rust
pub async fn read_config(state: SessionState, key: &str) -> RouterResponse<api::Config>
```

#### `update_config`
Modifies an existing configuration's value while preserving its key.

```rust
pub async fn update_config(
    state: SessionState,
    config_update: &api::ConfigUpdate,
) -> RouterResponse<api::Config>
```

#### `config_delete`
Removes a configuration from the database using its key.

```rust
pub async fn config_delete(state: SessionState, key: String) -> RouterResponse<api::Config>
```

### Superposition-Enhanced Configuration Retrieval

The module implements a sophisticated configuration retrieval system that prioritizes superposition service values over database values, with configurable fallbacks to default values. This pattern is implemented for multiple data types:

- `get_config_bool` - Boolean configuration retrieval
- `get_config_string` - String configuration retrieval  
- `get_config_int` - Integer configuration retrieval
- `get_config_float` - Float configuration retrieval
- `get_config_object` - Generic object configuration retrieval (JSON-serializable types)

Each retrieval function follows the same elegant fallback pattern:
1. Attempts to retrieve from superposition service (if available)
2. Falls back to database storage if superposition fails
3. Returns configured default value if neither source has the key

## Data Flow and Architecture

The configuration management system implements a hierarchical fallback strategy that ensures configuration availability while supporting dynamic runtime updates.

```mermaid
graph TD
    A[Configuration Request] --> B{Superposition Service Available?}
    B -->|Yes| C[Try Superposition Service]
    B -->|No| F[Database Storage]
    C --> D{Success?}
    D -->|Yes| E[Return Config Value]
    D -->|No| F
    F --> G{Config Found?}
    G -->|Yes| H[Parse & Return Value]
    G -->|No| I[Return Default Value]
    H --> E
    I --> E
```

## Error Handling

The module implements comprehensive error handling with specific responses for different failure scenarios:

- **Duplicate Config Error**: Returned when attempting to insert a configuration with an existing key
- **Config Not Found Error**: Returned when attempting to read, update, or delete a non-existent configuration
- **Deserialization Error**: Returned when configuration values cannot be parsed to the expected type
- **Storage Errors**: General storage-related failures with appropriate context

## Usage Patterns

### Basic CRUD Operations

```rust
// Set a configuration
let config = api::Config {
    key: "max_retries".to_string(),
    value: "5".to_string()
};
set_config(state, config).await?;

// Read configuration
let config = read_config(state, "max_retries").await?;

// Update configuration
let update = api::ConfigUpdate {
    key: "max_retries".to_string(),
    value: Some("10".to_string())
};
update_config(state, &update).await?;

// Delete configuration
config_delete(state, "max_retries".to_string()).await?;
```

### Superposition-Enhanced Retrieval

```rust
// Boolean configuration with fallback
let feature_enabled = get_config_bool(
    &state,
    "feature.enabled.superposition",  // Superposition key
    "feature.enabled.db",             // Database key
    Some(context),                    // Optional context
    false                             // Default value
).await?;

// Object configuration with fallback
#[derive(Serialize, Deserialize)]
struct AppSettings {
    timeout: u64,
    retries: u32,
}

let settings: AppSettings = get_config_object(
    &state,
    "app.settings.superposition",
    "app.settings.db",
    Some(context),
    AppSettings { timeout: 30, retries: 3 }
).await?;
```

## Integration Points

This module integrates with several system components:

- **Database Layer**: Through `state.store` for persistent configuration storage
- **Superposition Service**: For dynamic, context-aware configuration management
- **API Layer**: Through standardized `RouterResponse` and `ApplicationResponse` types
- **Error Handling**: Utilizes the application's centralized error management system

## References

- Source implementation: `hyperswitch/crates/router/src/core/configs.rs`

The module's design emphasizes resilience and flexibility, making it suitable for production environments where configuration availability and runtime updates are critical requirements.