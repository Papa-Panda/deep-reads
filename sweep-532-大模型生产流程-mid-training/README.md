# 大模型生产流程- mid-training

> wxz131（2026-09-03，5赞/20收藏）系统梳理 mid-training：它不是新 loss，而是预训练与 SFT/RL 之间同时改数据分布、退火 LR、扩上下文的轨迹重设计，核心是混合而非硬切（α 不能为 0）。正对你昨天讨论的 midtrain 选型：含 CMU 受控实验（与 SFT 分布接近度 r=0.869、晚期突然高比例有害）、各家公开配方对照与保守起步配比 70–85/10–20/5–10；注意是综述合成、关键数字多为小规模或相关性。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-532-大模型生产流程-mid-training/

🔗 原文：https://zhuanlan.zhihu.com/p/2078899724480930183
