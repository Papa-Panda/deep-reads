# 解读RL中的权重更新（一）：从NCCL走向RDMA

> 源码级拆解 LMSys/SGLang/Miles 的 RDMA 权重同步：R-Fork 冷启动拉权重与 P2P Update 热更新共用 TransferEngine，trainer 按目标 rank 切 shard 直写、免 NCCL 全量广播，Kimi-K2 1T 同步 53s→7.2s（7.37×）。正合你 RL infra 主线，尤其 ParallelismContext 在 CPU 造虚拟 SGLang rank、ParameterMapper 的 fused/expert 映射与小模型反而变慢的固定开销边界。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-525-解读rl中的权重更新-一-从nccl走向rdma/

🔗 原文：https://zhuanlan.zhihu.com/p/2034351336293130889
