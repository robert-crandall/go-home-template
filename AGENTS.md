# AGENTS.md

A template for a small self-hosted web app: a SvelteKit SPA compiled into a
single Go binary, with auth, Postgres, file uploads, and web push already
working. The backend is [`go-home-server`][foundation], imported as a Go module
rather than vendored - so `internal/` here is thin, and most behaviour you might
go looking for lives in that dependency. What this repo owns is the frontend,
the embed, and the build.

[foundation]: https://github.com/robert-crandall/go-home-server

This file is the source of truth for working in this repo.
[`README.md`](README.md) is for people running the app;
[`docs/tech-stack.md`](docs/tech-stack.md) records *why* each decision was made
(ADRs D1-D11). Neither is a task list - this is.

## Setup

Needs Go 1.26+, Bun 1.3+, and a Postgres you already run. Node is not required
and is not used (see the bunfig gotcha below).

```sh
make setup        # bun install, ./uploads, .env from .env.example, first frontend build
createdb app      # matches DATABASE_URL in .env.example
```

The two test suites want their own databases, and this repo does not create
them:

```sh
createdb go-home-template_test    # the DB-backed Go test
```

## Commands

Most workflows go through the Makefile. All of these were run in this repo; the
times are measured on a warm cache and nothing here is slow.

| Command | What it does | Time |
| --- | --- | --- |
| `make build` | frontend, then `bin/go-home-template` | ~3s |
| `make test` | `go test ./...` (builds the frontend first if missing) | ~8s |
| `make check` | `svelte-check` over the frontend | ~3s |
| `cd web && bun run test` | Vitest component and unit tests | ~3s |
| `make spec` | regenerate the API contract - **commit both outputs** | ~3s |
| `make install-mcp` | install the module-named MCP binary into `~/.local/bin` | ~1s |
| `make mcp-token` | mint an MCP token and write its app config | ~1s |
| `make mcp-config` | print the MCP client `mcpServers` JSON | <1s |
| `make dev` | Vite on `:5173` proxying to the Go API on `:8080` | - |
| `go vet ./...` | CI runs this; `make` has no target for it | - |

Narrower forms, which are usually what you want:

```sh
go test ./internal/app/ -run TestSpecIsByteStable   # one Go test
cd web && bun run test src/routes/login/page.test.ts # one frontend test file
```

There is no linter or formatter beyond `go vet` and `svelte-check`. Keep Go
`gofmt`-clean.

## Layout

| Path | What's there |
| --- | --- |
| `cmd/server` | the binary that ships; wiring, config, migrations |
| `cmd/openapi` | spec generator - runs with nil DB pools, on purpose |
| `cmd/mcp` | MCP server, deliberately zero tools |
| `internal/app/routes.go` | **every route is registered here**, by both entry points |
| `internal/cicd` | no code - table-tests the shell scripts under `scripts/ci/` |
| `web/src/lib/` | API client, auth store, sign-out and theme picker components |
| `web/src/themes.css` | Replaceable theme values: DaisyUI palette plus application tokens |
| `web/src/app.css` | Token-backed component recipes and global defaults |
| `web/static/theme.js` | Blocking theme initialization and the picker's shared preference API |
| `web/src/testing/` | Token-contract/state tests and an unshipped stress theme |
| `web/src/routes/(app)/` | signed-in pages; the auth guard wraps this group |
| `web/src/**/*.test.ts` | Vitest component and unit tests |
| `scripts/ci/` | the decisions `.github/workflows/publish.yml` and `notify.yml` make |

Do not edit, and do not read for intent:

- `docs/openapi.json` and `web/src/lib/api/schema.d.ts` - generated **and**
  committed. Change routes, then run `make spec`. CI fails on any diff.
- `web/build`, `web/.svelte-kit`, `bin/`, `.bin/`, `web/node_modules` - output.

## Conventions

Each of these has a worked example already in the tree. Read the exemplar rather
than inventing a second pattern.

- **Adding a route** - `registerAppState` in `internal/app/routes.go` is the
  full example: `huma.Register` with an explicit `OperationID`, `Errors`, and
  `Security` from `apisec`. `RegisterRoutes` may only *describe* routes; it must
  never query. CI's `spec` job runs it with nil pools and no `DATABASE_URL`, so
  a query during registration panics there. Then `make spec` and commit both
  generated files.
- **Adding a page** - a `+page.svelte` under `web/src/routes/(app)/`, and that
  is the whole procedure. There is no navigation array and no shell component to
  register it with; `(app)` is a `+layout.ts` guard with no `+layout.svelte`
  beside it, so a page in the group inherits a session and nothing else.
- **Auth guards live in a `load`, not a component** -
  `web/src/routes/(app)/+layout.ts`. A component-level guard flashes the page
  before redirecting.
- **API errors are the server's words** - `web/src/lib/api/errors.ts`. There is
  no status-code-to-message table in the frontend and adding one is a
  regression.
- **Go tests** are stdlib `testing` only - no assertion library - and usually
  table-driven with the table inlined in the `range`. `TestProbeURL` in
  `cmd/server/healthcheck_test.go` is the exemplar; match the shape of the
  nearest existing test rather than importing a new style. Tests here carry a
  comment saying what a weaker version of the test would fail to catch; that is
  a real convention, not decoration.

## Gotchas

These are the things that waste an hour.

- **The frontend must be built before the Go compile.** `web/dist.go` does
  `//go:embed all:build`, so on a clean checkout `go build ./...` fails with
  `pattern all:build: no matching files found`. `make test` and `make build`
  handle the ordering; a bare `go test ./...` after `make clean` does not.
- **`web/bunfig.toml` is load-bearing and fails silently.** `[run] bun = true`
  is what stops `bun run` from honouring vite's `#!/usr/bin/env node` shebang
  and building under Node. Missing, moved, or typo'd, Bun reports no error - it
  just uses Node. CI asserts it explicitly. Do not "tidy" that file.
- **jsdom is pinned to 30.0.1 in `web/`.** With Bun 1.3.14 and Vitest 5.x,
  jsdom `>=30.1.0` (including 31.0.0) fails before any tests run with an
  invalid `EventTarget` receiver because its WebIDL `#impl` private field does
  not cross Bun's `DONT_CONTEXTIFY` VM global proxy. Dependabot ignores
  `>=30.1.0`; recheck `bun run test` before advancing the pin, and do not
  switch to Node.
- **TypeScript is held below 7 in `web/`.** TS7 drops `ts.factory`, which breaks
  both `svelte-check` and `openapi-typescript` (so it takes out `make spec`).
  Dependabot ignores `>=7.0.0`.
- **`TEST_DATABASE_URL` unset means the DB-backed test skips**, so a green
  `make test` can mean "it did not run". To actually run it:
  `TEST_DATABASE_URL=postgres://localhost:5432/go-home-template_test?sslmode=disable go test ./internal/app/ -run TestAuthRefusalStrings`
- **Themeability is a first-class requirement.** All app-authored colors,
  typography, spacing, radii, shadows, and visual states consume semantic
  tokens. Concrete values belong in `web/src/themes.css`; recipes belong in
  `web/src/app.css`. DaisyUI owns its component internals. The shipped palette
  is a replaceable default, not a fixed style. No theme-name branches or
  `dark:` color patches in components.
- **Use semantic classes, not raw scales.** `btn btn-primary`, `input`,
  `p-page`, `gap-field`, and `max-w-form` are exemplars. `p-6`,
  `text-red-500`, `text-base-content/50`, and literal inline styles bypass the
  contract. Structural layout (`flex`, `w-full`) is fine. The frontend suite
  checks every Svelte component and production CSS file. Extend its small
  structural/component allowlist for a real use case; add new visual roles to
  the theme instead of exempting a screen. Use literal class strings,
  conditional literal classes, or class directives so the checker can inspect
  them; opaque dynamic classes and attribute spreads are rejected.
- **Overrides sit directly in `@layer utilities`.** DaisyUI uses utility
  sublayers, so `base`/`components` overrides silently lose. Unlayered CSS wins
  too hard. Follow the control recipes already in `app.css`.
- **Theme attributes alone prove nothing about legibility.** Exercise focus,
  selected, disabled, loading, and error states in light/dark and with
  `web/src/testing/stress-theme.css` injected into the running page. Set
  `data-theme="stress"` on `<html>` after injection. Check computed typography,
  spacing, radii and shadows, narrow layouts, and actual foreground/background
  contrast (body text at least 4.5:1). The fixture must not ship in the bundle.
  Component tests cover behavior; manual browser use covers rendered CSS.
- **`theme.js` must block in the head.** Both startup and the picker use its
  `window.appTheme` API. System removes `data-theme` so CSS follows OS changes
  without a listener. Storage failures are warned about and the current page
  remains switchable. The file is unhashed and must be served `no-cache`.
- **Render conditional markup only when it is needed.** Keeping closed or
  collapsed UI in the DOM makes component assertions ambiguous and adds
  accessibility noise.
- **`make init` rewrites every tracked text file** except `docs/tech-stack.md`
  and `scripts/init.sh`, then fails if the old identity survives anywhere. New
  docs that name the app are handled automatically; just never hardcode the slug
  into `scripts/init.sh`.
- `make docker-smoke` needs Docker and takes minutes. It is deliberately not in
  CI. Do not run it as routine validation.

## Pull requests

CI (`.github/workflows/ci.yml`) runs five jobs and all must pass: `web`
(bunfig assertion, `bun install --frozen-lockfile`, `bun run check`,
`bun run test`, `bun run build`), `go` (`go build`, `go vet`, `go test`),
`spec` (`make spec`, then `git diff --exit-code` on the two generated files),
`integration` (all Go tests against real Postgres), and `docker-build` (a
cache-only image build).

Local preflight - a subset of CI, not an equivalent:

```sh
make build && make check && (cd web && bun run test) && go vet ./... && make test && make spec
```

The Docker build has no cheap local equivalent; `make docker-smoke` is the
heavyweight one, and CI's version only builds.

Tests are required for behaviour changes. Browser tests are deliberately not
used in this template: integration tests cover the real HTTP and database
boundary, Vitest covers rendered components and pure frontend logic, and Go
artifact tests cover the shippable embedded build. Manual use of a running app
is the substitute for browser-only behavior such as viewport interaction.

Commit subjects are imperative and
sentence case with no Conventional Commits prefix ("Close the drawer when the
viewport crosses lg"). The body explains *why*, and says what was measured -
including that the new test was confirmed to fail without the change.
