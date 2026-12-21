# C# Strictness Check

_Read `_protocol.md` first — including the 2-Level Tracing Protocol._

_For C# files, also read `.claude/skills/backend/dotnet/SKILL.md` (project .NET best practices) and treat a deviation from it as a finding in your domain. Skip it if the changeset has no C#._

**Scope:** C# files (.cs) from the changeset.
**Report section title:** `C# Strictness`

## Severity Calibration

- 🔴 Critical: Cast or `Unsafe.As` hiding a runtime crash (`(T)(object)x`), `#pragma warning disable` / `[SuppressMessage]` masking a real nullability or correctness warning, null-forgiving `!` on a value that can be null at runtime
- 🟠 High: Widespread `object`/`dynamic` leaking across assembly boundaries, nullable reference types disabled in a new project/file (`#nullable disable`), public API returning `null` where the signature promises non-null
- 🟡 Medium: Unnecessary `dynamic`/`object`, unchecked `as` result dereferenced, loose generic constraint, missing `readonly`/`sealed`/`required` where intent is clear
- 💭 Low: Minor typing improvement, stricter typing opportunity (records, enums, value objects)
- ⚠️ Manual: Cannot verify from code — developer must check compiler warnings (nullable, analyzers) in the build output

**This check owns `dynamic`/`object` typing, null-forgiving `!`, and unsafe casts.** The code-quality check does not flag them.

## Focus Areas

- `dynamic` and `object` usage — is it lazy or necessary? Check whether a proper type, generic, or interface exists
- Casts — direct `(T)x` casts and `as T` followed by dereference without a null check; double casts through `object`; prefer pattern matching (`is T t`, `switch` expressions)
- Null-forgiving operator (`!`) — trace to see if null is actually impossible at that point
- `#pragma warning disable`, `[SuppressMessage]`, `#nullable disable` — what is being suppressed and why?
- Nullable annotations: parameters/returns/properties annotated accurately (`string?` vs `string`); `required` or constructor initialization for non-nullable properties; `default!` as a lazy initializer
- Overly loose generics, missing constraints (`where T : class`), unnecessary generic complexity
- Missing explicit accessibility or return types on public API; public mutable collections (`List<T>` exposed instead of `IReadOnlyList<T>`)
- `Task`/`Task<T>` return types — `Task<object>`, `async void`
- LINQ that loses type info (`.Cast<T>()`, `.OfType<T>()` hiding bad data); `First()`/`Single()` where `FirstOrDefault()` plus handling is intended (or vice versa)
- Dictionary/index access without handling a missing key (`dict[key]` vs `TryGetValue`)
- Patterns that would fail with `<Nullable>enable</Nullable>` and `<TreatWarningsAsErrors>`

## Tracing

Trace significant methods with logic (not DTOs, records or interface declarations). Prioritize: public/internal API surface first, then methods with casts, `dynamic`, or `!`.

## Check-Specific Rules

- False-positive addition: `object`/`dynamic` that is immediately narrowed (e.g., a deserialized value validated with a type pattern) is acceptable. `!` on a value assigned by a framework (EF Core navigation properties, DI-injected fields set via `[SetsRequiredMembers]`) is acceptable when documented.
- Checklist protocol addition: per file, identify `dynamic`/`object`, casts, `!`, warning suppressions, and public members without accurate nullability annotations.

## Comment Guidance

- Show the exact unsafe pattern and the safe alternative.
