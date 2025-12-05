
# KGraph Utilities

The KGraph Utilities module provides comprehensive functionality for building and evaluating constraint graphs used in payment routing and merchant connector account (MCA) validation. This module serves as the core engine for determining payment method availability, connector routing decisions, and configuration validation within the Hyperswitch payment system.

## Overview

KGraph Utilities enables the construction of constraint-based graphs that model complex payment routing rules, including:
- Payment method type validation
- Currency and country restrictions
- Card network compatibility
- Amount limits and constraints
- Connector-specific configurations

## Architecture

The module follows a modular architecture with the following key components:

```mermaid
graph TD
    A[Merchant Connector Accounts] --> B[Graph Builder]
    C[Configuration Filters] --> B
    B --> D[Constraint Graph]
    E[Payment Request] --> F[Context Builder]
    F --> G[Graph Evaluator]
    D --> G
    G --> H[Routing Decision]
    
    subgraph "Core Modules"
        I[Error Handling]
        J[Transformers]
        K[Types]
        L[MCA]
    end
    
    B -.-> I
    F -.-> J
    C -.-> K
    A -.-> L
```

## Core Components

### Error Handling (`error.rs`)

The error handling system provides comprehensive error types for all KGraph operations:

```rust
pub enum KgraphError {
    InvalidConnectorName(#[cfg(feature = "v1")] String, #[cfg(feature = "v2")] connector_enums::Connector),
    DomainCreationError,
    GraphConstructionError(hyperswitch_constraint_graph::GraphError<dir::DirValue>),
    ContextConstructionError(Box<AnalysisErrorType>),
    IndexingError,
}
```

- **InvalidConnectorName**: Raised when an unrecognized connector name is encountered
- **DomainCreationError**: Occurs during graph domain initialization failures
- **GraphConstructionError**: Wraps errors from the underlying constraint graph engine
- **ContextConstructionError**: Handles analysis context building errors
- **IndexingError**: Covers unexpected indexing operations failures

### Value Transformers (`transformers.rs`)

The transformer module provides traits and implementations for converting between API types and graph-compatible directional values:

#### Key Traits

**IntoContext**: Converts backend input structures into analysis context
```rust
pub trait IntoContext {
    fn into_context(self) -> Result<Vec<dir::DirValue>, KgraphError>;
}
```

**IntoDirValue**: Transforms various enums and types into graph directional values
```rust
pub trait IntoDirValue {
    fn into_dir_value(self) -> Result<dir::DirValue, KgraphError>;
}
```

#### Supported Transformations

- Payment methods and types (Card, Wallet, BankDebit, etc.)
- Card networks (Visa, Mastercard, Amex, etc.)
- Currencies (all ISO 4217 codes)
- Countries (full ISO 3166 country list)
- Authentication types and capture methods
- Connector choices

### Type Definitions (`types.rs`)

Defines the configuration structures for building constraint graphs:

```rust
pub struct CountryCurrencyFilter {
    pub connector_configs: HashMap<api_enums::RoutableConnectors, PaymentMethodFilters>,
    pub default_configs: Option<PaymentMethodFilters>,
}

pub struct PaymentMethodFilters(pub HashMap<PaymentMethodFilterKey, CurrencyCountryFlowFilter>);

pub enum PaymentMethodFilterKey {
    PaymentMethodType(api_enums::PaymentMethodType),
    CardNetwork(api_enums::CardNetwork),
}

pub struct CurrencyCountryFlowFilter {
    pub currency: Option<HashSet<api_enums::Currency>>,
    pub country: Option<HashSet<api_enums::CountryAlpha2>>,
    pub not_available_flows: Option<NotAvailableFlows>,
}
```

### Merchant Connector Account Integration (`mca.rs`)

The MCA module contains the core graph construction logic with extensive payment method mapping and constraint building.

#### Key Functions

**make_mca_graph**: Main entry point for creating constraint graphs from merchant connector accounts
```rust
pub fn make_mca_graph(
    accts: Vec<admin_api::MerchantConnectorResponse>,
    config: &kgraph_types::CountryCurrencyFilter,
) -> Result<cgraph::ConstraintGraph<dir::DirValue>, KgraphError>
```

**Payment Method Mapping**: Comprehensive mapping from API payment method types to internal directional values:
- Wallet types (ApplePay, GooglePay, PayPal, etc.)
- Card types (Credit, Debit)
- Bank redirect types (Ideal, Sofort, Giropay, etc.)
- Bank debit types (ACH, BACS, BECS, SEPA)
- Pay later providers (Klarna, Affirm, Afterpay)
- Real-time payment types (FPS, PromptPay, VietQR)
- Voucher and gift card types

**Graph Construction Flow**:
1. Create domain for payment methods enabled for MCA
2. Process each connector account configuration
3. Build constraint nodes for payment methods
4. Apply currency and country filters
5. Add amount constraints and limits
6. Create aggregators for logical combinations
7. Build final constraint graph

## Data Flow

The constraint graph evaluation follows this data flow:

1. **Configuration Input**: Merchant connector accounts and routing rules
2. **Graph Construction**: Build constraint graph using MCA configurations
3. **Context Building**: Transform payment request into analysis context
4. **Graph Evaluation**: Apply constraints to determine routing eligibility
5. **Decision Output**: Routing decision with success/failure status

## Evaluation Benchmarks

The module includes comprehensive benchmarks (`evaluation.rs`) for performance testing:

- **Small Graph Evaluation**: Tests with 3 enabled methods, 8 payment method types
- **Big Graph Evaluation**: Tests with 20 enabled methods, 20 payment method types

Benchmark scenarios validate:
- Graph construction performance
- Constraint evaluation speed
- Memory usage patterns
- Scalability characteristics

## Usage Examples

### Building a Constraint Graph

```rust
let connector_accounts = vec![merchant_connector_response];
let config = CountryCurrencyFilter {
    connector_configs: HashMap::new(),
    default_configs: None,
};

let graph = make_mca_graph(connector_accounts, &config)?;
```

### Evaluating Payment Requests

```rust
let context = AnalysisContext::from_dir_values([
    dirval!(Connector = Stripe),
    dirval!(PaymentMethod = Card),
    dirval!(CardType = Credit),
    dirval!(PaymentCurrency = USD),
    dirval!(PaymentAmount = 1000),
]);

let result = graph.key_value_analysis(
    dirval!(Connector = Stripe),
    &context,
    &mut Memoization::new(),
    &mut CycleCheck::new(),
    None,
);
```

## References

- Core library: `hyperswitch/crates/kgraph_utils/src/lib.rs`
- MCA integration: `hyperswitch/crates/kgraph_utils/src/mca.rs`
- Error definitions: `hyperswitch/crates/kgraph_utils/src/error.rs`
- Type transformations: `hyperswitch/crates/kgraph_utils/src/transformers.rs`
- Configuration types: `hyperswitch/crates/kgraph_utils/src/types.rs`
- Performance benchmarks: `hyperswitch/crates/kgraph_utils/benches/evaluation.rs`