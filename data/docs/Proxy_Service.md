
# Proxy Service Documentation

## Overview

The Proxy Service module provides core functionality for handling proxy requests within the Hyperswitch router. It enables secure token-based request forwarding with dynamic token interpolation from vault data, supporting both payment method and tokenization-based operations.

## Key Components

### Core Proxy Handler

The main entry point is the `proxy_core` function located in `proxy.rs`, which orchestrates the entire proxy request lifecycle:

1. **Request Processing**: Extracts proxy records based on token type
2. **Vault Data Retrieval**: Fetches sensitive data from secure vault storage
3. **Token Interpolation**: Dynamically replaces template tokens with vault values
4. **Request Execution**: Forwards the processed request to the destination URL

### Token Types

The system supports two primary token types defined in `utils.rs`:

- **PaymentMethodId**: Uses payment method records for token resolution
- **TokenizationId**: Uses tokenization records for token resolution

#### Token Reference Syntax

Tokens follow the template pattern: `{{ $field_name }}` where `field_name` corresponds to vault data fields.

### Data Structures

#### ProxyRequestWrapper
Wraps proxy requests and provides methods for extracting request components:
- `get_headers()`: Extracts HTTP headers with masking support
- `get_destination_url()`: Returns the target URL
- `get_method()`: Returns the HTTP method

#### ProxyRecord Enum
Represents different types of proxy records:
```rust
pub enum ProxyRecord {
    PaymentMethodRecord(Box<domain::PaymentMethod>),
    TokenizationRecord(Box<domain::Tokenization>),
}
```

## Data Flow

```mermaid
graph TD
    A[Proxy Request] --> B{Token Type}
    B -->|PaymentMethodId| C[Fetch Payment Method Record]
    B -->|TokenizationId| D[Fetch Tokenization Record]
    C --> E[Extract Vault ID & Customer ID]
    D --> E
    E --> F[Retrieve Vault Data]
    F --> G[Interpolate Tokens in Request Body]
    G --> H[Execute Proxy Request]
    H --> I[Return Response]
```

## Core Processes

### Token Interpolation

The system recursively processes JSON values to replace token references:

1. **Objects**: Processes each value recursively
2. **Strings**: Detects and replaces token references using `{{ $field_name }}` syntax
3. **Primitive Values**: Passed through unchanged

The interpolation logic uses the `find_field_recursively_in_vault_data` function to locate field values within nested vault data structures.

### Vault Data Access

Based on the token type, the system accesses vault data differently:

#### Payment Method Records
- Retrieves payment method data using `retrieve_payment_method_from_vault_internal`
- Serializes vault response data for interpolation

#### Tokenization Records  
- Uses `retrieve_value_from_vault` with vault and customer IDs
- Extracts the "data" field from vault response

### Request Execution

The `execute_proxy_request` function constructs and sends HTTP requests:

1. **Request Building**: Creates HTTP request with method, headers, URL, and processed body
2. **API Call**: Uses `call_connector_api` for actual request execution
3. **Error Handling**: Comprehensive error context and logging

## Error Handling

The module implements robust error handling with contextual information:

- **Vault Data Errors**: Clear messages when vault fields are missing
- **Request Failures**: Detailed error context for API call failures
- **Parsing Errors**: Structured error reporting for token and response parsing

## Integration Points

The Proxy Service integrates with:

- **Vault Service**: For secure data retrieval and storage
- **Payment Methods Module**: For payment method record handling
- **Connector APIs**: For actual request execution
- **Logging System**: For comprehensive request/response tracking

## References

- Core proxy implementation: `hyperswitch/crates/router/src/core/proxy.rs`
- Proxy utilities and token parsing: `hyperswitch/crates/router/src/core/proxy/utils.rs`