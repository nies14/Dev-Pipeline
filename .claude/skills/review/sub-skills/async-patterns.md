# Async Patterns Check

_Read `_protocol.md` first — including the 2-Level Tracing Protocol._

**Scope:** C# files (.cs) with async code.
**Report section title:** `Async Patterns`

## Severity Calibration

- 🔴 Critical: `async void` method or fire-and-forget `Task` in a critical path whose exception can crash the process, sync-over-async deadlock (`.Result`/`.Wait()` on a context-captured task), race condition causing data corruption
- 🟠 High: `Task` returned by an async call that is neither awaited nor observed, missing `await` before a returned `Task` inside a `using`/`try`
- 🟡 Medium: Sequential awaits that could be `Task.WhenAll`, `Task.Run` wrapping already-async code, missing `ConfigureAwait(false)` in library code
- 💭 Low: Minor async cleanup improvement
- ⚠️ Manual: Cannot verify from code — developer must test async behavior at runtime

**This check owns un-awaited/unobserved tasks, `async void`, sync-over-async, and sequential `await` / `Task.WhenAll`.** The performance and code-quality checks do not flag them.

**Owned by other checks — do not flag them here:** resource leaks in an error path and swallowed errors (error-handling); timers, event handlers, and `IDisposable`s that are not released (runtime-behavior); blocking calls and `async void` inside the ASP.NET Core request pipeline itself (aspnet-patterns).

## Focus Areas

- **Unobserved tasks:** Async methods called without `await` (fire-and-forget), `Task` discarded without handling. Trace callers to see if ANYTHING in the call chain observes the exception — do not flag if a wrapper (e.g., a background task queue with logging) handles it.
- **`async void`:** Only acceptable for event handlers. Anything else should return `Task`.
- **Sync-over-async:** `.Result`, `.Wait()`, `.GetAwaiter().GetResult()` on tasks — deadlock and thread-pool starvation risk.
- **Sequential vs parallel:** Multiple independent `await` statements in sequence that could be `Task.WhenAll`. `await` inside a `foreach` when `Task.WhenAll(items.Select(...))` (or `Parallel.ForEachAsync`) would work.
- **Race conditions:** Shared mutable state accessed across awaits without synchronization (`SemaphoreSlim`, `lock` cannot span `await`), check-then-act on shared collections, non-thread-safe types (`List<T>`, `Dictionary<,>`, `DbContext`) used from parallel tasks.
- **Cancellation:** `CancellationToken` accepted but not passed to downstream async calls; cancellable operations (HTTP, DB, delays) with no token; `OperationCanceledException` swallowed.
- **`Task.Run` anti-patterns:** `Task.Run(() => SomeAsync())` wrapping already-async code; `async` lambda with no `await`; `Task.FromResult` where the method is `async` for no reason.
- **`ValueTask`:** awaited more than once or stored.

## Tracing

Prioritize: methods in request handlers, hosted/background services, event handlers, `Main`/top-level statements. In tracing notes, record whether each caller awaits/observes the returned `Task`.

## Check-Specific Rules

- For unobserved tasks: trace ALL callers before flagging — a `TaskScheduler.UnobservedTaskException` handler, a background-queue wrapper, or `BackgroundService` exception handling may catch it.
- For sequential awaits: confirm the operations are truly independent (no ordering constraint, no shared state dependency, not sharing one `DbContext`).

## Comment Guidance

- Show the caller chain for unobserved tasks: "This method is called here without `await`, and no continuation or try/catch observes the task at the call site or above."
