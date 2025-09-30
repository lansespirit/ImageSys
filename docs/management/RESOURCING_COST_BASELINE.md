# Resourcing & Cost Baseline (v0)

- Project: ImageSys
- Created: 2025-09-22
- Owners: You & Agent (PM)
- Contacts: founder@imagesys.com, agent@imagesys.com, finance@imagesys.com
- Links: ROADMAP.md, PRICING.md

## 1. Capacity Assumptions (MVP)
- Concurrency目标：1k sessions；生成P95<90s；缓存命中>30%。
- GPU/API：A10/A100等价时长预算；第三方模型API月配额：TBD。

## 2. Unit Economics（初版）
- 成本：GPU秒+模型API+存储/带宽+监控。
- 收入：订阅+超额用量（见 PRICING.md）。
- 目标：单图毛利为正；负载下仍为正。

## 3. Baseline & Alerts
- 月度预算基线：TBD（按ROADMAP季度预算拆分）。
- 告警：成本>基线+20%或毛利<0 → 触发决策评审。

## 4. Scale/Degrade Policy
- 溢出路由至低优先队列；或退化到成本更低模型；或限制免费层。
