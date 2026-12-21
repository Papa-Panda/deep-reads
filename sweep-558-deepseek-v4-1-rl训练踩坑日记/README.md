# DeepSeek v4.1 RL训练踩坑日记

> sallon88（2026-11-13编辑，734赞/989收藏）一手记录在自研LoongSage框架里把DeepSeek V4.1 Flash的Agentic RL训练跑通的全过程：权重格式转换、双机EP=16部署与两个DP-attention隐藏bug、sticky routing保KV复用、dummy加载静默丢engram、以及最大的约束——host内存（R3路由回放960B/token、CPU optimizer峰值18N→12N）。最终r2e gym+mini-swe-agent全链路跑通、24k响应、训推一致性1e-4量级。正对你的RL infra主线，数字与配置都可对照自查；多处为临时patch、依赖Megatron dev分支，结论限于其LoongSage+SGLang+Megatron+H20栈。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-558-deepseek-v4-1-rl训练踩坑日记/

🔗 原文：https://zhuanlan.zhihu.com/p/2093494438676927321
