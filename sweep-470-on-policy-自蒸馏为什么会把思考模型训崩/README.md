# On-policy 自蒸馏为什么会把思考模型训崩？

> momo 精讲 UT Austin 论文《Is On-Policy Self-Distillation Done Right?》：理想教师下自蒸馏等价于 β→0 的 KL 正则 RL，隐含奖励 log Q 无下限，Q=0 的 token 被清零、覆盖坍缩，长推理随之缩短；给成功率加下限的 TILDA（目标改为 (1−λ)μ+λ教师 的算术混合）12 组模型×基准全胜 SDPO 与 GRPO，Qwen3-4B-Thinking 数学 77.8 vs SDPO 65。做蒸馏/RLVR 的人可直接拿去改训练目标。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-470-on-policy-自蒸馏为什么会把思考模型训崩/

🔗 原文：https://zhuanlan.zhihu.com/p/2113686075168380451
