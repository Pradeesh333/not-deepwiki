
# Debit Routing Core Module

## Overview

The Debit Routing module implements intelligent routing logic for debit transactions, determining optimal payment connectors based on payment methods, card networks, and merchant configurations. This module leverages the Open Router service to make routing decisions for debit cards and compatible wallet payments (Apple Pay), supporting both static and dynamic routing strategies.

## Core Components

### Main Entry Point

#### `perform_debit_routing`

The primary function that orchestrates the debit routing process:

```rust
pub async fn perform_debit_routing<F, Req, D>(
    operation: &BoxedOperation<'_, F, Req, D>,
    state: &SessionState,
    business_profile: &domain::Profile,
    payment_data: &mut D,
    connector: Option<ConnectorCallType>,
) -> (Option<ConnectorCallType>, Option<open_router::DebitRoutingOutput>)
```

This function evaluates whether debit routing should be applied and processes different connector types:
- **PreDetermined**: Single connector selection
- **Retryable**: Multiple connector options for fallback scenarios
- **SessionMultiple**: Not supported for debit routing

### Eligibility Validation

The module implements a multi-layer validation process to determine if debit routing should be applied:

```mermaid
flowchart TD
    A[Payment Request] --> B{Is Debit Routing Enabled?}
    B -->|No| C[Use Static Routing]
    B -->|Yes| D{Is Dynamic Routing Enabled?}
    D -->|No| C
    D -->|Yes| E{Is PaymentConfirm Operation?}
    E -->|No| C
    E -->|Yes| F{Meets All Criteria?}
    F -->|No| C
    F -->|Yes| G{Has Supported Connector?}
    G -->|No| C
    G -->|Yes| H[Perform Debit Routing]
    
    F --> F1[Setup Future Usage ≠ OffSession]
    F --> F2[Amount > 0]
    F --> F3[Supported Currency]
    F --> F4[No 3DS Authentication]
    F --> F5[Valid Payment Method]
```

### Payment Method Validation

The module supports specific payment methods for debit routing:

#### Card Payments
- Must be explicitly marked as debit cards
- Supports co-badged card data and ISIN (Issuer Identification Number)

#### Wallet Payments
- Only Apple Pay is currently supported
- Must be configured for debit transactions
- Requires Apple Pay decrypt token type

### Card Information Extraction

The module extracts card details from multiple sources:

```rust
fn extract_card_info<F, D>(payment_data: &D) -> ExtractedCardInfo
```

**Priority Order:**
1. **Saved Payment Methods**: Co-badged card data or stored ISIN
2. **Payment Method Data**: Card number BIN extraction
3. **Wallet Data**: Apple Pay primary account number extraction

### Open Router Integration

The module interfaces with the Open Router service for network preference decisions:

```rust
let co_badged_card_request = open_router::CoBadgedCardRequest {
    merchant_category_code: enums::DecisionEngineMerchantCategoryCode::Mcc0001,
    acquirer_country,
    co_badged_card_data,
};
```

This request includes:
- Merchant category code (currently fixed to MCC0001)
- Acquirer country (from business profile or default to US)
- Co-badged card data or ISIN for network prioritization

### Connector Processing

For routing decisions, the module:

1. **Fetches Merchant Connectors**: Retrieves all enabled payment processors for the profile
2. **Matches Networks**: Aligns fee-optimized networks with merchant's supported networks  
3. **Validates US Local Networks**: Ensures at least one US local network is present
4. **Builds Routing Data**: Creates prioritized connector list with network assignments

## Configuration Requirements

### Business Profile Settings
- `is_debit_routing_enabled`: Flag to enable debit routing
- `merchant_business_country`: Used for acquirer country determination
- Supported connectors must be configured in merchant's profile

### System Configuration
- `open_router.dynamic_routing_enabled`: Global flag for dynamic routing
- `debit_routing_config.supported_currencies`: List of supported currencies
- `debit_routing_config.supported_connectors`: List of routing-enabled connectors

## Data Flow

1. **Request Validation**: Checks all preconditions for debit routing eligibility
2. **Card Info Extraction**: Retrieves card/network data from payment request
3. **Open Router Call**: Determines optimal network ordering
4. **Connector Matching**: Aligns networks with merchant's available connectors
5. **Route Building**: Creates prioritized routing decision

## Error Handling

The module implements graceful error handling:
- Missing or invalid card data results in bypassing debit routing
- Connector fetch failures fall back to static routing
- Open Router failures don't block payment processing
- Insufficient network configurations return errors for merchant configuration fixes

## Key Functions Reference

- [`check_for_debit_routing_connector_in_profile`](hyperswitch/crates/router/src/core/debit_routing.rs): Validates merchant has supported connectors
- [`request_validation`](hyperswitch/crates/router/src/core/debit_routing.rs): Validates payment meets routing criteria
- [`validate_payment_method_for_debit_routing`](hyperswitch/crates/router/src/core/debit_routing.rs): Checks payment method compatibility
- [`build_connector_routing_data`](hyperswitch/crates/router/src/core/debit_routing.rs): Constructs the final routing decision
- [`extract_debit_networks`](hyperswitch/crates/router/src/core/debit_routing.rs): Extracts supported networks from merchant configs

## Dependencies

This module integrates with:
- **Core Payments**: For payment operation handling
- **Router Configuration**: For connector and routing settings
- **Open Router Service**: For network optimization decisions
- **Merchant Configuration**: For connector and payment method validation