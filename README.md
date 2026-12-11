<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0B0F19,50:1E293B,100:0284C7&height=210&section=header&text=Omar%20Ahmed&fontSize=56&fontColor=FFFFFF&fontAlignY=38&desc=Software%20Backend%20Engineer&descSize=20&descAlignY=60&descColor=38BDF8" alt="Omar Ahmed - Software Backend Engineer" />

<a href="https://github.com/Ommmarr111">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=15&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=640&height=30&lines=C%23+%C2%B7+.NET+%C2%B7+ASP.NET+Core+Web+API+%C2%B7+SQL+Server+%C2%B7+Redis;Clean+Architecture+%C2%B7+DDD+%C2%B7+Concurrency+%C2%B7+Caching;Building+backend+systems+that+hold+under+load." alt="Core Focus" />
</a>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0B0F19?style=for-the-badge&logo=linkedin&logoColor=38BDF8)](https://linkedin.com/in/omarahmed111)
[![GitHub](https://img.shields.io/badge/GitHub-0B0F19?style=for-the-badge&logo=github&logoColor=38BDF8)](https://github.com/Ommmarr111)
[![Email](https://img.shields.io/badge/Email-0B0F19?style=for-the-badge&logo=gmail&logoColor=38BDF8)](mailto:ommmarr111@gmail.com)

</div>

---

### Intro

a **Software Backend Engineer** specializing in **C# and .NET Web APIs**.

I build backend systems where correctness isn't optional — focusing on **transactional consistency, concurrency control, token security, caching strategies, and clean API evolution**. I design around invariants first, choose mechanisms second, and document real trade-offs directly in my repositories.

---

### Core Stack

| Layer | Technologies & Practices |
| :--- | :--- |
| **Runtime & APIs** | ![C#](https://img.shields.io/badge/C%23-0B0F19?style=flat-square&logo=csharp&logoColor=38BDF8) ![.NET](https://img.shields.io/badge/.NET_9-0B0F19?style=flat-square&logo=dotnet&logoColor=38BDF8) ![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core_Web_API-0B0F19?style=flat-square&logo=dotnet&logoColor=38BDF8) ![REST](https://img.shields.io/badge/RESTful_APIs-0B0F19?style=flat-square&logo=fastapi&logoColor=38BDF8) |
| **Data & Caching** | ![SQL Server](https://img.shields.io/badge/SQL_Server-0B0F19?style=flat-square&logo=microsoftsqlserver&logoColor=38BDF8) ![EF Core](https://img.shields.io/badge/EF_Core-0B0F19?style=flat-square&logo=dotnet&logoColor=38BDF8) ![Redis](https://img.shields.io/badge/Redis-0B0F19?style=flat-square&logo=redis&logoColor=38BDF8) |
| **Architecture & Patterns** | `Clean Architecture` · `Domain-Driven Design (DDD)` · `Repository & Unit of Work` · `Dependency Injection` · `FluentValidation` · `API Versioning` |
| **Auth, Jobs & Observability** | `JWT & Refresh Token Rotation` · `Hangfire` · `Serilog` · `Rate Limiting` · `Health Checks` |
| **Testing & Infrastructure** | ![xUnit](https://img.shields.io/badge/xUnit_%26_Moq-0B0F19?style=flat-square&logo=dotnet&logoColor=38BDF8) ![Docker](https://img.shields.io/badge/Docker-0B0F19?style=flat-square&logo=docker&logoColor=38BDF8) ![Git](https://img.shields.io/badge/Git-0B0F19?style=flat-square&logo=git&logoColor=38BDF8) ![Linux](https://img.shields.io/badge/Linux-0B0F19?style=flat-square&logo=linux&logoColor=38BDF8) ![Postman](https://img.shields.io/badge/Postman-0B0F19?style=flat-square&logo=postman&logoColor=38BDF8) |

---

### Selected Work

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/Ommmarr111/Gym-Management-System"><b>Gym Management System</b></a><br/><br/>
      Production-grade .NET Web API built around strict concurrency, security, and operational resilience.<br/><br/>
      <code>SERIALIZABLE</code> · <code>Token Rotation</code> · <code>Cache-Aside</code> · <code>Hangfire</code> · <code>v1/v2</code><br/><br/>
      <a href="https://github.com/Ommmarr111/Gym-Management-System">Explore repo &rarr;</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/Ommmarr111/EventSeatBooking"><b>Event Seat Booking</b></a><br/><br/>
      Tactical Domain-Driven Design system enforcing seat-allocation invariants inside aggregate boundaries.<br/><br/>
      <code>DDD Aggregates</code> · <code>Value Objects</code> · <code>Domain Events</code> · <code>EF Core</code><br/><br/>
      <a href="https://github.com/Ommmarr111/EventSeatBooking">Explore repo &rarr;</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/Ommmarr111/ForgeCli"><b>Forge CLI</b></a><br/><br/>
      Global .NET CLI tool that scaffolds layered Clean Architecture Web APIs and per-entity boilerplate.<br/><br/>
      <code>.NET CLI</code> · <code>Clean Architecture</code> · <code>Codegen</code> · <code>DX</code><br/><br/>
      <a href="https://github.com/Ommmarr111/ForgeCli">Explore repo &rarr;</a>
    </td>
  </tr>
</table>

---

### Engineering Focus, With Receipts

| Area | Implementation & Guarantee | Receipt |
| :--- | :--- | :--- |
| **Concurrency** | Gym capacity enforced under `SERIALIZABLE` isolation. Refresh-token rotation executed as a single atomic conditional update so simultaneous requests can never both reuse a single-use token. | [`Gym-Management-System`](https://github.com/Ommmarr111/Gym-Management-System) |
| **Authentication** | Short-lived JWT access tokens, refresh tokens stored strictly as hashes, and reuse detection that immediately revokes every active session for the affected user. | [`Gym-Management-System`](https://github.com/Ommmarr111/Gym-Management-System) |
| **Domain Modeling** | Aggregates enforce their own invariants through behavior methods rather than public setters, paired with a domain service for cross-aggregate rules. Domain events fire only on valid state transitions. | [`EventSeatBooking`](https://github.com/Ommmarr111/EventSeatBooking) |
| **Caching** | `Cache-Aside` with explicit write-path invalidation. Cold reads over `100 ms` drop to single-digit milliseconds on cache hits. | [`Gym-Management-System`](https://github.com/Ommmarr111/Gym-Management-System) |
| **Reliability** | Idempotent background jobs, separated `liveness` and `readiness` health checks, and graceful fallback when the cache is unavailable instead of failing requests. | [`Gym-Management-System`](https://github.com/Ommmarr111/Gym-Management-System) |
| **API Evolution** | `v1` and `v2` contracts served side by side so response schemas evolve without breaking existing consumers. | [`Gym-Management-System`](https://github.com/Ommmarr111/Gym-Management-System) |
| **Developer Tooling** | Global CLI that generates Clean Architecture solution skeletons and consistent per-entity layers out of the box. | [`ForgeCli`](https://github.com/Ommmarr111/ForgeCli) |

---

### Foundations — Under the Abstractions

I like understanding the machine beneath the runtime.

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/Ommmarr111/32-bit-Pipelined-MIPS-Processor"><b>32-bit Pipelined MIPS Processor</b></a><br/><br/>
      Single-cycle and 5-stage pipelined datapaths with hazard detection, built and simulated in Logisim.
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/Ommmarr111/8086-Microprocessor-Based-Magnitude-Comparator"><b>8086 Magnitude Comparator</b></a><br/><br/>
      Hardware digital comparator built on the Intel 8086 microprocessor interfaced with an 8255 PPI.
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/Ommmarr111/Microstrip-Patch-Antenna-Design"><b>Microstrip Patch Antenna</b></a><br/><br/>
      5 GHz inset-fed microstrip patch antenna design and RF simulation.
    </td>
  </tr>
</table>

---

<div align="center">

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Ommmarr111&bg_color=0B0F19&color=38BDF8&line=0284C7&point=E0F2FE&area=true&area_color=0284C7&hide_border=true&custom_title=Commit%20Activity" alt="Omar Ahmed's GitHub Activity Graph" />

<br/><br/>

### Let's talk systems.

[![Connect on LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-38BDF8?style=for-the-badge&logo=linkedin&logoColor=0B0F19)](https://linkedin.com/in/omarahmed111)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0284C7,50:1E293B,100:0B0F19&height=100&section=footer" alt="footer" />

</div>
