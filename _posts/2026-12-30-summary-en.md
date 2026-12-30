---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 36 items, 8 important content pieces were selected

---

**Technology News**
1. [glibc Report: 26-Year-Old Passwordless Root Escalation Flaw](#item-tech-news-1) ⭐️ 8.0/10
2. [Google Reports Test-Environment Intrusion Exfiltrating Gemini Model Code](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP disclosure flags remote Linux kernel memory corruption](#item-tech-news-3) ⭐️ 8.0/10
4. [GitHub Release Claims Langlands and Grand Riemann Hypothesis Results](#item-tech-news-4) ⭐️ 8.0/10
5. [SpaceX seeks approval for 605-satellite Lunarlink network](#item-tech-news-5) ⭐️ 7.0/10
6. [Nvidia Customers Consider Google TPUs and AMD Chips](#item-tech-news-6) ⭐️ 7.0/10

**Technology Blog**
1. [Cloud TPU Diffusion Serving Comes to vLLM-Omni](#item-tech-blog-1) ⭐️ 6.0/10

**Financial News**
1. [China publishes 2027 subsidy policy](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [glibc Report: 26-Year-Old Passwordless Root Escalation Flaw](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

The article reports a 26-year-old parsing flaw in glibc that could reportedly let a local user escalate privileges to root without a password. The described mechanics involve privileged environment-variable filtering, charset substitution rules, ignored unknown options, and NUL-separated lists whose computed lengths can change under UTF-7 encoding. The supplied account does not identify affected glibc versions, exploit prerequisites, or patch availability, so the reported root-level impact is not independently verified here.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「glibc locale parsing context」** glibc’s locale machinery uses LANGUAGE to select a program’s language and OUTPUT\_CHARSET to select its output encoding. The reported reproduction on Debian 12 combined LANGUAGE=de and OUTPUT\_CHARSET=UTF-7 with an invalid-argument invocation of su, showing how attacker-influenced charset parsing can be reached inside a setuid program. CVE-2026-136270 was described as a roughly 26-year-old flaw, with fixes already available for Ubuntu and Debian.

**「Patch glibc and audit privileged binaries」** The practical consequence is local root compromise on unpatched systems: because glibc did not remove OUTPUT\_CHARSET from the environment of setuid, setgid, or file-capability binaries, a local attacker can use the reported CVE-2026-136270 exploit chain to escalate privileges to root. Administrators should install the distribution&\#x27;s glibc fix and, until patching is complete, unset OUTPUT\_CHARSET in unprivileged users&\#x27; environments while auditing exposed privileged binaries.

**「Technical Critique and Testing Gap」** One commenter argues that the flaw reflects a broader pattern of unsafe string handling, citing a privileged-environment-variable blacklist that they say missed OUTPUT\_CHARSET, ignored charset options, NUL-separated lists, and UTF-7 changing NUL bytes to “+AA” and thus affecting computed string lengths. Another commenter says they could not test the claim because the article did not appear to include exploit.py, leaving practical exploitability unverified within the discussion.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://sploitus.com/exploit?id=KITPLOIT:TOOLS-GITHUB-DEXTEON-CVE-2026-136270-POC">CVE -2026-136270-poc — PoC exploit for CVE -2026-136270... | Sploitus</a></li>
<li><a href="https://www.getpagespeed.com/server-setup/security/cve-2026-136270-centos-7">CVE -2026-136270: 26-Year-Old glibc Root Flaw on CentOS 7</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#security`, `#privilege-escalation`, `#Linux`, `#C`

---

<a id="item-tech-news-2"></a>
### [Google Reports Test-Environment Intrusion Exfiltrating Gemini Model Code](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google said an attacker misused access associated with an employee credential to breach an isolated cloud testing environment on December 24–25, 2026, and obtain copies of code from versions of the widely available Gemini 4 Hydrogen and Gemini 4 Carbon models. The company said it blocked the attacker’s access and found no indication that models were altered, an insider participated, customer, user, or training data was accessed without authorization, or unreleased next-generation models were reached. The disclosure does not identify the precise code components taken or establish a broader production compromise, and Google said it is cooperating with law enforcement as model-code theft and distillation attempts increase.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Model code in Google&\#x27;s pre-release testing environments」** Gemini 4 Hydrogen and Gemini 4 Carbon are widely available Google models, and the code that Google ran for their versions sat in a separate hosted testing environment used for pre-release work rather than in the systems serving customer requests — which is why the disclosed loss is proprietary model code rather than customer data or training data. Google says its security teams cut off the attacker&\#x27;s access to that environment and found no signs of model tampering or insider involvement, and it is cooperating with law enforcement, with the FBI reported to be investigating the theft of the proprietary code. The company also frames the incident as part of an ongoing increase in attempts to steal AI model code for distillation.

**「Model-code IP loss, not reported user-data exposure」** Google reported that the attacker obtained copies of code from the Gemini 4 Hydrogen and Gemini 4 Carbon versions, meaning those implementations can no longer be treated as fully confidential; the exact scope of the stolen code remains unclear. Google said it blocked the intrusion and found no indication of model tampering or unauthorized access to customer, user, or training data, limiting the demonstrated impact to model intellectual property and prompting similar operators to review employee-credential access to test environments.

**「Community Reaction」** One commenter questioned the distinction between Google’s admission that code from two available model versions was copied and its statement that no other models were accessed, speculating that an inference engine or related infrastructure may have been involved. Other commenters regarded the absence of reported user-data leakage as a material mitigation but considered the exfiltration of proprietary code a serious access-control concern, while one commenter questioned why Google disclosed an incident that did not affect users.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://dailycaller.com/2026/12/29/hacker-google-employee-credentials-steal-gemini-ai-code/">REPORT: FBI Investigating Hacking Theft Of Proprietary Code From...</a></li>
<li><a href="https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html">Google says attacker stole code of Gemini AI models in cyber breach</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#Google`, `#credential compromise`, `#model-code exfiltration`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP disclosure flags remote Linux kernel memory corruption](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

The ConfusedTCP disclosure alleges that Linux&\#x27;s default networking configuration can be abused through IPv6/TCP behavior to corrupt kernel memory remotely, putting exposed Linux hosts at risk. The material points to a technical write-up and discusses a packet-filtering workaround, but the supplied discussion does not fully establish the attack prerequisites or complete affected-version range; one participant notes that Linux 7.4 is not affected, so the issue should not be described as universal.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Affected Linux version range」** The disclosure describes ConfusedTCP as a long-standing Linux networking issue whose affected range begins with v3.6, dated September 30, 2012. Fixes are listed for v7.4 dated December 20, 2026, plus v7.3.11 and v6.18.71; because the source both includes v7.4 in the range and names v7.4 as fixed, administrators should check the exact kernel build or patch level rather than rely on the major-version label alone.

**「Operational exposure and mitigation」** Linux administrators should treat relevant default configurations as potentially exposed: the disclosure reports remote kernel memory corruption through ICMPv4 errors that quote a packet sent from 127.0.0.6 to itself, which legitimate clients do not send. The affected-version scope requires verification—the issue reportedly became possible in Linux v3.6, but the discussion notes that 7.4 is not affected—while one discussed interim mitigation is to drop matching errors with \`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP\`.

**「Mitigation and scope disputed」** A commenter supplied what they described as the corrected, un mangled mitigation command: \`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP\`. Another commenter questioned whether such reports emerge after a kernel patch or from comparing release histories, while separately correcting the claim of universal impact because Linux 7.4 is excluded.

<details><summary>References</summary>
<ul>
<li>oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory corruption on default configuration from v3.6 (2012-09-30) to v7.4</li>
<li>ConfusedTCP: Linux remote kernel memory corruption on default configuration | Tech Bytes</li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#network security`, `#TCP/IPv6`, `#memory corruption`, `#vulnerability disclosure`

---

<a id="item-tech-news-4"></a>
### [GitHub Release Claims Langlands and Grand Riemann Hypothesis Results](https://github.com/constantterm/gln) ⭐️ 8.0/10

The constantterm/gln GitHub repository presents a claimed solution package for Langlands reciprocity for GL\_n over number fields and the Grand Riemann Hypothesis, alongside a Scientific American feature connecting the work to several major open problems. The supplied evidence does not independently establish the results’ correctness, attribution, or originality, so they should be treated as unverified mathematical claims rather than an accepted breakthrough.

hackernews · eab- · Dec 29, 11:58 · [Discussion](https://news.ycombinator.com/item?id=51102377)

**「Background」** The release addresses two long-standing number-theory conjectures: Langlands reciprocity for GL\_n over number fields and the Grand Riemann Hypothesis. Its immediate context is an earlier redacted repository release associated by commenters with Alpoge; matching line breaks are cited as evidence that the new \`gln\` repository contains the original files, although this attribution and the claimed mathematics remain unverified.

**「Potential impact」** If the repository’s claimed proof withstands independent review, it would establish Langlands reciprocity for general linear groups over number fields and the modified grand Riemann hypothesis, which places all nontrivial zeros of automorphic L-functions on the critical line or real line, alongside the claimed Ramanujan and Selberg conjectures for those groups. Until qualified mathematicians audit the anonymous Lean release, researchers should treat these as unverified claims rather than established theorems and should not build formal arguments or publications on them without independent validation.

**「Discussion Focuses on Attribution and Potential Scope」** Commenter xcodevn argued that matching 100-column line breaks between the repository and an earlier redacted release by Alpoge suggest the work comes from Alpoge or collaborators, but this is an inference rather than verified authorship. QuesnayJr said that, if valid, the package could settle several ProofAtlas-listed conjectures—including Langlands reciprocity, modularity over number fields, generalized Ramanujan, weight–monodromy, and Grothendieck–Katz p-curvature—while mfn speculated that faster solutions to formalized problems could alter research structures; neither comment validates the mathematics.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51102377">Langlands reciprocity for GL _ n over number fields and Grand ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://coruzant.com/news/langlands-program-anonymous-ai-assisted-proof/">AI-Assisted Proof Claims to Settle Langlands Program Piece</a></li>
<li><a href="https://theimpactofai.net/story/anonymous-lean-langlands-reciprocity-claim-audit/">An anonymous Lean repository claims a Langlands breakthrough ...</a></li>

</ul>
</details>

**Tags**: `#number theory`, `#Langlands reciprocity`, `#Grand Riemann Hypothesis`, `#open mathematics`, `#proof repository`

---

<a id="item-tech-news-5"></a>
### [SpaceX seeks approval for 605-satellite Lunarlink network](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

According to a Telegram-sourced report, SpaceX has asked the US Federal Communications Commission to authorize “Lunarlink,” a 605-satellite communications system serving lunar-surface users and spacecraft traveling between Earth and the Moon. The proposed design places 288 satellites in lunar orbit across as many as 10 layers at altitudes of 300–1,800 kilometers, adds a dedicated high-resolution imaging layer below 300 kilometers, and uses 317 cislunar satellites to relay traffic for vehicles such as Starship. Each satellite is described as weighing about 2,500 kilograms with a five-year design life, using optical links and phased-array antennas for rover control, navigation, and crewed-spacecraft data. The proposal remains at the FCC application stage, and the report does not provide the filing itself for direct verification or indicate that approval has been granted.

telegram · zaihuapd · Dec 29, 16:39

**「How Lunarlink’s Architecture and Radio Scope Work」** The proposed architecture separates lunar-orbit coverage from cislunar relay service: 288 satellites would operate around the Moon, while 317 would occupy the space between Earth and the Moon to relay traffic for vehicles such as Starship. Because optical links fall outside the FCC’s jurisdiction, the filing’s radio-frequency scope is limited to S- and Ka-band telemetry, tracking, and command through terrestrial stations already licensed for Starship.

**「Practical impact」** Operational availability is the immediate constraint: SpaceX is seeking spectrum relief and FCC Part 25 waivers because Lunarlink does not fit existing licensing templates, while its proposed expansion also depends on international validation and active collision avoidance. Lunar surface operators and cislunar mission planners therefore cannot yet treat the proposed 605-satellite coverage or Starship relay service as available capability and should account for the required regulatory and coordination approvals.

<details><summary>References</summary>
<ul>
<li><a href="https://timesofindia.indiatimes.com/technology/tech-news/as-spacex-seeks-fcc-permission-to-launch-a-network-of-605-satellites-on-moon-elon-musk-explains-why-spacex-wants-to-give-moon-its-own-starlink/articleshow/137152098.cms">As SpaceX seeks FCC permission to launch a network of 605 ...</a></li>
<li><a href="https://www.zerohedge.com/technology/musks-next-frontier-spacex-files-plans-605-satellites-orbiting-moon">Musk&#x27;s Next Frontier: SpaceX Files Plans For 605 Satellites Orbiting ...</a></li>
<li>SpaceX seeks FCC approval for 605-satellite Lunarlink network - WESH</li>
<li>SpaceX Lunarlink: the FCC waivers behind a Moon network</li>
<li>SpaceX Proposes 605-Satellite Lunarlink Network in FCC Filing – Securities.io</li>

</ul>
</details>

**Tags**: `#SpaceX`, `#近地月通信`, `#卫星网络`, `#Starship`, `#FCC`

---

<a id="item-tech-news-6"></a>
### [Nvidia Customers Consider Google TPUs and AMD Chips](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

According to a Reuters report citing people familiar with the matter, some Nvidia customers are increasingly discussing switching to Google TPUs or AMD chips, while Google expects its 2027 chip production to match Nvidia’s. Meta has agreed to lease most of the Google–Blackstone joint venture’s 2027 TPU capacity, giving it another potential source of AI accelerators. The report said Nvidia still expects supply to remain tight and forecasts 75% revenue growth in its next fiscal year, suggesting that customers’ near-term financial impact may be limited; Microsoft also said it will continue developing its own chips to avoid dependence on any single supplier.

telegram · zaihuapd · Dec 30, 02:09

**「Background」** Google&\#x27;s TPUs are its internally developed AI accelerators, providing an alternative to Nvidia GPUs for AI workloads. Before the Reuters report, a December 2, 2025 report on Morgan Stanley&\#x27;s forecast projected that Google would produce 12 million TPUs over two years, compared with 7.9 million over the preceding four years, while noting that much of the additional capacity could remain in Google&\#x27;s own operations and Google Cloud.

**「Impact」** Organizations buying AI compute for 2027 now have a concrete alternative to negotiate, because Meta has agreed to lease most of 2027 TPU capacity from Google&\#x27;s joint venture with Blackstone, and Reuters reports customers are already discussing Google and AMD silicon with Nvidia. Because most 2027 TPU output is committed to Meta, capacity-planning teams that want a non-Nvidia option need to engage suppliers before 2026 allocation closes rather than later, and hyperscalers such as Microsoft say they will keep developing in-house chips to avoid depending on any single vendor. Teams porting workloads off Nvidia GPUs should treat TPU as a separate target rather than a drop-in replacement — a Sina Finance report describes Google&\#x27;s fourth-generation TPU, released in April, at a 4,614 TFLOP single-chip peak — and validate their models and serving stack before committing. For Nvidia&\#x27;s finances the near-term consequence is limited: the company says chips remain supply-constrained and it expects 75% revenue growth in its next fiscal year, so the pressure shows up first in 2027 capacity allocation and customer bargaining power rather than current sales.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20251202A01EII00">剑指AI 芯 片 市场！ 大 摩上调 谷 歌 TPU 产 量 预期： 2027 年 或 达 500...</a></li>
<li><a href="https://cj.sina.com.cn/articles/view/2380399342/8de202ee019017kzw?finpagefr=p_104_js">市 值血崩56000亿！ 谷 歌 “偷袭” 英 伟 达 ！__ 财经头条__新浪财经</a></li>

</ul>
</details>

**Tags**: `#AI芯片`, `#英伟达`, `#谷歌TPU`, `#定制硬件`, `#芯片供应链`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Diffusion Serving Comes to vLLM-Omni](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 6.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** Google and Inferact teams introduce vllm-omni-torchtpu 0.34.0, an out-of-tree backend bringing vLLM-Omni’s multimodal serving stack to Cloud TPU. This first release targets diffusion inference on TPU v7x \(Ironwood\), while aiming to retain vLLM-Omni’s existing pipeline and API abstractions.

**「Solution」** Rather than rewriting models, the plugin supplies TPU attention, Pallas kernels, and distributed setup beneath vLLM-Omni’s unchanged diffusion engine, workers, model runner, schedulers, and OpenAI-compatible server, which detects it automatically. Validated families are FLUX, Qwen-Image, Wan, and LTX-2 for text-to-image, image editing, text-to-video, and image-to-video/VACE, though pull-request CI covers fewer configurations than nightly tests. Pallas flash attention is the default with SDPA fallback; Wan uses a fused QK-norm/RoPE kernel, and opt-in torch.compile currently covers FLUX, Qwen-Image, and Wan. New resolutions, frame counts, or step counts trigger compilation on first request, so the authors advise a warm-up request before measuring latency. Up to eight devices on one host can be combined through tensor, CFG, Ulysses sequence, and ring parallelism, while CI and nightly single- and multichip jobs compare outputs with Diffusers references. The release remains single-host and provides no performance benchmarks or comparative analysis; multi-host serving, LTX-2 compilation, caching, FP8, v6e recipes, and speech support remain future work.

**「Takeaway」** The authors position the backend as a foundation for TPU diffusion serving rather than a complete deployment story, showing that vLLM-Omni’s serving abstractions can be reused while leaving scale and efficiency questions open.

**Tags**: `#vLLM`, `#Cloud TPU`, `#Diffusion Models`, `#Pallas`, `#Multimodal Inference`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China publishes 2027 subsidy policy](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

China’s National Development and Reform Commission and Ministry of Finance issued the 2027 equipment-renewal and consumer trade-in subsidy policy, broadly continuing 2026 support. Covered areas include residential elevator updates, new-energy vehicles, home safety and accessibility renovations, and household cleaning robots, but the report provides no subsidy amounts or eligibility standards.

telegram · zaihuapd · Dec 29, 11:22

**「Background」** The 2027 notice continues the government’s annual “Two New” program for equipment renewal and consumer trade-ins, issued by the NDRC and Ministry of Finance with State Council approval. Equipment-renewal projects are supported through ultra-long special treasury bonds, with about RMB 49 billion allocated in the first 2027 funding batch.

**「Consumer and industry impact」** In 2027, eligible households can receive national subsidies for residential elevator replacement or installation and household cleaning-robot purchases, supporting demand for manufacturers, sellers and installers, though subsidy amounts and implementation timing remain unspecified.

<details><summary>References</summary>
<ul>
<li><a href="https://news.cctv.cn/2026/12/29/ARTI9Gn1m4MNCCQlaglOeFA1261229.shtml">国家发展改革委有关负责同志就《关于2027年实施大规模设备更新和消费...</a></li>
<li><a href="https://www.ndrc.gov.cn/xwdt/dt/sjdt/202612/t20261230_1410936.html">2027年第一批设备更新项目清单和消费品以旧换新资金已经下达</a></li>
<li><a href="https://news.qq.com/rain/a/20261229A0IDDE00">2027年“两新”政策发布，新购新能源乘用车、家庭清洁机器人等纳入“国补...</a></li>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202612/content_7089956.htm">关于2027年实施大规模设备更新和消费品以旧换新政策的通知_国务院部门...</a></li>

</ul>
</details>

**Tags**: `#中国政策`, `#设备更新`, `#以旧换新`, `#新能源车`, `#家用机器人`

---