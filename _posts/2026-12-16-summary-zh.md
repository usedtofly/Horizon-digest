---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 42 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [研究者公开声称可跨应用读取数据的 iOS 零日 PoC](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenPilot 1.0 发布端到端自动驾驶模型](#item-tech-news-2) ⭐️ 8.0/10
3. [AI 攻击工具加剧技术债修复压力](#item-tech-news-3) ⭐️ 7.0/10
4. [Gemini Decision 2 提升决策评测效率](#item-tech-news-4) ⭐️ 7.0/10
5. [Go 明确 LLM 辅助贡献的自审责任](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI 与 Anthropic Go SDK 引发 75 MB 二进制膨胀](#item-tech-news-6) ⭐️ 7.0/10
7. [Fibmalloc：通用内存分配器的新性能主张](#item-tech-news-7) ⭐️ 7.0/10
8. [Google 向免费 Gemini Mac 用户开放后台 Computer Use](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenAI Jalapeño 能效据称达 Rubin 的 17.1 倍](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [Kimi K3.1 Pro 在 MI355X 上的多节点分离推理](#item-tech-blog-1) ⭐️ 8.6/10

**财经新闻**
1. [威廉姆斯称通胀仍过高，明年或需继续加息](#item-finance-news-1) ⭐️ 8.0/10
2. [英伟达股价在 49 个交易日内下跌 50.17%](#item-finance-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [研究者公开声称可跨应用读取数据的 iOS 零日 PoC](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

研究者在 GitHub 仓库 hotd0g 中公开了一款 iOS 零日漏洞的概念验证（PoC），声称恶意应用无需申请权限或依赖常见安全机制，即可访问其他应用的数据，从而绕过 iOS 应用沙盒。研究者称自己在未获 Apple 回应后发布了 PoC，但现有材料未说明受影响版本、漏洞编号、补丁状态、App Store 上架应用能否利用该漏洞，也未核实 Apple 的处置立场，因此漏洞的适用范围与实际影响尚未得到独立验证。

hackernews · edent · 12月15日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**「Hotd0g 与 iOS 沙盒」** iOS 应用沙盒用于隔离不同应用的数据，而研究者在 GitHub 发布的 hotd0g 概念验证声称能够绕过这一限制，让恶意 iPhone 或 iPad 应用访问、修改其他应用的私有数据。AppleInsider 报道称，研究者在公开披露前近五个月已通知 Apple；目前材料仍未确认受影响的 iOS 版本、补丁状态、App Store 中的可利用性，或 Apple 的正式回应。

**「沙箱绕过带来的数据访问风险」** 如果 Hotd0g 的漏洞利用代码按研究者说明生效，iOS 15.0 至 27.3 RC 上恶意应用可能绕过应用沙箱，读取其他应用的本地文档、照片和数据库，并修改其他应用使用的文件，从而削弱依赖沙箱隔离的安全边界。该项目的说明仍将其标为 0-day，且 Keychain、TCC 和实时 Health 数据不在其读取或写入范围内；因此，在 Apple 发布修复前，用户和开发者应将不可信应用访问敏感数据视为现实风险，但现有材料并未证明 App Store 中的普通应用可以直接触发该漏洞。

**「社区讨论」** 发布者在评论中表示自己没有继续催促 Apple，并认为 Apple 的漏洞赏金计划需要投入更多资源；另一位评论者据 PoC 推论其他应用及系统应用的数据可能受影响，并质疑 App Store 审核和 Lockdown Mode 能否提供保护。这些说法反映了社区的担忧，但并非已经验证的漏洞影响结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/lostfnm/hotd0g">GitHub - lostfnm / hotd 0 g · GitHub</a></li>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd 0 g flaw lets malicious iPhone apps escape Apple sandbox</a></li>
<li><a href="https://github.com/lostfnm/hotd0g">GitHub - lostfnm / hotd 0 g · GitHub</a></li>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd 0 g flaw lets malicious iPhone apps escape Apple sandbox</a></li>
<li><a href="https://www.macrumors.com/">MacRumors: Apple News and Rumors</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-day exploit`, `#sandbox bypass`, `#vulnerability disclosure`

---

<a id="item-tech-news-2"></a>
### [OpenPilot 1.0 发布端到端自动驾驶模型](https://blog.comma.ai/openpilot1.0/) ⭐️ 8.0/10

comma.ai 宣布发布 OpenPilot 1.0，这是 openpilot 的端到端自动驾驶版本；据公司说法，模型以 1000 万分钟的人类驾驶数据训练。公告面向 openpilot 用户，但现有材料没有列出兼容车型、硬件要求、分发范围或独立安全测试结果。因此，这项厂商声明不能证明 1.0 已在所有现有设备上普遍交付，也不能说明其安全表现已获外部证实。

hackernews · aghuang · 12月15日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

**「从 0.1 alpha 到 1.0」** 据 comma.ai 的发布说明，openpilot 1.0 距 0.1 alpha 首次发布已约十年。相比早期 alpha 阶段，1.0 的关键技术演进是首次让转向、油门和制动统一由一个端到端模型控制；该模型使用 1,000 万分钟人类驾驶数据训练，而 openpilot 的定位仍是升级现有车辆中的驾驶辅助。

**「安全监测扩展，但并非无人驾驶」** 对用户而言，openpilot 1.0 的一个直接影响是睡眠检测即使在系统未启用时也保持运行；启用后，基于视觉的驾驶员监控系统会持续关注驾驶者是否保持注意力。comma.ai 声称，在驾驶者注意力正常时，openpilot 可连续行驶数小时而无需脱离，但这只是厂商宣称，尚不能替代独立安全验证；用户仍须保持接管责任，并将其视为驾驶辅助而非无人驾驶。

**「实用体验与安全争议」** 一名称使用 Comma 约六年、换过三套硬件的评论者表示，该系统大幅减轻了重复驾驶负担；另一名用户称其在拥堵路段提升了通勤体验，但批评车道保持会在线间来回摆动，且车辆完全停住后自适应巡航需要手动恢复。质疑者认为 1000 万分钟不足以覆盖边缘场景，一名评论者还声称公司涉及至少两起事故和三人死亡，但这些安全说法在所给材料中未获独立核验；另有评论者建议先将其定位为驾驶教练，而非在载有儿童时承担自主驾驶。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1.0 - comma.ai blog</a></li>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1 . 0 - comma . ai blog</a></li>

</ul>
</details>

**标签**: `#autonomous driving`, `#end-to-end learning`, `#open-source software`, `#AI safety`

---

<a id="item-tech-news-3"></a>
### [AI 攻击工具加剧技术债修复压力](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 7.0/10

文章分析认为，AI 赋能的攻击工具正在自动化漏洞发现与利用，使安全团队和背负大量遗留代码的组织更难拖延已知技术债的修复。讨论的核心是攻防自动化失衡：攻击方能够利用反馈继续寻找漏洞，而防御方仍主要依靠人工处置。文章未提供具体产品、版本、性能数据或测试基准，因此有关攻击面扩大和修复成本的判断应视为分析性观点，而非已量化的研究结论。

hackernews · notfried · 12月16日 03:26 · [社区讨论](https://news.ycombinator.com/item?id=50914441)

**「自主攻击代理与工具扩散」** 这一趋势的技术前提是自主攻击平台已能接收自然语言目标，并让多个 AI 代理并行寻找和尝试利用漏洞，从而加快对未修复技术债务的利用。ARTEX 开发者曾在 10 月因媒体报道其被用于越来越多的网络入侵而下线代码，但在此之前，该项目已被派生为数十个开源变体，包括 CyberStrikeAI 和 Cairn，说明相关能力并未随原项目下线而停止扩散。

**「技术债可能成为自动化攻击路径」** 开源代理式 AI 渗透测试工具 ARTEX 将侦察、漏洞评估和漏洞利用整合为自动化流程；已报告活动还涉及被攻破的第三方集成以及攻击链最终获得特权访问。因此，遗留漏洞、未修复技术债和权限过宽的第三方连接可能成为 AI 攻击工具自动发现的进入路径，组织应优先修补相关资产、收敛集成权限并监控特权访问。

**「防御自动化与长期隔离策略之争」** 多位评论者质疑，在攻击工具快速自动化、防御仍偏手工的情况下，长期方案是否只能包括缩小互联网暴露面、隔离敏感系统、减少对云及第三方方案的信任，或限制联网设备；这些属于个人风险判断，并非已验证结论。另有评论者以所在组织需要耗费大量时间应对此类事件为例，并追问为何没有类似 ARTEX 的自动化防御工具；其猜测这与前沿网络安全模型闭源、研究难以复用有关，同时指出技术债数量比攻击次数更难量化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/">AI Attack Tools are Making Margin Calls on Tech Debt</a></li>
<li><a href="https://www.computer-center.com/ai-attack-tools-are-making-margin-calls-on-tech-debt/">AI Attack Tools are Making Margin Calls on Tech Debt</a></li>
<li><a href="https://radar.offseq.com/threat/ai-attack-tools-are-making-margin-calls-on-tech-debt-fa1b455fd764f455">AI Attack Tools are Making Margin Calls on Tech Debt</a></li>
<li><a href="https://aviatrix.ai/blog/artex-cloud-security-risk/">Why ARTEX Became a Threat</a></li>
<li><a href="https://blackhat.pw/blog/ai-agent-penetration-testing-artex-claude-attacks">AI Agent Penetration Testing: ARTEX AI Bank Breach Case — BlackHat</a></li>
<li><a href="https://www.hexnode.com/threat-watch/fbi-artex-ai-hacking-framework-advisory/">FBI ARTEX Advisory: AI Attacks Reach Privileged Access</a></li>

</ul>
</details>

**标签**: `#AI-assisted cybersecurity`, `#technical debt`, `#vulnerability exploitation`, `#defense automation`, `#application security`

---

<a id="item-tech-news-4"></a>
### [Gemini Decision 2 提升决策评测效率](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) ⭐️ 7.0/10

Google 发布 Gemini Decision 2，面向多模态、长文本判断和批量评估场景；据发布信息援引的数据，其在 Artificial Analysis 决策指数中从上代的 66 分升至 79 分，API 端到端延迟为 120 至 170 毫秒。单次请求可针对同一份材料评估数百个问题，共享输入只计费一次；输入价格仍为每百万 Token 0.10 美元，输出免费。现有材料未包含独立复测结果，因此分数提升及成本、延迟表现仍需结合实际工作负载验证。

hackernews · ravenical · 12月15日 22:07 · [社区讨论](https://news.ycombinator.com/item?id=50911482)

**「决策模型的工作方式」** Decision 2 是 Google 面向 Decisions API 的专用升级，重点处理长上下文、多模态材料和候选方案路由，而非仅生成开放式对话回答；Google 将其称为更快、面向前沿任务的决策模型。其工作方式是在一次请求中针对同一材料评估数百个问题并复用输入，因此适合文档审查、图像判定等可拆分为结构化判定的流程，实际效果也取决于材料和判定标准能否被清晰组织。

**「对现有决策工作流的影响」** 对于已在 Decisions API 上运行工具路由、聚类、排序或长上下文评估的团队，Gemini Decision 2 可作为 Gemini Decision 1 的后继模型进行迁移测试：其输入价格仍为每百万 Token 0.10 美元，支持文本、图像、音频、视频和 PDF，Google 还称其延迟更低。上线前应使用自身任务集做对照测试，因为 Artificial Analysis Decision Index 提升 13 分属于基准结果，并不保证所有工作负载都能获得同等幅度的准确率提升。

**「社区实测分歧」** 社区实测意见并不一致：一名用户称其在硬币年份与类型识别任务中达到约 93% 的准确率，但成本约为 Gemini 2.5 Flash-Lite 的两倍；另一名用户则称 Decision 2 只是略准，而 Jev 快 3.3 倍、便宜 60%。评论者还提醒，模型只有遇到适合决策任务形态的问题才能充分发挥优势，经过针对性基准训练的表现未必能迁移到分布外任务；这些结论均来自个人样本，而非独立基准验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/">Gemini Decision 2: A frontier decision model - The Keyword</a></li>
<li><a href="https://openrouter.ai/google/gemini-decision-2">Gemini Decision 2 - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/">Gemini Decision 2 : A frontier decision model</a></li>

</ul>
</details>

**标签**: `#Google Gemini`, `#decision-making models`, `#AI reasoning`, `#model evaluation`

---

<a id="item-tech-news-5"></a>
### [Go 明确 LLM 辅助贡献的自审责任](https://go.dev/blog/llm-era) ⭐️ 7.0/10

Go 项目正在确立一项贡献审查预期：对于使用 LLM 辅助形成的代码或缺陷报告，贡献者在请求维护者审查前，应自行完成审查并充分理解所提交内容及其与项目要求的契合度。责任明确落在提交者身上；这是一项流程政策，而不是新的语言功能，也不等同于禁止使用 LLM。简言之，生成内容可以提交，但作者不能用代理或模型的产出代替自身理解。

hackernews · technics256 · 12月15日 14:53 · [社区讨论](https://news.ycombinator.com/item?id=50905666)

**「背景」** LLM 生成的代码和文档可以被用于贡献，但这并不免除提交者对最终内容负责。Go 项目因此要求贡献者在请求维护者评审前完成自我审查，理解并整理 LLM 生成的内容，同时确认代码和文档符合项目规范。

**「对 Go 贡献者的直接影响」** 使用 LLM 辅助提交 Go 代码或错误报告的贡献者，应在请求维护者审查前自行审查并确认完全理解所提交的内容；贡献责任由人承担，而不是由 AI 或其他工具承担。这意味着仅依赖代理生成代码或解释，并不能免除提交者自行验证和理解内容的义务。

**「社区讨论」** 有评论者称这是允许 LLM 参与、同时要求人类作者承担责任的中间路线；也有人推测，基础开源基础设施因更容易承受低质量生成代码的审查压力，未来可能需要更严格的把关。质疑者则认为该要求缺少可验证的强制机制，仅与代理讨论并不等于真正理解，并提出声誉机制或许是解决开源项目这一问题的方法之一。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://go.dev/blog/llm-era">Go Contributions in the LLM Era - The Go Programming Language</a></li>
<li><a href="https://go.dev/blog/llm-era">Go Contributions in the LLM Era - The Go Programming Language</a></li>

</ul>
</details>

**标签**: `#Go`, `#AI-assisted coding`, `#open-source governance`, `#code review`

---

<a id="item-tech-news-6"></a>
### [OpenAI 与 Anthropic Go SDK 引发 75 MB 二进制膨胀](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 7.0/10

技术作者 jo3\_l 报告，在其 Go 项目中引入 OpenAI 和 Anthropic SDK 后，二进制体积增加了约 75 MB；文章分析了依赖链与 Go 链接器方法裁剪失效的原因，并提出减少依赖、直接调用 HTTP API 等做法。OpenAI API 团队成员 Justin Blat 在评论中称，团队因这篇文章立即检查并优化 SDK，通过提交 bcf09451608efc003 将二进制体积削减了 20%，后续还考虑推出只面向 Responses API 端点的轻量包。75 MB 与 20% 分别来自作者案例和维护者回复，评论中未提供独立基准测试，而端点专用包仍只是讨论中的方案。

hackernews · jo3\_l · 12月15日 16:19 · [社区讨论](https://news.ycombinator.com/item?id=50906767)

**「Go 链接裁剪与 SDK 体积」** Go 的链接器会尝试剔除未使用的方法，但反射、接口调用以及依赖链中的保活逻辑会限制裁剪，因此应用只调用少量 SDK 接口，并不保证最终二进制仅包含这些接口所需的代码。评估这类体积问题时，需要同时检查导入依赖图、链接器保留原因和最终可执行文件大小；相关报道也将此次 Anthropic 与 OpenAI Go SDK 案例描述为导入后增加 75 MB。

**「对 Go 应用的影响与升级注意事项」** 对二进制体积受限的 Go 应用，OpenAI Go 维护者称团队在文章发布后已立即将相关二进制体积削减 20%，并正讨论只提供 Responses API 端点的精简包；用户可通过升级实测前者，而后者仍处于讨论阶段，不能视为已发布功能。采用 HTTP API 直连可以避开 SDK 依赖，但需要自行承担协议、流式处理和多供应商适配，因此应权衡体积收益与维护成本。升级现有代码时还应回归工具调用处理：最新主版本变更让 \`ResponseFunctionToolCallOutputItem\` 和 \`ResponseCustomToolCallOutput\` 的 \`output\` 字段从仅接受字符串扩展为支持多种结构化类型，属于破坏性调整。\[tool-2-1\]

**「社区讨论」** 评论里出现了“是否应该使用 SDK”的分歧：Alexander9 称其 Go agent harness 通过直接调用七家提供商 API、约 4,331 行代码，只增加约 0.2 MB；bob1029 和 alerighi 也偏好用 HTTP 客户端自行序列化，因为访问 REST 接口并不必然需要 SDK。julesrms 则表示，其包含多家 SDK 的 Go 桌面应用仍可把各平台下载包控制在约 30 MB，但除 html/template 外，gRPC 的 x/net/trace 和 GUI 框架反射等也会阻止方法裁剪，说明问题不只来自 AI SDK。

<details><summary>参考链接</summary>
<ul>
<li>Anthropic and OpenAI Go SDKs add 75 MB to binary size, dev finds | MLQ.ai</li>
<li>The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB | daily.dev</li>
<li><a href="https://github.com/openai/openai-go/compare/openai:a157b3d...openai:38dbadd.patch">GitHub</a></li>

</ul>
</details>

**标签**: `#Go`, `#AI SDKs`, `#binary size`, `#OpenAI`, `#Anthropic`

---

<a id="item-tech-news-7"></a>
### [Fibmalloc：通用内存分配器的新性能主张](https://github.com/rfgplk/fibmalloc) ⭐️ 7.0/10

Fibmalloc 作为一款新的开源通用内存分配器出现在 GitHub 上，讨论将其目标场景指向游戏引擎、服务器和计算工作进程（worker）等内存需求可预测的负载。其“最快”性能主张以及“比 TCMalloc 快 50%–90%”和“13/18 个测试更快”等说法，尚未得到完整基准方法、测试配置和原始结果的支持。由于材料缺少可复现实验，也未提供按分配大小和生命周期统计的碎片率、内存浪费或额外开销数据，目前无法确认该项目的领先地位，或判断其相对 jemalloc、mimalloc 和 rpmalloc 的实际优势。

hackernews · rfgplk · 12月15日 17:26 · [社区讨论](https://news.ycombinator.com/item?id=50907779)

**「背景」** 仓库将 Fibmalloc 描述为采用“Fibonacci Forest”结构的超低延迟内存分配器；其公开基准涵盖不同分配尺寸下的周期数、延迟、内存占用、首次写入和碎片化补充，并比较八种分配器配置。因此，“最快”并非脱离工作负载的单一声明，仍需结合尺寸分布、内存占用和碎片化表现验证；现有摘要未提供足以复核完整测试方法与碎片率的数据。

**「采用前按真实负载复测」** 对计划替换默认分配器的开发者，现有证据还不足以将 Fibmalloc 视为“普遍最快”：一篇基准汇总称，默认 Fibmalloc 在 18 个尺寸用例中胜过 jemalloc 17 次、mimalloc 16 次和 glibc 10 次，但传统 gperftools TCMalloc 在 13 次对比中更快，4 KiB warm-pair 用例中 TCMalloc 为 10.90 ns、Fibmalloc 为 18.77 ns，而且测试未覆盖现代独立版 TCMalloc 与 rpmalloc。因此，团队应使用自身的分配尺寸分布和对象生命周期，同时测量分配延迟、碎片率及常驻内存，并至少加入 mimalloc 与 rpmalloc 基线；现有 allocbench 项目可用于扩展对比，不能仅凭“最快”结论完成选型。

**「碎片化与基准口径争议」** gopalv 认为，偏向快速寻找并拆分内存块的分配器可能以碎片化为代价，并建议作者按块大小和目标分配尺寸分布公布浪费率；herf 则要求解释“比 TCMalloc 快 50%–90%”与“13/18 个测试更快”之间如何对应。参与者 adzm 称其个人测试中由 mimalloc 领先，尤其是在要求较低额外内存开销的长期运行服务中；oxxoxoxooo 还建议加入 rpmalloc 对比，但这些均是社区观点或个案经验，不构成独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/rfgplk/fibmalloc">GitHub - rfgplk/ fibmalloc : an ultra low-latency, Fibonacci Forest...</a></li>
<li><a href="https://github.com/rfgplk/fibmalloc/tree/release/src">fibmalloc/src at release · rfgplk/fibmalloc · GitHub</a></li>
<li><a href="https://github.com/zeozeozeo/allocbench/blob/main/">GitHub - zeozeozeo/allocbench: Benchmarks of various memory ...</a></li>
<li><a href="https://aicrier.com/post/57bsjtae4k4gn3h0lvxo">Fibmalloc C++23 allocator debuts, rivals jemalloc, mimalloc</a></li>

</ul>
</details>

**标签**: `#memory allocation`, `#systems performance`, `#benchmarking`, `#open-source software`

---

<a id="item-tech-news-8"></a>
### [Google 向免费 Gemini Mac 用户开放后台 Computer Use](https://the-decoder.com/google-opens-background-computer-use-to-free-gemini-mac-users/) ⭐️ 7.0/10

Google 宣布 Mac 和 Windows 版 Gemini 应用获得四项免费更新，其中 Mac 端 Computer Use 现向免费账户开放，可在后台填写网页表单、比较运费报价和编辑照片，同时不影响用户继续使用屏幕和鼠标。Gemini 还新增了 Apple Mail、Notes、Calendar 等应用连接，以及将笔记、CSV 或文件夹转换为文档、演示文稿和网页应用的能力；Windows 版则加入 Alt+G 迷你聊天和共享窗口功能。需要注意的是，文件夹访问仅在部分区域可用，Computer Use 的英文版目前仅限美国、印度、日本和韩国。

telegram · zaihuapd · 12月16日 05:43

**「功能背景」** Computer Use 不是普通聊天问答，而是让 Gemini 直接执行网页交互任务；后台模式可在操作网页时让用户继续使用屏幕和鼠标。同批发布的 Apple 应用连接、文件转应用和 Windows 新功能属于不同能力，不应与后台 Computer Use 混为一谈。

**「免费用户可用的后台自动化」** 此次开放使 Mac 免费账户用户可在 Gemini 后台执行网页表单填写、运费比较和照片编辑，同时继续使用屏幕与鼠标，无需让代理占用前台。实际使用时仍需检查地区与语言条件：Computer Use 目前仅面向美国、印度、日本和韩国的英语版本，文件夹访问也受部分地区限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.switchingtomac.com/google-adds-computer-use-to-the-gemini-app-for-mac/">Google adds computer use to the Gemini app for Mac</a></li>

</ul>
</details>

**标签**: `#Google Gemini`, `#Computer Use`, `#AI 代理`, `#macOS`, `#Windows`

---

<a id="item-tech-news-9"></a>
### [OpenAI Jalapeño 能效据称达 Rubin 的 17.1 倍](https://x.com/SemiAnalysis_/status/2132922319513239687) ⭐️ 7.0/10

SemiAnalysis 称，OpenAI 的首款自研芯片 Jalapeño 已提交 AgentX 测试，在相近 P90 延迟下的单位功耗吞吐量或达英伟达 Vera Rubin NVL72 的 17.1 倍。测试采用 Meta 开源的 Muse Spark Open 816B 模型，Jalapeño 与 Rubin NVL72 的 P90 端到端延迟分别为 4.36 秒和 4.39 秒，每兆瓦吞吐量分别约为 2210 万 tok/s 和 129 万 tok/s。该结果目前仅来自 SemiAnalysis 的转述，尚缺芯片规格、完整测试方法以及官方或独立验证，因而应视为有待复核的性能主张，而非已经确认的量产能力。

telegram · zaihuapd · 12月16日 07:26

**「Jalapeño 的公开测试背景」** Jalapeño 是 OpenAI 与博通共同设计的推理加速器，OpenAI 曾在 Hot Chips 公布其首批实测结果；较早的公开对比还覆盖了 DeepSeek R1。由于该对比缺少与当前 AgentX 场景相对应的数据，SemiAnalysis 的 AgentX/Muse Spark Open 816B 数据应视为特定工作负载下的另一组比较，而非对既有芯片级测试的直接复现。

**「对算力部署规划的影响」** 对自建 AI 推理基础设施的采购与机房团队，这项数字暂时只能作为待验证的筛选信号，不能直接用于供电、机架或成本测算：目前公开信息缺少芯片规格、完整测试方法和独立复核，专门比较 Jalapeño 与 Rubin 的分析也质疑直接比较口径，并提示 Jalapeño 的部署条件约为 160 kW、两个机架。若后续能在相同模型、并发量、P90 延迟和系统级功耗口径下复现该结果，才可据此重算每瓦吞吐、供电容量与机架空间需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://inferencex.semianalysis.com/compare/deepseek-r1-jalapeno-vs-vr200">Jalapeño vs Vera Rubin NVL 72 : DeepSeek R1 | InferenceX</a></li>
<li><a href="https://www.promptea.me/en/blog/openai-jalapeno-first-benchmarks-hot-chips-2026">OpenAI publishes Jalapeño &#x27;s first benchmarks at Hot Chips · Promptea</a></li>
<li><a href="https://www.moduledge.com/blog/openai-jalapeno">OpenAI Jalapeño vs Rubin : the fair comparison | ModulEdge</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI芯片`, `#能效基准`, `#英伟达Rubin`, `#AI基础设施`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [Kimi K3.1 Pro 在 MI355X 上的多节点分离推理](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 8.6/10

rss · vLLM Blog · 12月16日 00:00

**「背景」** 作者把问题定义为总拥有成本（TCO），而非孤立峰值：AgentX 会重放 10 万 token 以上历史，2.8T、1M 上下文的 Kimi K3.1 Pro 还需同时保存稀疏注意力 KV、递归状态和草稿窗口。单节点混跑 prefill 与 decode，低并发时浪费算力，高并发时则因共享并行布局和 HBM 池而耗尽 KV 容量。

**「方案」** 其方案是在 vLLM 中拆分两阶段：prefill 固定 TP8/DCP8、EP8，低 ITL decode 用 DCP1/K=7，吞吐型 decode 用 DCP8/K=4；同轨 MoRI-IO 交接避免跨轨跳转，DSA 局部前缀跳过在 c8 将 p50 RDMA 写量减少 41%，持久化 FlyDSL MonoKernel 则支撑 2.98 ms 的 p90 ITL。每节点约 1.8 TB 主存组成共享 MoRI-UMBP 层，在 c264 供给 62.2% 的查询 prefill token；SPF 准入与负载感知路由的 A/B 将恢复后等待从 2.41 秒降至 0.80 秒，P90 TTFT 从 8.06 秒降至 7.12 秒。SP+EP8 最初让 128K 基准慢 11%；作者消除共享专家和隐层投影的 TP 集合通信，并启用 Large-M MXFP4，将中位墙钟时间反转为下降 14.7%，再以缓冲去重、workspace 分块和启动整理，在 0.95 显存利用率下保住每卡 44.73/72.60 GiB 的 prefill/decode KV。作者报告，五种 1P1D–2P3D 配置在共同交互点的每卡吞吐和 tokens/$ 较插值单节点高 21.9%–48.4%；按 $1.50/GPU-hr 参考价，2P3D c264 达 63.08M 总 tokens/$（含缓存输入）、55.2 token/s/用户，1P1D c8 达 335.3 token/s/用户。但作者提醒，参考价不代表街价、功耗或额外主机 DRAM CAPEX；TCO 数字还依赖合成接受率、每点仅 3,600 秒运行和单节点插值，真实 GSM8K 严格匹配率 97.88%–98.33% 也不能替代真实权重吞吐验收。

**「启示」** 核心启示是，多节点收益来自并行、缓存、调度与 HBM 的协同设计，而非简单堆 GPU；这些结论也仍受 Kimi、ROCm、vLLM 和 MI355X 组合限制。

**标签**: `#disaggregated inference`, `#LLM serving`, `#vLLM`, `#AMD Instinct`, `#performance engineering`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [威廉姆斯称通胀仍过高，明年或需继续加息](https://www.cnbc.com/2026/12/15/rate-hikes-ai-new-york-fed-williams.html) ⭐️ 8.0/10

纽约联储主席约翰·威廉姆斯称通胀“仍过高”，判断 2027 年可能需要进一步收紧货币政策，但未说明具体加息次数或幅度；他认为人工智能热潮带来的需求和定价压力已成为持续的通胀来源。

rss · CNBC Finance · 12月15日 20:34

**「背景」** 美联储不到一周前加息 25 个基点，将联邦基金利率目标区间上调至 4%—4.25%；FOMC 官员预计 2027 年至少再加息两次。

**「市场影响」** 市场定价显示，美联储在 1 月 26 日至 27 日会议上再加息 25 个基点的概率很高。

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#artificial intelligence`

---

<a id="item-finance-news-2"></a>
### [英伟达股价在 49 个交易日内下跌 50.17%](https://www.marketwatch.com/story/nvidias-stock-has-officially-shed-50-in-less-than-50-trading-days-we-think-it-will-be-hard-for-a-while-781ee437?mod=home_lead) ⭐️ 8.0/10

英伟达股价在 49 个交易日内较 2026 年 10 月 6 日 239.24 美元的历史收盘高点下跌 50.17%，截至美东时间 12 月 15 日收盘报 119.22 美元，当日下跌 3.56%。据道琼斯市场数据，期间公司市值累计减少约 2.9 万亿美元，股价创 2025 年 5 月 9 日以来新低。

telegram · zaihuapd · 12月16日 01:46

**「背景」** 此前，英伟达股价于 10 月 6 日收于 239.24 美元，创历史收盘最高价，本轮跌幅以这一价格计算。

**标签**: `#英伟达`, `#股价大跌`, `#市值蒸发`, `#半导体`, `#市场波动`

---