# vLLM × Mooncake：用分布式 KV Cache Pool 服务大规模 Agentic 推理

> vLLM 官方文章：分析 610 条真实 Codex/GPT-5.4 agentic trace，发现上下文 12K 涨到 80K 但每轮新增仅约 2,242 token、输入输出比 131:1，共享前缀复用是关键；本地 KV offload 受容量逐出与跨实例 miss 制约，于是用 Mooncake Store 做集群级分布式 KV Cache Pool，GPUDirect RDMA 零拷贝传输，实测吞吐 3.8x、P50 TTFT 降 46x、命中率 1.7%→92.2%。做推理优化与 Agent infra 的人必读的一手实战。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-425-vllm-mooncake-用分布式-kv-cache-pool-服务大规模-agentic-推/

🔗 原文：https://zhuanlan.zhihu.com/p/2037134159764838388
