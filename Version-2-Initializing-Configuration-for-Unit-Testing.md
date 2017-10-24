This is documentation for old version. For version 3 and newer `MjolnirConfiguration` is injectable.

Some parts of Mjolnir aren't (yet) easily injected - [configuration](https://github.com/hudl/Mjolnir#installing--configuring) is one.

Commands [assume](https://github.com/hudl/Mjolnir/blob/master/Hudl.Mjolnir/Command/Command.cs#L39) that configuration has been initialized and is available, but the out-of-the-box `ConfigProvider` implementation doesn't automatically get set (and is by default `null`).

To test code that has a Command in it, you'll need to initialize the `ConfigProvider` first. If you're using [Moq](https://github.com/Moq/moq4), it might look something like this:

```csharp
var mock = new Mock<IConfigProvider>();
// Optional: Mock the behavior of the provider's .Get()
// to control inaccessible configuration during tests.
ConfigProvider.UseProvider(mock.Object);
```

Calling `UseProvider` should be enough. *Most* config values in Mjolnir are either injectable or have a default that won't get in the way; setting the provider just gets around NullReferenceExceptions that can happen when config values are accessed within `ConfigurableValue`.

If you do mock the `.Get()` behavior with custom properties, you may want to tear that behavior down at the end of the test. Otherwise, since ConfigProvider is global, it will leak into other tests and affect their behavior.