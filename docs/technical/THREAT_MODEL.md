# Threat Model (v0)

- Project: ImageSys
- Created: 2025-09-22
- Owners: Agent (Tech) & You (PM)
- Contacts: founder@imagesys.com, agent@imagesys.com, security@imagesys.com
- Links: ARCHITECTURE.md, COMPLIANCE.md, DPIA.md

## 1. Assets & Boundaries
- Assets: user uploads, generated images, prompts/params, model/LoRA weights, API keys/tokens, logs/telemetry, C2PA manifests.
- Trust boundaries: client↔gateway↔services↔GPU workers↔object storage↔external model APIs.

## 2. Attack Surface
- File upload endpoints（类型欺骗/恶意负载）
- Public APIs（鉴权/授权/速率）
- Queue/Workers（任务注入/队列泛洪）
- Object storage（访问策略/URL泄露）
- Third‑party APIs（密钥/响应污染）

## 3. STRIDE Sketch
- Spoofing：强制JWT校验、mTLS内网、短期Token、IP允许列表（可选）。
- Tampering：签名URL、参数白名单、只读S3策略、不可变工件。
- Repudiation：审计日志与不可变存证；任务链路ID。
- Information Disclosure：最小权限、加密静态与传输、日志脱敏。
- Denial of Service：速率限制、队列配额、优先级队列与退避、缓存。
- Elevation of Privilege：RBAC最小化、分离职责、CI/CD签名检查。

## 4. Abuse Cases（生成式特有）
- Prompt注入/越权生成 → 模板渲染隔离、仅允许白名单控制符。
- 训练/数据中毒（如LoRA来源）→ 供应链清单与签名、来源审计。
- 模型或资产外泄 → 网络隔离、访问审计、加密、速率与模式检测。

## 5. Actions & Owners
- 上传白名单与杀毒：Agent（提案） → Dev实现
- RBAC/最小权限：Tech Lead
- 速率限制策略：Agent（草案）
- 审计与告警：DevOps

Review cadence：每迭代一次，或重大变更前后。
