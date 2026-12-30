# Prometheus Cookbook — collect host metrics and define alerting rules

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Purpose and scope

A **Prometheus cookbook** for scrape jobs, PromQL, and alert rules with windows_exporter. Patterns are drawn from the ZQM fleet's Prometheus 3.15.1 installs and windows_exporter 0.32.0 metrics endpoints on Node-1 and Node-3 (as of Oct 2026; verify against the current fleet). It is intended for Platform engineers who collect metrics from Windows hosts and services. Validate each pattern against your own data, software versions, and operating environment before adopting it.

## Status

**Status:** Active, public — four written design-stage patterns; runtime validation remains pending. This repository has no GitHub Actions workflow; its local layout test checks documented paths and repository files only, not Prometheus or windows_exporter behavior.

**What this repository is:** Prometheus patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Who this is for

Platform engineers who collect metrics from Windows hosts and services.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- Prometheus 3.15.1
- windows_exporter 0.32.0
- Grafana for the dashboard pass (see grafana-cookbook)

## Quickstart

<badge color="warning">No runtime-validated quickstart</badge>

All four patterns are written but remain runtime-unvalidated. Pattern 01 documents a scrape configuration for Prometheus itself and windows_exporter, but its `promtool`, health/ready endpoint, and active-target assertions have not been validated against the target Prometheus 3.15.1 runtime. Review [pattern 01](examples/01-scrape-config/README.md) and its confirmation list first. Do not treat the fleet's historical target observations as a passing test of this repository configuration. No CI workflow or runtime quickstart is configured.

## Examples / Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | [01-scrape-config](examples/01-scrape-config/README.md) | Written | Scrape jobs for Prometheus itself and windows_exporter |
| 02 | [02-promql](examples/02-promql/README.md) | Written | PromQL queries for host and service health |
| 03 | [03-alert-rules](examples/03-alert-rules/README.md) | Written | Recording and alerting rules |
| 04 | [04-windows-exporter](examples/04-windows-exporter/README.md) | Written | windows_exporter setup notes, including the listen-address flag (no telemetry.addr in 0.32.0) |

## Repository layout

```text
prometheus-cookbook/
├── examples/01-scrape-config/
├── examples/02-promql/
├── examples/03-alert-rules/
├── examples/04-windows-exporter/
├── README.md
└── LICENSE
```

## Roadmap

- Validate the scrape configuration with the pinned Prometheus `promtool` version and a disposable local Prometheus instance.
- Verify PromQL results, alert-rule loading, and windows_exporter metrics on a disposable test host before describing any pattern as runtime-tested.

## Validation

The repository has no GitHub Actions workflow. Its README describes a local layout test, not a Prometheus runtime test. No repository-level evidence currently establishes that `promtool check config`, `/-/healthy`, `/-/ready`, active-target counts, PromQL expressions, or alert rules pass against Prometheus 3.15.1. The fleet's historical Node-1/Node-3 observations are context, not proof that the cookbook examples were executed. Keep all patterns runtime-unvalidated until a disposable instance and target host are tested.

## Coordinate reference systems and spatial semantics

The current patterns collect host/service metrics and do not define geospatial coordinate fields or spatial operations. No CRS, SRID, axis order, or units apply to the current examples. If spatial telemetry is added, document coordinate provenance, CRS, coordinate order, units, timestamps, and aggregation semantics; Prometheus labels are not a substitute for a spatial data model.

## Data provenance and licensing

The patterns describe metric collection from Prometheus and windows_exporter; no geographic dataset is bundled. Historical fleet node/port/version notes are time-bounded operational observations and must be rechecked before use. For future metrics, document exporter/source, scrape interval, labels, retention, and transformation/recording-rule lineage. Repository code is MIT-licensed; Prometheus, windows_exporter, exporters, and external data retain their own terms.

## Performance and operational limits

No scrape throughput, cardinality, retention, query latency, alert evaluation, or storage-capacity benchmark is established. The two-target example is a small topology and does not prove fleet-scale performance. Measure scrape duration, sample ingestion, label cardinality, TSDB growth, and query/alert load with representative exporters before expanding coverage.

## Security

Prometheus and windows_exporter expose operational details that can reveal host inventory, service state, and infrastructure topology. Bind endpoints to trusted interfaces, restrict access with network controls or an authenticated proxy, and avoid exposing exporter metrics publicly. Review labels for secrets or sensitive identifiers; do not place credentials in labels or scrape URLs. Use least privilege for service accounts and protect configuration files. The cookbook does not establish endpoint authentication or production network security.

## Relationships

- **Dashboards and alerting:** [Grafana cookbook](https://github.com/ZQM-Computing/grafana-cookbook) documents a planned datasource/dashboard pairing; its API pattern remains design-only.
- **Event transport:** [Mosquitto cookbook](https://github.com/ZQM-Computing/mosquitto-cookbook) and [Node-RED cookbook](https://github.com/ZQM-Computing/nodered-cookbook) document separate message/automation layers.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series.

### More from this series

- [grafana-cookbook](https://github.com/ZQM-Computing/grafana-cookbook) — Dashboards, datasources, and alerts for geospatial stacks
- [mosquitto-cookbook](https://github.com/ZQM-Computing/mosquitto-cookbook) — MQTT broker setup, listeners, and pub/sub patterns
- [nodered-cookbook](https://github.com/ZQM-Computing/nodered-cookbook) — Flow-based automation for geospatial and IoT triggers

## Maintenance

Maintained independently by ZQM Computing. The documented fleet snapshot records Prometheus 3.15.1 and windows_exporter 0.32.0 on Node-1/Node-3 as of October 2026. Recheck exact versions, listen addresses, and tailnet bindings before use. There is no Actions workflow; preserve design-only status until a disposable runtime test records configuration and query evidence.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE). Prometheus, windows_exporter, exporters, and datasets retain their own terms.
