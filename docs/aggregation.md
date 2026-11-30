# Aggregation engine

> Living document: kept in sync with the implementation.

- Per-feed polling, **per-feed interval with a global default** (`globalConfig.refreshInterval` in `feeds.json`, e.g. `"1 hour"`), expressed as a duration string. **Minimum allowed: 1 minute** per feed (essential for fast test cycles with `greader-compat-checker`); the scheduler's internal granularity is a **5-second tick**, not a minute-based cron.
- Support for **ETag / Last-Modified** (304 = no parsing); both stored in `feeds.json` under `crawl`.
- **Redirects**: follow up to **10** redirects; the final URL is recorded in `crawl.finalUrl` and used for subsequent fetches.
- **Size caps** (configurable in `config.toml`, defaults decided): `max_body_bytes` = 10 MiB max per HTTP response body; `max_article_bytes` = 5 MiB max per article content. Over the cap: the article is truncated or the fetch is logged as an error, depending on which cap is hit.
- Exponential backoff on errors: **x2, capped at 30 minutes** (`max_backoff = "30 minutes"` in `config.toml`), reset on first success; consecutive failure count kept in `crawl.failures`.
- Global fetch timeout per feed: **20 seconds** (`fetch_timeout_secs = 20` in `config.toml`).
- **No autodiscovery**: feed URLs are fetched exactly as entered in `feeds.json`.
- Parsing: RSS 2.0, Atom, and frequent degenerate formats (exotic dates, encodings) — via `feed-rs` (see [dependencies.md](dependencies.md)).
- One refresh =: fetch → parse → upsert items by GUID → update ETag → optional error log.
- **Dedup / GUID** (strategy inspired by FreshRSS, simplified):
  - by default: the feed's GUID, absolute trust;
  - fallback if the GUID is missing/empty: `sha1(permalink + pub_date)`, then `sha1(permalink + pub_date + title)`, then `sha1(permalink + pub_date + title + content)`;
  - per-feed override via `dedup` in `feeds.json` (`guid` | `link` | `sha1:link_published`...) for feeds known to have broken GUIDs;
  - no automatic degradation (unlike FreshRSS and its 5% invalid-GUID tolerance): it is observable in `fetch_errors` / the data and fixed via the override.

## Concurrency

- **Per (user, feed) lock**: a feed is never refreshed concurrently by the same user (forced refresh + scheduled refresh cannot overlap).
- **Across users: no lock** on the same feed URL, but fetches are **globally serialized** through a single fetch queue — two users' fetches never run in parallel (fetch concurrency = 1).

Manual forced refresh is the CLI `tiny-cat-rss refresh --user <name> [--feed <id>]` (see [admin.md](admin.md)) — never via the GReader API.
