# When To Use

What dangerous code might you wrap in a Mjolnir [Command](#commands)?
- Network operations (inter-cluster, database, cache, search, etc.).
- Operations that use files or read/write from/to disk.

Mjolnir works best with I/O-bound dependencies. Things like:
- Network calls between microservices.
- Interaction with dependent systems like caches, queues, and search indexes.
- HTTP calls to third-party systems like analytics services, cloud APIs, and payment processors.
- Operations that use files or interact with disk.

To isolate these dependencies, you wrap them in a Mjolnir Command <sup>[TODO link]</sup> and invoke it. Commands operate with a fail-fast mentality. They apply timeouts<sup>[TODO link]</sup>, track and react to errors using Circuit Breakers<sup>[TODO link]</sup>, and avoid resource exhaustion by using Bulkheads<sup>[TODO link]</sup>.

Mjolnir isn't optimized for dependencies are potentially CPU-bound. While it might help, it simply doesn't isolate them as well. Hudl's architecture has a [different set of systems](http://public.hudl.com/bits/archives/2014/11/12/queuing-up-heavy-tasks-to-an-autoscaling-worker-farm/) that handle CPU-bound work.

<sup>[TODO prev/next]</sup>