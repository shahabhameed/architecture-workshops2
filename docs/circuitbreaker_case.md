# Case 6 Deep Dive: Circuit Breaker

## Overview

Case 6 teaches the **circuit breaker** pattern — a resilience mechanism that prevents cascading failures by detecting when a dependency is down and failing fast instead of blocking on timeouts. This case builds on the CNPG infrastructure from Case 5 but focuses on application-level resilience rather than infrastructure HA.

## The Problem

When the CNPG primary pod is killed (simulating a database failure):

1. Every incoming request attempts a DB connection
2. Each connection attempt blocks for up to 30 seconds (default TCP timeout)
3. All concurrency slots are consumed by doomed requests
4. p95 latency spikes to 3+ seconds
5. Throughput collapses — only 312 requests complete in 60s

**Without a circuit breaker, a 5-second outage causes 30+ seconds of degraded service.**

## Circuit Breaker State Machine

```
                  failure count
                  ≥ threshold
    ┌─────────┐ ────────────► ┌─────────┐
    │ CLOSED  │               │  OPEN   │
    │(normal) │ ◄──────────── │(reject) │
    └─────────┘  probe fails  └────┬────┘
         ▲                         │
         │     timeout expires     │
         │                         ▼
         │                    ┌──────────┐
         └────────────────────│HALF-OPEN │
           probe succeeds     │ (probe)  │
                              └──────────┘
```

### States

| State | Behavior | Transitions |
|-------|----------|-------------|
| **Closed** | All requests pass through to the DB | → Open (after N consecutive failures) |
| **Open** | Requests rejected immediately (<1ms) | → HalfOpen (after timeout expires) |
| **HalfOpen** | One probe request allowed through | → Closed (if probe succeeds) or → Open (if probe fails) |

### Configuration

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `Threshold` | 5 | Consecutive failures before opening the circuit |
| `Timeout` | 5s | How long to stay open before probing for recovery |

## Architecture

```
                     ┌─────────────────────────────────┐
                     │          API Pod                 │
  HTTP Request ─────►│                                  │
                     │  ┌──────────┐   ┌────────────┐  │
                     │  │ Handler  │──►│  Breaker   │  │
                     │  └──────────┘   │            │  │
                     │       │         │ Closed? ───┼──┼──► DB (CNPG)
                     │       │         │ Open?  ────┼──┼──► 503 (<1ms)
                     │       ▼         │ HalfOpen? ─┼──┼──► DB (probe)
                     │  JSON Response  └────────────┘  │
                     └─────────────────────────────────┘
```

### Key Files

| File | Purpose |
|------|---------|
| `pkg/cases/breaker.go` | Circuit breaker implementation (state machine, thread-safe) |
| `pkg/cases/circuitbreaker_case.go` | HTTP handler wrapping DB calls in the breaker |
| `pkg/driver/scenarios.go` | `circuitbreaker` scenario (60s, kills primary at t=15s) |

## The Fix

In `pkg/cases/circuitbreaker_case.go`, change the breaker from disabled to enabled:

```go
// BEFORE (broken):
breaker: Breaker{
    Threshold: 0,  // Disabled — every request hits the DB
    Timeout:   0,
},

// AFTER (fixed):
breaker: Breaker{
    Threshold: 5,              // Open after 5 consecutive failures
    Timeout:   5 * time.Second, // Probe for recovery after 5s
},
```

## Results Comparison

### Without Circuit Breaker (broken)

| Metric | Value |
|--------|-------|
| Score | 63/100 |
| p95 Latency | 3374ms |
| Error Rate | 15.4% |
| Total Requests | 312 |

Requests block on connection timeouts. Concurrency slots are wasted on doomed connections. Both throughput and latency suffer.

### With Circuit Breaker (fixed)

| Metric | Value |
|--------|-------|
| Score | 77/100 |
| p95 Latency | 8ms |
| Error Rate | 59.7% |
| Total Requests | 600 |

The breaker detects the outage after 5 failures and starts rejecting requests immediately (<1ms). Throughput doubles (600 vs 312 requests) because slots aren't wasted on 30-second timeouts. Latency drops by 400x.

### The Paradox: Higher Errors, Better Service

The error rate goes **up** with the fix (59.7% vs 15.4%). This is correct and desirable:

- **Without breaker**: 15% of requests fail, but they each take 3+ seconds to fail. The other 85% also get slowed down.
- **With breaker**: 60% of requests fail, but they fail in <1ms. The remaining 40% succeed normally. Total throughput is maintained.

From an end-user perspective: a fast "service unavailable" that can be retried is far better than a 30-second hang.

### Key Insight

> "A circuit breaker protects your service from a failing dependency. Instead of blocking on timeouts, it fails immediately — preserving throughput and keeping latency low. The error rate goes up, but from the user's perspective, a fast error is better than a 30-second hang."

## How the Breaker Implementation Works

The breaker in `pkg/cases/breaker.go` is intentionally simple (~100 lines) for workshop comprehension:

1. **Thread-safe**: All state access is protected by `sync.Mutex`
2. **Disabled by default**: `Threshold <= 0` means `Allow()` always returns true
3. **Failure tracking**: `RecordFailure()` increments a counter; at threshold, state → Open
4. **Recovery probing**: After `Timeout` expires, one request is allowed through (HalfOpen)
5. **Auto-reset**: A successful probe resets failures to 0 and state → Closed

## Production Considerations

### What This Workshop Teaches

- Fast failure preserves throughput better than blocking on dead connections
- Circuit breakers are complementary to retries, not a replacement
- The breaker's timeout parameter controls how quickly you detect recovery

### What Production Systems Add

| Concern | Workshop | Production |
|---------|----------|------------|
| Implementation | Custom ~100 lines | Libraries (sony/gobreaker, resilience4j) |
| Metrics | JSON response fields | Prometheus counters per state transition |
| Configuration | Compile-time constants | Dynamic config (feature flags, config maps) |
| Fallbacks | 503 error | Cached data, degraded mode, queue for retry |
| Observability | Log statements | Distributed tracing, dashboards, alerts |
| Multiple deps | Single DB | Per-dependency breaker instances |
| Half-open strategy | Single probe | Percentage-based traffic ramping |

### Combining with Case 5 (PDB)

Cases 5 and 6 are complementary:

- **Case 5 (infrastructure)**: Prevent outages with replicas + automatic failover
- **Case 6 (application)**: Survive outages gracefully when they do happen

In production, you want both: CNPG with 3 instances for HA (Case 5), AND a circuit breaker in your application (Case 6) for when failover takes time or when the entire cluster is down.

## References

- [Circuit Breaker pattern (Martin Fowler)](https://martinfowler.com/bliki/CircuitBreaker.html)
- [Release It! (Michael Nygard)](https://pragprog.com/titles/mnee2/release-it-second-edition/) — Chapter 5: Stability Patterns
- [sony/gobreaker](https://github.com/sony/gobreaker) — Production Go circuit breaker library
- [resilience4j](https://resilience4j.readme.io/docs/circuitbreaker) — Java circuit breaker with detailed docs
