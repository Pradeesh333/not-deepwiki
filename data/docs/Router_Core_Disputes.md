
# Router Core Disputes

The Router Core Disputes module provides comprehensive dispute management functionality within the Hyperswitch payment processing system. It handles the complete lifecycle of disputes from retrieval and acceptance to evidence submission and synchronization with external connectors.

## Overview

This module serves as the central hub for dispute-related operations, abstracting the complexity of interacting with various payment connectors while providing a unified interface for dispute management. It orchestrates the flow of dispute data between the application layer, storage layer, and external payment connectors.

## Core Components

### Main Dispute Operations

The primary dispute handling functionality is implemented in `disputes.rs` with the following key operations:

#### Dispute Retrieval
- **Single Dispute**: `retrieve_dispute()` fetches individual disputes with optional force synchronization
- **List Disputes**: `retrieve_disputes_list()` retrieves multiple disputes based on filtering constraints
- **Dispute Evidence**: `retrieve_dispute_evidence()` gets all evidence associated with a dispute

#### Dispute Actions
- **Accept Dispute**: `accept_dispute()` processes dispute acceptance through the appropriate connector
- **Submit Evidence**: `submit_evidence()` handles evidence submission with optional defend dispute workflow
- **Attach Evidence**: `attach_evidence()` manages file attachments to dispute records
- **Delete Evidence**: `delete_evidence()` removes evidence files from dispute records

#### Dispute Synchronization
- **Connector Sync**: `connector_sync_disputes()` synchronizes disputes from external connectors
- **Fetch from Connector**: `fetch_disputes_from_connector()` retrieves dispute data from connector APIs
- **Update Dispute Data**: `update_dispute_data()` updates local dispute records with sync data

### Evidence Management

The evidence system is supported by the transformers module in `transformers.rs`:

#### Evidence Types Supported
- Cancellation Policy
- Customer Communication
- Customer Signature
- Receipt
- Refund Policy
- Service Documentation
- Shipping Documentation
- Invoice (Distinct Transactions)
- Recurring Transaction Agreement
- Uncategorized Files

#### Evidence Operations
- `get_evidence_request_data()` transforms API requests into internal data structures
- `update_dispute_evidence()` modifies evidence records with new file attachments
- `get_dispute_evidence_vec()` retrieves all evidence for a dispute
- `delete_evidence_file()` removes specific evidence types

## Data Flow Architecture

```mermaid
graph TD
    A[API Request] --> B[Core Dispute Handler]
    B --> C{Operation Type}
    
    C -->|Retrieve| D[Fetch from Storage]
    C -->|Action| E[Validate State]
    C -->|Evidence| F[File Processing]
    C -->|Sync| G[Connector Integration]
    
    D --> H[Response Transformation]
    E --> I[Connector Communication]
    F --> J[Storage Update]
    G --> K[Process Tracker]
    
    I --> L[Update Dispute Status]
    J --> M[Evidence Record Update]
    K --> N[Async Workflow]
    
    L --> O[Webhook Trigger]
    M --> O
    N --> O
    H --> P[API Response]
    O --> P
```

## Key Features

### Conditional Processing Logic

The module implements sophisticated validation logic for dispute operations:

```rust
// Dispute acceptance validation
fn should_proceed_with_accept_dispute(stage, status) -> bool {
    // Only proceed when dispute is in appropriate stage and status
}

// Evidence submission validation
fn should_proceed_with_submit_evidence(stage, status) -> bool {
    // Validates if evidence can be submitted based on dispute state
}

// Sync decision logic
fn should_call_connector_for_dispute_sync(force_sync, status) -> bool {
    // Determines when to sync with connector based on parameters
}
```

### File Management Integration

The evidence system integrates tightly with the file management module:

1. **File Retrieval**: Uses file IDs to fetch actual file content and metadata
2. **Provider Mapping**: Maps internal file IDs to provider-specific file identifiers
3. **Type Validation**: Ensures evidence types match available file formats
4. **Storage Updates**: Maintains file-dispute relationships in storage

### Connector Abstraction

The module provides a unified interface for dispute operations across different payment connectors:

- **Dynamic Integration**: Selects appropriate connector integrations at runtime
- **Error Standardization**: Normalizes connector-specific errors into standard responses
- **Feature Detection**: Handles connectors with varying capabilities (e.g., separate defend dispute calls)

### Workflow Integration

Dispute operations are integrated with the workflow system:

1. **Process Tracker Integration**: Adds asynchronous tasks for dispute processing
2. **Webhook Generation**: Creates events and triggers webhooks for dispute status changes
3. **Metric Tracking**: Records metrics for dispute operations and failures
4. **Scheduling**: Supports scheduled dispute synchronization tasks

## Configuration Features

### Filtering and Aggregation

- **Dispute Filters**: Provides comprehensive filtering options for dispute lists
- **Aggregation Support**: Offers dispute status aggregation metrics
- **Time Range Queries**: Supports time-based filtering for dispute operations

### Feature Flags

The module supports version-specific features:
- `v1` feature: Full dispute management functionality
- `v2` feature: Placeholder for future dispute API versions

## Error Handling

The module implements comprehensive error handling strategies:

1. **Validation Errors**: Pre-operation validation with descriptive error messages
2. **Storage Errors**: Graceful handling of database operation failures
3. **Connector Errors**: Standardized error responses for external API failures
4. **File Operation Errors**: Specific handling for file-related operations

## References

- Main implementation: `hyperswitch/crates/router/src/core/disputes.rs`
- Evidence transformers: `hyperswitch/crates/router/src/core/disputes/transformers.rs`