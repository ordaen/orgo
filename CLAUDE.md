# orgo

orgo (`github.com/ordaen/orgo`) is a public Go library for PostgreSQL-backed applications: the database connection
and schema migration (`pg`), repositories of models (`repo`, `model`, `cache`), change events (`events`), and smaller
packages built on them (REST handlers on gin, cron, settings, sessions, audit logs, websockets...). It is v0, released
with `vX.Y.Z` tags, and used by applications that pin a tag and vendor it. `README.md` is the user-facing overview.

**The repo is public on GitHub.** Nothing internal goes in, code, tests, docs or commit messages: no internal
hostnames, credentials or keys (nor test vectors made with them), no local paths.

## Layout

One package per folder, no `cmd/`, no application code:

- `pg`: the global `pg.DB` pool (pgx), the registered schema (`pg.Schema`, migrated by `pg.Connect` in one
  transaction), model mapping, writes with hooks, queries, the query logger. `pg/pgtest`: `Synctest` for DB tests.
- `model`: `model.Base`/`CreateOnly`, the IDs. `repo`: `repo.Base` and `repo.Cached` repositories. `cache`: the cache
  of `repo.Cached`. `events`: the hubs (`Creates`, `Updates`, `Deletes`, `System`).
- `handlers`: REST controllers and resources on gin (see `handlers/doc.go`). `gql`: GraphQL resolver helpers.
- Packages with tables, each with its `RegisterSchema` (called before `pg.Connect`): `actions`, `cron`, `files`,
  `logger`, `sessions`, `settings`, `statuser` (and `gql` for the tables it uses).
- Small ones: `cacher` (bbolt file cache), `changes`, `config`, `env`, `crypt` (AES-GCM at rest), `logs` (+ Sentry),
  `smtp`, `types`, `utils`, `validator`, `websocket`.
- `vendor/` is committed: `go mod tidy && go mod vendor` after a dependency change. Check with
  `go mod vendor -o <tmpdir> && diff -rq vendor <tmpdir>`: no difference.
- Gitignored: `.env*`, `_ignored/`, `*_custom_test.go` (local scratch tests: leave them alone).

## Checks

There is no CI, Makefile or lint config: run these before reporting work as done.

- `go vet ./...` and `go test -race ./...` (needs PostgreSQL, see below). For a touched package:
  `go test -race -count=1 ./<pkg>/...`.
- `gofmt -l $(git ls-files '*.go' | rg -v '^vendor/')`: empty except `handlers/controller_test.go`, not gofmt-clean
  since afb7791. Known: leave it as is unless asked.
- After a dependency change: the vendor check above, and `govulncheck ./...` when it is for a vulnerability.
- `golangci-lint run` reports old `errcheck` warnings: compare with the previous commit before blaming a change.

Test database:

- The packages with tables test against a real PostgreSQL. Their `TestMain` loads `../.env_test` (the repo root's
  `.env_test`, gitignored) with godotenv and stops if it is missing. It sets `DATABASE_HOST` (`host:port`),
  `DATABASE_NAME`, `DATABASE_USER`, `DATABASE_PASSWORD` (see "Testing requirements" in `README.md`).
- Each package uses its own schema (`orgo_<pkg>`, `orgo` for `pg`), so packages run in parallel on one database. The
  tests drop, create and clear their tables: use a dedicated database.

## Conventions

- Work on `main` only: no branches. Remote `origin` on GitHub.
- Commits follow the repo's own style, not Conventional Commits: `<pkg>[, <pkg>]: <imperative summary>` (`pg: add
  InsertTx`), with a body saying why and what was checked. One commit per step: the code and its tests together.
  Only with the user's approval; nothing is pushed without asking.
- A behaviour change (a default, a websocket command) reaches every application on its next bump: before removing or
  changing one, look for what relies on it; keep it compatible where possible, else mark it **Breaking** at release.

## Releasing

Only when the user asks for a release; ask before each commit and before the push.

1. The change commits are on `main` and the checks pass. Pick the version: semver on v0, the minor number for a
   feature or a breaking change, the patch number for fixes only.
2. `CHANGELOG.md` (Keep a Changelog) is written at release, not in the change commits: `## [vX.Y.Z] - YYYY-MM-DD`
   under an empty `## [Unreleased]`, with `### Added`/`Changed`/`Fixed`/`Removed` entries `- <pkg>: <what>` wrapped at
   ~115 columns (a dependency fix: `- go.mod: ...` under Fixed); breaking changes marked `**Breaking**` under Changed or
   Removed. Update the compare links at the bottom (`[Unreleased]` and the new `[vX.Y.Z]`).
3. A separate commit `release vX.Y.Z` with only `CHANGELOG.md`, then an annotated tag: `git tag -m vX.Y.Z vX.Y.Z`.
4. Push both: `git push origin main vX.Y.Z`. An application picks it up with
   `GOPROXY=direct go get github.com/ordaen/orgo@vX.Y.Z` (the module proxy can lag behind a fresh tag), then
   `go mod tidy && go mod vendor`.

## Rules for the code (from `README.md`)

- Every change has tests; every exported identifier has a doc comment starting with its name.
- Timed tests use `testing/synctest`, not sleeps. DB tests inside a bubble use `pgtest.Synctest`, with a small
  `MaxConns` (5) in the package's test config: opening or closing a pool connection in a bubble is fatal.
- No panic on runtime input: return an error. A panic only for definitions checked at application start.
- Queries are logged without their args. Where conditions are raw SQL with `?` placeholders; lists go through
  `pg.In`.
