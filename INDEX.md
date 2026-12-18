# Knowledge Index

主检索索引。每条知识入库后，请在此表新增一行，并保持与知识记录文件一致。

| Knowledge ID | Title | Category | Reliability | Tags | Original Date | Last Reviewed | Link |
|--------------|-------|----------|-------------|------|---------------|---------------|------|
| KB-20261218-001 | Personal AI Operating System V1.0（1+7 助手架构与协作规范） | Personal operating system | Verified | personal-ai-os, chief-of-staff, 1plus7, task-workflow, approval-policy | 2026-12-17 | 2026-12-18 | [01-personal-operating-system/KB-20261218-001-personal-ai-os-1plus7.md](01-personal-operating-system/KB-20261218-001-personal-ai-os-1plus7.md) |
| KB-20261218-002 | Routine 01–03 定时任务配置与首轮试跑记录 | Personal operating system | Verified | routine, daily-brief, project-health-check, business-opportunity-discovery, trial-run | 2026-12-17 | 2026-12-18 | [01-personal-operating-system/KB-20261218-002-routines-01-03.md](01-personal-operating-system/KB-20261218-002-routines-01-03.md) |
| KB-20261218-003 | P1 商机评估：DTC 电商 AI 广告视频代制作与批量变体服务 | Business opportunities and customer insights | Partially Verified | p1-opportunity, dtc, ai-ad-video, done-for-you, routine-03 | 2026-12-17 | 2026-12-18 | [06-business-opportunities-and-customer-insights/KB-20261218-003-p1-dtc-ai-ad-video-service.md](06-business-opportunities-and-customer-insights/KB-20261218-003-p1-dtc-ai-ad-video-service.md) |

## 使用说明

1. 复制 [`templates/knowledge-record.md`](templates/knowledge-record.md) 填写完整记录。
2. 将文件保存到对应分类目录（`01-` … `08-`）。
3. 在上方表格追加一行，`Link` 指向该 Markdown 文件。
4. 定期复查：更新 `Last Reviewed` 与 `Reliability`。

### Knowledge ID 约定

格式：`KB-YYYYMMDD-001`（日期 + 当日序号）。

### Reliability 等级

- **Verified** — 已核实，可作决策依据
- **Partially Verified** — 部分核实，需交叉验证
- **Unverified** — 未核实，仅作线索
