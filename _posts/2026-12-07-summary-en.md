---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 31 items, 8 important content pieces were selected

---

**Technology News**
1. [Anonymous Lean Submission Claims a Resolution-of-Singularities Proof](#item-tech-news-1) ⭐️ 8.0/10
2. [Hy4 and HyProver report 65 of 140 benchmark solves](#item-tech-news-2) ⭐️ 8.0/10
3. [DeepMind opens Formal Papers with nearly 28,000 Lean 4 formalizations](#item-tech-news-3) ⭐️ 8.0/10
4. [NSA Weighs Limits on AI-Powered Cryptography Research](#item-tech-news-4) ⭐️ 7.0/10
5. [Tianwen-2 Completes First Sampling of Asteroid 2016HO3](#item-tech-news-5) ⭐️ 7.0/10
6. [2026 China AI model inspections find training-data and MLPS gaps](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [Mercedes-Benz reaches preliminary German labor agreement](#item-finance-news-1) ⭐️ 7.0/10
2. [Nasdaq begins 23/5 trading, Telegram post says](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anonymous Lean Submission Claims a Resolution-of-Singularities Proof](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 8.0/10

An anonymous submission presents a Lean formalization that purports to resolve the longstanding resolution-of-singularities problem in algebraic geometry. If validated, it would be significant to algebraic geometers and formal-verification researchers, but the supplied material provides no theorem statement, Lean version, model-assistance details, or independent technical assessment. It should therefore be treated as an unverified claim rather than an established proof.

hackernews · fireflysentinel · Dec 7, 01:58 · [Discussion](https://news.ycombinator.com/item?id=50790089)

**「Resolution in Lean」** Resolution of singularities is the algebraic-geometric problem of replacing a singular variety with a smooth, birationally equivalent model while preserving its underlying geometric information. The accompanying overview describes the submission as a Lean 4 development over Mathlib, using toolchain \`v4.33.1\` with Mathlib revision \`0df444a360eaa60ab8c11dca51a86af692955474\` pinned in \`lakefile.toml\` and \`lake-manifest.json\`, and outlines the theorem statements and proof organization; it provides project context rather than independent validation of the anonymous proof.

**「Impact」** Researchers and Lean developers should not yet cite or build on the claimed resolution; the immediate consequence is a substantial independent-verification requirement. Independent experts need an auditable Lean build, stated version and dependencies, and confirmation of the theorem’s assumptions before treating it as established, especially because this problem has a history of incorrect published proofs and announcements and the submission is described as anonymous and distributed as a tar archive rather than a repository.

**「Significant Interest, Unresolved Questions」** Commenters described the submission as potentially transformative, with one framing it against a problem they said had remained open for roughly 60 years. Others questioned the anonymity and resources behind the work, requested information about the models used, and asked whether the result applies beyond algebraic geometry; these reactions show interest but not validation or consensus.

<details><summary>References</summary>
<ul>
<li><a href="https://www.math.ias.edu/~bhatt/resolutions/overview.pdf">An overview of the Resolution Lean project: statements and ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Resolution_of_singularities">Resolution of singularities - Wikipedia</a></li>
<li><a href="https://x.com/ElliotGlazer/status/2129751356437381543">Elliot Glazer on X: &quot;An anonymous mathematician has proven ...</a></li>

</ul>
</details>

**Tags**: `#Lean`, `#formal verification`, `#theorem proving`, `#algebraic geometry`, `#resolution of singularities`

---

<a id="item-tech-news-2"></a>
### [Hy4 and HyProver report 65 of 140 benchmark solves](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent reports that its open-weight Hy4 model solved 52 of 140 problems in a mathematical theorem-proving benchmark, while pairing Hy4 with the multi-agent HyProver system raised the total to 65 using Lean feedback. The result measures a model-and-tool workflow rather than unassisted mathematical reasoning, and the supplied evidence does not independently establish the solutions&\#x27; novelty, verification rigor, or broader research impact.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**「How the theorem-proving setup works」** The approach combines formal verification with iterative agent-based search: Hy4 proposes Lean proofs, Lean checks their validity, and HyProver coordinates multiple agents using the results as feedback. This differs from informal mathematical question answering because a proof must pass Lean’s checks rather than merely produce a plausible-looking explanation.

**「Impact for mathematics researchers」** For researchers and open-model developers, Tencent’s published Hy4 results and proof traces provide a concrete Lean-assisted workflow to reproduce and benchmark: the company reports that standalone Hy4 solved 52 of 140 HYM140 problems, while HyProver added 13 more. Teams evaluating the approach should independently check the Lean formalizations and benchmark conditions before treating the reported solutions as validated research advances.

**「Discussion focuses on Lean and compute」** Some commenters argued that Lean&\#x27;s trial-and-error feedback loop and available token budget matter more than raw model intelligence, while another suggested newer local Qwen models might achieve comparable results with suitable harnesses. One commenter reported that Hy4-Flash scored 32% on a 74-question AutoFormBench subset, versus 74% for Astra 6.2, but considered their low Qwen result likely to be a deployment issue; these anecdotes do not independently verify Tencent&\#x27;s 65-of-140 result.

<details><summary>References</summary>
<ul>
<li>Tencent HyMath: Hy4, HyProver and the Limits of AI as Mathematical Research Assistants</li>
<li>Tencent Publishes Hy4 HYM140 Results, Proof Traces and HyProver - Pandaily</li>
<li><a href="https://www.gate.com/news/detail/tencent-hy4-solves-52-open-math-problems-hyprover-adds-13-for-65-total-26115834">Tencent Hy4 Solves 52 Open Math Problems, HyProver Adds 13 ...</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#theorem proving`, `#open-source models`, `#Lean`, `#LLM agents`

---

<a id="item-tech-news-3"></a>
### [DeepMind opens Formal Papers with nearly 28,000 Lean 4 formalizations](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

Google DeepMind has open-sourced Formal Papers on GitHub, publishing AI-generated Lean 4 formalizations associated with nearly 28,000 mathematics and computer science papers across 43 repositories. The entries are described as checked by the Lean 4 kernel. The initial corpus flags 1,109 papers as having a disproved key conclusion; DeepMind says errors are expected and that formal theorem statements may deviate from the original papers, so the release does not establish that every source claim was represented correctly.

telegram · zaihuapd · Dec 7, 00:19

**「Background」** Formal Papers builds on PaperLib, a shared Lean 4 library of reusable definitions, structures, and theorems that underpins the paper-specific formalizations. This setup translates mathematical and computer-science claims into machine-checked Lean 4 proof artifacts rather than leaving them as informal prose.

**「Practical impact」** Lean 4 researchers and developers can inspect and reuse the open collection’s machine-checked formalizations through PaperLib, its shared library of reusable definitions, structures, and theorems. However, because 1,109 papers are labeled as having disproved key conclusions, users should check each theorem statement and status label before treating a formalization as a faithful validation of the original paper.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google-deepmind/ formal - papers : Open collection of...</a></li>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google - deepmind / formal - papers : Open collection of...</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#Lean 4`, `#AI theorem proving`, `#open-source research`, `#AI-generated proofs`

---

<a id="item-tech-news-4"></a>
### [NSA Weighs Limits on AI-Powered Cryptography Research](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 7.0/10

Reuters reports that the NSA is considering restrictions on AI companies’ cryptography research, including security-clearance requirements for researchers and priority NSA review of major AI-assisted code-breaking discoveries. Google, OpenAI, and Anthropic have reportedly paused such work at the NSA’s request, although no final rule, scope, or implementation date was described. OpenAI and Anthropic said slowing legitimate research would not prevent adversaries from obtaining similar findings.

hackernews · m-hodges · Dec 6, 20:29 · [Discussion](https://news.ycombinator.com/item?id=50787397)

**「Context」** The research at issue is AI-assisted cryptanalysis, meaning the use of advanced AI systems to find weaknesses in cryptographic schemes. Reuters characterized a proposed clearance requirement as potentially producing the strictest US restrictions on cryptographic technology since the 1990s, but the supplied report does not explain the proposal’s legal basis or exceptions.

**「Consequences」** The immediate effect is operational rather than merely prospective: Google, OpenAI, and Anthropic have reportedly stopped the relevant work. If the proposed conditions are adopted, laboratories conducting AI-assisted cryptanalysis could face clearance barriers and an NSA-first review process for major discoveries.

**「Community Reaction」** Commenters questioned whether the NSA has authority to restrict encryption shared domestically, noting that earlier US export controls did not cover all such sharing. Others speculated that the agency may be reacting to suspected classical cryptographic weaknesses or concern about the power of frontier AI labs; the report does not establish either explanation.

**Tags**: `#artificial-intelligence`, `#cryptography`, `#policy`, `#national-security`

---

<a id="item-tech-news-5"></a>
### [Tianwen-2 Completes First Sampling of Asteroid 2016HO3](https://www.globaltimes.cn/page/202612/1375665.shtml) ⭐️ 7.0/10

China’s Tianwen-2 probe has completed its first sampling operation on asteroid 2016HO3, with the China National Space Administration reporting that it successfully obtained material. According to Global Times, the probe autonomously aligned with the sampling site from 30 meters above the surface, descended vertically, touched down at 11:59, and ascended after collecting the sample. Since rendezvousing with the asteroid on July 1, 2026, Tianwen-2 has also gathered high-resolution images, spectra, and thermal-radiation data; it plans to continue sampling and scientific observations before departing for Earth in April 2027, although the report does not disclose the sample mass or further technical performance details.

telegram · zaihuapd · Dec 6, 07:39

**「Mission lead-up」** Tianwen-2 rendezvoused with 2016 HO3 on July 1, 2026, and spent the following months collecting high-resolution images, spectra, and thermal-radiation data. CNSA’s Dec. 5 mission update says the probe autonomously matched the asteroid’s rotation rate, attitude, and sampling-site position from an altitude of 30 meters before descending vertically for high-precision contact.

**「Scientific impact」** Researchers will have a physical specimen of 2016 HO3 available for terrestrial analysis only after Tianwen-2 completes further in-situ science and begins its planned April 2027 return trip; the sampling milestone itself does not provide immediate access to the material. The sources do not state the sample mass or confirm an Earth-arrival date, so the amount available for study and the timing of laboratory results remain uncertain.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnsa.gov.cn/n6758823/n6758838/c10820602/content.html">天 问 二 号 探测器 首 次 成功开展小行星 采 样</a></li>
<li><a href="https://www.cnsa.gov.cn/n6758823/n6758838/c10820602/content.html">天 问 二 号 探测器首次成功开展小行星 采 样</a></li>

</ul>
</details>

**Tags**: `#天问二号`, `#小行星采样`, `#中国航天`, `#空间科学`

---

<a id="item-tech-news-6"></a>
### [2026 China AI model inspections find training-data and MLPS gaps](https://mp.weixin.qq.com/s/fdZUBgsiKn0VWarOst-XnA) ⭐️ 7.0/10

China’s Ministry of Public Security Cybersecurity Bureau said that 2026 inspections of registered AI large models and services found training-data sourcing, annotation, or use problems at more than 60% of enterprises. The review also identified more than 200 AI services that had not implemented the cybersecurity graded protection system. The bureau said that filing an underlying model does not exempt downstream providers: applications serving the public must separately complete registration and a security assessment. The report did not disclose the sample size, detailed assessment criteria, deadlines, or specific enforcement measures.

telegram · zaihuapd · Dec 6, 08:43

**「Regulatory context」** China’s Public Security Ministry promulgated Order No. 176, the Measures for Cybersecurity Supervision and Inspection by Public Security Organs, on August 6, 2026; it took effect on October 1, 2026, replacing the 2018 Internet Cybersecurity Supervision and Inspection Provisions. The announcement also draws a relevant compliance boundary: filing a foundation model does not exempt its application layer, which must independently complete registration and a security assessment before serving the public.

**「Compliance impact for AI providers」** Providers of public-facing AI applications should audit the provenance, labeling, and use of training data and verify that their application layer has its own registration, security assessment, and graded-protection controls. Under the bureau’s stated policy, model-level filing alone does not establish downstream compliance.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mps.gov.cn/n6557558/c10576497/content.html">《公安机关网络空间安全监督检查办法》（公安部令第176号）</a></li>
<li><a href="https://app.mps.gov.cn/gdnps/files/c10576548/10576575.pdf">公安机关网络空间安全监督检查办法</a></li>

</ul>
</details>

**Tags**: `#AI大模型`, `#训练数据治理`, `#网络安全`, `#合规监管`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Mercedes-Benz reaches preliminary German labor agreement](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 7.0/10

Mercedes-Benz and labor representatives reached a preliminary agreement to retain all German factories while employees work 2.5 additional hours per week without added pay, replacing the 35-hour workweek. The parties said Mercedes-Benz will invest more than €7 billion in German vehicle-assembly and component plants, but the agreement remains preliminary.

telegram · zaihuapd · Dec 6, 13:46

**「Background」** The tentative agreement follows a prolonged standoff between Mercedes-Benz and labor leaders over the future of the company’s German production footprint.

**「Impact」** Under the tentative deal, Mercedes-Benz employees at German assembly and component plants will work 2.5 additional hours per week without extra pay, while the company will invest more than €7 billion and keep all German plants open, reducing the immediate risk of closures.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-05/mercedes-reaches-deal-to-end-35-hour-week-keep-plants-open">Mercedes - Benz to End 35 - Hour Week , Invest € 7 Billion ... - Bloomberg</a></li>
<li><a href="https://www.usatoday.com/story/business/autos/foreign/2026/12/05/mercedes-benz-reaches-labor-deal-in-germany-after-strikes/93102504007/">Mercedes-Benz reaches labor deal in Germany after strikes</a></li>
<li><a href="https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f">Mercedes-Benz, General Works Council, IG Metall and ...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-05/mercedes-reaches-deal-to-end-35-hour-week-keep-plants-open">Mercedes-Benz to End 35-Hour Week, Invest €7 Billion to Keep ...</a></li>

</ul>
</details>

**Tags**: `#梅赛德斯-奔驰`, `#德国汽车产业`, `#劳资协议`, `#工厂投资`, `#就业`

---

<a id="item-finance-news-2"></a>
### [Nasdaq begins 23/5 trading, Telegram post says](https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading?hl=zh-CN) ⭐️ 7.0/10

A Telegram post claims Nasdaq launched 23/5 trading on December 6, 2026, opening five days a week for 23 hours with a daily maintenance pause from 9:00 a.m. to 10:00 a.m. Beijing time; the supplied material does not independently verify the launch.

telegram · zaihuapd · Dec 7, 02:41

**「Background」** “23/5” is industry shorthand for 23 hours of trading on each of five trading days. Nasdaq’s October explainer said the expanded U.S. equities schedule would begin Sunday, Dec. 6, 2026, at 9 p.m. U.S. Eastern Time.

**「Market impact」** Investors with access to Nasdaq’s extended-hours trading will have more time to react to overnight news and price moves, while the longer overlap with China’s trading day could let A-share investors respond sooner to Nasdaq-linked developments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading">Nasdaq Explains: What is 23/5 Trading?</a></li>
<li><a href="https://www.nasdaq.com/economic-institute/the-print/all-about-how-235-trading-will-work">All About How 23/5 Trading Will Work - Nasdaq</a></li>
<li><a href="https://am.jpmorgan.com/us/en/asset-management/adv/insights/etf-insights/23-5-trading-what-investors-should-know/">23/5 trading: What investors should know | J.P. Morgan Asset ...</a></li>

</ul>
</details>

**Tags**: `#纳斯达克`, `#美股市场`, `#交易时段`, `#市场基础设施`, `#跨市场联动`

---