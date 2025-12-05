
# Core Utilities and Helpers

The Core Utilities and Helpers module provides essential utility functions and helper modules that support common operations across the Hyperswitch router. This module serves as the foundation for ID generation, data validation, response construction, and various transformation tasks required throughout the payment processing system.

## Overview

This module contains utility functions for:
- Router data construction for various payment flows
- ID generation and validation
- Refund processing and validation
- Bank account validation
- Dispute handling
- Profile-based filtering and authentication

## Key Components

### Router Data Construction

The module provides multiple constructors for creating router data structures used across different payment flows:

#### Refunds Router Data
```rust
pub async fn construct_refund_router_data<'a, F>(
    state: &'a SessionState,
    connector_enum: Connector,
    platform: &domain::Platform,
    payment_intent: &'a storage::PaymentIntent,
    payment_attempt: &storage::PaymentAttempt,
    refund: &'a diesel_refund::Refund,
    merchant_connector_account: &domain::MerchantConnectorAccountTypeDetails,
) -> RouterResult<types::RefundsRouterData<F>>
```
- Constructs router data for refund operations
- Handles both v1 and v2 API versions
- Includes webhook URL generation and connector metadata
- Manages Braintree-specific metadata for merchant accounts

#### Payouts Router Data
```rust
pub async fn construct_payout_router_data<'a, F>(
    state: &SessionState,
    connector_data: &api::ConnectorData,
    platform: &domain::Platform,
    payout_data: &mut PayoutData,
) -> RouterResult<types::PayoutsRouterData<F>>
```
- Creates router data for payout processing
- Handles vendor-specific details (e.g., Stripe)
- Manages connector transfer method creation

#### Dispute Router Data
Multiple functions for dispute-related operations:
- `construct_accept_dispute_router_data`
- `construct_submit_evidence_router_data`
- `construct_defend_dispute_router_data`
- `construct_dispute_sync_router_data`

### ID Generation and Validation

```rust
pub fn get_or_generate_id(
    key: &str,
    provided_id: &Option<String>,
    prefix: &str,
) -> Result<String, errors::ApiErrorResponse>

pub fn validate_id(id: String, key: &str) -> Result<String, errors::ApiErrorResponse>
```
- Generates IDs when not provided
- Validates ID length constraints (max 64 characters)
- Ensures consistent ID formatting across the system

### Profile Management

```rust
pub trait GetProfileId {
    fn get_profile_id(&self) -> Option<&common_utils::id_type::ProfileId>;
}
```
- Trait implemented by various entities to extract profile IDs
- Used for authentication and filtering operations

#### Profile Filtering
```rust
pub fn filter_objects_based_on_profile_id_list<T: GetProfileId, U>(
    profile_id_list_auth_layer: Option<Vec<common_utils::id_type::ProfileId>>,
    object_list: U,
) -> U
```
- Filters collections of objects based on authorized profile IDs
- Supports authorization at the profile level

#### Profile Validation
```rust
pub async fn validate_and_get_business_profile(
    db: &dyn StorageInterface,
    merchant_key_store: &domain::MerchantKeyStore,
    profile_id: Option<&common_utils::id_type::ProfileId>,
    merchant_id: &common_utils::id_type::MerchantId,
) -> RouterResult<Option<domain::Profile>>
```
- Validates profile existence and ownership
- Fetches business profile data from storage

### Bank Account Validation

Comprehensive validation for different bank account types:

```rust
pub fn validate_bank_account_data(data: &types::MerchantAccountData) -> RouterResult<()>
```

#### IBAN Validation
```rust
fn validate_iban(iban: &Secret<String>) -> RouterResult<()>
```
- Validates IBAN length (15-34 characters)
- Performs MOD-97 checksum validation
- Ensures alphanumeric format

#### UK Account Validation
```rust
fn validate_uk_account(
    account_number: &Secret<String>,
    sort_code: &Secret<String>,
) -> RouterResult<()>
```
- Validates BACS and FasterPayments account formats
- Checks account number length (max 10 digits)
- Validates sort code format (6 digits)

#### Swedish Payment Systems
```rust
fn validate_bankgiro_number(number: &Secret<String>) -> RouterResult<()>
fn validate_plusgiro_number(number: &Secret<String>) -> RouterResult<()>
```
- Validates Bankgiro (7-10 digits) and Plusgiro (2-10 digits) formats

### Refund Processing

#### Split Refunds
```rust
pub fn get_split_refunds(
    split_refund_input: refunds_transformers::SplitRefundInput,
) -> RouterResult<Option<router_request_types::SplitRefundsRequest>>
```
- Handles split refunds for multiple connectors (Stripe, Adyen, Xendit)
- Validates charge types and refund amounts
- Manages platform fee and transfer reversals

### HTML Response Generation

For payment flows requiring browser redirection:

```rust
pub fn get_html_redirect_response_popup(
    return_url_with_query_params: String,
) -> RouterResult<String>
```
- Generates HTML redirects with JavaScript
- Handles both iframe and standalone contexts
- Includes fallback mechanisms for redirect failures

### Dispute Workflow Validation

```rust
pub fn validate_dispute_stage(
    prev_dispute_stage: DisputeStage,
    dispute_stage: DisputeStage,
) -> bool

pub fn validate_dispute_status(
    prev_dispute_status: DisputeStatus,
    dispute_status: DisputeStatus,
) -> bool
```
- Enforces linear dispute stage progression
- Validates dispute status transitions
- Prevents invalid state changes

### Auxiliary Utilities

#### Connector Label Generation
```rust
pub fn get_connector_label(
    business_country: Option<api_models::enums::CountryAlpha2>,
    business_label: Option<&String>,
    business_sub_label: Option<&String>,
    connector_name: &str,
) -> Option<String>
```
- Creates standardized connector labels
- Format: `{connector_name}_{country}_{label}[_{sub_label}]`

#### Tax Calculation Router Data
```rust
pub async fn construct_payments_dynamic_tax_calculation_router_data<F: Clone>(
    state: &SessionState,
    platform: &domain::Platform,
    payment_data: &mut PaymentData<F>,
    merchant_connector_account: &MerchantConnectorAccount,
) -> RouterResult<types::PaymentsTaxCalculationRouterData>
```
- Constructs router data for dynamic tax calculations
- Handles order details and shipping information

## Data Flow

```mermaid
graph TD
    A[Request] --> B[Validation]
    B --> C[ID Generation/Validation]
    C --> D[Profile Management]
    D --> E[Router Data Construction]
    E --> F[Connector Processing]
    F --> G[Response Generation]
    
    subgraph "Utility Functions"
        H[Bank Validation]
        I[Dispute Validation]
        J[Refund Processing]
        K[HTML Response]
    end
    
    E --> H
    E --> I
    E --> J
    G --> K
```

## Error Handling

The utilities define specific error types for different validation scenarios:

- `RefundValidationError` - For refund-specific validation errors
- `LengthStringError` - For string length constraint violations
- Standard `ApiErrorResponse` mapping for validation failures

## References

- Core utilities implementation: [hyperswitch/crates/router/src/core/utils.rs](hyperswitch/crates/router/src/core/utils.rs)
- Refund transformers: [hyperswitch/crates/router/src/core/utils/refunds_transformers.rs](hyperswitch/crates/router/src/core/utils/refunds_transformers.rs)
- Refund validators: [hyperswitch/crates/router/src/core/utils/refunds_validator.rs](hyperswitch/crates/router/src/core/utils/refunds_validator.rs)
- Common type definitions: [hyperswitch/crates/common_utils/src/types.rs](hyperswitch/crates/common_utils/src/types.rs)