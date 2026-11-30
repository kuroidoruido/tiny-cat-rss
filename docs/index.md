# tiny-cat-rss — Documentation

A self-hosted RSS feed aggregator in Rust, **headless**: the HTTP surface is the Google Reader API (GReader) for clients, a per-user REST API for management, and a `/health` endpoint. There is **no reading UI and no admin UI** — instance administration is done by editing config files by hand (restart required, no hot reload) and via the CLI. Designed to replace FreshRSS used purely as an aggregation server, while keeping the existing clients: **Read You** (Android) and **NewsFlash** (Linux desktop).

> Status: v0.1 (draft). Sections marked `[open]` are open decisions.

## How the docs are organized

The specification is split into topic files. **This documentation is living**: each file is completed and corrected as the implementation progresses (the corresponding code lives in `src/`); settled decisions are recorded in [decisions.md](decisions.md).

| File | Contents |
|---|---|
| [architecture.md](architecture.md) | General architecture, per-user isolation, storage model, multi-user, code layout |
| [auth.md](auth.md) | Authentication: per-user API tokens (GReader API + REST API) |
| [greader-api.md](greader-api.md) | GReader API: scope, endpoints, formats, item IDs, validation by `greader-compat-checker` |
| [rest-api.md](rest-api.md) | Per-user REST API `/api/v1/*`: all user actions, OpenAPI (`utoipa`) |
| [aggregation.md](aggregation.md) | Aggregation engine: polling, redirects, ETag/Last-Modified, backoff, size caps, GUID/dedup, concurrency |
| [retention.md](retention.md) | Article retention and purge |
| [opml.md](opml.md) | OPML import / export, per user (REST + CLI) |
| [admin.md](admin.md) | Instance administration: hand-edited config files + CLI, healthcheck, test bootstrap |
| [config-cli.md](config-cli.md) | `config.toml`, environment variables, CLI |
| [dependencies.md](dependencies.md) | File formats and dependency choices, principles, RAM target |
| [delivery.md](delivery.md) | Delivery: packaging, Docker, CI, quality |
| [decisions.md](decisions.md) | Summary of settled decisions and open questions |

## 1. Vision and goals

- **Headless**: no web rendering of articles and no admin UI. The service exposes the GReader API for RSS clients and a per-user REST API for management; instance administration is config files + CLI.
- **Lightweight**: single binary, 1 container, embedded SQLite, minimal RAM.
- **100% GReader compatible**: acceptance criterion = 100% of `greader-compat-checker` rules pass (a black-box conformance suite that only speaks ClientLogin, `/reader/api/0/*`, `GoogleLogin` header, token T).
- **Installable in one command**: `cargo install tiny-cat-rss`.
