<p align="center">
  <a href="https://mirrorworld-project-showcase.netlify.app/">
    <img src="frontend/public/favicon.svg" alt="MIRRORWORLD logo" width="104" height="104">
  </a>
</p>

<h1 align="center">MIRRORWORLD</h1>

<p align="center"><strong>A campus digital twin for disruption-aware scheduling and recovery.</strong></p>

<p align="center">
  Model a campus. Explore what changes when disruption hits. Compare recovery plans with evidence.
</p>

<p align="center">
  <a href="https://mirrorworld-project-showcase.netlify.app/"><img alt="Live demo" src="https://img.shields.io/badge/Live%20demo-Open-00AD9F?logo=netlify&logoColor=white"></a>
  <a href="https://mirrorworld.onrender.com/api/health"><img alt="API health endpoint" src="https://img.shields.io/badge/API-health%20check-009688?logo=fastapi&logoColor=white"></a>
  <img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white">
  <img alt="Vite 8" src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white">
  <img alt="OR--Tools CP--SAT" src="https://img.shields.io/badge/Solver-OR--Tools%20CP--SAT-4285F4">
</p>

<p align="center">BCS ICT Fest 2026 · Project Showcase</p>

---

## Live demo

| What | Link |
| --- | --- |
| Web app | [mirrorworld-project-showcase.netlify.app](https://mirrorworld-project-showcase.netlify.app/) |
| API | [mirrorworld.onrender.com](https://mirrorworld.onrender.com/) |
| Health check | [/api/health](https://mirrorworld.onrender.com/api/health) |
| Interactive API docs | [/docs](https://mirrorworld.onrender.com/docs) |
| Source code | [GitHub repository](https://github.com/arifinrupom22/MIRRORWORLD) |

## What is MIRRORWORLD?

MIRRORWORLD models a university campus and its timetable so planners can explore the effects of a disruption before changing a schedule. Close a room or building, lose an instructor, or increase enrolment; the application recalculates the impact and searches for feasible recovery plans.

The workflow is:

**MODEL → DETECT → SIMULATE → OPTIMIZE → COMPARE**

The demo uses a disclosed synthetic campus dataset. Results are derived from the stored model and are not presented as real university data.

## SDG contribution

The BCS ICT Fest Project Showcase asks projects to explain the problem they address, how they work, and their contribution to one or more SDGs. MIRRORWORLD's strongest alignment is **SDG 9 — Industry, Innovation and Infrastructure**, with **SDG 4 — Quality Education** as a related outcome. These are contribution pathways for a working prototype, not claims of measured institutional impact.

| Alignment | Project connection | What the demo can show |
| --- | --- | --- |
| **Primary — SDG 9, Target 9.1** | The target concerns resilient infrastructure. MIRRORWORLD models campus rooms, buildings and timetable dependencies, then tests disruptions and searches for audited recovery plans using existing campus resources. This is operational resilience planning; it does not build or retrofit physical infrastructure. | Displaced sessions, remaining hard-constraint issues, solver status, feasibility audit and resource utilisation. |
| **Related — SDG 4, Target 4.3** | The target concerns equal access to quality technical, vocational and tertiary education. Recovering teaching sessions after a disruption may support continuity of university education, but this project does not measure affordability, equitable access or learning outcomes. | Sessions affected by a disruption and sessions returned to a feasible schedule. |
| **Exploratory — SDG 12, Target 12.2** | The optimizer includes an energy objective, but energy is estimated from room ratings and scheduled hours. It is not metered consumption and the demo has no verified energy-savings result. | Modelled energy comparisons only; use them as planning estimates, not proof of resource savings. |

The campus dataset is synthetic, so these measures demonstrate the application’s method rather than real-world outcomes. See the official [BCS ICT Fest Project Showcase brief](https://www.bcsictfest.com/modules/project-showcasing), [UN SDG 9](https://sdgs.un.org/goals/goal9), [UN SDG 4](https://sdgs.un.org/goals/goal4) and [UN SDG 12](https://sdgs.un.org/goals/goal12) for the showcase requirements and target definitions.

## Explore the workspace

| Workspace | What you can do |
| --- | --- |
| **Operations overview** | Review campus health, alerts, recommendations and key metrics. |
| **Digital campus** | Explore the campus map, room activity and timetable-derived movement. |
| **Simulation studio** | Define a disruption and see which sessions and resources are affected. |
| **Schedule optimizer** | Generate and audit recovery plans with Google OR-Tools CP-SAT. |
| **Scenario comparison** | Compare plans across feasibility, capacity, energy and movement measures. |
| **Dependency explorer** | Trace relationships between campus resources and affected sessions. |
| **Mirror AI** | Ask grounded questions about campus data and explore what-if proposals. |
| **Campus model** | Inspect the buildings, rooms, instructors, cohorts and baseline timetable. |
| **Run history** | Review saved scenarios and the audit trail. |
| **Method & evidence** | Read the method, diagnostics, assumptions and known limits. |

## How recovery works

The optimizer searches for a valid timetable while respecting hard constraints:

- Room and instructor availability
- Room capacity and laboratory or equipment fit
- Room, instructor and cohort collision prevention
- Operating hours and campus policy

Plans can also account for soft objectives such as energy use, active-room use and student movement. An independent audit checks each proposed plan, and the interface reports the solver status instead of presenting an unverified result as optimal.

## Technology

- **Frontend:** React 19, TypeScript, Vite 8, Tailwind CSS, React Query and Zustand
- **Backend:** Python, FastAPI, SQLAlchemy and SQLite (with a PostgreSQL-compatible schema)
- **Optimization:** Google OR-Tools CP-SAT
- **Deployment:** Netlify frontend and Render API
- **Optional AI:** Google AI Studio; the deterministic mode works without an API key

## Run locally

### Requirements

- Python 3.11 or newer
- Node.js `^20.19.0` or `>=22.12.0` (required by Vite 8)
- npm

### 1. Start the backend

From the repository root, create a virtual environment and install the backend packages:

```bash
cd backend
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\python -m pip install -r requirements.txt
.\.venv\Scripts\python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

macOS / Linux:

```bash
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

On first start, the API creates the local database, seeds the synthetic campus and loads demo scenarios. API docs are available at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

### 2. Start the frontend

In a second terminal, from the repository root:

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). The local Vite configuration points API requests to `http://127.0.0.1:8000` by default.

### Production build

```bash
cd frontend
npm run build
```

The command type-checks the frontend and writes the production bundle to `frontend/dist`.

## Configuration

All environment variables are optional for local development. Without an AI key, Mirror AI uses the deterministic rule engine.

| Variable | Used by | Purpose |
| --- | --- | --- |
| `VITE_API_BASE` | Frontend build | API origin when frontend and backend are hosted separately. Netlify sets this to the Render API URL. |
| `MIRRORWORLD_DATABASE_URL` | Backend | SQLAlchemy database URL; defaults to the local SQLite database. |
| `MIRROR_AI_PROVIDER` | Backend | AI provider adapter; currently `google`. |
| `MIRROR_AI_API_KEY` | Backend | Optional Google AI Studio key. Keep it on the backend; never put it in frontend variables. |
| `MIRROR_AI_MODEL` | Backend | Primary model; the example configuration uses `gemma-4-26b-a4b-it`. |
| `MIRROR_AI_FALLBACK_MODEL` | Backend | Optional fallback model. |
| `MIRROR_AI_TIMEOUT` / `MIRROR_AI_MAX_RETRIES` | Backend | Provider request timeout and retry count. |

To configure the backend locally, copy `backend/.env.example` to `backend/.env` and edit the values there. Real environment variables take precedence over `.env` values.

## Checks

Backend tests:

```bash
cd backend
.venv/bin/python -m pytest tests -q
```

On Windows PowerShell, use:

```powershell
cd backend
.\.venv\Scripts\python -m pytest tests -q
```

Frontend checks:

```bash
cd frontend
npm run build
npm run lint
```

## Project structure

```text
backend/
  app/             API routes, campus model, simulation, optimizer and AI
  tests/           Backend tests
frontend/
  src/pages/       Application workspaces
  src/components/  Shared UI, navigation, charts and campus visualization
  src/lib/          API client, query hooks and utilities
New Design/        Current interface concepts
Old Design/        Archived interface concepts
netlify.toml       Netlify build, API environment and SPA routing
DEPLOYMENT.md      Render and Netlify deployment guide
```

## Data and limitations

- The included campus is synthetic; do not treat it as institutional data.
- Energy is estimated from room ratings and scheduled hours, not measured from meters.
- Movement estimates are timetable-derived; they do not track people in corridors.
- The 3D campus is schematic and is not a surveyed architectural model.
- The app is a single-operator showcase and does not provide authentication or multi-user access control.
- Mirror AI uses the application’s own campus data and services. AI-generated responses are not an independent authority; proposals require confirmation before they are applied.

For deployment setup, environment variables, health checks and troubleshooting, see [DEPLOYMENT.md](DEPLOYMENT.md).
