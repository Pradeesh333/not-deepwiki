
# Development Utilities (hsdev)

The `hsdev` module provides essential development utilities for the Hyperswitch project, primarily focusing on database migration management through a command-line interface tool.

## Overview

`hsdev` is a CLI utility designed to streamline database operations during development. It reads database configuration from TOML files and executes pending database migrations automatically. The tool is particularly useful for developers who need to manage database schema changes across different environments.

## Key Components

### Main Application (`main.rs`)

The core application logic is implemented in `main.rs` and handles:

- **Command-line argument parsing** using the `clap` crate
- **TOML file processing** for configuration management
- **Database connection establishment** using Diesel
- **Migration execution** with automatic rollback on failure

#### Command Line Interface

The application accepts the following arguments:

```rust
struct Args {
    #[arg(short, long, value_hint = ValueHint::FilePath)]
    toml_file: std::path::PathBuf,  // Path to configuration file
    
    #[arg(long, default_value_t = String::from(""))]
    toml_table: String,             // Optional table name within TOML
}
```

### Configuration Module (`input_file.rs`)

The `input_file.rs` module defines the data structure for database configuration:

```rust
#[derive(Deserialize)]
pub struct InputData {
    username: String,
    password: String, 
    dbname: String,
    host: String,
    port: u16,
}
```

## Data Flow

The application follows a structured workflow for database migration:

1. **Configuration Loading**: Reads TOML configuration from specified file
2. **Table Resolution**: Optionally extracts specific table from TOML data
3. **Connection Parsing**: Converts database credentials to PostgreSQL URL format
4. **Database Connection**: Establishes connection using Diesel
5. **Migration Discovery**: Finds migration directory automatically
6. **Migration Execution**: Runs pending migrations with stdout output

```mermaid
flowchart TD
    A[Parse CLI Args] --> B[Read TOML File]
    B --> C[Parse TOML Content]
    C --> D[Get Target Table]
    D --> E[Extract InputData]
    E --> F[Generate PostgreSQL URL]
    F --> G[Establish DB Connection]
    G --> H[Find Migration Directory]
    H --> I[Run Pending Migrations]
    I --> J[Output Results]
```

## Configuration Format

### Basic Configuration

A minimal TOML configuration file:

```toml
username = "db_user"
password = "db_pass" 
dbname = "db_name"
host = "localhost"
port = 5432
```

### Table-Specific Configuration

For organizing multiple environments:

```toml
[database]
username = "db_user"
password = "db_pass"
dbname = "db_name" 
host = "localhost"
port = 5432
```

Use with `--toml_table database` flag to specify the table.

## Usage Examples

### Basic Usage

```bash
hsdev --toml-file config.toml
```

### With Specific Table

```bash
hsdev --toml-file config.toml --toml-table database
```

## Error Handling

The application implements comprehensive error handling:

- **File I/O errors**: Gracefully handles missing or unreadable files
- **TOML parsing errors**: Provides clear feedback for malformed configuration
- **Database connection failures**: Reports connection issues explicitly  
- **Migration errors**: Outputs migration failures with appropriate messaging

## Testing

The module includes unit tests covering:

- TOML parsing and table extraction functionality
- Database URL generation from configuration
- Input validation and type conversion

Tests can be run with `cargo test` within the `hsdev` crate directory.

## Dependencies

- `clap`: Command-line argument parsing
- `diesel`: Database connection and migration management
- `diesel_migrations`: Migration execution framework
- `toml`: Configuration file parsing
- `serde`: Data deserialization support

## References

- Main application logic: [hyperswitch/crates/hsdev/src/main.rs](hyperswitch/crates/hsdev/src/main.rs)
- Configuration handling: [hyperswitch/crates/hsdev/src/input_file.rs](hyperswitch/crates/hsdev/src/input_file.rs)