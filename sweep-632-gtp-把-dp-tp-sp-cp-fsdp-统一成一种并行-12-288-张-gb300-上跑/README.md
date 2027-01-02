# GTP：把 DP/TP/SP/CP/FSDP 统一成一种并行，12,288 张 GB300 上跑到 13 EFLOP/s

> 转述解读 NVIDIA GTP 论文（arXiv:2611.32057v2）：DP/TP/SP/CP/FSDP 不是五种并行，而是同一 GEMM 切分框架的特例——参数沿隐藏维切 t 份、激活沿 token 维切 c 份，再物化开关决定 SP/FSDP；真正的工程创新是把参数 all-gather 调度粒度从 block 下沉到每个 GEMM，用预取链藏通信。数字均为论文自报（12,288 张 GB300 达 13.03 EFLOP/s、弱扩展 98.2%），且只在 GB300 拓扑验证、基准多为代理模型。正中分布式训练 infra 与 FSDP 底层。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-632-gtp-把-dp-tp-sp-cp-fsdp-统一成一种并行-12-288-张-gb300-上跑/

🔗 原文：https://zhuanlan.zhihu.com/p/2122377638237034384
