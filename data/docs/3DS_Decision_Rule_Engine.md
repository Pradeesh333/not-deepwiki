
# 3DS Decision Rule Engine

## Overview

The 3DS Decision Rule Engine module implements a sophisticated authentication flow system that evaluates whether 3D Secure (3DS) authentication should be required for payment transactions. This engine uses a rule-based approach with DSL (Domain-Specific Language) interpreter to make authentication decisions while ensuring compliance with PSD2 regulations.

## Key Components

### Core Engine (`three_ds_decision_rule.rs`)

The main engine provides the primary interface for executing 3DS decision rules:

- **`execute_three_ds_decision_rule`**: The public async function that serves as the entry point for decision rule execution
- **`get_three_ds_decision_rule_output`**: Core logic function that retrieves, parses, and executes the decision algorithm
- **`Algorithm`**: Data structure for storing the DSL program definition

### Utilities (`utils.rs`)

The utilities module provides essential support functions:

- **PSD2 Validation Logic**: Ensures compliance with European Payment Services Directive 2 requirements
- **Type Transformers**: Convert between API models and DSL interpreter input formats
- **Country Validation**: Checks whether issuers and acquirers are in PSD2-regulated regions

## Data Flow

```mermaid
graph TD
    A[Execute Request] --> B[Retrieve Routing Algorithm]
    B --> C[Parse DSL Program]
    C --> D[Transform Request to DSL Input]
    D --> E[Execute DSL Interpreter]
    E --> F[Apply PSD2 Validations]
    F --> G[Return Final Decision]
    H[PSD2 Countries Check] --> F
    I[Issuer/Acquirer Validation] --> F
```

## Core Flow

1. **Request Reception**: The engine receives a `ThreeDsDecisionRuleExecuteRequest` containing payment details, issuer information, acquirer data, and customer device information.

2. **Algorithm Retrieval**: The system retrieves the routing algorithm from the database using the provided `routing_id` and merchant identifier.

3. **DSL Program Parsing**: The stored algorithm data is parsed into an executable DSL program using the Euclid interpreter backend.

4. **Input Transformation**: Request data is transformed into the DSL interpreter's expected input format through type converters.

5. **Rule Execution**: The DSL interpreter executes the program with the transformed input to produce an initial 3DS decision.

6. **PSD2 Validation**: The decision is validated against PSD2 requirements, which may override the original decision based on geographical compliance rules.

## PSD2 Compliance Logic

The engine implements critical PSD2 compliance rules:

### When Both Issuer and Acquirer are in PSD2 Regions
- `NoThreeDs` decisions are overridden to `ChallengeRequested`
- Other decisions remain unchanged

### When PSD2 Doesn't Apply
- `NoThreeDs` decisions are preserved
- All exemption decisions are converted to `ChallengeRequested` since exemptions are only valid in PSD2 regions

## Type System

The module uses a robust type system with the following key transformations:

### API to DSL Input Conversions
- `PaymentData` → `PaymentInput`
- `PaymentMethodMetaData` → `PaymentMethodInput`
- `CustomerDeviceData` → `CustomerDeviceDataInput`
- `IssuerData` → `IssuerDataInput`
- `AcquirerData` → `AcquirerDataInput`

### Decision Types
The engine works with `ThreeDSDecision` enum values that represent different authentication requirements:
- `NoThreeDs`: No 3DS authentication required
- `ChallengeRequested`: Challenge authentication required
- Various exemption types (with PSD2 validation applied)

## Error Handling

The engine implements comprehensive error handling with:
- Database lookup failures
- DSL program parsing errors
- Interpreter initialization issues
- Execution time errors
- All errors are wrapped in `RouterResponse` with appropriate error contexts

## References

- Core engine implementation: [`three_ds_decision_rule.rs`](hyperswitch/crates/router/src/core/three_ds_decision_rule.rs)
- Utilities and transformers: [`utils.rs`](hyperswitch/crates/router/src/core/three_ds_decision_rule/utils.rs)