# PTTS SmartSensor Dashboard

![Status](https://img.shields.io/badge/status-active_development-gold)
![Stack](https://img.shields.io/badge/stack-Python_+_MQTT_+_Supabase_+_Vercel-blue)
![License](https://img.shields.io/badge/license-proprietary-red)

> Cloud-based IoT monitoring dashboard integrating **ABB** and **RONDS** smart sensors.  
> Real-time telemetry collection via REST API and MQTT — visualized through a Vercel-hosted frontend backed by Supabase (PostgreSQL).

---

## Overview

The PTTS SmartSensor Dashboard is an end-to-end industrial monitoring system built for PT Prima Tekindo Tirta Sejahtera. It aggregates sensor data from up to 100 devices at 1-minute intervals, stores up to 1 year of telemetry (~52M rows/year), and exposes it through a live dashboard for field engineers and remote operations.

**Sensor sources:** ABB SmartSensor, RONDS SmartSensor  
**Monitored parameters:** Vibration, temperature, bearing condition, motor health, power quality

---

## Architecture

```
Sensor API
    │
    ▼  (poll every 1 min)
Collector (Python)
    │
    ▼  (publish)
MQTT Broker — Mosquitto (VPS: DigitalOcean / Vultr)
    │
    ▼  (subscribe)
Worker (Python) — validate → insert
    │
    ▼
PostgreSQL / Supabase
    │
    ▼
Dashboard (Vercel)
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Sensor Protocols | REST API, MQTT (QoS 1), Modbus (planned) |
| MQTT Broker | Mosquitto (self-hosted VPS) |
| Collector / Worker | Python |
| Optional Integration | Node-RED (limited scope) |
| Database | PostgreSQL via Supabase |
| DB Strategy | Monthly partitioning, indexed on `timestamp` + `sensor_id` |
| Frontend | Vercel (TBD framework) |
| Repository | GitHub |

---

## Project Structure

```
ptts_smartsensor-dashboard/
├── .github/            # CI/CD workflows
├── .husky/             # Git hooks
├── docs/               # Technical documentation and architecture notes
├── services/
│   ├── collector/      # Python — polls ABB/RONDS REST API, publishes to MQTT
│   └── worker/         # Python — subscribes MQTT, validates, inserts to DB
├── dashboard/          # Frontend (Vercel-deployed)
├── mqtt/               # Mosquitto broker configuration
├── .env.example        # Environment variable template
├── .gitignore
├── CHANGELOG.md
├── CLAUDE.md
└── DEV_RULES.md
```

---

## Data Estimation

| Metric | Value |
|---|---|
| Max sensors | < 100 devices |
| Polling interval | 1 minute |
| Rows/year | ~52 million |
| Storage/year | ~20–40 GB |
| Retention | 12 months |

---

## Scaling Roadmap

| Phase | Scope |
|---|---|
| Phase 1 | Single VPS — collector + broker + worker |
| Phase 2 | Optimize queries, add monitoring |
| Phase 3 | Message queue + TimescaleDB |

---

## Getting Started

```bash
# Copy environment template
cp .env.example .env

# See service-specific setup
cd services/collector && cat README.md
cd services/worker && cat README.md
```

---

## Development

Read [`DEV_RULES.md`](./DEV_RULES.md) before making any changes.  
All changes must be logged in [`CHANGELOG.md`](./CHANGELOG.md) before pushing.

---

## Author

**Adam Jo** — PT Prima Tekindo Tirta Sejahtera  
Industrial Automation & Digitalization Engineer  
[dummjo.id](https://dummjo.id) · [github.com/dummJo](https://github.com/dummJo)
