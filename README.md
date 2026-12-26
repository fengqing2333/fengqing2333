<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fengqing2333/fengqing2333/3c2cb371b494505985044aa4486af9f4fd5c312b/assets/banner-dark.svg">
  <img src="https://raw.githubusercontent.com/fengqing2333/fengqing2333/3c2cb371b494505985044aa4486af9f4fd5c312b/assets/banner-light.svg" alt="fengqing · Multimodal LLMs and Model Evaluation" width="100%">
</picture>

<img src="assets/beam.svg" width="100%" alt="">

## Open Source · 开源贡献

<!-- contributions:start -->

<table>
<thead><tr>
<th width="155" align="left">Project</th>
<th align="left">Project overview</th>
<th width="115" align="center">Merged&nbsp;PRs</th>
</tr></thead>
<tbody>
<tr>
<td width="155" align="left" valign="middle"><a href="https://github.com/modelscope/evalscope"><img src="https://avatars.githubusercontent.com/u/109945100?s=96&amp;v=4" width="32" height="32" align="middle" alt="EvalScope"></a>&nbsp;&nbsp;<strong><a href="https://github.com/modelscope/evalscope">EvalScope</a></strong></td>
<td align="left">ModelScope’s framework for benchmarking language and multimodal models and load testing inference services.<br><sub>魔搭社区的模型评测框架，用于比较语言模型和多模态模型的表现，并在并发请求下测量推理延迟和吞吐量。</sub></td>
<td align="center" valign="middle"><a href="https://github.com/modelscope/evalscope/pulls?q=is%3Apr+is%3Amerged+author%3Afengqing2333">3</a></td>
</tr>
<tr>
<td width="155" align="left" valign="middle"><a href="https://github.com/flagos-ai/FlagGems"><img src="https://avatars.githubusercontent.com/u/242732894?s=96&amp;v=4" width="32" height="32" align="middle" alt="FlagGems"></a>&nbsp;&nbsp;<strong><a href="https://github.com/flagos-ai/FlagGems">FlagGems</a></strong></td>
<td align="left">A Triton library that accelerates PyTorch operators across GPUs and other AI chips.<br><sub>基于 Triton 的高性能算子库，让同一套 PyTorch 模型代码能在多种 GPU 和 AI 芯片上加速运行。</sub></td>
<td align="center" valign="middle"><a href="https://github.com/flagos-ai/FlagGems/pulls?q=is%3Apr+is%3Amerged+author%3Afengqing2333">1</a></td>
</tr>
<tr>
<td width="155" align="left" valign="middle"><a href="https://github.com/UKGovernmentBEIS/inspect_ai"><img src="https://avatars.githubusercontent.com/u/19221939?s=96&amp;v=4" width="32" height="32" align="middle" alt="Inspect&nbsp;AI"></a>&nbsp;&nbsp;<strong><a href="https://github.com/UKGovernmentBEIS/inspect_ai">Inspect&nbsp;AI</a></strong></td>
<td align="left">The UK AI Security Institute’s framework for evaluating language models and AI agents.<br><sub>英国 AI 安全研究所开发的评测框架，支持构建多轮对话和工具调用任务，并对模型或智能体的表现自动评分。</sub></td>
<td align="center" valign="middle"><a href="https://github.com/UKGovernmentBEIS/inspect_ai/pulls?q=is%3Apr+is%3Amerged+author%3Afengqing2333">1</a></td>
</tr>
</tbody>
</table>

<!-- contributions:end -->

## Selected Projects · 精选项目

### [ToolFit](https://github.com/fengqing2333/ToolFit) — LLM Post-Training & Reliability Diagnostics for Tool Calling

End-to-end BF16 LoRA SFT, 6-layer execution scoring, paired cluster bootstrap, and causal subspace intervention for single-turn `call / clarify / unavailable` decisions on Qwen2.5-1.5B/3B. Isolates a data-mixing positional shortcut (reordering alone restores 5-seed group pass from 60.0% to 89.0%, beating 8× action-loss reweighting by 17.0 pp), while exposing residual distractor-ID copying (+18.33 pp false calls), seed divergence, and sensitivity-vs-specificity transfer gaps on BFCL and ToolACE subsets.<br>
<sub>面向大模型工具调用（调用 / 追问 / 不可用）的 BF16 LoRA 后训练与可靠性诊断框架。配套 6 层严格判分、配对簇 Bootstrap 与残差子空间干预，定位并量化了数据混合位置捷径（仅重排工具顺序即将 5 种子整组通过率由 60.0% 恢复至 89.0%），同时揭示了无关编号抄用、种子泛化分歧及公开基准迁移中的过度追问问题。</sub>

### [EvalFlow](https://github.com/fengqing2333/EvalFlow) — Checkpoint Evaluation, Regression Analysis & Sampling-Risk Workbench

Item-aligned evaluation and statistical reliability system for comparing LLM checkpoints across training stages, built with an exact multivariate hypergeometric sampling-risk engine, paired bootstrap / McNemar-Holm tests, and a durable single-GPU workbench (FastAPI, SQLite lease queue, SHA-256 shard verification, lm-evaluation-harness). Across 9 Pythia/SmolLM2 checkpoints (34,794 predictions), quantifies up to 20.72% ranking-reversal risk on 200-item subsamples and 10.0% hidden correctness flips under unchanged aggregate accuracy.<br>
<sub>面向大模型训练检查点的逐题回归分析与抽样风险量化系统。结合精确多元超几何抽样风险计算、配对显著性检验与单卡可恢复评测工作台（SQLite 租约队列、分片 SHA-256 校验），在 Pythia 与 SmolLM2 的 9 个检查点（34,794 条预测）上量化了 200 题抽样高达 20.72% 的排名反转风险及总分持平下的隐性正误翻转。</sub>
