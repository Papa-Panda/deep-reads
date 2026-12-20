# PD Next：重构长上下文稀疏MoE的Prefill与Decode

> BBuf（2026-12-19发布，3赞/7收藏）精讲一篇稀疏MoE服务论文：长上下文多轮Agent负载下瓶颈从算力变成有效KV容量，常规PD分离重复专家权重又切碎KV池，PD Next用2P2D4F布局、跨8卡全局KV池和CUDA Graph边界抢占，在GLM-5.3 744B回放里做到最强1P1D基线约1.73倍输出吞吐。正对你的推理优化与Agent infra主线，roofline建模和适用边界都讲得硬；但数据是论文自报、硬件匿名、模型为预发布版本，绝对数字当论文宣称看。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-550-pd-next-重构长上下文稀疏moe的prefill与decode/

🔗 原文：https://zhuanlan.zhihu.com/p/2117940025748988329
