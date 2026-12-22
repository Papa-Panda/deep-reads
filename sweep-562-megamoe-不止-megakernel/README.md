# MegaMoE 不止 MegaKernel

> 朱翼（2026-07-15编辑，113赞/162收藏）横向拆四家同名Mega系统：DeepSeek MegaMoE统一dispatch到专家GEMM到combine、Moonshot MoonEP用动态冗余专家治路由倾斜、字节ByteScale做EP-centric训练系统、阿里MEGA-Kernel四阶段端到端推理。核心判断是Mega不是一种技术而是把优化边界从kernel扩大到通信加调度加计算，正对你的推理优化与MoE infra线；属综述解读无原创benchmark，各家数字硬件模型不同不可直接横比，须回原文与所链论文核对。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-562-megamoe-不止-megakernel/

🔗 原文：https://zhuanlan.zhihu.com/p/2061030607040390226
