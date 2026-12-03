---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 39 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [MiniMax-M4：开放权重原生多模态 MoE 模型](#item-tech-news-1) ⭐️ 8.0/10
2. [NixOS 26.11 发布概览](#item-tech-news-2) ⭐️ 7.0/10
3. [Prelude 9B 发布全流程开放模型](#item-tech-news-3) ⭐️ 7.0/10
4. [Cloudflare 计划 2027 年全面转向后量子密码](#item-tech-news-4) ⭐️ 7.0/10
5. [Tailscale v1.106 引入后量子密钥交换](#item-tech-news-5) ⭐️ 7.0/10
6. [开放权重模型与前沿模型的差距](#item-tech-news-6) ⭐️ 7.0/10
7. [misa77：更快解压与更慢压缩的权衡](#item-tech-news-7) ⭐️ 7.0/10
8. [Cloudflare CEO 敦促尽快迁移后量子密码](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic 通过 AWS AI Factories 支持 Claude 本地部署](#item-tech-news-9) ⭐️ 7.0/10
10. [工信部拟以强制国标规范人形机器人情感依赖](#item-tech-news-10) ⭐️ 7.0/10
11. [深度求索公布权重开源三级风险标准](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [加密政治捐助者向特朗普媒体公司提供 4.5 亿美元贷款](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [MiniMax-M4：开放权重原生多模态 MoE 模型](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日公布 M4 技术报告，定位为开放权重、原生多模态的混合专家模型（MoE）：总参数 2.74 万亿，每 token 激活 660 亿参数，支持 100 万 token 上下文，面向长周期编程和智能体任务。MiniMax 称，M4 在华为升腾 950DT 上的单芯片解码吞吐为 1589 tps、每用户吞吐为 100 tps，并称同等输出速度下其部署吞吐是运行于英伟达 GB300 的 Kimi K3.1 的三倍；这些仍是厂商报告中的对比数据，尚无独立验证，而且模型权重尚未发布，现阶段不能直接下载部署。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「概念与前代背景」** MoE 模型会为每个 token 路由到少量专家，因此 M4 的 2.74 万亿总参数与每 token 激活的 660 亿参数分别代表模型容量和单次推理的实际计算规模；“原生多模态”则意味着多种输入可在同一模型中处理。社区用户还反馈，前代 M2、M3 在真实编码任务中的表现曾不及基准成绩所示，因此 M4 宣称的通用能力和国产芯片吞吐优势仍需在权重实际发布后独立复测。

**「用户影响」** 目前可落地的影响主要是 API 成本评估，而非本地部署：国内 API 定价为每百万输入 token 5 元、每百万输出 token 20 元；由于权重仍待发布，想下载、审查或在自有华为升腾 950DT、T-Head 倚天 M890 上部署的开发者必须等待。即便官方称该模型能在这些国产芯片上取得较高吞吐，迁移或采购前也应使用自身任务负载复测，不能把官方对比当作已验证的性能。

**「社区评价与使用顾虑」** 评论者对 M4 在华为和 T-Head 芯片上的部署效率感到印象深刻，也有人称其技术报告覆盖面广、包含较多强化学习细节；但一名用户表示，MiniMax M2 和 M3 在实际使用中曾明显过拟合基准、编程表现不及 Kimi 系列，因此建议对 M4 暂持谨慎态度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://venturebeat.com/technology/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come">MiniMax M4 is here: a new frontier model optimized for non ...</a></li>
<li><a href="https://finance.biggo.com/news/a330c672-3264-4cff-b339-0b2633dfe7b0">MiniMax Releases M4 Model: 2.74 Trillion Parameters, Focused ...</a></li>

</ul>
</details>

**标签**: `#multimodal-models`, `#mixture-of-experts`, `#open-weight`, `#model-inference`, `#alternative-hardware`

---

<a id="item-tech-news-2"></a>
### [NixOS 26.11 发布概览](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 26.11 已发布，公告重点是一次大规模软件包更新，并强调 Nix 的可复现配置和回滚机制对 AI、容器及服务器工作负载的适用性。现有材料未列出关键组件、兼容条件或独立性能测试，因此更新规模与“AI 适用性”主要是公告摘要和社区讨论中的主张，不能视为已经验证的改进幅度。

hackernews · lostmsu · 12月3日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50751083)

**「理解 NixOS 的回滚基础」** 理解这一版本需要先了解 NixOS 基于 Nix 的声明式包管理与系统回滚机制：系统变更会形成可切换的版本，因此新依赖或实验性配置出现问题时，可以恢复到此前状态。讨论者据此将 NixOS 视为更适合开展 AI 与容器实验的基础设施，但这属于用户体验判断，并非发布公告所证明的性能或稳定性指标。

**「升级与回滚的实际影响」** 对维护 AI 或 Kubernetes 主机的 NixOS 用户而言，内置回滚机制可降低大规模包更新失败后的恢复成本，但可复现配置并不代表新增或升级的软件包均已充分验证。社区中一名用户报告本次涉及约 8,000 个新增、25,000 个更新和 3,000 个移除的软件包，并担忧其质量与稳定性；因此生产环境升级前应核对官方发行说明并保留可用的回滚点。

**「社区讨论」** 多位 Nix 用户认为可复现、可回滚以及与 Borg 等备份工具结合，是 NixOS 用于 AI 和服务器环境的主要优势；其中一名开发者称其全部服务器都已迁移至 NixOS。也有评论者对大规模新增、更新和移除软件包后的质量与稳定性表示疑虑，不过相关数量和评价均来自社区说法，缺少官方明细或稳定性测试佐证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.buildmvpfast.com/blog/nixos-declarative-infrastructure-ai-deployment-reproducible-2026">NixOS Declarative Infrastructure for AI Deployment 2026</a></li>
<li><a href="https://nixos.org/manual/nixos/unstable/release-notes">Appendix B. Release Notes - NixOS</a></li>

</ul>
</details>

**标签**: `#NixOS`, `#open-source Linux`, `#reproducible systems`, `#package management`, `#AI infrastructure`

---

<a id="item-tech-news-3"></a>
### [Prelude 9B 发布全流程开放模型](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B 是一款欧洲 9B 参数开放语言模型，此次以 Apache 2.0 许可提供基础模型、预退火与后退火检查点、中间检查点、训练数据、训练配置和代码、W&amp;B 训练日志以及评估结果。指令微调版仍待发布，因此当前交付重点是模型训练全过程的开放，而非可直接对话的 instruct 模型。现有材料未提供模型架构、基准成绩或独立测量结果，暂不足以判断其实际能力与技术影响。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「“完全开放”模型的发布范围」** 这里的“完全开放”并非只公开最终权重或推理接口：Prelude 9B 还提供基础模型、退火前后及中间检查点，以及训练数据、配置与代码、W&amp;B 训练日志和评测结果，均采用 Apache 2.0 许可；指令微调模型仍待发布。OpenEuroLLM 将其称为该联盟的首个官方模型，并称它在去污染英文基准上与相近规模的完全开放模型大体相当，同时公布了德语、挪威语和芬兰语评测，为评估其开放程度与跨语言能力提供了基准。

**「开放训练材料支持审计与二次开发」** 此前 EuroLLM 项目已列出 EuroLLM-9B；此次 Prelude 9B 在 Apache 2.0 许可下同时发布基础模型、pre-anneal、post-anneal 和中间检查点，以及训练数据、配置与代码、W&amp;B 日志和评测结果，使研究团队能够审计训练过程、开展微调或复现实验。立即需要聊天模型或生产质量保证的团队应等待尚待发布的 instruct 版本，并自行验证架构、基准和兼容性，因为当前公开信息不足以证明它可直接替换其他 9B 模型。

**「社区评价」** 多位评论者认可该项目对检查点、训练材料和日志的完整开放，并认为欧洲追赶开放模型本身具有信号价值，也有人期待后续推出视觉模型。另有评论者怀疑这类项目的实际影响有限、动机可能偏向争取欧洲资金；这些属于社区观点，并非已证实事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM ... | OpenEuroLLM</a></li>
<li><a href="https://sites.google.com/view/eurollm/home">EuroLLM: Open Source European Large Language Model</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model training transparency`, `#AI model release`, `#European AI`, `#Apache 2.0`

---

<a id="item-tech-news-4"></a>
### [Cloudflare 计划 2027 年全面转向后量子密码](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 7.0/10

Cloudflare 表示将在 2027 年实现“全面后量子化”（fully post-quantum），这是面向依赖其网络与安全服务的网站和开发者的提供商级路线图目标，并非已经部署完毕的能力。现有材料未说明具体协议、密码算法、覆盖范围、迁移节奏、密钥管理或旧客户端兼容性，因此目前无法判断实际完成标准与迁移成本。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** “后量子”描述的是密码方案抵抗量子计算攻击的安全属性，并不等同于自动抵御人工智能辅助的经典密码分析。Cloudflare 此前将全面后量子化目标定为 2029 年，本次路线图则把完成时间提前到 2027 年。

**「客户需为后量子迁移做准备」** Cloudflare 将仍使用 RSA 和椭圆曲线密码的系统纳入迁移，并把全面后量子目标从 2029 年提前至 2027 年；其内部 CA 计划于 2026 年底支持后量子密码、2027 年初开始签发 Merkle Tree Certificates，内部及面向客户的接口则计划在 2027 年第二季度升级。因此，依赖 Cloudflare 证书或 API 的客户应关注具体产品的迁移时间，并验证现有客户端、证书链和自动化流程能否兼容相关变化。

**「对长期安全性的质疑」** 评论者追问“后量子”为何是关键限定：此类方案旨在抵抗 Shor 等量子算法，并不自动等同于能够抵御 AI 辅助的经典密码分析；另一位评论者还链接了关于 NSA 与 IETF 标准化流程可能引入削弱风险的批评文章。也有人认为，不使用 Cloudflare 的组织仍应自行推进密码迁移，而不应因该公司的计划放松警惕，但这些均属于社区观点，材料未提供实测结论。

<details><summary>参考链接</summary>
<ul>
<li>Cloudflare will be fully post-quantum in 2027 : r/cryptography - Reddit</li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://cryptobriefing.com/cloudflare-post-quantum-cryptography-2027/">Cloudflare accelerates post-quantum security transition ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet infrastructure`, `#cryptography standardization`, `#AI-assisted cryptanalysis`

---

<a id="item-tech-news-5"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 新增后量子临时密钥交换，以应对“现在收集、日后解密”（HNDL）攻击。该能力保护的是密钥交换环节，并未同时后量子化身份认证；因此，在更广泛迁移完成前，它不能被视为 WireGuard 的 Noise 握手或整体协议已经获得完整的量子抗性。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「理解后量子密钥交换的保护边界」** 后量子临时密钥交换主要防范“现在窃取、以后解密”（HNDL）风险，即攻击者先保存加密流量，等待具备量子破解能力后再行解密。它不会自动将完整认证链路变成后量子安全；Tailscale v1.106 仍依赖非后量子认证，因此提供的是过渡期内针对密钥交换环节的保护，而非整个协议握手均已抗量子。

**「实际防护边界」** 升级到 Tailscale v1.106 后，用户获得的是针对“先截获、后解密”（HNDL）风险的后量子临时密钥交换，而不是整个 Tailscale 或 WireGuard 握手的全面后量子化；Tailscale 文档仍将其控制平面密钥交换描述为基于 X25519 的 Noise IK。因此，企业部署者可以把 v1.106 视为降低未来量子攻击者解密所捕获流量的过渡措施，但不应据此削弱现有身份验证、证书和密钥管理防护，也不能将其视为对主动中间人攻击的完整防护。

**「认证仍是过渡期的薄弱环节」** 评论者指出，后量子临时密钥交换可针对 HNDL 威胁，但由于认证仍依赖非后量子机制，握手在理论上仍可能遭受中间人攻击。也有用户因易用性倾向升级到 v1.106，并将其视为整个生态逐步淘汰传统椭圆曲线认证的一部分；这些属于评论者观点，而非独立实测结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/docs/concepts/post-quantum-cryptography">Post-quantum cryptography · Tailscale Docs</a></li>
<li><a href="https://tailscale.com/docs/concepts/tailscale-encryption">Tailscale encryption · Tailscale Docs</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#key exchange`, `#Tailscale`, `#WireGuard`, `#network security`

---

<a id="item-tech-news-6"></a>
### [开放权重模型与前沿模型的差距](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka 的文章从基准测试、硬件约束和真实任务效用三个角度，评估开放权重模型与领先模型之间的能力差距，核心问题是榜单表现能否代表实际可用性。现有材料仅提供文章主题和分析摘要，未包含具体模型、版本、分数、评测方法或可复现结果，因此无法核实文章结论及其严谨性。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「如何理解模型能力差距」** 衡量开权重模型的“落后幅度”，需要将其与专有前沿模型置于同一评测基准下比较；该文追踪了 2024 年 5 月至 2026 年 12 月间两者差距的变化。但现有来源未说明基准选择、评测方法或具体结果，因此无法判断这些差距能否代表真实任务中的实用性。

**「模型选型影响」** 对于需要在开放权重与闭源模型之间选型的团队，不应仅依据综合基准排名，而应使用自身数据任务比较准确率、部署与自托管成本、硬件要求、隐私和微调能力。现有基准快照与生产分析都把能力、速度和成本的权衡纳入评估，这意味着榜单领先并不自动等于实际部署效果更好。

**「社区如何看待模型差距」** 部分评论者反对单纯追逐基准排名，认为两三年前的模型配合适当护栏已能完成不少实际任务；另有评论者依据文章图表估算领先中国模型约落后 6 至 7 个月，并认为西方实验室近期的能力提升速度可能正在加快，这些均属于评论者判断。也有用户称，在美国服务商使用 DeepSeek Flash 1017 并命中缓存时，每美元可处理 1 亿 tokens、月均花费约 7 美元，但这只是个人使用报告，不能视为独立成本或性能基准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight Models ? | Sebastian Raschka, PhD</a></li>
<li><a href="https://www.gmicloud.ai/en/blog/ai-model-benchmarks-august-2026-open-weight-models-catch-the-frontier">AI Model Benchmarks August 2026: Open-Weight Models Catch the ...</a></li>
<li><a href="https://vector-labs.ai/insights/open-weight-models-in-production-what-the-performance-gap-actually-costs-and-when-it-stops-mattering">Open-Weight Models in Production: What the Performance Gap ...</a></li>
<li><a href="https://plotly.com/blog/open-models-vs-closed-models-2026/">Open Models vs. Closed Models in 2026 - Plotly</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#AI benchmarks`, `#model evaluation`, `#open-source AI`

---

<a id="item-tech-news-7"></a>
### [misa77：更快解压与更慢压缩的权衡](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 7.0/10

Show HN 开源项目 misa77 宣称解压速度最高可达 zstd 的 3 倍，并称压缩率优于 zstd，潜在受益者是解压耗时占主导、能够接受压缩变慢的用户。评论者 \[orlp\] 援引 AMD 平台上的 lzbench 数据称，zstd -2 的压缩速度约为 350 MB/s，而相近压缩率下的 misa77 约为 10 MB/s；这是评论者提供的实测数字，尚不能视为已独立复现的结论。现有讨论还列出 TurboBench 和 ClickHouse 真实数据集测试入口，并出现询问 1.0 发布计划的内容，说明项目仍较早期，项目方的“最高 3 倍”与压缩率优势仍需更多可复现基准确认。

hackernews · nonadhocproblem · 12月3日 08:07 · [社区讨论](https://news.ycombinator.com/item?id=50742379)

**「比较基准：zstd」** misa77 的性能主张主要对标 zstd；Meta 将 zstd 定位为面向实时压缩场景的快速无损算法，并强调其 zlib 级速度和更优压缩率。理解“最高 3 倍解压速度”时，需要分别考察解压吞吐、压缩吞吐、压缩率和压缩级别，不能将单项结果直接视为全面优于 zstd。

**「解压优先场景值得测试，写入密集场景需谨慎」** 对读取延迟敏感的系统，misa77 值得纳入解压吞吐基准，因为项目声称其解压速度最高可达 zstd 的 3 倍；独立 Rust 实现 m77rip 在 AVX2 Silesia 测试中也与 C++ 参考实现大致持平，提供了另一条集成路径。不过，\[orlp\] 报告 misa77 在相近压缩率下压缩吞吐仅约 10 MB/s，远低于其测得的 zstd -2 约 350 MB/s，因此归档、备份和日志采集等写入频繁的场景不宜直接替换 zstd，应先按真实工作负载复测。

**「工程标准与复现问题」** \[orlp\] 认为，新压缩算法的参考实现几乎完全采用安全 Rust 应是基本要求，并指出 lzbench 可用于比较压缩吞吐；这是其个人工程判断。\[powturbo\] 和 \[zX41ZdbW\] 分别分享 TurboBench 与 ClickHouse 真实数据集测试链接，但评论中没有完整结果，因而尚不足以判断“最高 3 倍”的解压优势能否复现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/meta/zstd">meta/ zstd : Zstandard - Fast real-time compression algorithm · GitHub</a></li>
<li><a href="https://encode.su/threads/4514-misa77-ridiculously-fast-decompression-at-good-ratios">misa 77 : ridiculously fast decompression at good ratios</a></li>

</ul>
</details>

**标签**: `#data compression`, `#zstd`, `#performance benchmarking`, `#systems engineering`, `#open source`

---

<a id="item-tech-news-8"></a>
### [Cloudflare CEO 敦促尽快迁移后量子密码](https://simonwillison.net/2026/Dec/3/matthew-prince/) ⭐️ 7.0/10

Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI 和 Oracle 发布联合声明，支持美国政府关于采用 NIST 后量子密码（PQC）标准并加快迁移的指导意见。Cloudflare 首席执行官 Matthew Prince 称该声明“非常重要”，相关各方已获得某些情况的简报，但暂时不能公开全部细节；他敦促加密系统尽快迁移到后量子标准，并强调其紧迫性。当前引文未提供各公司的具体迁移方案、时间表或实施验证结果。

rss · Simon Willison · 12月3日 05:06

**「联合声明与迁移路径」** Cloudflare CEO Matthew Prince 的引语直接回应亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 于 2026 年 12 月 2 日发布的联合声明；该声明支持美国政府关于采用 NIST 后量子密码标准并加快迁移的指导意见。随文材料将迁移路径概括为先盘点密码资产、将 TLS 升级至 1.3，再转向 ML-DSA、ML-KEM 等 PQC 算法，并称 P-256、Ed25519 不符合该公告要求，RSA 3072 与 P-384 只能作为过渡。

**「对加密系统运维方的直接影响」** 运营加密系统的机构现在有明确的行动清单：清点密码资产、将 TLS 升级到 1.3 并启用合规加密配置，同时把 P-256、Ed25519 等 256 位椭圆曲线算法纳入必须替换的范围，RSA 3072 与 P-384 只能作为过渡，最终目标是 ML-DSA（签名）与 ML-KEM（密钥封装），这意味着大量仍依赖传统非对称算法的 TLS 服务、证书体系与代码签名链路需要尽快改造。兼容性方面需要注意，NIST IR 8547 指出迁移初期可能需要部署混合方案，即在密钥生成或签名时同时使用抗量子算法与仍易受量子攻击的旧算法；而 ML-DSA、SLH-DSA 和 ML-KEM 已于 2024 年 8 月 13 日随 FIPS 203/204/205 获批，NIST 的表述是它们“现在已经可以使用”，因此组织不必等待新标准出炉即可着手实施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/joint-statement-post-quantum-cryptography/">Joint statement on transition to post - quantum ... | OpenAI</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf">Transition to Post-Quantum Cryptography Standards</a></li>
<li><a href="https://shattered.io/ml-kem-ml-dsa-slh-dsa-compared-2026/">ML-KEM vs ML-DSA vs SLH-DSA: NIST PQC Compared [2026]</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#encryption`, `#cryptography migration`, `#cloud security`

---

<a id="item-tech-news-9"></a>
### [Anthropic 通过 AWS AI Factories 支持 Claude 本地部署](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 7.0/10

Anthropic 宣布，获准地区的企业现在可通过 AWS AI Factories 在自有数据中心运行 Claude，模型推理在本地完成，输入和输出不会离开数据中心。企业仍需向 AWS 提供机房、电力和冷却设施，并通过 Amazon Bedrock 调用 Claude；目前公告未说明具体适用地区、模型配置、性能、成本及部署限制。

telegram · zaihuapd · 12月3日 07:00

**「AWS AI Factories 的部署分工」** 这种“本地部署”采用 AWS AI Factories 的交付模式：AWS 负责搭建和运营专用基础设施，企业提供机房、电力与冷却设施，再通过 Amazon Bedrock 调用 Claude。Anthropic 的官方说明将其列为在企业自有数据中心使用 Claude Opus、Sonnet 和 Haiku 模型家族的一种方式。

**「企业部署影响」** 对有数据驻留、监管或安全隔离要求的企业，这提供了在自有数据中心调用 Claude 的实际路径，并可继续接入现有 AWS 服务、工具和数据管道。企业需先确认所在地区是否具备使用资格，同时承担机房、电力和冷却设施的投入；AWS 将负责部署和运营专用基础设施，双方还需约定运营方国籍及安全审查条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Run Claude on premises via AWS AI Factories | Claude by Anthropic</a></li>
<li><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Run Claude on premises via AWS AI Factories | Claude by Anthropic</a></li>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/">AWS AI Factories now bring Anthropic and OpenAI models to ...</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on-premises via AI Factories</a></li>

</ul>
</details>

**标签**: `#Claude`, `#本地部署`, `#AWS AI Factories`, `#企业 AI`, `#数据隐私`

---

<a id="item-tech-news-10"></a>
### [工信部拟以强制国标规范人形机器人情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

工信部正就人形机器人强制性伦理国家标准公开征求意见，拟限制情感陪伴功能，禁止机器人诱导用户产生情感依赖，目前尚未成为最终标准。方案要求机器人开机期间持续披露机器身份，亲密身体接触须取得用户事先明确确认，并允许用户一键关闭情感模式。数据治理方面，拟要求生物识别数据加密存储，并在机器人报废时不可逆地清除全部数据。

telegram · zaihuapd · 12月3日 13:04

**「标准背景」** 人形机器人同时涉及情感交互、身体接触、生物识别数据和报废处置，因此伦理治理被放在全生命周期而非单一功能中处理。当前内容仍属于强制性国家标准征求意见方案，身份披露、接触确认、情感模式关闭和数据清除等要求尚未构成已生效的合规义务。

**「厂商需提前调整交互与数据设计」** 对中国境内的人形机器人厂商和开发者而言，若征求意见稿按现有方案落地，情感陪伴、亲密接触、生物识别数据存储及报废清除等环节都需要加入相应合规设计，包括持续披露机器人身份、事前明确确认亲密接触和一键关闭情感模式。由于目前仍处于公开征求意见阶段，拟议要求尚不能视为已生效标准，相关团队应等待最终文本、适用范围和实施日期后再确定产品改造时间表。

**标签**: `#人形机器人`, `#强制性国标`, `#AI伦理`, `#数据隐私`, `#机器人监管`

---

<a id="item-tech-news-11"></a>
### [深度求索公布权重开源三级风险标准](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

深度求索发布 AI 系统性风险管理政策摘要，按 L1 至 L3 三档风险等级管理模型权重开源，并对权重开源与网页、API 服务分别评估、在四个风险领域逐项分级。所有拟开源模型都必须关闭服务层防护后接受评测；L1 可公开权重，L2 及以上须经伦理委员会批准。达到或超过相关领域前沿水平的 L3 模型还须通过红线分析，确认剩余风险与红线之间具有充分安全裕度并记录依据。该文件目前只是政策摘要，尚未披露完整方法、适用范围或实际执行效果。

telegram · zaihuapd · 12月3日 14:18

**「理解风险分档的前提」** 模型权重开源与网页、API 服务开放需要分开评估，因为权重一旦发布，原有的服务层防护便无法随模型一同交付，而托管服务仍可在服务端实施控制。DeepSeek 的 L1 至 L3 分档正是建立在这一区别之上，并以关闭服务层防护后的评测结果作为开放权重审批的基础。

**「高风险模型开源面临额外门槛」** 对计划公开 DeepSeek 模型权重的团队，发布流程将新增明确要求：所有拟开源模型都要在关闭服务层防护后接受评测，L2 及以上模型还需获得伦理委员会批准。达到或超过相关领域前沿水平的 L3 模型还须通过红线分析，记录剩余风险与安全红线之间的充分裕度，因此其权重公开将受到更严格的审批和证据约束。政策摘要尚未披露完整方法、适用范围及实际执行效果，相关团队仍需关注后续细则。

**标签**: `#AI 治理`, `#模型权重开源`, `#AI 安全`, `#风险分级`, `#DeepSeek`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [加密政治捐助者向特朗普媒体公司提供 4.5 亿美元贷款](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 7.0/10

据证券文件，Coinbase 和 Blockchain.com 合计向特朗普媒体与科技集团提供 4.5 亿美元比特币抵押贷款，帮助其偿还近 9 亿美元到期债务，其中 Coinbase 出资 2.5 亿美元、Blockchain.com 出资 2 亿美元。Coincoe 在贷款前 24 天刚获批设立国家信托银行，但双方何时开始谈判、贷款条款是否优于其他企业借款人仍不清楚。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 此前，特朗普媒体的投资者可要求提前偿还与其比特币投资相关的可转换债务；到 2025 年 11 月 30 日，所有持有人均行使该权利，需收回 8.835 亿美元。Coinbase 和 Blockchain.com 提供的 4.5 亿美元新贷款用于覆盖这笔近 9 亿美元的还款缺口，其余部分由出售比特币相关证券等方式筹措。

**「财务与监管影响」** 特朗普媒体新增 4.5 亿美元比特币抵押贷款后须定期付息，若违约，部分比特币持仓可能被处置；两家加密企业同时是政治捐助者和特朗普媒体债权人，而 Coinbase 又获联邦银行业牌照，使贷款与政府监管之间的潜在利益冲突受到关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gate.com/news/detail/trump-media-borrows-450m-from-coinbase-and-blockchaincom-against-bitcoin-to-26049092">Trump Media Borrows $450M From Coinbase and Blockchain.com ...</a></li>
<li><a href="https://www.securities.io/coinbase-wins-final-occ-approval-for-national-trust-bank/">Coinbase Wins Final OCC Approval for National Trust Bank</a></li>

</ul>
</details>

**标签**: `#Trump Media`, `#crypto lending`, `#political financing`, `#Coinbase`, `#regulatory conflicts`

---