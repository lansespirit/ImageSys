# Data Protection Impact Assessment (v0)

- Project: ImageSys
- Created: 2025-09-22
- Owners: You & Agent
- Contacts: founder@imagesys.com, agent@imagesys.com, privacy@imagesys.com
- Links: COMPLIANCE.md, THREAT_MODEL.md, TRACKING_PLAN.md

## 1. Processing Overview
- Purposes：生成商业可用图片；账号与订阅；合规与审计；产品度量。
- Lawful basis（建议）：Contract（核心服务），Legitimate Interest（质量与安全），Consent（营销，可选）。

## 2. Data Flows（简）
- Upload → Scan/Analyze → Generate → Post‑process/Compliance → Export/Sign(C2PA) → Store → Audit/Delete

## 3. Data Categories & Retention
| Category | Examples | Retention | Notes |
|---|---|---|---|
| Account | email, profile | life of account + 90d | 删除后日志脱敏 |
| Content | uploads, outputs | 365d (default) | 用户可提早删除/延长 |
| Telemetry | events, metrics | 180d | 仅聚合级别导出 |
| Compliance | manifests, reviews | ≥365d | 法规与争议处理 |

## 4. Data Subject Rights
- Access/Export/Delete：自助或支持通道；30天内完成。
- Objection/Restriction：提供关闭某些数据收集选项。

## 5. Third Parties & Transfers
- 模型API/云存储：签署DPA；限制目的与地域；最小化传输。

## 6. Risks & Mitigations（摘）
- 未授权访问 → 最小权限、加密、审计。
- 过度收集 → 事件白名单与审核；匿名化。
- 跨境传输 → 区域化存储与标准条款。

Residual risk：中低（初评）；见 THREAT_MODEL.md 行动项。
