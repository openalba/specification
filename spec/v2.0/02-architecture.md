# 2. Core Architecture

| | |
|---|---|
| **Status** | Stable |
| **Version** | 2.0.0 |
| **Last Updated** | 2026-01-31 |
| **Authors** | OpenALBA Working Group |

## 2.1 System components

The OpenALBA processing pipeline consists of the following components:

```
DATA SOURCES --> AGGREGATION --> BASELINES --> ANOMALY DETECTION --> RISK SCORING --> ALERTS
     |               |              |                |                   |              |
   OTel          Pre-agg        Per-entity      Statistical +       Multipliers     Routing
   Traces        Metrics        + Peer group       ML methods       + Decay         + Delivery
```

Each component has distinct responsibilities:

- **Data Sources**: Applications instrumented with OpenTelemetry SDK emit traces, metrics, and logs
- **Aggregation**: Raw observability data is pre-aggregated into metrics per entity per time window
- **Baselines**: Statistical and ML models establish "normal" behavior per entity and peer group
- **Anomaly Detection**: Current behavior is compared to baselines to calculate objective anomaly scores
- **Risk Scoring**: Anomaly scores are adjusted by entity criticality, sensitivity, and consumer-specific weights
- **Alerts**: Risk scores exceeding thresholds are routed to appropriate teams

## 2.2 Entity model

OpenALBA profiles behavior for multiple entity types:

| Entity Type | Primary Key | Baseline Scope | Typical Metrics |
|-------------|-------------|----------------|-----------------|
| **User** | `user.id` | Per-user + peer group | Request volume, endpoints, data volume, timing |
| **Session** | `session.id` | Per-user historical | Duration, actions, navigation pattern |
| **Service** | `service.name` | Per-service + type | Request rate, error rate, latency, dependencies |
| **Endpoint** | `service.name` + `http.route` | Per-endpoint | Volume, response size, error rate |
| **Dependency** | `service.name` + `peer.service` | Per-pair | Call volume, error rate, latency |

### Entity relationships

Entities form a hierarchy that enables correlation:

```
                    +----------+
                    |   User   |
                    +----+-----+
                         |
                         | owns
                         v
                    +----------+
                    | Session  |
                    +----+-----+
                         |
                         | calls
                         v
+----------+       +----------+       +------------+
| Endpoint | <---- | Service  | ----> | Dependency |
+----------+       +----------+       +------------+
                        |
                        | calls
                        v
                   +----------+
                   | Service  |
                   +----------+
```

## 2.3 Time windows

OpenALBA uses multiple time windows to balance responsiveness with accuracy:

| Window | Purpose | Typical Duration |
|--------|---------|------------------|
| **Detection Window** | Current behavior measurement | 5-15 minutes |
| **Short Baseline** | Recent "normal" | 24-72 hours |
| **Standard Baseline** | Primary behavioral baseline | 7-30 days |
| **Long Baseline** | Seasonal patterns | 90-365 days |

> **Note**: The detection window SHOULD be short enough to catch attacks but long enough to avoid noise from brief fluctuations. Implementations SHOULD allow this to be configured per detection pattern.

### Window configuration

```yaml
time_windows:
  detection:
    duration: 10m
    slide: 1m

  short_baseline:
    duration: 48h
    update_frequency: 1h

  standard_baseline:
    duration: 14d
    update_frequency: 6h

  long_baseline:
    duration: 90d
    update_frequency: 24h
```

## 2.4 Data flow

Data flows through the system in the following sequence:

1. Applications emit spans and metrics via OpenTelemetry SDK to an OTel Collector
2. Collector exports data to storage (e.g., ClickHouse) via appropriate exporters
3. Aggregation jobs run periodically to compute per-entity metrics from raw spans
4. Baseline jobs update statistical models and ML models on configured schedules
5. Detection jobs compare current metrics to baselines and calculate anomaly scores
6. Risk scoring applies multipliers and decay to produce final risk scores
7. Alert evaluation checks thresholds and routes notifications to configured channels

### Data flow diagram

```
+-------------------+      +------------------+      +------------------+
|   Applications    |      |   OTel Collector |      |     Storage      |
|  (OTel SDK)       | ---> |   (processors,   | ---> |  (ClickHouse,    |
|                   |      |    exporters)    |      |   Prometheus)    |
+-------------------+      +------------------+      +--------+---------+
                                                              |
                                                              v
+-------------------+      +------------------+      +------------------+
|      Alerts       | <--- |   Risk Scoring   | <--- |   Aggregation    |
|  (PagerDuty,      |      |   (multipliers,  |      |   (per-entity    |
|   Slack, etc.)    |      |    decay)        |      |    metrics)      |
+-------------------+      +--------+---------+      +--------+---------+
                                    ^                         |
                                    |                         v
                           +--------+---------+      +------------------+
                           | Anomaly Detection| <--- |    Baselines     |
                           |  (score calc)    |      |  (statistical,   |
                           +------------------+      |    ML models)    |
                                                     +------------------+
```

## 2.5 Conformance

Implementations claiming conformance to the architecture:

- **MUST** support the User and Service entity types
- **SHOULD** support Session, Endpoint, and Dependency entity types
- **MUST** implement at least detection and short baseline windows
- **SHOULD** implement standard and long baseline windows for improved accuracy

### Minimum viable implementation

A conformant implementation MUST at minimum:

1. Ingest OpenTelemetry trace data
2. Aggregate metrics for User and Service entities
3. Maintain short-term baselines (24-72 hours)
4. Calculate anomaly scores per the algorithm in Section 4
5. Emit alerts when thresholds are exceeded

---

> **Next**: Continue to [Section 3: Baseline Methodology](https://openalba.org/specification/v2.0/baseline-methodology) for details on how baselines are established.
