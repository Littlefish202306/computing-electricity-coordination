# Computing–Electricity Coordination

算电协同（Computing–Electricity Coordination）研究仓库：论文阅读笔记、文献索引与代码实验。

本仓库聚焦 **算力侧**（数据中心 / AI 算力负荷、碳感知计算、需求响应）与 **电力侧**（源网荷储、机组组合、可再生消纳、电力市场）之间的 **双向协同**。

## 仓库定位

| 轨道 | 目录 | 内容 |
|---|---|---|
| 论文 | `papers/` | 按 `paper-id` 组织的阅读笔记 |
| 代码 | `code/` | 实验、复现、算法片段 |
| 综述 | 根目录 | 横向综述与开放问题 |

## 快速入口

- [文献总表](references.md)
- [论文索引](papers/README.md)
- [代码索引](code/README.md)
- [文献综述](literature-review.md)
- [开放问题](open-questions.md)

## 阅读路线（建议）

1. **综述入门**：`P002` Vasques 2019 → `P004` Carbon Explorer 2023
2. **算力–电网协同**：`P006` Hall 2025 → `P012` Liu 2026 → `P010` Jahanshahi 2026
3. **充电站 / 需求响应**：`P003` Duan 2022 → `P009` Chen 2026 → `P015` Zhang 2026
4. **电力侧优化**：`P013` Xu 2026 → `P011` Li 2026

## 使用约定

- 每篇论文使用固定 `paper-id`（如 `P004`），笔记目录与代码目录通过 id 互链
- **不提交 PDF**；原文请通过 DOI / arXiv 链接访问
- 笔记以 **自己的阅读总结** 为主，摘要仅作索引辅助
- 代码分三类：`experiments/`（自有实验）、`reproductions/`（论文复现）、`snippets/`（公式/伪代码）

## 与本地知识库的关系

- 本地完整工作区（含 Zotero、PDF、未公开草稿）：私有 `ai-knowledge` 仓库
- 本公开仓库：仅同步 **可公开分享** 的笔记、索引与代码

## License

笔记与自写代码：MIT（如目录内另有说明以子目录为准）。引用论文请遵循原出版方版权与引用规范。
