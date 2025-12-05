
# Router Core Metrics

This module defines the comprehensive metrics collection system for the Hyperswitch router, providing visibility into various operational aspects including webhook processing, routing operations, dispute management, and API key handling. The metrics are organized into distinct categories to monitor system performance, error rates, and successful operations across different functional areas.

## Global Metrics Infrastructure

The metrics system is built on top of a global meter instance that provides a centralized collection point for all router-related metrics:

```rust
global_meter!(GLOBAL_METER, "ROUTER_API");
```

All metrics in this module are registered under the `"ROUTER_API"` namespace, providing a unified monitoring interface for the entire router system [source](hyperswitch/crates/router/src/core/metrics.rs).

## Dispute Management Metrics

### Incoming Dispute Webhooks

These metrics track the processing of incoming dispute webhooks from external payment processors:

- **`INCOMING_DISPUTE_WEBHOOK_METRIC`** - Total number of incoming dispute webhooks received
- **`INCOMING_DISPUTE_WEBHOOK_SIGNATURE_FAILURE_METRIC`** - Count of webhook signature verification failures
- **`INCOMING_DISPUTE_WEBHOOK_VALIDATION_FAILURE_METRIC`** - Count of webhook validation failures beyond signature issues
- **`INCOMING_DISPUTE_WEBHOOK_NEW_RECORD_METRIC`** - Number of webhooks resulting in new dispute records being created
- **`INCOMING_DISPUTE_WEBHOOK_UPDATE_RECORD_METRIC`** - Number of webhooks updating existing dispute records
- **`INCOMING_DISPUTE_WEBHOOK_MERCHANT_NOTIFIED_METRIC`** - Number of webhooks successfully forwarded to merchants

### Dispute Status Validation

These metrics monitor validation failures during dispute lifecycle operations:

- **`ACCEPT_DISPUTE_STATUS_VALIDATION_FAILURE_METRIC`** - Status validation failures when accepting disputes
- **`EVIDENCE_SUBMISSION_DISPUTE_STATUS_VALIDATION_FAILURE_METRIC`** - Validation failures during evidence submission
- **`ATTACH_EVIDENCE_DISPUTE_STATUS_VALIDATION_FAILURE_METRIC`** - Validation failures when attaching evidence to disputes

## Payout Webhook Metrics

Metrics for monitoring incoming payout-related webhooks:

- **`INCOMING_PAYOUT_WEBHOOK_METRIC`** - Total incoming payout webhooks
- **`INCOMING_PAYOUT_WEBHOOK_SIGNATURE_FAILURE_METRIC`** - Signature verification failures for payout webhooks

## General Webhook Metrics

Comprehensive webhook processing metrics covering both incoming and outgoing flows:

- **`WEBHOOK_INCOMING_COUNT`** - Total incoming webhooks
- **`WEBHOOK_INCOMING_FILTERED_COUNT`** - Webhooks filtered out during processing
- **`WEBHOOK_SOURCE_VERIFIED_COUNT`** - Successfully verified webhook sources
- **`WEBHOOK_OUTGOING_COUNT`** - Total outgoing webhooks sent
- **`WEBHOOK_OUTGOING_RECEIVED_COUNT`** - Outgoing webhooks successfully delivered and acknowledged
- **`WEBHOOK_OUTGOING_NOT_RECEIVED_COUNT`** - Outgoing webhooks that failed delivery
- **`WEBHOOK_PAYMENT_NOT_FOUND`** - Webhooks referencing non-existent payments
- **`WEBHOOK_EVENT_TYPE_IDENTIFICATION_FAILURE_COUNT`** - Failures in identifying webhook event types
- **`WEBHOOK_FLOW_FAILED_BUT_ACKNOWLEDGED`** - Failed webhook flows that were still acknowledged

## Routing Configuration Metrics

These metrics monitor the dynamic routing configuration operations:

### Request Processing
- **`ROUTING_CREATE_REQUEST_RECEIVED`** - Routing configuration creation requests
- **`ROUTING_CREATE_SUCCESS_RESPONSE`** - Successful routing configuration creations
- **`ROUTING_MERCHANT_DICTIONARY_RETRIEVE`** - Merchant dictionary retrieval requests
- **`ROUTING_MERCHANT_DICTIONARY_RETRIEVE_SUCCESS_RESPONSE`** - Successful merchant dictionary retrievals

### Configuration Management
- **`ROUTING_LINK_CONFIG`** - Configuration linking operations
- **`ROUTING_LINK_CONFIG_SUCCESS_RESPONSE`** - Successful configuration linking
- **`ROUTING_RETRIEVE_CONFIG`** - Configuration retrieval requests
- **`ROUTING_RETRIEVE_CONFIG_SUCCESS_RESPONSE`** - Successful configuration retrievals
- **`ROUTING_RETRIEVE_DEFAULT_CONFIG`** - Default configuration retrievals
- **`ROUTING_RETRIEVE_DEFAULT_CONFIG_SUCCESS_RESPONSE`** - Successful default configuration retrievals
- **`ROUTING_RETRIEVE_LINK_CONFIG`** - Linked configuration retrievals
- **`ROUTING_RETRIEVE_LINK_CONFIG_SUCCESS_RESPONSE`** - Successful linked configuration retrievals

### Profile-Specific Operations
- **`ROUTING_UNLINK_CONFIG`** - Configuration unlinking operations
- **`ROUTING_UNLINK_CONFIG_SUCCESS_RESPONSE`** - Successful configuration unlinking
- **`ROUTING_UPDATE_CONFIG`** - Configuration update operations
- **`ROUTING_UPDATE_CONFIG_SUCCESS_RESPONSE`** - Successful configuration updates
- **`ROUTING_UPDATE_CONFIG_FOR_PROFILE`** - Profile-specific configuration updates
- **`ROUTING_UPDATE_CONFIG_FOR_PROFILE_SUCCESS_RESPONSE`** - Successful profile-specific updates
- **`ROUTING_RETRIEVE_CONFIG_FOR_PROFILE`** - Profile-specific configuration retrievals
- **`ROUTING_RETRIEVE_CONFIG_FOR_PROFILE_SUCCESS_RESPONSE`** - Successful profile-specific retrievals

### Dynamic Routing Strategy Metrics
- **`DYNAMIC_SUCCESS_BASED_ROUTING`** - Routing decisions based on success rates
- **`DYNAMIC_CONTRACT_BASED_ROUTING`** - Routing decisions based on contractual agreements

## Authentication Metrics

### Partial Authentication (Feature Flag)
Available when the `"partial-auth"` feature is enabled:
- **`PARTIAL_AUTH_FAILURE`** - Partial authentication failure events

### API Key Management
- **`API_KEY_REQUEST_INITIATED`** - API key request initiation events
- **`API_KEY_REQUEST_COMPLETED`** - API key request completion events

## Data Flow Architecture

The metrics system follows a centralized collection pattern where all operational events flow through the global meter. The typical data flow involves:

1. **Event Generation** - Router operations generate specific events (webhook receipt, configuration changes, etc.)
2. **Metric Increment** - Corresponding counters are incremented using the `counter_metric!` macro
3. **Central Collection** - All metrics flow through the `GLOBAL_METER` instance
4. **Aggregation** - Metrics are aggregated and can be queried by monitoring systems

```mermaid
graph TD
    A[Router Operations] --> B[Event Generation]
    B --> C{Event Type}
    
    C -->|Dispute Webhook| D[Dispute Metrics]
    C -->|Payout Webhook| E[Payout Metrics] 
    C -->|General Webhook| F[Webhook Metrics]
    C -->|Routing Config| G[Routing Metrics]
    C -->|Authentication| H[Auth Metrics]
    
    D --> I[GLOBAL_METER]
    E --> I
    F --> I
    G --> I
    H --> I
    
    I --> J[Monitoring Systems]
```

## Usage Pattern

All metrics in this module are defined using the `counter_metric!` macro, which automatically registers them with the global meter. This consistency ensures uniform metric handling across the entire router codebase and simplifies monitoring integration.

The metrics system provides critical observability into the router's operational health, enabling teams to monitor performance, identify bottlenecks, and quickly detect issues across all functional areas of the Hyperswitch router.