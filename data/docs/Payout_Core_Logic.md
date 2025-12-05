
# Payout Core Logic

## Overview

The Payout Core Logic module implements the fundamental business operations for managing payouts within the Hyperswitch payment processing system. This module handles the complete lifecycle of payouts including creation, confirmation, retrieval, cancellation, and fulfillment through various payment connectors.

## Architecture

The module follows a layered architecture with clear separation of concerns:

```mermaid
graph TD
    A[API Layer] --> B[Payout Core]
    B --> C[Validator]
    B --> D[Helpers]
    B --> E[Access Token]
    B --> F[Transformers]
    B --> G[Retry Logic]
    B --> H[Storage Layer]
    
    C --> I[Business Rules]
    D --> J[Utility Functions]
    E --> K[Connector Authentication]
    F --> L[Data Transformation]
    G --> M[Retry Strategies]
```

## Key Components

### Core Data Structure

The `PayoutData` struct (found in `payouts.rs`) serves as the central data container throughout the payout lifecycle:

```rust
pub struct PayoutData {
    pub billing_address: Option<domain_models::address::Address>,
    pub business_profile: domain::Profile,
    pub customer_details: Option<domain::Customer>,
    pub merchant_connector_account: Option<payment_helpers::MerchantConnectorAccountType>,
    pub payouts: storage::Payouts,
    pub payout_attempt: storage::PayoutAttempt,
    pub payout_method_data: Option<payouts::PayoutMethodData>,
    pub profile_id: id_type::ProfileId,
    pub should_terminate: bool,
    pub payout_link: Option<PayoutLink>,
    pub current_locale: String,
    pub payment_method: Option<PaymentMethod>,
    pub connector_transfer_method_id: Option<String>,
    pub browser_info: Option<domain_models::router_request_types::BrowserInformation>,
}
```

### Core Operations

#### 1. Payout Creation (`payouts_create_core`)

The payout creation process involves:
- Request validation through `validator::validate_create_request`
- Database entry creation via `payout_create_db_entries`
- Optional immediate confirmation if requested
- Webhook triggering upon completion

Key validation checks include:
- Payout ID uniqueness against merchant
- Customer presence and validity
- Payment method authentication and token validation

#### 2. Payout Confirmation (`payouts_confirm_core`)

Handles the confirmation of previously created payouts:
- Status validation against terminal states
- Payout and attempt updates
- Link status updates for payout links
- Core payout processing initiation

#### 3. Payout Retrieval (`payouts_retrieve_core`)

Provides payout information retrieval with optional synchronization:
- Data reconstruction for existing payouts
- Forced synchronization via connector for active statuses
- Response formatting with localized messages

#### 4. Payout Cancellation (`payouts_cancel_core`)

Implements payout cancellation with two paths:
- **Local Cancellation**: For pre-initiated payouts
- **Connector Cancellation**: For active payouts requiring external notification

#### 5. Payout Fulfillment (`payouts_fulfill_core`)

Handles the actual funds transfer:
- Verification of fulfillment eligibility
- Connector interaction for fund disbursement
- Status updates and webhook triggers

### Supporting Components

#### Access Token Management (`access_token.rs`)

Manages connector authentication:
- Automatic token refresh
- Token caching and storage
- Graceful handling of authentication failures

Key function:
```rust
pub async fn create_access_token<F: Clone + 'static>(
    state: &SessionState,
    connector_data: &api_types::ConnectorData,
    platform: &domain::Platform,
    router_data: &mut types::PayoutsRouterData<F>,
    payout_type: Option<enums::PayoutType>,
) -> RouterResult<()>
```

#### Helper Functions (`helpers.rs`)

Provides utility functions for:
- Payout method data handling from vault/temporary storage
- Customer creation and retrieval
- Connector routing decisions
- Status validation and checks
- Billing address resolution
- Data encryption and storage

#### Retry Logic (`retry.rs`)

Implements intelligent retry mechanisms:
- Gateway Status Mapping (GSM) for decision making
- Multi-connector retries with fallback
- Configurable retry limits
- Rescue attempts for failed payouts

Key traits and functions:
```rust
pub trait GsmValidation {
    fn should_call_gsm(&self) -> bool;
}

pub async fn do_gsm_multiple_connector_actions(...)
pub async fn do_gsm_single_connector_actions(...)
```

#### Validation Layer (`validator.rs`)

Enforces business rules and data integrity:
- Request format validation
- Payout ID uniqueness
- Customer and payment method validation
- Payout link configuration checks
- Domain validation for secure access

## Data Flow

### Payout Processing Flow

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Validator
    participant PayoutCore
    participant Connector
    participant Storage
    participant Webhook

    Client->>API: Create Payout Request
    API->>Validator: Validate Request
    Validator->>Storage: Check Uniqueness
    Storage-->>Validator: Validation Result
    Validator-->>API: Validated Request
    API->>PayoutCore: Process Payout
    PayoutCore->>Storage: Create DB Entries
    PayoutCore->>Connector: Route Decision
    
    alt Confirm Immediately
        PayoutCore->>Connector: Create/Process Payout
        Connector-->>PayoutCore: Processing Result
    else Payout Link
        PayoutCore->>Storage: Create Link Entry
    end
    
    PayoutCore->>Storage: Update Status
    PayoutCore->>Webhook: Trigger Notification
    Webhook-->>Client: Payout Status Update
```

### Connector Interaction Pattern

The module uses a standardized pattern for connector interactions:

1. **Router Data Construction**: Build request with all necessary context
2. **Access Token Management**: Handle authentication if required
3. **Connector Execution**: Call appropriate connector endpoint
4. **Response Processing**: Transform and store connector response
5. **Status Update**: Update payout and attempt records
6. **Error Handling**: Map connector errors to standardized format

## Key Configuration

### GSM (Gateway Status Mapping)

The retry behavior is controlled by GSM configurations:
- Decision mapping based on error codes/messages
- Configurable retry limits per merchant
- Support for both single and multi-connector retries

### Routing Configuration

Supports multiple routing strategies:
- Straight-through routing with explicit connector specification
- Dynamic routing based on business rules
- Eligibility analysis with fallback options

## Testing

The module includes comprehensive test coverage in `tests/payouts.rs`, verifying:
- API endpoint accessibility
- Status code validation
- Response format compliance
- Error handling scenarios

## Reference Implementations

- Main payout orchestration: `hyperswitch/crates/router/src/core/payouts.rs`
- Access token management: `hyperswitch/crates/router/src/core/payouts/access_token.rs`
- Utility functions: `hyperswitch/crates/router/src/core/payouts/helpers.rs`
- Retry mechanisms: `hyperswitch/crates/router/src/core/payouts/retry.rs`
- Validation logic: `hyperswitch/crates/router/src/core/payouts/validator.rs`