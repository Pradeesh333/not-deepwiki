
# Router Core Currency

The Router Core Currency module handles foreign exchange (forex) operations including rate retrieval and currency conversion functionality. This module provides the essential services needed for multi-currency payment processing within the HyperSwitch payment router.

## Overview

This module implements three main public functions that form the core of the currency management system:

- **Forex Rate Retrieval**: Fetches current exchange rates from configured forex APIs
- **Currency Conversion**: Converts amounts between different currencies using real-time or cached exchange rates
- **Analytics Forex Rates**: Provides retry-robust forex rate fetching specifically for analytics purposes

## Core Components

### 1. Forex Rate Retrieval

The `retrieve_forex` function serves as the primary endpoint for fetching forex exchange rates.

```rust
pub async fn retrieve_forex(
    state: SessionState,
) -> CustomResult<ApplicationResponse<currency::FxExchangeRatesCacheEntry>, ApiErrorResponse>
```

**Key Features:**
- Retrieves forex rates from the configured forex API
- Utilizes cache entries with configurable expiration delays
- Returns rates wrapped in an `ApplicationResponse` for API consistency
- Handles errors appropriately by mapping to `ApiErrorResponse`

### 2. Currency Conversion

The `convert_forex` function provides currency conversion capabilities with automatic rate fetching.

```rust
pub async fn convert_forex(
    state: SessionState,
    amount: i64,
    to_currency: String,
    from_currency: String,
) -> CustomResult<ApplicationResponse<api_models::currency::CurrencyConversionResponse>, ApiErrorResponse>
```

**Key Features:**
- Converts specified amounts between source and target currencies
- Uses `Box::pin` for efficient async operations
- Leverages the currency utility functions for actual conversion logic
- Provides proper error handling for internal server errors

### 3. Analytics Forex Rates

The `get_forex_exchange_rates` function implements a robust retry mechanism specifically for analytics use cases.

```rust
pub async fn get_forex_exchange_rates(
    state: SessionState,
) -> CustomResult<ExchangeRates, AnalyticsError>
```

**Key Features:**
- Implements retry logic with configurable attempt limits (`DEFAULT_ANALYTICS_FOREX_RETRY_ATTEMPTS`)
- Uses exponential backoff strategy (Wait time: `attempt * 2` seconds)
- Distinguishes between retryable and non-retryable errors
- Provides detailed logging for each retry attempt

## Error Handling Strategy

The module implements a sophisticated error handling approach:

### Retryable Errors
The following errors trigger retry attempts:
- `CouldNotAcquireLock`: Lock acquisition failures
- `EntryNotFound`: Cache entry missing
- `ForexDataUnavailable`: Temporary forex service unavailability
- `LocalReadError`/`LocalWriteError`: Local storage issues
- Redis-related errors: Connection, write, and lock release failures
- `WriteLockNotAcquired`: Write lock acquisition failures

### Non-Retryable Errors
All other error types result in immediate failure and are propagated up the call stack.

## Data Flow

```mermaid
graph TD
    A[API Request] --> B{Request Type}
    
    B -->|Retrieve Rates| C[retrieve_forex]
    B -->|Convert Currency| D[convert_forex]
    B -->|Analytics Rates| E[get_forex_exchange_rates]
    
    C --> F[get_forex_rates]
    D --> G[convert_currency utility]
    E --> H[Retry Loop with get_forex_rates]
    
    F --> I[Forex API / Cache]
    G --> I
    H --> I
    
    I --> J{Success?}
    J -->|Yes| K[Return Rates/Conversion]
    J -->|No| L{Analytics Request?}
    
    L -->|Yes| M[Retry with Backoff]
    M --> H
    L -->|No| N[Return Error]
    
    M --> O[Max Attempts Reached?]
    O -->|Yes| N
    O -->|No| H
```

## Integration Points

This module integrates with several external components:

1. **SessionState**: Provides access to configuration and forex API settings
2. **Currency Utils**: Low-level currency operations (see `utils::currency`)
3. **Forex API Configuration**: Manages API endpoints and data expiration settings
4. **Logging System**: Comprehensive logging for debugging and monitoring

## Configuration

The forex functionality is configured through the `SessionState.conf.forex_api` settings, particularly the `data_expiration_delay_in_seconds` parameter which controls cache expiration.

## Dependencies

- `analytics::errors::AnalyticsError`: For analytics-specific error handling
- `common_utils::errors::CustomResult`: Standardized result types
- `currency_conversion::types::ExchangeRates`: Core type definitions
- `router_env::logger`: Logging infrastructure
- Internal currency utilities and error types

## References

- Source: `hyperswitch/crates/router/src/core/currency.rs`
- Related utilities: `utils::currency`
- Error definitions: `core::errors::ApiErrorResponse`