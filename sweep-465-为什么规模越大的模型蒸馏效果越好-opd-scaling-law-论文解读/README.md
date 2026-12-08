# 为什么规模越大的模型蒸馏效果越好？OPD Scaling Law 论文解读

> 浙大博士生 colored-dye 亲解自己的论文《Scaling Properties of Same-Family On-Policy Distillation》（arXiv:2609.32722）：0.5B 小老师（39.8%）能把 14B 学生教到 77.7%，10 组弱到强配置里学生峰值全部超过老师；训练曲线随 √KL 线性上升、拐点约 0.3，并给出可提前预测峰值的幂律（留出外推误差小于 0.7 个百分点）。做蒸馏与弱到强泛化的人可直接用的定量结论。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-465-为什么规模越大的模型蒸馏效果越好-opd-scaling-law-论文解读/

🔗 原文：https://zhuanlan.zhihu.com/p/2088780105334122315
