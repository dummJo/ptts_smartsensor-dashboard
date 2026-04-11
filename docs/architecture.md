# Architecture — PTTS SmartSensor Dashboard

*Based on IoT Architecture Summary, April 2026*

---

## System Flow

```
Sensor API (ABB / RONDS)
        │
        │  REST API — polled every 60s
        ▼
  [Collector Service]  (Python)
        │
        │  MQTT publish (QoS 1)
        ▼
  [MQTT Broker]  Mosquitto — self-hosted VPS
        │
        │  subscribe
        ▼
  [Worker Service]  (Python) — validate → insert
        │
        │  SQL insert
        ▼
  [PostgreSQL / Supabase]
        │
        │  read API
        ▼
  [Dashboard]  Vercel
```

---

## Infrastructure

| Component | Technology | Host |
|---|---|---|
| MQTT Broker | Mosquitto | DigitalOcean / Vultr VPS |
| Collector | Python | Same VPS |
| Worker | Python | Same VPS |
| Database | PostgreSQL (Supabase) | Supabase cloud |
| Frontend | TBD | Vercel |

---

## Database Design

**Primary table:** `sensor_readings`

| Column | Type | Notes |
|---|---|---|
| `id` | BIGSERIAL | Primary key |
| `sensor_id` | VARCHAR | ABB or RONDS sensor identifier |
| `timestamp` | TIMESTAMPTZ | Indexed |
| `metric` | VARCHAR | e.g. `temperature`, `vibration_rms` |
| `value` | FLOAT8 | Measured value |
| `unit` | VARCHAR | e.g. `°C`, `mm/s` |
| `source` | VARCHAR | `ABB` or `RONDS` |

**Indexing:** composite index on `(sensor_id, timestamp)`  
**Partitioning:** monthly on `timestamp`  
**Retention:** 12 months — older partitions dropped

---

## Data Volume

- < 100 sensors
- 1 reading/minute per sensor
- ~52 million rows/year
- ~20–40 GB/year

---

## Risk Register

| Risk | Mitigation |
|---|---|
| Node-RED overload | Limit Node-RED to integration only, not processing |
| Data loss | QoS 1, retry logic, MQTT persistence |
| VPS failure | Automated backup, health monitoring |
| DB unbounded growth | Monthly partitioning + retention policy |

---

## Scaling Phases

| Phase | Actions |
|---|---|
| Phase 1 | Single VPS: collector + broker + worker |
| Phase 2 | Query optimization, monitoring dashboards |
| Phase 3 | Message queue (Kafka/Redis), TimescaleDB migration |
