---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 35 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [NIST 设定后量子密码迁移与旧算法禁用时间表](#item-tech-news-1) ⭐️ 8.0/10
2. [中国首个 L2 组合驾驶辅助强制性国标公布](#item-tech-news-2) ⭐️ 8.0/10
3. [40C3 终端指纹演讲揭示转义序列侧信道](#item-tech-news-3) ⭐️ 7.0/10
4. [Ladybird 推出 Windows Alpha 版本](#item-tech-news-4) ⭐️ 7.0/10
5. [USB-C 线材与充电互操作难题解析](#item-tech-news-5) ⭐️ 7.0/10
6. [IBM 咨询部门据报停止多数 H-1B 申请](#item-tech-news-6) ⭐️ 7.0/10
7. [Qwen-Image-3.5 发布并公布图像 API 价格](#item-tech-news-7) ⭐️ 7.0/10
8. [小米发布 Xiaomi-Robotics-2 具身模型](#item-tech-news-8) ⭐️ 7.0/10
9. [希腊禁止 15 岁以下儿童使用社交媒体](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [美联储纪要释放进一步加息信号](#item-finance-news-1) ⭐️ 9.0/10
2. [斯里兰卡计划率先运营无人驾驶电动空中出租车](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NIST 设定后量子密码迁移与旧算法禁用时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST 同日更新密码算法过渡路线图，将后量子迁移和传统算法退场时间表具体化：低于 384 位的椭圆曲线算法（含 P-256、Ed25519）现已弃用，并设定 2027 年 12 月 31 日后禁用；RSA 及基于 P-384 或更大曲线的椭圆曲线密码在 2028 年底后弃用，并计划于 2032 年底后全面禁用。DSA、已弃用的 Diffie-Hellman 组和配对密码则被 NSA 等五家美国政府机构列为更脆弱、需立即缓解的类别。联合声明呼吁加速迁往后量子密码，但现有材料没有说明 SSH 密钥、JWT 等具体实现应立即采用哪些算法或兼容方案。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「密码算法迁移背景」** NIST 的“密码算法迁移”项目用于集中记录各类算法的批准状态、密钥大小与参数，以及批准终止日期，并在既有框架内分阶段替换量子脆弱的公钥算法。此次时间线更新进一步明确了后续节点：RSA 以及使用 P-384 或更大曲线的椭圆曲线密码在 2028 年 12 月 31 日后弃用，量子脆弱公钥算法计划在 2032 年 12 月 31 日后全面禁用。

**「立即盘点密码依赖并启动迁移」** 依赖 DSA、已弃用的 Diffie-Hellman 组、配对密码、P-256、Ed25519，以及 RSA 或 P-384 及更大椭圆曲线的组织，应立即盘点证书、SSH/TLS 密钥交换和数字签名依赖；联合声明称前三类最脆弱，需要优先缓解，其中小于 384 位的椭圆曲线算法将在 2027 年 12 月 31 日后被禁用。迁移工作应包括在 TLS 和 SSH 中评估混合后量子密钥交换，并同步规划证书与代码签名的替换，以降低后期集中改造时的互操作和验证兼容风险。

**「评论者质疑变化幅度与落地细节」** 评论者对此次更新究竟是实质变化还是此前公告的重述存在分歧：有人认为按算法类别和日期给出更激进的时间表是实质推进，也有人认为它仍未说明 SSH 密钥和 JWT 应立即改用哪些算法。另有评论者质疑到 2028 年才弃用 P-384 及更大曲线过于迟缓；关于“一月中旬会公布更具体方案”的说法只是个人猜测，并非已确认的安排。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions/timelines">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://csrc.nist.gov/Projects/crypto-transitions/news">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://www.stingrai.io/blog/rsa-quantum-computing-threat-2026">Is RSA Quantum Safe? RSA -2048 and Q-Day Estimates 2026</a></li>
<li><a href="https://irmcon.ca/blog/post-quantum-cryptography/">Post - Quantum Cryptography Migration | IRM Consulting &amp; Advisory</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cryptographic standards`, `#algorithm migration`, `#NIST`

---

<a id="item-tech-news-2"></a>
### [中国首个 L2 组合驾驶辅助强制性国标公布](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 8.0/10

市场监管总局 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）将于 2027 年 1 月 1 日起实施，是我国首个针对 L2 级组合驾驶辅助的强制性国家标准。按功能，该标准将相关系统分为基础单车道、基础多车道和领航驾驶辅助三类。标准要求进行驾驶员状态检测和人机交互，明确驾驶员与系统的责任边界；试验场景涵盖施工区域识别与响应、环岛通行等国内典型道路场景，并规定了数据记录要求，这意味着相关车企和系统供应商需按统一要求开展系统设计、测试与数据记录。

telegram · zaihuapd · 12月30日 13:38

**「监管背景」** GB 47955—2026 的发布填补了此前 L2 组合驾驶辅助缺少统一强制性安全底线的空白，并将驾驶员状态检测、人机交互、责任边界、典型道路场景试验和数据记录纳入统一要求。国家标准信息平台显示，该标准由全国汽车标准化技术委员会归口，并由全国汽车标准化技术委员会智能网联汽车分会执行。

**「车企与供应商需调整 L2 合规验证」** 自 2027 年 1 月 1 日起，车企与零部件供应商需要按基础单车道、基础多车道、领航驾驶辅助三类梳理产品能力，并将驾驶员状态检测、人机交互、责任边界、施工区域与环岛场景测试以及数据记录纳入合规验证，相关车型的测试和上市节奏也需与强制国标对齐。报道未说明存量车是否适用或是否设置过渡安排，因此厂商仍应以正式标准文本及具体车型准入规则为准，不能自行假定既有车辆无需调整。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=A606486C4B8AFC2BE009FE3705E31B2E">国家标准| GB 47955 - 2026</a></li>
<li><a href="https://std.samr.gov.cn/gb/search/gbDetailed?id=208E903AB5FC79F3E06397BE0A0AB2B9">国家标准 - 全 国标准信息公共服务平台</a></li>
<li><a href="https://news.qq.com/rain/a/20260701A07LSK00">GB 47955 - 2026 ...</a></li>
<li><a href="https://www.chinanews.com.cn/cj/2026/07-02/10651093.shtml">chinanews.com.cn/cj/ 2026 /07-02/10651093.shtml</a></li>

</ul>
</details>

**标签**: `#L2 autonomous driving`, `#automotive safety standards`, `#human-machine interaction`, `#driving AI`, `#China regulation`

---

<a id="item-tech-news-3"></a>
### [40C3 终端指纹演讲揭示转义序列侧信道](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

40C3 演讲《Fingerprinting the Terminally Online》展示，终端接收精心构造的转义序列后，其 Unicode 宽度行为、光标位置报告（CPR）响应时延和文件系统侧信道可被用于识别具体模拟器。演讲还讨论终端字体信息的获取方式，以及这些信息对按字体渲染图形输出的影响。这是一场关于终端识别与隐私风险的技术演讲，并非新工具或行业标准的正式发布。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「终端转义序列的安全传统」** 终端控制序列长期以来就存在安全风险：PK Safe ANSI 在 20 世纪 90 年代曾用于阻止键盘重映射攻击，HD Moore 2003 年的《Terminal Emulator Security Issues》论文则讨论了包括通过窗口标题实施命令注入在内的终端模拟器安全问题。本演讲延续这一研究方向，但把重点转向终端对精心构造的转义序列、Unicode 宽度和响应时序等行为所暴露的指纹信息。

**「实际影响」** 会自动探测颜色、Unicode 或字体环境的终端应用，其探测过程本身可能成为指纹攻击面；开发与安全评审应检查这些探测是否会泄露模拟器或字体信息，并为用户提供知情选择。按终端字体准确导出 PNG 或 GIF 的工具也可利用这些信息改进渲染。

**「社区讨论」** jquast 表示，其开发的 ttyscan 可通过 Unicode 宽度识别终端，并指出 CPR 自动响应延迟也是区分模拟器的有效指标；icecheese 则给出了 Durwait 按实际字体导出 Unicode 艺术为 PNG/GIF 的具体用例。nuc1e0n 质疑基于启发式规则的自动能力检测既可能不可靠又构成隐私侵犯，Bender 追问指纹代码是否会开放源码，反映出评论者对检测有效性和工具可用性的共同关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fahrplan.events.ccc.de/congress/2026/fahrplan/event/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color/">[40c3] Fingerprinting the Terminally Online: Lies, Damned ...</a></li>

</ul>
</details>

**标签**: `#terminal-emulators`, `#security`, `#fingerprinting`, `#escape-sequences`, `#unicode`

---

<a id="item-tech-news-4"></a>
### [Ladybird 推出 Windows Alpha 版本](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird 已发布 Windows alpha 版本，Windows 用户现在可以试用这一独立开发、非 Chromium 的浏览器引擎。该版本扩展了 Ladybird 的平台可用性，并为 Windows 上的浏览器引擎多样性及嵌入式 Web 运行时试验提供了入口。现有材料仍将这一版本标为 alpha，未给出稳定性、站点兼容性或生产级性能保证，相关体验也主要来自社区个案。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是独立于 Chromium 生态、从头开发的浏览器引擎，除独立运行外，也面向网页内容渲染和嵌入场景。Windows 版本目前仍以 alpha 形式提供，公开版本从 2026.53.0 开始，因此现阶段主要面向开发测试，而非成熟的日常浏览器选择。

**「Windows 开发者获得新的渲染引擎评估路径」** Ladybird 的 Windows alpha 将此前面向 macOS 和 Linux 的独立浏览器引擎带到 Windows，使桌面应用开发者可以开始评估将其用作 Web 渲染后端的可行性；其 BSD 2-Clause 许可证也为集成方案提供了明确的许可基础。该版本仍属实验性 alpha，采用前应针对目标网站验证兼容性、稳定性和资源占用，不宜直接设为生产环境的默认浏览器。

**「社区实测与评价」** Rezo 表示，他已将 Ladybird 用作 tgk.dev 终端图形框架的渲染后端，由其写入共享内存缓冲区，并认为该引擎的小运行时、API 和许可证适合嵌入；这些属于个人评价，而非独立基准。gregsadetsky 在 macOS 上观察到重度 Canvas 页面略慢于 Chrome、Wasm 乐器约有 50—100 毫秒额外延迟；spapas82 则报告空载内存为 112 MB、播放 YouTube 视频时约 570 MB，同时打开 5—6 个重型站点时约为 1.5 GB，这些数据同样只是未注明版本的社区实测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser) - Wikipedia</a></li>
<li><a href="https://codebumble.net/insights/ladybird-browser-alpha-2026-47-8-independent-engine">Ladybird Browser Alpha: Engine Benchmarks &amp; Caveats</a></li>

</ul>
</details>

**标签**: `#Ladybird`, `#browser engines`, `#Windows`, `#web platform`, `#systems engineering`

---

<a id="item-tech-news-5"></a>
### [USB-C 线材与充电互操作难题解析](https://chuck.is/usb-c/) ⭐️ 7.0/10

这篇技术解析聚焦 USB-C 的实际互操作问题，而非提出新规范或产品：统一的接口外形仍掩盖了线材能力、充电协议合规性和设备兼容性方面的差异。文章讨论了 USB Power Delivery（USB PD）合规性、基于电阻的端口识别，以及不合规组合导致的静默失败，并提及可用于检查线材能力的开源诊断工具。整体属于技术分析，不代表 USB-C 标准发生了变化。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「物理统一不等于能力统一」** 理解 USB-C 的互操作问题，需要区分统一的插头外形与不同的线缆、充电器和设备能力：相关说明指出，USB-C 插头两端对称，可以避免插反，但这种机械上的便利并不代表各设备的充电协议和额定能力一致。因此，接口标准化主要统一了物理连接，充电功率与兼容性仍取决于线缆、端口和设备端如何协商与配合。

**「实际影响」** USB-C 无法充电时，用户不能只凭接口外形判断故障点，可能需要分别核验线缆、充电器和设备的 PD 支持及电阻配置；评论者因此建议使用诊断工具，或准备 USB-A 转 USB-C 线作为兼容性绕行方案。

**「社区讨论」** 一些评论者认为 USB-C 只是把物理接口差异转成了更难诊断的静默失败，并举例称部分廉价 USB-C 设备无法接受合规的 PD 充电器；另一些人则看重“一套充电器和线缆”的便利。社区还推荐 whatcable（macOS）和 usbeehive（Linux）用于识别线缆能力，反映出讨论的核心分歧是接口统一带来的便利与协议透明度不足之间的取舍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.slashgear.com/2065258/usbc-myths-that-you-need-to-stop-believing/">5 USB - C Myths That You Need To Stop Believing</a></li>

</ul>
</details>

**标签**: `#USB-C`, `#Power Delivery`, `#hardware interoperability`, `#open-source tooling`

---

<a id="item-tech-news-6"></a>
### [IBM 咨询部门据报停止多数 H-1B 申请](https://www.lawcommentary.com/articles/ibm-visa-green-card-sponsorship-december-31-deadline) ⭐️ 7.0/10

据报道，IBM 计划停止为 IBM Consulting 的大多数岗位提交或续办 H-1B 申请，并增加对与雇主紧密绑定的 L-1 签证的依赖。变化针对 IBM 咨询业务，而非明确终止所有岗位的美国签证担保。现有材料未说明例外岗位、执行时间表或 IBM 官方确认，因此应将其视为报道中的计划，而非已全面执行的政策。

hackernews · duhast · 12月30日 17:52 · [社区讨论](https://news.ycombinator.com/item?id=51121758)

**「政策范围与签证类型」** 11 月 10 日的报道显示，IBM 已表示将停止为 IBM Consulting 多数岗位提供美国签证和绿卡赞助；11 月 26 日的后续报道补充称，受影响员工可在 12 月 31 日前选择调往海外或离职，离职者可获得三个月补偿。H-1B 与 L-1 属于不同机制：H-1B 需要雇主为具体岗位提出申请并续签，L-1 则是有海外任职经历要求的跨国公司内部调动通道，因此报道所称更多转向 L-1，意味着员工与 IBM 的雇主关系绑定更强，而非获得更灵活的换工作选择。

**「H-1B 招聘预期需调整」** 据报道，IBM Consulting 多数岗位将停止提交或续办 H-1B 申请，因此招聘方、顾问候选人及负责跨境排班的项目经理不能再默认 IBM 会提供 H-1B 担保，应在录用、安排赴美或提交申请前核实具体岗位是否属于例外；现有 H-1B 持有人也应尽早确认续签及转向 L-1 签证的安排。IBM 称该咨询业务拥有 15 万多名顾问、服务 175 个以上国家，因此潜在影响覆盖的业务规模较大，但公开信息尚未说明政策生效时间、岗位例外和 L-1 转换条件，不能据此推断所有 H-1B 支持均已取消。

**「社区讨论」** 有评论者认为，新闻标题容易让人误解为 IBM 将全面停止美国签证担保，实际指向的是 IBM Consulting 的 H-1B 新申请与续办，并推测转向 L-1 会增强雇主约束。另有移民和裁员相关讨论强调，签证与用工规则的解释变化也可能突然打乱个人和家庭的计划，因此政策可预测性很重要；这些属于评论者观点与经验，并非对 IBM 内部决定的独立确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.lawfirm4immigrants.com/ibm-ends-visa-green-card-sponsorship-consulting-2026/">IBM Ends H-1B &amp; Green Card Sponsorship: Worker Options</a></li>
<li><a href="https://economictimes.indiatimes.com/nri/work/ibm-gives-h-1b-green-card-holders-3-weeks-to-relocate-from-us-or-leave-company-december-31-deadline-set/articleshow/136180168.cms">IBM gives H-1B holders, other green card hopefuls 3 weeks to ...</a></li>
<li><a href="https://www.cnbctv18.com/business/ibm-discontinues-h-1b-green-card-sponsorship-for-most-consulting-roles-employees-face-december-31-deadline-20042512.htm">IBM discontinues H-1B, green card sponsorship for most ...</a></li>
<li><a href="https://pathandpay.com/articles/ibm-to-end-most-immigration-sponsorships-in-consulting">IBM Cuts Most Visa Sponsorships in Consulting — Path &amp; Pay</a></li>
<li><a href="https://www.ibm.com/consulting">Business Consulting Services | IBM</a></li>

</ul>
</details>

**标签**: `#IBM`, `#H-1B visas`, `#tech labor`, `#global consulting`, `#immigration policy`

---

<a id="item-tech-news-7"></a>
### [Qwen-Image-3.5 发布并公布图像 API 价格](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

12 月 30 日，Qwen 发布面向图像生成与编辑 API 用户的 Qwen-Image-3.5，支持文生图、图生图和多轮编辑。官方称，该模型经过 100 轮以上编辑仍能保持像素级一致性，最多可参考 10 张图片，并原生输出 RGBA 透明图像及渲染数十种语言的文本。图像 API 输入价为每张 0.008 美元，1K 与 2K 同价；输出价分别为 1K 每张 0.012 美元、2K 每张 0.024 美元。现有材料尚未提供技术细节、基准测试或第三方验证，因此一致性、渲染和编辑效果的突破程度仍待确认。

telegram · zaihuapd · 12月30日 09:56

**「升级背景：多轮一致性编辑」** 官方文档将 Qwen-Image-3.5 定位为图像生成与编辑一体化模型，并以“相较上一代”为参照，称其推理速度、指令理解和一致性保持能力均有提升；还列出圈选、掩码、涂抹等编辑输入形式。多轮编辑的技术语境是在连续执行修改时维持既有画面稳定，而不是将每轮输出视为彼此独立的图像。

**「对图像工作流与成本的影响」** 对需要连续迭代、参考图合成、透明素材或多语言排版的团队，Qwen-Image-3.5 可通过同一 API 提供文生图、图生图、最多 10 张参考图、100 轮以上编辑及原生 RGBA 输出；不过，这些能力及“像素级一致”目前主要是厂商声明，缺少公开基准和第三方复现。接入方应按分辨率核算成本：输入 1K 与 2K 均为每张 0.008 美元，输出为 1K 每张 0.012 美元、2K 每张 0.024 美元，并用实际任务验证长轮次一致性和文字渲染；该模型以闭源 API 形式提供，依赖本地部署的现有流程还需另行评估接入兼容性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://platform.qianwenai.com/docs/models/qwen-image-3-5">qwen-image-3.5 - 千问AI平台</a></li>
<li><a href="https://www.sohu.com/a/1122024882_122066679">阿里发布Qwen-Image-3.5图像模型，支持多语言渲染</a></li>
<li><a href="https://www.datalearner.com/ai-models/pretrained-models/qwen-image-3-5">Qwen - Image - 3 . 5 价 格 、Token Plan Credits 与规 格</a></li>
<li><a href="https://developer.aliyun.com/article/1809175">阿里千问图像 模 型 Qwen - Image - 3 . 5 发布：百轮编辑不跑偏，附 API ...</a></li>
<li><a href="https://qwen.ai/blog?id=qwen-image-3.5">Qwen - Image - 3 . 5 正式发布： 生 编一体，百轮如初</a></li>

</ul>
</details>

**标签**: `#Qwen`, `#图像生成`, `#图像编辑`, `#生成式AI`, `#API定价`

---

<a id="item-tech-news-8"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身智能模型 Xiaomi-Robotics-2，并称其是国内首个可在真实场景“开箱即用”的模型，在 48 项开放任务评测中取得 78.1%的平均任务进度和 54.2%的成功率。在小米汽车工厂的拆料箱工位，小米称该模型驱动两台机器人连续自主作业 20 小时，共折叠 3,294 个料箱。厂商还称，模型使用上一代全量微调数据量的五分之一，即可达到上一代的表现，并计划开源模型、提供 API 服务。但上述排名、性能与工位数据均为厂商披露，尚无独立基准验证，公告也未给出模型代码、许可证或 API 的实际上线时间。

telegram · zaihuapd · 12月30日 11:40

**「代际比较与开源状态」** 小米所说的“开箱即用”，指同一套模型权重无需针对具体任务另行训练，便能在训练中未见的真实环境中完成多类操作，即实现零样本泛化。小米称新模型只需上一代五分之一的微调数据，即可达到上一代使用全量数据时的表现，但现有材料未说明上一代名称、数据定义或评测条件是否完全一致，因此这一效率对比仍主要是厂商口径。此次模型开源和 API 服务也属于后续计划：外部报道看到 GitHub 仓库已有 README 和许可证文件，但 README 仅称将在近期开放，未给出确定日期，来源也未证明 API 已经上线。

**「实际影响」** 对机器人开发者，在模型代码、许可证和 API 服务正式发布前，仍无法据此确认可用性或集成成本；对工厂用户，则应把 20 小时作业视为小米特定工位中的厂商演示结果，而非已经独立验证的通用作业能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/xiaomi-robotics-2-generalist-robot-model-200-tasks-3294-boxes-robocasa365-december-2026">Xiaomi-Robotics-2: 200+ Tasks, 69.2% RoboCasa365 Explained ...</a></li>
<li><a href="https://robottoday.com/industry-briefing/xiaomi-releases-xiaomi-robotics-2-after-robots-fold-3-294-bins-in-20-hours/23455">Xiaomi Releases Xiaomi-Robotics-2 After Robots Fold 3,294 ...</a></li>
<li><a href="https://cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g">小米发布Xiaomi-Robotics-2：具身模型走向开放场景“开箱即用”</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#open-source models`, `#Xiaomi`, `#machine learning`

---

<a id="item-tech-news-9"></a>
### [希腊禁止 15 岁以下儿童使用社交媒体](https://thenextweb.com/news/greece-social-media-ban-under-15-starts-1-january) ⭐️ 7.0/10

据报道，希腊自 1 月 1 日起实施欧盟首项针对 15 岁以下儿童的全国性社交媒体禁令，覆盖 Facebook、Instagram、TikTok 和 LinkedIn，YouTube 与 Snapchat 则仅限制社交功能。禁令按出生年份划线，2012 年出生者仍可使用，2013 年出生者须等到 2028 年 1 月 1 日。该法于 10 月通过；Meta 与 TikTok 承诺停用未成年账号，违规平台最高可能被处以相当于全球年销售额 6%的罚款。

telegram · zaihuapd · 12月30日 15:23

**「欧洲未成年人社交媒体限用先例」** 欧洲此前主要通过平台最低注册年龄和各国限用措施减少儿童接触社交媒体，但儿童保护倡导者认为这些控制仍不充分（tool-2-2）。塞浦路斯已针对 15 岁以下儿童采取平台封锁措施，违规企业最高可被处以全球年营业额 6%的罚款，并要求平台避免收集身份证件影像（tool-2-3）。

**「用户限制与平台合规」** 自 2027 年 1 月 1 日起，Facebook、Instagram、TikTok 和 LinkedIn 不得向未满 15 岁用户提供服务，2013 年出生者须等到 2028 年 1 月 1 日；2012 年出生者仍可使用，YouTube 和 Snapchat 则仅限制社交功能。平台需要实施年龄核验并停用不合规的未成年账号，违规者最高可能被处以全球年销售额 6%的罚款，因此相关平台和监护人应提前核对年龄判定、账号处置及申诉规则。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.globalbankingandfinance.com/factbox-from-australia-europe-countries-move-curb-childrens/">Countries Move to Curb Children&#x27;s Social Media Access</a></li>
<li><a href="https://internetforkids.org/en/cyprus-social-media-ban-under-15/">Cyprus Bans Social Media for Children Under 15 — Internet for Kids</a></li>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2pJM2RiZkVoRlFtN1NTOTdZdV9pZ0FQAQ?hl=en-US&amp;gl=US&amp;ceid=US:en">Google News - News about Social media • children • Greece - Overview</a></li>
<li><a href="https://venturevpn.org/blogs/greece-social-media-ban-vpn-privacy">Greece Social Media Ban Under 15 : Privacy Guide | Venture VPN</a></li>

</ul>
</details>

**标签**: `#社交媒体监管`, `#儿童网络安全`, `#年龄验证`, `#欧盟科技政策`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储纪要释放进一步加息信号](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储 12 月 8 日至 9 日会议纪要显示，几乎所有官员预计还需加息，部分官员认为若通胀未明显向 2%目标靠拢，50 个基点的大幅加息也可能合适；本次会议已把联邦基金利率目标区间上调至 4%—4.25%，利率点阵图预计 2027 年至少再加息两次。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 12 月 8 日至 9 日，联邦公开市场委员会（FOMC）一致加息 25 个基点，将联邦基金利率目标区间上调至 4%—4.25%，而其长期通胀目标仍为 2%。

**「潜在影响」** 更久维持高利率并可能继续加息，会提高依赖信贷的企业和消费者融资成本，并可能推高国债收益率、压低债券价格。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fxstreet.com/news/fomc-minutes-set-to-reinforce-hawkish-fed-expectations-202612301500">FOMC minutes set to reinforce hawkish Fed expectations</a></li>
<li><a href="https://www.federalreserve.gov/monetarypolicy/files/fomcminutes20261209.pdf">Minutes of the Federal Open Market Committee, December 8 - 9 , 2026</a></li>
<li><a href="https://www.marketpulse.com/markets/fomc-december-2026-trading-playbook-fed-rate-hike-and-2027-dot-plot-in-focus/">FOMC December 2026 trading playbook: Fed rate hike and 2027 dot...</a></li>

</ul>
</details>

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [斯里兰卡计划率先运营无人驾驶电动空中出租车](https://www.cnbc.com/2026/12/31/sri-lanka-tourism-air-taxis-ehang-china.html) ⭐️ 7.0/10

斯里兰卡已向亿航智能颁发航空运营许可，据斯里兰卡民航局和亿航智能称，这是中国境外首张。公司计划在 2027 年 6 月底前，用约 6 架无人驾驶电动空中出租车在锡吉里耶旅游区开展观光服务。

rss · CNBC Finance · 12月30日 23:13

**「背景」** 斯里兰卡此前已测试这些车辆，并于 2026 年 11 月完成一次搭载政府官员的无人驾驶飞行。亿航虽已在中国取得适航证，但原定 2025 年 6 月底的载客计划至今尚未启动；今年北京发生有人驾驶的飞行器撞击摩天楼事故后，相关地区实施了无人机禁令。

**「影响」** 若首阶段运营顺利，相关服务将扩展至斯里兰卡另外两个旅游区，为游客提供新的空中观光交通方式。

**标签**: `#Sri Lanka`, `#Ehang`, `#eVTOLs`, `#aviation regulation`, `#tourism`

---