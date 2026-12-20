# 知识蒸馏与强化学习（以 ms-swift 为参考）

> 冬色（2026-12-19编辑，1赞/2收藏）把后训练方法放进二维坐标：采样来源（off-policy/on-policy）×反馈密度（序列稀疏/token稠密），SFT与离线蒸馏、GRPO/GSPO、on-policy蒸馏各就其位；核心推导是GKD与OPD-RL期望更新方向等价、只差梯度路径（全词表logits vs采样token的标量log比），并落到ms-swift的GKD/OPD-RL/OPSD三范式配置与GRPO→GSPO→GSPO-token的重要性采样粒度。正对你的蒸馏+RL主线，是一张难得的概念地图；属分类学与推导，无实验数字，方差/稳定性说法为论证而非实测。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-547-知识蒸馏与强化学习-以-ms-swift-为参考/

🔗 原文：https://zhuanlan.zhihu.com/p/2117697870765757923
