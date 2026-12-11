<!-- HEADER BANNER -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:11998e,100:38ef7d&height=200&section=header&text=🎓%20SmartEdu%20Microservices&fontSize=48&fontColor=ffffff&desc=Cloud-Native%20E-Learning%20Platform%20on%20.NET%209&descAlignY=75" width="100%" alt="SmartEdu Microservices banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Course-SE361-0A66C2?style=for-the-badge" alt="Course SE361" />
  <img src="https://img.shields.io/badge/UIT-VNU--HCM-003B73?style=for-the-badge" alt="UIT" />
  <img src="https://img.shields.io/badge/.NET-9-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET 9" />
  <img src="https://img.shields.io/badge/Gateway-YARP-673AB7?style=for-the-badge&logo=dotnet&logoColor=white" alt="YARP" />
  <img src="https://img.shields.io/badge/Messaging-RabbitMQ%20%2B%20MassTransit-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white" alt="RabbitMQ" />
  <img src="https://img.shields.io/badge/Deploy-Docker%20%7C%20Kubernetes-2496ED?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Docker / Kubernetes" />
</p>

<p align="center">
  <b>SmartEdu rebuilt as 7 microservices behind a YARP gateway, with sagas, gRPC, SignalR, payments and full observability.</b>
</p>

---

## 📑 Table of Contents

- [📖 Overview](#-overview)
- [✨ Key Features](#-key-features)
- [🏛️ System Architecture](#️-system-architecture)
- [🛠️ Technology Stack](#️-technology-stack)
- [📂 Project Structure](#-project-structure)
- [🚀 Getting Started](#-getting-started)
- [🧪 Testing](#-testing)
- [📄 Documentation](#-documentation)
- [⚠️ Known Limitations](#️-known-limitations)
- [👥 Team](#-team)
- [🙏 Acknowledgements](#-acknowledgements)
- [📜 License](#-license)

---

## 📖 Overview

**SmartEdu Microservices** is the cloud-native evolution of the [SE104 SmartEdu](https://github.com/miyxotkem/SE104) monolith. The same domain — courses, lessons, assignments, online exams, notifications — is split into **7 independently deployable .NET 9 services** behind a **YARP API gateway**, and gains a commerce layer: VNPay / MoMo / PayPal payments and a saga-orchestrated paid-enrollment flow. The WPF desktop client is reused as the front end.

| | |
| :--- | :--- |
| **Course** | SE361 |
| **University** | University of Information Technology (UIT), VNU-HCM |
| **Type** | Team course project (4 members) |
| **Timeline** | May – July 2026 |
| **Status** | ✅ Completed |

---

## ✨ Key Features

- **7 independently deployable microservices:** `Identity`, `Course`, `Exam`, `Payment`, `Notification`, `Comment`, `Admin`.
- **CQRS + vertical slices:** each capability is a `Features/<Area>/<Action>` folder with endpoint + MediatR handler, sharing `ValidationBehavior`, `LoggingBehavior` and `CachingBehavior`.
- **Clean Architecture for Exam:** `Exam.API` / `Exam.Application` / `Exam.Domain` / `Exam.Infrastructure`.
- **YARP gateway:** single entry point with routing, rate limiting and WebSocket proxying.
- **Event-driven integration:** RabbitMQ + MassTransit events (`PaymentCompletedEvent`, `EnrollmentActivatedEvent`, `ExamPublishedEvent`, …) and commands (`UpdateEnrollmentCommand`, `RefundPaymentCommand`).
- **Saga orchestration:** `EnrollmentStateMachine` in `Course.API` drives payment → enrollment, with automatic refunds on failure.
- **gRPC** between services (`user.proto`, `course.proto`) and **SignalR** (`EnrollmentHub`) for live enrollment status in the client.
- **Payments:** VNPay, MoMo and PayPal behind one `IPaymentGatewayService`.
- **Identity:** email & Google login, password reset, roles, avatars, user blocking (EF Core + PostgreSQL).
- **Observability:** OpenTelemetry → Jaeger (traces), Prometheus (metrics), Loki + Grafana (logs & dashboards).
- **Quality:** unit + integration test projects per service, GitHub Actions CI/CD, k6 load test (`loadtest.js`) demonstrating horizontal scaling, Postman collection.

---

## 🏛️ System Architecture

```mermaid
flowchart LR
    WPF["WPF client"] -- "HTTPS / WebSocket" --> GW["YARP API Gateway"]
    GW --> ID["Identity.API"]
    GW --> CO["Course.API ×3"]
    GW --> EX["Exam.API ×2"]
    GW --> PA["Payment.API"]
    GW --> NO["Notification.API"]
    GW --> CM["Comment.API"]
    GW --> AD["Admin.API"]
    ID & PA --> PG[("PostgreSQL")]
    CO & EX & NO & CM --> FS[("Firestore")]
    EX -. gRPC .-> ID
    EX -. gRPC .-> CO
    CO & PA & NO & EX <--> MQ{{"RabbitMQ / MassTransit"}}
    CO --> RD[("Redis")]
```

1. **Client:** the WPF app (`Views/Student`, `Teacher`, `Admin`, `Payment`, `Common`) talks only to the gateway.
2. **Gateway (`ApiGateways/YarpApiGateway`):** routing, rate limiting, WebSocket proxy for SignalR.
3. **Services (`Services/*`):** each owns its data and exposes HTTP endpoints; Identity and Course also expose gRPC, consumed by Exam.
4. **Building blocks (`BuildingBlocks/`):** shared CQRS abstractions, MediatR behaviours, exception handling, pagination, JWT, OpenTelemetry, and MassTransit messaging contracts.
5. **Infrastructure:** RabbitMQ, Redis, OpenTelemetry Collector, Jaeger, Prometheus, Loki, Grafana — all in `docker-compose.yml` and `k8s/`.

A deeper write-up is in [`architecture_analysis.md`](architecture_analysis.md).

---

## 🛠️ Technology Stack

| Component | Technology | Notes |
| :--- | :--- | :--- |
| **Client** | `C#` / `WPF` (.NET 9) | Shared with the SE104 monolith |
| **Gateway** | `YARP` | Rate limiting, WebSockets |
| **Services** | `ASP.NET Core` (.NET 9), `MediatR` | CQRS, vertical slices, Clean Architecture (Exam) |
| **Messaging** | `RabbitMQ` + `MassTransit` | Events, commands, saga state machine |
| **Sync calls** | `gRPC` · `SignalR` | Service-to-service · live client updates |
| **Data** | `PostgreSQL` (EF Core) · `Firestore` · `Redis` | Identity & Payment · Course, Exam, Notification, Comment · cache/saga |
| **Payments** | `VNPay` · `MoMo` · `PayPal` | `Payment.API` |
| **Observability** | `OpenTelemetry` · `Jaeger` · `Prometheus` · `Loki` · `Grafana` | `otel-collector-config.yaml`, `prometheus.yml` |
| **Deploy** | `Docker Compose` · `Kubernetes` (incl. HPA) | `docker-compose.yml`, `k8s/` |
| **CI/CD** | `GitHub Actions` | `ci-backend.yml`, `cd-backend.yml` |

---

## 📂 Project Structure

```text
SE361/
├── ApiGateways/YarpApiGateway/     # API gateway
├── BuildingBlocks/
│   ├── BuildingBlocks/             # CQRS, behaviours, exceptions, JWT, telemetry
│   └── BuildingBlocks.Messaging/   # integration events/commands, MassTransit setup
├── Services/
│   ├── Identity/  Course/  Payment/  Notification/  Comment/  Admin/   # *.API
│   └── Exam/                       # Exam.API, .Application, .Domain, .Infrastructure
├── tests/                          # unit + integration tests per service, BuildingBlocks.Tests
├── k8s/                            # deployments, gateway, rabbitmq, redis, jaeger, hpa, secrets
├── Views/ Models/ DTOs/ Helpers/   # WPF client (root of the repo)
├── Documents/                      # SRS, SDD, use cases, test suite (shared lineage with SE104)
├── docker-compose.yml              # full local stack
├── SmartEdu.postman_collection.json · api-test.http · loadtest.js · test-auth.js
├── architecture_analysis.md · HUONG_DAN_TEST.md · HUONG_DAN_OBSERVABILITY.md
└── e-learning app.sln
```

---

## 🚀 Getting Started

### Prerequisites
- **.NET 9 SDK** and **Visual Studio 2022**
- **Docker Desktop**
- A **PostgreSQL** database (Identity & Payment) and **Firestore** credentials (Course, Exam, Notification, Comment)
- Sandbox credentials for **VNPay / MoMo / PayPal** (only for payment flows)
- `kubectl` (optional, for `k8s/`)

### 1. Clone
```bash
git clone https://github.com/miyxotkem/SE361.git
cd SE361
```

### 2. Configure
No secrets are committed. Copy the template and fill it in (`.env` is git-ignored):
```bash
cp .env.example .env
```
- `docker-compose.yml` passes these values to the services (`JWT_KEY`, `IDENTITY_DB_CONNECTION`, `PAYMENT_DB_CONNECTION`, `FIREBASE_*`, `VNPAY_*`, `MOMO_*`, `PAYPAL_*`).
- Running a service outside Docker: use `dotnet user-secrets` or environment variables (e.g. `Jwt__Key`, `ConnectionStrings__DefaultConnection`). `appsettings.Development.json` only ships a dev-only JWT key.
- Put Firestore service-account keys under `firebase/` (git-ignored).
- Google sign-in in the WPF client reads `SMARTEDU_GOOGLE_CLIENT_SECRET` from the environment.
- Apply migrations:
  ```bash
  dotnet ef database update --project Services/Identity/Identity.API
  dotnet ef database update --project Services/Payment/Payment.API
  ```

### 3. Run the whole stack
```bash
docker compose up -d --build
```

| Endpoint | URL |
| :--- | :--- |
| API gateway | http://localhost:7000 |
| RabbitMQ UI | http://localhost:15672 |
| Jaeger | http://localhost:16686 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

Or run services individually from Visual Studio (`e-learning app.sln`) / `dotnet run`.

### 4. Run the WPF client
Set `BaseUrl` in `Services/ApiService.cs` to your gateway (e.g. `http://localhost:7000/api`) and press **F5**.

---

## 🧪 Testing

```bash
dotnet test
```

- Unit and integration tests for Comment, Course, Exam, Identity, Notification and Payment, plus `BuildingBlocks.Tests` — see [`HUONG_DAN_TEST.md`](HUONG_DAN_TEST.md).
- API checks: import `SmartEdu.postman_collection.json` or use `api-test.http`.
- Load test: `k6 run loadtest.js` (Course.API ×3 behind YARP round-robin).
- CI runs build + Docker image validation per changed service ([`.github/workflows/ci-backend.yml`](.github/workflows/ci-backend.yml)).

---

## 📄 Documentation

| Document | Path |
| :--- | :--- |
| Architecture analysis (Vietnamese) | [`architecture_analysis.md`](architecture_analysis.md) |
| Testing guide (Vietnamese) | [`HUONG_DAN_TEST.md`](HUONG_DAN_TEST.md) |
| Observability guide (Vietnamese) | [`HUONG_DAN_OBSERVABILITY.md`](HUONG_DAN_OBSERVABILITY.md) |
| Analysis & design set | [`Documents/final/`](Documents/final) |
| Postman collection | [`SmartEdu.postman_collection.json`](SmartEdu.postman_collection.json) |

---

## ⚠️ Known Limitations

- The client's gateway URL is a constant in `Services/ApiService.cs`.
- Running the full stack locally needs several GB of RAM (≈ 20 containers).
- Payment flows require sandbox merchant accounts.

---

## 👥 Team

<table>
  <tr>
    <td align="center"><a href="https://github.com/nha-blip"><img src="https://github.com/nha-blip.png" width="90" alt="Võ Tấn Nhã" /><br /><b>Võ Tấn Nhã</b></a><br /><sub>Developer</sub></td>
    <td align="center"><a href="https://github.com/miyxotkem"><img src="https://github.com/miyxotkem.png" width="90" alt="Hồ Thịnh Phát" /><br /><b>Hồ Thịnh Phát</b></a><br /><sub>Developer</sub></td>
    <td align="center"><a href="https://github.com/PeterBrr"><img src="https://github.com/PeterBrr.png" width="90" alt="Đinh Quang Nhật" /><br /><b>Đinh Quang Nhật</b></a><br /><sub>Developer</sub></td>
    <td align="center"><a href="https://github.com/innguyen"><img src="https://github.com/innguyen.png" width="90" alt="Bùi Trần Trọng Nguyên" /><br /><b>Bùi Trần Trọng Nguyên</b></a><br /><sub>Developer</sub></td>
  </tr>
</table>

---

## 🙏 Acknowledgements

- The SE361 lecturers at the Faculty of Software Engineering, UIT.

---

## 📜 License

This is an academic project developed for **SE361** at UIT. No open-source license has been granted: all rights reserved by the authors. Please contact the team before reusing the code.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:11998e,100:38ef7d&height=100&section=footer" width="100%" alt="footer" />
</p>
