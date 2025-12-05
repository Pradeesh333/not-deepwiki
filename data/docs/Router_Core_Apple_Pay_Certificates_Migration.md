
# Router Core Apple Pay Certificates Migration

This module handles the migration process for Apple Pay certificates, providing functionality to update merchant connector accounts with encrypted Apple Pay metadata.

## Overview

The Apple Pay certificates migration module processes merchant accounts to upgrade their Apple Pay certificate handling. It retrieves existing connector accounts, extracts Apple Pay metadata, encrypts it using the merchant's key store, and updates the accounts with the newly encrypted data.

## Key Components

### Main Function

#### `apple_pay_certificates_migration`

This is the primary async function that orchestrates the entire migration process for a list of merchant IDs.

**Parameters:**
- `state: SessionState` - Contains the application state including database connections and configuration
- `req: &ApplePayCertificatesMigrationRequest` - Request containing the list of merchant IDs to migrate

**Returns:**
- `CustomResult<ApplicationResponse<ApplePayCertificatesMigrationResponse>, ApiErrorResponse>` - Result containing success/failure status per merchant

## Data Flow

```mermaid
flowchart TD
    A[Start Migration] --> B[Get Merchant IDs from Request]
    B --> C[Process Each Merchant ID]
    C --> D[Fetch Merchant Key Store]
    D --> E[Get Merchant Connector Accounts]
    E --> F[Extract Apple Pay Metadata]
    F --> G{Has Apple Pay Metadata?}
    G -->|Yes| H[Encrypt Metadata]
    G -->|No| I[Skip Account]
    H --> J[Create Update Entry]
    J --> I
    I --> K[More Accounts?]
    K -->|Yes| F
    K -->|No| L[Bulk Update Accounts]
    L --> M{Update Successful?}
    M -->|Yes| N[Mark as Success]
    M -->|No| O[Mark as Failed]
    N --> P[More Merchants?]
    O --> P
    P -->|Yes| C
    P -->|No| Q[Return Response]
```

## Process Details

### 1. Merchant Processing Loop

For each merchant ID in the request:
1. Fetches the merchant's key store using the master key
2. Retrieves all active merchant connector accounts
3. Processes each connector account for Apple Pay metadata

### 2. Certificate Migration

For each merchant connector account:
1. Calls `helpers::get_applepay_metadata()` to extract Apple Pay metadata from the account metadata
2. If metadata exists, encrypts it using:
   - Merchant-specific encryption key
   - Domain-level crypto operation
   - JSON serialization of the metadata

### 3. Database Updates

After processing all accounts for a merchant:
1. Performs a bulk update of all modified connector accounts
2. Tracks successful and failed migrations separately
3. Logs debug information about the update status

### 4. Response Generation

Returns an `ApplePayCertificatesMigrationResponse` containing:
- `migration_successful`: List of merchant IDs successfully migrated
- `migration_failed`: List of merchant IDs that failed during migration

## Error Handling

The module implements comprehensive error handling:
- Database operation errors are captured and logged
- Metadata parsing failures are logged but don't stop the migration process
- Encryption failures are properly propagated
- Individual merchant failures don't affect other merchants in the batch

## Security Considerations

- All Apple Pay metadata is encrypted before storage
- Uses merchant-specific key stores for encryption
- Master key is only used to access merchant keys, not for direct data encryption

## References

- **Module File**: `hyperswitch/crates/router/src/core/apple_pay_certificates_migration.rs`
- **Helper Functions**: Uses `helpers::get_applepay_metadata()` for metadata extraction
- **Cryptographic Operations**: Leverages `domain_types::crypto_operation()` for encryption