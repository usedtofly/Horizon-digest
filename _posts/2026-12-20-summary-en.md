---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20
lang: en
---

> From 28 items, 9 important content pieces were selected

---

**Technology News**
1. [OpenAI Reports Models Writing Etched Kernels at 97% Roofline](#item-tech-news-1) ⭐️ 8.0/10
2. [Audio representations of code for blind developers](#item-tech-news-2) ⭐️ 7.0/10
3. [1Password Ends Corporate Linux Use After Breach](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic Restricts Claude’s Next-Generation Pretraining Research](#item-tech-news-4) ⭐️ 7.0/10
5. [NVIDIA Board Explains Huang’s CEO Reinstatement](#item-tech-news-5) ⭐️ 7.0/10
6. [Fudan develops 5 cm edible “noodle battery” for implant power](#item-tech-news-6) ⭐️ 7.0/10
7. [Microsoft Tightens Windows Driver Signing Requirements](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenAI Introduces ChatGPT Intelligent UI Concept](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [New bank and insurer complaint deadlines](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI Reports Models Writing Etched Kernels at 97% Roofline](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI reported that, after receiving Etched architecture documentation, one of its models wrote a Kimi-K3 Gated MLA inference kernel from scratch and optimized it to 97% of the roofline within 28 hours, despite not having previously encountered the architecture. In separate runs, OpenAI said the model spent 30 hours improving prefill throughput on an already tuned Kimi-K3 by 14.2%, with output cosine similarity above 0.999; DeepSeek-V3.1 671B decoding improved by 27%, 49%, and 116% at concurrency levels 1, 16, and 256, respectively, while a Kimi KDA decode kernel improved by 21.25% at concurrency 8. These results come from a single OpenAI–Etched collaboration, and the supplied account does not establish the model’s generalization or provide independent validation.

telegram · zaihuapd · Dec 19, 04:18

**「Background」** These results concern architecture-specific inference kernels: prefill processes the prompt, decode generates output tokens, and throughput gains vary with the chip, model, and concurrency level. The 97% figure means the Kimi-K3 kernel reached 97% of its estimated performance ceiling, not that end-to-end inference became 97% faster; OpenAI says the model had not previously encountered the Etched architecture.

**「Deployment impact」** The case gives developers targeting Etched a concrete proof of concept for using models to optimize kernels for previously unseen hardware, with OpenAI reporting 14.2% higher single-chip prefill throughput and 27%–116% higher DeepSeek-V3.1 671B decode throughput at concurrency levels from 1 to 256. Because Etched was still transitioning from testing toward mass production, teams should treat these architecture-specific results as experimental and benchmark the kernels on production silicon and their own traffic patterns before deployment.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/faster-inference-with-etched/">From better models to faster inference with Etched | OpenAI</a></li>
<li><a href="https://www.unite.ai/openai-models-optimize-inference-on-unfamiliar-etched-hardware/">OpenAI Models Optimize Inference on Unfamiliar Etched ...</a></li>
<li><a href="https://explainx.ai/blog/openai-etched-kimi-k3-kernel-97-percent-roofline-28-hours-inference-december-2026">OpenAI Etched Kernel: 97% of Roofline in 28 Hours | explainx ...</a></li>

</ul>
</details>

**Tags**: `#AI代码生成`, `#推理优化`, `#芯片内核`, `#LLM智能体`, `#OpenAI`

---

<a id="item-tech-news-2"></a>
### [Audio representations of code for blind developers](https://quin.fyi/posts/what-code-looks-like.html) ⭐️ 7.0/10

The article examines how programming can be made perceivable to blind developers through audio-based representations of code, using concrete examples of hearing program structure. It presents an exploratory approach rather than a shipped tool, standard, or independently validated breakthrough, and the supplied material provides no adoption or performance measurements.

hackernews · mwcampbell · Dec 19, 14:10 · [Discussion](https://news.ycombinator.com/item?id=50965110)

**「Background」** Code sonification maps properties of a program to audible signals, making code-related information perceivable without viewing the source text. First-person accounts of learning to code without sight and of the tools used in everyday software work document that blind programmers already rely on nonvisual workflows, so the post explores an additional representation within an established accessibility practice.

**「Practical impact」** Blind developers and organizations evaluating audio representations of code should treat them as an additional interface rather than a replacement for established accessible tooling: Emacspeak already provides a speech interface integrated with Emacs, while a Stack Overflow discussion identifies continuing gaps in debug consoles, plugins, and documentation areas. Pilots should test the complete development workflow and audio intelligibility instead of assuming code sonification alone removes access barriers.

**「Community discussion」** Commenters who listened to the examples reported difficulty understanding the audio even when slowed to 0.25x, with one attributing the degradation to sampling-rate distortion and asking for higher-fidelity versions. Another commenter connected the approach to T. V. Raman’s Emacspeak, which used heavily compressed speech and was viewed as having applicability beyond programming.

<details><summary>References</summary>
<ul>
<li><a href="https://medium.com/@victor.ekwueme/my-journey-from-learning-to-code-without-sight-to-empowering-the-next-generation-of-blind-4f88aaeb57d8">My journey from learning to code without sight to empowering ...</a></li>
<li><a href="https://blindpenguincoder.com/blind-programmer-blueprint-how-i-code-and-why-it-matters/">Blind Programmer Blueprint: How I Code and Why It Matters</a></li>
<li><a href="https://stackoverflow.com/questions/118984/how-can-you-program-if-youre-blind">accessibility - How can you program if you&#x27;re blind ? - Stack Overflow</a></li>
<li><a href="https://grokipedia.com/page/emacspeak">Emacspeak — Grokipedia</a></li>

</ul>
</details>

**Tags**: `#accessibility`, `#blind-developers`, `#code-sonification`, `#assistive-technology`, `#multimodal-computing`

---

<a id="item-tech-news-3"></a>
### [1Password Ends Corporate Linux Use After Breach](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

1Password will stop using Linux devices for corporate work after a breach linked to a fake job interview and a developer’s corporate Linux device. The company is also tightening remote access by technically blocking inbound connections to corporate devices, a restriction previously imposed only by company policy. The available report lacks enough forensic detail to establish the full scope of credential exposure or whether equivalent weaknesses affected other operating systems.

hackernews · taubek · Dec 19, 15:15 · [Discussion](https://news.ycombinator.com/item?id=50965782)

**「Background」** 1Password’s postmortem says the attacker first targeted a developer through a fake job interview, then used a stolen GitHub token to bypass code review and steal customer account records. The company had already prohibited inbound remote connections to corporate devices by policy, but the restriction was not technically enforced, exposing the endpoint-control gap behind its response.

**「Endpoint-policy impact」** 1Password is converting two previously weak points into enforced controls: inbound remote connections to corporate devices are now technically blocked, and Linux work machines must run the full security stack, while the company is moving away from Linux for corporate work. Administrators and developers relying on Linux endpoints should therefore verify that remote-access paths are blocked and that endpoint-management coverage is complete before continuing to use those devices for company work.

**「Commenters Question Enforcement and Linux Management」** SoftTalker argued that the central failure was allowing inbound remote connections despite a prohibition on them, while mbac32768 said managing corporate Linux endpoints is substantially harder than managing Macs. nbf\_1995 questioned why corporate-device credentials were present on a personal machine, noting that similar SSH-based access could also reach Macs or WSL environments.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html">1Password Hack Began With a Fake Job Interview and Led to ...</a></li>
<li><a href="https://uk.pcmag.com/password-managers/169081/1password-traces-hack-to-developer-scammed-by-fake-job-interview">1Password Traces Hack to Developer Scammed by Fake Job Interview</a></li>
<li><a href="https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html">1Password Hack Began With a Fake Job Interview and Led to ...</a></li>

</ul>
</details>

**Tags**: `#1Password`, `#Linux endpoint security`, `#breach response`, `#device management`, `#social engineering`

---

<a id="item-tech-news-4"></a>
### [Anthropic Restricts Claude’s Next-Generation Pretraining Research](https://www.anthropic.com/news/expanding-safeguards-ai-research) ⭐️ 7.0/10

Anthropic announced that, beginning with the next-generation Opus model, Claude will not assist research into large-model pretraining data, tokenizers, model architectures, optimizers, or scaling. The restriction will be visible to users: in-app requests will automatically fall back to earlier Claude models, while API developers can opt in. Most reinforcement-learning and kernel-engineering work remains unaffected for now, although Anthropic expects future restrictions that may also cover reinforcement learning. Anthropic also says it has adjusted the training of publicly available models since Claude Fable 5.2 so they do not substantially exceed Claude Opus 5.5 in this area; non-large-model programming and machine-learning work and internal research models remain outside the restriction.

telegram · zaihuapd · Dec 19, 02:45

**「Background」** Anthropic says it has already adjusted the training of public models since Claude Fable 5.2 was released, with the aim of keeping models in this area from substantially exceeding Claude Opus 5.5. Its new safeguard targets pretraining—the first stage of building an LLM—and begins with the next Opus model, rather than prohibiting Claude-assisted work across all AI research.

**「Pretraining requests face routing changes」** Under Anthropic&\#x27;s announced policy, requests involving large-language-model pretraining research will be visibly blocked starting with the next Opus model. In Anthropic&\#x27;s apps, blocked work will automatically fall back to an earlier Claude model, while API developers can explicitly opt in; affected teams should verify model routing and account for the different model used when validating results.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#AI安全`, `#大模型预训练`, `#模型能力限制`

---

<a id="item-tech-news-5"></a>
### [NVIDIA Board Explains Huang’s CEO Reinstatement](https://yro.slashdot.org/story/26/12/19/018254/nvidias-board-tells-congress-it-had-to-bring-jensen-huang-back) ⭐️ 7.0/10

NVIDIA’s board told Sen. Buck in a letter that it brought Jensen Huang back as CEO after his November 11 resignation because it had no clear successor and was concerned about the company’s prospects without him. The board said it contacted the Trump administration the next day, discussed the transition with the national intelligence director and Treasury Secretary Bessent from November 12–16, and decided on November 22 to reinstate Huang after receiving assurance from Vice President Vance’s national-security adviser that the move posed no national-security risk. The brief secondary account does not reproduce the board letter or provide further corroboration, so its precise wording and the reported one-day reversal remain unverified.

telegram · zaihuapd · Dec 19, 05:34

**「The 11-day CEO transition」** The episode unfolded over 11 days: Jensen Huang resigned on November 11, and NVIDIA’s board decided on November 22 to reinstate him after discussions with senior Trump administration officials. The New York Times and CBS News reported that the board’s letter to Senator Cory Booker documented those contacts, providing the context for congressional scrutiny of the reinstatement and its national-security implications.

**「Impact」** For NVIDIA customers and investors, the immediate effect is continued CEO continuity rather than a resolved succession issue: the board restored Huang after a one-day absence because it said no obvious successor was available, leaving NVIDIA dependent on its founder while the reported national-security scrutiny creates a governance overhang. Long-term users should therefore treat executive succession and national-security governance as ongoing vendor risks rather than assume the reversal closed the matter.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/18/technology/nvidia-board-congress-letter-jensen-huang.html">Nvidia’s board tells Congress it had to bring Jensen Huang ...</a></li>
<li><a href="https://www.cbsnews.com/news/nvidia-board-jensen-huang-rehired-talks-trump-administration/">Nvidia board offers Congress new details on why Jensen Huang ...</a></li>
<li><a href="https://www.nytimes.com/2026/11/12/technology/nvidia-jensen-huang.html">Jensen Huang Resigns From Nvidia After Affairs - The New York...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/16/jensen-huang-admits-to-yet-more-affairs-are-nvidias-troubles-mounting">Jensen Huang admits to yet more affairs: Are Nvidia ’s troubles...</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#Jensen Huang`, `#CEO succession`, `#AI chips`, `#US government`

---

<a id="item-tech-news-6"></a>
### [Fudan develops 5 cm edible “noodle battery” for implant power](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 7.0/10

Fudan University researchers developed a swallowable “B-noodle” battery prototype that uses gastric fluid as an electrolyte to supply short-term power to implanted devices. Each 5-centimeter strand stores 11 milliwatt-hours—about 18 times the reported daily energy requirement of devices such as pacemakers—but is expected to operate for only about 24 hours because of gastrointestinal movement and digestive fluids. Tests in rodents and pigs found no observed adverse reactions, but the prototype is not ready for humans: its zinc content is near the safe-intake limit, testing lasted only 30 days, and implanted devices may require years or decades of reliable operation.

telegram · zaihuapd · Dec 19, 11:44

**「Concept and Constraints」** The “B-noodle” applies zinc-battery chemistry in a swallowable form, using gastric fluid as the electrolyte. Its intended benchmark is an implanted device such as a pacemaker: although one 5-centimeter cell stores 11 milliwatt-hours—about 18 times a daily requirement—the prototype has been tested for only 30 days in rodents and pigs, leaving the years-to-decades longevity needed for clinical use unresolved.

**「Potential for implant power」** For developers of pacemakers and nerve stimulators, the 1-millimeter-diameter B-noodle provides a promising prototype: it can deliver more than 11 milliwatt-hours per day—up to 18 times the requirements of major clinical implant electronics—and magnetically connect to a designated device despite gastrointestinal motion. It is not ready for human use, however: testing lasted only 30 days and the zinc dose is near the human safety limit, so development must demonstrate long-term safety, reduce zinc exposure, and validate reliable connections with each target device.

<details><summary>References</summary>
<ul>
<li><a href="https://www.science.org/doi/10.1126/science.aec8672">Eating battery noodles for in-body power | Science</a></li>
<li><a href="https://www.science.org/doi/pdf/10.1126/science.aec8672?download=true">Eating battery noodles for in-body power - AAAS</a></li>

</ul>
</details>

**Tags**: `#可摄入电池`, `#植入式医疗设备`, `#能量存储`, `#生物医学工程`

---

<a id="item-tech-news-7"></a>
### [Microsoft Tightens Windows Driver Signing Requirements](https://techcommunity.microsoft.com/blog/hardware-dev-center/driver-certification-requirements-are-changing-attestation-signing-for-testing-w/4583417) ⭐️ 7.0/10

Microsoft plans to require production drivers for retail Windows devices to pass Hardware Lab Kit \(HLK\) testing and receive Windows Hardware Compatibility Program \(WHCP\) signing beginning in the second half of 2027, limiting Attestation signing to testing and pre-release validation. In the first half of 2028, Microsoft will phase out Attestation signing for non-PnP software drivers, with new partners beginning the transition in the second half of 2027. Already signed and installed drivers will remain unaffected, while Microsoft has not yet determined how retail devices will treat Attestation-signed drivers in the future.

telegram · zaihuapd · Dec 19, 13:16

**「Windows driver certification paths」** Windows driver certification separates hardware-lab testing from signature issuance: HLK testing is the test stage, WHCP signing is the certification path for retail devices, and Attestation is a separate signing route previously available for certain drivers. This distinction explains Microsoft&\#x27;s change, which moves production drivers onto the combined HLK/WHCP route while retaining Attestation temporarily for testing and prerelease validation.

**「Action for driver vendors and OEMs」** Driver vendors and OEMs/ISVs should inventory attestation-signed drivers in factory images and update channels, then plan to route retail-production drivers through HLK testing and WHCP signing beginning in the second half of 2027; attestation signing will remain available for testing and pre-release validation. For non-PnP software drivers, the reported migration guidance recommends packaging them as Primitive Drivers and running applicable HLK Studio tests before attestation signing is gradually phased out in the first half of 2028, while treatment of existing attestation-signed retail drivers remains unsettled.

<details><summary>References</summary>
<ul>
<li><a href="https://techcommunity.microsoft.com/blog/hardware-dev-center/driver-certification-requirements-are-changing-attestation-signing-for-testing-w/4583417">Driver Certification Requirements Are Changing: Attestation ...</a></li>
<li><a href="https://windowsforum.com/news/microsoft-plans-hlk-testing-and-whcp-certification-for-retail-windows-drivers-in-2027.457666/">Microsoft Plans HLK Testing and WHCP Certification for Retail ...</a></li>

</ul>
</details>

**Tags**: `#Windows 驱动`, `#WHCP`, `#硬件兼容性`, `#驱动签名`

---

<a id="item-tech-news-8"></a>
### [OpenAI Introduces ChatGPT Intelligent UI Concept](https://openai.com/index/how-we-built-intelligent-ui/) ⭐️ 7.0/10

OpenAI presented Intelligent UI, a proposed ChatGPT capability in which the model generates an interface tailored to a specific answer and user task rather than responding only with text. OpenAI says these interfaces can visualize difficult concepts, build tools for completing tasks, and accept interaction through text, voice, or touch. The article describes the intended behavior, but the supplied report provides no implementation details, supported models, rollout status, or availability, so it does not establish that the capability has shipped.

telegram · zaihuapd · Dec 20, 00:01

**「How Intelligent UI is rendered」** Intelligent UI requires a rendering pipeline beyond ChatGPT’s conventional text-only replies. OpenAI describes a new response format, server-side compiler, client runtime, and platform-native renderers that convert model-generated interface instructions into interactive elements; the supplied material does not clarify developer access or broader availability.

**「Practical impact for ChatGPT users」** For users whose ChatGPT experience exposes Intelligent UI, responses can include task-specific layouts, visuals, and interactive tools directly in the conversation rather than relying only on fixed text. OpenAI’s implementation account lists a dedicated response format, server-side compiler, client runtime, and platform-native renderers, but the supplied materials do not specify rollout eligibility, supported plans or clients, or a developer integration contract, so users and product teams should confirm availability and compatibility before relying on it across devices.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/how-we-built-intelligent-ui/">How we built Intelligent UI in ChatGPT | OpenAI</a></li>
<li><a href="https://openai.com/index/how-we-built-intelligent-ui/">How we built Intelligent UI in ChatGPT | OpenAI</a></li>
<li><a href="https://help.openai.com/en/articles/20001598-intelligent-ui-in-chatgpt">Intelligent UI in ChatGPT - OpenAI Help Center</a></li>

</ul>
</details>

**Tags**: `#ChatGPT`, `#生成式界面`, `#多模态交互`, `#OpenAI`

---

## Financial News

<a id="item-finance-news-1"></a>
### [New bank and insurer complaint deadlines](https://weibo.com/1642634100/RwGmKiR1G) ⭐️ 7.0/10

China’s National Financial Regulatory Administration issued rules requiring banks and insurers to resolve complaints with clear facts and simple disputes within 10 working days, while complex cases may take up to 30 days. Consumers who remain dissatisfied can request a review within 30 days, escalating as high as the institution’s head office.

telegram · zaihuapd · Dec 19, 10:20

**「Background」** Consumer protection has already been a regulatory priority: a 2024 People’s Daily report said the NFRA had launched clean-up work on dormant life-insurance policies and bank campaigns alerting customers to dormant accounts.

**「Impact on financial consumers and institutions」** Financial consumers using banks or insurers gain a defined review route: they can escalate unsatisfactory complaint outcomes within 30 days to a higher-level institution, while banks and insurers face tighter handling and escalation requirements.

<details><summary>References</summary>
<ul>
<li><a href="http://paper.people.com.cn/rmrb/images/2024-08/05/18/rmrb2024080518.pdf">CJZKRMRB18B20240805C</a></li>

</ul>
</details>

**Tags**: `#金融监管`, `#消费者保护`, `#银行保险`, `#投诉处理`

---