# 如何评价 MiniMax 提出的 MSA2？它在当前稀疏注意力技术中处于什么水平？

> 平凡（2026-12-15，69赞）：MSA2的看点不在稀疏选择本身，而在算法—系统协同设计——块从128 token缩到16、128个query头共享一份256维KV（缓存降到上一代1/4，16×256 FP8恰好4KiB对齐SSD页），再提前两层做indexer选择、趁中间层计算把KV从host memory预取进HBM，MiniMax-M4上稀疏算子吞吐prefill 4.48×、decode 8×。正合你推理优化主线；注意SSD-backed KV只是未来工作未验证，文中也没和DeepSeek DSA/NSA等横向对比。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-519-如何评价-minimax-提出的-msa2-它在当前稀疏注意力技术中处于什么水平/

🔗 原文：https://www.zhihu.com/question/2116243538577039775/answer/2116276386054853618
