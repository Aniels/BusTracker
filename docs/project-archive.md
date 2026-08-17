# BusTracker / OpenBusTracker — Project Archive

> Knowledge migration snapshot: 2026-08-18  
> Source: recoverable ChatGPT Project context + repository state  
> Notion archive: https://app.notion.com/p/3bf1ff9df65d815f885bf8bd2d959c65

## Purpose

This document preserves the project context required to understand or restart BusTracker after the original ChatGPT Project is archived. It intentionally distinguishes historical plans from implemented repository state.

## Project identity

- Initial name: **OpenBusTracker**.
- Later repository/project name: **BusTracker**.
- Repository: `Aniels/BusTracker`.
- Goal: an open-source, developer-oriented real-time bus location system with reproducible local development via Docker Compose.
- Documentation requirements included README, project plan, milestones, API Markdown docs, tests, acceptance criteria, and developer documentation.

## Historical technology baseline

The project discussions and v0.1 documents converged on the following baseline:

- **FastAPI** — backend API and integration layer.
- **React + Leaflet.js** — map UI.
- **PostgreSQL** — routes, stops, schedules, and relational/static data.
- **MongoDB** — historical/high-frequency vehicle-position data.
- **Redis** — hot/latest-state cache.
- **Kafka** — ingestion/event-stream decoupling; RabbitMQ remained an early alternative.
- **Docker Compose** — local/MVP environment.
- **CI/CD** — planned as part of the development workflow.

This is a historical design baseline, not evidence that every component was implemented.

## Confirmed requirement baseline

The 2025-04-19 SRS defines these main capabilities:

- route lookup;
- real-time vehicle coordinates;
- nearby-stop search;
- ETA calculation;
- arrival notifications over WebSocket/SSE;
- historical trajectory replay;
- multi-source transit integration;
- operational/admin visibility.

Historical NFR targets include:

- average API response <= 200 ms and P95 <= 400 ms;
- producer-to-frontend location latency <= 1 second;
- availability >= 99.5%;
- 5,000 concurrent subscriptions on one route as a scalability target;
- HTTPS and OAuth2 + RBAC for administration;
- backend test coverage >= 70%, frontend >= 60%.

These values are design targets. No repository evidence currently proves that the targets were measured or achieved.

## Design evolution

### 1. Initial project planning

The early project prompt described a four-phase development plan with two-week sprints and a broad stack covering FastAPI, React/Leaflet, PostgreSQL, MongoDB, Redis, Kafka/RabbitMQ, CI/CD, architecture docs, API docs, and testing.

### 2. v0.1 repository baseline — 2025-04-19

The repository was consolidated into BusTracker and received:

- `README.md`;
- `docs/SRS.md`;
- `docs/milestones.md`;
- `docs/system-architecture.md`;
- TDX bus-shape research/data.

The repository commit is titled `Squashed commit for v0.1.0`.

### 3. Later implementation-module guidance — 2026-07-19

Recoverable project context shows a renewed focus on incremental implementation. The first five modules were:

1. **Backend foundation** — settings, database connection, logging, exception handling, health checks.
2. **Data ingestion & synchronization** — bus API integration, scheduling, retry/error handling, raw-data retention.
3. **Data normalization** — DTOs, schema validation, cleaning, route/stop/timetable modeling.
4. **Core query layer** — nearby stops, route query, ETA, fuzzy search.
5. **Cache & performance** — Redis, TTL, cache-key design, degradation/fallback strategy.

The remainder of that conversation could not be recovered completely and must not be reconstructed as if it were confirmed history.

## Repository reality check — 2026-08-18

The `main` branch currently contains only:

- `.gitattributes`
- `.gitignore`
- `LICENSE`
- `README.md`
- `data/`
- `docs/`

`docs/` currently contains only:

- `SRS.md`
- `milestones.md`
- `system-architecture.md`

`data/` contains TDX bus-shape JSON and Markdown documentation.

Therefore, the `backend/`, `collector/`, `frontend/`, `docker-compose.yml`, CI workflow, tests, and `docs/architecture.png` described by README/planning documents should be treated as **planned**, not implemented, until added to the repository.

The README also contains stale naming/path examples such as `your-org/openbustracker.git` and retains the old OpenBusTracker naming in places.

## Unfinished work

| Area | Current state | Recommended restart action |
|---|---|---|
| Application scaffold | Not present on `main` | Build a minimal FastAPI + React vertical slice first |
| Docker Compose | Planned, not present | Add only services required for the first runnable slice |
| CI/CD | Planned, not present | Add lint/test GitHub Actions after runnable code exists |
| Tests | Acceptance targets exist, test code absent | Add pytest first; later k6 / Playwright based on scope |
| README accuracy | Planned architecture presented as if available | Mark Planned vs Implemented explicitly |
| FastAPI design spec | Draft v0.1 conversation known, full text not recovered | Recover original conversation if still available |
| 2026 module guide | First five modules recovered only | Recover remainder or redesign from current requirements |
| Architecture validation | Multi-store/event stack is unbenchmarked | Re-evaluate against real MVP workload before adopting all components |

## Open questions

- Does the MVP require PostgreSQL + MongoDB + Redis + Kafka, or can the first runnable version use a smaller stack?
- What are the retention, deduplication, ordering, and consistency requirements for latest vehicle state vs historical trajectory?
- What TDX update frequency, rate limits, and failure behavior should determine ingestion cadence?
- Should the serving connection use WebSocket or SSE, and what are the expected connection/backpressure characteristics?
- Is the historical ETA target of +/-30 seconds realistic for the selected data source and algorithm?
- What is the intended production deployment target beyond Docker Compose?

## Reusable architecture lessons

1. **Separate ephemeral/latest state from historical persistence.** High-frequency latest-state reads and long-term trajectory storage have different access patterns.
2. **Distinguish planned from implemented architecture.** A target diagram or README can otherwise be mistaken for shipped state.
3. **Introduce infrastructure based on measured need.** Redis, Kafka, and MongoDB solve real problems, but each adds operational and consistency cost.
4. **Isolate third-party data-source failures.** Adapters, retry, observability, and raw-data retention reduce coupling to transit-provider changes.

## Migration gaps

The archive is incomplete because there is no reliable project-level API available here to enumerate every historical ChatGPT Project conversation. Specifically:

- the full 2025-04-22 FastAPI application design specification was not recoverable;
- the 2026-07-19 implementation-module conversation was only partially recoverable;
- the 2025-04-15 reusable system prompt requirements were recoverable, but not the complete verbatim prompt.

These gaps block a `SAFE TO DELETE` determination for the original ChatGPT Project.

## Restart point

If the project is resumed:

1. correct README so implemented and planned state are explicit;
2. reconfirm MVP scope and current TDX behavior;
3. create a runnable FastAPI + React + Docker Compose vertical slice;
4. implement route/stop/latest-vehicle query paths first;
5. add Redis, Kafka, or MongoDB only when workload evidence justifies them;
6. record each major choice as an ADR with tests/benchmarks.
