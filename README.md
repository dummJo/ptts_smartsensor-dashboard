# PTTS SmartSensor Dashboard

This repository contains the architecture and development documents for a proposed industrial sensor telemetry system. Application services and a dashboard have not been added to this repository.

The [architecture document](docs/architecture.md) describes an intended pipeline from ABB and RONDS sensor APIs through a Python collector, MQTT broker, Python worker, PostgreSQL, and a dashboard. It proposes a 60-second poll interval, MQTT QoS 1, monthly database partitions, and 12-month retention. These are design targets, not measured or deployed behavior.

## Repository contents

- [`docs/architecture.md`](docs/architecture.md) describes the proposed pipeline, database schema, capacity assumptions, risks, and scaling phases.
- [`docs/abb-api.md`](docs/abb-api.md) records ABB API integration notes.
- [`.env.example`](.env.example) lists configuration names for the proposed collector and data services. It contains no working service implementation.
- [`DEV_RULES.md`](DEV_RULES.md) and [`CLAUDE.md`](CLAUDE.md) contain project development instructions.
- [`CHANGELOG.md`](CHANGELOG.md) tracks the documented project history.

## Implementation status

There is currently no `services/`, `dashboard/`, `mqtt/`, build configuration, or runnable application in the default branch. The architecture document is the starting point for implementation. Verify vendor API access, data contracts, credentials, and deployment choices before writing integration code.

The proposed data-volume estimate in the architecture document is an assumption for capacity planning. Validate it against the actual number of sensors, metrics per sample, and retention requirements before provisioning storage.
