# CLAUDE.md — PTTS SmartSensor Dashboard

## What This Project Is

End-to-end IoT monitoring system for PT Prima Tekindo Tirta Sejahtera (PTTS).
Integrates ABB and RONDS SmartSensors via REST API + MQTT, stores telemetry in Supabase (PostgreSQL), and surfaces it through a Vercel-hosted dashboard.

**Status:** Active development — demonstration integration.

---

## Development Rules

Read and follow [`DEV_RULES.md`](./DEV_RULES.md) before making any changes.

Key rules:
1. Always `git pull` before starting work
2. Log changes in `CHANGELOG.md` before pushing
3. Data schema must match PTTS SmartSensor source — do not fabricate field names

---

## Architecture Reference

```
Sensor API → Collector (Python) → MQTT Broker → Worker (Python) → Supabase → Dashboard (Vercel)
```

Full architecture documented in [`docs/architecture.md`](./docs/architecture.md).

---

## PTTS Context

For company and product context, refer to:
- `/Users/rc8/!Claude/PTTS-knowledge-base.md` — comprehensive technical and commercial knowledge base
- `/Users/rc8/!Claude/context/ptts-company.md` — company snapshot

Key products monitored: ABB ACS880 drives, ABB SmartSensor, RONDS SmartSensor.

---

## Code Style

- Python: PEP 8, type hints required, no bare `except`
- Frontend: follow framework conventions in `dashboard/`
- Environment variables: never hardcoded — always via `.env`
- Secrets: never committed — use `.env.example` for templates

---

## Author

Adam Jo — Industrial Automation & Digitalization Engineer, PTTS
