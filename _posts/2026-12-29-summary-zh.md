---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 35 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 注册表遭入侵，用户需核验软件包完整性](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 密集修复并回应经典密码不确定性](#item-tech-news-2) ⭐️ 8.0/10
3. [中国首部人工智能法草案首次提请审议](#item-tech-news-3) ⭐️ 8.0/10
4. [Cacti 认证绕过漏洞可创建管理员账户](#item-tech-news-4) ⭐️ 8.0/10
5. [Morris Worm 原始源代码公开](#item-tech-news-5) ⭐️ 7.0/10
6. [Starlink 用户终端黑客研究与漏洞处置](#item-tech-news-6) ⭐️ 7.0/10
7. [DeepSeek 工程师随笔引发译文与文化争论](#item-tech-news-7) ⭐️ 7.0/10
8. [Linux man-pages 因资金短缺停止维护](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [vime v0.4.0：跨硬件异步强化学习训练](#item-tech-blog-1) ⭐️ 7.0/10

**财经新闻**
1. [2026 年市场回顾：AI、油运与美联储转向](#item-finance-news-1) ⭐️ 8.0/10
2. [长鑫存储被移出美国“中国军事企业”名单](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 注册表遭入侵，用户需核验软件包完整性](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy 官方软件包注册表据称遭到重大入侵，文章将攻击日期标为 12 月 7 日；直接或通过镜像、缓存下载过 collection 或 role 的组织均可能受到影响。自 12 月 7 日以来安装过相关软件包的用户，应核验已安装 collection 和 role 的完整性，并检查其版本、来源及安装路径。当前材料未提供受影响软件包清单、恶意载荷特征、修复状态或具体核验命令，因此无法确认事件影响范围或是否已经解决。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 生态中分发集合（collections）和角色（roles）的官方包注册表，因此此次事件属于上游依赖分发环节的供应链安全风险。相关核查将 2026 年 12 月 7 日列为检查起点，涵盖从官网、镜像、缓存或 CI/CD 流水线获取的集合，并建议在再次运行 playbook 前核验其完整性。

**「用户需立即核验暴露」** 凡自 2026 年 12 月 7 日以来通过 Ansible Galaxy、镜像或缓存获取过 collection 或 role 的组织，都应盘点已安装组件的名称、版本、路径、来源和获取日期，并核对包完整性；StepSecurity 表示已恢复攻击者上传内容并核验了 1,026 个 collection 版本。攻击者的目标还包括 Galaxy 凭据和用户的 GitHub OAuth 令牌，因此团队还需检查这些凭据的暴露情况，对可能被盗用的令牌或账户凭据执行撤销或轮换。

**「社区关注供应链风险」** 评论者认为包管理器仓库正面临特别高的供应链风险；一名用户表示，原先关于盘点已安装 collection、role 及其版本、路径、来源和日期的说明已无法找到，并已向 Ansible 论坛重新发布核验方法。这些内容属于社区的风险判断与补救行动，不代表受影响范围已获独立确认。

<details><summary>参考链接</summary>
<ul>
<li>Ansible Galaxy breach: what we know and how to check your collections</li>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://www.stephane-robert.info/en/post/ansible-galaxy-compromised/">Ansible Galaxy breach: what we know and how to check your ...</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#ansible`, `#package-registry`, `#open-source`, `#security-incident`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 密集修复并回应经典密码不确定性](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 带来一批密集的缺陷修复，其中部分具有安全影响；项目称，从 10.6 到 10.7 的 2.5 个月内提交量超过 2025 年全年。这是 OpenSSH 首次回应经典密码体系的不确定性，材料明确提到有限域密码以及 256 位素数字段上的椭圆曲线密码，并开始调整相关密码学使用策略。现有摘录未列出具体缺陷编号、修复范围、完整兼容性要求或各发行版的可用性，因此不能据此判断升级影响。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「版本演进背景」** 上一版 OpenSSH 10.6 已包含一项针对使用 musl libc 且禁用 PAM 的 Linux 系统的关键安全规避措施，并合入便携版 V\_10\_6 稳定分支中的修复。OpenSSH 10.7 延续这一安全修复基线；发布说明称，从 10.6 到 10.7 的约 2.5 个月内提交的变化超过 2025 年全年，并首次回应有限域密码及 256 位素数字段椭圆曲线等经典密码体系所面临的不确定性。

**「升级前需审计 ssh-keygen 默认值变更」** 计划升级 OpenSSH 10.7 的运维与开发团队需要先审计自动化脚本：据第三方分析报道，10.7 将 ssh-keygen 的默认密钥类型改为 ECDSA P-384，并重排了签名与密钥交换算法的默认顺序，因此依赖默认行为生成主机密钥、解析 ssh-keygen 输出或写死算法名称的脚本可能改变行为，或与旧版本客户端/服务端出现协商失败，建议在测试环境对比 keygen 输出与握手协商结果后再上线。此外，发布方说明该版本集中修复了大量具有安全影响的缺陷，这类保护只有在完成补丁升级后才会生效，以 OpenSSH 作为入口对外暴露的服务应尽快升级并做回归验证。需要注意不要把抗量子能力当成已经交付：OpenSSH 官方页面仍把后量子签名算法列为将来计划加入的支持，社区讨论中提到的 Ubuntu 24.04 后量子 PPA 与 openssh-pq 属于第三方预览方案，并不等同于 10.7 的官方能力。

**「社区讨论」** 评论者对 SSH 层逐步放弃压缩表示欢迎，认为这既符合职责分离，也可避免潜在的密码学副作用；另有评论者提到 Ubuntu 24.04 LTS 的后量子加密预览 PPA，其中可安装版本为 10.6p2 的 openssh-pq，但这一信息未获独立核验。关于 ECDSA nonce 复用，评论者推测 Linux 启动期 urandom 初始化改进可能降低风险，同时询问 virtio-rng 等运维措施是否仍然必要；也有人希望找到适合小型部署和 Tailscale、仅保留现代协议且无需旧版兼容的精简 OpenSSH 实现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/releasenotes.html">OpenSSH : Release Notes</a></li>
<li><a href="https://dev.to/chenyuan20509/openssh-107-changed-ssh-keygens-default-to-ecdsa-p-384-what-breaks-in-scripts-configs-and-1a02">OpenSSH 10.7 Changed ssh-keygen&#x27;s Default to ECDSA P-384 ...</a></li>
<li><a href="https://www.openssh.org/pq.html">OpenSSH: Post-Quantum Cryptography</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#network security`, `#cryptography`, `#post-quantum cryptography`, `#software infrastructure`

---

<a id="item-tech-news-3"></a>
### [中国首部人工智能法草案首次提请审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》于 12 月 28 日首次提请十四届全国人大常委会第二十六次会议审议，目前仍是草案，尚未正式生效。草案共 6 章 81 条，覆盖人工智能发展、治理和国际合作，并为各行业应用预留制度空间。其拟建立统筹发展与安全的协调机制、覆盖全生命周期的安全风险防治体系，以及分级分类和动态适应的监管机制，同时明确不履行安全义务、导致安全风险或严重后果等行为的法律责任。

telegram · zaihuapd · 12月28日 08:18

**「草案尚处首次审议阶段」** 理解此次进展的关键，是区分“提请审议”与“法律生效”：此次进入全国人大常委会程序的是《中华人民共和国人工智能法（草案）》首次审议稿，而非已经通过的法律。草案共 6 章 81 条，拟在统筹发展与安全的原则下建立全生命周期风险防治、分级分类和动态适配的监管框架，最终条文及实施安排仍可能随审议而调整。

**「AI 合规要求仍待配套规则明确」** 对人工智能开发者和部署单位而言，草案若最终通过，安全义务将纳入全生命周期风险防治及分级分类监管框架，未履行安全义务并造成风险或严重后果可能引发法律责任。不过，目前该草案仅处于初审阶段，具体适用主体、风险分级标准、执法口径和生效时间尚未确定，企业不宜将其视为已经生效的现行合规要求，应持续关注后续审议及配套规则。

<details><summary>参考链接</summary>
<ul>
<li>构建安全风险防治体系，中国人工智能法草案提请初次审议_新浪财经_新浪网</li>
<li>人工智能法草案提请审议，发展和治理并重|法律|智能体|人大常委会法制_网易订阅</li>
<li>AI法草案交人大初审 倡建分级分类监管 - 20261229 - 中国 - 每日明报 - 明报新闻网</li>

</ul>
</details>

**标签**: `#人工智能监管`, `#中国立法`, `#AI安全治理`, `#科技政策`

---

<a id="item-tech-news-4"></a>
### [Cacti 认证绕过漏洞可创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 网络监控工具被曝存在一项评分为 9.8 的认证绕过漏洞：在特定 nginx 配置将未经文件存在性检查的请求直接交给 PHP-FPM 时，未登录攻击者可创建永久管理员账户。公告称 Cacti 1.2.0 至 1.2.31 均受影响，目前尚无修复版本且概念验证代码已公开；研究人员在实验室完成复现，但暂无确认的攻击案例。该问题以 GHSA-qpc4-4j9q-wc9g 跟踪，尚未分配 CVE 编号。公告建议限制相关端点访问、为 PHP 位置添加文件存在性检查或设置 cgi.fix\_pathinfo=0，并审查管理员账户和 SNMP 字符串；研究人员称共有三种配置可阻止攻击。

telegram · zaihuapd · 12月28日 13:57

**「漏洞触发前提」** 这一漏洞能否触发，取决于 nginx 与 PHP-FPM 的路径处理组合：nginx 的 PHP 位置若未先检查目标文件是否存在，就可能把请求继续交给 PHP-FPM；当 PHP 的 \`cgi.fix\_pathinfo=1\` 时，路径信息解析还可能使不存在的路径被当作 PHP 脚本处理。公告据此将暴露条件限定为特定部署配置，并非意味着所有 Cacti 实例都会受到影响。

**「Cacti 部署风险与处置」** 在 Cacti 1.2.0–1.2.31 部署于 nginx + PHP-FPM、且 PHP 位置未先检查文件是否存在的实例中，攻击者可能无需登录即可创建永久管理员账户，留下持久的管理员级访问入口；该问题的 CVSS 3.1 评分为 9.8，但截至公告时尚无已确认攻击案例。管理员应立即限制相关入口访问、在 PHP location 中加入文件存在性检查或设置 \`cgi.fix\_pathinfo=0\`，审查管理员账户和 SNMP 字符串，并跟踪 GHSA-qpc4-4j9q-wc9g；目前尚无修复版本。

<details><summary>参考链接</summary>
<ul>
<li>Cacti Auth Bypass Creates Admin Account (GHSA-qpc4-4j9q-wc9g) | Ostorlab</li>
<li>Cacti Authentication Bypass: Exposure and Fix (Video) - Phoenix Security</li>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>
<li><a href="https://siberhavadis.com/siber-guvenlik-haber/cacti-ghsa-qpc4-4j9q-wc9g-nginx-kimlik-dogrulamasiz-yonetici/">Cacti Güvenlik Açığı GHSA - qpc 4 - 4 j 9 q - wc 9 g | Siber Havadis</a></li>

</ul>
</details>

**标签**: `#Cacti`, `#nginx`, `#PHP-FPM`, `#认证绕过`, `#安全漏洞`

---

<a id="item-tech-news-5"></a>
### [Morris Worm 原始源代码公开](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

在 Morris Worm 出现 38 年后，一项源码考古工作找回了被发布者称为“原始”的源代码，并以“Morris Worm Source Code Release”为名发布到 Internet Archive，研究者和公众现在可以直接查看实际代码。这为研究 1988 年蠕虫的实现提供了重要材料，但现有材料没有交代代码从何处恢复、如何验证完整性以及发布是否获得授权。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「源代码已有留存，原始档案首次公开」** 莫里斯蠕虫的源代码此前并非完全失传：Computer History Museum 保存有一张含有该蠕虫源代码的软盘。此次发布建立在 Internet Archive 二十多年来收集并保存恶意软件等数字文化资料的工作之上；作者与该机构合作，将原始源代码、二进制文件及相关文件首次公开置于 archive.org。

**「原版源码公开，安全研究可核对 1988 年既有分析」** 原版源码的公开释放让安全研究者第一次能够直接比对原始代码与 1988 年那些不完整甚至相互矛盾的分析报告，纠正长期被沿用的错误结论，并可把 archive.org 上的发布副本与计算机历史博物馆保存的原始软盘版本相互印证。不过其来源链条尚未澄清：有社区评论者质疑作者取得这些档案的渠道与是否获得授权，并指出文章始终未联系到该蠕虫的作者 Robert T. Morris，因此这份源码副本在获得独立佐证之前，仍应作为待核验的参考资料而非定论。

**「来源与调查完整性引质疑」** 评论者找到了 Internet Archive 上的实际源码发布页，但也批评文章“AI 内容膨胀”、调查不够完整。读者进一步追问作者为何未联系蠕虫作者 Robert T. Morris、是否向相关美国政府机构申请 FOIA，以及关键档案的来源和授权为何没有披露；这些属于评论者提出的疑问，而非已经核实的缺失事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm&#x27;s original source code, after ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm&#x27;s original source code, after ...</a></li>

</ul>
</details>

**标签**: `#malware history`, `#source-code archaeology`, `#computer security`, `#Morris Worm`

---

<a id="item-tech-news-6"></a>
### [Starlink 用户终端黑客研究与漏洞处置](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

SpaceX Starlink 用户终端的一项安全研究在 40C3 2026 演讲中公开，内容涵盖终端入侵、漏洞披露及修复协调，面向关注嵌入式安全和网络协议的研究者与开发者。现有材料未说明受影响终端型号、漏洞编号、利用前提、修复版本或是否遭到实际利用，因此无法据此判断普通用户是否需要更新设备。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「Starlink 终端利用链的技术前提」** 研究者称这次“远程完整链利用”的前提是攻击者已处于终端可达的本地网络，因此这里的“远程”并不等同于从互联网任意位置直接攻陷设备。攻击链先利用 Starlink 用户终端（俗称 Dishy）中 sxtftpd 的栈溢出漏洞 CVE-2026-90478，再串联 Linux 内核 io\_uring 漏洞 CVE-2025-40364，以取得 root 权限。

**「对终端用户与运维团队的影响」** 研究人员称，该漏洞可在无需物理接触已部署 Dishy 用户终端的情况下实现远程代码执行，因此用户终端本身可能成为远程攻击面。SpaceX 据报道在 2026 年 3 月收到报告当天即部署修复，并邀请研究人员协助审查其他安全问题；终端用户和管理员应核对其固件是否包含此次修复，并持续将用户终端纳入远程暴露面与补丁检查。现有材料未披露受影响硬件批次、修复固件版本或实际遭利用情况，因此不能据此判断所有 Starlink 终端均受影响或已有终端遭到入侵。

**「社区讨论」** 多名评论者称，研究者向 SpaceX 报告后，TFTP 守护进程的问题在同一日获得修复；另有评论声称 SpaceX 支付了 10 万美元并以 PAC、MDWE 和 seccomp 等机制加固其余软件栈，但这些细节未获所给来源独立确认。部分评论者还质疑为何先通知 SpaceX 而非乌克兰方面，由此引出了对披露对象和战时责任的伦理分歧。

<details><summary>参考链接</summary>
<ul>
<li>Starlink User Terminal (Dishy) sxtftpd Stack Overflow (CVE-2026-90478) Chained with Linux io_uring CVE-2025-40364 for Local-Network Root (Patched)</li>
<li>Researchers demo remote root exploit of a Starlink dish at 40C3 | MLQ.ai</li>
<li><a href="https://www.theregister.com/security/2026/12/28/starlink-praised-for-quick-patch-of-rce-vuln-in-dishy-terminal/5318495">Starlink praised for quick patch of RCE vuln in Dishy terminal</a></li>
<li><a href="https://www.kucoin.com/news/flash/spacex-patches-starlink-terminal-exploit-months-before-public-demo">SpaceX Patches Starlink Terminal Exploit Months ... - KuCoin</a></li>
<li><a href="https://cryptonews.net/news/security/33958068/">SpaceX patched Starlink terminal exploit months before ...</a></li>

</ul>
</details>

**标签**: `#Starlink`, `#embedded security`, `#vulnerability research`, `#network protocols`, `#responsible disclosure`

---

<a id="item-tech-news-7"></a>
### [DeepSeek 工程师随笔引发译文与文化争论](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

2026 年 12 月 28 日，Hacker News 收录的英文随笔《The Mind of a DeepSeek Engineer》据称以一名 DeepSeek 工程师的第一人称视角讨论人工智能开发，并引发有关开放模型、翻译措辞和中美地缘背景的争论。现有材料未附文章正文，因此无法核实作者身份、译文是否忠实，或文中包含哪些具体技术主张。条目也未提供新的模型版本、性能数据或发布时间表，因此它并非一项可验证的产品发布。

hackernews · airhangerf15 · 12月28日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51093131)

**「原文与工程师背景」** Fred Gao 的文章介绍并翻译了 DeepSeek 工程师 Liu Shengyu 的一篇年末长文，原文讨论中美 AI 竞赛、人类未来，以及一个已经像“失去的黄金时代”的夏天。Liu Shengyu 主要编写 GPU kernel，即在 AI 模型中承担大量数学运算的小程序；文章还以编程智能体从辅助任务进入原本需要手工完成的设计与实现工作为背景，呈现了一线开发者对 AI 工程变化的个人观察。

**「对读者的实际影响」** 对 AI 开发者而言，这篇文章可用于理解一位参与 DeepSeek V4.1 attention kernel 的工程师为何将底层 kernel 编写能力视为模型能力扩展的重要基础，以及其如何把开源与闭源之争理解为技术和政治问题。由于文中属于个人署名观点而非 DeepSeek 的正式路线图，读者可以据此把握工程动机，但不应据此推断公司的发布计划或性能承诺；涉及模型选型时仍需另行核对官方说明和可复现实测结果。

**「评论聚焦本地化价值与译文歧义」** Xunjin 认为，开放模型若能在本地设备上完成简单任务，就能减少普通工作者对大型数据中心的依赖；Eextra953 则将其与部分 Anthropic 工程师关于 Claude 的言论对照，并认为文章呈现了不同视角。讨论也集中于翻译与政治语境：dwohnitmok 指出“我很开心……”一句暗含“人类黄金时代只是错觉”，caminanteblanco 认为现有英译带有主观色彩，sivanmz 则对原文的战争比喻提出社会灌输或宣传方面的疑问；这些都是评论者观点，而非已经证实的作者意图。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer">Inside the Mind of a DeepSeek Engineer - by Fred Gao</a></li>
<li><a href="https://intelligentartifact.com/posts/inside-the-mind-of-a-deepseek-engineer/">Inside the Mind of a DeepSeek Engineer — Fred Gao</a></li>
<li>Inside the Mind of a DeepSeek Engineer - by Fred Gao</li>
<li>DeepSeek engineer who delivered V4.1 attention kernel publishes essay backing open-source AI — The Factum</li>

</ul>
</details>

**标签**: `#DeepSeek`, `#AI engineering`, `#open-source models`, `#machine learning systems`, `#AI culture`

---

<a id="item-tech-news-8"></a>
### [Linux man-pages 因资金短缺停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

据该邮件列表消息，Linux man-pages 项目已因缺乏资金而停止维护，直接影响依赖手册页核对命令语法、选项和系统接口的开发者与系统管理员。随着专职维护结束，新文档、勘误及现有页面的准确性更新可能缺少常规保障；报道没有说明是否有临时维护者、过渡计划或替代的资金来源。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「项目背景」** Linux man-pages 是记录 Linux 系统调用、库接口和用户空间约定的手册页源项目，其页面由几乎所有 Linux 发行版随附。社区评论者 SEJeff 提到，Michael Kerrisk 在 2004 年至 2021 年维护该项目，之后由 Alejandro Colomar 接手；Colomar 同时维护提供 useradd、usermod、passwd 等账户管理工具的 shadow，因此这次经费变化覆盖两个相关项目。

**「文档时效与兼容性风险」** Linux man-pages 的现有 HTML 页面仍可查阅，但在项目停止维护后，读者不应再假定页面会及时补上新内核接口、修正过时内容或反映命令行行为变化；依赖 man 页判断兼容性的开发者和管理员，应另行核对目标系统版本的文档与实现。此前该项目曾依靠行业赞助维持，因此能否持续获得资金将直接决定其更新能力。

**「社区对文档劳动与 AI 的讨论」** SEJeff 将 Michael Kerrisk 在 2004 年至 2021 年间的长期维护及随后交棒视为连续损失；wqtz 则把项目停更与 AI 冲击下技术文档岗位裁员联系起来，担心开源文档失去专业劳动供给。NordSteve 使用 Claude 批量编写文档时遇到有用内容、过度解释和把错误行为当作功能等混杂结果，认为仍需大量人工引导；protortyp 也认为优秀 man page 的清晰文风很难复制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://lwn.net/Articles/1116771/">A pause for man-pages maintenance - lwn.net</a></li>
<li><a href="https://fosswire.org/news/linux-man-pages-maintainer-alejandro-colomar-pauses-work-as">Linux man-pages maintainer Alejandro Colomar pauses work as ...</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>
<li><a href="https://www.ioupdate.com/2026/02/02/celebrating-the-second-year-of-linux-man-pages-maintenance-sponsorship/">Revitalizing Linux Documentation : Man - Pages Project Update</a></li>

</ul>
</details>

**标签**: `#Linux`, `#man-pages`, `#open-source funding`, `#documentation`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vime v0.4.0：跨硬件异步强化学习训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 强化学习训练中，策略更新要求训练与 rollout（采样）持续对齐；集群和长序列会放大调度、全量权重同步、KV 缓存重算及训练—推理错配的瓶颈，v0.4.0 因此转向跨节点异步、可诊断且可恢复的设计。

**「方案」** vime 将全异步 rollout 扩展到多个 Ray 节点：全局调度器按完成的样本组组批，PipelineRL 在同步权重时暂停解码并保留 KV cache。作者在 2×16 NPU、Qwen3.5-35B-A3B 的 GRPO 测试中报告，rollout 时间下降 15.15%，端到端吞吐提高 19.22%。权重更新接入 vLLM Weight Transfer；Megatron worker 比较分片快照后仅发送变化值及索引，Qwen3-30B-A3B 上载荷减少 99.33%、同步时间减少 60.2%，但数据仅覆盖三次更新，且传输尚未打包。DSpark 和 EAGLE3 草稿模型复用 Actor 特征在线训练并热更新至 vLLM；在 8 GPU、30 轮 GRPO 中，DSpark 的 rollout 加速 2.02×，完整训练步加速 1.21×。Weight Checker、Trace Replay 和 Score Centering 分别排查初始权重、定位概率分歧和缓解梯度漂移；请求续跑、引擎恢复、检查点回滚以及升腾 NPU、ROCm 支持进一步强化了可靠性和硬件覆盖。

**「启示」** 作者认为，异步采样、增量同步、在线推测解码与诊断恢复的协同，是提升分布式 RL 效率与可靠性的关键；现有性能数字主要为项目方自报，分片级同步与跨精度一致性仍待验证。

**标签**: `#reinforcement learning systems`, `#distributed LLM inference`, `#speculative decoding`, `#weight synchronization`, `#vLLM`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年市场回顾：AI、油运与美联储转向](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

CNBC 年末回顾显示，标普 500 在 2026 年从 3 月低点反弹逾 20%，并于 10 月 6 日创下 7,818.93 点的收盘新高，但 11 月进入修正；英伟达截至 12 月 24 日全年下跌 24%。美联储在 9 月和 12 月两度加息，将隔夜贷款利率区间升至 4.00%至 4.25%；伊朗战争则令霍尔木兹海峡航运量至 12 月 20 日较战争开始时下降近 96%。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 标普 500 在 2026 年从 3 月低点反弹逾 20%，于 10 月 6 日创下 7,818.93 点的收盘新高，却在 11 月转入修正；AI 资本开支热潮、伊朗战争造成的石油运输中断，以及美联储 9 月和 12 月两次加息，构成这一轮市场波动的关键背景。

**「影响」** 原油运输中断推高美国汽油价格，每加仑从 2 月底的 2.98 美元升至 3 月底的 3.98 美元，12 月 24 日虽回落至 3.35 美元，仍较一年前高 0.50 美元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html">From AI bets to oil shocks: Turbulent 2026 in six charts - CNBC</a></li>

</ul>
</details>

**标签**: `#year-end market review`, `#Federal Reserve policy`, `#AI investment`, `#oil market disruption`, `#S&amp;P 500`

---

<a id="item-finance-news-2"></a>
### [长鑫存储被移出美国“中国军事企业”名单](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

美国国防部在 12 月 29 日刊登的《联邦公报》通知中，将长鑫存储（CXMT）从 1260H 条款下的“中国军事企业”名单中移除，以遵循美国哥伦比亚特区联邦巡回上诉法院 8 月 18 日在禾赛科技诉国防部案中的判决。国防部表示，此举不妨碍其以其他或补充理由将长鑫存储重新列入名单。

telegram · zaihuapd · 12月29日 01:50

**「背景」** 长鑫存储此前出现在 6 月 10 日公布的 1260H 名单中；此次调整的背景是 8 月 18 日联邦巡回上诉法院在禾赛科技诉国防部案中的判决，而国防部仍保留以其他或补充理由重新列入的可能。

**「采购与投资限制暂时解除」** 移出 1260H 名单后，长鑫存储因该名单身份受到的国防部采购及美国政府基金投资限制将暂时解除；国防部仍保留以其他或补充理由重新列入的权利。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/technology/us-removes-cxmt-pentagons-list-chinese-military-companies-notice-shows-2026-12-28/">US removes CXMT from Pentagon&#x27;s list of Chinese military ...</a></li>
<li><a href="https://money.usnews.com/investing/news/articles/2026-12-28/us-removes-cxmt-from-pentagons-list-of-chinese-military-companies-notice-shows">US Removes CXMT From Pentagon&#x27;s List of Chinese Military ...</a></li>

</ul>
</details>

**标签**: `#长鑫存储`, `#1260H名单`, `#美国国防部`, `#半导体`, `#法院判决`

---