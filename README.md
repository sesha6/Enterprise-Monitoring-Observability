# Enterprise Monitoring and Observability

A Docker Compose learning stack for Prometheus, Grafana, Loki and Fluent Bit.

## Data flow
Host/container logs -> Fluent Bit -> Loki -> Grafana.
Prometheus scrapes its configured targets -> Grafana dashboards.

## Start
Run `docker compose -f compose.yaml up -d` on a machine with Docker Compose. Open Grafana on port 3000 and Prometheus on port 9090. The default Grafana admin password is set in the compose file for local learning only; change it before any shared or public deployment.

This is a starter stack. Add node-exporter/cAdvisor or application exporters to monitor real workloads.
