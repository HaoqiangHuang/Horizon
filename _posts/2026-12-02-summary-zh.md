---
layout: default
title: "Horizon Summary: 2026-12-02 (ZH)"
date: 2026-12-02
lang: zh
---

> 从 38 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [NSA 呼吁立即迁移至后量子密码](#item-tech-news-1) ⭐️ 8.0/10
2. [AT Protocol Spaces 公共测试版上线](#item-tech-news-2) ⭐️ 8.0/10
3. [CellGemma 瞄准细胞响应与癌症疗法研究](#item-tech-news-3) ⭐️ 7.0/10
4. [Code-driven AI illustrations are more useful than images from image models](#item-tech-news-4) ⭐️ 7.0/10
5. [Michael Levin 的“柏拉图空间假说”](#item-tech-news-5) ⭐️ 7.0/10
6. [AI 软件工厂是否不再需要规格？](#item-tech-news-6) ⭐️ 7.0/10
7. [查找 ISP 路由器凭据的方法](#item-tech-news-7) ⭐️ 7.0/10
8. [Astral 发布 ty 1.0，支持 Django](#item-tech-news-8) ⭐️ 7.0/10
9. [亚马逊推出开放权重 MoE 模型 Ergo](#item-tech-news-9) ⭐️ 7.0/10
10. [Outlook 中断或使 M365 商业云营收减少近 5 亿美元](#item-tech-news-10) ⭐️ 7.0/10
11. [空天院完成 1 Tbps 激光无线下行实验](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [腾讯拟削减部分英伟达预算，国产算力采购增加](#item-finance-news-1) ⭐️ 7.0/10
2. [上海年度入境游客首次突破 1000 万人次](#item-finance-news-2) ⭐️ 7.0/10
3. [美国总人口 2026 年或迎首次年度下降](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NSA 呼吁立即迁移至后量子密码](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

NSA 发布指导意见，要求组织立即将可能受量子计算威胁的密码系统迁移至后量子算法，以降低对手在未来具备量子解密能力后窃取存量加密数据的风险。该建议并非宣称现有公钥密码已经被量子计算攻破；但现有材料未说明适用组织范围、指定算法、迁移期限或兼容性要求。

hackernews · intunderflow · 12月2日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50730738)

**「既有分阶段合规时间表」** 此前，NSA 已依据美国国家安全系统政策委员会（CNSS）第 15 号政策公布分阶段要求：自 2027 年起，所有新的商业国家安全系统都必须具备支持抗量子算法的能力，无法支持量子韧性算法的旧系统则须在 2030 年前淘汰。此次“立即加速”建议是在这一既有时间表上，将迁移要求从未来的合规节点进一步前移。

**「后量子迁移需前置到系统设计」** 对防务系统承包商和其他需要保护长期敏感数据的组织，后量子密码迁移必须前置到当前架构与采购阶段，而不能等到量子计算机出现后再替换：应盘点证书、密钥交换、加密库及第三方依赖，并提前验证后量子算法的互操作性。相关解读指出，NSA 的 2027 年 PQC 要求会改变防务系统当前的设计；该建议针对的是“先收集、后解密”的未来风险，并非宣称现有算法已经被破解，因此重点是有计划地准备迁移和兼容性，而非立即停用所有传统算法。

**「社区讨论」** 评论中的主要观点认为，这是一项针对“先窃取、后解密”风险的预防性迁移建议，而不是宣告 RSA 或 ECDSA 已经失守；NSA 使用“transition”和“must prioritize implementation”等措辞，也没有要求立即停用所有非后量子系统。评论者认为此举可能加快 PQC 采用，但缺少具体技术细节、适用范围和时间表，尚不足以判断实际迁移成本与完成期限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4615285/nsa-announces-post-quantum-cryptography-measures-to-safeguard-national-security/">NSA Announces Post-Quantum Cryptography Measures to Safeguard ...</a></li>
<li><a href="https://www.qvhinc.com/news/the-nsa-2027-pqc-requirement-changes-what-defense-systems-need-to-be-designed-for-today">The NSA &#x27;s 2027 PQC Requirement Changes What Defense Systems...</a></li>
<li><a href="https://medium.com/@gregoryjohnunger/harvest-now-decrypt-later-the-quiet-data-war-youre-not-supposed-to-notice-1d9c5211ff23">“ Harvest Now , Decrypt Later ”: The Quiet Data War You’re... | Medium</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cybersecurity`, `#cryptographic migration`, `#NSA guidance`

---

<a id="item-tech-news-2"></a>
### [AT Protocol Spaces 公共测试版上线](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol 的 Spaces 公共测试版现已上线，面向希望构建私密或选择性共享数据应用的开发者。开发者可把私有数据存放在用户自己的 PDS（个人数据服务器）上，并将其关联到一个“space”；其他用户成为该空间成员后，即可获得从该 PDS 读取相应数据的权限。数据仍保留在用户控制的 PDS 中，包括免费 Bluesky 托管的 bsky.social，但目前这更接近供开发者构建应用的基础能力，而非已交付的终端用户功能；来源未提供具体协议版本或客户端兼容要求。

rss · Simon Willison · 12月1日 20:48

**「Spaces 的协议背景」** AT Protocol 此前承载的内容均为公开数据，并会在公共网络中被广泛镜像，其基础部署单元是用户控制的个人数据服务器（PDS）。Horizon 10 月 31 日的日报曾报道，基于 AT Protocol 的联邦式自托管代码协作平台 Tangled 已上线组织功能，但私有仓库仍计划在数周内逐步交付；此次 Spaces 公测为私有数据和群组范围共享提供了协议层的数据与权限模型，但来源尚未表明 Tangled 已接入 Spaces。

**「对开发者与部署方的直接影响」** 对开发者而言，Spaces 公开测试版提供了构建私有和定向共享应用的基础：数据可继续存放在用户自己的 PDS 中，并通过 space 成员资格控制读取权限。外部报道显示，测试版开放一天内已有逾 1,300 个 PDS 主机启用支持，因此部署方仍需确认目标 PDS 是否兼容，并向成员明确数据可见范围，因为 PDS 的隐私保护效果取决于用户能否理解相关数据处理影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tangled.org/blog/forge/">2026-10-31 — Tangled 发布联邦式自托管代码协作平台</a></li>
<li><a href="https://policyreview.info/articles/analysis/personal-information-management-systems-user-centric-privacy-utopia">Personal information management systems : a user-centric privacy ...</a></li>
<li><a href="https://tproger.ru/news/at-protocol-zapustil-publichnuyu-betu-spaces-dlya-privatnyh-dannyh">AT Protocol открыл публичную бету Spaces для приватных данных</a></li>

</ul>
</details>

**标签**: `#AT Protocol`, `#Bluesky`, `#Data Privacy`, `#Open Protocols`

---

<a id="item-tech-news-3"></a>
### [CellGemma 瞄准细胞响应与癌症疗法研究](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

Google DeepMind 展示了 CellGemma，将其定位为一款用于预测细胞在生物和临床情境下变化的模型，目标是帮助加速新癌症疗法的发现。现有讨论将其描述为经微调的大语言模型，并称其上下文可提供不同情境下的平均表达量；但材料未给出完整方法、定量基准结果、开放范围或外部验证，因此目前只能确认其研发定位，不能认定其已证明有效或可直接用于新药研发。

hackernews · estebandalelr · 12月2日 08:41 · [社区讨论](https://news.ycombinator.com/item?id=50726701)

**「CellGemma 的建模前提」** CellGemma 使用“细胞句子”表示细胞状态：把基线基因表达与药物、基因敲低、细胞因子或临床处理等扰动描述配对，并加入药物分子结构或靶点附近的蛋白网络等上下文。第三方技术说明称，该开放语言模型由 Google DeepMind 与宾夕法尼亚大学基于 Gemma 4 E4B 构建，约有 45 亿个有效参数，预测目标是相对数据集平均水平发生上调或下调的基因列表，而非笼统判断药物是否有效。

**「用于候选药物优先级排序」** 据 Google 披露，研究人员可结合遗传与化学筛选数据，让 CellGemma 优先排列预计能提升 GPNMB 表达的候选药物，再在 GPNMB 水平低或不可检测的甲状腺癌细胞系中测试这些药物。实际使用中，模型排名可帮助团队确定湿实验的测试优先级，但结果仍属于待验证的实验假设，不能直接视为临床疗效证据。

**「基准公平性与机制建模争议」** 评论者 LarsDu88 指出，部分对比模型未能超过均值偏移基线，而 CellGemma 的上下文包含不同情境下的平均表达量，因此基准设计是否公平是核心问题。brunohaid 和 awongh 对依靠高层 token 预测来理解细胞机制表示怀疑，akie 则认为即使小网络建模的实际用途有限，这条路线仍可能可行；这些均是评论者观点，现有材料不足以判定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://corollary-labs.com/cellgemma">CellGemma: results, limits and how to run it · Corollary Labs</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer ...</a></li>

</ul>
</details>

**标签**: `#CellGemma`, `#AI for biology`, `#drug discovery`, `#foundation models`, `#gene expression`

---

<a id="item-tech-news-4"></a>
### [Code-driven AI illustrations are more useful than images from image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

The article argues that code-driven AI illustrations are often more useful for professional design work because they remain editable, scalable, and amenable to iterative refinement.

hackernews · gmays · 12月2日 01:56 · [社区讨论](https://news.ycombinator.com/item?id=50724017)

**标签**: `#code-generated graphics`, `#AI illustration`, `#design workflows`, `#Anthropic Claude`, `#SVG`

---

<a id="item-tech-news-5"></a>
### [Michael Levin 的“柏拉图空间假说”](https://www.quantamagazine.org/does-behavior-emerge-from-beyond-the-physical-world-20261130/) ⭐️ 7.0/10

Michael Levin 在 Quanta Magazine 专题文章及其配套论文中提出“柏拉图空间假说”（Platonic Space Hypothesis），试图用包含潜在可能性的计算空间和涌现机制解释复杂系统行为。该框架面向理论生物学与复杂系统研究，但其目前仍是数学化提出的假说和概念框架，并非已经通过实验验证的新机制。

hackernews · ivell · 12月1日 18:05 · [社区讨论](https://news.ycombinator.com/item?id=50718594)

**「理论背景」** 理解该假说的前提，是把“涌现行为”视为系统整体出现了无法直接从单个组成部分读出的行为模式；Levin 的框架试图用潜在的数学空间描述这些模式，并追问生命形态与智能体的新行为是否可从该空间中被“检索”。此前公开的“Platonic Space Symposium”讨论已将争议核心表述为数学是否构成一个独立领域，以及生物模式能否从中被检索，因此这仍是一个可据以设计实验的理论提案，而非已获验证的机制。

**「研究与验证边界」** 对理论生物学和复杂系统研究者而言，这项假说目前更适合作为审视“涌现”的概念框架，而不是可直接用于建模或验证的机制；评估时应将 2020 年至 2026 年 7 月的同行评议实验与概念工作，同“生物系统受非物理柏拉图空间影响”的更强解释主张区分开来。已有批评指出，柏拉图空间式解释存在具体的哲学和解释难题，因此相关实验案例本身不足以证明该框架已经得到验证。

**「评论者质疑框架的实际增量」** 评论者主要质疑这一框架是否提供了超出既有复杂系统语言的新内容：一种意见认为涌现可能只是单元间通常交互加上人类工作记忆限制后的压缩，另一种则认为每个复杂系统都有潜在状态空间，关键问题在于为何要把它们合并为一个“柏拉图空间”。支持者认为这一视角有助于思考隐藏算法，但也有人认为“可变柏拉图空间”接近神秘主义；另有评论者反驳“Xenobots 并未进化出这些任务”的说法，主张细胞形成的进化能力可能在后续进化中以休眠形式保留。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.quantamagazine.org/does-behavior-emerge-from-beyond-the-physical-world-20261130/">Does Behavior Emerge From Beyond the Physical ... | Quanta Magazine</a></li>
<li><a href="https://sweetrationalism.com/articles/biology/michael-levin-platonic-space-symposium-discussion-1-individual-intent-defense-intent-attribution/">Michael Levin &#x27;s Platonic Space Symposium Discussion #1: TAME...</a></li>
<li><a href="https://jackroycroftsherry.substack.com/p/the-problem-with-michael-levins-platonic">The Problem with Michael Levin&#x27;s Platonic Forms</a></li>
<li><a href="https://github.com/jlevy/thinking/blob/main/docs/project/research/research-2026-07-14-michael-levin-platonic-forms-biology.md">research-2026-07-14-michael-levin-platonic-forms-biology.md</a></li>
<li><a href="https://www.scribd.com/document/1062731368/Michael-Levin-s-Platonic-Biology-a-Critical-Review-of-Michael-Levin-s-by-Anatol-Wegner-Medium">Michael Levin&#x27;s Platonic Biology. A Critical Review of ...</a></li>

</ul>
</details>

**标签**: `#emergent behavior`, `#complex systems`, `#Michael Levin`, `#computational theories`, `#theoretical biology`

---

<a id="item-tech-news-6"></a>
### [AI 软件工厂是否不再需要规格？](https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/) ⭐️ 7.0/10

文章把“苦涩教训”延伸至 AI 驱动的软件开发，主张模型能力的提升与算法效率正在削弱显式软件规格的必要性，并质疑传统“AI 工厂”流程是否仍有价值。文章讨论了上下文、模型决策能力和人工审查之间的关系，但现有材料没有提供可复现实验或实际产品数据，因此这仍是一项有争议的作者论断，而非已经证实的行业结论。

hackernews · adtovkat · 12月2日 11:52 · [社区讨论](https://news.ycombinator.com/item?id=50727922)

**「“苦涩教训”的编程背景」** 本文借用“苦涩教训”这一概念审视 AI 编程流程：当基础模型变得更强时，人工搭建的提示词、规格和专用代理工作流可能迅速过时。文章回顾称，Opus 4 配合 Claude Code 曾让代理式编程足以用于周末项目，Opus 4.5 又将其推进到工作场景；代码补全和提示词工程则被列为因后续模型进步而失去价值的早期工作流例子。\[tool-1-1\] \[tool-1-2\] \[tool-1-3\]

**「保留规格与审查，按任务选型」** 现阶段，团队不宜仅因 AI 代理能生成代码就取消领域规格或人工审查：评论者指出，复杂、领域特定任务仍需要人提供上下文并就方案达成一致；而一项包含 336 次代码审查的对比显示，Gemini 4 Neon 找到的缺陷最多，Claude Opus 5.5 快约 2 倍，GPT-6.2 Sol 成本最低。因此，模型选型仍应分别评估缺陷检出、速度和成本，而不是假设单一代理可以取代既有流程。

**「评论区的质疑」** 评论者认为“AI 让规格变得不必要”的说法过强：lapestenoire 指出，CRUD 应用或许可以依靠模型猜测，但复杂、领域特定的问题仍需要人提供上下文并就解决方案达成共识。williamdclt 则提出现实约束，模型迭代速度之快可能让专用 AI 工厂工具在发布时或数月后便因能力落后而被淘汰。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/">The Bitter Lesson Ate Your AI Factory - Stanislav Zmiev&#x27;s blog</a></li>
<li><a href="https://habr.com/en/articles/1100198/">The Bitter Lesson Ate Your AI Factory - Habr</a></li>
<li><a href="https://todayforai.com/en/items/art-73bcf965-2ac">The Bitter Lesson Is Eating Your AI Workflows | Today for AI</a></li>
<li><a href="https://qodex.ai/blog/gemini-4-neon-vs-claude-opus-5-5-vs-gpt-6-2-sol">Gemini 4 Neon vs Opus vs Sol: Best AI for Code Review</a></li>

</ul>
</details>

**标签**: `#AI-assisted software engineering`, `#software specifications`, `#AI agents`, `#large language models`

---

<a id="item-tech-news-7"></a>
### [查找 ISP 路由器凭据的方法](https://xetera.dev/article/finding-your-isp-routers-credentials) ⭐️ 7.0/10

这篇实用指南讨论如何查找 ISP 随附路由器的管理凭据，面向需要配置自有设备、排查登录问题或改用第三方路由器的用户。相关技术范围涉及 ONT 硬件、固件逆向和遗留有线网络，但不同 ISP 的设备、认证方式与网络架构差异很大，不能假定存在通用提取流程。现有材料未提供文章全文、具体路由器型号、操作步骤或复现结果，因此当前信息只能支持方法概览，不能视为已经验证的通用漏洞。

hackernews · 8organicbits · 12月2日 00:08 · [社区讨论](https://news.ycombinator.com/item?id=50723105)

**「背景」** 要改用自有路由器或接入设备，运营商链路通常仍需完成 ISP 侧的认证；在 GPON 场景中，评论者提到可编程的“ONT 棒”可插入自有路由器的 SFP+ 端口并代为登录 ISP。评论者还回顾了两类获取认证材料的方法：早期未加密的 DOCSIS 网络可用混杂模式网卡抓取明文配置，而 AT&amp;T 的 Pace 8256AC 则有人通过转储闪存、反汇编固件和改写 squashfs，恢复供第三方路由器使用的 802.1X 证书。

**「用户可改用自有路由器」** 对能够取得运营商路由器凭据或兼容 ONT 的用户，实际影响是可以改用自有路由器，而不必继续使用运营商提供的设备；GPON 场景已有使用 ONT/ONU 搭配 Keenetic 等路由器的替代方案。不同 ISP 和设备的接入条件并不相同，某些 802.1X 场景还需要从路由器固件中恢复证书，因此迁移前应确认认证方式及硬件兼容性。

**「社区经验」** 评论者提供了若干替代方案：有人称 GPON 网络可使用可编程的“ONT stick”插入自有路由器的 SFP+ 端口以完成 ISP 登录；另一人则通过转储 AT&amp;T Pace 8256AC 的闪存、反汇编固件并改写 squashfs，恢复了供第三方路由器使用的 802.1X 证书。早期 DOCSIS 社区经验还提到，在流量尚未普遍加密的年代可借混杂模式网卡观察网络流量；另有用户称 Fritz\!Box 的内置抓包功能也有助于凭据排查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=FSYDtaRVlt0">GPON ONU - Чудо замена операторского роутера - YouTube</a></li>
<li><a href="https://net-zona.vercel.app/articles/g/gp/gpon-ont-f670l.html">GPON ONT F670L: характеристики, настройка и решение проблем</a></li>

</ul>
</details>

**标签**: `#networking`, `#router-security`, `#embedded-systems`, `#reverse-engineering`, `#ISP`

---

<a id="item-tech-news-8"></a>
### [Astral 发布 ty 1.0，支持 Django](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 7.0/10

Astral 的 Python 类型检查器 ty 发布 1.0，并称该版本现已推荐用于生产环境。Astral 表示，ty 已成为 OpenAI 默认且部署范围最广的类型检查器，覆盖数百万行关键 Python 代码；其内部迁移的中位速度提升 24 倍，峰值内存使用量降低 73%，但这些数据来自供应商披露。ty 1.0 内置 Django 支持，但项目必须同时安装 django-types 软件包。

rss · Simon Willison · 12月1日 21:53

**「背景」** Python 静态类型检查器通过分析代码中的类型信息来辅助发现类型不一致，因此 ty 达到 1.0 意味着 Astral 已明确建议将其用于生产环境。对 Django 开发者而言，ty 的内置支持并非仅安装 ty 即可启用，项目还必须安装 django-types。

**「实际影响」** 对于类型检查耗时和内存占用较高的 Python 团队，ty 1.0 已可纳入生产评估：OpenAI 称，其内部迁移到 ty 后检查速度中位数提升 24 倍、峰值内存降低 73%，覆盖数百万行关键 Python 代码；这些是 OpenAI 内部数据，并非独立基准。使用 Django 的项目若要启用 ty 的内置支持，还需同时安装 django-types。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://astral.sh/blog/ty-1.0">ty 1 . 0 : an extremely fast Python type checker and language server</a></li>

</ul>
</details>

**标签**: `#Python`, `#Static Type Checking`, `#Developer Tools`, `#Django`, `#Astral`

---

<a id="item-tech-news-9"></a>
### [亚马逊推出开放权重 MoE 模型 Ergo](https://pasqualepillitteri.it/en/news/38315/amazon-launches-ergo-open-weights-model-1-1-trillion-parameters) ⭐️ 7.0/10

据报道，亚马逊在 12 月 1 日的 re:Invent 大会上发布首个自研开放权重模型 Ergo，并通过 Amazon Bedrock 上线；该模型采用 MoE 架构，总参数为 1.1 万亿，每个 token 激活 550 亿参数。Bedrock 定价为每百万输入 token 1 美元、每百万输出 token 3 美元。亚马逊称 Ergo 的跑分在开放权重模型中位居第一或第二，仅次于月之暗面的 Kimi，但落后于 OpenAI 和 Anthropic 的闭源模型；其代码运行成本据称为 Claude Opus 5.5 的十分之一、比 Kimi K3.1 Pro 低 10%，不过这些性能与成本结论尚缺少完整基准、许可证和模型卡等材料及独立验证。

telegram · zaihuapd · 12月2日 02:00

**「Kimi K3.1 Pro 的前序基线」** Ergo 的直接比较对象是月之暗面的 Kimi K3.1 Pro。Horizon 的 2026 年 11 月 5 日日报曾报道，Kimi K3.1 Pro 已在 Hugging Face 开放权重，官方称其为原生多模态智能体模型，具有 2.8T 总参数、104B 激活参数、约 100 万 token 上下文，并采用 MXFP4 量化；这些信息构成当前报道衡量 Ergo 开放权重排名与代码成本时的前序基线，但并非对 Ergo 新数据或对比结论的独立验证。

**「部署选择与成本取舍」** Ergo 为开发者提供了两条具体路径：通过 Amazon Bedrock 调用，或依据 Ergo 1.0 许可证取得权重和配置文件后自行部署；需要定制或迁移运行环境的团队可据此采用该模型，但正式使用前仍需核对完整许可证条款。第三方评测显示 Ergo 支持 100 万 token 上下文，仅处理文本输入并输出文本，同时在同规模开放权重模型中价格偏高且输出较冗长，因此多模态工作流不能视为直接兼容，预算测算也应计入输出长度和 Bedrock 调用成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">2026-11-05 — Kimi K3.1 Pro 开放权重发布</a></li>
<li><a href="https://aws.amazon.com/products/ergo/">Open-Weight LLM - Amazon Ergo - AWS</a></li>
<li><a href="https://artificialanalysis.ai/models/amazon-ergo">Amazon Ergo: Intelligence, Performance &amp; Price Analysis</a></li>
<li><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html">Amazon Ergo Open-Weights License - Amazon Bedrock</a></li>

</ul>
</details>

**标签**: `#Amazon`, `#开放权重模型`, `#MoE`, `#Amazon Bedrock`, `#大语言模型`

---

<a id="item-tech-news-10"></a>
### [Outlook 中断或使 M365 商业云营收减少近 5 亿美元](https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html) ⭐️ 7.0/10

微软商业业务 CEO 阿尔托夫 12 月 1 日称，11 月 Outlook 服务中断持续近一天，预计将使 Microsoft 365 商业云业务营收同比增速下降 1 至 2 个百分点。CNBC 报道称，营收损失可能接近 5 亿美元，微软股价当日下跌 2%；欧洲和亚洲用户受影响更重，微软将按服务级别协议承担相应成本。现有转述尚未提供故障原因或技术细节。

telegram · zaihuapd · 12月2日 07:30

**「中断范围与初步排查」** 这次故障并非仅影响 Outlook：微软表示问题可能波及所有地区的 Microsoft 365 服务连接，Teams 和 Copilot 等服务也受到影响。事故于 2026 年 11 月 12 日美东时间约下午 1 点开始，微软当时已排除网络攻击这一原因。

**「企业应核查多服务影响与 SLA 补偿」** 此次中断并非仅限于 Outlook，Teams 和 Copilot 也受到影响，使用这些服务的组织应排查相关工作流及业务连续性风险。微软表示将按服务级别协议承担相应代价，受影响客户可核查服务记录并申请 SLA 额度补偿。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomsguide.com/news/live/microsoft-outlook-down-live-updates-outage-11-12-26">Outlook , Microsoft 365 , Teams and more down for... | Tom&#x27;s Guide</a></li>
<li><a href="https://www.techradar.com/news/live/outlook-outage-nov-2026">Microsoft outage live — Outlook and Teams returning to... | TechRadar</a></li>
<li><a href="https://lazyadmin.nl/office-365/microsoft-365-outage-november-2026/">Microsoft 365 Outage - Current Status and SLA Credits — LazyAdmin</a></li>
<li><a href="https://www.techradar.com/news/live/outlook-outage-nov-2026">Microsoft outage live — Outlook and Teams returning to... | TechRadar</a></li>

</ul>
</details>

**标签**: `#Microsoft 365`, `#Outlook`, `#云服务可靠性`, `#服务中断`, `#营收影响`

---

<a id="item-tech-news-11"></a>
### [空天院完成 1 Tbps 激光无线下行实验](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

中国科学院空天信息创新研究院联合多家单位，在中国遥感卫星地面站密云站完成超高速率激光通信无线实验，最高下行速率达到 1 Tbps；研究团队称，这刷新了国内激光通信速率纪录。实验在大气湍流较强的条件下实现小时级稳定零误码通信，传输效率稳定在 95% 以上，并被提出为遥感卫星和 6G 卫星网络的 Tbps 级高速通信技术方案。报道未披露链路距离、设备配置和完整测试方法，也未提供独立验证，因此这一纪录目前主要依据研究团队结论。

telegram · zaihuapd · 12月2日 10:40

**「技术背景」** 卫星激光通信的关键难点之一是地面大气湍流，公开的高轨星地激光通信实验系统采用了自适应光学联合模式分集方案。2023 年 6 月，中科院空天信息创新研究院曾以自研 500 毫米口径激光通信地面系统连接吉林一号 MF02A04 卫星；同期公开报道指出，面向 6G 卫星网络的 Tbps 级星地激光通信尚无成熟工程技术方案，仍是重点攻关方向。

**「卫星链路方案的工程影响」** 对卫星通信与 6G 卫星网络研发方而言，该实验提供了地面站太比特级激光下行链路的候选方案，可用于评估遥感卫星高速回传和 6G 星地连接方案。但这是研究团队报告的地面站实验，尚非在轨链路验证，且缺少传输距离、设备配置、测试方法和独立复核，现阶段不宜将 1 Tbps 视为可直接部署的容量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/035/627.htm">面向 6G 卫星网络，我 国 完成 Tbps ...</a></li>
<li><a href="https://laser.ofweek.com/2023-10/ART-240002-8440-30612802.html">卫星 激 光 通 信 日渐火热！ 一文带你读懂技术、机遇与挑战 - OFweek...</a></li>
<li><a href="https://www.researching.cn/ArticlePdf/m00006/2025/45/13/1306036.pdf">自适应 光 学 联合模式分集的高轨卫星对地 激 光 通 信 ? 实 验 特邀</a></li>
<li><a href="https://www.ithome.com/1/035/627.htm">面向 6 G 卫 星 网 络，我国完成 Tbps ...</a></li>

</ul>
</details>

**标签**: `#激光通信`, `#卫星互联网`, `#6G`, `#光通信`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [腾讯拟削减部分英伟达预算，国产算力采购增加](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 7.0/10

据路透社报道，腾讯拟将 2027 年原定至少 300 亿元的英伟达芯片采购预算中的至多一半转向华为等国产算力，阿里和字节跳动也在调整部分预算，以应对美国对海外数据中心高端算力租用的限制。

telegram · zaihuapd · 12月2日 05:34

**「背景」** 此前，字节跳动、阿里和腾讯据路透社报道已于 2026 年 10 月订购逾 300 万块英伟达 RTX PRO 5500 显卡，标示总价超过 350 亿美元。

**「行业影响」** 若三家公司按报道在 2027 年调整预算，中国数据中心和国产芯片产业的采购结构将随之改变，华为、燧原、平头哥和寒武纪可能获得更多订单，但先进制程代工及扩产受限意味着短期供给仍难满足需求；腾讯 2027 年总支出预计回落，阿里也可能将数据中心长期目标下调 20 吉瓦。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bnnbloomberg.ca/business/company-news/2026/10/20/bytedance-alibaba-tencent-place-over-us35-billion-worth-of-nvidia-chip-orders-reuters-exclusive/">ByteDance , Alibaba , Tencent order Nvidia chips : Reuters</a></li>
<li><a href="https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/">EXCLUSIVE: Tencent, Alibaba, and ByteDance shift Nvidia ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#Chinese semiconductors`, `#data centers`, `#export controls`, `#cloud computing`

---

<a id="item-finance-news-2"></a>
### [上海年度入境游客首次突破 1000 万人次](https://m.thepaper.cn/newsDetail_forward_34606751) ⭐️ 7.0/10

12 月 2 日，一名德国旅客抵达浦东国际机场，成为上海 2026 年第 1000 万名入境游客，年度入境游客首次突破 1000 万人次。上海市文化和旅游局称，受免签政策带动，2026 年以来全市入境游客同比增长 26.9%，提前实现 2030 年年度入境游客 1000 万人次以上的规划目标。

telegram · zaihuapd · 12月2日 08:04

**「背景」** 上海此前将 2030 年年度入境游客达到 1000 万人次以上列为规划目标；市文化和旅游局称，免签政策带动今年入境游客同比增长 26.9%，使目标提前实现。

**「影响」** 免签政策推动的入境客流增长正在扩大上海酒店、景区和旅游服务商的国际客源需求，并带动旅游消费，但现有报道未披露游客消费额，无法量化行业受益幅度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260527A0A0K200">2026年中国入境游：开放红利释放，消费升级驱动新增长</a></li>
<li><a href="https://www.shanghai.gov.cn/nw4411/20260123/afe8bcc019fb46c38f4bec8781933673.html">乘着免签政策东风 去年上海入境游接待总量超936万人次 “入境游第一站”...</a></li>

</ul>
</details>

**标签**: `#上海旅游`, `#入境旅游`, `#免签政策`, `#旅游消费`

---

<a id="item-finance-news-3"></a>
### [美国总人口 2026 年或迎首次年度下降](https://finance.yahoo.com/economy/articles/us-population-poised-historic-decline-110000703.html) ⭐️ 7.0/10

美国企业研究所和布鲁金斯学会预计，受特朗普政府收紧移民政策影响，2026 年美国全年移民净流出 61.5 万人，可能使总人口自 1790 年有统计以来首次年度下降；这仍是预测。两家智库估计，相比每年净流入约 100 万人的基准，移民减少可能拖累 2026 年美国 GDP 增速 0.16 至 0.21 个百分点。

telegram · zaihuapd · 12月2日 11:59

**「背景」** 作为对比，美国人口普查局 2023 年曾预测美国人口要到 2081 年才会开始下降；美国企业研究所和布鲁金斯学会则以每年约 100 万人的移民净流入为基准，估计移民政策收紧造成的净流出将抵消人口自然增长。

**「经济影响」** 美国企业研究所和布鲁金斯学会估计，若预测兑现，移民净流出将压缩美国劳动力供给，并使 2026 年 GDP 增速较每年净流入约 100 万人的基准低 0.16 至 0.21 个百分点。

**标签**: `#美国人口`, `#移民政策`, `#GDP增长`, `#经济预测`

---