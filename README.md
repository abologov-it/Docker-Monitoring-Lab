# Docker Monitoring Lab

A containerized infrastructure monitoring solution built with Docker Compose, Prometheus, Grafana, Node Exporter and cAdvisor.

## Project Overview

This project demonstrates how to deploy a monitoring stack for Linux infrastructure and Docker containers.

The solution provides centralized metrics collection, storage, visualization and infrastructure monitoring.

## Architecture

```text
Linux Server
    |
    +-- Node Exporter
    |      |
    |      +-- Host metrics (CPU, RAM, Disk, Network)
    |
    +-- cAdvisor
    |      |
    |      +-- Docker container metrics
    |
    +-- Prometheus
    |      |
    |      +-- Metrics collection and storage
    |
    +-- Grafana
           |
           +-- Monitoring dashboards
```

## Technology Stack

| Component | Purpose |
|---|---|
| Docker | Container runtime |
| Docker Compose | Service orchestration |
| Prometheus | Metrics collection and storage |
| Grafana | Metrics visualization |
| Node Exporter | Linux host monitoring |
| cAdvisor | Docker container monitoring |

## Project Structure

```text
Docker-Monitoring-Lab/
├── docker-compose.yml
├── prometheus/
│   └── prometheus.yml
├── grafana/
│   └── dashboards/
├── screenshots/
└── README.md
```

## Planned Features

- [ ] Docker Compose deployment
- [ ] Prometheus configuration
- [ ] Linux host monitoring
- [ ] Docker container monitoring
- [ ] Grafana configuration
- [ ] Infrastructure monitoring dashboard
- [ ] Screenshots and deployment documentation

## Deployment

Deployment instructions will be added after the configuration is completed and tested.

## Disclaimer

This is a personal educational project. All configurations are intended for lab and demonstration environments.
