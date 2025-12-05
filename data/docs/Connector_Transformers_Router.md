
# Connector Transformers (Router)

The Connector Transformers module provides essential data transformation utilities for converting connector-specific data within the router. This module serves as a bridge between the API-facing connector enums and the internal routable connector representations, ensuring proper validation and conversion for routing decisions.

## Overview

The module implements a transformation mechanism that converts from `api_models::enums::Connector` to `common_enums::RoutableConnectors`. This conversion is critical for determining which connectors can be used for routing payment requests through the system.

## Key Components

### ForeignTryFrom Implementation

The core functionality is implemented through the `ForeignTryFrom` trait, which provides a type-safe conversion between different enum representations:

```rust
impl ForeignTryFrom<api_enums::Connector> for common_enums::RoutableConnectors {
    type Error = error_stack::Report<common_utils::errors::ValidationError>;
    
    fn foreign_try_from(from: api_enums::Connector) -> Result<Self, Self::Error> {
        // Implementation details
    }
}
```

### Validation Logic

The transformer includes validation logic to determine which connectors are routable. Non-routable connectors return validation errors with descriptive messages:

```rust
api_enums::Connector::Cardinal => {
    Err(common_utils::errors::ValidationError::InvalidValue {
        message: "cardinal is not a routable connector".to_string(),
    })?
}
```

## Supported Connectors

The module supports transformation for a comprehensive list of payment connectors including:

- **Payment Processors**: Stripe, Adyen, Braintree, PayPal, Square, etc.
- **Regional Providers**: Dlocal, Ebanx, Razorpay, Payu, etc.
- **Alternative Payment Methods**: Coinbase, Bitpay, Klarna, Affirm, etc.
- **Test Connectors**: Various dummy connectors available under the `dummy_connector` feature flag

## Data Flow

```mermaid
flowchart TD
    A[API Request with Connector] --> B[Connector Enum from api_models]
    B --> C{Connector Validation}
    C -->|Valid Routable| D[Convert to RoutableConnectors]
    C -->|Invalid/Non-Routable| E[Return ValidationError]
    D --> F[Router Processing]
    E --> G[Error Response]
    F --> H[Payment Routing Decision]
```

## Error Handling

The transformer provides robust error handling for non-routable connectors. The following types of connectors are explicitly rejected:

- **3DS Services**: Cardinal, Netcetera, Gpayments, Threedsecureio
- **Vault Services**: HyperswitchVault, Tokenex, Vgs
- **Fraud Detection**: Signifyd, Riskified
- **Card Networks**: CtpVisa, CtpMastercard
- **Tax Services**: Taxjar
- **Billing Services**: DummyBillingConnector (when feature enabled)

## Usage

To use this transformer in your code:

```rust
use router::types::connector_transformers::*;
use common_enums::RoutableConnectors;
use api_models::enums::Connector;

let api_connector = Connector::Stripe;
let routable_connector = RoutableConnectors::foreign_try_from(api_connector)?;

match routable_connector {
    RoutableConnectors::Stripe => {
        // Process routing for Stripe
    }
    // ... handle other connectors
}
```

## Feature Flags

Some connectors are conditionally compiled based on feature flags:

- `dummy_connector`: Includes dummy connectors for testing purposes
- Various connectors may be commented out or conditionally included based on build configuration

## References

- **Source File**: `hyperswitch/crates/router/src/types/connector_transformers.rs`
- **Related Types**: `api_models::enums::Connector`, `common_enums::RoutableConnectors`
- **Error Types**: `common_utils::errors::ValidationError`