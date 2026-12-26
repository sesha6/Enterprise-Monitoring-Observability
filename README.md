# Enterprise Monitoring and Observability

## 1. Project Overview

This project demonstrates an end-to-end monitoring and centralized logging solution using Prometheus, Grafana, Loki, and Fluent Bit.

The solution uses Docker Compose to run all monitoring components as individual containers.

It provides a practical environment to understand how infrastructure metrics are collected, application logs are centralized, and monitoring data is visualized through Grafana dashboards.

### Project Objectives

- Collect and monitor system and application metrics.
- Centralize application and container logs.
- Forward logs using Fluent Bit to Loki.
- Visualize monitoring metrics and logs using Grafana.
- Understand the integration between monitoring and logging tools.
- Build a foundation for production observability architectures.

## 2. Technology Stack

| Technology | Version | Purpose |
|---|---|---|
| Docker | Latest compatible | Container runtime |
| Docker Compose | Compose v2 | Multi-container management |
| Prometheus | 2.53.0 | Metrics collection |
| Grafana | 11.1.0 | Monitoring dashboards |
| Loki | 3.1.0 | Log aggregation |
| Fluent Bit | 3.1 | Log collection and forwarding |

## 3. Architecture and Data Flow

### Monitoring Architecture

```text
             Monitoring Environment
                       |
              Docker Compose
                       |
       +---------------+---------------+
       |               |               |
       v               v               v
  Prometheus          Loki           Fluent Bit
       |               ^               |
       |               |               |
       |               +---------------+
       |              Centralized Logs
       |
       v
     Grafana
       |
       v
  Metrics Visualization
  and Log Exploration
```

### Metrics Flow

```text
Monitoring Targets
        |
        v
   Prometheus
        |
        v
   Time-Series Data
        |
        v
     Grafana
        |
        v
  Monitoring Dashboards
```

### Logging Flow

```text
Application / Sample Logs
          |
          v
      Fluent Bit
          |
          v
         Loki
          |
          v
       Grafana
          |
          v
     Log Exploration
```

## 4. Project Folder Structure

```text
enterprise-observability/
│
├── compose.yaml
├── README.md
│
├── prometheus/
│   └── prometheus.yml
│
├── fluent-bit/
│   └── fluent-bit.conf
│
└── sample-logs/
    └── application.log
```

**Note:** The Prometheus configuration, Fluent Bit configuration, and sample log files are referenced by the supplied Compose file. Ensure these files exist in the corresponding directories before starting the stack.

## 5. Prerequisites

Install the following tools:

- Docker Desktop (Windows/Mac) or Docker Engine (Linux).
- Docker Compose v2.
- Git (optional, for cloning the repository).

Verify installation:

```bash
docker --version
docker compose version
```

Check Docker status:

```bash
docker info
```

## 6. Step 1 – Clone the Repository

Clone your GitHub repository:

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

Navigate into the project:

```bash
cd enterprise-observability
```

Verify project files:

```bash
ls -R
```

On Windows PowerShell:

```powershell
Get-ChildItem -Recurse
```

## 7. Step 2 – Understand Docker Compose Configuration

The `compose.yaml` file defines four monitoring services.

### Prometheus

```yaml
prometheus:
  image: prom/prometheus:v2.53.0
  ports:
    - "9090:9090"
  volumes:
    - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
```

Responsibilities:

- Collects metrics from configured targets.
- Stores time-series monitoring data.
- Provides PromQL for querying metrics.
- Exposes its web interface on port 9090.

### Loki

```yaml
loki:
  image: grafana/loki:3.1.0
  ports:
    - "3100:3100"
  command: -config.file=/etc/loki/local-config.yaml
```

Responsibilities:

- Receives logs from Fluent Bit.
- Stores and indexes log labels.
- Allows log queries using LogQL.
- Exposes its HTTP API on port 3100.

### Grafana

```yaml
grafana:
  image: grafana/grafana:11.1.0
  ports:
    - "3000:3000"
  environment:
    GF_SECURITY_ADMIN_USER: admin
    GF_SECURITY_ADMIN_PASSWORD: change-me-local-only
```

Responsibilities:

- Provides monitoring dashboards.
- Connects to Prometheus for metrics.
- Connects to Loki for logs.
- Helps visualize and investigate monitoring data.

### Fluent Bit

```yaml
fluent-bit:
  image: fluent/fluent-bit:3.1
  volumes:
    - ./fluent-bit/fluent-bit.conf:/fluent-bit/etc/fluent-bit.conf:ro
    - ./sample-logs:/var/log/demo:ro
```

Responsibilities:

- Collects logs from configured input sources.
- Processes and enriches log records.
- Forwards logs to configured output destinations.
- Runs as a lightweight log collector.

## 8. Step 3 – Start the Monitoring Stack

Start all four services:

```bash
docker compose -f compose.yaml up -d
```

Check running containers:

```bash
docker compose ps
```

View container logs:

```bash
docker compose logs
```

Check individual service logs:

```bash
docker compose logs prometheus
docker compose logs grafana
docker compose logs loki
docker compose logs fluent-bit
```

Follow logs continuously:

```bash
docker compose logs -f
```

## 9. Step 4 – Access Monitoring Interfaces

Once the containers are running, open the following URLs:

| Service | URL | Purpose |
|---|---|---|
| Grafana | http://localhost:3000 | Dashboards and visualization |
| Prometheus | http://localhost:9090 | Metrics and PromQL |
| Loki | http://localhost:3100 | Log API |

### Grafana Login

Username:

```text
admin
```

Password:

```text
change-me-local-only
```

**Security:** This password is for local learning only. Change it before sharing or exposing the environment. Do not expose these services directly to the public internet.

## 10. Step 5 – Configure Grafana Data Sources

Grafana needs data sources to retrieve metrics and logs.

### Add Prometheus

1. Open Grafana.
2. Navigate to Connections → Data Sources.
3. Select Add data source.
4. Choose Prometheus.
5. Enter the following URL:

```text
http://prometheus:9090
```

6. Click Save & Test.

### Add Loki

1. Navigate to Connections → Data Sources.
2. Select Add data source.
3. Choose Loki.
4. Enter:

```text
http://loki:3100
```

5. Click Save & Test.

**Important:** These URLs use Docker Compose service names. They work from inside the Compose network, not directly from your host browser.

## 11. Step 6 – Practice Prometheus Queries

Open:

```text
http://localhost:9090
```

Navigate to Graph and try these queries:

Check available target status:

```promql
up
```

Check the total number of scraped targets:

```promql
count(up)
```

Check CPU time metrics, if exported:

```promql
rate(process_cpu_seconds_total[5m])
```

Check process memory metrics, if exported:

```promql
process_resident_memory_bytes
```

**Note:** The availability of these metrics depends on the configured Prometheus scrape targets and exporters. The supplied Compose file does not itself install Node Exporter, cAdvisor, or application exporters.

## 12. Step 7 – Practice Log Queries Using Loki

Open Grafana and select Explore.

Choose Loki as the data source.

Try a basic LogQL query:

```logql
{job="varlogs"}
```

Search for error messages:

```logql
{job="varlogs"} |= "error"
```

Search for application failures:

```logql
{job="varlogs"} |= "failed"
```

The actual label names depend on the Fluent Bit configuration and labels sent to Loki.

## 13. Step 8 – Verify Fluent Bit Log Collection

Fluent Bit reads the sample log directory mounted into the container:

```text
./sample-logs
```

Check Fluent Bit logs:

```bash
docker compose logs -f fluent-bit
```

Check whether the Loki service is reachable:

```bash
docker compose logs loki
```

Then open Grafana Explore and query the labels configured in Fluent Bit.

If logs are missing, verify:

- The sample log files exist.
- The Fluent Bit input path is correct.
- The Fluent Bit output points to Loki.
- The Loki service is reachable.
- The Fluent Bit configuration has no parsing or plugin errors.

## 14. Step 9 – Troubleshooting

| Problem | Possible Cause | Troubleshooting |
|---|---|---|
| Grafana unavailable | Container not running | `docker compose ps` |
| Prometheus unavailable | Configuration or startup issue | `docker compose logs prometheus` |
| No metrics available | No configured scrape targets | Check `prometheus.yml` |
| No logs in Grafana | Fluent Bit output issue | Check Fluent Bit configuration |
| Loki unavailable | Loki startup or configuration issue | `docker compose logs loki` |
| Grafana data source failure | Incorrect service URL | Verify Docker Compose service names |
| Port already in use | Another process uses the port | Check ports 3000, 3100 and 9090 |

## 15. Step 10 – Stop and Remove the Environment

Stop the monitoring stack:

```bash
docker compose down
```

Stop and remove containers and networks:

```bash
docker compose down --remove-orphans
```

To also remove associated named and anonymous volumes:

```bash
docker compose down -v
```

Use the last command carefully because it deletes associated Docker volumes.

## 16. Real-World DevOps Use Cases

### Scenario 1 – High CPU Utilization

Prometheus collects CPU-related metrics from configured monitoring targets.

Grafana displays CPU utilization trends.

The DevOps engineer investigates which application or infrastructure component is consuming excessive CPU.

### Scenario 2 – Application Error Investigation

An application starts returning errors.

Fluent Bit collects application logs and forwards them to Loki.

The DevOps engineer uses Grafana Explore to search for error messages and investigate the issue.

### Scenario 3 – Container Troubleshooting

A container repeatedly restarts.

The DevOps engineer checks:

```bash
docker compose ps
docker compose logs <SERVICE_NAME>
```

For Kubernetes environments, similar investigations can be performed using centralized logs and cluster metrics.

## 17. Monitoring vs Logging vs Observability

| Concept | Meaning | Project Component |
|---|---|---|
| Monitoring | Tracks system health and metrics | Prometheus |
| Visualization | Displays metrics and logs | Grafana |
| Logging | Stores and queries logs | Loki |
| Log collection | Collects and forwards logs | Fluent Bit |
| Observability | Understands system behavior using telemetry | Combined stack |

## 18. Future Enhancements

The following can be added to extend this learning project:

- Node Exporter for host-level metrics.
- cAdvisor for container metrics.
- Application-specific Prometheus exporters.
- Prometheus alert rules.
- Grafana alerting.
- Persistent storage for monitoring data.
- Alertmanager for alert routing.
- AWS CloudWatch integration.
- Kubernetes EKS monitoring integration.

## 19. Learning Outcomes

After completing this project, you should understand:

1. How Prometheus scrapes and stores metrics.
2. How Grafana connects to multiple data sources.
3. How Fluent Bit collects and forwards logs.
4. How Loki stores and queries centralized logs.
5. How Docker Compose manages monitoring services.
6. How to troubleshoot missing metrics and logs.
7. How monitoring and logging support production incident investigation.

## 20. Project Summary

This project demonstrates a practical monitoring and centralized logging stack using Prometheus, Grafana, Loki, and Fluent Bit.

It provides hands-on experience with metrics collection, log aggregation, visualization, troubleshooting, and the fundamentals of enterprise observability.

**Environment:** Docker Compose local learning environment.

**Note:** This is a starter observability implementation. Production deployment requires additional exporters, persistent storage, authentication, secure networking, alerting, and appropriate resource sizing.
