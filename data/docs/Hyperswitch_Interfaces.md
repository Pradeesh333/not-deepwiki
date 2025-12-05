
# Hyperswitch Interfaces Documentation

## Overview

The Hyperswitch Interfaces module provides a comprehensive set of traits and abstractions that define the contract for various payment processing functionalities across the Hyperswitch ecosystem. This module serves as the foundation for implementing payment connectors, handling different payment flows, and ensuring consistent behavior across various payment processors.

## Core Architecture

The module is organized into several key components:

- **API Interfaces**: Domain-specific traits for payments, refunds, disputes, and other operations
- **Connector Integration**: Abstraction layer for connecting with external payment processors
- **Gateway Abstraction**: Unified execution layer supporting both direct HTTP and gRPC-based connector services
- **Supporting Interfaces**: Encryption, integrity checking, and data transformation utilities

## Module Structure

```mermaid
graph TD
    A[Hyperswitch Interfaces] --> B[API Layer]
    A --> C[Connector Integration]
    A --> D[Gateway Abstraction]
    A --> E[Supporting Services]
    
    B --> B1[Payments]
    B --> B2[Authentication]
    B --> B3[Disputes]
    B --> B4[Files]
    B --> B5[Fraud Check]
    B --> B6[Payouts]
    B --> B7[Refunds]
    B --> B8[Subscriptions]
    B --> B9[Vault]
    B --> B10[Revenue Recovery]
    
    C --> C1[Connector Enum]
    C --> C2[Router Data Conversion]
    C --> C3[Integration Interface]
    
    D --> D1[Direct Gateway]
    D --> D2[UCS Gateway]
    D --> D3[Flow Gateway]
    
    E --> E1[Encryption Interface]
    E --> E2[Integrity Check]
    E --> E3[Transformers]
```

## Key Components

### 1. API Interfaces

The API layer defines domain-specific traits for each functional area:

#### Payments Interface (`api/payments.rs`)

The most comprehensive interface covering the complete payment lifecycle:

```rust
pub trait Payment:
    ConnectorCommon
    + ConnectorSpecifications
    + ConnectorValidation
    + PaymentAuthorize
    + PaymentsPreAuthenticate
    + PaymentsAuthenticate
    + PaymentsPostAuthenticate
    + PaymentAuthorizeSessionToken
    + PaymentsCompleteAuthorize
    + PaymentSync
    + PaymentCapture
    + PaymentVoid
    + PaymentPostCaptureVoid
    + PaymentApprove
    + PaymentReject
    + MandateSetup
    + PaymentSession
    + PaymentToken
    + PaymentsPreProcessing
    + PaymentsPostProcessing
    + ConnectorCustomer
    + PaymentIncrementalAuthorization
    + PaymentExtendAuthorization
    + PaymentSessionUpdate
    + PaymentPostSessionTokens
    + PaymentUpdateMetadata
    + PaymentsCreateOrder
    + ExternalVaultProxyPaymentsCreateV1
    + PaymentsGiftCardBalanceCheck
```

Each specific payment flow is defined as a separate trait:

- **PaymentAuthorize**: Handles payment authorization
- **PaymentCapture**: Processes payment capture
- **PaymentSync**: Synchronizes payment status
- **PaymentVoid**: Voids authorized payments
- **PaymentToken**: Manages payment method tokenization

#### Authentication Interface (`api/authentication.rs`)

Provides authentication-related operations:

```rust
pub trait ExternalAuthentication:
    super::ConnectorCommon
    + ConnectorAuthentication
    + ConnectorPreAuthentication
    + ConnectorPreAuthenticationVersionCall
    + ConnectorPostAuthentication
```

#### Other Domain Interfaces

- **Disputes**: `AcceptDispute`, `SubmitEvidence`, `DefendDispute`, `DisputeSync`
- **Files**: `UploadFile`, `RetrieveFile` with `FilePurpose` enumeration
- **Fraud Check**: `FraudCheckSale`, `FraudCheckTransaction`, `FraudCheckCheckout`
- **Payouts**: `PayoutCreate`, `PayoutCancel`, `PayoutSync`, `PayoutEligibility`
- **Refunds**: `RefundExecute`, `RefundSync`
- **Subscriptions**: `SubscriptionCreate`, `GetSubscriptionItems`, `SubscriptionPause`

### 2. Connector Integration Interface

#### Connector Enum (`connector_integration_interface.rs`)

Provides a unified abstraction for both old and new connector implementations:

```rust
pub enum ConnectorEnum {
    Old(BoxedConnector),
    New(BoxedConnectorV2),
}
```

This enum implements multiple traits to provide compatibility:

- **IncomingWebhook**: Handles webhook processing
- **ConnectorRedirectResponse**: Manages redirect flows
- **ConnectorValidation**: Validates connector capabilities
- **ConnectorSpecifications**: Provides connector metadata

#### Router Data Conversion

The `RouterDataConversion` trait enables conversion between old and new router data formats:

```rust
pub trait RouterDataConversion<T, Req: Clone, Resp: Clone> {
    fn from_old_router_data(
        old_router_data: &RouterData<T, Req, Resp>,
    ) -> CustomResult<RouterDataV2<T, Self, Req, Resp>, errors::ConnectorError>
    where
        Self: Sized;
    
    fn to_old_router_data(
        new_router_data: RouterDataV2<T, Self, Req, Resp>,
    ) -> CustomResult<RouterData<T, Req, Resp>, errors::ConnectorError>
    where
        Self: Sized;
}
```

### 3. Gateway Abstraction Layer

#### Payment Gateway Trait (`api/gateway.rs`)

Provides a unified execution interface supporting multiple execution paths:

```rust
#[async_trait]
pub trait PaymentGateway<State, ConnectorData, F, Req, Resp, Context>: Send + Sync
where
    State: Clone + Send + Sync + 'static + ApiClientWrapper,
    ConnectorData: Clone + RouterDataConversion<F, Req, Resp> + Send + Sync + 'static,
    F: Clone + std::fmt::Debug + Send + Sync + 'static,
    Req: std::fmt::Debug + Clone + Send + Sync + 'static,
    Resp: std::fmt::Debug + Clone + Send + Sync + 'static,
    Context: GatewayContext,
{
    async fn execute(
        self: Box<Self>,
        state: &State,
        connector_integration: BoxedConnectorIntegrationInterface<F, ConnectorData, Req, Resp>,
        router_data: &RouterData<F, Req, Resp>,
        call_connector_action: CallConnectorAction,
        connector_request: Option<Request>,
        return_raw_connector_response: Option<bool>,
        context: Context,
    ) -> CustomResult<RouterData<F, Req, Resp>, ConnectorError>;
}
```

#### Gateway Context

Defines the minimum requirements for gateway context:

```rust
pub trait GatewayContext: Clone + Send + Sync {
    fn execution_path(&self) -> ExecutionPath;
    fn execution_mode(&self) -> ExecutionMode;
}
```

#### Direct Gateway Implementation

Provides backward compatibility with traditional HTTP-based connector execution:

```rust
#[derive(Debug, Clone, Copy)]
pub struct DirectGateway;

#[async_trait]
impl<State, ConnectorData, F, Req, Resp, Context>
    PaymentGateway<State, ConnectorData, F, Req, Resp, Context> for DirectGateway
{
    // Implementation delegates to existing execute_connector_processing_step
}
```

### 4. Supporting Services

#### Encryption Interface (`encryption_interface.rs`)

Provides standardized encryption operations:

```rust
#[async_trait::async_trait]
pub trait EncryptionManagementInterface: Sync + Send + dyn_clone::DynClone {
    async fn encrypt(&self, input: &[u8]) -> CustomResult<Vec<u8>, EncryptionError>;
    async fn decrypt(&self, input: &[u8]) -> CustomResult<Vec<u8>, EncryptionError>;
}
```

#### Integrity Checking (`integrity.rs`)

Ensures data consistency throughout payment flows:

```rust
pub trait FlowIntegrity {
    type IntegrityObject;
    fn compare(
        req_integrity_object: Self::IntegrityObject,
        res_integrity_object: Self::IntegrityObject,
        connector_transaction_id: Option<String>,
    ) -> Result<(), IntegrityCheckError>;
}
```

#### UCS Transformers (`unified_connector_service/transformers.rs`)

Handles data transformation between Unified Connector Service (UCS) and internal formats:

```rust
#[derive(Debug, Clone, thiserror::Error)]
pub enum UnifiedConnectorServiceError {
    #[error("Error from gRPC Server : {0}")]
    ConnectionError(String),
    #[error("Failed to encode the request to the unified connector service")]
    RequestEncodingFailed,
    // ... additional error variants
}
```

## Data Flow

### Payment Processing Flow

```mermaid
sequenceDiagram
    participant Client
    participant Router
    participant Gateway
    participant Connector
    
    Client->>Router: Payment Request
    Router->>Gateway: Execute Payment
    Gateway->>Gateway: Determine Execution Path
    alt Direct Path
        Gateway->>Connector: HTTP Request
        Connector->>Gateway: HTTP Response
    else UCS Path
        Gateway->>Connector: gRPC Request
        Connector->>Gateway: gRPC Response
    end
    Gateway->>Router: Processed Response
    Router->>Client: Payment Result
```

### Connector Integration Flow

```mermaid
sequenceDiagram
    participant RouterData
    participant ConnectorIntegration
    participant ConnectorEnum
    participant SpecificConnector
    
    RouterData->>ConnectorIntegration: Build Request
    ConnectorIntegration->>ConnectorEnum: Get Integration
    ConnectorEnum->>ConnectorEnum: Route to Old/New
    ConnectorEnum->>SpecificConnector: Execute Operation
    SpecificConnector->>ConnectorEnum: Raw Response
    ConnectorEnum->>ConnectorIntegration: Processed Response
    ConnectorIntegration->>RouterData: Updated Router Data
```

## Implementation Guidelines

### Creating a New Connector

1. Implement domain-specific traits from the API layer
2. Implement `ConnectorCommon` for basic connector functionality
3. For payment connectors, implement the comprehensive `Payment` trait
4. Choose between old (v1) or new (v2) connector implementation

### Gateway Selection

Use the `FlowGateway` trait to specify execution behavior:

```rust
pub trait FlowGateway<State, ConnectorData, Req, Resp, Context> {
    fn get_gateway(
        execution_path: ExecutionPath,
    ) -> Box<dyn PaymentGateway<State, ConnectorData, Self, Req, Resp, Context>>;
}
```

### Error Handling

All interfaces use `CustomResult<T, ConnectorError>` for consistent error handling across the system.

## References

- Core library: `hyperswitch/crates/hyperswitch_interfaces/src/lib.rs`
- Payment interfaces: `hyperswitch/crates/hyperswitch_interfaces/src/api/payments.rs`
- Connector integration: `hyperswitch/crates/hyperswitch_interfaces/src/connector_integration_interface.rs`
- Gateway abstraction: `hyperswitch/crates/hyperswitch_interfaces/src/api/gateway.rs`
- Encryption: `hyperswitch/crates/hyperswitch_interfaces/src/encryption_interface.rs`
- Integrity checking: `hyperswitch/crates/hyperswitch_interfaces/src/integrity.rs`
- UCS transformers: `hyperswitch/crates/hyperswitch_interfaces/src/unified_connector_service/transformers.rs`