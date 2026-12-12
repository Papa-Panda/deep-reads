# Modeling V2：面向 Agent 时代的模型代码重构探索

> NVIDIA TensorRT LLM 团队技术博客（知乎转载，2026-12-11）：coding agent 让复制模型代码变便宜后，共享 Attention/MoE 模块的复用收益被 review 与 CI 成本吃掉——改动一个共享模块要对所有共用模型负责。Modeling V2 反其道行之：模型代码按 checkpoint×GPU架构×并行布局隔离成 ModelCore、故意容忍冗余，runtime（调度、KV cache、采样、serving）仍共享。厂商自述数字需打折：吞吐含 prefix-cache 命中、Kimi 对照非同条件、无独立复现与 CI 成本实测。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-493-modeling-v2-面向-agent-时代的模型代码重构探索/

🔗 原文：https://zhuanlan.zhihu.com/p/2114786473660761976
