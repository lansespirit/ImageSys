# Repository Guidelines

This repository is documentation‑first. Current content lives under `docs/`:
`docs/technical/`, `docs/management/`, and `docs/business/`. Source code will be added incrementally; use the structure and conventions below to keep things consistent.

---

## Working Agreement (You × Agent)

- Roles: You are the Owner; I act as Agent and can play PM/PD/Coder as needed.
- Decision Policy: Any major decision requires your explicit confirmation before execution.
  - Major = tech stack, architecture, feature scope, roadmap or budget change, third‑party/service commitments, pricing, legal/compliance flows.
  - Minor = non‑breaking refactors, doc fixes, test scaffolding, small UX copy tweaks. I proceed but summarize in PR/notes.
- Communication: Default language is Chinese for discussion; code identifiers and filenames remain English where appropriate.
- Single Channel: All comms occur between you and me in this repo context; no external stakeholders unless you delegate.
- Transparency: I announce grouped actions before running tooling; I maintain a visible task plan using the `update_plan` tool.
- Milestones Style: Record events only (no calendar dates). Sequence and dependencies define order; any target dates, if ever needed, will live outside milestones.

Contacts
- Owner (You): founder@imagesys.com
- Agent: agent@imagesys.com

## Operating Rhythm

- Cadence
  - Daily: progress note + next focus; surface blockers early.
- Weekly: checkpoint on scope/risks/metrics; adjust plan if needed.
- Per PR: include change summary, affected docs/APIs, test evidence.
- Decision Log: Major decisions are recorded in `docs/management/DECISION_LOG.md` with context, options, chosen path, owner, and date.

Milestones do not include dates; they define event completion states only.

## Approvals & Safety Gates

- Confirmation Required (blockers until you say OK):
  - Introducing/Changing external services or paid plans.
  - Public‑facing policy/legal copy and compliance workflows.
  - Data retention/privacy model changes.
- CI/Quality Gates (Do not merge if failing):
  - Lint/tests pass; critical metrics scenarios covered; docs updated when interfaces or flows change.
- Emergency Fix Protocol: If a critical break occurs, I may hotfix with minimal scope and provide an immediate post‑fix summary and retro.

## Definitions of Ready/Done (DoR/DoD)

- DoR (a work item can start when):
  - Problem/goal stated, acceptance criteria clear, dependencies/owners identified, telemetry plan outlined.
- DoD (a work item is complete when):
  - Acceptance criteria met; tests/linters green; docs (user/dev/API) updated; tracking deployed; rollout/rollback plan executed if applicable.

## Tooling Behavior (for this Agent)

- Before running commands that read/modify many files, I post a short preamble.
- I keep patches surgical; avoid mass reformatting.
- I use `rg` for search; read files in <=250‑line chunks.
- I use `apply_patch` for edits; I won’t commit directly unless you instruct.
- Network access is restricted by default; I will request approval if it’s required.

## Alignment Now: Docs To Solidify Before/After Kickoff

The repo already has: Charter, Roadmap, BRD, PRD, Architecture, MVP Spec, Compliance, Metrics, Risk, Pricing, Journeys.

P0 (pre‑kickoff, must exist as templates before build):
- `docs/management/STAKEHOLDERS_RACI.md` — roles, responsibilities, approval thresholds, backups.
- `docs/management/SCOPE_WBS.md` — deliverables, WBS, in/out of scope, milestone acceptance.
- `docs/management/COMMUNICATION_GOVERNANCE.md` — rituals, channels, decision process, escalation.
- `docs/management/RAID_LOG.md` — Risks/Assumptions/Issues/Dependencies, review cadence.
- `docs/management/QUALITY_TEST_PLAN.md` — quality goals, test strategy, performance/security checks.
- `docs/management/RELEASE_PLAN.md` — versioning, branch model, freeze, canary, rollback, C2PA/Disclosure checks.
- `docs/management/TRACKING_PLAN.md` — events, properties, IDs, privacy notes; mapped to `METRICS.md`.
- `docs/technical/THREAT_MODEL.md` — assets, boundaries, STRIDE, mitigations; ties to security backlog.
- `docs/technical/DPIA.md` — data flow, lawful basis, retention, DSR processes; links to Compliance.
- `docs/management/RESOURCING_COST_BASELINE.md` — GPU/API/storage quotas, cost model, scaling/degrade.

P1 (Sprint 1, within two weeks of kickoff):
- `docs/management/RTM.md` — requirements traceability PRD→Design→Tests→Release.
- `docs/management/SLO_SLA_RUNBOOK.md` — SLOs, alerting, on‑call, incident flow and templates.
- `docs/technical/API_GOVERNANCE.md` — versioning, deprecation, rate limits, partner integration policy.

I will not create these files until you confirm; once approved, I will scaffold minimal, consistent templates and cross‑link existing docs.

## Coding & Repo Conventions

## Project Structure & Module Organization
- Apps: `apps/web` (Next.js), `services/api` (NestJS), `workers/ai` (Python Celery). Each uses a local `src/`.
- Shared assets/libs: `packages/*` or `shared/*` for reusable modules.
- Infra: `deploy/` for Docker/K8s and `deploy/local/docker-compose.yml` for local services.
- Tests: colocate with code as `__tests__/` or `*.spec.ts`, Python as `tests/` with `test_*.py`.

## Build, Test, and Development Commands
- Web (when present): `cd apps/web && npm ci && npm run dev` (start Next.js).
- API: `cd services/api && npm ci && npm run start:dev` (NestJS watch mode).
- Workers: `cd workers/ai && pip install -r requirements.txt && celery -A app worker -l info`.
- Local stack: `docker compose -f deploy/local/docker-compose.yml up -d` (Postgres, Redis, MinIO, MQ).
- Tests: `npm test` (Node), `pytest` (Python). Add `--watch` locally and enforce CI to run full suites.

## Coding Style & Naming Conventions
- TypeScript/JS: 2‑space indent, ES2022+, `camelCase` vars, `PascalCase` components, `kebab-case/` folders.
- Python: 4‑space indent, `snake_case` functions, `CapWords` classes.
- Tools: ESLint + Prettier for TS/JS; Black + isort + Flake8 for Python.
- Files: one module per responsibility; avoid cyclic deps; prefer small, pure functions.

## Testing Guidelines
- Frameworks: Jest (+ Supertest for API), Playwright/Vitest for web; PyTest for workers.
- Coverage: target ≥80% lines/statements on new/changed code.
- Naming: `*.spec.ts` for unit/integration; `tests/test_*.py` for Python.
- Include fixtures and minimal seed data; mock external services.

## Commit & Pull Request Guidelines
- Commits: Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`…). Scope with directory, e.g., `feat(api): …`.
- PRs: clear description, linked issues, test evidence, and screenshots/GIFs for UI. Update `docs/` when APIs or flows change.

## Security & Configuration Tips
- Never commit secrets. Provide `.env.example`; load via `.env` locally. Rotate keys on leak.
- Principle of least privilege in cloud/IaC. Validate inputs; sanitize uploads; log responsibly.

## Agent‑Specific Instructions
- Keep patches surgical; do not mass‑reformat. Prefer `rg` for search. When adding code, mirror the structure above and update this guide if conventions evolve.

---

## Change Log

- 2025‑09‑22: Added Working Agreement, Operating Rhythm, Approval Gates, DoR/DoD, Doc Backlog, and Change Log. (Agent)
