---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

> From 41 items, 16 important content pieces were selected

---

**Technology News**
1. [Starship Flight 16 Reports Full Booster and Ship Recovery](#item-tech-news-1) ⭐️ 8.0/10
2. [Aurora Silicon beta brings Linux to M1–M6 Macs](#item-tech-news-2) ⭐️ 8.0/10
3. [Git 2.98 Improves Performance and Preps 3.0](#item-tech-news-3) ⭐️ 8.0/10
4. [Samba Fixes CVE-2026-125632 Memory Disclosure Vulnerability](#item-tech-news-4) ⭐️ 8.0/10
5. [OpenWrt 25.12.7 Patches 13-Year uhttpd Root RCE](#item-tech-news-5) ⭐️ 8.0/10
6. [SGLang v1.0.1 broadens model support and changes deployment requirements](#item-tech-news-6) ⭐️ 7.0/10
7. [Gemini post-training Q&amp;A revives frontier claims](#item-tech-news-7) ⭐️ 7.0/10
8. [Blood Programming Language Draws Systems-Programmer Interest](#item-tech-news-8) ⭐️ 7.0/10
9. [Meta&\#x27;s Muse Network links AI agents for scheduling](#item-tech-news-9) ⭐️ 7.0/10
10. [Draft Proposes Deprecating TLS 1.2](#item-tech-news-10) ⭐️ 7.0/10
11. [MiniMax Claims M4 Completed Million-Gate Chip Flow with Chinese EDA Tools](#item-tech-news-11) ⭐️ 7.0/10
12. [Kansas Declares Emergency After Unemployment System Cyberattack](#item-tech-news-12) ⭐️ 7.0/10
13. [Inner Mongolia Data-Center Commitments Outpace Power Delivery](#item-tech-news-13) ⭐️ 7.0/10

**Financial News**
1. [2027 insurance outlook: softer Asian pricing, higher war risk](#item-finance-news-1) ⭐️ 7.0/10
2. [U.S. Congress passes bill banning death and war prediction markets](#item-finance-news-2) ⭐️ 7.0/10
3. [S&amp;P Downgrades Nvidia to AA- With Negative Outlook](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Starship Flight 16 Reports Full Booster and Ship Recovery](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 8.0/10

According to the supplied report, SpaceX launched Starship Flight 16 from Starbase on December 21, 2026, and recovered both stages on December 22. The Super Heavy booster used 33 Raptor engines and was caught by the mechanical arm at Tower 2, while the upper stage deployed 24 Starlink V3 satellites, remained in flight for about 22 hours, and was caught after reentry; the report calls this the first complete recovery of an orbital launch system and the first returning V3 booster. These details were reported in the source material and were not independently verified here.

hackernews · iamronaldo · Dec 22, 19:46 · [Discussion](https://news.ycombinator.com/item?id=51012156)

**「Building on an earlier Starship catch」** SpaceX’s launch page framed Flight 16 as building on the first successful return and catch of a Starship upper stage, with the new attempt extending recovery to both the ship and its Super Heavy booster. The flight used Super Heavy B23 and Ship 43, both Block 3 vehicles, making the proposed milestone a full catch of both stages of an integrated orbital launch system rather than recovery of only one stage.

**「Operational effect on reuse」** Flight 16 returned both the Super Heavy booster and Starship upper stage to Starbase after deploying 24 Starlink V3 satellites, giving SpaceX recovered hardware to inspect and potentially refurbish for another mission. The near-term test is repeatability: this full recovery does not yet establish fleet-wide reliability or low launch costs, which require successful reflights and measurement of refurbishment and ground-operation expenses.

**「Community Discussion」** ChuckMcM compared the recovery to the Wright brothers&\#x27; first flight and argued that reducing launch costs could materially expand access to space, while Diederich estimated roughly $1 million in methane-and-oxygen propellant for about 60,000 kilograms to low Earth orbit, or approximately $17 per kilogram, before ground and other costs. GMoromisato noted that Starship is only about nine years old and that its controversial 33-engine booster design drew comparisons with the Soviet N1; these cost and reliability observations are community estimates rather than published SpaceX figures.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Starship_flight_16">Starship flight 16 - Wikipedia</a></li>
<li><a href="https://www.spacex.com/launches/starship-flight-16">Starship Flight 16 - SpaceX</a></li>
<li><a href="https://www.space.com/space-exploration/launches-spacecraft/spacex-starship-flight-16-ship-landing-holy-grail-of-rocketry-success">SpaceX achieves &#x27;holy grail of rocketry&#x27; with back-to-back Starship ...</a></li>
<li><a href="https://www.jpost.com/international/article-918956">SpaceX &#x27;s Starship launches from Texas for attempt of full rocket ship ...</a></li>

</ul>
</details>

**Tags**: `#SpaceX Starship`, `#reusable launch systems`, `#aerospace engineering`, `#spaceflight hardware`

---

<a id="item-tech-news-2"></a>
### [Aurora Silicon beta brings Linux to M1–M6 Macs](https://aurorasilicon.org/) ⭐️ 8.0/10

Aurora Silicon announced a beta of its Linux project for Apple Silicon hardware spanning the M1 through M6 generations, giving users a new option for running Linux across older and recent Macs. Early testers report fast performance, good battery life, and working deep sleep, while setup friction and outstanding display, GPU, and gaming optimizations—especially on M3—remain unresolved. The beta designation indicates broad hardware coverage, but not uniformly polished support for every model.

hackernews · jgoyvaerts · Dec 22, 13:38 · [Discussion](https://news.ycombinator.com/item?id=51006486)

**「Background」** Running Linux on Apple Silicon requires device-specific kernel, graphics, and display support rather than a generic ARM64 installation, with Asahi Linux pioneering that adaptation. Aurora Silicon uses an Omarchy-based approach, but early users still reported needing some display and GPU fixes, so its broad hardware coverage does not yet imply fully polished support for every workload.

**「Practical effect」** Linux users can install the open Aurora beta on Apple Silicon hardware from M1 through M6, including the MacBook Neo, and use the Linux distribution of their choice. Early adopters describe the systems as fast and daily-drivable with good battery life and deep sleep, although M6 setup still required patching and M3 gaming performance remains limited.

**「Early user experiences」** Users testing Aurora on M1 Air, M4 Air, M5 Max MacBook Pro, and M6 Mac Mini describe it as fast and already daily drivable, while also reporting setup difficulty and rapid ongoing patching. One commenter welcomed improved Linux support for Mac hardware but objected to what they described as an Omarchy base, preferring to wait for other projects to add M5 support.

<details><summary>References</summary>
<ul>
<li>The Aurora Beta is here | Aurora Silicon</li>

</ul>
</details>

**Tags**: `#Linux on Apple Silicon`, `#ARM64`, `#Omarchy`, `#Apple Silicon`, `#Linux distributions`

---

<a id="item-tech-news-3"></a>
### [Git 2.98 Improves Performance and Preps 3.0](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 8.0/10

Git 2.98 is now available with faster pushes to large repositories, improved performance for repositories that share objects through alternates, 707 non-merge commits, and a new squash subcommand for git history. The version jump from 2.56.1 to 2.98 signals the planned transition to Git 3.0 after 2.99. Git 3.0 is not yet released, but the announced plans include using SHA-256 and reftable by default for new repositories and requiring Rust for source builds, with no release date specified.

telegram · zaihuapd · Dec 22, 05:53

**「Git 3.0 的过渡安排」** Git 从 2.56.1 跳至 2.98 是面向 Git 3.0 的版本信号，并不代表 3.0 已发布：2.98 仍默认让新仓库使用 SHA-1 对象 ID，而 SHA-256、reftable 以及源码构建所需的 Rust 仍计划作为 Git 3.0 的默认或强制要求。GitLab 援引项目计划称，2.99、2.99.1 和 3.0 将一并推出，区别仅在于是否启用这些破坏性变更。

**「Practical impact」** Developers and organizations should test their hosting platform, CI runners, and repository tooling against Git 3.0’s planned SHA-256 and reftable defaults, because components that only understand Git’s existing object identifiers may fail even when the Git client itself works. Source-build maintainers should also ensure a Rust toolchain is available; these changes are planned for Git 3.0 and are not behavior already shipped in Git 2.98.

<details><summary>References</summary>
<ul>
<li><a href="https://tomai.uk/en/articles/git-2-98-faster-pushes-git-3-0-december-2026">Git 2.98 jumps from 2.56 to signal Git 3.0, and speeds large ...</a></li>
<li><a href="https://about.gitlab.com/blog/whats-new-in-git-2-98-0/">What&#x27;s new in Git 2.98.0? - GitLab</a></li>
<li><a href="https://blog.imseankim.com/git-3-0-sha-256-reftable-rust-mandatory-build-breaking-changes/">Git 3.0 Is Coming Late 2026: SHA-256, Reftable, and Mandatory ...</a></li>
<li><a href="https://dev.to/techaiwire/git-30-will-default-to-sha-256-and-require-rust-3h8n">Git 3.0 will default to SHA-256 and require Rust</a></li>

</ul>
</details>

**Tags**: `#Git`, `#开源软件`, `#版本控制`, `#软件工程`

---

<a id="item-tech-news-4"></a>
### [Samba Fixes CVE-2026-125632 Memory Disclosure Vulnerability](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba released versions 4.25.4, 4.24.11, and 4.23.15 to fix the critical CVE-2026-125632 vulnerability, which affects Samba versions from 3.4.0 onward. According to the security announcement, an unauthenticated attacker can read up to 8 KiB of server memory per request, potentially obtaining password hashes and taking over domain controllers. Passwords exposed before the update remain valid, so administrators who suspect compromise should rotate affected credentials; the advisory also identifies \`restrict anonymous = 2\` as a way to block anonymous attacks.

telegram · zaihuapd · Dec 22, 06:31

**「Samba RPC architecture」** The advisory says CVE-2026-125632 affects Samba releases from 3.4.0 onward. Since Samba 4.16.0, svcctl has been served by the root-running rpcd\_classic process, which also handles several RPC services for multiple clients; this architecture helps explain the potential blast radius on domain controllers, although it does not by itself account for the vulnerability’s stated reach back to 3.4.0.

**「Required remediation and credential response」** Organizations running Samba 3.4.0 or later should update to 4.25.4, 4.24.11, or 4.23.15 for their maintained branch, prioritizing domain controllers and servers reachable from untrusted networks; distribution packages may also provide the fix. If an attacker obtained a password hash, it can be used to authenticate as that user—including the built-in Administrator on an Active Directory domain controller—potentially enabling domain takeover. Affected user and domain credentials must be rotated after patching because updating Samba does not invalidate previously disclosed credentials; setting \`restrict anonymous = 2\` only blocks the anonymous attack path and does not replace the update or password rotation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>
<li><a href="https://metascan.ru/blog/cve-2026-125632-samba-rpc">CVE - 2026 - 125632 — раскрытие памяти Samba через... | METASCAN</a></li>

</ul>
</details>

**Tags**: `#Samba`, `#CVE-2026-125632`, `#漏洞修复`, `#密码安全`, `#网络安全`

---

<a id="item-tech-news-5"></a>
### [OpenWrt 25.12.7 Patches 13-Year uhttpd Root RCE](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt 25.12.7 is available to fix a CVSS 9.8 vulnerability in uhttpd that allowed anyone who could reach the router web interface to execute commands as root without logging in. OpenWrt traces the vulnerable code to 2013 and says all versions carrying uhttpd-mod-ubus were affected. The default firewall blocks direct Internet access, so exploitation requires a network position able to reach the interface; the public demonstration was limited to one build. The unsupported 24.10 series received no dedicated fix.

telegram · zaihuapd · Dec 22, 11:40

**「Earlier exposure context」** The flaw was not introduced by a new change in OpenWrt 25.12.7: the vulnerable uhttpd code had existed since 2013, and OpenWrt said every build containing uhttpd-mod-ubus was affected. Exploitation still required access to the router’s web interface, which the default firewall normally blocks from the public Internet; because the 24.10 branch was already unsupported, it did not receive a dedicated fix.

**「Update 25.12.x routers; 24.10 and older have no patch」** Because the flaw is a pre-auth heap overflow in uhttpd&\#x27;s ubus handling \(GHSA-788h-w5m4-j5xv, CVE pending\) and the affected code dates back to 2013, anyone able to reach a router&\#x27;s web interface — typically a LAN-side visitor, since the default firewall blocks WAN access — can execute commands as root without logging in; administrators of supported 25.12.x routers should therefore upgrade to 25.12.7 or later, or to snapshots built since 2026-11-06. Routers on the end-of-life 24.10 branch and older that ship uhttpd-mod-ubus have no fix available, so those devices must be mitigated operationally by keeping the web interface unreachable from untrusted networks, or by replacing or upgrading the hardware.

<details><summary>References</summary>
<ul>
<li>OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can Give Attackers Root Access</li>
<li>OpenWrt uhttpd Root RCE via ubus List (GHSA-788h-w5m4-j5xv) | Ostorlab</li>
<li>OpenWrt uhttpd Pre-Auth ubus Heap Corruption Allows Root RCE (GHSA-788h-w5m4-j5xv, CVE pending)</li>

</ul>
</details>

**Tags**: `#OpenWrt`, `#uhttpd`, `#漏洞修复`, `#未认证远程代码执行`, `#路由器安全`

---

<a id="item-tech-news-6"></a>
### [SGLang v1.0.1 broadens model support and changes deployment requirements](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 7.0/10

SGLang v1.0.1 expands its model coverage to include Qwen4-35B-A3B, Mistral-Large-4, Tencent Hy4, Amazon Ergo, multiple reranking, diffusion, and vision-language-action models; the release notes list 2,256 pull requests from 485 contributors. The release adds training-free middle-layer looping, which the project reports raises gpt-oss-20b&\#x27;s AIME 2025 score by 7.6 points at low reasoning effort while using about 40% more reasoning tokens, along with new speculative-decoding and hardware-specific optimizations. Online NVFP4 quantization now supports dense models without checkpoint conversion, and the release notes report a 1.8x decoding improvement and 19 GB instead of 51 GB memory use for Qwen3.6-27B on one B300. SGLang v1.0.1 requires PyTorch 2.15 for CUDA 13.4, and its Docker repositories are now separated by platform with nightly builds kept apart from releases.

github · Fridge003 · Dec 22, 05:08

**「Background」** SGLang is an open-source inference stack spanning language and multimodal models, diffusion systems, rerankers, and vision-language-action models. Version 1.0.1 is tied to PyTorch 2.15 for CUDA 13.4, and its package installation and platform-specific Docker repositories must match the target hardware.

**「Upgrade impact」** Installers must use PyTorch 2.15 with the CUDA 13.4 extra index, for example by installing \`sglang==1.0.1\` with \`--prerelease=allow\` and \`--extra-index-url https://download.pytorch.org/whl/cu134\`. Container deployments must also update their image references: NVIDIA remains at \`lmsysorg/sglang\`, while AMD, Intel GPU, Intel CPU, and Arm CPU now use separate \`sglang-rocm\`, \`sglang-xpu\`, and \`sglang-cpu\` repositories; nightly NVIDIA and AMD images moved to dedicated \`-nightly\` repositories.

**Tags**: `#SGLang`, `#LLM inference`, `#model support`, `#open source`, `#release`

---

<a id="item-tech-news-7"></a>
### [Gemini post-training Q&amp;A revives frontier claims](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/) ⭐️ 7.0/10

Google DeepMind published a Q&amp;A with Melvin Johnson about Gemini post-training, framing the work as evidence that Google has brought Gemini back to the AI frontier. The available material identifies no new model version, launch date, or post-training method, making this commentary rather than a shipped-capability announcement. A Zapier benchmark cited in the discussion reportedly found Google&\#x27;s Neon ahead of Anthropic&\#x27;s Claude Opus 5.6 on business workflows, but one workflow benchmark does not establish broad frontier parity.

hackernews · xnx · Dec 22, 19:47 · [Discussion](https://news.ycombinator.com/item?id=51012173)

**「Background」** Earlier Horizon digests provide context for the current post-training discussion: the March 28, 2025 digest described Gemini 2.5 as combining an enhanced base model with improved reasoning, while the May 20, 2026 digest described Gemini 3.5 as focusing on “frontier intelligence with action.” The benchmark cited in the debate is Zapier’s AutomationBench 1.5, which lists Gemini 4 Neon at 71.0% on strict business-task completion versus 63.0% for Claude Opus 5.6; this supports a lead on that workflow suite, not a general ranking of the models.

**「Evaluate the exact model tier」** Developers and organizations should benchmark and budget for the specific Gemini tier they can access rather than treating “Gemini” as one interchangeable capability: Gemini 4 Carbon is described as Google’s strongest reasoning model, built on Gemini 4 Argon and using additional thinking tokens, while price and context length vary by model. A task-specific result such as the commenter-cited Zapier business-workflow win therefore should not be generalized to every Gemini tier or workload.

**「Community Skepticism」** HN commenters disputed the headline: tgtweak argued that Google&\#x27;s publicly available models were closer to a &quot;mid-tier frontier&quot; and suggested its internal systems may be stronger, using an AMD-versus-Intel manufacturing analogy. rustyhancock described Google&\#x27;s unusually model-specific access tiers—lower-tier access to Helium, £20 per month for Neon, and £80 per month for Carbon—while hbarka questioned how Neon could beat Claude Opus 5.6 on business workflows yet still trail on other benchmarks.

<details><summary>References</summary>
<ul>
<li>Gemini 2.5: Our newest Gemini model with thinking</li>
<li>Gemini 3.5: frontier intelligence with action</li>
<li><a href="https://zapier.com/benchmarks/claude-opus5_6-report">Claude Opus 5.6 AutomationBench Results: 63.0% | Zapier</a></li>
<li><a href="https://openrouter.ai/compare/anthropic/claude-fable-5.2/google/gemini-4-carbon/openai/gpt-6.3-astra">Claude Fable 5.2 vs Gemini 4 Carbon vs GPT-6.3 Astra - AI Model</a></li>
<li><a href="https://kie.ai/market">AI Models List: Video, Image, Music &amp; Chat | Kie.ai</a></li>

</ul>
</details>

**Tags**: `#large-language-models`, `#post-training`, `#google-gemini`, `#model-benchmarks`, `#ai-industry`

---

<a id="item-tech-news-8"></a>
### [Blood Programming Language Draws Systems-Programmer Interest](https://github.com/anomalyco/blood) ⭐️ 7.0/10

Blood is a self-hosted programming-language and compiler project whose language semantics and AI-oriented design are attracting interest from systems programmers. The repository describes an ambitious implementation, but its maturity, adoption, and concrete impact remain unproven; bootstrapping it currently requires trusting a 49 MB binary.

hackernews · closetheloopdev · Dec 22, 20:37 · [Discussion](https://news.ycombinator.com/item?id=51013015)

**「Self-hosting and bootstrap」** Blood is a systems programming language with a self-hosting compiler: the compiler can compile its own source, while the project also targets native code and WebAssembly. Self-hosting does not eliminate the bootstrap step, because the first usable compiler still comes from a trusted binary or prior implementation; one commenter specifically noted that Blood&\#x27;s bootstrap binary is 49 MB.

**「Practical impact for developers」** With the compiler and standard library now public, developers can build Blood and test their own programs using the self-hosted toolchain. The immediate adoption concern is bootstrapping: one commenter reports that the current process requires trusting a 49 MB binary and requests a C-based bootstrap path, so teams evaluating Blood should account for that supply-chain trust requirement.

**「Developer Reactions」** Commenters who had been skeptical of AI-generated languages said Blood includes features they consider essential and that it might be worth trying, although this remains an individual assessment. Other participants raised questions about how AI might reshape language semantics and called for a more auditable bootstrap path, such as bootstrapping from C, instead of requiring trust in the 49 MB binary.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anomalyco/blood">GitHub - anomalyco / blood : A stupidly fast language for building...</a></li>
<li><a href="https://githubsignals.io/repo/anomalyco/blood/">blood by anomalyco — GitHub Signals</a></li>
<li><a href="https://github.com/anomalyco/blood">GitHub - anomalyco/blood: A safe systems programming language ...</a></li>
<li><a href="https://runtimewire.com/article/anomaly-blood-compiler-public-release">Anomaly opens Blood&#x27;s compiler so developers can build their ...</a></li>

</ul>
</details>

**Tags**: `#programming-language-design`, `#compiler-toolchains`, `#self-hosting-languages`, `#AI-assisted-development`

---

<a id="item-tech-news-9"></a>
### [Meta&\#x27;s Muse Network links AI agents for scheduling](https://muse.ai/blog/how-we-built-muse-network) ⭐️ 7.0/10

Meta announced Muse Network, which lets a user&\#x27;s Muse agent coordinate schedules, itinerary changes, and follow-ups directly with agents belonging to friends, colleagues, and invited collaborators. Messages use an encrypted direct channel rather than a central server; agents with read access cannot send messages, replies require independent review, either side can disconnect, and users can inspect conversations and approve disclosures beyond their authorized scope. Shared Spaces also support group collaboration, with an entry point in the Muse app and WhatsApp support planned, but the announcement provides no protocol specifications, broad availability details, deployment results, or third-party validation.

telegram · zaihuapd · Dec 22, 04:58

**「From personal agents to agent collaboration」** Muse Network builds on Meta’s Muse personal-agent model by adding an inter-agent layer: assistants owned by different users can communicate directly to coordinate schedules and follow-ups rather than sending every interaction through a central server. At launch, the network is available from a dedicated tab in the Muse app, and Meta says Muse Network and Shared Spaces will be available wherever Muse is offered; WhatsApp support is forthcoming, with no rollout timeline specified.

**「Permission-review impact」** For users enabling Muse Network, an agent with read access cannot directly send a reply: a separate AI model checks the proposed response against the user&\#x27;s sharing permissions before transmission, while users can inspect the exchange and disconnect. Reuters reported early safety mishaps suggesting Meta may still interpret granted permissions broadly, so users should review and narrow the calendar and follow-up access they authorize rather than assume the independent reviewer eliminates overreach.

<details><summary>References</summary>
<ul>
<li>Meta launches Muse Network so AI agents can make plans</li>
<li>Meta launches Muse Network, letting users&#x27; personal AI agents work together - Engadget</li>
<li>As Meta bets big on Muse AI agent, early safety mishaps surface | Reuters</li>
<li>How Muse handles your privacy, safety and security | Meta Help Center | Meta</li>
<li>Meta Muse Network: What Users and IT Teams Should Know</li>

</ul>
</details>

**Tags**: `#AI智能体`, `#智能体互操作`, `#端到端加密`, `#权限治理`, `#Meta`

---

<a id="item-tech-news-10"></a>
### [Draft Proposes Deprecating TLS 1.2](https://www.ietf.org/archive/id/draft-usama-tls-1-2-deprecated-00.txt) ⭐️ 7.0/10

TU Dresden researcher Muhammad Usama Sardar submitted an individual IETF draft on December 12 proposing that new applications stop using TLS 1.2 and adopt post-quantum-capable TLS 1.3 instead. Citing recent cryptanalysis and an NSA announcement, the draft says the TLS working group would no longer handle urgent security fixes for TLS 1.2, reversing the emergency-maintenance allowance retained by RFC 9851 despite its decision not to add post-quantum support to TLS 1.2. The proposal is not yet an IETF standard or consensus decision, so it imposes no current implementation requirement or compatibility deadline.

telegram · zaihuapd · Dec 22, 07:10

**「Policy Predecessor」** RFC 9851 set the policy baseline by specifying that the TLS Working Group would not add post-quantum support to TLS 1.2 while still allowing urgent security fixes; Horizon&\#x27;s digest two weeks ago reported that distinction. The new personal draft builds on this baseline by proposing post-quantum-capable TLS 1.3 for new applications and ending working-group responsibility for emergency fixes to TLS 1.2.

**「Deployment and compatibility impact」** If the individual draft advances, teams would need to inventory TLS 1.2-dependent clients, servers, middleware, and external connections, then test migration to post-quantum-capable TLS 1.3. Environments communicating with TLS 1.2-only endpoints would need those peers upgraded or their legacy connections explicitly isolated, because the proposal forbids TLS 1.2 in new applications. This remains a proposed standards change rather than a present requirement; RFC 8996 provides precedent for formally deprecating older TLS versions and moving their specifications to Historic status.

<details><summary>References</summary>
<ul>
<li>TLS 1.2 is Deprecated</li>
<li>draft-usama-tls-1-2-deprecated-00</li>
<li><a href="https://www.rfc-editor.org/info/rfc8996/">RFC 8996: Deprecating TLS 1 .0 and TLS 1 .1 | RFC Editor</a></li>

</ul>
</details>

**Tags**: `#TLS 1.2 弃用`, `#IETF`, `#后量子密码`, `#网络安全`, `#标准制定`

---

<a id="item-tech-news-11"></a>
### [MiniMax Claims M4 Completed Million-Gate Chip Flow with Chinese EDA Tools](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

MiniMax announced strategic cooperation with four Chinese EDA companies: Empyrean Technology on chip-design agents, Primarius Technologies on analog chip design, Hongxin Micro on digital chip design, and Xpeedic on packaging solutions. The company said M4 orchestrated seven domestic EDA tools to design a million-gate accelerator from RTL through a 55 nm layout, followed by successful FPGA verification; the project has not yet reached tapeout signoff. Because the announcement provides neither the tool list nor validation metrics or independent corroboration, it does not establish that M4 can autonomously complete a production-ready chip-design flow.

telegram · zaihuapd · Dec 22, 10:15

**「EDA Flow and Validation Context」** The reported accelerator design comprised about 4.275 million logic gates on a 55 nm CMOS process and produced a 12.05 mm² layout. It reportedly passed 49.2 million groups of test stimuli on two types of FPGA, but it has not yet received tapeout sign-off, so those results do not establish a successfully manufactured chip or its production performance.

**「Adoption impact」** For domestic chip teams, the collaboration makes M4 a potential orchestration layer across seven EDA tools for RTL-to-55nm layout work and FPGA verification, while extending planned cooperation into design agents, analog and digital design, and packaging. However, because MiniMax has not disclosed the tool list or verification metrics and the design has not received tapeout signoff, engineering teams should treat the result as a vendor-reported proof of concept and independently validate compatibility before using it in production flows.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/045/673.htm">MiniMax 与四家 国 产 EDA ...</a></li>
<li><a href="https://www.ithome.com/1/045/673.htm">MiniMax 与四家 国 产 EDA ...</a></li>

</ul>
</details>

**Tags**: `#AI辅助芯片设计`, `#电子设计自动化`, `#MiniMax M4`, `#国产EDA`, `#芯片验证`

---

<a id="item-tech-news-12"></a>
### [Kansas Declares Emergency After Unemployment System Cyberattack](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

Kansas Gov. Laura Kelly declared a disaster emergency on December 21 and issued an executive order temporarily relaxing unemployment-benefit filing deadlines after an AI-related cyberattack forced the state’s unemployment insurance system offline. The Kansas Department of Labor said Social Security numbers and bank-account information belonging to claimants from July 1, 2018, through December 9, 2026, may have been exposed; authorities say the attack is contained, but full system restoration has no confirmed timetable. The executive order says similar attacks have affected unemployment insurance systems in more than 30 states, although the available account does not explain AI’s specific role, the attack method, the number of victims, or recovery progress.

telegram · zaihuapd · Dec 22, 12:01

**「Context」** The affected service is Kansas’s unemployment-insurance system, which handles benefit claims and holds sensitive claimant data such as Social Security numbers and bank-account information. The available account does not explain how AI was used in the intrusion, so “AI cyberattack” reflects the authorities’ characterization rather than proof that an AI system autonomously carried out the attack.

**「Claimant exposure and continued service disruption」** The practical consequences are a potential identity-theft risk and prolonged difficulty accessing benefits: the Kansas Department of Labor said Social Security numbers and bank-account information for claimants dating from July 1, 2018, through December 9, 2026, may have been exposed. Affected claimants should treat those credentials as potentially compromised, monitor credit and bank-account activity, and use the temporary extension for late benefit applications while the system is unavailable. Although officials say the attack is contained, full restoration has no confirmed timetable, so processing delays may continue; reports that more than 30 states were affected also mean workers who filed elsewhere should check their local unemployment system’s availability and deadlines.

<details><summary>References</summary>
<ul>
<li><a href="https://amg-news.com/america-under-cyberattack-kansas-disaster-ai-attacks-30-states/">BREAKING! AMERICA UNDER CYBERATTACK — Kansas Declares...</a></li>
<li><a href="https://www.alexjoneslive.com/2026/12/22/wave-of-cyberattacks-strikes-31-states-sends-kansas-into-state-of-disaster/">Wave Of Cyberattacks Strikes 31 States , Sends Kansas Into State Of...</a></li>
<li><a href="https://www.cnet.com/tech/services-and-software/ai-driven-cybersecurity-attacks-unemployment-systems/">AI -Driven Cyberattacks Hit State Unemployment Websites... - CNET</a></li>

</ul>
</details>

**Tags**: `#网络安全`, `#AI攻击`, `#政府系统`, `#数据泄露`, `#失业保险`

---

<a id="item-tech-news-13"></a>
### [Inner Mongolia Data-Center Commitments Outpace Power Delivery](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

According to a SemiAnalysis report summarized in the source, Inner Mongolia had an estimated 34 GW of committed data-center capacity as of November, including about 25 GW in Ulanqab. Delivered and under-construction capacity were each approximately 4 GW, while operating capacity was expected to triple between 2026 and 2028. The report identified power delivery as the main constraint: local generation was described as sufficient, but dedicated facilities under construction are planned to support only 7.6 GW of load, with supply expected to become tight in 2027. The source presents these figures as SemiAnalysis estimates and does not provide the underlying methodology or evidence.

telegram · zaihuapd · Dec 22, 13:43

**「Reading the Capacity Pipeline」** SemiAnalysis distinguishes committed capacity from delivered, under-construction, and operating capacity. That distinction is essential here because the 34 GW commitment represents a project pipeline rather than 34 GW of currently powered and available data-center capacity.

**「Implications for Deployment」** Developers and utilities planning projects in Inner Mongolia should treat grid connections and dedicated-power construction as gating dependencies, particularly with supply expected to tighten in 2027. Capacity plans based on the 34 GW commitment without confirmed energization schedules would overstate how much infrastructure can become operational in the near term.

**Tags**: `#AI基础设施`, `#数据中心`, `#电力供应`, `#内蒙古`

---

## Financial News

<a id="item-finance-news-1"></a>
### [2027 insurance outlook: softer Asian pricing, higher war risk](https://www.cnbc.com/2026/12/22/insurers-outlook-hurricanes-war-el-nino.html) ⭐️ 7.0/10

Aon expects strong competition and ample capacity to keep commercial insurance terms favorable for buyers across much of Asia in 2027, after rates fell 1% to 10% in the third quarter of 2026. Swiss Re Institute estimates global insured losses from natural disasters fell to $90 billion in 2026 from $112 billion in 2025.

rss · CNBC Finance · Dec 22, 05:53

**「Background」** Natural disasters caused an estimated $204 billion of economic losses in the first nine months of 2026, 55% of which were uninsured, while war-risk premiums for some high-risk vessels in the Strait of Hormuz rose to exceptional quotes of 7.5% to 12.5% of vessel value from roughly 0.15% to 0.25% before the escalation.

**「Impact」** Asian businesses may gain broader coverage and competitive pricing in 2027, but shipping and energy firms near the Middle East face higher war-risk costs, while businesses, governments and communities in disaster-prone Asia remain exposed because about 90% of the region’s $31 billion in first-nine-month 2026 disaster losses were uninsured.

**Tags**: `#global insurance`, `#catastrophe losses`, `#war-risk premiums`, `#Asia-Pacific pricing`, `#climate risk`

---

<a id="item-finance-news-2"></a>
### [U.S. Congress passes bill banning death and war prediction markets](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

The U.S. Congress reportedly passed the Death Bets Act on December 21, prohibiting CFTC-regulated prediction markets such as Kalshi and Polymarket from offering contracts tied to terrorism, assassinations, war, or U.S. military action.

telegram · zaihuapd · Dec 22, 10:32

**「background」** The bill passed the Senate unanimously in November and was approved by voice vote in the House on December 21, sending it to President Donald Trump. The CFTC already can stop certain prediction-market contracts deemed contrary to the public interest, while the measure would directly prohibit contracts involving deaths, terrorism, assassinations, war and U.S. military operations.

**「Impact」** If President Trump signs the bill, CFTC-regulated prediction markets such as Kalshi and Polymarket would have to stop offering contracts on war, terrorism, assassinations and U.S. military operations; Kalshi says it already bans such violent markets, limiting the incremental effect for that platform.

<details><summary>References</summary>
<ul>
<li><a href="https://financial-ways.com/article/315015">Congress sends DEATH BETS Act to Trump after House vote</a></li>
<li><a href="https://cointelegraph.com/news/us-congress-passes-bill-to-ban-prediction-market-bets-war-death">US Congress Approves DEATH BETS Act Targeting Prediction...</a></li>
<li><a href="https://www.bbc.com/news/articles/c6y88941pj2vo">US passes bill to ban prediction market bets on death and war</a></li>
<li><a href="https://coincodex.com/article/97334/congress-passes-death-bets-act-limiting-prediction-markets/">Congress Passes Death Bets Act , Limiting Prediction Markets</a></li>

</ul>
</details>

**Tags**: `#美国国会`, `#预测市场监管`, `#CFTC`, `#战争押注`, `#死亡押注法案`

---

<a id="item-finance-news-3"></a>
### [S&amp;P Downgrades Nvidia to AA- With Negative Outlook](https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3679945) ⭐️ 7.0/10

S&amp;P Global Ratings cut Nvidia’s long-term issuer credit rating one notch from AA to AA- and assigned a negative outlook, citing weaknesses in internal controls, insufficient senior-management oversight and ongoing investigations involving possible export-control violations. S&amp;P said Nvidia’s business and financial fundamentals remain strong but warned that another downgrade could follow if investigations reveal serious damage to the company’s reputation or business outlook.

telegram · zaihuapd · Dec 23, 01:43

**「Background」** Before the decision, Nvidia’s long-term issuer credit rating was AA; S&amp;P’s one-notch cut to AA- reflected governance, investigation and potential export-control compliance risks even as it judged Nvidia’s business and financial fundamentals strong.

**「Impact」** Nvidia’s lenders and bondholders face greater credit risk if unresolved export-compliance and governance investigations lead to another downgrade, though no violation has yet been established.

<details><summary>References</summary>
<ul>
<li><a href="https://www.investing.com/news/stock-market-news/sp-downgrades-nvidia-by-one-notch-amid-governance-concerns-export-scrutiny-5100827">S &amp; P downgrades Nvidia by one notch amid governance concerns...</a></li>

</ul>
</details>

**Tags**: `#英伟达`, `#信用评级`, `#公司治理`, `#出口管制`, `#监管调查`

---