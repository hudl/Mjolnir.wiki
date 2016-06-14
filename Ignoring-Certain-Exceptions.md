You may not want certain Exceptions to count as circuit breaker errors. For example, `ArgumentException`s are often logical errors and are indicative of a bug in calling code, rather than a downstream failure that might cascade.

To to have Mjolnir's circuit breakers globally ignore certain Exception types, set them at initialization time:

```csharp
CommandContext.IgnoreExceptions(new HashSet<Type> { typeof(ArgumentException) });
```

Exception types added via `IgnoreExceptions` will count as successes on their circuit breaker.

An alternative to using this is to explicitly handle these exceptions in your `Command`'s `Execute` method and/or perform validation in its constructor.