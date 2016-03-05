### Important

**The documentation in this Wiki is for version 2.6.0, which is not yet released.** Documentation for the current version ([2.5.0](https://github.com/hudl/Mjolnir/releases/tag/2.5.0)) is in the [master README.md](https://github.com/hudl/Mjolnir/blob/master/README.md).

-----

Commands are the heart of Mjolnir and operate with a fail-fast mentality. They apply [[timeouts|Timeouts and Cancellation]], track and react to errors using [[Circuit Breakers]], and avoid resource exhaustion by using [[Bulkheads]].

You wrap your [[potentially-dangerous code|When to Use]] by extending one of two base classes:
- [[`SyncCommand`]] for synchronous code
- [[`AsyncCommand`]] for asynchronous code

### Extending `SyncCommand` or `AsyncCommand`

Here's a (somewhat contrived) example of a synchronous Command that makes an HTTP call to the S3 API to see if a file exists.

```csharp
class S3FileExistsCommand : SyncCommand<bool>
{
    private readonly IS3Client _client;
    private readonly string _bucketName;
    private readonly string _fileName;

    public S3FileExistsCommand(IS3Client client, string bucketName, string fileName)
        : base("s3", "s3-read", TimeSpan.FromSeconds(5))
    {
        _client = client;
        // other validation
        _bucketName = bucketName;
        _fileName = fileName;
    }

    public override bool Execute(CancellationToken cancellationToken)
    {
        return _client.FileExists(_bucketName, _fileName);
    }
}
```

Here's the equivalent asynchronous implementation.

```csharp
class S3FileExistsAsyncCommand : AsyncCommand<bool>
{
    private readonly IS3AsyncClient _client;
    private readonly string _bucketName;
    private readonly string _fileName;

    public S3FileExistsAsyncCommand(IS3AsyncClient client, string bucketName, string fileName)
        : base("s3", "s3-read", TimeSpan.FromSeconds(5))
    {
        if (client == null) throw new ArgumentNullException("client");
        // other validation
        _bucketName = bucketName;
        _fileName = fileName;
    }

    public override Task<bool> ExecuteAsync(CancellationToken cancellationToken)
    {
        return _client.FileExistsAsync(_bucketName, _fileName);
    }
}
```

Let's dig into those a bit.

**Constructor**

The base classes provide two constructors:

```csharp
base(string group, string isolationKey, TimeSpan defaultTimeout)
// or
base(string group, string breakerKey, string bulkheadKey, TimeSpan defaultTimeout)
```

- `group` is a logical grouping, and doesn't have much bearing on functionality. It's used in configuration keys and logging, and mainly helps namespace Commands as an identifier. Most of the time, all Commands in a package or domain will share the same group (in this case, `"s3"`).
- `breakerKey` is how you group sets of Commands together under the same breaker. Commands using the same breaker will use the same error counters and state, and will essentially "fail together" when the Circuit Breaker trips. It makes sense to group Commands that share the same dependencies together.
- `bulkheadKey` is similar to `breakerKey`, but for Bulkheads. Commands in the same Bulkhead will "fail together" when the Bulkhead is full.
- `isolationKey` lets you use the same key for both the `breakerKey` and `bulkheadKey`. This is fairly common.
- `defaultTimeout` is a catch-all timeout that's used if a more specific timeout isn't found when the Command is invoked. It's normally superseded by a dynamically-configured timeout or a value passed in at invocation time.

**Execute / ExecuteAsync Methods**

The Execute method is where your critical code goes. A `CancellationToken` is provided for [cooperative cancellation](https://msdn.microsoft.com/en-us/library/dd997364(v=vs.110).aspx) - **it's your responsibility to pass the token down into methods that support it** (like HTTP client calls), or to check for cancellation periodically if you're looping.

Any `Exception` thrown from the Execute method will count as a failure to the Circuit Breaker being used for the Command. If you'd like to omit certain Exception types from being counted, see [[Whitelisting Exceptions]]. This is useful for errors like `ArgumentException`s, which aren't typically an I/O error and are more likely a bug in the calling code.

### Invoking a Command

Commands are run by passing them to a [[`CommandInvoker`]]. You can construct a new `CommandInvoker` or use a shared invoker provided by `CommandContext.CommandInvoker`. The default `CommandInvoker` implements an `ICommandInvoker` interface, so it's fairly easy to inject during testing.

The `Invoke*()` methods on the invoker have two variants targeted at how exceptions should be handled: `Throw` and `Return`.
- The `Throw` variants will re-throw exceptions that occur during invocation.
- The `Return` variants will catch and wrap Exceptions, preferring to always return a result to the caller (even when errors occur). Since Mjolnir's intent is to introduce fast failure to avoid failure cascading in unpredictable ways, it's useful for callers to handle that failure in ways beyond just re-throwing the exception upward. This could be handled by the caller using `try/catch`, but baking it into the Mjolnir API helps callers realize that they need to **think about failure** and make conscious decisions about how to handle it.

**Examples**

<sub>*Synchronous Command, errors re-thrown.*</sub>
```csharp
var invoker = new CommandInvoker()
var command = new S3FileExistsCommand(_client, "static-content", "foo.txt");

var exists = invoker.InvokeThrow(command);
```

<sub>*Synchronous Command, errors wrapped.*</sub>
```csharp
var invoker = new CommandInvoker()
var command = new S3FileExistsCommand(_client, "static-content", "foo.txt");

var result = invoker.InvokeReturn(command);
if (result.WasSuccess)
{
    var exists = result.Value;
}
else
{
    // Handle error gracefully.
}
```

<sub>*Asynchronous Command, errors re-thrown.*</sub>
```csharp
var invoker = new CommandInvoker()
var command = new S3FileExistsAsyncCommand(_client, "static-content", "foo.txt");

var exists = await invoker.InvokeThrowAsync(command);
```

<sub>*Asynchronous Command, errors wrapped.*</sub>
```csharp
var invoker = new CommandInvoker()
var command = new S3FileExistsAsyncCommand(_client, "static-content", "foo.txt");

var result = await invoker.InvokeReturnAsync(command);
if (result.WasSuccess)
{
    var exists = result.Value;
}
else
{
    // Handle error gracefully.
}
```
<sup>TODO Link off to the original documentation for Command, but make it clear that it's deprecated.</sup>

<sup>TODO Find a place to put `[Command]` documentation</sup>

=====
&laquo; [[Installing and Configuring]] &bull; [[Timeouts and Cancellation]] &raquo;