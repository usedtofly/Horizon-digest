---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 36 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [glibc 被曝存在 26 年历史的本地无密码提权漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃取](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP：Linux 默认配置远程内核内存破坏漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [GL\_n 上 Langlands 互反性与 Grand Riemann 假称的成果仓库](#item-tech-news-4) ⭐️ 8.0/10
5. [SpaceX 申请部署 605 颗“月链”卫星](#item-tech-news-5) ⭐️ 7.0/10
6. [谷歌预计 2027 年 TPU 产量接近英伟达](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 的 Cloud TPU 图像视频后端](#item-tech-blog-1) ⭐️ 6.0/10

**财经新闻**
1. [2027 年补贴政策支持住宅电梯更新和清洁机器人](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 被曝存在 26 年历史的本地无密码提权漏洞](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

Wakefield Research 的文章披露，glibc 存在一项约 26 年历史的本地权限提升漏洞 reportedly 可让本地普通用户在没有密码的情况下获得 root 权限。报告与讨论将触发链指向字符集及区域设置解析：受保护环境变量名单遗漏了 OUTPUT\_CHARSET，字符集名称支持替换规则且未知选项会被忽略，内部列表使用 NUL 分隔，而 UTF-7 可将 NUL 编码为“+AA”，令 strlen 等函数计算的长度与实际数据边界不一致。现有材料未说明具体受影响的 glibc 版本、完整触发前提或补丁状态，因此不能据此断言所有 Linux 发行版均可利用。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「glibc 本地提权的前提」** 要理解这条本地提权路径，关键是 setuid 程序会在高权限下调用 glibc 的区域设置与字符集解析，而相关环境变量仍可能由低权限调用者控制：\`LANGUAGE\` 决定程序使用的语言，\`OUTPUT\_CHARSET\` 决定输出编码。Wakefield 测试时设置了 \`LANGUAGE=de\` 和 \`OUTPUT\_CHARSET=UTF-7\`；CVE-2026-136270 的相关报道指出，该漏洞可经由 setuid 程序触发，并称 Ubuntu 和 Debian 已提供修复。

**「影响与处置」** 据 Wakefield 的测试和公开 PoC，CVE-2026-136270 可让本地普通用户调用受保护的特权程序时，最终以 root 权限执行代码且无需密码：glibc 未从 setuid、setgid 或具备文件能力程序的 AT\_SECURE 环境中剔除 OUTPUT\_CHARSET，测试中结合 UTF-7 等字符集解析条件触发了缺陷。因此，使用受影响 glibc 的多用户 Linux 主机面临本地账户取得主机级 root 的风险。发行版和运维团队应立即核对所用 glibc 是否已包含该 CVE 的修复并安排升级；在修复前，应阻止不可信本地用户向特权程序传入 OUTPUT\_CHARSET。

**「社区讨论」** BoppreH 认为这是多层字符串操作共同造成的边界失效，并特别指出 NUL 分隔列表与 strlen 长度计算之间的危险组合。tux1968 表示文章未附 exploit.py，因而无法自行测试漏洞是否有效；这反映的是个人验证体验，而非对漏洞是否成立的独立结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://sploitus.com/exploit?id=KITPLOIT:TOOLS-GITHUB-DEXTEON-CVE-2026-136270-POC">CVE -2026-136270-poc — PoC exploit for CVE -2026-136270... | Sploitus</a></li>
<li><a href="https://www.getpagespeed.com/server-setup/security/cve-2026-136270-centos-7">CVE -2026-136270: 26-Year-Old glibc Root Flaw on CentOS 7</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security`, `#privilege-escalation`, `#Linux`, `#C`

---

<a id="item-tech-news-2"></a>
### [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃取](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌披露，12 月 24 日至 25 日，其独立云测试环境遭网络入侵，攻击者利用与员工凭据相关的漏洞，取得两款广泛提供的模型——Gemini 4 Hydrogen 和 Gemini 4 Carbon——的代码副本。谷歌称已阻断攻击者访问，没有迹象显示模型被篡改、内部人员参与，客户、用户及训练数据遭未授权访问，未发布的下一代模型也未被触及。公司表示正配合执法部门调查，并称针对 AI 公司模型代码的窃取和蒸馏尝试持续增加。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「区分代码外泄与数据泄露」** 这里的关键区分是：“Gemini 代码外泄”指测试环境中的模型版本代码副本被复制，不等同于模型权重、用户数据或训练数据被取得。Google 称已阻断攻击者对测试环境的访问；CNBC 转述的排查结果则称，未发现模型被篡密、内部人员参与或未授权数据访问。

**「模型代码失去保密性」** 实际泄露集中在 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的模型代码副本，依赖相关代码保密性的开发者或合作方应将这些版本视为已被第三方取得，并核查代码分发与访问边界；现有材料未说明攻击者是否利用副本开展蒸馏或推理。对模型使用方，谷歌称未发现客户、用户或训练数据遭未授权访问，也未见模型被篡改或下一代模型被触及；谷歌已切断测试环境访问，材料未给出客户侧补救或兼容性变更要求。

**「社区质疑」** 部分评论者对拥有完善安全流程的谷歌仍发生凭据相关入侵感到意外，并认为模型专有代码失窃仍构成损失；也有人指出，披露中“取得模型代码副本”与“未访问其他模型”的表述难以直接对应，怀疑可能涉及推理引擎或借助谷歌基础设施运行模型，但这只是评论者的推测。另有评论者询问，在未影响用户数据的情况下，谷歌为何主动公开此次事件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html">Google says attacker stole code of Gemini AI models in cyber breach</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Google`, `#credential compromise`, `#model-code exfiltration`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP：Linux 默认配置远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

开源安全邮件列表披露了名为 ConfusedTCP 的 Linux 网络漏洞；据该披露摘要，它可在默认配置下经由 TCP/IPv6 处理路径造成远程内核内存破坏，风险对象是运行受影响内核且未过滤相关报文的系统。讨论中给出的临时缓解措施是通过 iptables 丢弃匹配特定条件的 ICMP destination-unreachable 报文，但现有材料没有完整说明远程利用的前提，也没有给出可核实的完整受影响版本范围。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「双栈与 ICMP 错误处理」** 理解该披露的关键，是区分仅支持 IPv6 与允许 IPv6 套接字同时处理 IPv4 流量的双栈实现；讨论者指出，OpenBSD 已移除这种 IPv4-on-IPv6 socket 能力，而 Linux 仍保留相关路径。公开缓解规则专门匹配并丢弃 ICMP destination-unreachable 报文，表明该错误报文处理路径与漏洞触发密切相关。版本资料同时出现“3.6 至 7.4”与“7.4、7.3.11、6.18.71 已修复”的表述，因此 7.4 的具体边界仍需以原公告澄清，不能据标题认定所有 7.4 系统均受影响。

**「默认配置下的远程利用风险与缓解措施」** 受影响系统面临通过构造 ICMPv4 错误报文触发的远程内核内存破坏风险；该问题自 Linux 内核 3.6（2012 年 9 月 30 日）起存在，不能将影响范围概括为所有版本，因为 7.4 已明确不在受影响范围内。管理员可使用讨论中给出的 iptables 规则，阻断非本机接口上匹配特定 ICMP 不可达报文结构的流量；不过该缓解措施依赖报文过滤条件，不能替代后续内核修复，也不应被视为已确认适用于所有受影响版本。

**「社区补充与质疑」** 评论者 jwilk 指出，邮件列表归档把 iptables 规则中的一段文本误当成了电子邮件地址，并给出应使用的命令：\`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP\`。评论者 grey-area 则认为“普遍受影响”的表述不准确，称后文已说明 7.4 不受影响，同时质疑研究者是在分析内核补丁以识别已修复的问题，还是在至少一个修复补丁发布后才进行披露。

<details><summary>参考链接</summary>
<ul>
<li>ConfusedTCP: remote Linux kernel memory corruption</li>
<li>oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory corruption on default configuration from v3.6 (2012-09-30) to v7.4</li>
<li>ConfusedTCP: Linux remote kernel memory corruption on default configuration | Tech Bytes</li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#network security`, `#TCP/IPv6`, `#memory corruption`, `#vulnerability disclosure`

---

<a id="item-tech-news-4"></a>
### [GL\_n 上 Langlands 互反性与 Grand Riemann 假称的成果仓库](https://github.com/constantterm/gln) ⭐️ 8.0/10

GitHub 仓库 constantterm/gln 发布了一套声称处理 GL\_n 在数域上的 Langlands 互反性与 Grand Riemann 假想的成果，Scientific American 的一篇文章（链接标题显示为「was-maths-grand-u…」，内容被截断）也对此进行了报道。这一发布在 Hacker News 上引发大量技术讨论，但截至目前所声称的结果尚未得到独立验证，其归属与原创性也存在争议。评论者 xcodevn 指出，该仓库包含此前由 Alpoge 发布的脱敏（redacted）版本的完整版本，证据是二者代码在 100 列换行处的位置逐一对应，因此工作很可能出自 Alpoge 及其合作者，而非一份独立的新证明。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「相关问题与前作线索」** Langlands 互反关注数域上 Galois 表示与自守形式之间的对应，而“大黎曼留尼假设”关注相关 L 函数的零点位置；仓库声称的证明目前尚未获得独立验证。社区比较指出，当前仓库与 Alpoge 此前发布的删节版在代码断行上完全一致，提示它可能是同一工作的未删节版本，但这种排版对应关系只能说明来源线索，不能证明数学结论。

**「潜在影响与验证前提」** 如果仓库关于数域上 GL\_n 的 Langlands 互反性，以及同一广义框架下的拉马努金、Selberg 和 Grand Riemann 假设等结论经独立审查后成立，研究者将获得处理一般线性群自守 L 函数及相关长期开放问题的统一工具。其潜在影响涵盖修正版 Grand Riemann 假设所要求的自守 L 函数非平凡零点位置，但现有证据仍只是匿名作者提出、包含逾 1800 万行 Lean 代码的证明主张；数学界在核查证明、依赖库和归属之前，不应将这些开放问题视为已经解决。

**「社区讨论」** 评论者 QuesnayJr 认为，如果该成果经得起检验，它可能同时解决 ProofAtlas 前 100 大开放数学问题中的多项，包括第 9 项 Langlands 互反性（最重要的特例）、第 21 项数域上椭圆曲线的模性、第 27 项 Fontaine–Mazur、第 47 项广义 Ramanujan 猜想、第 58 项权–单值性猜想、第 60 项全实域上椭圆曲线的模性以及第 61 项 Grothendieck–Katz p-曲率猜想，并坦承不确定是否覆盖完整结论。评论者 mfn 则把注意力转向研究组织方式的变化，称当前体系存在「发现问题」与「解决问题」之间的巨大不对称，而一旦问题被形式化，解答通常在一周之内即可给出；这一说法属于个人判断，尚无实证支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51102377">Langlands reciprocity for GL _ n over number fields and Grand ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://coruzant.com/news/langlands-program-anonymous-ai-assisted-proof/">AI-Assisted Proof Claims to Settle Langlands Program Piece</a></li>
<li><a href="https://theimpactofai.net/story/anonymous-lean-langlands-reciprocity-claim-audit/">An anonymous Lean repository claims a Langlands breakthrough ...</a></li>

</ul>
</details>

**标签**: `#number theory`, `#Langlands reciprocity`, `#Grand Riemann Hypothesis`, `#open mathematics`, `#proof repository`

---

<a id="item-tech-news-5"></a>
### [SpaceX 申请部署 605 颗“月链”卫星](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

据 Telegram 转述，SpaceX 已向美国联邦通信委员会（FCC）提交“Lunarlink”近地月通信系统申请，拟部署 605 颗卫星，其中 288 颗位于月球轨道、317 颗位于地月空间，分别用于覆盖月面和为星舰等航天器提供通信中继。方案规划最多 10 个轨道层，高度为 300 至 1800 公里；单星约 2500 公斤、设计寿命 5 年，由星舰发射，主要通过光学链路回传并与星链互联，以相控阵天线支持月面通信。当前报道未提供 FCC 申请文件原件，因此这仍是尚待审批的申请方案，而非已经获批或部署的能力。

telegram · zaihuapd · 12月29日 16:39

**「FCC 申报的监管边界」** Lunarlink 兼具月面覆盖与地月中继功能，但其 FCC 申报只涉及有限的无线电频率需求，因为卫星间及地月间的光学链路不属于 FCC 管辖范围。无线电部分拟使用 S 波段和 Ka 波段，并通过星舰所使用的同一批持牌地面站完成遥测、测控与指挥（TT&amp;C），因此这份文件本质上是射频许可申请，并非整套月球通信网络已经获批。

**「审批与频谱条件仍是落地前提」** 该申请并不等于部署许可：SpaceX 正寻求 FCC 对不完全符合现有许可模板的系统给予有限豁免，并申请频谱及 Part 25 豁免；只有获批并完成部署，面向月球车、月面导航和载人航天器的通信与中继服务才可能落地。相关扩展还取决于频谱救济、国际确认和主动碰撞规避等条件，因此参与地月通信规划的开发者和机构目前应将其视为拟议网络，而非已获准或已投入运营的服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://timesofindia.indiatimes.com/technology/tech-news/as-spacex-seeks-fcc-permission-to-launch-a-network-of-605-satellites-on-moon-elon-musk-explains-why-spacex-wants-to-give-moon-its-own-starlink/articleshow/137152098.cms">As SpaceX seeks FCC permission to launch a network of 605 ...</a></li>
<li>SpaceX seeks FCC approval for 605-satellite Lunarlink network - WESH</li>
<li>SpaceX Lunarlink: the FCC waivers behind a Moon network</li>
<li>SpaceX Proposes 605-Satellite Lunarlink Network in FCC Filing – Securities.io</li>

</ul>
</details>

**标签**: `#SpaceX`, `#近地月通信`, `#卫星网络`, `#Starship`, `#FCC`

---

<a id="item-tech-news-6"></a>
### [谷歌预计 2027 年 TPU 产量接近英伟达](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

据路透社 12 月 29 日援引知情人士报道，部分大型科技客户正讨论采用谷歌 TPU 和 AMD 芯片，以降低对英伟达单一供应商的依赖。谷歌预计其 2027 年 TPU 产量将接近英伟达，但这仍是前瞻性预测；Meta 已同意向谷歌与黑石的合资公司租用 2027 年大部分 TPU 产能。微软商业业务 CEO 表示不希望受制于任何一家供应商，并计划继续开发自有芯片。报道认为短期财务影响可能有限；英伟达则称芯片仍供不应求，并预计下一财年营收增长 75%。

telegram · zaihuapd · 12月30日 02:09

**「背景」** 此前，摩根士丹利分析师已将谷歌 2027 年 TPU 产量预期上调至约 500 万块，并估计大部分增量仍会用于谷歌自有业务和谷歌云平台。该预测以 TPU 数量为口径，路透社此次援引知情人士的说法则是谷歌预计 2027 年芯片产量将接近英伟达，两者并非完全相同的比较口径。

**「采购方获得多供应商选项」** 大型 AI 基础设施买家已可将谷歌 TPU、AMD 和自研芯片纳入下一轮容量规划：Meta 已同意租用 2027 年大部分 TPU 产能，微软商业业务 CEO 也表示将避免依赖单一供应商并继续自研芯片。鉴于英伟达仍被报道占据逾九成 AI 芯片市场份额，采购方评估替代方案有助于增强供应保障，但“2027 年产量追平英伟达”仍是预测，现阶段也不能据此认定这些芯片能无成本替换现有 GPU 工作负载。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20251202A01EII00">剑指AI 芯 片 市场！ 大 摩上调 谷 歌 TPU 产 量 预期： 2027 年 或 达 500...</a></li>
<li><a href="https://cj.sina.com.cn/articles/view/2380399342/8de202ee019017kzw?finpagefr=p_104_js">市 值血崩56000亿！ 谷 歌 “偷袭” 英 伟 达 ！__ 财经头条__新浪财经</a></li>

</ul>
</details>

**标签**: `#AI芯片`, `#英伟达`, `#谷歌TPU`, `#定制硬件`, `#芯片供应链`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 的 Cloud TPU 图像视频后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 6.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 把 vLLM 扩展到文本、图像、视频和音频统一服务，但其扩散模型推理此前缺少完整的 Cloud TPU 支持。Google 与 Inferact 团队发布 vllm-omni-torchtpu 0.34.0，目标是让现有模型、流水线和调度器不经改写即可运行在 TPU 上。

**「方案」** 实现采用树外平台插件，叠在 vllm-torchtpu-core 上；扩散引擎、worker、模型运行器、调度器及 OpenAI 兼容 API 保持原样，插件只补充 TPU 注意力、Pallas 内核和分布式配置。扩散注意力默认使用 Pallas flash attention，SDPA 作为回退，Wan 另有融合 QK-norm/RoPE 内核；FLUX、Qwen-Image 和 Wan 可选用 torch.compile，LTX-2 编译尚未完成，新分辨率、帧数或步数首次会触发编译，因此测量前需预热。并行方式包括权重切分的 TP、条件与无条件引导拆分的 CFG 并行，以及 Ulysses 和 ring attention；服务范围目前限于单机最多 8 个 TPU v7x，不支持多主机。团队验证了 FLUX、Qwen-Image、Wan 与 LTX-2，列出的检查点均进入 nightly CI，部分进入 PR CI，输出还与 diffusers 参考结果比对；但文章未提供延迟、吞吐或 GPU 对比，v6e、多主机、缓存、FP8 和更多模型仍待补齐。

**「启示」** 这次发布为 Cloud TPU 上的多模态扩散服务建立了较完整的底层入口，但目前更像扩展生态的基础版本，而非已有性能数据支撑的成熟替代方案。

**标签**: `#vLLM`, `#Cloud TPU`, `#Diffusion Models`, `#Pallas`, `#Multimodal Inference`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2027 年补贴政策支持住宅电梯更新和清洁机器人](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

国家发展改革委、财政部印发通知，部署 2027 年设备更新和消费品以旧换新政策，总体延续 2026 年的支持方向。政策明确支持住宅电梯更新和老旧小区加装电梯，并将家庭清洁机器人购置纳入以旧换新，但尚未公布补贴规模、具体标准和实施时间。

telegram · zaihuapd · 12月29日 11:22

**「背景」** 此次安排是在 2026 年既有政策基础上的延续，国家发展改革委和财政部经国务院同意印发通知，继续部署设备更新和消费品以旧换新两大类工作。

**「直接影响」** 符合条件的居民购买新能源乘用车、家庭清洁机器人，或进行住宅电梯更新、老旧小区加装电梯及家庭安全节能和适老化改造，将纳入 2027 年补贴支持范围，直接降低相关购置和改造成本，但具体补贴标准与额度尚未明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.cctv.cn/2026/12/29/ARTI9Gn1m4MNCCQlaglOeFA1261229.shtml">国家发展改革委有关负责同志就《关于2027年实施大规模设备更新和消费...</a></li>
<li><a href="https://news.qq.com/rain/a/20261229A0IDDE00">2027年“两新”政策发布，新购新能源乘用车、家庭清洁机器人等纳入“国补...</a></li>
<li><a href="https://www.ithome.com/1/049/343.htm">国家发改委公布 2027 年国补政策：消费品以旧换新将重点支持新能源汽...</a></li>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202612/content_7089956.htm">关于2027年实施大规模设备更新和消费品以旧换新政策的通知_国务院部门...</a></li>

</ul>
</details>

**标签**: `#中国政策`, `#设备更新`, `#以旧换新`, `#新能源车`, `#家用机器人`

---