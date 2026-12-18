# RL 修炼第十弹 · KL 散度估计器：k1、k2、k3

> 大海无量（2026-11-18，6赞/5收藏）把 k1/k2/k3 讲透：估 KL 的值和估它的梯度是两件事，值无偏与梯度正确不可兼得——k2 为梯度而生、k3 为监控统计而生。直接对你 RL 配方主线：GRPO 把 k3 放 loss 实际优化的是前向 KL、PPO-RLHF 把 k1 放 reward 才无偏，且 k3-in-reward 会崩（引 Shah et al.）；另含 LoongSage 四分布（πθ/π_old/μ/π_ref）与 train-inference mismatch 的代码对照。注意是综述合成、实证引自他人论文，k2 值偏差与 k3 尾部方差爆炸都须留意。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-536-rl-修炼第十弹-kl-散度估计器-k1-k2-k3/

🔗 原文：https://zhuanlan.zhihu.com/p/2106490413578297425
