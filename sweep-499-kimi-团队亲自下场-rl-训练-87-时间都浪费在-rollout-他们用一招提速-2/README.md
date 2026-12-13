# Kimi 团队亲自下场：RL 训练 87% 时间都浪费在 rollout，他们用一招提速 2×

> 房佳月圆解读 Moonshot Seer 论文（arXiv:2511.14617，2026-05-08）：同步 GRPO 里 rollout 占迭代时间 63-87%，Seer 利用同组响应长度/token 高度相关，用分块 rollout+全局 KV 池、scout 请求近似最长优先调度、同组兄弟响应做推测解码草稿，256×H800 上对 veRL 吞吐 +44-104%（最高 2.04×），且不引入异步的分布偏移。注意：结果绑 Mooncake/RDMA/自研 vLLM，无此基础设施收益会打折。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-499-kimi-团队亲自下场-rl-训练-87-时间都浪费在-rollout-他们用一招提速-2/

🔗 原文：https://zhuanlan.zhihu.com/p/2036535703292371579
