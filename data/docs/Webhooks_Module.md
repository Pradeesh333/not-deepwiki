
# Webhooks Module Documentation

## Overview

The Webhooks Module is a comprehensive system for managing incoming and outgoing webhooks within the HyperSwitch payment platform. It handles event creation, trigger mechanisms, and network tokenization webhooks, providing a robust foundation for real-time payment notifications and integrations.

## Architecture and Data Flow

```mermaid
graph TD
    A[External Connector] -->|Webhook| B(Incoming Webhook Handler)
    B --> C{Source Verification}
    C -->|Verified| D[Event Processing]
    C -->|Failed| E[Error Response]
    D --> F[Business Logic Flow]
    F --> G[Database Update]
    F --> H[Outgoing Webhook Trigger]
    H --> I[Merchant Endpoint]
    G --> J[Event Storage]
    J --> K[Event List API]
    
    subgraph "Event Types"
        L[Payment Events]
        M[Refund Events]
        N[Dispute Events]
        O[Mandate Events]
        P[Network Token Events]
    end
    
    F --> L
    F --> M
    F --> N
    F --> O
    F --> P
```

## Key Components

### Core Module (`webhooks.rs`)

The main orchestrator that coordinates all webhook operations and provides version-specific implementations:

- **Feature-gated modules**: Separate handling for v1 and v2 API versions
- **Unified imports**: Streamlines access to webhook functionality
- **Module declarations**: Organizes submodule structure

### Type Definitions (`types.rs`)

Provides essential types and traits for webhook processing:

```rust
pub trait OutgoingWebhookType: Serialize + Sync + Send + 'static {
    fn get_outgoing_webhooks_signature(&self, payment_response_hash_key: Option<impl AsRef<[u8]>>) -> errors::CustomResult<OutgoingWebhookPayloadWithSignature, errors::WebhooksFlowError>;
    fn add_webhook_header(header: &mut Vec<(String, Maskable<String>)>, signature: String);
}
```

Key structures:
- `OutgoingWebhookPayloadWithSignature`: Encapsulates webhook payload with optional HMAC signature
- `OutgoingWebhookTrackingData`: Tracks delivery attempts and metadata
- `WebhookResponse`: Handles HTTP responses from webhook calls

### Incoming Webhooks (`incoming.rs` & `incoming_v2.rs`)

#### Version 1 (`incoming.rs`)

Comprehensive webhook handling with support for multiple execution paths:

**Key Features:**
- **Multi-path processing**: Direct, Unified Connector Service (UCS), and Shadow UCS
- **Source verification**: HMAC signature validation
- **Business logic routing**: Routes events to appropriate handlers
- **Error handling**: Graceful degradation and acknowledgment

**Core Flow:**
1. Request validation and connector detection
2. Body decoding and event type identification
3. Source verification (when required)
4. Business logic execution based on event type
5. Outgoing webhook triggering

**Supported Event Flows:**
- Payments: Payment status updates and confirmations
- Refunds: Refund processing notifications
- Disputes: Chargeback and dispute lifecycle events
- Mandates: Recurring payment mandate updates
- External Authentication: 3DS workflow events
- Payouts: Payout status notifications

#### Version 2 (`incoming_v2.rs`)

Simplified implementation focused on payment events:

**Key Differences:**
- Profile-based routing instead of merchant-level
- Streamlined payment flow processing
- Enhanced error handling for revenue recovery
- Reduced complexity for maintenance

#### Network Tokenization (`network_tokenization_incoming.rs`)

Specialized handler for network token lifecycle events:

**Core Capabilities:**
- `PanMetadataUpdate`: Updates card expiration and metadata
- `NetworkTokenMetadataUpdate`: Handles network token provisioning
- Authorization verification: Source validation using shared secrets
- Payment method synchronization: Updates vault with new token data

### Outgoing Webhooks (`outgoing.rs` & `outgoing_v2.rs`)

#### Version 1 (`outgoing.rs`)

Feature-rich implementation with retry mechanisms:

**Key Components:**
- **Idempotent delivery**: Prevents duplicate event notifications
- **Retry scheduling**: Automatic retries with exponential backoff
- **Process tracking**: Monitors delivery attempts
- **Signature generation**: HMAC-SHA512 payload signing

**Delivery Workflow:**
1. Event creation and idempotency check
2. Redis locking to prevent duplicates
3. Request content construction with headers
4. Async webhook delivery
5. Response handling and status tracking

#### Version 2 (`outgoing_v2.rs`)

Simplified implementation without retry logic:

**Key Features:**
- Streamlined event creation
- Basic delivery tracking
- Response status monitoring
- Analytics event generation

### Utilities (`utils.rs`)

Essential helper functions for webhook operations:

**Key Functions:**
- `is_webhook_event_disabled`: Checks merchant webhook configurations
- `construct_webhook_router_data`: Builds router data for source verification
- `get_idempotent_event_id`: Generates unique event identifiers
- Redis lock management: Ensures atomic operations

### Webhook Events Management (`webhook_events.rs`)

Provides APIs for webhook event history and management:

**Core Features:**
- **Event listing**: Filterable by date, type, and status
- **Delivery tracking**: View retry attempts and responses
- **Manual retry**: Trigger redelivery of failed webhooks
- **Metrics and analytics**: Delivery success rates and patterns

## Configuration

### Merchant Webhook Configuration

Merchants can configure webhook behavior through:
- **Event filtering**: Disable specific event types
- **Custom headers**: Add authentication headers
- **Signature verification**: Configure HMAC secrets
- **Retry policies**: Set retry limits and intervals

### System-wide Settings

Application-level controls:
- **Outgoing webhook toggle**: Enable/disable globally
- **Source verification requirements**: Mandatory per-connector
- **Event type mapping**: Map connector events to standard types
- **Lock expiry**: Redis lock duration settings

## Security Features

### Source Verification

Robust webhook source validation:
- **HMAC-SHA512 signatures**: Standard for most connectors
- **Source verification calls**: Enhanced validation for specific connectors
- **Authorization header validation**: Basic auth for network tokenization
- **Mandatory verification**: Configurable per connector

### Data Protection

Sensitive data handling:
- **Payload encryption**: Stored data encrypted at rest
- **Masking in logs**: Prevents sensitive data leakage
- **Secure transmission**: HTTPS-only delivery
- **Signature validation**: Prevents tampering

## Error Handling

### Incoming Webhook Errors

Comprehensive error management:
```rust
fn handle_incoming_webhook_error(
    error: error_stack::Report<errors::ApiErrorResponse>,
    connector: &ConnectorEnum,
    connector_name: &str,
    request_details: &IncomingWebhookRequestDetails<'_>,
    merchant_id: &common_utils::id_type::MerchantId,
) -> errors::RouterResult<(services::ApplicationResponse<serde_json::Value>, WebhookResponseTracker, serde_json::Value)>
```

### Outgoing Webhook Errors

Delivery failure handling:
- **Automatic retries**: Configurable retry schedule
- **Manual retry**: Merchant-initiated redelivery
- **Error categorization**: Distinguishes temporary vs permanent failures
- **Analytics tracking**: Monitors success/failure patterns

## References

- `hyperswitch/crates/router/src/core/webhooks.rs` - Module orchestrator
- `hyperswitch/crates/router/src/core/webhooks/types.rs` - Type definitions
- `hyperswitch/crates/router/src/core/webhooks/incoming.rs` - Incoming webhook handler v1
- `hyperswitch/crates/router/src/core/webhooks/incoming_v2.rs` - Incoming webhook handler v2
- `hyperswitch/crates/router/src/core/webhooks/outgoing.rs` - Outgoing webhook handler v1
- `hyperswitch/crates/router/src/core/webhooks/outgoing_v2.rs` - Outgoing webhook handler v2
- `hyperswitch/crates/router/src/core/webhooks/utils.rs` - Utility functions
- `hyperswitch/crates/router/src/core/webhooks/webhook_events.rs` - Event management APIs
- `hyperswitch/crates/router/src/core/webhooks/network_tokenization_incoming.rs` - Network token events
- `hyperswitch/crates/router/src/types/api/webhooks.rs` - API type exports
- `hyperswitch/crates/router/src/types/api/webhook_events.rs` - Event API types
- `hyperswitch/crates/api_models/src/lib.rs` - Parent module exports

This webhook system provides a comprehensive foundation for real-time payment processing, ensuring reliable delivery of payment events while maintaining security and performance standards.