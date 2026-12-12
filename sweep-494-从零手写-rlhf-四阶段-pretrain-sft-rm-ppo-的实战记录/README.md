# 从零手写 RLHF 四阶段：Pretrain → SFT → RM → PPO 的实战记录

> limerence 手写字符级 LLaMA（约9.5M参数）串完 Pretrain→SFT→RM→PPO 的失败复盘：PPO 把 SFT 学到的停机行为抹掉（EOS率58/60→6/60），根因定位为该实现里 KL 惩罚实际失去控制（advantage 入口 detach + advantage 归一化，beta 放大1000倍无趋势），优化退化为对弱 RM（held-out仅64.6%）的无约束刷分，RM 的捷径是偏好更长续写。玩具规模、RM 域不匹配未解、且 detach 本是 PPO 常规做法——结论是实现特定的，不是 KL 惩罚普遍失效；价值在跨阶段接口的静默失败清单。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-494-从零手写-rlhf-四阶段-pretrain-sft-rm-ppo-的实战记录/

🔗 原文：https://zhuanlan.zhihu.com/p/2093725043406660747
