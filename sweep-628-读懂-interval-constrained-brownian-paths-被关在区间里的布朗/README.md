# 读懂 Interval-Constrained Brownian Paths：被关在区间里的布朗路径，怎样精确采样？

> 论文精读（Herbei & Somnath，arXiv:2609.21943）：布朗路径被关在 [0,a] 内时如何精确采样固定时刻位置——核心只有 killed 转移密度 g 与边界 meander 密度 h，桥密度是两者乘积归一化；双级数表示按参数切换收敛方向，Devroye series method 用单调上下界做无截断的精确拒绝采样，六个算法覆盖四种端点组合并给出接受率与耗时表。每条结论标注论文页码/公式号可核查，正中概率与精确模拟。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-628-读懂-interval-constrained-brownian-paths-被关在区间里的布朗/

🔗 原文：https://zhuanlan.zhihu.com/p/2121364367262466458
