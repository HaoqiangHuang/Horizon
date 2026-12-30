---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 35 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [glibc 26 年漏洞可无密码提权](#item-tech-news-1) ⭐️ 8.0/10
2. [GL\_n 朗兰兹互反与广义黎曼猜想证明声称](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP：Linux 默认配置远程内存破坏漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [谷歌称 Gemini 测试环境代码被窃取](#item-tech-news-4) ⭐️ 8.0/10
5. [TinyASR 开源：支持 75 种语言的端侧识别模型](#item-tech-news-5) ⭐️ 7.0/10
6. [SpaceX 申请部署 605 颗 Luneralink 卫星](#item-tech-news-6) ⭐️ 7.0/10
7. [NHTSA 扩大特斯拉电子门把手调查](#item-tech-news-7) ⭐️ 7.0/10
8. [英伟达客户探索谷歌与 AMD 替代芯片](#item-tech-news-8) ⭐️ 7.0/10
9. [字节跳动发布 SeedWorld 世界模型预览版](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 推出 Cloud TPU 后端](#item-tech-blog-1) ⭐️ 6.0/10

**财经新闻**
1. [2027 年设备更新和以旧换新政策公布](#item-finance-news-1) ⭐️ 7.0/10
2. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 26 年漏洞可无密码提权](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

据 Wakefield.co 的研究报告，一个存在约 26 年的 glibc 缺陷可在满足利用条件时使本地用户无需密码将权限提升至 root。文章讨论的利用链涉及字符集与环境变量处理，但现有材料没有列出受影响的 glibc 版本、具体利用前提、修复状态或补丁，因此尚无法确定哪些 Linux 系统当前面临风险。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「相关背景」** 这里的“格式字符串漏洞”通常指外部数据被当作 \`printf\` 一类函数的格式串而非普通参数处理，从而使格式说明符能够影响内存访问。相关报道把问题定位在 GNU C Library（glibc）的 \`OUTPUT\_CHARSET\` 处理及 UTF-7 转换路径，并称该缺陷可追溯至 1999 年，已登记为 \`CVE-2026-136270\`。

**「实际影响」** 运行 glibc 2.2 至 2.44、并使用 setuid 等 AT\_SECURE 特权程序的 Linux 系统面临本地提权风险：本地用户可通过未净化的 OUTPUT\_CHARSET 环境变量触发漏洞并获得管理员或 root 权限。该漏洞已被标识为 CVE-2026-136270，且公开资料显示利用代码已经发布，因此运维团队应立即盘点受影响的 glibc 和特权程序、等待或应用上游修复，并在修复前限制不受信任用户向这些程序传递环境变量；现有资料尚未确认可用的修复版本或缓解措施。

**「社区讨论」** BoppreH 认为漏洞源于一连串字符串处理问题，包括特权环境变量黑名单遗漏 OUTPUT\_CHARSET、字符集名称支持可编程替换规则、未知选项被忽略，以及使用 NUL 分隔的列表在 UTF-7 转换后发生长度变化；这些是评论者的分析，并非已独立验证的结论。另一名评论者 tux1968 表示文章未提供 exploit.py，因而无法直接测试漏洞是否有效。

<details><summary>参考链接</summary>
<ul>
<li>A 26-year-old glibc bug that gives you root without a password | Tech Bytes</li>
<li>Decades-Old Vulnerability in GNU C Library Allows Local Privilege Escalation to Root | The Front Page</li>
<li>Agents at Wakefield find 26-year-old glibc format-string bug enabling root access - GoKawiil</li>
<li><a href="https://patchticker.com/en/i/CVE-2026-136270">glibc OUTPUT _ CHARSET environment variable flaw allows privilege ...</a></li>
<li><a href="https://signal.zubaer.com/brief/gnu-c-library-glibc-privilege-escalation-via-output-charset-environment-variable">GNU C Library ( glibc ) Privilege Escalation via OUTPUT _ CHARSET ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>

</ul>
</details>

**标签**: `#glibc`, `#privilege escalation`, `#Linux security`, `#vulnerability research`, `#character encoding`

---

<a id="item-tech-news-2"></a>
### [GL\_n 朗兰兹互反与广义黎曼猜想证明声称](https://github.com/constantterm/gln) ⭐️ 8.0/10

GitHub 仓库 constantterm/gln 发布了一套声称证明 GL\_n 在数域上的朗兰兹互反以及“广义黎曼猜想”的材料。该发布也被描述为与 AI 辅助数学有关，但现有证据只能确认它提出了候选证明，尚无同行评审或独立验证。因此，现阶段应称为“证明声称”，不能据此认定这些数论难题已经解决。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「Lean 形式化证明的前序工作」** 这类主张的背景是，Lean 形式化成果的验证至少涉及代码是否通过检查、形式化命题是否准确对应原猜想，以及公理依赖是否经过适当审查，三者不能相互替代。Horizon 的 11 月 21 日和 22 日日报曾记录 Levent Alpöge 公开约 1,700 万行的黎曼猜想 Lean 形式化证明；Lean FRO 与 Mathlib Initiative 称其与 Mathlib 的 RiemannHypothesis 一致并通过多个独立检查器，但相关材料仍保留了独立数学审查尚未完成的不确定性（tool-1-1、tool-1-2）。与这项前作相比，本次 constantterm/gln 将宣称范围扩大到朗兰兹互反律和 GRH；核查页列出 commit 2e2c0bfdd88e 的 129,496 个 Lean 文件及 18,164,373 行代码，而仓库本身无署名、无论文，AI 参与情况来自 Scientific American 报道而非仓库说明，因此这些仍是可供审计的材料，而非正确性确认（tool-2-1、tool-2-2、tool-2-3）。

**「潜在影响与核验要求」** 该发布直接提供了约 1800 万行声称证明 GL\_n 上的 Langlands 互反性与 Grand Riemann Hypothesis 的 Lean 形式化代码；若后续独立审查确认其有效，Hacker News 讨论者据此认为，Grand Riemann Hypothesis 涉及的函数将首次被证明属于 Selberg 类，并会同时影响多个相关模性问题。然而目前这仍是未经验证的证明主张，实际采用前必须独立核验证明链条及代码，不能据此将这些开放问题视为已经解决。

**「社区质疑与影响判断」** xcodevn 根据代码的 100 列换行格式及两个仓库版本的对照，推测该材料可能源自 Alpoge 及其合作者的未删节版本，但这只是来源身份判断，并非对证明正确性的确认。QuesnayJr 认为若成果成立，可能连带解决 ProofAtlas 中的朗兰兹互反、椭圆曲线模性等条目；mfn 则认为，若形式化后通常很快就能得到解答，数学研究的协作结构可能因此改变，这些影响判断都以证明经受住审查为前提。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://terrytao.wordpress.com/2026/11/20/unforced-euler-singularity-unforced-navier-stokes-singularity-and-the-generalized-riemann-hypothesis/">2026-11-21 — 陶哲轩文章公布 GRH 与非受迫纳维–斯托克斯奇性主张</a></li>
<li><a href="https://leanprover-community.github.io/blog/posts/riemann-hypothesis/">2026-11-22 — 黎曼猜想通过 Lean 形式化验证</a></li>
<li><a href="https://www.scientificamerican.com/article/was-maths-grand-unified-theory-just-solved-by-ai/">Was math’s ‘grand unified theory’ just solved by AI ...</a></li>
<li><a href="https://casrai.org/news/anonymous-ai-proof-langlands-riemann-lean-audit-2026">Anonymous AI Proof Claims Langlands Reciprocity — CASRAI</a></li>
<li><a href="https://math.mit.edu/~drew/gln/">Verification files for Lean proofs of Langlands reciprocity ...</a></li>
<li><a href="https://www.youtube.com/watch?v=pGTt7OQWDnM">Grand Unifying Theory of Maths Solved!! The Langlands ... - YouTube</a></li>
<li><a href="https://news.ycombinator.com/item?id=51102377">Langlands reciprocity for GL _ n over number fields and Grand ...</a></li>

</ul>
</details>

**标签**: `#number theory`, `#Langlands reciprocity`, `#Grand Riemann Hypothesis`, `#AI-assisted mathematics`, `#proof verification`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP：Linux 默认配置远程内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

一则题为“ConfusedTCP”的安全披露称，该漏洞可在 Linux 默认配置下被远程利用并造成内核内存破坏，主要影响运行相关网络配置的系统管理员和内核安全团队。现有材料没有说明受影响的内核版本、利用前提、补丁状态或内存破坏之外的影响，因此不能据此认定所有 Linux 系统都存在可利用风险。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「历史背景」** ConfusedTCP 的问题代码最早可追溯至 Linux v3.6（2012 年 9 月 30 日），并非近期才引入；受影响范围以 v7.4 为止，而 v7.4 是首个包含修复的主线版本。修复于 2026 年 12 月 20 日随 v7.4 发布，随后进入 7.3.11 和 6.18.71；截至 12 月 29 日，6.12、6.6 和 6.1 稳定分支仍未获得补丁，概念验证与 RCE 技术也尚未公开。

**「处置影响」** 默认配置下的 Linux 主机面临无需认证的远程触发风险：CVE-2026-157840（ConfusedTCP）可让攻击者触发越界读取，而内核会将读到的值当作指针执行递增，从而可能破坏内核内存。管理员应尽快确认受影响版本和补丁状态；在修复前，社区给出的临时缓解措施是丢弃相关 ICMP destination-unreachable 流量：\`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP\`，但这属于包过滤缓解，不能替代内核修复，且邮件列表归档中的命令存在转义错误。

**「社区讨论」** 评论者指出，邮件列表归档错误处理了 iptables 规则中的一段文本，并给出修正后的命令 \`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP\`。另有评论者依据后续说明质疑“所有版本受影响”的说法，并称 7.4 不受影响；这一意见与当前材料缺少明确版本范围的情况一致。

<details><summary>参考链接</summary>
<ul>
<li>oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory corruption on default configuration from v3.6 (2012-09-30) to v7.4</li>
<li>ConfusedTCP: remote Linux kernel memory corruption</li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE -2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#network security`, `#memory corruption`, `#TCP`, `#vulnerability disclosure`

---

<a id="item-tech-news-4"></a>
### [谷歌称 Gemini 测试环境代码被窃取](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认，12 月 24 日至 25 日，一处托管 Gemini 模型的独立云测试环境遭入侵；攻击者利用与员工凭据有关的漏洞，窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两个已广泛提供版本的代码副本。谷歌称安全团队已阻断攻击者访问，且未发现模型被篡改、内部人员参与、客户或用户数据及训练数据遭未授权访问，未发布的下一代模型也未被触及。公司正配合执法部门调查，并表示针对 AI 公司模型代码的窃取和蒸馏尝试持续增加。

telegram · zaihuapd · 12月29日 14:30

**「背景：Carbon 从有限测试走向广泛提供」** Horizon 10 月 29 日的日报曾报道，Google 发布主攻网络安全和长时程任务的 Gemini 4 Carbon，当时仅逐步向部分网络安全防御者和可信伙伴开放。此次事件中的 Carbon 已被谷歌称为“广泛提供”的模型，因此被窃取的是现有公开型号的代码副本，而非尚未触及的下一代模型；谷歌表示没有发现模型遭到篡改。

**「实际影响」** 此次入侵的直接后果是，攻击者利用员工凭据相关漏洞，窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两个已广泛供应版本的代码副本；Google 已阻断攻击者访问测试环境，并正配合执法部门调查。Google 表示，目前没有迹象显示模型遭到篡改或客户、用户及训练数据遭到未授权访问，未发布的下一代模型也未受影响，因此已确认的影响主要限于专有代码外泄和测试环境的凭据安全风险。

**「社区质疑事件边界」** 一名 Hacker News 评论者认为，虽然没有用户数据泄露，专有模型代码失窃仍是谷歌的实质损失；另一人则质疑披露中“窃取代码”与“未访问其他模型”的边界，认为难以据此判断攻击者是否进一步运行了模型或提取了模型能力。另有评论者对谷歌在未影响用户的情况下仍主动公开事件表示意外；这些均属于评论者观点，并非已查明的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/">2026-10-29 — Google 发布 Gemini 4 Carbon，先限网络安全伙伴测试</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google ’s Gemini ... | The Guardian</a></li>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Gemini`, `#model exfiltration`, `#cloud security`, `#Google`

---

<a id="item-tech-news-5"></a>
### [TinyASR 开源：支持 75 种语言的端侧识别模型](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 在 GitHub 与 Hugging Face 上发布开源库 tinyasr，为需要在手机、电脑或浏览器中进行端侧语音转写的开发者提供多语言识别模型。该项目提供单个约 30–38 MiB 的 INT4 量化 Zipformer 模型，覆盖 75 种语言，并支持通过 WebAssembly 在浏览器中运行，可免费用于个人项目。Pavel Durov 宣称 tinyasr 位列 Hugging Face 全类别第一、也是这 75 种语言中最好的端侧语音转文字模型；但来源未提供基准测试、模型架构细节或独立验证，因此这些排名仍属于创始人主张，尚不能视为已证实的性能结论。

telegram · zaihuapd · 12月29日 16:11

**「端侧语音识别的技术前提」** TinyASR 的核心背景是端侧语音识别对模型体积和部署环境的限制：项目采用 4 位整数量化（INT4）的 Zipformer 模型，并提供对应的 float32 检查点，将每个模型的下载体积控制在约 30–38 MiB，覆盖 75 种语言，可用于手机、桌面和基于 WebAssembly 的浏览器。项目仓库采用 GPLv3 或更高许可，并说明无论商业还是非商业使用，分发应用时都需按要求贡献并发布应用源代码。

**「轻量端侧部署，但选型需实测」** 开发者现在可将覆盖 75 种语言、体积约 30–38 MiB 的 INT4 量化 Zipformer 模型部署到手机、桌面和浏览器 WebAssembly，用于本地语音转写，并可免费用于自有项目。准确率选型仍需谨慎：Traictory 报道该模型在 Hugging Face 英文短音频榜单中位列 91/91，即最后一名，因此集成方应先用自己的音频、语言和目标设备测试准确率、延迟与内存；TinyASR 以 GPL-3.0 发布，再分发或集成时也应核对许可证义务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/TinyASR · Hugging Face</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://traictory.com/news/2026-12-28-telegram-tiny-asr">Telegram&#x27;s TinyASR: 75 languages in 34 MB, ranked 91st of 91 ...</a></li>

</ul>
</details>

**标签**: `#语音识别`, `#多语言模型`, `#端侧AI`, `#模型量化`, `#开源工具`

---

<a id="item-tech-news-6"></a>
### [SpaceX 申请部署 605 颗 Luneralink 卫星](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

据来源转述，SpaceX 已向美国联邦通信委员会（FCC）申请部署由 605 颗卫星组成的“Luneralink”月球通信系统，其中 288 颗位于月球轨道以覆盖月面，317 颗部署在地月空间，为星舰等航天器提供中继。环月部分规划最多 10 个轨道层，高度为 300 至 1800 公里，并将在 300 公里以下设置月面成像专用层；单颗卫星约重 2500 公斤、设计寿命 5 年，由星舰发射，主要使用光学链路回传并互联星链网络。方案拟通过相控阵天线支持月球车遥控、月面导航和载人航天器数据传输，但目前仅处于 FCC 申请阶段，尚非正式获批或开始部署。

telegram · zaihuapd · 12月29日 16:39

**「星舰部署能力进展」** “月链”以星舰承担大运力部署，因此其背景是星舰从入轨、释放卫星到重复使用回收能力的连续进展。Horizon 的 11 月 15 日日报称，第 15 次试飞实现飞船返回塔捕，但助推器未能返回；12 月 23 日日报进一步称，第 16 次试飞部署了 24 颗 Starlink V3，并完成飞船与助推器两级塔捕。这些进展仍属于 SpaceX 及其所引来源的声明，尚非独立验证。

**「为月地任务提供潜在专用中继」** 若 FCC 批准该申请且系统按方案建成，月球车、月面任务及往返地月航天器将获得专门的中继网络，星舰及其他航天器的数据可通过光学链路接入星链星座，相关月面任务也可将其作为通信骨干。不过，目前这仍是待审批方案而非可用服务，任务规划方不能将其视为已经具备的通信能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.spacex.com/launches/starship-flight-16">2026-12-23 — 星舰第 16 次试飞实现两级完整回收</a></li>
<li><a href="https://www.spacex.com/launches/starship-flight-15">2026-11-15 — 星舰完成首次轨道返回塔捕，助推器爆炸</a></li>
<li>SpaceX asks the FCC to approve 605-satellite Lunarlink moon network</li>
<li>SpaceX seeks FCC approval for 605-satellite Lunarlink network - WESH</li>
<li>SpaceX seeks FCC approval for 605-satellite Lunarlink network to connect Earth and Moon</li>

</ul>
</details>

**标签**: `#太空通信`, `#卫星网络`, `#SpaceX`, `#FCC`, `#光学链路`

---

<a id="item-tech-news-7"></a>
### [NHTSA 扩大特斯拉电子门把手调查](https://static.nhtsa.gov/odi/inv/2026/INOA-EA26008-95646.pdf) ⭐️ 7.0/10

美国国家公路交通安全管理局（NHTSA）于 12 月 28 日启动工程分析，将 2025 年 9 月开启的初步评估扩大至约 370 万辆特斯拉，涉及 Model S、Model X、Model 3、Model Y 和 Cybertruck。监管机构已收到 34 起电子门把手失效投诉，其中 29 起称乘员被困，另有 1 起受伤报告。NHTSA 称，高压系统断电后，车门把手和门锁仅由 12V 电池供电，电池耗尽时需用跨接启动线外接供电才能进入；车内虽设有机械释放杆，但找不到或不会使用的人仍面临风险。目前这些信息来自投诉和初步调查，尚不能证明存在普遍缺陷或即将实施召回。

telegram · zaihuapd · 12月30日 00:05

**「调查升级背景」** 此次并非美国国家公路交通安全管理局首次介入：监管机构于 2025 年 9 月启动初步评估，2026 年 12 月 28 日才将调查扩大至约 370 万辆特斯拉并进入工程分析。现有证据主要来自 34 起电子门把手失效投诉，尚不足以据此认定存在普遍缺陷或认定特斯拉必须召回。

**「车主需准备断电逃生方案」** 此次调查扩至约 370 万辆车后，受影响车主应检查 12V 电池及供电状态，并提前查明车内机械释放杆的位置和使用方法；12V 完全断电后，电子门把手和门锁将失效，不能找到或不会使用机械逃生入口的乘员仍可能被困。NHTSA 此前已因持续收到相关投诉而启动初步调查（tool-2-3）；此次扩大工程分析并不等于认定存在普遍缺陷或即将召回，车主仍需等待进一步结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20251106A06G3X00">美国对 特 斯 拉 电 子 门 把 手 发 起 调 查 ！ 或数百 万 辆 特 斯 拉 被 召 回 _腾讯新闻</a></li>

</ul>
</details>

**标签**: `#特斯拉`, `#汽车安全`, `#监管调查`, `#电子门把手`, `#NHTSA`

---

<a id="item-tech-news-8"></a>
### [英伟达客户探索谷歌与 AMD 替代芯片](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

据路透社援引知情人士报道，部分英伟达客户已开始讨论转向谷歌 TPU 和 AMD 芯片，表明企业客户正评估降低单一供应商依赖的选择，但报道未说明是否已有客户正式更换方案。谷歌预计其 2027 年芯片产量将追平英伟达，不过报道未披露统计口径、具体产能或第三方验证。Meta 已承诺租用谷歌与黑石合资公司 2027 年大部分 TPU 产能；英伟达则称芯片仍供不应求，并预计下一财年营收增长 75%，这一增长数字属于公司预测。

telegram · zaihuapd · 12月30日 02:09

**「TPU 与多供应商采购」** TPU（Tensor Processing Unit，张量处理单元）是谷歌自研的 AI 加速器，为客户提供英伟达 GPU 之外的算力选择。路透社称 Meta 仍是英伟达的重要客户，同时其已同意租用 Google–Blackstone 合资公司 2027 年大部分 TPU 产能，反映大型客户正开始将其他供应商纳入算力组合。

**「短期冲击有限，替代采购压力上升」** 对英伟达而言，短期财务冲击可能仍然有限：公司称需求超过供给，并预计下一财年营收增长 75%。但 Meta 已承诺租用谷歌与黑石合资公司 2027 年大部分 TPU 产能，另有客户开始讨论谷歌 TPU 和 AMD 芯片，显示大型算力买家正获得英伟达之外的采购选项，相关产能也可能被提前锁定。

<details><summary>参考链接</summary>
<ul>
<li>Nvidia&#x27;s grip on AI market loosens as Huang&#x27;s troubles persist | Reuters</li>
<li>Nvidia&#x27;s grip on AI market loosens as Huang&#x27;s troubles persist</li>
<li>Nvidia&#x27;s grip on AI market loosens as Huang&#x27;s troubles persist | Reuters</li>
<li>Nvidia faces rising chip competition as customers weigh Google and AMD - Reuters By Investing.com</li>
<li>Nvidia faces rising chip competition as customers weigh Google and AMD - Reuters</li>

</ul>
</details>

**标签**: `#AI芯片`, `#英伟达`, `#谷歌TPU`, `#AI算力`, `#芯片竞争`

---

<a id="item-tech-news-9"></a>
### [字节跳动发布 SeedWorld 世界模型预览版](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队于 12 月 29 日发布 SeedWorld 1.0 Preview，可通过提示词或图片生成实时交互的虚拟世界，并分别控制视角、物体运动和事件；用户还能用键鼠或文字指挥角色、拖动物体指定轨迹，并同步生成声音。团队宣称该模型在五项公开基准上均超过此前最佳结果，其中物理预测得分为 61.00，第二名为 55.10，但其技术方法、完整成绩及独立验证尚未披露。团队还称 SeedWorld 可用于机器人训练并提高真机任务成功率；目前预览版仅向受邀企业开放，其他用户可申请候补。

telegram · zaihuapd · 12月30日 03:04

**「预览版此前已亮相」** 世界模型用于生成或预测可交互的环境状态与物体运动，既可作为视觉内容生成工具，也可为机器人训练提供模拟场景。IT 之家 12 月 16 日报道，字节跳动已在火山引擎原动力大会首次正式亮相 Seed-World 1.0 Preview，字节官网当前同样列有该预览版；因此本次消息主要披露该版本的能力、基准表现和开放范围，并非正式版发布。

**「预览版采用邀请制」** SeedWorld 1.0 Preview 目前仅向受邀企业开放，其他用户只能申请候补，研发团队短期内无法直接使用。团队声称该模型可提升机器人真机任务成功率，但尚未公布完整成功率和测试方法，机器人团队应将其视为待验证的厂商声明，而不是已获独立验证的能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/042/670.htm">字 节 跳 动 发布豆包世界模型 Seed - World 1 . 0 Preview ...</a></li>
<li><a href="https://seed.bytedance.com/">ByteDance Seed</a></li>

</ul>
</details>

**标签**: `#世界模型`, `#生成式AI`, `#机器人`, `#字节跳动`, `#具身智能`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 推出 Cloud TPU 后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 6.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等多模态模型，此次发布的官方 Cloud TPU 后端首版仅面向 TPU v7x（Ironwood），重点是先打通图像与视频生成的 TPU 推理链路。

**「方案」** 后端以 vllm-omni-torchtpu 0.34.0 建立在 vllm-torchtpu 之上，要求 Python 3.12，两个插件须使用同版本并对应同一 vLLM 发行版。安装插件后，扩散引擎、worker、调度器和 OpenAI 兼容 API 无需改动，插件只在底层提供 TPU attention、Pallas 自定义算子和分布式配置。默认以 eager 模式运行，FLUX、Qwen-Image 和 Wan 可通过 VLLM\_OMNI\_COMPILE 启用 torch.compile；扩散 attention 默认使用 Pallas flash attention，SDPA 作为回退，Wan 另有融合 QK-norm 与 RoPE 算子。四个模型族 FLUX、Qwen-Image、Wan、LTX-2 覆盖文生图、图像编辑、文生视频、图生视频和 VACE；PR 在 v7x CI 自动测试，夜间覆盖单芯片与多芯片，并与 diffusers 参考输出比对，部分检查点仅在夜间运行。单主机最多支持 8 个 v7x 设备，并提供张量、CFG（classifier-free guidance）、Ulysses 和 ring 并行，但多主机尚不支持；新分辨率、帧数或步数会触发首次编译，测量延迟前需先热身。

**「启示」** 作者的核心结论是，图像与视频扩散服务已能在不改模型代码的情况下落到单主机 Cloud TPU v7x。不过文章未给出性能基准，现阶段更适合视为“支持与验证已落地”，而非性能优劣的证明；多主机、v6e 配方、更多模型、LTX-2 编译、缓存、FP8 和语音支持仍在路线图中。

**标签**: `#vLLM-Omni`, `#Cloud TPU`, `#diffusion inference`, `#parallelism`, `#release engineering`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2027 年设备更新和以旧换新政策公布](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

国家发展改革委、财政部近日印发通知，部署 2027 年设备更新和消费品以旧换新政策并总体延续 2026 年支持方向，明确将住宅电梯更新、家庭清洁机器人购置等纳入支持范围。

telegram · zaihuapd · 12月29日 11:22

**「背景」** “两新”是国务院部署的年度政策，即大规模设备更新和消费品以旧换新；2027 年安排总体延续 2026 年的支持内容，由国家发展改革委、财政部发文明确支持领域及中央资金用途。

**「潜在影响」** 符合条件的住宅电梯更新和加装项目、家庭清洁机器人购买及相关企业可能直接受益于财政支持，从而降低项目或购买成本并扩大需求；2026 年加梯补助曾按楼栋层数给予每台 25 万至 30 万元，但 2027 年的补贴标准、资金规模和执行细则尚未公布，实际拉动作用仍不确定。

<details><summary>参考链接</summary>
<ul>
<li>关于2027年实施大规模设备更新和消费品以旧换新政策的通知(发改环资〔2026〕1897号)_政府信息公开_政务公开-国家发展改革委</li>
<li><a href="https://news.qq.com/rain/a/20260718A03YN700">2026老旧小区加装电梯最全新规：条件、费用、补贴、流程一次讲透</a></li>

</ul>
</details>

**标签**: `#国家补贴`, `#设备更新`, `#消费品以旧换新`, `#住宅电梯`, `#清洁机器人`

---

<a id="item-finance-news-2"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成现代化城市基础设施体系，并明确建设改造地下管网 77 万公里。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 这是住房城乡建设部连续编制的第三个全国城市基础设施建设五年规划，明确了“十五五”时期城市基础设施建设的路线图，重点回应管网老化、反复开挖和设施衔接不足等既有城市问题。

**「相关产业需求」** 规划提出建设改造地下管网 77 万公里，并部署停车、供水供热、排水防涝等工程，预计将带动管网材料、工程施工及设施运营需求；但投资规模、资金来源和实施节奏尚未公布，相关企业受益幅度仍不明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.cctv.com/2026/12/29/ARTIk5L4BOanT3G2HZuDt4fK261229.shtml">6部门联合印发《全国城市基础设施建设“十五五”规划》_新闻频道_央视网...</a></li>
<li><a href="https://www.xinhuanet.com/20261230/b8b001923b774561897bfcb6ca26ad46/c.html">我国城市基础设施建设有了“十五五”路线图-新华网</a></li>
<li><a href="https://china.chinadaily.com.cn/a/202612/29/WS6b33ac2ce4b0e14252fd3fdd.html">6部门联合印发《全国城市基础设施建设“十五五”规划》</a></li>
<li><a href="https://www.163.com/dy/article/L2F1U1MP0519C1CN.html">163.com/dy/article/L2F1U1MP0519C1CN.html</a></li>

</ul>
</details>

**标签**: `#城市基础设施`, `#十五五规划`, `#地下管网`, `#公共投资`, `#产业政策`

---