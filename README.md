# DevOps-Agent

> Autonomous multi-agent system that detects CI/CD failures, diagnoses root causes with LLM agents, drafts a fix, and opens a PR after human approval.

DevOps-Agent watches a GitHub repository for failed CI/CD builds. When a failure is detected, it pulls the build logs and runs them through a small team of LLM agents that diagnose the root cause and draft a fix. A human reviews the proposed fix through a dashboard — and only after approval does DevOps-Agent open a pull request.

Built as a learning project for agentic systems design: multi-agent orchestration, durable state machines, and human-in-the-loop workflows, using a full TypeScript stack (NestJS + React).

---

## Table of Contents

- [How It Works](#how-it-works)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Repo Structure](#repo-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Run Lifecycle](#run-lifecycle)
- [Roadmap](#roadmap)
- [Design Decisions](#design-decisions)
- [Contributing](#contributing)
- [License](#license)

---

## How It Works

1. **Webhook trigger** — GitHub sends a CI/CD failure event to DevOps-Agent via webhook.
2. **Log retrieval** — The backend fetches the relevant build/job logs via the GitHub API.
3. **Diagnosis agent** — An LLM agent analyzes the logs and produces a structured root-cause diagnosis.
4. **Fix-writer agent** — A second LLM agent proposes a code-level fix based on the diagnosis.
5. **Human approval** — The proposed fix, diff, and diagnosis are shown on a dashboard. A human reviewer approves, rejects, or requests changes.
6. **Pull request** — On approval, DevOps-Agent commits the fix to a new branch and opens a PR against the target repository.

The pipeline is modeled as a state machine, so a run can safely pause at the approval step for minutes, hours, or days and resume exactly where it left off.

---

## Architecture

```
GitHub Webhook
      │
      ▼
┌─────────────┐      ┌──────────────┐      ┌───────────────┐
│  NestJS API │─────▶│ Orchestrator │─────▶│  Diagnoser     │
│  (webhook,  │      │ (state       │      │  Agent         │
│  REST,      │◀─────│  machine)    │◀─────│                │
│  WebSocket) │      └──────────────┘      └───────────────┘
└─────┬───────┘             │                       │
      │                     ▼                       ▼
      │              ┌──────────────┐      ┌───────────────┐
      │              │  Postgres    │      │  Fix-Writer    │
      │              │  (run state) │      │  Agent         │
      │              └──────────────┘      └───────────────┘
      │
      ▼
┌─────────────┐
│    React    │   Dashboard: view runs, diagnosis,
│  Dashboard  │   proposed diff, approve/reject
└─────────────┘
```

**Core design principle:** each agent is a single-responsibility service with one job (diagnose, or write a fix). The orchestrator owns the state machine and never calls an LLM directly — it only calls agent services and persists state transitions.

---

## Tech Stack

| Layer | Choice | Purpose |
|---|---|---|
| Backend framework | **NestJS** | Modular services, dependency injection for agents, guards for webhook auth |
| Frontend | **React (Vite)** | Dashboard UI for reviewing and approving fixes |
| LLM | **Anthropic SDK (Claude)** | Diagnosis and fix-generation agents |
| GitHub integration | **Octokit** | Fetch logs, create branches/commits, open PRs |
| Database | **PostgreSQL + Prisma** | Persist run state, diagnoses, proposed fixes, approvals |
| Job queue | **BullMQ + Redis** | Durable, resumable background processing for long-running/paused runs |
| Real-time updates | **Socket.IO (NestJS Gateway)** | Push live run status to the dashboard |
| Validation | **class-validator / Zod** | Validate webhook payloads and LLM structured outputs |
| Monorepo tooling | **Turborepo** | Shared types and coordinated dev/build across `api` and `web` |

---

## Repo Structure

```
devops-agent/
├── apps/
│   ├── api/                  # NestJS backend
│   │   └── src/
│   │       ├── github/       # webhook receiver, Octokit service
│   │       ├── agents/       # Diagnoser & Fix-Writer services
│   │       ├── orchestrator/ # state machine + BullMQ processor
│   │       ├── runs/         # REST endpoints + WebSocket gateway
│   │       └── db/           # Prisma service
│   └── web/                  # React (Vite) dashboard
│       └── src/
│           ├── pages/         # Dashboard, RunDetail
│           ├── components/    # RunCard, DiffViewer, ApprovalButtons
│           └── hooks/         # useRuns, useRunSocket
├── packages/
│   └── shared-types/         # AgentState, RunStatus, DTOs shared by api & web
├── docker-compose.yml         # Postgres + Redis for local dev
└── turbo.json
```

---

## Getting Started

### Prerequisites

- Node.js 20+
- Docker (for Postgres and Redis)
- A GitHub App or personal access token with repo + webhook permissions
- An Anthropic API key

### Setup

```bash
# 1. Clone and install
git clone https://github.com/<your-username>/devops-agent.git
cd devops-agent
npm install

# 2. Start local infrastructure
docker compose up -d

# 3. Configure environment variables
cp apps/api/.env.example apps/api/.env
# fill in GITHUB_TOKEN, GITHUB_WEBHOOK_SECRET, ANTHROPIC_API_KEY, DATABASE_URL

# 4. Run database migrations
cd apps/api
npx prisma migrate dev

# 5. Start everything
cd ../..
npm run dev
```

The API runs on `http://localhost:3000`, the dashboard on `http://localhost:5173`.

### Exposing your webhook locally

Use a tunnel tool (e.g. `ngrok http 3000`) and register the resulting URL as your GitHub repository's webhook endpoint for workflow run / check suite events.

---

## Environment Variables

| Variable | Description |
|---|---|
| `DATABASE_URL` | Postgres connection string |
| `REDIS_URL` | Redis connection string (for BullMQ) |
| `GITHUB_TOKEN` | GitHub token with repo/PR permissions |
| `GITHUB_WEBHOOK_SECRET` | Secret used to verify incoming webhook signatures |
| `ANTHROPIC_API_KEY` | API key for Claude-based agents |
| `PORT` | API server port (default `3000`) |

---

## Run Lifecycle

Each CI failure creates a **Run**, which moves through the following states:

```
pending_diagnosis → diagnosed → fix_proposed → pending_approval
        │                                              │
        │                                     ┌────────┴────────┐
        │                                     ▼                 ▼
        │                               approved           rejected
        │                                     │
        │                                     ▼
        └──────────────────────────▶     pr_created
```

- **`pending_diagnosis`** — Run created, logs fetched, awaiting Diagnoser agent.
- **`diagnosed`** — Root cause identified, awaiting Fix-Writer agent.
- **`fix_proposed`** — Diff generated, awaiting human review.
- **`pending_approval`** — Sitting in the dashboard queue (can persist indefinitely).
- **`approved` / `rejected`** — Human decision recorded.
- **`pr_created`** — Fix committed to a branch, pull request opened.

---

## Roadmap

- [ ] End-to-end loop with a single seeded failure type (lint error)
- [ ] Split diagnosis/fix-writing into separate agent services
- [ ] Persist run state in Postgres, add BullMQ for async processing
- [ ] Human approval UI with live diff viewer
- [ ] WebSocket-based live status updates on the dashboard
- [ ] Support multiple failure types (test failures, type errors, build config issues)
- [ ] Support multiple repositories
- [ ] Confidence-based routing (low-confidence diagnoses request more logs instead of proceeding)
- [ ] Retry/backoff handling for flaky agent calls

---

## Design Decisions

- **Hand-rolled state machine over a framework (LangGraph/CrewAI):** the goal is to understand agent orchestration mechanics first. A framework can be adopted later once its abstractions map onto a felt need (e.g. durable checkpointing across the approval pause).
- **Human approval is mandatory, not optional:** DevOps-Agent never merges automatically. This mirrors how agentic systems should be deployed in real engineering workflows — proposing changes, not auto-shipping them.
- **Correctness before durability:** early milestones intentionally block synchronously rather than using queues, to validate the full loop before adding async/durable infrastructure.
- **Shared types package:** the `AgentState` and `RunStatus` contracts live in one place (`packages/shared-types`) so the API and dashboard never drift out of sync.

---

## Contributing

This is currently a personal learning project. Issues and suggestions are welcome; PRs may be considered once the core loop is stable.

---

## License

MIT
