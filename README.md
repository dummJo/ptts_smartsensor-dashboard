<div align="center">

<img src="https://media.licdn.com/dms/image/v2/C560BAQEHIaGsptj-6A/company-logo_200_200/company-logo_200_200/0/1630647930854?e=2147483647&v=beta&t=2t_XIZrMUC3hEWzA62Ar3lfts2ZS30oBt4petkGOmLE" width="96" alt="PTTS Logo" />

# ptts_smartsensor-dashboard

**Real-time IoT monitoring for industrial smart sensor assets**  
*PT Prima Tekindo Tirta Sejahtera — Digitalization Initiative*

<br/>

![Version](https://img.shields.io/badge/version-0.1.0-gold?style=flat-square)
![Status](https://img.shields.io/badge/status-active_development-brightgreen?style=flat-square)
![Sensors](https://img.shields.io/badge/sensors-ABB_%2B_RONDS-blue?style=flat-square)
![DB](https://img.shields.io/badge/database-Supabase_PostgreSQL-3ecf8e?style=flat-square)
![Deploy](https://img.shields.io/badge/deploy-Vercel-black?style=flat-square)

</div>

---

## What This Is

A cloud-based telemetry dashboard that collects, stores, and visualizes sensor data from PTTS-monitored industrial assets — in real time, from anywhere.

Built on the **PTTS SmartSensor** platform integration, this system bridges ABB and RONDS smart sensors to a live web interface through an MQTT-based data pipeline backed by Supabase.

> Designed for field engineers and remote operations to gain live asset visibility without on-site presence.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        DATA FLOW                                │
│                                                                 │
│   [ABB SmartSensor]  [RONDS SmartSensor]                       │
│           │                   │                                 │
│           └─────────┬─────────┘                                 │
│                     │  REST API  (poll every 60s)               │
│                     ▼                                           │
│             [ Collector ]  Python                               │
│                     │                                           │
│                     │  MQTT  QoS 1                              │
│                     ▼                                           │
│           [ Mosquitto Broker ]  VPS                             │
│                     │                                           │
│                     │  subscribe                                │
│                     ▼                                           │
│              [ Worker ]  Python — validate → insert             │
│                     │                                           │
│                     │  SQL                                      │
│                     ▼                                           │
│          [ PostgreSQL / Supabase ]                              │
│                     │                                           │
│                     │  read                                     │
│                     ▼                                           │
│            [ Dashboard ]  Vercel                                │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Sensor Protocols | REST API · MQTT (QoS 1) · Modbus *(planned)* |
| MQTT Broker | Mosquitto — self-hosted VPS (DigitalOcean / Vultr) |
| Collector | Python |
| Worker | Python |
| Database | PostgreSQL via Supabase |
| DB Strategy | Monthly partitioning · indexed on `timestamp` + `sensor_id` |
| Frontend | Vercel *(framework TBD)* |
| Optional | Node-RED — integration layer only |

---

## Project Structure

```
ptts_smartsensor-dashboard/
│
├── .github/              # CI/CD workflows
├── .husky/               # Git hooks
│
├── services/
│   ├── collector/        # Python — poll API → publish MQTT
│   └── worker/           # Python — subscribe MQTT → insert DB
│
├── dashboard/            # Frontend (Vercel)
├── mqtt/                 # Mosquitto broker config
│
├── docs/
│   └── architecture.md   # Full system design reference
│
├── .env.example          # Environment variable template
├── .gitignore
├── CHANGELOG.md
├── CLAUDE.md
└── DEV_RULES.md
```

---

## Data Scale

| Metric | Value |
|---|---|
| Max devices | < 100 sensors |
| Polling interval | 60 seconds |
| Estimated rows/year | ~52 million |
| Estimated storage/year | 20 – 40 GB |
| Data retention | 12 months |

---

## Scaling Roadmap

```
Phase 1 ──▶  Single VPS   collector + broker + worker
Phase 2 ──▶  Optimize     query tuning + health monitoring
Phase 3 ──▶  Scale        message queue + TimescaleDB
```

---

## Getting Started

```bash
# Clone the repo
git clone https://github.com/dummJo/ptts_smartsensor-dashboard.git
cd ptts_smartsensor-dashboard

# Copy environment config
cp .env.example .env

# See service-specific setup
cd services/collector && cat README.md
cd services/worker    && cat README.md
```

> **Read [`DEV_RULES.md`](./DEV_RULES.md) before making any changes.**  
> All changes must be logged in [`CHANGELOG.md`](./CHANGELOG.md) before pushing.

---

<div align="center">

**PT Prima Tekindo Tirta Sejahtera**  
Industrial Automation & Digitalization · Jakarta & Bali  
[dummjo.id](https://dummjo.id) · [github.com/dummJo](https://github.com/dummJo) · [linkedin.com/company/ptts](https://id.linkedin.com/company/ptts)

</div>
