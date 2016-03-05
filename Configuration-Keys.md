Configuration must be initialized on application start. See [[Installing and Configuring]].

### Configuring Timeouts

<sup>See also [[Timeouts and Cancellation]].</sup>

Timeouts are configurable per-command. See [[Command Names]] to understand how the `command-name` component is generated from the Command's group and class name.

```
mjolnir.command.<command-name>.Timeout=2000
```

### Configuring Bulkheads

<sup>See also [[Bulkheads]].</sup>

mjolnir.bulkheads.default.maxConcurrent=10

mjolnir.bulkheads.<bulkhead-key>.maxConcurrent

### Configuring Circuit Breakers

<sup>See also [[Circuit Breakers]].</sup>

mjolnir.breaker.default.minimumOperations=10
mjolnir.breaker.default.thresholdPercentage=50
mjolnir.breaker.default.trippedDurationMillis=10000
mjolnir.breaker.default.forceTripped=false
mjolnir.breaker.default.forceFixed=true

mjolnir.breaker.<breaker-key>.minimumOperations
mjolnir.breaker.<breaker-key>.thresholdPercentage
mjolnir.breaker.<breaker-key>.trippedDurationMillis
mjolnir.breaker.<breaker-key>.forceTripped
mjolnir.breaker.<breaker-key>.forceFixed

mjolnir.metrics.default.windowMillis=30000
mjolnir.metrics.default.snapshotTtlMillis=1000

mjolnir.metrics.<breaker-key>.windowMillis
mjolnir.metrics.<breaker-key>.snapshotTtlMillis

### Other Configuration

mjolnir.useCircuitBreakers=true
mjolnir.ignoreTimeouts=false
mjolnir.bulkheadConfigGaugeIntervalMillis=60000
mjolnir.breakerConfigGaugeIntervalMillis=60000
