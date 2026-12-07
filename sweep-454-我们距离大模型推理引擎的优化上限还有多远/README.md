# 我们距离大模型推理引擎的优化上限还有多远？

> BBuf 的硬核测算：小批量低延迟远未触顶——6.1ms 的 verify 周期里带宽只解释不到 1/5，瓶颈是 kernel 固定开销（argmax 23.6us、FlashMLA 元数据核 28us）；大批量高吞吐在成熟模型+成熟硬件上已近上限。并给出让 Agent 优化前先算三组界的方法。做推理优化与 Agent infra 的人值得精读。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-454-我们距离大模型推理引擎的优化上限还有多远/

🔗 原文：https://www.zhihu.com/question/2100597758327351108/answer/2112902376306763130
