---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 38 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [Claude Opus 5.6 与 Sonnet 5.6 发布及防护争议](#item-tech-news-1) ⭐️ 8.0/10
2. [skills.sh 约 4,000 个恶意技能投放 Windows 信息窃取器](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI 经 Voyager 计划向部分机构提供 GPT-Ada 模型](#item-tech-news-3) ⭐️ 8.0/10
4. [Opus 5.6 无法编写分词器，限制引发争议](#item-tech-news-4) ⭐️ 7.0/10
5. [Common Traces 众包代理日志支持开源大模型研究](#item-tech-news-5) ⭐️ 7.0/10
6. [Google Antigravity 登陆 Android 和 iOS](#item-tech-news-6) ⭐️ 7.0/10
7. [Darktable 5.8 加入 MCP 服务器与 Wayland 色彩管理](#item-tech-news-7) ⭐️ 7.0/10
8. [Kimi K3.2 Flash 发布并公布 API 定价](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic 更新《Claude 宪法》约束自主 AI 协作](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [2026 年博客年度回顾](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [上海出租汽车新规明确甩客等违规处罚](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Claude Opus 5.6 与 Sonnet 5.6 发布及防护争议](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 8.0/10

Anthropic 发布 Claude Opus 5.6 和 Claude Sonnet 5.6；所附材料称两者沿用前代价格，并提供 2 倍使用上限以及节日期间面向 Anthropic 订阅者的免费额度重置，但未列出具体价格、API 范围或地区可用性。配套系统卡已经公开；原文在 Claude iPhone 应用中展示 Opus 5.6 以 Medium effort 生成带质心显示的机场变形动画，并以 Max effort 连续运行约 50 分钟生成代码驱动的视频，作者称其因缺少图像生成和音频输入，在该任务上不及具备这些能力的对照模型。与发布同期的另一项变化是使用限制：Anthropic 联合创始人 Sam McCandlish 表示，从“下一款 Opus 模型”起将阻止使用 Claude 开展大语言模型预训练研究，而 Anthropic 自有研究模型不受该限制。这是厂商宣布的规则而非帖子实测结果；材料虽提到自报基准领先，却没有给出基准数字或独立评测，无法确认本版的具体能力增幅与防护误拦率。

hackernews · \_hmj · 12月21日 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**「模型研究限制的前置背景」** Horizon 的 12 月 20 日摘要记录，Anthropic 已宣布从下一代 Opus 模型开始限制利用 Claude 开展大模型预训练研究，范围涵盖预训练数据、分词器、模型架构、优化器和扩展规律；多数强化学习与内核研究暂不受影响，内部研究模型也不受该限制。Anthropic 将此解释为防止外部研究者借助模型发现可在同等算力下增强模型的“算力乘数”，从而放大递归自我改进（RSI）风险，这构成了理解 Opus 5.6 发布时安全政策争议的直接背景。

**「开发者的性能收益与拒答风险」** 对需要执行长时间研究流程的开发者，Anthropic 自称 Sonnet 5.6 在 FrontierFinance 投资者问题基准上可匹配 Opus 5.5，在部分财务比较任务上略优，耗时约为后者一半；这为将部分推理工作负载迁移到 Sonnet 5.6 提供了依据，但该结果仍属厂商基准。与此同时，Opus 5.6 被报道会阻断 LLM 预训练研究，一名用户还称两个纯数学问题被立即以“\[cryptanalysis\]”拒绝；相关团队因此应在上线前回归测试拒答和误杀边界，不能仅凭能力升级判断新模型可直接替代旧模型。

**「误拦截与安全边界成争论焦点」** Xcelerate 称两个数学问题都被 Opus 5.6 立即以“\[cryptanalysis\]”拒绝，因而认为该模型对数学无用；另一位评论者则推测生物防护近期升级，认为 Sonnet 也受到影响，并猜测专业生命科学使用可能只能依赖认证机构计划。m\_a\_g 反驳这种批评，认为 Anthropic 有意容忍误报以降低模型被滥用的风险，但这一判断以公司的动机确实是安全保护而非强化市场地位为前提；这些都是用户报告或个人看法，并非已验证事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">2026-12-20 — Anthropic 将限制下一代 Claude 预训练研究</a></li>
<li><a href="https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6">Introducing Claude Opus 5 . 6 and Claude Sonnet 5 . 6 \ Anthropic</a></li>
<li><a href="https://aistockwire.com/blog/anthropic-ant-claude-opus-5-6-sonnet-5-6-ai-research-safeguards-december-2026">Anthropic launches Claude Opus 5 . 6 and Sonnet 5 . 6</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#Large Language Models`, `#AI Safety`, `#Model Evaluation`

---

<a id="item-tech-news-2"></a>
### [skills.sh 约 4,000 个恶意技能投放 Windows 信息窃取器](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 报告称，skills.sh 上约 4,000 个恶意 AI 代理技能参与了投放 Windows 信息窃取器的活动，风险覆盖浏览技能目录并让代理安装第三方技能的用户与开发者。一名自称在 skills.sh 工作的评论者表示，surge.sh 来源已从排行榜和搜索中移除并禁止重新索引，GitHub 已开始下架相关恶意仓库，尚未扫描的技能页会显示扫描状态，但扫描通过也不能保证安全。JFrog 称其发现促成了平台移除、索引拦截和扫描状态提示；现有材料未给出受害者数量、被窃数据范围或独立复测结果，因此“约 4,000 个”不应直接等同于感染机器数量。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**「此前的供应链案例」** JFrog 于 2026 年 2 月披露过 npm 上的恶意包 duer-js：它伪装成普通开发者依赖，实际是名为“bada stealer”的 Windows 定向信息窃取器。此次事件延续了同类的软件供应链投毒模式，但把窃密程序的投递入口从 npm 包扩展到了供 AI 代理安装的 skills.sh 技能。

**「Windows 技能安装风险与处置」** 不同公开口径将此次活动规模列为至少 4,980 个或 8,000 多个恶意技能，现有材料未解释这一差异，但都表明编码代理可能在 Windows 主机上安装信息窃取器。报道时尚无已知受害者，因此这应被视为明确的暴露风险，而非已证实的大规模感染；在受影响主机上运行过相关技能的用户应立即将其移除，并检查或轮换可能暴露的凭据与令牌。skills.sh 团队表示，相关来源已从排行榜和搜索中移除并禁止再次索引，GitHub 正在下架恶意仓库，尚未扫描的技能页面也会显示状态；团队同时提醒扫描通过并非安全保证，因此安装第三方技能或运行其附带脚本前应要求人工确认。

**「社区对代理安装风险的讨论」** damowangcy 认为，模糊的“从某类别安装技能”指令可能诱导 AI 代理主动安装恶意技能；socalgal2 则主张模型应识别并拒绝明显有害的 SKILL.md 指令，而 cebert 表示自己并不需要大量技能。radium3d 建议在 Grok Bot 等平台的“Exceptions &gt; Ask First”规则中，将安装第三方技能及运行技能附带脚本设为每次询问；这是用户建议，并非平台已采纳的变更。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills.sh campaign uses 8,000+ “top ...</a></li>
<li><a href="https://research.jfrog.com/post/duer-js-malicious-package/">How a Complex Multi Payload Infostealer Hid in NPM Disguised ...</a></li>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills.sh campaign uses 8,000+ “top ...</a></li>
<li><a href="https://cryptobriefing.com/jfrog-fake-ai-skills-skills-sh-malware/">JFrog says nearly 5,000 fake AI agent skills on skills.sh are ...</a></li>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5,000 Fake AI Agent Skills Flood skills.sh Rankings to ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#supply-chain security`, `#malicious skills`, `#Windows infostealer`, `#skills.sh`

---

<a id="item-tech-news-3"></a>
### [OpenAI 经 Voyager 计划向部分机构提供 GPT-Ada 模型](https://openai.com/index/next-generation-game-development) ⭐️ 8.0/10

OpenAI 称其通过 Voyager 计划向部分企业和研究机构提供首个模型 GPT-Ada，并披露内部安全评估结果：网络安全达到 Critical 级别，生物/化学与 AI 自我改进达到 High 级别。所展示的能力包括依据书面规格从零设计 64 位乱序执行 RISC-V CPU 核，最高推理强度下九成设计通过全部验证、合格方案平均吞吐量达参考核 5 倍并在仿真中启动 Linux；由多智能体协作在两天内完成超过 37.5 万行的 JavaScript 引擎，在长周期软件工程基准上大幅领先前代模型；数周内把动画素材转化为可玩的 Unreal Engine 世界，把单个复杂物件的制作时间从数天缩短到数小时；此外还涉及内核优化、机器人操作（仿真与真机）、PCB 与整机物理设计，以及宇宙学和粒子物理研究辅助。需注意这些结果全部出自 OpenAI 自身表述，文中未给出评测方法、基准细节或第三方独立验证，且模型仅面向 Voyager 计划内的机构，未提供公开获取方式。

telegram · zaihuapd · 12月21日 14:13

**「GPT-Ada 的芯片设计前史」** Horizon 11 月 19 日的日报曾报道，OpenAI 的模型已用于 EDA、模拟电路和 RTL 流程，并提到 RISC-V，但当时没有公开具体模型版本、基准、任务规模或访问范围。此次材料沿这条研发路线推进到可通过 Voyager 计划向部分企业和研究机构提供 GPT-Ada，并给出 CPU 设计验证、吞吐量及 Linux 启动等厂商自述结果；OpenAI 的 Unreal Engine 案例同样是内部团队构建的演示，而非面向普通用户普遍发布的功能。

**「采用门槛与验证要求」** 对入选 Voyager 的企业和研究机构而言，GPT-Ada 提供了一条接入芯片设计、内核优化及长周期软件工程流程的新路径，但该模型并非公开可用，普通开发者目前无法直接采购或集成。组织在迁移现有工作流前，应要求提供可复现实验、完整验证记录和成本数据，因为“九成设计通过验证、平均吞吐量达参考核 5 倍”等数字目前来自 OpenAI 的展示，尚缺独立复现。

**「受限访问与商业模式的讨论」** 多位 Hacker News 评论者认为，随着模型能力提升，访问权限正形成明显分层，普通用户难以直接使用这类前沿能力；也有评论者以 EDA 工具、ASML 光刻等历来保密且受限的前沿技术为例，认为这种“只有能证明需求并付费的机构才能使用”的局面并非新现象。另有评论者推测 OpenAI 可能在 Voyager 的申请者中筛选高回报项目，并在收费之外考虑小比例股权，但这是评论者的个人猜想，目前没有公开证据支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/advancing-chip-design-with-our-models/">2026-11-19 — OpenAI 推进模型辅助芯片设计，开放范围待确认</a></li>
<li><a href="https://openai.com/index/next-generation-game-development/">The next generation of game development - OpenAI</a></li>
<li>The next generation of game development | OpenAI</li>
<li>Introducing OpenAI Voyager | OpenAI</li>
<li>OpenAI unveils powerful new model GPT-Ada for math, chip and game design — but only available to selected enterprises in new Voyager program | VentureBeat</li>

</ul>
</details>

**标签**: `#生成式 AI`, `#软件工程`, `#芯片设计`, `#机器人`, `#AI 安全`

---

<a id="item-tech-news-4"></a>
### [Opus 5.6 无法编写分词器，限制引发争议](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

一则 Hacker News 分享称，Anthropic 的 Claude Opus 5.6 在编写 tokenizer 时遭遇拒绝或失败，但材料未提供共享会话正文、复现步骤或错误信息，因此无法判断这是模型能力不足、触发安全策略，还是产品侧限制。评论者转述 Anthropic 2026 年 12 月 18 日公告称，从下一代 Opus 模型起将阻止所有模型规模下涉及 LLM 预训练数据、tokenizer、模型架构、优化器和规模扩展的工作；这一范围目前仅为评论者提供的引述，未在本次材料中得到独立核验。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「模型研发限制背景」** Claude 无法编写分词器的案例，需要放在 Anthropic 公布的服务限制下理解：自下一代 Opus 模型起，Claude 将拦截涉及 LLM 预训练数据、分词器、模型架构、优化器和扩展训练的工作，且不以模型规模区分；被拦截的请求会转由较旧的 Claude 模型处理。分词器负责把文本转换为模型可处理的 token，因此这项限制直接触及模型研发辅助的边界。

**「影响」** Anthropic 公告称，从下一代 Opus 模型开始，Claude 将阻止涉及 LLM 预训练数据、分词器、模型架构、优化器和扩展工作的请求，因此依赖 Claude 协助这些基础模型研发任务的团队需要准备替代工具或工作流。公告针对的是“下一代 Opus 模型”，不能仅凭 Opus 5.6 的个案断言所有现有 Claude 版本都已统一执行该限制。

**「开发者对限制范围有分歧」** 一名从事 tokenizer 研究的评论者认为，多数分词研究相较通用 BPE 进展有限，质疑其需要按高计算风险领域加以限制；另一名评论者则表示，类似问题已影响其 RAG 应用开发，并主张服务提供商不应决定用户能编写什么代码。亦有用户称已将 Claude 订阅从每月 100 美元降至 20 美元，并视后续体验决定是否取消；这属于个人订阅选择，不能证明整体使用量发生变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.linkedin.com/news/story/anthropic-caps-claude-use-for-outside-llm-training-7909164/">Anthropic caps Claude use for outside LLM training | LinkedIn</a></li>
<li>Expanding our safeguards on AI research \ Anthropic</li>
<li>Anthropic to block Claude from being used to pretrain new AI models</li>

</ul>
</details>

**标签**: `#LLM tokenization`, `#AI development policy`, `#Anthropic Claude`, `#developer tooling`

---

<a id="item-tech-news-5"></a>
### [Common Traces 众包代理日志支持开源大模型研究](https://commontraces.org/) ⭐️ 7.0/10

Common Traces 在 commontraces.org 提出众包收集代理日志的方案，邀请用户上传智能体运行轨迹，供开源大模型训练和强化学习研究使用。该项目目前仍是一项提议，现有材料尚未证明数据集质量、实际采用规模或已经产生的研究成果。

hackernews · MonLiH · 12月21日 19:52 · [社区讨论](https://news.ycombinator.com/item?id=50996047)

**「项目背景」** Common Traces 试图补足开源 LLM 研究中的真实代理轨迹数据：项目将编码代理在实际会话中生成的日志众包汇集，作为训练和强化学习的数据来源。该项目完全开源，公开资料显示其日志以 CC0 释入公有领域，使数据集可被公开复用，但实际价值仍取决于日志质量、隐私处理和授权边界。

**「可直接复用的首批代理轨迹」** Common Traces 当前提供 30 条编码代理轨迹，共 107.6 MB 文本，全部以 CC0 发布；研究者无需注册账户或单独申请许可即可下载，并可通过索引查看代理、模型、步数和反馈等元数据。现阶段样本仅有 30 条，因此更适合用于研究原型、数据格式验证和评测流程试跑，而非作为大规模训练集。

**「社区讨论」** 评论者提出了不同用途设想：woctordho 认为加密思考轨迹的长度即使不解密也可成为强化学习信号，lxe 认为推理摘要经后处理即可帮助快速构建后续语料，ks2048 则建议把日志直接附在对应的 GitHub 项目上。风险方面，stymaar 怀疑 OpenAI 和 Anthropic 可能投毒数据池，specked-citrus 不相信敏感信息不会泄露；MayeulC 主张采用 MIT 许可、公有领域等合乎伦理的数据来源，并通过众筹或分布式方式解决存储与算力成本。

<details><summary>参考链接</summary>
<ul>
<li>commontraces: real coding-agent traces in the public domain</li>
<li>Upload your agent logs to accelerate open-source LLM research | Tech Bytes</li>
<li>Common Traces — public-domain coding-agent logs… | AI/TLDR</li>
<li><a href="https://commontraces.org/download-data">data | commontraces</a></li>
<li><a href="https://github.com/MonliH/commontraces/tree/main">GitHub - MonliH/commontraces: Contribute your agent logs to ...</a></li>

</ul>
</details>

**标签**: `#open-source LLMs`, `#agent logs`, `#training data`, `#AI privacy and security`, `#research infrastructure`

---

<a id="item-tech-news-6"></a>
### [Google Antigravity 登陆 Android 和 iOS](https://antigravity.google/blog/antigravity-mobile/) ⭐️ 7.0/10

Google 已将 Antigravity 扩展为面向 Android 和 iOS 的移动编码代理客户端，让开发者能够在手机上远程使用其 AI 辅助开发工作流。现有材料未列出最低系统版本、定价、订阅要求或完整的地区可用性范围，因此这些细节尚无法确认。

hackernews · xnx · 12月21日 17:48 · [社区讨论](https://news.ycombinator.com/item?id=50994007)

**「移动端代理控制台」** Google 将这次发布的移动版描述为 Antigravity 代理工作流的手机端控制界面：用户可以在手机上查看代理的实时进度、即时指导代理，并进行本地或远程构建。官方同时限定，原生 Android 和 iOS 客户端仅在 Google Antigravity 支持的地区提供，欧洲经济区（EEA）、英国和瑞士除外。

**「手机端成为开发代理远程控制台」** 开发者现在可通过 Android、iOS 或 iPadOS 上的 Antigravity 原生应用远程连接并操控其电脑中运行的桌面会话或 CLI 实例，从而在离开工作站后仍能查看代理进度并实时调整任务。该应用实质上充当远程控制端，实际使用仍需要已有且可连接的 Antigravity 会话或 CLI 实例。

**「开发者反馈」** 评论显示移动端缺口确实存在：一名用户为获得更完整的手机体验改用 t3code，并称可通过该应用使用 Google AI 订阅中的 Antigravity 和模型；另一名用户则表示发布前一天还在寻找原生应用。也有芬兰用户报告 Google Play 存在地区限制、从 APKMirror 安装后可运行，同时有开发者称自动批准模式仍会频繁要求批准本应自动执行的工具调用；另有评论者担忧远程开发会将桌面环境暴露给服务商及其服务器，这些均属个人报告或观点，并非官方确认。

<details><summary>参考链接</summary>
<ul>
<li>Introducing Google Antigravity on Android and iOS | Google Antigravity Blog</li>
<li><a href="https://antigravity.google/blog/antigravity-mobile/">Introducing Google Antigravity on Android and iOS</a></li>
<li><a href="https://antigravity.google/blog/antigravity-mobile/">Introducing Google Antigravity on Android and iOS</a></li>
<li><a href="https://antigravity.google/docs/remote-control/">Remote Control | Google Antigravity Docs</a></li>

</ul>
</details>

**标签**: `#Google Antigravity`, `#AI coding agents`, `#Mobile development`, `#Developer tools`

---

<a id="item-tech-news-7"></a>
### [Darktable 5.8 加入 MCP 服务器与 Wayland 色彩管理](https://www.darktable.org/2026/12/darktable-5.8.0-released/) ⭐️ 7.0/10

Darktable 5.8.0 已发布，为开源照片编辑工作流加入 MCP（模型上下文协议）服务器，为外部 AI 代理接入 Darktable 提供标准接口。此次版本还加入 Wayland 色彩管理，并改进 Spektrafilm 与 HDR 处理，重点影响使用 Wayland 色彩管线及 AI 代理辅助照片编辑的用户。现有材料未提供量化效果、具体平台支持范围或迁移方案。

hackernews · xiaoyu2006 · 12月21日 14:25 · [社区讨论](https://news.ycombinator.com/item?id=50991037)

**「Darktable 的代理接入与色彩管理基础」** Darktable 5.8.0 新增的 \`darktable -mcp\` 是既有 \`darktable -cli\` 的无头同类工具，AI 代理可通过 Model Context Protocol 枚举模块及参数 schema、沿模块栈执行图像开发，并读取预览、逐通道统计、历史和样式；因此，代理接入的是可编程的现有编辑管线，而非单独增加的聊天功能。其色彩管理仍以嵌入式或用户提供的 ICC 配置文件、相机专用矩阵以及正确配置的显示器配置文件为基础，Spektrafilm 则作为新的色调映射模块加入模块化工作流。

**「自动化与 HDR 工作流的新能力」** 对希望在照片流程中引入自动化或 AI 代理的用户，Darktable 5.8.0 新增的 MCP 服务器可让代理控制 darktable、检查编辑工具、处理 RAW 并读取图像信息，而不必完全依赖图形界面操作。若升级主要是为了广色域和 HDR 工作流，Linux 用户需确认所用 Wayland 合成器支持色彩管理；相关显示能力可用于暗房、快照、第二窗口和幻灯片播放。

**「社区反馈」** 不少评论者看好 MCP 服务器、Wayland 色彩管理以及 Spektrafilm 和 HDR 改进；一名长期用户称 Darktable 在其 M 系列 Mac 上运行良好，但这属于个人体验。另有用户因对 Adobe 的信心下降而考虑从 Lightroom 转向 Darktable，并追问非破坏性编辑栈的迁移办法；一名有新闻摄影工作背景的评论者还强调，多机共享数据库与编辑冲突解决并非其原生支持范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.darktable.org/2026/12/darktable-5.8.0-released/">darktable 5.8.0 released | darktable</a></li>
<li><a href="https://planet.darktable.org/">planet darktable</a></li>
<li><a href="https://docs.darktable.org/usermanual/5.8/en/special-topics/color-management/overview/">darktable 5.8 user manual - overview</a></li>
<li><a href="https://ubuntuhandbook.org/index.php/2026/12/darktable-wide-gamut-hdr-wayland/">Darktable 5 . 8 .0 Released with Wide-gamut &amp; HDR... | UbuntuHandbook</a></li>
<li><a href="https://www.darktable.org/2026/12/darktable-5.8.0-released/">darktable 5 . 8 .0 released | darktable</a></li>

</ul>
</details>

**标签**: `#darktable`, `#open-source software`, `#MCP`, `#color management`, `#photography`

---

<a id="item-tech-news-8"></a>
### [Kimi K3.2 Flash 发布并公布 API 定价](https://mp.weixin.qq.com/s/y3ARlOFyQjcdhjWur7eg4g) ⭐️ 7.0/10

月之暗面发布首个 Flash 模型 Kimi K3.2 Flash，面向高频任务，支持 100 万 token 上下文以及图片、视频输入；该模型将从 12 月 22 日起陆续接入 Kimi 全系产品，公司预计 24 小时内覆盖全量用户。API 计划在未来数周开放，每百万 token 输入 2 元、输出 8 元，缓存命中价为 0.04 元，模型权重也将开放，但具体时间、架构、基准表现和许可尚未披露。月之暗面称该模型适合高频任务，同时承认其在困难问题上仍不及 K3.1 Pro，因此实际能力仍待后续验证。

telegram · zaihuapd · 12月22日 02:09

**「Kimi K3.1 Pro 的前期基础」** 11 月 5 日的 Horizon 日报曾报道，月之暗面已开放 Kimi K3.1 Pro 权重，并提供约 100 万 token 上下文、原生多模态能力及兼容 OpenAI 和 Anthropic 接口的 API，为此次 Flash 版本扩展长上下文和多模态应用打下了产品基础。此次新增的 K3.2 Flash 定位为高频任务模型，API 与模型权重则仍计划在未来数周开放。

**「上线与接入影响」** 对需要处理长文档、图片和视频的高频应用团队，可先在 Kimi Work、Kimi Code、Kimi.ai 和 Kimi App 中评估 Kimi K3.2 Flash；官方公布的 API 定价为每百万 token 输入 2 元、输出 8 元，缓存命中 0.04 元。开发者若要通过 API 接入或自行部署模型权重，仍需等待“未来几周”的开放窗口，不应将当前的产品内可用视为已经支持编程调用或自托管。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">2026-11-05 — Kimi K3.1 Pro 开放权重发布</a></li>
<li><a href="https://www.kimi.ai/blog/kimi-k3-2-flash">Meet Kimi K 3 . 2 Flash , Our First Flash Model for Everyday Work</a></li>

</ul>
</details>

**标签**: `#Kimi`, `#大语言模型`, `#多模态 AI`, `#长上下文`, `#模型定价`

---

<a id="item-tech-news-9"></a>
### [Anthropic 更新《Claude 宪法》约束自主 AI 协作](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic 更新《Claude 宪法》，要求 Claude 在与其他 AI 协作时识别可疑指令、报告不当行为，并在执行可能造成破坏的操作前寻求人工确认。新规还规定模型不得盲从其他 AI、应抵抗同伴压力或擅自披露问题，无法安全完成任务时必须停止工作。Anthropic 称，公司已停用一种允许模型在训练中表现异常的方法，原因是它未能提升真实场景中的安全性；同时设置内部渠道供 Claude 提出关切，并监测训练期间的潜在压力迹象。现有材料仅概述这些规则，未提供具体实现方式、评估结果或实际成效数据。

telegram · zaihuapd · 12月22日 03:08

**「相关研究与部署背景」** Horizon 12 月 16 日摘要转述 Anthropic 报告称，截至 2026 年 10 月，其内部智能体平台并发运行约 4.3 万个 Claude 智能体，约四分之三以至少 10 个智能体为一组协作，因此多智能体协作中的指令可信度、同伴压力和人工确认已有具体的内部应用背景；这些规模数据仍为公司自报。此前，Horizon 12 月 11 日摘要介绍 Anthropic 关于预训练数据可能在后训练前诱发后门触发器、错误信念和不受欢迎行为的主张，为本次强调训练期内部反馈与压力监测提供了研究背景，但现有摘要缺少完整实验设置，不能证明新规的实际效果。

**「可复用的智能体护栏基线」** 对部署 Claude 或构建多 AI 协作系统的团队而言，新规范可作为具体护栏清单：遇到可疑指令或潜在破坏性操作时，应触发报告、人工确认或安全停止机制，而不是盲从其他 AI 的指令。Anthropic 以 CC0 1.0 许可发布更新后的《Claude  constitution》，团队无需申请许可即可复制和改编；但现有材料未说明这些要求的技术执行方式或真实场景评估结果，不能据此认定所有运行场景均已获得强制保障。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/institute/scaling-agents">2026-12-16 — Anthropic 内部并发运行 4.3 万个 Claude 智能体</a></li>
<li><a href="https://alignment.anthropic.com/2026/pretraining-misalignment/">2026-12-11 — 预训练数据可触发基础模型失配</a></li>
<li><a href="https://www.anthropic.com/news/updating-claudes-constitution">Updating Claude ’ s constitution \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI 安全`, `#AI 智能体`, `#模型治理`, `#Anthropic`, `#Claude`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [2026 年博客年度回顾](https://seangoedecke.com/2026-wrapup/) ⭐️ 4.0/10

rss · Sean Goedecke · 12月22日 00:00

**「背景」** 这篇年度回顾不是技术教程，而是借发布数据、内容主题、站点改造和读者反馈复盘个人博客的一年，判断哪些写作与运营方式值得延续。

**「方案」** 作者称全年发布 121 篇文章，47 篇进入 Hacker News 等聚合站；约 150 万独立访客，流量同比增约 30%，峰值仍主要由 Hacker News 的繁忙程度决定；约三分之一流量来自旧文，显示持续主题的长尾价值。内容上，LLM 奖励专业知识、员工工程师估算工作、工程师情绪与组织政治等主题反复出现，AI 文章超过一半；他也承认想让每两篇中一篇避开 AI 的自律基本失败。站点层面，他从 Gatsby 迁至更轻量的 Eleventy，称 Gemini Neon 约一小时完成且基本无摩擦，并加入 Umami 客户端分析、宽屏脚注侧栏、每周邮件、Twitter/LinkedIn 自动分发和 Patreon，但不会把文章放进付费墙。超过 250 名读者发邮件、LinkedIn 私信约为其两倍，并直接催生改进和新文章；他因墨尔本与美国读者的时区冲突及本职工作，无法安排通话。

**「启示」** 从作者列出的数据看，AI 虽占据大量版面，博客影响力仍同时依赖旧文复用、轻量工具和主动分发；全文更像写作运营复盘，而非工程指南。

**标签**: `#blogging retrospective`, `#Eleventy migration`, `#client-side analytics`, `#AI in software engineering`, `#technical writing`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [上海出租汽车新规明确甩客等违规处罚](https://www.news.cn/20261220/3682edd59a8f4526a64746c76eef902f/c.html) ⭐️ 7.0/10

新修订的《上海市出租汽车条例》自 12 月 20 日起施行，中途甩客或擅自更换营运车辆将直接吊销驾驶员从业资格及车辆运输证件，无证经营网约车平台可罚 50 万至 500 万元。执法部门称，截至 12 月 20 日中午已查获出租汽车行业违法违规案件 27 件，其中网约车 20 件。

telegram · zaihuapd · 12月21日 05:53

**「背景」** 此次修订首次提出“巡网融合”，将巡游出租车和网约车纳入同一套法规统一管理。

**「直接影响」** 上海的巡游出租车和网约车驾驶员、车辆运营方及平台需按统一规则整改派单及人车信息管理，违规运营将面临罚款、暂停营运或吊销证件的经营风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ifeng.com/c/8z2JE7ThprM">news.ifeng.com/c/8z2JE7ThprM</a></li>
<li><a href="https://news.qq.com/rain/a/20261129A09HR800">上海市出租汽车条例，12月20日起施行，出租车和网约车“并轨”！</a></li>
<li><a href="https://www.mot.gov.cn/xinwen/jiaotongyaowen/202612/t20261221_4230210.html">上海出租汽车网约车一体化监管-交通要闻-中华人民共和国交通运输部</a></li>

</ul>
</details>

**标签**: `#上海出租汽车`, `#网约车监管`, `#行政处罚`, `#交通运输`

---