
# Integration Tests (General)

This module contains comprehensive integration tests for the Hyperswitch router, focusing on core merchant operations and payment processing scenarios. The tests validate end-to-end workflows including merchant account creation, payment processing, and refund functionality through simulated client-server interactions.

## Overview

The integration tests are designed to validate the router's behavior in realistic scenarios by:
- Creating mock services that simulate the production environment
- Testing communication between different components and clients
- Verifying business logic through complete transaction workflows
- Ensuring proper error handling and validation

## Key Components

### Test Infrastructure

The tests utilize a mock service setup that simulates the production environment:

```rust
let server = Box::pin(mk_service()).await;
```

This creates an `AppState` with mock storage (`StorageImpl::Mock`) to simulate real-world SQL database interactions without requiring actual database connections.

### Client Types

The tests employ different client types to simulate various user roles:

- **AppClient::guest()**: Creates an initial guest client
- **admin_client**: Adminclient with privileges to create merchant accounts and configure connectors
- **user_client**: User client for payment operations using merchant API keys

### Test Data Types

The tests use strongly-typed identifiers and data structures:
- `MerchantId`: Type-safe merchant identification
- `ApiKey`: Authentication token for API access
- `PaymentId`: Unique payment identifier
- `Status`: Payment/refund status tracking

## Test Scenarios

### 1. Merchant Account Creation

This is a fundamental output-based test that validates merchant account creation:

```rust
let hlist_pat![merchant_id, _api_key]: HList![MerchantId, ApiKey] = admin_client
    .create_merchant_account(&server, expected.to_owned())
    .await;

assert_eq!(expected_merchant_id_type, *merchant_id);
```

**Flow**: Admin client creates merchant account → System generates unique merchant ID and API key → Test validates correct ID format

### 2. Partial Refund Scenario

Tests partial refund processing through complete payment lifecycle:

```rust
// Create payment and process partial refunds
let hlist_pat![payment_id]: HList![PaymentId] = 
    user_client.create_payment(&server, 100, 100).await;

let hlist_pat![status]: HList![Status] = 
    user_client.create_refund(&server, &payment_id, 50).await;
assert_eq!(&*status, "pending");
```

**Workflow**:
1. Create merchant account and obtain API key
2. Configure Stripe connector with authentication
3. Create payment for $100 USD
4. Process $50 refund (succeeds, status: pending)
5. Process second $50 refund (succeeds, status: pending)

### 3. Excess Refund Handling

Validates error handling when refund amount exceeds available balance:

```rust
let message: serde_json::Value = user_client.create_refund(&server, &payment_id, 100).await;
assert_eq!(
    message.get("error").unwrap().get("message").unwrap(),
    "The refund amount exceeds the amount captured."
);
```

**Workflow**:
1. Create payment for $100
2. Process $50 refund (succeeds)
3. Attempt $100 refund (fails with appropriate error message)

## Data Flow

```mermaid
sequenceDiagram
    participant Admin
    participant Server
    participant Stripe
    participant User
    
    Admin->>Server: Create merchant account
    Server-->>Admin: merchant_id + api_key
    Admin->>Server: Create Stripe connector
    Server-->>Admin: Connector configured
    
    User->>Server: Create payment ($100)
    Server->>Stripe: Process payment
    Stripe-->>Server: Payment confirmation
    Server-->>User: payment_id
    
    User->>Server: Create refund ($50)
    Server->>Stripe: Process refund
    Stripe-->>Server: Refund confirmation
    Server-->>User: Refund status (pending)
    
    User->>Server: Create excess refund ($100)
    Server-->>User: Error message
```

## Testing Architecture

The tests follow a communication-based testing pattern with three phases:

1. **Setup**: Create mock objects and specify return values
2. **Execution**: Run code under test with mock objects
3. **Assertion**: Verify mocks were called with expected arguments

This approach ensures that integration tests validate not just individual components, but the complete interaction between different parts of the system.

## Error Handling

The tests specifically validate business logic enforcement, such as:
- Preventing refunds that exceed the original payment amount
- Proper error message formatting and delivery
- Status tracking through payment/refund lifecycle

## References

- [integration_demo.rs](hyperswitch/crates/router/tests/integration_demo.rs) - Complete test implementation with all scenarios and utilities