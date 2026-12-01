# GReader API (scope)

> Living document: kept in sync with the implementation. The `greader-compat-checker` rule table acts as the executable spec: this file summarizes it, the checker validates it.

## Conformance checker

`greader-compat-checker` is an **external crate** (<https://crates.io/crates/greader-compat-checker>, MIT), **v0.2.0** — pinned as a **dev-dependency** (`greader-compat-checker = "=0.2.0"` in `Cargo.toml`; never modified or vendored) and invoked by `validations/run.sh` through its public library API (`greader_compat_checker::run(Config)`, see `examples/greader_check.rs`). Sources, the full rule table (`docs/tables/rules.csv`, **69 rules**) and documentation: <https://github.com/kuroidoruido/greader-compat-checker/> (docs site: <https://kuroidoruido.github.io/greader-compat-checker/>).

Usage — the checker runs against an already-running server; target-specific orchestration (docker, init, credentials, refresh interval) lives in the checker repo's `targets/`, not in this repo:

```bash
greader-compat-checker --base-url http://127.0.0.1:8080 --user test --password <api-token>
```

- CI flow: start a test instance of tiny-cat-rss (see [admin.md](admin.md): test `config.toml`, `user create test`, `token create --user test`, 1-minute default interval) → run the checker in **full mode** (no `--quick`) → **100% of the rules must pass**: exit code `0` = ok, `1` = failures, `2` = unreachable, `3` = setup impossible. Reports: `report.json` + self-contained `report.html`. `--filter RULE-ID` (or a category prefix like `--filter STREAM`) iterates on a single rule.
- The checker is fully black-box: it seeds the target through `subscription/quickadd` + polling only and never triggers a refresh itself — the server must never refresh a feed at the checker's request (no "refresh now" on the GReader side; manual refresh is REST/CLI only).

## Endpoints

The exact scope is dictated by the `greader-compat-checker` rule table. Expected endpoints:

| Endpoint | Role |
|---|---|
| `/accounts/ClientLogin` | Authentication, returns `Auth=` |
| `/reader/api/0/token` | Short-lived token (T) |
| `/reader/api/0/user-info` | User info |
| `/reader/api/0/subscription/list` | Subscription list |
| `/reader/api/0/subscription/quickadd` | Quick-add a feed |
| `/reader/api/0/subscription/edit` | Edit / delete / categorize a subscription |
| `/reader/api/0/tag/list` | Tags / categories |
| `/reader/api/0/unread-count` | Unread counts |
| `/reader/api/0/stream/items/ids` | Item IDs (with `c` pagination, continuation) |
| `/reader/api/0/stream/items/contents` | Item contents |
| `/reader/api/0/edit-tag` | Mark read/unread/starred |
| `/reader/api/0/mark-all-read` | Mark everything read |
| `/reader/api/0/stream/contents/...` | Stream contents (per checker rules) |

Format details (separators `|`, `%7c` encoding, streams `user/-/state/...`, `feed/...`, timestamps `o`/`at`): implemented according to the checker's rule table, which serves as the executable spec.

## Item ID mapping

`stream/items/ids`, `stream/items/contents` and `edit-tag` use GReader item IDs of the form `tag:google.com,2005:reader/item/<16 lowercase hex digits>`. We map them **directly to the per-user SQLite `items.id` (rowid)**: rendered as 16 zero-padded hex digits, parsed back by stripping the `tag:google.com,2005:reader/item/` prefix and decoding hex. Stable, reversible, no extra column.

## Token model

- `Auth=` (in the `GoogleLogin` header) = the user's **API token** (see [auth.md](auth.md)); validated on each request against `tokens.json` (SHA-256 hash + fixed expiry date, default lifetime 1 year).
- `T` token (`/reader/api/0/token`) = **2-hour lifetime, in memory only**, required on write endpoints (`edit-tag`, `mark-all-read`, `subscription/edit`).
