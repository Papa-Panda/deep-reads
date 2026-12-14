# 浅谈 Test-Time Scaling 与免训练 RL（一）：Sampling

> sheriyuo（StepFun 后训练，2026-03 编辑）：RL 多半只是把基座分布磨尖（pass@1 升、pass@k 降），那能否不训练、直接从 RL 本应产出的分布里采样——Power Sampling 用 Metropolis-Hastings 采 p^α，作者的 ETS 从 KL 约束 RL 的闭式最优策略直接能量引导采样。Qwen3-1.7B 上 ETS 平均 51.01 胜 Best-of-N 48.90 与 RL 训练的 VRPO 46.40，但推理成本 30.6 倍，算力只是搬家没有消失。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-501-浅谈-test-time-scaling-与免训练-rl-一-sampling/

🔗 原文：https://zhuanlan.zhihu.com/p/2001982062979215914
