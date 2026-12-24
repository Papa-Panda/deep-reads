# 浅谈 RL 里面的 KL 散度

> Taki（清华电子信息硕士，558赞同/926收藏）从R1/GRPO争议切入：KL项为何可从loss提出、为何用k3估计（引Schulman的k1/k2/k3），并提出难度—泛化框架——SFT的token级强监督易学故记答案，RL句级稀疏奖励难学故学方法，KL本质是限制参数偏离、增难度、防reward hacking的约束，可被蒸馏变体、L2正则或LoRA替代。正中你的后训练/GRPO线；作者自承未在RL做实验，属观点型解析。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-577-浅谈-rl-里面的-kl-散度/

🔗 原文：https://zhuanlan.zhihu.com/p/26370587517
