# Configuration & Dependencies Check

_Read `_protocol.md` first._

**Scope:** `.csproj`/`Directory.Build.props`/`Directory.Packages.props`, `packages.lock.json`, `appsettings*.json`, `launchSettings.json`, user-secrets/.env files, CI/CD configs, Dockerfiles.
**Report section title:** `Configuration & Dependencies`

## Severity Calibration

- 🔴 Critical: Known CVE in added/updated dependency
- 🟠 High: Unmaintained dependency added, lock file out of sync with the `.csproj` package references, new required env var not documented
- 🟡 Medium: New optional env var not documented, new dep added without size/license check
- 💭 Low: Minor config improvement, optional hardening
- ⚠️ Manual: Cannot verify from code — developer must check (e.g., CVE database, runtime behavior of config)

**This check owns env var documentation, new env vars in all environments, vulnerable dependency versions, and the bundle size of a new dependency.** The documentation, migration, security, and performance checks do not flag them.

**Owned by other checks — do not flag them here:** hardcoded secrets (security); removed or renamed env vars (migration).

## Focus Areas

### Environment Variables

- New env vars are documented (README, `appsettings.json` defaults, `appsettings.Development.json` sample, or config docs)
- Default values are appropriate and safe (not dev-only defaults leaked to prod)

### Configuration Files

- Changes cover all environments (dev, staging, prod) consistently
- No dev-only settings leaked to production config
- Default values are explicitly stated and documented

### New Dependency Additions

For each new dependency added:
- **Size impact:** What is the package/published-output size and transitive dependency count? Is it proportionate to the value?
- **Maintenance status:** Is it actively maintained? Last release date? Open issues?
- **License compatibility:** Is the license compatible with the project (MIT, Apache 2.0 vs GPL)?
- **Known CVEs:** Check if the version has any known vulnerabilities
- **Necessity:** Could this functionality be achieved with an existing dependency or the BCL / framework (`Microsoft.Extensions.*`, `System.Text.Json`)?

### Dependency Version Updates

- Are the changelog/release notes for the updated version checked for breaking changes?
- Is the update a patch, minor, or major bump? Major bumps require closer scrutiny
- Are there any breaking changes that affect the current usage?

### Lock File Consistency

- If the project uses NuGet lock files (`packages.lock.json`, `RestorePackagesWithLockFile`), it is committed and up to date; otherwise package versions are pinned (or centrally managed via `Directory.Packages.props`)
- Package changes are consistent across projects in the solution (no version drift of the same package; no phantom additions)
- `TargetFramework`/SDK version in `global.json` matches CI and Docker base images

### Build Configuration & CI/CD

- New build steps or config changes don't introduce obvious inefficiencies
- CI/CD pipeline impacts are considered (new environment variables needed in CI?)
- Docker/container config changes are consistent and correct (SDK image for build, ASP.NET runtime image for run)
- Configuration binds through `IOptions<T>`; secrets come from user-secrets/environment/Key Vault, not committed `appsettings.json`

## Check-Specific Rules

- False-positive addition: an "unmaintained" dependency may be a stable, complete library (e.g., `Newtonsoft.Json`-style mature libraries) that legitimately doesn't need frequent updates.
- For each new or updated dependency: assess size impact, maintenance status, and risk level.
- Checklist protocol addition: per new dependency — size, maintenance, license, CVE; per updated dependency — breaking change scan; plus env var docs and lock file consistency.

## Comment Guidance

- For dependency risks: include specific details (license name, last publish date, CVE ID).
