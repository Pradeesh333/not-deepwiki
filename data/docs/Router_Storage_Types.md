
# Router Storage Types

The Router Storage Types module serves as the foundational data structure layer for database operations within the Hyperswitch router. This module provides a comprehensive abstraction layer that mirrors Diesel models while offering router-specific extensions and optimizations for payment processing workflows.

## Overview

This module contains internal data structures that directly correspond to database entities, providing type-safe interfaces for CRUD operations and business logic implementations. The storage types are organized into logical domains covering payments, merchant management, user authentication, routing algorithms, and various auxiliary services.

## Key Components

### Core Domain Entities

The module includes essential storage types for the primary business entities:

- **Payment Processing**: `PaymentAttempt`, `PaymentMethod`, `Capture`, `Refund` structures with domain-specific extensions
- **Merchant Management**: `MerchantAccount`, `BusinessProfile`, `MerchantConnectorAccount` for merchant configuration
- **Customer Data**: `Customer` storage structures supporting both v1 and v2 API versions
- **Routing Logic**: `RoutingAlgorithm` and related metadata for intelligent payment routing

### Data Extensions and Traits

Many storage types include additional functionality through trait implementations:

```rust
// Example from payment_attempt.rs
pub trait PaymentAttemptExt {
    fn make_new_capture(&self, capture_amount: MinorUnit, capture_status: enums::CaptureStatus) -> RouterResult<CaptureNew>;
    fn get_next_capture_id(&self) -> String;
    fn get_total_amount(&self) -> MinorUnit;
    fn get_surcharge_details(&self) -> Option<api_models::payments::RequestSurchargeDetails>;
}
```

These extensions provide business logic methods that operate on the stored data, such as generating capture IDs, calculating totals, and creating related entities.

## Architecture and Data Flow

```mermaid
graph TB
    A[API Request] --> B[Router Core]
    B --> C[Storage Types]
    C --> D[Database Operations]
    C --> E[Business Logic Extensions]
    C --> F[Domain Validation]
    
    subgraph Storage Layer
        C --> G[Payment Entities]
        C --> H[Merchant Entities]
        C --> I[User Management]
        C --> J[Routing Logic]
        C --> K[Auxiliary Services]
    end
    
    D --> L[PostgreSQL]
    D --> M[Redis (Optional)]
```

## Module Structure

### Payment Processing Types
- **payment_attempt.rs**: Core payment attempt storage with extensions for capture management
- **payment_method.rs**: Payment method definitions including tokenization support
- **capture.rs**: Capture operation storage structures
- **refund.rs**: Refund storage with advanced filtering capabilities via `RefundDbExt` trait

### Merchant Configuration
- **merchant_account.rs**: Merchant account storage structures
- **business_profile.rs**: Business profile management
- **merchant_connector_account.rs**: Connector-specific merchant configurations
- **merchant_key_store.rs**: Encryption key storage for merchant data

### User and Authentication
- **user.rs**: User account storage
- **authentication.rs**: Authentication data structures
- **api_keys.rs**: API key management
- **user_role.rs**, **role.rs**: Role-based access control structures

### Routing and Configuration
- **routing_algorithm.rs**: Intelligent routing algorithm storage
- **configs.rs**: System configuration storage
- **blocklist*.rs**: Multiple blocklist-related storage types for fraud prevention

### Specialized Features
- **payouts.rs**: Payout processing storage structures
- **dispute.rs**: Dispute management
- **events.rs**: Event logging and tracking
- **file.rs**: File attachment storage

## Version Compatibility

The module supports both v1 and v2 API versions through conditional compilation:

```rust
#[cfg(feature = "v2")]
pub use crate::types::domain::CustomerGeneralUpdate;

#[cfg(feature = "v1")]
pub struct CardTokenData {
    pub payment_method_id: Option<String>,
    // ... v1 specific fields
}
```

## Database Extensions

Many storage types implement database extension traits that provide advanced querying capabilities:

```rust
#[async_trait::async_trait]
pub trait RefundDbExt: Sized {
    async fn filter_by_constraints(
        conn: &PgPooledConn,
        merchant_id: &common_utils::id_type::MerchantId,
        refund_list_details: &refunds::RefundListConstraints,
        limit: i64,
        offset: i64,
    ) -> CustomResult<Vec<Self>, errors::DatabaseError>;
}
```

## Integration Points

### Reference Files:
- `hyperswitch/crates/router/src/types/storage.rs` - Main module declaration and re-exports
- `hyperswitch/crates/router/src/types/storage/payment_attempt.rs` - Payment attempt core logic
- `hyperswitch/crates/router/src/types/storage/payment_method.rs` - Payment method tokenization
- `hyperswitch/crates/router/src/types/storage/refund.rs` - Refund processing extensions
- `hyperswitch/crates/router/src/types/storage/enums.rs` - Shared enumeration types

The storage types integrate with:
- **diesel_models**: Base database models and ORM functionality
- **hyperswitch_domain_models**: High-level domain entities
- **scheduler**: Process tracking and scheduling
- **api_models**: API request/response structures

## Usage Patterns

Common usage patterns involve:

1. **Creating New Records**: Using `*New` structs for clean data insertion
2. **Updating Records**: Leveraging `*Update` and `*UpdateInternal` types
3. **Querying**: Utilizing extension traits for complex database operations
4. **Data Transformation**: Converting between storage types and API models

This comprehensive storage module provides the data foundation for all payment processing operations within the Hyperswitch router, ensuring type safety, performance, and maintainability across the payment processing pipeline.