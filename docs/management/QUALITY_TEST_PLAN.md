# Quality & Test Plan (v0)

- Project: ImageSys
- Created: 2025-09-22
- Owners: You & Agent (PM/PD)
- Contacts: founder@imagesys.com, agent@imagesys.com
- Links: MVP Spec (../technical/MVP_SPEC.md), Metrics (../management/METRICS.md), Compliance (../technical/COMPLIANCE.md)

## 1. Quality Goals
- TTFV P50 < 60s / P95 < 120s；First‑pass > 40%；Compliance pass > 98%。
- Reproducibility：同种子+参数→可复现；导出含C2PA。

## 2. Test Strategy
- Unit：纯函数与服务逻辑；mock I/O。
- Integration：API + DB + MQ + storage；契约测试。
- E2E：核心用户流（上传→选择→生成→导出）。
- Performance：生成P95/队列等待；并发与退化策略。
- Security/Privacy：上传校验、鉴权、RBAC、日志脱敏。
- Compliance：人脸/商标/敏感元素拦截率与误报抽检。

## 3. Entry/Exit (DoR/DoD)
- DoR：AC明确；依赖识别；数据/埋点方案。
- DoD：测试通过；文档齐；监控/告警到位；回滚方案验证。

## 4. Environments & Data
- Dev/Stage/Prod；匿名化样本集与合成数据；敏感数据禁入非Prod。

## 5. CI/CD Quality Gates
- Lint/Tests ≥80% 新改行覆盖；关键路径E2E通过；安全与合规检查清单（见 RELEASE_PLAN）。

## 6. Acceptance
- 以 METRICS.md 为准；Fail则进入缺陷与改进单，阻断上线。
