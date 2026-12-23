# 我们终于做出了与RLHF完全等价的VfDPO

> 俞扬（南京大学AI学院教授，2026-12-21，76赞同/69收藏）宣布VfDPO（arXiv:2612.34066）：把RLHF重新定性为有参考答案的模仿学习，用Value Flow做无复合误差的非对抗模仿，只对损失求梯度、多一行on-policy rollouts，宣称与RLHF完全等价且基本消除DPO的对齐税。正对你的后训练主线，实验表（Llama3.2-3B、Qwen2.5-7B的AlpacaEval2/Arena-Hard）可直接核对；评论区在质疑无复合误差是否仍需rollout、<10B结论可信度，属作者自述待读论文验证。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-566-我们终于做出了与rlhf完全等价的vfdpo/

🔗 原文：https://zhuanlan.zhihu.com/p/2118744487727984972
