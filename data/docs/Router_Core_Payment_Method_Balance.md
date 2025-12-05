
# Router Core Payment Method Balance

## Overview

The Router Core Payment Method Balance module manages the checking and application of payment method balances, with specialized support for gift cards. This module handles balance verification through external connectors, intelligent application of multiple payment methods, and persistence of balance information in Redis for performance optimization.

## Key Components

### Core Functions

#### `payments_check_gift_card_balance_core`
Handles the complete workflow of checking gift card balances through external connectors:

- Fetches payment intent and gift card connector information from storage
- Constructs connector-specific request data for balance verification
- Executes the balance check via the connector integration layer
- Persists the retrieved balance information in Redis
- Returns the balance and currency information

#### `payments_check_and_apply_pm_data_core`
Orchestrates the checking and application logic for multiple payment methods:

- Retrieves cached balance information from Redis
- Triggers balance checks for uncached payment methods
- Implements intelligent sorting algorithm (smallest to largest balance)
- Calculates applicable amounts for each payment method
- Determines if additional payment methods are required

#### `persist_individual_pm_balance_details_in_redis`
Stores payment method balance data in Redis with TTL-based expiration:

- Encodes balance data as JSON for Redis storage
- Uses hash-based storage structure for efficient retrieval
- Applies business profile-specific fulfillment time for TTL
- Supports bulk operations for better performance

#### `fetch_payment_methods_balances_from_redis`
Retrieves payment method balances from Redis cache with strict error handling:

- Fetches balance data for specified payment methods
- Returns errors if any payment method balance is missing
- Used when all balances must be available for processing

#### `fetch_payment_methods_balances_from_redis_fallible`
Flexible balance retrieval that tolerates missing cache entries:

- Returns `None` for missing payment method balances instead of errors
- Enables graceful fallback to connector-based balance checks
- Ideal for scenarios where cached data is optional

## Data Flow

```mermaid
graph TD
    A[Balance Check Request] --> B{Balance in Redis?}
    B -->|Yes| C[Return Cached Balance]
    B -->|No| D[Fetch Connector Info]
    D --> E[Call Connector API]
    E --> F[Persist in Redis]
    F --> G[Return Balance]
    
    H[Apply Payment Method Data] --> I[Fetch All Balances]
    I --> J[Sort by Balance Ascending]
    J --> K[Calculate Applicable Amounts]
    K --> L[Generate Response]
    
    M[Any Balance Operation] --> N[Redis Persistence]
    N --> O[Set TTL Based on Profile]
```

## Balance Application Algorithm

The module implements an intelligent balance application strategy:

1. **Sorting Strategy**: Payment methods are sorted by balance in ascending order (smallest first) to ensure optimal utilization of available funds
2. **Running Total Calculation**: Maintains a running total of applied amounts to prevent over-application
3. **Remaining Amount Calculation**: Determines additional payment method requirements dynamically
4. **Currency Consistency**: Ensures all operations maintain consistent currency handling

## Redis Storage Structure

### Key Generation

Balance data is stored using hierarchical Redis keys:
- Base key: `pm_balance:{payment_intent_id}`
- Individual payment method keys: `{payment_method_type}:{payment_method_subtype}:{payment_method_key}`

### Data Format

Each balance entry is stored as JSON with the following structure:
```rust
domain::PaymentMethodBalance {
    balance: MinorUnit,
    currency: common_enums::Currency
}
```

### TTL Management

- Uses business profile's order fulfillment time for TTL
- Defaults to system-configured fulfillment time when not specified
- Ensures automatic cleanup of stale balance data

## Error Handling

The module implements comprehensive error handling:

- **Connector Failures**: Graceful degradation when external connectors are unavailable
- **Redis Unavailability**: Fallback mechanisms for cache misses
- **Invalid Data**: Structured error responses for malformed requests
- **Storage Errors**: Proper context propagation for debugging

## Performance Considerations

- **Caching Strategy**: Redis-based caching reduces connector API calls
- **Bulk Operations**: Supports simultaneous balance checks for multiple payment methods
- **Asynchronous Processing**: Non-blocking operations for better throughput
- **Connection Pooling**: Efficient Redis connection management

## References

- [hyperswitch/crates/router/src/core/payment_method_balance.rs](hyperswitch/crates/router/src/core/payment_method_balance.rs)