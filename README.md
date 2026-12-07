# SRE, Chaos Engineering & Observability

[![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?style=for-the-badge&logo=grafana&logoColor=white)](https://grafana.com/)
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Tracing-00D2FF?style=for-the-badge)](https://opentelemetry.io/)

Enterprise **SLI/SLO/SLA** implementation, **Chaos Mesh / LitmusChaos** experiments (pod/node failure simulations), and **OpenTelemetry + Prometheus + Grafana + Loki + Jaeger** observability stack.

## Observability & Chaos Loop

```mermaid
flowchart LR
    APP["Microservices (OpenTelemetry)"] --> PROM["Prometheus / Loki / Jaeger"]
    PROM --> GRAF["Grafana + Alertmanager"]
    CHAOS["Chaos Mesh (Pod/Node Failure)"] --> APP
```

## Quick Start

```bash
kubectl apply -f chaos/pod-kill-experiment.yaml
```
