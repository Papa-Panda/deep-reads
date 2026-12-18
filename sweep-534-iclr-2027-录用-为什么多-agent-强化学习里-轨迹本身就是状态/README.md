# ICLR 2027 录用：为什么多 Agent 强化学习里，轨迹本身就是状态？

> Battam（2026-12-17编辑，1赞/2收藏）自述其ICLR 2027论文C3：多Agent团队里若对话、工具返回与路由全记在执行轨迹中，轨迹即完整可复现的Markov状态，信用分配不必靠critic猜反事实，可固定前缀、替换消息、续跑到终局直接测。正合你的Agent RL主线：4次续跑的排序相关0.69逼近16次参考上限0.73（critic仅0.29），MATH500 82.8% vs MAGRPO 74.5%，长生成省37%训练token；注意exact仅指可重跑、估计仍是有限续跑的蒙特卡洛，端到端训练只做了数学，代码/检索仅测信用信号。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-534-iclr-2027-录用-为什么多-agent-强化学习里-轨迹本身就是状态/

🔗 原文：https://zhuanlan.zhihu.com/p/2117041701407678638
