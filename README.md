<p align="center">
  <img src="assets/banner.svg" width="100%" alt="SmartEdu Microservices — cloud-native e-learning platform on .NET 9" />
</p>

<p align="center">
  <a href="#overview">Overview</a> &nbsp;·&nbsp;
  <a href="#highlights">Highlights</a> &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#getting-started">Getting started</a> &nbsp;·&nbsp;
  <a href="#documentation">Docs</a> &nbsp;·&nbsp;
  <a href="#team">Team</a>
</p>

<br />

## Overview

SmartEdu Microservices is the cloud-native rebuild of the [SE104 SmartEdu](https://github.com/miyxotkem/SE104) monolith. Courses, lessons, assignments, exams and notifications are split into **7 independently deployable .NET 9 services** behind a **YARP gateway**, with a new commerce layer: **VNPay · MoMo · PayPal** payments and a saga-driven paid enrollment. The WPF desktop app stays as the client.

| Course | Lecturer | Team | Timeline | Status |
| :-- | :-- | :-- | :-- | :-- |
| SE361 · Microservices-based Software Development (Phát triển phần mềm theo kiến trúc Microservices) · UIT, VNU-HCM | Dr. Nguyễn Duy Khánh | 4 members | May – Jul 2026 | Completed |

## Highlights

<table>
  <tr>
    <td width="33%" valign="top">
      <b>7 microservices</b><br />
      <sub>Identity, Course, Exam, Payment, Notification, Comment, Admin. Each deploys and scales on its own.</sub>
    </td>
    <td width="33%" valign="top">
      <b>CQRS + vertical slices</b><br />
      <sub>One <code>Features/&lt;Area&gt;/&lt;Action&gt;</code> folder per use case, MediatR pipeline for validation, logging, caching.</sub>
    </td>
    <td width="33%" valign="top">
      <b>Saga orchestration</b><br />
      <sub><code>EnrollmentStateMachine</code> drives payment → enrollment and refunds automatically on failure.</sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <b>Event-driven</b><br />
      <sub>RabbitMQ + MassTransit events such as <code>PaymentCompleted</code>, <code>EnrollmentActivated</code>, <code>ExamPublished</code>.</sub>
    </td>
    <td valign="top">
      <b>gRPC + SignalR</b><br />
      <sub>Exam calls Identity and Course over gRPC. <code>EnrollmentHub</code> pushes live status to the client.</sub>
    </td>
    <td valign="top">
      <b>Observable</b><br />
      <sub>OpenTelemetry traces in Jaeger, metrics in Prometheus, logs and dashboards in Loki + Grafana.</sub>
    </td>
  </tr>
</table>

## Architecture

```mermaid
flowchart LR
    WPF["WPF client"] -- "HTTPS / WebSocket" --> GW["YARP gateway"]
    GW --> S
    subgraph S["7 services"]
        direction TB
        ID["Identity"] ~~~ CO["Course ×3"] ~~~ EX["Exam ×2"] ~~~ PA["Payment"]
        NO["Notification"] ~~~ CM["Comment"] ~~~ AD["Admin"]
    end
    S <-- "events" --> MQ{{"RabbitMQ · MassTransit"}}
    S --> DB[("PostgreSQL · Firestore · Redis")]
```

The client only talks to the gateway. Identity and Payment keep their data in PostgreSQL; Course, Exam, Notification and Comment use Firestore; Redis holds cache and saga state. Every service owns its data; cross-service work goes through events, or gRPC when Exam needs an answer right away. Shared plumbing (CQRS interfaces, MediatR behaviours, JWT, telemetry, message contracts) lives in `BuildingBlocks/`. A full write-up is in [`architecture_analysis.md`](architecture_analysis.md).

<details open>
<summary><b>Tech stack</b></summary>
<br />

| Layer | Technology |
| :-- | :-- |
| Client | C# · WPF (.NET 9) |
| Gateway | YARP — routing, rate limiting, WebSockets |
| Services | ASP.NET Core (.NET 9) · MediatR · Clean Architecture for Exam |
| Messaging | RabbitMQ · MassTransit · saga state machine |
| Sync calls | gRPC · SignalR |
| Data | PostgreSQL + EF Core (Identity, Payment) · Firestore (Course, Exam, Notification, Comment) · Redis |
| Payments | VNPay · MoMo · PayPal (sandbox) |
| Observability | OpenTelemetry · Jaeger · Prometheus · Loki · Grafana |
| Delivery | Docker Compose · Kubernetes with HPA · GitHub Actions |

</details>

<details open>
<summary><b>Project structure</b></summary>
<br />

```text
SE361/
├── ApiGateways/YarpApiGateway/     API gateway
├── BuildingBlocks/                 shared CQRS, behaviours, JWT, telemetry, messaging
├── Services/
│   ├── Identity/ Course/ Payment/ Notification/ Comment/ Admin/
│   └── Exam/                       API · Application · Domain · Infrastructure
├── tests/                          unit + integration tests per service
├── k8s/                            Kubernetes manifests
├── Views/ Models/ DTOs/ Helpers/   WPF client
├── Documents/                      SRS, SDD, use cases, test suite
├── docker-compose.yml
└── .env.example                    configuration template
```

</details>

## Getting started

You need the **.NET 9 SDK**, **Docker Desktop**, a **PostgreSQL** database and **Firestore** credentials.

**1 · Clone and configure**

```bash
git clone https://github.com/miyxotkem/SE361.git
cd SE361
cp .env.example .env        # fill in JWT key, DB connections, Firebase, payment sandbox keys
```

**2 · Start everything**

```bash
docker compose up -d --build
```

| Service | URL |
| :-- | :-- |
| API gateway | http://localhost:7000 |
| Grafana | http://localhost:3000 |
| Jaeger | http://localhost:16686 |
| RabbitMQ | http://localhost:15672 |

**3 · Open the client** — set `BaseUrl` in `Services/ApiService.cs` to `http://localhost:7000/api` and run `e-learning app.sln`.

<details open>
<summary><b>Running services outside Docker</b></summary>
<br />

Use `dotnet user-secrets` or environment variables (`Jwt__Key`, `ConnectionStrings__DefaultConnection`, …). `appsettings.Development.json` ships only a dev-only JWT key. Apply migrations first:

```bash
dotnet ef database update --project Services/Identity/Identity.API
dotnet ef database update --project Services/Payment/Payment.API
```

Google sign-in in the WPF client reads `SMARTEDU_GOOGLE_CLIENT_SECRET` from the environment.

</details>

### Tests

```bash
dotnet test
```

Unit and integration tests cover Comment, Course, Exam, Identity, Notification, Payment and `BuildingBlocks`. CI builds each changed service and validates its Docker image. For API and load testing there is a Postman collection, `api-test.http` and a k6 script (`loadtest.js`).

## Documentation

- **[Architecture analysis](architecture_analysis.md)** — services, saga flow, gRPC / event / SignalR flows *(Vietnamese)*
- **[Testing guide](HUONG_DAN_TEST.md)** — how to run and read the test suites *(Vietnamese)*
- **[Observability guide](HUONG_DAN_OBSERVABILITY.md)** — tracing, metrics and dashboards *(Vietnamese)*
- **[Analysis & design](Documents/final)** — vision & scope, use cases, SRS, SDD, test suite
- **[Postman collection](SmartEdu.postman_collection.json)** — ready-to-import API requests

## Team

<table>
  <tr>
    <td align="center" width="120"><a href="https://github.com/nha-blip"><img src="https://github.com/nha-blip.png" width="72" alt="" /><br /><sub><b>Võ Tấn Nhã</b></sub></a></td>
    <td align="center" width="120"><a href="https://github.com/miyxotkem"><img src="https://github.com/miyxotkem.png" width="72" alt="" /><br /><sub><b>Hồ Thịnh Phát</b></sub></a></td>
    <td align="center" width="120"><a href="https://github.com/PeterBrr"><img src="https://github.com/PeterBrr.png" width="72" alt="" /><br /><sub><b>Đinh Quang Nhật</b></sub></a></td>
    <td align="center" width="120"><a href="https://github.com/innguyen"><img src="https://github.com/innguyen.png" width="72" alt="" /><br /><sub><b>Bùi Trần Trọng Nguyên</b></sub></a></td>
  </tr>
</table>

<sub>Built for SE361 at the University of Information Technology, VNU-HCM. Academic project — no open-source license is granted; all rights reserved by the authors.</sub>
