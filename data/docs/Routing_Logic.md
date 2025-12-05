
# Routing Logic Module Documentation

## Overview

The Routing Logic module is a critical component of the Hyperswitch payment processing system that manages how payment transactions are routed through various payment connectors. This module implements sophisticated routing algorithms, dynamic routing capabilities, fallback mechanisms, and provides comprehensive rule migration functionality.

## Core Architecture

### Module Structure

The module is organized into three main components:

1. **Core Routing Logic** (`routing.rs`) - Main routing algorithms and orchestration
2. **Routing Helpers** (`helpers.rs`) - Utility functions and cache management
3. **Routing Transformers** (`transformers.rs`) - Data transformation and API adapters

### Key Data Flow

```mermaid
graph TD
    A[Payment Request] --> B[Router Entry Point]
    B --> C{Transaction Type?}
    C -->|Payment| D[Payment Routing Logic]
    C -->|Payout| E[Payout Routing Logic]
    D --> F[Static/Dynamic Algorithm Selection]
    E --> F
    F --> G{Algorithm Type}
    G -->|Static| H[Priority/Volume/Single/Advanced]
    G -->|Dynamic| I[Success Rate/Elimination/Contract]
    H --> J[Connector Eligibility Check]
    I --> J
    J --> K[Fallback Mechanism]
    K --> L[Connector Selection]
    L --> M[Gateway Communication]
```

## Key Components

### 1. Transaction Router

The main routing engine handles different transaction types through the `TransactionData` enum:

```rust
pub enum TransactionData<'a> {
    Payment(PaymentsDslInput<'a>),
    #[cfg(feature = "payouts")]
    Payout(&'a payouts::PayoutData),
}
```

Each transaction type is processed with specific routing rules and connector selection logic.

### 2. Algorithm Management

#### Static Routing Algorithms

- **Single**: Routes to a single connector
- **Priority**: Routes through connectors in priority order
- **Volume Split**: Distributes traffic based on volume percentages
- **Advanced**: Complex DSL-based routing rules
- **ThreeDs Decision Rule**: Specialized for 3DS authentication

#### Dynamic Routing Algorithms

- **Success Rate Based**: Adapts routing based on historical success rates
- **Elimination Based**: Eliminates underperforming connectors
- **Contract Based**: Routes based on contractual obligations

### 3. Configuration Management

The system maintains routing configurations through several key structures:

```rust
pub struct PaymentsDslInput<'a> {
    pub setup_mandate: Option<&'a mandates::MandateData>,
    pub payment_attempt: &'a storage::PaymentAttempt,
    pub payment_intent: &'a storage::PaymentIntent>,
    pub payment_method_data: Option<&'a domain::PaymentMethodData>,
    pub address: &'a payment_address::PaymentAddress,
    pub recurring_details: Option<&'a mandates_api::RecurringDetails>,
    pub currency: storage_enums::Currency,
}
```

### 4. Dynamic Routing Features

The module implements sophisticated dynamic routing capabilities including:

- **Real-time Metrics Collection**: Tracks connector performance metrics
- **Adaptive Algorithm Selection**: Automatically selects optimal routing strategy
- **Cache Management**: Efficient caching of routing decisions and configurations
- **Success Rate Calculation**: Maintains historical success rate data

### 5. Fallback Mechanisms

Robust fallback handling ensures payment processing continuity:

```rust
pub struct RoutableConnectors(Vec<routing_types::RoutableConnectorChoice>);

impl RoutableConnectors {
    pub fn filter_network_transaction_id_flow_supported_connectors(
        self,
        nit_connectors: HashSet<String>,
    ) -> Self;
}
```

## Key Functions and Operations

### Routing Configuration Operations

#### Create Routing Algorithm
- Supports both v1 and v2 API versions
- Validates connector availability
- Integrates with Decision Engine for advanced routing

#### Link/Unlink Routing Configuration
- Activates/deactivates routing algorithms
- Manages cache invalidation
- Handles profile-level configuration

#### Retrieve Routing Configuration
- Supports paginated retrieval
- Filters by transaction type
- Returns both global and profile-specific configurations

### Dynamic Routing Operations

#### Success Rate Based Routing
```rust
pub async fn success_based_routing_update_configs(
    state: SessionState,
    request: routing_types::SuccessBasedRoutingConfig,
    algorithm_id: common_utils::id_type::RoutingId,
    profile_id: common_utils::id_type::ProfileId,
) -> RouterResponse<routing_types::RoutingDictionaryRecord>
```

#### Elimination Based Routing
- Implements connector elimination logic
- Tracks error patterns and failure rates
- Provides configurable elimination thresholds

#### Contract Based Routing
- Enforces contractual routing requirements
- Manages target transaction counts
- Provides contract compliance tracking

### Rule Migration

The system provides comprehensive rule migration capabilities:

```rust
pub async fn migrate_rules_for_profile(
    state: SessionState,
    platform: domain::Platform,
    query_params: routing_types::RuleMigrationQuery,
) -> RouterResult<routing_types::RuleMigrationResult>
```

## Cache Management

The module implements sophisticated caching strategies:

1. **Decision Engine Cache**: Caches routing decisions
2. **Configuration Cache**: Caches routing configurations
3. **Connector Graph Cache**: Caches connector relationships
4. **Dynamic Routing Cache**: Caches dynamic routing metrics

### Cache Invalidation

The system provides functions to invalidate caches when configurations change:

```rust
pub async fn redact_routing_cache(
    state: &SessionState,
    merchant_id: &id_type::MerchantId,
    profile_id: &id_type::ProfileId,
) -> RouterResult<()>
```

## Error Handling and Validation

### Validation Functions

- **Connector Validation**: Ensures connectors are available and configured
- **Algorithm Validation**: Validates routing algorithm configurations
- **Profile Validation**: Validates business profile permissions

### Error Types

The module provides comprehensive error handling for:
- Invalid routing configurations
- Unavailable connectors
- Cache failures
- Decision Engine integration issues

## Integration Points

### Decision Engine Integration

The module integrates with an external Decision Engine for:

- Advanced routing algorithms
- Dynamic routing computations
- Real-time metrics processing

### Payment Processing Integration

Routes integrate with:
- Payment attempts tracking
- Connector selection
- Fallback handling
- Transaction status management

## Configuration Examples

### Static Routing Configuration
```rust
routing_types::StaticRoutingAlgorithm::Priority(vec![
    RoutableConnectorChoice {
        connector: common_enums::RoutableConnectors::Stripe,
        merchant_connector_id: Some(mca_id),
        choice_kind: RoutableChoiceKind::FullStruct,
    }
])
```

### Dynamic Routing Setup
```rust
routing_types::SuccessBasedRoutingConfig {
    config: None,
    params: vec![DynamicRoutingConfigParams::PaymentMethod],
    strictness_level: 3,
}
```

## Performance Considerations

1. **Caching Strategy**: Multi-level caching improves response times
2. **Async Operations**: Non-blocking operations prevent thread blocking
3. **Batch Processing**: Reduces database round trips
4. **Metrics Collection**: Optimized for minimal performance impact

## References

- **Core Logic**: `hyperswitch/crates/router/src/core/routing.rs`
- **Helper Functions**: `hyperswitch/crates/router/src/core/routing/helpers.rs`
- **Data Transformers**: `hyperswitch/crates/router/src/core/routing/transformers.rs`

This module serves as the foundation for intelligent payment routing, providing both static rule-based routing and dynamic, adaptive routing capabilities that optimize payment success rates while maintaining system reliability and performance.