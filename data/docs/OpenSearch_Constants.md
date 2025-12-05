
# OpenSearch Constants

This module defines the constants and configuration for OpenSearch indexes used in the analytics search system. It provides a centralized location for managing all available search indexes and their corresponding configurations.

## Overview

The OpenSearch constants module serves as the central registry for all search indexes available in the analytics system. These indexes are used to store and search various types of payment-related data, including payment attempts, intents, refunds, disputes, and payouts, along with their sessionized counterparts.

## Core Components

### Search Index Registry

The module defines a comprehensive list of search indexes through the `get_search_indexes()` function, which returns an array of `SearchIndex` enum variants [[1]](hyperswitch/crates/router/src/consts/opensearch.rs).

#### Available Search Indexes:

1. **PaymentAttempts** - Stores raw payment attempt data
2. **PaymentIntents** - Contains payment intent records
3. **Refunds** - Manages refund transaction data
4. **Disputes** - Handles dispute and chargeback information
5. **Payouts** - Tracks payout transactions
6. **SessionizerPaymentAttempts** - Sessionized payment attempt data
7. **SessionizerPaymentIntents** - Sessionized payment intent data
8. **SessionizerRefunds** - Sessionized refund data
9. **SessionizerDisputes** - Sessionized dispute data

Note: The `Sessionizer*` indexes likely refer to processed or aggregated data that has been organized into user sessions, providing analytical insights beyond raw transaction data.

## Constants

### SEARCH_INDEXES

A constant array `[SearchIndex; 9]` that contains all available search indexes. This is the primary constant used throughout the application to reference all available search indexes [[1]](hyperswitch/crates/router/src/consts/opensearch.rs).

```rust
pub const SEARCH_INDEXES: [SearchIndex; 9] = get_search_indexes();
```

## Data Flow

```mermaid
graph TD
    A[Analytics Search Request] --> B[Access SEARCH_INDEXES]
    B --> C{Select Index Type}
    C -->|Payment Data| D[PaymentAttempts/PaymentIntents]
    C -->|Refund Data| E[Refunds/SessionizerRefunds]
    C -->|Dispute Data| F[Disputes/SessionizerDisputes]
    C -->|Payout Data| G[Payouts]
    D --> H[OpenSearch Query]
    E --> H
    F --> H
    G --> H
    H --> I[Search Results]
```

## Usage Pattern

The constants defined in this module are typically used by:

1. **Search Service**: To enumerate all available indexes when building search queries
2. **Index Management**: For creating, updating, or maintaining OpenSearch indexes
3. **Analytics Reporting**: To select appropriate indexes for different types of analytics queries

## Implementation Details

- The module uses a function `get_search_indexes()` to generate the array, providing a clean way to maintain the list
- The function is marked as `const`, allowing for compile-time evaluation
- All indexes are wrapped in a constant `SEARCH_INDEXES` for easy access throughout the codebase

## References

[1] OpenSearch Constants Implementation - `hyperswitch/crates/router/src/consts/opensearch.rs`