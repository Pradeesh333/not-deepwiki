
# Router Environment Module

The Router Environment module provides comprehensive environment-related utilities and configurations for the Hyperswitch payment router. This module handles environment detection, logging infrastructure, configuration management, and deployment-specific settings.

## Overview

The module is organized into several key components:

- **Environment Detection**: Identifies the current runtime environment (development, integration, sandbox, production)
- **Logging Infrastructure**: Provides structured logging with multiple output formats and telemetry integration
- **Configuration Management**: Handles environment-specific configuration loading with override capabilities
- **Build Information**: Tracks version, commit, and build metadata for deployment tracking

## Key Components

### Environment Detection (`env.rs`)

The environment module provides utilities to detect and work with different deployment environments:

```rust
#[derive(Debug, Clone, PartialEq)]
pub enum Env {
    Development,
    Integ,
    Sandbox,
    Production,
}

pub fn which() -> Env {
    // Detects environment from RUN_ENV variable
    // Defaults to Development in debug, Production in release
}
```

**Key Functions:**
- `which()`: Returns the current environment based on `RUN_ENV` variable
- `prefix_for_env()`: Returns three-letter prefix (dev, integ, snd, prd)
- `workspace_path()`: Gets the Cargo workspace root directory

### Configuration System (`logger/config.rs`)

The configuration system supports hierarchical configuration loading:

```rust
pub struct Config {
    pub log: Log,
}

pub struct Log {
    pub file: LogFile,
    pub console: LogConsole,
    pub telemetry: LogTelemetry,
}
```

**Configuration Priority:**
1. Default values from `Default` trait implementation
2. Environment-specific TOML files (development.toml, sandbox.toml, production.toml)
3. Environment variables prefixed with `ROUTER__` (double underscore separator)

### Logging Infrastructure

The logging system is built around `tracing` and provides:

#### File Logging
- Hourly log rotation
- Configurable path and filename
- Level-based filtering with crate-specific directives

#### Console Logging
- Multiple format options: Default, JSON, Pretty JSON
- Colorized output for Default format
- Structured logging for production

#### Telemetry Integration
- OpenTelemetry traces and metrics
- Configurable sampling rates
- Route-based tracing with conditional sampling
- AWS X-Ray ID generator support

### Logging Setup (`logger/setup.rs`)

The `setup()` function initializes the complete logging subsystem:

```rust
pub fn setup(
    config: &Log,
    service_name: &str,
    crates_to_filter: &[&str],
) -> Result<TelemetryGuard, ConfigError>
```

**Features:**
- Configures file, console, and telemetry outputs
- Sets up environment filters for workspace crates
- Returns guards to ensure proper resource cleanup

### Formatting Layer (`logger/formatter.rs`)

Provides structured JSON logging with automatic field enrichment:

```rust
pub struct FormattingLayer<W, F> {
    // Automatically adds:
    // - hostname, pid, env
    // - version, build (with vergen)
    // - service, timestamp
    // - file, line, function context
}
```

**Implicit Keys:**
The formatter automatically includes reserved fields in all log entries:
- System info: `hostname`, `pid`, `env`
- Build info: `version`, `build` (when vergen feature enabled)
- Context info: `service`, `time`, `file`, `line`, `fn`
- Trace context: `request_id`, `merchant_id`, `flow`, etc.

### Storage Layer (`logger/storage.rs`)

Manages span context and data persistence:

```rust
pub struct Storage<'a> {
    pub values: HashMap<&'a str, serde_json::Value>,
}
```

**Features:**
- Automatic field inheritance from parent spans
- Persistent key propagation for critical fields
- Duration tracking for span execution time

**Persistent Keys:**
- `payment_id`, `connector_name`, `merchant_id`
- `flow`, `payment_method`, `status_code`

## Data Flow

```mermaid
graph TB
    A[Application Start] --> B[Load Environment Config]
    B --> C[Detect Environment]
    C --> D[Load TOML Config]
    D --> E[Apply Env Var Overrides]
    E --> F[Initialize Logging]
    
    F --> G[File Logging]
    F --> H[Console Logging]
    F --> I[Telemetry Pipeline]
    
    G --> J[Log Rotation]
    H --> K[Format Output]
    I --> L[OpenTelemetry Export]
    
    K --> M[Structured JSON]
    J --> M
    L --> N[Traces/Metrics Backend]
```

## Usage Examples

### Basic Setup

```rust
use router_env::{config, logger};

// Load configuration
let config = config::Config::new()?;

// Initialize logging
let _guard = logger::setup(
    &config.log,
    "my_service",
    &["crate1", "crate2"], // Verbose logging for these crates
)?;
```

### Custom Log Fields

```rust
use router_env::{logger, router_env};
use serde_json::json;

let mut default_fields = HashMap::new();
default_fields.insert("region".to_string(), json!("us-west-2"));

let formatting_layer = logger::FormattingLayer::new_with_implicit_entries(
    "my_service",
    std::io::stdout,
    default_fields,
    serde_json::ser::CompactFormatter,
)?;
```

### Environment-Specific Configuration

Create environment-specific TOML files:

**config/development.toml:**
```toml
[log.console]
enabled = true
level = "debug"
log_format = "default"

[log.file]
enabled = true
level = "trace"
```

**config/production.toml:**
```toml
[log.console]
enabled = false

[log.file]
enabled = true
level = "info"

[log.telemetry]
traces_enabled = true
metrics_enabled = true
otel_exporter_otlp_endpoint = "https://otel-collector:4317"
```

## Feature Flags

- `vergen`: Enables build information tracking (version, commit, build metadata)
- `actix_web`: Integrates with Actix Web framework for request tracing
- `log_custom_entries_to_extra`: Separates custom log fields into an `extra` JSON field
- `log_extra_implicit_fields`: Includes additional implicit fields in root log entries
- `log_active_span_json`: Logs span entry/exit events as separate JSON entries

## Logger Types (`logger/types.rs`)

Defines standardized types for consistent logging:

```rust
pub enum Tag {
    General,
    RedisGet,
    RedisSet,
    ApiIncomingRequest,
    ApiOutgoingRequest,
    DbCreate,
    DbRead,
    // ... more variants
}

pub enum Flow {
    HealthCheck,
    PaymentsCreate,
    PaymentsRetrieve,
    RefundsCreate,
    // ... 200+ flow variants
}
```

These enums provide:
- **Tag**: Categorizes log events by type/operation
- **Flow**: Identifies specific business logic flows for payment processing

## Build Information Macros

When `vergen` feature is enabled, provides build metadata:

```rust
let version = router_env::version!();
let build = router_env::build!();
let commit = router_env::commit!();
let service = router_env::service_name!();
```

## References

- `hyperswitch/crates/router_env/src/lib.rs` - Main module exports
- `hyperswitch/crates/router_env/src/env.rs` - Environment detection utilities
- `hyperswitch/crates/router_env/src/logger/config.rs` - Configuration structures
- `hyperswitch/crates/router_env/src/logger/setup.rs` - Logging initialization
- `hyperswitch/crates/router_env/src/logger/formatter.rs` - Log formatting
- `hyperswitch/crates/router_env/src/logger/storage.rs` - Span data storage
- `hyperswitch/crates/router_env/src/logger/types.rs` - Standardized logging types