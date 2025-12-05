
# Connector Integrations (Testing)

## Overview

The Connector Integrations module provides comprehensive test coverage for various payment gateway connectors integrated with Hyperswitch. This testing suite ensures that each connector properly handles authorization, capture, refund, void, and synchronization operations for different payment methods including cards, wallets, and bank transfers.

## Architecture

The testing framework is structured into two main categories:

1. **Router Tests** (`hyperswitch/crates/router/tests/connectors/`): Unit tests focusing on API-level integration with connectors using predefined test data and mock scenarios
2. **UI Tests** (`hyperswitch/crates/test_utils/tests/connectors/`): End-to-end browser automation tests using Selenium to simulate real user interactions

### Test Framework Components

```mermaid
graph TD
    A[Connector Test Suite] --> B[Router Tests]
    A --> C[UI Tests]
    
    B --> D[Payment Authorization]
    B --> E[Payment Capture]
    B --> F[Refunds & Voids]
    B --> G[Synchronization]
    
    C --> H[3DS Flows]
    C --> I[Wallet Payments]
    C --> J[Webhook Verification]
    
    D --> K[Manual Capture]
    D --> L[Auto Capture]
    
    G --> M[Payment Sync]
    G --> N[Refund Sync]
```

## Key Components

### 1. Connector Test Structure

Each connector test follows a standardized pattern implementing the `Connector` trait:

```rust
impl utils::Connector for AdyenTest {
    fn get_data(&self) -> types::api::ConnectorData {
        // Returns connector-specific configuration
    }
    
    fn get_auth_token(&self) -> types::ConnectorAuthType {
        // Provides authentication credentials
    }
    
    fn get_name(&self) -> String {
        // Returns connector identifier
    }
}
```

### 2. Test Categories Covered

#### Payment Flow Tests
- **Authorization-only**: Tests manual capture authorization
- **Capture**: Tests both full and partial captures
- **Auto-capture**: Tests immediate capture on authorization
- **Void/Cancel**: Tests payment cancellation before capture
- **Refund**: Tests full and partial refunds after capture

#### Payment Method Tests
- **Credit/Debit Cards**: Various card networks and scenarios
- **Digital Wallets**: Google Pay, PayPal, Apple Pay, etc.
- **Bank Transfers**: SEPA, ACH, BACS, and other direct debit methods
- **Alternative Methods**: Klarna, Afterpay, local payment methods

#### Error Handling Tests
- Invalid card details (number, CVC, expiry)
- Capture attempts on invalid payments
- Refund amounts exceeding original payment
- Duplicate refunds

### 3. UI Test Implementation

UI tests use Selenium WebDriver to simulate real user journeys:

```rust
async fn should_make_3ds_payment_success(web_driver: WebDriver) -> Result<(), WebDriverError> {
    let conn = AdyenSeleniumTest {};
    conn.make_redirection_payment(
        web_driver,
        vec![
            Event::Trigger(Trigger::Goto(checkout_url)),
            Event::Trigger(Trigger::Click(By::Id("submit-btn"))),
            Event::Trigger(Trigger::SwitchFrame(By::Name("3ds-iframe"))),
            Event::Assert(Assert::IsPresent("success"))
        ],
    ).await?;
    Ok(())
}
```

## Supported Connectors

The test suite covers over 100 payment connectors including:

### Major Global Gateways
- **Adyen**: Comprehensive 3DS, wallet, and alternative payment testing
- **Stripe**: Card payments, 3DS, and SEPA testing
- **PayPal**: Express checkout and wallet integration
- **Braintree**: 3DS and PayPal integration

### Regional Processors
- **Europe**: Worldpay, Mollie, Adyen UK
- **North America**: Authorize.net, Fiserv, Chase
- **Asia-Pacific**: Alipay, WeChat Pay, Payment Asia
- **Latin America**: EBANX, dLocal, GlobalPay

### Specialized Providers
- **Buy Now Pay Later**: Klarna, Afterpay, Affirm
- **Crypto Wallets**: Coinbase, BitPay, CoinGate
- **Bank Transfers**: SEPA, ACH, BACS, Faster Payments

## Test Data Configuration

### Payment Method Data
Tests use predefined card numbers and payment details for each scenario:

```rust
fn get_payment_authorize_data(
    card_number: &str,
    card_exp_month: &str,
    card_exp_year: &str,
    card_cvc: &str,
    capture_method: enums::CaptureMethod,
) -> Option<types::PaymentsAuthorizeData>
```

### Authentication Credentials
Connector-specific authentication is loaded securely:

```rust
fn get_auth_token(&self) -> types::ConnectorAuthType {
    utils::to_connector_auth_type(
        connector_auth::ConnectorAuthentication::new()
            .adyen_uk
            .expect("Missing connector authentication configuration")
            .into(),
    )
}
```

## Running Tests

### Router Tests
```bash
# Run specific connector tests
cargo test -p router --test connectors::adyen

# Run all connector tests
cargo test -p router --test connectors
```

### UI Tests
```bash
# Run Selenium-based UI tests
cargo test -p test_utils --test adyen_uk_ui

# Run webhook tests
cargo test -p test_utils --test adyen_uk_wh_ui
```

## Test Categories by File Type

### Router Tests (`*.rs`)
- Payment authorization flows
- Capture and refund operations
- Error scenarios validation
- Synchronization verification

### UI Tests (`*_ui.rs`)
- End-to-end payment flows
- 3DS authentication handling
- Wallet payment methods
- Alternative payment methods

### Webhook Tests (`*_wh_ui.rs`)
- Webhook event verification
- Asynchrouns payment updates
- Settlement status synchronization

## Key Test Patterns

### Positive Test Cases
Validates expected happy path behavior for all standard operations.

### Negative Test Cases
Ensures proper error handling for:
- Invalid payment details
- Network failures
- Connector-specific error codes
- Boundary conditions

### Edge Cases
Tests uncommon but important scenarios:
- Zero-value transactions
- Maximum amount limits
- Cross-border payments
- Currency conversions

## Test Environment Configuration

Tests use a controlled environment with:
- Defined test card numbers for each network
- Mocked connector responses for deterministic testing
- Configurable timeouts and retry logic
- Isolated test data per connector

## Continuous Integration

The test suite is integrated into CI/CD pipelines to:
- Validate new connector implementations
- Ensure backward compatibility
- Monitor connector API changes
- Maintain test coverage requirements

## References

- [Adyen Router Tests](hyperswitch/crates/router/tests/connectors/adyen.rs) - Example connector implementation
- [Adyen UI Tests](hyperswitch/crates/test_utils/tests/connectors/adyen_uk_ui.rs) - Selenium-based testing
- [Adyen Webhook Tests](hyperswitch/crates/test_utils/tests/connectors/adyen_uk_wh_ui.rs) - Webhook verification
- [DummyConnector Tests](hyperswitch/crates/router/tests/connectors/dummyconnector.rs) - Base test patterns