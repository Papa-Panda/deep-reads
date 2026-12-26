# 如何评价 Thinking Machines Lab发表的首篇长文《克服 LLM 推理中的不确定性》？

> 桔了个仔（1128赞同/1535收藏）解读Thinking Machines Lab首篇长文：temperature=0仍不确定，根源不是并发浮点，而是kernel缺batch invariance——动态batch改变reduction切分顺序，微小logit差经自回归分叉整段文本；固定reduction顺序的批不变kernel以约20% matmul代价换bitwise可复现，且直接关系on-policy RL的训推logp一致性。合你的推理系统/后训练线，建议连原文一起看。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-589-如何评价-thinking-machines-lab发表的首篇长文-克服-llm-推理中的不确定/

🔗 原文：https://www.zhihu.com/question/1949437533063706212/answer/1949452844240462433
