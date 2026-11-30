# Instance administration (config files + CLI only)

> Living document: kept in sync with the implementation. See also [decisions.md](decisions.md).

**There is no admin UI.** Instance-level administration is done by **hand-editing configuration files** and with **CLI commands**. **No hot reload: restart the server after manual edits.** (Everything a *user* does in their own space is exposed via the [per-user REST API](rest-api.md) — this file covers only instance-level admin.)

## Files edited by hand

| File | Content |
|---|---|
| `config.toml` | Server-level config: `listen_addr`, `data_dir`, `api_token_ttl_days`, size caps (`max_body_bytes`, `max_article_bytes`) — see [config-cli.md](config-cli.md) |
| `data/users.json` | Global account registry |
| `data/<user>/user.json` | Account credential: username + argon2id password hash |
| `data/<user>/tokens.json` | API tokens (SHA-256 hashes + fixed expiry dates) — see [auth.md](auth.md); also manageable via REST/CLI |
| `data/<user>/feeds.json` | Subscriptions, groups, refresh intervals, retention, crawl state — **the main file you edit**; see [architecture.md](architecture.md) for the schema; also manageable via REST/CLI |

`feeds.json` is pretty-printed JSON (2-space indent) precisely so it can be edited by hand, diffed and versioned in Git. Writes by the server are atomic (temp file + rename). **After editing any of these files by hand, restart the server to apply the changes.**

## CLI

- `tiny-cat-rss` / `tiny-cat-rss serve`: start the server.
- `tiny-cat-rss user create <name>`: create an account — prompts for a password (or `--password <pw>`) and stores its **argon2id hash** in `data/<name>/user.json`; also creates the `users.json` entry, empty `feeds.json` / `tokens.json`, and the directory.
- `tiny-cat-rss user delete <name>`: delete an account and its whole directory.
- `tiny-cat-rss token create --user <name> [--name <label>] [--ttl-days N]`: create a GReader/REST API token. The token is **printed once**; only its SHA-256 hash + expiry are stored in `tokens.json`. Revoke with `token revoke --user <name> --name <label>` (or `DELETE /api/v1/tokens/{name}`).
- `tiny-cat-rss refresh --user <name> [--feed <id>]`: force an immediate refresh (one feed, or all of the user's feeds). Also available per feed via `POST /api/v1/refresh/{feed}`.
- `tiny-cat-rss import opml <file> --user <name>` / `tiny-cat-rss export opml <file> --user <name>` (see [opml.md](opml.md)); also available per user via REST (`GET/POST /api/v1/opml`).
- `-h` / `--help`, `-V` / `--version`, `-v` / `--verbose` (`clap` conventions: `-V` = version, `-v` = verbose).

## Healthcheck

`GET /health` — **no authentication**, consumed by the Docker healthcheck. Returns 200 when the server is up.

## Test / checker bootstrap

To run `greader-compat-checker` against a test instance (see [greader-api.md](greader-api.md)):

1. Write a test `config.toml` (dedicated `data_dir`, size caps, `api_token_ttl_days`).
2. `tiny-cat-rss user create test` then `tiny-cat-rss token create --user test` (keep the printed token).
3. Set the default refresh interval to 1 minute (`globalConfig.refreshInterval` in `data/test/feeds.json`, or `PUT /api/v1/settings` with the token).
4. Start the server, run the checker in full mode — it seeds its own test feeds via quickadd.
