# ImageSys — AI Image Resource Service Where Reference Becomes Production

One‑line positioning: go from a “reference image” to a ready‑to‑use, commercially safe final asset. Upload a reference and assets; the system extracts structured prompts and control signals, invokes compliant models with consistency modules, and delivers on‑spec outputs.

## Value Proposition
- Commercially usable: C2PA provenance and content safety checks, clear licensing boundaries and risk notices.
- Reference-as-prompt: automatically extract Prompt + Parameters + Controllers from a reference, with reproducibility.
- Controllable consistency: stable brand colors/fonts/layouts and person/product identity.
- Spec-compliant delivery: export to platform/ecommerce/ad specs (size, resolution, safe margins, bitrates).
- Low friction, high throughput: template scenes and batch flows; TTFV target < 90s.

## Primary Use Cases (initial focus)
- Ecommerce hero/scene images: white-background, lifestyle composition, batch SKU background/color swap.
- Social/ads creatives: portrait/landscape presets, trending templates, platform safety grading.

## Key Differentiators
- Reference → structured prompt: auto-extract palette, lighting, lens, composition grid, whitespace, etc.
- Style/subject locking: Brand LoRA, Product ID-Adapter, authorized faces/models with identity consistency.
- Commercial models with safeguards: rights-clean data and model allowlist, content disclosure, optional legal coverage (“Compliance Shield”).
- Scene presets: one-click ecommerce/ads layouts with auto-typography and copy avoidance.

## MVP Scope and Acceptance
- Input: reference image, product image(s), brand kit (primary colors/font/logo/safe area), target platform spec.
- Output: 3–5 production-ready images for listing/ads (lossless + web versions) with C2PA manifest.
- Editing: inpaint, background replacement, similarity slider (“inspiration” ↔ “strict”), auto-crop and export.
- Compliance: face/landmark/trademark detection, regional sensitive filter, model/property release management.
- Integrations: Shopify/Canva/Figma plugins and export, batch SKU pipeline.

Validation metrics (definitions in `docs/management/METRICS.md`):
- TTFV (upload to first valid asset): < 90s;
- First-pass usability rate: > 40%;
- Consistency score (color/layout/subject): > 0.8;
- Compliance pass rate: > 98%;
- Unit economics: per-image gross margin positive; cache hit rate > 30%.

## Technical Overview
- Structured prompt pipeline: Reference → feature extraction (color/lighting/lens/layout) → prompt template → multi-controller inference (ControlNet/reference attention/ID-Adapter).
- Consistency modules: Brand LoRA/text embeddings, product ID vectors, scripted seed reproducibility and caching.
- Post and layout: auto whitespace/alignment/cropping grids, copy avoidance, lossless export, batch upscaling.
- Compliance: content safety checks, rights audit, C2PA signing and disclosure (see `docs/technical/COMPLIANCE.md`).
- Architecture and services: see `docs/technical/ARCHITECTURE.md`.

## Pricing (draft)
- Subscription + seats: Basic/Pro/Enterprise tiers with generation/upscale/inpaint credits and team seats.
- Compliance Shield (add‑on): stricter model/data lane, provenance, and capped indemnity for regulated customers.
- Details: `docs/business/PRICING.md`.

## Roadmap (12‑week MVP)
- Weeks 0–2: Controlled usability sample and metric baselines; compliance lane connected.
- Weeks 3–6: Structured prompt pipeline + consistency modules + basic editor; ship ecommerce + ads.
- Weeks 7–12: Plugins and batch flows; C2PA and audit loop; latency and cost tuning.
- Full timeline: `docs/management/ROADMAP.md`.

## Documentation
- 📋 Management
  - `docs/management/PROJECT_CHARTER.md` Project Charter
  - `docs/management/ROADMAP.md` Roadmap & Milestones
  - `docs/management/METRICS.md` Metric Definitions (new)
- 💼 Business
  - `docs/business/BRD.md` Business Requirements
  - `docs/business/PRICING.md` Pricing (new)
- 🔧 Technical
  - `docs/technical/ARCHITECTURE.md` Technical Architecture
  - `docs/technical/MVP_SPEC.md` MVP Spec & APIs (new)
  - `docs/technical/COMPLIANCE.md` Compliance & Safety (new)

## Local Development (placeholder)
- Frontend: Next.js 14 (Node 18), `pnpm dev`.
- Backend: NestJS + PostgreSQL, `docker compose up`.
- Inference: dedicated service (A10/A100), HTTP/gRPC with task queue (see architecture doc).

## Glossary
- LoRA: Low-Rank Adaptation for style/subject locking via lightweight fine-tuning.
- ID-Adapter: Identity-consistent features for specific products/persons.
- ControlNet: Conditional generation with edge/depth/pose constraints.
- C2PA: Open standard for content provenance and assertions.

---

Codename: ImageSys · Start: 2025-01-01 · MVP Target: 2025-03-31 · Planned GA: 2025-06-30

Last Updated: 2025-09-10
