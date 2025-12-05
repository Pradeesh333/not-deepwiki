
# Router Workflows

The Router Workflows module defines various automated workflows within the Hyperswitch router system. These workflows handle critical asynchronous tasks such as API key expiry notifications, payout account attachments, dispute processing, invoice synchronization, webhook retries, payment method updates, payment synchronization, refund routing, revenue recovery, and tokenized data deletion.

## Architecture Overview

The workflows are implemented using the Process Tracker pattern, where each workflow implements the `ProcessTrackerWorkflow` trait. This allows for reliable execution, retry mechanisms, and status tracking of background tasks.

```rust
pub trait ProcessTrackerWorkflow<State> {
    async fn execute_workflow(&self, state: &State, process: ProcessTracker) -> Result<(), Error>;
    async fn error_handler(&self, state: &State, process: ProcessTracker, error: Error) -> Result<(), Error>;
}
```

## Core Workflows

### 1. API Key Expiry Workflow (`api_key_expiry.rs`)

Handles automated email notifications for API key expiry reminders. The workflow:

- Fetches merchant account and email details
- Generates themed email content based on merchant configuration
- Sends expiry reminder emails at configured intervals
- Manages retry scheduling for failed email deliveries
- Marks processes as completed after all reminders are sent

**Key Features:**
- Supports multiple reminder intervals before expiry
- Theme-aware email generation
- Business status tracking for completion

### 2. Payout Account Attachment (`attach_payout_account_workflow.rs`)

Manages the asynchronous attachment of payout accounts to merchants:

```rust
pub struct AttachPayoutAccountWorkflow;
```

- Retrieves merchant and platform details
- Creates payout data with locale support
- Executes core payout processing
- Handles errors with standard consumer error handling

### 3. Dispute Management Workflows

#### Dispute List Workflow (`dispute_list.rs`)

Fetches disputes from connectors within time ranges and schedules processing:

- Fetches disputes from connectors for defined time periods
- Creates individual process tracker tasks for each dispute
- Schedules periodic dispute polling based on business profile settings
- Implements exponential backoff retry mechanism

Configure dispute polling intervals through business profiles:

```rust
let dispute_polling_interval = *business_profile
    .dispute_polling_interval
    .unwrap_or_default()
    .deref();
```

#### Process Dispute Workflow (`process_dispute.rs`)

Processes individual dispute records:

- Validates dispute existence to prevent duplicates
- Updates dispute data and triggers webhooks
- Schedules retries for failed dispute updates
- Extracts payment attempt details from object references

### 4. Webhook Management

#### Outgoing Webhook Retry (`outgoing_webhook_retry.rs`)

Handles retry logic for failed webhook deliveries:

- Generates idempotent event IDs for retry tracking
- Recreates webhook content from stored or current resource data
- Supports multiple event types: payments, refunds, disputes, mandates, payouts, subscriptions
- Implements configurable retry schedules with merchant-specific mapping

**Retry Configuration:**
```json
{
  "default_mapping": {
    "start_after": 60,
    "frequency": [300],
    "count": [5]
  },
  "custom_merchant_mapping": {
    "merchant_id1": {
      "start_after": 30,
      "frequency": [300],
      "count": [2]
    }
  }
}
```

### 5. Payment Workflows

#### Payment Method Status Update (`payment_method_status_update.rs`)

Handles asynchronous payment method status updates:

- Validates current status before applying updates
- Implements retry logic with configurable delays
- Prevents duplicate status changes
- Uses status-specific process tracker mappings

#### Payment Synchronization (`payment_sync.rs`)

Synchronizes payment status with external connectors:

- Triggers payment status updates for non-terminal states
- Handles failed payments after retry exhaustion
- Manages connector-specific retry schedules
- Updates payment intent and attempt records on timeouts

**Terminal Statuses:**
- RouterDeclined, Charged, AutoRefunded
- Voided, VoidFailed, CaptureFailed, Failure

### 6. Refund Router (`refund_router.rs`)

Routes refund workflows to appropriate handlers:

- Delegates to core refund processing flows
- Supports both v1 and v2 workflow paradigms
- Provides error logging for failed refunds

### 7. Revenue Recovery (`recovery.rs`)

Implements intelligent payment retry mechanisms for revenue recovery:

#### Key Components:

**Retry Algorithms:**
- **Monitoring**: Tracks payment failures
- **Cascading**: Sequential retry attempts across processors
- **Smart**: AI-driven retry timing using external decider service

**Token Management:**
- Redis-based token status tracking
- Hard-decline detection and handling
- Monthly retry limits with network-specific quotas
- Scheduled retry times with random delays

**Decision Making:**
```rust
pub enum PaymentProcessorTokenResponse {
    HardDecline,
    ScheduledTime { scheduled_time: PrimitiveDateTime },
    NextAvailableTime { next_available_time: PrimitiveDateTime },
    None,
}
```

**Smart Retry Features:**
- gRPC integration with external decider service
- Historical retry tracking
- Network-specific retry limits
- Force scheduling for missed retry slots

### 8. Invoice Synchronization (`invoice_sync.rs`)

Handles subscription invoice synchronization:

- Performs subscription invoice sync workflows
- Triggers outgoing webhooks for status changes
- Supports invoice statuses: Paid, PaymentSucceeded, PaymentFailed
- Integrates with subscription management features

### 9. Tokenized Data Deletion (`tokenized_data.rs`)

Manages secure deletion of tokenized payment data:

- Delegates to vault workflows for secure token deletion
- Supports both v1 and v2 implementations
- Ensures compliance with data retention policies

## Data Flow

```mermaid
graph TD
    A[Process Tracker] --> B{Workflow Type}
    B -->|API Key Expiry| C[Email Service]
    B -->|Dispute List| D[Connector API]
    B -->|Webhook Retry| E[Webhook Delivery]
    B -->|Payment Sync| F[Payment Connector]
    B -->|Revenue Recovery| G[Smart Decider]
    
    D --> H[Create Dispute Tasks]
    E --> I[Event Generation]
    F --> J[Status Updates]
    G --> K[Token Management]
    
    H --> L[Process Dispute]
    I --> M[Delivery Attempt]
    J --> N[Terminal Status Check]
    K --> O[Retry Scheduling]
    
    L --> P[Webhook Trigger]
    M --> Q{Success?}
    N --> R{Terminal?}
    O --> S[Payment Attempt]
    
    Q -->|Yes| T[Complete]
    Q -->|No| U[Schedule Retry]
    R -->|Yes| T
    R -->|No| U
    S --> V[Retry Algorithm]
    
    U --> A
    V --> W[Cascading/Smart]
    W --> A
```

## Error Handling and Retries

All workflows implement comprehensive error handling:

1. **Immediate Errors**: Logged and marked as failed
2. **Transient Errors**: Scheduled for retry with exponential backoff
3. **Exhausted Retries**: Marked with specific business status (RETRIES_EXCEEDED)
4. **Business Validation**: Prevents duplicate processing

## Configuration

Workflows support various configuration levels:

- **System-wide**: Default retry frequencies and counts
- **Connector-specific**: Custom timing per payment connector
- **Merchant-specific**: Tailored retry strategies per merchant
- **Feature flags**: Enable/disable v1 vs v2 implementations

## Integration Points

The workflows integrate with:

- **Email Service**: For notifications and reminders
- **Payment Connectors**: For status synchronization
- **Webhook System**: For event delivery
- **Redis**: For token management and caching
- **External Services**: For revenue recovery decisions
- **Database Storage**: For persistent state management

## References

- [API Key Expiry Workflow](hyperswitch/crates/router/src/workflows/api_key_expiry.rs)
- [Payout Account Attachment](hyperswitch/crates/router/src/workflows/attach_payout_account_workflow.rs)
- [Dispute List Processing](hyperswitch/crates/router/src/workflows/dispute_list.rs)
- [Invoice Synchronization](hyperswitch/crates/router/src/workflows/invoice_sync.rs)
- [Outgoing Webhook Retry](hyperswitch/crates/router/src/workflows/outgoing_webhook_retry.rs)
- [Payment Method Status Update](hyperswitch/crates/router/src/workflows/payment_method_status_update.rs)
- [Payment Synchronization](hyperswitch/crates/router/src/workflows/payment_sync.rs)
- [Dispute Processing](hyperswitch/crates/router/src/workflows/process_dispute.rs)
- [Refund Router](hyperswitch/crates/router/src/workflows/refund_router.rs)
- [Revenue Recovery](hyperswitch/crates/router/src/workflows/revenue_recovery.rs)
- [Tokenized Data Deletion](hyperswitch/crates/router/src/workflows/tokenized_data.rs)