# 简单谈谈K3的MoE和Attention

> 苏剑林（科学空间，编辑于2026-08-10，761赞同/858收藏）拆 K3 架构的 MoE 与 MLA 两块：SiTU-GLU 压 SwiGLU 异常值、LatentMoE 升维前只留一个 RMS Norm、QB 分位数均衡治负载不均，并论证与 KDA 混合时 MLA 仍近乎最优、NoPE 因 KDA 自带位置编码。正对你的 MoE/推理优化线；属架构解读，数字以原文实验为准。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-570-简单谈谈k3的moe和attention/

🔗 原文：https://zhuanlan.zhihu.com/p/2070317627805849262
