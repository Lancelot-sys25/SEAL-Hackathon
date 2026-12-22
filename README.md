<div align="center">

# 🏆 SEAL Hackathon Platform

### *Software Engineering hackAthon pLatform — from registration to final ranking, one connected system.*

An end-to-end full-stack platform for orchestrating university-scale hackathons: multi-round events, team matchmaking & chat, submissions, conflict-of-interest-aware judging, statistical inter-rater reliability (**ICC** & **Krippendorff's α**), live leaderboards, structured observability, and automated CI/security verification.

<br/>

[![CI](https://github.com/Lancelot-sys25/SEAL-Hackathon/actions/workflows/ci.yml/badge.svg)](https://github.com/Lancelot-sys25/SEAL-Hackathon/actions/workflows/ci.yml)
[![Security](https://github.com/Lancelot-sys25/SEAL-Hackathon/actions/workflows/security.yml/badge.svg)](https://github.com/Lancelot-sys25/SEAL-Hackathon/actions/workflows/security.yml)

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![TanStack Query](https://img.shields.io/badge/TanStack_Query-5-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)](https://tanstack.com/query)
[![Ant Design](https://img.shields.io/badge/Ant_Design-6-0170FE?style=for-the-badge&logo=antdesign&logoColor=white)](https://ant.design/)

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Vitest](https://img.shields.io/badge/Vitest-42_Tests-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)](https://vitest.dev/)
[![Docker](https://img.shields.io/badge/Docker-Testcontainers-2496ED?style=for-the-badge&logo=docker&logoColor=white)](./seal-hackathon-be/Dockerfile)
[![Render](https://img.shields.io/badge/Render-Blueprint-46E3B7?style=for-the-badge&logo=render&logoColor=black)](./render.yaml)

<br/>

[✨ What It Does](#-what-it-does) · [📸 Screenshots](#-screenshots) · [🏗 Architecture](#-architecture) · [🧪 Testing & CI](#-testing--ci) · [🚀 Quick Start](#-run-it-locally) · [⚙️ Settings](#%EF%B8%8F-settings) · [📘 Design Notes](docs/DESIGN.md)

</div>

---

## 📊 At a Glance

| Dimension | Details |
| :--- | :--- |
| **Backend API** | **28** ASP.NET Core 8 REST controllers · **29** domain models · **55** EF Core migrations · unified `{ code, message, details?, traceId? }` error contract |
| **Frontend App** | Next.js 16 (App Router) · React 19 · **35+** role-scoped routes (`/auth`, `/dashboard`, `/mentor`, `/admin`) |
| **Judging Integrity** | Weighted criteria templates · score locking · **Conflict-of-Interest** guard (blocks mentors from scoring own teams) · **ICC** & **Krippendorff's α** |
| **Reliability & Ops** | Serializable transactions for team creation/membership · per-request `X-Request-Id` & JSON logs · Prometheus `/metrics` · non-root Docker container |
| **Automated QA** | Backend unit + integration tests against real PostgreSQL (**Testcontainers**) · **42** frontend tests (**Vitest**) · CI vulnerability & secret-history scans |

---

## ✨ What It Does

Organisers create an event with rounds, criteria, and prizes. Students form teams and submit their work. Judges score submissions against weighted criteria, and the system ranks teams, checks inter-rater consistency, and decides who advances.

| Area | Capabilities |
| :--- | :--- |
| **🔐 Accounts & Auth** | Email or Google OAuth sign-in, `HttpOnly` cookie sessions, password reset by emailed code, roles for **Admin**, **Judge**, **Mentor**, and **Member** |
| **🎪 Events & Rounds** | Multi-round setup, tracks, deadlines, pass thresholds, prizes; lifecycle `draft → published → ongoing → completed` |
| **👥 Teams & Matchmaking** | Teams of 3–5 members (race-safe serializable transactions), invitations, join requests, team chat, and profile-based teammate suggestions (role, languages, school — without exposing emails) |
| **📤 Submissions & Docs** | Repository, demo, and slide links editable until deadline; server-validated document uploads |
| **⚖️ Judging & Integrity** | Weighted criteria, draft & locked scores, practice rounds, judge kick requests, and conflict-of-interest blocking |
| **🏆 Results & Rankings** | Track-level rankings, automatic advancement & elimination, anonymized CSV export |
| **📈 Statistical Analysis** | Inter-rater reliability metrics: **Intraclass Correlation (ICC)** and **Krippendorff's alpha (α)** |
| **🛡️ Administration & Ops** | User & team approval, server-side paginated audit logs/notifications/users, announcements, request tracing & `/metrics` |

> *Note: The built-in "SEAL Help" chat answers from fixed keywords — it is a lightweight helper, not an AI model.*

---

## 📸 Screenshots

*All names and results shown below come from the built-in sample data seeder (`DemoData:Enabled`).*

<table>
  <tr>
    <td width="50%" align="center">
      <b>🏆 Rankings & Results</b><br/><br/>
      <img src="docs/images/rankings.jpg" alt="Ranking table with scores, prizes and elimination reasons" width="100%" /><br/>
      <sub>Track rankings with weighted scores, prizes, advancement & elimination status</sub>
    </td>
    <td width="50%" align="center">
      <b>🤝 Teammate Matchmaking</b><br/><br/>
      <img src="docs/images/matchmaking.jpg" alt="Suggested teammates with the reason for each" width="100%" /><br/>
      <sub>Profile-driven teammate suggestions by role, languages & school</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>⚖️ Weighted Judging Form</b><br/><br/>
      <img src="docs/images/scoring.jpg" alt="Scoring form with weighted criteria" width="100%" /><br/>
      <sub>Criterion-by-criterion scoring with weights, live totals & score locking</sub>
    </td>
    <td width="50%" align="center">
      <b>🛡️ User Administration</b><br/><br/>
      <img src="docs/images/users.jpg" alt="User list with roles and approval status" width="100%" /><br/>
      <sub>Server-side paginated user management with roles & approval workflows</sub>
    </td>
  </tr>
</table>

<details>
<summary><b>🖼️ More screenshots (Dashboard Overview, Sign-In & Swagger API)</b></summary>
<br/>

<table>
  <tr>
    <td width="50%" align="center">
      <b>📊 Dashboard Overview</b><br/><br/>
      <img src="Screen-shot-fe/%E1%BA%A3nh-fe1.png" alt="SEAL Hackathon Dashboard Overview" width="100%" />
    </td>
    <td width="50%" align="center">
      <b>🔐 Sign-In Portal</b><br/><br/>
      <img src="Screen-shot-fe/%E1%BA%A3nh-fe.png" alt="SEAL Hackathon Sign-In Screen" width="100%" />
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <b>🧭 Swagger / OpenAPI Documentation</b><br/><br/>
      <img src="Screen-shot-be/%E1%BA%A3nh-be.png" alt="SEAL Hackathon Swagger API" width="75%" />
    </td>
  </tr>
</table>

</details>

---

## 🏗 Architecture

```mermaid
flowchart LR
    subgraph Client["🖥️ Next.js 16 Frontend"]
        UI["React 19 · App Router<br/>TanStack Query 5 · Ant Design 6"]
    end

    subgraph API["⚙️ ASP.NET Core 8 Web API"]
        direction TB
        MW["Middleware Pipeline<br/>Request ID & JSON Logs · CSRF Origin · Rate Limiter · JWT Cookie"]
        CTRL["28 REST Controllers<br/>Unified ApiError · PagedResult · /health · /metrics"]
        SVC["Domain Services<br/>COI Guard · Krippendorff's α · Serializable Tx · DemoSeeder"]
        MW --> CTRL --> SVC
    end

    subgraph Infra["🗄️ Data & External Services"]
        DB[("PostgreSQL 16<br/>EF Core 8 · 55 Migrations")]
        MAIL["SMTP Email"]
        GOOGLE["Google OAuth 2.0"]
    end

    UI -- "JSON over HTTPS<br/>HttpOnly cookie" --> MW
    SVC --> DB
    SVC --> MAIL
    MW --> GOOGLE
```

> 📘 Read **[docs/DESIGN.md](docs/DESIGN.md)** for deep dives into the scoring formulas, concurrency guarantees, security model, and known limits.

---

## 🛠 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js `16`, React `19`, TypeScript `5`, Ant Design `6`, TanStack React Query `5`, Framer Motion, Recharts, Lucide React |
| **Backend** | ASP.NET Core `8`, Entity Framework Core `8`, ASP.NET Core Identity, Swashbuckle (Swagger/OpenAPI) |
| **Database** | PostgreSQL `16` (Supabase in production, Docker locally) |
| **Testing** | xUnit + **Testcontainers** (real PostgreSQL), **Vitest** + Testing Library |
| **CI & Security** | GitHub Actions (`ci.yml`, `security.yml`), dependency vulnerability audit, git-history secret scanning |
| **Hosting** | Vercel (Frontend), Render via [`render.yaml`](./render.yaml) (Dockerized Backend), Supabase (Database) |

---

## 🚀 Run It Locally

### Prerequisites
- **Docker** (for PostgreSQL & backend integration tests)
- **.NET 8 SDK**
- **Node.js 22**

### 1. Start PostgreSQL

```bash
docker run -d --name seal-db -e POSTGRES_PASSWORD=local -p 5432:5432 postgres:16-alpine
```

### 2. Run the Backend (`seal-hackathon-be`)

```bash
cd seal-hackathon-be
cp appsettings.Example.json appsettings.json
```

Update `appsettings.json`:
- `ConnectionStrings:DefaultConnection` → `Host=localhost;Database=postgres;Username=postgres;Password=local`
- `Jwt:Key` → any random string of **32+ characters**
- `Cors:AllowedOrigins` → `["http://localhost:3000"]`
- `AdminBootstrap` → set `Enabled: true` with an email and password to create the initial admin account

```bash
dotnet run
```

The API automatically applies migrations and creates tables on startup. Swagger UI is available at **`http://localhost:5050/swagger`**.

### 3. Run the Frontend (`seal-hackathon-fe`)

```bash
cd seal-hackathon-fe
npm ci
echo "NEXT_PUBLIC_API_BASE_URL=http://localhost:5050/api" > .env.local
npm run dev
```

Open **[http://localhost:3000](http://localhost:3000)** in your browser.

### 🎭 Sample Data (Optional)

Set `DemoData:Enabled` to `true` to seed one completed event (with scores, rankings, and prizes) and one event open for registration. All seeded users are fictional (`example.com`). Set `DemoData:Password` as well to sign in as:

| Account | Role |
| :--- | :--- |
| `demo.student1@example.com` | Leader of a winning team |
| `demo.judge1@example.com` | Judge |
| `demo.mentor@example.com` | Mentor |

*Demo data is inserted once; disabling `DemoData:Enabled` later does not delete existing records.*

---

## 🧪 Testing & CI

### Backend Tests (Unit + Real PostgreSQL Integration)
Make sure Docker is running — Testcontainers spins up a fresh PostgreSQL container automatically:

```bash
dotnet test seal-hackathon-be.Tests/SEAL.NET.Tests.csproj
```

### Frontend Tests (42 Vitest + Testing Library Tests)
Covers sign-in & redirects, role-based page access, team creation, scoring, and API error handling:

```bash
cd seal-hackathon-fe
npm test
```

Every pull request automatically runs both test suites, frontend lint & production build, package vulnerability checks, and a secret scan across git history.

---

## ⚙️ Settings

Use environment variables in production, replacing `:` with `__`. **Never commit real secrets.** See [`seal-hackathon-be/.env.example`](seal-hackathon-be/.env.example) and [`seal-hackathon-fe/.env.example`](seal-hackathon-fe/.env.example) for the complete templates.

| Key | Purpose |
| :--- | :--- |
| `ConnectionStrings:DefaultConnection` | PostgreSQL connection string (with Supabase, use the session pooler on port `5432`) |
| `Jwt:Key` | Session signing secret (minimum 32 characters) |
| `Cors:AllowedOrigins` | Frontend origins permitted to call the API |
| `Google:ClientId` | Google OAuth 2.0 client ID |
| `Email:Smtp:*` | SMTP credentials for password-reset codes & notifications |
| `AdminBootstrap:*` | Creates the first admin account on startup (turn off after bootstrap) |
| `Metrics:Token` | Enables the `/metrics` endpoint for Prometheus scraping |
| `DemoData:*` | Controls startup demo data seeding (`Enabled`, `Password`) |

---

## 📁 Project Layout

```text
SEAL-Hackathon/
├── .github/workflows/          # CI (tests, lint, build) & security workflows
├── docs/
│   ├── DESIGN.md               # Scoring rules, concurrency, security & limits
│   └── images/                 # App screenshots (rankings, matchmaking, scoring, users)
├── seal-hackathon-fe/          # Next.js 16 + React 19 frontend & Vitest tests
├── seal-hackathon-be/          # ASP.NET Core 8 Web API
│   ├── Controllers/            # 28 HTTP endpoints
│   ├── Services/               # Business rules, COI guard, Krippendorff's α
│   ├── Middleware/             # RequestLoggingMiddleware, CsrfOriginValidationMiddleware
│   ├── Data/, Migrations/      # DbContext, DemoSeeder, 55 schema migrations
│   └── Dockerfile              # Non-root production container
├── seal-hackathon-be.Tests/    # xUnit unit & Testcontainers integration tests
└── render.yaml                 # Render Blueprint (IaC) with /health check
```

---

## 👨‍💻 Team

Built by the **SEAL** team for **SWP391 — Software Engineering Project**:

- **Nguyen Hoang Phuc** ([@Lancelot-sys25](https://github.com/Lancelot-sys25))
- **Hoang Bao Phuc** ([@hbphucc](https://github.com/hbphucc))
- **Pham Duy Khanh** ([@RyanPham02](https://github.com/RyanPham02))
- **Huu Phuoc** ([@HuuPhuoc-NH](https://github.com/HuuPhuoc-NH))

---

<div align="center">

*Innovate. Code. Create. The Future.* ⚡

</div>
