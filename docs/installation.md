# Installation and runtime prerequisites

## Current scope

Four patterns are written but runtime-unvalidated. The README documents Prometheus 3.15.1 and windows_exporter 0.32.0 as historical targets. No repository CI or runtime quickstart validates these versions/configurations.

## Install Prometheus

Use the official [Prometheus installation documentation](https://prometheus.io/docs/prometheus/latest/installation/) and select the exact release to test. For cookbook compatibility, record whether Prometheus 3.15.1 is available for the target OS/architecture and verify its archive/checksum before extraction. Keep configuration and TSDB data in disposable local directories.

Verify the binary and config tool:

```bash
prometheus --version
promtool --version
promtool check config /path/to/prometheus.yml
```

The config path above is a placeholder; use the actual reviewed sample path. Do not start a listener on a public interface.

## Windows host metrics

Install windows_exporter 0.32.0 only on an authorized disposable Windows test host, following the publisher's release documentation. Confirm the actual listen address and firewall scope; the cookbook specifically notes version-specific listen-address behavior. Do not expose exporter metrics to untrusted networks.

## Validation

Before promoting any pattern, launch a disposable local Prometheus instance, verify health/ready endpoints and active targets, and test rules with the matching `promtool`. Grafana is optional and separate.

**Status: vendor installation references and version checks documented; runtime scrape/alert behavior unverified.**
