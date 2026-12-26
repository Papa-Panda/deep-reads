# 一次DeepEP RDMA atomic问题探究

> Difer（36赞同/82收藏，标注含AI创作）记录接入DeepEP V2.5时性能异常的定位：逻辑独立的8字节signal计数器因编译期stride=8KiB被打散到不同4KiB页，接收端网卡原子引擎跨页串行化，32个QP总吞吐退化到单QP水平（1.15 Mops）；改成按实际rank数紧凑排布后同页流水可达23.21 Mops。合你的AI Infra/通信底层线——MoE EP通信里内存布局即性能，且GH200一致性架构下结论相反（伪共享），平台相关性讲得很清楚。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-591-一次deepep-rdma-atomic问题探究/

🔗 原文：https://zhuanlan.zhihu.com/p/2109722531057899039
