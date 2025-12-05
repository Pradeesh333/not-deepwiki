
# Stripe Compatibility Layer

The Stripe Compatibility Layer provides a comprehensive API compatibility layer that allows applications built for Stripe's APIs to seamlessly work with the Hyperswitch platform. This layer handles customer management, payment processing, refunds, setup intents, and webhook events while maintaining Stripe's request/response format and behavior.

## Architecture Overview

```mermaid
graph TB
    A[Stripe Client Application] --> B[API Gateway]
    B --> C[Stripe Compatibility Layer]
    C --> D[Core Payment Engine]
    C --> E[Customer Service]
    C --> F[Refund Service]
    C --> G[Webhook Service]
    
    D --> H[Payment Processors]
    E --> I[Customer Storage]
    F --> H
    G --> J[Webhook Delivery]
    
    subgraph "Stripe Compatibility Components"
        C --> K[Payment Intents]
        C --> L[Setup Intents]
        C --> M[Customers]
        C --> N[Refunds]
        C --> O[Webhooks]
    end
```

## Key Components

### 1. Main Module (`stripe.rs`)

The main entry point for the Stripe compatibility layer. It configures and mounts all Stripe-compatible API endpoints under the `/vs/v1` path prefix.

**Key Features:**
- Sets up query string configuration for stripe-compatible request parsing
- Registers all service handlers (PaymentIntents, SetupIntents, Refunds, Customers, Webhooks, Mandates)
- Provides a unified routing structure for stripe APIs

### 2. Application Router (`app.rs`)

Contains the route definitions for all Stripe-compatible endpoints. Each service is organized into its own struct with clear method-to-endpoint mappings.

**Endpoints Provided:**
- `/payment_intents` - CRUD operations for payment intents
- `/setup_intents` - Setup intent management for future payments
- `/refunds` - Refund creation and management
- `/customers` - Customer lifecycle management
- `/webhooks` - Incoming webhook processing
- `/payment_methods` - Payment method operations

### 3. Payment Intents (`payment_intents.rs` & `payment_intents/types.rs`)

Handles the core payment processing functionality with Stripe-compatible APIs.

**Core Operations:**
- **Create**: `POST /payment_intents` - Create new payment intents
- **Retrieve**: `GET /payment_intents/{id}` - Get payment intent details
- **Update**: `POST /payment_intents/{id}` - Modify payment intents
- **Confirm**: `POST /payment_intents/{id}/confirm` - Confirm and process payments
- **Capture**: `POST /payment_intents/{id}/capture` - Capture authorized payments
- **Cancel**: `POST /payment_intents/{id}/cancel` - Cancel payment intents
- **List**: `GET /payment_intents/list` - List payment intents

**Data Flow:**
1. Stripe-format request received
2. Transformed to internal Hyperswitch format
3. Processed through core payment engine
4. Response transformed back to Stripe format

### 4. Setup Intents (`setup_intents.rs` & `setup_intents/types.rs`)

Manages setup intents for storing payment method information for future use.

**Operations:**
- Create setup intents for future payments
- Retrieve and update setup intent details
- Confirm setup intents to tokenize payment methods

### 5. Customer Management (`customers.rs` & `customers/types.rs`)

Provides complete customer lifecycle management.

**Operations:**
- **Create**: Customer creation with metadata and addresses
- **Retrieve**: Fetch customer details including payment methods
- **Update**: Modify customer information
- **Delete**: Soft-delete customers
- **List Payment Methods**: `GET /customers/{id}/payment_methods`

### 6. Refunds (`refunds.rs` & `refunds/types.rs`)

Handles refund processing with full lifecycle support.

**Operations:**
- Create partial or full refunds
- Retrieve refund status
- Update refund metadata
- Sync refunds with connector credentials

### 7. Webhook Processing (`webhooks.rs`)

Transforms outgoing webhooks to Stripe-compatible format.

**Features:**
- Converts all webhook events to Stripe event structure
- Handles event type mapping (e.g., `payment_intent.succeeded`)
- Implements Stripe webhook signature verification
- Supports payment, refund, dispute, and mandate events

### 8. Error Handling (`errors.rs`)

Comprehensive error mapping to Stripe's error format.

**Error Types:**
- `InvalidRequestError` - Bad requests, missing parameters
- `CardError` - Card-related declines and issues
- `ApiError` - Processing and connector errors
- `ConnectorError` - External connector issues
- `HyperswitchError` - Platform-specific errors

### 9. Compatibility Wrapper (`wrap.rs`)

A critical middleware that handles the transformation between Stripe and Hyperswitch formats.

**Responsibilities:**
- Request/response transformation
- Authentication handling
- Error mapping
- API orchestration
- Logging and metrics

## Data Transformation Patterns

### Request Flow
1. **Receipt**: Stripe-formatted HTTP request
2. **Parsing**: Deserialize using Stripe-compatible types
3. **Transformation**: Convert to internal Hyperswitch types
4. **Processing**: Execute through core services
5. **Response**: Transform back to Stripe format
6. **Delivery**: Return Stripe-compatible response

### Payment Intent Example
```rust
// Stripe Request -> Internal Transform
StripePaymentIntentRequest -> PaymentsRequest

// Internal Response -> Stripe Transform
PaymentsResponse -> StripePaymentIntentResponse
```

## Authentication & Security

The layer implements API key-based authentication compatible with Stripe's model:
- Accepts Stripe-style API keys in HTTP headers
- Validates merchant access permissions
- Supports webhook signature verification
- Handles client secret validation for sensitive operations

## Configuration & Features

### Feature Flags
- `v1`: Enables the v1 API compatibility layer
- `olap`: Enables payment listing functionality
- `payouts`: Adds payout webhook support

### Router Configuration
- Query string parsing with configurable depth (default: 10)
- Strict mode disabled for flexible parameter handling
- Automatic data transformation and error mapping

## Rate Limiting & Throttling

The compatibility layer integrates with Hyperswitch's rate limiting and API locking mechanisms:
- Payment intent operations support optimistic locking
- Customer operations use appropriate locking strategies
- Automatic deadlock prevention

## Extensibility

The architecture is designed for easy extension:
- New endpoints can be added to respective service modules
- Error codes can be extended in the centralized error module
- Transformation logic is modular and reusable
- New webhook event types can be added to the webhook handler

## References

- Main module: `hyperswitch/crates/router/src/compatibility/stripe.rs`
- Application routing: `hyperswitch/crates/router/src/compatibility/stripe/app.rs`
- Payment processing: `hyperswitch/crates/router/src/compatibility/stripe/payment_intents.rs`
- Customer operations: `hyperswitch/crates/router/src/compatibility/stripe/customers.rs`
- Refund handling: `hyperswitch/crates/router/src/compatibility/stripe/refunds.rs`
- Setup intents: `hyperswitch/crates/router/src/compatibility/stripe/setup_intents.rs`
- Webhook management: `hyperswitch/crates/router/src/compatibility/stripe/webhooks.rs`
- Error definitions: `hyperswitch/crates/router/src/compatibility/stripe/errors.rs`
- Compatibility wrapper: `hyperswitch/crates/router/src/compatibility/wrap.rs`