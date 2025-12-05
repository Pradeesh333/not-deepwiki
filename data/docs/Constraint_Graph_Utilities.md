
# Constraint Graph Utilities

The Constraint Graph Utilities module provides a sophisticated framework for managing and validating constraint graphs in decision-making processes. This module implements a graph-based constraint satisfaction system with memoization, cycle detection, and support for various node types and relations.

## Overview

The constraint graph system allows for complex decision-making by modeling constraints as a directed graph where nodes represent values or aggregations, and edges represent relationships with specific strengths and relations. The system supports domain-based filtering, memoization for performance, and comprehensive error tracing for debugging.

## Core Components

### ConstraintGraph<V: ValueNode>

The main structure that represents the constraint graph with the following key components:

- **Domain Management**: `DenseMap<DomainId, DomainInfo>` and identifier mapping for organizing constraints into domains
- **Node Storage**: `DenseMap<NodeId, Node<V>>` containing all constraint nodes
- **Edge Storage**: `DenseMap<EdgeId, Edge>` representing relationships between nodes
- **Value Mapping**: `FxHashMap<NodeValue<V>, NodeId>` for efficient value lookup
- **Metadata**: Node information and metadata for debugging and analysis

The `ConstraintGraph` is generic over `V: ValueNode`, allowing for customized value types and relationships.

### Node Types

The system supports four primary node types:

1. **Value Nodes**: Represent actual values with keys and concrete values
2. **AllAggregator**: Requires ALL predecessor constraints to be satisfied (AND logic)
3. **AnyAggregator**: Requires AT LEAST ONE predecessor to be satisfied (OR logic)
4. **InAggregator**: Validates that values from context are within an expected set

## Key Operations

### Node Validation

The core validation process is handled through `check_node()` and `check_node_inner()` methods:

```rust
pub fn check_node<C>(
    &self,
    ctx: &C,
    node_id: NodeId,
    relation: Relation,
    strength: Strength,
    memo: &mut Memoization<V>,
    cycle_map: &mut CycleCheck,
    domains: Option<&[String]>,
) -> Result<(), GraphError<V>>
```

The validation process includes:
- Memoization cache lookup to avoid redundant computations
- Cycle detection to prevent infinite recursion
- Domain-based filtering of predecessor edges
- Context-aware value checking
- Strength-aware error handling

### Graph Composition

The system provides graph combination capabilities:

```rust
pub fn combine(g1: &Self, g2: &Self) -> Result<Self, GraphError<V>>
```

This merges two constraint graphs while preserving domain mappings, node relationships, and edge configurations.

## Data Flow Architecture

```mermaid
graph TD
    A[CheckingContext] --> B[check_node]
    B --> C{Memoization Cache}
    C -->|Hit| D[Return Cached Result]
    C -->|Miss| E{Cycle Detection}
    E -->|Cycle Found| F[Resolve Contradictions]
    E -->|No Cycle| G[Node Type Dispatch]
    G --> H[Value Node Validation]
    G --> I[All Aggregator]
    G --> J[Any Aggregator]
    G --> K[In Aggregator]
    H --> L[Context Analysis]
    I --> M[Validate All Predecessors]
    J --> N[Validate Any Predecessor]
    K --> O[Check Membership]
    L --> P[ predecessor_traversal_1?
    M --> P
    N --> P
    O --> Q[Error Analysis]
    P --> R[Store in Memoization]
    Q --> R
    R --> S[Return Result]
```

## Validation Strategies

### Strength-Based Evaluation

The system supports three strength levels:
- **Strong**: Must be satisfied, failure results in immediate rejection
- **Normal**: Standard prioritization with flexible error handling
- **Weak**: Optional constraints that may be bypassed

### Relation Types

- **Positive**: Constraint must be present/true
- **Negative**: Constraint must be absent/false

### Context Integration

The `CheckingContext` trait allows integration with external data sources:

```rust
trait CheckingContext {
    type Value: ValueNode;
    
    fn check_presence(&self, val: &NodeValue<Self::Value>, strength: Strength) -> bool;
    fn get_values_by_key(&self, key: &<Self::Value as ValueNode>::Key) -> Option<Vec<Self::Value>>;
}
```

## Error Handling and Analysis

The system provides comprehensive error tracing through `AnalysisTrace`, which captures:
- Aggregation failures with detailed predecessor information
- Contradictions in logical relations
- Expected vs. found value discrepancies
- Node metadata for debugging

Errors are stored with weak references to prevent memory leaks while maintaining traceability.

## Visualization Support

When compiled with the `viz` feature, the system provides GraphViz-based visualization:

```rust
pub fn get_viz_digraph_string(&self) -> String
```

Visual representations include:
- Node labels showing values and aggregation types
- Edge coloring (blue for positive, red for negative relations)
- Edge styling based on strength levels

## Usage Examples

### Basic Node Validation

```rust
let mut memo = Memoization::new();
let mut cycle_map = CycleCheck::new();
let result = graph.check_node(
    &context,
    node_id,
    Relation::Positive,
    Strength::Strong,
    &mut memo,
    &mut cycle_map,
    Some(&["domain1".to_string()])
)?;
```

### Graph Combination

```rust
let combined_graph = ConstraintGraph::combine(&graph_a, &graph_b)?;
```

## Performance Considerations

- **Memoization**: Avoids redundant constraint validation via caching
- **Domain Filtering**: Reduces traversal scope by domain-based edge filtering
- **Weak References**: Prevents memory leaks in error tracing
- **Dense Maps**: Provides efficient storage and retrieval for graph entities

## References

- **lib.rs**: Module exports and public interface definitions
- **graph.rs**: Core constraint graph implementation and validation logic

The Constraint Graph Utilities module provides a robust foundation for building complex decision-making systems with declarative constraint definitions and efficient validation algorithms.