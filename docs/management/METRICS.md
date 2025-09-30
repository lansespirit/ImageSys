# Metric Definitions & Methodology (v0)

Purpose: unify measurement of usability, efficiency, and unit economics.

## 1. Core KPIs
- TTFV (Time To First Valid):
  - Definition: time from “task submitted/assets uploaded” to first downloadable asset that passes compliance and spec checks (seconds).
  - Method: take the first valid output per task; exclude user‑cancelled due to queue timeout.
  - Target: P50 < 60s; P95 < 120s.

- First‑pass usability rate:
  - Definition: share of generations that need no manual edits and pass compliance/spec checks.
  - Target: > 40%.

- Consistency score:
  - Definition: weighted average (0–1) of color/layout/subject, each 1/3.
  - Computation:
    - Color: cosine similarity to brand primary palette.
    - Layout: overlap between whitespace and target safe areas.
    - Subject: ID‑embedding similarity threshold.
  - Target: > 0.8.

- Compliance pass rate:
  - Definition: proportion of tasks that pass automated checks + human review.
  - Target: > 98%.

- Unit economics:
  - Definition: per‑image gross margin = ARPU − (GPU + model API + storage/bandwidth).
  - Target: positive per‑image margin under load.

## 2. Supporting Metrics
- Cache hit rate (intermediate results & upscales): > 30%.
- Queue wait time: P95 < 10s.
- Failure rate (model/network/param attributable): < 2%.
- Export success (incl. C2PA): > 99%.

## 3. Telemetry & Events
- Events: submit/enqueue/inference start/postprocess/compliance result/export.
- Properties: model version, LoRA/ID, param digest, GPU SKU, time breakdowns, retries.
- Privacy: data minimization; sensitive fields stored with masking.

## 4. Dashboards
- Product: TTFV, first‑pass rate, consistency distribution.
- Ops: generation→download funnel, repurchase rate, plan utilization.
- Tech: GPU utilization, failure rate, cache hit, queue length.

---

If definitions diverge from BI, this document prevails and changes must be versioned.
