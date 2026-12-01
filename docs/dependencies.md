# Dependencies (challenge each one)

> Living document: kept in sync with the implementation (`Cargo.toml` is the source of truth for versions).

## File formats

What needs parsing, and the recommended crate for each file type:

| Data / file | Format | Crate |
|---|---|---|
| Server config `config.toml` (listen addr, data dir, token TTL, size caps) | TOML | `toml` |
| `feeds.json`, `data/users.json`, `data/<user>/user.json`, `data/<user>/tokens.json` | JSON, pretty-printed (2-space) | `serde` + `serde_json` |
| OPML import / export ([opml.md](opml.md)) | XML | `quick-xml` |
| OPML file upload on `POST /api/v1/opml` | multipart/form-data | `multer` |

No HTML parsing: there is **no autodiscovery** — feed URLs are used exactly as entered.

## Crate table

| Crate | Role | Decision |
|---|---|---|
| `tokio` | Async runtime (2 worker threads, thread savings via the refresh scheduler) | kept |
| `axum` | HTTP server / routing (GReader API + per-user REST API + `/health`) | kept |
| `hyper` + `hyper-rustls` | Feed fetching client (reuses hyper already present via axum; **no reqwest**) | kept |
| `rusqlite` (bundled) | SQLite, synchronous in a dedicated writer thread (command queue) | kept |
| `serde` + `serde_json` | JSON files (feeds.json, users.json, user.json, tokens.json) + REST API payloads | kept |
| `toml` | Server config file `config.toml` | kept |
| `chrono` | Dates | kept |
| `feed-rs` | Parsing RSS 2.0, Atom, RSS 1.0/RDF, **JSON Feed**; tolerant of malformed feeds (field reality) | kept |
| `clap` | CLI (`-V`/`--version`, `-v`/`--verbose`, `serve`, `user`, `token`, `refresh`, `import/export opml`) | kept |
| `argon2` | Account password hashing (argon2id + salt, PHC string in `user.json`) | kept |
| `sha2` | API token hashing (SHA-256 — tokens are high-entropy, no argon2 needed for them) | kept |
| `quick-xml` | OPML (XML) import/export | kept |
| `multer` | Multipart upload (OPML import on the REST API) | kept |
| `utoipa` | OpenAPI schema for the per-user REST API ([rest-api.md](rest-api.md)): compile-time annotations, generates the document from Rust types and can serve a Swagger UI | kept |
| `tracing` + `tracing-subscriber` | Structured logging | kept |
| `rand` + `hex` | Random API tokens, salts, UUIDs | kept |
| `greader-compat-checker` | **dev-dependency only**, pinned `=0.2.0`; black-box GReader conformance suite, run by `validations/run.sh` via `examples/greader_check.rs` | dev-only |

Principles: `default-features = false` wherever possible, TLS via **rustls** (static binary), audit `cargo tree -d` + `cargo audit` in CI.
- **RAM target: < 30 MB under load** (100+ feeds), measured in CI. Method on GitHub Actions: during the load test, sample the server process peak RSS from `/proc/<pid>/status` (`VmHWM`) — or wrap the server in `/usr/bin/time -v` and read "Maximum resident set size" — and assert < 30720 KB. See [delivery.md](delivery.md).
