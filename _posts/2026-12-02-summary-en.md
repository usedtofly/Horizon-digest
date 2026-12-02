---
layout: default
title: "Horizon Summary: 2026-12-02 (EN)"
date: 2026-12-02
lang: en
---

> From 42 items, 14 important content pieces were selected

---

**Technology News**
1. [NSA Urges Immediate Post-Quantum Cryptography Migration](#item-tech-news-1) ⭐️ 8.0/10
2. [CellGemma targets cellular-response prediction for cancer-therapy discovery](#item-tech-news-2) ⭐️ 8.0/10
3. [Chinese cloud firms shift Nvidia budgets to domestic AI chips](#item-tech-news-3) ⭐️ 8.0/10
4. [Finding credentials for ISP routers and ONTs](#item-tech-news-4) ⭐️ 7.0/10
5. [Code-Driven AI Illustrations: Editability Versus Visual Quality](#item-tech-news-5) ⭐️ 7.0/10
6. [Astral’s ty 1.0 targets production Python type checking](#item-tech-news-6) ⭐️ 7.0/10
7. [AT Protocol Spaces enters public beta](#item-tech-news-7) ⭐️ 7.0/10
8. [Amazon Launches Ergo, a 1.1T-Parameter Open-Weight MoE Model](#item-tech-news-8) ⭐️ 7.0/10
9. [Chinese team reports 1 Tbps satellite laser downlink experiment](#item-tech-news-9) ⭐️ 7.0/10
10. [Xiaomi releases embodied multi-view generation and editing model](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [China to license exports of large humanoid robots](#item-finance-news-1) ⭐️ 8.0/10
2. [Warren Buffett dies at 96](#item-finance-news-2) ⭐️ 7.0/10
3. [Shanghai&\#x27;s Annual Inbound Visitors Exceed 10 Million](#item-finance-news-3) ⭐️ 7.0/10
4. [U.S. population may decline for the first time in 2026](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NSA Urges Immediate Post-Quantum Cryptography Migration](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

The NSA advised prioritizing a transition from quantum-vulnerable cryptography to post-quantum algorithms to reduce the risk that adversaries will collect encrypted data now and decrypt it once future capabilities become available. This is a migration policy rather than an announcement that current cryptography has been broken, and the supplied material does not include substantial implementation guidance.

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**「Why Migration Starts Now」** The concern is the “harvest now, decrypt later” threat: adversaries can collect encrypted data today and attempt to decrypt it once quantum-capable cryptanalysis becomes available. NSA is therefore advising a transition away from quantum-vulnerable algorithms; the announcement does not indicate that RSA, ECDSA, or other current cryptography has already been broken.

**「Action for organizations」** For organizations following NSA guidance, post-quantum migration becomes an immediate architecture, procurement, and risk-management task: inventory cryptographic systems and assets, prioritize the most sensitive and critical assets, and plan replacements for vulnerable components with NSA-endorsed CNSA 2.0 algorithms. Teams should not assume a drop-in migration, because NSA’s earlier CNSA 2.0 notice noted that final standards and FIPS-validated implementations were not yet available; subsequent joint guidance calls for migration planning, while a draft commercial guidance addendum addresses implementation timelines.

**「Community Discussion」** Commenters interpreted the language as an effort to accelerate post-quantum adoption, not evidence that RSA or ECDSA has already been broken; one also cited a separate NSA assessment that recent advances do not pose an immediate, widespread threat. Another commenter said NSA&\#x27;s CNSA 2.0 still permits AES-256, SHA-384, and SHA-512 while deprecating other older or weaker choices.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50730738">NSA Advises Immediate Transition to Post - Quantum Cryptography</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/3148990/nsa-releases-future-quantum-resistant-qr-algorithm-requirements-for-national-se/">NSA Releases Future Quantum -Resistant (QR) Algorithm...</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/3498776/post-quantum-cryptography-cisa-nist-and-nsa-recommend-how-to-prepare-now/">Post - Quantum Cryptography : CISA, NIST, and NSA Recommend...</a></li>
<li><a href="https://www.nsa.gov/Portals/75/documents/resources/everyone/csfc/capability-packages/CSfC+Post+Quantum+Cryptography+Guidance+Addendum+1_0+Draft+_5.pdf?ver=wCGPoDQXcJKEWTgbH8xsRA==">COMMERCIAL SOLUTIONS for CLASSIFIED</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cryptographic migration`, `#cybersecurity`, `#NSA guidance`, `#harvest-now-decrypt-later`

---

<a id="item-tech-news-2"></a>
### [CellGemma targets cellular-response prediction for cancer-therapy discovery](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 8.0/10

Google DeepMind presented CellGemma, a fine-tuned language model designed to predict cellular responses and support cancer-therapy discovery. The project is intended to accelerate therapeutic research, but the supplied material does not establish clinical effectiveness, report independent validation, or specify model availability and deployment conditions.

hackernews · estebandalelr · Dec 2, 08:41 · [Discussion](https://news.ycombinator.com/item?id=50726701)

**「Background」** CellGemma applies autoregressive language modeling to transcriptional-response prediction, covering perturbations by small molecules, genetic changes, cytokines, and clinical treatments. The associated report identifies a key challenge for biological foundation models: many fail to outperform the empirical cell-population mean response, making performance against that simple baseline an important test of contextual biological modeling.

**「Impact on therapy research」** Developers can download the open CellGemma-e4b weights or use a Google Colab workflow to combine baseline gene expression with perturbational information and help prioritize cancer-therapy candidates. In one reported application, CellGemma predictions guided drug testing in thyroid cancer cell lines with low or undetectable GPNMB, supporting its use as a screening aid but not as a replacement for wet-lab validation, because the cited result does not establish clinical effectiveness.

**「Community discussion」** One commenter who read the paper argued that CellGemma&\#x27;s context-aware predictions should be evaluated against a mean-expression baseline, which some competing models reportedly fail to beat. Other commenters remained skeptical that high-level token prediction can adequately capture cellular biology, while one expressed confidence that AI-based biological modeling is the right long-term direction.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf">Predicting Transcriptional Responses to Diverse Perturbations ...</a></li>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer ...</a></li>
<li><a href="https://huggingface.co/google/cellgemma-e4b">google / cellgemma -e4b · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#AI for Science`, `#Cancer Drug Discovery`, `#Language Models`, `#Computational Biology`, `#DeepMind`

---

<a id="item-tech-news-3"></a>
### [Chinese cloud firms shift Nvidia budgets to domestic AI chips](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

Tencent, Alibaba, and ByteDance are reportedly redirecting part of their planned 2027 Nvidia spending toward Chinese AI accelerators as tighter U.S. restrictions constrain access to advanced compute in overseas data centers. Tencent had planned to spend at least RMB 30 billion on Nvidia chips next year and may transfer up to half that budget to Huawei and Enflame; Alibaba is increasing purchases of its in-house Pingtouge chips, while ByteDance is expanding self-developed accelerators alongside Huawei and Cambricon purchases. These remain procurement plans rather than completed deployments, and limited domestic production capacity is expected to restrict near-term supply; Tencent&\#x27;s overall spending could decline, while Alibaba may also lower its 20-gigawatt data-center target.

telegram · zaihuapd · Dec 2, 05:34

**「Why procurement budgets are shifting」** Reuters frames the change as an extension of U.S. curbs on overseas access to advanced data-center computing: the affected 2027 budgets cover both Nvidia chips and Nvidia-based compute services, not chip purchases alone. That makes domestic alternatives—including Huawei, Enflame, Cambricon, Alibaba’s T-Head division and ByteDance’s in-chip development—the relevant substitutes, while the reported reallocations remain procurement plans rather than evidence of deployed capacity.

**「Capacity and procurement impact」** Cloud and infrastructure buyers should plan for allocation and deployment delays rather than assume the budget shift creates immediate compute capacity: domestic production remains constrained, and ByteDance already accounts for more than half of Cambricon’s orders, intensifying competition for available supply. Tencent’s overall 2027 spending is expected to decline and Alibaba may lower its 20 GW long-term data-center target, so AI-capacity growth could slow if replacement accelerators are not delivered on schedule.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/">EXCLUSIVE: Tencent, Alibaba, and ByteDance shift Nvidia ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/tencent-alibaba-bytedance-shift-nvidia-052402523.html?fr=sycsrp_catchall">Tencent, Alibaba, ByteDance shift Nvidia budgets to Chinese ...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/cambricon-targets-500000-ai-chips-in-2026-as-china-accelerates-domestic-hardware-push">Cambricon targets 500,000 AI chips in 2026 as China accelerates...</a></li>

</ul>
</details>

**Tags**: `#AI accelerators`, `#NVIDIA`, `#Chinese semiconductors`, `#export controls`, `#cloud infrastructure`

---

<a id="item-tech-news-4"></a>
### [Finding credentials for ISP routers and ONTs](https://xetera.dev/article/finding-your-isp-routers-credentials) ⭐️ 7.0/10

The article presents a practical guide to finding credentials for ISP-provided routers and optical network terminals, primarily for users who want to replace provider equipment with their own hardware. It connects the task to legacy DOCSIS cable networking, GPON and ONT configurations, and firmware reverse engineering. The process depends on the device and ISP rather than relying on one universal method.

hackernews · 8organicbits · Dec 2, 00:08 · [Discussion](https://news.ycombinator.com/item?id=50723105)

**「How ISP authentication differs」** On fiber networks, the ISP’s ONT authenticates the physical connection, while some providers use PPPoE on top to authenticate the customer session, so the relevant credentials are separate from the ONT’s link authentication. Xetera’s router-freedom project targets this distinction by running a fake PPPoE server and capturing the PAP handshake in Wireshark, motivated by providers that lock supplied routers or withhold credentials from customers who want to use their own hardware.

**「Replacing ISP Router Hardware」** Users who want to retire an ISP-supplied gateway can use recovered provisioning data with a third-party router or programmable ONT; commenters reported extracting an 802.1x certificate from router firmware and using GPON “ONT sticks” to authenticate with an ISP. Before removing the ISP equipment, users should confirm that their alternative supports the required ISP provisioning and consider GPON’s documented eavesdropping, replay, and denial-of-service weaknesses.

**「Methods reported by commenters」** Commenters described several related approaches: mrweasel said his ISP supplied the information needed to use a 3Com router, while DominoTree reported extracting and rewriting firmware from an AT&amp;T Pace 8256AC to recover a malformed 802.1X certificate. throw0101c pointed to programmable GPON “ONT sticks” for SFP\(+\) routers, and YCombinedBob noted that Fritz\!Box routers include packet-capture functionality.

<details><summary>References</summary>
<ul>
<li><a href="https://xetera.dev/article/finding-your-isp-routers-credentials">How to find your ISP username and password (PPPoE) | Xetera</a></li>
<li><a href="https://daily.dev/posts/finding-your-isp-router-s-credentials-jf8xsdmgf">Finding your ISP router&#x27;s credentials - daily.dev</a></li>
<li><a href="https://github.com/Xetera/router-freedom">GitHub - Xetera/router-freedom: ⛓️ Find the PPPoE username ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/GPON">GPON - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#networking`, `#ISP routers`, `#device security`, `#firmware reverse engineering`, `#GPON`

---

<a id="item-tech-news-5"></a>
### [Code-Driven AI Illustrations: Editability Versus Visual Quality](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

The article argues that AI-generated code is a more practical route to business illustrations than direct image-model output because it produces editable, inspectable, and parameterized assets while allowing an AI agent to drive existing design software. Simon Willison highlights Anthropic&\#x27;s choice not to offer a text-to-image model as a notable counterpoint, while commenters describe related workflows involving Darktable, Blender, and FreeCAD. The item presents examples and practitioner views rather than a new model, shipped benchmark, or proof that code-generated illustrations are visually superior; visual quality and control remain contested.

hackernews · gmays · Dec 2, 01:56 · [Discussion](https://news.ycombinator.com/item?id=50724017)

**「Why code-driven visuals are practical」** The relevant development is the late-2026 improvement of frontier text-output models at visual reasoning and design, which makes code-based visual generation practical: a model can produce a structured asset such as SVG code that can be inspected, parameterized, and edited. The cited Gemini 4 Neon poster example illustrates that workflow, while the comparison also notes that dedicated image models still have visual-quality advantages.

**「Editable assets with a quality trade-off」** For organizations, code-driven generation can produce assets that remain editable, such as SVG-based vector art or parameterized scene code, allowing visual elements to be adjusted without regenerating the entire image. Editability does not guarantee visual quality: practitioners questioned the aesthetics of some outputs and noted that LLMs work better with verifiable design targets, so teams should inspect rendered results and define concrete visual constraints before deployment.

**「Practitioners Debate Quality and Control」** Commenters question whether editable code-driven output is actually good-looking: jjcm says results can fall flat without a verifiable target, while bambax praises how quickly parameters can be adjusted in Blender or FreeCAD and jillesvangurp reports that ChatGPT made reasoned, mask-based edits in Darktable. Simon argues that Anthropic&\#x27;s lack of a text-to-image model is not hurting it because Claude can generate code-based assets for business customers; these are individual assessments, not benchmarks of visual quality.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/">Code-driven AI illustrations are more useful than images from ...</a></li>
<li><a href="https://explainx.ai/blog/code-driven-ai-illustrations-svg-vs-image-models-willison-gemini-4-neon-november-2026">Code-Driven AI Illustrations: SVG vs Image Models | explainx ...</a></li>
<li><a href="https://www.analyticsvidhya.com/blog/2026/06/claude-image-generation/">Claude Image Generation: How to Create Art with Code</a></li>
<li><a href="https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/">Code-driven AI illustrations are more useful than images from ...</a></li>
<li><a href="https://news.lavx.hu/article/code-driven-ai-illustrations-beat-image-models-for-editable-design-work">Code-driven AI illustrations beat image models for editable ...</a></li>

</ul>
</details>

**Tags**: `#AI-assisted design`, `#code generation`, `#Anthropic Claude`, `#text-to-image`, `#AI agents`

---

<a id="item-tech-news-6"></a>
### [Astral’s ty 1.0 targets production Python type checking](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 7.0/10

Astral’s ty, a fast static type checker for Python, reached version 1.0, and the company now recommends it for production use. According to Astral, ty is OpenAI’s default and most widely deployed type checker, covering many millions of lines of critical Python; an internal migration reportedly produced a median 24× speedup and a 73% reduction in peak memory usage. These figures are vendor-reported rather than independent measurements. Version 1.0 also includes built-in Django support, provided the django-types package is installed.

rss · Simon Willison · Dec 1, 21:53

**「Background」** ty is Astral’s type checker for Python, a developer tool that checks whether values are used consistently with their declared types. Its built-in Django support is not self-contained: projects must also install the django-types package.

**「Developer impact」** Python teams can now adopt ty 1.0 for production type checking; Astral reports that OpenAI’s migration produced a median 24× speedup and 73% lower peak memory use, although these figures are vendor-reported rather than independently measured. Django projects can use ty’s built-in Django support, but must also install the django-types package.

<details><summary>References</summary>
<ul>
<li><a href="https://tproger.ru/news/astral-vypustila-ty-1-0-cheker-tipov-i-language-server-dlya-pytho">ty 1 . 0 от Astral : стабильный чекер типов для Python</a></li>

</ul>
</details>

**Tags**: `#Python`, `#type checking`, `#developer tooling`, `#Django`, `#performance`

---

<a id="item-tech-news-7"></a>
### [AT Protocol Spaces enters public beta](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 7.0/10

AT Protocol’s Spaces feature is now in public beta, giving application developers a model for private and selectively shared data alongside its existing fully public publishing model. A Space functions as a group whose members receive permission to read private data hosted on a user’s Personal Data Server \(PDS\), including the free Bluesky-hosted bsky.social PDS. The release is primarily a platform for developers to build on rather than a finished end-user feature.

rss · Simon Willison · Dec 1, 20:48

**「Before AT Protocol Spaces」** Before Spaces, content published through AT Protocol was public and extensively mirrored across the network, with users’ data stored on their Personal Data Server \(PDS\). Spaces adds group-scoped permissions to that model: a PDS can hold private data associated with a space and allow that space’s members to read it.

**「Developer and user impact」** Spaces gives application developers an authorization layer for private or selectively shared data: records can remain on the user&\#x27;s personal data server while access is granted to people who become members of the relevant space. Because the public beta is primarily a platform primitive rather than a finished end-user feature, developers must build the client, membership, and permission flows; existing apps will not automatically gain a private-post mode.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50719485">ATProto&#x27;s private data protocol is now in beta | Hacker News</a></li>

</ul>
</details>

**Tags**: `#AT Protocol`, `#Bluesky`, `#decentralized social networks`, `#data privacy`, `#public beta`

---

<a id="item-tech-news-8"></a>
### [Amazon Launches Ergo, a 1.1T-Parameter Open-Weight MoE Model](https://pasqualepillitteri.it/en/news/38315/amazon-launches-ergo-open-weights-model-1-1-trillion-parameters) ⭐️ 7.0/10

Amazon announced Ergo, its first self-developed open-weight model, at re:Invent and made it available through Amazon Bedrock. The mixture-of-experts model has 1.1 trillion total parameters and activates 55 billion per token, with Bedrock pricing set at $1 per million input tokens and $3 per million output tokens. Amazon claimed Ergo ranked first or second among open-weight models, behind Moonshot AI’s Kimi but ahead of OpenAI and Anthropic’s closed models, and said coding costs were one-tenth of Claude Opus 5.5 and 10% below Kimi K3.1 Pro. The brief did not specify the weight license, benchmark methodology, or independent validation for those performance and cost comparisons.

telegram · zaihuapd · Dec 2, 02:00

**「Ergo’s Architecture and License」** Ergo uses a sparse mixture-of-experts \(MoE\) design: its 1.1 trillion total parameters are spread across experts, while 55 billion are activated for each token. Here, “open weights” means the weights are governed by the Amazon Ergo Open-Weights License, which permits running, fine-tuning, modifying, redistributing, and commercially using the model subject to its acceptable-use policy; Ergo can be deployed on users’ own hardware or accessed through Amazon Bedrock.

**「Managed and self-hosted deployment options」** Developers can run Ergo-1.0 as a managed model in Amazon Bedrock or download its weights from Hugging Face and deploy it themselves. This gives teams a concrete open-weight option if they need to avoid reliance on Chinese-model services amid a reported possible U.S. crackdown; AWS positions Ergo-1.0 for agentic coding and professional work, with 1.1 trillion total parameters and 55 billion active per token.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aboutamazon.com/amazon-ergo">Introducing Amazon Ergo : A fast, cost-effective open - weights model</a></li>
<li><a href="https://www.mexc.com/crypto-pulse/article/amazon-ergo-ai-model-explained-196534">Amazon Ergo AI Model Explained: What 2,200... | MEXC Crypto Pulse</a></li>
<li><a href="https://www.testingcatalog.com/amazon-releases-ergo-open-weights-model-for-coding-agents/">Amazon releases Ergo open - weights model for coding agents</a></li>
<li><a href="https://aws.amazon.com/products/ergo/">Open-Weight LLM - Amazon Ergo - AWS</a></li>
<li><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html">Amazon Ergo-1.0 - Amazon Bedrock - docs.aws.amazon.com</a></li>
<li><a href="https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html">AWS releases open-weight Ergo AI model after China crackdown ...</a></li>

</ul>
</details>

**Tags**: `#开放权重模型`, `#混合专家架构`, `#Amazon Bedrock`, `#大语言模型`, `#AWS`

---

<a id="item-tech-news-9"></a>
### [Chinese team reports 1 Tbps satellite laser downlink experiment](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

A team led by the Chinese Academy of Sciences’ Innovation Academy for Information Technology and Aerospace reportedly achieved a maximum 1 Tbps laser downlink at the Miyun ground station, setting a Chinese laser-communications speed record. The experiment operated amid strong atmospheric turbulence and, according to the research team, maintained zero-error transmission for several hours with efficiency above 95%. The report says the approach could support high-speed links for remote-sensing satellites and future 6G satellite networks, but it provides no paper, experimental methodology, or independent verification of the claimed results.

telegram · zaihuapd · Dec 2, 10:40

**「Atmospheric turbulence and link performance」** For satellite laser links, peak throughput must be considered alongside stability, error rate, and transmission efficiency, especially because atmospheric turbulence can disrupt the optical path. The reported 1 Tbps figure is specifically a downlink result, while the source provides no evidence of equivalent uplink or bidirectional performance and no independent validation of the team’s claims.

**「Deployment implication」** For organizations planning high-volume remote-sensing and future 6G satellite ground links, the trial provides a candidate path to reduce downlink bottlenecks, with the team reporting a 1 Tbps peak, over 95% transmission efficiency, and hour-scale zero-error transfer under strong atmospheric turbulence. Because the report provides no paper, experimental method, or independent validation, the practical next step is follow-up field testing rather than assuming that production networks can already sustain 1 Tbps reliably.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/035/627.htm">面向 6G 卫 星 网络，我国完成 Tbps ...</a></li>
<li><a href="https://www.ithome.com/1/035/627.htm">面 向 6 G 卫 星 网 络 ，我国完成 Tbps ...</a></li>

</ul>
</details>

**Tags**: `#激光通信`, `#卫星互联网`, `#6G`, `#高速无线传输`, `#科研突破`

---

<a id="item-tech-news-10"></a>
### [Xiaomi releases embodied multi-view generation and editing model](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

On December 2, Xiaomi released Xiaomi-Robotics-U1, a unified model for embodied multi-view generation and editing that supports transfer, replacement, addition, removal, and movement operations. Xiaomi said the model led its self-built evaluation in aggregate score, instruction following, and multi-view consistency; with 1–8 hours of real demonstrations per task plus editing data, it increased average success across five tasks in unseen environments from 11.1% to 82.2%. These results are vendor-reported, and the announcement provides no paper, code, or independent validation to establish that the gains are reproducible.

telegram · zaihuapd · Dec 2, 11:42

**「Technical background」** In embodied AI, multi-view models must represent the same scene consistently from different camera angles, while editing operations change task-relevant content without breaking that consistency. The relevant learning setup is few-shot demonstration learning: edited visual data augments a limited set of real demonstrations so a robot policy can be trained for unfamiliar environments, although Xiaomi’s reported results come from its own evaluation rather than independent validation.

**「Potential reduction in demonstration data」** If the reported results hold, Xiaomi-Robotics-U1 could reduce the real-world demonstrations needed to train robot policies by combining 1–8 hours of demonstrations with edited multiview data; Xiaomi says this raised Xiaomi-Robotics-1’s average success rate across five unseen-environment tasks from 11.1% to 82.2%. Developers should treat the gain as unverified because it came from Xiaomi’s self-built evaluation, with no paper, code, or third-party reproduction provided in the source.

**Tags**: `#具身智能`, `#多视角生成与编辑`, `#机器人学习`, `#少样本学习`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China to license exports of large humanoid robots](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 8.0/10

Starting Dec. 29, China plans to require export licenses for humanoid robots weighing at least 80 kg with a battery or 65 kg without one, along with certain high-performance models, key components, software, and training technology, citing national-security concerns; compliant applications will still be approved, so the rules are not a blanket ban.

rss · CNBC Finance · Dec 2, 13:11

**「Background」** The robot-specific controls build on Chinese technology-export rules introduced in September, including restrictions on travel by people who violate those controls.

**「Business impact」** Chinese manufacturers of covered robots, components, software and training technology face new export-license compliance work, while Counterpoint Research expects supply-chain diversification to accelerate and create opportunities for non-Chinese suppliers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html">China restricts exports of humanoid robots — and underlying tech</a></li>

</ul>
</details>

**Tags**: `#China export controls`, `#humanoid robots`, `#dual-use technology`, `#robotics supply chains`

---

<a id="item-finance-news-2"></a>
### [Warren Buffett dies at 96](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 7.0/10

Warren Buffett died on Tuesday at age 96, Berkshire Hathaway confirmed. He had stepped down as CEO at the end of 2025 and as chairman in September 2026, remaining chairman emeritus and a board member.

rss · CNBC Finance · Dec 2, 01:10

**「Background」** Berkshire’s leadership succession was already complete, with Greg Abel as CEO and Buffett’s son Howard Buffett as chairman; Berkshire closed Tuesday with a $1.2 trillion market capitalization.

**「Impact」** Berkshire Hathaway investors saw only a modest immediate reaction, with Class B shares closing nearly flat and slipping about 1% after hours, as Greg Abel already ran the company and Howard Buffett had taken over as chairman.

<details><summary>References</summary>
<ul>
<li><a href="https://admiralmarkets.com/education/articles/shares/warren-buffett-dies-berkshire-hathaway">Warren Buffett Dies at 96: What It Means for Berkshire - Admirals</a></li>
<li><a href="https://www.outlookindia.com/international/what-happens-to-berkshire-hathaway-after-warren-buffett-death-greg-abel-howard-buffett-cash-pile-shares-voting-control">Warren Buffett Dies: Greg Abel Leads Berkshire Hathaway As ...</a></li>

</ul>
</details>

**Tags**: `#Warren Buffett`, `#Berkshire Hathaway`, `#Leadership succession`, `#Investor markets`

---

<a id="item-finance-news-3"></a>
### [Shanghai&\#x27;s Annual Inbound Visitors Exceed 10 Million](https://m.thepaper.cn/newsDetail_forward_34606751) ⭐️ 7.0/10

Shanghai welcomed its 10 millionth inbound visitor of the year on December 2, the first time the city has exceeded 10 million in a year. Official data show year-to-date inbound arrivals rose 26.9% from a year earlier, attributed to visa-free policies, and the city&\#x27;s goal of more than 10 million annual inbound visitors by 2030 was achieved ahead of schedule.

telegram · zaihuapd · Dec 2, 08:04

**「Background」** Shanghai’s 2030 tourism plan set a target of more than 10 million annual inbound visitors, a goal the city has now reached ahead of schedule.

**「Impact on tourism businesses」** Shanghai hotels, restaurants, attractions and travel services stand to benefit from the 26.9% year-on-year rise in inbound visitors in 2026, as expanded visa-free access and more international flights bring additional overseas travelers to the city.

<details><summary>References</summary>
<ul>
<li><a href="https://original.ifeng.com/c/8yX2IbMdlvb">上海年度入境游客首次突破千万人次 免签政策与国际航班加密推动客流三...</a></li>
<li><a href="https://www.shanghai.gov.cn/nw4411/20261126/a2e8d480247b4229b23b2109b6be1c55.html">上海今年入境游客流将破千万 免签扩容后自由行散客是绝对主力 美食、...</a></li>

</ul>
</details>

**Tags**: `#上海`, `#入境旅游`, `#免签政策`, `#旅游经济`

---

<a id="item-finance-news-4"></a>
### [U.S. population may decline for the first time in 2026](https://finance.yahoo.com/economy/articles/us-population-poised-historic-decline-110000703.html) ⭐️ 7.0/10

The American Enterprise Institute and Brookings Institution forecast that tighter U.S. immigration policy could cause the first annual population decline since federal records began in 1790, with net immigration outflow of 615,000 exceeding natural population growth. They estimate this would reduce 2026 GDP growth by 0.16 to 0.21 percentage points relative to a baseline of roughly 1 million net immigrants annually; the decline remains a forecast, not an observed result.

telegram · zaihuapd · Dec 2, 11:59

**「Background」** The U.S. Census Bureau’s 2023 projection had the population peaking at nearly 370 million in 2080 before edging down to 366 million in 2100; AEI’s December 2026 update separately estimated that net migration turned negative in 2025 and projected it would remain negative in 2026.

**「Impact」** If the forecasts hold, lower net immigration would trim U.S. GDP growth by an estimated 0.16–0.21 percentage points in 2026 versus a baseline of roughly 1 million net immigrants annually, and weaken consumer spending by a combined $60–$110 billion over 2025-2026.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aei.org/research-products/">Research Products | American Enterprise Institute - AEI</a></li>
<li><a href="https://www.census.gov/newsroom/press-releases/2023/population-projections.html">U.S. Population Projected to Begin Declining in Second Half ...</a></li>
<li><a href="https://www.aei.org/research-products/report/macroeconomic-implications-of-immigration-flows-in-2025-and-2026-january-2026-update/">Macroeconomic Implications of Immigration Flows in 2025 and ...</a></li>
<li><a href="https://aei.org/wp-content/uploads/2026/01/Edelberg-Veuger-and-Watson-Macroeconomic-Implications-of-Immigration-Flows-in-2025-and-2026-January-2026-Update-1.pdf?x68025">Macroeconomic Implications of Immigration Flows in 2025 and ...</a></li>

</ul>
</details>

**Tags**: `#美国人口`, `#移民政策`, `#GDP增长`, `#经济预测`

---