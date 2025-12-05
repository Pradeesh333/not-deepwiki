
# Router Authentication Types

This module defines the internal data structures and type aliases for authentication flows within the hyperswitch router system. The authentication types enable secure communication between the router and external payment connectors through various authentication mechanisms.

## Overview

The router authentication system supports multiple authentication flows through a unified interface. These types abstract the complexity of different authentication methods while providing type-safe routing of authentication requests and responses.

## Key Type Definitions

### Core Router Data Types

The module defines several specialized RouterData types for different authentication operations:

- **`PreAuthNRouterData`**: Handles pre-authentication routing with `PreAuthNRequestData` requests and `AuthenticationResponseData` responses
- **`PreAuthNVersionCallRouterData`**: Specialized for pre-authentication version calls
- **`ConnectorAuthenticationRouterData`**: Manages standard connector authentication flows
- **`ConnectorPostAuthenticationRouterData`**: Handles post-authentication operations

### Connector Integration Types

Dynamic trait objects for connector integrations:

- **`ConnectorAuthenticationType`**: Trait object for authentication integration
- **`ConnectorPostAuthenticationType`**: Trait object for post-authentication integration  
- **`ConnectorPreAuthenticationType`**: Trait object for pre-authentication integration
- **`ConnectorPreAuthenticationVersionCallType`**: Trait object for pre-authentication version call integration

## Re-exported Types

The module re-exports core authentication data structures from the domain models:

### Request Data Types
- **`AcquirerDetails`**: Contains acquirer-specific information
- **`ChallengeParams`**: Authentication challenge parameters
- **`ConnectorAuthenticationRequestData`**: Data for connector authentication requests
- **`ConnectorPostAuthenticationRequestData`**: Data for post-authentication requests
- **`PreAuthNRequestData`**: Pre-authentication request data
- **`PreAuthenticationData`**: Generic pre-authentication data structure

### Response and Flow Types
- **`AuthenticationResponseData`**: Standard authentication response structure
- **`AuthNFlowType`**: Enumeration of supported authentication flow types

## Architecture Flow

```mermaid
graph TD
    A[Client Request] --> B[Router Data Type Selection]
    B --> C{Authentication Type}
    C -->|Pre-Auth| D[PreAuthNRouterData]
    C -->|Standard Auth| E[ConnectorAuthenticationRouterData]
    C -->|Post-Auth| F[ConnectorPostAuthenticationRouterData]
    
    D --> G[ConnectorPreAuthenticationType]
    E --> H[ConnectorAuthenticationType]
    F --> I[ConnectorPostAuthenticationType]
    
    G --> J[Connector Integration]
    H --> J
    I --> J
    
    J --> K[Connector API]
    K --> L[AuthenticationResponseData]
    L --> M[Client Response]
```

## Usage Patterns

These types are typically used in the router's authentication handling logic where:

1. Incoming authentication requests are wrapped in appropriate RouterData types
2. The router dispatches to the correct connector integration based on the authentication flow
3. Responses are standardized through AuthenticationResponseData
4. Type safety is maintained throughout the authentication pipeline

The type system ensures that authentication requests and responses are properly matched and that connector integrations implement the correct interfaces for their supported authentication methods.

## References

- Source: `hyperswitch/crates/router/src/types/authentication.rs`
- Dependencies: `hyperswitch_domain_models`, internal `api` and `services` modules