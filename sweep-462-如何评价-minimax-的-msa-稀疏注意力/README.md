# 如何评价 MiniMax 的 MSA 稀疏注意力？

> Kitt在进化（158 赞）的技术拆解：MSA 并非从零发明，而是 DeepSeek DSA 的工程变体——全局 Top-2048 动态选 token、64:1 KV 压缩，MSA2 再按 16-token 分块选 Top-128 块；100B 模型 64K 上下文下 KV 缓存从 GQA 的 160GB 压到 12.5–25MB。结论是 HBM 稀缺下的有效折中，而非免费午餐。做推理优化与稀疏注意力的人值得精读。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-462-如何评价-minimax-的-msa-稀疏注意力/

🔗 原文：https://www.zhihu.com/question/2112975135389046414/answer/2113196825054401447
