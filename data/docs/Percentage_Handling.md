
# Percentage Handling Module

The Percentage Handling module provides robust utilities for working with percentage values in the hyperswitch framework. This module includes comprehensive validation for both range (0-100%) and precision, ensuring data integrity when processing percentage values throughout the application.

## Overview

The core component is the `Percentage<T>` type which provides type-safe percentage handling with configurable precision. The module includes extensive test coverage to validate various edge cases including boundary conditions, precision requirements, and JSON deserialization scenarios.

## Key Components

### Percentage Type

The `Percentage<T>` struct is a generic type where `T` represents the precision (number of decimal places):

- **PRECISION_2**: Supports up to 2 decimal places for percentages
- **PRECISION_0**: Supports only whole number percentages (0 decimal places)

### Error Handling

The module uses `PercentageError::InvalidPercentageValue` to indicate validation failures. The error handling distinguishes between:
- Values outside the valid range (0-100%)
- Values exceeding the specified precision
- Malformed string inputs

## Validation Rules

### Range Validation

Percentage values must be within the inclusive range of 0 to 100:
- Valid: `0.00` to `100.00`
- Invalid: `-0.01` (below 0)
- Invalid: `100.01` (above 100)

### Precision Validation

The precision is enforced based on the type parameter:
- `Percentage<PRECISION_2>`: Maximum 2 decimal places
  - Valid: `2.22`, `2.2`, `2.20000` (truncated to 2.2)
  - Invalid: `2.221`
- `Percentage<PRECISION_0>`: No decimal places allowed
  - Valid: `2.0`, `100.0`
  - Invalid: `12.4`

## Data Flow

```mermaid
graph TD
    A[Input String/JSON] --> B{Parse Input}
    B --> C{Validate Range 0-100?}
    C -->|No| D[InvalidPercentageError]
    C -->|Yes| E{Validate Precision?}
    E -->|No| D
    E -->|Yes| F[Create Percentage<T>]
    F --> G[Get Percentage Value]
    G --> H[success!]
```

## API Usage

### Creating from String

```rust
use common_utils::types::Percentage;

// Create percentage with 2 decimal precision
let percentage = Percentage::<2>::from_string("25.50".to_string())
    .expect("Valid percentage");
assert_eq!(percentage.get_percentage(), 25.5);
```

### JSON Deserialization

```rust
// JSON with percentage field
let json = r#"
{
    "percentage": 18.75
}
"#;

let percentage: Percentage<2> = serde_json::from_str(json)
    .expect("Valid JSON percentage");
assert_eq!(percentage.get_percentage(), 18.75);
```

## Test Coverage

The module includes comprehensive test cases covering:

1. **Invalid Range Tests**
   - Values below 0%
   - Values above 100%

2. **Invalid Format Tests**
   - Malformed strings
   - Non-numeric inputs

3. **Valid Range Tests**
   - Boundary values (0% and 100%)
   - Mid-range values
   - Various decimal formats

4. **Precision Tests**
   - Valid precision for different types
   - Invalid precision detection

5. **Deserialization Tests**
   - Successful JSON parsing
   - Error scenarios (missing fields, invalid values)

## Error Messages

The module provides detailed error messages for debugging:

- Range errors: "percentage value X, expected value should be a float between 0 to 100"
- Precision errors: "precise to only upto N decimal digits"
- Missing field errors: "missing field `percentage`"

## References

- [hyperswitch/crates/common_utils/tests/percentage.rs](hyperswitch/crates/common_utils/tests/percentage.rs) - Complete test implementation and usage examples