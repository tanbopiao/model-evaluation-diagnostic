# Model Evaluation Diagnostic

> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准
Free, read-only health-check for answer-quality governance: does the project
measure whether its AI is actually right — before and after every change?

Part of the [Huodou diagnostic package family](https://www.huodouai.com/sop-demo/)
(11 packages covering memory, environment, SOP, cost, retrieval, trust,
drift, injection, latency, evaluation and integration reliability).


## Agent 一键接入

给智能体/Agent 用的最短路径：

```bash
# 1. 安装
git clone https://github.com/tanbopiao/model-evaluation-diagnostic.git && cd model-evaluation-diagnostic

# 3. 验证（从源码克隆本仓后）
# 见 README 快速开始
```

完整自装手册（环境确认 → 安装 → 接入方式 → 验证 → 常见问题）见 **[docs/agent-setup.md](docs/agent-setup.md)**；何时用哪个组件见根目录 `SKILL.md`。
## Why

Most agent projects ship prompt, model and retrieval changes with **zero
quality measurement**. Regressions reach users unnoticed — in operations,
finance or healthcare, users act on confident wrong answers. This tool
audits whether the project can even detect a quality drop.

## What it checks

| Finding ID | Severity | What it means |
|---|---|---|
| `EV-NO-EVAL-SET` | high | No golden/eval set — every release is a guess |
| `EV-NO-REGRESSION-TEST` | medium | No CI or scheduled job re-checks answer quality |
| `EV-NO-HALLUCINATION-CHECK` | medium | No factuality/faithfulness sampling |
| `EV-NO-VERSION-PIN` | medium | Unpinned model refs — provider can swap behavior server-side |
| `EV-NO-HUMAN-REVIEW` | low | No human spot-check workflow |
| `EV-NO-A-B` | low | No A/B or shadow traffic for changes |
| `EV-STACK-OK` / `EV-NO-STACK` | info | LLM stack detected / not detected |

## Quick start

```bash
python eval_diagnose.py /path/to/your/agent/project
```

Report written to `eval_diag_reports/model_evaluation_report.md` (and `.json`).

## Prove the fix worked

```bash
python eval_diagnose.py /path/to/project --compare eval_diag_reports/model_evaluation_report.json
```

Diffs by stable finding ID: resolved / new / persisting / severity changes.
Acceptance criterion: **high-severity findings N → 0**. Pair with
[Drift Watch](https://www.huodouai.com/whitepaper/drift-watch-package-20261125.html)
to keep it there.

## Privacy

Read-only, offline, standard library only. The report contains no secret
values and no file contents. Python 3.8+.

## Send the report back

Email it to **195162494@qq.com** (individuals and companies welcome) for a
written evaluation-governance proposal: golden set design, CI wiring,
faithfulness sampling.

## License

MIT — see [LICENSE](LICENSE).

## MCP / Skill 封装

- **MCP**：`pip install mcp && python mcp_server.py`（stdio 传输），暴露只读体检工具；门面依赖 `mcp>=1.0`，诊断内核保持纯标准库。
- **Skill**：仓库根目录带 `SKILL.md`（Agent Skills 格式），可直接挂入支持技能的智能体。

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope 作品页</a></p>
<!-- PORTAL:END -->


## Contact / 联系

- Email: [195162494@qq.com](mailto:195162494@qq.com)
- Website / 官网: [huodouai.com](https://www.huodouai.com)


## FAQ

**What is model-evaluation-diagnostic?**
Model Evaluation Diagnostic (model-evaluation-diagnostic) — Free, read-only health-check for answer-quality governance: does the project measure whether its AI is actually right — . It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.
