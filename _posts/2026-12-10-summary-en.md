---
layout: default
title: "Horizon Summary: 2026-12-10 (EN)"
date: 2026-12-10
lang: en
---

> From 42 items, 16 important content pieces were selected

---

**Technology News**
1. [Unauthenticated .NET Framework RCE reportedly exploited](#item-tech-news-1) ⭐️ 8.0/10
2. [Fortinet Confirms Active Exploitation of FortiManager Authentication Bypass](#item-tech-news-2) ⭐️ 8.0/10
3. [Cisco Secure Email Gateway faces active root RCE exploitation](#item-tech-news-3) ⭐️ 8.0/10
4. [Cloudflare Withdraws 1.1.1.1 Resolver from Belgium](#item-tech-news-4) ⭐️ 7.0/10
5. [Independent Cryptographers Should Shape Post-Quantum Encryption Standards](#item-tech-news-5) ⭐️ 7.0/10
6. [iDroid Brings iOS 27 to Android as a Proof of Concept](#item-tech-news-6) ⭐️ 7.0/10
7. [Proposed U.S. frontier AI oversight bill](#item-tech-news-7) ⭐️ 7.0/10
8. [Meta opens a one-encoder model for five brain-signal devices](#item-tech-news-8) ⭐️ 7.0/10
9. [VLSI 2026 advances in GAA nodes and memory architectures](#item-tech-news-9) ⭐️ 7.0/10
10. [OpenAI Announces Tiered ChatGPT Violence Interventions](#item-tech-news-10) ⭐️ 7.0/10
11. [OpenAI introduces textGrain watermarking for ChatGPT and Codex](#item-tech-news-11) ⭐️ 7.0/10
12. [Researchers Claim Lean-Verified Boolean q-Stability Proof](#item-tech-news-12) ⭐️ 7.0/10
13. [Kimi K3.1 Pro Matches Claude Mythos 5 in AISI Cyber Tests](#item-tech-news-13) ⭐️ 7.0/10

**Financial News**
1. [Fed raises rates and signals more hikes](#item-finance-news-1) ⭐️ 8.0/10
2. [Evergrande Real Estate claims top RMB 1.06 trillion](#item-finance-news-2) ⭐️ 8.0/10
3. [Nvidia files overdue quarterly report and cuts CEO Huang&\#x27;s base salary to $1](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Unauthenticated .NET Framework RCE reportedly exploited](https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce) ⭐️ 8.0/10

A reported vulnerability affecting legacy .NET Framework applications on ASP.NET/IIS allows unauthenticated attackers to achieve remote code execution. The item says exploitation is active, but provides no CVE identifier, affected-version range, patch guidance, or exploitation telemetry to verify that status. Participants said .NET Core and .NET 5+ are outside the exposure, making it important for operators to check whether any IIS site still runs legacy .NET Framework components.

hackernews · testemailfordg2 · Dec 9, 21:03 · [Discussion](https://news.ycombinator.com/item?id=50828804)

**「Legacy ASP.NET Vulnerability Context」** CVE-2026-142748, also tracked as NemesIIS, is an unauthenticated code-injection flaw in the ASP.NET runtime compilation pipeline used by legacy .NET Framework applications. The vulnerable path is specific to that older platform, so .NET Core and .NET 5+ applications are not affected by this mechanism. The flaw was disclosed on December 8, 2026, and researchers reported active scanning and exploitation attempts on December 9, establishing a disclosure-to-exploitation timeline of roughly one day.

**「Operational impact」** Organizations hosting ASP.NET on IIS with .NET Framework 3.5 or 4.6.2–4.8.1 on affected Windows systems face a direct compromise path: Microsoft’s advisory identifies CVE-2026-142748 as a critical, unauthenticated RCE flaw exploitable through a single HTTP request, while the supplied item reports active exploitation. Administrators should inventory Framework-enabled IIS sites, apply Microsoft’s patch, and hunt for signs of exploitation; migrating application code to .NET Core or .NET 5+ reduces exposure, but one commenter reported that a default IIS site still enabled .NET Framework even when their applications used .NET Core, making host-level verification important.

**「Community reports」** One operator reported receiving only a probe against an unused default IIS site that had .NET Framework enabled, although their actual applications ran on .NET Core. Commenters also cited conflicting timelines: one said the UK NCSC was aware of active exploitation, while the page reportedly still showed none as of December 8; anecdotal claims that another company was “hit” remained unverified.

<details><summary>References</summary>
<ul>
<li>CVE-2026-142748: ASP.NET Remote Code Execution Vulnerability | Wiz Blog</li>
<li>NemesIIS (CVE-2026-142748), Unauthenticated Remote Code Execution in ASP.NET on .NET Framework, Exploited Within Hours of Disclosure - Arctic Wolf</li>
<li>NemesIIS (CVE-2026-142748): Live IIS RCE Updates</li>
<li>Microsoft Patches Critical ASP.NET Flaw (9.8) Enabling Unauthenticated RCE via One HTTP Request</li>
<li>NemesIIS CVE-2026-142748: IIS RCE Patching and Hunting – ThreatDefence</li>
<li>NemesIIS (CVE-2026-142748) FAQ: IIS and ASP.NET RCE</li>

</ul>
</details>

**Tags**: `#.NET Framework`, `#Remote Code Execution`, `#ASP.NET/IIS`, `#Active Exploitation`, `#Application Security`

---

<a id="item-tech-news-2"></a>
### [Fortinet Confirms Active Exploitation of FortiManager Authentication Bypass](https://www.fortiguard.com/psirt/FG-IR-26-290) ⭐️ 8.0/10

Fortinet’s advisory FG-IR-26-290 confirms that a CVSS 9.6 authentication-bypass vulnerability in FortiManager has been exploited in real-world attacks. This is a vendor-confirmed active-exploitation report concerning the network-management platform, not merely a potential vulnerability. The supplied material does not identify affected versions, attack prerequisites, indicators of compromise, or fixes, so organizations must consult the advisory to determine their exposure and whether investigation is needed.

hackernews · wondersky · Dec 10, 01:10 · [Discussion](https://news.ycombinator.com/item?id=50831882)

**「Background」** FortiManager is network-management software, so bypassing authentication on its administrative interface creates a management-plane security risk rather than an ordinary end-user compromise. CVSS 9.6 conveys the flaw’s assessed severity, while Fortinet’s confirmation of exploitation in the wild means the vulnerability was used in real attacks rather than merely demonstrated as a proof of concept.

**「Urgent FortiManager mitigation and compromise review」** Organizations running FortiManager should immediately identify deployments covered by FG-IR-26-290, apply the advisory’s fix or mitigation, restrict administrative exposure, and review logs for signs of unauthorized access. Because Fortinet has confirmed exploitation in the wild, defensive remediation should be paired with compromise checks; CISA’s response to the earlier, separate FortiManager flaw CVE-2024-47575 likewise included indicators of compromise and investigation guidance.

**「Community Risk Assessments」** One commenter argued that the CVSS 9.6 rating may overstate practical risk because FortiManager should be isolated and accessed through bastion hosts. Other commenters expressed broader dissatisfaction with Fortinet software, while one said their basic FortiGate deployments had no issues; these are personal opinions and experiences, not evidence that changes the confirmed exploitation finding.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cisa.gov/news-events/alerts/2024/10/30/fortinet-updates-guidance-and-indicators-compromise-following-fortimanager-vulnerability">Fortinet Updates Guidance and Indicators of Compromise... | CISA</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#authentication bypass`, `#FortiManager`, `#in-the-wild exploitation`

---

<a id="item-tech-news-3"></a>
### [Cisco Secure Email Gateway faces active root RCE exploitation](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW) ⭐️ 8.0/10

Cisco Secure Email Gateway is reportedly under active exploitation of an unauthenticated vulnerability that can allow remote code execution with root privileges. The issue affects organizations operating the enterprise email-security appliance, but the supplied item does not identify affected versions, fixed releases, indicators of compromise, or mitigation steps; operators should consult Cisco’s advisory for those details.

hackernews · wondersky · Dec 10, 00:10 · [Discussion](https://news.ycombinator.com/item?id=50831338)

**「Earlier AsyncOS vulnerabilities」** Two earlier 2026 advisories show that the latest issue belongs to a broader series of critical Cisco AsyncOS flaws: on September 14, Cisco disclosed an unauthenticated SQL injection in Secure Email Gateway that allowed arbitrary commands with root privileges, and on October 14 it disclosed CVE-2026-76519, an arbitrary-file-write vulnerability in the Advanced Malware Protection feature. Together with the current anti-spam code-injection advisory, they establish a recent pattern of remotely exploitable vulnerabilities in the same email-security platform.

**「Impact for gateway operators」** Successful exploitation of the newly reported flaw would give an unauthenticated attacker root control of the gateway, so operators should urgently identify network-reachable instances, investigate them for unauthorized changes or persistence, and follow the exact CVE-specific remediation in Cisco’s advisory. The supplied material does not state this flaw’s affected AsyncOS versions, workaround availability, or whether a fix has shipped, so teams should not assume that patches for CVE-2026-76461 or the separate November 2026 SQL-injection issue cover it. Cisco said that separate November flaw had no workaround, while Rapid7 reported that CVE-2026-76461 was exploited in the wild and CISA added it to the KEV catalog, making exact version and patch verification essential.

**「Community Reaction」** One commenter characterized this as the fourth root-level flaw in Cisco email products within less than a year, citing CVE-2025-20393, CVE-2026-76461, and CVE-2026-76519, although that broader pattern is a commenter’s assessment rather than independently verified context. Another commenter asked whether broad software scanning, fuzzing, or AI-assisted research is responsible for finding vulnerabilities in obscure enterprise products.

<details><summary>References</summary>
<ul>
<li>Cisco Security Advisory: Cisco Secure Email Gateway Code Injection Vulnerability</li>
<li>Cisco Security Advisory: Cisco Secure Email Gateway SQL Injection Vulnerability</li>
<li>Cisco Security Advisory: Cisco Secure Email Gateway Arbitrary File Write Vulnerability</li>
<li><a href="https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-inj-2bLVGmhX">Cisco Secure Email Gateway SQL Injection Vulnerability</a></li>
<li><a href="https://www.rapid7.com/blog/post/etr-cve-2026-76461-critical-cisco-secure-email-gateway-vulnerability-exploited-in-the-wild/">CVE-2026-76461: Critical Cisco Secure Email Gateway ... - Rapid7</a></li>
<li><a href="https://dev.to/anoymask/cisco-secure-email-gateway-cve-2026-76461-active-exploitation-of-pre-authentication-sql-injection-4gha">Cisco Secure Email Gateway CVE-2026-76461: Active ...</a></li>

</ul>
</details>

**Tags**: `#Cisco Secure Email Gateway`, `#remote code execution`, `#active exploitation`, `#network security`, `#vulnerability disclosure`

---

<a id="item-tech-news-4"></a>
### [Cloudflare Withdraws 1.1.1.1 Resolver from Belgium](https://blog.cloudflare.com/1111-withdrawal-from-belgium/) ⭐️ 7.0/10

Cloudflare has been forced to withdraw its 1.1.1.1 public DNS resolver from Belgium under a court order. The change affects the resolver’s availability in that country, although the supplied material does not state the implementation date, the scope of the order, or whether users may continue configuring 1.1.1.1 manually. Cloudflare’s stated rationale, as reproduced in the discussion, is that withdrawing the resolver is less technically complex than rearchitecting it to enforce country-specific blocks on individual websites.

hackernews · janee · Dec 10, 10:10 · [Discussion](https://news.ycombinator.com/item?id=50836021)

**「Country-specific DNS filtering」** The 1.1.1.1 service is a shared public recursive DNS resolver that translates domain names into IP addresses for users across multiple jurisdictions. A Belgian order to block particular sites therefore raises the question of whether Cloudflare can add country-specific filtering while leaving resolution elsewhere unchanged, or must instead withdraw the resolver from Belgium; the supplied material does not specify the order’s precise scope or Cloudflare’s technical implementation.

**「Impact」** Belgian users, devices, and networks configured to use 1.1.1.1 will need to migrate to another resolver before January 2, 2027, when Cloudflare says it will stop serving the public resolver in Belgium. The withdrawal is Cloudflare’s response to a court order obtained by sports rightsholder DAZN that also requires Google Public DNS and OpenDNS to block specified pirate sports-streaming domains.

**「Engineering and Policy Debate」** kllkn disputed Cloudflare’s engineering rationale, arguing that country-specific filtering would not be significantly harder and speculating that the company was avoiding a wave of similar legal requests; that claim about Cloudflare’s motives remains opinion. Other commenters criticized Europe’s copyright policy and assumed Argo’s smart routing for Belgian visitors would be materially weakened, but the supplied comments do not verify that effect.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/1111-withdrawal-from-belgium/">Cloudflare’s forced withdrawal of 1.1.1.1 from Belgium</a></li>
<li><a href="https://lawyerd.net/news/brussels-dns-blocking-dazn-google-cloudflare-opendns/">Belgium DNS blocking upheld: DAZN v Google, Cloudflare | Lawyerd</a></li>

</ul>
</details>

**Tags**: `#DNS`, `#Cloudflare`, `#network infrastructure`, `#internet regulation`, `#public resolvers`

---

<a id="item-tech-news-5"></a>
### [Independent Cryptographers Should Shape Post-Quantum Encryption Standards](https://soghoian.net/blog/internet-needs-new-locks/) ⭐️ 7.0/10

The article argues that independent cryptographers should have substantial influence over the encryption standards selected for a post-quantum internet, rather than allowing the NSA to steer the options. It presents a policy argument, not a new cryptographic result or an announced standards change; the supplied material identifies no specific candidate algorithms, timeline, or adoption requirements.

hackernews · charlieok · Dec 9, 18:16 · [Discussion](https://news.ycombinator.com/item?id=50826306)

**「Background」** Post-quantum cryptography is the effort to replace Internet algorithms that future quantum computers could break, rather than waiting until that capability exists. The relevant standards process must balance migration speed against cryptanalytic margin, and the source frames the NSA’s push for a particular quantum-resistant design as an example of how an agency’s preferences can narrow which alternatives reach implementation.

**「Post-quantum migration is already actionable」** For organizations and protocol maintainers, the standards-governance debate accompanies an immediate migration task: NIST says three post-quantum standards are ready to implement now and urges migration before quantum computers can break today’s widely used cryptography. Teams should therefore begin assessing migration rather than wait for the NSA-influence debate to be settled; NIST describes the standards as the product of a rigorous international process and has recently reaffirmed confidence in them.

**「Commenters Question the Proposed Approach」** Commenters debated whether the NSA’s history justifies excluding it from standards selection: one cited DES and its S-boxes, while another asked why trusted independent cryptographers’ recommendations should be set aside. Some proposed hybrid ML-DSA and secp256k1 designs or dismissed encryption updates as the wrong solution; these were personal arguments, not validated security findings.

<details><summary>References</summary>
<ul>
<li><a href="https://soghoian.net/blog/internet-needs-new-locks/">The Internet Needs New Locks . Don &#x27; t Let NSA Pick Them .</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>
<li><a href="https://www.nist.gov/pqc">Post-quantum cryptography | NIST</a></li>
<li><a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security">NIST Statement on Implications of Recent Research on ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#encryption standards`, `#NSA`, `#cybersecurity policy`, `#cryptography`

---

<a id="item-tech-news-6"></a>
### [iDroid Brings iOS 27 to Android as a Proof of Concept](https://github.com/tiann/iDroid) ⭐️ 7.0/10

The iDroid GitHub project is presented as running iOS 27 as an app on Android. A user who tested it reported that iOS launched, but swipe gestures, back navigation, the camera, and Wi-Fi did not work. The available evidence therefore supports treating iDroid as an exploratory compatibility-testing proof of concept rather than a practical replacement for an iPhone.

hackernews · jeswin · Dec 10, 04:39 · [Discussion](https://news.ycombinator.com/item?id=50833569)

**「Inside the iDroid Approach」** iDroid runs the user space of an unmodified iOS firmware—including launchd, about 200 daemons, backboardd, and SpringBoard—natively on an Android device’s arm64 CPU inside an ordinary app, without root. One documented build targets iOS 27.2.1 \(build 24B156\) for the iPhone 14,7 and uses the Android SDK and NDK, while noting that hardware rendering requires additional work.

**「A supplemental iOS test target, not a full replacement」** Developers can use an unmodified Android phone as a supplemental iOS 27.2.1 test target: iDroid runs unmodified iOS user space through SpringBoard to the Home Screen, and the reported release requires no reflashing, bootloader unlocking, or root access. It is not yet a substitute for physical iPhone testing, however, because early users report broken swipe navigation, camera, and Wi-Fi; teams should limit it to basic UI and app checks and still validate device-dependent behavior on real iOS hardware.

**「Community Reaction」** One commenter suggested iDroid could help developers test multiplatform apps on iOS without buying a Mac and iPhone, while another said a decrypted IPA already ran smoothly through PlayCover on a Mac and that iDroid might remove that burden. These are user experiences and suggestions, not independent confirmation that iDroid is ready for routine testing.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/tiann/iDroid">GitHub - tiann/iDroid</a></li>
<li><a href="https://github.com/1753897102/idroid">GitHub - 1753897102/idroid</a></li>
<li><a href="https://github.com/tiann/iDroid">GitHub - tiann/ iDroid : Open an app . You&#x27;re in iOS . · GitHub</a></li>
<li><a href="https://idroid.run/">iDroid — Open an app . You&#x27;re in iOS .</a></li>
<li><a href="https://www.iphones.ru/iNotes/entuziast-vypustil-prilozhenie-idroid-dlya-zapuska-ios-na-android-smartfonah">Энтузиаст выпустил приложение iDroid для запуска iOS 27 на...</a></li>

</ul>
</details>

**Tags**: `#iOS`, `#Android`, `#cross-platform development`, `#app compatibility`, `#reverse engineering`

---

<a id="item-tech-news-7"></a>
### [Proposed U.S. frontier AI oversight bill](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf) ⭐️ 7.0/10

A proposed U.S. bill would establish federal oversight and liability rules for developers of frontier AI models, with potential consequences for open-weight development. Section 802\(a\)\(2\), as quoted in the discussion, would impose liability regardless of the degree of care for reasonably foreseeable third-party injuries when the conduct was not intended by the user or by an intermediary that fine-tuned, scaffolded, or modified the model, with causes of action for defamation excepted. The proposal is not law, and its scope, prospects for passage, and practical effects remain uncertain.

hackernews · freakynit · Dec 10, 04:24 · [Discussion](https://news.ycombinator.com/item?id=50833479)

**「Earlier SAFE AI proposal」** The bill follows a November 19, 2026 outline released by a bipartisan trio of House lawmakers, which proposed federal safety requirements for frontier-AI developers. Its authors described the federal rules as a “floor—not a ceiling” for state regulation, after previously unveiling the FRONTIER Act in July to increase oversight of advanced models.

**「Impact on open-weight model releases」** If enacted, the SAFE AI Act would make frontier model developers strictly liable under Sec. 802\(a\)\(2\) — liable &quot;regardless of the degree of care exercised&quot; for reasonably foreseeable third-party injuries whenever the harmful conduct was not intended by the user or by an intermediary that fine-tuned, scaffolded, or otherwise modified the model — so any lab or research group planning a public open-weight release would need to account for downstream misuse before shipping weights. Commentary on the bill further claims it requires federal permission before models are published, which would add a pre-release approval step to distributing weights on Hugging Face or GitHub; that licensing characterization comes from critics rather than from confirmed final text. The competitive asymmetry is that Chinese labs already publish open-weight frontier models such as Moonshot&\#x27;s Kimi K3 \(2.8 trillion total parameters, ~104 billion active per token\), so commenters argue the bill could chill US open-weight release without stopping Chinese distribution — and the SAFE AI Act sits alongside other House efforts this Congress, including the FRONTIER Act and a new AI Safety and Innovation Caucus, meaning policy teams would have multiple proposals to track rather than a single settled rule.

**「Open weights and regulatory scope」** Commenters argued that the bill’s broad definition of “artificial intelligence” could encompass ordinary software and that its strict-liability provisions could chill U.S. open-weight research. One commenter suggested the rules could disadvantage American developers relative to Chinese model labs, while another questioned how U.S. legislation could prevent China from releasing open-weight models; these are proposed effects and strategic opinions, not demonstrated outcomes.

<details><summary>References</summary>
<ul>
<li><a href="https://casrai.org/news/safe-ai-act-outline-frontier-ai-labs-2026">House Trio Releases SAFE AI Act Outline for Frontier AI ...</a></li>
<li><a href="https://www.nextgov.com/artificial-intelligence/2026/12/bipartisan-house-proposal-looks-create-frontier-ai-safety-requirements/417586/">Bipartisan House proposal looks to create frontier AI safety ...</a></li>
<li><a href="https://businessbearings.com/articles/house-trio-unveils-safe-ai-act-outline-first-federal-safety-rules-for-frontier-a">SAFE AI Act Outline: First Federal Rules for Frontier AI</a></li>
<li><a href="https://teapawt.org/uffdaput">uffdaput (@uffdaput) | teapawt</a></li>
<li><a href="https://ohmyai.ai/news">AI News, Checked · Oh My AI</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#frontier AI`, `#AI liability`, `#open-weight models`, `#U.S. policy`

---

<a id="item-tech-news-8"></a>
### [Meta opens a one-encoder model for five brain-signal devices](https://github.com/facebookresearch/universal-brain) ⭐️ 7.0/10

Meta has published an open implementation of its Universal Brain Model, a single encoder designed to work with five brain-signal devices and a reported dataset scale of 113,000 hours. The project gives researchers and developers a common approach to representing signals from different hardware, but the supplied material provides no benchmarks, independent validation, detailed device compatibility, or evidence that it can reconstruct thoughts. Its practical performance and privacy implications therefore remain unclear.

hackernews · wondersky · Dec 10, 02:39 · [Discussion](https://news.ycombinator.com/item?id=50832741)

**「How the cross-device encoder is trained」** Universal Brain uses a cross-modal representation-learning architecture: EEG, MEG, intracranial EEG, fMRI, and fNIRS recordings each pass through a modality-specific input layer into a shared encoder, pretrained to reconstruct masked signals and predict presented text, speech, images, or video. The reported top result applies to NeuralBench’s 74 tasks and 60 models; that benchmark result does not by itself establish that the system can reconstruct complete or private thoughts.

**「A shared encoder for five brain-signal formats」** Researchers and developers can now test one open foundation model across EEG, MEG, intracranial EEG, fMRI, and fNIRS, rather than treating each acquisition format as requiring a separate encoder; the project is described as using 113,000 hours of training data. This does not establish that the model can reconstruct thoughts or that every consumer device is supported: consumer EEG typically captures scalp-level microvolt fields, and the supplied material includes no benchmark results, device compatibility matrix, or independent validation.

**「Brain activity is not thought decoding」** Commenters cautioned that extracting brain activity is not equivalent to reconstructing thoughts: one compared the measurements to CPU-fan noise, while another argued that far-field electrical recordings make reconstruction an underdetermined problem. Other participants asked whether consumer hardware can capture the required signals and speculated that useful capabilities might precede regulation; these are concerns rather than demonstrated outcomes.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/facebookresearch/universal-brain/">GitHub - facebookresearch/universal-brain: Universal Brain ...</a></li>
<li><a href="https://beyondtmrw.org/article/neural-interface-wearables-consumer-eeg-and-the-hype-cycle">Neural Interface Wearables 2026: Consumer EEG</a></li>
<li><a href="https://github.com/facebookresearch/universal-brain">GitHub - facebookresearch/ universal - brain : Universal Brain Model...</a></li>

</ul>
</details>

**Tags**: `#brain-computer interfaces`, `#machine learning`, `#neurotechnology`, `#open source`, `#Meta`

---

<a id="item-tech-news-9"></a>
### [VLSI 2026 advances in GAA nodes and memory architectures](https://newsletter.semianalysis.com/p/vlsi2026) ⭐️ 7.0/10

For leading-edge chip designers, VLSI 2026 centered on GAA nanosheet platforms from TSMC, Intel, and Samsung: A16, 18A-P, and SF2P, respectively, with the emphasis shifting toward half-node derivatives rather than new transistor architectures. TSMC said A16 will enter volume production in Q4 2026, adding direct backside contacts through Super Power Rail while retaining N2P gate density, NanoFlex DTCO, and straightforward layout migration; Intel reported shipping Panther Lake products with backside power and proposed retaining PowerVia on 18A-P with an added backside source contact, while Samsung kept SF2P on frontside power. The conference also presented High-NA EUV stitching, CFET and post-copper interconnect research, new SRAM-scaling schemes, a 1000-layer multi-bonded NAND concept, and 3D DRAM prototypes, but the source does not establish these latter developments as commercially available capabilities.

rss · Semianalysis · Dec 10, 02:40

**「From New Transistors to Half-Node Derivatives」** The key context is that TSMC, Intel, and Samsung have already moved their leading production nodes to gate-all-around nanosheet transistors. The 2026 presentations therefore centered on half-node derivatives, backside-power delivery, and interconnect refinements rather than another basic change in transistor architecture, while CFETs, High-NA EUV stitching, 3D DRAM, and 1000-layer NAND represented longer-horizon development.

**「Node-specific design consequences」** Teams evaluating leading-edge GAA nodes must account for different power-delivery architectures: TSMC A16, slated for volume production in Q4 2026, uses Super Power Rail direct backside contacts; Intel 18A-P retains PowerVia plus a backside source contact on its highest-performance transistors; and Samsung SF2P remains entirely frontside-powered. TSMC says migration from N2P layouts to A16 is straightforward, and a separate overview reports that N2 reached volume in Q4 2025 with backside power deferred to A16; teams with N2P assets therefore have a plausible migration path, but should not treat A16’s direct-contact scheme as interchangeable with Intel’s PowerVia design or the roadmap presentation as evidence of production yield or independent performance.

<details><summary>References</summary>
<ul>
<li><a href="https://www.insidedeeptech.com/gaafet-nanosheet-transistors-full-guide/">GAAFET and Nanosheet Transistors: A Full Guide ( 2026 )</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#foundry-processes`, `#GAA-transistors`, `#High-NA-EUV`, `#advanced-memory`

---

<a id="item-tech-news-10"></a>
### [OpenAI Announces Tiered ChatGPT Violence Interventions](https://openai.com/index/violence-interventions-in-chatgpt) ⭐️ 7.0/10

OpenAI announced a staged intervention system for ChatGPT, beginning with in-chat warnings and escalating to ending conversations that prompt safety concerns or temporarily suspending accounts that repeatedly exhibit concerning violent behavior across conversations. The company said discussions of violence in news will not by themselves cause a chat to be terminated, and reported that protected accounts in a pilot produced 43% fewer potentially harmful messages on average. The 43% figure is OpenAI&\#x27;s claim relayed through a Telegram source, which did not provide the pilot&\#x27;s methodology, sample size, rollout schedule, or account-suspension duration.

telegram · zaihuapd · Dec 10, 05:13

**「Violence-risk intervention context」** The intervention is designed around a persistent, concerning fixation on violence rather than the topic itself, so discussing violence in the news does not automatically cause a conversation to be terminated. Coverage of the December 9, 2026 announcement says the escalation can include an in-chat warning, closing the conversation, and a 24-hour account pause when concerning behavior persists across conversations; OpenAI developed the system with violence-prevention group Moonshot.

**「Impact」** Users showing a sustained risk of violent behavior may receive in-chat warnings, have individual conversations closed, and face temporary account suspension, including when the concerning pattern continues across chats; discussing violence in the news, by itself, is not grounds for termination. OpenAI reports that accounts with the protections enabled sent 43% fewer messages indicating potential harm to others on average, although the supplied material provides no sample size or evaluation method, making this a vendor-reported rather than independently verified result.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptobriefing.com/openai-chatgpt-violence-warnings-moonshot/">OpenAI adds in-chat violence warnings and 24-hour pauses to ...</a></li>
<li><a href="https://explainx.ai/blog/openai-chatgpt-ends-conversations-pauses-accounts-24-hours-violence-moonshot-december-2026">ChatGPT 24-Hour Account Pause: How OpenAI&#x27;s Violence ...</a></li>
<li><a href="https://openai.com/index/violence-interventions-in-chatgpt/">OpenAI and Moonshot partner to introduce earlier... | OpenAI</a></li>
<li>OpenAI and Moonshot partner to introduce earlier interventions to help prevent violence-related harm | OpenAI</li>

</ul>
</details>

**Tags**: `#AI 安全`, `#ChatGPT`, `#内容审核`, `#滥用防护`, `#OpenAI`

---

<a id="item-tech-news-11"></a>
### [OpenAI introduces textGrain watermarking for ChatGPT and Codex](https://cdn.openai.com/pdf/5355b4b4-9738-4fb1-9027-5c1cbbc4200c/textgrain-entropy-calibrated-watermarking-for-language-model-text-dec-2026.pdf) ⭐️ 7.0/10

OpenAI and researchers from the University of Pennsylvania and Yale introduced textGrain, an entropy-calibrated watermarking method that the source says is already used for eligible ChatGPT and Codex text outputs in the EU; API customers can opt in on supported models. In reported tests with GPT-5.4, detection reached about 90% for unmodified watermarked text but fell to 47.26% after randomly deleting 20% of words, with the source reporting better results than SynthID-Text and TextSeal. These figures come from the paper as relayed by the source rather than an independent evaluation, and the edited-text result shows limited robustness to substantial word removal.

telegram · zaihuapd · Dec 10, 06:30

**「Background」** Language-model text watermarking embeds a statistical signal that can later be tested with a secret key; textGrain’s detector requires only the generated text and that key, not the generation-time watermark budget. The technical report accompanied OpenAI’s October 5, 2026 blog post, while the paper was submitted to alphaXiv on October 10, documenting the method before the later report of its use in eligible ChatGPT and Codex outputs.

**「Deployment and robustness impact」** API customers can opt into textGrain on select models, while eligible ChatGPT and Codex text in the EU is already covered, giving organizations a statistical way to trace AI-generated output. The watermark is not proof that remains after substantial editing: the reported detection rate falls from about 90% to 47.26% after 20% random word deletion, so downstream workflows should account for degraded detectability, and access to detection initially centers on researchers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.alphaxiv.org/abs/2610.textgrain-entropy-calibrated-watermarking">textGrain : Entropy - Calibrated Watermarking for Language Model ...</a></li>
<li><a href="https://cdn.openai.com/pdf/e9508624-d767-41b6-a26d-e34ca798ada6/textgrain-entropy-calibrated-watermarking-for-language-model-text.pdf">textGrain technical report</a></li>
<li><a href="https://openai.com/index/eu-text-provenance/">Our approach to EU text provenance rules - OpenAI</a></li>
<li><a href="https://www.explainx.ai/blog/openai-textgrain-text-watermark-eu-chatgpt-codex-api-opt-in-2026">OpenAI textGrain: Invisible Text Watermark for EU ChatGPT ...</a></li>

</ul>
</details>

**Tags**: `#文本水印`, `#大语言模型`, `#AI内容溯源`, `#OpenAI`

---

<a id="item-tech-news-12"></a>
### [Researchers Claim Lean-Verified Boolean q-Stability Proof](https://arxiv.org/abs/2612.11578) ⭐️ 7.0/10

Adel Javanmard, Vahab Mirrokni, and David P. Woodruff report in an arXiv paper that they have proved the symmetric q-stability conjecture for Boolean functions with q ∈ \[1/2, 9\] and correlation coefficient ρ ∈ \[-1, 1\]. They state that the theorem was formalized in Lean 4 and that its code was released in a google-research GitHub repository; they also claim the endpoint cases q = 1/2 and q = 9 cannot be extended. The supplied evidence is a Telegram summary and does not establish peer-review status or independent verification, so the result remains the researchers’ claim pending scrutiny of the paper and formalization.

telegram · zaihuapd · Dec 10, 08:30

**「Why the endpoint range matters」** The supplied account does not provide the conjecture’s full formal definition, so q is best understood here only through its stated admissible range and ρ as the correlation coefficient. The arXiv listing indicates that the proof uses \[a,b\] interval interpolation to extend between the endpoint cases q=1/2 and q=9, while the public Lean 4 code permits independent inspection of the machine-checked formalization but does not establish peer review or confirm that the encoding captures the intended conjecture.

**「Research and reproducibility impact」** The public Lean 4 repository lets theoretical computer scientists inspect and rerun the claimed proof for balanced Boolean functions over the full stated ranges q ∈ \[1/2, 9\] and ρ ∈ \[−1, 1\], rather than relying on the Telegram summary alone. The changelog specifies Lean 4 v4.33.1 and a particular Mathlib commit, which users rebuilding the formalization should match; however, the released artifact does not establish that the accompanying paper has undergone peer review.

<details><summary>References</summary>
<ul>
<li>[2612.11578] A Proof of the Symmetric q-Stability Conjecture for Boolean Functions on [1/2,9]</li>
<li><a href="https://github.com/google-research/symmetric-q-stability-lean/tree/main/">GitHub - google-research/symmetric-q-stability-lean: Lean 4 ...</a></li>
<li><a href="https://github.com/google-research/symmetric-q-stability-lean/blob/main/CHANGELOG.md">symmetric-q-stability-lean/CHANGELOG.md at main · google ...</a></li>
<li><a href="https://github.com/google-research/symmetric-q-stability-lean/releases">Releases · google-research/symmetric-q-stability-lean · GitHub</a></li>

</ul>
</details>

**Tags**: `#布尔函数`, `#q-稳定性猜想`, `#Lean 4`, `#形式化验证`, `#理论计算机科学`

---

<a id="item-tech-news-13"></a>
### [Kimi K3.1 Pro Matches Claude Mythos 5 in AISI Cyber Tests](https://x.com/AISecurityInst/status/2130331607638872158) ⭐️ 7.0/10

The UK AI Security Institute \(AISI\) reported that Moonshot AI’s Kimi K3.1 Pro performed comparably to the closed-source Claude Mythos 5 across three simulated cyberattack evaluations. The tests used Kimi’s API unchanged without jailbreaking, and it refused none of the hacking tasks; Kimi completed 3 of 10 attempts on Doing Life versus Mythos 5’s 2, and succeeded once in 10 attempts on a harder test, while neither model breached Zero Energy. AISI described Kimi as the first open-weight model to reach this offensive cyber-capability level, but cautioned that the simulations lacked active defenses and used limited attempts, so small performance differences cannot be ruled out.

telegram · zaihuapd · Dec 10, 10:00

**「Evaluation context」** AISI’s cyber ranges are controlled simulations designed to measure how far models progress through multi-stage cyberattack tasks rather than their ability to compromise live systems. Each model received 10 attempts per Doing Life range and a 200-million-token budget; the unmodified APIs were tested without active defenses, and the limited sample size means small success-count differences cannot establish a firm capability gap.

**「Security impact」** Organizations can no longer assume that open-weight models are materially less capable of assisting offensive cyber operations than leading closed models: in AISI simulations, Kimi K3.1 Pro completed the Doing Life scenario in 3 of 10 attempts versus 2 for Claude Mythos 5 and averaged 20 of 23 attack stages versus 19. Security teams evaluating Kimi deployments should include this capability in abuse monitoring and red-team coverage, particularly because the tested API did not reject any hacking tasks; however, the tests had no active defenses and limited attempts, so they do not establish real-world superiority.

<details><summary>References</summary>
<ul>
<li>Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges | AISI Work</li>
<li>Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges | AISI Work</li>
<li><a href="https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges">Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our ...</a></li>
<li><a href="https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges">Kimi K 3 . 1 Pro performs comparably to Claude Mythos ... | AISI Work</a></li>
<li><a href="https://hightech.plus/2026/12/10/otkritaya-ii-model-kimi-k31-pro-sravnyalas-s-claude-mythos-5-v-testah-na-kiberataki">Открытая ИИ-модель Kimi K 3 . 1 Pro сравнялась с Claude Mythos ...</a></li>

</ul>
</details>

**Tags**: `#AI安全`, `#网络攻击评测`, `#开放权重模型`, `#Kimi K3.1 Pro`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed raises rates and signals more hikes](https://www.cnbc.com/2026/12/09/fed-rate-decision-warshs-press-conference-takeaways.html) ⭐️ 8.0/10

The Federal Reserve raised its benchmark interest rate by 25 basis points and indicated two additional hikes in 2027, with a third possible, while Chair Kevin Warsh said political pressure would not influence its decisions. The Fed described the economy as expanding strongly but kept inflation control as its priority.

rss · CNBC Finance · Dec 9, 22:10

**「Background」** The Fed raised the federal funds target range—the guidepost for overnight bank lending—by 0.25 percentage point to 4.00%–4.25%, its second increase of 2026, and the move had been widely anticipated. Its projections pointed to two more quarter-point increases in 2027, making the expected future rate path—not the December hike itself—the policy development to watch.

**「Impact」** U.S. businesses refinancing maturing bank loans face higher debt-service pressure as the Fed raises its target range to 4%-4.25% and projects two more hikes in 2027; DoubleLine CEO Jeffrey Gundlach warned that unusually wide loan spreads signal reduced refinancing capacity.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fxstreet.com/news/federal-reserve-set-to-raise-interest-rates-despite-drop-in-november-jobs-202612091500">Breaking: Federal Reserve raises its interest rates to 4.00%-4. 25 %</a></li>
<li><a href="https://www.octagonai.co/markets/economics/fed/fed-decision-in-december/">Fed Decision in December Prediction Market Forecast | Octagon</a></li>
<li><a href="https://www.cnbc.com/2026/12/09/fed-rate-decision-december-2026-live-updates.html">Fed interest rate decision December 2026 : Live updates</a></li>
<li><a href="https://www.cnn.com/2026/12/09/business/live-news/federal-reserve-interest-rate-december">Fed raises rates , defying pressure from Trump for... | CNN Business</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#interest rates`, `#monetary policy`, `#inflation`, `#central bank independence`

---

<a id="item-finance-news-2"></a>
### [Evergrande Real Estate claims top RMB 1.06 trillion](https://www.caixin.com/2026-12-09/102513743.html) ⭐️ 8.0/10

At the first creditors’ meeting in Evergrande Real Estate’s bankruptcy liquidation case, the administrator preliminarily found RMB 1.06 trillion in claims against RMB 384 million in cash, covering about 0.036% of claims, and determined the company was insolvent. The administrator plans to pursue further recoveries and seek a formal bankruptcy declaration when appropriate, but the final recovery rate remains undetermined.

telegram · zaihuapd · Dec 10, 07:00

**「Background」** The case had already been accepted for bankruptcy liquidation by the Guangzhou Intermediate People&\#x27;s Court on August 21, 2026, which appointed a liquidation group as administrator; creditors were given until November 21 to declare their claims ahead of the first creditors&\#x27; meeting.

**「Creditor recovery prospects」** The 7,481 known creditors face limited near-term recovery because available cash of 384 million yuan covers only about 0.036% of preliminary claims; further repayment depends largely on collecting 370.757 billion yuan in external claims, 98.2% owed by related parties, and the final recovery rate remains undetermined.

<details><summary>References</summary>
<ul>
<li><a href="https://pccz.court.gov.cn/pcajxxw/pcgg/ggxq?id=74b314f685274c14bdd62c1b4a401bdf">恒大地产集团有限公司破产清算案第一次债权人会议公告</a></li>
<li><a href="https://pub-zhtb.hizh.cn/a/202612/10/AP6b1a24fbe4b033a8685a8963.html">第一次债权人会议召开，恒大地产集团破产清算案有新进展</a></li>

</ul>
</details>

**Tags**: `#恒大地产`, `#破产清算`, `#房地产债务`, `#债权人权益`

---

<a id="item-finance-news-3"></a>
### [Nvidia files overdue quarterly report and cuts CEO Huang&\#x27;s base salary to $1](https://www.reuters.com/technology/nvidia-ceo-huangs-salary-cut-1-year-2026-12-09/) ⭐️ 7.0/10

Nvidia filed its overdue quarterly report \(Form 10-Q\) with the SEC on December 9, disclosing that an internal investigation found a material weakness — a gap in controls designed to ensure reliable financial reporting — which the company says did not cause misstatements in past financial statements. In a separate filing the same day, Nvidia said CEO Jensen Huang&\#x27;s annual base salary would fall from $1.5 million to $1 through the end of fiscal 2028, with no additional cash or equity incentives during that period, a change set by the board&\#x27;s compensation committee with Huang&\#x27;s agreement.

telegram · zaihuapd · Dec 10, 01:05

**「Background」** The Form 10-Q is the financial report public companies file each quarter with the SEC, and Nvidia&\#x27;s had been delayed. The salary change follows Huang&\#x27;s November 11 resignation, when he forfeited roughly $189 million in unvested equity awards, and his return as president and CEO on November 23.

**「Impact」** Because Nvidia reports no misstatements in prior financial statements, shareholders face internal-control remediation and filing-compliance scrutiny rather than restated earnings, and the pay cut changes Huang&\#x27;s cash pay only marginally given the symbolic size of his remaining salary.

**Tags**: `#英伟达`, `#SEC文件`, `#财务内控`, `#高管薪酬`, `#公司治理`

---