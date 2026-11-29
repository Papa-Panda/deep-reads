# 乱谈kernel之优化KimiK31 DSA至1000+TFLOPS

> 是小肖啊（2026-11-27）手搓 FlashMLA：为 Kimi K3.1 的 DSA decode 写了原生 96 头、零 metadata 的 2-CTA 算子，再把第 3 级 KV 流水叠进闲置的 Q 暂存空间，长 topk 跑到 1011 TFLOPS（B300 峰值 56.7%）；从 TMEM/SMEM 硬件约束一路讲到对照实验定位瓶颈，是稀疏注意力 + Blackwell 内核的硬核实战拆解。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-412-乱谈kernel之优化kimik31-dsa至1000-tflops/

🔗 原文：https://zhuanlan.zhihu.com/p/2110013873134871538
