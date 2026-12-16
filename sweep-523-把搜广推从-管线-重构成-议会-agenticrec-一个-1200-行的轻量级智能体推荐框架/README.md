# 把搜广推从「管线」重构成「议会」｜AgenticRec：一个 1200 行的轻量级智能体推荐框架

> GuoXun（2026-05-18，83赞/181收藏）：把搜广推五段管线拆成五位议员 agent + 主席编排的 1200 行开源框架，论点是 agent 化的价值不在模型本身，而在把选路/跳段/兜底这类元决策从硬编码 if-else 变成可反思、可热更新的策略。正合你 Agent infra/harness 主线，可对照你对 harness 层价值的判断；注意是周末实验、无 HitRate/NDCG 效果数字，demo 跑在 MockLLM 上，1.4ms 不是生产延迟证据。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-523-把搜广推从-管线-重构成-议会-agenticrec-一个-1200-行的轻量级智能体推荐框架/

🔗 原文：https://zhuanlan.zhihu.com/p/2039843956624725473
