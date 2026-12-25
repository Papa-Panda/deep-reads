# 把公开的 Agent Skill 变成 RL 训练任务：2400 个任务让 27B 模型涨了 9 分

> momo 解读 NVIDIA Skill2Env（arXiv:2612.31936）：把公开 Agent Skill 批量转成带环境、可自动判分的终端 RL 任务（3400 个 Skill 生成 7971 任务，软件工程仅 22.5%），Qwen3.8-27B 只用结果奖励 RL、2400 任务一遍，Terminal-Bench 2.1 从 49.4% 涨到 58.4%；过程 rubric 让行为更合 Skill 却拖累通过率，跨模型轨迹 SFT 反而有害。正中你的后训练/Agent 数据线，任务构造与验收流水线可直接借鉴。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-580-把公开的-agent-skill-变成-rl-训练任务-2400-个任务让-27b-模型涨了-9/

🔗 原文：https://zhuanlan.zhihu.com/p/2118990167713358700
