# 跨机秒传RL模型参数更新的一些探索

> 陈乐群的异步 RL 系统实战（Read Later 收藏）：训练与 rollout 分机时，把权重同步做成预计算路由表 + RDMA 直写推理 GPU，Qwen3-235B BF16→FP8、128 训练卡/32 推理卡全量更新 2 秒内；含 FSDP/DTensor 改造与 EFA 零长 WRITE 的坑，但实测带宽仅约 5GB/s、框架对比多为二手引用。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-475-跨机秒传rl模型参数更新的一些探索/

🔗 原文：https://zhuanlan.zhihu.com/p/1948388900004410050
