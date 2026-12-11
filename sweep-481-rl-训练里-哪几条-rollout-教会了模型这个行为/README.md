# RL 训练里，哪几条 rollout 教会了模型这个行为？

> momo 精讲伯克利 On-Policy Counterfactual Influence：传统数据归因假设删一条样本其余数据不变，但 on-policy RL 里删一条 rollout 会改变策略、进而改变后续采样，须补上 policy-data interaction 项，否则会低估早期发现型 rollout、高估后续利用型 rollout。线性 MDP 上预测与真消融 Pearson 0.98，语言模型证据还弱（0.6B、20/20 对 15/20 的 p≈0.06），但问题定义对做 RL 数据归因的人很值得看。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-481-rl-训练里-哪几条-rollout-教会了模型这个行为/

🔗 原文：https://zhuanlan.zhihu.com/p/2114409350232121945
