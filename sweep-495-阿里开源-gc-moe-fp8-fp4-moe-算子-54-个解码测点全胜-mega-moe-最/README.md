# 阿里开源 GC-MoE：FP8/FP4 MoE 算子 54 个解码测点全胜 Mega MoE，最高提速 35.3%

> NeuralTalk 解读阿里 GC-MoE（arXiv:2611.04222，第三方解读非阿里原文，2026-12-10）：decode 小 batch 下 grouped GEMM 带宽受限、dispatch 延迟受限，两者塞进同一 persistent kernel 互相抢资源；GC-MoE 用 CUDA Green Contexts 把 SM 切成通信/计算两区并行重叠，54 个解码测点全胜 DeepGEMM Mega MoE（H20 均值1.188×、峰值1.353×；B300 均值约1.11-1.12×）。数字为论文自报、解读未复现，且文末汇总表与正文评测设置自相矛盾，只信正文 §6。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-495-阿里开源-gc-moe-fp8-fp4-moe-算子-54-个解码测点全胜-mega-moe-最/

🔗 原文：https://zhuanlan.zhihu.com/p/2114515313094047289
