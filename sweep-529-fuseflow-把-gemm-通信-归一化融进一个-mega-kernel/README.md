# FuseFlow：把 GEMM、通信、归一化融进一个 mega kernel

> 想飞的石头（2026-12-12，34赞/59收藏）解读 FuseFlow（arXiv:2612.16414）：把 GEMM+ReduceScatter+Norm+AllGather 融进一个 mega kernel，用长 MLP GEMM 覆盖短投影藏不住的 TP 通信，算子级最高 1.80×、端到端吞吐最高 1.31×（8×Hopper、TP8、SGLang）。正合你推理优化/CUDA 底层主线，尤其 rank-interleaved swizzle 与 chunk 级通信两个主要增益来源；注意仅节点内 Multimem、小 M decode 需回退、代码尚未开源。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-529-fuseflow-把-gemm-通信-归一化融进一个-mega-kernel/

🔗 原文：https://zhuanlan.zhihu.com/p/2115183685376927164
