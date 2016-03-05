### Important

**The documentation in this Wiki is for version 2.6.0, which is not yet released.** Documentation for the current version ([2.5.0](https://github.com/hudl/Mjolnir/releases/tag/2.5.0)) is in the [master README.md](https://github.com/hudl/Mjolnir/blob/master/README.md).

-----

Breakers track the success/failure rates of operations, and "trip" (open) if the failure rate exceeds a configured threshold. A tripped Breaker immediately rejects operations that attempt to go through it by throwing a `CommandRejectedException`.

After a configured period, the Breaker sends a test operation through. If the operation succeeds, the Breaker fixes itself (closes) and allows operations again.

### Configuration

Several properties of each Circuit Breaker can be configured at runtime. See [[Configuration Keys]] for details.

=====
&laquo; [[Bulkheads]]