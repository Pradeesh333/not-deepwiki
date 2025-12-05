
# Router API Types

The Router API Types module defines the comprehensive data structures and type definitions for various router functionalities within the Hyperswitch payment processing system. This module serves as the foundational layer for API request/response handling, enabling type-safe communication between different components of the payment gateway.

## Overview

The module provides type definitions for payment processing, authentication, refunds, payouts, customer management, and various administrative operations. All types are structured to support both v1 and v2 API versions where applicable, with feature-gated implementations to maintain backward compatibility while enabling new functionality.

## Core Components

### Payment Types

The payment types form the core of the API functionality, handling various payment operations and flows:

```rust
pub use api_models::payments::{
    // Core payment structures
    PaymentsRequest, PaymentsResponse, PaymentsSessionRequest, PaymentsSessionResponse,
    PaymentsStartRequest, PaymentsCaptureRequest, PaymentsConfirmIntentRequest,
    
    // Payment method data
    PaymentMethodData, PaymentMethodDataRequest, PaymentMethodDataResponse,
    Card, ApplepayPaymentMethod, WalletData, CryptoData,
    
    // Address and customer details
    Address, AddressDetails, CustomerDetails, CustomerDetailsResponse,
    
    // Mandate and authentication
    MandateData, MandateType, MandateValidationFields, AuthenticationForStartResponse,
};
```

The payment types support various operations including:
- Payment intent creation, confirmation, and updates
- Session token management
- Authorization, capture, and void operations
- Dynamic tax calculation
- External authentication handling

#### Payment ID Management

The `PaymentIdType` enum provides flexible identification for payment operations:

```rust
pub trait PaymentIdTypeExt {
    #[cfg(feature = "v1")]
    fn get_payment_intent_id(&self) -> CustomResult<PaymentId, ValidationError>;
    
    #[cfg(feature = "v2")]
    fn get_payment_intent_id(&self) -> CustomResult<GlobalPaymentId, ValidationError>;
}
```

### Authentication Types

Authentication types handle 3D Secure and other authentication mechanisms:

```rust
pub struct AuthenticationConnectorData {
    pub connector: ConnectorEnum,
    pub connector_name: enums::AuthenticationConnectors,
}

pub struct AuthenticationResponse {
    pub trans_status: TransactionStatus,
    pub acs_url: Option<url::Url>,
    pub challenge_request: Option<String>,
    pub challenge_request_key: Option<String>,
    // ... additional fields
}
```

Supported authentication connectors include:
- Threedsecureio
- Netcetera
- Gpayments
- CTP Mastercard/Visa
- Unified Authentication Service
- Juspay 3DS Server
- Cardinal

### Administrative Types

Admin types manage merchant accounts, profiles, and system configurations:

```rust
pub struct ProfileAcquirerConfigs {
    pub acquirer_config_map: Option<AcquirerConfigMap>,
    pub profile_id: ProfileId,
}

// Merchant account management
pub use api_models::admin::{
    MerchantAccountCreate, MerchantAccountResponse, MerchantAccountUpdate,
    ProfileCreate, ProfileResponse, ProfileUpdate,
    MerchantConnectorCreate, MerchantConnectorResponse,
    // ... other admin types
};
```

### Refund Types

Refund operations are supported with comprehensive type definitions:

```rust
pub use api_models::refunds::{
    RefundRequest, RefundResponse, RefundStatus, RefundType,
    RefundListRequest, RefundListResponse,
    RefundsCreateRequest, RefundUpdateRequest,
};

impl ForeignFrom<storage_enums::RefundStatus> for RefundStatus {
    fn foreign_from(status: storage_enums::RefundStatus) -> Self {
        match status {
            storage_enums::RefundStatus::Failure | 
            storage_enums::RefundStatus::TransactionFailure => Self::Failed,
            storage_enums::RefundStatus::ManualReview => Self::Review,
            storage_enums::RefundStatus::Pending => Self::Pending,
            storage_enums::RefundStatus::Success => Self::Succeeded,
        }
    }
}
```

### Payout Types

Payout functionality includes various bank transfer methods and wallet operations:

```rust
pub use api_models::payouts::{
    // Bank transfer types
    AchBankTransfer, BacsBankTransfer, SepaBankTransfer, PixBankTransfer,
    
    // Payout methods
    CardPayout, BankPayout, WalletPayout, PassthroughPayout,
    
    // Operations
    PayoutCreateRequest, PayoutCreateResponse, PayoutListResponse,
    PayoutEligibility, PayoutFulfill, PayoutCancel,
};
```

## Connector Management

### Connector Routing Data

The system uses sophisticated connector routing for payment processing:

```rust
pub enum ConnectorCallType {
    PreDetermined(ConnectorRoutingData),
    Retryable(Vec<ConnectorRoutingData>),
    SessionMultiple(SessionConnectorDatas),
    #[cfg(feature = "v2")]
    Skip,
}

pub struct SessionConnectorData {
    pub payment_method_sub_type: PaymentMethodType,
    pub payment_method_type: PaymentMethod,
    pub connector: ConnectorData,
    pub business_sub_label: Option<String>,
}
```

### Session Management

Session types handle multi-connector payment flows:

```rust
impl SessionConnectorDatas {
    pub fn apply_filter_for_session_routing(&self) -> Self {
        // Filter based on routing-enabled payment methods
    }
    
    pub fn filter_and_validate_for_session_flow(
        self, 
        routing_results: &FxHashMap<PaymentMethodType, Vec<SessionRoutingChoice>>
    ) -> Result<Self, ApiErrorResponse> {
        // Validate routing choices against session data
    }
}
```

## Surcharge and Tax Handling

The system supports flexible surcharge calculation:

```rust
pub enum SessionSurchargeDetails {
    Calculated(payments_types::SurchargeMetadata),  // Calculated by hyperswitch
    PreDetermined(payments_types::SurchargeDetails), // Provided by merchant
}

impl SessionSurchargeDetails {
    pub fn fetch_surcharge_details(
        &self,
        payment_method: PaymentMethod,
        payment_method_type: PaymentMethodType,
        card_network: Option<&CardNetwork>,
    ) -> Option<payments_types::SurchargeDetails> {
        // Retrieve appropriate surcharge details
    }
}
```

## Data Flow Architecture

```mermaid
graph TB
    A[API Request] --> B[Router API Types]
    B --> C[Payment Flow]
    B --> D[Authentication Flow]
    B --> E[Refund Flow]
    B --> F[Payout Flow]
    B --> G[Admin Operations]
    
    C --> H[Connector Routing]
    C --> I[Session Management]
    C --> J[Surcharge Calculation]
    
    H --> K[Payment Processor]
    I --> K
    J --> K
    
    D --> L[3DS Authentication]
    L --> M[Authentication Connectors]
    
    E --> N[Refund Processing]
    F --> O[Payout Processing]
    G --> P[Merchant Management]
```

## Version Support

The module maintains compatibility across API versions:

- **v1 Support**: Legacy payment processing with traditional patterns
- **v2 Support**: Enhanced features including global payments, improved routing
- **Feature Gates**: Conditional compilation for optional features like fraud detection (FRM), payouts, and connector onboarding

## Integration Points

The API types integrate with:
- **Domain Models**: Core business logic and flow types
- **Connector Interfaces**: Payment processor integrations
- **Storage Layer**: Database entity mappings
- **Common Utils**: Shared utilities and enums

## References

The API types are defined across multiple files in `hyperswitch/crates/router/src/types/api/`:
- [`api.rs`](hyperswitch/crates/router/src/types/api.rs) - Main module declarations and core types
- [`payments.rs`](hyperswitch/crates/router/src/types/api/payments.rs) - Payment-specific types
- [`authentication.rs`](hyperswitch/crates/router/src/types/api/authentication.rs) - Authentication flows
- [`admin.rs`](hyperswitch/crates/router/src/types/api/admin.rs) - Administrative operations
- [`refunds.rs`](hyperswitch/crates/router/src/types/api/refunds.rs) - Refund processing
- [`payouts.rs`](hyperswitch/crates/router/src/types/api/payouts.rs) - Payout operations
- [`enums.rs`](hyperswitch/crates/router/src/types/api/enums.rs) - Shared enumerations