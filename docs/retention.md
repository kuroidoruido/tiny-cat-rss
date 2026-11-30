# Retention

> Living document: kept in sync with the implementation. See also [architecture.md](architecture.md) (storage, `feeds.json` fields) and [admin.md](admin.md) (hand-edited config).

- **Dual criterion, per-feed override with precedence global > group > feed**, stored in `feeds.json` as duration strings / counts:
  - `retentionTime`: purge items older than N days (`0` / `"unlimited"` = unlimited);
  - `retentionCount`: keep at most N items per feed (`0` / `"unlimited"` = unlimited).
  - A **starred or kept-unread item is never purged** (favorites are untouchable, whatever the retention).
- Internal periodic job: **once a week + at startup**, executed as batched `DELETE`s (batches of 500) with `PRAGMA incremental_vacuum`.
