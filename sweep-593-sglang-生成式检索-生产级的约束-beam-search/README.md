# SGLang 生成式检索：生产级的约束 Beam Search

> LinkedIn、NVIDIA 与 SGLang 团队（22赞同/46收藏）讲把生成式检索的宽 beam search（B=1800–2000）做进 SGLang 主线：Trie-Head 把目录约束放进输出头、共享上下文注意力让每组 beam 只读一遍 prompt，单卡 H200 在 p95≤1.2s 下把两个 LinkedIn 生产负载从 3→28 QPS、6→24 QPS。合你的推理系统线——约束解码、KV 复用与 CUDA Graph 启动开销的生产级拆解，且数字口径（基线、构建版本差异）交代得清楚。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-593-sglang-生成式检索-生产级的约束-beam-search/

🔗 原文：https://zhuanlan.zhihu.com/p/2116781918922486059
