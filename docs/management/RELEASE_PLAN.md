# Release Plan (v0)

- Project: ImageSys
- Created: 2025-09-22
- Owners: You & Agent (PM) + DevOps (alias)
- Contacts: founder@imagesys.com, agent@imagesys.com, devops@imagesys.com

## 1. Versioning & Branching
- SemVer（MAJOR.MINOR.PATCH）；`main`受保护，feature分支→PR→合并。
- Tag发布：`vX.Y.Z`；制品签名与SBOM（TBD）。

## 2. Environments & Promotion
- dev → stage（回归/性能/合规）→ prod（灰度/全量）。
- 灰度：5%→25%→100%，观测核心SLO与错误预算。

## 3. Pre‑flight Checklist
- 测试：单测/集成/E2E 绿。
- 合规：`COMPLIANCE.md`清单通过；C2PA产出；敏感拦截规则加载成功。
- 安全：依赖扫描、Secrets检查、上传白名单、速率限制。
- 数据：迁移脚本已演练可回滚；备份完成。
- 追踪：`TRACKING_PLAN.md`事件/属性验收SQL通过。

## 4. Rollback & Recovery
- 条件：错误率/延迟越阈；合规失败；关键指标异常。
- 步骤：回滚Tag→数据回退/补偿→公告与事故记录。

## 5. Freeze & Comms
- 发布前24h代码冻结（紧急修复例外）。
- 通讯：发布说明、已知问题、回滚计划、影响评估。
