# RAG 答错了先别急着调 Prompt：从“搜不到”到“搜到了模型不信”，两条完全不同的故障链路

> RAG 答错的两种故障链路拆解：搜不到用 ExpandR 联合优化查询扩写与稠密检索（DPO），搜到了模型不信则用 ParamMute 定位并抑制中深层 FFN、CoFaithfulQA 评测忠实度，附实验设计速查表与论文/代码链接；做后训练与 RAG 评测的人可直接复用这套诊断流程。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-436-rag-答错了先别急着调-prompt-从-搜不到-到-搜到了模型不信-两条完全不同的故障链路/

🔗 原文：https://zhuanlan.zhihu.com/p/2111396776875913601
