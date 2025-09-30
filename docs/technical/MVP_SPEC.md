# MVP Spec (v0)

This document defines the MVP scope, interfaces, and acceptance criteria for delivering “reference-to-production” capability within 12 weeks.

## 1. Goals & Scope
- Scenarios: ecommerce hero/scene images and social/ads creatives.
- Targets: TTFV < 90s; first-pass usability > 40%; compliance pass rate > 98%.
- Out of scope: video, 3D, niche/long-tail editor features.

## 2. Roles & Permissions (lite)
- `user`: individual user for generate/edit/download.
- `team_admin`: manages seats and credit allocation.
- `auditor`: views/exports compliance records.

## 3. Core Flows
- Reference analysis: upload reference → extract features (palette, lighting, lens, composition, whitespace).
- Consistency setup: select brand/person/product IDs and set similarity (0–1).
- Generation & callback: submit → queued → model inference → post-process → C2PA → storage.
- Review & export: content safety check → compliance pass → multi-spec export / plugin dispatch.

## 4. APIs (draft)

### 4.1 Submit Generation
```
POST /api/v1/generations
{
  "reference_id": "ref_...",
  "assets": { "product": ["s3://.../sku1.png"] },
  "brand": {"palette": ["#0A84FF", "#111"], "font": "Inter", "logo": "s3://.../logo.svg"},
  "constraints": {"platform": "shopify", "ratio": "1:1", "safety_margin": 16},
  "consistency": {"person_id": null, "product_id": "sku1", "strength": 0.7},
  "policy": {"commercial": true, "c2pa": true}
}
```
- Response: `{ id, status: "queued" }`

### 4.2 Get Generation Status
```
GET /api/v1/generations/{id}
→ { id, status, preview_url?, errors? }
```

### 4.3 Upload/Analyze Reference
```
POST /api/v1/references
→ { reference_id, features: { palette, lighting, lens, layout, whitespace } }
```

### 4.4 Export Variants
```
POST /api/v1/exports
→ { urls: [webp, png, jpeg], c2pa_manifest }
```

## 5. Non‑functional & Performance
- Throughput/latency: P95 generation < 30s; API P99 < 200ms; 1k concurrent sessions.
- Reproducibility: same seed + params reproduce; record model/LoRA versions and key params.
- Cost: GPU time per image < 10s (A10-equivalent); cache hit rate > 30%.

## 6. Acceptance & Measurement
- Metric definitions: see `../../docs/management/METRICS.md`.
- Sample set: 10 real ecommerce stores’ SKUs + 2 ad types; ≥ 200 tasks.
- Passing criteria: all five core KPIs met; zero critical compliance defects.

---

This spec will evolve with iteration; fields and tolerances may adjust.
