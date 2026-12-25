## Open Source Contributions

<!-- contributions:start -->

[<img src="https://avatars.githubusercontent.com/u/109945100?s=64&v=4" width="24" height="24" align="center" alt="">](https://github.com/modelscope/evalscope)&nbsp; **[EvalScope](https://github.com/modelscope/evalscope)** &ensp;·&ensp; [3 merged PRs →](https://github.com/modelscope/evalscope/pulls?q=is%3Apr+is%3Amerged+author%3Afengqing2333)

ModelScope’s evaluation framework helps teams compare language and multimodal models, then measure inference latency and throughput under load.

**[#2561](https://github.com/modelscope/evalscope/pull/2561)** &nbsp; I fixed a scoring bug in MicroVQA, CCBench and MMBench that could mark correct answers wrong after choices were shuffled.

[<img src="https://avatars.githubusercontent.com/u/242732894?s=64&v=4" width="24" height="24" align="center" alt="">](https://github.com/flagos-ai/FlagGems)&nbsp; **[FlagGems](https://github.com/flagos-ai/FlagGems)** &ensp;·&ensp; [1 merged PR →](https://github.com/flagos-ai/FlagGems/pulls?q=is%3Apr+is%3Amerged+author%3Afengqing2333)

FlagGems provides Triton kernels for PyTorch operators so teams can run the same model code across different AI accelerators.

**[#10777](https://github.com/flagos-ai/FlagGems/pull/10777)** &nbsp; I fixed in-place division on strided tensors so dividing `x[:, ::2]` leaves the odd columns untouched.

[<img src="https://avatars.githubusercontent.com/u/19221939?s=64&v=4" width="24" height="24" align="center" alt="">](https://github.com/UKGovernmentBEIS/inspect_ai)&nbsp; **[Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai)** &ensp;·&ensp; [1 merged PR →](https://github.com/UKGovernmentBEIS/inspect_ai/pulls?q=is%3Apr+is%3Amerged+author%3Afengqing2333)

The UK AI Security Institute built Inspect to evaluate language models on tasks involving tool use, multi-turn conversations and automated scoring.

**[#7599](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7599)** &nbsp; I clarified the API documentation for `EvalStats.completed_at` so readers know that cancelled and failed runs also record an end time.

<!-- contributions:end -->
