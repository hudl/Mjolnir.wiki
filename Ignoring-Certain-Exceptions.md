You may not want certain errors to count against circuit breaker errors. For example, `ArgumentException`s are often logical errors and are indicative of a bug in calling code, rather than a downstream failure that might cascade.

To to have Mjolnir's circuit breakers ignore certain Exception types, set them at initialization time:

```csharp
CommandContext.IgnoreExceptions(new HashSet<Type> { typeof(ArgumentException) });
```

An alternative to using this global `IgnoreExceptions` is to explicitly handle these exceptions in your `Command` implementation.