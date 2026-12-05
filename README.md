# AI URL Shortener

A URL shortening application with an AI-assisted engineering workflow. The application combines everyday link management with a structured process for turning software requirements into tested, reviewable engineering artifacts.

The main design goal is to keep AI-generated work traceable and under human control. Generated code is validated in an isolated environment and retained for review rather than automatically merged or deployed.

## Features

**URL management**

- Create short links with generated or custom aliases, titles, and optional expiration dates.
- Support HTTP 301, 302, and 307 redirects.
- View total clicks and daily analytics; disable, re-enable, or delete links.
- Support safe creation retries through idempotency keys and prevent conflicting updates through version checks.
- Cache redirect lookups and apply rate limiting with Redis, with graceful degradation when Redis is unavailable.

**AI engineering workflow**

- Convert requirements into a normalized problem statement, acceptance criteria, and dependent tasks.
- Support greenfield, brownfield, ambiguous, and custom requirements.
- Generate architecture, risk, implementation, testing, security, documentation, and release artifacts.
- Validate generated candidates in a Docker sandbox and require human approval at key checkpoints.
- Preserve execution attempts, artifacts, audit events, decisions, and recovery checkpoints.
- Recover from temporary failures using bounded retries, deterministic fallback, and checkpoint rollback.

## Quick start

**Prerequisites:** Docker with a running Docker daemon, Docker Compose, and internet access for the initial image and model downloads.

From the project root, run:

```bash
docker compose up --build
```

The API applies database migrations during startup. Ollama downloads `qwen2.5-coder:0.5b` on the first run; the `ollama-pull` service is expected to exit after the download completes.

| Service | Address |
| --- | --- |
| Dashboard | http://localhost:3000 |
| Interactive API documentation | http://localhost:8000/docs |
| Liveness | http://localhost:8000/health/live |
| Readiness | http://localhost:8000/health/ready |
| Prometheus metrics | http://localhost:8000/metrics |

To stop the application:

```bash
docker compose down
```

### Demo access

Open **Choose access role** in the dashboard to sign in with either demo role.

| Role | Demo bearer token | Permissions |
| --- | --- | --- |
| Requester | `ai-url-requester-demo` | Manage links; create, revise, retry, and cancel workflows. |
| Reviewer | `ai-url-reviewer-demo` | Inspect evidence, approve or reject checkpoints, and roll back workflows. |

These are shared local demo credentials, not production authentication. Override `REQUESTER_TOKEN` and `REVIEWER_TOKEN` with distinct secrets for non-demo use.

## Usage

### Create and manage a short link

1. Sign in as Requester and open **Links**.
2. Select **Create link** and enter a destination URL and any optional settings.
3. Open the generated short URL and inspect its click analytics.
4. Disable, re-enable, or delete the link to test its lifecycle.

Links that are disabled, expired, or deleted cannot redirect visitors.

### Run an engineering workflow

1. Sign in as Requester and select **Workflows > New workflow**.
2. Choose a scenario, enter a requirement, and submit it.
3. Open the workflow details to inspect the task graph, artifacts, attempts, and validation evidence.
4. When an approval is required, switch to Reviewer access and review the checkpoint.
5. Approve or reject the checkpoint as appropriate. Ambiguous requirements require clarification before decomposition.
6. After final approval, download the review bundle.

The requester who created a workflow cannot approve it.

## Architecture

```mermaid
flowchart LR
    User[Requester / Reviewer] --> Web[Next.js dashboard]
    Web --> API[FastAPI API]
    API --> Links[Link application]
    Links --> DB[(PostgreSQL)]
    Links --> Redis[(Redis)]
    API --> DB
    Worker[Workflow worker] --> DB
    Worker --> Ollama[Ollama]
    Worker --> Fallback[Deterministic provider]
    Worker --> Sandbox[Docker sandbox]
```

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 16, React 19, TypeScript |
| Backend | Python 3.12+, FastAPI, SQLAlchemy |
| Persistence | PostgreSQL, SQLite for local development, Alembic |
| Cache and rate limiting | Redis |
| AI provider | Ollama with deterministic fallback |
| Execution | Background worker, Docker candidate sandbox |
| Observability | Structured logging, correlation IDs, Prometheus metrics |
| Testing | pytest, Ruff, ESLint |

The backend separates link operations from workflow orchestration. PostgreSQL stores product and workflow state, while the worker claims pending workflows, renews execution leases, and recovers expired claims.

### Workflow execution

```mermaid
flowchart TD
    Intake --> Normalize
    Normalize --> Decompose
    Decompose --> Architecture
    Decompose --> Risk
    Architecture --> Design[Design approval]
    Risk --> Design
    Design --> Implementation
    Implementation --> Tests
    Implementation --> Security
    Tests --> Documentation
    Security --> Documentation
    Documentation --> Release
    Release --> Final[Final approval]
```

Tasks run only after their dependencies are complete. Independent architecture and risk tasks, and later testing and security tasks, can run in parallel.

| Scenario | Workflow behavior |
| --- | --- |
| Greenfield | Uses the standard workflow graph. |
| Brownfield | Adds read-only repository analysis before decomposition. |
| Ambiguous | Adds a clarification approval before decomposition. |

Failures retain their evidence and prevent dependent tasks from advancing. Generated candidates remain review artifacts and are never automatically applied to the host repository.

## API reference

Management and assessment endpoints require an `Authorization: Bearer <token>` header. Public short-link redirects do not require authentication.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/v1/links` | Create a short link |
| GET | `/api/v1/links` | List links |
| GET / PATCH / DELETE | `/api/v1/links/{link_id}` | Read, update, or delete a link |
| GET | `/api/v1/links/{link_id}/analytics` | Retrieve click analytics |
| GET | `/{alias}` | Redirect to the destination |
| GET / POST | `/api/v1/workflows` | List or create workflows |
| GET | `/api/v1/workflows/{run_id}` | Retrieve workflow details |
| GET | `/api/v1/workflows/{run_id}/graph` | Inspect task dependencies |
| POST | `/api/v1/workflows/{run_id}/approvals/{approval_id}/decision` | Submit a review decision |
| GET | `/api/v1/workflows/{run_id}/bundle` | Retrieve the review bundle |
| POST | `/api/v1/assessment/brownfield` | Inspect repository structure and likely impacted files |
| POST | `/api/v1/assessment/artifact-quality` | Evaluate source, tests, documentation, and safety signals |
| GET | `/api/v1/workflows/{run_id}/assessment` | Inspect assessment evidence and release readiness |

The full API schema is available at `/docs`.

### Example: create a short link

```bash
curl -X POST http://localhost:8000/api/v1/links \
  -H 'Authorization: Bearer ai-url-requester-demo' \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: example-link-001' \
  -d '{"target_url":"https://example.com","custom_alias":"example-link","title":"Example","redirect_type":302}'
```

Inspect the redirect:

```bash
curl -i http://localhost:8000/example-link
```

## Design and security decisions

- **Data integrity:** case-insensitive alias uniqueness, idempotent creation, version-based update checks, and soft deletion preserve consistent link state.
- **Destination validation:** HTTP(S) URLs are validated; credential-bearing URLs, recognized local hostnames, and non-global literal IP addresses are rejected. This is not comprehensive DNS-based destination screening.
- **Privacy:** visitor information is reduced rather than retaining raw request data.
- **Human oversight:** separate requester and reviewer roles control workflow approval and recovery actions.
- **Candidate isolation:** generated code runs in a temporary Docker container with networking disabled, a non-root user, a read-only filesystem, dropped capabilities, and resource limits.
- **Recovery:** persisted workflow state, bounded attempts, provider fallback, and checkpoints support controlled recovery rather than silently ignoring failures.

The Compose worker mounts the Docker socket to launch candidate containers. This is a trusted local development setup, not a hardened multi-tenant execution environment. The demo authentication and sandbox infrastructure would require further hardening before public deployment.

## Local development

Docker Compose is recommended for the complete workflow, including the worker and candidate sandbox. For API and frontend development without the full stack, use Python 3.12+ and Node.js (the frontend Dockerfile uses Node.js 24).

### Backend

Run from the project root:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e '.[dev]'
export DATABASE_URL=sqlite+aiosqlite:///./agentic.db
alembic upgrade head
PYTHONPATH=backend uvicorn app.main:app --reload
```

### Frontend

In a separate terminal:

```bash
cd frontend
npm ci
npm run dev
```

See `.env.example` and `backend/app/core/config.py` for configuration options, including database and Redis connections, Ollama settings, public URLs, and access tokens. A standalone API and frontend do not start the background worker or Ollama automatically.

## Validation

After installing the development dependencies, run from the project root:

```bash
.venv/bin/ruff check backend
.venv/bin/pytest -q
docker compose config --quiet
```

Frontend checks:

```bash
cd frontend
npm ci
npm run lint
npm run build
npm audit --omit=dev
```

Docker sandbox integration tests are opt-in. With Docker running and the API image built, run from the project root:

```bash
RUN_DOCKER_TESTS=1 .venv/bin/pytest -q backend/tests/test_sandbox.py
```

The backend test suite covers link operations, workflows, governance, assessment, recovery, and sandbox behavior.

## Project structure

```text
backend/
  app/
    api/             API routes
    application/     Link use cases
    core/            Configuration, authentication, cache, logging
    db/              Database models and sessions
    orchestration/   Workflow engine, providers, worker, sandbox
    services/        Compatibility service exports
  alembic/           Database migrations
  tests/             Backend tests
frontend/
  app/               Dashboard and workflow review screens
  lib/               API client
compose.yaml         Local service configuration
.env.example         Example environment variables
pyproject.toml       Python dependencies and tooling
```

For a more detailed explanation of the implementation, assessment evidence, and engineering decisions, see [FINAL_ENGINEERING_SUMMARY.md](FINAL_ENGINEERING_SUMMARY.md).