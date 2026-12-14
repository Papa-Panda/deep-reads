# GLM-5.4：瞄向泛Coding，首个Loop Transformer带来的惊喜

> 智谱官方（2026-11-23）：GLM-5.4 是其首个 Loop Transformer 旗舰——不从头预训练，而是把 GLM-5 基座 28 层循环两轮，配逐 token 门控渐进写回残差流、第二轮复用第一轮稀疏 KV 只加独立滑窗 KV、复用稀疏注意力 indexer，以固定参数换更深推理；30B 对照显示长推理链受益更多、输出长度降 10-14%。注意：官方发布稿，200 任务自评无任务清单与评分标准、「2-3T 级智能」无据，消融表在图片里且只是 750B 旗舰的代理，吞吐数字无硬件/上下文条件。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-506-glm-5-4-瞄向泛coding-首个loop-transformer带来的惊喜/

🔗 原文：https://zhuanlan.zhihu.com/p/2108260136485646580
