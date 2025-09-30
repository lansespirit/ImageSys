# Scope Baseline & WBS (v0)

- Project: ImageSys
- Created: 2025-09-22
- Owners: You & Agent (PM)
- Contacts: founder@imagesys.com, agent@imagesys.com
- Sources of truth: PRD (../business/PRD.md), MVP Spec (../technical/MVP_SPEC.md), Roadmap (ROADMAP.md)

## 1. Goals & Non‑Goals (MVP)
- In scope (must): ecommerce/ads image workflows; reference analysis; curated gallery; personalization; batch (≤10); account (Free/Personal); search/history; export (PNG/JPEG/WebP); compliance checks; C2PA.
- Out of scope (MVP): video/3D; native mobile creation; full community marketplace; enterprise SSO (post‑MVP).

## 2. Deliverables List → Acceptance
- D1 Core flow (input→gallery→generate→export) → KPIs in METRICS.md met; API per MVP_SPEC.
- D2 Compliance lane v0 → COMPLIANCE.md steps implemented; C2PA manifest included.
- D3 Tracking plan live → Events match TRACKING_PLAN.md; dashboards render KPIs.
- D4 CI/CD & Release gate v0 → RELEASE_PLAN.md checklist passes; rollback tested.

## 3. WBS (work breakdown structure)
- WBS‑1 Product foundations: PRD freeze, UX baseline, RTM
- WBS‑2 Backend services: auth, generation, storage, exports
- WBS‑3 Inference pipeline: reference analysis, controllers, cache
- WBS‑4 Web app: gallery, editor lite, history, billing lite
- WBS‑5 Compliance & C2PA: detections, policy, signing
- WBS‑6 Observability & data: events, metrics, dashboards
- WBS‑7 Release & ops: CI, envs, canary, runbook

## 4. Milestones (event-only)
- M1 Scope freeze & baselines set — DoR met; RAID更新；追踪与质量基线建立。
- M2 MVP feature complete — demo criteria met；性能P95<90s；合规通过率>98%。
- M3 Public beta — SLO生效；支持流程上线；反馈循环建立。

## 5. Change Control
- Any change affecting scope/critical path requires Decision Log entry and Owner approval.
