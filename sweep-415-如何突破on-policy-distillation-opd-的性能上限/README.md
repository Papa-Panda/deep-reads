# 如何突破On Policy Distillation（OPD）的性能上限？

> Simin Xiu（北大 CS 博士）介绍百度 ERNIE 团队的 SWE-OPD 论文（arXiv:2611.21020）：首次在工业级长程 Agent 编程场景做跨词表 OPD——100B 学生 GLM 4.5 Air 在自己的 rollout 上接受 300B/800B 教师的逐 token 监督，不用 RL、不做轨迹过滤，32×B300 验证。蒸馏与后训练路线的硬核一手介绍。注：回答本身是论文通告，未给出基准分数，效果数字需读论文原文。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-415-如何突破on-policy-distillation-opd-的性能上限/

🔗 原文：https://www.zhihu.com/question/2037212225740464733/answer/2108657372940063601
