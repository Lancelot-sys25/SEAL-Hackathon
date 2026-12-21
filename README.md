<div align="center">

# 🏆 SEAL Hackathon Platform

### *Software Engineering hackAthon pLatform — from registration to ranking, one connected system.*

An end-to-end full-stack platform for orchestrating university-scale hackathons: multi-round event management, team matchmaking & chat, document submissions, conflict-of-interest-aware judging, statistical inter-rater reliability (**Krippendorff's α** & **ICC**), live leaderboards, and full audit analytics.

<br/>

[![Next.js](https://img.shields.io/badge/Next.js-16.2-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![TanStack Query](https://img.shields.io/badge/TanStack_Query-5-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)](https://tanstack.com/query)
[![Ant Design](https://img.shields.io/badge/Ant_Design-6-0170FE?style=for-the-badge&logo=antdesign&logoColor=white)](https://ant.design/)

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://supabase.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](./seal-hackathon-be/Dockerfile)
[![Render](https://img.shields.io/badge/Render-Blueprint-46E3B7?style=for-the-badge&logo=render&logoColor=black)](./render.yaml)
[![Swagger](https://img.shields.io/badge/OpenAPI-Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)](https://swagger.io/)

<br/>

[✨ Highlights](#-key-highlights) · [📸 Showcase](#-visual-showcase) · [🏗 Architecture](#-system-architecture) · [🛠 Tech Stack](#-tech-stack) · [📡 API Overview](#-api-overview) · [🚀 Quick Start](#-getting-started) · [☁️ Deployment](#%EF%B8%8F-deployment)

<br/>

<img src="./Screen-shot-fe/%E1%BA%A3nh-fe1.png" alt="SEAL Hackathon Dashboard Overview" width="95%" />

</div>

---

## 📊 At a Glance

<div align="center">

| Metric | Scale | Details |
| :---: | :---: | :--- |
| **REST API Controllers** | `28` | Modular ASP.NET Core 8 endpoints across Auth, Events, Teams, Judging, Analytics & Admin |
| **Domain Models** | `29` | Relational PostgreSQL schema backed by **55** EF Core migrations |
| **Frontend Routes** | `35+` | Dedicated portals for **Participants**, **Judges**, **Mentors**, and **Admins** |
| **Reliability Engine** | `α + ICC` | Built-in **Krippendorff's Alpha**, **ICC** inter-rater analytics & **Conflict-of-Interest** guards |
| **Deploy Ready** | `Docker + IaC` | Containerized API + `render.yaml` Blueprint (`/health` probe) + Vercel-ready Next.js frontend |

</div>

---

## 🎯 Overview

Running a large software engineering hackathon involves dozens of moving parts that typically fall apart across spreadsheets, forms, and chat threads. **SEAL** unifies the entire competition lifecycle into a single, auditable platform:

> **Register → Form Teams & Matchmake → Submit Projects → Assign Judges (COI-Checked) → Score & Lock → Analyze Consistency → Rank & Award**

- **Organizers & Admins** configure multi-round events, tracks, weighted criteria templates, round staff, and promotion rules — with full audit logging and analytics.
- **Participants** form teams, discover teammates via matchmaking, collaborate through built-in team chat, upload documents, and track submissions & results.
- **Mentors** review assigned teams, preview submissions/documents, and guide teams through dedicated mentor views.
- **Judges** score submissions against weighted rubrics, provide feedback, lock scores, and rely on automatic ranking and inter-rater reliability checks.

---

## 📸 Visual Showcase

<table>
  <tr>
    <td width="50%" align="center">
      <b>🔐 Authentication Portal</b><br/><br/>
      <img src="./Screen-shot-fe/%E1%BA%A3nh-fe.png" alt="SEAL Hackathon Sign In Screen" width="100%" /><br/>
      <sub>Split-screen dark-mode sign-in supporting Email/Password, Google OAuth & password recovery</sub>
    </td>
    <td width="50%" align="center">
      <b>🧭 Interactive Swagger / OpenAPI</b><br/><br/>
      <img src="./Screen-shot-be/%E1%BA%A3nh-be.png" alt="SEAL Hackathon Swagger API Docs" width="100%" /><br/>
      <sub>28 REST API controller groups documented with JWT authentication & live testing</sub>
    </td>
  </tr>
</table>

---

## ✨ Key Highlights

<table>
<tr>
<td width="50%" valign="top">

### 🎪 Event, Round & Track Engine
- Multi-round events with independent deadlines & promotion thresholds
- Track, category, prize, and round-staff management
- Lifecycle controls: *Draft → Publish → Close Registration → Judging → Archive*
- System-wide & per-user notification inbox

### 👥 Teams, Matchmaking & Chat
- Create/join teams, invite/kick members, register for tracks
- Built-in **Matchmaking** to help solo participants find teams
- Dedicated **Team Chat** workspace per team
- **Mentor Portal** for assigned-team supervision and document review

### 📤 Submissions & Document Hub
- Submit repository, live demo, and report/presentation links
- Document upload with strict server-side **File Validation** (`UploadedFileValidator`)
- Pre-deadline editing and full submission history

</td>
<td width="50%" valign="top">

### ⚖️ Research-Grade Judging & Integrity
- Reusable **Criteria Templates** with weighted scoring rubrics
- **Conflict-of-Interest (COI) Detection** (`ConflictOfInterest`) before/during judge assignment
- **Krippendorff's Alpha (`KrippendorffAlpha`) & ICC** inter-rater consistency analysis
- Score locking, judge feedback, **Judge Kick Requests**, automatic rankings & anonymized CSV export

### 🛡️ Production-Ready Security
- **JWT Bearer** + secure Cookie auth (`SameSite=None` for cross-origin deploys)
- **Google OAuth 2.0** (`Google.Apis.Auth`) & **BCrypt** password hashing
- Custom **CSRF Origin Validation Middleware** (`CsrfOriginValidationMiddleware`)
- Endpoint **Rate Limiting Policies** (`RateLimitPolicies`) & EF Core **Data Protection** key persistence
- Comprehensive **Admin Audit Logs** for sensitive actions

</td>
</tr>
</table>

---

## 🏗 System Architecture

```mermaid
flowchart LR
    subgraph Client["🖥️ Frontend — Next.js 16 (App Router)"]
        direction TB
        PORTALS["Role Portals<br/>/auth · /dashboard · /mentor · /admin"]
        STATE["TanStack React Query 5<br/>Ant Design 6 · Framer Motion · Recharts"]
        PORTALS --> STATE
    end

    subgraph API["⚙️ Backend — ASP.NET Core 8 Web API"]
        direction TB
        MW["Security Pipeline<br/>JWT · Google OAuth · CSRF Origin · Rate Limiter"]
        CTRL["28 REST Controllers<br/>Swagger / OpenAPI · /health"]
        SVC["27+ Domain Services<br/>COI Guard · Krippendorff's α · Ranking · Audit"]
        REPO["Repositories & EF Core 8<br/>AutoMapper · FluentValidation"]
        MW --> CTRL --> SVC --> REPO
    end

    subgraph Infra["🗄️ Data & External Services"]
        direction TB
        DB[("PostgreSQL (Supabase)<br/>55 EF Core Migrations")]
        OAUTH["Google OAuth 2.0"]
        SMTP["SMTP Transactional Email"]
    end

    STATE -- "HTTPS REST / JSON" --> MW
    REPO -- "Npgsql (Pooler)" --> DB
    MW -.-> OAUTH
    SVC -.-> SMTP
```

The backend enforces a clean **Controller → Service (`ServiceResult<T>`) → Repository** architecture with DTOs, AutoMapper, and FluentValidation — keeping domain rules (scoring weights, COI checks, promotion thresholds, audit trails) completely decoupled from HTTP transport and persistence.

---

## 🛠 Tech Stack

| Layer | Technologies & Libraries |
| :--- | :--- |
| **Frontend** | Next.js `16.2` (App Router) · React `19.2` · TypeScript `5` · TanStack React Query `5` · Ant Design `6` · Framer Motion `12` · Recharts `3` · Lucide React · Day.js |
| **Backend** | ASP.NET Core `8.0` · Entity Framework Core `8` · ASP.NET Core Identity · AutoMapper · FluentValidation · Swashbuckle (Swagger/OpenAPI) |
| **Database** | PostgreSQL (Supabase) via Npgsql `8` · SQLite / InMemory providers for lightweight testing |
| **Security & Auth** | JWT Bearer · Google OAuth (`Google.Apis.Auth`) · BCrypt.Net · CSRF Origin Validation Middleware · Rate Limiting · EF Core Data Protection |
| **DevOps & Hosting** | Docker (multi-stage .NET 8 build) · Render Blueprint (`render.yaml`) · Vercel (Frontend) · GitHub |

---

## 📁 Project Structure

```text
SEAL-Hackathon/
├── seal-hackathon-fe/                 # Next.js 16 + React 19 Frontend
│   ├── src/
│   │   ├── app/
│   │   │   ├── auth/                  # Login, Register, Forgot Password
│   │   │   ├── dashboard/             # Participant & Judge workspace (18+ modules)
│   │   │   ├── mentor/                # Mentor team & document review portal
│   │   │   └── admin/                 # Full organizer console (15+ modules)
│   │   ├── components/                # Reusable UI & feature components
│   │   └── lib/                       # API clients, query hooks & utilities
│   ├── public/                        # Static assets & illustrations
│   ├── .env.example                   # Frontend environment template
│   └── package.json
│
├── seal-hackathon-be/                 # ASP.NET Core 8 Web API
│   ├── Controllers/                   # 28 REST API controllers
│   ├── Services/                      # Domain services, COI guard, Krippendorff's α, rate limits
│   ├── Repositories/                  # EF Core data access layer
│   ├── Models/ & DTOs/                # 29 domain entities & request/response contracts
│   ├── Middleware/                    # CsrfOriginValidationMiddleware
│   ├── Migrations/                    # 55 EF Core schema migrations
│   ├── Dockerfile                     # Production container image
│   ├── .env.example                   # Backend environment template
│   └── SEAL.NET.csproj
│
├── Screen-shot-fe/                    # Frontend UI screenshots
├── Screen-shot-be/                    # Backend Swagger screenshots
└── render.yaml                        # Render Blueprint (IaC) with /health check
```

---

## 📡 API Overview

All **28 REST controllers** are exposed under `/api/*` and auto-documented via Swagger at `https://localhost:7266/swagger` (plus a `/health` probe endpoint for production monitoring).

| Domain | Controllers |
| :--- | :--- |
| **🔐 Auth & Users** | `AuthController`, `AdminUsersController`, `NotificationsController` |
| **🎪 Events & Structure** | `EventsController`, `RoundsController`, `AdminRoundsController`, `AdminRoundStaffController`, `TracksController`, `CategoriesController`, `PrizesController` |
| **👥 Teams & Collaboration** | `TeamsController`, `AdminTeamsController`, `MatchmakingController`, `TeamChatController`, `MentorController`, `AdminMentorsController` |
| **📤 Submissions & Files** | `SubmissionsController`, `DocumentsController` |
| **⚖️ Judging & Ranking** | `CriteriaController`, `CriteriaTemplatesController`, `JudgeAssignmentsController`, `JudgeDashboardController`, `JudgeKickRequestsController`, `ScoresController`, `RankingController` |
| **📊 Analytics & Governance** | `AnalyticsController`, `AdminAnalyticsController`, `AdminAuditLogsController` |

---

## 👤 Roles & Portals

| Role | Portal Route | Key Capabilities |
| :--- | :--- | :--- |
| **🛡️ Admin** | `/admin/*` | Manage events, rounds, tracks, criteria templates, round staff, judges, mentors, prizes, system notifications, analytics & audit logs |
| **⚖️ Judge** | `/dashboard/judging/*` | View assigned submissions, score against weighted criteria, add feedback, lock scores, submit kick requests |
| **🧭 Mentor** | `/mentor/*` | Monitor assigned teams, review team submissions and shared documents |
| **👨‍💻 Participant / Team** | `/dashboard/*` | Register for events, create/join teams, use matchmaking & team chat, upload documents, submit projects, view rankings |
| **👋 Guest** | `/auth/*` | Browse public events and create an account via email or Google OAuth |

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** `20+` and `npm`
- **.NET SDK** `8.0+`
- **PostgreSQL** `15+` (or a free [Supabase](https://supabase.com/) database)

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Lancelot-sys25/SEAL-Hackathon.git
cd SEAL-Hackathon
```

### 2️⃣ Configure & Run the Backend (`seal-hackathon-be`)

```bash
cd seal-hackathon-be

# Copy environment template and fill in your credentials
cp .env.example .env

# Restore packages & apply EF Core migrations
dotnet restore
dotnet ef database update

# Start the API server (default: https://localhost:7266)
dotnet run
```

> 📖 Once running, open **`https://localhost:7266/swagger`** for interactive API docs and **`https://localhost:7266/health`** to verify service health.

### 3️⃣ Configure & Run the Frontend (`seal-hackathon-fe`)

```bash
cd seal-hackathon-fe

# Copy environment template
cp .env.example .env.local

# Set NEXT_PUBLIC_API_BASE_URL=https://localhost:7266/api in .env.local

# Install dependencies & start dev server
npm install
npm run dev
```

> 🎉 Open **[http://localhost:3000](http://localhost:3000)** in your browser.

---

## 🔧 Environment Configuration

> [!WARNING]
> **Never commit real secrets.** Use `.env` / `.env.local`, `.NET User Secrets`, or your cloud provider's secret manager for database credentials, JWT keys, OAuth client IDs, and SMTP passwords.

<details>
<summary><b>⚙️ Backend Environment Variables (<code>seal-hackathon-be/.env.example</code>)</b></summary>

| Variable | Required | Description |
| :--- | :---: | :--- |
| `ASPNETCORE_ENVIRONMENT` | Yes | `Development` or `Production` |
| `DATABASE_URL` | Yes | PostgreSQL / Supabase connection string (prefer transaction pooler port `6543` in prod) |
| `Jwt__Key` | Yes | Cryptographic signing secret (`≥ 32` characters) |
| `Jwt__Issuer` / `Jwt__Audience` | Yes | Defaults: `SEAL.API` / `SEAL.API.Users` |
| `Jwt__ExpireDays` | No | Token lifetime in days (default: `7`) |
| `Auth__CookieSameSite` | Prod | Set `None` when frontend and backend are on different domains |
| `Cors__AllowedOrigins__0` | Yes | Allowed frontend origin (e.g. `https://your-app.vercel.app`) |
| `AdminBootstrap__Enabled` | No | Set `false` in production after initial admin setup |
| `Email__Smtp__*` | Optional | SMTP host, port (`587`), SSL, username, password, sender info |

</details>

<details>
<summary><b>🎨 Frontend Environment Variables (<code>seal-hackathon-fe/.env.example</code>)</b></summary>

| Variable | Required | Description |
| :--- | :---: | :--- |
| `NEXT_PUBLIC_API_BASE_URL` | Yes | Backend API base URL (e.g. `https://your-service.onrender.com/api`) |
| `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | Optional | Google OAuth 2.0 Client ID for Google sign-in |

</details>

---

## ☁️ Deployment

### 🐳 Run Backend with Docker

```bash
cd seal-hackathon-be
docker build -t seal-hackathon-be .
docker run -p 8080:8080 --env-file .env seal-hackathon-be
```

### 🚀 One-Click Cloud Stack (Render + Vercel + Supabase)

1. **Database:** Provision a PostgreSQL instance on **Supabase** and copy its connection string.
2. **Backend (Render):** Connect this repository on [Render](https://render.com/) — it will automatically detect [`render.yaml`](./render.yaml), build the Docker image in `seal-hackathon-be/`, and monitor `/health`. Fill in the `sync: false` secrets (`DATABASE_URL`, `Jwt__Key`, `Cors__AllowedOrigins__0`, SMTP).
3. **Frontend (Vercel):** Import `seal-hackathon-fe/` into [Vercel](https://vercel.com/), set `NEXT_PUBLIC_API_BASE_URL` to your Render API URL, and deploy.

---

## 🗂 Feature Specification Matrix

<details>
<summary><b>📋 Click to expand all 12 functional modules & requirement codes</b></summary>

### 1. Authentication & User Profile
| Code | Description | Actor |
| :--- | :--- | :--- |
| `FE-AUTH-01` | Register a new account with email and password | Guest |
| `FE-AUTH-02` | Login and logout (Email/Password & Google OAuth) | User, Admin |
| `FE-AUTH-03` | Reset password via email | Guest, User |
| `FE-AUTH-04` | View & update profile, account & notification settings | User, Admin |

### 2. Dashboard & Notifications
| Code | Description | Actor |
| :--- | :--- | :--- |
| `FE-DASH-01` | Dashboard overview with live KPIs & quick actions | User, Admin, Judge, Mentor |
| `FE-DASH-03` | Per-user notification inbox | User, Judge, Mentor, Admin |
| `FE-DASH-04` | System-wide announcements & broadcasts | Admin |
| `FE-DASH-05` | Theme & language preferences | User |

### 3. Document Management & Cloud Storage
| Code | Description | Actor |
| :--- | :--- | :--- |
| `FE-DOC-01..07` | Upload, filter/search, inspect, edit metadata, delete, download & share documents | User, Judge, Mentor, Admin |
| `FE-CLD-01..03` | Cloud upload with progress indicator & pre-submission preview | System, User, Judge, Mentor |

### 4. Event, Round & Track Management
| Code | Description | Actor |
| :--- | :--- | :--- |
| `FE-EVT-01..07` | Create/manage events, multi-round setup, promotion rules, judge assignment & deadlines | Admin |
| `FE-TRC-01..03` | Create tracks, assign mentors to tracks & manage categories | Admin |

### 5. Teams, Matchmaking & Mentorship
| Code | Description | Actor |
| :--- | :--- | :--- |
| `FE-TEA-01..07` | Create/manage teams, invite/kick/leave members, track registration, matchmaking, team chat & mentor review | User, Leader, Member, Mentor |

### 6. Submissions
| Code | Description | Actor |
| :--- | :--- | :--- |
| `FE-SUB-01..05` | Submit repo/demo/report links, pre-deadline updates & full submission history | Team Leader, Judge |

### 7. Judging, Scoring & Integrity Analytics
| Code | Description | Actor |
| :--- | :--- | :--- |
| `FE-JSRC-01..07` | Weighted criterion scoring, COI checks, feedback, score locking, ranking, disqualifications & audit trails | Judge, System, Admin |
| `FE-RSA-01..02` | Inter-rater consistency analysis (**ICC** & **Krippendorff's α**) and anonymized CSV export | Judge, Admin |

### 8. Prizes, Announcements & AI Assistance
| Code | Description | Actor |
| :--- | :--- | :--- |
| `FE-PRAN-01..04` | Award management, official results publishing, ranking export & notifications | Admin, System |
| `FE-AI-01..04` | Competition guidance, rules Q&A, prize info & team/mentor discovery | System |

</details>

---

## 👨‍💻 Contributors

Built by the **SEAL** team as a capstone **SWP391 — Software Engineering Project**:

- **Nguyen Hoang Phuc** ([@Lancelot-sys25](https://github.com/Lancelot-sys25))
- **Hoang Bao Phuc** ([@hbphucc](https://github.com/hbphucc))
- **Pham Duy Khanh** ([@RyanPham02](https://github.com/RyanPham02))
- **Huu Phuoc** ([@HuuPhuoc-NH](https://github.com/HuuPhuoc-NH))

---

<div align="center">

*Innovate. Code. Create. The Future.* ⚡

</div>
