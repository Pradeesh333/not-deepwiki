
# PII Management Module

The PII Management module provides comprehensive handling of Personally Identifiable Information (PII) with built-in masking strategies and validation for sensitive data types. This module ensures that sensitive information like phone numbers, email addresses, IP addresses, client secrets, and UPI VPAs are properly protected through custom masking strategies while maintaining database compatibility through Diesel ORM integration.

## Core Components

### Phone Number Handling

The `PhoneNumber` struct wraps a phone number with custom masking that reveals only the last 4 digits while masking the rest with asterisks. Phone numbers are validated before being stored and support database serialization/deserialization.

**Key Features:**
- Validates phone number format using `validate_phone_number()`
- Masks all digits except the last 4 (e.g., `+1234567890` becomes `*******7890`)
- Supports Diesel ORM operations for database persistence
- Handles international phone number formats

```rust
// Example usage
let phone = PhoneNumber::from_str("+1234567890")?;
// Display will show masked version: *******7890
```

### Email Address Management

The `Email` struct provides email validation and masking that hides the entire local part (before @) while preserving the domain part.

**Key Features:**
- Validates email format using `validate_email()`
- Masks the local part completely (e.g., `user@example.com` becomes `****@example.com`)
- Supports the "Redacted" constant for already masked emails
- Database-compatible with Diesel ORM integration

```rust
// Example usage
let email = Email::from_str("user@example.com")?;
// Display will show: ****@example.com
```

### IP Address Protection

The `IpAddress` strategy masks IP addresses by showing only the first octet and replacing the remaining three octets with asterisks.

**Masking Strategy:**
- IPv4 format validation (4 octets, each 1-3 digits)
- Shows only first octet (e.g., `192.168.1.1` becomes `192.**.**.**`)
- Falls back to type representation for invalid IPs

### Client Secret Masking

The `ClientSecret` strategy handles application client secrets with format validation and partial masking that preserves the first two segments.

**Masking Logic:**
- Validates 4-segment format containing "pay" and "secret" tokens
- Preserves first two segments, masks remaining content
- Example: `pay_uszFB2QGe9MmLY65ojhT_secret_tLjTz9tAQxUVEFqfmOIP` becomes `pay_uszFB2QGe9MmLY65ojhT_***************************`

### UPI VPA (Virtual Payment Address) Protection

The `UpiVpaMaskingStrategy` masks UPI identifiers by hiding the user identifier portion while preserving the bank/PSP name.

**Masking Behavior:**
- Validates VPA format with `@` separator
- Masks user part completely (e.g., `username@bank` becomes `*******@bank`)

## Data Flow and Architecture

```mermaid
graph TD
    A[PII Data Input] --> B{Validation}
    B -->|Valid| C[Secret Wrapper with Strategy]
    B -->|Invalid| D[ValidationError]
    C --> E[Persistence Layer]
    C --> F[Display/Logging]
    E --> G[Database Store]
    F --> H[Masked Output]
    G --> I[Diesel ORM]
```

### Architecture Components

1. **Input Validation Layer**: Each PII type implements validation before wrapping
2. **Strategy Pattern**: Custom masking strategies implement the `Strategy` trait
3. **Secret Wrapper**: Uses `Secret<T, Strategy>` type from the masking crate
4. **Database Integration**: Diesel ORM traits for serialization to/from database
5. **Display Layer**: Automatic masking when displaying or logging

## Database Integration

All PII types implement Diesel ORM traits for seamless database operations:

- `FromSql<sql_types::Text, DB>`: Deserializing from database text fields
- `ToSql<sql_types::Text, DB>`: Serializing to database text fields
- `Queryable<sql_types::Text, DB>`: Query operations support
- `AsExpression<sql_types::Text>`: Expression building for queries

## Constants and Types

- `REDACTED`: Constant string `"Redacted"` for pre-masked values
- `SecretSerdeValue`: Type alias for `Secret<serde_json::Value>` for JSON secrets

## Error Handling

The module uses `error_stack` for comprehensive error reporting:
- `ValidationError`: Input validation failures
- `ParsingError`: String parsing errors with specific error types
- Detailed error messages for debugging

## Testing

The module includes comprehensive unit tests covering:
- Valid and invalid input scenarios for all PII types
- Masking strategy correctness
- Database serialization edge cases
- Error handling paths[reference: hyperswitch/crates/common_utils/src/pii.rs]

## Usage Guidelines

1. Always create PII instances using the `from_str()` method for validation
2. Access underlying values through the `ExposeInterface` trait when needed
3. Rely on automatic masking for logging and display purposes
4. Ensure database schema uses TEXT columns for PII fields
5. Handle validation errors appropriately in application code[reference: hyperswitch/crates/common_utils/src/pii.rs]