# NVIDIA μSmith论文解读：让Agent针对单个模型和GPU从零写推理引擎

> BBuf（2026-12-11，agent 辅助解读 NVIDIA+多伦多大学 μSmith，arXiv:2612.02898）：通用推理引擎的妥协源于专家时间稀缺，μSmith 让 coding agent 针对单个模型+单种 GPU 从零写专用引擎——GOAL.md 冻结成功标准防改题、TACTICS.md 记成败、只保留过正确性门且实测更快的改动。GB300 六个 MoE 模型前沿全压过 83 条公开 InferenceX 记录，同交互性下吞吐最高 16.0×、单用户最高 1.70×。注意：16× 是前沿插值最大值（区间下限约 1.09×），投机解码接受长度是模拟的（真实 2.96-3.07 vs vLLM 3.62-3.67 被规则排除），campaign 动辄数千 GPU 小时且无代码链接、美元成本未给。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-508-nvidia-smith论文解读-让agent针对单个模型和gpu从零写推理引擎/

🔗 原文：https://zhuanlan.zhihu.com/p/2114847241642972705
