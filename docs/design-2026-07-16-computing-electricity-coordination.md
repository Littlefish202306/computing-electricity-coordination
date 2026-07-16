# Design: Computing–Electricity Coordination Research Repo

## 背景

构建算电协同方向的论文阅读与代码总结仓库，支持后续研究工作。

## 已确认方案（Scheme A）

- **位置**：公开仓库 `computing-electricity-coordination` + 本地 `ai-knowledge/02-research/computing-electricity-coordination/` 入口
- **范围**：双向算电协同（算力侧 + 电力侧 + 联合优化）
- **组织**：论文与代码分轨（`papers/` + `code/`），`paper-id` 互链

## 目录结构

```text
computing-electricity-coordination/
  README.md
  literature-review.md
  open-questions.md
  references.md
  papers/
    README.md
    _template/notes.md
    P001-.../notes.md
  code/
    README.md
    experiments/
    reproductions/
    snippets/
  docs/
    design-2026-07-16-computing-electricity-coordination.md
```

## 公开 / 私有边界

| 内容 | 公开仓库 | 本地 ai-knowledge |
|---|---|---|
| 阅读笔记（自写） | ✅ | ✅ 可同步 |
| 文献元数据 + DOI | ✅ | ✅ |
| PDF 原文 | ❌ | ✅ 本地 Zotero |
| bib4llm 全文转换 | ❌ | ✅ 本地索引 |
| 未发表草稿 / 内部资料 | ❌ | ✅ |
| 可公开代码 | ✅ | 链接引用 |

## paper-id 规则

- 格式：`P001`, `P002`, …
- 目录名：`{paper-id}-{year}-{slug}`
- 代码复现：`code/reproductions/{paper-id}-{short-name}/`

## Side 分类

- `compute`：数据中心 / 算力调度 / 碳感知计算
- `grid`：电力系统 / 充电基础设施 / 规划调度
- `joint`：算电联合优化 / 双向互动

## 更新时间

2026-07-16
