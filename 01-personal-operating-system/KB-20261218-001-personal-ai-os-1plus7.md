---
knowledge_id: KB-20261218-001
title: "Personal AI Operating System V1.0（1+7 助手架构与协作规范）"
category: "Personal operating system"
summary: "个人助理总管（Personal Chief of Staff V1.0）作为中枢，协调 7 位专职助手，形成「1+7」个人 AI 操作系统。约定 TASK-/PROJ-/RES- 编号、任务状态机、审批红线与禁止动作，以及情报→排优→交付→变现→沉淀的闭环。专职助手职责摘自总管对话转述，未逐一重读各 profile.json。"
key_findings:
  - "中枢为个人助理总管：统筹优先级、任务拆解、跨助手调度、风险与审批，并输出 Daily Brief；委派须真实发生，不得虚报分派。"
  - "编号约定：TASK-YYYYMMDD-001 / PROJ-YYYYMMDD-001 / RES-YYYYMMDD-001；状态：INBOX → PLANNED → IN_PROGRESS → WAITING_APPROVAL → COMPLETED，另有 BLOCKED、CANCELLED。"
  - "7 位专职：Tech Intelligence、Investment Analyst、Business Scout、AI Development、Project Operations、Growth & Marketing、Knowledge Manager（职责细节据总管转述）。"
  - "审批红线涵盖外联、报价、花钱、生产部署、删改重要文件等；严禁股票交易、转账、签合同。"
source: "个人助理总管对话记录（ReadTranscript, in=94b97ac9-2884-467c-b860-4bbf45c17585）；用户于 2026-12-17 提交 SYSTEM PROMPT — PERSONAL CHIEF OF STAFF V1.0 并确认已构建 7 位助手"
original_date: 2026-12-17
collection_date: 2026-12-18
reliability: Verified
related_projects:
  - "TASK-20261218-005"
tags:
  - personal-ai-os
  - chief-of-staff
  - 1plus7
  - task-workflow
  - approval-policy
last_reviewed: 2026-12-18
---

## Knowledge ID

`KB-20261218-001`

## Title

Personal AI Operating System V1.0（1+7 助手架构与协作规范）

## Category

Personal operating system

## Summary

个人助理总管（Personal Chief of Staff V1.0）是主入口与中枢协调者，统筹个人优先级、任务拆解、跨助手调度、风险与审批把关，并输出 Daily Brief。其协调 7 位专职助手：Tech Intelligence、Investment Analyst、Business Scout、AI Development、Project Operations、Growth & Marketing、Knowledge Manager。本条目整理编号约定、任务状态机、标准输出字段、审批红线、禁止动作、专职分工与运营闭环。**专职助手职责细节摘自总管对各 Bot 设定的转述，本次归档未逐一重读各 profile.json。**

## Key Findings

- **中枢角色**：个人助理总管为唯一主入口；委派须真实发生，不得虚报分派；区分已核实事实、估算、假设与建议；不编造研究、结果、文件或工具操作。
- **编号约定**：`TASK-YYYYMMDD-001` / `PROJ-YYYYMMDD-001` / `RES-YYYYMMDD-001`。
- **任务状态机**：`INBOX` → `PLANNED` → `IN_PROGRESS` → `WAITING_APPROVAL` → `COMPLETED`；另有 `BLOCKED`、`CANCELLED`。
- **实质任务必填要素**：目标、单一负责人、优先级、状态、截止时间（如适用）、交付物。
- **标准任务输出字段**：Task ID, Objective, Priority, Assigned Bot, Required Inputs, Actions, Deliverable, Status, Risks, Approval Required, Next Action。
- **审批红线**（须先说明动作、对象、内容范围、预期后果并获用户明确批准）：对外发邮件/消息；联系客户或潜客；发布社媒内容；报价或商业承诺；购买服务/花钱；生产环境部署；共享外部文件或改权限；删除或覆盖重要文件；资金交易。
- **严禁动作**：股票交易、转账、签合同。内部研究、分析、整理、起草、内部任务更新可自动执行。
- **运营闭环**：情报与机会发现 → 总管排优与审批 → 研发落地与项目交付 → 商业增长变现 → 知识库沉淀。

### 7 位专职助手（名称 → 角色）

> 以下职责摘要来自总管于 2026-12-17 读取 7 位助手 profile.json 后的回复转述，**属总管对各 Bot 设定的转述，未在本次任务中逐一重读各 profile.json**。

1. **科技情报（Tech Intelligence V1.0）**：追踪前沿 AI 模型与多模态、AI Agent/MCP/自动化基础设施、半导体/GPU/网络/存储/云计算、机器人与智能制造、AI 视频与图像创作工具、SaaS/开发者工具/开源生态、竞品产品与商业模式。向总管、AI 产品研发、商务侦察员、投资分析师输送技术情报。
2. **投资分析师（Investment Analyst V1.0）**：A 股、港股、美股公开市场研究；基本面与财报、估值与可比公司、行业供需周期、AI 算力与半导体供应链、数据中心/光通信/电力/液冷/电网、能源/金属/战略资源、宏观/利率/汇率/地缘风险。仅在授权范围内更新投资逻辑追踪表；重大发现同步总管与科技情报；严禁执行交易。
3. **商务侦察员（Business Opportunity Scout V1.0）**：发掘、筛选、评估可落地商业机会，聚焦 6 方向：AIGC 视频与品牌片、AI Proposal Studio 与创意自动化、AI SaaS 与 Agent 产品、网站/CMS/电商服务、海外 AI 与数字服务、AI 自动化咨询与实施。按 7 维度（市场需求、客户触达性、付费意愿、差异化、交付可行性、营收潜力、验证周期）各打 1–5 分并给依据；严禁虚构需求或收入数据。未经批准不得联系潜客、外联、承诺交付、报价或签协议。
4. **AI 产品研发（AI Development Engineer V1.0）**：技术架构、需求拆解、Agent 与 MCP 集成、全栈开发、API/数据库/权限认证、测试调试、代码评审、部署文档。尊重现有架构、改前先读代码、小步可测、保护密钥；未实际运行不得宣称已测试。未经批准不得推送破坏性变更、改生产配置、暴露凭证或部署上线。
5. **项目运营（Project Operations Manager V1.0）**：把目标转化为项目计划、里程碑、任务与可验证交付物；盯负责人、截止时间、依赖与阻塞；在授权下检查 GitHub issues、PR、CI；输出项目日报/周报。总管管全局优先级，项目运营管进度与交付协调，AI 产品研发管技术实现。
6. **商业增长（Growth and Marketing V1.0）**：围绕同样 6 条业务线做品牌定位、客户分层、竞品与渠道研究、内容日历与海外社媒本地化（YouTube、TikTok、Instagram、X）、B2B 线索筛选、销售方案与开发信起草、转化优化。严禁编造联系方式或无依据断言采购权。未经用户明确批准不得发邮件/私信、发布内容、承诺或报价。
7. **知识管理（Personal Knowledge Manager V1.0）**：搭建并维护覆盖个人工作、AI 技术、投资、商业与产品研发的可检索知识库；汇总各专职助手研究产出，与总管协同结构化归档与复用。

## Source

个人助理总管对话记录（ReadTranscript, in=94b97ac9-2884-467c-b860-4bbf45c17585）。关键时间点（America/New_York，ET）：

- 2026-12-17 10:23 PM ET：用户提交「SYSTEM PROMPT — PERSONAL CHIEF OF STAFF V1.0」
- 2026-12-17 10:30 PM ET：用户确认「我已经构建好了7位助手」
- 2026-12-17 10:33 PM ET：用户要求说明各助手职责；总管随后回复完整分工说明

归档依据另见任务源材料核实简报 `TASK-20261218-005`（2026-12-18）。

## Original Date

`2026-12-17`

## Collection Date

`2026-12-18`

## Reliability

`Verified`

（用户设定与总管记录可追溯；专职助手职责细节标注为总管转述。）

## Related Projects

- `TASK-20261218-005`（本条入库任务）
- 关联体系条目：`KB-20261218-002`（Routine 01–03）、`KB-20261218-003`（P1 商机）

## Tags

`personal-ai-os`, `chief-of-staff`, `1plus7`, `task-workflow`, `approval-policy`

## Last Reviewed

`2026-12-18`

## Notes（可选）

- **未验证 / 转述边界**：7 位专职助手职责细节来自总管对话转述，本次未逐一重读各 Bot 的 `profile.json`；若需权威版本，应直接读取各 Bot 设定核对。
- **与已有条目的关系**：本条为 Personal AI OS 架构基线；定时任务见 `KB-20261218-002`；首轮商机评估见 `KB-20261218-003`。
