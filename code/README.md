# Code Index

## 目录约定

| 目录 | 用途 | 命名 |
|---|---|---|
| `experiments/` | 自有研究实验 | `exp-{topic}/` |
| `reproductions/` | 论文复现 | `{paper-id}-{short-name}/` |
| `snippets/` | 公式、伪代码、小工具 | 自由命名 |

## 环境建议

```bash
python -m venv .venv
source .venv/bin/activate
pip install -U pip
```

## 索引

| id | 路径 | 对应论文 | 状态 |
|---|---|---|---|
| P007 | [`reproductions/P007-cawosched/`](reproductions/P007-cawosched/README.md) | [P007 CaWoSched](../papers/P007-2025-schweisgut-carbon-aware-workflow-scheduling2025/notes.md) | 已登记官方仓，待本地跑通 |
| — | `experiments/` | — | 待添加 |
| — | `snippets/` | — | 待添加 |

## 公开范围说明

- 仅提交可公开的代码与数据说明
- 不提交私有数据、内部参数、未脱敏结果
- 复现代码应链接到 `papers/` 中对应 `paper-id`

## 更新时间

2026-07-16
