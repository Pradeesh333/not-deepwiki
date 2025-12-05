
# Router Core Locker Migration

The Router Core Locker Migration module handles the migration of payment methods from an existing locker system to a new locker system within the Hyperswitch payment processing platform. This module specifically focuses on migrating card payment methods from a legacy locker (Basilisk HS) to the new Hyperswitch Card Vault.

## Overview

The locker migration process is designed to transfer all existing card payment methods for a merchant from the old locker system to the new one. This migration is performed customer by customer, ensuring that all card data is properly transferred while maintaining the integrity of payment method relationships and metadata.

## Key Components

### Main Migration Function

The `rust_locker_migration` function serves as the entry point for the migration process. It orchestrates the entire migration workflow for a specific merchant:

1. **Merchant Validation**: Retrieves and validates merchant account information
2. **Customer Enumeration**: Fetches all customers associated with the merchant
3. **Payment Method Migration**: Processes each customer's payment methods
4. **Progress Tracking**: Maintains counts of migrated customers and cards

### Core Migration Logic

The `call_to_locker` function handles the actual migration of individual payment methods:

- **Filtering**: Processes only card-type payment methods
- **Data Retrieval**: Fetches card details from the legacy locker
- **Data Transformation**: Converts card data to the new format
- **New Locker Storage**: Stores the card in the Hyperswitch Card Vault
- **Error Handling**: Continues migration even if individual cards fail

## Configuration Flags

The module supports two operational modes through compile-time features:

- **V1 Feature**: Active implementation for legacy system migration ([`hyperswitch/crates/router/src/core/locker_migration.rs`](hyperswitch/crates/router/src/core/locker_migration.rs))
- **V2 Feature**: Placeholder for future implementation (currently returns `todo!()`)

## Data Flow

```mermaid
graph TD
    A[Start Migration] --> B[Validate Merchant]
    B --> C[Get Merchant Key Store]
    C --> D[Find Merchant Account]
    D --> E[List All Customers]
    E --> F[For Each Customer]
    F --> G[Get Payment Methods]
    G --> H[Filter Card Methods Only]
    H --> I[Fetch Card from Old Locker]
    I --> J[Transform Card Data]
    J --> K[Store in New Locker]
    K --> L[Update Migration Count]
    L --> M{More Customers?}
    M -->|Yes| F
    M -->|No| N[Generate Response]
    N --> O[End Migration]
    
    style A fill:#4CAF50,color:white
    style O fill:#FF5722,color:white
    style K fill:#2196F3,color:white
```

## Migration Process

### 1. Merchant Setup

The migration begins by establishing the merchant context:

```rust
let key_store = state
    .store
    .get_merchant_key_store_by_merchant_id(
        merchant_id,
        &state.store.get_master_key().to_vec().into(),
    )
    .await
    .change_context(errors::ApiErrorResponse::InternalServerError)?;
```

### 2. Customer Processing

Each customer is processed independently to ensure isolation and error containment:

```rust
for customer in domain_customers {
    let result = db
        .find_payment_method_by_customer_id_merchant_id_list(
            &key_store,
            &customer.customer_id,
            merchant_id,
            None,
        )
        .change_context(errors::ApiErrorResponse::InternalServerError)
        .and_then(|pm| {
            call_to_locker(&state, pm, &customer.customer_id, merchant_id, &platform)
        })
        .await?;
    
    customers_moved += 1;
    cards_moved += result;
}
```

### 3. Payment Method Migration

The actual card migration involves several steps:

1. **Filtering**: Only card payment methods are processed
2. **Retrieval**: Card data is fetched from the legacy locker using `cards::get_card_from_locker`
3. **Transformation**: Card data is converted to the new API format
4. **Storage**: The card is added to the Hyperswitch Card Vault using `cards::PmCards.add_card_hs`

### Error Handling

The migration implements robust error handling:

- **Individual Card Failures**: If a single card fails to migrate, the process continues with the next card
- **Logging**: All failures are logged with appropriate context
- **Progress Tracking**: Failed migrations don't stop the overall process

## Response Format

The migration returns a detailed response containing:

```rust
MigrateCardResponse {
    status_code: "200".to_string(),
    status_message: "Card migration completed".to_string(),
    customers_moved,
    cards_moved,
}
```

## Dependencies

The module relies on several key components:

- **Payment Methods Controller**: `::payment_methods::controller::PaymentMethodsController`
- **Storage Layer**: Database access through `diesel_models`
- **Card Management**: `cards` module for card operations
- **API Models**: Type definitions for requests and responses
- **Error Handling**: Custom error types and context management

## References

- Complete implementation: [`hyperswitch/crates/router/src/core/locker_migration.rs`](hyperswitch/crates/router/src/core/locker_migration.rs)
- Error handling patterns: `errors::ApiErrorResponse`
- Card operations: `cards` module
- API models: `api_models::locker_migration`