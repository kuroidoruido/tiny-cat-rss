# Configuration and CLI

> Living document: kept in sync with the implementation.

## Config file: `config.toml`

- **TOML** file named `config.toml` (path via `--config` flag, or default location `./config.toml` then `~/.config/tiny-cat-rss/config.toml`) **+ environment variables** as override (12-factor for Docker, `TINY_CAT_RSS_<KEY>`, e.g. `TINY_CAT_RSS_LISTEN_ADDR`). Priority: **CLI flags > env > file > defaults**.
- The file holds the *server-level* config only (per-user defaults live in `feeds.json` `globalConfig`, see [architecture.md](architecture.md)). Example with the **decided default values**:

```toml
listen_addr = "0.0.0.0:10951"     # default port: 10951
data_dir = "data"                 # contains users.json + one directory per user

# API tokens (GReader clients + REST API)
api_token_ttl_days = 365          # default API-token lifetime; each token still has a fixed expiry date
token_ttl_secs = 7200             # T token (GReader write ops): 2 h, in memory only

# Fetching
fetch_timeout_secs = 20           # global timeout per feed fetch
max_backoff = "30 minutes"        # backoff cap (x2 per failure), duration string like in feeds.json
max_body_bytes = 10485760         # 10 MiB max per HTTP response body
max_article_bytes = 5242880       # 5 MiB max per article content
```

- `config.toml`, `users.json`, `feeds.json`, `tokens.json` are edited by hand when needed — **no hot reload: restart the server after manual edits** (see [admin.md](admin.md)).

## CLI

- `tiny-cat-rss` / `tiny-cat-rss serve`: start the server.
- `tiny-cat-rss user create <name>`: provision an account without starting the server — password prompt (or `--password <pw>`) stored as an **argon2id hash** in `data/<name>/user.json`; creates the `users.json` entry and empty `feeds.json` / `tokens.json`.
- `tiny-cat-rss user delete <name>`: delete the account and its directory.
- `tiny-cat-rss token create --user <name> [--name <label>] [--ttl-days N]`: create an API token (printed once, hash stored in `tokens.json`); `tiny-cat-rss token revoke --user <name> --name <label>`.
- `tiny-cat-rss refresh --user <name> [--feed <id>]`: force an immediate refresh of one feed (or all of the user's feeds).
- `tiny-cat-rss import opml <file> --user <name>` / `tiny-cat-rss export opml <file> --user <name>` (see [opml.md](opml.md)).
- `-h` / `--help`, `-V` / `--version` (`clap` conventions); `-v` / `--verbose` (`clap` convention: `-V` = version, `-v` = verbose).
