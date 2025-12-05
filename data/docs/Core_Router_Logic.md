
# Core Router Logic

The Core Router Logic module serves as the foundational layer for the Hyperswitch payment processing system. It contains the main routing infrastructure, application startup configurations, and essential constants that govern the system's behavior.

## Overview

This module implements the central HTTP server, route registration, middleware setup, and binary entry points for both the main router service and the scheduler service. It establishes the application architecture through feature-gated components and provides the core abstractions used throughout the system.

## Key Components

### Application Structure (`lib.rs`)

The main library file defines the router's application structure and provides the primary server initialization function:

```rust
pub async fn start_server(conf: settings::Settings<SecuredSecret>) -> ApplicationResult<Server>
```

#### Route Registration

The `mk_app` function dynamically registers routes based on enabled features:

- **Payment Processing**: Payments, Customers, Refunds, PaymentMethods
- **Connector Management**: MerchantConnectorAccount, Webhooks, RelayWebhooks  
- **Analytics & Monitoring**: Analytics, Health checks, Metrics
- **Administrative**: Organization, MerchantAccount, User, ApiKeys
- **Version-specific Routes**: Conditional compilation for v1/v2 APIs

#### Middleware Stack

The application uses a comprehensive middleware pipeline:

1. **Request Identification**: Unique request ID generation and tracking
2. **CORS Handling**: Cross-origin resource sharing configuration
3. **Error Handling**: Custom error handlers for different HTTP status codes
4. **Logging**: Structured logging with span initialization
5. **Metrics**: Request/response metrics collection
6. **Security**: PII protection and authentication middleware

#### Header Management

A comprehensive set of HTTP header constants are defined for:
- Authentication headers (Authorization, API keys, tokens)
- Request metadata (User-Agent, Content-Type, Accept headers)
- Payment processing headers (Idempotency-Key, Webhook signatures)
- Connector-specific headers (Stripe compatibility, versioning)

### Binary Entry Points

#### Main Router (`bin/router.rs`)

The primary service entry point handles:
- Command-line configuration parsing
- Logger initialization with custom service name
- Metrics collector spawning
- Server startup and graceful shutdown handling

```rust
#[tokio::main]
async fn main() -> ApplicationResult<()> {
    let cmd_line = <CmdLineConf as clap::Parser>::parse();
    let conf = Settings::with_config_path(cmd_line.config_path)?;
    // ... initialization logic
    let server = router::start_server(conf).await?;
    server.await
}
```

#### Scheduler Service (`bin/scheduler.rs`)

A specialized binary for background task processing that:
- Initializes process tracking workflows
- Runs health check endpoints
- Manages scheduled operations for payments, refunds, disputes
- Handles CRM tasks like API key expiry notifications

The scheduler supports multiple workflow types:
- Payment synchronization
- Refund processing
- Dispute management
- API key expiry notifications
- Outgoing webhook retries

### Build Configuration (`build.rs`)

Configures build-time settings:
- Thread stack size optimization for debug builds (11 MiB)
- Version information generation using vergen feature
- Environment variable setup

### Constants and Configuration (`consts.rs`)

Contains extensive system-wide constants for:

#### Payment Processing
- Timeout configurations (30-second request timeout)
- Session management (15-minute default expiry)
- Amount limits (maximum 999,999,999 in minor units)

#### Security & Authentication
- JWT token lifetimes (2 days)
- API key lengths (64 characters)
- Cache prefixes for blacklisting

#### Geographic Configuration
- PSD2 region countries list (27 EU countries)
- IBAN validation rules (15-34 characters)
- Banking system specifications (BACS, Elixir, Bankgiro)

#### Feature Flags
- Email notification settings
- Vault operation URLs
- Authentication service eligibility

## Data Flow Architecture

```mermaid
graph TD
    A[HTTP Request] --> B[Middleware Stack]
    B --> C[Route Matching]
    C --> D[Feature-Gated Handler]
    D --> E[Business Logic Layer]
    E --> F[Connector Interface]
    F --> G[External Payment Processor]
    
    H[Scheduler Service] --> I[Process Tracker]
    I --> J[Workflow Engine]
    J --> K[Background Tasks]
    K --> L[Database/Redis]
    
    M[Configuration] --> N[Settings Parser]
    N --> O[Application State]
    O --> B
```

## Architecture Patterns

### Feature Gating

The system uses Rust's conditional compilation extensively to provide different feature sets:
- `olap` for analytical processing
- `oltp` for transactional processing  
- `v1`/`v2` for API versioning
- `payouts` for payout functionality
- `email` for notification services

### State Management

Application state is managed through:
- `AppState`: Global application configuration and stores
- `SessionState`: Tenant-specific session data
- Thread-safe shared access using Arc and Pin for async safety

### Error Handling

Comprehensive error handling strategy:
- Custom error types for different failure modes
- Structured error reporting with context
- Graceful degradation for external service failures

## Security Considerations

The router implements multiple security layers:
- PII masking and protection utilities
- Request signature validation
- Rate limiting and request throttling
- TLS configuration for secure communication
- Authentication middleware for API access control

## Performance Optimizations

Several performance optimizations are built-in:
- Custom memory allocator (mimalloc) when enabled
- Request body size limits
- Connection pooling for database access
- Asynchronous operation throughout the stack
- Metrics collection for performance monitoring

## References

- [Core Library Structure](hyperswitch/crates/router/src/lib.rs)
- [Main Router Binary](hyperswitch/crates/router/src/bin/router.rs)
- [Scheduler Service Binary](hyperswitch/crates/router/src/bin/scheduler.rs)
- [Build Configuration](hyperswitch/crates/router/build.rs)
- [System Constants](hyperswitch/crates/router/src/consts.rs)