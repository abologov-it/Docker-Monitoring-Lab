
# Prometheus Configuration

## Overview

Prometheus is responsible for collecting and storing metrics from the monitoring infrastructure.

## Configuration Files

| File | Description |
|---|---|
| prometheus.yml | Main Prometheus configuration |
| alerts.yml | Infrastructure alerting rules |

## Monitoring Targets

| Target | Port | Purpose |
|---|---:|---|
| Prometheus | 9090 | Self-monitoring |
| Node Exporter | 9100 | Linux host metrics |
| cAdvisor | 8080 | Docker container metrics |

## Validation

Validate the Prometheus configuration:

```bash
promtool check config prometheus/prometheus.yml
```

Validate alerting rules:

```bash
promtool check rules prometheus/alerts.yml
```

## Prometheus Web Interface

```text
http://SERVER_IP:9090
```

## Alerting

Prometheus evaluates alerting rules from `alerts.yml` and forwards firing alerts to Alertmanager.
