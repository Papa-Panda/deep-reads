# 如何看待蔡泽凡称「彻底解决KV Cache问题，KV Cache 缩小了 10 倍」？

> 拆蔡泽凡 LastKV（《Last Layer KV Cache is All You Need》，已开源）：远程历史只保留最后一层 KV、全层共享，128K 上下文下 3B 模型 KV Cache 从 36GiB 降到 3.75GiB（A100 实测，760M/1.5B 同样约 9.6 倍），且不淘汰 token、不做摘要。作者对「彻底解决」泼冷水：合作者亦批评夸大宣传，每层仍要读共享历史、注意力仍是 O(n²)，且验证只到 3B、无质量/吞吐数据表——有实物的架构改进，但离彻底解决还远。正中推理优化/KV Cache 线，值得顺着开源仓库验一手。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-624-如何看待蔡泽凡称-彻底解决kv-cache问题-kv-cache-缩小了-10-倍/

🔗 原文：https://www.zhihu.com/question/2120335283216462045/answer/2120888029720082220
