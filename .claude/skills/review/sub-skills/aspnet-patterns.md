# ASP.NET Core Patterns Check

_Read `_protocol.md` first — including the 2-Level Tracing Protocol._

_For C# files, also read `.claude/skills/backend/dotnet/SKILL.md` (project .NET best practices) and treat a deviation from it as a finding in your domain. Skip it if the changeset has no C#._

**Scope:** controller files, minimal API endpoint files, middleware files, filters, `Program.cs` / `Startup.cs` app setup files.
**Report section title:** `ASP.NET Core Patterns`

## Severity Calibration

- 🔴 Critical: `UseAuthentication`/`UseAuthorization` registered after the endpoints they must protect, a protected endpoint with no `[Authorize]` / `RequireAuthorization()` where its siblings have it, `async void` action or middleware crashing the process, blocking on `.Result`/`.Wait()` in a request path (thread-pool starvation)
- 🟠 High: Pipeline order wrong (exception handler not first, `UseRouting` after `UseAuthorization`, CORS after endpoints), response started and then written again ("The response has already started"), scoped service captured by a singleton
- 🟡 Medium: Missing `[ApiController]` / model-validation handling, route parameter type mismatch (`{id}` vs `string`), `HttpContext` used after the request completed, missing `CancellationToken` on an action that does I/O
- 💭 Low: Minor middleware or routing improvement, optional hardening
- ⚠️ Manual: Cannot verify from code — developer must test the request flow manually

**This check owns ASP.NET Core mechanics:** middleware pipeline order (including authentication/authorization before endpoints), DI lifetimes, response-started errors, action return types and route parameter binding. **Owned by other checks — do not flag them here:** input validation, CORS policy contents, security headers, cookie flags, and rate limits (security); other un-awaited tasks and `async void` outside the request pipeline (async-patterns).

## Focus Areas

- **Middleware ordering:** `UseExceptionHandler` first; then `UseHttpsRedirection`, `UseStaticFiles`, `UseRouting`, `UseCors`, `UseAuthentication`, `UseAuthorization`, then endpoints. Authentication must come before authorization, and both before `MapControllers`/`Map*`. Cheap checks (auth) before expensive operations.
- **Authorization coverage:** Every endpoint that needs protection has `[Authorize]`, a fallback policy, or `RequireAuthorization()`. Trace sibling endpoints for consistency; check for stray `[AllowAnonymous]`.
- **Async actions:** Actions and middleware must return `Task`/`Task<T>` — never `async void`, never `.Result`/`.Wait()`/`.GetAwaiter().GetResult()`. Unhandled exceptions are caught by the exception-handling middleware only if it is registered and the exception propagates through the awaited chain.
- **Response already started:** Writing to `HttpContext.Response` after `next()` has begun the response, or both returning a result and writing to the body, throws `InvalidOperationException`. Trace all code paths in middleware that write the response.
- **DI lifetimes:** Singleton services must not take scoped dependencies (e.g., `DbContext`); `HttpContext` must not be stored beyond the request; hosted services need `IServiceScopeFactory` for scoped work.
- **Binding and return types:** Route parameter types match the action signature (`{id:int}` constraints); actions return `ActionResult<T>`/`TypedResults` with the correct status codes rather than `object`; `[FromBody]`/`[FromQuery]` sources are explicit where ambiguous.
- **Cancellation:** Actions that call I/O accept a `CancellationToken` and pass it down.

## Tracing

Prioritize: auth-sensitive endpoints, endpoints with async operations, endpoints handling file uploads. Callers here means app startup/pipeline registration (max 3) — note global middleware and filters before the endpoint and exception handling after; callees means service calls and every code path that writes to the response.

## Check-Specific Rules

- Check for global filters, a fallback authorization policy, `ProblemDetails`/exception-handler middleware, and conventions registered in files outside the diff (`Program.cs`, extension methods like `AddXxx`/`UseXxx`) before flagging.

## Comment Guidance

- Explain the ASP.NET Core behavior (e.g., "`UseAuthorization` runs before `UseAuthentication` here, so `User` is never populated and every `[Authorize]` request is rejected as anonymous").
