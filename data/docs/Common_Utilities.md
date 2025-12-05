
# Common Utilities

The Common Utilities module provides a comprehensive collection of widely used utilities and foundational helpers that serve as the backbone for the hyperswitch payment processing system. This module includes essential functionality for ID generation, date-time handling, custom serialization, cryptographic operations, and various other utility functions that are shared across the entire application.

## Core Components

### Module Structure

The Common Utilities module is organized into several specialized sub-modules, each handling specific aspects of utility functionality:

- **access_token**: Access token management utilities
- **consts**: Application-wide constants and configurations
- **crypto**: Cryptographic operations and security utilities
- **custom_serde**: Custom serialization and deserialization logic
- **encryption**: Data encryption functionality (marked for documentation updates)
- **errors**: Error handling and types
- **events**: Event system utilities (marked for documentation updates)
- **ext_traits**: Extended traits for enhanced functionality
- **fp_utils**: Functional programming utilities
- **hashing**: Hashing utilities and functions
- **id_type**: ID type definitions and generation
- **keymanager**: Key management operations (conditional feature)
- **link_utils**: Link processing utilities
- **macros**: Custom macro definitions
- **metrics**: Metrics collection utilities (conditional feature)
- **new_type**: New type wrappers and implementations
- **payout_method_utils**: Payout method handling utilities
- **pii**: Personally Identifiable Information handling
- **request**: Request processing utilities (marked for documentation updates)
- **signals**: Signal handling (conditional feature)
- **transformers**: Data transformation utilities
- **types**: Common type definitions
- **ucs_types**: Unified Connector Service interface definitions
- **validation**: Input validation utilities
- **tokenization**: Tokenization functionality (conditional feature)

### Key Features

#### ID Generation System

The module provides a robust ID generation system with multiple utility functions:

```rust
// Generate a nanoid with custom prefix and length
pub fn generate_id(length: usize, prefix: &str) -> String

// Generate with default length
pub fn generate_id_with_default_len(prefix: &str) -> String

// Generate time-ordered IDs
pub fn generate_time_ordered_id(prefix: &str) -> String
pub fn generate_time_ordered_id_without_prefix() -> String

// Pre-configured generators for common ID types
pub fn generate_customer_id_of_default_length() -> id_type::CustomerId
pub fn generate_organization_id_of_default_length() -> id_type::OrganizationId
pub fn generate_profile_id_of_default_length() -> id_type::ProfileId
pub fn generate_routing_id_of_default_length() -> id_type::RoutingId
pub fn generate_merchant_connector_account_id_of_default_length() -> id_type::MerchantConnectorAccountId
pub fn generate_profile_acquirer_id_of_default_length() -> id_type::ProfileAcquirerId
```

#### Date-Time Utilities

Comprehensive date-time handling capabilities are provided through the `date_time` module:

```rust
// Current time utilities
pub fn now() -> PrimitiveDateTime
pub fn now_unix_timestamp() -> i64

// Date formatting
pub fn format_date(date: PrimitiveDateTime, format: DateFormat) -> Result<String, time::error::Format>
pub fn date_as_yyyymmddthhmmssmmmz() -> Result<String, time::error::Format>
pub fn now_rfc7231_http_date() -> Result<String, time::error::Format>

// Async timing utility
#[cfg(feature = "async_ext")]
pub async fn time_it<T, Fut: futures::Future<Output = T>, F: FnOnce() -> Fut>(block: F) -> (T, f64)
```

The module supports multiple date formats through the `DateFormat` enum:
- `YYYYMMDDHHmmss`: Full timestamp format (20191105081132)
- `YYYYMMDD`: Date only format (20191105)
- `YYYYMMDDHHmm`: Timestamp without seconds (201911050811)
- `DDMMYYYYHHmmss`: European date format (05112019081132)

#### Structured Date Formatting

The module provides a type-safe approach to date formatting using strategy patterns:

```rust
pub struct DateTime<T: TimeStrategy>
```

Implementations include:
- `DDMMYYYY`: Format as 05112019
- `YYYYMMDD`: Format as 20191105  
- `YYYYMMDDHHmmss`: Format as 20191105081132

#### Database Connection Utilities

The `DbConnectionParams` trait provides a standardized interface for database connection configuration:

```rust
pub trait DbConnectionParams {
    fn get_username(&self) -> &str;
    fn get_password(&self) -> Secret<String>;
    fn get_host(&self) -> &str;
    fn get_port(&self) -> u16;
    fn get_dbname(&self) -> &str;
    fn get_database_url(&self, schema: &str) -> String;
}
```

## Architecture and Data Flow

```mermaid
graph TB
    A[Common Utils Module] --> B[ID Generation]
    A --> C[Date Time Utils]
    A --> D[Serialization]
    A --> E[Crypto & Security]
    A --> F[Validation]
    A --> G[Type Definitions]
    
    B --> B1[Nano ID Generator]
    B --> B2[Time Ordered IDs]
    B --> B3[Typed ID Generators]
    
    C --> C1[Current Time]
    C --> C2[Formatting]
    C --> C3[Strategy Pattern]
    
    D --> D1[Custom Serde]
    D --> D2[Base64 Serializer]
    D --> D3[Transformers]
    
    E --> E1[Encryption]
    E --> E2[Hashing]
    E --> E3[PII Handling]
    
    F --> F1[Input Validation]
    F --> F2[Type Constraints]
    
    G --> G1[Common Types]
    G --> G2[New Types]
    G --> G3[UCS Types]
```

## Key Dependencies

The Common Utilities module relies on several external crates:
- `masking`: For handling sensitive data and PII
- `time`: Comprehensive date-time handling
- `nanoid`: URL-friendly unique ID generation
- `uuid`: Universally Unique Identifiers
- `base64_serde`: Base64 serialization support
- `serde`: Serialization framework

## Usage Patterns

### Basic ID Generation

```rust
// Generate a customer ID
let customer_id = generate_customer_id_of_default_length();

// Generate a custom ID
let custom_id = generate_id(12, "txn");

// Generate a time-ordered ID for sorting
let sorted_id = generate_time_ordered_id("payment");
```

### Date-Time Operations

```rust
use common_utils::date_time::{self, DateFormat, DateTime, YYYYMMDDHHmmss};

// Get current timestamp
let now = date_time::now();

// Format with specific pattern
let formatted = date_time::format_date(now, DateFormat::YYYYMMDDHHmmss)?;

// Use structured formatting
let structured: DateTime<YYYYMMDDHHmmss> = now.into();
```

### Database Connection

```rust
impl DbConnectionParams for MyConfig {
    // Implement required methods...
    fn get_database_url(&self, schema: &str) -> String {
        // Uses default implementation
    }
}
```

## Feature Flags

The module supports several conditional features:
- `keymanager`: Enables key management functionality
- `metrics`: Enables metrics collection
- `async_ext`: Enables async timing utilities
- `signals`: Enables signal handling
- `v2` + `tokenization_v2`: Enables tokenization features

## Testing

The module includes comprehensive test coverage, particularly for ID generation functionality:

```rust
#[test]
fn test_generate_id_with_alphanumeric_id() {
    let alphanumeric_id = AlphaNumericId::from(generate_id(10, "def").into());
    assert!(alphanumeric_id.is_ok())
}
```

## References

- **Source File**: `hyperswitch/crates/common_utils/src/lib.rs`[^1]

This module serves as the foundational utility layer for the hyperswitch system, providing essential functionality that is consistently used across different components of the payment processing infrastructure.

[^1]: https://github.com/hyperswitch/hyperswitch/blob/main/crates/common_utils/src/lib.rs