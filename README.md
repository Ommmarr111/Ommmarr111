# Omar Ahmed

**Backend Engineer (.NET) · ECE Senior**

I build backend systems with **C#, .NET, and ASP.NET Core Web API** where correctness and reliability aren't optional — focusing on high-throughput pipelines, event-driven messaging, transactional consistency, concurrency control, caching, and resilience under failure. I design around invariants first, choose mechanisms second, and benchmark real trade-offs directly in my repositories.

[Portfolio](https://omarahmed-beta.vercel.app/) · [LinkedIn](https://linkedin.com/in/omarahmed111) · [Email](mailto:ommmarr111@gmail.com)

---

### Selected Work

#### [PathLens — Network-Aware Observability Platform](https://github.com/Ommmarr111/PathLens)
*Graduation project (team of 5, back-end lead) that correlates application traces with network metrics, built with `.NET 10`, PostgreSQL, OpenTelemetry, Tempo, Prometheus, and React.*
- **Root Cause Analysis:** Maps traces and network telemetry onto one topology graph, opens incidents automatically, and ranks the likely cause across application, database, and network.
- **Measured Evaluation:** Detected `26 of 28` faults injected into a containerized network lab with a `4.5 s` median detection time; the rule-based analysis ranked the correct component first in all 26 detected cases ([results and limitations](https://github.com/Ommmarr111/PathLens/blob/main/docs/evaluation/phase2-results/README.md)).

#### [Real-Time Fleet Tracking Backend](https://github.com/Ommmarr111/fleet-tracking)
*High-throughput `.NET 10` ingestion and real-time WebSocket fan-out backend built with PostgreSQL, Redis, and SignalR.*
- **Ingestion & Backpressure:** Decoupled two-channel pipeline using bounded `System.Threading.Channels` and binary bulk writes into daily partitioned PostgreSQL tables — sustaining `500 req/s` at `2.43 ms p95` (`0%` errors) and rejecting overload with retryable `503` responses in bursts of up to `20,000 points/s`, with no accepted points lost.
- **Fault Tolerance & Exactly-Once History:** Transactional batch claiming guarantees duplicate-free persistence; a `100 ms` timeout and fail-fast circuit breaker around Redis keep ingest latency at `2.22 ms p95` with zero lost points during a 20-second Redis outage.
- **Real-Time Fan-Out:** SignalR with a Redis backplane, `500 ms` group coalescing (`479 ms p95` across 50 clients), gap-free reconnect snapshots (`<=50 ms`, `0/200` stale vehicles), and 57 container-backed integration tests.

#### [Event-Driven Notification Gateway](https://github.com/Ommmarr111/notification-gateway)
*Multi-tenant email notification platform built with `.NET 10`, PostgreSQL, RabbitMQ, and Redis.*
- **At-Least-Once Delivery:** Uses Clean Architecture, DDD, the Transactional Outbox pattern (`FOR UPDATE SKIP LOCKED` relay to RabbitMQ), and PostgreSQL-backed idempotency keys with consumer-side deduplication.
- **Resilience & Observability:** Delayed RabbitMQ retries, a Polly circuit breaker around SMTP, Redis rate limiting, Dead-Letter Queue (DLQ) replay endpoints, and end-to-end OpenTelemetry distributed tracing verified with Testcontainers and chaos load tooling.

#### [Kunuz Store API](https://github.com/Ommmarr111/KunuzStore)
*`.NET 10` e-commerce REST API for an Egyptian home goods store, built with Clean Architecture, EF Core, and SQL Server.*
- **Order Integrity:** Server-side pricing, idempotent checkout backed by a filtered unique index, and `RowVersion` optimistic concurrency on order status changes.
- **Security & Testing:** JWT admin authentication, per-client rate limiting, and upload validation by file signature; `179` test cases, including `52` integration tests against SQL Server with Testcontainers.

#### [Gym Management System](https://github.com/Ommmarr111/Gym-Management-System)
*`.NET 9` Web API for managing gyms, memberships, subscriptions, payments, and attendance.*
- **Concurrency & Auth:** Enforces capacity limits under `SERIALIZABLE` isolation; executes refresh-token rotation as a single atomic conditional update with hashed token storage, reuse detection, and full session revocation.
- **Caching & API Evolution:** Implements `Cache-Aside` with explicit write-path invalidation (dropping cold reads from `>100 ms` to single-digit ms), graceful Redis fallback, Hangfire jobs, and side-by-side `v1`/`v2` API versioning.

---

### Open Source & Tools

- **[ThreeMammals/Ocelot — PR #2414 (Merged)](https://github.com/ThreeMammals/Ocelot/pull/2414)** — Diagnosed and fixed a bug where `ConfigurationBinder` silently dropped URL-shaped `RouteClaimsRequirement` keys using `IPostConfigureOptions<FileConfiguration>`, adding regression tests.
- **[Event Seat Booking](https://github.com/Ommmarr111/EventSeatBooking)** — Tactical DDD reservation model enforcing strict aggregate invariants, cross-aggregate Domain Services, and success-only domain events.
- **[Forge CLI](https://github.com/Ommmarr111/ForgeCli)** — Global `.NET` CLI tool that scaffolds Clean Architecture Web API solutions and per-entity starter files.

---

### Core Stack

| Layer | Technologies & Practices |
| :--- | :--- |
| **Runtime & APIs** | `C#` · `.NET 10 / 9` · `ASP.NET Core Web API` · `REST` · `SignalR` · `API Versioning` |
| **Data & Caching** | `PostgreSQL` · `SQL Server` · `Entity Framework Core` · `Redis` (`Caching`, `Pub/Sub Backplane`, `Rate Limiting`) |
| **Messaging & Resilience** | `RabbitMQ` · `Transactional Outbox` · `Idempotency` · `Retries & Circuit Breakers (Polly)` · `Backpressure` · `Hangfire` |
| **Architecture & Security** | `Clean Architecture` · `Domain-Driven Design (DDD)` · `JWT & Refresh Token Rotation` · `RBAC` · `Concurrency & Isolation Levels` |
| **Testing & Operations** | `xUnit` · `Testcontainers` · `OpenTelemetry` · `Serilog` · `Load Testing` · `Docker` · `GitHub Actions` · `Linux` |

---

### Under the Abstractions

Hardware and low-level engineering foundations from my ECE coursework:

- **[32-bit Pipelined MIPS Processor](https://github.com/Ommmarr111/32-bit-Pipelined-MIPS-Processor)** — Single-cycle and 5-stage pipelined datapaths with hazard detection, built and simulated in Logisim.
- **[8086 Magnitude Comparator](https://github.com/Ommmarr111/8086-Microprocessor-Based-Magnitude-Comparator)** — Hardware digital comparator built on the Intel 8086 microprocessor interfaced with an 8255 PPI.
- **[Wilkinson Power Divider](https://github.com/Ommmarr111/Wilkinson-Power-Divider)** — 2.45 GHz equal-split microstrip power divider on FR4, designed and simulated in Keysight ADS.
- **[Microstrip Patch Antenna](https://github.com/Ommmarr111/Microstrip-Patch-Antenna-Design)** — 5 GHz inset-fed microstrip patch antenna design and RF simulation.

---

<sub>Open to backend engineering conversations — reach out via [LinkedIn](https://linkedin.com/in/omarahmed111), [Portfolio](https://omarahmed-beta.vercel.app/), or [ommmarr111@gmail.com](mailto:ommmarr111@gmail.com).</sub>
