<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="fengqing · AI Evaluation and Inference Systems" width="100%">
</picture>

<p align="right">
  <a href="https://github.com/search?q=author%3Afengqing2333+is%3Apr+is%3Apublic+-user%3Afengqing2333&amp;type=pullrequests">Public PRs</a> ·
  <a href="https://github.com/fengqing2333?tab=repositories">Repositories</a> ·
  <a href="https://github.com/fengqing2333/ToolFit">ToolFit</a> ·
  <a href="https://github.com/fengqing2333/EvalFlow">EvalFlow</a>
</p>

<img src="assets/beam.svg" width="100%" alt="">

## Open Source · 开源贡献

<!-- contributions:start -->

<table>
<thead><tr>
<th width="155" align="left">Project</th>
<th align="left">Contribution scope</th>
<th width="115" align="center">Merged&nbsp;PRs</th>
</tr></thead>
<tbody>
<tr>
<td width="155" align="left" valign="middle"><a href="https://github.com/modelscope/evalscope"><img src="https://avatars.githubusercontent.com/u/109945100?s=96&amp;v=4" width="32" height="32" align="middle" alt="EvalScope"></a>&nbsp;&nbsp;<strong><a href="https://github.com/modelscope/evalscope">EvalScope</a></strong></td>
<td align="left">Multimodal scoring, streaming requests and remote task limits<br><sub>多模态评分、流式请求参数与远程任务数量限制</sub></td>
<td align="center" valign="middle"><a href="https://github.com/modelscope/evalscope/pulls?q=is%3Apr+is%3Amerged+author%3Afengqing2333">3</a></td>
</tr>
<tr>
<td width="155" align="left" valign="middle"><a href="https://github.com/flagos-ai/FlagGems"><img src="https://avatars.githubusercontent.com/u/242732894?s=96&amp;v=4" width="32" height="32" align="middle" alt="FlagGems"></a>&nbsp;&nbsp;<strong><a href="https://github.com/flagos-ai/FlagGems">FlagGems</a></strong></td>
<td align="left">In-place division on non-contiguous PyTorch tensors<br><sub>非连续张量的原地除法与步长处理</sub></td>
<td align="center" valign="middle"><a href="https://github.com/flagos-ai/FlagGems/pulls?q=is%3Apr+is%3Amerged+author%3Afengqing2333">1</a></td>
</tr>
<tr>
<td width="155" align="left" valign="middle"><a href="https://github.com/UKGovernmentBEIS/inspect_ai"><img src="https://avatars.githubusercontent.com/u/19221939?s=96&amp;v=4" width="32" height="32" align="middle" alt="Inspect&nbsp;AI"></a>&nbsp;&nbsp;<strong><a href="https://github.com/UKGovernmentBEIS/inspect_ai">Inspect&nbsp;AI</a></strong></td>
<td align="left">API documentation for evaluation end times<br><sub>明确评测成功、取消或失败时的结束时间记录规则</sub></td>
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
