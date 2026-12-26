# 介绍一下「注意力残差」：将注意力旋转90度

> Kimi机构号（74赞同/80收藏，文末注明K2.5创作、含AI辅助）介绍Attention Residuals：把softmax注意力从序列维旋转到深度维，每层以可学习权重竞争性聚合前面各层，替代标准残差的等权累加；Block版（块内标准残差、块间注意力，约8个块摘要）称等效约25%计算效率提升，48B/3B激活、1.4T tokens验证中GPQA-Diamond 36.9→44.4。合你的架构线，与收藏里肖达残差综述、LoomFormer一篇互为对照；属机构自宣发，知乎版未展开完整权重公式与强基线对比。

📖 阅读版：https://papa-panda.github.io/deep-reads/sweep-592-介绍一下-注意力残差-将注意力旋转90度/

🔗 原文：https://zhuanlan.zhihu.com/p/2018056040218932797
