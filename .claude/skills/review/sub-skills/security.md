# Security Check

_Read `_protocol.md` first._

**Scope:** controllers, endpoint handlers, middleware, auth logic, validation code, config files, dependency manifests, files with raw SQL or ORM queries, logging calls, error handlers.
**Report section title:** `Security`

## Severity Calibration

- 🔴 Critical: SQL injection, XSS, exposed credentials, auth bypass, data loss risk
- 🟠 High: Missing auth check, CORS misconfiguration, rate limiting gap on sensitive route, request input not validated before use, internal details or sensitive data in an error response
- 🟡 Medium: Sensitive data in logs, missing security header
- 💭 Low: Minor hardening opportunity, defense-in-depth suggestion
- ⚠️ Manual: Cannot verify from code — developer must test manually (e.g., pen test a flow)

For Critical and High findings, briefly explain the attack vector.

**This check owns** query injection (SQL/ORM), request input validation, sensitive data in logs and error responses, hardcoded secrets, CORS, security headers, cookie flags, and rate limits. The database-patterns, aspnet-patterns, error-handling, and config-dependencies checks do not flag them.

**Owned by other checks — do not flag them here:** auth middleware order (aspnet-patterns); a vulnerable dependency version (config-dependencies).

## Focus Areas

### Authentication & Authorization

- Every controller/endpoint has `[Authorize]`, `RequireAuthorization()` or a fallback policy applied (check intentional `[AllowAnonymous]`)
- Authorization checks exist where needed (role/policy-based, resource-ownership checks via `IAuthorizationService`)
- No auth bypass paths (e.g., missing attributes on specific endpoints)
- JWT/token handling: issuer, audience, lifetime and signing key validated in `TokenValidationParameters`; rotation strategy present; secure storage guidance

### Input Validation & Injection

- Request body/query/params validated before reaching the service layer (DataAnnotations/FluentValidation, `[ApiController]` model validation; bind to DTOs, not entities, to avoid over-posting)
- SQL/ORM queries use parameterized inputs — no raw SQL string concatenation with user input
- EF Core: no `FromSqlRaw`/`ExecuteSqlRaw` with string concatenation or interpolation of user input — use `FromSqlInterpolated`/`ExecuteSqlInterpolated` or parameters; Dapper/ADO.NET use parameters
- No dynamic code execution (Roslyn scripting, `Assembly.Load`, reflection on user-controlled type names) and no unsafe deserialization (`BinaryFormatter`, `TypeNameHandling` other than `None`) of user input
- File upload paths sanitized, no path traversal (`../` in filenames)
- XSS prevention: user-supplied content not rendered as HTML without encoding (`Html.Raw`, `MarkupString` in Blazor only on sanitized content)
- CSRF protection (antiforgery tokens) on state-changing endpoints when using cookies

### Data Exposure

- Error handlers don't leak stack traces, DB error details, or internal paths to clients (`UseDeveloperExceptionPage` only in Development; `ProblemDetails` without exception details in production)
- Sensitive fields (passwords, tokens, secrets) excluded from API responses
- No secrets or credentials hardcoded in source (API keys, DB URLs, JWT secrets, private keys)
- Logging doesn't include sensitive data (passwords, tokens, PII, full credit card numbers)

### HTTP Security

- CORS configured restrictively (no `AllowAnyOrigin()` with credentials; no wildcard origins in production)
- Security headers present (middleware or reverse proxy sets `X-Content-Type-Options`, `X-Frame-Options`, CSP, HSTS via `UseHsts`, etc.)
- Rate limiting (`AddRateLimiter`/`UseRateLimiter` or gateway) on authentication endpoints and sensitive routes
- Secure cookie flags set (`HttpOnly`, `Secure`, `SameSite`)

### Dependency & Config

- No known-vulnerable patterns (e.g., JWT validation with `ValidateIssuerSigningKey = false` or `RequireSignedTokens = false`, a `ServerCertificateCustomValidationCallback` that always returns true)
- Secrets come from user-secrets, environment variables, or a vault — not hardcoded or committed in `appsettings.json`
- Debug/dev endpoints (health with secrets, introspection) not exposed in production config
- File upload security: type validation (not just extension), size limits enforced

### OWASP Top 10 Compliance

Check for patterns matching: Broken Access Control, Cryptographic Failures, Injection, Insecure Design, Security Misconfiguration, Authentication Failures, Software Integrity Failures, Security Logging Failures, SSRF.

## Check-Specific Rules

- False-positive addition: some patterns are intentional (e.g., a public endpoint that requires no auth) — check conventions before flagging.
- Findings table adds a **Risk** column (the attack vector) between Issue and Recommendation.
