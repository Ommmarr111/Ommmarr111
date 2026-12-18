# Omar Ahmed

**Backend Engineer (.NET) · ECE Senior**

I build backend systems with **C#, .NET, and ASP.NET Core Web API** where correctness isn't optional — focusing on transactional consistency, concurrency control, token security, caching strategies, and clean API evolution. I design around invariants first, choose mechanisms second, and document real trade-offs directly in my repositories.

[Portfolio](https://omarahmed-beta.vercel.app/) · [LinkedIn](https://linkedin.com/in/omarahmed111) · [Email](mailto:ommmarr111@gmail.com)

---

### Selected Work

#### [Gym Management System](https://github.com/Ommmarr111/Gym-Management-System)
*Production-grade ASP.NET Core 9 Web API for managing gyms, memberships, subscriptions, payments, and attendance.*
- **Concurrency & Auth:** Enforces capacity limits under `SERIALIZABLE` isolation; executes refresh-token rotation as a single atomic conditional update with hashed token storage, reuse detection, and full session revocation.
- **Caching & Resilience:** Implements `Cache-Aside` with explicit write-path invalidation (dropping cold reads from `>100 ms` to single-digit ms), graceful fallback when Redis is unavailable, idempotent Hangfire jobs, and separated `liveness`/`readiness` health checks.
- **API Evolution:** Serves `v1` and `v2` contracts side by side to evolve response schemas without breaking consumers.

#### [Event Seat Booking](https://github.com/Ommmarr111/EventSeatBooking)
*Tactical Domain-Driven Design reservation model focused on strict domain invariants.*
- **Rich Domain Model:** Aggregates enforce invariants through explicit behavior methods rather than public setters, paired with owned EF Core value objects and a Domain Service coordinating cross-aggregate rules.
- **Event Consistency:** Emits domain events strictly on valid state transitions.

#### [Forge CLI](https://github.com/Ommmarr111/ForgeCli)
*Interactive global .NET CLI tool for backend developer velocity.*
- Scaffolds Clean Architecture Web API solution skeletons and generates consistent per-entity boilerplate (Entities, EF Configs, DTOs, and Controllers) out of the box.

---

### Core Stack

| Layer | Technologies & Practices |
| :--- | :--- |
| **Runtime & APIs** | `C#` · `.NET 9` · `ASP.NET Core Web API` · `REST` · `SignalR` · `API Versioning` · `FluentValidation` |
| **Data & Caching** | `SQL Server` · `Entity Framework Core` · `Redis` (`Cache-Aside`) |
| **Architecture** | `Clean Architecture` · `Domain-Driven Design (DDD)` · `Repository & Unit of Work` · `Dependency Injection` |
| **Auth & Operations** | `JWT & Refresh Token Rotation` · `Hangfire` · `Serilog` · `Rate Limiting` · `Health Checks` |
| **Testing & Tooling** | `xUnit` · `Moq` · `Docker` · `Git` · `Linux` · `Postman` |

---

### Under the Abstractions

Hardware and low-level engineering foundations from my ECE coursework:

- **[32-bit Pipelined MIPS Processor](https://github.com/Ommmarr111/32-bit-Pipelined-MIPS-Processor)** — Single-cycle and 5-stage pipelined datapaths with hazard detection, built and simulated in Logisim.
- **[8086 Magnitude Comparator](https://github.com/Ommmarr111/8086-Microprocessor-Based-Magnitude-Comparator)** — Hardware digital comparator built on the Intel 8086 microprocessor interfaced with an 8255 PPI.
- **[Microstrip Patch Antenna](https://github.com/Ommmarr111/Microstrip-Patch-Antenna-Design)** — 5 GHz inset-fed microstrip patch antenna design and RF simulation.

---

<sub>Open to backend engineering conversations — reach out via [LinkedIn](https://linkedin.com/in/omarahmed111), [Portfolio](https://omarahmed-beta.vercel.app/), or [ommmarr111@gmail.com](mailto:ommmarr111@gmail.com).</sub>
