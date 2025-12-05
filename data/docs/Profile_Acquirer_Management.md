
# Profile Acquirer Management

This module manages the creation and updates of acquirer profiles within the Hyperswitch payment processing system. It provides core functionality for handling payment acquirer configurations associated with business profiles.

## Overview

The Profile Acquirer Management module is responsible for:

- Creating new acquirer configurations for business profiles
- Updating existing acquirer configurations
- Preventing duplicate acquirer configurations
- Maintaining data consistency in the persistent store

## Key Components

### Core Functions

#### `create_profile_acquirer`
Creates a new acquirer profile configuration for a given business profile. This function:

- Generates a unique profile acquirer ID
- Validates the business profile existence
- Checks for duplicate acquirer configurations
- Persists the new configuration to the database
- Returns the created acquirer details

#### `update_profile_acquirer_config`
Updates an existing acquirer profile configuration. This function:

- Validates the existence of both the business profile and acquirer configuration
- Applies partial updates to the acquirer configuration
- Ensures no duplicate configurations are created during the update
- Persists the updated configuration to the database
- Returns the updated acquirer details

### Data Structures

#### AcquirerConfig
Represents the configuration details for a payment acquirer:
```rust
AcquirerConfig {
    acquirer_assigned_merchant_id: String,
    merchant_name: String,
    network: String,
    acquirer_bin: Option<String>,
    acquirer_ica: Option<String>,
    acquirer_fraud_rate: Option<f64>,
}
```

#### AcquirerConfigMap
A wrapper around a HashMap that stores acquirer configurations keyed by profile acquirer IDs.

## Data Flow

```mermaid
graph TD
    A[Client Request] --> B{Request Type}
    B -->|Create| C[create_profile_acquirer]
    B -->|Update| D[update_profile_acquirer_config]
    
    C --> E[Validate Business Profile]
    D --> E
    
    E --> F[Check for Duplicates]
    F --> G[Update/Insert Configuration]
    G --> H[Persist to Database]
    H --> I[Return Response]
    
    F -->|Duplicate Found| J[Return Duplicate Error]
    E -->|Not Found| K[Return Profile Not Found Error]
```

## Configuration Fields

| Field | Type | Description |
|-------|------|-------------|
| `acquirer_assigned_merchant_id` | String | Unique merchant identifier assigned by the acquirer |
| `merchant_name` | String | Merchant's business name |
| `network` | String | Payment network identifier |
| `acquirer_bin` | Optional\<String\> | Bank Identification Number of the acquirer |
| `acquirer_ica` | Optional\<String\> | Interchange Card Assignment |
| `acquirer_fraud_rate` | Optional\<f64\> | Fraud detection rate configured by the acquirer |

## Error Handling

The module implements comprehensive error handling for various scenarios:

- **Profile Not Found**: When the specified business profile doesn't exist
- **Duplicate Configuration**: When an identical acquirer configuration already exists
- **Acquirer Not Found**: When attempting to update a non-existent acquirer configuration
- **Database Errors**: When persistence operations fail

## Implementation Details

### Duplicate Prevention

Both create and update operations implement duplicate detection by comparing incoming configurations with existing ones in the `AcquirerConfigMap`. The comparison ensures data integrity and prevents redundant configurations.

### Atomic Updates

The module ensures atomic updates by:
1. Retrieving the current business profile
2. Performing all validations
3. Applying modifications
4. Persisting the entire updated profile back to the database

### Feature Flags

The module is conditionally compiled with the `olap` and `v1` features, indicating it's part of the OLAP (Online Analytical Processing) pipeline and API version 1.

## References

- [Source File: profile_acquirer.rs](hyperswitch/crates/router/src/core/profile_acquirer.rs)