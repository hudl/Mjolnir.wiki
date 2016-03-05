Installation is fairly minimal - just grab Hudl.Mjolnir from [nuget.org](http://www.nuget.org) using your Package Manager GUI or Console.

Mjolnir needs you to specify a configuration provider. The `ConfigurableValue`s within the app all have sensible defaults, but you'll want to adjust them after observing how your application behaves.

### Initializing the Default File Configuration Provider

Mjolnir ships with a configuration provider implementation that can read configuration values from a file; set the provider on application startup (before you use any Commands):

```csharp
using Hudl.Config;

//...

ConfigProvider.UseProvider(new FileConfigurationProvider(@"c:\path\to", "config-file.txt"));
```

Configuration file contents are just `Key=Value` pairs, e.g.:

```
mjolnir.command.core-client.GetUser.Timeout=5000
mjolnir.pools.core-user.threadCount=20
```

If a specific configuration value (e.g. for a breaker or command) isn't defined, you can also define fallback defaults via config, e.g.:

```
mjolnir.breaker.default.windowMillis=10000
mjolnir.pools.default.threadCount=10
```

See [[Configuration Keys]] for available timeout, bulkhead, breaker, and other keys.

If you don't set a configuration provider, default values (defined in the code) will be used for everything in Mjolnir (which isn't ideal, because you'll want to tune components and commands for your application).

### Hooking into Metric Events

You can also inject a metrics implementation to capture events of importance. We use [Riemann](http://riemann.io/), but other clients (e.g. [statsd](https://github.com/etsy/statsd/)) should work well, also. The following events are fired:

- CommandInvoked
- EnterBulkhead
- LeaveBulkhead
- RejectedByBulkhead
- BulkheadConfigGauge
- BreakerTripped
- BreakerFixed
- RejectedByBreaker
- BreakerSuccessCount
- BreakerFailureCount
- BreakerConfigGauge

<sub>*More details are available in the doc comments for `IMetricEvents`.*</sub>

You'll need to implement [`Hudl.Mjolnir.External.IMetricEvents`](Hudl.Mjolnir/External/IMetricEvents.cs) and set it on [`CommandContext`](Hudl.Mjolnir/Command/CommandContext.cs#L33).

```csharp
using Hudl.Mjolnir;
using Hudl.Mjolnir.External;

//...

CommandContext.MetricEvents = new MyMetricsHandler();
```

You'll want to set `CommandContext.MetricEvents` early on application startup; breakers and bulkheads will cache their metrics implementations, and won't pick up a new one if you set it after they've been created.

### SmartThreadPool dependency

Mjolnir uses SmartThreadPool, but has to package and reference it directly. See [Issue #16](https://github.com/hudl/Mjolnir/issues/16).

=====
&laquo; [[When to Use]] &bull; [[Commands]] &raquo;