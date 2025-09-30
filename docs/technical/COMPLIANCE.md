# Compliance & Safety Implementation (v0)

This document defines how we ensure commercial usability and traceability of generated content, covering training sources, generation workflow, detection, auditing, and user guidance.

## 1. Models & Data Sources
- Model allowlist: only commercially licensable models/LoRAs trained on rights-clean data.
- Training data: exclude living-artist styles and unauthorized copyrighted content; retain provenance and license records.
- Third-party providers: sign DPAs/processing terms; restrict geography and purposes.

## 2. End-to-End Compliance Workflow
1) Enqueue: validate commercial intent flags, region, and platform policy.
2) Pre-filter: detect trademarks/landmarks/sensitive elements in prompts and references.
3) Inference: record model/LoRA versions, seed, and key parameters for reproducibility.
4) Post-review: face (unauthorized persons), trademark, landmark, text, and sensitivity grading.
5) Risk handling: auto replacement (generic buildings/icons), blurring, or hard block.
6) Provenance: emit C2PA manifest (source, edit chain, model/param fingerprints).
7) Audit trail: keep download/export/expiry and review logs for ≥ 365 days.

## 3. Detection Strategies
- Faces: liveness/similarity thresholds; block celeb likeness for commercial use without release.
- Trademarks: top-N brand lexicon + logo DB; trigger replacement hints or masking.
- Landmarks: restricted landmark list by region (e.g., specific buildings/statues).
- Text: ad-law sensitive terms and efficacy claims filter.
- Styles: living-artist style blocklist; semantic + feature similarity checks.

## 4. Rights & Releases
- Model/property releases: upload and bind releases with validity; expiry reminders and auto-disable.
- Third-party assets: accept only sources with explicit licenses; record download provenance.
- User terms: define commercial scope, prohibited uses, and capped indemnity.

## 5. C2PA & Disclosure
- Default exports include C2PA manifest.
- Optional visible “AI-generated content” disclosure for platforms that require it.
- Key fields: model/LoRA versions, prompt/control summary, processing steps, timestamps.

## 6. Regional & Platform Compliance
- GDPR/CCPA: data minimization, subject request channels, export/delete support.
- Ads/platform policies: export variants pre-graded for TikTok/FB/Google/ecommerce.
- Data locality: storage residency and cross-border transfer assessment.

## 7. Audit & Incident Response
- Audit board: downloads, C2PA verification, blocked-risk stats, false-positive review.
- Incidents: T+0 temporary takedown, T+1 compliance review, T+3 report and user comms.

---

Further technical details (models, thresholds, rules engine) will be added in subsequent iterations.
