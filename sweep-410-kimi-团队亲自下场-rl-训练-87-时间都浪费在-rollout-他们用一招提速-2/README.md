# Kimi 团队亲自下场：RL 训练 87% 时间都浪费在 rollout，他们用一招提速 2×

> 房佳月圆精读 Moonshot 的 Seer 论文（arXiv:2511.14617）：同步 RL 里 rollout 占 63–87% 时间，根因是并发–显存两难与长尾；Seer 用分块 rollout、侦察兵调度、组级推测解码三招把吞吐最高提 2.04×，且保持严格同步语义。RL rollout 优化的完整拆解，直接对上他的 RL 训练工作。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-410-kimi-团队亲自下场-rl-训练-87-时间都浪费在-rollout-他们用一招提速-2/

🔗 原文：https://zhuanlan.zhihu.com/p/2036112500299650576
