---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 40 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [Oracle24Shell 未认证远程代码执行漏洞修复](#item-tech-news-1) ⭐️ 9.0/10
2. [吉林大学两项氢基超导成果同期登《自然》](#item-tech-news-2) ⭐️ 9.0/10
3. [美国四州起诉多家 AI 公司要求独立安全监管](#item-tech-news-3) ⭐️ 8.0/10
4. [C-22 监控法案通过，Windscribe 宣布撤出加拿大](#item-tech-news-4) ⭐️ 7.0/10
5. [Redis 确认 26 个客户数据库备份遭外传](#item-tech-news-5) ⭐️ 7.0/10
6. [Gemini Live 1 与 Duplex 1 发布](#item-tech-news-6) ⭐️ 7.0/10
7. [CVE-2026-86990：iOS 相机权限绕过报告](#item-tech-news-7) ⭐️ 7.0/10
8. [Google 发布受限开放的 Gemini Titanium 网络安全模型](#item-tech-news-8) ⭐️ 7.0/10
9. [Allstate 披露遭 AI 工具近乎持续攻击](#item-tech-news-9) ⭐️ 7.0/10
10. [小米披露 IEDM 2026 宽带低压 GaN 功放芯片](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [美国银行股连续 12 日下跌并跌入熊市](#item-finance-news-1) ⭐️ 8.0/10
2. [苹果据报与美光签署 85 亿美元内存协议](#item-finance-news-2) ⭐️ 8.0/10
3. [美国司法部称大行“去银行化”未违反联邦法律](#item-finance-news-3) ⭐️ 7.0/10
4. [字节跳动披露豆包工作用户及企业收入数据](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Oracle24Shell 未认证远程代码执行漏洞修复](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 9.0/10

Oracle 已在 12 月关键补丁更新中修复 CVE-2026-127507（Oracle24Shell）；该漏洞位于 Oracle XML DB，攻击者可利用 HTTP 认证头解析时的整数下溢和越界写，经网络在服务器上执行系统命令，无需账户或密码，CVSS 评分为 9.8。它除可通过常规 Web 接口触发外，还能经默认 1521 端口的数据库监听器触发，并且不会留下常规登录失败审计记录。受影响范围包括 Oracle Database 19.3–19.32、21.3–21.24、23.4.0–23.26.3（含 Free 版）；管理员应将 19c 升至 19.33、23ai 升至 23.26.4 或更高版本，并为 21c 安装 12 月补丁。目前尚无明确在野利用证据，但技术分析和第三方利用代码已经流出；已停止支持的 9.2、10.2 等老版本也存在同源缺陷，需尽快升级或严格限制数据库监听器访问。

telegram · zaihuapd · 12月16日 16:25

**「Oracle XML DB 的历史暴露面」** Oracle24Shell 位于长期存在的 Oracle XML DB 组件中：XML DB 除提供独立的 Web 接口外，也可能通过数据库监听器接收 HTTP 请求，因此解析 HTTP 认证头的缺陷既可经传统 Web 入口触发，也可经默认 1521 端口暴露。报道将其追溯至约 24 年前，意味着风险与这项长期存在且可能默认暴露的处理路径有关，而非近期新增功能。

**「受影响实例需立即处置」** 运行受影响版本的组织应立即应用 Oracle 2026 年 12 月关键补丁更新：19c 需升级至 19.33 或更高版本，23ai 需升级至 23.26.4 或更高版本，21c 需安装 12 月补丁。由于该漏洞可未经认证触发且已有第三方利用代码流出，管理员还应同步收紧数据库监听器，尤其是 1521 端口的网络访问范围。仍使用 9.2、10.2 等已停止支持版本的组织因无法获得常规补丁，需尽快升级至受支持版本，或将严格的网络访问控制作为临时风险缓解措施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.oracle.com/security-alerts/cspudec2026.html">Oracle Critical Security Patch Update Advisory - December 2026</a></li>
<li><a href="https://www.tenable.com/blog/oracle24shell-cve-2026-127507-frequently-asked-questions-about-remote-code-execution">Oracle24Shell (CVE-2026-127507): Oracle DB FAQ | Tenable®</a></li>
<li><a href="https://www.precursorsecurity.com/blog/oracle24shell-critical-oracle-database-rce-vulnerability">Oracle24Shell (CVE-2026-127507): Live Oracle DB RCE Updates</a></li>

</ul>
</details>

**标签**: `#Oracle Database`, `#漏洞披露`, `#远程代码执行`, `#网络安全`, `#补丁管理`

---

<a id="item-tech-news-2"></a>
### [吉林大学两项氢基超导成果同期登《自然》](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 9.0/10

新华社报道称，吉林大学物理学院刘广韬和黄晓丽两个团队分别独立观测到 270 K 以上的氢基超导转变，两篇论文同期发表于《自然》，刷新此前纪录。刘广韬团队依据马琰铭的材料设计思路与刘寒雨的理论预测，在高压下制备笼型富氢化合物 LaSc₂H₂₄，并在十余组样品中重复观测到超导；黄晓丽团队则在高压立方结构 La-Sc-H 体系中确认 270 K 以上转变，氢氘同位素替换使转变温度降低约 72 K，验证了氢原子振动的关键作用。当前条目仅为 Telegram 转述的新华社摘要，未附两篇论文链接或完整数据，因此纪录归属和实验细节仍需以《自然》原文核验。

telegram · zaihuapd · 12月17日 00:46

**「氢基超导与同位素效应」** 氢基超导研究通常在极高压力下考察富氢化合物，因为氢的轻质量及其晶格振动可能影响电子配对与超导临界温度。氢氘同位素效应可作为机制线索：若用氘替换氢后转变温度明显下降，就支持晶格氢振动参与超导配对；报道所述约 72 K 的降幅体现了这一验证思路。

**「高压超导实验基准确立」** 对材料研究团队而言，据报道，LaSc₂H₂₄已从理论候选变成在十余组高压样品中重复出现 270 K 以上超导转变的实验基准；氢氘同位素替换导致转变温度下降约 72 K，也为筛选新氢化物时检验氢振动是否主导超导提供了量化对照。此前理论计算曾预测该体系在 167 GPa 下最高可达 316 K，但当前成果仍局限于高压环境，并未证明常压室温超导，因此其直接用途是指导材料筛选与独立复现，而非制造可部署的超导器件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2605.29985">[2605.29985] Stability Analysis of Superconductivity in $\textit...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11214075/">Predicted hot superconductivity in LaSc 2 H 24 under pressure - PMC</a></li>

</ul>
</details>

**标签**: `#高温超导`, `#氢基超导`, `#凝聚态物理`, `#材料科学`, `#Nature`

---

<a id="item-tech-news-3"></a>
### [美国四州起诉多家 AI 公司要求独立安全监管](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

美国罗德岛、肯塔基、新墨西哥和新罕布什尔州总检察长于周三在罗德岛联邦地区法院起诉 Anthropic、OpenAI、Meta、SpaceX、Alphabet，以及阿里巴巴、DeepSeek、月之暗面和智谱。原告称这些公司竞相开发更先进模型却未妥善处理既有安全问题，请求法院强制实行独立安全监管、认定公司须对模型造成的损害承担责任并保护举报人。四州还申请初步禁令，要求美国被告在证明其系统足够安全前不得训练或发布前沿模型；目前这些均属诉讼请求，尚无法院裁决或公司回应可供确认。

telegram · zaihuapd · 12月16日 15:33

**「前沿模型安全的司法监管诉求」** 这起联邦诉讼把前沿模型安全中的“企业自我检查”与“外部独立监督”交由法院处理：除要求认定公司对模型造成的损害负责外，四州总检察长还寻求举报人保护，以及在公司证明系统足够安全前暂缓训练或发布模型的禁令。现有公开报道确认的是诉讼已经提交及原告提出的请求，并不代表法院已认定被告的系统不安全或已批准相关禁令。

**「前沿模型训练与发布面临司法不确定性」** 如果法院批准初步禁令，相关开发商可能需要在训练或发布前沿模型前证明系统足够安全，从而影响模型迭代、部署和发布计划；案件还可能推动独立安全监管、模型损害责任及举报人保护等制度要求。现阶段这只是诉讼请求而非已生效禁令，法院尚未裁决，因此相关公司不会仅因起诉而立即停止开发。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html">Anthropic, OpenAI, Meta, SpaceX sued over safety concerns - CNBC</a></li>
<li><a href="https://tech.yahoo.com/ai/breaking-news/article/states-sue-openai-anthropic-and-other-ai-companies-over-abnormally-dangerous-activity-142741361.html">States sue OpenAI, Anthropic and other AI companies over ...</a></li>
<li><a href="https://www.axios.com/2026/12/16/state-lawsuit-openai-anthropic-ai">States sue OpenAI, Anthropic, other top companies to halt ...</a></li>
<li><a href="https://www.axios.com/2026/12/16/state-lawsuit-openai-anthropic-ai">States sue OpenAI, Anthropic, other top companies to halt ...</a></li>
<li><a href="https://www.cnn.com/2026/12/16/business/states-sue-ai-companies">States sue AI companies to block ‘out-of-control’ models</a></li>
<li><a href="https://abcnews.com/Business/states-sue-ai-companies-alleged-imminent-threat-posed/story?id=138969412">States sue AI companies over alleged &#x27;imminent&#x27; threat posed ...</a></li>

</ul>
</details>

**标签**: `#AI安全监管`, `#司法诉讼`, `#前沿模型`, `#企业责任`

---

<a id="item-tech-news-4"></a>
### [C-22 监控法案通过，Windscribe 宣布撤出加拿大](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

加拿大据报已通过 Bill C-22。加拿大民权协会称，政府可命令消息应用、智能家居设备、电脑和手机等数字服务嵌入监控能力，无需司法授权并可秘密实施相关义务；相关公司可能需要追踪用户的位置、互动对象和应用使用情况，并将数据保留最多六个月。加拿大 VPN 提供商 Windscribe 宣布不遵守该法案并撤出加拿大，而加拿大议会所有反对党均曾反对该法案。需要注意的是，这些具体范围和期限来自民权协会的倡议性概述，提交内容没有对法条本身进行独立核验。

hackernews · slopinthebag · 12月16日 23:44

**「C-22 的立法进程」** C-22 并非 12 月才出现的新提案：加拿大议会记录显示，《2026 年合法访问法》于 2026 年 3 月 12 日首次宣读，文本涉及由法官或司法官员通过授权令获取追踪数据和传输数据。司法自由中心称，参议院在政府修订后于 2026 年 12 月 14 日接受了新版；因此，争议中的“秘密命令且无需司法授权”具体适用于哪些情形，仍须以最终通过的修订文本为准，不能直接等同于一读阶段条款。

**「加拿大隐私服务面临退出与迁移」** Bill C-22 通过后，加拿大用户可能失去部分 VPN 与隐私通信服务：Windscribe 已宣布不遵守并撤出加拿大；Signal、DuckDuckGo、NordVPN 和 Tailscale 也已发出退出威胁，但这并不等同于相关服务已经停运。依赖这些产品的加拿大消费者、企业和开发者应核查地区可用性并准备替代方案，以免服务退出后缺少可用选项。

**「公众为何未能更早关注」** Windscribe 的 Yegor 称 C-22 于今年 3 月提交后，在媒体和公众近乎静默的情况下完成审议，因此呼吁更早关注政府立法；评论者也担忧 Signal 如果撤出加拿大将缺少替代应用。另有评论者把政府强制访问视为新的攻击面，并预期可能出现《权利与自由宪章》下的司法挑战，这些属于社区观点，并非对法案影响或法律结果的独立确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jccf.ca/parliament-passes-sweeping-surveillance-bill-after-federal-government-rejects-key-privacy-safeguards/">Parliament passes sweeping surveillance bill after federal ...</a></li>
<li><a href="https://www.parl.ca/DocumentViewer/en/45-1/bill/C-22/first-reading">Government Bill (House of Commons) C-22 (45-1) - First ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50927980">Canada just passed privacy destroying Bill C - 22 , and companies are...</a></li>
<li><a href="https://jakeinsight.com/tech-economy/2026-06-08-signal-duckduckgo-threatening-leave-canada-privacy/">Signal and DuckDuckGo threatening to leave Canada : what privacy...</a></li>

</ul>
</details>

**标签**: `#digital privacy`, `#surveillance law`, `#cybersecurity`, `#technology regulation`, `#VPN`

---

<a id="item-tech-news-5"></a>
### [Redis 确认 26 个客户数据库备份遭外传](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 在官方博客中确认，一起安全事件导致 26 个客户数据库中约 8.4 MB 的备份数据被外传。现有材料未披露入侵路径、暴露时间、具体客户范围或相关凭据的权限边界，因此尚无法判断事件是否源于权限配置不当或访问控制失效。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**「签名密钥轮换」** 此次事件的配套处置还涉及 Redis 软件包签名链：Redis 于 2026 年 12 月 16 日 18:00 UTC 更换了原有的 Open Source Redis 签名密钥，并分别为 APT 和 RPM 创建独立签名密钥。Redis 同时说明，官方客户端库均未受影响，因此密钥轮换针对的是发行包分发环节，而非客户端库本身。

**「收紧令牌权限并更新签名密钥」** 此次入侵表明，被盗的 GitHub 令牌曾具备读取客户备份及在代码仓库中执行操作的能力；使用类似自动化访问的组织应将令牌权限限制在必要仓库和目标数据子集，并审计下载与执行记录，以避免一次凭据失窃扩大为批量数据泄露。Redis 表示目前尚未发现软件发布遭到篡改，但将轮换 APT 签名密钥，依赖 Redis APT 仓库进行签名验证的系统管理员和包维护者应从官方渠道获取并更新密钥。

**「社区讨论」** 评论者建议在读写权限和令牌有效期之外，进一步限制临时令牌可读取的数据量或历史范围，避免下载远超预期的数据。另有评论者称赞 Redis 的事件披露清晰度，也有人质疑客户为何不自托管；这些均属社区观点，并不能说明本次事件的具体成因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://vinish.dev/redis-security-incident-github-tokens-26-backups-apt-key">Redis Security Incident: Stolen GitHub Tokens, 26 Exposed ...</a></li>
<li><a href="https://gittrend.io/news/redis-the-database-company-says-an-attacker-took-backups-of-2026-12-17">Redis, the database company, says an attacker took backups of ...</a></li>

</ul>
</details>

**标签**: `#Redis`, `#security incident`, `#data exfiltration`, `#access control`

---

<a id="item-tech-news-6"></a>
### [Gemini Live 1 与 Duplex 1 发布](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google 推出面向生产语音代理的 Gemini Live 1，可在 Google AI Studio 和 Gemini API 中以 \`gemini-live-1\` 使用；面向双向实时交互的 Gemini Live Duplex 1 则可通过 AI Studio，或在 Live Interactions API 中经 WebRTC、WebSocket 以 \`gemini-live-duplex-1\` 接入。Duplex 1 支持异步工具调用、Google Search grounding 和共享屏幕反馈，Live 1 则面向全球发布。现有材料未提供基准测试、具体能力对比或价格数据；早期试用者报告了音频滞后、文字转录快于语音，以及麦克风与扬声器形成反馈回路的问题。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「实时交互能力的基础」** Google 的 Gemini Live API 已提供低延迟的双向语音与视频交互能力，是构建实时会话代理的技术基础。此次 Gemini Live 1 面向通过 Gemini API 部署的生产语音代理，而 Gemini Live Duplex 1 则面向 Live Interactions API 的全双工音视频场景，并加入异步工具调用和 Google Search grounding。

**「接入路径明确，但上线前需压测音频体验」** 开发者可在 Google AI Studio 和 Gemini API 中使用 Gemini Live 1 部署生产语音代理，并通过 Live Interactions API 的 WebRTC 或 WebSocket 接入 Gemini Live Duplex 1，以实现边听边说、主动插话、异步工具调用及 Search grounding。上线前应重点验证真实设备上的音频时序与回声处理：有用户报告音频逐渐落后于实时字幕，以及外放时 Gemini 将自身声音再次识别为输入而形成反馈循环。此外，Duplex 1 主要针对英语优化，其他语言的表现、一致性和音质可能波动，非英语部署需要单独测试。

**「社区反馈」** rahimnathwani 报告，进行数分钟对话后音频开始滞后，屏幕文字转录却领先语音数句，因此怀疑可能是 AI Studio 的界面问题；collabs 则称在使用 USB 麦克风和电脑扬声器、音量拉满的条件下出现了模型自声回灌，且 Gemini 能识别问题却无法隔离自身声音。aiiotnoodle 的简短试用反馈为“看起来不错”，表明体验并不一致；这些均是个别用户报告，不能据此认定模型或 AI Studio 存在普遍缺陷。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1 - The Keyword</a></li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/live-api">Gemini Live API reference | Gemini Enterprise Agent Platform ...</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-live-duplex-1/">Gemini Live Duplex 1 - Model Card — Google DeepMind</a></li>

</ul>
</details>

**标签**: `#real-time voice agents`, `#Gemini`, `#developer APIs`, `#tool calling`, `#WebRTC`

---

<a id="item-tech-news-7"></a>
### [CVE-2026-86990：iOS 相机权限绕过报告](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 7.0/10

针对 CVE-2026-86990 的报告称，iOS 应用在用户点选“不要允许”授予摄像头权限后仍可继续访问摄像头，说明权限拒绝流程可能未能切断相机访问。现有材料没有给出绕过原理、可利用条件、实际利用证据或最初受影响的系统版本，因此尚不能将其解读为所有 iOS 设备均存在可复现漏洞。一名评论者转述称，Apple 已于 2026 年 10 月 26 日在 iOS 和 iPadOS 27.2、26.7.2、18.7.11，macOS 27.2、26.7.2 以及 visionOS 27.2 中修复该 CVE，但这一修复信息未由所给材料独立核实。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「相机权限与访问控制」** iOS 相机权限的核心边界是：用户拒绝授权后，应用不应再获得摄像头访问，因此相关问题涉及操作系统的访问限制，而非摄像头硬件本身。Apple 的安全说明将对应风险描述为“恶意应用可能在未经用户许可的情况下访问摄像头”，并称修复方式是加强访问限制（tool-1-2）。

**「及时安装摄像头权限修复」** 在受影响版本中，即使用户选择“不允许”，恶意应用仍可能在未获许可时访问摄像头，因此仅依赖权限弹窗不足以保障隐私。用户应将 iOS 和 iPadOS 升级至 18.7.11、26.7.2 或 27.2，将 macOS 升级至 26.7.2 或 27.2，并将 visionOS 升级至 27.2，以安装针对该访问控制问题的修复。

**「社区讨论」** 一名前 Apple 员工称，相机使用时限结束后绿色指示灯仍可能出现，并推测该指示由应用或系统进程控制，由此引发了隐私指示灯能否可靠反映权限状态的争论。另有用户以在 Instagram 中打开 Amazon 应用时拒绝权限后仍继续跳转的经历作类比，但这些个人经验均未提供该 CVE 的复现步骤，也不能证明漏洞的实际影响范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.apple.com/content/dam/edam/applecare/images/en_US/otherassets/security/149521.json">support. apple .com/content/dam/edam/applecare/images/en_US...</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-86990">CVE-2026-86990 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://www.tenable.com/cve/CVE-2026-86990">CVE-2026-86990 | Tenable®</a></li>

</ul>
</details>

**标签**: `#iOS`, `#security vulnerability`, `#privacy`, `#camera permissions`, `#Apple`

---

<a id="item-tech-news-8"></a>
### [Google 发布受限开放的 Gemini Titanium 网络安全模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

Google 推出面向前沿网络防御的专用模型 Gemini Titanium，并将其纳入 Fairwind Program 新增的 Fairwind Beacon 层级，仅向经过额外审查的获批合作伙伴开放。Google 称，该模型已在部分内部团队开始部署，并与 Wiz、Mandiant 及 Google 安全运营团队开展测试；据其早期测试，五组安全研究人员用它在 48 小时内发现并报告了 100 多个零日漏洞，相关发现正按负责任披露流程处理。“业界领先”及上述测试结果均为 Google 的说法，现有材料未说明具体评测方法、定价或更广泛开放时间，也未显示普通开发者可以直接使用。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**「Fairwind 访问机制」** 理解这次发布，需要区分模型能力与访问治理：Fairwind Program 是 Google 面向获批合作伙伴提供前沿模型访问的机制，而 Fairwind Beacon 是此次针对网络防御场景新增的受控层级。Gemini Titanium 因此不是普通 Gemini API 的通用更新，而是被定位为支持“端到端前沿防御”的专用模型。

**「实际影响：受控访问与防御验证」** 获批伙伴和参与测试的安全团队可通过 Fairwind Program 的额外审查流程使用 Gemini Titanium，但普通安全团队及较小公司目前不能直接接入，不能将其当作普遍可用的日常安全工具。Google 声称，在向五组安全研究人员开放 48 小时的早期测试中，该模型发现并报告了 100 多个互联网关键系统的零日漏洞；这是厂商披露的受控测试结果，尚不能证明一般企业部署后也会获得同等效果。

**「社区质疑准入限制与实际效用」** 多名 Hacker News 评论者质疑这种准入门槛：r1ch 认为即时解码恶意脚本或可执行文件对防御者很重要，fabitosh 则表示尚未看到小团队实际使用此类模型的日常案例。其他人担忧网络安全审查会阻断合法用例，并主张普通企业和开发者也应能使用；这些属于社区观点，Google 公布的测试结果尚不足以回答访问范围与实际效用问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://www.androidheadlines.com/2026/12/google-gemini-titanium-cybersecurity-model-zero-day-bugs.html">Gemini Titanium AI Found 100 Zero-Day Bugs in 48 Hours</a></li>

</ul>
</details>

**标签**: `#AI cybersecurity`, `#Gemini`, `#foundation models`, `#cyber defense`, `#access governance`

---

<a id="item-tech-news-9"></a>
### [Allstate 披露遭 AI 工具近乎持续攻击](https://www.allstate.com/serviceupdate) ⭐️ 7.0/10

Allstate 在服务更新中表示，公司遭到使用 AI 工具的近乎持续攻击。 据社区评论转述，更新还称公司撤销了与运营中断无关的逾期费用、恢复已经失效的保单，并承诺补偿客户可能因攻击承受的其他损失；但现有材料没有说明所用模型、具体漏洞、攻击手法、持续时间或实际影响规模。该披露表明企业正在公开应对 AI 辅助的自动化攻击，但本身不能证明攻击采用了新技术，或此类攻击已扩展到更大规模。

hackernews · deroe · 12月16日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50921788)

**「背景」** 互联网背景扫描和机器人攻击并非新现象，暴露在公网的服务器长期以来都会受到持续探测。此次讨论关注的变化是攻击者据称开始借助 AI 工具提升自动化程度与适应性，但现有材料既未证明出现了新的攻击技术，也未给出攻击规模或成功率的量化数据。

**「客户保障与理赔连续性受到影响」** 攻击的影响已从安全事件扩展到保险业务连续性：Allstate 为理赔和客户服务启用备用流程，撤销逾期费用并恢复已到期的保单，以避免客户失去保障或承担额外费用。Allstate 还表示将补偿因此进一步受影响的客户；外部报道显示此次服务中断持续约一周，但现有结果尚未量化 AI 攻击的具体规模及其相较传统自动化攻击的增量。

**「社区讨论」** 部分评论者认为，AI 正让持续型机器人和动态漏洞发现能力更强，因此企业需要加强运行时防御；另一些评论者则指出，公网主机长期遭到机器人攻击和恶意扫描并非新现象，把当前事件强调为“AI 攻击”可能放大了技术新颖性。两种看法均属于社区观点，现有材料不足以判断 Allstate 所遭攻击是否依赖了 AI 的独特能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cybersecuritydive.com/news/allstate-metlife-athene-impacted-attacks-insurance/886048/">Allstate, MetLife, Athene all impacted by wave of attacks ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/allstate-admits-ai-driven-cyberattack-170500646.html?fr=sycsrp_catchall">Allstate admits an AI-driven cyberattack led to it taking ...</a></li>
<li><a href="https://www.businessinsider.com/allstate-insurance-ai-cyberattacks-service-tech-outages-2026-12">Allstate Blames AI-Driven Cyberattacks for Service Outages ...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#cyberattacks`, `#bot defense`, `#vulnerability discovery`, `#enterprise IT`

---

<a id="item-tech-news-10"></a>
### [小米披露 IEDM 2026 宽带低压 GaN 功放芯片](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 7.0/10

小米手机部、苏州能讯高能半导体与香港科技大学团队的论文入选第 72 届 IEDM 2026，这是该团队继去年首次亮相后连续第二年获得会议认可。团队称，其面向 6G U6G 候选频段（6.425–7.125 GHz）研发了宽带低压 GaN 射频功放芯片，在 10V 供电、连续波测试下实现 57%功率附加效率和 39 dBm 饱和输出功率，重点解决传统 GaN 功放电压较高、难以适配手机供电的问题。上述性能指标及“率先报道”说法来自小米相关披露，目前尚缺论文全文、完整测试条件和独立验证，也未公布芯片量产或终端导入计划。

telegram · zaihuapd · 12月16日 13:37

**「理解 6G 射频功放的关键」** 射频功放负责将射频信号放大至发射所需功率，而功率附加效率（PAE）衡量直流输入功率转化为射频输出功率的效率；手机应用尤其需要兼顾供电电压与功耗限制。此次研究面向 6.425–7.125 GHz 的 U6G 候选频段，并采用 GaN 工艺实现宽带低压功放；这是小米射频团队继去年首次亮相 IEDM 后连续第二年入选的论文成果。

**「降低 6GHz 手机功放的供电适配门槛」** IEDM 会议资料列出的两级低压 GaN MMIC 功放在 10 V 供电下覆盖 6.2–7.5 GHz，可覆盖 U6G 候选频段 6.425–7.125 GHz（n104），并给出典型线性增益 27 dB、39 dBm 饱和输出和 57% PAE；这为手机采用与终端供电相容的 6 GHz 功放提供了可评估的器件路径。射频团队若推进 6G/n104 原型，应同步验证 10 V 电源、带宽和热设计，但这些公开信息仍属于论文或会议层面的芯片指标，未提供量产或整机验证结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://compoundsemiconductor.net/article/126084/Extending_low_voltage_GaN_PAs_for_6GHz_handsets">Extending low voltage GaN PAs for 6GHz handsets</a></li>
<li><a href="https://iedm26.mapyourshow.com/8_0/sessions/session-details.cfm?ScheduleID=248">IEEE IEDM 2026 | 19-2 | 0.1-μm Y-gate Low-voltage GaN HEMT ...</a></li>
<li><a href="https://onebn.club/en/article/xiaomi-unveils-6g-radio-frequency-technology-at-iedm-2026">Xiaomi Unveils 6G Radio Frequency Technology at IEDM 2026</a></li>

</ul>
</details>

**标签**: `#6G`, `#GaN射频功放`, `#射频半导体`, `#IEDM 2026`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国银行股连续 12 日下跌并跌入熊市](https://www.cnbc.com/2026/12/16/bank-stocks-fall-for-12-days-as-yield-and-cyber-risks-mount.html) ⭐️ 8.0/10

美国银行股已跌入熊市：SPDR 标普银行 ETF（KBE）连续第 12 个交易日下跌，期间累计跌 13%，为 2025 年 4 月以来最差的 12 日表现，板块较近期高点回撤至少 20%。

rss · CNBC Finance · 12月16日 22:44

**「背景」** 两年期与 10 年期美债收益率差收窄，正抬高银行吸收存款的资金成本并挤压其靠贷款赚取的净利息收入；网络攻击可能中断支付或造成数据泄露，即使银行未直接遇袭，也会增加防护支出。美联储预计 2027 年至少再加息两次、每次 25 个基点，也令交易员担忧经济增长。

**「影响」** 高盛策略师 Rich Privorotsky 称，规模越小的企业客户和银行面临的结构性风险越大，而银行股持续疲弱也令投资者警惕对整体经济及股市的传导压力。

**标签**: `#Banking Stocks`, `#Bear Market`, `#Interest Rates`, `#Cybersecurity Risk`, `#Economic Growth`

---

<a id="item-finance-news-2"></a>
### [苹果据报与美光签署 85 亿美元内存协议](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 8.0/10

据 MacRumors 报道，苹果与美光达成 85 亿美元协议，美光将从 2028 年起在弗吉尼亚州为苹果未来 5G 调制解调器生产 LPDDR5X 内存，生产预计持续至下个十年。

telegram · zaihuapd · 12月16日 15:15

**「背景」** 该协议扩大了双方围绕苹果自研 5G 蜂窝调制解调器的合作，约 85 亿美元直接承诺用于从美光弗吉尼亚州马纳萨斯工厂采购配套内存产品。

**「影响」** 美光将额外投入至少 10 亿美元扩建工厂，使弗吉尼亚州投资总额超过 35 亿美元，项目预计支持逾 3100 个岗位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/">Micron and Apple expand partnership with American‑made memory</a></li>

</ul>
</details>

**标签**: `#苹果`, `#美光`, `#半导体供应链`, `#美国制造`, `#5G调制解调器`

---

<a id="item-finance-news-3"></a>
### [美国司法部称大行“去银行化”未违反联邦法律](https://www.cnbc.com/2026/12/16/jeanine-pirro-jpmorgan-chase-capital-one-debanking-trump.html) ⭐️ 7.0/10

美国司法部报告指，摩根大通、第一资本等五家大型银行在决定是否继续提供服务时考虑了客户的政治或宗教信仰，其中特朗普相关账户于 2021 年被两家银行终止；报告同时认定这些行为未违反联邦法律，是否设立新保护由国会决定。

rss · CNBC Finance · 12月16日 23:48

**「背景」** 这轮调查源自特朗普 2025 年 8 月签署的行政命令，要求监管机构审查银行基于政治或宗教信仰拒绝提供服务的做法；皮罗办公室（她自 2025 年 5 月起任哥伦比亚特区联邦检察官）于 2025 年 9 月先向摩根大通、第一资本和美国银行发出传票，2026 年 6 月又向摩根大通发出第二份传票，并向富国银行、花旗银行、道明银行和美国合众银行发出首批传票。报告中涉及特朗普账户的部分属较早的历史事件——两家银行是在 2021 年 1 月 6 日国会山事件后不久关闭其账户，摩根大通称相关信息数月前已由货币监理署（OCC）对外公开。

**「客户与监管影响」** 司法部称，被大型银行关闭账户的企业、宗教非营利机构和倡议团体曾遭遇资金中断、捐款损失，并需仓促寻找替代银行；被点名的五家银行还面临国会审查，并可能推动关于新增政治或宗教信仰客户保护规则的讨论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Jeanine_Pirro">Jeanine Pirro - Wikipedia</a></li>
<li><a href="https://www.zerohedge.com/political/watch-pirro-says-five-big-banks-debanked-americans-over-their-beliefs-and-it-was">Watch: Pirro Says Five Big Banks Debanked Americans... | ZeroHedge</a></li>
<li><a href="https://www.politico.com/news/2026/12/16/pirro-debanking-conservatives-allegations-01215112">Pirro decries alleged conservative ‘debanking’ — but says ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/jeanine-pirro-jpmorgan-chase-capital-one-debanking-trump.html">Pirro slams JPMorgan Chase, Capital One for debanking Trump ...</a></li>

</ul>
</details>

**标签**: `#debanking`, `#banking regulation`, `#JPMorgan Chase`, `#Capital One`, `#political discrimination`

---

<a id="item-finance-news-4"></a>
### [字节跳动披露豆包工作用户及企业收入数据](https://36kr.com/newsflashes/4114327120054018) ⭐️ 7.0/10

字节跳动 CEO 梁汝波在 2026 火山引擎 FORCE 原动力大会上称，豆包工作上线四个月后日活跃用户超过 1200 万，豆包工作与飞书企业客户合计年度经常性收入（ARR）超过 65 亿元。上述数据为公司自报，尚无分产品拆分、同期比较或独立验证，且 ARR 统计口径未明确。

telegram · zaihuapd · 12月16日 10:47

**「背景」** 豆包工作于 2026 年 8 月发布；字节跳动同时称，豆包工作与飞书累计使用超过 1 万亿 Token 的企业已超过 100 家。

**「企业客户的影响」** 使用飞书的企业可通过豆包工作让 AI 调用内部文档、表格、会议和群聊数据并推进任务，把协同办公数据转化为可执行的工作流；不过，65 亿元 ARR 仍是字节跳动管理层自报，统计口径尚未披露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cn.chinadaily.com.cn/a/202612/16/WS6b225446e4b0e14252fd1e29.html">Seedance 2.6发布、豆包工作上新，字节大模型业务ARR超500亿</a></li>
<li><a href="https://www.pai.com.cn/p/01m7rpfq61xgnhbdvc7tc29jqf">豆 包 工 作 日活突破800 万 企 业 客 户 ARR 超20 亿 元 - 电 商 派</a></li>
<li><a href="https://iot.ofweek.com/2026-09/ART-132200-8110-30705012.html">豆 包 边缘 化 豆 包 - OFweek物联网</a></li>

</ul>
</details>

**标签**: `#字节跳动`, `#豆包`, `#飞书`, `#企业人工智能`, `#ARR`

---