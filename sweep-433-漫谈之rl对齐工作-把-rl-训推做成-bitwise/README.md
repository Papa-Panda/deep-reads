# 漫谈之RL对齐工作,把 RL 训推做成 bitwise

> 一线 RL infra 踩坑笔记：把 Megatron 训练端与 SGLang 推理端在同一批 token 上算出的 logprob 对到 bitwise（门禁 train_rollout_logprob_abs_diff < 1e-7），起因是 NVFP4 长训下 Entropy 与 LogP diff 曲线崩溃；逐算子拆解 LN 残差、QKV、RoPE、FA4 num_splits=1、Router/TopK、DeepEP、MoE 后端与 backward 三种反向写法，并给出两个深坑（checkpoint 边界丢梯度、CUDA_LAUNCH_BLOCKING 掩盖的 NaN）。做 RL 训练 infra 的人值得精读。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-433-漫谈之rl对齐工作-把-rl-训推做成-bitwise/

🔗 原文：https://zhuanlan.zhihu.com/p/2111044006004126431
