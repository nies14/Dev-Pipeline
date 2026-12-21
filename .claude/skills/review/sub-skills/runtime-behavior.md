# Runtime Behavior Check

_Read `_protocol.md` first — including the 2-Level Tracing Protocol._

**Scope:** C# files (.cs).
**Report section title:** `Runtime Behavior`

## Severity Calibration

- 🔴 Critical: Memory leak in hot path (e.g., event handler subscribed on every request and never unsubscribed, `HttpClient` created per request exhausting sockets), thread-pool starvation causing request timeouts
- 🟠 High: Mutation of shared/static state without synchronization, undisposed `IDisposable` in a frequently called path, blocking call outside a hot path (e.g., a sync file read in a rarely called admin endpoint)
- 🟡 Medium: Unnecessary large object retention (captured closure, static cache without bounds), boxing in a loop
- 💭 Low: Minor runtime optimization opportunity
- ⚠️ Manual: Cannot verify from code — developer must profile at runtime

**This check owns thread-pool blocking from synchronous I/O and CPU-heavy work in request handlers, and `IDisposable`s, event handlers, timers, and closures** that are not cleaned up. The performance and async-patterns checks do not flag them.

**Owned by other checks — do not flag them here:** unbounded in-memory growth of collections (performance); `.Result`/`.Wait()` sync-over-async (async-patterns).

## Focus Areas

- **Thread-pool blocking:** Synchronous I/O in request handlers (`File.ReadAllText`, sync `HttpClient`/ADO.NET calls), CPU-heavy computations on request threads without offloading — these starve the thread pool and delay all other requests
- **Memory leaks:** Event handlers subscribed (`+=`) without a matching unsubscribe, `Timer`/`PeriodicTimer` without disposal, static collections that only grow, closures capturing large scopes unnecessarily
- **Disposal:** `IDisposable`/`IAsyncDisposable` instances (streams, `HttpResponseMessage`, `DbConnection`, `CancellationTokenSource`, `Timer`) not wrapped in `using`/`await using`; `new HttpClient()` per call instead of `IHttpClientFactory`
- **Shared state and thread safety:** Static or singleton mutable fields, non-thread-safe collections accessed from multiple requests, lazy initialization without `Lazy<T>`/locking
- **Reference vs value:** Mutating shared objects passed by reference, returning internal mutable collections, in-place mutation (`List.Sort`, `Reverse`) when callers expect immutability; struct copy surprises with mutable structs
- **Allocation hot spots:** Boxing of value types, string concatenation in loops (use `StringBuilder`), LINQ allocations in tight loops, `Regex` constructed per call instead of cached/`[GeneratedRegex]`
- **Finalizers/GC:** Finalizers without `Dispose(bool)` pattern, large object heap churn from big arrays/strings

## Tracing

Prioritize: methods in hot paths (called per-request, per-item in a loop), methods with closures, event handlers, hosted services. Note call frequency in tracing notes — some patterns are innocuous at small scale; estimate actual impact given the frequency.

## Comment Guidance

- Explain the runtime mechanism (e.g., "Each request subscribes a handler to the singleton `EventBus` but never unsubscribes, so after N requests there are N handlers rooted and none of the request objects can be collected").
