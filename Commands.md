Commands are the heart of Mjolnir and operate with a fail-fast mentality. They apply [[timeouts|Timeouts and Cancellation]], track and react to errors using [[Circuit Breakers]], and avoid resource exhaustion by using [[Bulkheads]].

You wrap your [[potentially-dangerous code|When to Use]] by extending one of two base classes:
- [[`SyncCommand`]] for synchronous code
- [[`AsyncCommand`]] for asynchronous code

### Extending `SyncCommand`

TODO example(s)

### Extending `AsyncCommand`

TODO example(s)

### Invoking a Command

TODO example(s), explain throw/return. Encourage unwrapping early.


<sup>TODO Link off to the original documentation for Command, but make it clear that it's deprecated.</sup>
<sup>TODO Find a place to put `[Command]` documentation</sup>

=====
&laquo; [[Installing and Configuring]] &bull; [[Timeouts and Cancellation]] &raquo;