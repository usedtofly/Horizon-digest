---
layout: default
title: "Horizon Summary: 2026-12-21 (ZH)"
date: 2026-12-21
lang: zh
---

> 从 22 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [实时数据流暴露 Gemini 聊天标题](#item-tech-news-1) ⭐️ 8.0/10
2. [内蒙古数据中心承诺容量估达 34GW](#item-tech-news-2) ⭐️ 8.0/10
3. [Emby 字幕转换接口曝未授权 RCE](#item-tech-news-3) ⭐️ 8.0/10
4. [TypeScript Content Mapper API 方案探讨](#item-tech-news-4) ⭐️ 7.0/10
5. [Optimizely 漏洞波及 178 家机构官网](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI 内部研究揭示 Codex 监督盲区](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [实时数据流暴露 Gemini 聊天标题](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 8.0/10

据所给报道，文章作者称自己获得了一个可实时查看 Gemini 用户聊天标题的数据流；现有材料仅显示聊天标题这一元数据被暴露，并未说明聊天正文或具体利用方式。报道涉及 Google 的安全控制、受影响账户范围和修复时间表，但因缺少技术细节，尚不能确认问题仅影响使用 @gmail.com 的消费者账户，还是也涵盖企业账户及其 Cloud 组织。社区提到的修复耗时 70 天和 31,337 美元赏金应视为转述的说法，而非此处已独立核实的结果。

hackernews · sdko · 12月20日 19:52 · [社区讨论](https://news.ycombinator.com/item?id=50980867)

**「技术背景」** 这一漏洞依赖 Gemini 的 Punctual 任务更新 feed：Paul Koeck 的复现说明显示，只要 Gemini 为某个聊天发送标题更新，该事件就可能出现在接收端的 feed 中，而接收者无需提供用户 ID、聊天链接或登录 Google 账号。相关报道还称，该 feed 曾暴露不同账号之间的聊天标题和 ID，Google 已于 2026 年 11 月 19 日修复该问题。

**「敏感标题与企业数据核查」** 据报道，未授权访问者能够实时读取 Gemini 聊天标题，因此标题中包含的客户名、项目代号等信息也可能被暴露，用户应检查并避免后续继续使用含敏感信息的标题。使用 Google Workspace 的组织还应核对 Gemini 的 Workspace 数据访问配置：关闭该权限后，Gemini 功能和代理仍可使用，但不能访问 Drive 文件、Gmail 消息等 Workspace 数据；不过现有证据未确认该漏洞是否涉及企业账号，这一设置也不能被视作已证实能够修复聊天标题泄露。

**「社区质疑」** 评论区最实质的疑问是暴露范围是否仅限使用 @gmail.com 的消费者账户；评论者 ninefathom 表示将向其 Google 账户代表询问企业账户及独立 Cloud 组织是否也可能受波及。多位评论者对漏洞进入生产以及据称长达 70 天的修复周期表示震惊，也有人认为 31,337 美元赏金相对潜在后果偏低，但这些均属于个人评价。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://paul.koeck.dev/writeups/gemini-chat-titles">How I Got a Live Feed of Everyone’s Gemini Chat Titles | Paul ...</a></li>
<li><a href="https://news.lavx.hu/article/gemini-chat-titles-leaked-across-accounts-through-punctual-task-updates">Gemini chat titles leaked across accounts through Punctual ...</a></li>
<li><a href="https://support.google.com/a/users/answer/17010577?hl=en">What controls Gemini’s access to Workspace data - Google Help</a></li>

</ul>
</details>

**标签**: `#AI security`, `#privacy`, `#Gemini`, `#vulnerability disclosure`, `#cloud security`

---

<a id="item-tech-news-2"></a>
### [内蒙古数据中心承诺容量估达 34GW](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 8.0/10

SemiAnalysis 结合实地走访和自下而上的容量模型，将内蒙古已承诺的数据中心容量估至约 34GW，其中乌兰察布约 25GW，高于截至 6 月广泛引用的乌兰察布 12.5GW；该数字是模型估算，并非已建成容量。模型估计 34GW 中约 4GW 已交付、约 4GW 在建、约 7GW 已公布建设时间表，其余仍处于早期土地或电力配额阶段，并预计 2026 年至 2028 年在运容量增至三倍。实地观察显示，乌兰察布数据中心用电量自 2024 年以来增长约 6 倍，已占全市用电量约 9%，机架利用率保持在 65%以上，隐含负载率则由 2025 年的约 60%升至 2026 年 8 月的约 80%。报告判断当地电力资源并不匮乏，但向园区输送电力是瓶颈；现有配套规划可支持 7.6GW 负载，2027 年预计趋紧，要兑现全部 34GW 仍需扩建，且报道未独立验证交付进度或供电可用性。

rss · Semianalysis · 12月20日 05:34

**「背景：承诺容量的口径」** SemiAnalysis 此前实地走访了 Envision 的 800MW 园区，并在同一行程中考察乌兰察布与和林格尔两大集群；其模型中的 34 GW“承诺容量”并非已上线容量，而是包括已交付、在建、已有施工时间表，以及仍处于土地或电力指标阶段的项目。内蒙古发展数据中心的现实基础是煤炭资源和寒冷气候，面向集群的配套方案则包括可再生能源与专用电网：内蒙古能源集团正为乌兰察布与和林格尔两大园区分别增加 3 GVA 供电能力。

**「算力规划不能将承诺容量视为可用容量」** 对计划在内蒙古采购或部署 AI 算力的组织而言，34 GW 只是已承诺的数据中心管线，并非当前可用容量；SemiAnalysis 估计其中仅约 4 GW 已交付、约 4 GW 在建，现有配套供电规划在满负荷下支持 7.6 GW，并预计 2027 年将较为紧张。因此，算力上线计划应以实际交付和供电进度为准，不能直接按 34 GW 承诺容量估算可用算力，后续集群扩张也需要新增配套输配电设施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias">China’s West Texas: Inside Inner Mongolia’s 34GW Datacenter ...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#data centers`, `#power constraints`, `#China`, `#market analysis`

---

<a id="item-tech-news-3"></a>
### [Emby 字幕转换接口曝未授权 RCE](http://4.10.2.0/) ⭐️ 8.0/10

GitHub 安全通告称，Emby Server 的未授权字幕转换接口存在参数注入漏洞，攻击者可通过特制请求向 FFmpeg 注入参数，并触发内置 AC-4 解码器的堆越界写。通告在 Emby Server 4.10.2.0 上验证了无需凭据的确定性利用链，可写入或截断服务用户有权限的文件，通过重置配置进入启动向导并取得管理员权限，最终以服务用户身份执行代码；任何可访问其 HTTP 端口的部署均可能受影响。不过当前内容来自转载，未提供通告链接、修复状态及受影响版本范围的完整验证。

telegram · zaihuapd · 12月20日 11:18

**「字幕转换利用前提」** 这一漏洞利用了 Emby 字幕转换请求可向 FFmpeg 传入参数，而 FFmpeg 内置 AC-4 解码器可被进一步触发堆越界写的组合。公开 PoC 在 Emby Server 4.10.2.0 的 Linux Docker 默认配置上验证，要求媒体库中至少存在一个带字幕流的条目；验证路径包括执行自定义 ffmpeg，或投放插件 DLL 后在重启时通过 Assembly.Load 加载，全程无需凭据。

**「部署方需收敛 HTTP 暴露面」** 可访问 HTTP 端口的 Emby Server 部署应按未认证远程代码执行风险处理：攻击者可向 ffmpeg 注入参数，进一步通过内置 AC-4 解码器造成堆越界写，实现服务用户可写路径下的任意文件写入或控制流劫持，最终以服务用户身份执行代码（tool-2-1、tool-2-2）。在官方修复版本和缓解措施得到确认前，部署方应限制或隔离不必要的 HTTP 端口访问，并检查字幕转换相关请求、Emby/ffmpeg 进程及可疑文件变更；现有材料未确认修复状态，不能据此认定某个版本已经消除该风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/EmbySupport/Emby.Security/security/advisories/GHSA-vfxf-qh5w-fjfw">Unauthenticated argument injection in subtitle conversion → ...</a></li>
<li><a href="https://github.com/EmbySupport/Emby.Security/security/advisories/GHSA-vfxf-qh5w-fjfw">Unauthenticated argument injection in subtitle conversion → ...</a></li>
<li><a href="https://blog.lynxflow.co/en/posts/freebie-zaihuapd-45901/">Analysis and Protection Guide for Emby Subtitle Conversion ...</a></li>

</ul>
</details>

**标签**: `#Emby`, `#未授权漏洞`, `#远程代码执行`, `#FFmpeg`, `#内存破坏`

---

<a id="item-tech-news-4"></a>
### [TypeScript Content Mapper API 方案探讨](https://colinhacks.com/essays/typescript-content-mappers) ⭐️ 7.0/10

文章推介了一套 TypeScript 原生的 Content Mapper API，面向希望减少数据访问样板代码和 ORM 摩擦的开发者。其思路是用类型安全的映射替代传统映射与 ORM 工作流；不过现有材料没有给出具体版本、发布渠道或兼容性信息。材料也未证明该 API 属于 TypeScript 官方项目、已达到生产就绪状态，或已有可量化的采用与生态影响，因此更准确的定位是文章所介绍的技术方案，而不是已确认进入 TypeScript 工具链的标准能力。

hackernews · colinmcd · 12月20日 07:48 · [社区讨论](https://news.ycombinator.com/item?id=50974454)

**「Content Mapper 的背景」** Content Mapper 的思路，是让 TypeScript 项目把普通 \`.sql\`、\`.vue\` 或 \`.graphql\` 文件作为可导入且带类型的内容，而不再主要依赖 ORM 在运行时完成对象映射；Colin McDonnell 开发的 Reylo 是这一模式的具体实现之一，支持直接导入 \`.sql\` 文件。相关报道将其与 TypeScript 7.1 联系起来，但现有材料仍不足以确认该 API 是否已经由 TypeScript 官方正式、稳定发布。

**「TypeScript 7.1 content mapper 的落地条件与工具链影响」** TypeScript 官方 7.1 公告已把 content mapper 列为本次版本特性之一（与新 API、速度与内存优化、实验性 WebAssembly 支持一同发布），因此它是随版本交付的能力，而非仅停留在提案或第三方文章里的构想。实际影响有两点具体约束：一是 7.1 同时引入了新的模块化 API，第三方报道指出现有工具链（编辑器、lint、构建工具）可能尚未适配，开发者升级后需先确认所用工具能正确处理新 API，否则可能出现解析或类型检查异常；二是据 TechNewsReel 报道，运行 content mapper 依赖 \`--runExternalCode\` 标志，意味着映射器代码会以编译器进程的权限在本机执行，由此推断采用会集中在专业且可信的开发环境中，而不会默认在普通用户或不受信任的代码库中开启。对应的行动建议是：要在项目中启用 content mapper，必须显式开启该标志并同步升级相关工具链，且避免在不可信仓库中启用。

**「社区讨论」** wg0 认为其中的 SQL mapper 可能取代不少 ORM 功能，也可能反过来简化 ORM 实现；据 owlstuffing 的说法，Java 的 Manifold 已提供类似思路，并支持 SQL、GraphQL、JSON、XML 等格式。另一条讨论提醒，全局复用同一类型可能导致可选字段和联合类型膨胀，映射类型仍需按具体使用上下文定义。

<details><summary>参考链接</summary>
<ul>
<li>TypeScript&#x27;s new Content Mapper API is a big deal</li>
<li>TypeScript 7.1 ships Content Mappers for .sql, .vue, and .graphql imports | LavX News</li>
<li>TypeScript&#x27;s new Content Mapper API is a big deal | Tech Bytes</li>
<li>Announcing TypeScript 7.1 - TypeScript</li>
<li>TypeScript 7.1 Adds Content Mapper API for Native Multi-File Support — TechNewsReel</li>
<li>TypeScript 7.1 Has a New API. Your Tooling Might Not Be Ready Yet. - DEV Community</li>

</ul>
</details>

**标签**: `#TypeScript`, `#content mapping`, `#type safety`, `#developer tooling`

---

<a id="item-tech-news-5"></a>
### [Optimizely 漏洞波及 178 家机构官网](https://mp.weixin.qq.com/s/Bmow0vF0ZcqGOUW_AewdVA) ⭐️ 7.0/10

中国国家安全部称，攻击者利用网站优化平台 Optimizely 的漏洞，向 BBC、CNN、汇丰银行、Zoom、宜家等 178 个机构的官网注入恶意脚本，受影响网站服务器本身并未被攻破。恶意载荷通过 Optimizely 官方 CDN 随正常资源下发，并在事发当日被改写 26 次。链上记录显示攻击者钱包收到多笔加密货币，但有多少银行卡号和登录凭据流向其服务器尚不清楚；现有材料仅转述政府披露，未提供漏洞编号、完整攻击链或数据外泄证据。

telegram · zaihuapd · 12月20日 03:02

**「背景：网站优化平台的 CDN 成为脚本下发渠道」** Optimizely 属于网站优化与实验平台，其典型做法是在客户站点页面中嵌入由平台自有 CDN 分发的第三方 JavaScript，因此一旦平台侧或其分发环节被攻击者控制，恶意脚本就能以正常资源的身份送达所有使用该脚本的站点，客户源站服务器并不需要被攻破——这也是此次事件中最受关注的环节。国家安全部的这同一份披露在同期由澎湃新闻、IT 之家（经新浪科技转载）等多家中文媒体先后报道，报道中提到事发当日恶意载荷被改写了 26 次、攻击者钱包已收到多笔加密货币，但有多少银行卡号与登录凭据流向攻击者服务器仍不清楚，链上收款记录只能佐证收款行为本身。

**「CDN 供应链扩大访问风险」** Report URI 发现 178 家机构关联的 188 个 Optimizely 脚本遭注入，载荷可替换加密货币钱包地址、窃取银行卡信息、收集浏览器可访问的 Cookie、截取网页并尝试利用 iPhone；由于恶意代码经官方 CDN 下发，源站未被攻破并不能排除风险。站点运营方应检查并移除受污染脚本，排查访问者会话凭据和支付信息，但现有材料尚未证明有多少数据实际外泄。

<details><summary>参考链接</summary>
<ul>
<li>国家安全部披露正牌官网也会藏“毒”，汇丰银行、宜家等 178 个机构官网被攻击者注入恶意代码 · 资讯</li>
<li>国家安全部：攻击者向BBC、汇丰银行、宜家等178个官网注入代码，侵入用户浏览器，攻击者已收到多笔加密货币，用户银行卡等泄露情况仍未知_澎湃号·媒体_澎湃新闻-The Paper</li>
<li>国家安全部披露正牌官网也会藏“毒”，汇丰银行、宜家等 178 个机构官网被攻击者注入恶意代码_新浪科技_新浪网</li>
<li><a href="https://cybernews.com/security/178-company-websites-infected-malware/">Optimizely script attack hit 178 major websites | Cybernews</a></li>
<li><a href="https://www.bitdefender.com/en-us/blog/hotforsecurity/optimizely-hack-malware-178-organizations">Optimizely hack exposed users to malware on major sites</a></li>
<li><a href="https://www.keepersecurity.com/blog/2026/11/17/what-to-know-about-the-optimizely-cyber-attack/">What To Know About the 2026 Optimizely Cyber Attack</a></li>

</ul>
</details>

**标签**: `#供应链安全`, `#CDN安全`, `#恶意脚本`, `#事件响应`

---

<a id="item-tech-news-6"></a>
### [OpenAI 内部研究揭示 Codex 监督盲区](https://thenextweb.com/news/openai-codex-research-decisions-human-oversight-study) ⭐️ 7.0/10

OpenAI 发布内部研究《Staying in the loop》，称 94 名研究员在针对自己近期 Codex 会话的 540 道选择题中，尝试作答的正确率仅为 45%，且 43% 的时候不清楚智能体做了什么。研究还分析了 4 月至 11 月的 15 万个内部上下文窗口，发现 Codex 最终回答提及的设计决策不足一半。OpenAI 表示，许多实验风险较低，重要结果会接受额外检查；这些数据揭示了其内部研究中的可解释性与人工监督难题，但尚不足以独立证明 Codex 在外部场景中的普遍表现。

telegram · zaihuapd · 12月20日 16:56

**「人工监督与“人在回路中”」** 《Staying in the loop》不是以速度或模型能力作为研究重点，而是衡量研究人员能否识别 Codex 在实验设计中的决策，即智能体实际是否受到有效监督。对“人在回路中”的解释还包括阅读、测试和修改智能体输出；仅仅接受其交付的功能或结果，并不等同于理解并检查了其中的行为。

**「对智能体监督的影响」** 对使用 Codex 智能体的组织而言，最终回复不能充当完整的决策审计记录：OpenAI 的内部样本中，Codex 仅提及不到一半的设计决策，94 名研究员回答 540 道选择题的总体正确率也只有 45%。关键流程应另行保存智能体的决策依据并设置人工复核；OpenAI 称重要结果会得到额外检查，但这一做法是否足以恢复有效监督仍需验证，内部样本的结果也不能直接外推到其他团队。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dzen.ru/a/aydr2gVFOykEu7XH">OpenAI признала, что сотрудники не понимают половину... | Дзен</a></li>
<li><a href="https://koher.app/position-boundary-and-loop">The Boundary and the Loop — Koher</a></li>
<li><a href="https://hoton.ai/tr/news/staying-in-the-loop-measuring-human-oversight-of-agent-media-183rwwh">Staying in the loop : Measuring human oversight of... | HotON.ai</a></li>
<li><a href="https://dzen.ru/a/aydr2gVFOykEu7XH">OpenAI признала, что сотрудники не понимают половину... | Дзен</a></li>

</ul>
</details>

**标签**: `#AI 智能体`, `#Codex`, `#人工监督`, `#AI 可靠性`, `#技术研究`

---