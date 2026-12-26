---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 30 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [vLLM v0.36.0 新增模型支持与推理优化](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌称 Debian anacron 包含 root 后门](#item-tech-news-2) ⭐️ 8.0/10
3. [Freenet 1.0 采用 Rust 与 WebAssembly](#item-tech-news-3) ⭐️ 7.0/10
4. [NixOS 用户发现伪装成 Nix 更新服务的持久后门](#item-tech-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 新增模型支持与推理优化](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 于 2026 年 12 月 25 日发布，包含 1,055 次提交和 427 名贡献者的改动；新增 Qwen4 MoE、Molmo3、Cohere Transcribe 2.0、Sirocco-ASR-v1 等模型支持，覆盖 NVIDIA、AMD ROCm、Intel XPU 和 CPU 等平台。推理能力新增 Hopper SM90 的原生 FP8-KV attention、NVFP4 全注意力 KV cache、FlashInfer Cake FMHA 的 \`--attention-backend CAKE\` 选项，以及 ZAYA1.5-8B-Diffusion 自推测解码、Cohere DSpark 草稿模型等路径。官方发布说明报告，GLM-5.3-Flash 专用解码端到端吞吐提升 11.8%–12.0%，Humming WNA16 线性层吞吐达到 1.1–3.4 倍，精确 Triton top-k/top-p 采样器约快 3 倍；这些性能数字属于项目方报告，尚非独立测量。PyPI 默认提供 CUDA 13.2 版本并支持 \`pip install vllm\`，同时发布 ROCm 10.1、CPU、XPU 及 CUDA 13.2 的 Docker 镜像，其中默认 CUDA 镜像使用 Python 3.14。

github · khluu · 12月25日 10:21

**「理解推理管线优化」** 这些改动作用于推理管线的不同环节：KV cache 复用历史 token 的键值状态，FP8/NVFP4 改变其存储精度与格式；CAKE 是基于 FlashInfer 的注意力执行后端，而投机解码则通过草稿候选和主模型验证减少串行解码步数。相关能力取决于硬件与配置，例如原生 FP8-KV 注意力明确面向 Hopper SM90，不能将各项优化视为在所有 vLLM 部署中同时生效。

**「部署收益与升级检查」** 部署方面，v0.36.0 已让 Qwen4 MoE 同时覆盖 NVIDIA、AMD ROCm 和 Intel XPU，并加入 Anthropic 兼容的 \`/v1/messages\` 与 \`/v1/messages/render\`；使用这些接口的团队可减少硬件分支和协议代理的适配工作。性能收益仍应按自身模型和硬件复测：项目方报告 GLM-5.3-Flash 在 Hopper 上端到端吞吐提高 11.8%–12.0%，Humming WNA16 路径为 1.1–3.4 倍，这些并非独立测评结果。升级时还应核对 PyPI 和 Docker 默认的 CUDA 13.2 构建与单独提供的 ROCm 10.1、XPU 构建，并确认目标平台是否支持 FA4、NVFP4/FP8 KV 缓存或 CAKE 等新增路径。

<details><summary>参考链接</summary>
<ul>
<li>Release v0.36.0 · vllm-project/vllm · GitHub</li>
<li><a href="https://alphasignal.ai/news/vllm-v0-36-0-ships-rust-frontend-qwen4-support-and-3-4x-throughput-gains">vLLM v0.36.0 Adds Anthropic-Style /v1/messages Endpoint</a></li>
<li><a href="https://aicoder.com/news/news-20261225-vllm-v0-36-0-fa4-fp8-nvfp4-kv-rust-anthropic-api">vLLM Releases v0.36.0 With FlashAttention 4 FP8-KV Attention ...</a></li>
<li><a href="https://github.com/vllm-project/vllm">GitHub - vllm-project/vllm: A high-throughput and memory ... Blog | vLLM - vLLM Blog vLLM vLLM v0.36.0 runtime: 1,055 commits from 427 contributors vLLM</a></li>

</ul>
</details>

**标签**: `#vLLM`, `#LLM inference`, `#model serving`, `#GPU optimization`, `#release notes`

---

<a id="item-tech-news-2"></a>
### [谷歌称 Debian anacron 包含 root 后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

谷歌安全团队称，其在审计 Debian 软件包时发现 anacron 2.3-46 至 2.3-53 版本藏有后门，攻击者可借此以 root 权限运行特定的 4 KB 载荷。团队称后门自 2025 年 12 月起被隐藏在一次错误修复中，并已在本地验证其可用性，于 12 月 23 日向 Debian 通报。现有转述未说明载荷的具体内容，仅推测其用于加载更多代码，也未提供 Debian 官方确认、漏洞编号或修复版本。

telegram · zaihuapd · 12月25日 04:40

**「后门机制与披露时间」** 这项发现中的“后门”藏在错误修复代码中：攻击者可让 anacron 以 root 权限运行一段与特定 SHA-256 哈希匹配的 4 KB 载荷，但载荷具体内容仍然未知。发现团队完成本地验证后于 2026 年 12 月 23 日通报 Debian，因此该日期是披露时间，而非后门首次出现的日期。

**「受影响的 Debian 管理员需核查系统」** 安装 anacron 2.3-46 至 2.3-53 版本的系统面临本地权限提升风险：已取得有限系统访问权限的攻击者可能利用该后门，以 root 权限运行约 4 KB 的指定载荷。管理员应盘点 anacron 版本、核验软件包及文件完整性，并限制 root 凭据使用；现有披露尚未提供载荷内容、漏洞编号或明确的修复版本，因此不能将通报视为问题已经解决。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss- security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://devtrends.ru/news/v-anacron-nasli-bekdor-godicnoi-davnosti">В anacron нашли бэкдор годичной давности | DevTrends</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package ...</a></li>

</ul>
</details>

**标签**: `#Debian`, `#供应链安全`, `#软件包后门`, `#权限提升`, `#anacron`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 采用 Rust 与 WebAssembly](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 是该匿名导向、去中心化发布网络的新里程碑，核心实现采用 Rust 与 WebAssembly。现有材料没有列出具体平台支持、兼容性、性能数据或广泛采用证据，因此不能据此判断 1.0 已充分解决隐私保护、数据持久化与安装权限问题。社区中还有卸载后进程仍运行、需要手工清理 root 所有符号链接的用户报告，但这属于个人经验，尚未得到独立验证。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「项目定位」** Freenet 由 Ian Clarke 主导，官方将其定位为 World Wide Web（WWW）的去中心化替代方案。此次 1.0 以 Rust 和 WebAssembly 构建新的实现底座，推进的是这一独立发布网络本身，而非传统网站或浏览器的常规升级。

**「Freenet 1.0 的宿主兼容性验证」** 对在 Wasm 宿主中部署或集成 Freenet 1.0 的开发者，兼容性验收应检查目标宿主的系统接口与模块 ABI，而不能只确认 Rust 代码能编译为 WebAssembly。WebAssembly 生态公开了 WASI 与 ECMAScript 模块集成路径，Rust 官方也提供 Rust→WebAssembly 工具链；不过，社区关于各平台 ABI 不同的说法属于开发者经验，仍须针对具体运行时实测，不能据此断言 Freenet 1.0 在所有 Wasm 宿主上均可无修改运行。

**「社区讨论」** 一名评论者认为，若 Freenet 无法提供强匿名性，它相对现实互联网的独特价值就很有限，同时强调匿名网络也会带来有害内容与自由表达之间的张力。另一位评论者指出，许多 WebAssembly 宿主使用各自的 ABI 和类型模型，增加工具链自动适配的难度；另有用户报告执行 \`freenet service uninstall\` 并关闭 macOS 应用后服务仍在运行，且仍需手动删除 root 所有的符号链接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1 . 0 | Freenet</a></li>
<li><a href="https://github.com/WebAssembly">WebAssembly · GitHub</a></li>
<li><a href="https://rustwasm.github.io/docs/book/">Introduction - Rust and WebAssembly</a></li>
<li><a href="https://rust-lang.org/what/wasm/">WebAssembly - Rust Programming Language</a></li>

</ul>
</details>

**标签**: `#freenet`, `#decentralized-networks`, `#privacy`, `#rust`, `#webassembly`

---

<a id="item-tech-news-4"></a>
### [NixOS 用户发现伪装成 Nix 更新服务的持久后门](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

一名 NixOS 用户在官方论坛发帖称，在自己的笔记本电脑上发现了一个被伪装成 Nix 更新服务的持久化后门，该帖同时在 Hacker News 引发讨论。由于本次未获取到原帖正文，可确认的信息仅限报告者的自述与社区讨论：疑似载荷是一个静态链接的 Go 程序，可感染任意 Linux 系统，官方 Nix 渠道是否被攻击尚无证据。讨论者提出另一种可能——恶意软件来自 npm/PyPI 等第三方包的安装脚本或可疑的代理工具，而非 Nix 或 NixOS 本身。

hackernews · aendruk · 12月25日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**「事件描述的修正」** 原始发帖者称，在 \`~/.local/share/nix/nix-update\` 路径发现了一个约 12 MB 的 Go 二进制程序，并认为它伪装成“nix-update”服务。其后帖中更新称，\`fwupd.service\` 本身似乎就是恶意程序，而非正常服务遭劫持后启动后门；这一修正意味着该案例不能直接视为官方 Nix 渠道或 NixOS 本身遭到攻击的证据。

**「受影响设备应按主机失陷处理」** 在该报告的 NixOS 设备上，\`fwupd.service\` 被进一步确认可能是恶意程序本身，而非正常服务被利用；它未出现在用户配置中，本不应作为用户级服务运行。因此，出现相关症状的用户不能只检查声明式配置，而应隔离主机，并排查进程、持久化项及 C2 通信。现有一手证据描述的是 Linux/Nix 用户级后门，但归因仍不确定，也未证明官方 Nix 频道或 NixOS 本身遭到针对性攻击，不能据此将影响范围扩大为 NixOS 供应链事件。

**「社区讨论」** 社区的主要分歧在于这起事件是否真的与 NixOS 相关：多位评论者指出静态链接的 Go 二进制同样能感染其他发行版，且没有证据表明官方 Nix 渠道被针对，载荷更可能源自第三方包安装脚本或可疑代理；也有评论者追问能否在 NixOS 上限制只执行 /nix/store 内的二进制来收紧执行控制，并表达了对现有操作系统安全模型的普遍不信任（提到 QubesOS、GrapheneOS 等替代方案）。另有评论认为 widespread 的 \`curl \| sh\` 式安装脚本习惯才是更值得警惕的根源。

<details><summary>参考链接</summary>
<ul>
<li>Found a backdoor on my NixOS laptop disguised as a &quot;nix-update&quot; service? - Help - NixOS Discourse</li>
<li>Found a backdoor on my NixOS laptop disguised as a &quot;nix-update&quot; service? - Help - NixOS Discourse</li>
<li><a href="https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793">Found a backdoor on my NixOS laptop disguised as a &quot; nix - update ...&quot;</a></li>
<li><a href="https://rubric.hrih.si/editions/2026-11-04/48/">Found a backdoor on my NixOS laptop disguised as a &quot; Nix - update ...&quot;</a></li>

</ul>
</details>

**标签**: `#NixOS security`, `#Linux malware`, `#update-service spoofing`, `#supply-chain security`

---