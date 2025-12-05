
# Refunds Core Logic

## Overview

The Refunds Core Logic module manages the complete lifecycle of refund operations within the payment processing system. This module handles refund creation, execution, synchronization with payment gateways, status updates, and retrieval functionality. The implementation spans two main versions - `refunds.rs` and `refunds_v2.rs` - with the latter representing an updated architecture that uses global IDs and simplified connector handling.

## Key Components

### Core Functions

#### Refund Creation and Execution

- **`refund_create_core`**: Entry point for creating new refunds. Validates payment intent status, processes refund amounts, and orchestrates the refund workflow.
- **`trigger_refund_to_gateway`**: Executes the actual refund request against the payment gateway. Handles both direct gateway calls and Unified Connector Service (UCS) execution paths.
- **`validate_and_create_refund`**: Performs comprehensive validation including amount checks, age validation, and creates the refund record.

#### Refund Synchronization

- **`refund_retrieve_core`**: Retrieves refund details with optional synchronization from the gateway.
- **`sync_refund_with_gateway`**: Synchronizes refund status with the payment gateway to ensure consistency.
- **`should_call_refund`**: Determines when gateway synchronization should occur based on refund status and request parameters.

#### Refund Updates and Management

- **`refund_update_core`**: Updates refund metadata and reason information.
- **`refund_metadata_update_core`**: v2 specific function for updating refund metadata.
- **`refund_list`**: Lists refunds with filtering capabilities (OLAP feature).

### Process Tracking and Workflow

The module includes sophisticated workflow management through process tracking:

- **`schedule_refund_execution`**: Manages scheduled vs instant refund execution.
- **`add_refund_execute_task`**: Queues refund execution tasks.
- **`add_refund_sync_task`**: Queues refund synchronization tasks.
- **`start_refund_workflow`**: Initiates workflow execution based on task type.

### Data Flow

```mermaid
graph TD
    A[Refund Request] --> B{Validation}
    B -->|Valid| C[Create Refund Record]
    B -->|Invalid| D[Return Error]
    
    C --> E{Refund Type}
    E -->|Instant| F[Execute Gateway Call]
    E -->|Scheduled| G[Schedule Task]
    
    F --> H[Update Refund Status]
    G --> I[Process Tracker]
    I --> F
    
    H --> J[Trigger Webhook]
    J --> K[Return Response]
    
    L[Refund Retrieve] --> M{Force Sync?}
    M -->|Yes| N[Sync with Gateway]
    M -->|No| O[Return Stored Data]
    N --> H
```

## Architecture Patterns

### Execution Paths

The system supports multiple execution strategies:

1. **Direct Connector Execution**: Direct API calls to payment gateways
2. **Unified Connector Service**: Centralized service for connector operations
3. **Shadow Mode**: Comparison between direct and UCS for validation

### Integrity Checks

The module implements comprehensive integrity validation:

- **`check_refund_integrity`**: Verifies data consistency between request and response
- **`perform_integrity_check`**: Wrapper function for integrity validation
- Automatic marking of refunds for manual review on integrity failures

### Error Handling

Robust error handling is implemented throughout:

- **Connector Error Translation**: Maps connector-specific errors to unified format
- **GSM Error Mapping**: Uses Global Standard Messages for consistent error presentation
- **Gateway Status Message Translation**: Supports multiple languages through unified messaging

## Key Features

### Refund Types

- **Instant Refunds**: Immediate execution against the gateway
- **Scheduled Refunds**: Queued for later processing through the scheduler

### Split Refunds

Support for complex refund scenarios with multiple charges and split payments:

```rust
let split_refunds = core_utils::get_split_refunds(SplitRefundInput {
    split_payment_request: payment_intent.split_payments.clone(),
    payment_charges: payment_attempt.charges.clone(),
    charge_id: payment_attempt.charge_id.clone(),
    refund_request: req.split_refunds.clone(),
})?;
```

### Access Token Management

Integrates with the access token system for secure gateway communication:

- Dynamic token addition to router data
- Token validation before gateway calls
- Support for connector-specific authentication requirements

## Validation Framework

### Payment Validation

- **Status Check**: Ensures payment is in `Succeeded` or `PartiallyCaptured` state
- **Age Validation**: Prevents refunds on old payments based on configuration
- **Amount Validation**: Ensures refund amounts don't exceed captured amounts

### Connector Validation

- **Refund Support**: Checks if connector supports refund operations
- **Maximum Attempts**: Limits retry attempts for failed refunds

## Process Tracker Integration

The module deeply integrates with the process tracking system for reliable async operations:

### Task Types

1. **EXECUTE_REFUND**: Performs the actual refund operation
2. **SYNC_REFUND**: Synchronizes status with the gateway

### Retry Logic

 Implements exponential backoff and configurable retry policies:

```rust
pub async fn retry_refund_sync_task(
    db: &dyn db::StorageInterface,
    connector: String,
    merchant_id: common_utils::id_type::MerchantId,
    pt: storage::ProcessTracker,
) -> Result<bool, sch_errors::ProcessTrackerError>
```

## Configuration

### Key Configuration Parameters

- **`max_age`**: Maximum age of payment for refund eligibility
- **`max_attempts`**: Maximum retry attempts for failed operations
- **Locale Support**: Configurable for message translation

## References

- **refunds.rs**: Core refund logic with traditional ID handling
- **refunds_v2.rs**: Updated version with global IDs and simplified architecture

Both files implement similar functionality but with architectural improvements in v2, including better separation of concerns, enhanced error handling, and support for merchant ID authentication patterns.