# moe架构的post-training难点与经验分享

> MoE 后训练的实战经验贴：从第一性原理讲门控与负载均衡（aux_loss vs aux_loss_free），给出 aux_loss 权重 0.001 的甜点、RL 阶段路由不一致与专家漂移的放大机制及 Routing Replay（R2/R3）解法，以及 EP/ETP 并行选型经验。做 MoE 后训练与 RL infra 的人值得精读。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-452-moe架构的post-training难点与经验分享/

🔗 原文：https://zhuanlan.zhihu.com/p/2018018879109091590
