---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 48 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [Chrome 将停止信任 ECDSA P-256 CA 密钥](#item-tech-news-1) ⭐️ 8.0/10
2. [MiniMax M4 发布技术报告，权重尚未公开](#item-tech-news-2) ⭐️ 8.0/10
3. [Tailscale v1.106 引入后量子密钥交换](#item-tech-news-3) ⭐️ 8.0/10
4. [Qwen4-35B-A3B 开源：30 亿激活参数、百万上下文](#item-tech-news-4) ⭐️ 8.0/10
5. [开放权重模型究竟落后多少](#item-tech-news-5) ⭐️ 8.0/10
6. [亚马逊将 Trainium3 推向外部市场](#item-tech-news-6) ⭐️ 8.0/10
7. [Cloudflare 计划 2027 年全面转向后量子密码](#item-tech-news-7) ⭐️ 7.0/10
8. [Prelude 9B 开放权重、训练数据与日志](#item-tech-news-8) ⭐️ 7.0/10
9. [单张 RTX 4090 运行未修改的 748B DeepSeek-v4.1-Flash](#item-tech-news-9) ⭐️ 7.0/10
10. [生成式 AI 之后的技术决策债务](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [Qwen4-35B-A3B 的 vLLM 首日支持](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI 数学证明并非靠蛮力搜索](#item-tech-blog-2) ⭐️ 6.0/10

**财经新闻**
1. [特朗普签署法案放宽电力设施监管](#item-finance-news-1) ⭐️ 8.0/10
2. [美国 CFTC 拟收紧预测市场激励与营销规则](#item-finance-news-2) ⭐️ 7.0/10
3. [量子加密风险引发比特币下跌、黄金大涨](#item-finance-news-3) ⭐️ 7.0/10
4. [特朗普媒体获 4.5 亿美元比特币抵押贷款](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Chrome 将停止信任 ECDSA P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google Chrome 安全团队宣布，计划自 2027 年 3 月 15 日起不再信任使用 ECDSA P-256（secp256r1）密钥的证书颁发机构（CA）。仍在证书链中使用此类 CA 的网站需要更换证书，否则 Chrome 将显示全屏警告页；此次调整针对 CA 信任，并非全面停止信任所有使用 P-256 的叶证书。Mozilla 同日表示，因美国国家安全局建议立即迁移后量子密码，Firefox 将调整密钥共享配置，在无法采用混合后量子方案时优先选择 P-384 而非 P-256。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「CA 信任与算法安全」** 这项变更发生在浏览器的 CA 信任链层面：Chrome 宣布从 2027 年 3 月 15 日起不再默认信任使用 ECDSA P-256（secp256r1）密钥的 CA，证书链依赖此类 CA 的网站需要迁移到仍受信任的证书链。公告针对的是 CA 公钥的信任策略，并不等于宣称 secp256r1 已被攻破；评论中有关椭圆曲线整体“被破解”的说法没有得到所给来源证实。

**「证书链迁移要求」** Chrome 的计划将于 2027 年 3 月 15 日生效，仍依赖 ECDSA P-256 CA 密钥的证书链将不再获得 Chrome 默认信任。相关 CA 和网站运维者需要在截止日期前改用仍受信任的 CA 密钥并重新签发证书，否则用户访问这些网站时会看到全屏警告页，而不会进入常规的 HTTPS 可信状态。

**「社区讨论」** 部分评论者将 Chrome 的计划解读为 ECC P-256 可能已被削弱甚至面临暴力破解风险，但现有材料没有提供支持这些说法的技术证据。另有评论者询问，在 NSA 推荐 P-384 与 ML-KEM-1024 的情况下，浏览器为何集中采用 X25519MLKEM768，以及这是否涉及数据包大小等实际限制；材料中尚无解答。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>

</ul>
</details>

**标签**: `#Chrome`, `#TLS`, `#PKI`, `#post-quantum cryptography`, `#elliptic-curve cryptography`

---

<a id="item-tech-news-2"></a>
### [MiniMax M4 发布技术报告，权重尚未公开](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 2026 年 12 月 3 日发布 M4 技术报告：这是一款原生多模态 MoE 模型，总参数 2.74 万亿、每个 token 激活 660 亿参数，并支持 100 万 token 上下文。官方称其在长周期编程和智能体任务中位居开源模型前列，并报告 M4 在华为升腾 950DT 上单芯片解码吞吐达 1589 tps、每用户吞吐达 100 tps；这些属于厂商测试结果，真实模型质量仍待独立验证。需要注意，官方同时表示模型权重尚未公布，因此该项目目前是已发布技术报告和性能指标，而不是已经可下载使用的开放权重模型。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「MoE 的参数口径」** MoE（Mixture-of-Experts，混合专家）模型处理每个 token 时只调用部分专家网络，因此“总参数量”与“每 token 激活参数量”代表不同的资源成本：前者主要关系到权重存储和内存占用，后者更直接影响单 token 的计算量。MiniMax 官方称 M4 为原生多模态模型，总参数 2.74 万亿、每 token 激活 660 亿参数，并支持 100 万 token 上下文；这些属于厂商公布的设计规格，跨芯片吞吐比较还取决于运行时、批处理和量化配置，不能仅凭参数量推断实际效率。

**「升腾推理潜力与部署前提」** 对使用升腾等非英伟达加速器的推理团队，M4 后续开放权重后可能显著改善单卡吞吐：在 100 TPS 输出速度下，MiniMax 称升腾 950DT 上的 M4 吞吐是英伟达 GB300 上 Kimi K3.1 的 3 倍，即使前者只有后者 50% 的 HBM 容量和 13% 的算力；其 GitHub 材料也称，M4 的吞吐和延迟优于运行在 GB300 上的多种更小型开放权重模型。不过，目前模型权重尚未发布，上述数字也主要来自厂商材料而非独立实测，因此团队不宜立即据此调整容量或采购计划，应等待权重可用后在目标硬件上复测。

**「社区关注效率与基准可信度」** 多位评论者对 M4 在升腾 950DT 上的单芯片吞吐及相对 GB300 的成本效率表示惊讶，认为其对国产芯片部署具有吸引力，但这仍是对厂商图表的评价而非独立测量。也有用户根据 M2、M3 的实际体验质疑 M4 可能存在基准过拟合，建议先在真实编程任务中谨慎评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#multimodal AI`, `#mixture-of-experts`, `#AI inference`, `#AI accelerators`

---

<a id="item-tech-news-3"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 引入后量子密钥交换，为隧道内流量降低“现在收集、以后解密”（HNDL）攻击的风险。此次变更覆盖临时密钥交换，而不是把 WireGuard 的 Noise 握手或其他安全属性整体后量子化；隧道之外的数据以及静态数据仍不在该功能的保护范围内。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「后量子混合握手的作用范围」** 后量子密钥交换针对的是“现在截获、以后解密”（harvest now, decrypt later）风险，即攻击者先收集加密流量，待未来具备量子解密能力后再尝试还原。Tailscale 1.106 让运行 1.106 或更高版本的两台设备在建立隧道时自动采用混合握手，但这增加的是密钥交换阶段的抗量子保护，并不意味着 WireGuard 的全部安全属性都已实现后量子安全。

**「实际影响」** 用户可借助 Tailscale v1.106，让缺少后量子能力的应用和基础设施在隧道传输时获得针对 HNDL 的额外缓解。不过，安全团队仍需分别保护隧道外链路、端点和静态数据，也不能把这一更新视为 WireGuard 全套握手已具备后量子保护。

**「社区讨论」** 评论者 tptacek 认为，这项设计能抵抗 HNDL，却不覆盖 WireGuard Noise 握手的全部安全属性，并提出临时交换仍存在理论上的中间人攻击风险。gz5 则强调，它的主要实际价值在于让非后量子就绪的应用跨越同样缺乏后量子能力的网络时获得隧道内缓解；cube00 另就默认参与分析和广告的隐私选择提出批评。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post - quantum key exchange in Tailscale v 1 . 106</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#key exchange`, `#Tailscale`, `#WireGuard`, `#network security`

---

<a id="item-tech-news-4"></a>
### [Qwen4-35B-A3B 开源：30 亿激活参数、百万上下文](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

千问团队于 12 月 4 日在魔搭社区和 Hugging Face 开放 Qwen4-35B-A3B 模型权重，采用 Apache 2.0 许可证，开发者可免费下载、部署并商用。该原生多模态模型采用混合专家（MoE）架构，每次推理激活 30 亿参数并支持 100 万词元上下文；千问团队称其量化版本可在单张显卡上运行。社区援引 Artificial Analysis Intelligence Index v5.0.2 称其得分为 25，低于 Mistral Large 4 的 26 和 Qwen3.8-Flash-Next 的 28，因此在这项单项评测中并非领先。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**「A3B 混合专家架构的含义」** Qwen4-35B-A3B 采用混合专家（MoE）架构：“35B”表示约 350 亿参数的模型总规模，“A3B”表示推理时仅激活其中约 30 亿参数，因此每次计算实际参与的参数少于完整模型规模。本地部署仍需取得完整权重；官方 Qwen4 仓库列出了其 Hugging Face 模型，并说明多数大模型框架可通过模型 ID 自动下载。

**「本地部署与商用」** 开发者可通过 Unsloth 获取 GGUF 量化权重，并按硬件选择 MLX、GGUF 或 NVFP4 格式，在本地运行这款总参数 35B、每次激活 3B 的原生多模态 MoE 模型，用于视觉处理与代理式编程；官方所称量化版本可单卡运行，降低了本地部署门槛，但不应等同于所有显卡都能承载 100 万词元上下文。Apache 2.0 许可允许下载、部署和商用，为微调及产品化减少授权摩擦；由于 Unsloth 的量化基准仍在更新，选定量化版本前应结合自身任务实测精度与速度。

**「本地部署体验与评测反馈」** 一名用户报告在 RTX 6000 MaxQ 96GB 上使用 NVFP4 与 DFlash2 四通道时，可运行 100 万上下文并达到每秒 438 个词元，FP8 配置为每秒 359 个词元；其评价是编码能力不错，但复杂任务的提示遵循程度不及 Qwen3.8-Flash-Next。另一名用户在做图像转 HTML 测试时认为，这是其首次见到能呈现页面“S”形视觉效果的本地模型，但工具使用仍不理想；社区还分享了 Unsloth 提供的 GGUF 量化权重及量化分析。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/QwenLM/Qwen4">GitHub - QwenLM/ Qwen 4 : Qwen 4 is the foundation model developed...</a></li>
<li><a href="https://huggingface.co/palmfuture/Qwen4-35B-A3B-GPTQ-Int4">palmfuture/ Qwen 4 - 35 B - A 3 B -GPTQ-Int4 · Hugging Face</a></li>
<li><a href="https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF">unsloth / Qwen 4 - 35 B - A 3 B - GGUF · Hugging Face</a></li>
<li><a href="https://unsloth.ai/docs/models/qwen4">Qwen 4 35 B - A 3 B : How to Run Locally | Unsloth Documentation</a></li>

</ul>
</details>

**标签**: `#Qwen`, `#large language models`, `#multimodal AI`, `#local inference`, `#model benchmarks`

---

<a id="item-tech-news-5"></a>
### [开放权重模型究竟落后多少](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

新文章将开放权重 AI 模型与领先闭源系统的差距作为比较对象，重点考察基准测试中的落后幅度是否对应实际任务能力上的显著差距。现有材料将讨论重点概括为模型蒸馏、算力不对称、基准设计及模型的实际适用性，但未提供正文、模型版本、测试成绩或最终结论，因此无法核验具体差距数值。读者应将这篇文章视为比较开放与闭源模型的分析框架，而不是已经得到充分证据支持的“落后多少”定论。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「“落后”如何衡量」** 理解这项比较的关键，是把“落后”定义为开放权重模型追平闭源前沿模型此前基准分数所需的时间差，而不是简单比较发布日期；Raschka 的文章按这种方式衡量了 2024 至 2026 年的模型。相关摘要援引 Mozilla 9 月 15 日的分析称，最强的中国开放权重模型约落后 4.4 个月，另有摘要援引 EpochAI 给出约 4 个月的差距，因此这一量级应视为特定基准和时间截点下的结果。

**「选型应依据任务与部署成本」** 对实际选型而言，开放权重模型与闭源模型的差距不应只看基准榜单，而应按具体任务比较效果，并核算自托管、推理成本和规模化延迟。Databricks 指出，在前沿 GPU 上部署开放权重模型时，需要定制推理引擎和优化内核才能维持规模化的成本效率，因此计划迁移的企业应先做真实工作负载测试，而不能仅凭接近的基准成绩决定。

**「评论者质疑唯分数论」** 评论者认为，单纯追逐榜单会掩盖实际使用价值：较旧模型配合适当的护栏机制仍可胜任部分任务，速度、价格和具体需求应与前沿模型排名分开衡量。另有评论指出蒸馏、算力与硬件资源不对称以及不同模型的“刷榜”方式会扭曲对比；一位评论者据图表估计开放模型约落后六至七个月，但这只是个人判断，现有材料不足以核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>
<li><a href="https://pastagi.com/news/open-weights-vs-frontier-models/">Open Weights vs Frontier Models Is a 4.4 Month Call - PastAGI</a></li>
<li><a href="https://gentic.news/article/open-weight-models-trail-frontier">Open - Weight Models Trail Frontier AI by Four… | gentic.news</a></li>
<li><a href="https://www.kdnuggets.com/open-source-vs-proprietary-llms-a-decision-framework-for-2026">Open Source vs. Proprietary LLMs: A Decision Framework for ...</a></li>
<li><a href="https://vector-labs.ai/insights/open-weight-models-in-production-what-the-performance-gap-actually-costs-and-when-it-stops-mattering">Open-Weight Models in Production: What the Performance Gap ...</a></li>
<li><a href="https://www.databricks.com/blog/enterprise-case-open-weight-models-databricks">The Enterprise Case for Open-Weight Models on Databricks</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#AI benchmarks`, `#model distillation`, `#open versus closed AI`

---

<a id="item-tech-news-6"></a>
### [亚马逊将 Trainium3 推向外部市场](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

SemiAnalysis 报道称，亚马逊已将 Trainium3 部署至 InferenceX，其微基准测试显示该芯片在特定工作负载上的每美元性能优于 Nvidia GB300，但现有摘录未提供足够细节，无法独立验证这一优势。Annapurna 已被重组为直接向 CEO Andy Jassy 汇报、拥有独立损益表的组织；Jassy 在 2026 年第三季度财报电话会上表示，Trainium3 的外部销售将于次年启动，因此目前仍属于已公布的计划，而非已经公开出货的商用产品。Re:Invent 2026 还发布了面向低延迟解码的 SRAM 芯片 Trainium3SR，并披露了 Trainium4 与 Graviton5 的部分进展。

rss · Semianalysis · 12月4日 04:01

**「Trainium 产品脉络」** Trainium 是 Annapurna 为 AWS 机器学习训练与推理开发的自研加速器系列，Trainium3 SR 则是其中面向低延迟解码的 SRAM 型号。Amazon 官方资料称，Ergo 在 Trainium3 和 Trainium3 SR 上最高可生成每秒 2,200 个输出 token，而后续一代 Trainium4 的计算能力是 Trainium3 的 10 倍。

**「对采购与部署的影响」** AWS 客户未来可能不再只能租用 Trainium，而是能从 AWS 体系外直接采购 Trainium 系统，将自建推理基础设施纳入选型；不过外部报道将面向外部数据中心的出货时间指向 2027 年末，近期不能将其视为已经开放购买的现货产品。采购方也应把 SemiAnalysis 所称的“每美元性能优于 GB300”限定在 InferenceX 及其测试条件内，并在采用前用自身模型和部署环境验证，而不能将其视为所有工作负载均已得到独立证实的普遍优势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip">Amazon ’s Trainium 3 SR , Trainium4, Graviton5, and Nitro v7 Explained</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/amazon-plans-sell-trainium-ai-174135999.html?fr=sycsrp_catchall">Amazon Plans to Sell Trainium AI Chip Systems Directly to ...</a></li>
<li><a href="https://www.forbes.com/sites/jonmarkman/2026/11/30/amazon-takes-on-nvidia-with-plans-to-sell-trainium-ai-chips-outside-aws/">Amazon Trainium AI Chips Take Aim At Nvidia - Forbes</a></li>

</ul>
</details>

**标签**: `#AI accelerators`, `#custom silicon`, `#Amazon Web Services`, `#Trainium3`, `#performance benchmarking`

---

<a id="item-tech-news-7"></a>
### [Cloudflare 计划 2027 年全面转向后量子密码](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 7.0/10

Cloudflare 计划在 2027 年实现“全面后量子化”，以使用后量子密码应对量子计算对传统公钥密码的威胁。该目标目前是未来承诺，而非已经交付或独立验证的能力；现有材料没有说明“全面”涵盖哪些服务、具体采用哪些标准或算法、兼容策略及完成标准。现有信息只能确认其 2027 年目标与迁移方向，实际覆盖范围和部署细节仍待披露。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「后量子迁移的基础」** 后量子密码（PQC）是为应对量子计算机可能破解 RSA、椭圆曲线等现行公钥密码体系而开发的替代方案，重点是抵抗量子攻击，而非笼统地防御所有 AI 攻击。Cloudflare 称其已推动后量子密码发展近十年，并表示已准备在 2027 年第一季度签发后量子 MTC 证书，以支持 WebPKI 和未来的证书机构；因此，2027 年全面后量子化目前仍是前瞻性部署目标，而非已经完成的能力。

**「2027 年证书迁移带来兼容性检查点」** Cloudflare 将全面后量子化期限从 2029 年提前至 2027 年，并计划届时以量子安全的 Merkle Tree Certificates 替换 TLS 证书。使用 Cloudflare 的组织应在此前验证客户端、证书校验及自动化流程能否处理新的证书类型。Cloudflare 称目前已有 73% 的人类流量采用后量子加密，说明全面迁移尚未完成；该比例及其“AI 加速研究令迁移更紧迫”的判断均属于厂商陈述，并非独立验证结果。

**「迁移紧迫性仍有分歧」** 评论者对迁移紧迫性存在分歧：有人转述 Cloudflare CEO 称使用 RSA 或椭圆曲线密码的系统应视为可能已遭攻破，也有人指出后量子算法主要针对 Shor 等量子攻击设计，并不自动排除 AI 发现新弱点的可能；这些说法未获所给材料独立验证。另有评论者提醒不要因 Cloudflare 的承诺而让其他部署者放松自身迁移，尤其应维护去中心化系统的安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://t.me/turboproject/5696">AI Projects – Telegram</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/cloudflare-accelerates-full-shift-to-post-quantum-encryption-amid-ai-driven-cracking-fears-tls-certificates-to-be-replaced-with-quantum-safe-merkle-tree-certificates-in-2027">Cloudflare accelerates full shift to post-quantum encryption ...</a></li>
<li><a href="https://blog.cloudflare.com/pq-is-still-safe/">Post-quantum cryptography is still safe | Cloudflare Blog</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#cybersecurity`, `#cryptography migration`

---

<a id="item-tech-news-8"></a>
### [Prelude 9B 开放权重、训练数据与日志](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

OpenEuroLLM 发布 9B 参数模型 Prelude 9B，项目方称其以 Apache 2.0 提供基础模型权重、退火前后检查点、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志及评测结果，并宣称可公开观察训练过程。指令版检查点仍待发布，因此本次交付主要面向模型训练与研究复现。现有材料未提供可核验的独立基准结果，也尚无证据证明其实际影响，模型质量仍需实测。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「Prelude 的训练背景」** Prelude 的 9B dense base model 属于 OpenEuroLLM 的模型训练项目，在 CINECA 的 Leonardo 超算上完成训练，相关的 Hugging Face 仓库和进度跟踪器用于记录模型检查点及训练运行状态。官方发布说明还区分了当前发布范围：instruct 版本仍待发布，因此这次开放的重点是基础模型及其训练、检查点工件，而不是已经发布的指令微调模型。

**「影响」** 研究者和开发者现在可以在 Apache 2.0 许可下取得 Prelude 9B 的权重、训练数据与代码、中间检查点、Weights &amp; Biases 日志和评测资源，用于审计训练过程、继续训练和复现实验；官方评测笔记本还支持在英语、多语、德语、挪威语和芬兰语基准上将其与全开放及开放权重同类模型比较。不过，Prelude 仍是多语言稠密基座模型，并非已完成指令微调、对齐和安全训练的助手，因此不适合直接作为聊天模型部署，其实际质量仍需独立基准测试验证。

**「社区对开放程度的看法」** maxloh 和 armcat 认可训练代码、数据准备及 W&amp;B 日志同时开放，认为这种可观察性比单纯开放权重更接近“真正的开源”。其他人态度更谨慎：prideout 推测后续可能是 32B，并提到公开训练进度页面；smayokart 则质疑此类项目的影响和欧洲资金动机，同时希望其能促进欧洲技术主权。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from... | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude-base">openeurollm / prelude -base · Hugging Face</a></li>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://explainx.ai/blog/openeurollm-prelude-9b-training-data-code-apache-december-2026">Prelude 9B: OpenEuroLLM Publishes Data, Code, 10T Tokens ...</a></li>
<li><a href="https://github.com/OpenEuroLLM/notebooks/tree/main/prelude-evaluations-model-card">notebooks/prelude-evaluations-model-card at main ... - GitHub</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model training`, `#AI reproducibility`, `#European AI`, `#Hugging Face`

---

<a id="item-tech-news-9"></a>
### [单张 RTX 4090 运行未修改的 748B DeepSeek-v4.1-Flash](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

Axel Labs 的研究项目展示了在单张 NVIDIA RTX 4090 上运行未修改的 748B 参数 DeepSeek-v4.1-Flash，方案依赖显存与大容量系统内存之间的卸载。所给材料没有列出实际 RAM 用量、预填充与解码速度、测试长度或完整复现步骤，因此它证明的是单卡配置能够完成推理，而非已达到某个吞吐指标或适合普通个人设备；这也不是 DeepSeek-v4.1-Flash 的新模型发布。

hackernews · bobbitybobob · 12月3日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50751970)

**「稀疏 MoE 与显存卸载」** 748B 是该模型的总参数量；DeepSeek-V4.1-Flash 采用稀疏 MoE 结构，包含 40 层、每层 384 个路由专家，并为每个 token 选择其中 6 个，因此并非每个 token 都计算全部专家参数，但完整权重仍需存储。单张 RTX 4090 只有 24 GB 显存，而官方发行权重为 510.3 GB，所以这类实验的关键前提是依赖主机内存卸载；Axel Engine 相关配置使用约 468.1 GiB 内存，并在 SVG 请求上报告了 78.76 token/s，说明内存容量、带宽和推理实现同样重要。

**「实际部署影响」** 这项成果为本地部署 748B 模型提供的是依赖主机内存卸载的路径，而非让模型完全装入单张 RTX 4090；社区配置描述涉及约 500—512GB 系统内存，有人估算仅内存成本就约 2 万美元，因此选型时应同时核算内存容量、卸载带宽、量化方式和目标吞吐量，不能只比较显卡数量。项目 Maya 的公开自测显示软件栈与硬件组合差异显著：两张 RTX 5090 加一张 RTX 4090 最高报告 149 tok/s，四张 RTX 4090 报告 118 tok/s；这些数字仍需结合实际提示长度和任务重新基准测试。

**「社区实测与卸载路线之争」** 评论者 edg5000 报告在 6GB RTX 2060、64GB DDR4 和旧 Xeon 上以发布权重运行 Qwen4 28B MoE，得到约 30 tok/s、预填充约 2 分钟，并称其能完成基础表格和 Python 脚本任务；PcChip 则在 32 核 EPYC、512GB DDR4、2×3090 和 2×4090 上运行量化版 DeepSeek 4.1 Flash 与 Project Maya，仅报告约 40 tok/s 解码。proxysna 认为 500GB 级 RAM 卸载虽可行，但 NVMe 卸载优化才是更现实的路线，并称另一套多 GPU 配置可达到约 300 tok/s；这些数字均为评论者自报，不能直接视为同等条件下的横向基准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748 B DeepSeek - V 4 . 1 - Flash on one RTX 4090 · Axel Labs</a></li>
<li><a href="https://cisoclub.ru/axel-engine-zapustil-polnuju-deepseek-v4-1-flash-na-odnoj-rtx-4090-i-468-1-gib-ozu/">Полную DeepSeek - V 4 . 1 - Flash запустили на одной RTX 4090 и 468...</a></li>
<li><a href="https://huggingface.co/IndrasMirror/DeepSeek-V4.1-Flash-1017-XQ-Uncensored">IndrasMirror/ DeepSeek - V 4 . 1 - Flash -1017-XQ-Uncensored · Hugging...</a></li>
<li><a href="https://github.com/mw00/project-maya">GitHub - mw00/project-maya: Run GLM-5.3 (744B), DeepSeek-V4.1 ...</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#LLM inference`, `#GPU offloading`, `#local AI`, `#consumer hardware`

---

<a id="item-tech-news-10"></a>
### [生成式 AI 之后的技术决策债务](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

文章分析生成式 AI 辅助编程带来的维护风险：如果开发者接受 AI 生成的代码，却未掌握其设计取舍、运行机制和潜在后果，系统就可能积累难以理解和维护的“智力债务”。这一观点强调，AI 可以承担编码工作，但技术决策及对代码的理解仍应由开发者负责。文章属于概念性分析，并未提供新的研究数据或工具实测结果。

hackernews · theanonymousone · 12月4日 07:24 · [社区讨论](https://news.ycombinator.com/item?id=50757517)

**「从技术债务到智能债务」** 理解本文的前提，是区分“技术债务”与“智能债务”：前者强调仓促实现带来的维护成本，后者则指人们依赖自己未充分理解的产出，逐渐失去评估、修正和维护它们的能力。Noema 将这一概念从医院、征信等既有领域延伸到生成式 AI 参与知识生产后的工作方式；落实到 AI 辅助编程时，关键区别不在于代码由谁生成，而在于开发者是否理解其中的设计决策与后果。

**「把可维护性纳入 AI 代码审查」** 对采用 AI 辅助编码的团队，关键影响是合并速度不能替代对代码的理解和长期维护能力：一项针对学生使用生成式 AI 工具的研究识别出“黑箱式接受、上下文不匹配债务、依赖导致的萎缩和绕过验证”四类理解债务模式。团队可据此把作者能否解释设计、依赖关系和验证过程纳入 PR 审查与合并门槛；另有开源项目研究发现 Copilot 提升了开发者的生产率，但没有直接证明其长期可维护性或理解质量。

**「社区争论：能否委托编码与决策」** 讨论者普遍认为可以委托编码工作，但不应外包技术决策；一名开发者称，自己曾拒绝首个 AI 编写的 PR，理由是作者必须理解代码并能在 PR 中概括其行为，否则团队无法长期维护。与此同时，有评论者认为 AI 代理正在加快 CI/CD、监控和调试，并据此提出“技术红利”是否已经到来的反向观点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI - noemamag.com</a></li>
<li><a href="https://arxiv.org/abs/2510.10165">[2510.10165] AI-Assisted Programming Decreases the ... Comprehension Debt in GenAI-Assisted Software Engineering ... Reducing Technical Debt with Generative AI: A Case Study of ... The Evolution of Technical Debt from DevOps to Generative AI ... The use of Generative AI in technical debt management: A ... Code maintainability plummets in the AI coding era - LeadDev Evaluating the Impact of Generative AI on Intelligent ...</a></li>
<li><a href="https://arxiv.org/html/2604.13277v1">Comprehension Debt in GenAI-Assisted Software Engineering ...</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#software engineering`, `#AI-assisted coding`, `#code maintainability`, `#technical decision-making`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [Qwen4-35B-A3B 的 vLLM 首日支持](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen4-35B-A3B 是 Qwen4 首个开源的多模态 MoE：总参数 350 亿、每步激活 30 亿，另含 200 亿 N-gram 嵌入和 20 亿 MTP 模块，原生支持 100 万 token 上下文。作者要同时解决单卡承载长上下文，以及强化学习 rollout 与训练端结果一致的问题。

**「方案」** 其 40 层按 10 块排列，每块 3 层 Gated DeltaNet 加 1 层稀疏注意力 QSA：前者只保留固定状态，故仅后者需要 KV cache。团队称，NVFP4 令每百万 token 的缓存降至 8 GiB，而 40 层全用 BF16 注意力需 80 GiB；20.5 GB 的 N-gram 表也被移至宿主机内存。针对小模型的 CPU、采样和 kernel 开销，vLLM 将 MTP 第 2、3 步合为一次 CUDA Graph 重放，并行化 top-k/top-p 掩码，再用 PDL 重叠短 kernel；单张 B300、FP8 首方测试中，单请求为 514 token/s、1.91 ms P50 TPOT，4 并发时每请求为 336 token/s。在 GB200 上，作者称开启 VLLM\_BATCH\_INVARIANT 后，10 步 DAPO-Math-17K 的 682,536 个 rollout/trainer logprob 无不匹配，而关闭时 4,096 个 token 中 97.8% 分歧；代价是单卡 rollout 吞吐仅保留 89.2%–92.7%。

**「启示」** 作者展示的并非单纯上新模型：混合注意力让百万 token 上下文具备单卡部署可能，而批不变执行则以明确但可控的吞吐折损，换取训练与推理的逐位一致。

**标签**: `#vLLM`, `#Qwen4-35B-A3B`, `#sparse attention`, `#CUDA graph optimization`, `#batch-invariant reinforcement learning`

---

<a id="item-tech-blog-2"></a>
### [AI 数学证明并非靠蛮力搜索](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月4日 00:00

**「背景」** 人们常用“蛮力”解释近期的 AI 数学成果：模型生成海量候选证明，再让 Lean 这类可自动检查形式化证明的系统逐一验证；若如此，Claude 证明黎曼假说也不比 GPU 碰巧算出有效哈希更有创造力。Sean Goedecke 质疑这一解释，认为公开证据更支持“证明发现”与“形式化验证”分属两个阶段。

**「方案」** OpenAI 称，8 月成果先被整理成论文、之后才形式化；10 月又称 ETH 否证于 10 月 16 日以自然语言发现、17 日才形式化，本地平滑猜想同样如此。Kevin Buzzard 转述，OpenAI 的 Unit Distance 猜想否证最初未用 Lean，形式化由另一团队一周后完成；Akhil Mathew 则先用 Sol 生成关键反例，再用 Fable 补成 Lean 证明。Anthropic 的黎曼猜想下界工作据称也先经非形式推理，Claude 用人类语言写完结果后才验证；公开的子代理记录满是自然语言推理，没有 Lean 代码或相关措辞。相比之下，AlphaProof 尝试形式化搜索，Aristotle 混合两种方式；作者认为这些路线可行，却不是头条成果的主导方式。他同时强调，证据多属间接且实验室细节有限，无法确定模型内部过程；自然语言探索也可能尝试多种思路，但更像人类重组既有思想，而非计算机穷举。

**「启示」** 作者的核心结论是：近期 AI 数学成果更像先以人类式自然语言发现证明、再交给 Lean 检查，而不是靠海量候选碰运气；这一区分挑战了把 LLM 创造力等同于随机穷举的看法，但现有证据仍不足以排除其他解释。

**标签**: `#AI mathematics`, `#automated theorem proving`, `#Lean`, `#proof discovery`, `#brute-force search`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案放宽电力设施监管](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 8.0/10

特朗普签署《两党减负与就业法案》，放宽发电站、输电网和管道项目的建设维护监管，缩短环境审查及许可时间，并原则上禁止政府事后干预已获批项目；特朗普称美国将借此赶上中国。

telegram · zaihuapd · 12月4日 01:20

**「背景」** 环保组织批评该法案是过去 60 年来环境保护的最大倒退，但实施时间、量化经济影响及事后干预禁令的具体边界尚未明确。

**「影响」** 数据中心运营商须自行承担全部输电费用，将直接改变相关电力设施项目的成本负担。

**标签**: `#美国能源监管`, `#电力基础设施`, `#数据中心`, `#环境审查`, `#中美竞争`

---

<a id="item-finance-news-2"></a>
### [美国 CFTC 拟收紧预测市场激励与营销规则](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）提出拟议规则，要求受监管的预测市场交易所在实施激励计划前接受审查，并禁止含重大虚假信息或宣称“衍生品交易适合所有人”的广告，同时让交易所对第三方营销负责；规则将先公开征求意见。

rss · CNBC Finance · 12月3日 19:08

**「背景」** 此前，部分州已起诉预测市场平台，认为联邦衍生品监管缺少博彩业惯用的消费者保护，并主张体育合约应由州监管；交易所激励计划此前只需自我认证，CFTC 认为现行规则也不足以遏制误导性广告。

**「潜在影响」** 若提案最终通过，Kalshi、Polymarket 等受监管预测市场平台及其第三方营销商将须在推出前接受 CFTC 审查激励计划，并承担误导性广告责任，直接改变促销方式并加强零售交易者保护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.coindesk.com/policy/2026/12/03/cftc-proposes-new-protections-for-retail-investors-as-it-embraces-prediction-markets">CFTC proposes new protections for retail investors as it embraces...</a></li>
<li><a href="https://www.coindesk.com/policy/2026/12/03/cftc-proposes-new-protections-for-retail-investors-as-it-embraces-prediction-markets">CFTC proposes new protections for retail investors as it embraces...</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#CFTC regulation`, `#consumer protection`, `#retail trading`, `#marketing practices`

---

<a id="item-finance-news-3"></a>
### [量子加密风险引发比特币下跌、黄金大涨](https://www.cnbc.com/2026/12/03/gold-jumps-2percent-as-bitcoin-slides-on-latest-encryption-panic-.html) ⭐️ 7.0/10

周四，黄金期货上涨近 3%至每盎司 3,785 美元，比特币下跌 13%，接近 2024 年以来最低位，投资者正评估量子计算可能威胁数字资产底层密码系统的警告。微软、Anthropic 和 Cloudflare 支持政府采用后量子加密标准的呼吁，但官员称当前 AI 进展不构成迫在眉睫的大范围威胁，专家也表示尚未出现对比特币加密的实际攻击。

rss · CNBC Finance · 12月3日 20:04

**「背景」** 本轮抛售的导火索是微软、Anthropic、Cloudflare 等科技公司联合声援美国政府的建议，即各类组织应尽快改用美国国家标准与技术研究院（NIST）发布的后量子密码算法，以防范量子计算机威胁现行加密体系。但官员表示当前 AI 进展并不构成迫在眉睫的普遍威胁，专家也称对比特币加密的实际可行攻击尚未被证实。

**「资金转向黄金」** 比特币持有者承受 13%的快速回撤，而分析师称部分系统交易者因避险需求减仓比特币、转向黄金；这一资金轮动归因属于市场观点，并非已获独立证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/03/tech-microsoft-anthropic-quantum-crypto-nsa-warning.html">Anthropic, Microsoft and others urge post-quantum encryption push</a></li>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">Joint statement on transition to post-quantum cryptography</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption">‘No longer a drill’: OpenAI, Anthropic and Microsoft call for ...</a></li>

</ul>
</details>

**标签**: `#Bitcoin`, `#Gold`, `#Quantum computing`, `#Post-quantum encryption`, `#Market volatility`

---

<a id="item-finance-news-4"></a>
### [特朗普媒体获 4.5 亿美元比特币抵押贷款](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 7.0/10

据 CNBC 援引证券文件，Coinbase 子公司和 Blockchain.com 关联公司已向特朗普媒体合计提供 4.5 亿美元比特币抵押贷款，帮助其偿还 8.835 亿美元到期债务。

rss · CNBC Finance · 12月3日 16:13

**「背景」** Coinbase 在 2026 年中期选举中向候选人捐款 5780 万美元，Blockchain.com 则在特朗普 2025 年就任后向 MAGA Inc.捐款 500 万美元。Coinbase 在出借 2.5 亿美元前 24 天获得设立全国信托银行的最终有条件批准，但贷款谈判是否与审批重叠、条款是否优于其他企业尚不清楚。

**「影响」** 特朗普媒体新增了此前无需支付的常规利息，并面临无法还款时部分比特币抵押品被处置的风险；Blockchain.com 贷款年利率为 8.15%，Coinbase 贷款利率则随美联储基准利率浮动。

**标签**: `#Trump Media`, `#crypto lending`, `#political financing`, `#Coinbase`, `#crypto regulation`

---