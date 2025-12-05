
# Router Core Chat Module

The Router Core Chat module manages chat conversations and integrates with Hyperswitch AI workflows. This module provides functionality for processing chat requests, interacting with AI services, and managing chat conversation history with proper encryption and authorization controls.

## Overview

The chat module serves as the core component for handling AI-powered chat interactions within the Hyperswitch system. It orchestrates communication between client applications and the Hyperswitch AI service while ensuring secure data handling, proper authorization, and conversation persistence.

## Key Components

### Core Functions

#### `get_data_from_hyperswitch_ai_workflow`

Processes chat requests by forwarding them to the Hyperswitch AI service and asynchronously storing the interaction for future reference.

**Key Features:**
- Validates user roles and permissions
- Constructs and forwards requests to AI service
- Handles session management via `X_CHAT_SESSION_ID` header
- Asynchronously persists chat interactions
- Implements proper error handling and logging

#### `list_chat_conversations`

Retrieves and decrypts historical chat conversations with strict access controls.

**Key Features:**
- Enforces internal role-only access
- Implements pagination with configurable limits
- Decrypts stored user queries and responses using AES-256 GCM
- Handles encryption key management with fallback mechanisms

## Data Flow Architecture

```mermaid
graph TD
    A[Client Request] --> B[Chat Router Core]
    B --> C[Role Validation]
    C --> D[AI Service Request]
    D --> E[AI Service Response]
    E --> F[Client Response]
    E --> G[Async Storage]
    G --> H[Encrypted DB Storage]
    
    I[List Request] --> J[Internal Role Check]
    J --> K[DB Query Encrypted Data]
    K --> L[Decrypt Conversations]
    L --> M[Return Decrypted Data]
    
    style B fill:#e1f5fe
    style D fill:#fff3e0
    style H fill:#ffebee
```

## Security Architecture

The module implements multiple layers of security:

### Encryption
- **User Queries**: Encrypted using AES-256 GCM encryption before storage
- **AI Responses**: Serialized and encrypted before database persistence
- **Key Management**: Hex-encoded encryption keys with decoding fallback

### Authorization
- **Role-Based Access**: Validates user roles via `RoleInfo`
- **Internal Restrictions**: `list_chat_conversations` restricted to internal roles only
- **Tenant Isolation**: Ensures data access within tenant boundaries

## Request Processing Flow

### Chat Request Processing

1. **Authentication**: Extracts user information from authentication token
2. **Role Validation**: Retrieves and validates role information
3. **Request Construction**: Builds request with contextual data:
   - User query message
   - Organization, merchant, and profile IDs
   - Entity type from role information
4. **AI Service Integration**: Forwards request to Hyperswitch AI webhook
5. **Response Handling**: Returns AI response to client immediately
6. **Async Persistence**: Spawns background task to store encrypted interaction

### Conversation Retrieval

1. **Authorization Check**: Ensures only internal roles can access conversations
2. **Database Query**: Retrieves paginated encrypted interactions
3. **Decryption Process**: 
   - Decodes encryption key from hex format
   - Decrypts user queries (UTF-8 strings)
   - Decrypts and deserializes AI responses (JSON)
4. **Response Assembly**: Constructs decrypted conversation list

## Error Handling

The module implements comprehensive error handling with specific error types:

- **`ChatErrors::InternalServerError`**: System-level failures
- **`ChatErrors::UnauthorizedAccess`**: Permission violations
- **Network Errors**: HTTP client communication failures
- **Decryption Errors**: Data protection failures

All errors include printable context for debugging and logging.

## Configuration Dependencies

The module relies on several configuration parameters:

- `hyperswitch_ai_host`: Base URL for AI service webhook
- `encryption_key`: Hex-encoded key for data encryption/decryption
- Timeouts for AI service communication
- Default pagination limits and offsets

## Async Operations

The module leverages asynchronous operations for:

- External AI service communication
- Database operations for conversation storage and retrieval
- Background task spawning for non-blocking persistence

## References

- [hyperswitch/crates/router/src/core/chat.rs](hyperswitch/crates/router/src/core/chat.rs) - Core implementation of chat functionality