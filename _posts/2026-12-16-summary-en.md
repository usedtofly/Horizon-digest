---
layout: default
title: "Horizon Summary: 2026-12-16 (EN)"
date: 2026-12-16
lang: en
---

> From 42 items, 12 important content pieces were selected

---

**Technology News**
1. [Researcher Releases iOS Zero-Day PoC After Alleged Apple Nonresponse](#item-tech-news-1) ⭐️ 8.0/10
2. [comma.ai Announces OpenPilot 1.0 End-to-End Driving Release](#item-tech-news-2) ⭐️ 8.0/10
3. [AI attack tools increase pressure to fix technical debt](#item-tech-news-3) ⭐️ 7.0/10
4. [Gemini Decision 2 adds shared-input batch evaluation](#item-tech-news-4) ⭐️ 7.0/10
5. [Go Sets Expectations for LLM-Assisted Contributions](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI and Anthropic Go SDKs Add 75 MB to Binaries](#item-tech-news-6) ⭐️ 7.0/10
7. [Fibmalloc speed claims await fragmentation evidence](#item-tech-news-7) ⭐️ 7.0/10
8. [Google Opens Background Computer Use to Free Gemini Mac Users](#item-tech-news-8) ⭐️ 7.0/10
9. [Jalapeño reportedly delivers 17.1× Rubin’s per-megawatt inference throughput](#item-tech-news-9) ⭐️ 7.0/10

**Technology Blog**
1. [Scaling Kimi K3.1 Pro with Disaggregated AMD Inference](#item-tech-blog-1) ⭐️ 8.6/10

**Financial News**
1. [Williams Signals Further Fed Rate Hikes](#item-finance-news-1) ⭐️ 8.0/10
2. [Nvidia loses half its value in 49 trading days](#item-finance-news-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Researcher Releases iOS Zero-Day PoC After Alleged Apple Nonresponse](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

A researcher published a proof-of-concept iOS zero-day on GitHub, claiming it could let malicious apps access data from other apps without permissions or entitlements. The researcher said Apple had not responded, but the available material does not identify affected iOS versions, confirm exploitability on current devices, establish App Store bypass feasibility, or show whether a patch exists. The release is therefore a public exploit claim and research artifact, not independently verified proof of a vulnerability affecting shipping iOS releases.

hackernews · edent · Dec 15, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50906571)

**「Sandbox and disclosure context」** iOS normally isolates each app’s data within its sandbox, so the claimed Hotd0g behavior represents an alleged failure of that cross-app boundary. A contemporaneous account described the flaw as allowing malicious iPhone and iPad apps to access and modify other apps’ private data and placed its public disclosure nearly five months after the researcher says he notified Apple; the available evidence still does not establish affected versions, patch status, or App Store exploitability.

**「Cross-app data exposure risk on affected iOS versions」** The released Hotd 0 g proof of concept targets iOS 15.0 through 27.3 RC; if exploited by a malicious app, it could read or modify cross-app data—including locally stored documents, photos, and app databases—without normal app permissions. The researcher excludes Keychain, TCC-protected data, and live Health data from the claimed scope; however, the available evidence does not establish App Store distribution, and the repository describes the flaw as an unpatched zero-day.

**「Disclosure and Response」** The researcher defended not sending follow-ups, arguing that Apple&\#x27;s bug bounty program had had ample time to respond despite a likely flood of reports. Commenters called for Apple to respond and potentially pay a bounty, while one questioned whether the technique defeats Lockdown Mode and App Store review; those assessments were not independently verified.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/lostfnm/hotd0g">GitHub - lostfnm / hotd 0 g · GitHub</a></li>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd 0 g flaw lets malicious iPhone apps escape Apple sandbox</a></li>
<li><a href="https://github.com/lostfnm/hotd0g">GitHub - lostfnm / hotd 0 g · GitHub</a></li>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd 0 g flaw lets malicious iPhone apps escape Apple sandbox</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#zero-day exploit`, `#sandbox bypass`, `#vulnerability disclosure`

---

<a id="item-tech-news-2"></a>
### [comma.ai Announces OpenPilot 1.0 End-to-End Driving Release](https://blog.comma.ai/openpilot1.0/) ⭐️ 8.0/10

comma.ai announced OpenPilot 1.0 for users of its driver-assistance software, introducing an end-to-end model that the company says was trained on 10 million minutes of human driving. The supplied announcement provides no independent safety results, edge-case benchmarks, hardware compatibility list, or measured performance gains, leaving its real-world readiness and coverage unverified.

hackernews · aghuang · Dec 15, 19:14 · [Discussion](https://news.ycombinator.com/item?id=50909348)

**「From openpilot 0.1 to 1.0」** Openpilot 0.1 alpha launched roughly a decade before version 1.0, beginning comma.ai’s driver-assistance software for cars users already own. Openpilot 1.0 remains in that driver-assistance category, but for the first time a single end-to-end driving model supplies steering, gas, and braking; comma.ai says it was trained on 10 million minutes of human driving.

**「Practical effect on drivers」** OpenPilot 1.0 adds always-on sleep detection through its vision-based driver-monitoring system, even when openpilot is disengaged; comma.ai also says an attentive driver can keep it engaged for hours without a disengagement. This enables broader monitoring and potentially longer uninterrupted assisted driving for attentive users, but it does not remove the requirement to supervise the system or establish that it can operate without an attentive driver.

**「Community Debate」** Community experiences differed sharply: one six-year Comma user said it saved hundreds of hours, while another reported unpleasant lane-centering behavior and repeated adaptive-cruise restarts after stops. Commenters argued that 10 million minutes may not cover rare edge cases, one cited at least two crashes and three fatalities in Comma&\#x27;s safety record, and another proposed using the system as a human-driving coach rather than for vehicle control.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1.0 - comma.ai blog</a></li>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1 . 0 - comma . ai blog</a></li>

</ul>
</details>

**Tags**: `#autonomous driving`, `#end-to-end learning`, `#open-source software`, `#AI safety`

---

<a id="item-tech-news-3"></a>
### [AI attack tools increase pressure to fix technical debt](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 7.0/10

An analysis argues that AI-enabled attack tools are increasing pressure on security teams to remediate accumulated technical debt by automating vulnerability discovery and exploitation. It presents attackers as gaining faster feedback loops while defenders often remain largely manual, creating an attack-defense asymmetry. The supplied material offers no named products, versions, benchmarks, or measured cost data, so the trend is an analytical claim rather than a quantified finding.

hackernews · notfried · Dec 16, 03:26 · [Discussion](https://news.ycombinator.com/item?id=50914441)

**「The ARTEX precedent」** ARTEX lets users describe an attack target or objective in natural language, after which multiple AI agents attempt to achieve it. Its developer pulled the code offline in October after reports of its use in intrusions, but the code had already been forked into several dozen open-source variants, including CyberStrikeAI and Cairn, creating the context in which AI-enabled attack tools increase pressure to remediate technical debt.

**「Operational impact」** Deferred patching and neglected third-party dependencies can become automated attack paths rather than remaining latent weaknesses: ARTEX combines reconnaissance, vulnerability assessment, exploitation, privilege escalation, and data collection, while reported campaigns have reached privileged access through compromised third-party integrations. Security teams should inventory exposed legacy systems and dependencies, remediate known vulnerabilities, and test privilege boundaries rather than relying on manual monitoring to keep pace.

**「Community discussion」** Commenters described the defensive gap in practical terms: ashu1461 said their organization spent significant time firefighting instances involving AI attack tools, while achristenson questioned whether air-gapping sensitive systems, reducing cloud and third-party reliance, or limiting connected IoT may be necessary. damowangcy suggested that defensive automation appears less developed than attack automation, possibly because frontier models are closed and attacks are easier to quantify than technical debt; these are practitioner opinions, not benchmark findings.

<details><summary>References</summary>
<ul>
<li><a href="https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/">AI Attack Tools are Making Margin Calls on Tech Debt</a></li>
<li><a href="https://www.computer-center.com/ai-attack-tools-are-making-margin-calls-on-tech-debt/">AI Attack Tools are Making Margin Calls on Tech Debt</a></li>
<li><a href="https://blackhat.pw/blog/ai-agent-penetration-testing-artex-claude-attacks">AI Agent Penetration Testing: ARTEX AI Bank Breach Case — BlackHat</a></li>
<li><a href="https://www.hexnode.com/threat-watch/fbi-artex-ai-hacking-framework-advisory/">FBI ARTEX Advisory: AI Attacks Reach Privileged Access</a></li>

</ul>
</details>

**Tags**: `#AI-assisted cybersecurity`, `#technical debt`, `#vulnerability exploitation`, `#defense automation`, `#application security`

---

<a id="item-tech-news-4"></a>
### [Gemini Decision 2 adds shared-input batch evaluation](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) ⭐️ 7.0/10

Google announced Gemini Decision 2 for judging multimodal and long-text material, including evaluating hundreds of questions against one shared input while charging for that input only once. The announcement reports that the model&\#x27;s Artificial Analysis Decision Index score rose from 66 for its predecessor to 79, while API end-to-end latency fell to 120–170 ms; pricing is $0.10 per million input tokens, with output free. These figures come from the announcement rather than independent testing in the supplied material, which does not detail rollout eligibility or compatibility.

hackernews · ravenical · Dec 15, 22:07 · [Discussion](https://news.ycombinator.com/item?id=50911482)

**「Background」** Google’s Decisions API is designed for batch evaluation: a long-context or multimodal source can be checked against hundreds of questions in one request, with the shared input billed only once. Gemini Decision 2 upgrades the preceding decision model, whose reported Artificial Analysis Decision Index score was 66; Google’s announcement claims a score of 79 for the new model and 120–170 ms end-to-end API latency, but the supplied material does not include an independent evaluation.

**「Effect on decision pipelines」** Developers building classification, ranking, clustering, or tool-routing pipelines can assess Gemini Decision 2 as a Decision 1 replacement without a higher listed input price: Google keeps the rate at $0.10 per million input tokens, reports 120–170 ms end-to-end latency, and allows one request to evaluate hundreds of questions over shared material with the input billed once. Native text, image, audio, video, and PDF support extends these workflows to multimodal material; teams should still compare precision, recall, and total request cost on their own data because benchmark gains do not guarantee equivalent application-level gains.

**「Early community reports」** Commenters questioned whether benchmark gains would transfer to out-of-distribution tasks and said the model is most useful for “decision-model-shaped problems.” Anecdotal results were mixed: one user reported roughly 93% accuracy identifying coin years and types, although they said the setup may have been suboptimal and cost about twice as much as Gemini 2.5 Flash-Lite, while another reported that Jev was 3.3× faster and 60% cheaper in live testing, with Gemini Decision 2 only marginally more accurate.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/">Gemini Decision 2: A frontier decision model - The Keyword</a></li>
<li><a href="https://openrouter.ai/google/gemini-decision-2">Gemini Decision 2 - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/">Gemini Decision 2 : A frontier decision model</a></li>

</ul>
</details>

**Tags**: `#Google Gemini`, `#decision-making models`, `#AI reasoning`, `#model evaluation`

---

<a id="item-tech-news-5"></a>
### [Go Sets Expectations for LLM-Assisted Contributions](https://go.dev/blog/llm-era) ⭐️ 7.0/10

The Go project now expects contributors to self-review and fully understand their work—including code and bug reports generated with LLM assistance—before requesting review from maintainers. The practical change is greater accountability for contributors: maintainer review should not be the first point at which misunderstandings or defects in AI-assisted contributions are identified.

hackernews · technics256 · Dec 15, 14:53 · [Discussion](https://news.ycombinator.com/item?id=50905666)

**「Review expectations for AI-assisted contributions」** Go’s contribution process places responsibility for proposed code, documentation, and bug reports on the contributor before maintainers review them. The LLM-era policy makes that responsibility explicit for AI-assisted work: contributors must understand their submissions and curate any model-generated material needed to meet the project’s standards.

**「Contributors Remain Accountable for LLM-Assisted Work」** Contributors using LLMs to prepare Go code or bug reports must self-review and fully understand their work before requesting maintainer review, because accountability remains with the submitting person rather than the model or other tool. In practice, maintainer review is not a substitute for validating an LLM-generated patch or report.

**「Community Reaction」** Commenters generally welcomed the policy as a reasonable middle ground between unrestricted AI use and an outright ban, while questioning how it can be enforced when contributors may overestimate their understanding of an agent-generated change. One commenter also proposed that foundational open-source projects and lightly reviewed user-facing applications may develop into distinct engineering cultures because their scrutiny of AI-written code differs sharply.

<details><summary>References</summary>
<ul>
<li><a href="https://go.dev/blog/llm-era">Go Contributions in the LLM Era - The Go Programming Language</a></li>
<li><a href="https://go.dev/blog/llm-era">Go Contributions in the LLM Era - The Go Programming Language</a></li>

</ul>
</details>

**Tags**: `#Go`, `#AI-assisted coding`, `#open-source governance`, `#code review`

---

<a id="item-tech-news-6"></a>
### [OpenAI and Anthropic Go SDKs Add 75 MB to Binaries](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 7.0/10

For Go developers shipping compiled applications, the post reports that adding the OpenAI and Anthropic SDKs increased one binary by about 75 MB. It examines linker pruning and direct API calls as ways to reduce dependency overhead. An OpenAI maintainer says the SDK team subsequently cut the SDK-related binary size by 20%, while further reductions and a possible endpoint-only Responses API package remained under discussion.

hackernews · jo3\_l · Dec 15, 16:19 · [Discussion](https://news.ycombinator.com/item?id=50906767)

**「Why Go binaries grew」** Go&\#x27;s linker normally removes methods that a program cannot call, but that method pruning can be disabled when dependencies use reflection or otherwise keep types reachable. Importing the OpenAI and Anthropic SDKs introduced enough additional methods and transitive dependencies to produce the reported 75 MB increase in a Go binary.

**「Actionable impact for Go deployments」** Go teams shipping size-constrained binaries can audit their linked dependency graph: an OpenAI engineer said commit \`bcf09451608efc003\` immediately reduced binary size by 20%, while another developer reported keeping a multi-SDK desktop release near 30 MB after addressing linker-pruning blockers. Direct HTTP calls are another option—one developer reported adding 0.2 MB for seven providers, but required 4,331 lines of integration code—while an endpoint-only OpenAI package was only under discussion. Teams upgrading should also test response decoding, because a cited \`openai-go\` release introduces a breaking change that expands the \`output\` field on \`ResponseFunctionToolCallOutputItem\` and \`ResponseCustomToolCallOutput\` from a string to structured types.

**「Developer Experiences」** Commenters reported contrasting outcomes: the Juggler maintainer says a Go desktop app carrying both SDKs and other dependencies was kept to roughly 30 MB of downloads after addressing pruning blockers, while another developer reports that a direct API harness for seven providers used 4,331 lines and added about 0.2 MB to the binary. Several commenters favor raw HTTP clients over SDKs, citing smaller binaries, simpler setup, or concern that SDK features can lag current APIs; OpenAI&\#x27;s API maintainer said additional reductions were being considered.

<details><summary>References</summary>
<ul>
<li>The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB | Hacker News</li>
<li>Anthropic and OpenAI Go SDKs add 75 MB to binary size, dev finds | MLQ.ai</li>
<li><a href="https://github.com/openai/openai-go/compare/openai:a157b3d...openai:38dbadd.patch">GitHub</a></li>

</ul>
</details>

**Tags**: `#Go`, `#AI SDKs`, `#binary size`, `#OpenAI`, `#Anthropic`

---

<a id="item-tech-news-7"></a>
### [Fibmalloc speed claims await fragmentation evidence](https://github.com/rfgplk/fibmalloc) ⭐️ 7.0/10

Fibmalloc is a new open-source general-purpose memory allocator targeting performance-sensitive workloads such as game engines, servers, and compute workers with predictable memory demand. Its claim to be the fastest general-purpose allocator remains unverified because the supplied material lacks benchmark methodology, allocation-size distributions, and fragmentation or wastage measurements; a commenter also asked what the stated 50–90% improvement means. Until comparative data are published, Fibmalloc is better treated as a benchmark candidate than as a proven replacement for established allocators.

hackernews · rfgplk · Dec 15, 17:26 · [Discussion](https://news.ycombinator.com/item?id=50907779)

**「Benchmarking allocator latency and fragmentation」** Allocator comparisons need to separate operation latency from fragmentation and retained-memory overhead, because performance can vary with allocation-size distributions and lifetimes. The Fibmalloc repository describes an MIT-licensed &quot;ultra low-latency&quot; general-purpose allocator organized around a Fibonacci Forest and provides benchmarks for per-size cycles, latency, occupation, first writes, and fragmented refills across eight allocator configurations.

**「Benchmark before changing production allocators」** The available results do not establish Fibmalloc as the fastest allocator for every workload: a reported comparison found the default build ahead of jemalloc in 17 of 18 size cases and mimalloc in 16 of 18, while legacy gperftools TCMalloc remained faster in 13 of 18 cases \(10.90 ns versus 18.77 ns for warm 4 KiB pairs\). That comparison did not include Google&\#x27;s modern standalone TCMalloc or rpmalloc, so developers should test Fibmalloc against their existing allocator using real allocation-size and lifetime patterns, while measuring fragmentation and memory overhead before making a production change; the allocbench project offers a reference suite for mimalloc, rpmalloc, jemalloc, and tcmalloc.

**「Community questions the trade-offs」** Commenters cautioned that faster allocation can come at the cost of fragmentation and requested wastage percentages across the allocation-size distributions Fibmalloc optimizes for, while another questioned the meaning of the advertised speedup. One developer reported that mimalloc performed best in their benchmarks for a long-running service, and another suggested adding rpmalloc to the comparison set.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/rfgplk/fibmalloc">GitHub - rfgplk/ fibmalloc : an ultra low-latency, Fibonacci Forest...</a></li>
<li><a href="https://github.com/zeozeozeo/allocbench/blob/main/">GitHub - zeozeozeo/allocbench: Benchmarks of various memory ...</a></li>
<li><a href="https://aicrier.com/post/57bsjtae4k4gn3h0lvxo">Fibmalloc C++23 allocator debuts, rivals jemalloc, mimalloc</a></li>

</ul>
</details>

**Tags**: `#memory allocation`, `#systems performance`, `#benchmarking`, `#open-source software`

---

<a id="item-tech-news-8"></a>
### [Google Opens Background Computer Use to Free Gemini Mac Users](https://the-decoder.com/google-opens-background-computer-use-to-free-gemini-mac-users/) ⭐️ 7.0/10

Google announced that background Computer Use is now available to free Gemini desktop users on Mac, letting the agent fill web forms, compare shipping rates, and edit photos while the screen and mouse remain usable. Other free updates let Gemini connect to Apple Mail, Notes, and Calendar; convert notes, CSV files, or folders into documents, presentations, or web apps; and add an Alt+G mini chat and shared-window support on Windows. Availability is limited in some cases: Computer Use currently supports English in the US, India, Japan, and South Korea, while folder access is restricted in certain regions.

telegram · zaihuapd · Dec 16, 05:43

**「Background」** Gemini’s Computer Use is an agentic desktop capability that can perform UI-based tasks such as filling out web forms, comparing shipping quotes, and editing images. Its background mode is designed to complete those tasks without taking over the active screen or mouse.

**「Impact for Free Mac Users」** Google has begun rolling out background Computer Use to free Gemini for macOS users, allowing the app to fill web forms, compare shipping rates, and edit photos in a separate window while the user continues working with the screen and mouse. Availability is constrained: the English version is limited to the United States, India, Japan, and South Korea, while folder access is restricted in some regions, so users should verify their location and language before expecting access.

<details><summary>References</summary>
<ul>
<li><a href="https://www.switchingtomac.com/google-adds-computer-use-to-the-gemini-app-for-mac/">Google adds computer use to the Gemini app for Mac</a></li>

</ul>
</details>

**Tags**: `#Google Gemini`, `#Computer Use`, `#AI 代理`, `#macOS`, `#Windows`

---

<a id="item-tech-news-9"></a>
### [Jalapeño reportedly delivers 17.1× Rubin’s per-megawatt inference throughput](https://x.com/SemiAnalysis_/status/2132922319513239687) ⭐️ 7.0/10

SemiAnalysis reports that OpenAI submitted its first self-developed chip, Jalapeño, to an AgentX test using Meta’s open-source Muse Spark Open 816B model. At approximately 4.4 seconds of P90 end-to-end latency, the chip reportedly achieved 22.1 million tokens per second per megawatt, compared with 1.29 million for Nvidia’s Vera Rubin NVL72—a 17.1-fold difference in throughput per megawatt, with P90 latency measured at 4.36 seconds and 4.39 seconds, respectively. This is not yet an independently validated result: SemiAnalysis has not provided full test methodology or detailed chip specifications, and OpenAI has not confirmed the benchmark in the supplied material.

telegram · zaihuapd · Dec 16, 07:26

**「Benchmark context」** Jalapeño is OpenAI’s inference accelerator, designed with Broadcom, whose first measured results were published at Hot Chips. NVIDIA’s separate “up to 30×” per-megawatt figure is tied specifically to DeepSeek V4 Pro and a comparison with GB300 NVL 72, illustrating that headline energy-efficiency ratios depend on the model and baseline cluster.

**「Infrastructure planning」** If SemiAnalysis’s AgentX results are reproduced, data-center operators could see a materially different capacity calculation from Jalapeño’s reported 22.1 million tokens per second per megawatt, versus 1.29 million for Vera Rubin NVL72 at roughly 4.4-second P90 latency. However, the figures come from one SemiAnalysis account without full chip specifications, methodology, or independent validation, and external analysis questions whether the Rubin comparison is fair; operators should therefore validate workload performance, latency, and power requirements before making procurement or rack-planning decisions.

<details><summary>References</summary>
<ul>
<li><a href="https://theplanettools.ai/blog/openai-jalapeno-nvidia-vera-rubin-efficiency-claims-dont-compare-2026">30 x vs 1.9 x : The Chip Numbers That Don&#x27;t Compare | ThePlanetTools.ai</a></li>
<li><a href="https://www.promptea.me/en/blog/openai-jalapeno-first-benchmarks-hot-chips-2026">OpenAI publishes Jalapeño &#x27;s first benchmarks at Hot Chips · Promptea</a></li>
<li><a href="https://www.moduledge.com/blog/openai-jalapeno">OpenAI Jalapeño vs Rubin : the fair comparison | ModulEdge</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI芯片`, `#能效基准`, `#英伟达Rubin`, `#AI基础设施`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Scaling Kimi K3.1 Pro with Disaggregated AMD Inference](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 8.6/10

rss · vLLM Blog · Dec 16, 00:00

**「Background」** Serving Kimi K3.1 Pro’s multi-turn agents is a TCO challenge: the 2.8T-parameter hybrid MoE model replays 100K-plus-token histories across sparse-attention KV, recurrent checkpoints, and speculative-draft state. On one eight-GPU MI355X node, coupled prefill and decode share a parallelism layout and HBM pool, stranding compute at low concurrency while exhausting KV capacity.

**「Solution」** The author decouples prefill and decode into independently sized pools and matches topology to latency: TP8/DCP8 plus MegaMoE EP8 for prefill, replicated TP8/DCP1 with draft K=7 for low-ITL decode, and DCP8 with K=4 for wide batches, linked by a same-rail MoRI-IO handoff. MoRI-UMBP pools about 1.8 TB of host DRAM per node and, at 2P3D c264, supplies 62.2% of queried prefill tokens; Shortest-Prefill-First admission and load-aware routing reduce post-restore wait 66.6% and P90 TTFT 11.7% in component tests. Prefill sequence parallelism, collective-free shared-expert and latent paths, and Large-M MXFP4 reverse EP8’s initial 11% slowdown into a 14.7% median wall-time reduction on the cited 128K test, while HBM cleanup preserves 44.73 GiB prefill and 72.60 GiB decode KV per GPU; specialized FlyDSL decode sustains 2.98 ms p90 full-response ITL at c8. The author reports 63.08M total tokens/$ at 2P3D c264 and 335.3 tokens/s/user at 1P1D c8, with reported 21.9%-48.4% gains over interpolated single-node points, but the headline results come from one 3,600-second AgentX run per operating point using calibrated synthetic acceptance curves and an assumed $1.50/GPU-hour; real-weight GSM8K checks report 97.88%-98.33% strict match.

**「Takeaway」** The broader lesson is that disaggregation succeeds only when parallelism, host-memory reuse, scheduling, kernels, and HBM reclamation are co-designed rather than merely separating serving phases.

**Tags**: `#disaggregated inference`, `#LLM serving`, `#vLLM`, `#AMD Instinct`, `#performance engineering`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Williams Signals Further Fed Rate Hikes](https://www.cnbc.com/2026/12/15/rate-hikes-ai-new-york-fed-williams.html) ⭐️ 8.0/10

New York Fed President John Williams said inflation remains “much too high” and that further rate hikes will likely be appropriate next year, even as he expects inflation to return to the Fed’s 2% target by 2029.

rss · CNBC Finance · Dec 15, 20:34

**「Background」** The Federal Open Market Committee raised its target range by 0.25 percentage point to 4%-4.25% less than a week earlier, and officials indicated at least two more increases in 2027. Williams described AI-driven spending as a persistent inflation pressure and tariffs and energy prices as pressures expected to abate; his comments were one official’s outlook, not a new Fed decision.

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#artificial intelligence`

---

<a id="item-finance-news-2"></a>
### [Nvidia loses half its value in 49 trading days](https://www.marketwatch.com/story/nvidias-stock-has-officially-shed-50-in-less-than-50-trading-days-we-think-it-will-be-hard-for-a-while-781ee437?mod=home_lead) ⭐️ 8.0/10

At the December 15, 2026 close, Nvidia fell 3.56% to $119.22, leaving it 50.17% below its October 6 record close of $239.24 after 49 trading days and erasing about $2.9 trillion in market value.

telegram · zaihuapd · Dec 16, 01:46

**「Background」** The 49-session decline is measured from Nvidia’s record closing price of $239.24 on October 6, 2026.

**「Impact」** Investors who bought Nvidia at its October 6 peak have seen their holdings lose 50.17%, while scrutiny of co-founder and CEO Jensen Huang is prompting a reassessment of the company’s valuation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-15/nvidia-s-stock-swings-wildly-as-huang-scrutiny-lingers-over-firm">Nvidia plunges 50% from high as Huang scrutiny lingers over ...</a></li>
<li><a href="https://www.cbc.ca/news/business/nvidia-jensen-huang-ceo-selloff-investments-retirement-9.7420093">The Nvidia scandal has wiped away $1T in value. What that ...</a></li>

</ul>
</details>

**Tags**: `#英伟达`, `#股价大跌`, `#市值蒸发`, `#半导体`, `#市场波动`

---