# 大模型后训练（一）：用参考解答做自蒸馏，何时有助于数学推理？

> 张峻旗（2026-12-13，含 AI 辅助创作披露）：对比两篇结论相反的 on-policy 自蒸馏（OPSD）论文——学生自己生成解法、看过参考解答的同参教师逐 token 打分。调和变量是训练时是否开 thinking：关 thinking 练短解、开 thinking 考试时分数涨（Qwen3-4B 均分 61.2→63.6）；开 thinking 练则跌（1.7B 37.2→30.8），因为看过答案的教师系统性压低 wait/check 等自检词，长推理的纠错行为被训没。注意：两篇 loss/温度/checkpoint 规则不同不能直接相减，词频下降不等于自纠能力丧失。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-507-大模型后训练-一-用参考解答做自蒸馏-何时有助于数学推理/

🔗 原文：https://zhuanlan.zhihu.com/p/2115438723429046185
