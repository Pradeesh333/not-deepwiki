
# Metrics Utilities

The Metrics Utilities module provides a comprehensive framework for recording and managing metrics throughout the Hyperswitch application. It leverages OpenTelemetry for standardized metric collection and includes specialized utilities for operation timing, performance monitoring, and cross-component metrics aggregation.

## Overview

The metrics system is built around several key components:
- **Utility functions** for timing operations and recording metrics
- **Macro-based metric definitions** for easy creation of counters, histograms, and gauges
- **Component-specific metric implementations** for different parts of the system
- **Attribute-based metric enrichment** for better observability

## Core Components

### 1. Common Utilities

The foundation of the metrics system resides in `hyperswitch/crates/common_utils/src/metrics/utils.rs`, providing essential timing and recording functions:

#### `time_future`
Measures the execution time of any asynchronous operation and returns both the result and duration:

```rust
pub async fn time_future<F, R>(future: F) -> (R, time::Duration)
where
    F: futures::Future<Output = R>
```

#### `record_operation_time`
Records operation timing directly to a histogram metric with optional attributes:

```rust
pub async fn record_operation_time<F, R>(
    future: F,
    metric: &opentelemetry::metrics::Histogram<f64>,
    key_value: &[opentelemetry::KeyValue]
) -> R
```

### 2. Metrics Framework

The metrics infrastructure in `hyperswitch/crates/router_env/src/metrics.rs` provides powerful macros for metric definition and management:

#### Metric Creation Macros

- **`global_meter!`**: Creates a global meter instance for metric grouping
- **`counter_metric!`**: Defines counter metrics for cumulative values
- **`histogram_metric_f64!`**: Creates f64 histograms for duration and distribution tracking
- **`histogram_metric_u64!`**: Creates u64 histograms for integer distributions
- **`gauge_metric!`**: Defines gauge metrics for point-in-time values
- **`metric_attributes!`**: Helper for creating metric attributes from key-value pairs

#### Example Usage

```rust
// Create a global meter
global_meter!(GLOBAL_METER, "INJECTOR");

// Define metrics using the meter
counter_metric!(INJECTOR_INVOCATIONS_COUNT, GLOBAL_METER);
histogram_metric_f64!(INJECTOR_REQUEST_TIME, GLOBAL_METER);
```

### 3. Component-Specific Metrics

Different components define their own specialized metrics:

#### Injector Metrics (`hyperswitch/crates/injector/src/metrics.rs`)

The injector component tracks:

- **Invocation metrics**: Total invocations, outgoing calls, token replacements
- **Performance metrics**: Request timing and token replacement duration

```rust
// Key injector metrics
INJECTOR_INVOCATIONS_COUNT           // Total invocations
INJECTOR_OUTGOING_CALLS_COUNT        // Outgoing HTTP calls
INJECTOR_REQUEST_TIME                // Complete operation timing
INJECTOR_TOKEN_REPLACEMENT_TIME      // Token replacement timing
```

#### Analytics Metrics (`hyperswitch/crates/analytics/src/metrics/request.rs`)

Provides specialized timing with source and metric name attributes:

```rust
pub async fn record_operation_time<F, R, T>(
    future: F,
    metric: &router_env::opentelemetry::metrics::Histogram<f64>,
    metric_name: &T,
    source: &crate::AnalyticsProvider
) -> R
```

## Data Flow and Architecture

The metrics system follows a hierarchical flow:

```mermaid
graph TD
    A[Async Operation] --> B[time_future]
    B --> C[Result + Duration]
    C --> D[record_operation_time]
    D --> E[Histogram Metric]
    E --> F[Attribute Enrichment]
    F --> G[OpenTelemetry Exporter]
    
    H[Component Code] --> I[Macro-defined Metrics]
    I --> J[Global Meter]
    J --> K[OpenTelemetry SDK]
    K --> G
```

## Key Features

### 1. Asynchronous Operation Timing
The system is designed specifically for async operations, providing non-blocking timing using `std::time::Instant` and futures.

### 2. Attribute-Based Context
Metrics can be enriched with contextual attributes using the `metric_attributes!` macro, allowing for filtering and grouping based on operation characteristics:

```rust
let attributes = metric_attributes!(
    ("metric_name", metric_name.to_string()),
    ("source", source.to_string()),
);
```

### 3. Component Isolation
Each component can define its own meter and metrics, providing clean separation and organization. The injector component serves as a good example with its `GLOBAL_METER`.

### 4. Standardized Buckets
Histogram metrics use exponential bucket boundaries (0.01 to 163.84) for consistent distribution tracking across the system.

## Best Practices

1. **Use descriptive metric names** that clearly indicate what is being measured
2. **Include relevant attributes** to provide context for filtering and analysis
3. **Leverage the provided utility functions** for consistent timing and recording
4. **Component-locked meters** should be used for better organization
5. **Always record operation timing** at the appropriate layer of abstraction

## Integration Example

Here's how the different pieces come together in a typical use case:

```rust
// Define metrics in your component
global_meter!(COMPONENT_METER, "MY_COMPONENT");
histogram_metric_f64!(OPERATION_DURATION, COMPONENT_METER);
counter_metric!(OPERATION_COUNT, COMPONENT_METER);

// Use in your code
async fn handle_request() -> Result<(), Error> {
    let attributes = metric_attributes!(
        ("operation", "process_data"),
        ("status", "success")
    );
    
    // Count the operation
    OPERATION_COUNT.add(1, attributes);
    
    // Time the operation
    common_utils::metrics::utils::record_operation_time(
        perform_operation(),
        &OPERATION_DURATION,
        attributes
    ).await
}
```

## References

- Common utilities implementation: `hyperswitch/crates/common_utils/src/metrics/utils.rs`
- Metrics framework and macros: `hyperswitch/crates/router_env/src/metrics.rs`
- Injector component metrics: `hyperswitch/crates/injector/src/metrics.rs`
- Analytics-specific timing: `hyperswitch/crates/analytics/src/metrics/request.rs`