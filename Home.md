### Important

**The documentation in this Wiki is for version 2.6.0, which is not yet released.** Documentation for the current version ([2.5.0](https://github.com/hudl/Mjolnir/releases/tag/2.5.0)) is in the [master README.md](https://github.com/hudl/Mjolnir/blob/master/README.md).

-----

# Mjolnir

[![](https://img.shields.io/badge/hudl-OSS-orange.svg)](http://hudl.github.io/)

When bad things like network issues or resource exhaustion happen (and they will!), Mjolnir helps you
- isolate them from the rest of the application/system.
- shed load from failing downstream dependencies.
- fail fast back to the caller.

Mjolnir is modeled after Netflix's awesome [Hystrix](https://github.com/Netflix/Hystrix) library. Some components are ports, but much of it has been written using C#- and .NET-specific features (e.g. `async/await`, `CancellationToken`s).

# Table of Contents

- [[When to Use]]
- [[Installing and Configuring]]
- [[Commands]]
- [[Timeouts and Cancellation]]
- [[Bulkheads]]
- [[Circuit Breakers]]
- [[Fallbacks]]