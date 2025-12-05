
# Analytics and Reporting Module Documentation

## Overview

The Analytics and Reporting module is a comprehensive system for collecting, processing, and presenting analytics data across various payment and event domains. It provides real-time insights into payment flows, API events, authentication events, fraud detection, disputes, and more. The module supports multiple analytics backends including PostgreSQL (via SQLx) and ClickHouse, with the ability to run in combined mode for data validation and redundancy.

## Architecture and Data Flow

```mermaid
graph TB
    A[Analytics Request] --> B[Analytics Provider]
    B --> C{Provider Type}
    C -->|SQLx| D[PostgreSQL]
    C -->|ClickHouse| E[ClickHouse]
    C -->|Combined| F[SQLx + ClickHouse]
    
    B --> G[Domain Routers]
    G --> H[Payments Analytics]
    G --> I[Payment Intents]
    G --> J[Auth Events]
    G --> K[API Events]
    G --> L[FRM Analytics]
    G --> M[Disputes]
    G --> N[SDK Events]
    G --> O[Active Payments]
    
    H --> P[Metrics Calculation]
    I --> P
    J --> P
    K --> P
    L --> P
    M --> P
    N --> P
    O --> P
    
    P --> Q[Aggregation & Accumulation]
    Q --> R[Response Builder]
    R --> S[Analytics Response]
```

## Key Components

### AnalyticsProvider

The `AnalyticsProvider` enum serves as the main abstraction layer for different analytics backends ([`lib.rs`](hyperswitch/crates/analytics/src/lib.rs)):

- **Sqlx**: PostgreSQL-based analytics storage
- **Clickhouse**: ClickHouse-based analytics for high-performance queries
- **CombinedCkh/CombinedSqlx**: Hybrid mode that queries both backends simultaneously for data consistency validation

```rust
pub enum AnalyticsProvider {
    Sqlx(SqlxClient),
    Clickhouse(ClickhouseClient),
    CombinedCkh(SqlxClient, ClickhouseClient),
    CombinedSqlx(SqlxClient, ClickhouseClient),
}
```

### Analytics Domains

The module organizes analytics into several domains, each with specialized metrics and filters:

#### 1. Payments Analytics
- **Location**: [`payments/`](hyperswitch/crates/analytics/src/payments/)
- **Core Metrics**: Payment count, success rate, processed amount, average ticket size, connector success rates, retry metrics
- **Distributions**: Error message distribution, payment flow distribution
- **Dimensions**: Currency, payment status, connector, authentication type, payment method, routing approach

#### 2. Payment Intents
- **Location**: [`payment_intents/`](hyperswitch/crates/analytics/src/payment_intents/)
- **Core Metrics**: Intent count, success rates, smart retry metrics, processed amounts
- **Sessionized Metrics**: Time-based session analysis for payment flows
- **Sankey Diagrams**: Visual flow representations of payment intent journeys

#### 3. API Events
- **Location**: [`api_event/`](hyperswitch/crates/analytics/src/api_event/)
- **Core Metrics**: API count, latency measurements, status code distributions
- **Dimensions**: Flow type, API flow, status codes
- **Real-time**: Raw API event logs and historical analytics

#### 4. Authentication Events
- **Location**: [`auth_events/`](hyperswitch/crates/analytics/src/auth_events/)
- **Core Metrics**: Authentication attempts, challenges, exemptions, success/failure rates
- **Advanced**: Authentication funnel analysis, frictionless vs challenge flows
- **Sankey Analysis**: Complete authentication flow visualization

#### 5. Fraud Risk Management (FRM)
- **Location**: [`frm/`](hyperswitch/crates/analytics/src/frm/)
- **Core Metrics**: Block rates, triggered attempts, exemption analysis
- **Real-time**: Instant fraud detection analytics

#### 6. Disputes
- **Location**: [`disputes/`](hyperswitch/crates/analytics/src/disputes/)
- **Core Metrics**: Dispute status tracking, amount disputed, lost amount analysis
- **Sessionized**: Time-based dispute resolution analytics

#### 7. SDK Events & Active Payments
- **Location**: [`sdk_events/`](hyperswitch/crates/analytics/src/sdk_events/), [`active_payments/`](hyperswitch/crates/analytics/src/active_payments/)
- **SDK Metrics**: Client-side event tracking and analytics
- **Active Payments**: Real-time payment monitoring and streaming

### Core Processing Flow

#### Metrics Calculation
Each domain follows a similar pattern for metrics calculation:

1. **Request Processing**: Accepts metric requests with dimensions, filters, and time ranges ([`core.rs`](hyperswitch/crates/analytics/src/payments/core.rs))
2. **Parallel Query Execution**: Uses `tokio::JoinSet` for concurrent metric calculations
3. **Data Accumulation**: Aggregates results into domain-specific accumulators
4. **Currency Conversion**: Optional forex conversion for multi-currency analytics
5. **Response Assembly**: Constructs bucketed responses with metadata

```rust
// Example from payments/core.rs
let mut set = tokio::task::JoinSet::new();
for metric_type in req.metrics.iter().cloned() {
    set.spawn(async move {
        let data = pool.get_payment_metrics(
            &metric_type,
            &req.group_by_names,
            auth,
            &req.filters,
            req.time_series.map(|t| t.granularity),
            &req.time_range,
        ).await;
        TaskType::MetricTask(metric_type, data)
    });
}
```

### Configuration and Secrets Management

The module supports flexible configuration through `AnalyticsConfig` ([`lib.rs`](hyperswitch/crates/analytics/src/lib.rs)):

```rust
#[derive(Clone, Debug, serde::Deserialize)]
#[serde(tag = "source", rename_all = "lowercase")]
pub enum AnalyticsConfig {
    Sqlx { sqlx: Database, forex_enabled: bool },
    Clickhouse { clickhouse: ClickhouseConfig, forex_enabled: bool },
    CombinedCkh { sqlx: Database, clickhouse: ClickhouseConfig, forex_enabled: bool },
    CombinedSqlx { sqlx: Database, clickhouse: ClickhouseConfig, forex_enabled: bool },
}
```

## Advanced Features

### Sessionized Metrics

Time-based session analytics provide insights into patterns over specified periods. Available for payments, payment intents, and disputes ([`sessionized_metrics/`](hyperswitch/crates/analytics/src/payments/metrics/sessionized_metrics/)).

### Sankey Diagrams

Visual flow representations for:
- Payment intent journeys ([`payment_intents/sankey.rs`](hyperswitch/crates/analytics/src/payment_intents/sankey.rs))
- Authentication flows ([`auth_events/sankey.rs`](hyperswitch/crates/analytics/src/auth_events/sankey.rs))

### Distribution Analysis

Error message and failure reason distributions provide insights into:
- Payment error patterns ([`payments/distribution/`](hyperswitch/crates/analytics/src/payments/distribution/))
- Refund distributions

### Multi-Tenant Support

The module supports multi-tenant architectures with:
- Merchant-scoped analytics
- Profile-based filtering
- Tenant-specific database schemas

## Performance Optimizations

### Concurrent Processing
- Parallel metric calculation using `tokio::JoinSet`
- Non-blocking accumulation of results
- Efficient memory usage with streaming

### Backend-Specific Optimizations
- ClickHouse optimizations for high-volume time-series data
- PostgreSQL optimizations for transactional analytics
- Smart routing queries based on data characteristics

### Caching and Monitoring
- Built-in metrics recording for query performance
- Operation timing for all analytics queries
- Bucket count tracking for volume monitoring

## Error Handling

The module uses a comprehensive error handling strategy:

```rust
pub enum MetricsError {
    QueryBuildingError,
    QueryExecutionFailure,
    PostProcessingFailure,
    NotImplemented,
}

pub enum AnalyticsError {
    UnknownError,
    NotImplemented(&'static str),
}
```

All errors include context and are logged appropriately for debugging and monitoring.

## Integration Points

### External Systems
1. **Payment Engine**: Real-time event streaming from payment processing
2. **Authentication Services**: 3DS2 and other authentication event collection
3. **Fraud Detection**: FRM system integration for risk analytics
4. **Connector APIs**: External payment connector performance tracking
5. **SDKs**: Client-side event collection and analytics

### Data Flows
- **Ingestion**: Event collectors process raw payment/events data
- **Processing**: Metric calculators transform raw data into analytics
- **Storage**: Hybrid storage in PostgreSQL and ClickHouse based on query patterns
- **Serving**: REST APIs provide analytics data to dashboards and reports

## Usage Examples

### Payment Metrics Query

```rust
let response = analytics_provider.get_payment_metrics(
    &PaymentMetrics::PaymentSuccessRate,
    &[PaymentDimensions::Currency, PaymentDimensions::Connector],
    &auth_info,
    &filters,
    Some(Granularity::Hourly),
    &time_range,
).await?;
```

### API Event Analytics

```rust
let metrics = analytics_provider.get_api_event_metrics(
    &ApiEventMetrics::ApiCount,
    &[ApiEventDimensions::StatusCode, ApiEventDimensions::FlowType],
    &merchant_id,
    &filters,
    Some(Granularity::Daily),
    &time_range,
).await?;
```

## Future Enhancements

The module is designed for extensibility with planned support for:
- Additional analytics domains
- Machine learning-based anomaly detection
- Real-time streaming analytics
- Advanced visualization capabilities
- Custom metric definitions

## References

- Core Analytics Provider: [`lib.rs`](hyperswitch/crates/analytics/src/lib.rs)
- Payments Analytics: [`payments/core.rs`](hyperswitch/crates/analytics/src/payments/core.rs)
- API Events: [`api_event/core.rs`](hyperswitch/crates/analytics/src/api_event/core.rs)
- Types & Enums: [`types.rs`](hyperswitch/crates/analytics/src/types.rs)
- Utilities: [`utils.rs`](hyperswitch/crates/analytics/src/utils.rs)