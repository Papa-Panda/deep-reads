# （四）从零训练 Agentic RL: Agent + 工具调用 + metric

> 大海无量 nano-RL 系列第四篇（2026-12-11）：在单轮 GRPO 闭环上加多轮计算器工具调用——轨迹拍平成一条 response_ids、observation token 用 loss_mask=0 屏蔽、continuation 必须与 Qwen3 chat template 逐字节对齐，reward 只判最后一轮。单卡 4090、0.6B 模型，每步换新题时 100 步解题率 0.156→0.428。注意作者自承工具在主 prompt 下大多没被调用，增益主要证明单轮 GRPO 而非学会工具策略；玩具规模、无基线/消融/多 seed。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-500-四-从零训练-agentic-rl-agent-工具调用-metric/

🔗 原文：https://zhuanlan.zhihu.com/p/2114774659241620189
