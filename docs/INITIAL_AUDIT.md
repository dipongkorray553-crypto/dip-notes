# DIP NOTES — Initial Repository Audit

**Status:** Phase 1 (audit only). No application source has been modified.
**Audit target:** `usememos/memos` @ `ccd4d6a` (`main`), audited 2026-12-14.
**Target repository:** `dipongkorray553-crypto/dip-notes` (does not exist yet at audit time).
**Product identity:** DIP NOTES — "Your Personal Knowledge Space".

---

## 1. Repository snapshot

| Property | Value |
|---|---|
| Upstream | https://github.com/usememos/memos |
| Default branch | `main` (only branch; 107 tags) |
| License | MIT — Copyright (c) 2025 Memos |
| Upstream description | Self-hosted note-taking app with a personal timeline and user-controlled sharing |
| Tracked files | 1,516 |
| Backend | Go 1.27.4, `net/http`, Connect RPC, gRPC-Gateway, Protocol Buffers (`buf`) |
| Frontend | React 19, TypeScript 7, Vite 8, Tailwind CSS v4, `@usememos/ui` (Base UI), React Query v5 |
| Storage | SQLite, MySQL (MariaDB 11.4 tested), PostgreSQL |
| CI | 8 workflows: backend tests, frontend tests, proto lint, canary image, demo deploy, release, stale, upgrade smoke |
| Tests present | 232 Go test files, 240 web test/spec files |

Key files verified present: `README.md`, `LICENSE`, `SECURITY.md`, `AGENTS.md`, `CONTEXT.md`, `.gitignore`, `.golangci.yaml`, `go.mod`, `go.sum`, `web/package.json`, `scripts/Dockerfile`, `scripts/compose.yaml`, `proto/api/*.proto`, `store/migration/**`, `web/public/site.webmanifest`, `web/public/favicon.svg`, theme files.

---

## 2. Existing architecture

### Backend (layering enforced by `depguard` in `.golangci.yaml`)

- `cmd/memos/` — Cobra/Viper CLI, server startup, declarative configuration (`plan/validate/apply/state`).
- `server/` — HTTP bootstrap, graceful shutdown, transports. Thin handlers in `server/api/` (Connect + gRPC-Gateway + SSE hub). Other servers: `server/fileserver/`, `server/frontend/` (embedded SPA via `go:embed`), `server/mcp/`.
- `core/` — business rules free of HTTP and SQL: `access`, `notification`, `memopayload`, `memoexport`, `usagelimit`, `identityprovider`, `instancesetting`, `user`, `configuration`, `memoembedding`.
- `store/` — facade, cache, `Driver` interface, migrations; drivers in `store/db/{sqlite,mysql,postgres}/`.
- `markdown/` — Goldmark-based parser/renderer with Memos syntax extensions.
- `filter/` — CEL compiler → IR → per-driver SQL; filterable field schema.
- `provider/` — AI, IdP, and storage backends configured via instance settings.
- `internal/` — reusable plumbing (`identifier`, `email`, `webhook`, `ratelimit`, …) with no Memos vocabulary.
- `proto/api/`, `proto/store/` — API/storage schemas; generated outputs live in `proto/gen/` (Go/OpenAPI) and `web/src/types/proto/` (TS). Generated files must never be hand-edited.

Import direction: `cmd → server → core → store → {provider, markdown, filter} → internal`.

### Frontend

- `web/src/` — React SPA: Connect clients (`connect.ts`), auth state, hooks (React Query), contexts, components, lib, locales, themes.
- `@usememos/ui` is the design system: CSS tokens `--mu-*` and Tailwind utilities `mu-*`. Light/dark are package themes (`data-theme` on `<html>`); `paper.css` is an app theme that must define all 29 tokens at ≥4.5:1 contrast and is checked by `tests/paper-theme.test.ts`.
- Memo composition goes through `web/src/components/MemoEditor` (documented in its README).
- Offline support: `web/src/lib/offline/` (IndexedDB drafts, outbox, reading copy, reachability) + service worker `web/src/sw/sw.ts`, built by `web/vite/service-worker.mts`.
- Locales: `web/src/locales/*.json`; any new `en.json` key must be translated into all locales or `tests/locale-resources.test.ts` fails.

### Storage / migrations

Three driver implementations plus `store/migration/{sqlite,mysql,postgres}/LATEST.sql` and versioned folders (`26.10`, `26.11`, `26.12`). Changes to schema must add migrations for **all three** drivers and update each `LATEST.sql`.

### API and auth (verified)

- Public routes are a single source of truth in `server/api/acl_config.go` (sign-in, refresh, instance profile/settings, public user data, public memos/attachments/reactions/relations, shared memo, SSO list).
- Auth: JWT access tokens (15 min), JWT refresh tokens (30 days), Personal Access Tokens; issuer `memos`, key ID `v1`. Password hashing uses bcrypt (`core/user/user.go`, `server/api/user_service.go`).
- Protection mechanisms found in source: bcrypt, JWT, rate limiting (`internal/ratelimit`, `server/api/test/ratelimit_test.go`), CSP/security headers, `HttpOnly`/`SameSite` cookie flags, CORS handling, DOMPurify sanitization, parameterized queries, file-server checks (`server/fileserver/`), decompression-bomb and size guards in `core/memoexport`.

---

## 3. Existing features (verified — do not duplicate)

- Short-form memos with Markdown, personal timeline, tags, visibility/private/public/shared links, shared spaces with members and roles.
- Memo **pinned** field exists in `proto/api/memo_service.proto`, store model and export format; sorting by `pinned` is supported. This is not the same as a full "Favorites" system.
- Reactions (typed `reaction_type`) exist; no dedicated "favorite" reaction is documented.
- Search: CEL-backed filters, ordering/sorting, quick-find dialog, semantic search playground (AI provider), tag suggestions, transcription playground.
- Attachments, drawings/canvas, maps with Leaflet/MapLibre, link metadata, calendar view, column grid, memo relations.
- Backup/restore/export: `core/memoexport` implements a ZIP-based Memos Export Format with JSON records and attachments; golden tests cover legacy and current formats; export UI in `Settings/MemoExportSection`.
- Offline mode with drafts/outbox/reading copy and service worker; settings UI in `Settings/OfflineSection`.
- PWA manifest (`web/public/site.webmanifest`), favicon, maskable icon, apple-touch icon.
- Pagination, list/grid/calendar/map views, themes (light/dark/paper), 100+ locale files, SSO/IdP, access tokens, usage limits, MCP server.

---

## 4. Missing features relative to the DIP NOTES brief

| Requested | Verified state | Design decision needed |
|---|---|---|
| DIP NOTES brand identity | Absent (Memos brand is upstream, assets are in a separate `usememos/.github` repo) | Create new assets; do **not** reuse the Memos logo |
| Quick Capture | No dedicated quick-capture entry point found | Add a UI affordance over existing memo creation |
| Daily Journal / Meeting Note templates | No template system found | Add client-side templates; consider server schema only if sync is required |
| Distraction-free Focus Mode | Absent | UI-only feature |
| Improved search/filters | CEL filters and semantic search already exist | Improve UX rather than duplicate engine |
| Favorites and Pinned notes | `pinned` exists; "Favorites" does not | Decide: reuse `pinned`, or add a new field with migration in 3 drivers |
| Advanced Markdown/JSON export | ZIP export with JSON records exists | Extend existing exporter rather than create a parallel path |
| Smart Reminders, Productivity Insights | Absent (user stats exist but are not insights) | Define scope; likely client-side first |
| Custom Collections | Spaces (collaboration boundaries) exist; "collections" do not | Decide whether collections are personal-only or mapped to spaces |
| Enhanced PWA / better offline | PWA + offline outbox already exist | Improve existing flows, do not rewrite |
| Keyboard Shortcut Manager | Shortcuts exist in components, no manager/setting UI | Add a discoverable shortcut map |

---

## 5. Security review (verified behaviour and risks)

**Verified protections:** bcrypt password hashing; short-lived JWT access tokens and refresh tokens; PATs; public-route allow-list; bcrypt/JWT tests; rate limiting with tests; CSP and security headers; HttpOnly/SameSite cookies; CORS policy; DOMPurify sanitization; file-server range/thumbnail/auth handling; export decompression-bomb guard; input validation in services; store tests including driver containers.

**Risks / constraints:**

1. `server/api/acl_config.go` is security-critical: adding any public endpoint without review exposes data. Keep every new endpoint behind auth unless explicitly designed public.
2. Three database drivers mean an authorization or migration bug can be driver-specific; test all three.
3. User content is Markdown/HTML-rendered: any new preview/export path must keep sanitization.
4. Attachments and backup/restore are high-risk surfaces: preserve size/type checks and the export bomb guard.
5. `SECURITY.md` states only the latest release receives fixes; a fork must define its own support policy and not imply upstream patches.
6. No secrets or `.env` values are committed (`.env` and `.env.*` are ignored, with `!.env.example`). Never add real credentials.
7. Dependency vulnerabilities were **not** scanned in this audit (no `govulncheck`/`pnpm audit` run yet); that is a Phase 6 task.
8. Deployment risk is largely operational: TLS, reverse proxy, limiting users, and keeping the instance updated are documented upstream requirements.

---

## 6. Dependency and toolchain risks

- Go 1.27.4 is required by `go.mod` and the Docker build; **Go is not installed in the current environment** — install via `pkg install go` (or use Docker) before Phase 6/12.
- Node v26.14.0 is available and satisfies `engines.node >= 24`; `pnpm` 12.29.0 is installed while `packageManager` pins `pnpm@11.0.1`. Use Corepack or install the pinned version to avoid lockfile/tooling drift.
- `@usememos/ui`, `@usememos/editor`, `@usememos/canvas` are versioned packages (26.12.x). Branding must be built on the package's tokens/utilities; overriding them wholesale risks breaking accessibility tests and dark theme.
- TypeScript 7 / Vite 8 / Biome 2 are recent majors: keep formatting/lint changes scoped and run `pnpm lint` after each UI phase.
- Generated proto outputs (`proto/gen/`, `web/src/types/proto/`) must be regenerated with `buf generate`, never hand-edited.

---

## 7. Database risks

- Any schema change requires migrations for SQLite, MySQL and PostgreSQL plus all three `LATEST.sql` files; missing one breaks that driver.
- Never overwrite production databases or user data; work only on disposable test databases (`store/test/` uses TestContainers).
- Existing migrations are versioned `YY.MM`; DIP NOTES changes must use a new version folder consistently across drivers.
- Export/import must retain the `core/memoexport` validation rules to avoid corrupting user data.

---

## 8. UI/UX limitations and customization map

**Limitations:** the UI shell, login page, sidebar, and theme tokens come from `@usememos/ui`; the brand wordmark is external to this repo; all new locale keys must be translated everywhere; the service worker caches app files and shown images but never API responses; paper theme requires all 29 tokens and 4.5:1 contrast.

**Safe customization entry points (no rewrite):**

| Area | Files / mechanism |
|---|---|
| Product name, tagline, favicon, manifest | `web/public/site.webmanifest`, `web/public/favicon.svg`, `web/index.html`, README/docs |
| Login/signup branding | `web/src/components/AuthPageLayout.tsx`, auth page components, new brand asset files |
| Sidebar identity | `web/src/components/AppSidebar/*` (routes, header/brand slot) |
| Color system | `web/src/themes/*.css` + `@usememos/ui` token overrides (`--mu-*`), respecting `tests/paper-theme.test.ts` |
| Dashboard, note views, settings | `web/src/components/**`, `web/src/hooks/**` (React Query) |
| Empty/loading/error states | Existing components in `web/src/components/`, `OfflineUnavailable.tsx`, error toasts via `web/src/lib/toast.ts` |
| Locale strings | `web/src/locales/en.json` + all other locales (translation required) |

Design-system palette for DIP NOTES: background `#050A18`, primary `#2F7BFF`, secondary `#3DE0FF`, primary text `#F2F6FF`, secondary text `#9AA9C4`, surface `#101A30`, border `#263653`. These must be mapped to `--mu-*` tokens with contrast checks, not applied as arbitrary Tailwind colors.

---

## 9. Build and test requirements (from `AGENTS.md`)

```bash
# Backend
go run -buildvcs=true ./cmd/memos --port 8081
go test ./...
go test -v ./store/...
DRIVER=mysql MYSQL_VARIANT=mariadb go test -v ./store/test/...
go test -v -race ./server/...
go test -v -race ./internal/...
golangci-lint run
go mod tidy -go=1.27.4 && go fix -diff ./...

# Frontend (from web/)
pnpm install
pnpm dev
pnpm lint
pnpm test
pnpm test:offline   # needs Go + Playwright Chromium
pnpm build
pnpm release        # builds SPA into server/frontend/dist for go:embed

# Proto (from proto/)
buf generate && buf lint
```

No tests have been executed in this audit; results will be reported honestly in Phase 6/12. The Docker build requires the frontend to be released first (`pnpm release`) before the Go image build.

---

## 10. License and attribution findings

- Root `LICENSE`: **MIT, Copyright (c) 2025 Memos** — must be preserved verbatim.
- No `ATTRIBUTION.md`, `NOTICE`, or third-party license bundle exists in the repository; dependencies (`@usememos/ui`, `@usememos/editor`, `@usememos/canvas`, Go modules) carry their own licenses and must be inventoried in the new `ATTRIBUTION.md`.
- Upstream brand assets (logo/lockup, stock previews) are hosted in the separate `usememos/.github` repository, not in this tree. They are **not** included in the fork and must not become the DIP NOTES logo.
- The README's sponsor block and links are upstream content; DIP NOTES attribution must be added clearly without removing upstream credit or the license.
- Git history must be preserved by forking (not by re-initializing a new repository).

---

## 11. Implementation plan (phases, gates, and files)

**Phase 1 — Audit + Git setup (this phase)**
- Audit complete: this document.
- Pending approval: fork `usememos/memos` → rename to `dip-notes`, keep `upstream` remote, commit this audit, configure description/topics/public visibility.
- Gate: no source changes before approval.

**Phase 2 — Branding and design system**
- Create DIP NOTES logo/favicon/PWA icons, login/dashboard/sidebar branding, empty/loading/error states.
- Map the six-color palette to `--mu-*` tokens in `web/src/themes/`; keep contrast tests passing.
- Files: `web/public/*`, `web/src/themes/*`, `web/src/components/AuthPageLayout.tsx`, `web/src/components/AppSidebar/*`, `docs/`, `README.md`.

**Phase 3 — Frontend redesign**
- Restyle login/signup, dashboard, sidebar, editor, detail, search, tags, collections, profile, settings, theme selector, mobile/tablet layouts.
- Reuse `MemoEditor`, React Query hooks, `mu-*` tokens, existing loading/error patterns; add component tests.

**Phase 4 — Productivity features**
- P0/P1 first: Quick Capture, journal/meeting templates, Focus Mode, favorites decision, search/filter UX, extended export.
- P2 later: reminders, insights, collections, PWA/offline polish, shortcut manager.
- Every feature: requirements → UI → backend/migration if needed → tests → docs.

**Phase 5 — Backend/database**
- Keep Go layering; only add `core/<resource>` packages for new rules; validate inputs and resource-level permissions; add migrations to all three drivers when schema changes.

**Phase 6 — Security and testing**
- Run full Go/web suites, race tests, migration tests, offline/browser tests; add `docs/SECURITY.md`; run dependency vulnerability checks; never weaken protections.

**Phase 7 — Documentation and release**
- README with **real** screenshots from the running app, all listed docs files, `CHANGELOG.md`, `ATTRIBUTION.md`, versioned GitHub release, repository metadata.

**Acceptance:** branding implemented, core notes work, responsive UI verified, new features tested, no regressions, license/attribution intact, security documented, production build succeeds, docs accurate, GitHub configured.

---

## 12. Known issues at audit time

1. Go toolchain missing locally → backend tests/build cannot run yet.
2. Installed pnpm (12.29.0) differs from pinned `pnpm@11.0.1`.
3. Only `main` branch exists upstream; plan uses feature branches created from it.
4. Upstream brand assets are external; new DIP NOTES assets are required.
5. No third-party license inventory exists yet → `ATTRIBUTION.md` must be built from dependency manifests.
6. No screenshots of DIP NOTES exist yet → README screenshots must be captured from a real build in Phase 7; no fake images.
