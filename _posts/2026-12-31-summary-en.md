---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 35 items, 11 important content pieces were selected

---

**Technology News**
1. [NIST Updates Post-Quantum Transition and Algorithm Disallowance Timelines](#item-tech-news-1) ⭐️ 8.0/10
2. [China’s First Mandatory L2 Driving Assistance Standard Takes Effect in 2027](#item-tech-news-2) ⭐️ 8.0/10
3. [Terminal Fingerprinting via Escape Sequences, Timing, and Side Channels](#item-tech-news-3) ⭐️ 7.0/10
4. [Ladybird brings its browser engine to Windows in alpha](#item-tech-news-4) ⭐️ 7.0/10
5. [USB-C’s Hidden Interoperability Problems](#item-tech-news-5) ⭐️ 7.0/10
6. [IBM Consulting reportedly shifts most visa cases from H-1B to L-1](#item-tech-news-6) ⭐️ 7.0/10
7. [Qwen-Image-3.5 Adds 100-Round Editing and RGBA Output](#item-tech-news-7) ⭐️ 7.0/10
8. [Xiaomi-Robotics-2 Claims 20-Hour Factory Run](#item-tech-news-8) ⭐️ 7.0/10
9. [Greece Bans Social Media Use by Children Under 15](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [Fed officials signal further rate hikes](#item-finance-news-1) ⭐️ 9.0/10
2. [Sri Lanka Issues Ehang Air-Taxi Certificate for Sigiriya](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NIST Updates Post-Quantum Transition and Algorithm Disallowance Timelines](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

On December 30, 2026, five U.S. federal agencies, including the NSA and NIST, jointly urged faster migration to post-quantum cryptography, and NIST updated its cryptographic transition guidance the same day. The milestones deprecate elliptic-curve algorithms below 384 bits and schedule their disallowance after December 31, 2027; RSA and elliptic-curve cryptography using P-384 or larger curves are marked for deprecation after December 31, 2028, while algorithms such as RSA are planned for full disallowance after 2032. The statement calls for immediate mitigation of DSA, deprecated Diffie-Hellman groups, and pairing cryptography, while also identifying P-256 and Ed25519 as affected algorithms. These are standards deadlines rather than proof that deployments have already migrated, and the supplied material gives no algorithm-specific replacement guidance for SSH keys, JWTs, or certificates.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「NIST’s staged transition framework」** NIST’s Cryptographic Algorithm Transitions project is the standing framework for approving cryptographic algorithms, key sizes and parameters while setting dates on which those approvals end. Its staged model distinguishes deprecation of RSA and elliptic-curve cryptography on P-384-or-larger curves after December 31, 2028, from the planned general disallowance of quantum-vulnerable public-key algorithms after December 31, 2032, providing the baseline for the revised migration timetable.

**「Deadline-driven migration planning」** NIST’s stated deadlines make migration a compatibility issue for systems that use RSA or elliptic-curve cryptography: ECC below 384 bits is slated to be disallowed after December 31, 2027, while RSA and P-384-or-larger ECC are to be deprecated after 2028 and planned for disallowance after 2032. Security and platform teams should inventory SSH keys, TLS, JWTs, X.509 certificates, and code-signing dependencies now, then confirm post-quantum or hybrid support with protocol and library vendors before changing production formats. The announcement specifically calls for immediate mitigation of DSA, deprecated Diffie–Hellman groups, and pairing cryptography, while also identifying P-256 and Ed25519 among the affected ECC algorithms.

**「Community Reaction」** Commenters disagreed over the announcement&\#x27;s substance and urgency: eterm said its main addition was aggressive post-quantum deadlines, while AnotherGoodName argued that timelines extending two years or more are too conservative. A practical question about which algorithms to use now for SSH keys and JWTs remained unanswered, and 5G\_activated&\#x27;s suggestion that the 256-bit elliptic-curve change might reflect a classical attack was explicitly speculation.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions/timelines">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://www.stingrai.io/blog/rsa-quantum-computing-threat-2026">Is RSA Quantum Safe? RSA -2048 and Q-Day Estimates 2026</a></li>
<li><a href="https://irmcon.ca/blog/post-quantum-cryptography/">Post - Quantum Cryptography Migration | IRM Consulting &amp; Advisory</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cryptographic standards`, `#algorithm migration`, `#NIST`

---

<a id="item-tech-news-2"></a>
### [China’s First Mandatory L2 Driving Assistance Standard Takes Effect in 2027](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 8.0/10

China’s State Administration for Market Regulation announced that GB 47955—2026, the country’s first mandatory national standard for L2 combined driving assistance, will take effect on January 1, 2027. The standard divides systems into three capability tiers: basic single-lane assistance, basic multi-lane assistance, and navigation driving assistance. It requires driver-state monitoring and human-machine interaction, clarifies responsibility boundaries between drivers and systems, adds testing scenarios such as construction-zone recognition and response and roundabout navigation, and specifies data-recording requirements.

telegram · zaihuapd · Dec 30, 13:38

**「How the three L2 capability tiers fit」** L2 combined driving assistance is not a self-driving mode: the driver must monitor the system and remains responsible for the vehicle’s operation. Within that boundary, GB 47955—2026, officially titled《智能网联汽车 组合驾驶辅助系统安全要求》, distinguishes basic single-lane assistance, basic multi-lane assistance, and navigation driving assistance by the scope of functions covered.

**「What the mandatory L2 standard requires of automakers」** From January 1, 2027, automakers and suppliers of L2 combined driver assistance must align their functions with GB 47955—2026, the first mandatory Chinese national standard for L2, which was officially released in late June 2026 by MIIT and takes effect on that date; the reported rules require each system to fit one of three declared capability tiers \(basic single-lane, basic multi-lane, navigation driving assistance\), provide driver state detection and human–machine interaction, and satisfy testing and data-recording requirements that include domestic scenarios such as construction-zone recognition and response and roundabout negotiation. In practice this means the L2 features sold today can no longer be presented as one undifferentiated capability: the responsible-human boundary fixed by the standard must be reflected in HMI, marketing claims, and the recorded event data that support validation, so development teams have to re-engineer and re-test driver monitoring and scenario handling before the effective date — although the brief report does not spell out transition arrangements for vehicles already type-approved. One trade-press blog post framed the standard as short-term pressure but beneficial long term for the commercial vehicle sector, arguing that combined driving assistance is a vehicle-level safety solution rather than a stack of components; that assessment is commentary, not a measured outcome.

<details><summary>References</summary>
<ul>
<li><a href="https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=A606486C4B8AFC2BE009FE3705E31B2E">国家标准| GB 47955 - 2026</a></li>
<li><a href="https://std.samr.gov.cn/gb/search/gbDetailed?id=208E903AB5FC79F3E06397BE0A0AB2B9">国家标准 - 全 国标准信息公共服务平台</a></li>
<li><a href="https://www.csdn.net/detail/webblog_35052104/51716">Gb 47955 — 2026 ... - csdn</a></li>
<li><a href="https://news.qq.com/rain/a/20260701A07LSK00">GB 47955 - 2026 ...</a></li>
<li><a href="https://www.chinanews.com.cn/cj/2026/07-02/10651093.shtml">chinanews.com.cn/cj/ 2026 /07-02/10651093.shtml</a></li>

</ul>
</details>

**Tags**: `#L2 autonomous driving`, `#automotive safety standards`, `#human-machine interaction`, `#driving AI`, `#China regulation`

---

<a id="item-tech-news-3"></a>
### [Terminal Fingerprinting via Escape Sequences, Timing, and Side Channels](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

The 40C3 presentation “Fingerprinting the Terminally Online” demonstrates how a program can probe a terminal emulator with crafted escape sequences and identify it through Unicode-width behavior, cursor-position-report latency, and filesystem side channels. It also examines using terminal characteristics for font-aware graphics rendering, making adaptation a potential privacy-sensitive fingerprinting surface rather than only a compatibility check. The item presents research and demonstrations, not a newly shipped terminal feature or standardized detection mechanism.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Historical context」** Terminal escape sequences have long posed security risks: the 40C3 event description cites PK Safe ANSI’s work on blocking keyboard-remapping attacks in the 1990s and HD Moore’s 2003 paper on terminal-emulator security, particularly command injection through window-title sequences. This talk builds on that history by treating implementation-specific responses to escape sequences as signals that can identify a terminal emulator without directly exploiting those commands.

**「Practical Consequences」** Terminal applications that render font-sensitive Unicode art could use identified terminal characteristics to produce more faithful PNG or animated GIF exports, as Durdraw’s developer described. The same probes can reveal a user’s terminal and environment, while commenters questioned unreliable automatic color-depth detection, making user override and explicit capability selection relevant compatibility safeguards.

**「Community Reaction」** jquast, who has worked on terminal identification for several years, cited unique Unicode-width measurements and cursor-position-report latency as practical fingerprinting signals and pointed to the ttyscan and blessed projects. nuc1e0n challenged automatic ANSI color-depth detection as unreliable and privacy-invasive, while Bender asked whether the fingerprinting code would be released; the discussion therefore treats the talk as promising research rather than a settled detection standard.

<details><summary>References</summary>
<ul>
<li><a href="https://fahrplan.events.ccc.de/congress/2026/fahrplan/event/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color/">[40c3] Fingerprinting the Terminally Online: Lies, Damned ...</a></li>

</ul>
</details>

**Tags**: `#terminal-emulators`, `#security`, `#fingerprinting`, `#escape-sequences`, `#unicode`

---

<a id="item-tech-news-4"></a>
### [Ladybird brings its browser engine to Windows in alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird is now available for Windows in an alpha release, giving Windows users and developers access to its independently developed, non-Chromium browser engine. The release expands the potential use of Ladybird as an embeddable web runtime, but it remains experimental and the supplied item provides no production-readiness or stable-release details.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an independently developed, non-Chromium browser engine, giving Windows developers a web-rendering implementation outside Chromium’s code base. Its Windows distribution is explicitly an alpha, starting with version 2026.53.0, so it should be treated as experimental rather than as evidence of full production-grade compatibility or stability.

**「Windows developers can test Ladybird as a rendering backend」** The Windows alpha gives application developers an opportunity to test Ladybird’s independent engine as an alternative to Chromium-based rendering for embedded web content. The release remains experimental, and community testers reported slower canvas and WebAssembly workloads on macOS and roughly 1.5 GB of memory use across several heavy sites, so teams should benchmark compatibility and resource consumption before adopting it; Ladybird is licensed under BSD 2-Clause, allowing reuse under its terms.

**「Community discussion」** Rezo praised Ladybird’s small runtime, performance, APIs, and suitable license for embedding, reporting that it rendered web content through a shared-memory buffer for the tgk.dev terminal-graphics framework. Other tests were less definitive: gregsadetsky reported some canvas and WebAssembly workloads lagging Chrome by roughly 50–100 ms, while spapas82 measured memory usage rising from 112 MB at startup to about 1.5 GB across several heavy sites before falling after they were closed; these are anecdotal reports rather than formal benchmarks.

<details><summary>References</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser) - Wikipedia</a></li>
<li><a href="https://codebumble.net/insights/ladybird-browser-alpha-2026-47-8-independent-engine">Ladybird Browser Alpha: Engine Benchmarks &amp; Caveats</a></li>

</ul>
</details>

**Tags**: `#Ladybird`, `#browser engines`, `#Windows`, `#web platform`, `#systems engineering`

---

<a id="item-tech-news-5"></a>
### [USB-C’s Hidden Interoperability Problems](https://chuck.is/usb-c/) ⭐️ 7.0/10

A technical deep dive explains why USB-C has not eliminated connection and charging hassles despite its physical standardization, focusing on USB Power Delivery compliance, resistor-based identification, and interoperability failures. The article presents these as implementation-level problems that can cause charging failures without indicating whether the cable, port, or device is responsible, and discusses diagnostic tools rather than announcing a specification or product change. Readers cited whatcable for macOS and usbeehive, a Linux project with a GNOME extension, as concrete options for investigating cable behavior.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**「Why USB-C was expected to work everywhere」** USB-C spread on the promise that a single reversible connector could replace every legacy port, but the standard attaches different capabilities to the same physical plug shape: cables and ports differ in supported data rates, video alt-modes and USB Power Delivery limits, so a cable that physically fits may still refuse to charge or negotiate the intended mode. That gap between identical-looking connectors and unequal capabilities was documented early, with coverage of USB-C myths noting that the plug being symmetrical on both ends says nothing about what any particular port or cable actually supports.

**「Practical Impact」** Users cannot infer charger compatibility from the USB-C connector alone; if charging fails silently, they may need to test the charger, cable, and device separately or use a diagnostic utility. Hardware vendors still need correct USB Power Delivery behavior and resistor-based identification for reliable interoperability.

**「Community Discussion」** Some commenters argue that USB-C traded visible plug incompatibility for opaque failures and a proliferation of non-compliant, device-specific charging combinations, while others praise the convenience of carrying one connector and charger across devices. The commenters recommended whatcable and usbeehive for diagnosis, and one asked whether a registry of compliant component part numbers exists.

<details><summary>References</summary>
<ul>
<li><a href="https://www.slashgear.com/2065258/usbc-myths-that-you-need-to-stop-believing/">5 USB - C Myths That You Need To Stop Believing</a></li>

</ul>
</details>

**Tags**: `#USB-C`, `#Power Delivery`, `#hardware interoperability`, `#open-source tooling`

---

<a id="item-tech-news-6"></a>
### [IBM Consulting reportedly shifts most visa cases from H-1B to L-1](https://www.lawcommentary.com/articles/ibm-visa-green-card-sponsorship-december-31-deadline) ⭐️ 7.0/10

IBM reportedly will stop filing or renewing H-1B petitions for most IBM Consulting positions, with December 31, 2026 given as the deadline, while increasing its use of employer-tied L-1 visas. The change is not described as a halt to all U.S. sponsorship, and the available report does not identify exceptions or quantify the affected roles or workers. It would also leave more transferred employees dependent on continued employment with IBM and qualifying intracompany transfers rather than allowing them to change U.S. employers.

hackernews · duhast · Dec 30, 17:52 · [Discussion](https://news.ycombinator.com/item?id=51121758)

**「Visa-policy context」** IBM Consulting’s policy concerns employer-sponsored immigration rather than a general ban on hiring foreign nationals: H-1B employment depends on an employer petition, while L-1 status is tied to an eligible intracompany transfer. Earlier reports said IBM would discontinue sponsorship for most consulting roles and gave affected U.S.-based employees until December 31 to relocate abroad or leave, making each worker’s visa category the key practical distinction.

**「Narrower sponsorship path for IBM Consulting workers」** Current H-1B holders and candidates requiring sponsorship for U.S. IBM Consulting positions should plan without an IBM-filed petition or renewal, except where another arrangement applies. The change affects a division that IBM says employs more than 150,000 consultants and increases its reliance on the employer-tied L-1 pathway.

**「Discussion highlights scope and worker uncertainty」** One commenter disputed the broad framing of the headline, arguing that the action applies specifically to IBM Consulting and that IBM&\#x27;s large India-based workforce and expected shift to L-1 visas are essential context; those details were not independently confirmed in the supplied material. Other commenters focused on the abruptness of immigration-policy changes for immigrant workers, including one anecdotal account of a family having to leave the United States with little notice.

<details><summary>References</summary>
<ul>
<li><a href="https://www.lawfirm4immigrants.com/ibm-ends-visa-green-card-sponsorship-consulting-2026/">IBM Ends H-1B &amp; Green Card Sponsorship: Worker Options</a></li>
<li><a href="https://economictimes.indiatimes.com/nri/work/ibm-gives-h-1b-green-card-holders-3-weeks-to-relocate-from-us-or-leave-company-december-31-deadline-set/articleshow/136180168.cms">IBM gives H-1B holders, other green card hopefuls 3 weeks to ...</a></li>
<li><a href="https://pathandpay.com/articles/ibm-to-end-most-immigration-sponsorships-in-consulting">IBM Cuts Most Visa Sponsorships in Consulting — Path &amp; Pay</a></li>
<li><a href="https://www.ibm.com/consulting">Business Consulting Services | IBM</a></li>

</ul>
</details>

**Tags**: `#IBM`, `#H-1B visas`, `#tech labor`, `#global consulting`, `#immigration policy`

---

<a id="item-tech-news-7"></a>
### [Qwen-Image-3.5 Adds 100-Round Editing and RGBA Output](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen announced Qwen-Image-3.5 for users of its image-generation and editing API, supporting text-to-image generation, image-to-image generation, and multi-turn editing. Qwen claims the model maintains pixel-level consistency through more than 100 editing rounds, accepts up to 10 reference images, produces native RGBA images with transparency, and renders text in dozens of languages. API input images cost $0.008 each at either 1K or 2K resolution, while outputs cost $0.012 per 1K image and $0.024 per 2K image; the supplied material includes no benchmarks or third-party validation of the stated capabilities.

telegram · zaihuapd · Dec 30, 09:56

**「Background」** Qwen’s documentation describes Qwen-Image-3.5 as both a generator and an editor, accepting selection, mask, and smudge controls alongside as many as 10 reference images. It frames the 3.5 release as an upgrade to the previous Qwen image model in inference speed and consistency, although the cited material provides no comparative benchmark figures; “native RGBA” means the output includes an alpha channel for transparent regions, enabling direct compositing without a separate background-removal step.

**「Impact on image-application developers」** API-based developers can use Qwen-Image-3.5 to combine text-to-image, image-to-image, and repeated editing, including reference-guided revisions with up to 10 images, native RGBA output, and multilingual text rendering. Its published per-image pricing makes these workflows directly budgetable, but 2K output costs $0.024 versus $0.012 at 1K, before the $0.008 per-input-image charge, so applications should limit resolution, reference count, and edit iterations. The claimed pixel-level consistency after 100-plus rounds and improved speed remain vendor-reported in the available material, so production teams should benchmark their own editing sequences.

<details><summary>References</summary>
<ul>
<li><a href="https://platform.qianwenai.com/docs/models/qwen-image-3-5">qwen-image-3.5 - 千问AI平台</a></li>
<li><a href="https://www.datalearner.com/ai-models/pretrained-models/qwen-image-3-5">Qwen - Image - 3 . 5 价 格 、Token Plan Credits 与规 格</a></li>
<li><a href="https://developer.aliyun.com/article/1809175">阿里千问图像 模 型 Qwen - Image - 3 . 5 发布：百轮编辑不跑偏，附 API ...</a></li>
<li><a href="https://qwen.ai/blog?id=qwen-image-3.5">Qwen - Image - 3 . 5 正式发布： 生 编一体，百轮如初</a></li>

</ul>
</details>

**Tags**: `#Qwen`, `#图像生成`, `#图像编辑`, `#生成式AI`, `#API定价`

---

<a id="item-tech-news-8"></a>
### [Xiaomi-Robotics-2 Claims 20-Hour Factory Run](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi announced Xiaomi-Robotics-2, an embodied AI model that it says achieved 78.1% average task progress and a 54.2% success rate across 48 open-task evaluations. In a Xiaomi auto factory, two robots reportedly operated autonomously for 20 continuous hours and folded 3,294 material bins. Xiaomi also claims the model matches its previous generation&\#x27;s performance with one-fifth of the fine-tuning data, but its plans to open-source the model and provide API access have not yet been accompanied by code, documentation, licensing terms, or a release date.

telegram · zaihuapd · Dec 30, 11:40

**「Background」** Xiaomi-Robotics-2 follows the previous generation of Xiaomi’s robot foundation model; Xiaomi claims it matches the predecessor’s full-data fine-tuning performance using one-fifth as much fine-tuning data. “Out of the box” refers to zero-shot operation in environments not represented during training, which related coverage describes as demonstrations across more than 200 open tasks. The model was not yet open-sourced at announcement: the GitHub repository contained only a README and license file, and no release date was specified.

**「Adoption Requires a Public Release」** Robotics developers cannot yet treat Xiaomi-Robotics-2 as a generally available foundation model; practical adoption depends on the promised code, model artifacts, API documentation, and license terms being released.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/xiaomi-robotics-2-generalist-robot-model-200-tasks-3294-boxes-robocasa365-december-2026">Xiaomi-Robotics-2: 200+ Tasks, 69.2% RoboCasa365 Explained ...</a></li>
<li><a href="https://robottoday.com/industry-briefing/xiaomi-releases-xiaomi-robotics-2-after-robots-fold-3-294-bins-in-20-hours/23455">Xiaomi Releases Xiaomi-Robotics-2 After Robots Fold 3,294 ...</a></li>
<li><a href="https://cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g">小米发布Xiaomi-Robotics-2：具身模型走向开放场景“开箱即用”</a></li>

</ul>
</details>

**Tags**: `#embodied AI`, `#robotics`, `#open-source models`, `#Xiaomi`, `#machine learning`

---

<a id="item-tech-news-9"></a>
### [Greece Bans Social Media Use by Children Under 15](https://thenextweb.com/news/greece-social-media-ban-under-15-starts-1-january) ⭐️ 7.0/10

Starting January 1, Greece will prohibit children under 15 from using Facebook, Instagram, TikTok, and LinkedIn, becoming the first EU country to impose a nationwide ban of this kind. YouTube and Snapchat will remain available, but their social features will be restricted. The law, passed in October, applies age cutoffs by birth year: the source says those born in 2012 may still use the services, while those born in 2013 must wait until January 1, 2028. Meta and TikTok have pledged to deactivate underage accounts, and noncompliant platforms may face fines of up to 6% of global annual sales.

telegram · zaihuapd · Dec 30, 15:23

**「Broader European age restrictions」** Before Greece’s rule took effect, TikTok, Facebook and Snapchat generally imposed a minimum signup age of 13, while child-safety advocates argued that existing controls were insufficient. Cyprus was also reported as having an under-15 social-media ban, but the available material does not specify its implementation date, so Greece’s claim to be the EU’s first depends on which restrictions were actually in force and how their scope was defined.

**「Immediate compliance impact」** Children born in 2013 will be blocked from Facebook, Instagram, TikTok, and LinkedIn in Greece from January 1, 2027, while the 2012 birth cohort remains eligible; on YouTube and Snapchat, only social features are restricted. Platforms must adapt account registration and age checks and deactivate ineligible minor accounts, with noncompliance carrying fines of up to 6% of global annual sales.

<details><summary>References</summary>
<ul>
<li><a href="https://www.globalbankingandfinance.com/factbox-from-australia-europe-countries-move-curb-childrens/">Countries Move to Curb Children&#x27;s Social Media Access</a></li>
<li><a href="https://internetforkids.org/en/cyprus-social-media-ban-under-15/">Cyprus Bans Social Media for Children Under 15 — Internet for Kids</a></li>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2pJM2RiZkVoRlFtN1NTOTdZdV9pZ0FQAQ?hl=en-US&amp;gl=US&amp;ceid=US:en">Google News - News about Social media • children • Greece - Overview</a></li>
<li><a href="https://venturevpn.org/blogs/greece-social-media-ban-vpn-privacy">Greece Social Media Ban Under 15 : Privacy Guide | Venture VPN</a></li>

</ul>
</details>

**Tags**: `#社交媒体监管`, `#儿童网络安全`, `#年龄验证`, `#欧盟科技政策`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed officials signal further rate hikes](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

Minutes from the Federal Reserve’s Dec. 8-9 meeting showed almost all officials expected further interest-rate increases after unanimously raising the target range to 4%-4.25%; some said a 50-basis-point move could be appropriate if inflation fails to make convincing progress toward 2%.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** At the Dec. 8–9 FOMC meeting, the Fed unanimously raised its overnight federal-funds target range by 25 basis points to 4%–4.25%. Officials described inflation as broad-based and stalled above the Fed’s 2% goal; they estimated the neutral rate—the level intended neither to restrain nor boost growth—at 3.4%, up 0.2 percentage point from September, and noted that sufficiently restrictive policy could soften labor-market conditions.

**「Impact」** If the Fed follows through with the additional 2027 increases indicated by its projections, households and businesses would likely face tighter credit and higher borrowing costs, while Treasury and rate-sensitive equity investors would remain sensitive to changes in the expected rate path.

<details><summary>References</summary>
<ul>
<li><a href="https://www.federalreserve.gov/monetarypolicy/files/fomcminutes20261209.pdf">Minutes of the Federal Open Market Committee, December 8 - 9 , 2026</a></li>
<li><a href="https://www.marketpulse.com/markets/fomc-december-2026-trading-playbook-fed-rate-hike-and-2027-dot-plot-in-focus/">FOMC December 2026 trading playbook: Fed rate hike and 2027 dot...</a></li>
<li><a href="https://www.mexc.com/learn/article/january-2027-fed-rate-hike-odds">January 2027 Fed Rate Hike : What the 80% Odds Leave Out</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [Sri Lanka Issues Ehang Air-Taxi Certificate for Sigiriya](https://www.cnbc.com/2026/12/31/sri-lanka-tourism-air-taxis-ehang-china.html) ⭐️ 7.0/10

Sri Lanka&\#x27;s aviation authority has issued Ehang its first air operator certificate outside China, allowing a planned launch of self-driving electric air taxis around the Sigiriya tourist region by the end of June with about six aircraft.

rss · CNBC Finance · Dec 30, 23:13

**「Background」** Ehang received an airworthiness certificate in China last year but has not begun the tourist flights once planned there for June 2025; Sri Lanka tested the aircraft and completed a pilotless flight with government officials last month.

**「Impact」** If the rollout succeeds, visitors to Sigiriya would gain a new sightseeing option and the service could expand to two other tourist areas; Ehang&\#x27;s CFO argued for centrally managed fleets using predetermined routes because of safety risks.

**Tags**: `#Sri Lanka`, `#Ehang`, `#eVTOLs`, `#aviation regulation`, `#tourism`

---