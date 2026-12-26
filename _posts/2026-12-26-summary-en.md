---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 30 items, 4 important content pieces were selected

---

**Technology News**
1. [vLLM v0.36.0 adds NVFP4 KV cache and broader hardware support](#item-tech-news-1) ⭐️ 8.0/10
2. [Google reports root backdoor in Debian anacron](#item-tech-news-2) ⭐️ 8.0/10
3. [Freenet 1.0 brings Rust and WebAssembly to decentralized publishing](#item-tech-news-3) ⭐️ 7.0/10
4. [NixOS User Reports Update-Service Backdoor](#item-tech-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 adds NVFP4 KV cache and broader hardware support](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 expands model-serving support across NVIDIA, AMD ROCm, Intel XPU, and CPU, adding Qwen4 MoE, Molmo3 multimodal, Cohere Transcribe 2.0, SigLIP2 NaFlex, and other models; it also ships FP8-KV attention on Hopper SM90 via FlashAttention 4, NVFP4 KV caching, a CAKE attention backend, and multiple speculative-decoding paths. Across 1,055 commits from 427 contributors, the project adds Anthropic \`/v1/messages\` and \`/v1/responses/render\` APIs, beam search, gRPC KV-cache event streaming, and numerous LoRA and scheduling improvements. The release notes report 11.8–12.0% higher end-to-end throughput for specialized GLM-5.3-Flash decoding and 1.1–3.4× throughput with Humming WNA16 on Hopper, but these are project-reported figures rather than independent benchmarks. Artifacts are available for CUDA 13.2 on PyPI and Docker, ROCm 10.1, CPU, and XPU, including \`cp311-abi3\` CUDA wheels for x86\_64 and arm64.

github · khluu · Dec 25, 10:21

**「How the release fits vLLM’s serving stack」** vLLM is an LLM inference and serving engine whose releases span model support, execution kernels, API features, and hardware-specific backends; CUDA, ROCm, XPU, and CPU are therefore parallel deployment targets rather than separate products. The release notes’ optimization terms describe different layers: attention backends determine how cached key/value states are read, while speculative decoding generates draft outputs that the main model verifies before accepting tokens.

**「Deployment impact」** Serving teams can use vLLM v0.36.0&\#x27;s Rust frontend for Anthropic-style \`/v1/messages\` and \`/v1/messages/render\` requests and deploy Qwen4 MoE across NVIDIA, AMD ROCm, and Intel XPU. Operators should match the platform-specific artifacts—the default PyPI wheel targets CUDA 13.2, ROCm uses a Python 3.14 wheel, and XPU uses the supplied uv installation path—and benchmark the new FP8/NVFP4 KV-cache and attention-backend options before changing production defaults, because the release notes report workload- and hardware-specific gains rather than universal results.

<details><summary>References</summary>
<ul>
<li>Release v0.36.0 · vllm-project/vllm · GitHub</li>
<li><a href="https://alphasignal.ai/news/vllm-v0-36-0-ships-rust-frontend-qwen4-support-and-3-4x-throughput-gains">vLLM v0.36.0 Adds Anthropic-Style /v1/messages Endpoint</a></li>
<li><a href="https://aicoder.com/news/news-20261225-vllm-v0-36-0-fa4-fp8-nvfp4-kv-rust-anthropic-api">vLLM Releases v0.36.0 With FlashAttention 4 FP8-KV Attention ...</a></li>
<li><a href="https://github.com/vllm-project/vllm">GitHub - vllm-project/vllm: A high-throughput and memory ... Blog | vLLM - vLLM Blog vLLM vLLM v0.36.0 runtime: 1,055 commits from 427 contributors vLLM</a></li>

</ul>
</details>

**Tags**: `#vLLM`, `#LLM inference`, `#model serving`, `#GPU optimization`, `#release notes`

---

<a id="item-tech-news-2"></a>
### [Google reports root backdoor in Debian anacron](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Google’s security team reported that Debian’s anacron package contained a hidden backdoor in versions 2.3-46 through 2.3-53, allowing an attacker to execute a specific 4 KB payload with root privileges. The team said the backdoor had existed since December 2025 within code for a bug fix, was verified locally, and was reported to Debian on December 23, 2026; the payload’s contents remain unknown and are believed to load additional code. The supplied account does not include a Debian security advisory, vulnerability identifier, confirmed remediation, or independent confirmation of the finding.

telegram · zaihuapd · Dec 25, 04:40

**「Earlier context」** Google researchers said the backdoor entered anacron through a faulty corrective change in December 2025, affecting versions 2.3-46 through 2.3-53. They reproduced the behavior locally and notified Debian&\#x27;s security team on December 23, 2026, before disclosing it on oss-security.

**「Local access can escalate to root」** On systems running anacron 2.3-46 through 2.3-53, an attacker with limited local access could use the concealed backdoor to execute a preselected 4 KB payload as root. Administrators should inventory affected package versions, investigate unexpected privileged execution, and follow any official Debian remediation once published, since the supplied report does not identify a fixed release.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss- security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://devtrends.ru/news/v-anacron-nasli-bekdor-godicnoi-davnosti">В anacron нашли бэкдор годичной давности | DevTrends</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package ...</a></li>

</ul>
</details>

**Tags**: `#Debian`, `#供应链安全`, `#软件包后门`, `#权限提升`, `#anacron`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 brings Rust and WebAssembly to decentralized publishing](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 updates the decentralized, anonymity-focused publishing network with a Rust implementation built around WebAssembly. The supplied material provides no independent measurements of anonymity, performance, or adoption, so this is a software-stack milestone rather than evidence of a network-wide improvement.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「Project lineage」** Freenet is positioned as a decentralized alternative to the World Wide Web. A community account traces the current Rust and WebAssembly implementation to Locutus, while noting that the original Java-era Freenet was later renamed Hyphanet and that both projects implement the same decentralized-network concept.

**「Verify shutdown and cleanup behavior」** Users piloting Freenet 1.0 should verify that the node stops and that no privileged files remain after removal rather than relying on the uninstall command alone. One macOS user reported that \`freenet service uninstall\` and closing the app left Freenet running, while root-owned symlinks still required manual cleanup; this is a single-user report, not a confirmed defect across installations.

**「Community discussion」** One commenter argued that Freenet lacks a compelling advantage over the ordinary internet without strong anonymity, while acknowledging the tension between anonymity, harmful content, and free speech; that remains an opinion rather than a measured finding. Another reported that \`freenet service uninstall\` and closing the Mac app left Freenet running and root-owned symlinks requiring manual cleanup, while a separate commenter welcomed WebAssembly but criticized platform-specific WASM ABIs as a tooling obstacle.

<details><summary>References</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1 . 0 | Freenet</a></li>

</ul>
</details>

**Tags**: `#freenet`, `#decentralized-networks`, `#privacy`, `#rust`, `#webassembly`

---

<a id="item-tech-news-4"></a>
### [NixOS User Reports Update-Service Backdoor](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

A NixOS user reports finding a persistent backdoor disguised as a Nix update service on their laptop. The available discussion does not establish that official Nix channels or NixOS itself were targeted, and commenters noted that the described statically linked Go binary could run on other Linux systems as well. The initial delivery path and scope therefore remain unresolved; this is a first-hand compromise report, not evidence of a NixOS-wide breach.

hackernews · aendruk · Dec 25, 14:59 · [Discussion](https://news.ycombinator.com/item?id=51050196)

**「Background」** Nix-managed package outputs normally live under \`/nix/store\`; the reported executable was instead a 12 MB Go binary at \`~/.local/share/nix/nix-update\`, with a name designed to resemble an updater. A follow-up post said \`fwupd.service\` appeared to be the malicious program itself, rather than a legitimate service exploited to launch it, and the available reports do not establish that official Nix channels were involved.

**「Practical impact」** For a NixOS machine with an unexpected \`fwupd.service\`, configuration review alone is insufficient: the reporter concluded that the service was itself malicious, was absent from their Nix configuration, and should not be a user-level service. Such a unit should be treated as a possible compromise indicator, with its binary, persistence, and command-and-control activity investigated; the available evidence does not establish that official Nix channels or NixOS generally were targeted.

**「Was this actually NixOS-specific?」** Commenters questioned whether the incident was NixOS-specific, speculating that a curl-piped script, a malicious npm or PyPI package, or a dubious agent proxy could have introduced the binary. Another commenter asked whether execution outside /nix/store could be blocked, but no tested NixOS configuration or compatibility result was provided; broader discussion of QubesOS and GrapheneOS likewise remained speculative.

<details><summary>References</summary>
<ul>
<li>Found a backdoor on my NixOS laptop disguised as a &quot;nix-update&quot; service? - Help - NixOS Discourse</li>
<li>Found a backdoor on my NixOS laptop disguised as a &quot;nix-update&quot; service? - Help - NixOS Discourse</li>
<li><a href="https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793">Found a backdoor on my NixOS laptop disguised as a &quot; nix - update ...&quot;</a></li>
<li><a href="https://rubric.hrih.si/editions/2026-11-04/48/">Found a backdoor on my NixOS laptop disguised as a &quot; Nix - update ...&quot;</a></li>

</ul>
</details>

**Tags**: `#NixOS security`, `#Linux malware`, `#update-service spoofing`, `#supply-chain security`

---