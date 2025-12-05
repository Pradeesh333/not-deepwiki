
# OpenAPI Documentation Module

The OpenAPI Documentation module is responsible for generating comprehensive API specifications for the Hyperswitch payment platform. This module uses the `utoipa` crate to automatically generate OpenAPI 3.0 specifications from Rust code annotations, providing a complete, interactive API documentation experience.

## Overview

This module implements two main OpenAPI documentation structures:
- **Primary API Documentation** (`openapi.rs`) - Full-featured API specification with all endpoints
- **API V2 Documentation** (`openapi_v2.rs`) - Alternative version with targeted endpoint subsets

Both specifications include comprehensive metadata, authentication schemes, and detailed endpoint documentation for the Hyperswitch payment processing platform.

## Key Components

### 1. API Metadata Configuration

The OpenAPI specifications include comprehensive API metadata:

```rust
info(
    title = "Hyperswitch - API Documentation",
    contact(
        name = "Hyperswitch Support",
        url = "https://hyperswitch.io",
        email = "hyperswitch@juspay.in"
    ),
    description = "Comprehensive payment processing API documentation..."
)
```

**Reference:** `hyperswitch/crates/openapi/src/openapi.rs`

### 2. Environment Configuration

The documentation defines multiple deployment environments:

| Environment | Base URL | Description |
|-------------|----------|-------------|
| Sandbox | https://sandbox.hyperswitch.io | Testing environment |
| Production | https://api.hyperswitch.io | Production environment |

### 3. API Categories and Tags

The API endpoints are organized into logical categories:

- **Merchant Account** - Account management operations
- **Payments** - Payment processing and management
- **Refunds** - Refund processing
- **Customers** - Customer management
- **Payment Methods** - Payment method handling
- **Routing** - Payment routing configurations
- **Payouts** - Payout processing
- **API Keys** - API key management
- **Authentication** - Authentication flows

## Security Definitions

The module implements a comprehensive security scheme supporting multiple authentication methods:

### Authentication Types

1. **API Key Authentication**
   - `api_key`: Private key for server-side requests
   - `admin_api_key`: Privileged admin operations
   - `publishable_key`: Client-side authentication
   - `ephemeral_key`: Temporary access tokens

2. **JWT Bearer Authentication**
   - `jwt_key`: JWT token-based authentication

### Security Implementation

```rust
struct SecurityAddon;

impl utoipa::Modify for SecurityAddon {
    fn modify(&self, openapi: &mut utoipa::openapi::OpenApi) {
        // Adds security schemes to OpenAPI components
        components.add_security_schemes_from_iter([
            ("api_key", SecurityScheme::ApiKey(ApiKey::Header(...))),
            ("jwt_key", SecurityScheme::Http(HttpBuilder::new()
                .scheme(HttpAuthScheme::Bearer)
                .bearer_format("JWT")
                .build()))
        ]);
    }
}
```

**Reference:** `hyperswitch/crates/openapi/src/openapi.rs`

## Data Flow Architecture

```mermaid
graph TD
    A[API Routes] --> B[OpenAPI Generator]
    B --> C[Type Definitions]
    B --> D[Security Schemes]
    B --> E[Metadata Configuration]
    
    C --> F[Common Types]
    C --> G[Request/Response Models]
    C --> H[Enum Definitions]
    
    D --> I[API Key Auth]
    D --> J[JWT Auth]
    
    F --> K[Generated OpenAPI Spec]
    G --> K
    H --> K
    I --> K
    J --> K
    
    K --> L[Swagger UI]
    K --> M[Client SDK Generation]
```

## Schema Components

The OpenAPI specifications include extensive schema definitions covering:

### Payment Processing Schemas
- Payment requests/responses
- Payment method data
- Transaction status enums
- Amount and currency types
- Payment intent flows

### Management Schemas
- Merchant account structures
- Customer details
- API key configurations
- Profile management

### Routing and Configuration
- Routing algorithms
- Connector configurations
- Feature matrices
- Decision engine data

### Authentication Schemas
- Authentication requests
- 3DS data structures
- Session tokens
- Eligibility checks

## Version Differences

### Primary Documentation (openapi.rs)
- Complete endpoint coverage
- Advanced routing features
- Subscription management
- Full authentication flows
- Revenue recovery features

### V2 Documentation (openapi_v2.rs)
- Focused endpoint subset
- Simplified flow structures
- Intent-based operations
- Process tracker integration
- Reduced complexity

## Implementation Details

### Route Registration

The specifications enumerate API paths in logical groupings:

```rust
paths(
    // Payment routes
    routes::payments::payments_create,
    routes::payments::payments_update,
    routes::payments::payments_confirm,
    
    // Management routes
    routes::merchant_account::merchant_account_create,
    routes::api_keys::api_key_create,
    
    // ... additional routes
)
```

### Schema Registration

Comprehensive schema registration includes:

```rust
components(schemas(
    // Common utilities
    common_utils::types::MinorUnit,
    common_utils::types::TimeRange,
    
    // API models
    api_models::payments::PaymentsRequest,
    api_models::refunds::RefundRequest,
    
    // Enumerations
    api_models::enums::PaymentMethod,
    api_models::enums::Connector,
    // ... extensive schema list
))
```

## Usage and Integration

The generated OpenAPI specifications serve multiple purposes:

1. **Interactive Documentation** - Powered by Swagger UI for developer exploration
2. **Client SDK Generation** - Automatic generation of API clients
3. **API Testing** - Built-in testing capabilities
4. **Contract Validation** - Request/response validation
5. **Developer Onboarding** - Comprehensive API discovery

This module ensures that the Hyperswitch API is well-documented, discoverable, and easy to integrate with supporting comprehensive tooling for API consumers.