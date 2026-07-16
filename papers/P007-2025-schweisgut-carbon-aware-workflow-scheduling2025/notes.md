# Carbon-Aware Workflow Scheduling with Fixed Mapping and Deadline Constraint

- **paper-id**: P007
- **year**: 2025
- **side**: compute
- **authors**: Schweisgut, Dominik and Benoit, Anne and Robert, Yves and Meyerhenke, Henning
- **venue**: Proceedings of the 54th International Conference on Parallel Processing (ICPP '25)
- **link**: https://doi.org/10.1145/3754598.3754673
- **doi**: 10.1145/3754598.3754673
- **code**: https://github.com/KIT-EAE/CaWoSched
- **bibtex-key**: `schweisgutCarbonAwareWorkflowScheduling2025`

## 一句话总结

在**固定映射**与**硬 deadline**约束下，对异构多处理器系统上的工作流（DAG）做碳感知调度，最小化碳排放（绿色电预算外的 brown 碳成本）。

## 问题与动机

- 碳感知计算常关注何时跑任务以匹配低碳/绿电时段，但工作流有依赖与 deadline。
- 本文设定：**任务到处理器的映射已给定**，决策是何时启动各任务，使在 deadline 内完成，并尽量利用绿电、减少碳成本。
- 平台：异构多处理器（含不同 idle/work 功率）；绿电预算按时间区间分段给定。

## 方法

官方框架名：**CaWoSched**（[KIT-EAE/CaWoSched](https://github.com/KIT-EAE/CaWoSched)）

| 组件 | 说明 |
|---|---|
| 启发式族 | `slack` / `pressure` 打分，可加区间细化 `R`、功率异构权重 `W`、局部搜索 `LS` |
| 精确解 | 小规模实例的 ILP（Python + Gurobi） |
| 输入 | DAG（`.dot`）、Mapping（`.txt`）、Setup（deadline、绿电区间预算、功率参数） |

主要启发式变体：`slack(-LS)`、`press(-LS)`、`slackR(-LS)`、`pressR(-LS)`、`slackW(-LS)`、`pressW(-LS)`、`slackWR(-LS)`、`pressWR(-LS)`。

## 关键结论

TODO（精读实验章节后补：相对基线的碳成本降幅、deadline 可行性、算法运行时间）

## 可复现要点

- **代码**：https://github.com/KIT-EAE/CaWoSched（MIT）
- **本地复现说明**：`code/reproductions/P007-cawosched/README.md`
- **依赖**：C++17 + CMake（启发式）；可选 Python + Gurobi + NetworkX（ILP）
- **关键假设**：映射固定；绿电预算分区间恒定；超出绿电部分按 brown carbon cost 计费；需满足 deadline

## 与本研究的关联

- 属 **算力侧 carbon-aware scheduling**，与 P004 / P006 同线，但对象是 **DAG 工作流 + 固定映射 + deadline**。
- 可对比点：时间灵活性如何建模；绿电/碳信号如何进入目标；与电网侧需求响应（P009）或能数协同（P012）的接口是否仅为「时间窗」信号。
- 后续：若扩展到算电协同，可把 Setup 中的绿电区间换成动态碳强度/电价曲线。

## 相关代码

- 官方：https://github.com/KIT-EAE/CaWoSched
- 本仓库复现入口：`code/reproductions/P007-cawosched/`

## TODO

- [ ] 精读全文方法与符号表
- [ ] 本地 clone 并跑通 `experiments/` 示例
- [ ] 与 P006（负载整形）横向对比表
- [ ] 记录能否用真实电网碳强度曲线替换 setup 绿电预算

## 更新时间

2026-07-16
