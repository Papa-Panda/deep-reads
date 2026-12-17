# 推理引擎已死：把任意 PyTorch 模型自动变成高速推理系统

> Sunt（2026-12-16，128赞）：InferGen（arXiv:2612.18018）不改模型源码，从普通全序列 PyTorch forward 自动推导增量 decode 与持久状态——算子三分类、历史读转 cache、scan 用符号分解压成 O(1) 递推，再生成 vLLM/SGLang 等后端适配。正合你推理优化与后训练主线：新架构/RL 变体不用等引擎适配、也不怕手写 KV 逻辑与训练不一致。注意数字缺条件：成熟模型与手写 vLLM 几何平均 1.00x、无原生支持模型最高 789.1 倍但未给基线/硬件/负载，量化与多卡并行文中未述。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-524-推理引擎已死-把任意-pytorch-模型自动变成高速推理系统/

🔗 原文：https://zhuanlan.zhihu.com/p/2116508715112146195
