# REINFORCE-K：十行 PyTorch，让大模型异步 RL 训练不再崩

> 初七9527（2026-12-16，26赞/46收藏）解读 NVIDIA REINFORCE-K：异步 RL 的 rollout 与 learner 概率不一致来自权重滞后+kernel 差异，旧办法靠截断/掩码牺牲无偏性；它保留不截断重要性采样，只加一项反向 KL 惩罚 β·½(log w)² 压方差，约十行、无需参考模型与 kernel 对齐。正合你 RL infra 主线：65k 终端 agent 47.5%→62.2%，推理任务与 TII 打平且 KL 全程稳在 3–4e-4；注意 β 无敏感性消融、数字取 best checkpoint。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-531-reinforce-k-十行-pytorch-让大模型异步-rl-训练不再崩/

🔗 原文：https://zhuanlan.zhihu.com/p/2116875020832195978
