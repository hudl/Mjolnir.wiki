Configuration must be initialized on application start. See [[Installing and Configuring]].

### Configuring Timeouts

<sup>See also [[Timeouts and Cancellation]].</sup>

Timeouts are configurable per-command. See [[Command Names]] to understand how the `command-name` component is generated from the Command's group and class name.

- **Per-Command Timeout**

    ```
    mjolnir.command.<command-name>.Timeout=2000
    ```

### Configuring Bulkheads

<sup>See also [[Bulkheads]].</sup>

- **Bulkhead Size** - the number of Commands that can execute in the Bulkhead concurrently before subsequent Command attempts are rejected.

    <sub>Per-bulkhead configuration. `bulkhead-key` is the argument passed to the Command constructor.</sub>
    ```
    mjolnir.bulkheads.<bulkhead-key>.maxConcurrent
    ```

    <sub>System-wide default. Used if a per-bulkhead `maxConcurrent` isn't configured.</sub>
    ```
    mjolnir.bulkheads.default.maxConcurrent=10
    ```

### Configuring Circuit Breakers

<sup>See also [[Circuit Breakers]].</sup>

- **Minimum Operations** - a Breaker won't trip until it sees at least this many operations come through in the configured `windowMillis`.

    <sub>Per-breaker configuration. `breaker-key` is the argument passed to the Command constructor.</sub>
    ```
    mjolnir.breaker.<breaker-key>.minimumOperations
    ```

    <sub>System-wide default. Used if a per-breaker `minimumOperations` isn't configured.</sub>
    ```
    mjolnir.breaker.default.minimumOperations=10
    ```

mjolnir.breaker.default.thresholdPercentage=50
mjolnir.breaker.default.trippedDurationMillis=10000
mjolnir.breaker.default.forceTripped=false
mjolnir.breaker.default.forceFixed=true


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
