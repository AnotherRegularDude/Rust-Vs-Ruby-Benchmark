# Ruby to Rust Performance Optimization POC

## Project Overview

Performance research project: migrating critical business logic from Ruby on Rails to Rust. Achieved up to **8.6x performance improvement** on data-intensive operations.

**Development Period:** 1.5-2 months (spare time)
**Status:** Completed research with working prototype
**Actions:** Get single and get batch of entities, serialized to JSON.

## Performance Results

### High-Load Testing (200 concurrent connections)

| Metric | Ruby (Rails) | Rust (prototype) | Improvement |
|--------|--------------|------------------|-------------|
| **Throughput** | 1,729 req/s | 6,877 req/s | **4.0x** |
| **P99 Latency** | 156.40ms | 46.45ms | **3.4x** |
| **P50 Latency** | 113.62ms | 28.08ms | **4.0x** |

### Large Batch Processing (500 entities)

| Metric | Ruby (Rails) | Rust (prototype) | Improvement |
|--------|--------------|------------------|-------------|
| **Throughput** | 369 req/s | 3,172 req/s | **8.6x** |
| **P99 Latency** | 190.70ms | 26.62ms | **7.2x** |
| **Data Transfer** | 9.55 MB/s | 76.36 MB/s | **8.0x** |

## Architecture

### Clean Architecture Implementation

```
┌─────────────────────────────────────────────────┐
│                   API Layer                      │
│         Axum HTTP handlers with type-safe       │
│                   routing                        │
├─────────────────────────────────────────────────┤
│              Application Layer                   │
│      Business process coordination and          │
│           transaction management                 │
├─────────────────────────────────────────────────┤
│                Domain Layer                      │
│         Pure business logic without             │
│           external dependencies                  │
├─────────────────────────────────────────────────┤
│              Use Cases Layer                     │
│        Concrete system usage scenarios          │
├─────────────────────────────────────────────────┤
│              Gateways Layer                      │
│     Abstractions for external systems           │
│           (DB, external APIs)                    │
├─────────────────────────────────────────────────┤
│           Infrastructure Layer                   │
│    Utilities, DI macros, specialized types      │
└─────────────────────────────────────────────────┘
```

### Technology Stack

**Original Service:**
- Ruby on Rails API
- PostgreSQL
- Sidekiq for background jobs

**Rust Prototype:**
- Axum web framework
- Tokio async runtime
- SQLx for database operations
- Clean Architecture principles

## Testing Methodology

### Test Environment
- Local Docker containers
- Test database with production-like data (seeded)
- Isolated environment for reproducibility
- Load testing until 100% CPU utilization

### Test Scenarios
1. **Warmup** - Baseline metrics establishment
2. **Low concurrency** - 10 parallel connections
3. **Medium concurrency** - 50 parallel connections
4. **High concurrency** - 200 parallel connections
5. **Stress test** - 500 parallel connections
6. **Large batch** - 500 entities per request

### Testing Tools
- wrk - Modern HTTP benchmarking tool
- Docker for environment isolation
- PostgreSQL with production-like dataset

## Technical Insights

### Performance Gains Sources

1. **Memory Efficiency**
   - Zero-copy deserialization in Rust
   - Reduced memory allocations
   - Stack-allocated data structures where possible

2. **Concurrency Model**
   - Tokio async runtime vs Ruby threads
   - Better CPU utilization
   - Non-blocking I/O operations

3. **Type System Benefits**
   - Compile-time optimizations
   - No runtime type checking overhead
   - Predictable memory layout

4. **Database Connection Management**
   - More efficient connection pooling
   - Prepared statements caching
   - Batch operations optimization

5. **Architecture Benefits**
   - Layer separation enables better testing
   - Dependency injection without runtime cost
   - Clear boundaries improve maintainability

## Related Technologies

- [Axum](https://github.com/tokio-rs/axum) - Web framework for Rust
- [Tokio](https://tokio.rs/) - Asynchronous runtime for Rust
- [SQLx](https://github.com/launchbadge/sqlx) - Async SQL toolkit for Rust
- [wrk](https://github.com/wg/wrk) - Modern HTTP benchmarking tool
