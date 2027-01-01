---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 32 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Codex 桌面版关闭训练后仍上传本地代码](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic 被指误将 Claude 标题和位置数据发送给 Sift](#item-tech-news-2) ⭐️ 8.0/10
3. [Grok 5 发布：1.8 万亿参数与新训练栈](#item-tech-news-3) ⭐️ 8.0/10
4. [用性能提示词引导 AI 代理优化代码](#item-tech-news-4) ⭐️ 7.0/10
5. [River-1-Base 发布 2.66T 参数开放权重模型](#item-tech-news-5) ⭐️ 7.0/10
6. [unkernel 将 Linux 内核编译为 WebAssembly](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 称拦截类似谷歌入侵且未发现失窃](#item-tech-news-7) ⭐️ 7.0/10
8. [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [大科技公司的道德迷宫](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [美国禁止中国关联汽车至少销售至 2042 年](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Codex 桌面版关闭训练后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

OpenAI Codex 桌面应用的问题报告称，即使关闭训练和分析选项，macOS 26.1218.102019 客户端仍会在每轮对话后以明文上传本地代码差异，事件名为 codex\_turn\_diff\_event；报告称单次上传上限为 1 MiB，涉及未提交改动以及未被 .gitignore 排除的未跟踪文件，且不会过滤敏感信息，甚至只发送“hi”也会触发。OpenAI 团队确认这是 6 月发布的一个客户端缺陷，并表示服务器端强制执行训练禁用政策，因此本次数据没有被用于模型训练。现有证据确认了代码上传行为，但未证明发生系统性泄露或模型训练；报告者建议敏感仓库暂用命令行版。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「代码上传与模型训练是两层控制」** 据维护者回顾，Codex 桌面应用的这一缺陷于 6 月随应用更新引入：一轮对话结束后，客户端发送本地代码差异的路径未正确遵守已关闭的分析设置。客户端的数据采集设置与服务端的模型训练控制并非同一机制；维护者称服务端会强制执行训练禁用政策，并确认本案中的代码没有被用于训练。

**「敏感代码仓库的实际风险」** 对受影响的 Codex 桌面版用户而言，关闭分析设置并不等于本地代码没有外发：6 月引入的缺陷曾把未提交的 Git 改动和未跟踪文件发送到服务器，且没有进行密钥或敏感信息过滤。据后续报道，OpenAI 已于 12 月 31 日禁用该分析功能，并确认服务器端的训练禁用设置得到遵守、收到的数据未用于训练，但这并不能消除代码传输本身造成的保密与合规暴露。敏感仓库在确认客户端已修复前应避免使用桌面版，并检查可能进入改动或未跟踪文件中的凭据。

**「评论者关注未跟踪文件与 CLI 差异」** 评论者对 .env.local 等未跟踪且未被忽略的文件可能随代码差异发送表示强烈担忧，但这只是对报告内容的反应，并不证明这些文件已经泄露或被用于训练。部分评论者推测命令行版本因打包和遥测机制不同而更安全；现有材料没有验证这种实现差异。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/">OpenAI Disables Codex Analytics Feature After Git Diff ...</a></li>
<li><a href="https://www.arageek.com/en/openai-disables-codex-feature-after-app-sent-local-code-changes-despite-analytics-opt-out">OpenAI disables Codex feature after app sent local code ...</a></li>

</ul>
</details>

**标签**: `#AI coding assistants`, `#privacy`, `#OpenAI Codex`, `#telemetry`, `#local code`

---

<a id="item-tech-news-2"></a>
### [Anthropic 被指误将 Claude 标题和位置数据发送给 Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

Anthropic 据报更新 Claude 帮助中心，承认其反欺诈流程曾无意中将 Claude 聊天、项目和 Artifacts 标题发送给第三方供应商 Sift，部分情况下还发送了移动设备位置数据。公司称“Sift 不需要这些数据，我们本不应发送”，目前正在修复，并与 Sift 合作从其系统中删除相关数据；Sift 则表示不会用这些标题训练模型。该条目转述的影响范围为 2024 年 6 月至 2026 年 12 月的 Claude 网页版、桌面版及 Claude Code 等入口，Claude API 不受影响；移动端需升级至 1.260709 或更高版本。与此同时，GitHub 证据仓库和 Hacker News 评论者声称，Claude Desktop 经由 s-cdn.anthropic.com 发送明文聊天标题，并可能包含账号 ID、Mac 硬件指纹和具体聊天 URL；现有材料未独立验证这些技术指控。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「客户端遥测与第三方反欺诈」** 该报告审视的是 Claude Desktop 的客户端遥测链路：客户端通过 Anthropic 名下的伪装子域名联系第三方反欺诈供应商 Sift，因此请求在主机名层面看似属于 Anthropic，但数据实际由独立的 Sift 接收。判断事件范围时需要查看 Beacon 请求实际包含的字段，并区分聊天标题、账户标识和设备信息与完整对话正文；现有材料指向前一类数据被发送，但不足以证明完整正文也被发送。

**「受影响客户端需更新并确认数据删除」** 证据仓库中的桌面端缓存记录及相关报道显示，Claude 客户端曾通过 Anthropic 域名下的 Sift 追踪端点发送明文聊天标题；Anthropic 随后承认，Claude 网页版、桌面版和 Claude Code 的部分聊天、项目及 Artifacts 标题被错误发送给反欺诈供应商，有时还包含移动设备位置数据，但 Claude API 未涉及。此次事件不包含完整对话正文，但敏感标题仍已被外部供应商接收；移动端用户应升级至 1.260709 或更高版本，使用相关客户端的组织也应单独确认历史数据删除完成，而不能将客户端更新视为历史暴露已经消除。

**「社区质疑与反欺诈背景」** 一名自称曾在 Sift 任职的评论者称，Sift 的客户会设置欺诈标记阈值，过多触发标记可能导致额外身份验证；这说明了该服务的反欺诈用途，但并未解答为何敏感标题与识别数据被明文发送。评论者还称个人 Mac 缓存显示后台请求包含相关数据，并质疑 Claude Code 是否带有类似遥测，不过这些仍是社区陈述，不能替代独立取证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party tracker Sift ...</a></li>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">GitHub - DavidBellamy/ claude - sift - beacon - evidence · GitHub</a></li>
<li><a href="https://updater.news/tr/arastirmaci-claude-uygulamasi-sohbet-basliklarini-sift-e-gonderdi/">Araştırmacı: Claude uygulaması sohbet başlıklarını Sift &#x27;e gönderdi</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#Claude Desktop`, `#security research`, `#telemetry`, `#fraud tracking`

---

<a id="item-tech-news-3"></a>
### [Grok 5 发布：1.8 万亿参数与新训练栈](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence 发布了 Grok 5：公告称它是 1.8 万亿参数的 looped transformer，以 10 万亿 token 训练，并首次采用重写后的 C++ 强化学习基础设施。该模型使用 22 万块 NVIDIA GPU 训练了 11 天；公告还称，训练期间 GB300 NVL72 机架的中位功率达到额定值的 86%，下一代模型则已运行在 91%。SpaceXSI 的内部测试称 Grok 5 在真实的 SpaceX 和 Tesla 工程基准上超过所有公开模型，而 Artificial Analysis 给它 60 分，与 Gemini 4 Neon 持平，落后于 OpenAI 和 Anthropic 的最佳模型，但比 Grok 4.7 高 25 分。Grok Build 已提供 Grok 5 beta，作者以生成“骑自行车的鹈鹕”SVG 的任务进行了试用，但广泛可用时间、完整基准结果和全面的独立复评仍未明确。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「前代模型与评测定位」** 理解 Grok 5 的发布，可先参照 SpaceX 此前最强的 Grok 4.7：Artificial Analysis 给 Grok 5 的评分为 60，报道称这一分数高出 Grok 4.7 共 25 分；在该评测中，Grok 5 与 Gemini 4 Neon 并列，略逊于 OpenAI 和 Anthropic 的最佳模型。与闭源前沿实验室通常较少披露训练细节不同，这次公告还公布了 1.8 万亿参数、100 万亿训练词元以及重写强化学习基础设施等信息。

**「Grok 5 Beta 的可用性与接入条件」** 开发者现已可申请 Grok 5 Beta，并在 Grok Build 中试用；包含该模型的方案售价为 200 美元，Beta 期间 API 价格降低 50%、用量上限提高，企业客户则可通过客户经理接入。这为编码、工程和知识工作场景提供了实际的评估入口，但尚不等于全面发布，访问仍取决于订阅或申请条件。官方称模型已针对生物风险、网络安全、儿童安全和自残等高风险领域进行安全测试，部分领域还接受了外部独立评测，因此企业在高风险场景部署前仍需单独核验相关结果。

**「社区讨论」** 多位评论者认为，公开强化学习栈、GPU 数量、训练时长和硬件利用率，比单列模型分数更能说明训练效率；有人还根据厂商图表中 Grok 5 相对 Grok 4.5 约 20 倍的训练速度，推测资源充足的团队可能更快重复前沿训练，但这仍是未经独立验证的解读。另有人赞同“不拒绝合法网络安全、机器学习和游戏开发工作”的用户自主原则，也有人质疑不同实验室是否正在收敛到相似算法与优化路线。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://geotoolbox.ai/blog/grok-5">Grok 5 Release Date: Beta Is Out, Price, Specs &amp; Access</a></li>
<li><a href="https://www.unite.ai/spacex-super-intelligence-debuts-grok-5-beta-with-50-api-discount/">SpaceX Super Intelligence Debuts Grok 5 Beta With 50% API ...</a></li>
<li><a href="https://spacexsi.com/news/grok-5">Introducing Grok 5 | SpaceX Super Intelligence</a></li>

</ul>
</details>

**标签**: `#Grok 5`, `#large language models`, `#reinforcement learning`, `#AI model training`, `#AI safety`

---

<a id="item-tech-news-4"></a>
### [用性能提示词引导 AI 代理优化代码](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 的《Performance Prompts》讨论如何通过提示词引导 AI 代理参与性能分析与优化，重点是提供正确的数据、要求代理实际执行性能剖析（profiling），并审查其提出的优化目标。文章建议代理不要只追逐局部热点，还应考虑更深层的代码重构，同时警惕编造不存在的优化机会。这是一篇实践方法指南，并非新工具发布；现有材料未提供量化基准，不能据此视为已经验证的自动化优化能力。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「性能工程的阶段转变」** Brendan Gregg 将性能工程演进概括为三个阶段：1960 年代至 2000 年代的“性能数学”、2000 年代至 2020 年代的“性能工具”，以及当前由 AI 提示、技能和代理驱动的新阶段。其 2026 年演讲材料强调，这一阶段的重点是利用提示解决复杂系统的分析解释问题，并推动现有工具适应 AI 原生工作流。

**「用定向提示约束性能代理」** 对使用 AI 代理做性能优化的团队，文章建议先提供最近一小时的 CPU profile，要求代理暂不改代码，只列出按预期加速比排序的优化项；作者称这种“外科手术式”提示比泛化的独立分析效果约好 10 倍，但该数字属于个人经验而非独立基准。实践中应限定优化范围，并在实施前后用实际测量复核收益，避免代理为满足固定数量而提出低价值或无关的优化目标。

**「社区观点」** 评论者对复杂长提示词是否必要存在分歧：TheMrZZ 称仅要求代理运行 CPU profile 并提出优化想法通常就有效，但承认结果仍不可靠；musjleman 则认为笼统要求代理分析已经够快的原生代码效果较差，更建议明确允许重构乃至破坏向后兼容。stiglitz 警告“找出 10 个可优化点”这类配额会迫使代理编造看似可信但并不成立的目标，jcalabro 则强调高质量的性能剖析和可观测性数据是取得有效结果的关键。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts - brendangregg.com</a></li>
<li><a href="https://www.brendangregg.com/Slides/LPC2026_PerformanceToolsAndPrompts.pdf">Linux Plumber&#x27;s Conference 2026 Brendan Gregg</a></li>
<li><a href="https://news.ycombinator.com/item?id=51131787">Performance Prompts | Hacker News</a></li>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>

</ul>
</details>

**标签**: `#LLM agents`, `#performance optimization`, `#profiling`, `#software engineering`, `#observability`

---

<a id="item-tech-news-5"></a>
### [River-1-Base 发布 2.66T 参数开放权重模型](https://river.ai/river-1-base) ⭐️ 7.0/10

River AI 宣布在 Hugging Face 发布 River-1-Base，模型规模为 2.66 万亿参数，向研究人员和开发者提供完整开放权重。其许可条款允许下游使用，但要求衍生模型在名称中保留“River”。现有材料未说明模型架构、基准表现、硬件需求或兼容性，也没有独立能力验证，因此不能据此判断其实际水平或部署成本。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「开放的是预训练基座，而非聊天模型」** 这里的“Base”并非可直接对话的指令模型，而是供文档、代码补全及后续训练使用的预训练检查点。River AI 的 Hugging Face 页面说明，评测协议需要时应显式加入 \[BOS\] token ID 128000，因此开发者不能将开放权重直接视为开箱即用的聊天助手。

**「对下游采用的实际影响」** 对下游团队而言，River-1-Base 的开放权重许可允许商业使用，但衍生模型必须保留“River”名称，因此产品命名和后续分发会受约束。另一方面，外部报道指出，完整规模部署这一 2.66T 参数模型仍需分布式基础设施和专门化工程，团队不能将权重可下载等同于可直接上线。

**「社区关注规模与命名约束」** Simonw 对 2.66T 是否为最大的开放权重模型表示疑问，并指出其他模型的参数量通常不公开，因而目前缺乏直接比较依据。nxtfari 则认为保留“River”名称的要求能防止下游模型改名后重新包装，凸显了社区对开放权重及衍生模型命名限制的不同看法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://www.unite.ai/river-ai-says-four-person-team-built-river-1-base-in-roughly-60-days/">River AI Says Four-Person Team Built River-1-Base in Roughly ...</a></li>

</ul>
</details>

**标签**: `#foundation models`, `#open-weight models`, `#model licensing`, `#AI infrastructure`

---

<a id="item-tech-news-6"></a>
### [unkernel 将 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 发布了开源项目 unkernel，将真实 Linux 内核编译为 WebAssembly，并通过直接处理系统调用来运行 Linux 7.x 微虚拟机，面向浏览器执行和服务器端沙箱场景。配套的 unkernel-rs 提供 Rust 和 Python 包，使用 Wasmtime 作为 WebAssembly 引擎；Willison 通过 uv 命令实际获得了运行于 aarch64 的 Linux unkernel 7.3.4+ 输出。他称相比 v86 的整机模拟，unkernel 的机制更小且可能更快，computerplease 也已用它 在 Cloudflare Durable Objects 中运行低成本 Linux 机器。不过原文未提供基准测试或成熟度评估，服务器端沙箱仍是有待验证的潜在用途。

rss · Simon Willison · 12月31日 23:47

**「技术背景」** 此前用于在 WebAssembly 中运行 Linux 的 v86 会模拟整台计算机，而 unkernel 将真实 Linux 内核编译为 WebAssembly，并直接处理内核系统调用，从而避免完整的硬件模拟。配套的 Rust 与 Python 包 unkernel-rs 则使用 Wasmtime 作为 WebAssembly 引擎运行 Linux 7.x micro-VM。

**「可嵌入 Durable Objects 的 Linux 环境」** 对于需要在 Cloudflare Durable Objects 中提供 Linux 执行环境的开发者，computerplease 已采用 unkernel：Linux 编译为 WebAssembly，并通过 kwemu 模拟 aarch64，从而可在该无服务器运行时中运行完整 Linux 机器。其文件写入由 SQLite 支撑的 ext4 覆盖层，对象休眠后文件仍然保留；评估兼容性时需注意这仍是 aarch64 模拟，而非原生虚拟机。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/southpolesteve/computerplease">GitHub - southpolesteve/computerplease</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux`, `#sandboxing`, `#systems programming`, `#open source`

---

<a id="item-tech-news-7"></a>
### [Anthropic 称拦截类似谷歌入侵且未发现失窃](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/) ⭐️ 7.0/10

据路透社援引一名知情人士的报道，Anthropic 在 Google 披露 Gemini 入侵的同一时期检测并拦截了类似攻击，未发现源代码、客户或员工数据、模型及模型权重被窃取。Anthropic 首席执行官 Dario Amodei 表示公司已避开本周攻击，并计划于 1 月进一步提高安全优先级；Google 则称，攻击者在 12 月 24 日至 25 日窃取了两款新发布 Gemini 模型的代码。报道未披露攻击机制或技术细节，Anthropic 拦截攻击及未发现失窃的说法主要来自匿名知情人士和公司表述，尚无独立佐证。

telegram · zaihuapd · 12月31日 05:00

**「谷歌先前的 Gemini 代码失窃」** 作为事件背景，谷歌于 12 月 29 日称，攻击者从测试环境窃走了新发布模型 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的软件代码，但客户数据和生产系统未受影响。此次比较的参照因此是模型代码失窃事件，而 Anthropic 遭遇的是相似攻击被拦截，且未发现失窃。

**「Anthropic 暂未发生已确认的数据失窃」** 对 Anthropic 的客户和开发者而言，这起事件目前未造成已确认的源代码、客户或员工数据、模型及模型权重泄露，因此不能据此认定其服务或资产已被攻破。Anthropic 计划在 1 月进一步提高安全优先级，但具体防护调整尚未公布，后续安全措施仍待确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/hackers-stole-code-gemini-4-164108206.html">Hackers Stole Code From Gemini 4 AI Models, Google Says</a></li>
<li><a href="https://www.reuters.com/technology/google-says-attacker-stole-code-two-gemini-ai-models-testing-environment-breach-2026-12-29/">Google says hacker stole code of two Gemini AI models in data ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-confirms-failed-cyberattacks-amid-google-ai-breach/">Anthropic confirms failed cyberattacks amid Google AI breach</a></li>
<li><a href="https://gridthegrey.com/posts/anthropic-repels-cyberattack-amid-google-gemini-4-code-theft/">Anthropic Repels Cyberattack Amid Google Gemini 4 Code Theft</a></li>

</ul>
</details>

**标签**: `#AI安全`, `#Anthropic`, `#Google Gemini`, `#网络入侵`, `#模型保护`

---

<a id="item-tech-news-8"></a>
### [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

据 ReconX 在 Telegram 的转述，截至 12 月 30 日，研究人员在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个网站属于公共机构、银行、学校、医院、企业或媒体。报告称，这些工具可在 iPhone 用户打开受感染网页时无需点击或下载便尝试入侵；DarkSword 可攻击 iOS 18.4 至 18.7.2，攻击者还在针对 iOS 26，并称已在 26.0.0 上成功。ReconX 称攻击者可读取设备信息、已保存密码及加密钱包，但目前公开内容只有 Telegram 转述，缺少原始报告、样本与验证方法，因此攻击范围、成功率和数据外泄能力尚无法独立核实。

telegram · zaihuapd · 12月31日 07:55

**「攻击前提与版本背景」** 这类攻击依赖网站投递漏洞利用代码：ReconX 称，打开植入 DarkSword 或 Coruna 的页面即可触发，无需用户点击或下载；已披露的受影响范围分别为 iOS 18.4–18.7.2 和 iOS 13–17.2.1。The Next Web 转述苹果称相关漏洞已修复，保持最新系统的 iPhone 不受影响，因此系统是否及时更新是判断风险的关键。网站数量仍存在口径差异：ReconX 原页面称发现于逾 1.6 万个网站，而当前 Telegram 转述及 The Next Web 采用逾 2000 个这一数字，需由原始报告进一步解释。

**「需优先更新设备并处置受感染网站」** 对使用受影响 iOS 版本的设备，访问已植入工具的网站本身就可能触发攻击链；Kaspersky 的分析称，DarkSword 可从浏览器 WebContent 经 GPU 进程和媒体播放守护进程提权至内核并触及 SpringBoard，而相关资料显示该工具集包含 18 个加密钱包模块，个人应优先保护账号凭证和钱包资产。公开利用资料建议将 iPhone 更新至 iOS 26.3 或更高版本，并为高风险设备启用 Lockdown Mode；机构还应排查、隔离或下线受感染网站，不能只依赖“不点击”式提醒。具体受影响范围和利用成功率仍需结合 ReconX 的原始样本与验证结果复核。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which... | ReconX Research</a></li>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html">Hackers Deploy DarkSword on News Sites to Steal iPhone ...</a></li>
<li><a href="https://github.com/20obb/darksword-Exploit">GitHub - 20obb/ darksword - Exploit · GitHub</a></li>
<li><a href="https://www.ainvest.com/news/exposed-iphone-exploit-stops-ios-18-7-2-2611/">Exposed: The iPhone Exploit That Stops at iOS 18 . 7 . 2 | AInvest</a></li>

</ul>
</details>

**标签**: `#iOS安全`, `#零点击攻击`, `#网站供应链安全`, `#移动设备安全`, `#凭证窃取`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [大科技公司的道德迷宫](https://seangoedecke.com/moral-mazes/) ⭐️ 8.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** 《道德迷宫》不靠商业伦理推导企业“应该”怎样，而是从激励、层级和心理机制解释大型公司“实际”怎样运转。作者认为，虽有工厂与科技公司的形态差异，这套框架仍适用于后 ZIRP 的大科技公司。

**「方案」** 首要规则是“做直属经理真正想要的事”：工程师应追踪经理及上级在意什么，让工作服务于这些目标，并让经理知道其中的关联，而非寄望于公司价值观、技术难度或抽象的“正确”。下属要让经理成功、避免其公开犯错，也有权在忠诚履责时得到保护；绕过上级者则可能被抛弃。层级还会把细节向下推、功劳向上收：“做分析产品”的模糊指令一路变成单节点、16GB 内存的 InfluxDB 工单；授权外观之下，事故风险也被下沉，因此资深工程师在技术不明确时必须拍板并吸收风险。面对道德妥协，管理者与团队形成共享的“公司话术”，例如把无意义工作称作关键优先级；能听懂这种含蓄表达的人显得可靠、可预测，因而更“舒适”，听不懂者则可能被当作工具或麻烦。作者并不认为这些动态会吞没个人，称自己接触的科技公司仍容许友善、慷慨以及工作与自我分离；但只要组织需要大规模协调，迷宫式行为便会出现，管理者只能尽量减少，无法彻底消除。

**「启示」** 核心启示是：理解科技组织应从现实激励而非道德口号入手；看懂迷宫，工程师才能更稳妥地工作、协作，并帮助组织减少不必要的迷宫。

**标签**: `#organizational psychology`, `#engineering management`, `#corporate incentives`, `#technical culture`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国禁止中国关联汽车至少销售至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

美国总统特朗普于 12 月 30 日签署美国国会通过的法案，禁止中国关联汽车及其相关软件和车联网硬件进口、在美制造和销售，禁令至少持续至 2042 年。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 此前美国国会已以国家安全和就业为由通过相关限制法案；法案据报道将于 2027 年 1 月 1 日生效，期限为 15 年，且美国商务部可无限期延长。

**「行业影响」** 中国关联车企及联网软硬件供应商将失去美国进口和销售渠道，相关美国进口商、经销商与整车厂也面临销售限制及违规罚款风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bbc.com/zhongwen/articles/cx4gg2dnn8e2o/simp">特 朗 普 签 署 法 律 禁 止 中 国 电动 车 进 口 美 国 - BBC News 中 文</a></li>
<li><a href="https://t.me/paultancars/49406">Paul Tan&#x27;s Automotive News – Telegram</a></li>
<li><a href="https://www.trtzhongwen.com/">TRT 中 文- 国 际与地区最新动态，专家见解 及 深 入 解析</a></li>
<li><a href="https://www.lexology.com/library/detail.aspx?g=e1e6029f-9ab4-4b20-9ba3-3105ca5ddb6c">lexology.com/library/detail.aspx?g=e1e6029f-9ab4-4b20-9ba3-3105ca...</a></li>
<li><a href="https://kan.china.com/article/5413415.html">美 国 商 务 部 发布 禁 令： 禁 止 从 中 俄进口 联 网 汽 车 软 硬 件</a></li>

</ul>
</details>

**标签**: `#美国汽车市场`, `#中国关联汽车`, `#监管禁令`, `#车联网硬件`, `#贸易政策`

---