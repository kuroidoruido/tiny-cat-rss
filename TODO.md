# TODO.md — implementation plan (tiny-cat-rss)

Goal: implement 100% of the spec in `docs/` (read `docs/index.md` first, plus `AGENTS.md` at the root), validated by `greader-compat-checker` at a **100% score (full mode, exit code 0)**.

## Working conventions (for every sub-agent)

- **1 step = 1 implementer sub-agent, then 1 validator sub-agent.** The validator re-runs the step's acceptance commands on a clean checkout of the step's commit and reports pass/fail. Only then is the step done.
- **1 commit per step**, on `main`, message format: `step-XX: <short english description>` (body optional). Use the standard Mistral Vibe commit trailer.
- **`greader-compat-checker` is a pinned dev-dependency** (`greader-compat-checker = "=0.2.0"` in `[dev-dependencies]`). Never modify, fork or vendor it. It is invoked through its public library API (`greader_compat_checker::run(Config)`) by the validation runner `examples/greader_check.rs` (examples are not shipped by `cargo install`). Scratch experiments go in `/tmp` only.
- **All repo content in English** (see `AGENTS.md` language policy): code, comments, docs, commit messages.
- Update the relevant file in `docs/` **in the same commit** whenever the implementation changes or refines the spec.
- If a point is blocking or ambiguous during implementation: choose the solution that best matches the directives in `AGENTS.md` / `docs/`, implement it, and record it in `/problems.md` (context, decision taken, alternatives considered).
- Quality bar for every step: `cargo build`, `cargo clippy --all-targets -- -D warnings`, `cargo fmt --check`, `cargo test` all green.

## Validation harness (modelled on the checker's own `targets/freshrss/` orchestrator)

`greader-compat-checker` v0.2.0 flags used: `--base-url`, `--user`, `--password`, `--prefix` (ours: API at root, omit), `--fixture-host`, `--fixture-port 0` (random), `--refresh-timeout`, `--label`, `--report-dir`, `--format=json,html,console`, full mode (no `--quick`), optional `--filter RULE`.

`validations/run.sh` must: build the server → start a throwaway instance in `/tmp` (free port on 127.0.0.1, test `config.toml`, `user create test`, `token create --user test`, `globalConfig.refreshInterval = "1 minute"`) → run the pinned checker (dev-dependency) through the runner: `cargo run --release --example greader_check -- --base-url http://127.0.0.1:<port> --user test --password <token> --fixture-host 127.0.0.1 --refresh-timeout 300 --label "tiny-cat-rss <version>" --report-dir validations/<timestamp>/ --format json,html,console` → copy `report.json` + `report.html` + a `score.txt` summary into `validations/<timestamp>/` (committed) → stop the instance, clean /tmp → exit with the checker's exit code. Extra checker args pass through (env `CHECKER_EXTRA_ARGS`, e.g. `--filter STREAM`). A 0% score at the beginning is expected and fine.

The runner `examples/greader_check.rs` maps its CLI args onto `greader_compat_checker::runner::Config` (`base_url`, `user`, `password`, `prefix`, `fixture_port`, `fixture_host`, `refresh_timeout`, `filter`, `quick`, `strict`, `report_dir`, `formats`, `label`), calls `greader_compat_checker::run(cfg)`, and exits with the returned code (0 ok / 1 failures / 2 unreachable / 3 setup impossible).

## Steps

### STEP-00 — Validation harness
- **Goal**: `validations/run.sh` + `validations/README.md` + `examples/greader_check.rs` (the runner calling the pinned dev-dependency `greader-compat-checker = "=0.2.0"`), as described above.
- **Files**: `validations/run.sh`, `validations/README.md`, `examples/greader_check.rs`, `Cargo.toml` (`[dev-dependencies]`).
- **Acceptance**: script runs end-to-end against the current hello-world binary; produces `validations/<timestamp>/{report.json,report.html,score.txt}` (score 0% expected); propagates the checker exit code; cleans up its /tmp instance.
- **Commit**: `step-00: validation harness running greader-compat-checker v0.2.0`

### STEP-01 — Project skeleton, config, CLI, `/health`
- **Goal**: compilable skeleton implementing `docs/architecture.md` §2.4 layout, `docs/config-cli.md`.
- **Files**: `Cargo.toml` (all crates from `docs/dependencies.md`, `default-features = false` where possible), `src/main.rs`, `src/config.rs`, `src/server/mod.rs` (axum, only `GET /health` → 200, no auth), CLI via clap: default/`serve`, `user create/delete`, `token create/revoke`, `refresh`, `import/export opml` (subcommands present; storage-backed ones can land in later steps but must parse), `-V/--version`, `-v/--verbose`, `--config`.
- **Config**: `config.toml` via `toml` + `TINY_CAT_RSS_*` env + CLI flags, priority CLI > env > file > defaults; decided defaults: `listen_addr = "0.0.0.0:10951"`, `api_token_ttl_days = 365`, `token_ttl_secs = 7200`, `fetch_timeout_secs = 20`, `max_backoff = "30 minutes"`, `max_body_bytes = 10485760`, `max_article_bytes = 5242880`.
- **Acceptance**: `cargo test` (config priority, defaults, CLI parse), `serve` starts and `GET /health` returns 200 without auth.
- **Commit**: `step-01: skeleton, config, CLI, /health`

### STEP-02 — Storage layer (files + SQLite)
- **Goal**: `docs/architecture.md` §2.1/§2.2 storage model.
- **Files**: `src/feeds/` (feeds.json model: schema v1 with `version`, `globalConfig`, `groups[]`, `feeds[]` incl. `crawl`; atomic temp+rename writes; **refuse to start on unknown `version`** with a message listing unknown/known/supported versions + link to docs; built-in duration parser `"<n> minute(s)|...|year(s)"`, `0`/`"unlimited"`, month=30d, year=365d), `src/auth/` user registry (`data/users.json`) and `data/<user>/user.json` (argon2id PHC), `src/auth/` tokens.json model (SHA-256 hash, `created`, `expires`), `src/store/` (per-user `articles.db`: DDL from §2.2 — `items`, `item_states`, `fetch_errors` + indexes; WAL; one dedicated writer thread per user behind a command queue).
- **Acceptance**: unit tests for duration parser, atomic writes, version refusal, DDL creation, writer queue; `user create` creates dir + files.
- **Commit**: `step-02: storage layer (users.json, user.json, feeds.json, tokens.json, SQLite)`

### STEP-03 — Auth + account/token CLI
- **Goal**: `docs/auth.md`.
- **Files**: token issue/verify/revoke (`rand` 256-bit, shown once, SHA-256 stored, fixed expiry date, default `api_token_ttl_days`), Bearer-token→user resolution middleware for REST, `user create` (argon2 password prompt/`--password`), `user delete`, `token create/revoke` CLI.
- **Acceptance**: unit tests (hash verify, expiry enforcement, revocation); CLI end-to-end in /tmp.
- **Commit**: `step-03: API token auth + user/token CLI`

### STEP-04 — GReader auth endpoints
- **Goal**: `docs/greader-api.md` auth part: `/accounts/ClientLogin` (login + API token → `Auth=`), `/reader/api/0/token` (T token, **2 h**, in-memory), `/reader/api/0/user-info`, `GoogleLogin: auth=<token>` middleware on `/reader/api/0/*`.
- **Files**: `src/server/greader/` (mod, auth routes, middleware).
- **Acceptance**: curl-based checks; checker rules `AUTH-*` pass via `validations/run.sh` with `CHECKER_EXTRA_ARGS="--filter AUTH"`.
- **Commit**: `step-04: GReader ClientLogin/token/user-info`

### STEP-05 — Subscription & tag endpoints
- **Goal**: `/reader/api/0/subscription/list`, `subscription/quickadd`, `subscription/edit`, `tag/list` — backed by the user's `feeds.json` (groups ↔ GReader labels `user/-/label/<group>`), per `docs/greader-api.md` formats (separators `|`, `%7c`, `feed/...`, `user/-/state/...`) as dictated by the checker rule table.
- **Files**: `src/server/greader/subscriptions.rs`, feeds.json read/write integration.
- **Acceptance**: checker rules `SUB-*`/`TAG-*` pass via `validations/run.sh` + `CHECKER_EXTRA_ARGS="--filter SUB"` (etc.).
- **Commit**: `step-05: GReader subscription/tag endpoints`

### STEP-06 — Stream, items, edit-tag, unread-count
- **Goal**: `/reader/api/0/stream/items/ids`, `stream/items/contents`, `stream/contents/...`, `unread-count`, `edit-tag`, `mark-all-read`; item IDs = `tag:google.com,2005:reader/item/<16 hex>` = SQLite `items.id` rowid (see `docs/greader-api.md`); pagination `c`/continuation; timestamps `o`/`at`; read states in `item_states` (`read`, `starred`, `kept-unread`).
- **Files**: `src/server/greader/streams.rs`, store queries.
- **Acceptance**: checker rules `STREAM-*`/`EDIT-*`/`UNREAD-*` pass via the harness with filters.
- **Commit**: `step-06: GReader stream/items/edit-tag/unread-count`

### STEP-07 — Fetcher
- **Goal**: `docs/aggregation.md` fetch path: hyper/hyper-rustls client, redirects **max 10** (record `crawl.finalUrl`), ETag/Last-Modified (304 = no parse), timeout 20 s, size caps (body 10 MiB / article 5 MiB), backoff x2 cap 30 min (`crawl.failures`), `feed-rs` parsing, GUID dedup (default GUID; fallback `sha1(link+pub)`, `+title`, `+content`; per-feed `dedup` override), upsert by `(feed_id, guid)`, update `crawl` in feeds.json, log to `fetch_errors`.
- **Files**: `src/fetcher/`.
- **Acceptance**: unit/integration tests against a local fixture HTTP server in /tmp (RSS 2.0, Atom, 304, redirects, backoff, oversize).
- **Commit**: `step-07: fetcher (HTTP, redirects, ETag, backoff, caps, parse, dedup)`

### STEP-08 — Scheduler + retention
- **Goal**: 5 s scheduler tick; per-feed interval (min 1 minute) from feeds.json; per-(user, feed) lock; **globally serialized fetch queue** (concurrency 1, no cross-user lock); retention job **1x/week + at startup**, batched DELETEs of 500 with `PRAGMA incremental_vacuum`, never purge starred/kept-unread (`docs/retention.md`).
- **Files**: `src/scheduler.rs`, retention in `src/store/`.
- **Acceptance**: integration test in /tmp: fixture feed quickadded → items appear after ~1 min; retention purge test with tiny limits.
- **Commit**: `step-08: scheduler + retention job`

### STEP-09 — Per-user REST API
- **Goal**: `docs/rest-api.md` — all `/api/v1/*` endpoints (feeds, groups + order, settings, errors + reset, refresh, tokens, opml), Bearer auth, `{error:{code,message}}` envelope, semantic codes, idempotent PUTs, OpenAPI via `utoipa` + `utoipa-axum` at `/api/v1/openapi.json` (+ Swagger UI `/api/v1/docs`).
- **Files**: `src/server/rest.rs` (+ utoipa wiring).
- **Acceptance**: integration tests (curl or reqwest-less hyper client) covering every endpoint for 2 users (isolation check).
- **Commit**: `step-09: per-user REST API + OpenAPI`

### STEP-10 — OPML + refresh CLI
- **Goal**: `docs/opml.md`: OPML export (`GET /api/v1/opml`) and import (`POST /api/v1/opml`, multipart via `multer`) with `quick-xml`; CLI `import/export opml --user`; `refresh` CLI wiring to the scheduler.
- **Files**: `src/feeds/opml.rs`, REST handlers, `src/main.rs` CLI.
- **Acceptance**: round-trip test export→import in /tmp; checker can quickadd (already covered), OPML categories → groups.
- **Commit**: `step-10: OPML import/export (REST + CLI) + refresh CLI`

### STEP-11 — Delivery: Docker, CI, README, CHANGELOG
- **Goal**: `docs/delivery.md`: multi-stage `Dockerfile` → `distroless/static` + static musl binary (external HTTP probe on `/health`, no HEALTHCHECK command); `.github/workflows/ci.yml`: fmt, clippy `-D warnings`, build, unit + REST integration tests, `cargo audit`, `cargo tree -d` review, **checker full mode via `validations/run.sh` (must exit 0)**, RAM check < 30 MB (30720 KB) under load with 100 local fixture feeds, sampling peak RSS via `/proc/<pid>/status` VmHWM; Docker buildx push to GHCR + Docker Hub; `CHANGELOG.md`; `README.md` with FreshRSS migration guide.
- **Files**: `Dockerfile`, `.dockerignore`, `.github/workflows/*.yml`, `README.md`, `CHANGELOG.md`.
- **Acceptance**: `docker build` succeeds locally if docker is available (otherwise CI dry-run), workflow YAML valid, README/CHANGELOG present.
- **Commit**: `step-11: Dockerfile, CI, README, CHANGELOG`

### STEP-12 — Validation loop to 100%
- **Goal**: run `validations/run.sh` (full mode); iterate on failures (each fix = its own commit `fix: ...`) until score = **100%**, checker exit code 0, reports committed under `validations/`.
- **Acceptance**: `validations/<latest>/score.txt` shows 100%, exit code 0.

### STEP-13 — Maintainability review pass
- **Goal**: after 100%, a full read-through of the codebase for maintainability/evolvability (naming, module boundaries, error handling, duplication, test coverage, doc/code drift). Record findings in `/problems.md` (or a `docs/review.md` if spec-level) and apply the safe improvements.
- **Commit**: `step-13: maintainability review pass`

## Open questions / assumptions

- Reports produced under `validations/` are committed to the repo (one per run, timestamped). (Confirmed by the user.)
- The checker is pinned as a **dev-dependency** `greader-compat-checker = "=0.2.0"` (confirmed by the user); it is invoked via `examples/greader_check.rs`, never modified or vendored.
- Steps run sequentially on `main`; each step's commit must keep the build green and all tests passing.
