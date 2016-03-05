### Important

**The documentation in this Wiki is for version 2.6.0, which is not yet released.** Documentation for the current version ([2.5.0](https://github.com/hudl/Mjolnir/releases/tag/2.5.0)) is in the [master README.md](https://github.com/hudl/Mjolnir/blob/master/README.md).

-----

Commands are the heart of Mjolnir and operate with a fail-fast mentality. They apply [[timeouts|Timeouts and Cancellation]], track and react to errors using [[Circuit Breakers]], and avoid resource exhaustion by using [[Bulkheads]].

You wrap your [[potentially-dangerous code|When to Use]] by extending one of two base classes:
- [[`SyncCommand`]] for synchronous code
- [[`AsyncCommand`]] for asynchronous code

### Extending `SyncCommand` or `AsyncCommand`

Here's a (moderately contrived) example of a synchronous Command that makes an HTTP call to the S3 API to see if a file exists.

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

### Invoking a Command

TODO example(s), explain throw/return. Encourage unwrapping early.


<sup>TODO Link off to the original documentation for Command, but make it clear that it's deprecated.</sup>
<sup>TODO Find a place to put `[Command]` documentation</sup>

=====
&laquo; [[Installing and Configuring]] &bull; [[Timeouts and Cancellation]] &raquo;