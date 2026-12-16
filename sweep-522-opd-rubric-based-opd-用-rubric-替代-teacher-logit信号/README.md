# 【OPD】Rubric-based OPD：用 Rubric 替代 teacher logit信号，让闭源 teacher 也能蒸馏

> Lei Tian（128赞/235收藏）：解读 ROPD（arXiv:2605.07396）——闭源 teacher 拿不到 logit 时，用 prompt 专属 rubric 的加权通过率替代 token 级 KL 做 on-policy 蒸馏，Qwen3-4B 在 AIME24 从 24.17 提到 65.02，白盒场景还反超 logit-based OPD 约10.6点。正合你后训练/蒸馏主线，尤其 rubric reward 与 ground truth 对齐 AUC 0.90 vs teacher logit 0.35 这一机制结论；注意是非 formal reasoning 任务未验证、rubric exploitation 缺定量分析。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-522-opd-rubric-based-opd-用-rubric-替代-teacher-logit信号/

🔗 原文：https://zhuanlan.zhihu.com/p/2045181607208801917
