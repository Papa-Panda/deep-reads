# Agent Harness 第 5 章｜上下文腐化（Context Rot）、KV Cache 与子 Agent 隔离

> AI学徒拆 harness 的上下文工程：masking 旧工具输出可省成本，但改历史会打碎 prefix KV cache，解法是 append-only 日常追加、水位线批量压缩，再用子 Agent 做上下文防火墙。数字多为转引 Anthropic/Manus/JetBrains、代码是玩具示意，适合当设计清单而非实测结论。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-477-agent-harness-第-5-章-上下文腐化-context-rot-kv-cache-与/

🔗 原文：https://zhuanlan.zhihu.com/p/2114108456844146461
