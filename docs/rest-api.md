# Per-user REST API

> Living document: kept in sync with the implementation. See also [admin.md](admin.md) (instance administration) and [decisions.md](decisions.md).

**There is no admin UI.** Everything a user can do in their own space is exposed as a **per-user REST API** (`/api/v1/...`, JSON) — scriptable (curl, automated migration) and covered by integration tests. The API is strictly scoped to the authenticated user: a token only ever sees and manages its own user's data.

## Auth

`Authorization: Bearer <api-token>` — the **same API token as the GReader API** (see [auth.md](auth.md); stored SHA-256-hashed in `data/<user>/tokens.json`). The token determines the user; there is no cross-user access. `GET /health` is the only unauthenticated endpoint (Docker healthcheck).

## Conventions

- JSON in/out; homogeneous error envelope `{ "error": { "code": "...", "message": "..." } }`; semantic HTTP status codes; idempotent PUTs.
- OpenAPI schema generated with **`utoipa` + `utoipa-axum`** (compile-time annotations), served at `/api/v1/openapi.json` (Swagger UI at `/api/v1/docs`).
- Writes go to `data/<user>/feeds.json` / `tokens.json` (atomic temp-file + rename) and the user's SQLite DB; the files stay hand-editable (restart required after manual edits).

## Endpoints (scope = everything a user can do in their space)

| Method / route | Role |
|---|---|
| `GET /api/v1/feeds` | List feeds |
| `POST /api/v1/feeds` | Add a feed by URL — `{ "feedUrl": "...", "groupId": "..."? }`; the URL is used **as-is** (no autodiscovery) |
| `PUT /api/v1/feeds/{id}` | Edit a feed (title, group, `enabled`, `refreshInterval`, retention overrides, `dedup`) |
| `DELETE /api/v1/feeds/{id}` | Remove a feed and its items |
| `GET /api/v1/groups`, `POST /api/v1/groups` | List / create groups |
| `PUT /api/v1/groups/{id}`, `DELETE /api/v1/groups/{id}` | Rename / delete a group (its feeds move to the `default` group) |
| `PUT /api/v1/groups/order` | Reorder groups |
| `GET /api/v1/settings`, `PUT /api/v1/settings` | Read / update the user's `globalConfig` + per-feed/group overrides (interval, retention) in `feeds.json` |
| `GET /api/v1/errors` | Fetch error history (per feed: time, HTTP status, error, retry count, last success) |
| `DELETE /api/v1/errors/{feed}` | Reset a feed's backoff (`crawl.failures = 0`) |
| `POST /api/v1/refresh/{feed}` | Force an immediate refresh of one feed |
| `GET /api/v1/tokens` | List own API tokens (name, created, expires — never the hash) |
| `POST /api/v1/tokens` | Create a token `{ "name": "...", "ttlDays": N? }` — the token itself is returned **once** in the response, only its hash is stored |
| `DELETE /api/v1/tokens/{name}` | Revoke a token |
| `GET /api/v1/opml` | Export the user's `feeds.json` as OPML (file download) — see [opml.md](opml.md) |
| `POST /api/v1/opml` | Import OPML (multipart file upload, `multer`) — OPML categories map to groups |

## Not exposed over HTTP

Instance-level administration — create/delete accounts, edit `config.toml` / `data/users.json` — is **config files + CLI only** (see [admin.md](admin.md)).

## Test / checker bootstrap

The `greader-compat-checker` harness (see [greader-api.md](greader-api.md)) can provision a test instance fully by script: start tiny-cat-rss with a test `config.toml` → `tiny-cat-rss user create test` + `token create --user test` (CLI, prints the token once) → use the token as Bearer to `POST /api/v1/feeds`, `PUT /api/v1/settings` (1-minute interval), `POST /api/v1/opml` — or let the checker seed its own feeds via GReader quickadd.
