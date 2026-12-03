# DeepSeek-OCR 基准实测：表格表现亮眼，公式短板明显，盲测差距突出

- 摘要：DeepSeek-OCR 是一个独立的开源文档解析模型，不是搜索 API 套件里按页计费的 OCR 端点。它的 MORE 得分是 82.91，OmniDocBench 是 86.46（v2 为 91.09），在盲测对战中对 Gemini 2.5 Pro 的胜率只有 13.9%。这些数字能说明什么，下面来讲清楚。
- 日期：2026-11-28
- 更新日期：2026-12-03
- 署名：By Cameron Voss
- 路由：/articles/deepseek-ocr-document-parsing-benchmarks（仅预览，尚未注册进 src/lib）
- 语言：zh（英文版见 article.md）
- 预览：preview/deepseek-ocr-document-parsing-benchmarks.zh.html

## 摘要速览

- DeepSeek-OCR 是独立的开源文档解析模型，不是搜索 API 套件里按页计费的 OCR 端点。
- MORE：总分 82.91，八款模型中排第七。阅读顺序 94.36、代码 92.26、目录 88.26 是强项；表格 TEDS 61.63、公式 75.67 是弱项。
- OmniDocBench composite：DeepSeek-OCR 为 86.46，DeepSeek-OCR-2 为 91.09，相差 4.63 分。两者都是上报分数，版本和协议均未记录。
- OCR Arena 盲测：在 173 场对战中，Gemini 2.5 Pro 赢得 86.1%。ELO 为 1751 对 1377。
- 实际结论：处理干净页面上的结构化提取很稳；公式和劣质扫描件较弱；在人工盲测里明显落后于顶级闭源模型。

## 正文

DeepSeek-OCR 是一个独立的模型。这一点得先说清楚，因为它很容易和搜索 API 套件里的 OCR 端点混为一谈，后者是按每 1,000 页计费的。这里说的是一个开源权重的视觉语言模型，可以自己下载来跑。DeepSeek 把它发布出来，是为了验证一个思路：文档页面可以被压缩成数量很少的视觉 token，语言模型依然能读懂。

现在有三块公开榜单记录了它的成绩。它们彼此并不一致，而不一致的地方恰恰值得看。

### 一个模型，三块意见相左的榜单

MORE 是一个文档理解基准，由 Long Xu 和一组研究者构建，结果更新于 2026 年 7 月 12 日。DeepSeek-OCR 总分 82.91，在列出的八款模型中排第七。排在它前面的是 HunyuanOCR 的 92.42、Gemini 3 的 91.61 和 PaddleOCR-VL 的 87.96。

OmniDocBench 测的是文档解析。CodeSOTA 维护着一张 composite 表，收录了 40 条上报观测，其中 DeepSeek-OCR 记为 86.46，DeepSeek-OCR-2 记为 91.09。

OCR Arena 用的是另一套办法。它把两份匿名的 OCR 输出摆到投票者面前，让人选哪份更好。在 DeepSeek OCR 与 Gemini 2.5 Pro 的对比页上，更新于 2026 年 11 月下旬，两者打了 173 场。Gemini 2.5 Pro 赢了其中 86.1%，149 胜 24 负，ELO 1751，排第三。DeepSeek OCR 是 1377，排第十七。

一张表上排第七，另一张表上居中，盲测里五场输四场。这三个说法描述的都是同一个模型。该看哪个数字，取决于你要做什么。

### MORE：82.91 的总分掩盖了巨大的分项差距

总分把相差 30 多分的分项揉到了一起。

![DeepSeek-OCR 在 MORE 基准上的七项得分](images/deepseek-ocr-more-benchmark-seven-metrics.svg)
*DeepSeek-OCR 的 MORE 分项得分。阅读顺序、代码、目录领先，表格结构和公式落后。*

阅读顺序 94.36。代码 92.26，目录 88.26。文本 85.27。公式掉到 75.67，表格 TEDS 更低，只有 61.63。表格是七项里最弱的一项，远低于其他模型。同一项指标上，Gemini 3 报 81.02，PaddleOCR-VL 报 96.29，Qwen3-VL 报 92.38。

这个分差比排名更能说明问题。如果你的流程是从干净文档里提取阅读顺序、代码块或目录条目，那你用的是这个模型最擅长的能力。如果流程跑在公式密集的论文或密集表格上，那你一开始踩的就是它最弱的两项。

### OmniDocBench：v2 版本提升了 4.63 分

CodeSOTA 记录 DeepSeek-OCR 在 OmniDocBench composite 上是 86.46，DeepSeek-OCR-2 是 91.09。v2 的数字来自一条 2026 年 1 月 28 日的结果，2026 年 5 月 15 日从一个公开论文索引导入。原版没有记录结果日期，是 2026 年 4 月 20 日从 CodeSOTA API 导入的。

![DeepSeek-OCR 的 OmniDocBench 得分分布](images/deepseek-ocr-omnidocbench-score-landscape.svg)
*上报的 OmniDocBench composite 分数，两条 DeepSeek 记录已高亮。*

91.09 的 v2 排在 Gemini 3 Pro 的 90.33、MinerU 2.5 的 90.67 和 Kimi K2.5 的 88.80 之上，但低于 GLM-OCR 的 94.62、PaddleOCR-VL-1.5 的 94.50 和 Qianfan-OCR 的 93.12。两个版本之间 4.63 分的跃升是真实的行为变化，不过还不足以把模型推上 composite 榜首。

### 盲测中，与 Gemini 的差距很大

OCR Arena 的对比给出了和 composite 表不同的方向。投票者在两份输出之间做选择，并不知道哪份出自哪个模型。

![DeepSeek OCR 在 OCR Arena 的盲测对战](images/deepseek-ocr-arena-blind-test-head-to-head.svg)
*173 场盲测对战的结果，含 ELO 分数与排名。*

Gemini 2.5 Pro 拿下 173 场直接对战中的 86.1%，DeepSeek OCR 只有 13.9%。在这个平台所有对战里，Gemini 2.5 Pro 的总战绩是 65.2%，1,593 胜 643 负。DeepSeek OCR 是 19.0%，422 胜 1,642 负。ELO 相差 374 分。

盲测和 composite 分数量的不是同一件事。投票的人可能看的是排版、阅读流程通不通、版式有没有保住，而 composite 指标未必奖励这些。两种视角都值得留着。

### 读懂每个分数背后的限定条件

CodeSOTA 去掉了它的综合排名和冠军叙事。把不同任务、不同评测人群的百分位平均起来，并不能告诉任何人哪款模型适合某种文档工作流。现在的表把基准和指标分开，行按字母排列。匹配数据集名称，也不代表版本、提示词或测试框架就一致。

这些表的每一行都重复着一条备注：版本和协议未记录。导入注册表标记只说明分数是被拉进来的，不代表 CodeSOTA 重跑了模型。缺失的证据元数据保持可见，没有被填上。

MORE 的数字从一份 README 导入，采样于 2026 年 7 月 12 日，平台也把来源标成了 imported。OCR Arena 发布的是它自己那套 collection 里的社区投票。CodeSOTA 另一份 arena 快照对同样的模型名列出了不同的 ELO 值。这些都是来自不同地方的上报数字，不是同一次实验。

分数依然有价值，前提是把每个分数都当成某个特定条件下的主张。在你选定模型之前，拿自己的文档去核对一下那个条件。

### 这对文档流程意味着什么

三块榜单能推出四条实际的做法。

- 从干净页面和结构化目标开始。阅读顺序、代码和目录提取是 MORE 给这个模型打分最高的地方。
- 先用你自己的文件测公式和密集表格。这两项是 MORE 上最低的分项，分别是 75.67 和 61.63。
- 在同一批留出样本上和闭源模型对比。13.9% 的盲测胜率是个很强的信号，说明在很多人眼里，输出质量仍然偏向 Gemini 2.5 Pro。
- 盯住版本。DeepSeek-OCR-2 在 OmniDocBench 上比原版高 4.63 分，所以针对某个版本引用的数字，未必适用于另一个版本。

这个模型是开源权重，可以自己部署。如果你在权衡自托管和托管路线，定价页列出了当前的套餐和各自包含的内容：https://deepseekv4flash.com/pricing

DeepSeek-OCR 现在就能用，但只适用于特定范围的文档工作。它最强的是结构，最弱的是公式，以及人眼判断的输出质量。v2 版本缩小了其中一部分距离。盲测的差距，是接下来最该盯住的数字。
