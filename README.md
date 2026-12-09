# Hirofumi Tsuda

I build open-source tools for running [Dagster](https://dagster.io/) in production, and for testing dbt macros. Each one fills a gap I ran into, and each is checked against the real thing (a real Dagster, a real warehouse), not only against mocks.

![Grafana: run metrics from dagster-prometheus-exporter next to traces from dagster-otel, then a cursor opens one trace and scrolls to its spans](https://raw.githubusercontent.com/HirofumiTsuda/dagster-otel/main/docs/images/combined-demo.gif)

*Metrics and traces of the same runs in one Grafana dashboard. Try it with `docker compose up -d` in [dagster-otel](https://github.com/HirofumiTsuda/dagster-otel#combined-demo-this-project--dagster-prometheus-exporter).*

## Dagster

| Project | What it does | Get it |
| --- | --- | --- |
| [dagster-prometheus-exporter](https://github.com/HirofumiTsuda/dagster-prometheus-exporter) | Prometheus metrics for Dagster: runs, schedules, sensors, assets, daemons and code locations, polled from the GraphQL API. Grafana dashboard and alert rules included. Works with OSS Dagster and Dagster+. | `ghcr.io/hirofumitsuda/dagster-prometheus-exporter`, [Helm chart](https://artifacthub.io/packages/helm/dagster-prometheus-exporter/dagster-prometheus-exporter), [Grafana dashboard](https://grafana.com/grafana/dashboards/25815-dagster-run-monitoring/) |
| [dagster-otel](https://github.com/HirofumiTsuda/dagster-otel) | OpenTelemetry traces for ops and assets, across processes and nodes, with trace IDs in your log lines. Per-node spans for dbt. | `pip install dagster-otel` ([PyPI](https://pypi.org/project/dagster-otel/)) |
| [opentelemetry-instrumentation-dagster](https://github.com/HirofumiTsuda/opentelemetry-instrumentation-dagster) | The same tracing with no code changes: start Dagster through `opentelemetry-instrument`. | `pip install opentelemetry-instrumentation-dagster` ([PyPI](https://pypi.org/project/opentelemetry-instrumentation-dagster/)) |
| [dagster-access-gate](https://github.com/HirofumiTsuda/dagster-access-gate) | An audit log and role-based access control for Dagster OSS, as a reverse proxy in front of `dagster-webserver`: who launched what, and what a role may do. The user comes from your SSO login (JWT/OIDC), and Dagster is not changed. Early release (0.2.0). | `ghcr.io/hirofumitsuda/dagster-access-gate`, [Compose example](https://github.com/HirofumiTsuda/dagster-access-gate/blob/main/examples/compose/README.md) |

## dbt

| Project | What it does | Get it |
| --- | --- | --- |
| [dbt-macro-test](https://github.com/HirofumiTsuda/dbt-macro-test) | Unit tests for dbt macros that merge, insert or delete: give them tables, check the rows they leave. Plain YAML, run by dbt's own unit tests. Run in CI on duckdb, Postgres 17 and Spark (Delta). | `pip install dbt-macro-test` ([PyPI](https://pypi.org/project/dbt-macro-test/), [docs](https://hirofumitsuda.github.io/dbt-macro-test/)) |

## Issues and pull requests

They are welcome in each repository.
