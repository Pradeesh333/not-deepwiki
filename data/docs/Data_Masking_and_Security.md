
# Data Masking and Security

The Data Masking and Security module provides a comprehensive framework for handling sensitive data through secure secret management, exposure control, and configurable masking strategies. This module ensures that personal identifiable information (PII) and other sensitive data are protected from accidental exposure while maintaining secure memory management.

## Overview

This module implements a secret-keeping library inspired by the `secrecy` crate, providing wrapper types and traits that help prevent accidental copying, logging, or exposure of sensitive data. The library ensures that secrets are securely wiped from memory when dropped, following zero-knowledge principles.

## Core Components

### Secret Wrapper Types

The module provides several wrapper types for handling sensitive data:

#### `Secret<SecretType, MaskingStrategy>`
The primary wrapper for sensitive data that provides:
- **Secure storage** of sensitive values with automatic memory zeroization on drop
- **Configurable masking strategies** for debugging and logging
- **Controlled exposure** through trait-based interfaces

```rust
use masking::Secret;

let secret_number = Secret::<AccountNumber>::new(AccountNumber("123456789".to_string()));
```

#### `StrongSecret<SecretType, MaskingStrategy>`
A variant that requires the secret type to implement `DefaultIsZeroes` for additional security guarantees.

### Masking Strategies

The module implements a strategy pattern for data masking:

#### `WithType` Strategy
Shows the type name when displaying masked secrets:
```
*** AccountNumber ***
```

#### `WithoutType` Strategy
Generic masking without type information:
```
*** ***
```

#### `JsonMaskStrategy`
Advanced JSON masking that preserves structure while obfuscating values:
- **Strings**: Shows first and last character with length indicator (`"a**6**e"` for "abcdef")
- **Numbers**: Replaces digits with asterisks (`"***"`)
- **Booleans**: Partially masks (`"**true"` or `"**false"`)
- **Objects/Arrays**: Recursively masks nested values while preserving structure

### Trait Interfaces

The module provides several key traits for secure data access:

#### `PeekInterface<S>`
Provides secure access references without exposing ownership:
```rust
fn peek(&self) -> &S           // Immutable reference
fn peek_mut(&mut self) -> &mut S  // Mutable reference
```

#### `ExposeInterface<S>`
Consumes the secret and returns the inner value:
```rust
fn expose(self) -> S
```

#### `ExposeOptionInterface<S>`
Handles optional secrets:
```rust
fn expose_option(self) -> Option<S>
```

#### `SwitchStrategy<FromStrategy, ToStrategy>`
Converts between different masking strategies:
```rust
fn switch_strategy(self) -> Self::Output
```

## Integration Support

### Serde Integration
When the `serde` feature is enabled, the module provides:
- `SerializableSecret` trait for controlled serialization
- `masked_serialize` macro for custom masking in JSON output
- Automatic serialization of secret values in JSON format

### Database Integration
- **Diesel**: Support for database operations
- **Cassandra**: Integration with Cassandra database operations

### Protocol Buffers
- **Proto-tonic**: Support for protobuf message encoding/decoding

## Data Flow

```mermaid
graph TD
    A[Sensitive Data Input] --> B[Secret Wrapper Creation]
    B --> C[Apply Masking Strategy]
    C --> D{Operation Type}
    
    D -->|Debug/Display| E[Masked Output]
    D -->|Serialize| F[JSON Serialization]
    D -->|Access| G[Peek Interface]
    D -->|Expose| H[Expose Interface]
    
    E --> I[Type-based or Generic Masking]
    F --> J[Custom JSON Masking]
    G --> K[Reference Access]
    H --> L[Value Extraction]
    
    M[Memory Drop] --> N[Zeroization]
```

## Usage Examples

### Basic Secret Creation and Masking

```rust
use masking::Secret;
use masking::strategy::WithType;

#[derive(Clone, Debug, PartialEq, Eq)]
pub struct AccountNumber(String);

let secret = Secret::<AccountNumber>::new(AccountNumber("123456789".to_string()));

// Debug output shows type name
println!("{:?}", secret); // Output: *** AccountNumber ***

// Access the actual value
let account_number = secret.expose();
```

### Custom Masking Strategy

```rust
use masking::{Secret, Strategy};
use std::fmt;

enum LowercaseStrategy {}

impl<T> Strategy<T> for LowercaseStrategy
where
    T: fmt::Display
{
    fn fmt(val: &T, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{}", val.to_string().to_ascii_lowercase())
    }
}

let secret: Secret<String, LowercaseStrategy> = Secret::new("HELLO".to_string());
assert_eq!("hello", &format!("{:?}", secret));
```

### JSON Serialization with Masking

```rust
use masking::{Secret, SerializableSecret};
use serde::Serialize;

#[derive(Serialize)]
struct PaymentInfo {
    card_number: Secret<String>,
    cvv: Secret<String>,
}

let payment = PaymentInfo {
    card_number: Secret::new("4242424242424242".to_string()),
    cvv: Secret::new("123".to_string()),
};

let json = serde_json::to_string(&payment)?;
// Output: {"card_number":"4****6","cvv":"1*2"}
```

## Security Features

- **Memory Safety**: Automatic zeroization of memory when secrets are dropped
- **Exposure Prevention**: Debug implementations that never reveal actual values
- **Controlled Access**: Trait-based access patterns prevent accidental exposure
- **Type Safety**: Generic typing ensures compile-time guarantees about data handling
- **Integration Security**: Database and serialization integrations that maintain privacy

## Memory Management

The module uses the `zeroize` crate to ensure that sensitive data is securely wiped from memory when secrets go out of scope. This prevents data remnants from remaining in memory where they could potentially be accessed through memory dumps or other attack vectors.

## References

- Main library implementation: [lib.rs](hyperswitch/crates/masking/src/lib.rs)
- Secret wrapper implementation: [secret.rs](hyperswitch/crates/masking/src/secret.rs)
- Strategy implementations: [strategy.rs](hyperswitch/crates/masking/src/strategy.rs)
- Trait interfaces: [abs.rs](hyperswitch/crates/masking/src/abs.rs)
- Test examples: [basic.rs](hyperswitch/crates/masking/tests/basic.rs)