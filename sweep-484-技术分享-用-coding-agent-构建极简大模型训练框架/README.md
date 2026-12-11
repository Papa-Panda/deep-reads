# [技术分享]用 Coding Agent 构建极简大模型训练框架

> 陈乐群（Perplexity，FlashInfer共同作者）AgentSys演讲整理：Megatron式全组合框架的特性组合指数爆炸、agent提速只是常数因子，故为coding agent从零做极简框架Lotus——砍掉PP/TP、只留FSDP+EP+CP、无padding、EP64锁在NVL72机柜内、all-gather-KV做1M上下文。自报GB200上256K SFT吞吐为Megatron的2.0–4.1倍，但无公开代码与配置、数字不可复现，价值在设计取舍的论证。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-484-技术分享-用-coding-agent-构建极简大模型训练框架/

🔗 原文：https://zhuanlan.zhihu.com/p/2114317567562965461
