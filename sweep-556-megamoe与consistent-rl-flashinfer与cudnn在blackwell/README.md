# MegaMoE与Consistent RL：FlashInfer与cuDNN在Blackwell/Rubin上的最新进展

> BBuf（2026-12-20发布，5赞/15收藏）精讲GPU MODE Lecture 123（NVIDIA FlashInfer/cuDNN团队）与FlashInfer博客：MegaMoE把MoE的dispatch→grouped GEMM→combine融合成大kernel、通信计算细粒度重叠，Rubin上宣称1.94–2.28倍加速；后半讲Consistent RL——rollout与训练引擎因batch改变归约顺序导致logprob不一致、污染GRPO重要性比，batch-invariant逐位可复现kernel如何以最小性能代价修掉。正对你的推理优化+后训练infra主线；属讲座/博客综合、数字为厂商自报且含未上市Rubin，深挖应回一手讲座与博客。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-556-megamoe与consistent-rl-flashinfer与cudnn在blackwell/

🔗 原文：https://zhuanlan.zhihu.com/p/2118093015675936870
