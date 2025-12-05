
# Router Core Files Management

The Router Core Files Management module provides comprehensive file handling capabilities within the HyperSwitch payment processing system. This module manages the complete lifecycle of files including creation, storage, retrieval, and deletion, with specialized support for dispute evidence files and integration with multiple storage providers.

## Overview

The module implements a two-tier storage architecture that can either store files directly through the router's built-in storage client or delegate storage to external payment connectors. Files are managed through metadata records that track file locations, availability, and provider information.

## Core Components

### Main Module (`files.rs`)

The main module defines three core operations:

#### File Creation
```rust
pub async fn files_create_core(
    state: SessionState,
    platform: domain::Platform,
    create_file_request: api::CreateFileRequest,
) -> RouterResponse<files::CreateFileResponse>
```

The file creation process follows this workflow:
1. Validates the file upload request through helper functions
2. Generates a unique file ID and constructs a file key
3. Creates initial metadata record with `available: false`
4. Uploads the file to appropriate storage provider
5. Updates metadata with provider information and sets `available: true`

#### File Deletion
```rust
pub async fn files_delete_core(
    state: SessionState,
    platform: domain::Platform,
    req: api::FileId,
) -> RouterResponse<serde_json::Value>
```

Deletion involves:
1. Removing the file from storage provider using helper functions
2. Deleting the metadata record from the database

#### File Retrieval
```rust
pub async fn files_retrieve_core(
    state: SessionState,
    platform: domain::Platform,
    req: api::FileRetrieveRequest,
) -> RouterResponse<serde_json::Value>
```

Retrieval process:
1. Fetches file metadata from database
2. Retrieves actual file data from storage provider
3. Returns file with appropriate MIME type

### Helper Module (`files/helpers.rs`)

The helpers module contains utility functions for file operations and validation:

#### Validation Functions
- **`validate_file_upload`**: Validates file uploads based on purpose (e.g., dispute evidence)
- **File type and size validation** through connector-specific validation rules

#### Storage Provider Abstraction
- **`upload_and_get_provider_provider_file_id_profile_id`**: Handles file upload to either router storage or connector storage
- **`retrieve_file_from_connector`**: Retrieves files from external connectors
- **`delete_file_using_file_id`**: Deletes files from appropriate storage provider

#### Multi-part Form Processing
```rust
pub async fn read_string(field: &mut Field) -> Option<String>
pub async fn get_file_purpose(field: &mut Field) -> Option<api::FilePurpose>
```

## Data Flow Architecture

```mermaid
graph TD
    A[Client Request] --> B[File Creation Core]
    B --> C[Validate File Upload]
    C --> D[Create Metadata Record]
    D --> E[Upload to Storage Provider]
    E --> F{Storage Type}
    F -->|Router Storage| G[S3/Router Storage]
    F -->|Connector Storage| H[External Connector]
    G --> I[Update Metadata]
    H --> I
    I --> J[Return File ID]
    
    K[Retrieve Request] --> L[File Retrieve Core]
    L --> M[Fetch Metadata]
    M --> N[Get File from Provider]
    N --> O{Provider Type}
    O -->|Router| P[Router Storage Client]
    O -->|Connector| Q[Connector API Call]
    P --> R[Return File Data]
    Q --> R
```

## File Purposes and Validation

The system supports different file purposes with specific validation rules:

### Dispute Evidence
- Requires a valid dispute ID
- Validates file size and type through dispute's connector
- Associates file with payment intent and attempt records

## Error Handling

The module implements comprehensive error handling with specific error types:
- `FileNotFound`: When metadata or file doesn't exist
- `FileNotAvailable`: When file exists but is not accessible
- `FileValidationFailed`: When file doesn't meet connector requirements
- `FileProviderNotSupported`: When attempting operations on unsupported providers

## Storage Provider Support

### Router Storage
- Direct upload to router's S3-compatible storage
- Full CRUD operations support
- Managed through `file_storage_client`

### Connector Storage
- Payment connector-specific file storage
- Limited to connectors supporting file storage module
- Requires payment intent and attempt context for uploads

## Key Features

1. **Dual Storage Architecture**: Supports both router-managed and connector-managed file storage
2. **Metadata Management**: Complete tracking of file lifecycle through database records
3. **Purpose-Based Validation**: Different validation rules based on file purpose (e.g., dispute evidence)
4. **Connector Integration**: Seamless integration with payment processing connectors
5. **Error Resilience**: Comprehensive error handling with detailed error contexts

## References

- [Core Module Implementation](hyperswitch/crates/router/src/core/files.rs)
- [Helper Functions](hyperswitch/crates/router/src/core/files/helpers.rs)