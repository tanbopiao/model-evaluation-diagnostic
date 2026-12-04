---
name: model-evaluation-diagnostic
description: 对智能体项目的模型评估体系做体检：金标集、回归测试、事实性核查是否齐备。
---

# 模型评估体检（Model Evaluation Diagnostic）

当用户要检查项目的模型评估是否成体系（有没有金标集、回归测试、事实性核查）时使用。只读扫描。

## 用法

```bash
python3 eval_diagnose.py <project_dir> [--json]
```

## 输出说明

生成报告目录下的 Markdown 与 JSON 报告；findings 带稳定编号与整改建议。
