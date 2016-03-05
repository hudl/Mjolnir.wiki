Commands are the heart of Mjolnir and operate with a fail-fast mentality. They apply [[timeouts|Timeouts and Cancellation]], track and react to errors using [[Circuit Breakers]], and avoid resource exhaustion by using [[Bulkheads]].

You wrap your [[potentially-dangerous code|When to Use]] by extending one of two base classes:
- [[`SyncCommand`]] for synchronous code
- [[`AsyncCommand`]] for asynchronous code

### Extending `SyncCommand` or `AsyncCommand`

Here's an example of a synchronous Command that uses AWSSDK to communicate with the S3 API to see if a file exists.

```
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

Here's the equivalent asynchronous version.

```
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

### Invoking a Command

TODO example(s), explain throw/return. Encourage unwrapping early.


<sup>TODO Link off to the original documentation for Command, but make it clear that it's deprecated.</sup>
<sup>TODO Find a place to put `[Command]` documentation</sup>

=====
&laquo; [[Installing and Configuring]] &bull; [[Timeouts and Cancellation]] &raquo;