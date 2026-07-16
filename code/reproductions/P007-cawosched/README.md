# P007 · CaWoSched 复现入口

对应论文：[P007 notes](../../papers/P007-2025-schweisgut-carbon-aware-workflow-scheduling2025/notes.md)

| 项 | 内容 |
|---|---|
| 论文 | Carbon-Aware Workflow Scheduling with Fixed Mapping and Deadline Constraint (ICPP 2025) |
| DOI | https://doi.org/10.1145/3754598.3754673 |
| 官方代码 | https://github.com/KIT-EAE/CaWoSched |
| License | MIT |

## 说明

本目录**不 vendoring 上游源码**，只保留运行说明与实验笔记，避免重复维护。需要时：

```bash
cd code/reproductions/P007-cawosched
git clone https://github.com/KIT-EAE/CaWoSched.git upstream
cd upstream
chmod +x build.sh && ./build.sh
# 可执行文件：./deploy/multi_machine_scheduler
```

`upstream/` 已在根 `.gitignore` 中忽略（若未忽略，请勿提交上游整仓）。

## 快速运行（启发式）

```bash
./deploy/multi_machine_scheduler <DAG_file> <Mapping_file> <Setup_file>
```

示例数据见上游 `experiments/`。

## ILP（可选）

```bash
pip install gurobipy networkx matplotlib
cd ILP
python multiple_machines_no_freezing_hetero.py \
  --graph workflow.dag \
  --mapping mapping.txt \
  --setup setup.txt
```

需有效 Gurobi license。

## 输入约定（摘要）

1. **DAG**：`.dot`，节点 `weight`，边 `size`（通信量）
2. **Mapping**：处理器数 + 每处理器上的任务序列
3. **Setup**：deadline、绿电区间数、idle/work 功率、brown carbon cost、各区间绿电预算与区间边界

## 实验笔记

| 日期 | 做了什么 | 结果 / 备注 |
|---|---|---|
| 2026-07-16 | 登记官方仓库与复现入口 | 尚未本地编译 |

## 更新时间

2026-07-16
