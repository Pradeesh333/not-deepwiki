
# New Type Definitions

This module defines specialized wrapper types for handling sensitive information with built-in masking capabilities. It provides type-safe representations for various data structures like bank accounts, emails, phone numbers, and merchant identifiers while ensuring sensitive data is properly protected through automatic masking.

## Overview

The module leverages the `masking` crate to create newtypes that automatically apply masking rules when converting from regular strings or secrets. Each type maintains the underlying data as a `Secret<String>` while providing different masking strategies based on the data type.

## Core Components

### Generic Masking Function

The `apply_mask` function is the core utility that handles alphanumeric character masking:

```rust
fn apply_mask(val: &str, unmasked_char_count: usize, min_masked_char_count: usize) -> String
```

**Behavior:**
- Returns the original string if its length is less than or equal to `unmasked_char_count`
- Keeps `unmasked_char_count` characters unmasked at both start and end when possible
- Otherwise, keeps `unmasked_char_count` characters unmasked only at the end
- Only masks alphanumeric characters, preserving special characters

**Examples:**
- Sort Code: `(12-34-56, 2, 2)` → `12-**-56`
- Routing number: `(026009593, 3, 3)` → `026***593`
- CNPJ: `(12345678901, 4, 4)` → `*******8901`

## Masked Type Implementations

### Merchant Name

A validated merchant name with length restrictions:

```rust
#[nutype::nutype(
    derive(Clone, Serialize, Deserialize, Debug),
    validate(len_char_min = 1, len_char_max = MAX_ALLOWED_MERCHANT_NAME_LENGTH)
)]
pub struct MerchantName(String);
```

### Financial Institution Identifiers

#### Sort Code
- Keeps 2 unmasked characters from start and end
- Minimum 2 masked characters
- Example: `110011` → `11**11`

#### Routing Number
- Keeps 3 unmasked characters from start and end
- Minimum 3 masked characters
- Example: `056008849` → `056***849`

#### Bank Account Number
- Keeps 4 unmasked characters from start and end
- Minimum 4 masked characters
- Example: `12345678901234` → `1234******1234`

#### IBAN
- Keeps 5 unmasked characters from start and end
- Minimum 5 masked characters
- Example: `NL02ABNA0123456789` → `NL02A********56789`

#### BIC/SWIFT Code
- Keeps 3 unmasked characters from start
- Minimum 2 masked characters

### Contact Information

#### UPI VPA ID
Special handling for UPI identifiers with the `@` symbol:
```rust
// Splits at '@' and masks only the user identifier part
// Example: "someusername@okhdfcbank" → "so**********@okhdfcbank"
```

#### Email Address
Similar to UPI, masks only the user identifier:
```rust
// Example: "john.doe@example.com" → "jo**********@example.com"
```

#### Phone Number
Simple masked format showing only the last 2 digits:
```rust
// Example: "1234567890" → "**********90"
```

### PSP Token
- Uses standard masking with 3 unmasked start/end characters
- Minimum 3 masked characters

## Data Flow Architecture

```mermaid
graph TD
    A[Raw String/Secret] --> B{Type Selection}
    B -->|Sort Code| C[MaskedSortCode]
    B -->|Routing Number| D[MaskedRoutingNumber]
    B -->|Bank Account| E[MaskedBankAccount]
    B -->|IBAN| F[MaskedIban]
    B -->|Email| G[MaskedEmail]
    B -->|Phone| H[MaskedPhoneNumber]
    B -->|UPI| I[MaskedUpiVpaId]
    
    C --> J[apply_mask 2,2]
    D --> K[apply_mask 3,3]
    E --> L[apply_mask 4,4]
    F --> M[apply_mask 5,5]
    G --> N[Custom email logic]
    H --> O[Phone suffix masking]
    I --> P[Custom UPI logic]
    
    J --> Q[Secret<String>]
    K --> Q
    L --> Q
    M --> Q
    N --> Q
    O --> Q
    P --> Q
```

## Type Conversions

All masked types implement `From<String>` and `From<Secret<String>>` traits for easy conversion:

```rust
// Direct from string
let masked = MaskedBankAccount::from("1234567890".to_string());

// From secret
let secret = Secret::from("1234567890");
let masked = MaskedBankAccount::from(secret);
```

The `MaskedEmail` type also implements `ForeignFrom<Email>` for conversion from the `Email` PII type.

## Security Features

- **SecretStorage**: All masked data is stored as `Secret<String>` to prevent accidental exposure
- **Automatic Masking**: Masking is applied automatically during conversion
- **Preservation of Format**: Special characters and formatting are preserved in most masking strategies
- **Type Safety**: Newtype pattern prevents mixing of different sensitive data types

## Reference

This module is defined in `hyperswitch/crates/common_utils/src/new_type.rs` and provides the foundation for secure handling of sensitive payment and identifier data throughout the Hyperswitch system.