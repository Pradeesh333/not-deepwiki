
# Payment Methods Core

The Payment Methods Core module provides the fundamental logic for managing payment methods within the system. It handles migration operations, validation, and core payment method processing functionalities.

## Overview

This module is responsible for the core operations related to payment methods, with a strong focus on migration capabilities. It supports bulk migration of payment methods from external sources, handles both valid and invalid card data scenarios, and provides comprehensive validation and status tracking for migration operations.

## Key Components

### 1. Migration Engine

The migration system handles bulk payment method data import with the following structure:

```rust
#[derive(Debug, form::MultipartForm)]
pub struct PaymentMethodsMigrateForm {
    #[multipart(limit = "1MB")]
    pub file: bytes::Bytes,
    pub merchant_id: text::Text<common_utils::id_type::MerchantId>,
    pub merchant_connector_id: Option<text::Text<common_utils::id_type::MerchantConnectorAccountId>>,
    pub merchant_connector_ids: Option<text::Text<String>>,
}
```

The migration process supports CSV file uploads with validation for merchant connector account IDs and comprehensive error handling.

### 2. Card Validation System

The module includes robust card validation capabilities:

```rust
pub fn validate_card_expiry(
    card_exp_month: &masking::Secret<String>,
    card_exp_year: &masking::Secret<String>,
) -> errors::CustomResult<(), errors::ApiErrorResponse>
```

This validation checks:
- Expiry month format (1-12)
- Expiry year format (2 or 4 digits)
- Card number format for masked cards

### 3. Migration Status Tracking

A sophisticated status tracking system monitors migration progress:

```rust
#[derive(Debug)]
pub struct RecordMigrationStatus {
    pub card_migrated: Option<bool>,
    pub network_token_migrated: Option<bool>,
    pub connector_mandate_details_migrated: Option<bool>,
    pub network_transaction_migrated: Option<bool>,
}
```

The status builder pattern allows for incremental status updates during the migration process.

## Data Flow

```mermaid
flowchart TD
    A[CSV Upload Request] --> B[Validate Form Data]
    B --> C[Parse CSV Records]
    C --> D[Validate Record Conflicts]
    D --> E[Process Each Record]
    E --> F{Card Valid?}
    F -->|Yes| G[Save to Locker]
    F -->|No| H[Skip Locker Storage]
    G --> I[Migrate Payment Method]
    H --> I
    I --> J[Network Token Migration?]
    J -->|Yes| K[Save Network Token]
    J -->|No| L[Skip Network Token]
    K --> M[Update Status]
    L --> M
    M --> N[Return Migration Response]
```

## Core Functions

### Migration Operations

- **`migrate_payment_methods`**: Handles bulk migration of payment method records from CSV data
- **`migrate_payment_method`**: Processes individual payment method migration with full validation
- **`populate_bin_details_for_masked_card`**: Enriches card data with BIN information

### Validation Functions

- **`validate_card_expiry`**: Comprehensive card expiry validation
- **`MerchantConnectorValidator::parse_comma_separated_ids`**: Parses and validates connector IDs
- **`validate_form_csv_conflicts`**: Ensures consistency between form data and CSV records

### Support Functions

- **`parse_csv`**: Processes CSV input into structured records
- **`get_card_bin_and_last4_digits_for_masked_card`**: Extracts BIN and last 4 digits from masked cards
- **`get_client_secret_or_add_payment_method_for_migration`**: Handles payment method creation or client secret generation

## Error Handling

The module implements comprehensive error handling with specific error types for:
- Invalid request data formats
- Card validation failures  
- CSV parsing errors
- Data conflicts between form and file inputs
- Storage and encryption failures

## References

- **lib.rs** - Module organization and exports
- **core/migration.rs** - Migration orchestration and validation logic
- **core/migration/payment_methods.rs** - Individual payment method migration implementation

## Configuration

The module requires merchant connector account IDs for routing payments during migration. These can be provided as:
- Single ID via `merchant_connector_id` field
- Multiple IDs via `merchant_connector_ids` field (comma-separated)
- Per-record basis within the CSV file

The system enforces exclusive use of these methods to prevent conflicts and ensure clear routing.