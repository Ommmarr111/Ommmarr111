# Omar Ahmed

**Backend Engineer (.NET) · Electronics & Communication Engineering senior at Fayoum University, Egypt**

I build backend systems in **C# and ASP.NET Core** that stay correct under concurrent requests, retries and failing dependencies. I start from the rules the system must never break, pick the simplest mechanism that enforces them, then measure the result and write down the trade-offs in the repo.

**Looking for an internship or junior backend role.** I graduate in June 2027.

[Portfolio](https://omarahmed-beta.vercel.app/) · [LinkedIn](https://linkedin.com/in/omarahmed111) · [Email](mailto:ommmarr111@gmail.com)

---

## Selected work

### [PathLens](https://github.com/Ommmarr111/PathLens): is it the app, the database or the network?
*Graduation project, team of 5. I lead the back end and integration.*<br>
`.NET 10` `PostgreSQL` `OpenTelemetry` `Tempo` `Prometheus` `React` `Docker`

- Puts application traces and network metrics on one topology map, opens an incident when something slows down, and ranks the likely causes.
- We tested it by injecting **28 faults** into our own network lab: **26 detected**, **4.5 s** median time to detect, **0 false alarms**. The rule-based analysis named the right component first in all 26 detected cases.
- The [evaluation report](https://github.com/Ommmarr111/PathLens/blob/main/docs/evaluation/phase2-results/README.md) also covers the two misses and what the results do not prove.

### [Fleet Tracking](https://github.com/Ommmarr111/fleet-tracking): real-time GPS ingestion
`.NET 10` `PostgreSQL/PostGIS` `Redis` `SignalR` `k6`

- **2.43 ms p95** ingest latency at 500 requests/s for 2 minutes with 0 errors, with the API, databases and load generator sharing one 4-core laptop.
- Kept accepting data through a 20-second Redis freeze (**2.22 ms p95, 0 points lost**), using a 100 ms timeout and a circuit breaker.
- Bounded channels separate storage from the live map. When the database falls behind, clients get a retryable `503` and no accepted point was lost in any burst run.
- Each batch is stored once: its ID is claimed in the same transaction as the binary `COPY`. Covered by 57 integration tests on real containers.

### [Notification Gateway](https://github.com/Ommmarr111/notification-gateway): email delivery that survives outages
`.NET 10` `PostgreSQL` `RabbitMQ` `Redis` `Polly` `OpenTelemetry`

- **1,200 accepted, 1,200 delivered, 0 duplicates** with RabbitMQ stopped for 20 seconds mid-run. The API never stopped accepting requests.
- Transactional outbox, publisher confirms and an inbox check give at-least-once delivery with idempotent processing.
- Retries with backoff and jitter, a circuit breaker in front of SMTP, dead-letter replay, per-tenant rate limits, and one trace from the HTTP request to the sent email.

### [Kunuz Store](https://github.com/Ommmarr111/KunuzStore): the API behind an Egyptian home goods store
`.NET 10` `EF Core` `SQL Server` `JWT` `Testcontainers` `Docker`

- Clients send product IDs and quantities, never prices. Totals always come from the database.
- Double-clicks and lost responses cannot create a second order: idempotency keys are backed by a unique index, and racing requests all get the same order back.
- `RowVersion` turns conflicting admin edits into a `409`. **179 test cases**, 52 of them against a real SQL Server.

### [Gym Management System](https://github.com/Ommmarr111/Gym-Management-System): three race conditions, three different fixes
`.NET 9` `EF Core` `SQL Server` `Redis` `Hangfire` `GitHub Actions`

- An explicit transaction for subscription and payment, an atomic conditional update for refresh-token rotation, and `Serializable` isolation for gym capacity.
- Refresh tokens are stored hashed and used once. Reusing one revokes every session for that user.

---

## Open source

**[Ocelot #2414](https://github.com/ThreeMammals/Ocelot/pull/2414)** (merged): the .NET API gateway silently dropped authorization claim keys that looked like URLs, because `ConfigurationBinder` treats `:` as a separator. I traced the cause, wrote the fix and added regression tests.

## Smaller projects

- **[Event Seat Booking](https://github.com/Ommmarr111/EventSeatBooking)**: Domain-Driven Design example where the aggregates enforce their own rules.
- **[Forge CLI](https://github.com/Ommmarr111/ForgeCli)**: .NET tool that scaffolds Clean Architecture Web APIs and per-entity files.

## Tech stack

| Area | Tools and practices |
| :--- | :--- |
| **APIs** | C#, .NET 9/10, ASP.NET Core, SignalR, FluentValidation |
| **Data** | PostgreSQL, PostGIS, SQL Server, EF Core, Redis |
| **Messaging and reliability** | RabbitMQ, transactional outbox, idempotency, Polly, backpressure, Hangfire |
| **Design and security** | Clean Architecture, DDD, concurrency control, JWT with refresh-token rotation, RBAC |
| **Testing and operations** | xUnit, Testcontainers, k6, OpenTelemetry, Prometheus, Serilog, Docker, GitHub Actions, Linux |

## Closer to the hardware

University projects from my engineering degree, most of them done in teams:

- **[32-bit Pipelined MIPS Processor](https://github.com/Ommmarr111/32-bit-Pipelined-MIPS-Processor)**: single-cycle and 5-stage designs with forwarding and hazard detection, in Logisim.
- **[8086 Magnitude Comparator](https://github.com/Ommmarr111/8086-Microprocessor-Based-Magnitude-Comparator)**: Intel 8086 with an 8255 peripheral interface.
- **[Wilkinson Power Divider](https://github.com/Ommmarr111/Wilkinson-Power-Divider)** (2.45 GHz) and **[Microstrip Patch Antenna](https://github.com/Ommmarr111/Microstrip-Patch-Antenna-Design)** (5 GHz): RF design and simulation.
