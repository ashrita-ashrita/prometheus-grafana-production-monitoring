# Production Infrastructure Monitoring with Prometheus & Grafana

## Project Overview

This repository documents the implementation of a centralized infrastructure monitoring solution using Prometheus, Grafana, Node Exporter, Alertmanager and Nginx reverse proxy.

The monitoring solution was deployed on an AWS-based Linux environment to provide infrastructure visibility, resource utilization monitoring, alerting and centralized operational monitoring.

## Architecture

The solution consists of the following components:

- **Prometheus:** Collects and stores infrastructure metrics.
- **Node Exporter:** Exposes Linux system metrics from monitored servers.
- **Grafana:** Provides monitoring dashboards and visualization.
- **Alertmanager:** Handles alert notifications through email.
- **Nginx:** Acts as a reverse proxy for Grafana.
- **Systemd:** Manages monitoring services and automatic startup.

## Monitoring Capabilities

- CPU utilization monitoring
- Memory utilization monitoring
- Disk space monitoring
- Disk I/O utilization
- Network errors and packet drops
- Server availability monitoring
- Server reboot detection
- Configurable warning and critical alerts
- Email notifications for infrastructure alerts

## Repository Structure

```text
.
├── README.md
├── docs/
├── architecture/
├── prometheus/
│   ├── prometheus.yml
│   ├── targets/
│   │   └── nodes.yml
│   └── rules/
│       └── node.yml
├── alertmanager/
│   ├── alertmanager.yml
│   └── templates/
│       └── email.tmpl
├── grafana/
├── nginx/
│   └── grafana.conf
├── systemd/
│   ├── prometheus.service
│   └── alertmanager.service
├── scripts/
└── screenshots/
```

## Technologies Used

- AWS
- Ubuntu Linux
- Prometheus
- Grafana
- Node Exporter
- Alertmanager
- Nginx
- Systemd
- YAML
- Linux Shell

## Documentation

Detailed installation procedures, configuration explanations, architecture diagrams, monitoring setup and troubleshooting steps will be maintained in the `docs/` directory.

## Security Considerations

- Sensitive credentials must never be committed to GitHub.
- Production IP addresses, hostnames and domains should be replaced with placeholders.
- Access to monitoring endpoints should be restricted.
- SMTP credentials should be managed securely.
- Configuration files published here should be sanitized examples.

## Project Purpose

This repository serves as technical documentation and a practical reference for implementing centralized infrastructure monitoring in cloud environments.

