
# Router Core Authentication

The Router Core Authentication module manages the core authentication flows for payment processing, including pre-authentication, authentication, and post-authentication operations. This module handles 3D Secure (3DS) authentication flows, manages authentication state, and coordinates with external authentication connectors.

## Overview

The authentication module provides three main authentication flows:
- **Pre-authentication**: Initial validation and version checking
- **Authentication**: Main 3DS authentication flow
- **Post-authentication**: Final status verification and cleanup

```mermaid
graph TD
    A[Pre-authentication] --> B{3DS Version Check}
    B -->|Supported| C[Authentication Flow]
    B -->|Not Supported| D[Skip Authentication]
    C --> E[3DS Challenge/Validation]
    E --> F[Post-authentication]
    F --> G[Authentication Store Update]
    G --> H[CAVV Tokenization]
```

## Core Components

### Main Authentication Functions

#### `perform_authentication`
Handles the main authentication flow after pre-authentication is complete. This function:

- Constructs authentication router data with payment details, addresses, and browser information
- Makes the authentication call to the external connector
- Updates authentication trackers with response data
- Returns the authentication response

**Source**: [`authentication.rs`](hyperswitch/crates/router/src/core/authentication.rs)

#### `perform_pre_authentication`
Initial authentication flow that validates 3DS support:

- Creates a new authentication record
- Handles version checking for 3DS 2.0+ support
- Performs pre-authentication calls if separate version calls are required
- Updates authentication with initial data

**Source**: [`authentication.rs`](hyperswitch/crates/router/src/core/authentication.rs)

#### `perform_post_authentication`
Final verification step:

- Fetches authentication status from connectors with pull mechanism
- Handles webhook-based authentication updates
- Retrieves tokenized CAVV data from vault
- Returns complete authentication store

**Source**: [`authentication.rs`](hyperswitch/crates/router/src/core/authentication.rs)

### Data Transformers

The transformers module handles conversion between different data formats:

#### Router Data Construction
- `construct_authentication_router_data`: Builds request data for main authentication
- `construct_pre_authentication_router_data`: Creates data for pre-authentication calls
- `construct_post_authentication_router_data`: Constructs post-authentication requests

**Source**: [`transformers.rs`](hyperswitch/crates/router/src/core/authentication/transformers.rs)

#### Status Transformations
- Converts transaction statuses to authentication statuses
- Maps connector responses to internal authentication states

### Authentication Types

The types module defines core authentication data structures:

- `PreAuthenticationData`: Contains pre-authentication flow information
- `AcquirerDetails`: Acquirer-specific information for authentication
- `ExternalThreeDSConnectorMetadata`: Connector-specific 3DS metadata
- `ThreeDsMethodData`: 3DS method URL and challenge data

**Source**: [`types.rs`](hyperswitch/crates/router/src/core/authentication/types.rs)

### Utility Functions

The utils module provides essential helper functions:

#### `create_new_authentication`
Creates a new authentication record with:
- Generated authentication ID and client secret
- Initial status tracking
- Merchant and profile association

#### `update_trackers`
Updates authentication state based on connector responses:
- Handles different response types (PreAuth, AuthN, PostAuth)
- Stores authentication values in vault
- Updates authentication status and metadata

#### `do_auth_connector_call`
Executes authentication calls to external connectors with proper error handling.

**Source**: [`utils.rs`](hyperswitch/crates/router/src/core/authentication/utils.rs)

## Data Flow

1. **Initiation**: Pre-authentication flow begins with card/token validation
2. **Version Check**: Determines 3DS support and maximum version
3. **Authentication**: Performs 3DS challenge/verification
4. **Tokenization**: Stores CAVV and authentication values securely
5. **Completion**: Final status verification and store updates

## Key Features

- **3DS Version Support**: Handles 3DS 1.0, 2.1, and 2.2 versions
- **Secure Tokenization**: Stores authentication values in encrypted vault
- **Connector Abstraction**: Works with multiple authentication connectors
- **Status Tracking**: Comprehensive authentication state management
- **Error Handling**: Robust error recovery and status updates

## Error Handling

The module provides detailed error handling for:
- Connector communication failures
- Invalid authentication data
- Storage operation failures
- Version incompatibility issues

All errors are properly propagated with context for debugging and recovery.

## Integration Points

This module integrates with:
- Payment methods for card data processing
- Vault service for secure token storage
- Connector services for authentication calls
- Storage layer for authentication state persistence