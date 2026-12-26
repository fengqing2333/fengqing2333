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

### [ToolFit](https://github.com/fengqing2333/ToolFit) · Reliable tool calling

When should a model call a tool, ask for missing information, or explain that no tool fits? ToolFit tests all three decisions and isolates how tool order affects them.

在 Qwen2.5-1.5B 的一组有位置偏差的训练数据上，仅调整工具顺序后重新训练，主测整组通过率从 **60% 提升到 89%**。常规基线为 87.8%，3B 模型未复现同等幅度的提升。

### [EvalFlow](https://github.com/fengqing2333/EvalFlow) · Checkpoint comparison

How often does a small evaluation set rank two checkpoints in the wrong order? EvalFlow compares predictions question by question and computes the exact probability of a ranking reversal.

在 ARC-Easy 上固定 Pythia-410M 的预测结果，从 2,366 道题中随机抽取相同的 200 道题。将 143k 步检查点分别与 10k、50k 步比较，排名反转概率分别为 **2.44% 和 20.72%**。
