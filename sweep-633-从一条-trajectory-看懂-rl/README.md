# 从一条 trajectory 看懂 RL

> 原创教学长文：用一条虚构的订餐厅 trajectory（四次尝试只有一次做对）串起生产级 RL 全链路——verifier 查环境记录而非回复文本、硬条件做 gate 不做部分分、组内 advantage、loss mask、partial rollout 与 disaggregate、token/版本/数值三层 mismatch 及 IS/SC 修正。核心论点是生产 RL 的复杂度来自一个螺旋：为可靠信号和不空等引入的每个机制都带来数据变旧与新 bias；任务与版本数字为作者示意。正中后训练 RL 系统设计。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-633-从一条-trajectory-看懂-rl/

🔗 原文：https://zhuanlan.zhihu.com/p/2121545732926788539
