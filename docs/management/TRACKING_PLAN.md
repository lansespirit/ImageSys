# Tracking Plan (v0)

- Project: ImageSys
- Created: 2025-09-22
- Owners: Agent (PD) & You (PM)
- Contacts: founder@imagesys.com, agent@imagesys.com, data@imagesys.com
- Links: METRICS.md, MVP_SPEC.md

## 1. Identity & IDs
- `user_id`（登录）、`anonymous_id`（未登录）、`session_id`、`task_id`（生成）、`model_version`、`loRA_version`。

## 2. Events & Properties (核心)
- `ref_uploaded` { bytes, mime, width, height }
- `features_extracted` { palette[], lighting, lens, layout }
- `generation_submitted` { constraints, consistency, policy }
- `generation_completed` { duration_ms, cache_hit, model_version }
- `compliance_result` { pass, flags[], reviewers?, latency_ms }
- `export_completed` { formats[], c2pa: true/false }

## 3. Metric Mapping
- TTFV = submit→first valid export；First‑pass = 无编辑即合规导出占比；Consistency = 算法分。

## 4. Governance
- 数据最小化：不采集PII除非必要；敏感字段脱敏/加密。
- 验证：事件与属性Schema校验；上线前跑验收SQL。

## 5. Acceptance SQL（伪）
```sql
-- TTFV P50
SELECT PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY t_valid - t_submit) FROM tasks WHERE valid=1;
```
