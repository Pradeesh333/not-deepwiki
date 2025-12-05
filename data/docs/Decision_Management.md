
# Decision Management Module

The Decision Management module provides comprehensive decision-making capabilities for payment processing, including routing decisions, 3DS rule evaluation, surcharge calculations, and conditional configurations. This module leverages the Euclid expression language and decision engine for complex rule-based logic processing.

## Overview

The module enables sophisticated payment routing and rule evaluation through several key components:

- **Decision Manager**: Core component for managing decision rules and algorithms
- **3DS Decision Rules**: Specialized rules for 3DSecure authentication decisions
- **Surcharge Decision Configs**: Configuration for applying surcharges based on conditional logic
- **Routing Algorithms**: Multiple routing strategies from simple priority-based to dynamic decision engine routing

## Core Components

### Decision Manager

The Decision Manager handles rule execution and configuration management through the following key structures:

```rust
pub struct DecisionManagerRecord {
    pub name: String,
    pub program: Program<common_types::payments::ConditionalConfigs>,
    pub created_at: i64,
    pub modified_at: i64,
}
```

The `Program` type uses Euclid's AST (Abstract Syntax Tree) to represent complex conditional logic that can be evaluated at runtime. Decision managers support different versions through the `DecisionManager` enum:

```rust
pub enum DecisionManager {
    DecisionManagerv0(ConditionalConfigReq),
    DecisionManagerv1(DecisionManagerRequest),
}
```

### 3DS Decision Rule Engine

Specialized for 3DSecure authentication decisions, this component processes payment context to determine whether 3DS should be applied:

```rust
pub struct ThreeDsDecisionRuleExecuteRequest {
    pub routing_id: common_utils::id_type::RoutingId,
    pub payment: PaymentData,
    pub payment_method: Option<PaymentMethodMetaData>,
    pub customer_device: Option<CustomerDeviceData>,
    pub issuer: Option<IssuerData>,
    pub acquirer: Option<AcquirerData>,
}
```

The system evaluates:
- **Payment Data**: Amount and currency
- **Payment Method**: Card network information
- **Customer Device**: Platform, type, and display size
- **Issuer**: Name and country
- **Acquirer**: Country and fraud rate

### Surcharge Decision Manager

Handles dynamic surcharge application based on conditional configurations:

```rust
pub struct SurchargeDecisionManagerRecord {
    pub name: String,
    pub merchant_surcharge_configs: MerchantSurchargeConfigs,
    pub algorithm: Program<SurchargeDecisionConfigs>,
    pub created_at: i64,
    pub modified_at: i64,
}
```

Surcharge calculations can be:
- **Fixed Amount**: Specific amount in minor units
- **Rate-based**: Percentage of the transaction amount
- **Tax on Surcharge**: Additional percentage on top of surcharge

## Routing System

The module provides multiple routing strategies, each with different characteristics:

### Static Routing Algorithms

```rust
pub enum StaticRoutingAlgorithm {
    Single(Box<RoutableConnectorChoice>),
    Priority(Vec<RoutableConnectorChoice>),
    VolumeSplit(Vec<ConnectorVolumeSplit>),
    Advanced(Program<ConnectorSelection>),
    ThreeDsDecisionRule(Program<ThreeDSDecisionRule>),
}
```

#### Single Connector
Routes all transactions to a single connector.

#### Priority-Based
Attempts connectors in order until one succeeds.

#### Volume Split
Distributes traffic across connectors based on configured percentages.

#### Advanced Rule-Based
Uses Euclid programs for complex conditional routing decisions.

#### 3DS Decision Rule
Specialized routing based on 3DSauthentication requirements.

### Dynamic Routing

Dynamic routing adapts based on real-time performance metrics and includes:

```rust
pub enum DynamicRoutingAlgorithm {
    EliminationBasedAlgorithm(EliminationRoutingConfig),
    SuccessBasedAlgorithm(SuccessBasedRoutingConfig),
    ContractBasedAlgorithm(ContractBasedRoutingConfig),
}
```

#### Success-Based Routing
Routes transactions based on historical success rates and performance metrics.

#### Elimination-Based Routing
Eliminates underperforming connectors using a bucket-based algorithm.

#### Contract-Based Routing
Routes based on contractual obligations and targets.

## Data Flow

```mermaid
flowchart TD
    A[Payment Request] --> B{Routing Config Exists?}
    B -->|No| C[Default Routing]
    B -->|Yes| D{Static or Dynamic?}
    D -->|Static| E[Apply Static Rules]
    D -->|Dynamic| F[Apply Dynamic Algorithms]
    E --> G[Select Connector]
    F --> G
    G --> H{3DS Rule Required?}
    H -->|Yes| I[Evaluate 3DS Decision]
    H -->|No| J{Surcharge Config?}
    I --> J
    J -->|Yes| K[Apply Surcharge Rules]
    J -->|No| L[Process Payment]
    K --> L
```

## Configuration Models

### Routing Configuration

```rust
pub struct RoutingConfigRequest {
    pub name: String,
    pub description: String,
    pub algorithm: StaticRoutingAlgorithm,
    pub profile_id: common_utils::id_type::ProfileId,
}
```

### Dynamic Routing Features

```rust
pub enum DynamicRoutingFeatures {
    Metrics,
    DynamicConnectorSelection,
    None,
}
```

### Routable Connectors

```rust
pub struct RoutableConnectorChoice {
    pub connector: RoutableConnectors,
    pub merchant_connector_id: Option<common_utils::id_type::MerchantConnectorAccountId>,
}
```

## Decision Engine Integration

The module integrates with external decision engines for advanced routing capabilities:

- **Decision Engine Data**: Configurable parameters for external decision services
- **Open Router**: Integration point for external routing decisions
- **Event Tracking**: Comprehensive event logging for audit and analytics

## Validation and Error Handling

The module includes robust validation:

- **Empty List Checks**: Prevents empty connector lists for priority and volume split algorithms
- **Field Validation**: Validates required fields and data types
- **Custom Errors**: Specific error types for different failure scenarios

## Event Tracking

All major operations implement the `ApiEventMetric` trait for comprehensive event tracking:

```rust
trait ApiEventMetric {
    fn get_api_event_type(&self) -> Option<ApiEventsType>;
}
```

## Usage Examples

### Creating a Routing Configuration

```rust
let config = RoutingConfigRequest {
    name: "Primary Routing".to_string(),
    description: "Primary payment routing configuration".to_string(),
    algorithm: StaticRoutingAlgorithm::Priority(vec![
        RoutableConnectorChoice {
            connector: RoutableConnectors::Stripe,
            merchant_connector_id: None,
        },
        RoutableConnectorChoice {
            connector: RoutableConnectors::Adyen,
            merchant_connector_id: None,
        },
    ]),
    profile_id: profile_id,
};
```

### Evaluating 3DS Decision

```rust
let request = ThreeDsDecisionRuleExecuteRequest {
    routing_id: routing_id,
    payment: PaymentData {
        amount: 10000, // $100.00
        currency: common_enums::Currency::USD,
    },
    payment_method: Some(PaymentMethodMetaData {
        card_network: Some(common_enums::CardNetwork::Visa),
    }),
    customer_device: Some(CustomerDeviceData {
        platform: Some(CustomerDevicePlatform::Web),
        device_type: Some(CustomerDeviceType::Desktop),
        display_size: None,
    }),
    issuer: None,
    acquirer: None,
};
```

## References

The module's implementation spans several key files:

- **lib.rs** (hyperswitch/crates/api_models/src/lib.rs): Main module declarations and validation traits
- **conditional_configs.rs** (hyperswitch/crates/api_models/src/conditional_configs.rs): Decision manager configurations
- **three_ds_decision_rule.rs** (hyperswitch/crates/api_models/src/three_ds_decision_rule.rs): 3DS rule evaluation models
- **surcharge_decision_configs.rs** (hyperswitch/crates/api_models/src/surcharge_decision_configs.rs): Surcharge configuration models
- **routing.rs** (hyperswitch/crates/api_models/src/routing.rs): Comprehensive routing algorithm implementations

The module provides a flexible, scalable framework for payment routing decisions, supporting both simple configurations and complex, multi-factor decision-making processes.