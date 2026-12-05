
# Grafana Configuration

## Overview

Grafana is used to visualize infrastructure and Docker container metrics collected by Prometheus.

The configuration uses provisioning to automatically configure data sources and dashboards.

## Configuration Structure

```text
grafana/
├── dashboards/
│   ├── linux-server.json
│   └── docker-containers.json
│
├── provisioning/
│   ├── dashboards/
│   │   └── dashboard.yml
│   │
│   └── datasources/
│       └── prometheus.yml
│
└── README.md
```

## Data Source

Prometheus is configured as the default data source.

- Name: Prometheus
- Type: Prometheus
- URL: http://prometheus:9090
- Access: Proxy

## Dashboards

### Linux Server Monitoring

Monitors Linux host performance:

- CPU utilization
- Memory usage
- Disk utilization
- Network traffic

### Docker Containers Monitoring

Monitors Docker container performance:

- Container CPU usage
- Container memory usage
- Network receive traffic
- Network transmit traffic

## Provisioning

Grafana automatically loads configuration files from:

```text
/etc/grafana/provisioning/
```

Dashboard JSON files are loaded from:

```text
/var/lib/grafana/dashboards/
```

## Access

Grafana Web Interface:

```text
http://SERVER_IP:3000
```

Default initial credentials:

```text
Username: admin
Password: admin
```

Change the default password during initial setup.

## Notes

Dashboard queries depend on metrics exported by Node Exporter and cAdvisor.

Actual dashboard functionality must be verified after deployment.
