---
layout: default
title: "Horizon Summary: 2026-12-02 (ZH)"
date: 2026-12-02
lang: zh
---

> 从 42 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [NSA 敦促立即迁移至后量子密码](#item-tech-news-1) ⭐️ 8.0/10
2. [CellGemma：用于预测细胞响应的癌症疗法研究模型](#item-tech-news-2) ⭐️ 8.0/10
3. [腾讯拟削减英伟达预算并加码国产算力](#item-tech-news-3) ⭐️ 8.0/10
4. [查找 ISP 路由器凭据的实用方法](#item-tech-news-4) ⭐️ 7.0/10
5. [代码驱动的 AI 插画何以更实用](#item-tech-news-5) ⭐️ 7.0/10
6. [ty 1.0 发布并支持 Django](#item-tech-news-6) ⭐️ 7.0/10
7. [AT Protocol Spaces 开启公开测试](#item-tech-news-7) ⭐️ 7.0/10
8. [亚马逊发布 Ergo 并接入 Amazon Bedrock](#item-tech-news-8) ⭐️ 7.0/10
9. [空天院完成 1 Tbps 卫星激光下行实验](#item-tech-news-9) ⭐️ 7.0/10
10. [小米发布 Xiaomi-Robotics-U1 多视角生成编辑模型](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [中国将对大型高性能人形机器人出口实施许可管理](#item-finance-news-1) ⭐️ 8.0/10
2. [沃伦·巴菲特去世，享年 96 岁](#item-finance-news-2) ⭐️ 7.0/10
3. [上海年度入境游客首次突破 1000 万人次](#item-finance-news-3) ⭐️ 7.0/10
4. [美国总人口 2026 年或现历史首次年度下降](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NSA 敦促立即迁移至后量子密码](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

NSA 于 12 月 2 日发布政策建议，敦促相关组织优先将仍易受量子攻击的密码系统迁移至后量子密码（PQC）算法，以降低对手“先收集密文、待量子能力可用后再解密”的未来风险。这项建议调整的是迁移优先级，并不代表 RSA 或 ECDSA 等现有算法已被攻破；现有材料也未提供完整实施指南或部署成效。

hackernews · intunderflow · 12月2日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50730738)

**「“先收集、后解密”的迁移背景」** 此次建议针对的是“先收集、后解密”风险：攻击者可先截存由 RSA、椭圆曲线等易受量子计算影响的公钥密码保护的通信，待相关破解能力成熟后再行解密，因此迁移目标是在风险兑现前替换算法，并改造依赖这些算法的系统和协议。这并不表示 RSA 或 ECC 已经被量子计算机攻破；HN 讨论中将 NSA 的“立即过渡”解读为偏向 RSA 或椭圆曲线属于推测，具体适用范围和例外仍需依据 NSA 正式文件确认。

**「立即盘点并排定迁移优先级」** NSA、CISA 和 NIST 此前已给出具体落地路径：组织需要盘点现有密码系统与资产，并制定优先处理最敏感、关键资产的迁移计划。受影响机构应对照 CNSA 2.0 算法及其他量子缓解措施的实施时间线校验计划和实现就绪度；对于尚未完成标准或 FIPS 验证的算法，不能将早期选型公告视为可直接部署的替代方案。

**「社区解读」** 多位评论者把 NSA 的表述解读为提前采用 PQC 的预警，而不是宣布 RSA 或 ECDSA 已经失效；有人强调“先收集、后解密”才是当前建议的主要依据。另一位评论者援引 CNSA 2.0 称，NSA 仍允许 AES-256、SHA-384 和 SHA-512 等传统算法，并据此认为不应将该声明理解为要求立即停用所有非 PQC 密码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50730738">NSA Advises Immediate Transition to Post - Quantum Cryptography</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/3148990/nsa-releases-future-quantum-resistant-qr-algorithm-requirements-for-national-se/">NSA Releases Future Quantum -Resistant (QR) Algorithm...</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/3498776/post-quantum-cryptography-cisa-nist-and-nsa-recommend-how-to-prepare-now/">Post - Quantum Cryptography : CISA, NIST, and NSA Recommend...</a></li>
<li><a href="https://www.nsa.gov/Portals/75/documents/resources/everyone/csfc/capability-packages/CSfC+Post+Quantum+Cryptography+Guidance+Addendum+1_0+Draft+_5.pdf?ver=wCGPoDQXcJKEWTgbH8xsRA==">COMMERCIAL SOLUTIONS for CLASSIFIED</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cryptographic migration`, `#cybersecurity`, `#NSA guidance`, `#harvest-now-decrypt-later`

---

<a id="item-tech-news-2"></a>
### [CellGemma：用于预测细胞响应的癌症疗法研究模型](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 8.0/10

Google DeepMind 展示 CellGemma，将语言模型微调后用于预测不同条件下的细胞表达与响应，目标是帮助研究人员筛选癌症治疗候选方案。现有材料没有提供版本、基准测试数据或量化性能，也没有证明该模型已经提高疗法成功率或产生临床效果，因此目前应将其视为面向药物发现的模型能力，而非经验证的临床工具。

hackernews · estebandalelr · 12月2日 08:41 · [社区讨论](https://news.ycombinator.com/item?id=50726701)

**「CellGemma 的技术前提」** 理解 CellGemma 的关键前提，是将癌症疗法发现转化为细胞受到不同扰动后的转录响应预测：模型需处理小分子、基因、细胞因子和临床干预等输入，而这一领域已有不少方法甚至无法超过细胞群体平均响应这一经验基线。CellGemma 因而采用自回归语言模型统一进行这些预测，并被定位为帮助研究者筛选候选癌症治疗策略的开放生物基础模型；其研究用途并不等同于已经证明临床疗效。

**「对癌症药物筛选的影响」** CellGemma 的预测已被用于指导候选药物在 GPNMB 表达低或不可检测的甲状腺癌细胞系中进行实验测试，使模型输出能够参与湿实验筛选，而非仅用于计算分析；来源尚未证明临床疗效。研究人员也可通过 Google Colab 试用或从 Hugging Face 下载基于 Gemma 4 E4B 的轻量开放模型，使用时需提供基线基因表达和相应的扰动信息。

**「基线与生物学有效性争议」** 一位自称读过论文的评论者称，CellGemma 能在上下文窗口内给出不同条件下的平均表达，并认为超越均值基线是评价此类模型的关键门槛；其他评论者则怀疑，基于高层 token 预测和抽象表示的方法难以真实反映细胞内部及细胞之间的复杂相互作用。这些属于评论者的技术判断，材料未提供足以验证双方观点的性能指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf">Predicting Transcriptional Responses to Diverse Perturbations ...</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma: Predicting cell responses to help accelerate ...</a></li>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer ...</a></li>
<li><a href="https://huggingface.co/google/cellgemma-e4b">google / cellgemma -e4b · Hugging Face</a></li>

</ul>
</details>

**标签**: `#AI for Science`, `#Cancer Drug Discovery`, `#Language Models`, `#Computational Biology`, `#DeepMind`

---

<a id="item-tech-news-3"></a>
### [腾讯拟削减英伟达预算并加码国产算力](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

据路透社报道，腾讯、阿里巴巴和字节跳动计划把部分 2027 年英伟达芯片及算力预算转向国产方案；腾讯原计划至少投入 300 亿元采购英伟达芯片，现拟将至多一半预算转投国内供应商。腾讯计划增加华为和燧原科技采购，阿里将加码自研平头哥芯片，字节跳动则在扩充自研芯片的同时继续采购华为及寒武纪产品。受先进制程代工限制和国产扩产速度约束，短期内国产产能仍可能无法满足需求；腾讯 2027 年总支出预计因此回落，阿里也可能下调 20 吉瓦数据中心长期目标。

telegram · zaihuapd · 12月2日 05:34

**「预算转移的政策与产能背景」** 这轮调整的背景是美国进一步收紧中国科技企业在境外数据中心租用高端算力的渠道，使原定用于英伟达芯片及算力服务的 2027 年采购计划承压。路透社称，部分预算因而转向华为、寒武纪、燧原科技、平头哥及字节跳动自研芯片，但先进制程代工受限、国内扩产缓慢，国产算力短期内仍难以完全承接需求。

**「算力迁移面临供给约束」** 对云与 AI 基础设施采购方而言，2027 年将英伟达预算转向国产芯片不会立即形成等量算力：报道指出先进制程代工收紧、国内扩产受限，国产芯片短期内仍难满足需求，因此部署排期、集群规模和总资本开支需按较低可用产能重估；腾讯明年的总支出据报可能回落，阿里也可能下调 20 吉瓦的长期目标。供应链端，字节跳动目前已占寒武纪订单的一半以上，意味着国产厂商承接头部客户迁移时，业绩更易受少数客户采购节奏的影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/">EXCLUSIVE: Tencent, Alibaba, and ByteDance shift Nvidia ...</a></li>
<li><a href="https://www.trendforce.com/news/2026/12/02/news-tencent-alibaba-bytedance-reportedly-shift-2027-nvidia-budgets-toward-domestic-ai-chips-as-u-s-curbs-tighten/">[News] Tencent, Alibaba, ByteDance Reportedly Shift 2027 ...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/cambricon-targets-500000-ai-chips-in-2026-as-china-accelerates-domestic-hardware-push">Cambricon targets 500,000 AI chips in 2026 as China accelerates...</a></li>

</ul>
</details>

**标签**: `#AI accelerators`, `#NVIDIA`, `#Chinese semiconductors`, `#export controls`, `#cloud infrastructure`

---

<a id="item-tech-news-4"></a>
### [查找 ISP 路由器凭据的实用方法](https://xetera.dev/article/finding-your-isp-routers-credentials) ⭐️ 7.0/10

这是一份介绍如何查找 ISP 提供路由器中接入凭据的实用指南，主要面向希望改用自有路由器或管理家庭网络设备的用户。文章涉及传统 DOCSIS 有线网络、第三方路由器、GPON/ONT 硬件和固件逆向分析。现有材料未提供具体命令、适用型号或成功率，因此不能将其视为适用于所有 ISP 路由器的一步式方案。

hackernews · 8organicbits · 12月2日 00:08 · [社区讨论](https://news.ycombinator.com/item?id=50723105)

**「光纤宽带与 PPPoE 认证背景」** 理解这项操作的前提，是区分光纤网络中的两层认证：ONT 负责与 ISP 基础设施建立物理链路，而 PPPoE 通常在以太网之上的用户会话中完成认证，因此替换 ISP 提供的路由器往往需要取得 PPPoE 用户名和密码。Xetera 的 router-freedom 项目正是针对这一需求，并指出部分 ISP 会锁定随附路由器、预装限制 DNS 修改的固件且不向用户披露凭据，以阻止其改用自有设备。

**「第三方路由接入取决于运营商配置与安全机制」** 对使用 ISP 提供的光猫或路由器的家庭用户，提取登录凭据或使用可编程 ONT 棒可减少对运营商硬件的依赖，但“能登录”并不等于能稳定接入：DOCSIS 接入涉及 BPI/SEC 定义的 MAC 层安全服务，GPON 系统还需处理 PLOAM 消息完整性保护、跨用户干扰等问题。因此，换用自有设备前应向 ISP 核实其是否允许第三方网桥、ONT 或路由器完成账号配置、证书认证和设备互操作测试。

**「评论者分享的技术经验」** 评论者提供了不同年代和厂商环境下的经验：早期未加密的 DOCSIS 网络曾可借助支持混杂模式的网卡配合 Ethereal 或 Wireshark 查看流量，GPON 场景则可研究可编程的 ONT stick，将其插入自有路由器的 SFP\(+\) 端口。另一位用户称自己通过转储并反汇编 AT&amp;T Pace 8256AC 固件、重写 squashfs 恢复了用于第三方路由器的 802.1x 证书，也有人提到 Fritz\!Box 的内置抓包功能；这些是评论者的个案做法，并非已独立验证的通用结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://xetera.dev/article/finding-your-isp-routers-credentials">How to find your ISP username and password (PPPoE) | Xetera</a></li>
<li><a href="https://github.com/Xetera/router-freedom">GitHub - Xetera/router-freedom: ⛓️ Find the PPPoE username ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/DOCSIS">DOCSIS - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/GPON">GPON - Wikipedia</a></li>
<li><a href="https://www.broadband-forum.org/pdfs/tp-255-2-0-0.pdf">G-PON &amp; XG-PON &amp; XGS-PON Interoperability Test Plan</a></li>

</ul>
</details>

**标签**: `#networking`, `#ISP routers`, `#device security`, `#firmware reverse engineering`, `#GPON`

---

<a id="item-tech-news-5"></a>
### [代码驱动的 AI 插画何以更实用](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

Simon Willison 的文章主张，面向商业设计需求时，让 Claude 等模型用代码生成可编辑的视觉资产，往往比采用 ChatGPT Images、Nano Banana 等图像模型直接生成的像素图更有用，因为代码化成果更便于修改、核查和接入设计工具。文章将此视为 Anthropic 未提供文生图模型也不妨碍其服务企业客户的原因之一：常规 Claude 已足以完成所需的代码化设计任务。不过，这一结论主要来自文章论证与案例，并不代表代码生成在审美质量上已经全面优于专门的图像模型。

hackernews · gmays · 12月2日 01:56 · [社区讨论](https://news.ycombinator.com/item?id=50724017)

**「代码驱动绘图的技术背景」** 这一讨论的背景是，2026 年下半年发布的前沿文本模型在视觉推理与创意设计方面明显强于此前的模型，因此能够通过 SVG 或 Blender、FreeCAD 脚本等形式生成可继续编辑的视觉资产。代码驱动绘图并非将提示词直接转换为扁平位图，而是把图形保留为可检查、可调参的结构化对象。

**「设计团队的实际影响」** 对需要在生成后继续改稿的设计团队，代码化产物（尤其是 SVG，或 Blender、FreeCAD 的参数化工程）可将“重新生成整张图”变为调整代码、参数或局部对象，也更适合由 AI 代理操作现有设计工具。实践上应分别验收可编辑性与视觉质量：评论者 jjcm 认为，没有明确且可验证的视觉目标时，LLM 产物仍可能不适合直接交付，因此团队仍需人工审阅，不能仅因资产可编辑就省略设计检查。

**「可编辑不等于质量更高」** 评论者 jjcm 认可代码成果的可编辑性，却质疑其视觉质量，认为 LLM 缺少可验证目标时容易失败；bambax 也认为结果仍有典型的“AI 图像”感，但指出用于 Blender 或 FreeCAD 时可以立即调整参数。jillesvangurp 则称 ChatGPT 已能操控 Darktable 创建蒙版、配置滤镜并根据构图接受引导和自我批评，这是其个人体验，而非独立测量结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/">Code-driven AI illustrations are more useful than images from ...</a></li>
<li><a href="https://explainx.ai/blog/code-driven-ai-illustrations-svg-vs-image-models-willison-gemini-4-neon-november-2026">Code-Driven AI Illustrations: SVG vs Image Models | explainx ...</a></li>
<li><a href="https://www.analyticsvidhya.com/blog/2026/06/claude-image-generation/">Claude Image Generation: How to Create Art with Code</a></li>
<li><a href="https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/">Code-driven AI illustrations are more useful than images from ...</a></li>

</ul>
</details>

**标签**: `#AI-assisted design`, `#code generation`, `#Anthropic Claude`, `#text-to-image`, `#AI agents`

---

<a id="item-tech-news-6"></a>
### [ty 1.0 发布并支持 Django](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 7.0/10

Astral 的 Python 类型检查器 ty 发布 1.0，并建议开发者将其用于生产环境。Astral 称，ty 已成为 OpenAI 默认且部署最广的类型检查器，覆盖数百万行关键 Python 代码；内部迁移后的运行速度中位数达到原来的 24 倍，峰值内存减少 73%，但这些数字属于厂商披露的内部数据，尚非独立测量结果。ty 1.0 还提供内置 Django 支持，但使用该集成需要额外安装 django-types 包。

rss · Simon Willison · 12月1日 21:53

**「Django 支持的前置条件」** ty 是 Astral 面向 Python 的类型检查器。其内置 Django 支持依赖额外安装 django-types 包，因此 Django 项目不能仅升级到 ty 1.0 就视为已获得完整集成。

**「对 Python 团队的影响」** Astral 称，OpenAI 迁移到 ty 1.0 后，类型检查的中位速度提升 24 倍、峰值内存占用降低 73%，表明该工具可能显著减少大型 Python 代码库的本地及 CI 资源消耗；不过这些数字属于厂商披露的内部案例，其他团队应先用自身工作负载进行基准测试。Django 项目若要使用 ty 的内置支持，还必须安装 django-types。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tproger.ru/news/astral-vypustila-ty-1-0-cheker-tipov-i-language-server-dlya-pytho">ty 1 . 0 от Astral : стабильный чекер типов для Python</a></li>

</ul>
</details>

**标签**: `#Python`, `#type checking`, `#developer tooling`, `#Django`, `#performance`

---

<a id="item-tech-news-7"></a>
### [AT Protocol Spaces 开启公开测试](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 7.0/10

AT Protocol 的 Spaces 功能已进入公开测试，允许应用将私有或仅向特定群组开放的数据存放在个人数据服务器（PDS）上，并按“空间”成员权限控制读取。此前 AT Protocol 发布的内容均为公开信息，并会在公共网络中被广泛镜像；Spaces 在保留数据于用户自有 PDS 的前提下，引入了选择性共享模型。该功能目前主要面向开发者构建应用，而非直接提供完整的终端用户功能；来源称其可支持从个人日志到大型社区等不同规模，但未说明具体客户端兼容性、测试范围或稳定性保证。

rss · Simon Willison · 12月1日 20:48

**「此前的数据共享模型」** 此前，AT Protocol 上发布的内容均为公开数据，并会在公共网络中被广泛镜像，缺少面向特定群体的私密或选择性共享机制。Spaces 延续了个人数据服务器（PDS）架构，将空间作为附着于 PDS 的数据容器；用户成为空间成员后，才获得从该 PDS 读取相应数据的权限。

**「开发者可构建私密共享应用」** AT Protocol/Bluesky 应用开发者现在可以在公共测试版中实现由“空间”成员授权读取的私密或选择性共享数据，同时继续把数据保存在用户自己的 PDS；原有公开发布仍是并行路径。开发者需要自行实现成员权限控制，并针对 PDS 主机迁移和多主机访问等可移植性场景进行测试，因为 Spaces 当前是供应用构建的基础平台，而非开箱即用的终端用户功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50719485">ATProto&#x27;s private data protocol is now in beta | Hacker News</a></li>

</ul>
</details>

**标签**: `#AT Protocol`, `#Bluesky`, `#decentralized social networks`, `#data privacy`, `#public beta`

---

<a id="item-tech-news-8"></a>
### [亚马逊发布 Ergo 并接入 Amazon Bedrock](https://pasqualepillitteri.it/en/news/38315/amazon-launches-ergo-open-weights-model-1-1-trillion-parameters) ⭐️ 7.0/10

亚马逊在 12 月 1 日的 re:Invent 大会上发布首个自研开放权重 MoE 模型 Ergo，并已接入 Amazon Bedrock，供平台用户调用。Ergo 总参数量为 1.1 万亿，每个 token 激活 550 亿参数；定价为每百万 token 输入 1 美元、输出 3 美元。亚马逊称其在开放权重模型中仅次于月之暗面的 Kimi，仍落后于 OpenAI 和 Anthropic 的闭源模型，并称其代码任务成本约为 Claude Opus 5.5 的十分之一、比 Kimi K3.1 Pro 低 10%。该简讯未提供权重许可、完整基准细节或独立验证，因此排名和成本优势目前仍主要是厂商说法。

telegram · zaihuapd · 12月2日 02:00

**「开放权重与 MoE 的含义」** Ergo 的“开放权重”具体对应 Amazon Ergo Open-Weights License：用户可免费获取权重并运行、微调、修改和再分发，也可将其用于商业产品，但须遵守可接受使用政策，因此不能仅凭“开放”一词推定为无条件的完全开源。其 MoE（混合专家）架构拥有 1.1 万亿总参数，但每个 token 只激活 550 亿参数；总参数规模与单次处理时实际使用的参数规模是两个不同概念。

**「Ergo 提供托管与自部署两条路径」** 对于担心美国可能限制中国模型的开发者，Ergo 提供了一个可选的美国模型：AWS 确认其权重可从 Hugging Face 下载并自行部署，也可直接在 Amazon Bedrock 上运行，团队可按托管服务或自有基础设施需求选择。决定自行部署前仍需核实权重许可和实际硬件要求；现有材料确认 Ergo-1.0 采用总参数 1.1 万亿、每个 token 激活 550 亿参数的 MoE 架构，但未给出许可条款或明确的部署门槛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/amazon-ergo">Introducing Amazon Ergo : A fast, cost-effective open - weights model</a></li>
<li><a href="https://www.mexc.com/crypto-pulse/article/amazon-ergo-ai-model-explained-196534">Amazon Ergo AI Model Explained: What 2,200... | MEXC Crypto Pulse</a></li>
<li><a href="https://www.testingcatalog.com/amazon-releases-ergo-open-weights-model-for-coding-agents/">Amazon releases Ergo open - weights model for coding agents</a></li>
<li><a href="https://aws.amazon.com/products/ergo/">Open-Weight LLM - Amazon Ergo - AWS</a></li>
<li><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html">Amazon Ergo-1.0 - Amazon Bedrock - docs.aws.amazon.com</a></li>
<li><a href="https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html">AWS releases open-weight Ergo AI model after China crackdown ...</a></li>

</ul>
</details>

**标签**: `#开放权重模型`, `#混合专家架构`, `#Amazon Bedrock`, `#大语言模型`, `#AWS`

---

<a id="item-tech-news-9"></a>
### [空天院完成 1 Tbps 卫星激光下行实验](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

中国科学院空天信息创新研究院联合多家单位，在遥感卫星地面站密云站完成超高速率卫星激光通信无线实验，研究团队称最高下行速率达到 1 Tbps，并刷新国内激光通信速率纪录。实验在大气湍流较强的条件下进行，团队称实现小时级稳定零误码传输，传输效率稳定在 95% 以上。该成果面向遥感卫星和 6G 卫星网络的 Tbps 级通信方案，但目前公开信息仅为二手简报，未提供论文、实验方法或独立验证，纪录与性能仍待核验。

telegram · zaihuapd · 12月2日 10:40

**「如何理解实验指标」** 理解这项实验的关键是区分峰值速率与持续传输能力：“最高下行 1 Tbps”代表实验中达到的峰值吞吐量，而“小时级稳定零误码”和“传输效率稳定在 95% 以上”则反映链路在较强大气湍流条件下的稳定性。上述结果来自中国遥感卫星地面站密云站的卫星激光通信实验，描述的是该特定场景，而非一般网络环境。

**「工程影响」** 对遥感卫星和 6G 卫星网络的研发及地面站规划方而言，这项实验提供了在大气湍流较强条件下实现最高 1 Tbps 下行、小时级零误码且传输效率超过 95% 的验证参考，可用于评估 Tbps 级卫星链路的工程可行性。不过研究团队目前仅称已获得相应“技术方案”，报道未提供论文、详细实验方法或独立验证，因此尚不能认定该能力已进入商用部署阶段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/035/627.htm">面向 6G 卫 星 网络，我国完成 Tbps ...</a></li>
<li><a href="https://www.ithome.com/1/035/627.htm">面 向 6 G 卫 星 网 络 ，我国完成 Tbps ...</a></li>
<li><a href="https://t.me/zaihuapd/45512">在花 科技圈 – Telegram</a></li>

</ul>
</details>

**标签**: `#激光通信`, `#卫星互联网`, `#6G`, `#高速无线传输`, `#科研突破`

---

<a id="item-tech-news-10"></a>
### [小米发布 Xiaomi-Robotics-U1 多视角生成编辑模型](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

小米于 12 月 2 日发布具身多视角生成与编辑模型 Xiaomi-Robotics-U1，将迁移、替换、添加、移除和移动五类编辑操作统一在一个模型中。小米称，该模型在其自建评测集上的总分、指令遵循和多视角一致性得分最高；当每项任务仅有 1—8 小时真实示范并使用编辑数据训练下游模型时，未见环境中五项任务的平均成功率从 11.1% 提升至 82.2%。不过，这些结果均来自厂商在自建评测集上的声明，当前信息未提供论文、代码或第三方验证；原文将下游模型写作“Xiaomi-Robotics-1”，与发布名称“Xiaomi-Robotics-U1”不一致。

telegram · zaihuapd · 12月2日 11:42

**「技术背景」** 具身智能中的多视角数据生成，是为同一机器人任务合成不同摄像机视角下的观测；编辑则通过迁移、替换、添加、移除或移动场景对象，扩充真实示范有限时的训练数据。少样本学习的关键在于让模型借助少量真实示范适应未见环境，但本次成功率数据仅来自小米自建评测，尚无论文、代码或第三方复现支持。

**「对具身智能数据流程的影响」** 这为机器人学习团队提供了一条用少量真实示范配合多视角编辑数据扩充训练集的候选流程。小米称，在每项任务仅有 1—8 小时真实示范时，用编辑数据训练 Xiaomi-Robotics-1 后，其自建评测中五项任务在未见环境下的平均成功率从 11.1%升至 82.2%；但该结果来自厂商自建评测集，且缺少论文、代码和第三方复现，采用前仍需在自身任务、硬件与环境上验证，不能直接视为通用提升。

**标签**: `#具身智能`, `#多视角生成与编辑`, `#机器人学习`, `#少样本学习`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国将对大型高性能人形机器人出口实施许可管理](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 8.0/10

中国商务部与海关总署宣布，自 2026 年 12 月 29 日起，对大型或高性能人形机器人、关键部件以及相关软件和训练技术实行出口许可，其中机器人门槛包括含电池重至少 80 公斤或不含电池重至少 65 公斤。Counterpoint Research 分析师表示，合规许可申请仍会获批，因此这并非全面禁运。

rss · CNBC Finance · 12月2日 13:11

**「背景」** 中国此前已于 9 月限制违反技术出口管制者出境；此次新规以出口许可管理军民两用技术，而非全面禁运，符合条件的许可申请仍将继续获批。

**「潜在影响」** 中国大型或高性能人形机器人及配套软件、灵巧手技术的出口商将面临许可和合规成本；Counterpoint Research 分析师预计，供应链多元化可能因此加快，但广泛经济影响尚不确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html">China restricts exports of humanoid robots — and underlying tech</a></li>

</ul>
</details>

**标签**: `#China export controls`, `#humanoid robots`, `#dual-use technology`, `#robotics supply chains`

---

<a id="item-finance-news-2"></a>
### [沃伦·巴菲特去世，享年 96 岁](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 7.0/10

伯克希尔哈撒韦宣布，沃伦·巴菲特周二去世，享年 96 岁。接班安排此前已经完成：格雷格·阿贝尔于 2025 年底接任 CEO，其子霍华德·巴菲特于 2026 年 9 月接任董事长，巴菲特转任荣誉董事长并留任董事。

rss · CNBC Finance · 12月2日 01:10

**「背景」** 巴菲特执掌伯克希尔约六十年，任内年复合回报接近 20%，约为标普 500 的两倍；公司周二收盘市值为 1.2 万亿美元。

**「对伯克希尔的影响」** 对伯克希尔股东而言，CEO 和董事长交接均已在巴菲特去世前完成，格雷格·阿贝尔与霍华德·巴菲特分别担任 CEO 和董事长；其个人持股将按慈善计划逐步转入家族相关基金会，消息公布后 Class B 股盘后仅跌约 1%，即时市场冲击有限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/markets/stocks/articles/warren-buffett-dead-96-berkshire-005509928.html?fr=sycsrp_catchall">Warren Buffett Dead at 96: Will the Berkshire Hathaway ...</a></li>
<li><a href="https://admiralmarkets.com/education/articles/shares/warren-buffett-dies-berkshire-hathaway">Warren Buffett Dies at 96: What It Means for Berkshire - Admirals</a></li>
<li><a href="https://www.outlookindia.com/international/what-happens-to-berkshire-hathaway-after-warren-buffett-death-greg-abel-howard-buffett-cash-pile-shares-voting-control">Warren Buffett Dies: Greg Abel Leads Berkshire Hathaway As ...</a></li>

</ul>
</details>

**标签**: `#Warren Buffett`, `#Berkshire Hathaway`, `#Leadership succession`, `#Investor markets`

---

<a id="item-finance-news-3"></a>
### [上海年度入境游客首次突破 1000 万人次](https://m.thepaper.cn/newsDetail_forward_34606751) ⭐️ 7.0/10

12 月 2 日，上海年度入境游客首次突破 1000 万人次，提前实现 2030 年规划目标；上海市文化和旅游局称，受免签政策带动，今年入境游客同比增长 26.9%。

telegram · zaihuapd · 12月2日 08:04

**「背景」** 此前，上海提出到 2030 年实现年度入境游客 1000 万人次以上的目标；市文化和旅游局称，免签政策推动 2026 年以来入境游客同比增长 26.9%。

**「行业影响」** 免签政策扩容和国际航班加密带来更多国际游客，直接增加上海国际航线以及酒店、景点、餐饮等接待环节的客流需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://original.ifeng.com/c/8yX2IbMdlvb">上海年度入境游客首次突破千万人次 免签政策与国际航班加密推动客流三...</a></li>

</ul>
</details>

**标签**: `#上海`, `#入境旅游`, `#免签政策`, `#旅游经济`

---

<a id="item-finance-news-4"></a>
### [美国总人口 2026 年或现历史首次年度下降](https://finance.yahoo.com/economy/articles/us-population-poised-historic-decline-110000703.html) ⭐️ 7.0/10

美国企业研究所和布鲁金斯学会预测，受特朗普政府收紧移民政策影响，美国总人口可能在 2026 年出现自 1790 年有统计以来首次年度下降；全年移民净流出预计为 61.5 万人，并使 2026 年 GDP 增速较每年净流入约 100 万人的基准低 0.16 至 0.21 个百分点。

telegram · zaihuapd · 12月2日 11:59

**「背景」** 美国人口普查局 2023 年曾预测，美国人口将在 2080 年接近 3.70 亿的峰值后，于本世纪下半叶开始下降。

**「消费与增长承压」** 若美国企业研究所和布鲁金斯学会的预测兑现，移民净流出将拖累美国消费和整体增长：相比每年净流入约 100 万人的基准，2026 年 GDP 增速预计少 0.16—0.21 个百分点；美国企业研究所另估，2025—2026 年累计消费支出将减少 600 亿—1100 亿美元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.census.gov/newsroom/press-releases/2023/population-projections.html">U.S. Population Projected to Begin Declining in Second Half ...</a></li>
<li><a href="https://aei.org/wp-content/uploads/2026/01/Edelberg-Veuger-and-Watson-Macroeconomic-Implications-of-Immigration-Flows-in-2025-and-2026-January-2026-Update-1.pdf?x68025">Macroeconomic Implications of Immigration Flows in 2025 and ...</a></li>

</ul>
</details>

**标签**: `#美国人口`, `#移民政策`, `#GDP增长`, `#经济预测`

---