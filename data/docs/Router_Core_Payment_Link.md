
# Router Core Payment Link Module

The Router Core Payment Link module provides comprehensive functionality for creating, retrieving, and managing secure payment links within the HyperSwitch payment processing system. This module handles the entire lifecycle of payment links from creation to rendering with proper validation and security measures.

## Overview

Payment links enable merchants to collect payments through shareable URLs that can be embedded in websites, emails, or other communication channels. The module supports both secure and open payment links with customizable theming and configuration options.

## Key Components

### Core Payment Link Handler (`payment_link.rs`)

The main module handles the core business logic for payment link operations:

- **Link Retrieval**: Fetches payment links by ID with status validation
- **Link Data Formation**: Constructs comprehensive payment link data from payment intents and configurations
- **Secure Flow Initiation**: Handles secure payment link rendering with domain validation
- **Open Flow Initiation**: Manages regular (non-secure) payment link rendering
- **Link Status Management**: Checks expiration and determines active/expired status
- **Configuration Management**: Handles theming, branding, and UI configuration with priority-based inheritance

#### Key Functions

```rust
// Retrieve a payment link by its ID
pub async fn retrieve_payment_link(
    state: SessionState,
    payment_link_id: String,
) -> RouterResponse<RetrievePaymentLinkResponse>

// Initiate secure payment link flow with domain validation
pub async fn initiate_secure_payment_link_flow(
    state: SessionState,
    platform: domain::Platform,
    merchant_id: MerchantId,
    payment_id: PaymentId,
    request_headers: &header::HeaderMap,
) -> RouterResponse<PaymentLinkFormData>

// Check payment link status based on expiry time
pub fn check_payment_link_status(
    payment_link_expiry: PrimitiveDateTime,
) -> PaymentLinkStatus
```

### Security Validator (`validator.rs`)

The validator module ensures secure payment links are only accessed from authorized domains:

- **Domain Validation**: Verifies request origin against allowed domains
- **Header Validation**: Checks `sec-fetch-dest`, `origin`, and `referer` headers
- **Secure Link Verification**: Ensures secure links have proper configuration
- **Access Control**: Prevents unauthorized access to payment links

```rust
pub fn validate_secure_payment_link_render_request(
    request_headers: &header::HeaderMap,
    payment_link: &PaymentLink,
    payment_link_config: &PaymentLinkConfig,
) -> RouterResult<()>
```

### Payment Link Library (`payment_link/src/lib.rs`)

The library provides utilities for rendering payment links:

- **CSS Generation**: Dynamic styling based on configuration
- **JavaScript Generation**: Client-side script injection
- **Meta Tags**: SEO and social media optimization
- **Template Rendering**: HTML template processing
- **WASM Support**: Browser-compatible compilation target

### Style Generator (`css_generator.rs`)

Generates dynamic CSS for payment link theming:

- **Color Scheme**: Primary color customization
- **UI Rules**: Dynamic CSS rule injection
- **CamelCase Conversion**: Transforms property names to kebab-case
- **Validation**: Ensures CSS selector validity

```rust
pub fn get_css_script(payment_link_config: &PaymentLinkConfig) -> Result<String, PaymentLinkError>
```

### JavaScript Generator (`js_generator.rs`)

Handles client-side JavaScript generation:

- **Data Serialization**: Converts payment data to JSON
- **URL Encoding**: Safely encodes data for injection
- **Window Variable**: Exposes payment details via `window.__PAYMENT_DETAILS`

```rust
pub fn get_js_script(payment_details: &PaymentLinkData) -> Result<String, PaymentLinkError>
```

### Meta Tags Generator (`meta_tags.rs`)

Generates Open Graph meta tags for social media sharing:

- **Title Tag**: Merchant name for social previews
- **Description Tag**: Payment description for context

## Configuration System

The module implements a sophisticated configuration system with priority-based inheritance:

1. **Payment Creation Config**: Highest priority, set during payment creation
2. **Business Config**: Merchant-specific configurations
3. **System Defaults**: Fallback values when not specified

### Configuration Priority Flow

```mermaid
graph TD
    A[Payment Create Config] -->|Higher Priority| B[Business Config]
    B -->|Lower Priority| C[System Defaults]
    
    D[Theme Config] --> E[Logo]
    D --> F[Seller Name]
    D --> G[SDK Layout]
    D --> H[UI Rules]
    D --> I[Custom Messages]
```

## Data Flow Architecture

```mermaid
sequenceDiagram
    participant Client
    participant Router
    participant Storage
    participant Validator
    
    Client->>Router: Request Payment Link
    Router->>Storage: Fetch Payment Intent
    Router->>Storage: Fetch Payment Link
    Router->>Storage: Fetch Business Profile
    
    alt Secure Link
        Router->>Validator: Validate Request Headers
        Validator->>Router: Domain Validation Result
    end
    
    Router->>Router: Form Payment Link Data
    Router->>Router: Generate CSS/JS Scripts
    Router->>Client: Return Payment Link Form
```

## Payment Link States

The module manages payment links through several states:

- **Active**: Link is valid and can accept payments
- **Expired**: Link has passed its expiry time
- **Terminal**: Payment is in a final state (Success, Failed, Cancelled)
- **Processing**: Payment is being processed

## Error Handling

Comprehensive error handling throughout the module:

- **Missing Required Fields**: Validation for essential fields
- **Invalid Data**: Proper parsing and validation errors
- **Access Control**: Security-related access denials
- **Conversion Errors**: Amount and data conversion failures

## Security Features

### Domain Validation

Secure payment links implement strict domain validation:

- Allowed domains configuration
- Origin and referer header checking
- Sec-fetch-dest validation for iframe context

### Test Mode Restrictions

Special handling for test environments:

- Custom terms and conditions require test mode
- Production restrictions for test configurations
- Domain validation bypass for testing

## Integration Points

The module integrates with several system components:

- **Payment Processing**: Links to payment intents and attempts
- **User Management**: Merchant and business profile data
- **Storage**: Database operations for persistence
- **Configuration**: Theming and branding settings

## References

- Core implementation: `hyperswitch/crates/router/src/core/payment_link.rs`
- Security validation: `hyperswitch/crates/router/src/core/payment_link/validator.rs`
- Rendering utilities: `hyperswitch/crates/payment_link/src/lib.rs`
- CSS generation: `hyperswitch/crates/payment_link/src/css_generator.rs`
- JavaScript generation: `hyperswitch/crates/payment_link/src/js_generator.rs`
- Meta tags: `hyperswitch/crates/payment_link/src/meta_tags.rs`