---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 29 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [SK 海力士提前量产八层 32GB HBM4E](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 称 AI 证明更强版 BSD 猜想](#item-tech-news-2) ⭐️ 8.0/10
3. [《2026 年出口管制现代化法案》将自动生效](#item-tech-news-3) ⭐️ 8.0/10
4. [Asahi Linux 发布 7.4 进展报告](#item-tech-news-4) ⭐️ 7.0/10
5. [SHA-512 的 38 轮碰撞攻击成本降低](#item-tech-news-5) ⭐️ 7.0/10
6. [英伟达 AI 芯片占用全球 EUV 产能 6%—9%](#item-tech-news-6) ⭐️ 7.0/10
7. [JSON Huang：GPU JSON 解析算法](#item-tech-news-7) ⭐️ 7.0/10
8. [Google DeepMind 为 Gemini 部署密码分析防护](#item-tech-news-8) ⭐️ 7.0/10
9. [日本放宽无驾驶座自动驾驶车标准](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [中国前 11 个月工业企业利润增长 14.8%](#item-finance-news-1) ⭐️ 7.0/10
2. [字节跳动 PineDrama 跻身美国 iPhone 免费榜第五](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SK 海力士提前量产八层 32GB HBM4E](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK 海力士宣布，下一代 AI 内存 HBM4E 已完成开发并比原计划提前启动量产，先行投产八层 32 GB 版本。该版本由 8 颗 32 Gb DRAM 裸片垂直堆叠，采用第六代 10 纳米级 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装；公司称其每引脚速度超过 16 Gbps，能效较 HBM4 提升逾 20%。十二层 48 GB 版本已于 6 月开始向客户送样，但送样尚不等同于量产供货，能效数据也仍属厂商披露。

telegram · zaihuapd · 12月27日 06:06

**「HBM4E 的产品基础」** HBM4E 是 SK 海力士在 HBM4 之后推进的下一代 AI DRAM，采用第六代 10 纳米级 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装，并以 HBM4 为能效比较基准。公司此前已于 6 月开始向客户送样 12 层 48 GB 版本，因此此次进展是从送样阶段进入提前量产阶段。

**「HBM4E 供货与能效影响」** 对 AI 加速器与服务器厂商而言，8 层 32GB HBM4E 提前进入量产，意味着新一代高带宽内存可更早用于样品验证和供应规划，而 12 层 48GB 版的送样进度也提供了更高容量路径。SK 海力士称该产品每引脚速度超过 16Gbps、能效较 HBM4 提升逾 20%；若系统级实测成立，AI 集群有望获得更高内存吞吐并降低每比特传输能耗，但采购方仍需在实际加速器与散热设计中验证这些厂商指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.skhynix.com/en/sk-hynix-ships-samples-of-12-layer-next-gen-hbm4e-2/">SK hynix Ships Samples of 12-Layer Next-Gen ‘HBM4E’</a></li>
<li><a href="https://www.prnewswire.com/news-releases/sk-hynix-completes-development-and-begins-mass-production-of-hbm4e-302975041.html">SK hynix Completes Development and Begins Mass Production of ...</a></li>

</ul>
</details>

**标签**: `#HBM4E`, `#SK海力士`, `#AI硬件`, `#DRAM`, `#先进封装`

---

<a id="item-tech-news-2"></a>
### [OpenAI 称 AI 证明更强版 BSD 猜想](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI 称，其内部 AI 已生成伯奇和斯温纳顿-戴尔猜想（BSD）更强形式的证明，并在 GitHub 公开相关结果。这一更强证明距 OpenAI 于 12 月 19 日提出较弱形式证明仅 6 天；模型还提出两个新数学理论，其中一个配有 4 篇长文。两份证明仍需独立数学家审查，因此目前属于尚未验证的声明，而非已经确认的千禧年难题突破；伦敦数学教授 Abhishek Saha 认为这一过程显现出类似递归自我改进的迹象。

telegram · zaihuapd · 12月27日 13:53

**「相关背景」** 此次声明的直接前序是 OpenAI 于 12 月 19 日提出的 BSD 猜想较弱形式证明，6 天后又公布了对更强形式的证明主张。BSD 猜想属于七大千禧年大奖难题之一，但报道明确指出这两份证明仍需独立数学家审查和验证，因此尚不能视为已经确认的数学定论。

**「证明仍须独立核验」** OpenAI 已将相关手稿和可计算机检查的代码公开在 GitHub 的 openai/math 仓库，使数学家可以直接审查其关于数域上阿贝尔簇之完整 BSD 猜想的论证；但这仍是 OpenAI 的未验证主张，而非已获学界认可的千禧年难题解答，任何引用该结论的研究都应等待独立复核。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://trustthebench.com/news/openai-full-birch-swinnerton-dyer-claim">OpenAI claims full Birch and Swinnerton-Dyer proof</a></li>
<li><a href="https://casrai.org/news/openai-full-bsd-formula-proof-claim-2026">OpenAI claims proof of full BSD conjecture — CASRAI</a></li>

</ul>
</details>

**标签**: `#AI for science`, `#theorem proving`, `#mathematics research`, `#OpenAI`, `#AI safety and capabilities`

---

<a id="item-tech-news-3"></a>
### [《2026 年出口管制现代化法案》将自动生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

据材料对 AP 报道的转述，美国总统特朗普拒绝签署《2026 年出口管制现代化法案》，称其没有必要且损害美中关系，但也拒绝动用否决权，法案仍将于 2027 年 1 月 1 日自动生效。转述条款称，法案会把 TPP、DRAM 带宽等芯片性能门槛写入法律，禁止英伟达 Blackwell 级顶级 AI 芯片对华出口，并要求商务部在 60 天内为境外云数据中心远程访问受控 AI 芯片制定许可规则；晶圆代工对华及澳门的累计出货还受同型号美国境内交付量 50% 的上限约束。管制范围还据称延伸至 ASML、东京威力科创等关键设备的维修服务，要求盟友在 150 天内（最多延长 90 天）对齐规则，同时纳入模型提取制裁，将单次出口违规民事罚款上限从 30 万美元提高至 120 万美元或交易额的 4 倍，并对可申请许可的芯片出口设置向国会提前 15 天报备等监督程序。远程算力许可等要求仍需后续规则落实，且该材料来自 Telegram 对报道的转述，部分法案细节与实际影响尚待原始文本核验。

telegram · zaihuapd · 12月28日 01:01

**「从行政管制转向法定限制」** 理解这一结果的关键是，总统“拒绝签署”并不等同于正式否决；不签署也不提出否决，法案仍可按程序生效。特朗普此前主要通过商务部的行政规则限制先进芯片出口，而此次法案将相关性能门槛和许可要求写入联邦法，意味着日后放宽限制通常需要国会修法，而不能仅由行政部门调整。

**「企业需提前调整合规流程」** 对中国业务涉及受控 AI 芯片的云服务商、半导体代工厂和设备商，2027 年 1 月 1 日起应将许可与可追溯性纳入上线或续约前核查：面向受关注国家实体的境外云端远程访问将实行许可证管理，受控芯片需验证实际流向，代工产能调配及已售设备维护也可能受许可约束。Kirkland 对 BIS 2026 年 11 月临时最终规则的梳理指出，全球数据中心面向受控客户的远程访问及代工路径此前已受管制，因此企业不应将法案理解为远程算力限制从零开始；最终规则落地前，企业宜盘点云合同、客户身份核验、芯片位置验证和设备维护流程，具体适用仍以实施规则为准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d">Trump won&#x27;t sign chips export control bill but it will become ...</a></li>
<li><a href="https://www.pbs.org/newshour/politics/trump-says-he-wont-sign-ai-chips-export-control-bill-but-it-can-become-law-without-him">Trump says he won&#x27;t sign AI chips export control bill but it ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/27/trump-chip-export-control-bill.html">Trump to let export-control bill become law without his signature</a></li>
<li><a href="https://www.kirkland.com/publications/kirkland-alert/2026/11/bis-closes-the-remote-access-gap">BIS Closes the “Remote Access” Gap: New Interim Final Rule ...</a></li>
<li><a href="https://www.npr.org/2026/12/21/nx-s1-6087207/congress-nvidia-china-export-control-bill">Here’s what’s in the new bill limiting Nvidia chip sales to ...</a></li>

</ul>
</details>

**标签**: `#AI芯片出口管制`, `#半导体政策`, `#云计算`, `#供应链`, `#地缘政治`

---

<a id="item-tech-news-4"></a>
### [Asahi Linux 发布 7.4 进展报告](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux 发布 7.4 进展报告，继续汇总 Apple Silicon 硬件使能、底层系统行为逆向分析及支持工作。现有条目未列出本轮具体合入的功能、适配机型或可用性状态，因此不能确认哪些能力已经交付，也不能把“7.4”直接视为完整的 Linux 内核兼容承诺。报告主要面向跟进 Linux-on-Apple-Silicon 开发的开发者和高级用户。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「持续推进内核上游支持」** Asahi Linux 的阶段性进展报告主要记录其针对 Apple Silicon 硬件开展的反向工程工作，以及相关支持代码提交 Linux 内核上游的进展。官方称，在 Linux 7.4 周期内，项目继续向内核邮件列表提交补丁，并预告部分变更即将进入上游。

**「兼容性影响」** 一位评论者因 Touch ID 尚未得到支持而暂缓安装 Asahi Linux，并改用很长的笔记本密码。这表明 Touch ID 的可用性仍是部分用户采用时的实际兼容性门槛，但该说法只是个人体验，并非项目方承诺。

**「社区讨论」** 多名评论者特别肯定触控板、Taptic Engine 原理和“sample rate shenanigans”等章节的逆向细节；一位在 M1 Pro 上使用 NixOS 的用户则称自己更偏好 Asahi Linux 而非 Aurora Silicon。也有评论者质疑项目对较新 Mac 的支持成熟度，并追问其他 Linux-on-ARM-Mac 项目是否更实用；这些属于个人体验和疑问，不能当作性能或支持范围的独立结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7 . 4 - Asahi Linux</a></li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Linux on Apple Silicon`, `#Reverse Engineering`, `#Low-Level Systems`

---

<a id="item-tech-news-5"></a>
### [SHA-512 的 38 轮碰撞攻击成本降低](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

IACR ePrint 预印本 2026/3595 称，改进方法大幅降低了 38 轮缩减版 SHA-512 的碰撞求解成本；讨论中援引的数字是从 2^99 降至 2^53.58 次压缩函数计算，约合 1,479 个 V100 小时。该成果只覆盖 80 轮标准中的 38 轮，完整 SHA-512 并未被攻破；作者还称类似方法可延伸至 38–39 轮 SHA-256。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「此前攻击基线」** 这里的“38 轮”指将 SHA-512 的压缩函数从完整 80 轮中裁减后的变体，因此相关结果用于评估其剩余安全裕度，并非宣称完整 SHA-512 已被破解。论文摘要给出的比较基线是：此前采用标准 IV 的实用碰撞只达到 36 轮，37 轮和 38 轮攻击仍分别停留在约 2^75.2 和 2^99.0 的理论工作量；本次工作进一步降低了这两个缩减轮数版本的攻击门槛。

**「影响限于缩减轮安全边界」** 实际受影响的是评估约 38 轮截断 SHA-512 变体的研究者和安全团队，他们需要将新的更低碰撞攻击成本纳入安全裕量模型。完整 SHA-512 仍有 80 轮，此次结果并未构成针对完整算法的实用碰撞攻击，因此没有证据表明现有 SHA-512 部署需要因此立即迁移。

**「评论者关注攻击距离与成本断崖」** 评论者认为这项工作值得关注，但标题容易夸大其实际影响：有人指出 SHA-512 已有针对 57 轮的已知攻击，因此 38 轮结果距离攻破完整 80 轮版本仍很远；另有人强调 38 轮本身存在明显成本断崖，其内存约从 99 MiB 增至 7.06 GiB，而到 39 轮时计算量据称会从 2^53.58 跃升至 2^93.01。另有评论将近年进展归因于 AI，但现有材料没有提供可验证的因果依据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA - 512 | IACR Cryptology ePrint Archive</a></li>
<li><a href="https://news.ycombinator.com/item?id=51072633">New Collision Attacks on SHA - 512 (37- and 38 -step...) | Hacker News</a></li>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA - 512 | IACR Cryptology ePrint Archive</a></li>
<li><a href="https://news.ycombinator.com/item?id=51072633">New Collision Attacks on SHA - 512 (37- and 38 -step...) | Hacker News</a></li>

</ul>
</details>

**标签**: `#SHA-512`, `#cryptanalysis`, `#hash collisions`, `#reduced-round attacks`, `#information security`

---

<a id="item-tech-news-6"></a>
### [英伟达 AI 芯片占用全球 EUV 产能 6%—9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 的估算显示，英伟达 AI 芯片目前占用全球极紫外（EUV）光刻产能的 6%—9%，而 2023 年约为 1%。分析认为，AI 芯片以及高带宽内存（HBM）的需求正在加大对先进制程产能的牵引。上述数字来自建模估算，并非芯片厂商、代工厂披露的原始数据或独立实测，因此 6%—9% 的精度应谨慎解读，但相较 2023 年显著上升是其核心趋势。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「EUV 供给与 HBM 需求」** EUV（极紫外）光刻是在硅片上形成先进节点微细电路的关键工艺，相关设备市场由 ASML 主导。Epoch AI 的估算基线显示，英伟达 AI 芯片占全球 EUV 产能的比例从 2023 年的约 1%升至目前的 6%–9%；与此同时，HBM 通过多层存储堆叠并紧邻 GPU 提供高带宽，因此也会与 AI 加速器争夺有限的先进制造资源。

**「AI 芯片加剧先进制程供应约束」** Epoch AI 的估算（并非厂商披露值）显示，英伟达 AI 芯片已占用全球 EUV 产能的 6%–9%，而 2023 年约为 1%，使 AI 和 HBM 对稀缺前沿产能的需求成为影响芯片交付的实际约束。CSIS 已指出，AI 驱动的 HBM 需求正在造成跨行业短缺；结合 Epoch AI 对 HBM、先进封装依赖的梳理，以及 ASML 独家生产 EUV 设备的事实，依赖先进制程的厂商应同时核查 HBM、先进封装和 EUV 设备可用性，而不应只按晶圆产能估算供货。

**「单一设备商与产能分配引发担忧」** 评论者把 ASML 近乎独占 EUV 设备制造视为可能卡住 AI 芯片供给的单点风险；另一名评论者则质疑其余约 91% 的 EUV 产能究竟流向 CPU、GPU 还是比特币矿机，显示总量占比不足以解释产能结构。有人担忧 HBM 和 AI 专用硅片挤占先进产能会削弱初创公司获得通用硬件的机会；关于中国制造进度及未来能源、散热瓶颈的说法仍是个人推测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sifirincidakika.com/haber/nvidia-nin-ai-cipleri-kuresel-euv-kapasitesinin-yuzde-6-9-unu-kullaniyor">NVIDIA &#x27;nın AI çipleri küresel EUV kapasitesinin yüzde... | Sıfırıncı Dakika</a></li>
<li><a href="https://fabspeak.com/insights/ai-chips-ep03-memory-pantry">HBM Memory Shortage: Why AI &#x27;s Pantry Is Too Small — FabSpeak</a></li>
<li><a href="https://dataintelo.com/report/euv-lithography-systems-market">EUV Lithography Systems Market Size, Share &amp; Forecast... | Dataintelo</a></li>
<li><a href="https://www.csis.org/analysis/beyond-memory-cycle-ai-hbm-and-new-semiconductor-shortage">Beyond the Memory Cycle: AI, HBM, and the New Semiconductor ...</a></li>
<li><a href="https://epoch.ai/data-insights/ai-chip-supply-chain-constraints">Advanced packaging and HBM, not logic dies, were the ...</a></li>
<li><a href="https://www.cnbc.com/2026/01/29/-ai-boom-nvidia-asml-dutch-chip-equipment-maker-lithography-.html">Why Nvidia&#x27;s AI boom needs Dutch chip equipment maker ASML - CNBC</a></li>

</ul>
</details>

**标签**: `#EUV-lithography`, `#semiconductor-manufacturing`, `#AI-hardware`, `#supply-chain-bottlenecks`, `#HBM`

---

<a id="item-tech-news-7"></a>
### [JSON Huang：GPU JSON 解析算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

《JSON Huang》介绍了一种在 GPU 上解析 JSON 的并行算法，并提供了 GitHub 上的 \`pleasant\` 实现；评论者将核心方法概括为用并行扫描和前缀和推进解析状态机。作者 matthewmatthew 表示，他正用 \`graph.profile\(\)\` 分析各 GPU 阶段的耗时，目标是让该实现在原始吞吐量和能源效率上超过 simdjson，但现有材料没有证明这一目标已经达到。材料还涉及能源效率、数据搬运及与 cuJSON 等既有方案的关系，却没有提供足以判断相对性能或适用阈值的具体基准结果。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「技术前提」** 理解该方案的关键是并行扫描与前缀和：评论者认为，文章展示了如何用前缀和把 JSON 解析中的串行阶段转换为并行计算，并以 monad 和状态机表达处理过程。GPU 解析能否带来实际收益，还取决于输入规模、批处理方式，以及数据和结果是否需要在主机与设备之间频繁搬运。

**「评估与集成影响」** 对于需要在 GPU 上批量处理 JSON 的开发者，\`pleasant\` 提供了一个可评估的候选实现，但目前没有依据宣称它胜过 simdjson 或 cuJSON。测试应分别覆盖小文档、大文件和批处理，并把主机—设备传输、设备端执行与结果回传计入端到端时间；一条评论判断，小文档的收益很可能被这些开销抵消。

**「社区讨论焦点」** 作者称系列内容的动机是分享底层算法和展示 \`pleasant\`，并说明超越 simdjson 的优化仍在进行。ashvardanian 称 StringZilla v6 发布候选版已有 NVIDIA、AMD 和 Apple 的 SIMD CPU 与 GPU 后端，并用于 UStore DBMS；另有评论者追问是否重复了 cuJSON，resarytrew 则强调端到端测量以及让解析结果留在 GPU 上的价值。

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#performance benchmarking`

---

<a id="item-tech-news-8"></a>
### [Google DeepMind 为 Gemini 部署密码分析防护](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

Google DeepMind 宣布，已开始在其最新的 Gemini 模型 Carbon 和 Neon 中部署针对密码分析滥用的专门防护，并更新生成式 AI 禁止使用政策，禁止利用模型削弱广泛使用的加密方案。DeepMind 称，该措施预计只会拦截极少数特定请求，开发者仍可用 Gemini 进行后量子加密迁移、安全审查、教学和数学证明生成。公司承认防护可能误拒合法请求，正在改进以减少误报；此前美国相关机构于 12 月 2 日呼吁加快向后量子加密迁移。

telegram · zaihuapd · 12月27日 16:20

**「密码分析防护的使用边界」** 这项防护需要区分 AI 辅助密码分析对现有加密方案的削弱风险与仍应开展的合法密码学工作；DeepMind 表示，开发者仍可使用 Gemini 进行后量子加密迁移、安全审查、教学和数学证明生成。报道提到的 12 月 2 日美国机构加快后量子迁移的呼吁，凸显了防止针对性滥用与推进现有密码体系升级需要并行进行，而 DeepMind 也承认防护可能出现误拒并称正在改进。

**「Gemini 密码分析工作流的变化」** 随着防护部署到 Gemini Carbon 和 Neon，依赖模型协助削弱广泛使用的加密方案的请求将被阻止，而向后量子加密迁移、安全审查、教学与数学证明生成仍可继续。DeepMind 承认防护仍可能误拒边界不清的合法请求，因此团队应在接入前测试相关提示，并为可能的误拒保留人工复核路径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/">Dedicated cryptanalysis safeguards for Gemini — Google DeepMind</a></li>
<li><a href="https://www.ai-stat.ru/news/2026-12-28-gemini-cryptanalysis-safeguards">Gemini больше не будет помогать взламывать... | AI-Stat</a></li>

</ul>
</details>

**标签**: `#ai-safety`, `#cryptanalysis-safeguards`, `#post-quantum-cryptography`, `#gemini`, `#google-deepmind`

---

<a id="item-tech-news-9"></a>
### [日本放宽无驾驶座自动驾驶车标准](https://claypier.com/mlit-driverless-vehicle-safety-standards) ⭐️ 7.0/10

日本国土交通省于 12 月 25 日宣布修订车辆安全标准，自 12 月 27 日起，对不设驾驶座且手动驾驶速度不超过每小时 6 公里的自动驾驶车免除方向盘、踏板和后视镜等要求。碰撞乘员保护标准的豁免仅适用于无驾驶座货车，乘用车和巴士仍须达标。修订还引入联合国 3 级、4 级自动驾驶国际标准，要求系统安全性不得低于有能力且谨慎的人类驾驶员；新型车自 2027 年 1 月 30 日起适用新要求，继续生产的车型则从 2028 年 9 月 1 日起适用。

telegram · zaihuapd · 12月28日 02:34

**「自动驾驶标准的适用背景」** 理解这项修订的关键，是区分车辆硬件配置豁免、乘员碰撞保护要求和自动驾驶等级认证：方向盘、踏板和后视镜的豁免仅适用于手动驾驶速度不超过每小时 6 公里的无驾驶座车辆，并非面向所有自动驾驶车型。乘员碰撞保护要求也只有无驾驶座货车获得相关豁免，乘用车和巴士仍须达标；联合国 3 级、4 级标准则按新型车和继续生产车型分阶段纳入日本要求。

**「制造商须按车型和日期调整设计」** 对符合适用条件的制造商而言，新规允许无驾驶座车辆在手动驾驶速度不超过每小时 6 公里时取消方向盘、踏板和后视镜，为专用自动驾驶车型的设计提供便利；但免装方向盘不代表全面放宽碰撞安全要求，乘员碰撞保护标准的豁免仅适用于无驾驶座货车，乘用车和巴士仍须达标。采用新 UN 3 级、4 级自动驾驶标准后，新型车须自 2027 年 1 月 30 日起适用，继续生产车型则自 2028 年 9 月 1 日起适用，相关企业需按车型和投产日期安排合规过渡。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sdvatlas.com/ja/news/2026-12-25-japan-mlit-adopts-un-wp29-level-4-ads-regulation-driverless-exemptions/">国土交通省、世界初のUNECE WP.29レベル4自动运転システム国际基准を...</a></li>
<li><a href="https://car-info.tokyo/jidounten-hoankijun-kaisei-driverless-2026-12/">ハンドルのない自动运転车の保安基准改正、2026年12月27日施行｜対象...</a></li>
<li><a href="https://news.yahoo.co.jp/articles/14c69dd191733cbf91d055ff681cd8768c69abe7">ハンドルのない自动运転车、日本でも导入しやすく 国交省が规制缓和（...</a></li>

</ul>
</details>

**标签**: `#自动驾驶`, `#车辆安全标准`, `#日本监管`, `#UN 3级/4级`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 个月工业企业利润增长 14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

据《人民日报》援引国家统计局数据，2026 年前 11 个月中国工业企业利润总额达 7.45 万亿元，同比增长 14.8%；其中电子设备制造业利润同比增长 103.1%。国家统计局称，人工智能相关设备的持续需求推动了整体利润增长，11 月单月利润同比增长 4.9%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** “前 11 个月”指 2026 年 1—11 月的累计利润，“规模以上工业企业”指达到国家统计标准的工业企业。国家统计局称，工业生产平稳和以人工智能相关设备为代表的新动能成长，推动利润增长及电子设备制造业利润上升。

**「行业影响」** 电子行业利润同比翻倍，拉动规模以上工业企业利润增长 10 个百分点，成为整体利润较快增长的主要支撑。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://www3.xinhuanet.com/fortune/20261227/904b69f70bac4a5bb8c01d45c6ac970b/c.html">国家统计局工业司首席统计师于卫宁解读2026年1—11月份工业企业利润数...</a></li>
<li><a href="https://www.stats.gov.cn/zwfwck/sjfb/202612/t20261227_1966159.html">国家统计局工业司首席统计师于卫宁解读2026年1—11月份工业企业利润数...</a></li>
<li><a href="https://www.chinanews.com.cn/cj/2026/12-27/10755535.shtml">前11月中国规模以上工业企业利润同比增14.8%-中新网</a></li>

</ul>
</details>

**标签**: `#中国工业企业利润`, `#国家统计局`, `#电子设备制造业`, `#人工智能设备`, `#宏观数据`

---

<a id="item-finance-news-2"></a>
### [字节跳动 PineDrama 跻身美国 iPhone 免费榜第五](https://www.theinformation.com/articles/bytedance-bets-microdramas-next-global-hit) ⭐️ 7.0/10

字节跳动于 2026 年 1 月推出的 PineDrama 采用全剧免费、广告变现模式，至 12 月下旬升至美国苹果免费 iPhone 应用榜第五。据 Sensor Tower，截至 9 月其累计下载超 1 亿次、日活跃用户约 700 万，11 月单月下载超 1400 万次，位列海外短剧应用第三。

telegram · zaihuapd · 12月28日 01:49

**「背景」** PineDrama 于 2026 年 1 月上线，采用每集 1 至 3 分钟、免费观看并以广告变现的模式；海外短剧市场中，ReelShort 和 DramaBox 目前分别占 29%和 21%的收入。

**「影响」** ReelShort 和 DramaBox 等现有厂商正面临 PineDrama 以免费内容争夺用户；2026 年海外短剧市场收入约 36 亿美元，两者分别占 29%和 21%，而 PineDrama 自身收入仍处早期。

**标签**: `#字节跳动`, `#PineDrama`, `#海外微短剧`, `#用户增长`, `#广告变现`

---