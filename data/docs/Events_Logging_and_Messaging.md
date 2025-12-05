
# Events Logging and Messaging

The Events Logging and Messaging module provides a comprehensive infrastructure for capturing, processing, and transmitting various types of events throughout the Hyperswitch payment processing system. This module handles API events, audit events, connector API logs, routing API logs, and outgoing webhook events, ensuring consistent logging and messaging across the platform.

## Overview

The module implements a centralized event logging system that supports multiple event types and provides both synchronous logging and asynchronous messaging capabilities. All events are designed with masking capabilities to ensure sensitive data protection while maintaining comprehensive observability.

## Core Components

### EventLogger

The `EventLogger` struct serves as the central logging component, implementing the `MessagingInterface` trait for standardized event handling [[event_logger.rs]](hyperswitch/crates/router/src/events/event_logger.rs).

```rust
#[derive(Clone, Debug, Default)]
pub struct EventLogger {}

impl EventLogger {
    #[track_caller]
    pub(super) fn log_event<T: KafkaMessage>(&self, event: &T) {
        logger::info!(event = ?event.masked_serialize().unwrap_or_else(|e| serde_json::json!({"error": e.to_string()})), event_type =? event.event_type(), event_id =? event.key(), log_type =? "event");
    }
}
```

The EventLogger provides:
- **Masked Serialization**: Automatically masks sensitive data before logging
- **Structured Logging**: Uses trace logging with consistent field names
- **Error Handling**: Gracefully handles serialization failures

## Event Types

### API Events

API events capture detailed information about incoming API requests and responses [[api_logs.rs]](hyperswitch/crates/router/src/events/api_logs.rs).

```rust
#[derive(Clone, Debug, Eq, PartialEq, Serialize)]
#[serde(rename_all = "snake_case")]
pub struct ApiEvent {
    tenant_id: common_utils::id_type::TenantId,
    merchant_id: Option<common_utils::id_type::MerchantId>,
    api_flow: String,
    created_at_timestamp: i128,
    request_id: String,
    latency: u128,
    status_code: i64,
    #[serde(flatten)]
    auth_type: AuthenticationType,
    request: String,
    user_agent: Option<String>,
    ip_addr: Option<String>,
    url_path: String,
    response: Option<String>,
    error: Option<serde_json::Value>,
    #[serde(flatten)]
    event_type: ApiEventsType,
    hs_latency: Option<u128>,
    http_method: String,
    #[serde(flatten)]
    infra_components: Option<serde_json::Value>,
}
```

Key features:
- **Request/Response Tracking**: Logs full request and response data
- **Performance Metrics**: Captures latency at both API and hyperswitch levels
- **Authentication Context**: Records auth type and client information
- **Error Capture**: Stores error details when failures occur

### Audit Events

Audit events track significant payment workflow actions for compliance and debugging purposes [[audit_events.rs]](hyperswitch/crates/router/src/events/audit_events.rs).

```rust
#[derive(Debug, Clone, Serialize)]
#[serde(tag = "event_type")]
pub enum AuditEventType {
    Error {
        error_message: String,
    },
    PaymentCreated,
    ConnectorDecided,
    ConnectorCalled,
    RefundCreated,
    RefundSuccess,
    RefundFail,
    PaymentConfirm {
        client_src: Option<String>,
        client_ver: Option<String>,
        frm_message: Box<Option<FraudCheck>>,
    },
    PaymentCancelled {
        cancellation_reason: Option<String>,
    },
    PaymentCapture {
        capture_amount: Option<MinorUnit>,
        multiple_capture_count: Option<i16>,
    },
    PaymentUpdate {
        amount: Amount,
    },
    PaymentApprove,
    PaymentCreate,
    PaymentStatus,
    PaymentCompleteAuthorize,
    PaymentReject {
        error_code: Option<String>,
        error_message: Option<String>,
    },
}
```

The audit system tracks:
- **Payment Lifecycle**: From creation through completion or rejection
- **Connector Interactions**: When decisions are made and calls are placed
- **Refund Processing**: Tracking individual refund operations
- **Error Conditions**: Capturing failures with context
- **Fraud Check Results**: Including client metadata and fraud analysis

### Connector API Logs

Connector API logs provide visibility into external payment processor interactions [[connector_api_logs.rs]](hyperswitch/crates/router/src/events/connector_api_logs.rs).

The module re-exports `ConnectorEvent` from the interfaces and implements the `KafkaMessage` trait:

```rust
impl KafkaMessage for ConnectorEvent {
    fn event_type(&self) -> EventType {
        EventType::ConnectorApiLogs
    }

    fn key(&self) -> String {
        self.request_id.clone()
    }
}
```

### Routing API Logs

Routing API logs capture events related to payment routing decisions [[routing_api_logs.rs]](hyperswitch/crates/router/src/events/routing_api_logs.rs).

```rust
impl KafkaMessage for RoutingEvent {
    fn event_type(&self) -> EventType {
        EventType::RoutingApiLogs
    }

    fn key(&self) -> String {
        format!(
            "{}-{}-{}",
            self.get_merchant_id(),
            self.get_profile_id(),
            self.get_payment_id()
        )
    }
}
```

The routing events use a composite key containing merchant, profile, and payment identifiers for correlation.

### Outgoing Webhook Events

Outgoing webhook events track the delivery of webhooks to external endpoints [[outgoing_webhook_logs.rs]](hyperswitch/crates/router/src/events/outgoing_webhook_logs.rs).

```rust
#[derive(Clone, Debug, PartialEq, Serialize)]
#[serde(rename_all = "snake_case")]
pub struct OutgoingWebhookEvent {
    tenant_id: common_utils::id_type::TenantId,
    merchant_id: common_utils::id_type::MerchantId,
    event_id: String,
    event_type: OutgoingWebhookEventType,
    #[serde(flatten)]
    content: Option<OutgoingWebhookEventContent>,
    is_error: bool,
    error: Option<Value>,
    created_at_timestamp: i128,
    initial_attempt_id: Option<String>,
    status_code: Option<u16>,
    delivery_attempt: Option<WebhookDeliveryAttempt>,
}
```

Webhook events include:
- **Multiple Entity Types**: Support for payments, refunds, disputes, mandates, subscriptions, and payouts
- **Delivery Tracking**: Status codes and attempt information
- **Error Handling**: Detailed error capture for failed deliveries
- **Content Masking**: Automatic masking of sensitive webhook payloads

## Event Processing Flow

```mermaid
graph TD
    A[API Request] --> B[EventLogger.log_event]
    B --> C{Event Type}
    
    C -->|API Flow| D[ApiEvent]
    C -->|Payment Action| E[AuditEvent]
    C -->|Connector Call| F[ConnectorEvent]
    C -->|Routing Decision| G[RoutingEvent]
    C -->|Webhook Delivery| H[OutgoingWebhookEvent]
    
    D --> I[KafkaMessage.event_type]
    E --> I
    F --> I
    G --> I
    H --> I
    
    I --> J[Masked Serialization]
    J --> K[Structured Logger]
    K --> L[Log Output]
    
    M[MessagingInterface.send_message] --> N[Message Class Routing]
    N --> O[Metadata Enrichment]
    O --> P[Log Output]
```

## Implementation Patterns

### Trait Implementations

All event types implement common traits for consistent behavior:

- **KafkaMessage Trait**: Defines event type classification and key generation
- **Message Trait**: Provides messaging interface compatibility
- **Event/EventInfo Traits**: For compliance with events system interfaces

### Data Masking

The system uses `ErasedMaskSerialize` to ensure sensitive data is automatically masked when logging:
- Credit card numbers
- Personal identifiable information
- Authentication credentials
- Internal system details

### Metadata Handling

Events support optional HashMap metadata for additional context:
- Request tracing
- Feature flags
- A/B testing information
- Custom tenant-specific data

## Configuration and Usage

The EventLogger is used throughout the router to log events at key points in the payment processing flow. Events are automatically instantiated with current timestamps and appropriate contextual information based on the event type.

For specific event type implementations and usage patterns, refer to the individual event module files and their respective trait implementations.