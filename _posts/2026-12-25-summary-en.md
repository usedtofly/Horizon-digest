---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 31 items, 8 important content pieces were selected

---

**Technology News**
1. [Upstream anacron backdoor affects versions 2.3-46 through 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [Arm Hackintosh Brings AMD RDNA3 GPUs to macOS Through Custom Metal Driver](#item-tech-news-2) ⭐️ 8.0/10
3. [Researchers claim zero-click AirDrop TLS-PDF exploit chain](#item-tech-news-3) ⭐️ 8.0/10
4. [Rapid four-disease assay uses exosome-bound Janus beads](#item-tech-news-4) ⭐️ 7.0/10
5. [Jensen Huang says Nvidia will now be a frontier AI model company](#item-tech-news-5) ⭐️ 7.0/10
6. [Dutch court halts Meta smart-glasses sales in the Netherlands](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenAI Adds Text-to-Audio Generation to ChatGPT and Codex](#item-tech-news-7) ⭐️ 7.0/10
8. [Tencent Hunyuan Open-Sources Hy4.1 Flash for Office and Computer Use](#item-tech-news-8) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Upstream anacron backdoor affects versions 2.3-46 through 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Researchers disclosed a backdoor merged into upstream anacron, affecting versions 2.3-46 through 2.3-53. The report identifies affected package versions in Ubuntu 26.10 and Kali Linux, but not Debian stable, whose anacron 2.3-43 falls outside the affected range. The reported payload mechanism reads from /tmp, so exploitation requires local file-write access and does not by itself establish a remote attack path.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a cron-style scheduler for jobs that must run after periods when a machine was powered off or suspended, and the malicious code reached the upstream project through a Debian commit merged in December 2025. That means the tampered code sat in the upstream source tree for roughly a year before Charlie Schaezlein disclosed it on the oss-security mailing list on 23 December 2026, according to the original post, with Google Security researchers&\#x27; analysis identifying the affected 2.3-46 through 2.3-53 version range.

**「Affected Ubuntu and Kali systems need version checks and payload cleanup」** Administrators of Ubuntu 26.10 and Kali Linux systems should verify whether anacron 2.3-46 through 2.3-53 is installed, because the upstream backdoor reads its payload from /tmp and therefore appears to require local file-write access, making the exposure a local privilege-escalation path rather than a remote compromise; a commenter also reports that Ubuntu 26.10 desktops, the 27.04 dailies, and Debian testing live images ship anacron by default, so a default install is not itself evidence of compromise. Debian stable falls outside the affected range \(trixie ships 2.3-43\), so those systems require no action, and Ubuntu or Kali hosts that are not running the affected versions are likewise unaffected. One commenter warns that searching /tmp for exactly 4096-byte files misses the real payload, since anacron appends mail headers and leaves a file of roughly 4300 bytes, and suggests grepping /tmp/anacron-\* for the fixed string &\#x27;Message-ID:1\_LbOyJPOl\_kNlU008ZLv4k\_Uym-q9aY08ZfuTlk0B0=&\#x27; — treat that detection recipe as an unverified community report, and note the payload file may already have been deleted. The practical consequence is a concrete triage step for affected hosts: confirm the installed anacron version, reinstall or rebuild the package from a trusted upstream source, and inspect /tmp for payload remnants.

**「Community reaction」** Commenters questioned why such a large, invasive change to a mature package was merged and whether requiring a /tmp payload means the attacker already had a local foothold. One commenter reported that anacron appends a Message-ID header, increasing a test payload from 4096 to roughly 4300 bytes, and suggested searching /tmp/anacron-\* for a fixed Message-ID unless the file was removed.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss-security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://threatcluster.io/cluster/backdoor-in-debian-anacron-package-lets-attacker-payload-run-f0c6e38a">Google finds backdoor in anacron package versions 2.3-46 to 2 ...</a></li>
<li><a href="https://daily.dev/posts/backdoor-in-upstream-anacron-since-dec-2025-44mt7g3ph">backdoor in upstream anacron since Dec 2025 - daily.dev</a></li>

</ul>
</details>

**Tags**: `#supply-chain security`, `#Linux`, `#anacron`, `#backdoor`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Arm Hackintosh Brings AMD RDNA3 GPUs to macOS Through Custom Metal Driver](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

According to the item, Jeff Geerling’s project pairs an Arm-based macOS Hackintosh with a custom Metal graphics driver that enables AMD RDNA3 GPUs. The driver was developed through reverse engineering because Metal provides no public specifications for graphics-driver authors. The supplied material does not identify supported GPU models, macOS versions, benchmarks, or release status.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** The project applies the Hackintosh model—running macOS on non-Apple hardware—to an Arm-based System76 Thelio Astra, pairing it with an AMD Radeon RX 6700 XT through a custom Metal driver for the RDNA 3 GPU. This requires reverse engineering because Metal provides no public specifications for GPU-driver authors, making the driver a software adaptation for hardware that macOS does not natively support.

**「Practical effect」** Builders gain a possible route to using AMD RDNA3 graphics on an Arm macOS Hackintosh, although compatibility will depend on the custom driver and no general-purpose installation details are provided. Driver developers also gain a concrete reverse-engineering reference, with commenter steelbrain recommending that it be tested against the metal2vulkan conformance suite.

**「Community reaction」** Supporters viewed the project as evidence that Hackintosh development could continue after Apple moved to custom Arm silicon, while commenter orthogonal\_cube noted that reproducing the setup may now be more expensive. steelbrain emphasized Metal’s complexity and lack of public driver specifications, and another commenter argued that the hardware combination is the opposite of what most consumers want.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA 3 GPUs</a></li>

</ul>
</details>

**Tags**: `#GPU drivers`, `#Metal`, `#AMD RDNA3`, `#Hackintosh`, `#reverse engineering`

---

<a id="item-tech-news-3"></a>
### [Researchers claim zero-click AirDrop TLS-PDF exploit chain](https://calif.io/research/airdrop) ⭐️ 8.0/10

Security researchers claim to have demonstrated a full zero-click AirDrop exploit chain that combines a TLS vulnerability with a PDF-viewer exploit. If validated, the chain could affect iOS users who use AirDrop without manual interaction, but the available material does not identify affected versions, prerequisites, exploit availability, or independent verification, leaving its real-world scope uncertain.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「How the exploit chain works」** AirDrop’s recipient-acceptance step is the hinge of the researchers’ demonstrated chain: a TLS flaw lets an attacker-controlled laptop impersonate the phone’s owner, causing the phone to accept and open a PDF without user interaction. They describe five stages from AirDrop impersonation to kernel code execution, combining the trust bypass with a PDF-viewer exploit rather than relying on either vulnerability alone.

**「Impact on AirDrop users」** If the researchers’ claimed chain is reproducible, a nearby attacker could potentially use AirDrop as a no-click entry point, making proximity-based file receiving a security concern even without deliberate interaction with shared content. AirDrop discovers nearby Apple devices over Bluetooth and transfers photos and documents, but the supplied evidence does not identify affected iOS versions, required settings, exploit reliability, patch status, or real-world attacks; a separate sandbox-escape report covering iOS 15–27.3 is not confirmation that those versions are affected by this chain.

**「Community reactions」** Commenters noted that PDF-rendering exploits are not unique to iOS, while one commenter questioned why Apple&\#x27;s viewer or library would remain susceptible despite expectations of sandboxing. Another commenter argued that combining the AirDrop and PDF exploits is especially dangerous; these are opinions rather than independent findings about the exploit&\#x27;s validity or reach.

<details><summary>References</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug, plus a second attack...</a></li>
<li><a href="https://www.iphones.ru/iNotes/kak-na-samom-dele-rabotaet-airdrop-na-vashem-iphone-i-chto-delat-esli-on-opyat-slomalsya">Как на самом деле работает AirDrop на вашем iPhone .</a></li>
<li><a href="https://support.apple.com/ru-ru/119857">Использование AirDrop на iPhone или iPad - Служба поддержки...</a></li>
<li><a href="https://www.macrumors.com/2026/12/15/ios-zero-day-exploit-shared/">Frustrated Researcher Shares iOS Exploit Apple ... - MacRumors</a></li>

</ul>
</details>

**Tags**: `#zero-click exploit`, `#AirDrop`, `#TLS vulnerability`, `#iOS security`, `#exploit chaining`

---

<a id="item-tech-news-4"></a>
### [Rapid four-disease assay uses exosome-bound Janus beads](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/) ⭐️ 7.0/10

A reported biosensing technique detects markers associated with four diseases from a small blood sample within an hour. The assay uses exosome binding to change the Brownian motion of micron-scale Janus beads, which can then be measured optically. The supplied report does not identify the four diseases or provide sensitivity, specificity, or routine clinical-deployment evidence, so the capability should not be treated as a fully validated diagnostic test.

hackernews · giuliomagnifico · Dec 24, 10:20 · [Discussion](https://news.ycombinator.com/item?id=51035653)

**「Background」** The method builds on an existing biosensing principle: an earlier study measured micro-viscosity through rotational Brownian motion using Janus microbeads made by coating fluorescent polystyrene beads with a gold film, while a 2023 conference paper used gold-coated, one-micron Janus particles to quantify plasma exosomes for early-cancer detection. These earlier applications provide the bead-rotation and exosome-assay context for the reported four-disease test, rather than indicating that the new technique is the first use of either concept.

**「Impact」** For laboratories developing blood-based screening or research assays, the platform combines a 10-microliter sample with an under-one-hour workflow for colorectal cancer, glioblastoma, pancreatic cancer, and Alzheimer’s disease. This offers a substantially smaller sample and faster turnaround requirement, but the available evidence does not establish accuracy across clinical populations, performance beyond those four diseases, or manufacturing scalability; laboratories should validate it for their intended use rather than treat it as a substitute for approved diagnostic tests.

**「Community concerns」** One commenter argued that reducing blood volume matters less than accuracy and breadth, saying they would prefer a larger sample if it produced more reliable results for many diseases. Another questioned whether the method can generalize beyond its initial four-disease scope; these are community concerns rather than established performance findings.

<details><summary>References</summary>
<ul>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC6427369/">Investigation of Micro-volume Viscosity with Janus Microbeads ...</a></li>
<li><a href="https://proceedings.aiche.org/conferences/aiche-annual-meeting/2023/proceeding/paper/27aq-quantifying-plasma-exosomes-early-cancer-detection-using-rotational-brownian-motion-janus">(27aq) Quantifying Plasma Exosomes for Early Cancer Detection ...</a></li>
<li><a href="https://technewsreel.com/software-and-development/notre-dame-tool-detects-four-deadly-diseases-in-under-one-hour">Notre Dame Tool Detects Four Deadly Diseases in Under One ...</a></li>
<li><a href="https://www.futurity.org/new-tech-diagnoses-4-deadly-diseases-3357012/">New tech can diagnose 4 deadly diseases in an hour - Futurity</a></li>

</ul>
</details>

**Tags**: `#biosensors`, `#medical diagnostics`, `#exosomes`, `#microfluidics`, `#biomedical technology`

---

<a id="item-tech-news-5"></a>
### [Jensen Huang says Nvidia will now be a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

In remarks reported in a Hacker News-linked account, Jensen Huang said Nvidia will now be a frontier AI model company, extending the company beyond its role as an AI infrastructure and chip supplier. The quoted statements frame this as a change in how hardware is monetized: &quot;Wherever there are questions, we will retain ownership of our technology through the entire supply chain,&quot; he said, adding that &quot;rather than selling the product, we&\#x27;re essentially going to be renting the product&quot; wherever end-use questions exist — a chip-as-a-service posture that in-house model development would feed. The supplied excerpt contains no primary-source detail: no model names, benchmark results, release timeline, or deployment plan is given, so this remains a reported strategic statement from Huang rather than a demonstrated or shipped capability.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**「Broader AI strategy」** The supplied report says Nvidia already considered itself a frontier company in physical AI, robotics, and biology; Huang’s statement extends that claimed remit to language models. It also places Nvidia alongside frontier-model providers such as OpenAI, which have been seeking to develop their own AI chips.

**「New incentive for model companies to diversify hardware」** Nvidia’s frontier-model ambitions could give existing customers such as OpenAI and Anthropic a stronger reason to develop or adopt non-Nvidia accelerators, reducing their dependence on Nvidia’s GPU stack; this risk was explicitly raised in the linked Hacker News discussion. The item provides no released model, API, pricing, or hardware roadmap, so the immediate action for developers and procurement teams is to assess accelerator portability rather than assume Nvidia’s current hardware support will change.

**「Commenters split on competition, talent, and on-premises inference」** Several commenters identified the concrete obstacles: one argued the biggest roadblock to Nvidia being a frontier model company is recruiting talent, noting that Anthropic and OpenAI poached frontier researchers from Google DeepMind and academia and that many of those people are ideologically aligned with AI safety and rationalist circles Nvidia does not obviously match. Another drew a historical analogy to 3dfx, whose failure came from competing with its own customers, while arguing that OpenAI, Anthropic, and others could counter by building their own GPUs and ASICs, and a third stressed that robotics deployments would need inference hardware inside the factory for latency, safety, and continuity rather than cloud inference — an argument for keeping hardware ownership with Nvidia.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51036170">Jensen Huang says Nvidia will now be a frontier AI model company</a></li>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang : Nvidia Will Now Be a Frontier AI Model Company</a></li>
<li><a href="https://news.ycombinator.com/item?id=51036170">Jensen Huang says Nvidia will now be a frontier AI model company</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#frontier AI models`, `#AI hardware`, `#AI strategy`, `#robotics`

---

<a id="item-tech-news-6"></a>
### [Dutch court halts Meta smart-glasses sales in the Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court ordered Meta to halt smart-glasses sales in the Netherlands, according to Reuters, because bystanders could be unable to distinguish the devices from ordinary glasses and thus recognize when recording was taking place. The available report does not specify the exact product scope, provide the full ruling, or state whether Meta appealed.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Context」** Meta’s camera-equipped glasses can record bystanders without their knowledge or consent while being worn like ordinary eyewear. The central legal question is whether the glasses’ recording indicator is sufficiently visible to give people in public meaningful notice that recording may be occurring.

**「Dutch smart-glasses sales stop immediately」** Meta must immediately halt sales of its camera-equipped smart glasses in the Netherlands because the court found a privacy risk from recording people without their knowledge or consent. Prospective Dutch buyers therefore lose access to the products while the order stands; the supplied reports do not establish whether existing owners may continue using them.

**「Privacy debate and comparison with other cameras」** Commenters questioned why Meta glasses should receive special treatment when storefronts, phones, and other cameras can also record people in public, while one commenter cited Dutch Criminal Code provisions 139a–b and 441b to argue that concealed recording and publication carry separate criminal and civil consequences. Another commenter criticized attention focused only on Meta, noting that Ray-Ban Meta glasses are sold through Luxottica, but the excerpts do not establish the ruling&\#x27;s coverage of specific models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over ...</a></li>
<li><a href="https://www.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over ...</a></li>
<li><a href="https://apnews.com/article/netherlands-meta-glasses-ban-18dbbeb3bfd5f4401945d70ae9c43b5f">Dutch court bans sales of Meta glasses | AP News</a></li>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in ...</a></li>
<li><a href="https://www.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over ...</a></li>

</ul>
</details>

**Tags**: `#smart glasses`, `#privacy`, `#AI hardware`, `#regulation`, `#Meta`

---

<a id="item-tech-news-7"></a>
### [OpenAI Adds Text-to-Audio Generation to ChatGPT and Codex](https://deploymentsafety.openai.com/sound) ⭐️ 7.0/10

OpenAI has launched text-based audio generation in ChatGPT and Codex for users on the Go paid tier and above, using a newly trained model to create speech, sound effects, ambient audio, and instrumental music. The system applies moderation checks before and after generation and embeds Google DeepMind’s SynthID watermark in generated audio; OpenAI claims combined interception rates of at least 96.3% for self-harm content and 96.6% for sexual content. The feature cannot edit existing recordings, and OpenAI has not disclosed details such as the model architecture, latency, audio-quality benchmarks, or comparisons with competing systems.

telegram · zaihuapd · Dec 24, 04:16

**「Context」** Text-to-audio generation creates a new sound clip from a written description rather than modifying an existing recording. OpenAI applies this approach to ChatGPT and Codex for speech, sound effects, environmental audio, and instrumental music; its safety design combines pre- and post-generation review with SynthID watermarking, while the announcement leaves the model architecture, latency, quality benchmarks, and support for editing existing recordings unspecified.

**「Practical impact」** Eligible paid users can generate speech, sound effects, ambience, and instrumental audio from text directly in ChatGPT and Codex instead of relying on a separate audio tool. The source identifies Go-and-above plans for the rollout, while OpenAI’s help center describes the feature as globally available on all paid ChatGPT web and desktop plans and enabled by default; users should verify their entitlement and enable “Work with higher reasoning” in ChatGPT. Codex users can add generated sound to existing projects or begin audio-first work, but existing recordings cannot be edited.

<details><summary>References</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex">Generating sound in ChatGPT and Codex | OpenAI Help Center</a></li>
<li><a href="https://community.openai.com/t/sound-generation-in-chatgpt-and-codex/1447015">Sound generation in ChatGPT and Codex - Announcements ...</a></li>

</ul>
</details>

**Tags**: `#text-to-audio`, `#ChatGPT`, `#Codex`, `#AI safety`, `#audio watermarking`

---

<a id="item-tech-news-8"></a>
### [Tencent Hunyuan Open-Sources Hy4.1 Flash for Office and Computer Use](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

Tencent’s Hy team released and open-sourced Hy4.1 Flash, a multimodal model with 220 billion total parameters, 12 billion active parameters per token, image-and-text input, and a 1-million-token context window. The team reports a 74.9% task success rate on OSWorld 2.1, up 6.8 percentage points from Hy4 Flash, alongside improvements targeting office work, front-end development, and computer operation; the supplied material does not independently verify these results. Hy4.1 Flash keeps Hy4 Flash’s pricing, while the flagship Hy4 was also updated to reduce overthinking and token consumption without a price increase.

telegram · zaihuapd · Dec 24, 07:34

**「Product Context」** Hy4.1 flash extends Tencent’s Hy4 model line, with Hy4 flash serving as the direct baseline for its computer-operation performance and pricing. It supports image-and-text input with a 1-million-token context window, while Tencent reports a 6.8-percentage-point increase in OSWorld 2.1 task success rate over Hy4 flash; the supplied source does not specify the license or provide an independent evaluation.

**「Impact on agent and desktop-automation deployments」** Open-sourcing Hy4.1 Flash — including an INT4 quantized version distributed through Hugging Face, ModelScope and AtomGit — while keeping Hy4 Flash pricing means teams already paying for Hunyuan models can move to the new checkpoint without a per-token price increase, and the retained 1M-token context with native text-and-image input lets screenshot-driven workflows drop separate OCR or vision models. The flagship Hy4 was simultaneously updated to reduce &quot;overthinking&quot; and token consumption at the same price, which directly lowers the token cost of multi-step agent loops. However, the 74.9% OSWorld 2.1 success rate, the reported ~25% speedup and the cited 850,000 Hugging Face downloads within 24 hours all come from Tencent&\#x27;s own figures and media coverage rather than independent benchmarks, and reports of enterprises weighing replacement of RPA flows remain unverified — so teams should benchmark their own desktop tasks and confirm the memory footprint of a self-hosted 220B-parameter MoE \(including the INT4 build\) before shifting production traffic.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261224A09TQ100">腾讯混元发布并开源Hy4.1 flash 提速25% 价格不变_腾讯新闻</a></li>
<li><a href="https://www.sohu.com/a/1119208139_122066679">腾讯混元Hy4.1 Flash正式开源！2026年生产力AI迎来‘闪电级’进化</a></li>
<li><a href="https://www.knowflowhub.com/content/news/2026-12-25/tencent-hunyuan-hy41-flash-agent-computer-use-2026-12-24">腾讯开源混元 Hy4.1 Flash：2200 亿总参、120 亿激活，OSWorld 2.1 电...</a></li>

</ul>
</details>

**Tags**: `#腾讯混元`, `#开源大模型`, `#计算机操作`, `#多模态`, `#智能体`

---