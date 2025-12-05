
# Common Validation Utilities

The Common Validation Utilities module provides a comprehensive suite of validation functions for common data types including email addresses, phone numbers, domain names, and security checks for XSS/SQL injection attacks. These utilities are essential building blocks for input validation throughout the HyperSwitch application.

## Overview

The validation module (`hyperswitch/crates/common_utils/src/validation.rs`) contains three main categories of validation functions:
- **Data format validation** (email, phone numbers)
- **Domain validation** against allowed patterns
- **Security validation** (XSS/SQLi detection)

## Key Components

### Email Validation

The `validate_email` function provides robust email address validation using regex patterns:

```rust
pub fn validate_email(email: &str) -> CustomResult<(), ValidationError>
```

**Validation criteria:**
- Uses a comprehensive regex pattern matching RFC-standard email formats
- Enforces maximum length of 319 characters
- Case-insensitive matching for local and domain parts
- Supports special characters in local part (., !, #, $, %, &, ', *, +, /, =, ?, ^, _, `, {, |, }~, -)
- Validates domain structure and character sequences

**Regex pattern:**
```rust
r"^(?i)[a-z0-9.!#$%&\'*+/=?^_`{|}~-]+@[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?(?:\.[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?)+$"
```

### Phone Number Validation

The `validate_phone_number` function leverages the `phonenumber` crate for international phone number validation:

```rust
pub fn validate_phone_number(phone_number: &str) -> Result<(), ValidationError>
```

**Features:**
- International phone number parsing without requiring country code
- Validates against standard E.164 formats
- Supports various international dialing formats including spaces and special characters
- Returns detailed error messages for invalid formats

### Domain Validation

The `validate_domain_against_allowed_domains` function validates domains against configurable allow-lists using glob patterns:

```rust
pub fn validate_domain_against_allowed_domains(
    domain: &str,
    allowed_domains: HashSet<String>,
) -> bool
```

**Features:**
- Supports glob pattern matching for flexible domain rules
- Allows wildcard patterns (e.g., `*.example.com`)
- Returns boolean result indicating match status
- Includes error logging for invalid glob patterns

### Security Validation

The `contains_potential_xss_or_sqli` function provides comprehensive security validation against web-based attacks:

```rust
pub fn contains_potential_xss_or_sqli(input: &str) -> bool
```

**Security checks include:**

#### XSS Detection
- HTML event handlers (`onload`, `onclick`, `onmouseover`, etc.)
- JavaScript protocols (`javascript:`)
- Data URLs with HTML content (`data:text/html`)
- HTML tags and script content using `ammonia` sanitizer
- Case-insensitive pattern matching

#### SQL Injection Detection
- SQL tautology attacks (`' OR '1'='1`)
- UNION-based attacks
- DML operations (`INSERT INTO`, `DROP TABLE`)
- Database access patterns (`information_schema`)
- Time-based attacks (`SLEEP()`)
- SQL comments (`--`, `;`)

#### Encoding Detection
- Percent-encoded malicious payloads
- URL decoding before validation
- Detection of suspicious encoding patterns

## Data Flow

```mermaid
flowchart TD
    A[Input Data] --> B{Validation Type}
    
    B -->|Email| C[validate_email]
    B -->|Phone| D[validate_phone_number]
    B -->|Domain| E[validate_domain_against_allowed_domains]
    B -->|Security| F[contains_potential_xss_or_sqli]
    
    C --> G[Regex Pattern Matching]
    D --> H[phonenumber crate parsing]
    E --> I[Glob Pattern Matching]
    F --> J[URL Decoding]
    
    J --> K[XSS Pattern Detection]
    J --> L[SQLi Pattern Detection]
    J --> M[Encoding Detection]
    
    G --> N[Validation Result]
    H --> N
    I --> N
    K --> N
    L --> N
    M --> N
    
    N --> O[Success/ ValidationError]
```

## Usage Examples

### Email Validation
```rust
use common_utils::validation::validate_email;

match validate_email("user@example.com") {
    Ok(()) => println!("Valid email"),
    Err(e) => println!("Invalid email: {}", e),
}
```

### Phone Number Validation
```rust
use common_utils::validation::validate_phone_number;

match validate_phone_number("+1-555-123-4567") {
    Ok(()) => println!("Valid phone number"),
    Err(e) => println!("Invalid phone number: {}", e),
}
```

### Domain Validation
```rust
use common_utils::validation::validate_domain_against_allowed_domains;
use std::collections::HashSet;

let mut allowed_domains = HashSet::new();
allowed_domains.insert("*.example.com".to_string());
allowed_domains.insert("trusted.org".to_string());

let is_valid = validate_domain_against_allowed_domains("api.example.com", allowed_domains);
// Returns true
```

### Security Validation
```rust
use common_utils::validation::contains_potential_xss_or_sqli;

let safe_input = "My Company Ltd.";
let malicious_input = "<script>alert('xss')</script>";

assert!(!contains_potential_xss_or_sqli(safe_input));
assert!(contains_potential_xss_or_sqli(malicious_input));
```

## Error Handling

All validation functions return either `Result<(), ValidationError>` or boolean values. The `ValidationError` type provides detailed error messages for debugging and user feedback.

**Common error scenarios:**
- Empty or malformed input data
- Regex compilation failures (rare, logged for monitoring)
- Invalid glob patterns in domain allow-lists
- Phone number parsing failures

## Performance Considerations

- Regex patterns are compiled using `LazyLock` for optimal performance
- Security validation performs multiple checks in sequence for comprehensive coverage
- Phone number validation uses the optimized `phonenumber` crate
- Domain validation short-circuits on first match

## References

- `hyperswitch/crates/common_utils/src/validation.rs` - Main implementation file
- `hyperswitch/crates/common_utils/src/lib.rs` - Module declaration and exports