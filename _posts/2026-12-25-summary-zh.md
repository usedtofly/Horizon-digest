---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 31 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [上游 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本](#item-tech-news-1) ⭐️ 8.0/10
2. [Thelio Astra：Arm macOS 运行 AMD RDNA3 的定制 Metal 驱动](#item-tech-news-2) ⭐️ 8.0/10
3. [研究者声称实现零点击 AirDrop 漏洞链](#item-tech-news-3) ⭐️ 8.0/10
4. [一小时内用微量血液检测四种疾病](#item-tech-news-4) ⭐️ 7.0/10
5. [英伟达称将进军前沿 AI 模型](#item-tech-news-5) ⭐️ 7.0/10
6. [荷兰法院令 Meta 停售智能眼镜](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenAI 向 ChatGPT 和 Codex 推出声音生成](#item-tech-news-7) ⭐️ 7.0/10
8. [腾讯开源 Hy4.1 flash，OSWorld 2.1 成功率升至 74.9%](#item-tech-news-8) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上游 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

研究人员披露，自 2025 年 12 月起，上游定时任务工具 anacron 的代码中被合入后门，受影响版本为 2.3-46 至 2.3-53。据社区成员核对各发行版包版本，已确认 Ubuntu 26.10 与 Kali Linux 打包了受影响的 anacron，而 Debian 稳定版 trixie 仍停留在 2.3-43，未纳入影响范围（Debian testing/sid 则可能受影响）。从社区的分析看，载荷从 /tmp 读取，攻击者至少需要具备本地写文件的能力；由于 Ubuntu 26.10 桌面版、27.04 开发版以及 Debian testing 镜像默认安装 anacron，受影响系统需要排查后门是否曾被触发。有用户给出具体检测方法：检索 /tmp/anacron-\* 中是否包含 &\#x27;Message-ID:1\_LbOyJPOl\_kNlU008ZLv4k\_Uym-q9aY08ZfuTlk0B0=&\#x27;，并指出 anacron 会给文件加上邮件头，因此真实载荷约 4300 字节而非 4096 字节，直接按文件大小查找会漏掉。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景：anacron 是什么，后门如何进入上游」** anacron 是面向并非 24×7 开机设备（主要是桌面与笔记本）的 cron 变体，用于补跑错过的定时任务，在 Debian 侧通常由 task-desktop、task-laptop 默认安装（社区评论者 mzajc）。该后门不是 Debian 打包环节单独注入的，而是由一名 Debian 维护者的提交在 2025 年 12 月合入 anacron 上游代码库，因此只出现在 2.3-46 至 2.3-53 这几个较新的上游版本中（tool-1-2、tool-1-3）；原始披露由 Charlie Schaezlein 于 2026 年 12 月 23 日发出至 oss-security 邮件列表（tool-1-1）。社区评论者 dathery 援引各发行版软件包索引指出，Debian 稳定版 trixie 仅包含 2.3-43、未包含该提交，而 Ubuntu 26.10 与 Kali Linux 均已打包受影响的版本。

**「受影响系统排查」** 已确认包含受影响 anacron 版本（2.3-46 至 2.3-53）的部署包括 Ubuntu 26.10 和 Kali；评论者另称 Ubuntu 27.04 dailies 与 Debian testing live 镜像也预装了受影响包，而 Debian stable 的 trixie 使用 2.3-43，未落入该范围。管理员应核对 anacron 版本并检查 \`/tmp/anacron-\*\`；一名评论者建议用 \`sudo grep -laF &\#x27;Message-ID:1\_LbOyJPOl\_kNlU008ZLv4k\_Uym-q9aY08ZfuTlk0B0=&\#x27; /tmp/anacron-\*\` 查找已执行载荷留下的固定邮件头，但文件若已删除将无法据此检出。由于后门从 \`/tmp\` 读取载荷，攻击者至少需要本地写入权限，因此应优先排查 \`/tmp\` 可由非特权账户写入的多用户系统。

**「社区讨论」** 评论者提出了两个尚未有定论的疑问：一是这样一个大幅改动稳定老包、且几乎不带来实际价值的后门为何能通过合入流程，是否只是草率评审所致；二是既然实施者已付出社交工程成本，攻击面却只停留在本地提权，是否意味着其已拥有其他写文件途径。这些属于社区意见与推测，而非已证实的事实；另有成员提醒 anacron 被 task-desktop、task-laptop 等默认安装的桌面相关任务所依赖，因此实际暴露面取决于这些包的默认安装情况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss-security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://threatcluster.io/cluster/backdoor-in-debian-anacron-package-lets-attacker-payload-run-f0c6e38a">Google finds backdoor in anacron package versions 2.3-46 to 2 ...</a></li>
<li><a href="https://daily.dev/posts/backdoor-in-upstream-anacron-since-dec-2025-44mt7g3ph">backdoor in upstream anacron since Dec 2025 - daily.dev</a></li>

</ul>
</details>

**标签**: `#supply-chain security`, `#Linux`, `#anacron`, `#backdoor`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Thelio Astra：Arm macOS 运行 AMD RDNA3 的定制 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Thelio Astra 项目在一台 Arm 版 macOS Hackintosh 上实现了面向 AMD RDNA3 GPU 的定制 Metal 图形驱动，为希望在非原生 Arm Mac 环境中使用这些显卡的开发者提供了可运行案例。该方案依靠对 Metal 的逆向工程，而 Metal 并不向驱动作者提供公开规范；现有材料未交代受支持的 RDNA3 型号、macOS 版本、性能、许可证或公开发布状态。它证明的是这一特定软硬件组合可行，而非所有 RDNA3 显卡或 Arm macOS 版本都已获得普遍兼容。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「Arm Hackintosh 的技术前提」** 这里的 Hackintosh 是指让 macOS 运行在 Arm 工作站上，而非传统基于 Intel 主机组的方案；项目使用的硬件包括采用 Ampere Altra Max 架构的 System76 Thelio Astra。要让其中的 AMD 显卡获得 macOS 的 Metal 图形与计算能力，第三方必须自行实现相应驱动，而 Metal 又未向驱动开发者提供完整规范，因此兼容性依赖逆向工程和测试。

**「为驱动开发提供参考」** 这一项目的主要现实影响是为研究 Metal 驱动实现、GPU 逆向工程和 Arm macOS 图形兼容的开发者提供参考；实际采用前仍需确认具体 GPU、macOS 版本及驱动版本的兼容范围，因为现有材料没有提供这些信息。

**「评论者建议进行一致性测试」** 评论者 steelbrain 指出 Metal 复杂且缺少公开驱动规范，并建议作者使用其 metal2vulkan 一致性测试套件检查驱动；这是尚未见结果验证的测试建议。另一位评论者 orthogonal\_cube 认为 M1 之后 Hackintosh 已经式微且成本可能更高，但仍对这一方向能够延续表示欢迎。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA 3 GPUs</a></li>

</ul>
</details>

**标签**: `#GPU drivers`, `#Metal`, `#AMD RDNA3`, `#Hackintosh`, `#reverse engineering`

---

<a id="item-tech-news-3"></a>
### [研究者声称实现零点击 AirDrop 漏洞链](https://calif.io/research/airdrop) ⭐️ 8.0/10

研究者声称展示了一条完整的零点击 AirDrop 攻击链，将 TLS 漏洞与 PDF 查看器漏洞串联起来，无需用户交互即可触发。现有材料未披露受影响的 iOS 或 AirDrop 版本、漏洞编号、利用前提、修复状态及概念验证代码，因此尚无法判断其可复现性和现实攻击范围。相关结论目前应视为研究者的主张，而非已获独立验证的攻击能力。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「零点击链如何成立」** 这条链的关键前提是 AirDrop 的发送方信任校验：研究者声称，TLS 漏洞可让电脑冒充手机所有者，使 AirDrop 接收并打开 PDF，再将 PDF 查看器漏洞接入以实现内核代码执行，形成共五个阶段的端到端链路。Hacker News 讨论中有人称 AirDrop 环节已修复、设备必须处于解锁状态，并质疑其余环节的证据完整性，因此该演示尚不能直接等同于所有设备均可被远程利用。

**「对开启 AirDrop 的设备构成的实际风险」** 按研究者的说法，这条链把 TLS 缺陷与 PDF 阅读器漏洞接在 AirDrop 的蓝牙传输链路上：AirDrop 自 iOS 8 起即通过蓝牙互相发现，而 Apple 的接收设置允许把可见范围设为“所有人”或“联系人仅 10 分钟”，因此只要目标 iPhone/iPad 处于可被发现状态，附近攻击者递送的文件就可能在用户无需点击“接受”的情况下触发阅读器漏洞并获得代码执行。由此产生的可执行影响是：用户应把 AirDrop 接收范围调回“仅联系人”或关闭、保持 iOS 更新以获取 PDF/TLS 与沙箱方面的修复（研究者在向 Apple 报告停滞后公开的 iOS 15 至 iOS 27.3 沙箱逃逸零日 “hotd 0 g” 是另一处独立漏洞，但同属近期被公开的沙箱类问题），并对意外到达的 AirDrop 文件保持警惕。由于原文未披露漏洞细节、修复状态或是否已报告 Apple，这条“端到端零点击”链条目前的实际可利用性仍未经独立验证。

**「评论者质疑 PDF 攻击面」** 评论者认为危险之处在于 TLS 漏洞与 PDF 利用的组合，同时指出 PDF 查看器类漏洞并非 iOS 独有；另一位评论者质疑 iOS 为何未将相关查看器或解析库充分置于沙箱中。这些属于社区观点，现有材料不足以确认具体沙箱配置或该漏洞链的实际影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug, plus a second attack...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>
<li><a href="https://www.iphones.ru/iNotes/kak-na-samom-dele-rabotaet-airdrop-na-vashem-iphone-i-chto-delat-esli-on-opyat-slomalsya">Как на самом деле работает AirDrop на вашем iPhone .</a></li>
<li><a href="https://support.apple.com/ru-ru/119857">Использование AirDrop на iPhone или iPad - Служба поддержки...</a></li>
<li><a href="https://www.macrumors.com/2026/12/15/ios-zero-day-exploit-shared/">Frustrated Researcher Shares iOS Exploit Apple ... - MacRumors</a></li>

</ul>
</details>

**标签**: `#zero-click exploit`, `#AirDrop`, `#TLS vulnerability`, `#iOS security`, `#exploit chaining`

---

<a id="item-tech-news-4"></a>
### [一小时内用微量血液检测四种疾病](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/) ⭐️ 7.0/10

报道称，一项新的生物传感技术可从少量血液样本中检测与四种致命疾病相关的标志物，并在一小时内给出结果。该方法利用外泌体与 Janus 微粒结合后布朗运动速度发生变化来读取信号，目前演示范围限于这四种疾病。现有材料未提供各病种的准确率、灵敏度、临床验证情况或规模化部署证据，因此这项能力应被视为研究性成果，而非已经成熟的通用筛查方案。

hackernews · giuliomagnifico · 12月24日 10:20 · [社区讨论](https://news.ycombinator.com/item?id=51035653)

**「技术原理沿革」** 该技术的前置原理是利用 Janus 微珠的旋转布朗运动测量微区黏度；此类微珠由荧光聚苯乙烯制成并镀有金膜，其转动状态可用于反映周围介质的变化。到 2023 年，研究者已把这一原理用于借助 Janus 颗粒定量血浆外泌体；此次四病种检测是在该既有检测路线上的具体扩展。

**「对临床筛查流程与后续验证的影响」** 对医院检验科和门诊采血点而言，具体变化是筛查的时长与血量门槛：据报道，仅需 10 微升血样、一小时内即可完成结直肠癌、胶质母细胞瘤、胰腺癌和阿尔茨海默病四项检测（tool-3-1、tool-3-3），意味着常规抽血环节即可兼顾初筛。但目前的验证范围仅限这四种疾病，而外泌体生物传感器本身已是 2025 年综述所总结的活跃检测方向（tool-3-2），说明扩展到更多靶标在原理上可行、却尚未在临床准确率与批量一致性上得到证实；社区讨论中关于&quot;血量并非关键、准确性更重要&quot;和&quot;能否规模化&quot;的分歧，正指向该方法在完成多中心验证前更适合作为既有筛查与确诊流程的补充，而非替代。

**「评论聚焦准确性与扩展能力」** 评论者认为，减少用血量并非唯一关键指标，有人更看重检测覆盖范围和准确性，并质疑该方法能否扩展到四种疾病之外。另有评论将其与 Theranos 的愿景作戏谑比较，但也有评论根据实际论文强调 Janus 微粒与外泌体结合的机制，认为这是一种可信的技术路线；这些观点和担忧并不等同于临床验证结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC6427369/">Investigation of Micro-volume Viscosity with Janus Microbeads ...</a></li>
<li><a href="https://proceedings.aiche.org/conferences/aiche-annual-meeting/2023/proceeding/paper/27aq-quantifying-plasma-exosomes-early-cancer-detection-using-rotational-brownian-motion-janus">(27aq) Quantifying Plasma Exosomes for Early Cancer Detection ...</a></li>
<li><a href="https://technewsreel.com/software-and-development/notre-dame-tool-detects-four-deadly-diseases-in-under-one-hour">Notre Dame Tool Detects Four Deadly Diseases in Under One ...</a></li>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0956566325002362">Biosensor-based methods for exosome detection with ...</a></li>
<li><a href="https://www.futurity.org/new-tech-diagnoses-4-deadly-diseases-3357012/">New tech can diagnose 4 deadly diseases in an hour - Futurity</a></li>

</ul>
</details>

**标签**: `#biosensors`, `#medical diagnostics`, `#exosomes`, `#microfluidics`, `#biomedical technology`

---

<a id="item-tech-news-5"></a>
### [英伟达称将进军前沿 AI 模型](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

据报道，Jensen Huang 表示，英伟达将从 AI 基础设施提供商扩展为前沿 AI 模型公司；他还称，在芯片涉及终端用途或所有权问题时，将更倾向于“出租产品”而非单纯销售硬件。现有材料未披露具体模型、发布时间、性能指标或部署方案，因此这应视为战略表态，而非已经交付前沿模型能力的证明。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「英伟达从基础设施供应延伸至模型层」** 英伟达此前主要以 AI 基础设施供应商的定位参与模型生态；报道转述 Jensen Huang 的说法，把这次扩展描述为从公司在物理 AI、机器人和生物学领域的前沿布局，进一步延伸到语言模型。与此同时，社区讨论提到 OpenAI 等前沿模型提供商也在探索自研芯片，模型开发商与芯片供应商之间的边界因此成为这一战略转向的重要背景。

**「模型客户可能加速自研芯片」** 对前沿模型厂商而言，英伟达进入模型层会带来一个具体的算力采购风险：这些客户可能更有动力设计自己的芯片或 ASIC，以减少对英伟达硬件的依赖；HN 讨论将其视为对英伟达定价权的潜在反制，但尚无已公布的自研项目可供确认。模型开发商因此应把自研加速器与英伟达平台的兼容、迁移和供应链成本纳入下一轮采购评估，而不应把“英伟达将做前沿模型”本身当作现有算力供给已经改变的证据。

**「社区观点与争议」** 评论者认为，芯片租赁和全供应链所有权可能帮助英伟达建立新的收入模式，但也可能使其直接与 OpenAI、Anthropic 等客户竞争；有人以 3dfx 的结局作为前车之鉴。另一讨论焦点是人才招募与机器人本地推理：评论者认为机器人需要低延迟、断网安全和持续运行能力，因而不宜完全依赖云端推理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51036170">Jensen Huang says Nvidia will now be a frontier AI model company</a></li>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang : Nvidia Will Now Be a Frontier AI Model Company</a></li>
<li><a href="https://news.ycombinator.com/item?id=51036170">Jensen Huang says Nvidia will now be a frontier AI model company</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#frontier AI models`, `#AI hardware`, `#AI strategy`, `#robotics`

---

<a id="item-tech-news-6"></a>
### [荷兰法院令 Meta 停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

据所给 Reuters 报道摘要，荷兰法院已命令 Meta 停止在荷兰销售智能眼镜，核心问题是旁观者可能无法察觉外观近似普通眼镜的设备正在拍摄。所引裁定内容称，旁观者需要辨认普通眼镜与 Meta 眼镜，并通过 LED 指示灯确认自己是否正在被拍摄。现有材料未附完整判决，因此命令覆盖的具体产品、既有销售是否受影响、生效时间及 Meta 是否上诉尚不明确。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** Meta 智能眼镜把摄像头嵌入外形接近普通眼镜的可穿戴设备，因此争议核心不是它能否拍摄，而是旁观者能否及时识别出对方正在录像。荷兰法院此次叫停的是这类摄像眼镜在当地继续销售，并非首次限制产品发布；先前产品及其销售历史未在现有材料中得到说明。

**「荷兰销售将立即受限」** 法院的立即停售令意味着 Meta 眼镜在荷兰的销售渠道将直接受到影响；报道同时指出，设备可在他人不知情或未同意时录像，由此产生隐私风险。荷兰消费者、零售商以及考虑部署这类设备的组织应先核对完整裁决覆盖的产品范围和执行细节，不能仅凭“智能眼镜”这一概括判断某一型号是否受限。

**「社区讨论」** 评论者对禁令的法理一致性存在分歧：一方指出商店监控和随身手机已在公共空间广泛拍摄，质疑 Meta 眼镜为何受到特殊限制；另一方则援引荷兰刑法第 139a–b 条和第 441b 条，主张秘密拍摄陌生人或仅录音本身可能违法。这些法律观点来自评论者陈述，现有材料不足以确认法院如何处理智能眼镜与普通监控摄像头之间的区别。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over ...</a></li>
<li><a href="https://www.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over ...</a></li>
<li><a href="https://apnews.com/article/netherlands-meta-glasses-ban-18dbbeb3bfd5f4401945d70ae9c43b5f">Dutch court bans sales of Meta glasses | AP News</a></li>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over ...</a></li>
<li><a href="https://www.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over ...</a></li>

</ul>
</details>

**标签**: `#smart glasses`, `#privacy`, `#AI hardware`, `#regulation`, `#Meta`

---

<a id="item-tech-news-7"></a>
### [OpenAI 向 ChatGPT 和 Codex 推出声音生成](https://deploymentsafety.openai.com/sound) ⭐️ 7.0/10

OpenAI 已为 ChatGPT 和 Codex 的 Go 及以上付费方案上线文本生成声音功能，可按文字描述生成语音、音效、环境声和器乐，该功能由新训练的模型驱动。当前版本不支持编辑已有录音，用户无法直接用新模型修改现有音频。系统在生成前后分别进行内容审查，并为输出音频嵌入 Google DeepMind 的 SynthID 水印；OpenAI 称，自残和性内容类内容的综合拦截率最低分别为 96.3%和 96.6%，但发布信息未披露模型架构、延迟、质量评测或与现有方案的对比。

telegram · zaihuapd · 12月24日 04:16

**「理解文本生成音频」** 文本生成音频（T2A）是把自然语言描述直接合成为语音、音效或环境声，与修改已有录音的音频编辑不同；OpenAI 此次提供的是前者，因此暂不支持编辑既有录音。为应对生成式音频的滥用与溯源需求，这项功能在生成前后设置内容审查，并使用谷歌 DeepMind 的 SynthID 为音频嵌入水印。

**「付费用户可在项目中直接生成音频」** OpenAI 帮助中心称，该功能已面向符合条件的付费用户在网页端和桌面端全球开放并默认启用；在 ChatGPT 中使用时需开启“Work with higher reasoning”，Codex 用户则可将生成的语音、音效或环境声直接加入现有项目，或从项目初始阶段围绕音频进行构建。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex">Generating sound in ChatGPT and Codex | OpenAI Help Center</a></li>
<li><a href="https://community.openai.com/t/sound-generation-in-chatgpt-and-codex/1447015">Sound generation in ChatGPT and Codex - Announcements ...</a></li>

</ul>
</details>

**标签**: `#text-to-audio`, `#ChatGPT`, `#Codex`, `#AI safety`, `#audio watermarking`

---

<a id="item-tech-news-8"></a>
### [腾讯开源 Hy4.1 flash，OSWorld 2.1 成功率升至 74.9%](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

腾讯 Hy 团队于 12 月 24 日发布并开源 Hy4.1 flash：模型总参数为 2200 亿，每个 token 激活 120 亿参数，支持图文输入和 100 万 token 上下文。官方称，该模型在 OSWorld 2.1 上的任务成功率为 74.9%，较 Hy4 flash 提高 6.8 个百分点，重点增强日常办公、前端开发和电脑操作能力。腾讯同时更新旗舰 Hy4，声称其可减少过度思考并节省 token；两款模型价格均保持不变，但现有发布信息未披露具体价格、许可证及独立评测结果。

telegram · zaihuapd · 12月24日 07:34

**「承接 Hy4 flash 的迭代」** Hy4.1 flash 是 Hy4 flash 的后续版本，其 OSWorld 2.1 任务成功率较前者提高 6.8 个百分点，即由 68.1% 提升至 74.9%。此次改版延续 Hy4 flash 的定价，旗舰模型 Hy4 也同步更新。

**「开发与部署影响」** 开发者可从 Hugging Face、ModelScope 和 AtomGit 获取 Hy4.1 Flash 及其 INT4 量化版，用于智能体和电脑操作场景的接入测试与部署验证；其支持图文输入和 100 万 token 上下文，且官方称价格与 Hy4 Flash 持平。不过，OSWorld 2.1 的 74.9% 成功率属于官方成绩，现有材料未提供许可证细节或独立评测，团队在替换现有办公自动化流程前应核对授权条件，并按自身任务实测可靠性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.knowflowhub.com/content/news/2026-12-25/tencent-hunyuan-hy41-flash-agent-computer-use-2026-12-24">腾讯开源混元 Hy4.1 Flash：2200 亿总参、120 亿激活，OSWorld 2.1 电...</a></li>

</ul>
</details>

**标签**: `#腾讯混元`, `#开源大模型`, `#计算机操作`, `#多模态`, `#智能体`

---