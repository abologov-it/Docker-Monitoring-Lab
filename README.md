
# Docker Monitoring Lab

A Docker-based infrastructure monitoring solution built with Prometheus, Grafana, Alertmanager, Node Exporter and cAdvisor.

This project demonstrates the deployment and configuration of a centralized monitoring stack for Linux servers and Docker containers.

## Architecture

```text
                  Linux Server
                       |
          +------------+------------+
          |            |            |
     Node Exporter  cAdvisor    Docker Engine
          |            |
          +------+-----+
                 |
            Prometheus
                 |
          +------+------+
          |             |
       Grafana      Alertmanager
          |             |
     Dashboards    Notifications
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Docker | Container runtime |
| Docker Compose | Container orchestration |
| Prometheus | Metrics collection and storage |
| Grafana | Metrics visualization |
| Alertmanager | Alert grouping and routing |
| Node Exporter | Linux host metrics |
| cAdvisor | Docker container metrics |

## Project Structure

```text
Docker-Monitoring-Lab/
├── alertmanager/
│   ├── alertmanager.yml
│   └── README.md
├── grafana/
│   ├── dashboards/
│   │   ├── linux-server.json
│   │   └── docker-containers.json
│   ├── provisioning/
│   │   ├── dashboards/
│   │   │   └── dashboard.yml
│   │   └── datasources/
│   │       └── prometheus.yml
│   └── README.md
├── prometheus/
│   ├── alerts.yml
│   ├── prometheus.yml
│   └── README.md
├── screenshots/
├── docker-compose.yml
└── README.md
```

## Monitoring Features

### Linux Server Monitoring

- CPU utilization
- Memory usage
- Disk space utilization
- Network traffic

### Docker Container Monitoring

- Container CPU usage
- Container memory usage
- Network receive traffic
- Network transmit traffic

### Alerting

- High CPU usage
- High memory usage
- Low disk space
- Monitoring target availability

## Service Endpoints

| Service | Port |
|---|---:|
| Grafana | 3000 |
| Prometheus | 9090 |
| Alertmanager | 9093 |
| cAdvisor | 8080 |
| Node Exporter | 9100 |

## Deployment

The project is designed to run on Ubuntu Server using Docker Compose.

Deployment and validation instructions will be added after the laboratory environment is prepared.

## Security Considerations

- Do not commit passwords, API tokens or other secrets.
- Change default Grafana credentials.
- Restrict access to monitoring service ports.
- Use fixed image versions for production deployments.
- Review container permissions and mounted host paths.

## Project Status

- [x] Docker Compose configuration
- [x] Prometheus configuration
- [x] Node Exporter configuration
- [x] cAdvisor configuration
- [x] Grafana data source provisioning
- [x] Grafana dashboard provisioning
- [x] Linux monitoring dashboard
- [x] Docker monitoring dashboard
- [x] Prometheus alerting rules
- [x] Alertmanager configuration
- [ ] Configuration validation
- [ ] Deployment on Ubuntu Server
- [ ] Dashboard testing
- [ ] Alert notification integration
- [ ] Screenshots

## Disclaimer

This is a personal educational project intended for lab and demonstration purposes.

All configurations must be validated and security-hardened before production use.
