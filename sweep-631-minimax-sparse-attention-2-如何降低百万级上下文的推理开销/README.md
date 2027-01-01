# MiniMax Sparse Attention 2 如何降低百万级上下文的推理开销

> 王易诺的 MiniMax MSA2 论文精讲（转述、非自测）：稀疏注意力瓶颈不在主分支读多少，而在索引器选块扫描整段历史——近 1M 历史时索引占总耗时约 66%。MSA2 用 16-token 小块、Softmax Pool 索引压缩、跨头共用归一化、提前两层选块与硬件对齐一起压选块成本/等待；作者会标注数字边界（如 8× 只是算子吞吐）。正中稀疏注意力与长上下文推理优化。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-631-minimax-sparse-attention-2-如何降低百万级上下文的推理开销/

🔗 原文：https://zhuanlan.zhihu.com/p/2122074319601788294
