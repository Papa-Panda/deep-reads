# 基于reward gain的RL Prompt数据筛选：一个RLHF上古时期提出并且在内部成功验证但最终没有变成paper的方法

> 一手复盘2024年RLHF时期未成文的RL prompt筛选法：用reward gain估计一条prompt的探索价值，再用UCB决定每条prompt的rollout次数；2025年把DAPO的dynamic sampling过滤条件从组内reward标准差换成reward gain，Agent RL上稳定步数更多、更晚饱和、entropy降得更慢。正对你的后训练数据主线，公式和代码都可直接手算复现；内部评测数字未公开，收益量级当作者自述看。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-559-基于reward-gain的rl-prompt数据筛选-一个rlhf上古时期提出并且在内部成功验/

🔗 原文：https://zhuanlan.zhihu.com/p/1943000287951421966
