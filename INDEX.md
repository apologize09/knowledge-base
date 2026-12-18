# Knowledge Index

主检索索引。每条知识入库后，请在此表新增一行，并保持与知识记录文件一致。

| Knowledge ID | Title | Category | Reliability | Tags | Original Date | Last Reviewed | Link |
|--------------|-------|----------|-------------|------|---------------|---------------|------|
| — | （尚无条目） | — | — | — | — | — | — |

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
