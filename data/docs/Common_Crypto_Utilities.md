
# Common Crypto Utilities

The Common Crypto Utilities module provides a comprehensive suite of cryptographic operations for secure data handling, including message signing, signature verification, encryption/decryption, hash generation, and cryptographically secure random data generation.

## Overview

This module implements various cryptographic algorithms through a trait-based architecture, allowing for consistent interfaces across different cryptographic operations. It leverages the `ring` crate for cryptographic primitives and provides implementations for both modern and legacy algorithms.

## Core Architecture

### Trait System

The module defines several key traits that standardize cryptographic operations:

- **`SignMessage`**: For generating cryptographic signatures
- **`VerifySignature`**: For verifying message signatures
- **`EncodeMessage`**: For encrypting messages
- **`DecodeMessage`**: For decrypting messages
- **`GenerateDigest`**: For creating hash digests

```rust
pub trait SignMessage {
    fn sign_message(
        &self,
        _secret: &[u8],
        _msg: &[u8],
    ) -> CustomResult<Vec<u8>, errors::CryptoError>;
}
```

### Algorithm Implementations

The module provides implementations for various cryptographic algorithms:

#### Hash-based Message Authentication Codes (HMAC)
- **HmacSha1**: HMAC with SHA-1 (for legacy use)
- **HmacSha256**: HMAC with SHA-256
- **HmacSha512**: HMAC with SHA-512

#### Hash Functions
- **Sha256**: SHA-256 hash function
- **Sha512**: SHA-512 hash function
- **Md5**: MD5 hash (for legacy compatibility)
- **Blake3**: Blake3 hash with key derivation

#### Encryption Algorithms
- **GcmAes256**: AES-256 in GCM mode with automatic nonce management
- **TripleDesEde3CBC**: Triple DES in CBC mode (OpenSSL feature)

#### Signature Algorithms
- **Ed25519**: Ed25519 digital signatures
- **RsaPssSha256**: RSA-PSS with SHA-256
- **RsaSha256**: RSA with SHA-256 verification

#### No-Op Algorithm
- **NoAlgorithm**: Pass-through implementation for testing scenarios

## Key Components

### Nonce Management

The `NonceSequence` struct provides secure nonce generation for GCM encryption:

```rust
struct NonceSequence(u128);

impl NonceSequence {
    fn new() -> Result<Self, ring::error::Unspecified> {
        // Generates cryptographically secure random 96-bit nonce
    }
}
```

### Encryptable Wrapper

The `Encryptable<T>` wrapper stores both masked and encrypted versions of sensitive data:

```rust
#[derive(Debug, Clone)]
pub struct Encryptable<T: Clone> {
    inner: T,
    encrypted: Secret<Vec<u8>, EncryptionStrategy>,
}
```

### Type Aliases

Convenient type aliases for common encrypted data types:
- `OptionalEncryptableSecretString`
- `OptionalEncryptableName`
- `OptionalEncryptableEmail`
- `OptionalEncryptablePhone`
- `EncryptableName`
- `EncryptableEmail`

## Usage Examples

### HMAC-SHA256 Signing

```rust
use crate::crypto::{HmacSha256, SignMessage};

let message = b"{"type":"payment_intent"}";
let secret = b"hmac_secret_1234";
let signature = HmacSha256.sign_message(secret, message)?;
```

### GCM-AES256 Encryption

```rust
use crate::crypto::{GcmAes256, EncodeMessage, DecodeMessage};

let plaintext = b"sensitive data";
let key = &[
    0x00, 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07,
    0x08, 0x09, 0x0a, 0x0b, 0x0c, 0x0d, 0x0e, 0x0f,
    0x00, 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07,
    0x08, 0x09, 0x0a, 0x0b, 0x0c, 0x0d, 0x0e, 0x0f,
];

let encrypted = GcmAes256.encode_message(key, plaintext)?;
let decrypted = GcmAes256.decode_message(key, encrypted.into())?;
```

### Random Data Generation

```rust
use crate::crypto::{
    generate_cryptographically_secure_random_string,
    generate_cryptographically_secure_random_bytes
};

// Generate random string
let random_str = generate_cryptographically_secure_random_string(32);

// Generate random bytes
let random_bytes: [u8; 32] = generate_cryptographically_secure_random_bytes();
```

## Security Considerations

### Algorithm Recommendations

- **Preferred Algorithms**: Use HMAC-SHA256/512, SHA-256/512, Ed25519, and GCM-AES256 for new implementations
- **Legacy Algorithms**: HMAC-SHA1 and MD5 are provided for compatibility but should be avoided in new code
- **Key Management**: Ensure proper key lifecycle management and secure storage

### Best Practices

1. **Nonce Reuse**: The GCM implementation prevents nonce reuse through sequence numbers
2. **Constant-Time Operations**: All verification operations use constant-time comparisons
3. **Secure Random Generation**: All random data uses cryptographically secure RNGs
4. **Memory Safety**: Sensitive data is wrapped in `Secret` types with appropriate strategies

## Data Flow

```mermaid
graph TD
    A[Input Data] --> B{Operation Type}
    
    B -->|Signing| C[SignMessage Trait]
    B -->|Verification| D[VerifySignature Trait]
    B -->|Encryption| E[EncodeMessage Trait]
    B -->|Decryption| F[DecodeMessage Trait]
    B -->|Hashing| G[GenerateDigest Trait]
    
    C --> H[Algorithm Implementation]
    D --> H
    E --> H
    F --> H
    G --> H
    
    H --> I[Crypto Operation]
    I --> J[Output/Result]
    
    K[Random Generation] --> L[CSPRNG]
    L --> M[Random Bytes/String]
```

## Error Handling

The module uses a structured error system with `CustomResult<T, errors::CryptoError>`, providing detailed error context for debugging and logging purposes.

## Testing

Comprehensive test coverage includes:
- Known answer tests (KATs) for encryption algorithms
- Roundtrip tests for all encoding/decoding operations
- Signature verification with both valid and invalid signatures
- Cross-validation against reference implementations

## References

- [crypto.rs](hyperswitch/crates/common_utils/src/crypto.rs) - Main implementation file
- Ring cryptographic library documentation
- NIST Special Publication 800-38D for GCM mode
- RFC 8032 for Ed25519 signatures