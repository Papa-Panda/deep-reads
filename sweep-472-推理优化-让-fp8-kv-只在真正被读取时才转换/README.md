# 推理优化：让 FP8 KV 只在真正被读取时才转换

> 梁斌的推理系统实测：稀疏注意力下大量 FP8 KV 只写不读，提前反量化成 BF16 是白费算力与带宽；KV Sieve 改为只在真正被 attention 选中的块上按需转换（convert on read），作者报告 prefill 5.48× 提升。量化省容量、转换吃收益这个隐藏账，做推理优化的人值得精读核对 benchmark 设置。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-472-推理优化-让-fp8-kv-只在真正被读取时才转换/

🔗 原文：https://zhuanlan.zhihu.com/p/2113916407431877880
