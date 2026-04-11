<div align="center">

<br/>

<img src="https://media.licdn.com/dms/image/v2/C560BAQEHIaGsptj-6A/company-logo_200_200/company-logo_200_200/0/1630647930854?e=2147483647&v=beta&t=2t_XIZrMUC3hEWzA62Ar3lfts2ZS30oBt4petkGOmLE" width="72" alt="PTTS" />

<br/><br/>

# `ptts_smartsensor-dashboard`

### Industrial IoT Monitoring — Digitalization Initiative
**PT Prima Tekindo Tirta Sejahtera**

<br/>

[![version](https://img.shields.io/badge/version-0.1.0-c9a96e?style=flat-square&labelColor=1a1814)](https://github.com/dummJo/ptts_smartsensor-dashboard/releases)
[![status](https://img.shields.io/badge/status-active%20development-4caf7d?style=flat-square&labelColor=1a1814)](https://github.com/dummJo/ptts_smartsensor-dashboard)
[![sensors](https://img.shields.io/badge/sensors-ABB%20%2B%20RONDS-4a90d9?style=flat-square&labelColor=1a1814)](https://ptts.id)
[![pipeline](https://img.shields.io/badge/pipeline-MQTT%20%7C%20Python%20%7C%20Supabase-7c6fa0?style=flat-square&labelColor=1a1814)](./docs/architecture.md)
[![deploy](https://img.shields.io/badge/deploy-Vercel-e8e2d6?style=flat-square&labelColor=1a1814)](https://vercel.com)

<br/>

> *Real-time telemetry from industrial smart sensors —*
> *collected, processed, and surfaced through a live operations dashboard.*

<br/>

</div>

---

<div align="center">

```
╔══════════════════════════════════════════════════════════════╗
║              PTTS SMARTSENSOR — SYSTEM OVERVIEW              ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║   ┌─────────────┐        ┌─────────────┐                    ║
║   │ ABB         │        │ RONDS       │   SENSOR LAYER     ║
║   │ SmartSensor │        │ SmartSensor │                    ║
║   └──────┬──────┘        └──────┬──────┘                    ║
║          └──────────┬───────────┘                            ║
║                     │  REST API  (60s interval)              ║
║                     ▼                                        ║
║           ┌─────────────────┐                                ║
║           │   COLLECTOR     │   Python                       ║
║           └────────┬────────┘                                ║
║                    │  MQTT · QoS 1                           ║
║                    ▼                                         ║
║           ┌─────────────────┐                                ║
║           │  MQTT BROKER    │   Mosquitto · VPS              ║
║           └────────┬────────┘                                ║
║                    │  subscribe                              ║
║                    ▼                                         ║
║           ┌─────────────────┐                                ║
║           │    WORKER       │   validate → insert            ║
║           └────────┬────────┘                                ║
║                    │  SQL                                    ║
║                    ▼                                         ║
║           ┌─────────────────┐                                ║
║           │    SUPABASE     │   PostgreSQL · partitioned     ║
║           └────────┬────────┘                                ║
║                    │  read API                               ║
║                    ▼                                         ║
║           ┌─────────────────┐                                ║
║           │   DASHBOARD     │   Vercel · live ops            ║
║           └─────────────────┘                                ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
```

</div>

---

## The Problem This Solves

Industrial assets — drives, motors, pumps — fail silently.
By the time a fault is visible on-site, downtime has already begun.

The PTTS SmartSensor Dashboard closes that gap: sensor telemetry is ingested every 60 seconds, processed through a lightweight MQTT pipeline, and rendered into a live operations view accessible from anywhere.

No on-site presence required. No blind spots.

---

## Stack

<div align="center">

| Layer | Technology | Role |
|:---|:---|:---|
| **Sensor** | ABB SmartSensor · RONDS SmartSensor | Asset telemetry source |
| **Protocol** | REST API · MQTT (QoS 1) · Modbus *(planned)* | Data transport |
| **Broker** | Mosquitto — self-hosted VPS | Message routing |
| **Collector** | Python | API polling → MQTT publish |
| **Worker** | Python | MQTT subscribe → DB insert |
| **Database** | PostgreSQL via Supabase | Partitioned time-series storage |
| **Frontend** | Vercel | Live dashboard |
| **Integration** | Node-RED *(limited)* | Optional edge logic |

</div>

---

## Data Pipeline at Scale

```
< 100 sensors  ·  1 reading / min  ·  ~52M rows / year  ·  20–40 GB / year  ·  12-month retention
```

**Database design:** monthly partitioned table, composite index on `(sensor_id, timestamp)`.
Built to sustain a full year of telemetry without manual intervention.

---

## Repository Structure

```
ptts_smartsensor-dashboard/
│
├── .github/                  # CI/CD workflows
├── .husky/                   # Git hooks — lint-staged on commit
│
├── services/
│   ├── collector/            # Python — poll REST API → publish MQTT
│   └── worker/               # Python — subscribe MQTT → validate → insert DB
│
├── dashboard/                # Frontend (Vercel)
├── mqtt/                     # Mosquitto broker config
│
├── docs/
│   └── architecture.md       # Full system design reference
│
├── .env.example              # All required environment variables (no values)
├── .gitignore
│
├── CHANGELOG.md              # All changes, versioned
├── CLAUDE.md                 # AI assistant context
└── DEV_RULES.md              # Development standards — read before touching anything
```

---

## Getting Started

```bash
# Clone
git clone https://github.com/dummJo/ptts_smartsensor-dashboard.git
cd ptts_smartsensor-dashboard

# Configure environment
cp .env.example .env
# → fill in MQTT, ABB API, RONDS API, Supabase credentials

# Start collector
cd services/collector
pip install -r requirements.txt
python main.py

# Start worker
cd services/worker
pip install -r requirements.txt
python main.py
```

---

## Scaling Path

```
  Phase 1 ──▶  Single VPS    Collector + Broker + Worker, single node
  Phase 2 ──▶  Observe       Query optimization, health monitoring, alerting
  Phase 3 ──▶  Scale out     Message queue (Kafka / Redis) + TimescaleDB
```

---

## Development Standards

All development follows [`DEV_RULES.md`](./DEV_RULES.md).

**Before every session:** `git pull` — no work on a stale tree.
**Before every push:** update `CHANGELOG.md` — no undocumented changes.

---

<div align="center">

<br/>

*Built by* **Adam Jo** *— Industrial Automation & Digitalization*

[dummjo.id](https://dummjo.id) · [github.com/dummJo](https://github.com/dummJo) · [PT Prima Tekindo Tirta Sejahtera](https://id.linkedin.com/company/ptts)

<br/>

</div>
