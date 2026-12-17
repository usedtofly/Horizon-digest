---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 40 items, 14 important content pieces were selected

---

**Technology News**
1. [Oracle24Shell Enables Unauthenticated Database Server Command Execution](#item-tech-news-1) ⭐️ 9.0/10
2. [Jilin Teams Report 270 K Hydrogen-Based Superconductivity](#item-tech-news-2) ⭐️ 9.0/10
3. [Four States Sue AI Companies for Independent Safety Oversight](#item-tech-news-3) ⭐️ 8.0/10
4. [Bill C-22 Mandates Surveillance Capabilities as Windscribe Exits Canada](#item-tech-news-4) ⭐️ 7.0/10
5. [Redis Confirms 8.4 MB Backup Exfiltration Across 26 Customer Databases](#item-tech-news-5) ⭐️ 7.0/10
6. [Google Ships Gemini Live 1 and Offers Duplex 1](#item-tech-news-6) ⭐️ 7.0/10
7. [Reported iOS Camera Permission Bypass Under CVE-2026-86990](#item-tech-news-7) ⭐️ 7.0/10
8. [Google adds gated Gemini Titanium cyber-defense model](#item-tech-news-8) ⭐️ 7.0/10
9. [Allstate Reports Continuous AI-Assisted Attacks](#item-tech-news-9) ⭐️ 7.0/10
10. [Xiaomi Reports a Low-Voltage GaN Amplifier for 6G](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [Bank Stocks Enter a Bear Market](#item-finance-news-1) ⭐️ 8.0/10
2. [Apple and Micron reach reported $8.5 billion memory deal](#item-finance-news-2) ⭐️ 8.0/10
3. [DOJ report alleges political considerations in bank account decisions](#item-finance-news-3) ⭐️ 7.0/10
4. [ByteDance reports Doubao Work growth and enterprise revenue](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Oracle24Shell Enables Unauthenticated Database Server Command Execution](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 9.0/10

Oracle’s December critical patch update fixes CVE-2026-127507, codenamed Oracle24Shell, a roughly 24-year-old pre-authentication remote-code-execution flaw in Oracle XML DB with a CVSS score of 9.8. The vulnerability uses an integer-underflow out-of-bounds write while parsing an HTTP authentication header, allowing a network attacker to execute system commands without credentials through the database listener on port 1521 without generating ordinary failed-login audit entries. Affected releases include Database 19.3–19.32, 21.3–21.24, and 23.4.0–23.26.3, including the Free edition; administrators should upgrade 19c to 19.33 or later and 23ai to 23.26.4 or later, or apply the December patch to 21c. Although third-party exploit code has circulated, no confirmed in-the-wild exploitation has been reported, while unsupported legacy releases such as 9.2 and 10.2 remain exposed and require migration or strict network-access restrictions.

telegram · zaihuapd · Dec 16, 16:25

**「Why Oracle XML DB matters」** The vulnerable primitive is an integer underflow in Oracle XML DB’s HTTP authentication-header parser that leads to an out-of-bounds write. Because the component is network-facing, it can be reached through the regular web interface or the database listener on port 1521 without completing a database login; unsupported releases such as 9.2 and 10.2 may share the underlying flaw but no longer receive routine patches.

**「Operational Impact」** Organizations running Oracle XML DB on affected releases face an unauthenticated network path to operating-system command execution, including through the database listener on port 1521, making exposed listeners a potential server-compromise route. Administrators should apply the December 2026 patches without delay: upgrade 19c to 19.33 or later and 23ai to 23.26.4 or later, install the December patch for 21c, and restrict access to port 1521 until patching is complete. Unsupported releases such as 9.2 and 10.2 no longer receive normal fixes and require migration to a supported release or strict network isolation; although no definitive in-the-wild exploitation has been reported, available exploit code makes the exposure materially more urgent.

<details><summary>References</summary>
<ul>
<li><a href="https://www.oracle.com/security-alerts/cspudec2026.html">Oracle Critical Security Patch Update Advisory - December 2026</a></li>
<li><a href="https://www.tenable.com/blog/oracle24shell-cve-2026-127507-frequently-asked-questions-about-remote-code-execution">Oracle24Shell (CVE-2026-127507): Oracle DB FAQ | Tenable®</a></li>
<li><a href="https://www.precursorsecurity.com/blog/oracle24shell-critical-oracle-database-rce-vulnerability">Oracle24Shell (CVE-2026-127507): Live Oracle DB RCE Updates</a></li>

</ul>
</details>

**Tags**: `#Oracle Database`, `#漏洞披露`, `#远程代码执行`, `#网络安全`, `#补丁管理`

---

<a id="item-tech-news-2"></a>
### [Jilin Teams Report 270 K Hydrogen-Based Superconductivity](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 9.0/10

According to a Xinhua report shared via Telegram, two independent Jilin University teams reported superconducting transitions at 270 K or above in pressurized hydrogen-based materials, refreshing the previous record with papers published simultaneously in Nature. Liu Guangtao’s group repeatedly observed the transition in more than ten samples of cage-like hydrogen-rich LaSc₂H₂₄, while Huang Xiaoli’s group reported it in cubic La-Sc-H; hydrogen-deuterium substitution lowered the transition temperature by about 72 K, which the team interpreted as evidence of hydrogen’s key role. The item provides neither links to the Nature papers nor full experimental data, and its Telegram provenance leaves the reported record and publication claims unconfirmed within the supplied material.

telegram · zaihuapd · Dec 17, 00:46

**「Why isotope substitution matters」** In hydride-superconductor research, replacing hydrogen with the heavier isotope deuterium alters hydrogen-related lattice vibrations; a corresponding change in the superconducting transition temperature provides an isotope-effect test of whether those vibrations are involved in the superconducting state. The reported drop of about 72 K in the cubic La–Sc–H system therefore serves as a mechanistic check on its 270 K-plus transition rather than an independent temperature measurement.

**「Research impact」** For superconductivity researchers, the reported 270 K-plus transitions—observed independently in LaSc₂H₂₄ and cubic La–Sc–H, with repeated observations across more than ten LaSc₂H₂₄ samples in one study—provide a baseline for systematic pressure, composition, and structural tuning. Prior calculations predicted Tc as high as 316 K at 167 GPa for LaSc₂H₂₄, while the roughly 72 K hydrogen–deuterium shift identifies hydrogen-lattice dynamics as a key control variable; follow-up work will nevertheless remain dependent on high-pressure synthesis and measurement.

<details><summary>References</summary>
<ul>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11214075/">Predicted hot superconductivity in LaSc 2 H 24 under pressure - PMC</a></li>

</ul>
</details>

**Tags**: `#高温超导`, `#氢基超导`, `#凝聚态物理`, `#材料科学`, `#Nature`

---

<a id="item-tech-news-3"></a>
### [Four States Sue AI Companies for Independent Safety Oversight](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

Attorneys general from Rhode Island, Kentucky, New Mexico, and New Hampshire sued Anthropic, OpenAI, Meta, SpaceX, Alphabet, Alibaba, DeepSeek, Moonshot AI, and Zhipu AI in the U.S. District Court for Rhode Island, alleging that competition has driven frontier-model development without adequate safeguards. The states seek independent safety oversight, legal liability for model-caused harm, whistleblower protections, and a preliminary injunction preventing U.S. companies from training or releasing frontier models until they demonstrate that their systems are sufficiently safe. The attorneys general argue that AI companies should not serve as their own safety inspectors and that competitive pressure cannot justify risks to public safety. The report provides no court ruling, detailed complaint, or company responses, so the requested remedies remain unadopted and the lawsuit’s outcome is uncertain.

telegram · zaihuapd · Dec 16, 15:33

**「Litigation context」** The suit frames frontier-model safety as a question of enforceable oversight rather than voluntary company self-regulation. The plaintiffs are requesting independent safety monitoring, liability for model-caused harm, whistleblower protection, and a court order against further training or release until safety is demonstrated; these remedies are requested by the lawsuit, not regulatory mandates already in force.

**「Operational impact」** If the court grants the requested preliminary injunction, the defendants could be barred from training or releasing frontier models until they demonstrate that their systems are sufficiently safe, disrupting U.S. model-development and deployment schedules and increasing compliance demands around safety testing and independent oversight. No injunction or ruling has yet been granted, so the operational effect remains contingent on the court’s decision.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html">Anthropic, OpenAI, Meta, SpaceX sued over safety concerns - CNBC</a></li>
<li><a href="https://tech.yahoo.com/ai/breaking-news/article/states-sue-openai-anthropic-and-other-ai-companies-over-abnormally-dangerous-activity-142741361.html">States sue OpenAI, Anthropic and other AI companies over ...</a></li>
<li><a href="https://www.axios.com/2026/12/16/state-lawsuit-openai-anthropic-ai">States sue OpenAI, Anthropic, other top companies to halt ...</a></li>
<li><a href="https://www.axios.com/2026/12/16/state-lawsuit-openai-anthropic-ai">States sue OpenAI, Anthropic, other top companies to halt ...</a></li>
<li><a href="https://abcnews.com/Business/states-sue-ai-companies-alleged-imminent-threat-posed/story?id=138969412">States sue AI companies over alleged &#x27;imminent&#x27; threat posed ...</a></li>

</ul>
</details>

**Tags**: `#AI安全监管`, `#司法诉讼`, `#前沿模型`, `#企业责任`

---

<a id="item-tech-news-4"></a>
### [Bill C-22 Mandates Surveillance Capabilities as Windscribe Exits Canada](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

Canada’s Bill C-22 passed with powers described by the Canadian Civil Liberties Association \(CCLA\) to compel digital services—including messaging apps, connected devices, phones, and laptops—to build surveillance capabilities without judicial authorization, potentially requiring collection of users’ locations, contacts, and app usage for up to six months, with obligations imposed in secret. The CCLA says the mandates could cover any digital service, and the submission notes that all opposition-party members opposed the bill, though its advocacy summary does not provide close analysis of the statutory text. In response, Canadian VPN provider Windscribe announced that it will not comply and is withdrawing from Canada.

hackernews · slopinthebag · Dec 16, 23:44

**「Legislative timeline」** Bill C-22, titled the Lawful Access Act, 2026, received its first reading in the House of Commons on March 12, 2026, according to Parliament of Canada. The Justice Centre for Constitutional Freedoms reported that parliamentary passage was completed on December 14, 2026, when the Senate accepted the federal government’s revised version without a recorded vote.

**「Providers face an exit-or-comply choice」** Under the Canadian Civil Liberties Association&\#x27;s description of Bill C-22, affected digital services could be ordered without judicial authorization to build tracking capabilities covering users&\#x27; locations, interactions, and app usage, with data retained for up to six months. Windscribe has announced that it will not comply and is pulling out of Canada, providing a concrete example of how providers may choose withdrawal over accepting the mandate.

**「Community Discussion」** Yegor, commenting as Windscribe, said the bill was tabled in March 2026 and moved through the House and Senate with little public or media attention, leading to the advice to monitor legislation and raise alarms earlier. Other commenters argued that mandated access creates an attack surface, drew a comparison to CALEA and Salt Typhoon, and expected possible Charter challenges; one Signal user said they had contacted their MP but received no response.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jccf.ca/parliament-passes-sweeping-surveillance-bill-after-federal-government-rejects-key-privacy-safeguards/">Parliament passes sweeping surveillance bill after federal ...</a></li>
<li><a href="https://www.parl.ca/DocumentViewer/en/45-1/bill/C-22/first-reading">Government Bill (House of Commons) C-22 (45-1) - First ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50927980">Canada just passed privacy destroying Bill C - 22 , and companies are...</a></li>

</ul>
</details>

**Tags**: `#digital privacy`, `#surveillance law`, `#cybersecurity`, `#technology regulation`, `#VPN`

---

<a id="item-tech-news-5"></a>
### [Redis Confirms 8.4 MB Backup Exfiltration Across 26 Customer Databases](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis confirmed that approximately 8.4 MB of backups from 26 customer databases were exfiltrated. The disclosed volume was limited, but the breach affected 26 customer databases and has renewed scrutiny of credential scope and controls on access to backup data. The available account does not identify the intrusion mechanism, affected services, or remediation status.

hackernews · wondersky · Dec 16, 18:45 · [Discussion](https://news.ycombinator.com/item?id=50923985)

**「Redis package-signing response」** Redis’s disclosure was accompanied by an Open Source package-signing update: the company said none of the official Redis client libraries were affected, and it replaced the previous Open Source signing key with separate signing keys for APT and RPM. This package-distribution response is distinct from the reported exfiltration of customer-database backups.

**「Customer security action」** Because stolen GitHub tokens were used to copy 8.4 MB of backups from 26 customer databases, affected customers should review those backups for sensitive data, audit token activity, and rotate any exposed credentials. Redis reported no confirmed tampering with its software releases, so the demonstrated exposure is unauthorized data access through stolen tokens rather than a confirmed compromise of all Redis deployments.

**「Proposed Credential Restrictions」** One commenter argued that temporary access tokens should be restricted not only by read-versus-write permissions and expiry, but also to the intended data subset—and potentially an expected data volume—so a token cannot download an entire database history. Another commenter praised Redis’s level of incident transparency; these are user opinions, not additional findings about the breach.

<details><summary>References</summary>
<ul>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://vinish.dev/redis-security-incident-github-tokens-26-backups-apt-key">Redis Security Incident: Stolen GitHub Tokens, 26 Exposed ...</a></li>
<li><a href="https://gittrend.io/news/redis-the-database-company-says-an-attacker-took-backups-of-2026-12-17">Redis, the database company, says an attacker took backups of ...</a></li>

</ul>
</details>

**Tags**: `#Redis`, `#security incident`, `#data exfiltration`, `#access control`

---

<a id="item-tech-news-6"></a>
### [Google Ships Gemini Live 1 and Offers Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google announced that Gemini Live 1 \(gemini-live-1\) is globally available for production voice agents in Google AI Studio and the Gemini API. Gemini Live Duplex 1 \(gemini-live-duplex-1\) is available for testing in AI Studio and for building through the Live Interactions API over WebRTC or WebSocket, with asynchronous tool calling and Google Search grounding. The announcement includes no benchmarks or quantified comparisons, so its interaction-quality claims were not independently substantiated in the available material.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**「Background」** Both releases build on Google’s Live API stack, which is designed for low-latency, bidirectional voice and video interactions. Gemini Live 1 is the production-oriented voice-agent model exposed through the Gemini API, while Gemini Live Duplex 1 is a full-duplex audio-visual model on the Live Interactions API that supports simultaneous listening and speaking and can also be accessed in AI Studio.

**「Deployment implications」** The models expand developers’ real-time options: Gemini Live Duplex 1 can listen, see, and speak at the same time, with Google reporting more than 2,000 voices and primary optimization for English. Teams should test latency, feedback, and language-specific quality before deployment: early testers reported audio lagging behind the transcript in AI Studio and microphone/speaker feedback without headphones, while the model card warns that performance, consistency, and voice quality may vary outside English.

**「Mixed Early User Reports」** Early AI Studio experiences were mixed: one tester reported that spoken audio began lagging behind the text transcript after a few minutes, while another reproduced a feedback scenario that appeared to make Gemini talk over itself when using a USB microphone and speakers at maximum volume. Another user&\#x27;s brief test seemed good, but these isolated reports do not constitute a controlled evaluation.

<details><summary>References</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1 - The Keyword</a></li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/live-api">Gemini Live API reference | Gemini Enterprise Agent Platform ...</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-live-duplex-1/">Gemini Live Duplex 1 - Model Card — Google DeepMind</a></li>

</ul>
</details>

**Tags**: `#real-time voice agents`, `#Gemini`, `#developer APIs`, `#tool calling`, `#WebRTC`

---

<a id="item-tech-news-7"></a>
### [Reported iOS Camera Permission Bypass Under CVE-2026-86990](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 7.0/10

A vulnerability report alleges that an iOS app could continue accessing the camera after the user selected “Don’t Allow,” raising a permission-bypass concern tracked as CVE-2026-86990. The supplied account does not describe the exploit mechanics, provide exploitation evidence, or clearly identify affected iOS versions, so the scope, reproducibility, and current patch status remain unestablished from the source material.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**「Background」** iOS is designed to require explicit user permission before an app can use the camera, making “Don’t Allow” an authorization decision rather than a visual preference. Apple’s security-support entry for CVE-2026-86990 says the issue could allow a malicious app to access the camera without user permission and describes the remedy as improved access restrictions; the fix was included in a broader October 26, 2026 security release that addressed at least 329 unique vulnerabilities across Apple’s software updates.

**「Camera denial may be ineffective until systems are patched」** On affected Apple releases, selecting “Don’t Allow” may not stop a malicious third-party app from accessing the camera, so users cannot rely on that choice as a privacy safeguard until they update. Fixes are available in iOS and iPadOS 18.7.11, 26.7.2, and 27.2; macOS Golden Gate 27.2 and Tahoe 26.7.2; and visionOS 27.2.

**「Indicator and patch claims debated」** Commenters debated whether the green camera indicator reliably reflects camera use: a former Apple FaceTime team member said processes with the relevant access could trigger it, while another commenter claimed it is not hardware-driven and linked to Apple’s Secure Enclaves page. One commenter stated that Apple fixed CVE-2026-86990 on October 26, 2026, in iOS and iPadOS 27.2, 26.7.2, and 18.7.11; macOS 27.2 and 26.7.2; and visionOS 27.2, but that patch information and the indicator explanations were not independently verified here.

<details><summary>References</summary>
<ul>
<li><a href="https://9to5mac.com/2026/10/26/apple-addressed-at-least-329-unique-security-vulnerabilities-across-todays-system-updates/">Apple addressed 329 unique security vulnerabilities ... - 9to5Mac</a></li>
<li><a href="https://support.apple.com/content/dam/edam/applecare/images/en_US/otherassets/security/149521.json">support. apple .com/content/dam/edam/applecare/images/en_US...</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-86990">CVE-2026-86990 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://www.tenable.com/cve/CVE-2026-86990">CVE-2026-86990 | Tenable®</a></li>

</ul>
</details>

**Tags**: `#iOS`, `#security vulnerability`, `#privacy`, `#camera permissions`, `#Apple`

---

<a id="item-tech-news-8"></a>
### [Google adds gated Gemini Titanium cyber-defense model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

Google announced Gemini Titanium, a specialized AI model for frontier cyber defense, and is providing it to approved partners through the Fairwind Program’s new Fairwind Beacon tier after additional review. Google says the model has begun deployment in some internal teams and testing with Wiz, Mandiant, and Google’s security operations teams. According to Google, five research groups used it to find and report more than 100 previously unknown vulnerabilities within 48 hours, with the findings entering a responsible-disclosure process; these performance and testing results have not been independently verified, and access remains gated rather than broadly available.

hackernews · acossta · Dec 16, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50921547)

**「Background」** Gemini Titanium is a specialized member of Google’s Gemini model family designed for end-to-end cyber-defense workflows, including vulnerability research and responsible disclosure. It is not an unrestricted public release: access is provided through Fairwind Beacon, a new tier of Google’s Fairwind Program that adds review for approved partners.

**「Vetted access constrains adoption」** Titanium is not a generally available drop-in tool: Google is exposing it through the Fairwind Beacon tier only to approved, additionally vetted partners, so teams outside that program must seek access before evaluating it in production workflows. Google reported that five research groups used it to find and report more than 100 zero-days during a controlled 48-hour test, suggesting a potentially material vulnerability-discovery benefit but not establishing performance outside that selected trial.

**「Community reaction」** Commenters questioned whether the additional review is proportionate to defensive reverse engineering, arguing that quickly analyzing malicious scripts and executables is important for incident response. Others said gated access to specialized cybersecurity models would mainly benefit large, established organizations and leave smaller teams and individual developers with fewer practical options.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>

</ul>
</details>

**Tags**: `#AI cybersecurity`, `#Gemini`, `#foundation models`, `#cyber defense`, `#access governance`

---

<a id="item-tech-news-9"></a>
### [Allstate Reports Continuous AI-Assisted Attacks](https://www.allstate.com/serviceupdate) ⭐️ 7.0/10

Allstate’s service update says the insurer has faced almost continuous attacks using AI tools, leading it to protect affected customers from related financial or coverage losses. The update says Allstate reversed late fees and reinstated expired policies even when the expiration was unrelated to operational disruptions, and it promised to remediate further losses caused by the attack. The available account does not establish a novel attack technique or the attacks’ broader scale, so the AI-enabled characterization should not be treated as evidence of a distinct vulnerability class.

hackernews · deroe · Dec 16, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50921788)

**「Background」** AI-assisted attacks extend a long-standing pattern of automated scanning and exploitation against public-facing systems rather than introducing an entirely new category of threat. Community commenters noted that internet-facing servers have faced persistent bot traffic for decades, while others argued that AI may make these attacks more adaptive; that remains an opinion, not an independently verified finding about the Allstate incident.

**「Operational and customer impact」** Allstate said the AI-fueled attacks disrupted service and prompted it to activate backup plans for claims handling and customer service. To limit customer harm, it reversed late fees and reinstated expired insurance policies, and it said it would remediate any additional losses caused by the attack.

**「What Is New About AI-Assisted Attacks?」** Commenters disagreed over what is genuinely new: some argued that smarter bots and dynamic vulnerability discovery require more adaptive runtime defenses, while others said public-facing systems have faced near-continuous automated attacks for decades and that AI mainly makes the story newsworthy. One commenter credited Allstate with unusual transparency, but claims about widespread Cloudflare bypasses and predicted industry adoption remain participant opinions rather than established facts.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cybersecuritydive.com/news/allstate-metlife-athene-impacted-attacks-insurance/886048/">Allstate, MetLife, Athene all impacted by wave of attacks ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/allstate-admits-ai-driven-cyberattack-170500646.html?fr=sycsrp_catchall">Allstate admits an AI-driven cyberattack led to it taking ...</a></li>
<li><a href="https://www.businessinsider.com/allstate-insurance-ai-cyberattacks-service-tech-outages-2026-12">Allstate Blames AI-Driven Cyberattacks for Service Outages ...</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cyberattacks`, `#bot defense`, `#vulnerability discovery`, `#enterprise IT`

---

<a id="item-tech-news-10"></a>
### [Xiaomi Reports a Low-Voltage GaN Amplifier for 6G](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 7.0/10

Xiaomi disclosed that a paper from its handset RF team, Suzhou Nengxun Gaoneng Semiconductor, and Hong Kong University of Science and Technology was selected for the 72nd IEDM 2026. According to the company, the research presents a wideband, low-voltage GaN power amplifier covering the proposed U6G band of 6.425–7.125 GHz, achieving 57% power-added efficiency and 39 dBm saturated output under continuous-wave testing with a 10 V supply. The result targets the difficulty of operating high-voltage GaN amplifiers from phone power rails, but it remains a company-disclosed research milestone rather than a commercial product, with the paper, test methodology, and independent verification not provided in the source.

telegram · zaihuapd · Dec 16, 13:37

**「Handset Constraints in GaN Power Amplifiers」** Power-added efficiency measures a power amplifier’s RF output relative to the DC power it consumes, making efficiency and supply voltage central constraints for handset designs. The project follows Xiaomi’s radio-frequency team’s first appearance at IEDM 2025 and targets the proposed U6G band \(6.425–7.125 GHz\), with the 2026 paper focused on a 10 V wideband GaN amplifier designed to address the difficulty of using traditional higher-voltage GaN devices in phones.

**「Impact」** The result gives handset and RF-component teams a more integration-ready candidate: the demonstrated two-stage GaN MMIC amplifier operates from 10 V and delivers 39 dBm saturated output, 27 dB typical linear gain, and 57% PAE across the n104 band, easing the power-supply challenge associated with higher-voltage GaN amplifiers. These are chip-level continuous-wave results, so handset makers still need to validate supply-converter integration, thermal behavior, and actual battery savings; the source provides no evidence of a handset design win or mass-production availability.

<details><summary>References</summary>
<ul>
<li><a href="https://compoundsemiconductor.net/article/126084/Extending_low_voltage_GaN_PAs_for_6GHz_handsets">Extending low voltage GaN PAs for 6GHz handsets</a></li>
<li><a href="https://iedm26.mapyourshow.com/8_0/sessions/session-details.cfm?ScheduleID=248">IEEE IEDM 2026 | 19-2 | 0.1-μm Y-gate Low-voltage GaN HEMT ...</a></li>

</ul>
</details>

**Tags**: `#6G`, `#GaN射频功放`, `#射频半导体`, `#IEDM 2026`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Bank Stocks Enter a Bear Market](https://www.cnbc.com/2026/12/16/bank-stocks-fall-for-12-days-as-yield-and-cyber-risks-mount.html) ⭐️ 8.0/10

U.S. bank stocks entered a bear market as the SPDR S&amp;P Bank ETF fell 13% over a record 12-session losing streak, leaving the sector at least 20% below its recent peak amid yield-curve and cybersecurity concerns.

rss · CNBC Finance · Dec 16, 22:44

**「Background」** A narrowing gap between two-year and 10-year Treasury yields can raise banks’ deposit-funding costs while making long-term lending harder, and cyber risks can increase security expenses even when banks are not directly attacked.

**「Impact」** The sell-off is a concern for the broader stock market because banks are economically sensitive; since the bank ETF began in 2005, the S&amp;P 500 rose more than 20% over a 12-month period in only three instances when the bank ETF was negative.

**Tags**: `#Banking Stocks`, `#Bear Market`, `#Interest Rates`, `#Cybersecurity Risk`, `#Economic Growth`

---

<a id="item-finance-news-2"></a>
### [Apple and Micron reach reported $8.5 billion memory deal](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 8.0/10

MacRumors reports that Apple and Micron have agreed to an $8.5 billion deal to produce LPDDR5X memory in Manassas, Virginia, from 2028 for Apple’s future self-designed 5G modems, with production continuing into the next decade.

telegram · zaihuapd · Dec 16, 15:15

**「Background」** The $8.5 billion represents direct purchase commitments rather than a one-time factory investment, expanding an Apple–Micron partnership to supply memory for Apple’s in-house 5G cellular modems from Micron’s Manassas, Virginia, facility starting in 2028.

**「Impact」** The project is expected to support more than 3,100 jobs and require at least $1 billion in Micron expansion, establishing a U.S.-made memory supply for Apple’s future cellular modems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/">Micron and Apple expand partnership with American‑made memory</a></li>
<li><a href="https://www.financialexpress.com/business/apple-micron-sign-8-5-bn-deal-to-make-memory-chips-in-us-4412473/">Apple, Micron sign $8.5 bn deal to make memory chips in US</a></li>

</ul>
</details>

**Tags**: `#苹果`, `#美光`, `#半导体供应链`, `#美国制造`, `#5G调制解调器`

---

<a id="item-finance-news-3"></a>
### [DOJ report alleges political considerations in bank account decisions](https://www.cnbc.com/2026/12/16/jeanine-pirro-jpmorgan-chase-capital-one-debanking-trump.html) ⭐️ 7.0/10

A DOJ report led by U.S. Attorney Jeanine Pirro alleges JPMorgan Chase and Capital One considered customers’ political or religious views when deciding whether to maintain banking relationships, including terminating Trump-related accounts in 2021. Pirro said the 38-page report found no violations of federal law and that any new protections for customers would need to come from Congress.

rss · CNBC Finance · Dec 16, 23:48

**「Background」** The findings revisit JPMorgan and Capital One’s 2021 decisions to terminate Trump-related accounts after the Jan. 6 Capitol attack and follow a 2025 executive order directing regulators to investigate potentially discriminatory debanking.

**「Impact」** Customers at JPMorgan Chase, Capital One, Bank of America, Wells Fargo and TD Bank—particularly small businesses and religious nonprofits—experienced account closures, financial disruptions and lost donations, while the findings increase regulatory and reputational pressure on the lenders.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/16/jeanine-pirro-jpmorgan-chase-capital-one-debanking-trump.html">Pirro slams JPMorgan Chase, Capital One for debanking Trump ...</a></li>

</ul>
</details>

**Tags**: `#debanking`, `#banking regulation`, `#JPMorgan Chase`, `#Capital One`, `#political discrimination`

---

<a id="item-finance-news-4"></a>
### [ByteDance reports Doubao Work growth and enterprise revenue](https://36kr.com/newsflashes/4114327120054018) ⭐️ 7.0/10

At the 2026 Volcano Engine FORCE conference, ByteDance CEO Liang Rubo said Doubao Work had exceeded 12 million daily active users four months after launch and that Doubao Work and Feishu together generated more than RMB 6.5 billion in enterprise annual recurring revenue \(ARR\), a company-reported figure without a product breakdown.

telegram · zaihuapd · Dec 16, 10:47

**「Background」** Doubao Work launched in August 2026, placing the reported user milestone about four months after release. ARR means annual recurring revenue, an annualized measure of current recurring revenue rather than revenue already recognized for the full year; the report did not provide a product split or detailed calculation method.

**「Impact」** For businesses already using Feishu, the integration offers a direct route to adopt Doubao’s AI agents using company documents, spreadsheets, meetings and group chats as context, potentially extending existing Feishu spending to ByteDance’s AI products.

<details><summary>References</summary>
<ul>
<li><a href="https://cn.chinadaily.com.cn/a/202612/16/WS6b225446e4b0e14252fd1e29.html">Seedance 2.6发布、豆包工作上新，字节大模型业务ARR超500亿</a></li>
<li><a href="https://www.pai.com.cn/p/01m7rpfq61xgnhbdvc7tc29jqf">豆 包 工 作 日活突破800 万 企 业 客 户 ARR 超20 亿 元 - 电 商 派</a></li>
<li><a href="https://iot.ofweek.com/2026-09/ART-132200-8110-30705012.html">豆 包 边缘 化 豆 包 - OFweek物联网</a></li>
<li><a href="https://itopmarketing.com/info23271">豆 包 工 作 ，成为字节闭源路线的 商 业 答案？ -TopMarketing...</a></li>

</ul>
</details>

**Tags**: `#字节跳动`, `#豆包`, `#飞书`, `#企业人工智能`, `#ARR`

---