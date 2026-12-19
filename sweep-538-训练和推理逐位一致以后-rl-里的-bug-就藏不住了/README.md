# 训练和推理逐位一致以后，RL 里的 bug 就藏不住了

> momo（2026-12-17，19赞/21收藏）论证 RL 的 train-inference mismatch 不是自然律，而是权重版本、tokenizer/template、采样与随机数语义、logprob 口径、精度/kernel/batch invariance 一堆不对齐叠出来的噪声地板；对齐到 bitwise 后，reward hacking、数据污染、KL 尖峰、A/B 不可复现才无处可藏，TIS 只是止痛药。正对你的 RL infra 主线，且给了可落地的监控分层（mean |Δlogprob| <1e-4 可接受、>0.001 阻断上线）；注意是框架/观点文、无自有实验，阈值是作者示意带宽非实测。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-538-训练和推理逐位一致以后-rl-里的-bug-就藏不住了/

🔗 原文：https://zhuanlan.zhihu.com/p/2116795711887101959
