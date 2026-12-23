# Mega MoE 超详细解析

> Rocket 逐 warp 拆 MegaMoE：把 EP 下 dispatch 的 all-to-all、专家 FFN 两次矩阵乘、SwiGLU 与 combine 融进单个 CUDA kernel，用 warp specialization 让通信与计算流水重叠，含 MegaMoEBuffer 双 ring buffer、round-robin 拉取、TMA/UMMA 流水与 epilogue 的 FP8 量化细节。正中你的 MoE 推理与 CUDA 底层线，是源码级解析而非新闻复读。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-572-mega-moe-超详细解析/

🔗 原文：https://zhuanlan.zhihu.com/p/2108289969450177221
