---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 35 items, 11 important content pieces were selected

---

**Technology News**
1. [Ansible Galaxy compromise prompts collection integrity checks](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7: security fixes and classical-crypto response](#item-tech-news-2) ⭐️ 8.0/10
3. [China&\#x27;s First AI Law Draft Enters Legislative Review](#item-tech-news-3) ⭐️ 8.0/10
4. [Cacti authentication bypass allows persistent admin creation](#item-tech-news-4) ⭐️ 8.0/10
5. [Original Morris Worm Source Code Recovered After 38 Years](#item-tech-news-5) ⭐️ 7.0/10
6. [Starlink User-Terminal Hacking and Same-Day TFTP Fix](#item-tech-news-6) ⭐️ 7.0/10
7. [DeepSeek Engineer Essay Sparks Hacker News Debate on Translation and Open Models](#item-tech-news-7) ⭐️ 7.0/10
8. [Linux man-pages maintenance stops amid funding shortfall](#item-tech-news-8) ⭐️ 7.0/10

**Technology Blog**
1. [vime v0.4.0: Faster, More Reliable Distributed RL Training](#item-tech-blog-1) ⭐️ 7.0/10

**Financial News**
1. [AI reversal, oil disruption and Fed hikes marked 2026](#item-finance-news-1) ⭐️ 8.0/10
2. [U.S. Defense Department Removes CXMT From Military Company List](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Ansible Galaxy compromise prompts collection integrity checks](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

The report describes a compromise of Ansible Galaxy, the official registry for Ansible collections and roles, with the attack dated to December 7. Organizations that downloaded collections since then—directly or through a mirror or cache—should verify the integrity of the collections and roles already installed. The supplied material does not identify malicious packages, affected versions, or a remediation process beyond that integrity-checking guidance.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Ansible Galaxy Context」** Ansible Galaxy is the official registry for reusable Ansible collections and roles, which may be installed directly, pulled automatically by CI/CD pipelines, or obtained through mirrors and caches. The breach’s integrity checks therefore need to cover every copy retrieved since December 7, 2026, before affected packages are used to run playbooks.

**「Check installed collections and exposed tokens」** Organizations that installed Ansible collections or roles from Galaxy since December 7, 2026—including through mirrors or caches—must inventory their versions and sources and verify them against trusted artifacts before use, because the registry compromise allowed malicious updates to trusted collections. StepSecurity also reports that recovered attacker uploads targeted Galaxy credentials and users’ GitHub OAuth tokens, so teams should check for credential exposure and rotate or revoke any affected secrets rather than limiting remediation to package integrity.

**「Community response」** One commenter reported that an earlier explanation of how to list installed collections and roles had been removed for an unknown reason, then cross-posted the guidance to the Ansible forum so users could compare installed versions, paths, sources, and dates. Another commenter characterized package-manager repositories as currently among the highest-risk targets, an opinion rather than evidence about this incident specifically.

<details><summary>References</summary>
<ul>
<li>Ansible Galaxy breach: what we know and how to check your collections</li>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://www.stephane-robert.info/en/post/ansible-galaxy-compromised/">Ansible Galaxy breach: what we know and how to check your ...</a></li>

</ul>
</details>

**Tags**: `#supply-chain-security`, `#ansible`, `#package-registry`, `#open-source`, `#security-incident`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7: security fixes and classical-crypto response](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 brings a large batch of bug fixes, including some with security impact; the release notes say that more changes were committed in the 2.5 months since OpenSSH 10.6 than throughout all of 2025. The release also marks the project&\#x27;s initial response to growing uncertainty about classical cryptography, specifically finite-field cryptography and elliptic-curve cryptography in 256-bit prime fields. Because the supplied excerpt cuts off the response details and omits the complete change list, it does not identify the specific vulnerabilities fixed or the concrete cryptographic safeguards implemented.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Earlier OpenSSH release context」** OpenSSH 10.5, covering changes since version 10.4, contained security fixes and smaller bug fixes rather than the unusually large change set associated with 10.7. Version 10.6 subsequently added a critical security workaround for Linux systems using musl libc with PAM disabled, establishing a recent history of security-focused maintenance that 10.7 extends while separately beginning the project’s response to uncertainty in classical cryptography.

**「Upgrade compatibility and patching」** OpenSSH 10.7 operators should audit automation and SSH policies before a broad upgrade: a compatibility analysis reports that \`ssh-keygen\` now defaults to ECDSA P-384 and that signature and key-exchange defaults were reordered, which can alter newly generated keys and break assumptions in scripts. Given the release’s unusually large set of security-impacting fixes, teams should test those compatibility changes and upgrade rather than defer patching solely because of the new defaults.

**「Community discussion」** One commenter welcomed the prospect of leaving compression behind at the SSH layer, arguing that it violated separation of concerns and carried cryptographic drawbacks. Others pointed to an early Ubuntu 24.04 post-quantum-cryptography PPA offering an openssh-pq package based on 10.6p2, asked whether returning to ECDSA could revive nonce-reuse concerns, and sought a smaller modern-only SSH stack; the comments do not resolve those operational questions.

<details><summary>References</summary>
<ul>
<li>OpenSSH: Release Notes</li>
<li><a href="https://www.openssh.org/releasenotes.html">OpenSSH : Release Notes</a></li>
<li><a href="https://dev.to/chenyuan20509/openssh-107-changed-ssh-keygens-default-to-ecdsa-p-384-what-breaks-in-scripts-configs-and-1a02">OpenSSH 10.7 Changed ssh-keygen&#x27;s Default to ECDSA P-384 ...</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#network security`, `#cryptography`, `#post-quantum cryptography`, `#software infrastructure`

---

<a id="item-tech-news-3"></a>
### [China&\#x27;s First AI Law Draft Enters Legislative Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China&\#x27;s Artificial Intelligence Law draft was submitted for its first review at the 26th meeting of the Standing Committee of the 14th National People&\#x27;s Congress on December 28. The six-chapter, 81-article proposal covers AI development, governance, and international cooperation while leaving room for sector-specific application rules. It would establish a coordinated mechanism, lifecycle-wide safety risk controls, tiered and categorized oversight, and an adaptable regulatory system, with legal liability specified for failures to fulfill safety obligations or for conduct causing risks or serious consequences; it remains a draft rather than enacted law.

telegram · zaihuapd · Dec 28, 08:18

**「Legislative status and scope」** The document was submitted for the first reading of the 14th National People’s Congress Standing Committee’s 26th meeting, so it remains a draft rather than enacted law. Its 6 chapters and 81 articles set out a general governance framework while reserving room for sector-specific application rules; the supplied report gives no adoption schedule or implementation timetable.

**「Compliance impact」** If enacted, organizations developing or deploying AI in China would need to prepare for lifecycle risk controls and potentially sector-specific duties under the proposed tiered regulatory system, with legal liability for failures to meet safety obligations. The text is still a first-review draft, so final requirements, enforcement dates, and implementation details remain unresolved and should be monitored before compliance programs are changed.

<details><summary>References</summary>
<ul>
<li>构建安全风险防治体系，中国人工智能法草案提请初次审议_新浪财经_新浪网</li>
<li>人工智能法草案提请审议，发展和治理并重|法律|智能体|人大常委会法制_网易订阅</li>
<li>AI法草案交人大初審 倡建分級分類監管 - 20261229 - 中國 - 每日明報 - 明報新聞網</li>

</ul>
</details>

**Tags**: `#人工智能监管`, `#中国立法`, `#AI安全治理`, `#科技政策`

---

<a id="item-tech-news-4"></a>
### [Cacti authentication bypass allows persistent admin creation](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti versions 1.2.0 through 1.2.31 are reportedly vulnerable to a 9.8-rated authentication bypass that can let an unauthenticated attacker create a permanent administrator account when nginx forwards requests to PHP-FPM without first checking whether the requested file exists. The issue, tracked as GHSA-qpc4-4j9q-wc9g, has public proof-of-concept code but no fixed release at publication; researchers reproduced it under specific configurations, while no confirmed attacks or assigned CVE were reported. Administrators should restrict access, add file-existence checks for PHP locations or set cgi.fix\_pathinfo=0, and review Cacti accounts and SNMP strings for unauthorized changes.

telegram · zaihuapd · Dec 28, 13:57

**「Why the Cacti admin-creation bypass works」** The bypass stems from an nginx/PHP-FPM deployment pattern rather than a change in Cacti&\#x27;s own authentication logic: if the PHP location forwards requests to PHP-FPM without first checking that the requested file exists, and PHP&\#x27;s cgi.fix\_pathinfo is set to 1, appended path segments are parsed as PATH\_INFO and a request can be steered into an existing Cacti PHP entry point without a login \(tool-1-1, tool-1-3\). The advisory rates the exposure 9.8 for Cacti 1.2.0 through 1.2.31 and identifies three nginx configurations that block it, recommending a file-existence check on the PHP location, setting cgi.fix\_pathinfo=0, restricting access, and reviewing Cacti administrator accounts and SNMP strings \(tool-1-2\). It has so far been reproduced only in a laboratory, with no confirmed attacks, no assigned CVE, and tracking under GHSA-qpc4-4j9q-wc9g \(tool-1-2\).

**「Immediate mitigation required」** Cacti 1.2.0–1.2.31 deployments using nginx with PHP-FPM that does not check whether requested PHP files exist are exposed to unauthenticated creation of a persistent administrator account; proof-of-concept code is already public. Because no fixed version is currently available, operators should restrict access, configure nginx to verify file existence before forwarding requests, set cgi.fix\_pathinfo=0, and audit existing administrator accounts for unauthorized additions. No confirmed exploitation had been reported, so the public code establishes a credible risk rather than evidence that a specific installation was compromised.

<details><summary>References</summary>
<ul>
<li>Cacti Auth Bypass Creates Admin Account (GHSA-qpc4-4j9q-wc9g) | Ostorlab</li>
<li>Cacti advisory describes an unauthenticated administrator bypass in versions 1.2.0 through 1.2.31 behind nginx and PHP-FPM | ForeThreat</li>
<li>Cacti Authentication Bypass: Exposure and Fix (Video) - Phoenix Security</li>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>
<li><a href="https://siberhavadis.com/siber-guvenlik-haber/cacti-ghsa-qpc4-4j9q-wc9g-nginx-kimlik-dogrulamasiz-yonetici/">Cacti Güvenlik Açığı GHSA - qpc 4 - 4 j 9 q - wc 9 g | Siber Havadis</a></li>

</ul>
</details>

**Tags**: `#Cacti`, `#nginx`, `#PHP-FPM`, `#认证绕过`, `#安全漏洞`

---

<a id="item-tech-news-5"></a>
### [Original Morris Worm Source Code Recovered After 38 Years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

According to a Stratosphere investigation, the original source code of the Morris Worm has been recovered and released after 38 years. The accessible archive gives security researchers and historians the 1988 malware implementation to examine directly rather than relying only on contemporary reports and papers.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Historical context」** The Morris worm was Robert Tappan Morris’s self-replicating program, released from MIT in 1988 and remembered for disrupting networked systems. A floppy disk containing its source code was already preserved at the Computer History Museum; according to the recovery project, the later investigation led to an Internet Archive release of the original source code, binaries, and related files.

**「A primary artifact for historical analysis」** The release gives malware researchers and historians a primary artifact for checking or correcting incomplete and inaccurate accounts of the 1988 incident, rather than relying only on reconstructed descriptions. Analyses of the worm can now distinguish behavior supported by the recovered implementation from later secondary claims.

**「Community Discussion」** Commenters linked the Internet Archive copy and pressed the author to clarify whether Robert T. Morris, the worm’s namesake, had been contacted. They also questioned who supplied the investigation’s archives and whether they were disclosed with authorization, while criticizing the article as AI-bloated and incomplete.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm&#x27;s original source code, after ...</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm&#x27;s original source code, after ...</a></li>

</ul>
</details>

**Tags**: `#malware history`, `#source-code archaeology`, `#computer security`, `#Morris Worm`

---

<a id="item-tech-news-6"></a>
### [Starlink User-Terminal Hacking and Same-Day TFTP Fix](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

A 40C3 talk examines the compromise of a Starlink user terminal, the vulnerability-disclosure process, and the resulting remediation by SpaceX. According to a commenter citing roughly 34:30 in the recording, SpaceX fixed the affected TFTP daemon on the same calendar day the researchers submitted their report. The supplied excerpt does not specify the terminal model, software versions, vulnerability mechanism, CVE, or whether the reported hardening was independently verified.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Technical context」** The target is the Starlink user terminal, commonly called Dishy, and its sxtftpd TFTP service; the flaw presented was CVE-2026-90478, a stack overflow in that component. Researchers Georg Felber and Johannes Berndorfer demonstrated at 40C3 that chaining the overflow with a separate Linux io\_uring vulnerability, CVE-2025-40364, yielded root access on the terminal from the local network.

**「Reduced terminal exposure」** The reported vulnerability allowed remote code execution on a Starlink Dishy terminal without physical access, but SpaceX shipped a fix on the same day it was notified in March 2026, substantially shortening the exposure window. Users should verify that their terminals received the fix because the available reporting confirms that a patch was shipped but does not establish that every exposed unit was already updated.

**「Community Reaction」** One commenter says SpaceX paid a $100,000 bounty and flew two students to Redmond to help harden the broader stack with PAC, MDWE, and seccomp; those details are anecdotal rather than independently confirmed here. Another commenter questions why the researchers informed SpaceX instead of Ukrainian defenders, highlighting disagreement over disclosure priorities without establishing the researchers’ reasoning.

<details><summary>References</summary>
<ul>
<li>Starlink User Terminal (Dishy) sxtftpd Stack Overflow (CVE-2026-90478) Chained with Linux io_uring CVE-2025-40364 for Local-Network Root (Patched)</li>
<li>Researchers demo remote root exploit of a Starlink dish at 40C3 | MLQ.ai</li>
<li><a href="https://www.kucoin.com/news/flash/spacex-patches-starlink-terminal-exploit-months-before-public-demo">SpaceX Patches Starlink Terminal Exploit Months ... - KuCoin</a></li>
<li><a href="https://cryptonews.net/news/security/33958068/">SpaceX patched Starlink terminal exploit months before ...</a></li>

</ul>
</details>

**Tags**: `#Starlink`, `#embedded security`, `#vulnerability research`, `#network protocols`, `#responsible disclosure`

---

<a id="item-tech-news-7"></a>
### [DeepSeek Engineer Essay Sparks Hacker News Debate on Translation and Open Models](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

An essay titled &quot;Inside the Mind of a DeepSeek Engineer,&quot; hosted on fredgao.com and submitted to Hacker News by user airhangerf15 in late December 2026, was circulated as an insider-style account of how DeepSeek approaches artificial intelligence development. It is a single personal perspective rather than an official DeepSeek statement or a shipped capability, and the source listing supplies no excerpt, so specific technical claims about training, open-weight releases, or compute cannot be confirmed here. The discussion it triggered centered on three things: whether open models good enough to run simple tasks on ordinary local hardware could shift work away from large data centers, whether the attached English translation is faithful to the Chinese original, and how a passage describing a human &quot;golden age&quot; should be read.

hackernews · airhangerf15 · Dec 28, 19:51 · [Discussion](https://news.ycombinator.com/item?id=51093131)

**「Background」** Fred Gao introduced and translated a year-end essay by DeepSeek engineer Liu Shengyu, who writes GPU kernels—the small programs that perform the heavy mathematical work inside AI models. Liu discusses the China-US AI race and humanity’s future while describing coding agents moving from side tasks into design and implementation work he previously handled by hand.

**「Practical implications for model evaluators」** The essay frames AI progress through infrastructure and kernel engineering while presenting open-model development as both a technical and political choice. Because it is an engineer’s perspective rather than a product release or independent benchmark, teams should treat it as strategic context and separately validate model performance, hardware requirements, and compatibility before changing their development stack.

**「Open Models, Translation, and Geopolitical Framing」** Commenters disagreed on what the essay actually argues: Xunjin argued that open models need to succeed because they are a matter of human resources, and that models capable of running simple tasks on local machines would let small and medium communities rely less on large data centers, while sivanmz read the &quot;golden age&quot; passage as the voice of someone waiting for US forces to attack across the Pacific and asked whether it reflects brainwashing, a country-wide belief, or propaganda. On the translation, dwohnitmok noted that the Chinese original 我很开心，有种人类黄金时代的错觉 explicitly calls the golden age an illusion, caminante-blanco called the attached English version opinionated and shared a more literal Gemini rendering, and Eextra953 contrasted the essay favorably with Anthropic engineers&\#x27; Twitter remarks about allowing Claude to kill in some cases.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer">Inside the Mind of a DeepSeek Engineer - by Fred Gao</a></li>
<li><a href="https://intelligentartifact.com/posts/inside-the-mind-of-a-deepseek-engineer/">Inside the Mind of a DeepSeek Engineer — Fred Gao</a></li>
<li>Inside the Mind of a DeepSeek Engineer - by Fred Gao</li>
<li>Inside the Mind of a DeepSeek Engineer - Australia News Beep</li>
<li>DeepSeek engineer who delivered V4.1 attention kernel publishes essay backing open-source AI — The Factum</li>

</ul>
</details>

**Tags**: `#DeepSeek`, `#AI engineering`, `#open-source models`, `#machine learning systems`, `#AI culture`

---

<a id="item-tech-news-8"></a>
### [Linux man-pages maintenance stops amid funding shortfall](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

The report says the Linux man-pages project has stopped maintenance because it lacks funding, leaving developers and system administrators without regular documentation updates, corrections, and new pages. The supplied material does not identify a replacement maintainer, a funding arrangement, or a timetable for resuming work, and it does not say that existing manual pages have been removed.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Project history and scope」** Linux man-pages is the canonical upstream source for manuals covering Linux system calls, library interfaces, and user-space conventions, and its documentation is shipped or used by essentially every Linux distribution. Michael Kerrisk maintained the project from 2004 to 2021 before Alejandro Colomar succeeded him and became responsible for both man-pages and the related shadow utilities.

**「Practical impact」** Existing Linux man pages remain available online, but the end of maintenance means developers and administrators should not assume their coverage of Linux, kernel, and POSIX behavior will track new interfaces or fixes. Teams relying on the pages for version-specific behavior should verify critical commands against current kernel documentation and test results rather than treating the archived text as authoritative.

**「Maintainer continuity and AI」** SEJeff noted that Michael Kerrisk maintained the project from 2004 to 2021 and described the halt as a major loss, emphasizing the continuity and scale of past contributions. On whether AI could substitute for human documentation work, wqtz linked the funding problem to layoffs among documentation engineers, while NordSteve reported that a Claude-assisted project produced useful material mixed with disorganized or inaccurate content and required substantial human guidance.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://lwn.net/Articles/1116771/">A pause for man-pages maintenance - lwn.net</a></li>
<li><a href="https://fosswire.org/news/linux-man-pages-maintainer-alejandro-colomar-pauses-work-as">Linux man-pages maintainer Alejandro Colomar pauses work as ...</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#man-pages`, `#open-source funding`, `#documentation`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vime v0.4.0: Faster, More Reliable Distributed RL Training](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** In RL post-training, wall-clock time is dominated by rollout generation and by keeping inference engines aligned with fresh policy weights — costs that grow with model size, cluster size, and response length. vime v0.4.0, released with the vLLM team, targets that overhead while adding consistency and recovery tooling.

**「Solution」** Rollout scheduling, scoring, and filtering now run across Ray nodes, with a global scheduler assembling batches from completed sample groups; on 2×16 NPUs running GRPO on Qwen3.5-35B-A3B, rollout time per step fell 15.15% and end-to-end throughput rose 19.22% versus a single worker, aided by PipelineRL retaining KV cache across weight updates. Sparse delta sync sends only changed values and their indices, cutting average payload per update 99.33% \(56.87 to 0.38 GiB\) and synchronization time 60.2% \(31.63 to 12.58 s\) on Qwen3-30B-A3B, though the benchmark covers only three updates after the initial sync and transfers are unpacked. The authors verified sparse sync against a full checkpoint from the same step, matching token sequences, per-token log probabilities, and finish reasons. Online-trained DSpark and EAGLE3 drafts adapt as the policy evolves: DSpark at k=3 cut mean rollout time 2.02× and end-to-end step time 1.21× on 8 GPUs, while an online EAGLE3 draft&\#x27;s acceptance-rate gap over a frozen draft widened from 3.7 to 8.3 percentage points across 30 GRPO rounds. Weight Checker, Trace Replay, score centering, request-level abort/resumption, engine restart, checkpoint rollback, native Ascend NPU support, and ROCm CI round out the release.

**「Takeaway」** The author&\#x27;s central claim is that RL post-training is bottlenecked by rollout, weight movement, and correctness drift rather than by the optimizer, and that attacking all three together yields larger gains than any single optimization. The evidence is self-reported and some measurements are narrow, but the design patterns transfer to other vLLM-based RL stacks.

**Tags**: `#reinforcement learning systems`, `#distributed LLM inference`, `#speculative decoding`, `#weight synchronization`, `#vLLM`

---

## Financial News

<a id="item-finance-news-1"></a>
### [AI reversal, oil disruption and Fed hikes marked 2026](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

CNBC’s year-end review found that the S&amp;P 500 rose more than 20% from March lows to a record close of 7,818.93 on Oct. 6 before a November correction as concern about AI spending grew; Nvidia was down 24% for the year through Dec. 24. The Iran war cut Strait of Hormuz shipping nearly 96% by Dec. 20, according to CNBC analysis, while inflation above the Fed’s 2% target prompted two rate hikes that lifted its benchmark range to 4.00%-4.25%.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** Before the year-end review, the S&amp;P 500 had reached a record close of 7,818.93 on Oct. 6 amid shifting AI enthusiasm, the Iran war had disrupted Strait of Hormuz traffic since late February, and the Fed under Chair Kevin Warsh had raised rates in September and December to a 4.00%-4.25% range.

**「Impact」** U.S. gasoline rose from $2.98 a gallon in late February to $3.98 by late March before easing to $3.35 on Christmas Eve, still 50 cents above a year earlier, according to AAA.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html">From AI bets to oil shocks: Turbulent 2026 in six charts - CNBC</a></li>
<li><a href="https://news.mydosti.com/index.php/2026/09/16/federal-reserve-hikes-key-rate-for-1st-time-in-3-years-defying-trump-demands-for-a-cut/">Federal Reserve hikes key rate for 1st time in 3 years... | MyDosti News</a></li>
<li><a href="https://www.dallasfed.org/research/economics/2026/0320">What the closure of the Strait of Hormuz means for the global ...</a></li>

</ul>
</details>

**Tags**: `#year-end market review`, `#Federal Reserve policy`, `#AI investment`, `#oil market disruption`, `#S&amp;P 500`

---

<a id="item-finance-news-2"></a>
### [U.S. Defense Department Removes CXMT From Military Company List](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

The U.S. Defense Department removed ChangXin Memory Technologies \(CXMT\) from the Section 1260H list of Chinese military companies to comply with an Aug. 18 D.C. Circuit ruling, but the notice preserves the possibility of relisting CXMT on other or additional grounds.

telegram · zaihuapd · Dec 29, 01:50

**「Background」** ChangXin Memory Technologies \(CXMT\) was previously on the Pentagon’s 1260H list of “Chinese military companies,” last published on June 10; the removal follows the D.C. Circuit’s August 18 ruling in Hesai Technology v. Department of Defense and leaves open relisting on other or additional grounds.

**「Impact for CXMT」** For CXMT and U.S. defense suppliers that rely on its chips, removal eliminates the 1260H listing-related barrier to Pentagon procurement, but the “without prejudice” notice leaves renewed restrictions possible if the chipmaker is relisted.

<details><summary>References</summary>
<ul>
<li><a href="https://casrai.org/news/pentagon-removes-cxmt-1260h-list-2026">Pentagon Drops CXMT From 1260 H Military List — CASRAI</a></li>
<li><a href="https://www.reuters.com/technology/us-removes-cxmt-pentagons-list-chinese-military-companies-notice-shows-2026-12-28/">US removes CXMT from Pentagon&#x27;s list of Chinese military ...</a></li>
<li><a href="https://money.usnews.com/investing/news/articles/2026-12-28/us-removes-cxmt-from-pentagons-list-of-chinese-military-companies-notice-shows">US Removes CXMT From Pentagon&#x27;s List of Chinese Military ...</a></li>

</ul>
</details>

**Tags**: `#长鑫存储`, `#1260H名单`, `#美国国防部`, `#半导体`, `#法院判决`

---