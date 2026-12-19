# Finetuning with Sampling：让SFT再次伟大！

> 石塔西（2026-11-19，203赞/388收藏）解读 Harvard 的 Finetuning with Sampling：SFT 的弱点不在算法而在数据分布——专家答案 off-policy、风格离 base model 太远导致吸收差与遗忘，on-policy RL 又在难题上采不到正确样本。解法是把专家答案投影回模型自己的分布：用 Metropolis-Hastings 在「正确且 base 概率最大」的目标分布上采样再 SFT。正对你的后训练主线，问的是投影好的 SFT 数据能否替代一部分 RL；但本文是通俗解读、无实验数字，效应量须回原论文核。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-544-finetuning-with-sampling-让sft再次伟大/

🔗 原文：https://zhuanlan.zhihu.com/p/2106777276704633433
