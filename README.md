<div align="center">

<img src="./assets/banner.svg" alt="Omar Ahmed, Backend Engineer (.NET)" width="100%">

[![Portfolio](https://img.shields.io/badge/Portfolio-6d4aff?style=for-the-badge&logo=vercel&logoColor=white)](https://omarahmed-beta.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge)](https://linkedin.com/in/omarahmed111)
[![Email](https://img.shields.io/badge/Email-1f2937?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ommmarr111@gmail.com)

</div>

## 👋 About me

I build backend systems in **C# and ASP.NET Core** that stay correct under concurrent requests, retries and outages. I test them by breaking things on purpose, and publish the results.

- 🎓 Electronics & Communication Engineering senior at Fayoum University, graduating June 2027
- 🔭 Leading the back end of **PathLens**, my graduation project
- 💼 Open to **internships and junior backend roles**

## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

### [PathLens](https://github.com/Ommmarr111/PathLens)

Shows whether a slow request is the app, the database or the network. Team of 5; I lead the back end.

- **26 of 28** injected faults detected
- **4.5 s** median detection, **0** false alarms

`.NET 10` `PostgreSQL` `OpenTelemetry` `Prometheus`

</td>
<td width="50%" valign="top">

### [Fleet Tracking](https://github.com/Ommmarr111/fleet-tracking)

Takes in live GPS data from vehicles and streams it to a real-time map.

- **2.43 ms** p95 ingest at 500 requests/s
- **0** points lost in a 20 s Redis outage

`.NET 10` `PostGIS` `Redis` `SignalR`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Notification Gateway](https://github.com/Ommmarr111/notification-gateway)

Email delivery that survives broker and SMTP outages, with retries and dead-letter replay.

- **1,200 of 1,200** delivered with RabbitMQ down for 20 s
- **0** lost, **0** duplicates in that run

`.NET 10` `RabbitMQ` `PostgreSQL` `Polly`

</td>
<td width="50%" valign="top">

### [Kunuz Store](https://github.com/Ommmarr111/KunuzStore)

The API behind an Egyptian home goods store: catalogue, orders and admin.

- Idempotent checkout, prices set by the server
- **179** test cases, 52 on a real SQL Server

`.NET 10` `EF Core` `SQL Server` `Docker`

</td>
</tr>
</table>

**Also worth a look**

- [Gym Management System](https://github.com/Ommmarr111/Gym-Management-System): three race conditions, each fixed a different way
- [Event Seat Booking](https://github.com/Ommmarr111/EventSeatBooking): Domain-Driven Design with aggregates that enforce their own rules
- [Forge CLI](https://github.com/Ommmarr111/ForgeCli): scaffolds Clean Architecture Web APIs from the terminal

## 🌍 Open source

**[Ocelot #2414](https://github.com/ThreeMammals/Ocelot/pull/2414)** · merged<br>
Fixed a bug in the .NET API gateway that silently dropped authorization claim keys shaped like URLs, and added regression tests.

## 🛠️ Tech stack

![C#](https://img.shields.io/badge/C%23-68217a?style=flat-square)
![.NET](https://img.shields.io/badge/.NET-512bd4?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?style=flat-square&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-a91d22?style=flat-square)
![Redis](https://img.shields.io/badge/Redis-c6302b?style=flat-square&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-d95300?style=flat-square&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1d63ed?style=flat-square&logo=docker&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425cc7?style=flat-square&logo=opentelemetry&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-c9461f?style=flat-square&logo=prometheus&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088ff?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-333333?style=flat-square&logo=linux&logoColor=white)

| Area | What I use |
| :--- | :--- |
| **Backend** | ASP.NET Core, EF Core, SignalR, Hangfire |
| **Reliability** | Transactional outbox, idempotency, circuit breakers, backpressure |
| **Design** | Clean Architecture, DDD, concurrency control, JWT and RBAC |
| **Testing** | xUnit, Testcontainers, k6 load tests, failure testing |

<br>

<details>
<summary><b>⚡ Hardware and RF projects from my degree</b></summary>

<br>

- [32-bit Pipelined MIPS Processor](https://github.com/Ommmarr111/32-bit-Pipelined-MIPS-Processor): 5-stage pipeline with forwarding and hazard detection (team)
- [8086 Magnitude Comparator](https://github.com/Ommmarr111/8086-Microprocessor-Based-Magnitude-Comparator): Intel 8086 with an 8255 peripheral interface
- [Wilkinson Power Divider](https://github.com/Ommmarr111/Wilkinson-Power-Divider): 2.45 GHz microstrip design in Keysight ADS (team)
- [Microstrip Patch Antenna](https://github.com/Ommmarr111/Microstrip-Patch-Antenna-Design): 5 GHz design in CST Studio (team)

</details>
