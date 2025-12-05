
# Currency Conversion Module

The Currency Conversion module provides essential utilities for converting monetary amounts between different currencies using exchange rate management. This module handles conversions from any currency to another, with support for both direct and indirect conversions through a base currency.

## Overview

The core functionality centers around a single `convert` function that intelligently handles different conversion scenarios based on the relationship between the source currency, target currency, and the configured base currency. The module uses precise decimal arithmetic to ensure accuracy in financial calculations.

## Key Components

### Convert Function

The primary function `convert` handles currency conversion with the following signature:

```rust
pub fn convert(
    ex_rates: &ExchangeRates,
    from_currency: Currency,
    to_currency: Currency,
    amount: i64,
) -> Result<Decimal, CurrencyConversionError>
```

**Parameters:**
- `ex_rates`: A reference to exchange rates containing conversion factors
- `from_currency`: The source currency to convert from
- `to_currency`: The target currency to convert to
- `amount`: The monetary amount in the source currency's minor units (e.g., cents)

**Returns:** A `Result` containing the converted amount as a `Decimal` or a `CurrencyConversionError`

### Conversion Logic Flow

```mermaid
flowchart TD
    A[Input: from_currency, to_currency, amount] --> B{to_currency == base_currency?}
    B -->|Yes| C[Forward Conversion]
    B -->|No| D{from_currency == base_currency?}
    D -->|Yes| E[Backward Conversion]
    D -->|No| F[Forward to Base + Backward to Target]
    C --> G[Return Result]
    E --> G
    F --> G
```

## Conversion Strategies

The module implements three distinct conversion strategies:

### 1. Currency to Base Currency
When converting from a non-base currency to the base currency, the function performs a **forward conversion**:

```rust
ex_rates.forward_conversion(*money_minor.amount(), from_currency)
```

### 2. Base Currency to Target Currency
When converting from the base currency to another currency, the function performs a **backward conversion**:

```rust
ex_rates.backward_conversion(*money_minor.amount(), to_currency)
```

### 3. Cross-Currency Conversion
When neither currency is the base currency, a two-step conversion process is used:
1. Convert from source currency to base currency (forward conversion)
2. Convert from base currency to target currency (backward conversion)

```rust
let base_conversion_amt = ex_rates.forward_conversion(*money_minor.amount(), from_currency)?;
ex_rates.backward_conversion(base_conversion_amt, to_currency)
```

## Dependencies

The module relies on several external crates:
- `common_enums::Currency`: Currency type definitions
- `rust_decimal::Decimal`: Precise decimal arithmetic for financial calculations
- `rusty_money::Money`: Handling monetary values with proper currency formatting

## Error Handling

All conversions are wrapped in a `Result` type that can return a `CurrencyConversionError` if the conversion fails, ensuring robust error handling for invalid currencies, missing exchange rates, or calculation failures.

## Usage Example

Based on the test cases, here's how to use the conversion function:

```rust
use common_enums::Currency;
use std::collections::HashMap;
use currency_conversion::types::{ExchangeRates, CurrencyFactors};

// Set up exchange rates
let mut conversion = HashMap::new();
conversion.insert(Currency::INR, 
    CurrencyFactors::new(Decimal::new(823173, 4), Decimal::new(1214, 5)));

let ex_rates = ExchangeRates::new(Currency::USD, conversion);

// Perform conversion
let result = convert(&ex_rates, Currency::INR, Currency::USD, 2000)?;
```

## References

The core conversion logic is implemented in [`conversion.rs`](hyperswitch/crates/currency_conversion/src/conversion.rs), which provides the main `convert` function and comprehensive test cases covering all conversion scenarios.