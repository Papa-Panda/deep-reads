# batch_size=256走一步和以batch_size=1从同一个点出发256次再平均有什么区别？

> 白露未晞me 的硬核回答：大 batch 走一步 vs 256 次小 batch 各从同一点出发再平均——SGD 与动量 SGD 在同学习率下数学上完全等价，Adam/AdamW/RMSProp 与带裁剪的 SGD 通常不等价，关键看更新算子对梯度是否线性。做优化器与训练动力学的人值得精读。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-460-batch-size-256走一步和以batch-size-1从同一个点出发256次再平均有什么/

🔗 原文：https://www.zhihu.com/question/376908009
