# slime 中黑盒 Agentic RL 的实现

> 祭坛翻新版伊利丹（2026-12-13，19赞/34收藏）拆 slime 的黑盒 Agentic RL：不自研白盒 AgentLoop，而是把 Codex/Claude Code 等成熟 harness 当黑盒直接做 rollout，Adapter 层负责协议/格式归一化、历史原始 token 复用拼接、消息树维护与 Segment 导出。正对你的 Agent RL infra 主线——训推鸿沟、分词不可加、compaction/子 Agent 分叉下 loss_mask 与 logprobs 如何保真，都是可直接对照自家 harness 的工程细节；文中无 benchmark 与吞吐数字，fork_threshold_tokens 也未给数值。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-540-slime-中黑盒-agentic-rl-的实现/

🔗 原文：https://zhuanlan.zhihu.com/p/2115585467466899624
