# Delivery and quality

> Living document: kept in sync with the implementation (CI in `.github/workflows/`, Dockerfile at the root).

- Published crate: `cargo install tiny-cat-rss` must be enough.
- Official Dockerfile, multi-stage build, final image **`distroless/static`** with a fully static **musl** binary (decided). distroless = no shell / package manager / curl in the image: the Docker `HEALTHCHECK` cannot shell out, so health is probed **externally** (Kubernetes / Compose HTTP probe) on `GET /health` (no auth, see [admin.md](admin.md)). Image published on **GHCR and Docker Hub** simultaneously (a single CI `docker buildx` workflow pushing to both registries).
- CI jobs: build, clippy, unit tests, **integration tests for the per-user REST API** ([rest-api.md](rest-api.md)), **`greader-compat-checker` conformance test in full mode**: `cargo install --locked greader-compat-checker@0.2.0`, then run it against a test instance started with a test `config.toml` and provisioned via CLI / REST — see [admin.md](admin.md) — with `greader-compat-checker --base-url http://127.0.0.1:<port> --user test --password <api-token>`; exit code 0 required (**100% of rules pass**); see [greader-api.md](greader-api.md), `cargo audit`, and **RAM < 30 MB under load check**: load test with 100 simulated feeds, then assert the server process peak RSS (sampled from `/proc/<pid>/status` `VmHWM`, or `/usr/bin/time -v` "Maximum resident set size") is < 30720 KB — see [dependencies.md](dependencies.md).
- Semantic versioning, CHANGELOG, README oriented toward migrating from FreshRSS.
