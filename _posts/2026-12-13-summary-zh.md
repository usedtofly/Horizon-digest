---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 25 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [OpenAI 公布扩展黎曼假设 Lean 形式化成果](#item-tech-news-1) ⭐️ 8.0/10
2. [联发科 mt\_wifi 驱动曝出 WPA 认证绕过与密钥恢复漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [GPU 自动排查阿尔茨海默病论文图像重复](#item-tech-news-3) ⭐️ 7.0/10
4. [SECOM 更换缺陷证书序列号生成器](#item-tech-news-4) ⭐️ 7.0/10
5. [印度拟要求 WhatsApp 新账号绑定 SIM 卡](#item-tech-news-5) ⭐️ 7.0/10

**科技博客**
1. [软件缺陷为何是社会建构的](#item-tech-blog-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 公布扩展黎曼假设 Lean 形式化成果](https://math.mit.edu/~drew/erh/) ⭐️ 8.0/10

OpenAI 在公开数学仓库中新增了 12 篇由内部模型生成的文稿，声称用 Lean 形式化证明了 abc 猜想、沙纽尔猜想和扩展黎曼假设，其中后者蕴含经典黎曼假设。麻省理工学院和滑铁卢大学的研究人员已公布独立核验结果，称三项猜想的核心形式化证明均通过相关检查。现有证据显示，扩展黎曼假设的部分扩展结论及完整代码库仍待进一步核验，因此不能把“核心检查通过”等同于全部成果已完成验证。

hackernews · pelican0 · 12月12日 22:48 · [社区讨论](https://news.ycombinator.com/item?id=50870672)

**「背景：扩展命题与形式化验证」** 此次所称的扩展黎曼假设，是针对 Dedekind ζ 函数的推广，包含经典黎曼假设这一特例；因此，若论文中的扩展命题及其形式化对应关系均成立，也就给出了经典黎曼假设的证明。Lean 检查确认的是代码中编码的形式化陈述能否被证明，并不自动确认该陈述完整、准确地对应论文所主张的数学结论，相关核验仍有尚未解决的对应关系问题。

**「复用前仍需检查占位符」** 这批成果为形式化数学社区提供了可由 Lean 检查器复核的模型生成证明样本，但复用者仍应检查文件中的 \`sorry\` 占位符，并等待扩展结论和完整代码库的复核。

**「社区质疑证明完整性与协作基础」** 有评论者据摘要指出其中出现了 5 个 \`sorry\` 占位符，并质疑这是否意味着验证尚未完成；另有人把“vibe math”与“vibe coding”类比，认为其可读性可能逐步改善。讨论还推测不同实验室可能围绕 mathlib 共建形式化基础，一位 Hacker News 用户则认为该扩展黎曼假设证明可能独立于 Alpoge 发布的 GRH 证明；这些均是评论者观点，并非额外核验结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aiweekly.co/alerts/openai-posts-12-preprints-claiming-abc-schanuel-riemann-proofs">OpenAI Posts 12 Preprints Claiming abc, Schanuel, Riemann ...</a></li>
<li><a href="https://mlq.ai/news/openai-posts-claimed-proofs-of-schanuels-and-abc-conjectures/">MIT mathematician&#x27;s checks pass OpenAI&#x27;s Lean Riemann and abc ...</a></li>

</ul>
</details>

**标签**: `#formalized mathematics`, `#Lean 4`, `#Riemann hypothesis`, `#AI-assisted proof verification`, `#mathlib`

---

<a id="item-tech-news-2"></a>
### [联发科 mt\_wifi 驱动曝出 WPA 认证绕过与密钥恢复漏洞](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究人员 Mohammed al-Ramadany 称，他利用联发科 mt\_wifi 驱动漏洞，在 GL.iNet GL-MT6000 路由器上实现了 WPA2/WPA3 密码认证绕过，并可恢复 WPA3 会话密钥；披露还称攻击者能在认证前触发设备重启，造成拒绝服务。披露者表示，所有受检固件均未修复这些漏洞，GL-MT6000 用户因而需要关注厂商后续补丁。现有材料未列出受影响版本、CVE 编号或完整利用细节，也没有独立验证这些攻击能力，因此不能据此认定所有采用联发科芯片的路由器和接入点都受影响。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「mt\_wifi 的实现背景」** 联发科的专有 AP 驱动 mt\_wifi 与采用 hostapd 的 mt76 不同，认证、四次握手、SAE 和 WPS 均由内核内的驱动代码处理。披露者在搭载 mt\_wifi 7.6.7.1 的 GL.iNet GL-MT6000 路由器 4.11.4 固件上进行了空中测试；该驱动还预装于 ASUS、Xiaomi、TP-Link、Cudy 等厂商的多款路由器固件中。

**「当前稳定版仍可能受影响」** 至少 GL.iNet GL-MT6000 的 4.11.4 固件（mt\_wifi 7.6.7.1）已被证实可遭空中 WPA2/WPA3 认证绕过；另一测试者称该版本仍是设备的当前稳定版，Ostorlab 则称相关 mt\_wifi 代码路径暴露且暂无已知修复。因此，管理员不能把安装现有稳定版视为风险已经消除，应在厂商发布补丁前避免让受影响设备承担可信无线接入，并关注 MediaTek 与设备厂商的修复公告。

**「社区讨论」** 评论者将此事与早年在关闭 WPS 后仍可利用的路由器认证绕过，以及 2026 年 10 月披露的 Broadcom Wi-Fi 解析器漏洞相提并论；这些类比并非对本次漏洞的独立验证。部分评论者因认为 MediaTek 芯片广泛用于路由器和接入点而担忧影响范围，但披露材料目前仅明确给出了 GL-MT6000 的测试结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 ...</a></li>
<li><a href="https://freenode.net/article/mediatek-s-closed-wi-fi-driver-can-skip-wpa2-and-wpa3-checks">MediaTek&#x27;s closed Wi-Fi driver can skip WPA2 and WPA3 checks</a></li>
<li>Wifi auth bypass and other vulnerabilities in the Mediatek Wifi driver - Router - GL.iNet Official Forum</li>
<li>MediaTek mt_wifi Wi-Fi Auth Bypass, No Known Fix | Ostorlab</li>
<li>oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more</li>

</ul>
</details>

**标签**: `#MediaTek`, `#Wi-Fi security`, `#authentication bypass`, `#WPA3/SAE`, `#denial of service`

---

<a id="item-tech-news-3"></a>
### [GPU 自动排查阿尔茨海默病论文图像重复](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

Casey Handmer 在个人技术分析中用 GPU 对同一研究者的图像区域进行跨论文匹配，在多篇阿尔茨海默病研究论文中发现了重复使用的图像；检查可容忍裁剪、缩放、旋转、镜像、重新着色和对比度反转。作者称，这套流程在单张 GPU 上运行数天、成本低于 100 美元，并主张让期刊将其纳入常规检查，但这仍是个人分析而非同行评审结果，也不是已经部署的出版工具。图像复用本身也不自动构成造假结论。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「既有研究与方法基础」** 作者此前已在对天体物理学文献进行全面审计，并把这套“科学错误发现”引擎转用于阿尔茨海默病研究，因此此次检查是同一自动化方法的跨学科扩展。作者称，过去二十年间，该领域已有多篇高关注度论文因图像重复或操纵而遭撤稿或调查，其中包括支撑领域主导理论以及一种进入Ⅲ期临床试验药物的研究。

**「对期刊筛查的影响」** 对期刊和研究机构而言，这项工作提供了一条可在投稿或归档后运行的低成本补充筛查路径；一名评论者转述，该方案在单张 GPU 上运行数天、成本低于 100 美元。自动图像完整性筛查并非空白：2018 年已有针对生物医学论文图像操纵的自动检测研究，Proofig AI 的产品页面也宣称能够检查图像重复与复用，因此这项调查的增量主要是低成本的自建方案，而非已经验证的通用出版工具。鉴于该文属于个人分析而非经同行评审的方法，匹配结果只能作为调查线索，编辑仍需人工核验，并承担发现问题与作出更正的责任。评论者还指出，撤稿论文可能丢失图像文件，部分 NIH 作者稿则从未提供图像，这意味着历史档案缺失会限制跨论文筛查的覆盖面，出版方采用前还需解决图像资料留存问题。

**「评论者讨论全库筛查与研究争议」** 一名评论者认为应把筛查从同一研究者扩展到所有论文之间的全量比对，并以“单张 GPU 数天、低于 100 美元”为由质问期刊为何不对每篇投稿运行；不过另一评论者指出，撤稿论文可能已经失去图件，而且许多 NIH 作者手稿从未保存图件，这会限制全库检查。一名阿尔茨海默病研究者还反驳了将相关论文问题扩大为整个领域误入“淀粉样蛋白路线”的观点，称淀粉样蛋白在该疾病中的作用是医学中重复验证最多的发现之一。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re-used images in Alzheimer&#x27;s papers</a></li>
<li><a href="https://blog.caseyhandmer.com/2026/12/10/i-found-dozens-of-re-used-images-in-alzheimers-papers/">I found dozens of re-used images in Alzheimer&#x27;s papers</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC6168979/">Analysis and Correction of Inappropriate Image Duplication ...</a></li>
<li><a href="https://www.nature.com/articles/s41419-018-0430-3">Automatic detection of image manipulations in the biomedical ...</a></li>
<li><a href="https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5852055/">Automatic detection of image manipulations in the biomedical ... Proofig AI for Researchers | Ensure Image &amp; Research Integrity How good are medical students and researchers in detecting ... Detecting Image Manipulation in Figures — CASRAI Research Image Integrity Software | Imagetwin</a></li>

</ul>
</details>

**标签**: `#image duplicate detection`, `#GPU computing`, `#research integrity`, `#Alzheimer&\#x27;s research`, `#scientific publishing`

---

<a id="item-tech-news-4"></a>
### [SECOM 更换缺陷证书序列号生成器](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla 通报称，日本 CA 运营商 SECOM Trust Systems 的部分签发环境使用启动时间作为随机数生成器种子，导致约 101 万张已签发证书的序列号随机性不足且可被复现。SECOM 已于 2026 年 11 月 5 日更换生成器并移除时间依赖种子，此后签发的证书不受影响；截至 11 月 30 日，仍有 143,179 张受影响证书处于有效状态。现有材料未表明这些序列号缺陷已被实际利用，也不能仅凭序列号可复现认定相关证书已被攻破。

telegram · zaihuapd · 12月12日 13:39

**「SECOM 更换序列号生成器」** 此次事件的关键背景是，SECOM 的部分签发环境曾以启动时间作为随机数生成器的种子，使证书序列号的生成可被复现。Mozilla 于 2026 年 10 月 30 日通报后，SECOM 于 11 月 5 日更换生成器并移除时间依赖种子，因此受影响范围限于更换前签发的证书。

**「存量有效证书仍需核对处置」** 截至 2026 年 11 月 30 日，仍有 143,179 张受此缺陷影响的订户证书被视为有效；SECOM 于 11 月 5 日更换生成器只保证此后签发的证书不再受影响，无法追溯修复既有证书。证书持有人和依赖方仍需根据最终事件报告将提供的完整受影响证书清单核对自身部署，不能因生成器已更换就认定存量风险已经消除。现有材料未显示这些证书已被利用，或因此被成功伪造。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bugzilla.mozilla.org/show_bug.cgi?id=2096366">2096366 - SECOM: Predictable subscriber certificate serial ...</a></li>

</ul>
</details>

**标签**: `#PKI`, `#X.509`, `#certificate security`, `#Mozilla`, `#SECOM`

---

<a id="item-tech-news-5"></a>
### [印度拟要求 WhatsApp 新账号绑定 SIM 卡](https://www.reuters.com/business/media-telecom/india-tightens-sim-binding-rules-messaging-apps-like-whatsapp-days-after-2026-12-12/) ⭐️ 7.0/10

印度政府 12 月 12 日表示，拟自 2027 年 1 月 1 日起要求 WhatsApp 等即时通讯应用：新用户只有在手机 SIM 卡完成绑定后才能注册新账号；该要求目前仍是提案，并非已生效的规定。新提案还将收紧对现有用户的要求，但报道没有给出具体实施细节。此前，印度政府已于 12 月 10 日通知企业，不再强制要求应用在手机 SIM 卡被取出后停止运行。若提案按计划实施，相关平台需要调整新账号注册和 SIM 绑定校验流程，无法完成此类绑定的用户可能无法注册新账号。

telegram · zaihuapd · 12月13日 03:36

**「监管背景」** 这次调整建立在印度政府 12 月 10 日的一项通知之上：该通知不再强制即时通讯应用在手机 SIM 卡被拔出后停止运行。拟议的新规则则将 SIM 卡绑定前移至新账号注册环节，并称会进一步收紧对现有用户的要求；具体实施细节和既有账号的处理方式尚未公布。

**「新账号注册将受 SIM 绑定限制」** 若该提案于 2027 年 1 月 1 日按计划实施，WhatsApp 等应用创建新账号时将必须核验与手机 SIM 卡绑定的号码；没有可用 SIM 卡或无法完成运营商验证的用户可能无法按现行方式自助注册，应用方也需为注册流程增加相应校验。现有用户可能面临更严格的重新核验，但具体触发条件尚未公布；12 月 10 日的通知已取消“SIM 卡取出后应用必须停止运行”的要求，因此不能据此认定现有账号会在拔卡后立即失效，WhatsApp 也尚未就实施细节回应路透社。

<details><summary>参考链接</summary>
<ul>
<li>India tightens SIM-binding rules for messaging apps like WhatsApp in new setback | Reuters</li>
<li>Telecom Ministry mandates SIM-linked registration for new WhatsApp accounts from January 1</li>

</ul>
</details>

**标签**: `#WhatsApp`, `#即时通讯`, `#应用监管`, `#SIM卡绑定`, `#印度`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件缺陷为何是社会建构的](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 作者将“软件有缺陷”与程序速度等可客观测量的属性区分开来：速度是程序本身的物理事实，而是否是缺陷，则取决于程序与开发、维护和使用它的人之间是否存在预期落差。由此，缺陷既是技术问题，也是不同利益相关者协商“程序应当做什么”的组织问题。

**「方案」** 作者举了一次新用户引导改动的例子：团队为避免展示不可操作的设置而把它们隐藏，界面更优雅，却被用户报告为“间歇性视觉缺陷”，最终不得不撤回，说明精心实现的特性也可能因使用者需求而成为缺陷。功能缺失、只有熟练用户才会正确使用的软件乃至崩溃、500 错误等显然故障都可落入这一框架；后者之所以明确，是因为人们对其形成了共识，而不是因为“缺陷”能脱离人的判断。谁有权定义缺陷也取决于项目规模：小项目主要取决于开发者的意图，稍大的项目取决于用户的期待，大公司里管理者和企业客户还会决定什么算“已交付”、哪些用户更重要。作者同时指出用户并非单一群体，彼此冲突的需求必须持续权衡；文章主要用案例和断言展开，未提供通用分级流程，但强调消除明显故障仍然值得，而“完全无缺陷”要求开发者、上级和用户永远对行为与用法完全一致，这既不现实，也不是更强代码或 AI 能单独解决的。

**「启示」** 作者的核心结论是：软件缺陷无法通过承诺“写出无误代码”根除，只能在明确决策权、用户差异和冲突优先级的前提下持续治理；即使未来 AI 显著提高编码能力，也无法消除背后的社会协调难题。

**标签**: `#software-quality`, `#bug-triage`, `#stakeholder-requirements`, `#software-design`

---