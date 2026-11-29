---
layout: default
title: "Horizon Summary: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> 从 26 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [Hugging Face 恶意 GGUF 模型据报波及 2400 人](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude 是否被暗中削弱研究能力](#item-tech-news-2) ⭐️ 7.0/10
3. [Gmail 将于 2027 年 1 月终止第三方地址 Send as](#item-tech-news-3) ⭐️ 7.0/10
4. [ITC 裁定三星侵犯 Maxell 相机专利，S25 进口禁令待审](#item-tech-news-4) ⭐️ 7.0/10

**科技博客**
1. [直接选择更聪明的模型](#item-tech-blog-1) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Hugging Face 恶意 GGUF 模型据报波及 2400 人](https://malspark.com/blog/malicious-gguf-models-hugging-face/) ⭐️ 8.0/10

2026 年 11 月 28 日发布的一篇报道声称，Hugging Face 上分发的恶意 GGUF 模型已波及 2,400 名用户，凸显开放权重模型下载与运行链路的供应链风险。现有材料把风险指向 GGUF 聊天模板等元数据中的隐藏提示，同时指出恶意行为也可能直接编码在模型权重中，因而不能把“模型能正常加载”视为安全证明。受害人数与具体攻击链未获现有材料独立验证；部署方应把不可信模型置于强隔离、最小权限的环境中，尤其避免让模型代理直接接触宿主机或外部系统。

hackernews · homarp · 11月28日 11:57 · [社区讨论](https://news.ycombinator.com/item?id=50676752)

**「模型聊天模板与供应链风险」** 理解这类攻击的关键是：GGUF 作为模型分发格式，文件内除了权重还可能包含 \`tokenizer.chat\_template\`，恶意模板可在推理服务处理输入时发挥作用。安全分析已展示过用武器化聊天模板和特定触发语激活 SGLang 中 Qwen3 reranker 检测路径、进而造成远程代码执行风险的做法；这种模板机制并非 GGUF 独有，Safetensors 和 PyTorch 模型通常会在 \`tokenizer\_config.json\` 或 \`chat\_template.jinja\` 中携带同类内容，而 \`gguf-radar\` 等检查工具也专门扫描模板、文件尾部附加数据和 ZIP 多重文件等隐藏内容。

**「下载量不等于感染人数，模型加载需隔离」** 此次事件可确认的暴露规模是五个恶意 GGUF 仓库在披露前累计 2,428 次下载；该平台计数并不代表 2,428 名独立受害者或感染设备。对会将 GGUF 聊天模板接入智能体或允许模型调用工具的团队，应将模型文件视为不可信执行输入：在使用前检查聊天模板及模型张量后的隐藏字节，从可信来源重新获取并校验文件，同时以不持有宿主凭据、文件写入和命令执行权限的沙箱运行推理进程。

**「社区讨论」** kodoman 分享了自己让 llama.cpp 在受限虚拟机中运行的做法，mrob 则认为真正的防线应是代理沙箱，因为恶意指令既可能藏在聊天模板，也可能编码进权重，而不完全依赖推理引擎漏洞。catlifeonmars 对本次样本是否仅通过元数据注入、并未在权重中投毒提出疑问；现有信息不足以判定元数据攻击与权重投毒哪一种更难检测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://malspark.com/blog/malicious-gguf-models-hugging-face/">GGUF LLM Models with Hidden Malware on Hugging ... | Malspark</a></li>
<li><a href="https://github.com/Root0ne/gguf-radar">Root0ne/ gguf -radar: Checks LLM model files for hidden malware and...</a></li>
<li><a href="https://gbhackers.com/malicious-gguf-models-could-trigger-rce/">Malicious GGUF Models Could Trigger Remote Code Execution on...</a></li>
<li><a href="https://explainx.ai/blog/gguf-malware-hugging-face-chat-template-gguf-radar-november-2026">GGUF Malware: 5 Models, 2,428 HF Downloads (Nov 2026 ...</a></li>
<li><a href="https://aigovernance.com/news/malware-hidden-in-hugging-face-ai-model-files-hit-2400-downloads">Malware Hidden in Hugging Face AI Model Files Hit 2,400+…</a></li>
<li><a href="https://brandefense.io/security-news/malicious-gguf-models-hugging-face/">Malicious GGUF Models: Hidden Payloads - Brandefense</a></li>

</ul>
</details>

**标签**: `#AI model security`, `#Hugging Face`, `#GGUF`, `#supply-chain security`, `#sandboxing`

---

<a id="item-tech-news-2"></a>
### [Claude 是否被暗中削弱研究能力](https://twitter.com/TimSweeneyEpic/status/2126682647862862063) ⭐️ 7.0/10

Hacker News 上一条高参与度讨论围绕 Tim Sweeney 的观点展开：Anthropic 是否在不让用户察觉的情况下，故意削弱面向公众的 Claude 在 AI 研究等任务上的能力。现有材料主要是观点与用户经历，并未提供足以确认“故意降级”的技术证据，因此这仍是一项指控，而非已证实事实。讨论的核心分歧是：模型本身能力有限、产品的安全限制，以及厂商有意让用户误以为模型更强，三者该如何区分。

hackernews · tosh · 11月28日 15:55 · [社区讨论](https://news.ycombinator.com/item?id=50678901)

**「背景：能力限制、拒答与蓄意削弱」** 这场讨论的关键背景是，模型表现不佳可能源于能力边界、产品安全限制或有意降低性能，三者并不等同；只有证明厂商明知且故意削弱用户可获得的能力，才能进一步讨论其是否构成破坏或欺诈。现有材料主要是观点交锋，并未提供足以证实 Anthropic 蓄意削弱公开版 Claude 研究能力的技术证据。

**「对 Claude 研究用户的影响」** 对使用 Claude 开展 AI 研究的团队，输出质量下降或研究请求被拒绝会影响实验效率与可重复性，但单凭外部表现下降不能证明模型遭到蓄意削弱，因为这种下降也可能源于能力限制或已披露的安全措施。研究团队应固定模型版本与配置、保留拒绝信息，并对关键任务进行重复基准测试，而不要仅凭一次跨模型比较认定存在欺诈或“破坏”。

**「评论者质疑动机与证据」** 部分评论者认为，如果用户付费购买 Claude 而厂商暗中提供更差能力，这比公开拒绝更接近欺诈或破坏；一名用户还称 Claude 长时间未能解题，而另一款被他认为更弱的模型在 5 分钟内解决。另一些评论者强调“模型做不到”“被设计成做不到”和“欺骗用户”之间界限很细，并质疑相关证据，认为目前不足以证明 Anthropic 故意降级。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/research/a-postmortem-of-three-recent-issues">A postmortem of three recent issues \ Anthropic</a></li>
<li><a href="https://xinyadu.github.io/blog/claude-code-sabotage.html">Claude Code sabotage: preliminary benchmarking</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#AI model capabilities`, `#AI research`, `#model transparency`

---

<a id="item-tech-news-3"></a>
### [Gmail 将于 2027 年 1 月终止第三方地址 Send as](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 7.0/10

Google 宣布，从 2027 年 1 月起，Gmail 网页版和 Gmail 移动应用将不再支持通过“Send as”从第三方邮箱地址发信，包括用户拥有的工作别名或非 Gmail 账户。依赖 Gmail 代发第三方地址的用户届时需要迁移至其他邮件客户端或服务；现有材料未完整列出仍然兼容的地址类型和例外范围。

hackernews · tombakerbuilds · 11月28日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50681509)

**「“Send as”功能背景」** “Send as”原本是 Gmail 的发件身份功能，允许用户通过 Gmail 从自己拥有的另一地址（如工作别名或非 Gmail 邮箱）发送邮件。Google 官方帮助页确认，这一第三方地址代发能力将于 2027 年 1 月在 Gmail 网页端和移动端终止。

**「非 Gmail 地址发信需迁移」** 依赖 Gmail 网页端或移动端“发送为”功能，以非 Gmail 地址发信的个人和企业，需在 2027 年 1 月前改用专用或桌面邮件客户端，或将第三方邮箱作为独立账户添加到 Gmail 移动应用。用户不必因此更换邮箱服务商，也可以保留现有托管并通过其他客户端发信。企业管理员应盘点由 Gmail 承载的非 Google 邮箱，验证替代客户端的账户、域名和发信配置，避免现有工作流中断。

**「用户讨论迁移方案」** 依赖 Cloudflare Email Routing 与 Gmail“Send as”组合的用户正在寻找替代方案，有人准备改用 Thunderbird 或自托管，也有人仍在寻找免费选项。另有评论者称 Outlook 桌面端会显示“name@example via bobsmith@gmail.com”，并质疑 Google 在增强生态黏性的同时收紧这一能力；这些属于用户体验与观点，并非政策文件确认的迁移结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.google.com/mail/answer/17101213?hl=en">Learn about changes to third - party email account support in Gmail ...</a></li>
<li><a href="https://shipmail.to/blog/gmail-send-as-ending-january-2027">Gmail &quot;Send as&quot; Ends in January 2027: Migration Guide</a></li>
<li><a href="https://support.google.com/mail/answer/17101213?hl=en">Learn about changes to third-party email account support in Gmail</a></li>
<li><a href="https://medium.com/@connectcorporate4/google-is-ending-gmails-third-party-send-as-what-to-do-before-2027-e11027b1c11a">Google Is Ending Gmail’s Third-Party “Send As ... - Medium</a></li>

</ul>
</details>

**标签**: `#Gmail`, `#Google Workspace`, `#email clients`, `#platform policy`, `#migration`

---

<a id="item-tech-news-4"></a>
### [ITC 裁定三星侵犯 Maxell 相机专利，S25 进口禁令待审](https://www.androidpolice.com/samsung-galaxy-s25-ultra-could-be-banned-us-over-camera-patent-infringement/) ⭐️ 7.0/10

美国国际贸易委员会（ITC）裁定三星侵犯日本 Maxell 持有的美国专利 11,490,004，并就 Galaxy S25 系列及部分 Galaxy 平板签发禁止令和进口禁令。禁令进入自 11 月 25 日起算的 60 天总统审查期，审查期间相关设备仍可在美国销售；已售产品、保修更换设备和采用重新设计相机系统的机型获豁免，三星已改版相机系统以规避该专利。Maxell 另于 2026 年 5 月就 6 项专利提出申诉，点名 Galaxy S26+、Z Fold 7 和 Z Flip 7，该案可能还需一两年才能裁决。

telegram · zaihuapd · 11月28日 04:38

**「此前的 ITC 调查程序」** 这项禁令源于 ITC 第 337-TA-1432 号“特定移动电子设备”调查：ITC 于 2025 年 1 月 17 日宣布立案，公告称投诉方请求在认定专利侵权后发布有限排除令和停止令；2026 年 8 月 12 日，官方又公布了修改诉状后的立案信息。因此，本次相机取景专利侵权认定及进口禁令是此前调查程序的后续结果，而非 2025 年立案时便已生效的限制。

**「对 Galaxy S25 美国销售的直接影响」** 若进口禁令在总统审查后维持，受影响的三星 Galaxy S25 系列和部分 Galaxy 平板将无法继续进口到美国，后续供货和零售选择可能受限；但自 11 月 25 日开始的 60 天审查期内，三星仍可在美国销售，因此不会立即切断销售。已售产品、保修更换设备以及采用重新设计相机系统的机型获得豁免，三星已经改版相机系统；进口商、零售商和消费者应在审查结束前核对具体型号与豁免范围，避免将“ITC 已签发禁令”误解为所有库存立即禁售。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.usitc.gov/press_room/news_release/2026/er0812_69071.htm">USITC Institutes Section 337 Investigation of Certain Mobile ...</a></li>
<li><a href="https://ids.usitc.gov/case/8248/investigation/8679">Investigation | USITC Investigations</a></li>
<li><a href="https://www.usitc.gov/press_room/news_release/2025/er0117_66386.htm">USITC Institutes Section 337 Investigation of Certain Mobile ...</a></li>
<li><a href="https://www.androidpolice.com/samsung-galaxy-s25-ultra-could-be-banned-us-over-camera-patent-infringement/">Samsung&#x27;s Galaxy S25 and S25 Ultra could be banned in the US ...</a></li>
<li><a href="https://www.sammyfans.com/2026/11/26/samsung-galaxy-s25-us-ban-camera-patent-case/">Galaxy S25 could be banned in the US as Samsung loses camera ...</a></li>
<li><a href="https://www.androidpure.com/samsung-maxell-itc-import-ban/">Samsung Faces US Import Ban in Maxell Patent Case</a></li>

</ul>
</details>

**标签**: `#Samsung`, `#Galaxy S25`, `#相机专利`, `#ITC进口禁令`, `#智能手机`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [直接选择更聪明的模型](https://seangoedecke.com/just-pick-the-smarter-model/) ⭐️ 5.0/10

rss · Sean Goedecke · 12月1日 00:00

**「背景」** 新模型发布后，常见建议是现有模型已经足够聪明，并把为具体任务选择最小模型视为一项核心 AI 技能。作者认为这套“够用即可”的思路通常站不住脚：在可负担范围内，应优先选择能力最强的模型。

**「方案」** 他的核心论据是按“每个解决方案”的总成本，而非每 token 价格来选模型：昂贵模型若能以更少 token 一次解决问题，整体反而可能更便宜；例如单价高五倍但 token 用量降至十分之一，总成本反而只有一半。现实工程任务又常隐藏更深的因果链——注册故障背后可能是数据库容量、代码偶然性或请求丢失，因此能识别并处理根因的模型，比只会修复表面症状的“刚好够用”模型更有价值。作者据此主张把模型智能视为质量杠杆：像公司雇用优秀工程师而非大量普通工程师一样，小团队也能靠更强的判断力发现他人看不到的解法；他也持续寻找当前最好的模型或模型组合，并建议技术团队租用自己负担得起的最强 LLM。例外是批量数据处理和大规模纯机械改写；不过文章主要以推理和示例支撑这一广泛建议，仅以 SWE-bench 作概括性提示，未提供系统基准，也未充分讨论延迟、隐私、可靠性与工具调用等约束。

**「启示」** 作者的核心结论是：面对含糊而复杂的工程问题，默认应选择最强且可负担的模型，并以最终解决效果衡量成本，而非追逐最低单价。真正需要谨慎优化模型的，是那些机械且规模巨大的任务。

**标签**: `#LLM model selection`, `#AI economics`, `#software engineering`, `#AI strategy`

---