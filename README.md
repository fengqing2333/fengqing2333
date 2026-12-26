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

### [ToolFit](https://github.com/fengqing2333/ToolFit) · 大模型工具调用可靠性

ToolFit trains and tests language models to decide when to call a tool, ask for missing details, or explain that no tool fits.

**缺少必填参数时，模型会追问，还是拿无关信息凑数？** 在一组含干扰编号的测试中，模型误调用工具 83 次，其中 **82 次**直接把干扰编号当成了缺失参数。

### [EvalFlow](https://github.com/fengqing2333/EvalFlow) · 大模型训练评测与回归分析

EvalFlow compares model checkpoints question by question and calculates how often a smaller test set would reverse their ranking.

**准确率没变，哪些题却答错了？** 在 OpenBookQA 上，Pythia-410M 的两个训练检查点都答对了 90 道题。逐题对比发现，**25 道从对变错，另有 25 道从错变对**，恰好相互抵消。
