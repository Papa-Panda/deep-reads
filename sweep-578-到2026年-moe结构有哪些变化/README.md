# 到2026年，MoE结构有哪些变化？

> llk（24赞同/55收藏）系统梳理MoE演进：从Top-k稀疏路由解耦容量与算力，到路由与负载均衡（学习式/Hash/Expert-Choice/DeepSeek-V3无辅助损失bias）、DeepSeekMoE细粒度+共享专家，再到LatentMoE先压潜空间再路由以约α倍（默认α=4）降dispatch/combine通信与权重加载、Kimi K3 Stable LatentMoE（RMSNorm、SiTU-GLU、Quantile Balancing，896路由专家每token激活16个），及ScMoE跨层捷径、GMoE子空间分组路由、零值专家；附架构图、PyTorch示意代码与18条参考文献。正对你的MoE/推理优化线，可与已存的K3 MoE、MegaMoE两篇对照看全景。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-578-到2026年-moe结构有哪些变化/

🔗 原文：https://www.zhihu.com/question/2118485920269846244/answer/2118487230922675892
