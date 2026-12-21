# Documentation Check

_Read `_protocol.md` first._

**Scope:** all changed files, with particular attention to README, docs/, API docs, XML doc comments (`///`), and CLAUDE.md.
**Report section title:** `Documentation`

## Severity Calibration

- 🔴 Critical: none — a documentation gap is High at most
- 🟠 High: Public API endpoint undocumented
- 🟡 Medium: README not updated for changed behavior, inaccurate doc reference
- 💭 Low: Missing XML doc on public member, minor doc improvement opportunity
- ⚠️ Manual: Cannot verify from code — developer must check manually (e.g., rendered output of docs)

**Owned by other checks — do not flag them here:** a removed public API with no deprecation notice (migration); a new env var that is not documented (config-dependencies); a breaking change with no migration guide (migration).

## Focus Areas

- **README updates:** Does the README reflect new features, changed behavior, or new setup steps?
- **API documentation:** Are new/changed endpoints documented (parameters, request body, response shape, status codes)?
- **Code comments for complex logic:** The "why", not the "what" — complex algorithms, non-obvious trade-offs, workarounds
- **XML doc comments:** `<summary>`, `<param>`, `<returns>`, `<exception>` present on public APIs? Parameters and return values described? OpenAPI annotations (`ProducesResponseType`) current?
- **Configuration documentation:** New config options and changed defaults — documented with examples? (New env vars: owned by config-dependencies.)
- **CLAUDE.md updated:** If new patterns were introduced that future contributors should know, is CLAUDE.md updated?
- **Internal accuracy of changed docs:** File paths, directory references, import paths, and code examples in docs actually match the project structure
- **Cross-reference consistency:** When docs reference other files or directories, do those targets exist?

Evaluate: could a new team member understand these changes from the documentation alone?

## Check-Specific Rules

- False-positive additions: internal implementation details, pure refactoring with no behavior change, and test-only files generally don't require doc updates; check for docs-as-code setups where docs are generated automatically.
- Checklist protocol addition: list the changed files that affect public behavior (endpoints, public types/members, config, env vars) and check each for corresponding accurate docs.

## Comment Guidance

- Be specific about what is missing and where it should go.
