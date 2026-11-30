# 训练infra笔记26：上下文并行 CP——All-Gather KV 与 Ulysses 的数据流、反向通信和显存实测

> 炼金术士的训练 infra 笔记第 26 篇（2026-11-09）：从第一性原理拆解上下文并行 CP 的两种机制——All-Gather KV 按 query token 分工、Ulysses 按 head 分工——给出通信量公式、反向梯度路由、8×H100 实测显存与步时，并对照 TorchTitan 实现。长上下文训练的硬核实战参考。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-417-训练infra笔记26-上下文并行-cp-all-gather-kv-与-ulysses-的数据/

🔗 原文：https://zhuanlan.zhihu.com/p/2103420184694354054
