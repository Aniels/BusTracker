# ADR-0001 — Historical data and streaming baseline

- **Status:** Historical baseline / Revisit before implementation
- **Recovered:** 2026-08-18
- **Original design period:** 2025-04

## Context

BusTracker needs to handle two materially different data classes:

1. relatively static relational data such as routes, stops, and schedules;
2. high-frequency vehicle positions used both as latest state and as historical trajectories.

The system also depends on an external transit-data source whose availability and update behavior should not directly determine API-serving reliability.

## Constraints

- Open-source and developer-friendly deployment.
- Real-time or near-real-time vehicle display.
- Historical trajectory support was considered a future capability.
- Arrival notifications and many concurrent streaming clients were part of the requirement baseline.
- The project was intended to remain extensible across transit data sources.

## Options considered

### Option A — One relational database for all state

Pros:
- simplest operational model;
- strong transactional semantics;
- easy local development.

Cons:
- high-frequency position ingestion and history may require dedicated schema/partitioning/timeseries tuning;
- latest-state reads and historical retention have different access patterns.

### Option B — One document/time-series-oriented store

Pros:
- simpler than a multi-store architecture;
- potentially well suited to append-heavy position history.

Cons:
- route/stop/schedule relationships are naturally relational;
- may shift complexity into application-level joins and validation.

### Option C — Split by workload

Historical baseline:

- PostgreSQL for relational/static transit data;
- MongoDB for historical vehicle positions;
- Redis for latest/hot state;
- Kafka between collector and downstream consumers.

## Decision

The historical design selected **Option C** as the target architecture.

This decision should be treated as a design baseline rather than an implementation fact. The current repository does not contain the application services required to prove that this architecture was built or benchmarked.

## Rationale

The split aligns storage and messaging technology with different access patterns:

- relational integrity and querying for route metadata;
- append-oriented storage for vehicle history;
- very low-latency access to latest positions;
- buffering and decoupling between external ingestion and serving paths.

## Trade-offs

Benefits:

- workload-specific optimization;
- ingestion and serving decoupling;
- clearer separation between ephemeral state and retained history;
- room for independent scaling.

Costs:

- multiple persistence systems to operate and observe;
- cross-store consistency questions;
- duplicate-delivery/idempotency concerns;
- Kafka consumer lag and broker operations;
- more complicated local development and failure diagnosis.

## Failure modes

- Redis latest state diverges from persisted history.
- Collector retries create duplicate or out-of-order vehicle events.
- Kafka lag makes persisted or served state stale.
- MongoDB becomes an unnecessary operational dependency at MVP scale.
- External transit-source schema changes break ingestion.
- One component fails while the others continue, producing partially updated state.

## Revisit conditions

Re-evaluate this architecture before implementation if any of the following are true:

- the MVP workload is small enough that a single PostgreSQL-based design meets requirements;
- historical trajectory retention is not required for the first release;
- a PostgreSQL time-series extension or managed service materially simplifies operations;
- Kafka's operational cost exceeds the value of buffering/decoupling at current scale;
- concrete benchmarks show Redis is unnecessary for latest-state query latency;
- TDX update characteristics make the original real-time assumptions invalid.

## Validation required before promoting to Accepted

- measured source update frequency and rate limits;
- expected number of vehicles and position events per second;
- retention period for historical positions;
- read/write QPS assumptions;
- required ordering and deduplication semantics;
- latency tests with and without Redis;
- comparison of Kafka against a simpler queue/direct ingestion path;
- failure tests covering stale cache, duplicate events, consumer lag, and source outage.
