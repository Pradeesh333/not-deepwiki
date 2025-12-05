
# Smithy Core

The Smithy Core module provides fundamental functionality for Smithy model generation and processing. This module serves as the foundation for creating Smithy Interface Definition Language (IDL) files from structured Rust data models, enabling automated generation of API specifications.

## Overview

Smithy Core consists of two main components:

1. **Type Definitions** - Comprehensive data structures representing Smithy models, shapes, and traits
2. **IDL Generator** - A generator capable of converting Smithy models into valid Smithy IDL files

The module supports complex Smithy features including multiple namespaces, shape resolution across namespaces, and comprehensive trait support.

## Core Components

### Type System

The type system is defined in the `types` module and provides a complete representation of Smithy constructs:

#### SmithyModel

```rust
pub struct SmithyModel {
    pub namespace: String,
    pub shapes: HashMap<String, SmithyShape>,
}
```

The `SmithyModel` represents a complete Smithy model within a specific namespace, containing all shape definitions for that namespace.

#### SmithyShape Enumeration

The core shape type system supports all major Smithy constructs:

```rust
#[serde(tag = "type")]
pub enum SmithyShape {
    Structure { /* ... */ },
    String { /* ... */ },
    Integer { /* ... */ },
    Long { /* ... */ },
    Boolean { /* ... */ },
    List { /* ... */ },
    Union { /* ... */ },
    Enum { /* ... */ },
}
```

Each shape variant contains specific attributes appropriate to its type, such as members for structures/unions, values for enums, and traits for all shapes.

#### SmithyTrait System

Comprehensive trait support is provided for expressing Smithy metadata:

```rust
#[serde(tag = "trait")]
pub enum SmithyTrait {
    Pattern { pattern: String },
    Range { min: Option<i64>, max: Option<i64> },
    Required,
    Documentation { documentation: String },
    Length { min: Option<u64>, max: Option<u64> },
    HttpLabel,
    HttpQuery { name: String },
    Mixin,
    JsonName { name: String },
    EnumValue { value: String },
}
```

### IDL Generator

The `SmithyGenerator` struct is responsible for converting Smithy models into Smithy IDL syntax:

#### Key Features

- **Namespace Management**: Automatically groups shapes by namespace and generates separate .smithy files
- **Type Resolution**: Intelligent cross-namespace type resolution with full qualification when needed
- **Trait Serialization**: Converts trait instances into proper Smithy IDL annotations
- **File Organization**: Creates output directory structure and generates appropriately named files

#### Usage Example

```rust
let mut generator = SmithyGenerator::new();
generator.add_model(model);
generator.generate_idl(&output_dir)?;
```

## Data Flow

```mermaid
graph TD
    A[Smithy Models] --> B[SmithyGenerator]
    B --> C[Namespace Grouping]
    C --> D[Shape Collection per Namespace]
    D --> E[Type Resolution]
    E --> F[IDL Generation]
    F --> G[File Writing]
    
    subgraph "Type Resolution"
        H[Shape-to-Namespace Map]
        I[Cross-namespace References]
        J[Primitive Type Handling]
    end
    
    E --> H
    E --> I
    E --> J
```

The generation process follows these steps:

1. **Model Collection**: Multiple Smithy models are added to the generator
2. **Namespace Analysis**: Shapes are grouped by their namespaces
3. **Cross-Reference Resolution**: A comprehensive map of all shapes to their namespaces is built
4. **IDL Generation**: Each namespace generates a separate .smithy file with resolved type references
5. **File Output**: Generated IDL content is written to the specified output directory

## Type Resolution System

The module includes sophisticated type resolution capabilities that handle:

### Primitive Type Mapping

Rust types are automatically mapped to Smithy primitives:
- `String`/`str` → `smithy.api#String`
- `i32` → `smithy.api#Integer`
- `i64` → `smithy.api#Long`
- `bool` → `smithy.api#Boolean`
- `time::PrimitiveDateTime` → `smithy.api#Timestamp`

### Generic Type Handling

Complex generic types are recursively resolved:
- `Option<T>` → resolves to inner type T
- `Vec<T>` → generates a new List shape with member type T
- `HashMap<K,V>` → maps to Smithy `Map<key: K, value: V>`
- `Box<T>` and `Secret<T>` → resolves to inner type T

### Cross-Namespace References

When shapes reference types from other namespaces, the generator automatically:
- Detects cross-namespace dependencies
- Fully qualifies type references with namespace prefixes
- Maintains same namespace references when possible for cleaner output

## Trait Processing

The trait system handles both **shape-level traits** and **member-level traits**:

### Shape-Level Traits
Applied to shapes directly (`@required`, `@documentation`, etc.)

### Member-Level Traits  
Applied to structure/union members (`@httpLabel`, `@jsonName`, etc.)

### Trait Serialization
Traits are serialized into valid Smithy IDL syntax, with proper quoting for string values and correct formatting for complex traits.

## References

- [lib.rs](hyperswitch/crates/smithy-core/src/lib.rs) - Module exports and public API
- [generator.rs](hyperswitch/crates/smithy-core/src/generator.rs) - SmithyGenerator implementation and IDL generation logic
- [types.rs](hyperswitch/crates/smithy-core/src/types.rs) - Complete type system definitions and type resolution utilities

## Integration Notes

This module serves as the foundation for higher-level Smithy tooling and can be integrated into build pipelines, code generation workflows, or API documentation processes. The serde-compatible types enable easy serialization/deserialization for configuration or intermediate storage.