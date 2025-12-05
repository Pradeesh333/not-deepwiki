
# Router Core Connector Onboarding

The Connector Onboarding module orchestrates the integration of payment connectors with merchants, managing the entire lifecycle from initial setup to status synchronization and activation. This module serves as the centralized hub for connector-specific onboarding flows, with support for PayPal currently implemented and an extensible architecture for additional connectors.

## Overview

The connector onboarding system provides three primary functions:

1. **Action URL Generation** - Creates connector-specific onboarding URLs that redirect merchants to complete the connector's setup process
2. **Status Synchronization** - Retrieves and processes the onboarding status from connectors to determine integration readiness  
3. **Tracking ID Management** - Handles the generation and reset of tracking identifiers used to monitor onboarding progress

## Core Components

### Main Module (`connector_onboarding.rs`)

The primary module defines the public API endpoints and routing logic for connector onboarding operations:

- **`get_action_url`**: Generates connector-specific action URLs for merchant onboarding
- **`sync_onboarding_status`**: Synchronizes and processes onboarding status updates
- **`reset_tracking_id`**: Resets tracking identifiers for failed or retried onboarding attempts

### PayPal Implementation (`paypal.rs`)

The PayPal-specific implementation handles all interactions with PayPal's partner referral APIs:

- **Referral URL Generation**: Creates partner referral links for merchant onboarding
- **Status Monitoring**: Tracks merchant integration status through PayPal's APIs
- **Authentication Management**: Handles OAuth tokens and API credentials
- **Connector Activation**: Automatically updates merchant connector settings upon successful onboarding

## Data Flow

```mermaid
graph TD
    A[Merchant Request] --> B{Connector Type}
    B -->|PayPal| C[Generate Access Token]
    C --> D[Create Partner Referral]
    D --> E[Return Action URL]
    E --> F[Merchant Completes PayPal Flow]
    F --> G[Sync Status Request]
    G --> H[Check Merchant Status]
    H -->|Successful| I[Update Connector Settings]
    H -->|Pending/Failed| J[Return Status]
    I --> K[Activate Connector]
```

## API Operations

### Action URL Generation

The `get_action_url` function creates onboarding URLs by:

1. Validating connector existence and merchant permissions
2. Checking if the connector onboarding is enabled in configuration
3. Generating a unique tracking ID for the onboarding session
4. Routing to connector-specific URL generation logic

For PayPal, this involves:
- Generating OAuth access tokens
- Creating partner referral requests
- Extracting action URLs from PayPal's response

### Status Synchronization

The `sync_onboarding_status` function handles the complete status check workflow:

1. **Initial Validation**: Verifies connector access and retrieves tracking ID
2. **Status Retrieval**: Queries the connector's merchant integration status
3. **Status Processing**: Evaluates the onboarding state (success, pending, failed)
4. **Auto-Activation**: For successful onboarding, automatically updates connector settings
5. **Response Generation**: Returns appropriate status information to the merchant

### Tracking ID Management

The `reset_tracking_id` function allows merchants to restart the onboarding process by generating new tracking identifiers when the previous attempt failed or needs to be retried.

## Configuration and Authentication

The module relies on several configuration elements:

- **Connector Onboarding Configuration**: Enables/disables specific connector onboarding flows
- **PayPal Configuration**: Contains partner ID, client credentials, and API endpoints
- **Proxy Settings**: Manages HTTP client behavior for external API calls

Authentication is handled through:
- OAuth 2.0 token generation for PayPal APIs
- Merchant session validation for access control
- Signature-based authentication for connector activation

## Error Handling

The module implements comprehensive error handling:

- **FlowNotSupported**: Returned when attempting unsupported connector types
- **InternalServerError**: Handles API communication failures and parsing errors
- **AccountNotFound**: Indicates missing or incomplete onboarding data
- **Authentication Failures**: Manages expired or invalid access tokens

## Integration Points

The connector onboarding module integrates with:

1. **Admin Module**: For connector configuration updates and activation
2. **Authentication Service**: For user validation and session management
3. **Configuration Service**: For connector-specific settings and enablement
4. **HTTP Client Service**: For external API communication with connectors

## References

- Main module: `hyperswitch/crates/router/src/core/connector_onboarding.rs`
- PayPal implementation: `hyperswitch/crates/router/src/core/connector_onboarding/paypal.rs`