# batch_size=256走一步和以batch_size=1从同一个点出发256次再平均有什么区别？

> 白露未晞me 的硬核辨析：同学习率、同起点、同优化器状态下，大 batch 一步与小 batch 多步再平均是否等价，取决于优化器更新是不是梯度的仿射函数——SGD 与动量 SGD 等价，Adam/AdamW/RMSProp 因自适应缩放非线性一般不等价，梯度裁剪也会打破等价；并给出 Adam 下更新方向相反的反例。做 RL 训练调 batch size 与学习率的人值得精读。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-457-batch-size-256走一步和以batch-size-1从同一个点出发256次再平均有什么/

🔗 原文：https://www.zhihu.com/question/376908009/answer/2112371733495813189
