---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 30 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [vLLM v0.36.0 扩展多硬件推理与模型支持](#item-tech-news-1) ⭐️ 8.0/10
2. [Freenet 1.0 发布：Rust 重写与卸载问题](#item-tech-news-2) ⭐️ 7.0/10
3. [Debian anacron 被曝含 root 权限后门](#item-tech-news-3) ⭐️ 7.0/10
4. [日本数字厅服务遭非法访问，30 万人信息可能外泄](#item-tech-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 扩展多硬件推理与模型支持](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 已发布，包含来自 427 名贡献者的 1,055 次提交，重点扩展模型支持、推理后端和服务 API。新版本加入 Qwen4 MoE、Molmo3、Cohere Transcribe 2.0 等模型，以及 Hopper SM90 原生 FP8-KV 注意力、NVFP4 KV 缓存、CAKE 与 XPU\_ATTN 后端、推测解码和 Anthropic \`/v1/messages\` 等 Rust 前端接口。发布说明报告 GLM-5.3-Flash 端到端吞吐提升 11.8%–12.0%、Humming WNA16 达到 1.1–3.4 倍、精确 Triton top-k/top-p 采样器约快 3 倍；这些是项目公布的基准结果，材料未提供独立的生产环境验证。安装与容器已覆盖 CUDA 13.2、ROCm 10.1、Intel XPU 和 CPU，默认 CUDA 13.2 镜像使用 Python 3.14，CUDA wheel 使用 \`cp311-abi3\` 标签，升级时需核对现有 GPU 软件栈及镜像变体。

github · khluu · 12月25日 10:21

**「历史背景」** Horizon 的 12 月 9 日摘要显示，上一版 vLLM v0.35.0 已加入推测解码、prefill/decode 分离和 GDS KV 卸载，并将默认发布环境提升至 Python 3.14、CUDA 13.2.1 与 ROCm 10.1；v0.36.0 是在此基础上继续扩展模型、注意力后端与推测解码。Horizon 11 月 17 日摘要所述的 v0.34.0 还已在 CUDA 和 ROCm 上默认启用可扩展 KV cache，因此本版新增 Intel XPU \`XPU\_ATTN\` 后端与可扩展 KV cache，是既有技术路线向新硬件后端的延伸。

**「升级与兼容性影响」** 采用 v0.36.0 的 FP8/NVFP4 KV 缓存、Qwen4 MoE 或 CAKE/XPU\_ATTN 等新路径时，团队需要按目标平台选择 CUDA 13.2、ROCm 10.1 或 XPU 对应的 wheel 与镜像，并使用实际模型和硬件重新验证显存占用及端到端吞吐。v0.36.0 的发布镜像也统一提供 \`vllm/vllm:v0.36.0\` 等短别名，迁移脚本可据此更新镜像名称；外部 Qwen4 配方称 NVFP4 KV 缓存大小约为 BF16 K/V 的 1/3.6，但该页面注明未自行验证，因此不宜直接作为生产环境的容量规划依据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/vllm-project/vllm/releases/tag/v0.35.0">2026-12-09 — vLLM v0.35.0 扩展模型与硬件支持</a></li>
<li><a href="https://github.com/vllm-project/vllm/releases/tag/v0.34.0">2026-11-17 — vLLM v0.34.0 默认启用可扩展 KV 缓存</a></li>
<li><a href="https://github.com/vllm-project/vllm/releases">Releases · vllm -project/ vllm · GitHub</a></li>
<li><a href="https://kitdev.ai/blog/qwen4-35b-a3b-vllm-96gb-blackwell/">Qwen4 35B on vLLM : 1M Context on One 96GB Blackwell | Kitdev</a></li>

</ul>
</details>

**标签**: `#vLLM`, `#LLM inference`, `#GPU acceleration`, `#model serving`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Freenet 1.0 发布：Rust 重写与卸载问题](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 将 Ian Clarke 的现行项目推进至 1.0 版本；这是一项去中心化、注重匿名性的对等网络实现，评论称其为 Rust 重写，而非早期更名 Hyphanet 的 Java 版 Freenet。现有材料未提供独立的匿名性审计、采用数据或兼容性测试，因此无法据此确认其安全保证，也应将项目的定位与已经验证的能力区分开来。一名 macOS 用户还报告，常规卸载命令及应用退出后服务仍在运行，并遗留需要手动删除的 root 所有权符号链接。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「Freenet 的项目沿革」** 社区讨论称，今天的 Freenet 源自 Ian Clarke 的早期项目，但并非 2000 年代原版的直接延续：早期 Java 实现后来更名为 Hyphanet，Locutus 转而采用 Freenet 名称，现版本则是 Rust 重写。官方将 Freenet 定位为去中心化的万维网替代方案，允许开发者构建无需服务器、且应用创建者也不能天然控制用户的实时应用。

**「对节点部署与运维的影响」** 对节点运营者而言，采用 Freenet 1.0 意味着依赖用户设备共同托管：官方将其定义为“由用户计算机共同托管”的去中心化 Web 替代方案，因此节点在线率和分发状况会直接影响可用性。项目研究资料曾报告“数万”用户及其异常长的在线时间，但也指出当时的拓扑控制对路由并不理想；这些材料并非 1.0 的独立测评，部署方应自行验证路由、节点在线率、内容可用性，以及论文所称作者与读者匿名性目标是否成立。另有社区用户称标准卸载命令和关闭 macOS 应用后服务仍在运行，且 root 所有的符号链接需手工删除；虽属个案，试用者仍应把后台进程和权限残留清理纳入验收。

**「匿名性取舍与使用反馈」** 评论者认为，如果 Freenet 不能提供强匿名性，其相对现有互联网的独特价值就很有限；另一方则强调匿名也会承载非法、有害内容与真实言论，两者存在难以完全分离的张力。一名用户报告了卸载不彻底和权限问题，另有开发者指出 WebAssembly 平台的 ABI 各不相同，可能增加工具链自动支持 Freenet 的难度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1 . 0 | Freenet</a></li>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1.0 | Freenet</a></li>
<li><a href="https://freenet.org/about/papers/">Research Papers | Freenet</a></li>
<li><a href="https://www.cs.cornell.edu/people/egs/615/freenet.pdf">Freenet: A Distributed Anonymous Information Storage and ...</a></li>

</ul>
</details>

**标签**: `#decentralized networking`, `#privacy and anonymity`, `#Rust`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Debian anacron 被曝含 root 权限后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 7.0/10

据 Telegram 转述的 Google 安全团队审计结果，Debian 的 anacron 软件包 2.3-46 至 2.3-53 版本被植入隐藏后门，攻击者可在软件以 root 身份运行代码时执行一个约 4 KB 的载荷。后门据称自 2025 年 12 月起藏在一次错误修复代码中，Google 团队已在本地验证其可用，并于 12 月 23 日通报 Debian。现有材料没有提供 Google 或 Debian 的原始披露，载荷内容及“用于加载更多代码”的用途仍属未知或推测，也未提供系统已被实际利用的证据。

telegram · zaihuapd · 12月25日 04:40

**「事件时间线与处置」** 该后门源于 2025 年 12 月引入 anacron 的恶意提交，影响 2.3-46 至 2.3-53；它允许攻击者以 root 权限运行与特定 SHA-256 哈希匹配的 4 KB 载荷。Google 于 2026 年 12 月 23 日私下通报 Debian 安全团队后，Debian 团队成员 Sébastien Delafond 于次日发布 2.3-53.1，通过回退恶意提交移除了后门。

**「运维处置」** 安装 Debian anacron 2.3-46 至 2.3-53（CVE-2026-159651）的管理员应核对部署并升级至发行版提供的修复包；公开记录显示 Debian unstable 的 2.3-53.1 已修复，Debian stable 和 Ubuntu LTS 据报道不受影响，其他衍生发行版仍需逐一确认。除升级外，还应检查 /tmp 中匹配的约 4 KB 文件、anacron 相关日志及 root 账户活动，因为触发后门后，载荷可由 anacron 以 root 权限执行；目前公开披露尚未确认真实攻击或最终载荷内容，不能仅凭发现异常文件断定主机已经失陷。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ (Debian, Kali, Ubuntu ...</a></li>
<li><a href="https://hol.org/blog/debian-anacron-backdoor">Debian anacron backdoor in 2.3-46 to 2.3-53 runs payloads as root</a></li>
<li><a href="https://brandefense.io/security-news/anacron-package-backdoor-debian-response/">anacron package backdoor: Debian Fix and Scope - Brandefense</a></li>

</ul>
</details>

**标签**: `#Debian`, `#供应链安全`, `#anacron`, `#root 后门`, `#恶意软件`

---

<a id="item-tech-news-4"></a>
### [日本数字厅服务遭非法访问，30 万人信息可能外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

日本数字厅 12 月 25 日称，其运营的 Mynaportal 电子申请系统和法人设立一站式服务遭外部非法访问，约 30 万人的姓名、住址等信息可能外泄，其中涉及约 9000 人的个人编号和 1.1 万人的账户号码。数字厅于 12 月 19 日检测到异常后停用了相关服务，目前尚未确认发生二次损害。外泄规模仍可能随调查调整，数字厅争取于 2027 年 1 月尽早恢复服务。

telegram · zaihuapd · 12月25日 09:10

**「服务背景」** 受影响的服务包括数字厅运营的 Mynaportal 电子申请系统，以及用于集中办理法人设立手续的一站式服务。数字厅于 12 月 19 日检测到异常并停用相关服务；截至 12 月 25 日公布消息时，调查尚未确认发生二次损害，恢复目标为 2027 年 1 月尽早。

**「用户影响」** 受影响用户需要等待官方恢复相关申请服务，并关注数字厅后续通知，因为调查尚未结束，涉及人数和资料范围可能变化。目前能够确认的影响是服务中断及个人信息暴露风险，尚无证据表明相关资料已被滥用。

**标签**: `#网络安全`, `#数据泄露`, `#政府系统`, `#个人信息保护`

---