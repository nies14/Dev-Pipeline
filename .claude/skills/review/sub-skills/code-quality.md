# Code Quality & Conventions Check

_Read `_protocol.md` first._

_For C# files, also read `.claude/skills/backend/dotnet/SKILL.md` (project .NET best practices) and treat a deviation from it as a finding in your domain. Skip it if the changeset has no C#._

**Scope:** all changed production and test files.
**Report section title:** `Code Quality & Conventions`

## Severity Calibration

- 🔴 Critical: Broken core functionality, layer boundary violation causing data integrity risk
- 🟠 High: Significant structural problem, circular dependency, god function owning multiple concerns
- 🟡 Medium: Code smell, DRY violation at 3+ repetitions, deep nesting, naming inconsistency
- 💭 Low: Style inconsistency, minor refactoring opportunity, single-location magic number
- ⚠️ Manual: Cannot verify from code — developer must check manually

**Owned by other checks — do not flag them here:** `dynamic`/`object` typing, null-forgiving `!` and unsafe casts (csharp-strictness); error handling and swallowed exceptions (error-handling); unobserved tasks, `async void` and missing `await` (async-patterns); test presence and test names (test-coverage).

## Focus Areas

### Naming & Readability

- Variables/functions named for what they represent, not generic (`data`, `result`, `item`)
- Boolean variables/functions use `is`/`has`/`should`/`can` prefixes
- No single-letter variables outside loop indices
- Function names describe the action (verb-first)
- Clear, consistent, descriptive names throughout

### Complexity & Structure

- Functions under ~40 lines; long functions flagged for potential extraction
- No deeply nested conditionals (> 3 levels) — suggest early returns or extraction
- No god functions doing multiple unrelated things
- Single Responsibility Principle — each function/class has one reason to change
- Dead code and unused `using` directives removed
- Refactors reduce the number of concepts a reader must hold, not just relocate them — prefer restructurings that make branches/modes disappear; prefer deleting an abstraction over polishing it
- Watch total file size, not just diff size — a small diff that grows an already-large (~1000+ line) file is an extraction signal; decompose, then add
- No new conditional bolted onto an unrelated flow — that's a design smell, not a nit; repeated conditionals on the same shape signal a missing model or dispatcher

### Duplication & Abstraction

- No copy-pasted logic blocks — shared code extracted when pattern repeats 3+ times
- Abstractions match the domain, not forced DRY (don't over-abstract for 2 uses)
- Utility functions live in appropriate shared modules
- No feature-specific logic leaking into a shared/general-purpose module — keep logic in its owning layer
- No bespoke near-duplicate of an existing canonical helper — reuse it instead
- Records/DTO classes defined for method parameters and return values (not repeated tuples or anonymous shapes)
- Enums (or constants) used instead of magic strings/numbers

### Testing Signals

- No test code in production files, no production code in test files

### File & Directory Structure

- Files follow established naming convention (PascalCase, one primary type per file, file name matches the type); namespaces match folder structure
- New files placed in expected directory/project (Controllers/, Services/, Repositories/, etc.)
- No business logic in controllers/endpoint handlers — delegates to the service layer
- Test projects mirror the source project structure (`Foo.Tests` for `Foo`)

### Import Conventions

- `using` directives ordered (System first, then third-party, then project) or file-scoped/global usings used consistently per project convention
- No circular project/namespace references introduced
- Types use the narrowest accessibility (`internal`/`private` by default; `public` only for intended API)
- Static utility classes only for stateless helpers; services registered through DI rather than `static` access

### API Conventions (if applicable)

- REST endpoints follow resource naming: plural nouns, no verbs in paths
- HTTP methods match intent (GET reads, POST creates, PATCH partial updates, DELETE deletes)
- Consistent response shape (e.g., `{ data, error, message }` or project convention)
- HTTP status codes correct (201 create, 204 delete, 400 validation, 404 not found)

### ORM / Schema Conventions (if applicable)

- Entity class names PascalCase singular; `DbSet<T>` properties plural (EF Core convention)
- Properties PascalCase; relations and foreign keys explicitly configured (Fluent API / `IEntityTypeConfiguration<T>`)
- Soft delete pattern consistent (`DeletedAt`/`IsDeleted` with a global query filter if project uses soft delete)
- Created/updated timestamps present on all models

### Code Style

- Matches project's existing patterns (read existing code before flagging)
- No TODO/FIXME/HACK comments without a linked issue
- No `Console.WriteLine`/`Debug.WriteLine` for production logging (use `ILogger<T>` with structured message templates)

### Layer Boundaries

- Controllers handle HTTP concerns only; services handle business logic; repositories handle data. A service takes no `HttpContext`/`HttpRequest` and returns/throws no HTTP-specific types
- No circular dependencies introduced
- Dependencies injected through constructors against interfaces; no `new` of services inside other services
- Code matches pattern references cited in task spec Implementation Notes (pipeline mode)

## Comment Guidance

For structural findings, propose the move — not just the problem. Reach for a named restructuring: replace a conditional chain with a typed model or dispatcher; collapse duplicate branches into one flow; separate orchestration from business logic; move feature logic to its owning module; reuse the canonical helper; make a type boundary explicit; delete a pass-through wrapper; extract a helper or split a large file. Prefer the remedy that removes moving pieces over one that spreads the same complexity around.
