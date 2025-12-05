
# Common Types Module

The Common Types module provides a comprehensive set of data structures, enums, and primitive wrappers that are used across the entire Hyperswitch codebase. This module ensures type safety, consistency, and reusability of common data patterns throughout the application.

## Module Structure

```
common_types/
├── lib.rs                           # Main module exports
├── consts/                          # Constants definitions
├── customers/                       # Customer-related types
├── domain/                          # Domain-specific types
├── payment_methods/                 # Payment method types
├── payments/                        # Payment-related types
├── primitive_wrappers/              # Wrapper types for primitives
├── refunds/                         # Refund-related types
├── three_ds_decision_rule_engine/   # 3DS decision engine types
└── callback_mapper/                 # Callback mapping types
```

## Core Type Definitions

### Amount and Currency Types

The module provides a sophisticated amount handling system that supports different currency representations:

```rust
#[derive(Default, Debug, Clone, Copy, PartialEq)]
pub struct MinorUnit(i64);

#[derive(Default, Debug, Clone, PartialEq, Eq)]
pub struct StringMinorUnit(String);

#[derive(Default, Debug, Clone, Copy, PartialEq)]
pub struct FloatMajorUnit(f64);

#[derive(Default, Debug, Clone, PartialEq, Eq)]
pub struct StringMajorUnit(String);
```

These types support different currency precision levels:
- **Zero decimal currencies** (e.g., JPY)
- **Two decimal currencies** (e.g., USD, EUR)
- **Three decimal currencies** (e.g., BHD)

### Percentage Type

A type-safe percentage representation with configurable precision:

```rust
#[derive(Clone, Default, Debug, PartialEq, Serialize)]
pub struct Percentage<const PRECISION: u8> {
    percentage: f32,
}
```

The Percentage type ensures values are within 0-100 range and respects the specified decimal precision.

### Surcharge Type

Supports both fixed and rate-based surcharges:

```rust
#[derive(Clone, Debug, PartialEq, Serialize, serde::Deserialize)]
#[serde(rename_all = "snake_case", tag = "type", content = "value")]
pub enum Surcharge {
    Fixed(MinorUnit),
    Rate(Percentage<{ consts::SURCHARGE_PERCENTAGE_PRECISION_LENGTH }>),
}
```

## Domain Types

### URL Type

A wrapper around `url::Url` with database integration:

```rust
#[derive(Debug, serde::Deserialize, AsExpression, serde::Serialize, Clone, PartialEq, Eq, ToSchema)]
#[diesel(sql_type = sql_types::Text)]
pub struct Url(url::Url);
```

### Time Range Type

For filtering operations with time bounds:

```rust
#[derive(Debug, Clone, Copy, serde::Serialize, serde::Deserialize, PartialEq, Eq, Hash, ToSchema)]
pub struct TimeRange {
    #[serde(with = "crate::custom_serde::iso8601")]
    pub start_time: PrimitiveDateTime,
    #[serde(default, with = "crate::custom_serde::iso8601::option")]
    pub end_time: Option<PrimitiveDateTime>,
}
```

## Length-Constrained String Types

The module provides type-safe string wrappers with length validation:

### Description Type

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Deserialize, serde::Serialize, AsExpression)]
#[diesel(sql_type = sql_types::Text)]
pub struct Description(LengthString<MAX_DESCRIPTION_LENGTH, 1>);
```

### Statement Descriptor Type

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Deserialize, serde::Serialize, AsExpression)]
#[diesel(sql_type = sql_types::Text)]
pub struct StatementDescriptor(LengthString<MAX_STATEMENT_DESCRIPTOR_LENGTH, 1>);
```

### Publishable Key Type

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Deserialize, serde::Serialize, AsExpression)]
#[diesel(sql_type = sql_types::Text)]
pub struct PublishableKey(LengthString<PUBLISHABLE_KEY_LENGTH, PUBLISHABLE_KEY_LENGTH>);
```

## Primitive Wrappers

The module includes specialized boolean wrappers for extended authorization scenarios:

### Extended Authorization Booleans

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq, Serialize, Deserialize, AsExpression)]
#[diesel(sql_type = diesel::sql_types::Bool)]
pub struct ExtendedAuthorizationAppliedBool(bool);

#[derive(Clone, Copy, Debug, Eq, PartialEq, Serialize, Deserialize, AsExpression)]
#[diesel(sql_type = diesel::sql_types::Bool)]
pub struct RequestExtendedAuthorizationBool(bool);

#[derive(Clone, Copy, Debug, Eq, PartialEq, AsExpression, Serialize, Deserialize)]
#[diesel(sql_type = diesel::sql_types::Bool)]
pub struct AlwaysRequestExtendedAuthorization(bool);
```

## User-Related Types

### Lineage Context

Represents the hierarchical context of a user within the system:

```rust
#[derive(Clone, Debug, serde::Serialize, serde::Deserialize, AsExpression, FromSqlRow)]
#[diesel(sql_type = diesel::sql_types::Jsonb)]
pub struct LineageContext {
    pub user_id: String,
    pub merchant_id: id_type::MerchantId,
    pub role_id: String,
    pub org_id: id_type::OrganizationId,
    pub profile_id: id_type::ProfileId,
    pub tenant_id: id_type::TenantId,
}
```

### Theme Lineage

Supports multi-level theme inheritance for different entity types:

```rust
#[derive(Debug, Deserialize, Serialize, PartialEq, Eq)]
#[serde(tag = "entity_type", rename_all = "snake_case")]
pub enum ThemeLineage {
    Tenant {
        tenant_id: id_type::TenantId,
    },
    Organization {
        tenant_id: id_type::TenantId,
        org_id: id_type::OrganizationId,
    },
    Merchant {
        tenant_id: id_type::TenantId,
        org_id: id_type::OrganizationId,
        merchant_id: id_type::MerchantId,
    },
    Profile {
        tenant_id: id_type::TenantId,
        org_id: id_type::OrganizationId,
        merchant_id: id_type::MerchantId,
        profile_id: id_type::ProfileId,
    },
}
```

## Specialized Types

### Connector Transaction ID

Handles transaction identifiers with automatic hashing for long values:

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Deserialize, serde::Serialize, AsExpression)]
#[diesel(sql_type = sql_types::Text)]
pub enum ConnectorTransactionId {
    TxnId(String),
    HashedData(String),
}
```

### Semantic Version

Type-safe semantic version handling:

```rust
#[derive(Debug, Clone, PartialEq, Eq, FromSqlRow, AsExpression, Ord, PartialOrd)]
#[diesel(sql_type = Jsonb)]
#[derive(Serialize, serde::Deserialize)]
pub struct SemanticVersion(#[serde(with = "Version")] Version);
```

### Browser Information

For 3DS 2.0 compliance:

```rust
#[derive(ToSchema, Debug, Clone, serde::Deserialize, serde::Serialize, Eq, PartialEq, AsExpression)]
#[diesel(sql_type = Jsonb)]
pub struct BrowserInformation {
    pub color_depth: Option<u8>,
    pub java_enabled: Option<bool>,
    pub java_script_enabled: Option<bool>,
    pub language: Option<String>,
    pub screen_height: Option<u32>,
    pub screen_width: Option<u32>,
    pub time_zone: Option<i32>,
    pub ip_address: Option<std::net::IpAddr>,
    pub accept_header: Option<String>,
    pub user_agent: Option<String>,
    pub os_type: Option<String>,
    pub os_version: Option<String>,
    pub device_model: Option<String>,
    pub accept_language: Option<String>,
    pub referer: Option<String>,
}
```

## Amount Conversion System

The module provides a trait-based system for converting between different amount representations:

```rust
pub trait AmountConvertor: Send {
    type Output;
    fn convert(&self, amount: MinorUnit, currency: enums::Currency) -> Result<Self::Output, error_stack::Report<ParsingError>>;
    fn convert_back(&self, amount: Self::Output, currency: enums::Currency) -> Result<MinorUnit, error_stack::Report<ParsingError>>;
}
```

Different implementations include:
- `StringMinorUnitForConnector`
- `StringMajorUnitForCore`
- `StringMajorUnitForConnector`
- `FloatMajorUnitForConnector`
- `MinorUnitForConnector`

## Data Flow Architecture

```mermaid
graph TD
    A[API Request] --> B[Core System]
    B --> C[Amount Processing]
    C --> D[AmountConvertor]
    D --> E[Connector Format]
    E --> F[External Connector]
    
    G[Database] --> H[Type Deserialization]
    H --> I[Domain Types]
    I --> B
    
    J[User Context] --> K[LineageContext]
    K --> L[ThemeLineage]
    L --> M[Theme Configuration]
    
    N[Validation] --> O[Length Constrained Types]
    O --> P[Database Storage]
```

## Key Features

1. **Type Safety**: Strong typing with compile-time guarantees
2. **Database Integration**: Full Diesel ORM support for all types
3. **Serialization**: Comprehensive serde support for API integrations
4. **Validation**: Built-in validation for constrained types
5. **Extensibility**: Modular design allowing easy addition of new types
6. **Precision Handling**: Sophisticated currency and percentage handling
7. **Hierarchical Context**: Support for multi-tenant architecture with lineage tracking

## References

- [hyperswitch/crates/common_types/src/lib.rs](hyperswitch/crates/common_types/src/lib.rs) - Main module declarations
- [hyperswitch/crates/common_utils/src/types.rs](hyperswitch/crates/common_utils/src/types.rs) - Core type definitions
- [hyperswitch/crates/common_utils/src/types/primitive_wrappers.rs](hyperswitch/crates/common_utils/src/types/primitive_wrappers.rs) - Primitive wrapper types
- [hyperswitch/crates/common_utils/src/types/user/core.rs](hyperswitch/crates/common_utils/src/types/user/core.rs) - User context types
- [hyperswitch/crates/common_utils/src/types/user/theme.rs](hyperswitch/crates/common_utils/src/types/user/theme.rs) - Theme and lineage types