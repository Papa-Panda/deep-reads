# RL修炼第十二弹:Score Centering（1.7万字详细学习版）

> RLLM 的 1.7 万字论文精讲：Together AI 的 Score Centering（arXiv:2609.20807）——训推不一致 TIM 会让策略梯度多出一项“均值奖励 × 期望 score”的漂移，把训练器蒸馏向采样器并在同步反馈环里滚雪球；解法是每 token 减掉采样器下的期望 score，漂移精确抵消、无超参、无 ratio，Qwen3-30B 在 INT8+INT4 采样下准确率 30% 对 TIS 的 12%。GRPO/RL 配方与训推一致性问题的硬核一手拆解。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-423-rl修炼第十二弹-score-centering-1-7万字详细学习版/

🔗 原文：https://zhuanlan.zhihu.com/p/2109022632423309538
