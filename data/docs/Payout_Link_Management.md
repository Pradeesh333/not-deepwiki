
# Payout Link Management

The Payout Link Management module handles the complete lifecycle of payout links within the HyperSwitch payment processing system. This module provides functionality for initiating payout links, filtering available payout methods based on currency and country restrictions, and managing link states including expiration and validation.

## Overview

Payout links serve as a secure mechanism for collecting payout information from customers. The module integrates with various components including storage interfaces, payment processors, and validation systems to provide a seamless payout link experience.

## Core Components

### Main Functions

#### `initiate_payout_link`

The primary entry point for payout link initiation (v1 implementation) that orchestrates the entire flow from link creation to form rendering.

**Key Responsibilities:**
- Validates payout and payout attempt existence
- Checks link expiration and status
- Filters and determines available payout methods
- Generates appropriate form data based on link status

#### `filter_payout_methods`

Filters merchant connector accounts to determine which payout methods are available based on:
- Connector configuration and profile
- Payment method types enabled for the merchant
- Currency and country restrictions

#### `check_currency_country_filters`

Validates whether a specific payment method type is supported based on:
- Currency compatibility
- Country restrictions
- Connector-specific filters

## Data Flow

```mermaid
graph TD
    A[Payout Link Request] --> B[Fetch Payout & Attempt]
    B --> C[Fetch Payout Link]
    C --> D{Check Link Status}
    
    D -->|Expired/Invalidated| E[Return Expired Page]
    D -->|Submitted| F[Return Status Page]
    D -->|Initiated| G[Process Initiation]
    
    G --> H[Fetch Customer & Address]
    H --> I[Filter Payout Methods]
    I --> J[Apply Default Methods if Empty]
    J --> K[Sort Methods Cards First]
    K --> L[Generate Form Data]
    
    I --> M[Fetch MCAs]
    M --> N[Filter by Profile/Connector]
    N --> O[Check Currency/Country Filters]
    O --> P[Build Payment Method List]
```

## Link Status Handling

The system handles three distinct payout link states:

### 1. Expired/Invalidated Links
- Automatically marks expired links as invalidated
- Displays an expired page with configured messaging
- Updates link status in the database

### 2. Initiated Links
- Displays the payout collection form
- Pre-fills customer information when available
- Shows filtered and sorted payment methods
- Includes required field validation rules

### 3. Submitted Links  
- Displays the payout status page
- Shows translated error messages when applicable
- Includes return URL navigation

## Payment Method Filtering Logic

The filtering system follows a hierarchical approach:

1. **Fetch Merchant Connector Accounts (MCAs)** configured for payouts
2. **Filter MCAs** by profile ID and connector type (PayoutProcessor)
3. **Apply Payment Method Filters**:
   - Check currency compatibility
   - Verify country restrictions
   - Validate against connector configurations
4. **Group Payment Methods** by type (Card, Wallet, BankTransfer, BankRedirect)
5. **Sort Results** prioritizing card methods

### Currency and Country Filtering

The filtering mechanism supports granular control:

```rust
// Credit/Debit cards bypass filtering
if matches!(payment_method_type, Credit | Debit) {
    Ok(Some(true))
} else {
    // Apply currency and country filters
    let currency_filter = check_currency_match(currency, method_config);
    let country_filter = check_country_match(country, method_config);
    Ok(currency_filter.or(country_filter))
}
```

## Form Data Generation

The module generates JavaScript data objects that contain all necessary information for frontend rendering:

**For Initiated Links:**
- Publishable key and client secret for authentication
- Payout details (ID, amount, currency)
- Customer information
- Configured payment methods with validation rules
- UI customization options

**For Status Pages:**
- Current payout status
- Translated error messages
- Navigation options

## Configuration Integration

The module integrates with several configuration layers:

- **Generic Link Configuration**: Default UI settings and SDK URLs
- **Payout Method Filters**: Connector-specific currency/country restrictions
- **Required Fields**: Validation rules per payment method
- **Default Payment Methods**: Fallback options when none configured

## Error Handling

The system includes comprehensive error handling for:
- Missing payouts or payout attempts
- Invalid customer references
- Database operation failures
- URL parsing errors
- Currency conversion failures

All errors follow the standardized `RouterResponse` pattern with appropriate error codes and messages.

## References

- [payout_link.rs](hyperswitch/crates/router/src/core/payout_link.rs) - Core implementation file
- Related modules: `payouts::validator`, `payouts::helpers`, `link_utils`