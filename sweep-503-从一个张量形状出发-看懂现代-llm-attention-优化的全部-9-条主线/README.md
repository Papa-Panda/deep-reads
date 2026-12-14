# 从一个张量形状出发，看懂现代 LLM Attention 优化的全部 9 条主线

> 打怪升级灯芯草（2026-12-08）：用 KV cache 张量 [B,L,S,H,D] 一把尺子把 20+ 种 Attention 优化分成 3 层 9 条主线——prefill 拼 O(S²) 算力、decode 拼容量与带宽，每种技术改哪个维度、省哪种瓶颈一目了然。注意：分类综述无自测、无引用，数字（MLA 十几倍、碎片浪费 >60% 等）均为转引圆数，只能当地图不能当证据。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-503-从一个张量形状出发-看懂现代-llm-attention-优化的全部-9-条主线/

🔗 原文：https://zhuanlan.zhihu.com/p/2113690376204726895
