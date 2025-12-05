
# Euclid Rule Engine - Backend Documentation

## Overview

The Euclid Rule Engine is a sophisticated rule processing system designed for payment routing and connector selection logic. The engine consists of multiple backend implementations that can interpret and execute rule programs written in a domain-specific language (DSL).

## Architecture

The backend system follows a modular architecture with three main components:

1. **Input Processing** - Handles structured input data for rule evaluation
2. **Rule Interpretation** - Multiple interpreter implementations for different performance/feature needs
3. **Output Generation** - Produces connector selection results

```mermaid
graph TD
    A[BackendInput] --> B{Interpreter Type}
    B -->|AST Interpreter| C[InterpreterBackend]
    B -->|VIR Interpreter| D[VirInterpreterBackend]
    C --> E[BackendOutput]
    D --> E
    F[AST Program] --> C
    F --> G[AST Lowering]
    G --> H[DIR Program]
    H --> I[DIR Lowering]
    I --> J[VIR Program]
    J --> D
```

## Core Components

### 1. Backend Trait (`backend.rs`)

The `EuclidBackend` trait defines the common interface for all rule engine backends:

```rust
pub trait EuclidBackend<O>: Sized {
    type Error: serde::Serialize;

    fn with_program(program: ast::Program<O>) -> Result<Self, Self::Error>;
    fn execute(&self, input: BackendInput) -> Result<BackendOutput<O>, Self::Error>;
}
```

- **BackendOutput** - Contains the rule evaluation result with connector selection and optional rule name
- Supports generic output types (`O`) for different connector selection strategies

### 2. Input Structure (`backend/inputs.rs`)

The `BackendInput` struct encapsulates all payment context data:

```rust
pub struct BackendInput {
    pub metadata: Option<FxHashMap<String, String>>,
    pub payment: PaymentInput,
    pub payment_method: PaymentMethodInput,
    pub acquirer_data: Option<AcquirerDataInput>,
    pub customer_device_data: Option<CustomerDeviceDataInput>,
    pub issuer_data: Option<IssuerDataInput>,
    pub mandate: MandateData,
}
```

Key input structures:
- **PaymentInput** - Amount, currency, authentication, card details
- **PaymentMethodInput** - Payment method type and network information
- **MandateData** - Mandate-specific information for recurring payments
- **AcquirerDataInput** - Acquirer country and fraud rate
- **CustomerDeviceDataInput** - Device platform, type, and display size
- **IssuerDataInput** - Issuer name and country

### 3. AST-based Interpreter (`backend/interpreter.rs`)

The `InterpreterBackend` provides direct AST interpretation:

```rust
impl<O> EuclidBackend<O> for InterpreterBackend<O>
where
    O: Clone,
{
    type Error = types::InterpreterError;
    
    fn with_program(program: ast::Program<O>) -> Result<Self, Self::Error>
    fn execute(&self, input: inputs::BackendInput) -> Result<super::BackendOutput<O>, Self::Error>
}
```

**Key Features:**
- Direct evaluation of AST nodes without intermediate representations
- Comprehensive comparison logic for numbers, enums, and arrays
- Support for nested IF statements with complex conditions
- Handles all comparison types: equal, not equal, greater/less than variants

**Evaluation Process:**
1. Convert input to evaluation context
2. Iterate through rules in order
3. Evaluate each rule's statements
4. Return first matching rule's connector selection

### 4. VIR-based Interpreter (`backend/vir_interpreter.rs`)

The `VirInterpreterBackend` uses a Valued Intermediate Representation (VIR) for optimized execution:

```rust
impl<O> EuclidBackend<O> for VirInterpreterBackend<O>
where
    O: Clone + EuclidDirFilter,
{
    type Error = types::VirInterpreterError;
    
    fn with_program(program: ast::Program<O>) -> Result<Self, Self::Error>
    fn execute(&self, input: inputs::BackendInput) -> Result<backend::BackendOutput<O>, Self::Error>
}
```

**Key Features:**
- Two-stage lowering: AST → DIR → VIR
- Optimized comparison logic with positive disjunction and negative conjunction
- More efficient execution for complex rule sets
- Requires `valued_jit` feature flag

**Lowering Pipeline:**
1. **AST Lowering** - Convert AST to Domain Intermediate Representation (DIR)
2. **DIR Lowering** - Convert DIR to Valued Intermediate Representation (VIR)
3. **VIR Execution** - Optimized evaluation of valued comparisons

## Data Types and Values (`types.rs`)

The system defines a comprehensive type system:

### Key Enums

**EuclidKey** - All supported input keys:
- Payment method, card details, amounts, currencies
- Authentication, capture methods
- Geographic information (countries)
- Device characteristics
- Mandate and metadata

**ValueType** - Supported value types in rules:
- Numbers with minor unit precision
- Enum variants for payment methods, currencies, etc.
- String values for card bins, metadata
- Arrays for "one of" operations
- Number comparison arrays for range conditions

**EuclidValue** - Typed values with associated keys:
- Each payment attribute has a corresponding typed value
- Supports metadata and custom key-value pairs
- Used throughout the evaluation pipeline

### Number Value Refinements

The `NumValue` struct supports refinements for numeric comparisons:

```rust
pub struct NumValue {
    pub number: MinorUnit,
    pub refinement: Option<NumValueRefinement>,
}
```

Supported refinements:
- `GreaterThan`, `LessThan` and their inclusive variants
- `NotEqual` for exclusion logic
- `fits()` method for range checking

## Static Analysis Integration (`dssa/analyzer.rs`)

The backend integrates with the Domain-Specific Static Analyzer (DSSA):

### Analysis Types

1. **Conflicting Assertions** - Detects impossible conditions like:
   ```
   payment_method = card && payment_method = bank_debit
   ```

2. **Exhaustive Negations** - Identifies when all possible values are excluded:
   ```
   authentication_type /= three_ds && authentication_type /= no_three_ds
   ```

3. **Negated Assertions** - Finds when a value is both asserted and negated

4. **Graph Analysis** - Uses knowledge graphs to detect semantic conflicts

### Analysis Pipeline

```rust
pub fn analyze<O: EuclidAnalysable + EuclidDirFilter>(
    program: ast::Program<O>,
    knowledge_graph: Option<&ConstraintGraph<dir::DirValue>>,
) -> Result<vir::ValuedProgram<O>, types::AnalysisError>
```

The analyzer:
1. Lowers AST → DIR → VIR
2. Creates analysis contexts from rule conditions
3. Performs conjunctive context analysis
4. Applies knowledge graph constraints if provided
5. Returns analyzed VIR program

## Error Handling

Each backend defines specific error types:

- **InterpreterError** - Runtime errors during AST interpretation
  - Invalid keys in input data
  - Type mismatches in comparisons
  - Missing required values

- **VirInterpreterError** - VIR-specific errors
  - Lowering failures during AST → DIR → VIR conversion
  - Context creation errors

All errors are serializable and include metadata for debugging.

## Performance Considerations

### AST Interpreter
- **Pros**: Simple, direct interpretation, no compilation step
- **Cons**: Evaluates rules from scratch each time
- **Use Case**: Development, testing, simple rule sets

### VIR Interpreter
- **Preprocessing**: Two-stage lowering creates optimized representation
- **Execution**: Streamlined comparison logic with early termination
- **Use Case**: Production environments with complex rule sets

### Benchmark Support
The `benches/backends.rs` file provides performance benchmarks for comparing interpreter implementations.

## Usage Example

```rust
use euclid::backend::{InterpreterBackend, BackendInput, EuclidBackend};

// Create backend with AST program
let backend = InterpreterBackend::with_program(program)?;

// Execute with input data
let result = backend.execute(backend_input)?;

// Get connector selection
let connector = result.get_output();
```

## References

- **Core Backend Interface**: [`hyperswitch/crates/euclid/src/backend.rs`](hyperswitch/crates/euclid/src/backend.rs)
- **AST Interpreter**: [`hyperswitch/crates/euclid/src/backend/interpreter.rs`](hyperswitch/crates/euclid/src/backend/interpreter.rs)
- **VIR Interpreter**: [`hyperswitch/crates/euclid/src/backend/vir_interpreter.rs`](hyperswitch/crates/euclid/src/backend/vir_interpreter.rs)
- **Input Structures**: [`hyperswitch/crates/euclid/src/backend/inputs.rs`](hyperswitch/crates/euclid/src/backend/inputs.rs)
- **Type Definitions**: [`hyperswitch/crates/euclid/src/types.rs`](hyperswitch/crates/euclid/src/types.rs)
- **AST Definitions**: [`hyperswitch/crates/euclid/src/frontend/ast.rs`](hyperswitch/crates/euclid/src/frontend/ast.rs)
- **Static Analysis**: [`hyperswitch/crates/euclid/src/dssa/analyzer.rs`](hyperswitch/crates/euclid/src/dssa/analyzer.rs)