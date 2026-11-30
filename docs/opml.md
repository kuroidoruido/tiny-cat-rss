# OPML import / export (per user)

> Living document: kept in sync with the implementation.

OPML is available **in each user's space** — via the per-user REST API (authenticated with the user's API token) and via the CLI:

- **REST**: `GET /api/v1/opml` (export the user's `feeds.json` as OPML, file download) and `POST /api/v1/opml` (import, multipart file upload) — see [rest-api.md](rest-api.md).
- **CLI**: `tiny-cat-rss import opml <file> --user <name>` and `tiny-cat-rss export opml <file> --user <name>`.

- **Import OPML**: migration from FreshRSS. OPML categories → groups mapping. Nested `outline text="..."` elements.
- **Export OPML**: export of the current `feeds.json` as OPML (portability, no vendor lock-in).

Useful to script the FreshRSS migration and backups without a browser.
