
# Card Validation Module

The Card Validation module provides comprehensive utilities and data structures for validating card numbers, handling network tokens, and managing card expiration information. This module implements industry-standard validation algorithms and provides secure handling of sensitive card data through strong encryption and masking strategies.

## Overview

This module consists of two main components:
- **Card Data Structures** - Secure containers for card numbers, security codes, and expiration dates
- **Validation Logic** - Comprehensive validation including Luhn algorithm, format checking, and network identification

## Core Components

### CardNumber
A secure wrapper around card numbers using `StrongSecret` encryption. Provides methods for extracting card components while maintaining security.

```rust
pub struct CardNumber(StrongSecret<String, CardNumberStrategy>);
```

**Key Methods:**
- `get_card_isin()` - Extracts the first 6 digits (Bank Identification Number)
- `get_extended_card_bin()` - Extracts the first 8 digits
- `get_last4()` - Returns the last 4 digits of the card number
- `is_cobadged_card()` - Detects if the card matches multiple network patterns
- `to_network_token()` - Converts to NetworkToken representation

### NetworkToken
Similar to CardNumber but specifically designed for network token handling, providing the same interface methods.

```rust
pub struct NetworkToken(StrongSecret<String, CardNumberStrategy>);
```

### CardExpiration
Secure container for card expiration dates with built-in validation against current date.

```rust
pub struct CardExpiration {
    pub month: CardExpirationMonth,
    pub year: CardExpirationYear,
}
```

**Key Methods:**
- `is_expired()` - Checks if the card has expired (includes timezone compensation)
- `get_month()` - Returns the month component
- `get_year()` - Returns the year component

### CardSecurityCode
Secure wrapper for card security codes (CVV/CVC) with validation for 0-9999 range.

```rust
pub struct CardSecurityCode(StrongSecret<u16>);
```

## Validation Process

The validation follows a multi-step pipeline:

```mermaid
flowchart TD
    A[Input Card Number] --> B[Remove Whitespace]
    B --> C[Character Validation]
    C --> D[Length Check 8-19 digits]
    D --> E[Luhn Algorithm]
    E --> F{Valid Test Card?}
    F -->|Yes| G[Accept]
    F -->|No| H{Luhn Valid?}
    H -->|Yes| G
    H -->|No| I[Reject]
    G --> J[Create CardNumber]
    J --> K[Extract BIN/Last4]
    K --> L[Cobadge Detection]
```

## Validation Algorithms

### Luhn Algorithm Implementation
The module implements the Luhn algorithm for checksum validation:

```rust
pub fn luhn(number: &[u8]) -> bool {
    number
        .iter()
        .rev()
        .enumerate()
        .map(|(idx, element)| {
            ((*element * 2) / 10 + (*element * 2) % 10) * ((idx as u8) % 2)
                + (*element) * (((idx + 1) as u8) % 2)
        })
        .sum::<u8>()
        % 10
        == 0
}
```

### Card Network Detection
Uses regex patterns to identify card networks for cobadge detection. Supports:
- Visa, Mastercard, American Express
- Discover, Maestro, RuPay
- Diners Club, JCB, CarteBlanche
- And several regional networks

## Security Features

### CardNumberStrategy
Implements custom masking strategy for sensitive data display:
- Shows first 6 digits followed by asterisks for valid-length cards
- Falls back to type-only display for invalid formats

### StrongSecret Integration
All sensitive data is wrapped in `StrongSecret` containers:
- Card numbers use `StrongSecret<String, CardNumberStrategy>`
- Security codes use `StrongSecret<u16>`
- Expiration data components use appropriate `StrongSecret` types

## Test Cards Support
The module recognizes valid test cards for development environments:
- `4000100511112003`
- `6000100611111203` 
- `3000100811111072`
- `9000100111111111`

These are only accepted in non-production environments.

## Error Handling

The module defines `CardNumberValidationErr` for validation-specific errors:
- Invalid characters in card number
- Invalid card number length (outside 8-19 digits)
- Failed Luhn checksum validation
- Network token validation failures

## Constants

```rust
pub const MIN_CARD_NUMBER_LENGTH: usize = 8;  // ISO standard minimum
pub const MAX_CARD_NUMBER_LENGTH: usize = 19; // ISO standard maximum
```

## Usage Examples

### Creating and Validating Card Numbers
```rust
use cards::validate::CardNumber;
use std::str::FromStr;

let card_number = CardNumber::from_str("4111 1111 1111 1111")?;
let bin = card_number.get_card_isin(); // "411111"
let last4 = card_number.get_last4();   // "1111"

// Check cobadge status
let is_cobadged = card_number.is_cobadged_card()?;
```

### Working with Expiration
```rust
use cards::{CardExpiration, CardExpirationMonth, CardExpirationYear};

let expiration = CardExpiration::try_from((12, 2025))?;
if expiration.is_expired()? {
    println!("Card has expired");
}
```

## References

- **hyperswitch/crates/cards/src/lib.rs** - Main data structures and security implementations
- **hyperswitch/crates/cards/src/validate.rs** - Validation algorithms and card network detection logic