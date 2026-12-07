# RTUB

Web platform and installable PWA of the Real Tuna Universitária de Bragança: public site plus the members' area.
Repository: https://github.com/luisfpires18/RTUB (public). Hosting: Azure App Service (`rtub-dev`, `rtub`).
Stack: ASP.NET Core on .NET 10 (minimal-API endpoints, a few controllers), EF Core 10 + SQLite, ASP.NET Identity, React 19 + Vite portal (Node 22), PWA with Web Push, Cloudflare R2, xUnit v3 + Moq + FluentAssertions.
Layers: `RTUB.Core` (entities, enums) → `RTUB.Application` (services, repositories, EF Core) → `RTUB.Web` (host, endpoints, React portal in `portal/`).
Integration branch: `dev` (GitHub default). Production branch: `master`.

## Repository rules
- Never, without the owner's explicit request: release `dev → master`, hotfix to `master`, touch remotes, force-push, or delete a branch other than a merged task branch.
- Never discard or reset working-tree changes that were there before you started.
- Only GitHub Actions deploys. Never publish by hand or from Visual Studio.
- The repository stays secret-free: no passwords, keys, tokens, VAPID private keys or secret-bearing connection strings in any tracked file. Placeholders only. `appsettings.Development.json` is tracked, so secrets go in user-secrets locally and Azure App Settings for DEV/PROD. Check `git diff` for secrets before finishing.
- Never drop the v1 messaging tables (`docs/react-messages.md`). Other schema rules and the never-drop list: `docs/db-cleanup-inventory.md`.
- Removed modules (games, bets, MyTuno, images, labels) stay removed.
- Preserve behaviour unless the task changes it. No unrelated refactoring: an unrelated finding becomes a GitHub issue.
- Branch name: `<type>/<NNN>/<slug>` (`feat`, `fix`, `chore`); `NNN` is the next unused number in the global sequence.

## Gotchas
- `ApplicationDbContext` is a partial class split across files. Edit the right partial.
- EF Core: one context per operation through `IDbContextFactory<ApplicationDbContext>`.
- The portal build `src/RTUB.Web/wwwroot/portal` is committed and published as-is. Rebuild it and commit it with every portal source change.
- `global.json` selects the Microsoft Testing Platform runner, so `dotnet test` takes `--project <path>`.
- A plain `dotnet run` writes to `src/RTUB.Web/app.db` and uses whatever your user-secrets hold. Use the `Local` launch profile.
- An empty database needs the `AdminUser:Password` user-secret on first start (`README.md` → *Getting started*).
- Graphify (`graphify-out/`, git-ignored, read by the `graphify` MCP server in `.mcp.json`): use `graphify explain "<sym>"` and `graphify affected "<sym>"`, not `graphify query`. The graph has no edge across HTTP, so grep for portal `fetch` calls to `/api/*`. Verify findings against source. Rebuild with `graphify extract . --code-only` only when application structure changes.

## Run and test
```bash
# Run locally: http://localhost:5178, database .local/app.db, no real storage or mail
dotnet run --project src/RTUB.Web/RTUB.csproj --launch-profile Local

# Build, then the test project the change affects
dotnet build RTUB.sln --no-restore --configuration Debug
dotnet test --project tests/RTUB.Core.Tests --no-build --configuration Debug
dotnet test --project tests/RTUB.Application.Tests --no-build --configuration Debug

# All four suites (slow; CI runs them on every PR)
dotnet test --configuration Release

# React portal, from src/RTUB.Web
npm run check:portal
npm run build:portal

# Pre-merge checks: restore, Debug build, Core and Application tests, portal checks
.ai/checks.sh
```
`.ai/checks.sh` does not run `RTUB.Web.Tests`, `RTUB.Integration.Tests`, the Release build or `npm run build:portal`. Run those yourself when the change touches them.
Docs or tooling changes need no test suite, except that `tests/RTUB.Web.Tests/Deployment/` lints the Markdown docs, workflows and scripts.

## Release and deploy
- Merge into `dev` → **Deploy • DEV** (`rtub-dev`).
- Release: raise the root `VERSION` (SemVer), then merge `dev → master` with a **merge commit** → **Deploy • PROD** (`rtub`).
- After every production release and every `hotfix/*` → `master`: merge `master` back into `dev`, then raise `dev`'s `VERSION` to the next unreleased number. Never leave `dev` on a released version.
- **Rollback • PROD** redeploys an archived version without rebuilding. `GET /api/version` reports the running version and commit.
- Full runbook (release, rollback, hotfix, database restore, member release notes in `releases/<VERSION>.json`): `docs/release-and-rollback.md`.

## Docs
Read `docs/architecture/system-index.md` first: it maps every area to its files and docs. Read only the doc the task needs.
- Each React module: `docs/react-<module>.md` (API, permissions, rules). Rules for every module: `docs/react-portal-pilot.md`.
- Standards: `docs/backend-practices.md`, `docs/frontend-practices.md`, `docs/pwa-practices.md`.
- Permissions overview: `docs/permissions.md`. Push catalogue: `docs/push-notifications.md`. Member activity status: `docs/member-activity-status.md`.
- Settings per environment, user-secrets, VAPID keys: `docs/configuration-runbook.md`.
- CI/CD and Azure environments: `docs/ci-cd-and-azure-environments.md`. R2 storage and backups: `docs/cloudflare-r2-and-database-backups.md`.
- Performance budgets: `docs/performance-gate.md`. Architecture decisions: `docs/architecture/adr/`.
