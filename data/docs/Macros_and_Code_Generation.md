
# Macros and Code Generation Module

This module provides a comprehensive suite of procedural macros and code generation utilities for the Hyperswitch payment processing system. These macros automate the generation of boilerplate code for error handling, database interactions, permissions, schema validation, encryption, and other common patterns.

## Overview

The module is organized into two main crates:

1. **euclid_macros** - Contains specialized macros for enum utilities and knowledge graph generation
2. **router_derive** - Provides core derive macros and attribute macros for API and database operations

## Core Components

### 1. Enum Utilities (euclid_macros)

#### EnumNums Derive Macro
[`hyperswitch/crates/euclid_macros/src/inner/enum_nums.rs`](hyperswitch/crates/euclid_macros/src/inner/enum_nums.rs)

Generates a `to_num()` method for enums that returns the index of each variant:

```rust
#[derive(EnumNums)]
enum Status {
    Pending,
    Processing,
    Completed,
}

// Generated implementation:
impl Status {
    pub fn to_num(&self) -> usize {
        match self {
            Self::Pending => 0,
            Self::Processing => 1,
            Self::Completed => 2,
        }
    }
}
```

#### Knowledge Graph Macro
[`hyperswitch/crates/euclid_macros/src/inner/knowledge.rs`](hyperswitch/crates/euclid_macros/src/inner/knowledge.rs)

A complex macro that compiles rule-based knowledge graphs for constraint solving. It defines:

- **Atoms**: Basic facts (e.g., `payment_method(card)`, `amount(>100)`)
- **Rules**: Relationships with strength indicators (`->` for normal, `->>` for strong)
- **Inference Engine**: Generates a constraint graph for evaluating rules

```rust
knowledge! {
    payment_method(card) & amount(>100) ->> requires_authentication;
    currency(in [USD, EUR]) & amount(<50) -> allow_payment;
}
```

### 2. API Error Handling (router_derive)

#### API Error Derive Macro
[`hyperswitch/crates/router_derive/src/macros/api_error.rs`](hyperswitch/crates/router_derive/src/macros/api_error.rs)

Automatically implements error handling for API responses:

```rust
#[derive(ApiError)]
#[error_type(ApiErrorType)]
enum PaymentError {
    #[error(code = "P001", message = "Payment failed: {reason}")]
    #[error_type(PaymentErrorType::Validation)]
    ValidationFailed { reason: String },
    
    #[error(code = "P002", message = "Insufficient funds")]
    #[error_type(PaymentErrorType::Processing)]
    InsufficientFunds,
}

// Generates:
// - std::error::Error implementation
// - error_type() method
// - error_code() method  
// - error_message() method
// - serde::Serialize implementation for API responses
```

### 3. Database Integration

#### Diesel ORM Macros
[`hyperswitch/crates/router_derive/src/macros/diesel.rs`](hyperswitch/crates/router_derive/src/macros/diesel.rs)

Provides two storage strategies for enums in PostgreSQL:

1. **Text Storage**: Stores enum as text value
2. **DbEnum Storage**: Stores as native PostgreSQL enum type

```rust
#[derive(DieselEnum)]
#[storage_type(storage_type = "text")]
enum PaymentStatus {
    Pending,
    Completed,
    Failed,
}

// Or for native PostgreSQL enums:
#[derive(DieselEnum)]
#[storage_type(storage_type = "db_enum")]
enum Currency {
    USD,
    EUR,
    GBP,
}
```

### 4. Permission System

#### Permission Generation Macro
[`hyperswitch/crates/router_derive/src/macros/generate_permissions.rs`](hyperswitch/crates/router_derive/src/macros/generate_permissions.rs)

Generates a comprehensive permission system with:

- Permission enums combining entity, resource, and scope
- Helper methods to extract components
- Resource-entity relationship mappings

```rust
generate_permissions! {
    permissions: {
        Payment: {
            scopes: [Read, Write, Delete],
            entities: [Merchant, Customer],
        },
        Refund: {
            scopes: [Create, Read],
            entities: [Merchant],
        }
    }
}

// Generates:
// - enum Permission with variants like CustomerPaymentRead, MerchantRefundCreate
// - ResourceExt trait with entities() method
// - Helper methods: scope(), entity_type(), resource()
```

### 5. Schema Generation

#### Polymorphic Schema Macro
[`hyperswitch/crates/router_derive/src/macros/generate_schema.rs`](hyperswitch/crates/router_derive/src/macros/generate_schema.rs)

Generates multiple API schemas from a single struct:

```rust
#[derive(GenerateSchemas)]
#[generate_schemas(PaymentCreateRequest, PaymentUpdateRequest)]
struct PaymentRequest {
    #[mandatory_in(PaymentCreateRequest = u64)]
    amount: i64,
    
    #[remove_in(PaymentUpdateRequest)]
    client_secret: String,
    
    #[schema(example = "USD")]
    currency: String,
}

// Generates:
// struct PaymentCreateRequest {
//     amount: u64,      // Required
//     currency: String,
// }
// 
// struct PaymentUpdateRequest {
//     amount: i64,      // Optional
//     currency: String,
// }
```

### 6. Encryption Support

#### ToEncryptable Derive Macro
[`hyperswitch/crates/router_derive/src/macros/to_encryptable.rs`](hyperswitch/crates/router_derive/src/macros/to_encryptable.rs)

Automates encryption/decryption functionality for sensitive data:

```rust
#[derive(ToEncryptable)]
struct PaymentMethod {
    card_number: String,
    #[encrypt(ty = String)]
    cvv: String,
    #[encrypt(ty = String)]
    expiry: String,
}

// Generates:
// - DecryptedPaymentMethod, EncryptedPaymentMethod structs
// - ToEncryptable trait implementations
// - Conversion methods between encrypted/decrypted forms
```

### 7. Utility Macros

#### Common Utilities
[`hyperswitch/crates/common_utils/src/macros.rs`](hyperswitch/crates/common_utils/src/macros.rs)

Provides various helper macros:

- **`id_type!`**: Defines strongly-typed ID types with validation
- **`newtype!`**: Creates newtype wrappers with dereferencing
- **`impl_enum_str!`**: Implements string serialization for enums
- **`impl_to_sql_from_sql_json!`**: JSON serialization for database types
- **`openapi_route!`**: OpenAPI route validation

```rust
// ID type definition
id_type!(PaymentId, "Payment identifier");

// Newtype wrapper
newtype!(Amount = i64, derives = (Debug, Clone, PartialEq));

// String serialization
impl_enum_str! {
    tag_delimiter = ":",
    pub enum Status {
        Pending { id: String },
        Complete { timestamp: i64 },
    }
}
```

## Architecture and Data Flow

```mermaid
graph TD
    A[Source Code] --> B[Procedural Macros]
    
    B --> C[Error Handling]
    B --> D[Database ORM]
    B --> E[Permission System]
    B --> F[Schema Generation]
    B --> G[Encryption Utilities]
    
    C --> H[Generated Error Types]
    D --> I[Diesel Implementations]
    E --> J[Permission Enums]
    F --> K[API Schemas]
    G --> L[Encryption Structs]
    
    H --> M[Compiled Binary]
    I --> M
    J --> M
    K --> M
    L --> M
    
    subgraph "Macro Processing"
        B --> N[AST Parsing]
        N --> O[Code Generation]
        O --> P[Token Stream Output]
    end
```

## Key Features

- **Compile-time Generation**: All code generation happens at compile time, ensuring type safety
- **Attribute-based Configuration**: Most macros use attributes for flexible configuration
- **Database Integration**: Seamless integration with Diesel ORM for PostgreSQL
- **API Documentation**: Automatic schema generation for OpenAPI documentation
- **Security**: Built-in support for field-level encryption
- **Permission Management**: Declarative permission system generation

## Implementation Notes

- All derive macros use Rust's procedural macro system with `syn` for parsing and `quote` for generation
- Error handling is robust with clear compile-time error messages
- Generated code follows Rust idioms and includes proper documentation
- Complex macros like `knowledge!` include cycle detection and validation