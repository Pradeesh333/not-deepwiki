
# Router Core Card Testing Guard

The Card Testing Guard module provides comprehensive protection against fraudulent card testing activities by implementing multi-layered validation checks and fingerprinting mechanisms. This module is essential for preventing malicious actors from testing stolen credit card numbers through payment systems.

## Overview

The Card Testing Guard operates as a security layer that validates payment requests based on various risk factors including IP addresses, customer IDs, and card fingerprints. It uses caching mechanisms to track and block suspicious activities temporarily.

## Core Components

### Main Module Structure

The module is organized into two main files:
- `card_testing_guard.rs` - Main module entry point with error handling
- `utils.rs` - Core validation and fingerprint generation logic

### Key Functions

#### `validate_card_testing_guard_checks`

This is the primary validation function that orchestrates all card testing guard checks. It takes the following parameters:

```rust
pub async fn validate_card_testing_guard_checks(
    state: &SessionState,
    browser_info: Option<&BrowserInformation>,  // v2 or serde_json::Value for v1
    card_number: cards::CardNumber,
    customer_id: &Option<CustomerId>,
    business_profile: &domain::Profile,
) -> RouterResult<Option<CardTestingGuardData>>
```

**Validation Flow:**
1. Checks if card testing guard is configured for the business profile
2. Generates a fingerprint for the card number
3. Performs three types of validation checks:
   - Card IP blocking (if enabled)
   - Guest user card blocking (if enabled)
   - Customer ID blocking (if enabled)
4. Returns comprehensive guard data structure with cache keys and configuration

#### `generate_fingerprint`

Creates a unique fingerprint for card numbers using HMAC-SHA512:

```rust
pub async fn generate_fingerprint(
    card_number: cards::CardNumber,
    business_profile: &domain::Profile,
) -> RouterResult<Secret<String>>
```

The fingerprint generation process:
- Uses the business profile's secret key for HMAC signing
- Applies SHA-512 hashing to the card number
- Returns the result as a hex-encoded secret string

#### `increment_blocked_count_in_cache`

Updates blocking counters in the cache system when suspicious activity is detected:

```rust
pub async fn increment_blocked_count_in_cache(
    state: &SessionState,
    card_testing_guard_data: Option<CardTestingGuardData>,
) -> RouterResult<()>
```

## Data Flow and Architecture

The Card Testing Guard follows a multi-layered validation approach:

```mermaid
flowchart TD
    A[Payment Request] --> B{Card Testing Guard Configured?}
    B -->|No| C[Proceed with Payment]
    B -->|Yes| D[Generate Card Fingerprint]
    D --> E[IP Address Validation]
    D --> F[Guest User Validation]
    D --> G[Customer ID Validation]
    E --> H[Update Block Counters]
    F --> H
    G --> H
    H --> I[Return Guard Data]
```

### Validation Layers

1. **Card IP Blocking**: Validates requests based on IP address patterns and card fingerprints
2. **Guest User Card Blocking**: Monitors and blocks suspicious card usage from guest users
3. **Customer ID Blocking**: Tracks card usage patterns per customer ID

## Configuration

The Card Testing Guard is controlled through the `CardTestingGuardConfig` within business profiles:

- `is_card_ip_blocking_enabled`: Enables IP-based validation
- `is_guest_user_card_blocking_enabled`: Enables guest user monitoring
- `is_customer_id_blocking_enabled`: Enables customer ID tracking
- `card_testing_guard_expiry`: TTL for cache entries

## Security Features

### Fingerprint Generation

The system uses HMAC-SHA512 for creating secure card fingerprints:
- Secret key is stored per business profile
- Card numbers are never stored in plain text
- Fingerprints are consistent but reversible only with the secret key

### Caching Strategy

- Temporary blocking based on configurable expiry times
- Separate cache keys for different blocking types
- Efficient lookup through structured key generation

## Error Handling

The module includes comprehensive error handling:
- Failed fingerprint generation triggers internal server errors
- Missing secret key configuration is explicitly validated
- Cache operations are handled gracefully with fallback behavior

## Integration Points

This module integrates with:
- Payment processing workflows
- Browser information collection (v1 and v2 APIs)
- Caching infrastructure for block tracking
- Business profile management system

## References

- [card_testing_guard.rs](hyperswitch/crates/router/src/core/card_testing_guard.rs) - Module entry point
- [utils.rs](hyperswitch/crates/router/src/core/card_testing_guard/utils.rs) - Core implementation logic