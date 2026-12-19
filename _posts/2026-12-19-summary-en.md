---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 48 items, 14 important content pieces were selected

---

**Technology News**
1. [GPT-Live-1.2 Brings Live Video to ChatGPT](#item-tech-news-1) ⭐️ 8.0/10
2. [Redis confirms GitHub hijack affecting package-signing infrastructure](#item-tech-news-2) ⭐️ 8.0/10
3. [Google Launches Gemini Helium for High-Throughput, Multi-Step Workloads](#item-tech-news-3) ⭐️ 8.0/10
4. [Why AI Benchmark Scores Can Mislead](#item-tech-news-4) ⭐️ 7.0/10
5. [Muse Glimmer 1.5 brings a 30B open-weight model](#item-tech-news-5) ⭐️ 7.0/10
6. [Reported GTA VI Linux Port Reaches Roughly 30 FPS](#item-tech-news-6) ⭐️ 7.0/10
7. [chonk.cpp v1.1 Reports 79.33 tok/s for Mistral 5 Nano on RTX 3090](#item-tech-news-7) ⭐️ 7.0/10
8. [HMRC Failed to Notify 8.5 Million Data-Breach Victims](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic Releases Rattle for End-to-End Verification Research](#item-tech-news-9) ⭐️ 7.0/10
10. [CockroachDB moves new releases to closed source](#item-tech-news-10) ⭐️ 7.0/10
11. [LiteRT Runs Gemma 4 E2B on Apple Neural Hardware](#item-tech-news-11) ⭐️ 7.0/10
12. [Huawei Targets More Than 2 Million AI Chip Shipments by 2027](#item-tech-news-12) ⭐️ 7.0/10
13. [Nvidia asks cloud providers to vet downstream chip users](#item-tech-news-13) ⭐️ 7.0/10

**Financial News**
1. [Williams says AI demand may require higher interest rates](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [GPT-Live-1.2 Brings Live Video to ChatGPT](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 8.0/10

OpenAI announced GPT-Live-1.2, a ChatGPT voice model that can listen, speak, and process live video simultaneously, including camera video and phone screen sharing. OpenAI says Plus, Pro, Business, and Enterprise users receive GPT-Live-1.2 by default, while Free and Go users get GPT-Live-1.2 Quip; video and screen sharing are available on iOS and Android, and developers can access the model and video capabilities through the API. The release also adds 15 voices, bringing the total to 41, but the supplied announcement provides no latency or quality benchmarks.

hackernews · ilkkao · Dec 18, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50953208)

**「What “full-duplex” means」** “Full duplex” means a system can receive input and produce output simultaneously. OpenAI describes GPT‑Live‑1.2 as able to keep viewing a shared camera or screen while listening and responding, so the term refers to simultaneous visual input, audio input, and spoken output—not necessarily a generated, human-like avatar.

**「Practical Effect」** API developers can now build voice agents that ingest live video while listening and speaking simultaneously, expanding camera- and screen-aware workflows. For ChatGPT Plus, Pro, Business, and Enterprise users, GPT-Live-1.2 is the default voice-mode model with video and screen sharing, so organizations should test their clients against this automatic model change and concurrent video/audio input. The documented behavior is live video input with real-time spoken output, so developers should not interpret “full-duplex video” as confirmation that the API also returns a live video stream.

**「Community Reaction」** One commenter reported connecting GPT-Live-1.2 to a PS5 MCP to provide a full H.264 stream and an always-available gaming companion, while another called “full-duplex video” misleading because the user sends video rather than receiving it. Other testers reported perceived quality and latency downgrades in newer OpenAI audio models and questioned the product’s intended use case; these are individual experiences and opinions, not benchmark results.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-live-1-2/">Introducing GPT‑Live‑1.2 with full-duplex video - OpenAI</a></li>
<li>Introducing GPT-Live-1.2 with full-duplex video | OpenAI</li>
<li><a href="https://openai.com/index/introducing-gpt-live-1-2/">Introducing GPT - Live - 1 . 2 with full - duplex video | OpenAI</a></li>
<li><a href="https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/">OpenAI adds live video chat to ChatGPT | TechCrunch</a></li>
<li><a href="https://www.youtube.com/watch?v=gTyzGrtjL8Y">GPT - Live 1 . 2 is here - YouTube</a></li>

</ul>
</details>

**Tags**: `#GPT-Live`, `#multimodal AI`, `#full-duplex video`, `#real-time inference`, `#OpenAI`

---

<a id="item-tech-news-2"></a>
### [Redis confirms GitHub hijack affecting package-signing infrastructure](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 8.0/10

According to the report, Redis confirmed that hijacked GitHub accounts reached its package-signing-key infrastructure, creating a software supply-chain risk for maintainers and CI/CD pipelines. Community reports add that Redis changed the URL for retrieving its public key, and one user reported that a server build script failed when it continued requesting the previous URL. The supplied material does not establish whether a private key was exposed, whether malicious packages were published, or how many accounts or packages were affected.

hackernews · MadrasThorn · Dec 18, 20:56 · [Discussion](https://news.ycombinator.com/item?id=50957204)

**「Credential and CI attack path」** Redis reported on December 16, 2026, that attackers used credentials stolen from two engineers’ GitHub accounts to push secret-dumping malicious workflows and reach an APT package-signing environment. Redis said the route was not a leaked repository API key, making the hijacked accounts and their ability to trigger sensitive CI jobs the relevant security boundary.

**「Operational and verification impact」** Two hijacked Redis engineer accounts pushed secret-dumping GitHub Actions workflows into Redis repositories, and Aikido assesses that CI/CD credentials were likely stolen; Redis says it revoked the compromised GitHub tokens, and downstream organizations should invalidate and reissue any secrets those workflows could access. Redis replaced its open-source signing key and began rotating the APT repository key, so Redis Stack and APT users may encounter package-verification failures until they install the replacement key through an official Redis channel. Separately, Redis reports that an attacker retrieved 8.4 MB of backups from 26 entry-level third-party Redis databases, with no exposure reported in other service tiers.

**「Community focuses on CI/CD credential security」** Commenters focused on CI/CD secrets and GitHub Actions workflows as common attack vectors; one argued that second-factor protection should become standard for credentials that can publish packages or deploy infrastructure. One user linked a build failure to Redis&\#x27;s changed public-key URL, while another questioned why personal GitHub accounts appeared more secure than corporate accounts.

<details><summary>References</summary>
<ul>
<li>Redis Confirms GitHub Breach: Hijacked Accounts Hit Signing Key | KnoxCall Blog</li>
<li>Redis Confirms Hijacked GitHub Accounts Reached APT Signing-Key Environment — The Factum</li>
<li>Redis confirms GitHub account hijack exposed its package-signing key - GoKawiil</li>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>
<li><a href="https://tifon.dev/materia/aa06d031-97a6-49ab-818d-2085b815cc8f">Redis confirms CI / CD breach: hijacked engineer GitHub accounts...</a></li>
<li><a href="https://www.aikido.dev/blog/redis-github-accounts-compromised">Compromised Redis CI / CD environment puts Redis Stack users at risk</a></li>

</ul>
</details>

**Tags**: `#software-supply-chain`, `#package-signing`, `#GitHub`, `#CI/CD-security`, `#Redis`

---

<a id="item-tech-news-3"></a>
### [Google Launches Gemini Helium for High-Throughput, Multi-Step Workloads](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google launched Gemini Helium for high-throughput inference, parallel sub-agent workloads, and complex multi-step tasks. The model supports a 1-million-token context window and is priced at $1.50 per million input tokens and $7.50 per million output tokens; as of December 18, 2026, Google says it is available through the Gemini API, Google AI Studio, Google Antigravity, enterprise Gemini offerings, the Gemini app, and Google AI Pro and Ultra subscriptions. Google claims Helium matches the intelligence level of Hydrogen under default thinking while using more than 40% fewer output tokens, and estimates 20%–30% lower costs in internal real-time coding tests at medium thinking; these benchmark and cost claims have not been independently verified in the supplied material.

telegram · zaihuapd · Dec 18, 15:49

**「Context for parallel sub-agents」** Helium targets workloads in which multiple sub-agents execute parts of a longer task concurrently, rather than producing every step serially. Google positions it as an efficiency-oriented advance over Hydrogen, saying that under default thinking, Helium matches Hydrogen’s highest intelligence level while generating more than 40% fewer output tokens.

**「Developer and API impact」** API developers and enterprise teams can now route high-volume, multi-step, or parallel-agent workloads to Gemini Helium through the Gemini API, Google AI Studio, Antigravity, enterprise Gemini, the Gemini app, and Google AI Pro and Ultra subscriptions; it offers a 1 million-token context window at $1.50 per million input tokens and $7.50 per million output tokens. Its per-token price is reported as unchanged from Gemini 4 Hydrogen, so teams should benchmark representative tasks for total output and latency before switching; Google’s claimed 40% lower output usage and 20–30% lower medium-thinking coding cost remain vendor claims rather than independently verified results.

**「Community Reaction」** One commenter running the KradleBench multi-agent, long-horizon Minecraft benchmark said Helium was the best-performing Google model it had tested and that its combination of speed and intelligence suited latency-sensitive work, though this is a single tester’s reported result. Several commenters separately criticized Gemini’s model names as cryptic and difficult to compare across providers.

<details><summary>References</summary>
<ul>
<li>Gemini Helium: fast AI for high-volume workloads</li>
<li>Gemini Helium: Price, Benchmarks, EU Endpoint Gap and Migration - i10X News</li>

</ul>
</details>

**Tags**: `#Gemini`, `#大语言模型`, `#多智能体`, `#高吞吐量推理`, `#API定价`

---

<a id="item-tech-news-4"></a>
### [Why AI Benchmark Scores Can Mislead](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 7.0/10

“Lies, Damned Lies, and AI Benchmarks” argues that AI benchmark scores can misrepresent model quality when tests inadequately capture real-world tasks or lack experimental rigor. It calls for clearer definitions of what is being measured, controlled comparisons across meaningful variations, and evaluations that account for noise rather than treating a score change as decisive evidence. The article offers a critique and evaluation principles, not a newly shipped benchmarking framework or independently validated replacement metric.

hackernews · matt\_d · Dec 18, 08:44 · [Discussion](https://news.ycombinator.com/item?id=50948647)

**「What benchmark scores represent」** An AI benchmark is a standardized set of tasks and scoring rules for comparing model capabilities; its results are meaningful only for the particular behavior the test actually measures. Hamel Husain and Antaripa Saha’s core framing is that a benchmark is effectively someone else’s test set, so model selection should be based on evaluations of one’s own tasks rather than another team’s score alone.

**「Practical consequence」** Teams selecting an LLM should test candidates against their own workloads rather than treating an aggregate leaderboard as authoritative: the article’s trace review found grader bugs and incorrect answers in DeepSWE, OSWorld, RTEB, and GDPx, while the Artificial Analysis Index combines nine benchmarks with arbitrary weights. Benchmark scores can therefore obscure which model performs reliably on a particular task.

**「Community Perspectives」** Commenters argued that benchmark results are less useful when models have jagged strengths, making task-specific testing necessary; one commenter also described coding benchmarks as vulnerable to models writing code that merely satisfies visible tests. Another commenter proposed signal-to-noise ratio as a way to distinguish informative benchmarks from noisy ones by using repeated runs to estimate noise and variation across models and questions.

<details><summary>References</summary>
<ul>
<li>Lies, Damned Lies, and AI Benchmarks - Hamel Husain&#x27;s Blog</li>
<li>Reposts by Hamel Husain (@HamelHusain) / X</li>
<li><a href="https://hamel.dev/blog/posts/benchmarks/">Lies, Damned Lies, and AI Benchmarks – Hamel’s Blog</a></li>
<li><a href="https://daily.dev/posts/lies-damned-lies-and-ai-benchmarks-o9xmsw5sz">Lies, Damned Lies, and AI Benchmarks - daily.dev</a></li>

</ul>
</details>

**Tags**: `#AI evaluation`, `#LLM benchmarks`, `#benchmark design`, `#software testing`

---

<a id="item-tech-news-5"></a>
### [Muse Glimmer 1.5 brings a 30B open-weight model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Muse Glimmer 1.5 has been released as a dense 30B-parameter, open-weight model under Meta’s Hugging Face organization. Its reported benchmark performance is broadly comparable to that of a sparse 7B model, while early testers report strong coding output at low reasoning settings. Reported tradeoffs include substantial resource requirements, slower performance than Qwen 4 35B in one test, and an image-to-HTML workflow that remains only marginally usable despite improving on version 1.0.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**「Background」** Muse Glimmer is Meta’s dense 30B, open-weight multimodal model line for local agents; the earlier 30B release was distilled from Muse Spark and optimized for autonomous-agent workloads on consumer hardware. Version 1.5 succeeds Muse Glimmer 1.0: community visual evaluations describe it as a large improvement in reading screens and documents, while still judging its image-to-HTML output “barely usable” rather than polished.

**「Deployment and latency trade-offs」** Developers can evaluate Muse Glimmer 1.5 through several deployment routes rather than relying on a closed service: OpenRouter lists the dense, open-weight 30B model, Hugging Face offers managed compute and links for inference providers and local apps, and Ollama provides a library entry. However, early community testing praised its coding output while reporting substantially slower responses than Qwen 4 35B, so teams should benchmark latency on their target hardware before adopting it for interactive workloads.

**「Early community testing」** One tester praised the model’s Swift coding solution, including custom context-menu handling, but found it much slower than Qwen 4 35B; another judged its benchmark results comparable to Mistral 5 Nano while expecting more latency from a dense 30B model. An image-to-HTML evaluator called the result a large improvement over Muse Glimmer 1.0 but still “barely usable,” saying it captured basic structure without finer control.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/meta-models/Muse-Glimmer-30B">meta - models / Muse - Glimmer - 30 B · Hugging Face</a></li>
<li><a href="https://openrouter.ai/meta/muse-glimmer-30b">Muse Glimmer 30 B - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://openrouter.ai/meta/muse-glimmer-30b">Muse Glimmer 30 B - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://huggingface.co/meta-models/Muse-Glimmer-30B">meta-models/ Muse - Glimmer - 30 B · Hugging Face</a></li>
<li><a href="https://ollama.com/library/muse-glimmer">muse - glimmer</a></li>

</ul>
</details>

**Tags**: `#large language models`, `#open-weight models`, `#Meta AI`, `#model evaluation`, `#coding models`

---

<a id="item-tech-news-6"></a>
### [Reported GTA VI Linux Port Reaches Roughly 30 FPS](https://portwatch-vi.xyz/) ⭐️ 7.0/10

A reported project now makes GTA VI playable on Linux at roughly 30 FPS. The effort is described as AI-assisted, large-scale software development, but the supplied material provides no implementation details, 1% frame-time measurements, or reproducibility instructions. The performance figure and stability therefore remain reported claims rather than independently verified results, and consistency across hardware and play sessions is unknown.

hackernews · notfried · Dec 18, 21:47 · [Discussion](https://news.ycombinator.com/item?id=50957790)

**「Game-porting context」** The reported project appears to be an unofficial Linux port, whose prerequisite is reproducing or translating the Windows game&\#x27;s platform-specific behavior rather than relying on a native Rockstar Linux release. It is presented as AI-assisted reverse-engineering work, but the supplied item does not identify the compatibility layer, development tools, or measurement method, so its roughly 30 FPS claim lacks a fully documented technical baseline.

**「Practical impact」** Linux players now have a reported route to playing GTA VI at roughly 30 FPS, but average FPS does not establish smooth performance: the available material lacks 1% frame-time lows, and commenters raise concerns about stability and occasional severe frame drops. Users should test the exact build and GPU, consult build-specific benchmark reports, and treat consistent frame pacing as unverified rather than assuming a steady 30 FPS experience.

**「Community Reactions」** Supporters described the project as a notable example of collaborative AI-assisted software development, while one player reported that the Linux build had not crashed during nearly daily use. Another commenter said 1% lows matter more than headline FPS and raised recurring severe frame drops as the key missing performance evidence.

<details><summary>References</summary>
<ul>
<li><a href="https://portwatchvi.org/">PortWatch VI: Live GTA 6 PC Port Tracker &amp; Builds</a></li>
<li><a href="https://portwatch-vi.xyz/fps/">GTA VI PC fps estimator: how each build runs on your PC ...</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#game-porting`, `#AI-assisted-development`, `#reverse-engineering`, `#performance`

---

<a id="item-tech-news-7"></a>
### [chonk.cpp v1.1 Reports 79.33 tok/s for Mistral 5 Nano on RTX 3090](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

The chonk.cpp author reports that v1.1 improved single-RTX 3090 inference for the 95B Mistral 5 Nano model, reaching 1,625.37 tok/s prefill and 79.33 tok/s decode in a 32K configuration using Q8\_0 quantization and MTP-2, up from 412.51 and 67.63 tok/s respectively. The author also reports 1,605 tok/s on a 4K mixed-prose workload with Q6\_K. The project&\#x27;s headline figure of 107.9 tok/s is a self-reported claim, and the supplied material neither independently verifies it nor provides enough implementation detail to assess the result.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**「Benchmark context」** Running a 95B model on one consumer GPU is a memory-constrained inference problem, so quantization and any offloading are important when interpreting the result. Prefill \(processing the prompt\) and decode \(generating tokens\) are separate throughput measures and are sensitive to context length and configuration; the author’s 32K Q8\_0 run with MTP-2 used repeated prose and a Python function. Therefore, the reported 1,625.37 prefill and 79.33 decode tok/s, along with a separate user’s 70 tok/s result on an RTX 4090, are configuration-specific user results rather than independently verified general benchmarks.

**「Local inference impact」** For developers limited to a single 24GB RTX 3090, chonk.cpp could make local use of the 95B Mistral 5 Nano practical: its developer reports 79.33 tok/s decode and 1,625.37 tok/s prefill at a 32K context using Q8\_0 and MTP-2, while another user reports 70 tok/s on an RTX 4090. These are configuration-specific, developer-reported results rather than independent benchmarks; the 32K test used repeating prose and code and does not establish real-world performance at Mistral’s advertised 1M-token context, so users should reproduce the setup with their own workloads before relying on the headline figures.

**「Community reports」** A separate commenter reported running chonk.cpp on an RTX 4090 at 70 tok/s, providing another unverified performance datapoint. Other participants asked about Linux support, real-world coding quality, and whether the 95B model could fit a system with two RTX 5060 Ti cards and 64 GB of system memory.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.mistral.ai/models/mistral-5-nano">Mistral 5 Nano | Mistral documentation</a></li>

</ul>
</details>

**Tags**: `#LLM inference`, `#Mistral 5 Nano`, `#GPU performance`, `#quantization`, `#model offloading`

---

<a id="item-tech-news-8"></a>
### [HMRC Failed to Notify 8.5 Million Data-Breach Victims](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 7.0/10

According to the report, HM Revenue &amp; Customs \(HMRC\) suffered a data breach affecting 8.5 million people, but did not notify those individuals that their data had been stolen. The supplied account does not specify the intrusion method, the breach timeline, or whether the exposed information has been misused. The reported issue is therefore a large-scale notification failure, not a technically detailed account of how the compromise occurred.

hackernews · dp-hackernews · Dec 18, 18:20 · [Discussion](https://news.ycombinator.com/item?id=50955223)

**「Breach and remediation context」** The breach involved HMRC call-centre records containing callers’ names, addresses, and the dates and times of their contacts. HMRC began patching the systems in February 2024 and did not finish until December 2024; the subsequent regulatory decision turned on whether the circumstances legally required notification to each affected person.

**「Risk for affected people」** Because 8.5 million affected people were not told that HMRC held their contact metadata, they should remain alert for targeted scams—particularly HMRC impersonation attempts using names, addresses, and contact dates—and independently verify suspicious requests. The ICO’s 18 December 2026 reprimand confirms regulatory scrutiny of HMRC’s handling, while its breach-notification guidance sets the criteria for assessing whether affected individuals should have been informed.

**「Community Discussion」** One commenter argued that callers’ names, addresses, and the dates and times of their calls are valuable metadata for HMRC-impersonation scams or targeted advertising, and criticized withholding notification to avoid distressing victims as patronizing and naive. Other commenters requested the full ICO reprimand and raised the Canada Revenue Agency’s use of an authenticator app or text-message second factor; these comments provide questions and comparisons, not independent verification of the breach.

<details><summary>References</summary>
<ul>
<li><a href="https://therecord.media/british-tax-agency-hacked-and-never-told-victims">British tax agency was hacked and never told 8 . 5 million people their...</a></li>
<li>British tax agency was hacked and never told 8.5 million people their data was stolen | The Record from Recorded Future News</li>
<li>Enforcement action | ICO</li>
<li>Personal data breaches: a guide | ICO</li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data breach`, `#data protection`, `#breach notification`, `#HMRC`

---

<a id="item-tech-news-9"></a>
### [Anthropic Releases Rattle for End-to-End Verification Research](https://github.com/anthropics/rattle) ⭐️ 7.0/10

Anthropic has open-sourced Rattle on GitHub, describing it as a Rust-style, dependency-typed language and compiler focused on end-to-end verification through executable bytes for a target processor. The project labels it a research preview that is not being maintained or accepting contributions, and releases it under the Apache 2.0 license. It states goals of debug builds 10 times faster than Rust and incremental edit-to-binary rebuilds in under 100 milliseconds, but these are project claims rather than independently measured results. Early feedback suggests that the refinement theorem&\#x27;s assumptions and the language&\#x27;s practical applicability are not yet clear enough to assess confidently.

hackernews · guybedo · Dec 18, 16:15 · [Discussion](https://news.ycombinator.com/item?id=50953345)

**「Context」** Rattle is presented as a Rust-like, dependently typed language whose end-to-end verification is intended to connect source-level properties with the generated executable, making the refinement theorem and its assumptions central to evaluating the guarantee. The repository’s “10× faster than Rust” debug-build target and sub-100-millisecond edit-to-binary target are goals rather than published measurements, so they should not be treated as independently demonstrated performance results \(tool-2-1, tool-2-2\).

**「Production adoption remains constrained」** Rattle’s Apache-2.0 release makes the research artifact available for inspection, but developers should not treat it as a production dependency: external coverage reports that the preview is unmaintained and not security-audited, targets Linux without glibc, uses a Bazel monorepo, and has no package registry. Teams evaluating its end-to-end verification would need to reproduce the results and examine the verification assumptions in that constrained toolchain rather than rely on Rattle for maintained, hardened software.

**「Community Discussion」** Rattle&\#x27;s creators said they are sharing it early as a research artifact to expose the language&\#x27;s ideas and seek feedback. One commenter said evaluating the refinement theorem required digging through several README levels and found that assumptions such as whether fairness is strong or weak were not stated clearly enough to judge applicability; another argued that human comprehensibility should be a first-class pillar for AI-era languages.

<details><summary>References</summary>
<ul>
<li><a href="https://cellcog.ai/blog/anthropic-rattle-language/">Anthropic &#x27;s Rattle : A Language for Proven AI Code | CellCog</a></li>
<li><a href="https://www.youtube.com/watch?v=Ji6ZNNL7ZA4">Anthropic &#x27;s Rattle : The Language That Proves AI Code... - YouTube</a></li>
<li>Rattle vs. Rust: Anthropic&#x27;s New Programming Language Proves Code Correct Down to the x86 Bytes | HackerNoon</li>

</ul>
</details>

**Tags**: `#programming-languages`, `#formal-verification`, `#compiler-design`, `#research-languages`

---

<a id="item-tech-news-10"></a>
### [CockroachDB moves new releases to closed source](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 7.0/10

Cockroach Labs announced that new CockroachDB versions will no longer be published as source code, changing the distribution model for the distributed SQL database rather than merely changing the license on an existing release. The available material does not identify the first closed-source version, its commercial terms, or the continued support arrangements for older source releases. Commenters identified v23.1.28-1 as the final Business Source release and said it was relicensed under Apache 2.0 in April 2026.

hackernews · aghuang · Dec 18, 20:50 · [Discussion](https://news.ycombinator.com/item?id=50957123)

**「Previous source availability」** CockroachDB had continued to use the CockroachDB Software License while publishing the source code for its releases. The announced change makes new releases source-unavailable; it does not announce a new license for the existing codebase.

**「Fork-or-pin maintenance burden」** The change creates a concrete fork-or-pin decision for organizations that depend on upstream CockroachDB fixes. Oxide maintains a long-term 22.1.x fork for its cloud control-plane storage, while Simon Willison&\#x27;s documented plan was to self-support 22.1 and not upgrade beyond 22.2; affected users should therefore determine whether they can remain on a maintained branch or must carry their own backports.

**「Forks and competing interpretations」** A commenter corrected the timeline, noting that the cited policy article was published in September, while others pointed to continuity options: Oxide maintains a CockroachDB 22.1 fork, and Cloudflare has advertised engineering roles for its own fork supporting products including Durable Objects. Commenters also disagreed on the change&\#x27;s rationale and security implications, with one arguing that it is better for Cockroach Labs&\#x27; business and another warning that AI-assisted reverse engineering could weaken the protection afforded by opaque compiled code.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cockroachlabs.com/blog/source-code-protection/">CockroachDB Moves to Private Source Code Development</a></li>
<li>Whither CockroachDB? - Simon Willison&#x27;s Weblog</li>
<li>GitHub - oxidecomputer/cockroach: CockroachDB 22.1.x long-term ...</li>

</ul>
</details>

**Tags**: `#CockroachDB`, `#open-source licensing`, `#distributed SQL`, `#database forks`

---

<a id="item-tech-news-11"></a>
### [LiteRT Runs Gemma 4 E2B on Apple Neural Hardware](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google introduced LiteRT acceleration for running the Gemma 4 E2B model on desktop neural hardware, including the Apple Neural Engine in a MacBook Pro with an M4 Pro. In Google&\#x27;s reported test, summarizing 16,000 tokens into a 128-token result finished 1.5 times faster with 13.2 times lower energy use than LiteRT&\#x27;s GPU path. These vendor-reported results cover one model, task, and device configuration, so they do not establish the advantage across other workloads.

hackernews · xnx · Dec 18, 14:57 · [Discussion](https://news.ycombinator.com/item?id=50952346)

**「Background」** Local LLM benchmarks need to distinguish prefill, which processes the input prompt, from decode, which generates output tokens, because accelerators perform differently across those phases. LiteRT provides hardware-specific execution paths across NVIDIA RTX GPUs, Apple Neural Engines, and Intel NPUs, so running Gemma 4 through LiteRT can involve materially different processors rather than one generic runtime configuration.

**「Lower-energy local inference on M4 Pro」** For developers running Gemma 4 E2B locally on an M4 Pro MacBook Pro, LiteRT’s new Neural Engine backend offers an alternative to GPU inference: Google’s benchmark reports 1.5× higher speed and 13.2× lower energy use for a long-context document-summarization workload. Because these figures cover one model, task, and device configuration, developers should benchmark their own prefill/decode mix before moving workloads from the GPU.

**「Prefill–Decode Tradeoff Draws Attention」** Commenters noted that the 16,000-token-to-128-token summarization test is prefill-heavy, favoring an NPU whose relative weakness is decoding; one suggested using the NPU for preprocessing and the GPU for decoding. They welcomed evidence that smaller Gemma models can be practical on consumer hardware, while questioning whether the energy advantage persists for decode-heavy workloads.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/">Run Gemma 4 faster on desktop with new LiteRT accelerators</a></li>
<li><a href="https://dzen.ru/b/ayWXr-Q-mjn-XNIZ">LiteRT ускорил запуск Gemma 4 на трёх платформах 17... | Дзен</a></li>
<li>Run Gemma 4 faster on desktop with new LiteRT accelerators - Google Developers Blog</li>
<li>Google adds LiteRT backends for local Gemma 4 inference | AI.info</li>

</ul>
</details>

**Tags**: `#on-device AI`, `#Gemma 4`, `#LiteRT`, `#LLM inference`, `#Apple Neural Engine`

---

<a id="item-tech-news-12"></a>
### [Huawei Targets More Than 2 Million AI Chip Shipments by 2027](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 7.0/10

Reuters reported, citing three people familiar with the matter, that Huawei has told suppliers it aims to ship more than 2 million AI chips in 2027, roughly twice its 2026 volume. The figure is planning guidance rather than a firm delivery forecast; Huawei’s rotating chairman Xu Zhijun previously said Ascend chip shipments had exceeded 1 million in 2026. An HBM shortage could prevent Huawei from meeting the target, and the company has asked some customers to supply their own HBM while warning that some products may shift to older HBM2, HBM2E, or LPDDR5.

telegram · zaihuapd · Dec 18, 10:37

**「Background」** Huawei’s 2027 target follows rotating chairman Xu Zhijun’s statement that Ascend AI-chip shipments exceeded 1 million in 2026. HBM is the high-bandwidth memory paired with AI accelerators, and the reported shortage could constrain expansion; Huawei has warned that some products might instead use HBM2, HBM2E, or LPDDR5.

**「Deployment and compatibility impact」** Customers planning Ascend AI-chip deployments may need to supply their own HBM and should verify the memory configuration for each product, since Huawei has warned that some systems could use older HBM2, HBM2E, or LPDDR5 instead. Such substitutions could materially reduce performance, so availability and workload-specific benchmarks should be checked before deployment; Huawei’s target of more than 2 million chips in 2027 remains planning guidance rather than a firm shipment forecast.

<details><summary>References</summary>
<ul>
<li><a href="https://wccftech.com/huawei-ascend-ai-accelerator-rollout-lpddr5-hbm2-supply-crunch/">Huawei ’s Massive Ascend AI Accelerator Rollout In China Hits A Wall...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/chinas-huawei-asks-customers-to-bring-their-own-hbm-memory-as-nvidia-pauses-shipments-targets-2-million-ai-chip-deliveries-but-chinas-homegrown-hbm3e-production-only-enough-for-800-000">China&#x27;s Huawei asks customers to bring their own HBM memory as...</a></li>

</ul>
</details>

**Tags**: `#华为昇腾`, `#AI芯片`, `#HBM`, `#半导体供应链`

---

<a id="item-tech-news-13"></a>
### [Nvidia asks cloud providers to vet downstream chip users](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 7.0/10

According to a brief TNW report, Nvidia has asked cloud providers renting its chips to identify downstream compute users beyond their direct customers, provide records of those checks, and report suspected violations of U.S. export controls. The request followed a rule effective November 19 that restricts Chinese companies’ remote access to advanced AI chips. Nvidia CEO Jensen Huang told the Senate on December 3 that chip vendors can hardly know who uses chips several layers downstream, but the report does not provide details of the relevant documents or independent confirmation.

telegram · zaihuapd · Dec 18, 14:24

**「Why downstream chip tracking matters」** Before this escalation, Nvidia had already required AI cloud providers operating outside the United States to use Fleet Intelligence to verify chip identities and locations for Bureau of Industry and Security audits. The new request builds on that compliance model by requiring cloud providers to investigate and report suspected misuse several layers down the rental chain, following the November 19 rule limiting Chinese companies’ remote access to advanced AI chips.

**「Cloud GPU resellers must vet downstream users and keep records」** Cloud providers and resellers renting NVIDIA hardware now face a concrete compliance task: identify and vet compute users beyond their direct customers, retain verification records, and report suspected export-control violations to NVIDIA. The exposure is highest for providers serving Chinese or otherwise restricted customers, because the U.S. interim rule reported on Nov 16 — which the source says took effect Nov 19 — requires a license to export AI chips if compute may be provided to China, so an unscreened end user several layers downstream can turn an otherwise compliant sale into a licensing violation; Forbes noted in August that U.S. controls had regulated shipment destinations but not remote access, and CNBC reported that Chinese AI firms had already been tapping NVIDIA compute overseas. Resellers that lack end-user KYC records and a path to escalate suspicious downstream use may need to add both before onboarding restricted customers.

<details><summary>References</summary>
<ul>
<li><a href="https://qz.com/nvidia-overseas-cloud-chip-tracking-fleet-intelligence-120126">Nvidia requires overseas AI cloud firms to use chip-tracking software</a></li>
<li><a href="https://www.forbes.com/sites/viviantoh/2026/08/31/the-ai-chip-wars-new-front-control-the-cloud-not-the-silicon/">The U.S. Tried To Keep AI Chips From China. The Cloud Created ...</a></li>
<li><a href="https://www.cnbc.com/2026/08/19/china-ai-nvidia-chips-us-export-controls.html">China AI firms tap Nvidia power overseas as U.S ... - CNBC</a></li>
<li><a href="https://techcrunch.com/2026/11/16/us-tightens-ai-chip-export-controls-to-deter-chinese-companies-from-accessing-compute-remotely/">US tightens AI chip export controls to deter Chinese ...</a></li>

</ul>
</details>

**Tags**: `#AI芯片`, `#出口管制`, `#英伟达`, `#云算力合规`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Williams says AI demand may require higher interest rates](https://www.cnbc.com/2026/12/18/fed-williams-ai-inflation-interest-rates.html) ⭐️ 8.0/10

New York Fed President John Williams said AI-related investment and spending are creating persistent demand pressure that will likely require higher interest rates, though he did not specify the size or timing of further increases. He also expects inflation to cool over the next few years because existing Fed policy is restrictive and supply shocks are fading.

rss · CNBC Finance · Dec 18, 19:54

**「Background」** The Federal Open Market Committee \(FOMC\), which sets Fed policy, unanimously raised its benchmark rate by 0.25 percentage point more than a week earlier, its second such move since September, while annual consumer-price inflation was 3.7% in November, above the Fed’s 2% target.

**Tags**: `#Federal Reserve`, `#Monetary Policy`, `#Inflation`, `#Interest Rates`, `#AI Investment`

---