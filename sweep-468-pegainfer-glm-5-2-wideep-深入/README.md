# Pegainfer: GLM-5.2 WideEP 深入

> SuSun 对 Pegainfer 服务 GLM-5.2 的实测拆解：单台 GB300 NVL72、FP8 下扫 EP4–EP64，解码峰值在 EP16（1657.5 tok/s），宽 EP 的真正收益是 KV 缓存预算（70k-token 并发会话 45→66），代价是每步 75 组 dispatch/combine 等最慢 rank；无 coordinator 设计 + Pegaflow RDMA 做 P/D 分离。做推理优化与 MoE 并行的人值得精读。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-468-pegainfer-glm-5-2-wideep-深入/

🔗 原文：https://zhuanlan.zhihu.com/p/2113259021021009766
