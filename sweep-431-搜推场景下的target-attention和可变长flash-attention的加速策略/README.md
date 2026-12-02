# 搜推场景下的Target-Attention和可变长Flash-attention的加速策略

> 搜推场景下 Target Attention 与可变长 attention 的 Triton 加速实战：拆解常规 flash-attn 算访比低的根因，给出两阶段切分核与不做 flatten 的 varlen 核，A10 实测约 10 倍加速，还附一个 SDPA 免费午餐技巧。做推理优化与 FlashAttention 的人值得精读。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-431-搜推场景下的target-attention和可变长flash-attention的加速策略/

🔗 原文：https://zhuanlan.zhihu.com/p/1939818412491641816
