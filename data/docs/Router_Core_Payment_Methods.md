
# Router Core Payment Methods Documentation

## Overview

The Router Core Payment Methods module provides comprehensive functionality for managing payment methods within the Hyperswitch payment processing system. This module handles the complete lifecycle of payment methods including creation, tokenization, storage, retrieval, updates, deletion, and session management with support for both internal and external vaults.

## Architecture

```mermaid
graph TB
    A[Client Request] --> B[Payment Method Router]
    B --> C{Payment Method Type}
    C -->|Card| D[Card Handler]
    C -->|Bank| E[Bank Handler]
    C -->|Wallet| F[Wallet Handler]
    
    D --> G[Tokenization Service]
    D --> H[Vault Service]
    
    G --> I[Network Tokenization]
    G --> J[PSP Tokenization]
    
    H --> K[Internal Vault]
    H --> L[External Vault]
    
    I --> M[Token Service API]
    J --> N[Connector APIs]
    
    K --> O[Encrypted Storage]
    L --> P[External Provider]
    
    B --> Q[Database Layer]
    Q --> R[Payment Methods Table]
    Q --> S[Payment Tokens]
    Q --> T[Session Data]
```

## Core Components

### Main Module (`payment_methods.rs`)

The central orchestrator that provides:
- **Payment Method Lifecycle Management**: Complete CRUD operations for payment methods
- **Token Handling**: Support for temporary, permanent, and network tokens
- **Session Management**: Payment method collection sessions with expiration
- **Vault Integration**: Both internal and external vault storage options
- **Validation**: Comprehensive validation for payment method data

Key functions include:
- `create_payment_method_core()`: Core payment method creation with vaulting
- `retrieve_payment_method()`: Secure retrieval with token validation
- `update_payment_method_core()`: Payment method updates with re-vaulting
- `delete_payment_method_core()`: Secure deletion with vault cleanup
- `payment_methods_session_*()`: Session lifecycle management

### Tokenization Module (`tokenize/`)

Handles payment method tokenization with two main approaches:

#### Network Tokenization
- Converts card details to network tokens for enhanced security
- Integrates with external tokenization services
- Supports token status checking and lifecycle management

#### PSP Tokenization
- Single-use and multi-use token generation
- Connector-specific token management
- Token reference tracking

### Card Management (`cards.rs`)

Comprehensive card handling including:
- **Card Validation**: Expiry, BIN lookup, network validation
- **Vault Operations**: Store, retrieve, update, delete cards
- **Encryption**: Secure card data handling with merchant keys
- **Network Token Support**: Tokenization and detokenization

### Network Tokenization (`network_tokenization.rs`)

Manages network token lifecycle:
- Token generation requests
- Token status verification
- Token expiration handling
- Integration with token service providers

### Access Token Management (`access_token.rs`)

Handles connector authentication:
- Access token generation and refresh
- Token caching for performance
- Error handling for token failures

## Data Flow

### Payment Method Creation Flow

1. **Request Validation**: Validate payment method data and customer
2. **BIN Lookup**: Fetch card details from BIN if available
3. **Tokenization**: Generate network tokens if enabled
4. **Vault Storage**: Store in internal or external vault
5. **Database Storage**: Save payment method metadata
6. **Response Generation**: Return secure payment method details

### Payment Method Retrieval Flow

1. **Authentication**: Validate client secret or token
2. **Permission Check**: Verify customer/merchant access
3. **Vault Fetch**: Retrieve encrypted data from vault
4. **Decryption**: Decrypt sensitive data using merchant keys
5. **Token Generation**: Generate appropriate tokens for usage
6. **Response**: Return masked payment method details

### Payment Method Update Flow

1. **Validation**: Validate update permissions and data
2. **Vault Update**: Update card details in vault
3. **Re-tokenization**: Generate new tokens if needed
4. **Database Sync**: Update payment method metadata
5. **Cleanup**: Remove old tokens and temporary data

## Key Features

### Security
- **End-to-end Encryption**: All sensitive data encrypted at rest and in transit
- **Tokenization**: Multiple tokenization strategies for different use cases
- **Access Control**: Role-based access to payment method data
- **Audit Logging**: Complete audit trail for all operations

### Vault Integration
- **Multi-Vault Support**: Internal Hyperswitch vault and external providers
- **Fingerprinting**: Duplicate payment method detection
- **Automatic Failover**: Graceful handling of vault unavailability

### Token Management
- **Flexible Token Types**: Single-use, multi-use, and network tokens
- **Token Lifecycle**: Creation, status checking, expiration handling
- **Connector Integration**: Seamless integration with payment connectors

### Session Management
- **Payment Method Collection**: Secure collection workflows
- **Expiration Handling**: Automatic cleanup of expired sessions
- **Customizable UI**: Configurable collection interfaces

## Configuration

The module supports various configuration options:
- **Vault Settings**: Internal vault TTL, external vault endpoints
- **Tokenization**: Network token service configuration
- **Security**: Encryption keys, signing configurations
- **Feature Flags**: Enable/disable specific features per merchant

## Error Handling

Comprehensive error handling for:
- **Validation Errors**: Invalid payment method data
- **Vault Errors**: Storage and retrieval failures
- **Tokenization Errors**: Service unavailability
- **Permission Errors**: Unauthorized access attempts
- **Network Errors**: Connector communication failures

## References

- [Core Module](hyperswitch/crates/router/src/core/payment_methods.rs)
- [Tokenization Module](hyperswitch/crates/router/src/core/payment_methods/tokenize.rs)
- [Card Management](hyperswitch/crates/router/src/core/payment_methods/cards.rs)
- [Network Tokenization](hyperswitch/crates/router/src/core/payment_methods/network_tokenization.rs)
- [Access Tokens](hyperswitch/crates/router/src/core/payment_methods/access_token.rs)
- [Validators](hyperswitch/crates/router/src/core/payment_methods/validator.rs)
- [Transformers](hyperswitch/crates/router/src/core/payment_methods/transformers.rs)
- [Utilities](hyperswitch/crates/router/src/core/payment_methods/utils.rs)