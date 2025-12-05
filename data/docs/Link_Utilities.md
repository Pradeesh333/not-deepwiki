
# Link Utilities

The Link Utilities module provides comprehensive functionality for generating, validating, and managing various types of links within the HyperSwitch ecosystem. This module handles payment links, payout links, domain validation, and UI configurations for different link types.

## Overview

This module serves as a centralized utility for link-related operations, including:
- Status management for different link types
- Domain validation with strict and wildcard support
- UI configuration management
- Payment method handling
- Database serialization/deserialization operations

## Core Components

### Link Status Management

#### GenericLinkStatus
A generic enum that encompasses status tracking for multiple link types:

```rust
pub enum GenericLinkStatus {
    PaymentMethodCollect(PaymentMethodCollectStatus),
    PayoutLink(PayoutLinkStatus),
}
```

#### PaymentMethodCollectStatus
Specific status variants for payment method collection links:
- **Initiated**: Link was initialized
- **Invalidated**: Link was expired or invalidated
- **Submitted**: Payment method details were submitted

#### PayoutLinkStatus
Status variants for payout links:
- **Initiated**: Link was initialized
- **Invalidated**: Link was expired or invalidated
- **Submitted**: Payout details were submitted

Both status types implement custom `FromSql` and `ToSql` traits for PostgreSQL JSONB storage, ensuring proper serialization and deserialization with type safety.

### Link Data Structures

#### PayoutLinkData
Comprehensive structure representing a payout link:

```rust
pub struct PayoutLinkData {
    pub payout_link_id: String,
    pub customer_id: id_type::CustomerId,
    pub payout_id: id_type::PayoutId,
    pub link: url::Url,
    pub client_secret: Secret<String>,
    pub session_expiry: u32,
    pub ui_config: GenericLinkUiConfig,
    pub enabled_payment_methods: Option<Vec<EnabledPaymentMethod>>,
    pub amount: MinorUnit,
    pub currency: enums::Currency,
    pub allowed_domains: HashSet<String>,
    pub form_layout: Option<UIWidgetFormLayout>,
    pub test_mode: Option<bool>,
}
```

### UI Configuration

#### GenericLinkUiConfig
Manages the visual appearance of links:

```rust
pub struct GenericLinkUiConfig {
    pub logo: Option<url::Url>,
    pub merchant_name: Option<Secret<String>>,
    pub theme: Option<String>,
}
```

#### GenericLinkUiConfigFormData
Form-specific UI configuration with required fields:

```rust
pub struct GenericLinkUiConfigFormData {
    pub logo: url::Url,
    pub merchant_name: Secret<String>,
    pub theme: String,
}
```

### Payment Methods

#### EnabledPaymentMethod
Structure for defining enabled payment methods:

```rust
pub struct EnabledPaymentMethod {
    pub payment_method: enums::PaymentMethod,
    pub payment_method_types: HashSet<enums::PaymentMethodType>,
}
```

## Domain Validation

The module provides two utility functions for domain validation:

### validate_strict_domain()
Validates domains without wildcard characters using a strict regex pattern. Supports:
- Standard domain names (example.com)
- Subdomains (sub.example.com)
- URLs with protocols and ports (https://example.com:8080)
- IP addresses (127.0.0.1:443)

### validate_wildcard_domain()
Validates domains with wildcard character support using a more permissive regex pattern. Supports all strict domain patterns plus:
- Wildcard subdomains (*.com)
- Wildcard ports (example.com:*)
- Complete wildcards (*:*)

## Data Flow Flowchart

```mermaid
graph TD
    A[Link Creation Request] --> B{Link Type?}
    B -->|Payment Method Collect| C[PaymentMethodCollectStatus::Initiated]
    B -->|Payout Link| D[PayoutLinkStatus::Initiated]
    
    C --> E[Store as GenericLinkStatus]
    D --> E
    
    E --> F[Domain Validation]
    F --> G{Domain Type?}
    G -->|Strict| H[validate_strict_domain]
    G -->|Wildcard| I[validate_wildcard_domain]
    
    H --> J[Domain Valid?]
    I --> J
    J -->|No| K[Reject Link]
    J -->|Yes| L[Create Link Data]
    
    L --> M[Apply UI Config]
    M --> N[Set Payment Methods]
    N --> O[Store in Database]
    
    O --> P[Link Ready]
    
    P --> Q[Client Interaction]
    Q --> R{User Action}
    R -->|Submit Details| S[Update to Submitted Status]
    R -->|Expiry/Invalidation| T[Update to Invalidated Status]
    
    S --> U[Persist Status Change]
    T --> U
```

## Database Integration

All major data structures implement Diesel ORM traits for PostgreSQL integration:
- `FromSqlRow` for database row mapping
- `AsExpression<Jsonb>` for type-safe queries
- Custom `ToSql` and `FromSql` implementations for JSONB storage
- Proper error handling with `error_stack`

## Security Considerations

- Client secrets are properly masked using the `Secret` type
- Domain validation prevents unauthorized embedding of links
- Test mode support allows for safe testing without restrictions
- Allowed domains are enforced through HashSet storage

## Testing

The module includes comprehensive test coverage for:
- Regex pattern validation
- Strict domain validation scenarios
- Wildcard domain validation scenarios
- Edge cases and invalid inputs

## References

- Implementation file: [hyperswitch/crates/common_utils/src/link_utils.rs](hyperswitch/crates/common_utils/src/link_utils.rs)
- Constants for regex patterns: Referenced via `consts` module
- Error handling: Uses `ParsingError` enum from the errors module