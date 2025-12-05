
# Connector Configurations

The Connector Configurations module provides comprehensive data structures and utilities for managing payment connector-specific configurations, payloads, and transformations within the HyperSwitch payment processing system. This module serves as the central repository for defining how various payment connectors integrate with the platform, including their authentication methods, supported payment methods, and metadata requirements.

## Overview

This module is organized into several key components that work together to provide a flexible and extensible framework for connector configuration:

- **Common Configuration Structures**: Shared data types used across different connectors
- **Connector-specific Configurations**: TOML-based configuration definitions for each supported connector
- **Response Transformers**: Utilities for converting between different data representation formats
- **Authentication Providers**: Various authentication mechanisms supported by different connectors

## Core Components

### Configuration Structures

The module defines several key configuration structures that form the foundation of connector integration:

#### Account and Authentication Configuration

```rust
pub enum ConnectorAuthType {
    HeaderKey { api_key: String },
    BodyKey { api_key: String, key1: String },
    SignatureKey { api_key: String, key1: String, api_secret: String },
    MultiAuthKey { api_key: String, key1: String, api_secret: String, key2: String },
    CurrencyAuthKey { auth_key_map: HashMap<String, CurrencyAuthValue> },
    CertificateAuth { certificate: String, private_key: String },
    NoKey,
}
```

This enum supports various authentication methods required by different payment connectors, from simple API key authentication to complex multi-factor authentication and certificate-based security.

#### Payment Method Configuration

```rust
pub struct Provider {
    pub payment_method_type: api_models::enums::PaymentMethodType,
    pub accepted_currencies: Option<api_models::admin::AcceptedCurrencies>,
    pub accepted_countries: Option<api_models::admin::AcceptedCountries>,
    pub payment_experience: Option<api_models::enums::PaymentExperience>,
}
```

The `Provider` structure defines how different payment methods are configured, including which currencies and countries are supported, and what payment experience (redirect, SDK invocation, etc.) should be used.

#### Digital Wallet Configurations

The module provides specialized structures for popular digital payment methods:

**Apple Pay Configuration:**
```rust
pub enum ApplePayData {
    ApplePay(payments::ApplePayMetadata),
    ApplePayCombined(payments::ApplePayCombinedMetadata),
    Zen(ZenApplePay),
}
```

**Google Pay Configuration:**
```rust
pub enum GooglePayData {
    Standard(GpayDashboardPayLoad),
    Zen(ZenGooglePay),
}
```

### Connector Registry

The `ConnectorConfig` struct serves as a comprehensive registry for all supported connectors, with each connector having its own specific configuration:

```rust
pub struct ConnectorConfig {
    pub adyen: Option<ConnectorTomlConfig>,
    pub stripe: Option<ConnectorTomlConfig>,
    pub paypal: Option<ConnectorTomlConfig>,
    // ... and many more connectors
}
```

This structure provides access to configuration data for over 100 different payment connectors, including traditional payment processors, digital wallets, buy-now-pay-later services, and emerging payment methods.

## Data Flow and Architecture

```mermaid
graph TD
    A[Connector Request] --> B[ConnectorConfig::get_connector_config]
    B --> C[TOML Configuration Loading]
    C --> D[ConnectorTomlConfig]
    D --> E[Authentication & Metadata Extraction]
    E --> F[Payment Method Processing]
    F --> G[Response Transformation]
    G --> H[API Response]
    
    subgraph "Configuration Sources"
        I[development.toml]
        J[sandbox.toml]
        K[production.toml]
    end
    
    C --> I
    C --> J
    C --> K
```

The configuration system follows a clear architectural pattern:

1. **Configuration Loading**: Based on the runtime environment (development, sandbox, production), the appropriate TOML configuration file is loaded
2. ** Connector Resolution**: The system retrieves the specific connector configuration using the connector type
3. **Authentication Handling**: The appropriate authentication method is extracted and applied
4. **Payment Method Validation**: Supported payment methods and their configurations are validated
5. **Response Transformation**: The configuration data is transformed into the appropriate API response format

## Key Features

### Environment-based Configuration

The system automatically selects configuration files based on compile-time features:

- `development.toml`: For local development and testing
- `sandbox.toml`: For sandbox/staging environments
- `production.toml`: For production deployments

### Payment Method Categorization

Connectors are organized by the payment methods they support:

- **Card Payments**: Credit and debit cards with network-specific configurations
- **Digital Wallets**: Apple Pay, Google Pay, PayPal, and other wallet providers
- **Bank Transfers**: Direct bank transfers and ACH payments
- **Buy Now Pay Later**: Klarna, Affirm, and similar services
- **Alternative Payments**: Cryptocurrency, vouchers, gift cards, and regional payment methods

### Metadata Management

The module provides extensive metadata configuration options for merchants:

```rust
pub struct ApiModelMetaData {
    pub merchant_config_currency: Option<Currency>,
    pub merchant_account_id: Option<String>,
    pub merchant_name: Option<String>,
    pub three_ds_requestor_name: Option<String>,
    pub klarna_region: Option<KlarnaEndpoint>,
    // ... many more metadata fields
}
```

### Transformation Utilities

The `transformer` module provides utilities for converting between different data representations:

- **Dashboard to API Integration**: Transforms dashboard-compatible payloads to API integration payloads
- **Payment Experience Determination**: Automatically determines the appropriate payment experience based on connector and payment method combinations
- **Card Network Handling**: Specialized transformation logic for card-based payments with network-specific configurations

## Usage Examples

### Retrieving Connector Configuration

```rust
// Get configuration for a specific connector
let config = ConnectorConfig::get_connector_config(Connector::Stripe)?;

// Get payout connector configuration
let payout_config = ConnectorConfig::get_payout_connector_config(
    PayoutConnectors::Adyen
)?;
```

### Transforming Payment Methods

```rust
// Transform dashboard request to API integration payload
let api_payload = DashboardRequestPayload::create_connector_request(
    dashboard_request,
    existing_api_response
);
```

## Configuration Structure

Each connector's configuration (`ConnectorTomlConfig`) includes:

- **Authentication**: How to authenticate with the connector
- **Metadata**: Required and optional metadata fields
- **Payment Methods**: Supported payment methods with their configurations
- **Webhook Details**: Webhook configuration for receiving notifications
- **Wallet Details**: Specific configurations for digital wallets
- **Additional Merchant Data**: Extra data required for specific payment flows

This comprehensive configuration system ensures that HyperSwitch can seamlessly integrate with a wide variety of payment processors while maintaining consistent interfaces and handling the unique requirements of each connector.

## References

- [lib.rs](hyperswitch/crates/connector_configs/src/lib.rs) - Main module entry point
- [common_config.rs](hyperswitch/crates/connector_configs/src/common_config.rs) - Common configuration structures and payloads
- [connector.rs](hyperswitch/crates/connector_configs/src/connector.rs) - Connector-specific configurations and TOML loading
- [response_modifier.rs](hyperswitch/crates/connector_configs/src/response_modifier.rs) - Response transformation utilities
- [transformer.rs](hyperswitch/crates/connector_configs/src/transformer.rs) - Data transformation logic for payment methods