
# Router Core Customers Module

## Overview

The Router Core Customers module provides comprehensive customer management functionality within the HyperSwitch payment processing system. It handles all customer-related operations including creation, retrieval, listing, updating, and deletion of customer records, with special attention to data security through encryption and PII handling.

## Key Features

- **Customer CRUD Operations**: Complete create, read, update, delete lifecycle management
- **Version Support**: Supports both v1 and v2 API versions through feature flags
- **Data Encryption**: Automatic encryption of sensitive customer data (PII) using key management
- **Address Management**: Integrated billing and shipping address handling
- **Payment Method Integration**: Links customers to their payment methods
- **Connector Integration**: Manages customer relationships across multiple payment connectors
- **Soft Deletion**: Implements customer data redaction instead of hard deletion

## Core Components

### Main Functions

#### `create_customer`
Creates a new customer record with:
- Duplicate prevention checks
- PII encryption before storage
- Address handling (v1) or embedded addresses (v2)
- Connector customer ID mapping
- Merchant reference ID validation

```rust
pub async fn create_customer(
    state: SessionState,
    provider: domain::Provider,
    customer_data: customers::CustomerRequest,
    connector_customer_details: Option<Vec<payment_methods_domain::ConnectorCustomerDetails>>,
) -> errors::CustomerResponse<customers::CustomerResponse>
```

#### `retrieve_customer`
Retrieves customer details with proper decryption:
- Finds customer by ID (v1) or Global ID (v2)
- Decrypts PII data
- Includes associated address information

#### `update_customer`
Updates existing customer information:
- Encrypts any new sensitive data
- Handles address updates
- Maintains audit trail with modification timestamps

#### `delete_customer`
Implements customer data redaction:
- Checks for active mandates before deletion
- Redacts all PII data (replaces with "Redacted")
- Handles associated payment method deletion
- Updates customer status to Redacted

#### `list_customers` & `list_customers_with_count`
Provides customer listing with:
- Pagination support (limit/offset)
- Filtering by customer ID
- Optional time range filtering
- Total count tracking

### Supporting Traits

#### `CustomerCreateBridge`
Abstracts customer creation logic between API versions:
- Handles encryption of customer data
- Manages address creation (v1) or embedded addresses (v2)
- Generates appropriate response format

#### `CustomerUpdateBridge`
Handles customer update operations:
- Encrypts updated fields
- Manages address updates
- Maintains data consistency

#### `CustomerDeleteBridge`
Manages customer deletion/redaction:
- Validates deletion preconditions
- Performs data redaction
- Handles cascade deletion of related data

## Data Flow

```mermaid
graph TD
    A[API Request] --> B{Version Check}
    B -->|v1| C[Customer ID Management]
    B -->|v2| D[Global Customer ID]
    C --> E[Validate Duplicate]
    D --> E
    E --> F[Encrypt PII Data]
    F --> G[Store/Update Customer]
    G --> H[Generate Response]
    
    I[Delete Request] --> J[Check Active Mandates]
    J --> K[Delete Payment Methods]
    K --> L[Redact Customer PII]
    L --> M[Update Address if v1]
    M --> N[Return Delete Response]
```

## Version Differences

### v1 Implementation
- Uses `CustomerId` for identification
- Separate address storage in dedicated table
- Address ID reference in customer record
- Legacy storage scheme support

### v2 Implementation
- Uses `GlobalCustomerId` for identification
- Embedded billing and shipping addresses
- Enhanced connector customer mapping
- Improved storage efficiency

## Security Features

### PII Encryption
All sensitive customer data is encrypted before storage:
- Name, email, phone, tax registration ID
- Address components (v1: separate table, v2: embedded)
- Encryption handled by key management service

### Data Redaction
Customer deletion performs thorough data redaction:
- Replaces PII with encrypted "Redacted" value
- Maintains audit trail through status updates
- Prevents data recovery after deletion

## Error Handling

The module provides specific error responses for:
- `CustomerAlreadyExists`: Duplicate customer creation
- `CustomerNotFound`: Customer retrieval failures
- `MandateActive`: Cannot delete customers with active mandates
- `InternalServerError`: System-level errors

## Testing

The test suite covers:
- Successful CRUD operation flow (`customer_success`)
- Validation and error scenarios (`customer_failure`)
- Email validation
- Address validation
- API authentication failures

[Reference: `hyperswitch/crates/router/src/core/customers.rs`](hyperswitch/crates/router/src/core/customers.rs)
[Reference: `hyperswitch/crates/router/tests/customers.rs`](hyperswitch/crates/router/tests/customers.rs)

## Migration Support

The module includes `migrate_customers` function for:
- Bulk customer migration from external systems
- Handling of duplicate customers during migration
- Preservation of connector customer mappings