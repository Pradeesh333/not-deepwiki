
# Common Enums Module Documentation

## Overview

The Common Enums module provides a comprehensive collection of shared enumerations used across the Hyperswitch platform. These enums define standardized values for various entities, states, and configurations, ensuring consistent behavior and communication throughout the payment processing system.

## Architecture

The module is organized into several logical categories:

```mermaid
graph TD
    A[Common Enums] --> B[Core Enums]
    A --> C[Payment Enums]
    A --> D[Account Enums]
    A --> E[UI Enums]
    
    B --> B1[AttemptStatus]
    B --> B2[IntentStatus]
    B --> B3[Currency]
    B --> B4[ErrorTypes]
    
    C --> C1[PaymentMethodType]
    C --> C2[PaymentMethod]
    C --> C3[AuthenticationType]
    C --> C4[CaptureMethod]
    
    D --> D1[MerchantAccountType]
    D --> D2[OrganizationType]
    D --> D3[ProductType]
    
    E --> E1[ElementPosition]
    E --> E2[ElementSize]
    E --> E3[PaymentLinkLayouts]
```

## Core Enumerations

### Payment Status Enums

#### AttemptStatus
Defines the various states a payment attempt can go through during processing:

```rust
pub enum AttemptStatus {
    Started,
    AuthenticationFailed,
    RouterDeclined,
    AuthenticationPending,
    AuthenticationSuccessful,
    Authorized,
    AuthorizationFailed,
    Charged,
    Authorizing,
    CodInitiated,
    Voided,
    // ... and more
}
```

Key methods:
- `is_terminal_status()`: Determines if the status is final
- `is_success()`: Checks if the attempt was successful

#### IntentStatus
Represents the overall status of a payment intent:

```rust
pub enum IntentStatus {
    Succeeded,
    Failed,
    Cancelled,
    Processing,
    RequiresCustomerAction,
    RequiresMerchantAction,
    RequiresPaymentMethod,
    RequiresConfirmation,
    RequiresCapture,
    // ... and more
}
```

#### Currency
Comprehensive enum for all supported ISO 4217 currencies:

```rust
pub enum Currency {
    AED, AFN, ALL, AMD, ANG, AOA, ARS, AUD, AWG, AZN,
    // ... all 160+ currencies
    USD, // default
    // ...
}
```

Key methods:
- `to_currency_base_unit()`: Converts amounts to base denomination
- `is_zero_decimal_currency()`: Checks for zero-decimal currencies
- `number_of_digits_after_decimal_point()`: Returns decimal precision

### Payment Method Enums

#### PaymentMethodType
Specifies the exact payment method type:

```rust
pub enum PaymentMethodType {
    Ach, Affirm, AfterpayClearpay, Alfamart, AliPay,
    ApplePay, Atome, Bacs, BancontactCard, Becs,
    // ... 100+ payment methods
}
```

#### PaymentMethod
High-level categorization of payment methods:

```rust
pub enum PaymentMethod {
    Card,
    CardRedirect,
    PayLater,
    Wallet,
    BankRedirect,
    BankTransfer,
    Crypto,
    // ... and more
}
```

### Authentication & Security

#### AuthenticationType
Defines cardholder authentication methods:

```rust
pub enum AuthenticationType {
    ThreeDs,    // 3D Secure authentication
    NoThreeDs,  // Default - no 3DS
}
```

#### ScaExemptionType
Available SCA (Strong Customer Authentication) exemptions:

```rust
pub enum ScaExemptionType {
    LowValue,              // Default
    TransactionRiskAnalysis,
}
```

## Payment Processing Enums

### Capture & Authorization

#### CaptureMethod
Specifies how payments are captured:

```rust
pub enum CaptureMethod {
    Automatic,      // Default - immediate capture
    Manual,         // Separate capture required
    ManualMultiple, // Multiple partial captures
    Scheduled,      // Scheduled capture
    SequentialAutomatic,
}
```

#### RefundStatus
Tracks refund processing states:

```rust
pub enum RefundStatus {
    Success,
    Failure,
    ManualReview,
    Pending,     // Default
    TransactionFailure,
}
```

### Payouts

#### PayoutStatus
Manages payout lifecycle:

```rust
pub enum PayoutStatus {
    Success,
    Failed,
    Cancelled,
    Initiated,
    Expired,
    Reversed,
    Pending,
    Ineligible,
    RequiresCreation,     // Default
    RequiresConfirmation,
    RequiresPayoutMethodData,
}
```

#### PayoutType
Defines payout destinations:

```rust
pub enum PayoutType {
    Card,        // Default
    Bank,
    Wallet,
    BankRedirect,
}
```

## Account Management Enums

### Merchant Accounts

#### MerchantAccountType
Types of merchant accounts:

```rust
pub enum MerchantAccountType {
    Standard,    // Default
    Platform,
    Connected,
}
```

#### OrganizationType
Organization structures:

```rust
pub enum OrganizationType {
    Standard,    // Default
    Platform,
}
```

### Product Types

#### MerchantProductType
Available merchant products:

```rust
pub enum MerchantProductType {
    Orchestration,        // Default
    Vault,
    Recon,
    Recovery,
    CostObservability,
    DynamicRouting,
}
```

#### ProductType
Physical/digital product categorization:

```rust
pub enum ProductType {
    Physical,    // Default
    Digital,
    Travel,
    Ride,
    Event,
    Accommodation,
}
```

## UI Configuration Enums

### Element Positioning

#### ElementPosition
Defines UI element placement:

```rust
pub enum ElementPosition {
    Left,
    TopLeft,     // Default
    Top,
    TopRight,
    Right,
    BottomRight,
    Bottom,
    BottomLeft,
    Center,
}
```

#### ElementSize
Flexible sizing system:

```rust
pub enum ElementSize {
    Variants(SizeVariants),  // Cover, Contain
    Percentage(u32),         // e.g., 50%
    Pixels(u32),            // e.g., 48px
}
```

### Payment Link UI

#### PaymentLinkDetailsLayout
Layout options for payment links:

```rust
pub enum PaymentLinkDetailsLayout {
    Layout1,    // Default
    Layout2,
}
```

#### PaymentLinkSdkLabelType
SDK label display options:

```rust
pub enum PaymentLinkSdkLabelType {
    Above,      // Default
    Floating,
    Never,
}
```

## Utility Enums

### Error Handling

#### ApplicationError
Top-level application errors:

```rust
pub enum ApplicationError {
    ConfigurationError,
    InvalidConfigurationValueError(String),
    MetricsError,
    IoError(std::io::Error),
    ApiClientError(ApiClientError),
}
```

#### API Client Errors
Detailed API client failure types:

```rust
pub enum ApiClientError {
    HeaderMapConstructionFailed,
    InvalidProxyConfiguration,
    ClientConstructionFailed,
    RequestTimeoutReceived,
    ResponseDecodingFailed,
    // ... and more
}
```

### Geographic Enums

#### CountryAlpha2
ISO 3166-1 alpha-2 country codes:

```rust
pub enum CountryAlpha2 {
    AF, AX, AL, DZ, AS, AD, AO, AI, AQ, AG,
    // ... all countries
    US,        // Default
    // ...
}
```

Enhanced with:
- `iso_4217()`: Returns ISO 4217 numeric codes
- Full state/province enums for major countries

## Routing & Decision Enums

#### RoutingApproach
Payment routing strategies:

```rust
pub enum RoutingApproach {
    SuccessRateExploitation,
    SuccessRateExploration,
    ContractBasedRouting,
    DebitRouting,
    RuleBasedRouting,
    VolumeBasedRouting,
    StraightThroughRouting,
    DefaultFallback,      // Default
    Other(String),
}
```

#### GatewaySystem
Gateway execution paths:

```rust
pub enum GatewaySystem {
    Direct,                     // Default
    UnifiedConnectorService,
}
```

#### ExecutionPath
Payment processing paths:

```rust
pub enum ExecutionPath {
    Direct,                     // Default
    UnifiedConnectorService,
    ShadowUnifiedConnectorService,
}
```

## Usage Examples

### Working with Currencies

```rust
use common_enums::Currency;

// Convert amount to base units
let amount = 1000; // $10.00 in cents
let usd = Currency::USD;
let display_amount = usd.to_currency_base_unit(amount).unwrap(); // "10.00"

// Check decimal precision
let jpy = Currency::JPY;
assert!(jpy.is_zero_decimal_currency()); // Yen has no decimals
```

### Payment Status Transitions

```rust
use common_enums::{AttemptStatus, IntentStatus};

// Check if attempt is terminal
let status = AttemptStatus::Charged;
assert!(status.is_terminal_status());
assert!(status.is_success());

// Check intent requires action
let intent = IntentStatus::RequiresCustomerAction;
assert!(!intent.is_in_terminal_state());
```

### UI Configuration

```rust
use common_enums::{ElementPosition, ElementSize};

// Position and size configuration
let position = ElementPosition::TopRight;
let size = ElementSize::Percentage(80); // 80% width
let cover_size = ElementSize::Variants(SizeVariants::Cover);
```

## Data Flow

The enums play a crucial role in Hyperswitch's payment processing flow:

1. **Initialization**: Payment intents start with `IntentStatus::RequiresConfirmation`
2. **Authentication**: `AuthenticationType` determines 3DS flow
3. **Processing**: `AttemptStatus` tracks individual connector attempts
4. **Completion**: Final status updates based on connector responses
5. **UI Updates**: UI enums drive customer-facing interface

## References

- **Core Definitions**: [`hyperswitch/crates/common_enums/src/enums.rs`](hyperswitch/crates/common_enums/src/enums.rs)
- **Account Enums**: [`hyperswitch/crates/common_enums/src/enums/accounts.rs`](hyperswitch/crates/common_enums/src/enums/accounts.rs)
- **Payment Enums**: [`hyperswitch/crates/common_enums/src/enums/payments.rs`](hyperswitch/crates/common_enums/src/enums/payments.rs)
- **UI Enums**: [`hyperswitch/crates/common_enums/src/enums/ui.rs`](hyperswitch/crates/common_enums/src/enums/ui.rs)

This module serves as the foundation for type-safe, consistent payment processing across the entire Hyperswitch platform.