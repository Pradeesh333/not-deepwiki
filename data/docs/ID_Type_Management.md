
# ID Type Management

The ID Type Management module provides a comprehensive system for defining, generating, and validating various identifier types used throughout the HyperSwitch payment platform. This module ensures consistent ID formats, validates input constraints, and provides type-safe handling of identifiers across different system components.

## Architecture Overview

The module follows a hierarchical design with base ID types that provide core functionality, and specialized ID types that implement domain-specific behaviors. All ID types share common validation rules while maintaining their unique prefixes and generation patterns.

```mermaid
graph TD
    A[AlphaNumericId] --> B[LengthId]
    B --> C[GlobalId]
    B --> D[Specialized ID Types]
    
    D --> E[PaymentId]
    D --> F[CustomerId]
    D --> G[MerchantId]
    D --> H[ApiKeyId]
    D --> I[Other ID Types]
    
    J[CellId] --> C
    
    K[GenerateId Trait] --> D
```

## Core Components

### Base ID Types

#### AlphaNumericId
The foundational type that enforces valid character sets for all identifiers. Located in `id_type.rs`, it validates that IDs contain only ASCII alphanumeric characters, underscores, and hyphens.

```rust
pub(crate) struct AlphaNumericId(String);

impl AlphaNumericId {
    pub fn from(input_string: Cow<'static, str>) -> Result<Self, AlphaNumericIdError> {
        let invalid_character = get_invalid_input_character(input_string.clone());
        if let Some(invalid_character) = invalid_character {
            Err(AlphaNumericIdError(input_string.to_string(), invalid_character))?
        }
        Ok(Self(input_string.to_string()))
    }
}
```

**Key Features:**
- Validates character sets (alphanumeric + '_' + '-')
- Provides unchecked creation for internal use
- Generates new IDs with prefixes

#### LengthId
A generic type that enforces minimum and maximum length constraints on top of alphanumeric validation.

```rust
pub(crate) struct LengthId<const MAX_LENGTH: u8, const MIN_LENGTH: u8>(AlphaNumericId);
```

**Validation Rules:**
- Minimum length enforcement
- Maximum length enforcement
- Inherits alphanumeric validation from AlphaNumericId

### Global ID System

The global ID system (`global_id.rs`) provides distributed system support by embedding cell identification within IDs.

#### Structure
```
{cell_id:5}_{entity_prefix:3}_{uuid:32}_{random:24}
```

#### Components

**CellId**
Identifies specific deployment instances in a distributed architecture:
```rust
pub struct CellId(LengthId<CELL_IDENTIFIER_LENGTH, CELL_IDENTIFIER_LENGTH>);
```

**GlobalEntity**
Enumerates entities that can have global IDs:
- Customer (`cus`)
- Payment (`pay`)
- Attempt (`att`)
- AttemptGroup (`atg`)
- PaymentMethod (`pm`)
- Refund (`ref`)
- PaymentMethodSession (`pms`)
- Token (`tok`)

**GlobalId**
Combines cell and entity information:
```rust
pub(crate) struct GlobalId(LengthId<MAX_GLOBAL_ID_LENGTH, MIN_GLOBAL_ID_LENGTH>);

impl GlobalId {
    pub fn generate(cell_id: &CellId, entity: GlobalEntity) -> Self {
        let prefix = format!("{}_{}", cell_id.get_string_repr(), entity.prefix());
        let id = generate_time_ordered_id(&prefix);
        let alphanumeric_id = AlphaNumericId::new_unchecked(id);
        Self(LengthId::new_unchecked(alphanumeric_id))
    }
}
```

## Specialized ID Types

### Payment-Related IDs

#### PaymentId (`payment.rs`)
Handles payment transaction identifiers with additional utility methods:
```rust
impl PaymentId {
    pub fn get_hash_key_for_kv_store(&self) -> String {
        format!("pi_{}", self.0 .0 .0)
    }
    
    pub fn get_attempt_id(&self, attempt_count: i16) -> String {
        format!("{}_{attempt_count}", self.get_string_repr())
    }
    
    pub fn generate_client_secret(&self) -> String {
        generate_id_with_default_len(&format!("{}_secret", self.get_string_repr()))
    }
}
```

#### Global Payment IDs (`global_id/payment.rs`)
Provides distributed payment identification:
- `GlobalPaymentId`
- `GlobalAttemptId` 
- `GlobalAttemptGroupId`

### Entity-Specific IDs

#### CustomerId (`customer.rs`)
Standard customer identifier with prefix "cus":
```rust
crate::id_type!(CustomerId, "A type for customer_id that can be used for customer ids");
crate::impl_default_id_type!(CustomerId, "cus");
```

#### MerchantId (`merchant.rs`)
Complex merchant identifier with multiple generation methods:
```rust
impl MerchantId {
    pub fn from_merchant_name(merchant_name: MerchantName) -> Self {
        let merchant_id_prefix = merchant_name_string.trim().to_lowercase().replace(' ', "");
        let alphanumeric_id = AlphaNumericId::new_unchecked(generate_id_with_default_len(&merchant_id_prefix));
        let length_id = LengthId::new_unchecked(alphanumeric_id);
        Self(length_id)
    }
    
    pub fn new_from_unix_timestamp() -> Self {
        let merchant_id = format!("merchant_{}", date_time::now_unix_timestamp());
        // ... validation
    }
}
```

#### ApiKeyId (`api_key.rs`)
API key identifier with event tracking capabilities:
```rust
impl ApiKeyId {
    pub fn generate_key_id(prefix: &'static str) -> Self {
        Self(crate::generate_ref_id_with_default_length(prefix))
    }
}

impl crate::events::ApiEventMetric for ApiKeyId {
    fn get_api_event_type(&self) -> Option<crate::events::ApiEventsType> {
        Some(crate::events::ApiEventsType::ApiKey { key_id: self.clone() })
    }
}
```

### Additional ID Types

The module includes numerous other specialized ID types:
- `AuthenticationId` - Authentication session IDs
- `ClientSecretId` - Client secret identifiers
- `InvoiceId` - Invoice tracking
- `OrganizationId` - Organization identification
- `ProfileId` - Payment profile IDs
- `SubscriptionId` - Subscription management
- `TenantId` - Multi-tenant support
- `WebhookEndpointId` - Webhook configuration

## ID Generation Patterns

### Standard Generation
Most ID types use the common pattern:
```rust
crate::impl_default_id_type!(IdType, "prefix");
```

This expands to:
```rust
impl GenerateId for IdType {
    fn generate() -> Self {
        Self(crate::generate_id_with_default_len("prefix"))
    }
}
```

### Custom Generation
Some types implement custom generation logic based on business requirements, such as MerchantId generating from merchant names or timestamps.

## Validation and Error Handling

The module provides comprehensive error handling through specific error types:

### AlphaNumericIdError
```rust
#[derive(Debug, Deserialize, Hash, Serialize, Error, Eq, PartialEq)]
#[error("value `{0}` contains invalid character `{1}`")]
pub(crate) struct AlphaNumericIdError(String, char);
```

### LengthIdError
```rust
#[derive(Debug, Error, PartialEq, Eq)]
pub(crate) enum LengthIdError {
    #[error("the maximum allowed length for this field is {0}")]
    MaxLengthViolated(u8),
    #[error("the minimum required length for this field is {0}")]
    MinLengthViolated(u8),
    #[error("{0}")]
    AlphanumericIdError(AlphaNumericIdError),
}
```

### GlobalIdError
```rust
#[derive(Debug, Error, PartialEq, Eq)]
pub(crate) enum GlobalIdError {
    #[error("The id format is invalid, expected format is {{cell_id:5}}_{{entity_prefix:3}}_{{uuid:32}}_{{random:24}}")]
    InvalidIdFormat,
    #[error("{0}")]
    LengthIdError(#[from] LengthIdError),
    #[error("{0}")]
    CellIdError(#[from] CellIdError),
}
```

## Database Integration

All ID types implement diesel ORM traits for seamless database integration:

```rust
impl<DB> ToSql<sql_types::Text, DB> for IdType
where
    DB: Backend,
    String: ToSql<sql_types::Text, DB>,
{
    fn to_sql<'b>(&'b self, out: &mut Output<'b, '_, DB>) -> diesel::serialize::Result {
        self.0 .0 .0.to_sql(out)
    }
}

impl<DB> FromSql<sql_types::Text, DB> for IdType
where
    DB: Backend,
    String: FromSql<sql_types::Text, DB>,
{
    fn from_sql(value: DB::RawValue<'_>) -> diesel::deserialize::Result<Self> {
        let string_val = String::from_sql(value)?;
        Ok(Self(AlphaNumericId::new_unchecked(string_val)))
    }
}
```

## Serialization Support

All ID types support JSON serialization/deserialization, enabling easy integration with APIs and external systems:

```rust
impl<'de> Deserialize<'de> for AlphaNumericId {
    fn deserialize<D>(deserializer: D) -> Result<Self, D::Error>
    where
        D: serde::Deserializer<'de>,
    {
        let deserialized_string = String::deserialize(deserializer)?;
        Self::from(deserialized_string.into()).map_err(serde::de::Error::custom)
    }
}
```

## Usage Patterns

### Creating New IDs
```rust
let payment_id = PaymentId::generate();
let customer_id = CustomerId::generate();

// With custom prefix
let api_key_id = ApiKeyId::generate_key_id("custom");
```

### Validating External IDs
```rust
let customer_id = CustomerId::try_from("cus_external123".into())?;
```

### Global ID Creation
```rust
let cell_id = CellId::from_string("cell001")?;
let global_payment_id = GlobalId::generate(&cell_id, GlobalEntity::Payment);
```

## Macro System

The module uses sophisticated macros to reduce boilerplate and ensure consistency across ID types:

- `crate::id_type!()` - Defines basic ID type structure
- `crate::impl_id_type_methods!()` - Implements common methods
- `crate::impl_debug_id_type!()` - Debug formatting
- `crate::impl_default_id_type!()` - Default generation
- `crate::impl_queryable_id_type!()` - Database query support
- `crate::impl_to_sql_from_sql_id_type!()` - Database serialization

## References

- Core ID Infrastructure: `hyperswitch/crates/common_utils/src/id_type.rs`
- Global ID System: `hyperswitch/crates/common_utils/src/id_type/global_id.rs`
- Payment IDs: `hyperswitch/crates/common_utils/src/id_type/payment.rs`
- Customer IDs: `hyperswitch/crates/common_utils/src/id_type/customer.rs`
- Merchant IDs: `hyperswitch/crates/common_utils/src/id_type/merchant.rs`
- API Key IDs: `hyperswitch/crates/common_utils/src/id_type/api_key.rs`