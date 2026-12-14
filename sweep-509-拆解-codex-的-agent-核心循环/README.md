# 拆解 Codex 的 Agent 核心循环

> oil 欧呦（2026-12-13，原作者 OpenAI 团队 Michael Bolin，中文翻译加工程概念补充）：Codex CLI 技术拆解系列第一篇，走真实请求生命周期，组装 prompt 到推理到工具调用循环、Responses API 载荷构造、前缀精确匹配的 prompt caching 把会话计算从平方级降到线性、以及两代 context compaction。对做 Agent infra 的你，这是源码级而非新闻复读的一手拆解。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-509-拆解-codex-的-agent-核心循环/

🔗 原文：https://zhuanlan.zhihu.com/p/2115750369032783519
