# Project Overview

## Introduction

This project documents a centralized infrastructure monitoring solution implemented using Prometheus, Grafana, Node Exporter, Alertmanager and Nginx.

The solution provides visibility into Linux server health, resource utilization, service availability and infrastructure alerts.

## Objectives

- Centralize infrastructure monitoring.
- Monitor CPU, memory, disk and network utilization.
- Track server availability.
- Configure warning and critical alerts.
- Enable email notifications for infrastructure events.
- Provide dashboards for operational visibility.

## Monitoring Components

| Component | Responsibility |
|---|---|
| Prometheus | Metrics collection and storage |
| Node Exporter | Linux server metrics |
| Grafana | Dashboards and visualization |
| Alertmanager | Alert management and notifications |
| Nginx | Grafana reverse proxy |
| Systemd | Service management |

## Environment

The monitoring solution was deployed in an AWS-based Linux environment.

Detailed installation procedures and configuration files are documented in their respective repository directories.
