# 细节拉满：MAI-Thinking-1 中的 RL 深度解读

> JustBeClaw（2026-06-04，109赞/170收藏）深拆微软 MAI-Thinking-1 的 RL 章节：35B激活/1T总参 MoE 从零训练，三位专家老师（STEM/Agentic/Helpfulness&Safety）并行训练后用自蒸馏合并再轻量 consolidation RL，核心配方是 GRPO+token级策略梯度、自适应熵控制与外层 ratio clip。正对你的 RL infra 主线——熵靠 clip 边界而非 loss 项、语言漂移当训推不一致的早期信号、异步 RL 的数值对齐与权重传输成本，都有公式、超参和消融。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-543-细节拉满-mai-thinking-1-中的-rl-深度解读/

🔗 原文：https://zhuanlan.zhihu.com/p/2045993107104208150
