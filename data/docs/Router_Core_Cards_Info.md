
# Router Core Cards Info Module

The Router Core Cards Info module handles the complete lifecycle of card information records within the HyperSwitch payment processing system. It provides functionality for creating, retrieving, updating, and migrating card data with robust validation and error handling.

## Overview

This module manages card information based on Bank Identification Numbers (BINs) or Issuer Identification Numbers (IINs), which are the first 6-8 digits of a payment card. The system supports both individual card operations and bulk migration through CSV uploads.

## Core Components

### Validation Functions

#### `verify_iin_length`
Validates that the card IIN has the correct length (either 6 or 8 digits).

```rust
fn verify_iin_length(card_iin: &str) -> Result<(), errors::ApiErrorResponse>
```

### Main Operations

#### Card Information Retrieval

The `retrieve_card_info` function fetches card details based on a provided IIN:

```rust
pub async fn retrieve_card_info(
    state: routes::SessionState,
    platform: domain::Platform,
    request: cards_info_api_types::CardsInfoRequest,
) -> RouterResponse<cards_info_api_types::CardInfoResponse>
```

**Validation performed:**
- IIN length verification (6 or 8 digits)
- Payment intenttime and client secret verification

#### Card Information Creation

The `create_card_info` function creates new card information records:

```rust
pub async fn create_card_info(
    state: routes::SessionState,
    card_info_request: cards_info_api_types::CardInfoCreateRequest,
) -> RouterResponse<cards_info_api_types::CardInfoResponse>
```

#### Card Information Update

The `update_card_info` function updates existing card information:

```rust
pub async fn update_card_info(
    state: routes::SessionState,
    card_info_request: cards_info_api_types::CardInfoUpdateRequest,
) -> RouterResponse<cards_info_api_types::CardInfoResponse>
```

### Bulk Migration System

The module includes a sophisticated state-based migration system for handling bulk card information updates from CSV files.

#### CSV Processing

The `parse_cards_bin_csv` function parses CSV data containing card information:

```rust
fn parse_cards_bin_csv(
    data: &[u8],
) -> csv::Result<Vec<cards_info_api_types::CardInfoUpdateRequest>>
```

#### State Machine Implementation

The migration process uses a type-safe state machine pattern with the following states:

- `CardInfoFetch`: Initial state for fetching existing card info
- `CardInfoAdd`: State for creating new card info
- `CardInfoUpdate`: State for updating existing card info  
- `CardInfoResponse`: Final state for building the response

```rust
pub trait State {}
pub trait TransitionTo<S: State> {}
```

#### Migration Flow

The `migrate_cards_info` function orchestrates bulk migration:

```rust
pub async fn migrate_cards_info(
    state: routes::SessionState,
    card_info_records: Vec<cards_info_api_types::CardInfoUpdateRequest>,
) -> RouterResponse<Vec<cards_info_api_types::CardInfoMigrationResponse>>
```

### State Machine Builder Pattern

The module implements a builder pattern combined with the state machine for type-safe migrations:

```rust
pub struct CardInfoBuilder<S: State> {
    state: std::marker::PhantomData<S>,
    pub card_info: Option<card_info_models::CardInfo>,
}
```

The builder enforces correct state transitions at compile time, preventing invalid operation sequences.

## Data Flow

```mermaid
graph TD
    A[Client Request] --> B{Request Type}
    
    B -->|Retrieve| C[verify_iin_length]
    B -->|Create| D[create_card_info]
    B -->|Update| E[update_card_info]
    B -->|Migrate| F[CSV Upload]
    
    C --> G[get_card_info from DB]
    G --> H[Return CardInfoResponse]
    
    D --> I[CardsInfoInterface::add_card_info]
    I --> H
    
    E --> J[CardsInfoInterface::update_card_info]
    J --> H
    
    F --> K[parse_cards_bin_csv]
    K --> L[migrate_cards_info]
    L --> M[State Machine Processor]
    M --> N[fetch_card_info]
    
    N -->|Exists| O[update_card_info]
    N -->|Not Exists| P[add_card_info]
    
    O --> Q[Build Response]
    P --> Q
```

## Error Handling

The module provides comprehensive error handling for various scenarios:

- **Invalid IIN Length**: When the IIN is not 6 or 8 digits
- **Generic Duplicate Error**: When trying to create a card info that already exists
- **Generic Not Found Error**: When updating a non-existent card info
- **Internal Server Error**: For database operation failures
- **Precondition Failed**: For CSV parsing errors

## Key Features

1. **Type-Safe State Transitions**: Uses Rust's type system to ensure valid migration flows
2. **Bulk Operations**: Supports CSV-based bulk migration with detailed error reporting
3. **Validation**: Comprehensive input validation for IIN formats and client authentication
4. **Atomic Operations**: Each operation is atomic with proper error handling
5. **Audit Trail**: Tracks last updated timestamps and providers for all changes

## Dependencies

The module integrates with several internal and external systems:

- **Database Layer**: `diesel_models::cards_info` for persistence
- **API Models**: `api_models::cards_info` for request/response types
- **Domain Models**: `hyperswitch_domain_models::cards_info` for business logic
- **Kafka Integration**: `rdkafka` for message processing capabilities
- **CSV Processing**: `csv` crate for handling bulk migrations

## File Structure Reference

This module is implemented in `hyperswitch/crates/router/src/core/cards_info.rs` and serves as the core routing layer for card information operations in the HyperSwitch payment processing system.