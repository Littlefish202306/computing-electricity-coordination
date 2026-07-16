# Literature Review

## 1. 主题边界

算电协同在本仓库中涵盖三条交叉线：

1. **算力负荷作为灵活资源**：数据中心 / GPU 集群通过时空迁移、批处理调度、需求响应参与电网平衡
2. **电力系统接纳算力负荷**：充电站、可再生消纳、机组组合、市场机制下的负荷建模
3. **联合优化**：碳强度信号、电价信号、电网约束与计算 SLA 同时进入决策

## 2. 算力侧（Compute-side）

| paper-id | 关键词 | 代表问题 |
|---|---|---|
| P002 | DC energy efficiency, DR | 中小数据中心能效与需求响应综述 |
| P004 | Carbon-aware datacenter | 24/7 可再生供能下的容量配置与调度 |
| P006 | Carbon-aware computing | 带性能保证的负载整形与任务放置 |
| P007 | Workflow scheduling · [CaWoSched](https://github.com/KIT-EAE/CaWoSched) | 固定映射与 deadline 下的碳感知工作流 |

## 3. 电力侧（Grid-side）

| paper-id | 关键词 | 代表问题 |
|---|---|---|
| P003 | EV fast charging | 竞争性环境下快充服务商规划 |
| P005 | Hybrid RES + DR | 风光储快充站与需求响应 |
| P009 | SCDR | 空间耦合需求响应与 FCS 负荷 |
| P011 | Green hydrogen | 可再生共址制氢调度 |
| P013 | L2O + UC | 多时间尺度机组组合 |
| P014 | Charging upgrade | 充电站升级时机经济性 |
| P015 | Robust planning | 充电站鲁棒规划 |

## 4. 协同 / 联合（Joint）

| paper-id | 关键词 | 代表问题 |
|---|---|---|
| P001 | DC demand response | 数据中心主动需求响应双赢机制 |
| P008 | AI DC + smart grid | 下一代 AI 数据中心与智能电网交互 |
| P010 | GPU DC + regulation | GPU 数据中心与电网调频服务协同 |
| P012 | Energy-data co-opt | 动态碳强度下的能数协同优化 |

## 5. 初步横向对比（TODO 持续更新）

| 维度 | 算力侧重 | 电力侧重 | 联合优化 |
|---|---|---|---|
| 决策变量 | 任务放置、迁移、defer | 充放电、机组、规划 | 双层 / 联合调度 |
| 不确定性 | 作业到达、SLA | RES、负荷、价格 | 两者兼有 |
| 信号 | 碳强度、电价 | 电价、碳价、约束 | 多信号耦合 |
| 评价指标 | tail latency, carbon cost | cost, curtailment | 多目标 Pareto |

## 6. 研究缺口（草案）

- [ ] 算力负荷不确定性（AI 训练 / 推理 burst）如何进入电力侧 SCDR 模型
- [ ] 碳强度信号与电价信号在多数据中心场景下的可转移性边界
- [ ] GPU 数据中心参与调频时的性能–碳–收益三目标权衡
- [ ] 充电站空间灵活性与数据中心时间灵活性联合调度

## 更新时间

2026-07-16
