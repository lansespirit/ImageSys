# Stakeholders & RACI (v0)

- Project: ImageSys — AI Image Resource Service Platform
- Created: 2025-09-22
- Owners: You (Project Owner, PM), Agent (PM/PD/Tech)
- Contacts: founder@imagesys.com, agent@imagesys.com
- Links: PRD (../business/PRD.md), MVP Spec (../technical/MVP_SPEC.md), Architecture (../technical/ARCHITECTURE.md), Compliance (../technical/COMPLIANCE.md)

## 1. Stakeholders
- Project Owner: You — vision, priorities, budget approvals — email: founder@imagesys.com
- Agent: PM/PD/Tech — planning, backlog, specs, delivery — email: agent@imagesys.com
- Tech Lead (alias): techlead@imagesys.com — Owners: You & Agent
- AI/ML Lead (alias): ml@imagesys.com — Owners: You & Agent
- Security & Compliance (alias): compliance@imagesys.com — Owners: You & Agent
- Design/UX (alias): design@imagesys.com — Owners: You & Agent
- DevOps/Infra (alias): devops@imagesys.com — Owners: You & Agent
- Operations/Support (alias): support@imagesys.com — Owners: You & Agent

## 2. Decision Policy (excerpt)
- Major decisions require Owner approval before execution (see AGENTS.md): tech stack, architecture, feature scope, roadmap, budget, external vendors, pricing, legal/compliance.
- Minor changes (docs fixes, non‑breaking refactors) may proceed with summary in PR.

## 3. RACI Matrix (sample, expand as needed)

| Activity | Responsible (R) | Accountable (A) | Consulted (C) | Informed (I) |
|---|---|---|---|---|
| Scope baseline & WBS | You, Agent | You, Agent | techlead@imagesys.com | All |
| Architecture choices | Agent, techlead@imagesys.com | You | compliance@imagesys.com, ml@imagesys.com | All |
| Feature definition | Agent | You | design@imagesys.com, techlead@imagesys.com | All |
| Compliance workflow | Agent, compliance@imagesys.com | You | legal@imagesys.com (alias) | All |
| Release & rollout | Agent, devops@imagesys.com | You | support@imagesys.com | All |
| Pricing & plans | You | You | agent@imagesys.com | All |
| Metrics & tracking | Agent | You | data@imagesys.com (alias) | All |
| Incident management | devops@imagesys.com | You | agent@imagesys.com, compliance@imagesys.com | All |

Update cadence: review each milestone; keep changes in Decision Log.
