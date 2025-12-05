
# Router Core Mandate Management

The Router Core Mandate Management module provides comprehensive functionality for handling payment mandates, including their creation, retrieval, revocation, and updates. This module serves as a critical component in processing recurring payments and managing customer authorization for future transactions.

## Overview

Mandates in this system represent customer authorizations for recurring or future payments. The module implements the complete lifecycle management of these authorizations, from initial creation through various status updates and eventual revocation.

## Core Components

### Main Module (`mandate.rs`)

The primary entry point for mandate operations, providing high-level functions for mandate management:

- **`get_mandate`** - Retrieves a specific mandate by merchant ID and mandate ID
- **`revoke_mandate`** - Revokes an active mandate through connector integration
- **`update_connector_mandate_id`** - Updates connector-specific mandate references
- **`get_customer_mandates`** - Retrieves all mandates for a specific customer
- **`mandate_procedure`** - Core logic for mandate creation and status updates during payment processing
- **`retrieve_mandates_list`** - Retrieves mandates with filtering constraints

#### Key Data Flow

```mermaid
graph TD
    A[Payment Request] --> B{Mandate Exists?}
    B -->|Yes| C[Update Mandate Status]
    B -->|No| D[Create New Mandate]
    C --> E[Single Use: Mark as Revoked]
    C --> F[Multi Use: Update Captured Amount]
    D --> G[Store Mandate Reference]
    E --> H[Complete Payment]
    F --> H
    G --> H
```

### Helper Functions (`helpers.rs`)

Contains utility functions for mandate-related operations:

- **`get_profile_id_for_mandate`** - Retrieves profile ID associated with a mandate's original payment
- **`get_mandate_type`** - Determines mandate transaction type based on request parameters
- **`MandateGenericData`** - Struct containing comprehensive mandate metadata

### utilities (`utils.rs`)

Provides data construction utilities:

- **`construct_mandate_revoke_router_data`** - Builds router data structure for mandate revocation operations

## Mandate Lifecycle

### Status Transitions

Mandates transition through various states during their lifecycle:

1. **`Pending`** - Initial state when mandate is created
2. **`Active`** - Ready for use in recurring payments
3. **`Inactive`** - Temporarily disabled
4. **`Revoked`** - Permanently disabled (final state)

### Mandate Types

The system supports two primary mandate types:

- **`SingleUse`** - Automatically revoked after first successful capture
- **`MultiUse`** - Can be used for multiple transactions with amount tracking

## Key Functions

### Mandate Retrieval

```rust
pub async fn get_mandate(
    state: SessionState,
    platform: domain::Platform,
    req: mandates::MandateId,
) -> RouterResponse<mandates::MandateResponse>
```

Retrieves mandate details from storage by merchant ID and mandate ID. The function validates merchant access and transforms the stored data into a response format.

### Mandate Revocation

```rust
pub async fn revoke_mandate(
    state: SessionState,
    platform: domain::Platform,
    req: mandates::MandateId,
) -> RouterResponse<mandates::MandateRevokedResponse>
```

Initiates the revocation process by:
1. Validating mandate status (must be Active, Inactive, or Pending)
2. Retrieving merchant connector account details
3. Executing connector-specific revocation
4. Updating local mandate status to Revoked

### Mandate Procedure

```rust
pub async fn mandate_procedure<F, FData>(
    state: &SessionState,
    resp: &types::RouterData<F, FData, types::PaymentsResponseData>,
    customer_id: &Option<id_type::CustomerId>,
    pm_id: Option<String>,
    merchant_connector_id: Option<id_type::MerchantConnectorAccountId>,
    storage_scheme: MerchantStorageScheme,
    payment_id: &id_type::PaymentId,
) -> errors::RouterResult<Option<String>>
```

Handles mandate logic during payment processing:
- For existing mandates: updates status based on type (SingleUse → Revoked, MultiUse → Update captured amount)
- For new mandates: creates mandate records from payment response data

## Data Structures

### MandateBehaviour Trait

Defines the interface for data structures that can participate in mandate procedures:

```rust
pub trait MandateBehaviour {
    fn get_amount(&self) -> i64;
    fn get_setup_future_usage(&self) -> Option<diesel_models::enums::FutureUsage>;
    fn get_mandate_id(&self) -> Option<&payments::MandateIds>;
    fn set_mandate_id(&mut self, new_mandate_id: Option<payments::MandateIds>);
    fn get_payment_method_data(&self) -> domain::payments::PaymentMethodData;
    fn get_setup_mandate_details(&self) -> Option<&hyperswitch_domain_models::mandates::MandateData>;
    fn get_customer_acceptance(&self) -> Option<common_payments_types::CustomerAcceptance>;
}
```

### MandateGenericData

Comprehensive structure containing all relevant mandate metadata:

```rust
pub struct MandateGenericData {
    pub token: Option<String>,
    pub payment_method: Option<enums::PaymentMethod>,
    pub payment_method_type: Option<enums::PaymentMethodType>,
    pub mandate_data: Option<MandateData>,
    pub recurring_mandate_payment_data: Option<RecurringMandatePaymentData>,
    pub mandate_connector: Option<payments::MandateConnectorDetails>,
    pub payment_method_info: Option<domain::PaymentMethod>,
}
```

## Error Handling

The module uses structured error handling with `error_stack` for:
- Mandate not found scenarios
- Connector communication failures
- Validation errors
- Storage operation failures

## Integration Points

### Storage Layer

Interacts with the storage interface for:
- Mandate retrieval by ID or customer
- Mandate creation and updates
- Profile and payment intent lookups

### Connector Services

Integrates with payment connectors for:
- Mandate revocation requests
- Response transformation
- Error handling for connector-specific failures

### Metrics

Emits metrics for:
- Mandate counts by connector
- Subsequent mandate payments

## References

- [`hyperswitch/crates/router/src/core/mandate.rs`](hyperswitch/crates/router/src/core/mandate.rs) - Core mandate management functions
- [`hyperswitch/crates/router/src/core/mandate/helpers.rs`](hyperswitch/crates/router/src/core/mandate/helpers.rs) - Helper utilities and data structures
- [`hyperswitch/crates/router/src/core/mandate/utils.rs`](hyperswitch/crates/router/src/core/mandate/utils.rs) - Data construction utilities