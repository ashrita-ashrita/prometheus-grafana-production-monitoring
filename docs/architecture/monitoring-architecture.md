# Production Monitoring Architecture

## Architecture Overview

The monitoring solution uses the following workflow:

1. Node Exporter runs on monitored Linux servers and exposes system metrics.
2. Prometheus periodically scrapes metrics from Node Exporter.
3. Prometheus evaluates configured alert rules.
4. Alertmanager processes firing alerts and sends email notifications.
5. Grafana connects to Prometheus to visualize infrastructure metrics.
6. Nginx acts as a reverse proxy and forwards browser requests to Grafana.

## Component Communication

- Linux Servers → Node Exporter
- Node Exporter → Prometheus
- Prometheus → Alertmanager
- Grafana → Prometheus
- Browser → Nginx → Grafana

## Architecture Diagram

See the monitoring architecture diagram in this directory.
