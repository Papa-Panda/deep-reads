# （二）从零训练 Agentic RL: 手搓完整Rollout&Train代码

> 大海无量手搓单卡 GRPO 全链路（Qwen3-0.6B + 可验证算术游戏）：rollout、组内优势、只对 response 算 loss、权重同步回采样器全自己写，不用 vLLM/TRL/veRL。最值得看的是精度坑——lr 1e-6 的更新量远小于 bf16 间距、主权重必须 fp32，否则更新被静默舍入为零；rollout/train log-prob 平均差约 0.01 nat 也会影响重要性比。玩具任务、数字是示例演算，价值在把框架藏起来的边界摊开。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-487-二-从零训练-agentic-rl-手搓完整rollout-train代码/

🔗 原文：https://zhuanlan.zhihu.com/p/2114673332566111998
