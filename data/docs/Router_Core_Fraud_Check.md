
# Router Core Fraud Check

The Router Core Fraud Check module provides comprehensive fraud detection and prevention capabilities for payment processing. It integrates with external fraud check services and supports both pre-payment and post-payment fraud analysis, along with fulfillment processes.

## Overview

The fraud check system operates through a modular architecture that supports multiple flow types and operation patterns. It seamlessly integrates with the payment processing pipeline to analyze transactions for fraudulent activity before and after payment authorization.

## Architecture

```mermaid
graph TD
    A[Payment Request] --> B[should_call_frm]
    B -->|FRM Enabled| C[make_frm_data_and_fraud_check_operation]
    C --> D[FrmInfo Creation]
    D --> E{Flow Type?}
    E -->|Pre-Flow| F[Pre-Payment FRM]
    E -->|Post-Flow| G[Post-Payment FRM]
    F --> H[Checkout API]
    F --> I[Transaction API]
    G --> J[Sale API]
    G --> K[Record Return API]
    H --> L[Fraud Check Service]
    I --> L
    J --> L
    K --> L
    L --> M[Response Processing]
    M --> N[Update Tracker]
    N --> O[Fulfillment Process]
    O --> P[Final Decision]
```

## Core Components

### Main Module (`fraud_check.rs`)

The central orchestrator that manages the entire fraud check lifecycle. Key functions include:

- **`should_call_frm`**: Determines if fraud check should be triggered based on merchant configuration
- **`call_frm_service`**: Executes the actual fraud check service calls
- **`call_frm_before_connector_call`**: Integration point for pre-connector fraud checks
- **`pre_payment_frm_core`**: Handles pre-payment fraud analysis
- **`post_payment_frm_core`**: Manages post-payment fraud evaluation
- **`frm_fulfillment_core`**: Processes fulfillment-related fraud checks

### Types and Data Structures (`types.rs`)

Defines the core data structures used throughout the fraud check system:

- **`FrmData`**: Contains all fraud check related data including payment details, fraud status, and connector information
- **`FrmInfo`**: Wrapper around fraud check operations with suggested actions
- **`PaymentToFrmData`**: Conversion structure for payment to FRM data mapping
- **`FrmConfigsObject`**: Configuration object defining enabled payment methods and flow types
- **`ConnectorDetailsCore`**: Connector-specific information for fraud check routing

### Operations (`operation/`)

Implements the strategy pattern for different fraud check flows:

#### FraudCheckPre (`operation/fraud_check_pre.rs`)
Handles pre-payment fraud checking with two main flows:
- **Checkout Flow**: Initial fraud evaluation before payment processing
- **Transaction Flow**: Post-authorization fraud confirmation

Key features:
- Creates fraud check records with `PreFrm` type
- Updates payment status based on fraud decisions
- Supports cancellation for fraudulent transactions

#### FraudCheckPost (`operation/fraud_check_post.rs`)
Manages post-payment fraud analysis:
- **Sale Flow**: Fraud evaluation after successful authorization
- **Record Return Flow**: Handles refunds for fraudulent transactions

Key features:
- Automatic capture for legitimate transactions
- Cancellation and refund for fraudulent transactions
- Manual review flagging for suspicious cases

### Flows (`flows/`)

Implements specific flow handlers for different fraud check operations:

#### Checkout Flow (`flows/checkout_flow.rs`)
Constructs router data for checkout fraud checks including:
- Browser information
- Payment method data
- Customer email
- Order details

#### Sale Flow (`flows/sale_flow.rs`)
Handles sale fraud check requests with:
- Transaction amount and currency
- Order details
- Customer information

#### Transaction Flow (`flows/transaction_flow.rs`)
Processes transaction confirmation with:
- Payment outcome information
- Error handling details
- Connector transaction IDs

#### Fulfillment Flow (`flows/fulfillment_flow.rs`)
Manages fulfillment-related fraud checks for completed transactions.

#### Record Return Flow (`flows/record_return.rs`)
Handles return/refund notifications to fraud check services.

## Configuration

The fraud check system is configured through merchant connector accounts:

```rust
pub struct FrmConfigsObject {
    pub frm_enabled_pm: Option<PaymentMethod>,
    pub frm_enabled_gateway: Option<Connector>,
    pub frm_preferred_flow_type: FrmPreferredFlowTypes,
}
```

## Flow Types

### Pre-Payment Flow (PreFrm)
- Executed before payment processing
- Uses Checkout and Transaction APIs
- Can block fraudulent transactions before authorization

### Post-Payment Flow (PostFrm)
- Executed after payment authorization
- Uses Sale and Record Return APIs
- Can trigger refunds for confirmed fraud

## Integration Points

### Before Connector Calls
The system integrates at key points in the payment flow:

1. **Pre-Processing**: Evaluates whether fraud check is needed
2. **Pre-authorization**: Executes pre-payment fraud checks
3. **Post-authorization**: Performs post-payment fraud analysis
4. **Post-processing**: Handles fulfillment and returns

### Decision Making
Based on fraud check results, the system can:

- **Continue Transaction**: For legitimate transactions
- **Cancel Transaction**: For confirmed fraud
- **Require Manual Review**: For suspicious cases
- **Force Authorization**: When manual capture is preferred

## Error Handling

The system includes comprehensive error handling for:
- Connector communication failures
- Data validation errors
- Configuration issues
- Payment processing conflicts

## Database Operations

Key database operations include:
- Creating fraud check records
- Updating fraud status and decisions
- Tracking fraud check steps and outcomes
- Managing metadata and scoring information

## References

- Core module: [`fraud_check.rs`](hyperswitch/crates/router/src/core/fraud_check.rs)
- Type definitions: [`types.rs`](hyperswitch/crates/router/src/core/fraud_check/types.rs)
- Operations: [`operation.rs`](hyperswitch/crates/router/src/core/fraud_check/operation.rs)
- Pre-payment operations: [`fraud_check_pre.rs`](hyperswitch/crates/router/src/core/fraud_check/operation/fraud_check_pre.rs)
- Post-payment operations: [`fraud_check_post.rs`](hyperswitch/crates/router/src/core/fraud_check/operation/fraud_check_post.rs)
- Flow implementations: [`flows/`](hyperswitch/crates/router/src/core/fraud_check/flows/) directory