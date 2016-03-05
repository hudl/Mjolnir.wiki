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

- **Counting Window** - A Breakers monitors error counts within a short, non-rolling window of time, resetting counts when the window ends.

    <sub>Per-breaker configuration. `breaker-key` is the argument passed to the Command constructor.</sub>
    ```
    mjolnir.metrics.<breaker-key>.windowMillis=10
    ```

    <sub>System-wide default. Used if a per-breaker `windowMillis` isn't configured.</sub>
    ```
    mjolnir.metrics.default.windowMillis=30000
    ```

- **Minimum Operations** - a Breaker won't trip until it sees at least this many operations come through in the configured `windowMillis`.

    <sub>Per-breaker configuration. `breaker-key` is the argument passed to the Command constructor.</sub>
    ```
    mjolnir.breaker.<breaker-key>.minimumOperations=10
    ```

    <sub>System-wide default. Used if a per-breaker `minimumOperations` isn't configured.</sub>
    ```
    mjolnir.breaker.default.minimumOperations=10
    ```

- **Threshold Percentage** - If the error rate within the window meets or exceeds this percentage, the Breaker will trip.

    ```
    mjolnir.breaker.<breaker-key>.thresholdPercentage=50
    ```

    ```
    mjolnir.breaker.default.thresholdPercentage=50
    ```

- **Tripped Duration** - When the Breaker trips, it will wait this long before attempting a test operation to see if it should close and fix itself.

    ```
    mjolnir.breaker.<breaker-key>.trippedDurationMillis
    ```

    ```
    mjolnir.breaker.default.trippedDurationMillis=10000
    ```

- **Force Tripped** - Forces a Breaker tripped (open), regardless of its current error count. This takes precedence over `forceFixed` if both `forceTripped` and `forceFixed` are `true`.

    ```
    mjolnir.breaker.<breaker-key>.forceTripped
    ```

    ```
    mjolnir.breaker.default.forceTripped=false
    ```

- **Force Fixed** - Forces a Breaker fixed (closed), regardless of its current error count.

    ```
    mjolnir.breaker.<breaker-key>.forceFixed
    ```

    ```
    mjolnir.breaker.default.forceFixed=true
    ```

### Other Configuration

mjolnir.useCircuitBreakers=true
mjolnir.ignoreTimeouts=false
mjolnir.bulkheadConfigGaugeIntervalMillis=60000
mjolnir.breakerConfigGaugeIntervalMillis=60000
