---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 39 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [星舰第 16 次试飞实现两级完整回收](#item-tech-news-1) ⭐️ 9.0/10
2. [Samba 修复可匿名窃取密码哈希的 9.8 分漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [Mistral 启动科研合作计划 Discovery](#item-tech-news-3) ⭐️ 7.0/10
4. [OpenRouter 推出 Verified ZDR 标识](#item-tech-news-4) ⭐️ 7.0/10
5. [Aurora Silicon 开放 M1–M6 Linux 测试版](#item-tech-news-5) ⭐️ 7.0/10
6. [Gemini 后训练问答引发前沿竞争力争议](#item-tech-news-6) ⭐️ 7.0/10
7. [Git 2.98 发布并为 Git 3.0 铺路](#item-tech-news-7) ⭐️ 7.0/10
8. [MiniMax M4 完成百万门级芯片设计流程](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenWrt 25.12.7 修复 uhttpd 未授权 root 命令执行漏洞](#item-tech-news-9) ⭐️ 7.0/10
10. [堪萨斯州失业保险系统遭 AI 攻击后进入紧急状态](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [京东集团拟向追觅科技注资纾困](#item-finance-news-1) ⭐️ 7.0/10
2. [美国国会通过《死亡押注法案》](#item-finance-news-2) ⭐️ 7.0/10
3. [标普下调英伟达长期信用评级至 AA-](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [星舰第 16 次试飞实现两级完整回收](https://www.spacex.com/launches/starship-flight-16) ⭐️ 9.0/10

据该 Telegram 帖援引的 SpaceX 资料，星舰第 16 次试飞于 12 月 21 日从得州 Starbase 2 号发射台升空，12 月 22 日返回；超级重型助推器和星舰均由塔架机械臂捕获，构成其所称的轨道发射系统首次“两级完整回收”。助推器使用 33 台猛禽发动机，完成热分离和返航后成为首个完成发射与返回的 V3 助推器；星舰在轨飞行约 22 小时、部署 24 颗 Starlink V3 卫星后再入并被捕获。现有材料属于转述，虽附有 SpaceX、BBC 和 CNN 链接，但未提供独立测量或完整技术验证，因此任务数据及“首次”表述仍应视为所引来源的声明。

telegram · zaihuapd · 12月23日 00:58

**「从飞船捕获到整箭回收」** Horizon 的 11 月 15 日日报曾报道，Starship 第 15 次飞行已捕获返回的飞船，但当时尚无捕获后检查结果或复用成本数据。此次报道所称的新进展，是第 16 次飞行进一步捕获了 V3 超级重型助推器，从而尝试实现两级完整回收；其中“轨道发射系统首次全回收”仍是来源帖的表述。

**「两级级段均可回收」** 此次轨道任务首次让 SpaceX 在飞行结束后同时保住超级重型助推器和星舰两个主要级段，团队可对两者进行回收后检查、翻修和复飞验证，而不必在本次任务后直接报废两级。现有证据仅确认两级均被塔架捕获，尚未证明它们已完成复飞或达到运营可靠性，因此成本和发射频次的实际改善仍取决于后续周转测试。

**「成本与可靠性成为讨论重点」** Hacker News 评论者 Diederich 按约 100 万美元的甲烷与液氧成本和约 6 万公斤入轨载荷估算，仅燃料成本约为每公斤 17 美元，并认为其余成本和“航空级”可靠性将决定最终入轨价格；这些数字与假设属于评论者估算。另有评论者将 33 台发动机方案当年受到的质疑与此次完整回收作历史对照，一名用户则称首次现场观看发射比观看回放更具感染力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.spacex.com/launches/starship-flight-15">2026-11-15 — SpaceX 在 Starship 第 15 次飞行中捕获飞船</a></li>
<li><a href="https://www.cnbc.com/2026/12/22/spacex-wraps-starship-test-flight-with-recovery-of-booster-and-rocket.html">SpaceX wraps Starship test flight with recovery of booster and rocket</a></li>

</ul>
</details>

**标签**: `#SpaceX`, `#Starship`, `#可重复使用火箭`, `#发射回收`, `#Starlink`

---

<a id="item-tech-news-2"></a>
### [Samba 修复可匿名窃取密码哈希的 9.8 分漏洞](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 已发布 4.25.4、4.24.11 和 4.23.15，修复 CVSS 9.8 的 CVE-2026-125632；该漏洞影响 3.4.0 以来所有版本，未经认证的攻击者每次请求最多可读取 8 KiB 服务器内存，从而获取密码哈希，并可能进一步接管域控制器。受影响系统应立即升级；更新后已经泄露的密码仍然有效，疑似遭到入侵的管理员还需轮换相关密码。设置“restrict anonymous = 2”只能阻止匿名攻击，不能替代漏洞修复。

telegram · zaihuapd · 12月22日 06:31

**「Samba 的分支维护」** Samba 的安全修复按并行维护分支发布，同一漏洞通常会有多个对应的补丁版本；此次公告同时发布 4.25.4、4.24.11 和 4.23.15，分别面向 4.25、4.24 和 4.23 系列。由于 CVE-2026-125632 影响 3.4.0 以来的所有版本，运维人员需要先确认实际运行的 Samba 分支，再选择相应的安全更新，而不能只根据最高版本号判断是否已修复。

**「立即升级并轮换凭据」** 域控制器及可从不可信网络访问的 Samba 服务器应立即升级至修复版本 4.25.4、4.24.11 或 4.23.15，因为该漏洞影响 Samba 3.4.0 以来的所有版本，且无需认证即可读取服务器内存。泄露的密码哈希足以登录对应账户，因而安装补丁不能使已泄露凭据失效；疑遭入侵的管理员还需在升级后轮换相关本地或域账户密码，并优先检查域控制器上的 Administrator 等高权限账户。设置“restrict anonymous = 2”只能阻止匿名攻击，不能替代升级和凭据轮换。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>
<li><a href="https://metascan.ru/blog/cve-2026-125632-samba-rpc">CVE - 2026 - 125632 — раскрытие памяти Samba через... | METASCAN</a></li>

</ul>
</details>

**标签**: `#Samba 安全`, `#CVE-2026-125632`, `#密码哈希泄露`, `#匿名远程攻击`

---

<a id="item-tech-news-3"></a>
### [Mistral 启动科研合作计划 Discovery](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral 宣布研究合作计划 Mistral Discovery，目标是让科研人员和产业团队使用其前沿模型解决科学及工业难题，并把合作方提出的高难度问题反馈到模型研发中。合作方包括 CNRS、INRIA、大学、CERN、ASML 和 Samsung，相关工作将围绕这些场景开发研究工具。现有材料仅说明合作框架与目标，未公布已交付的研究成果、性能基准或可复现评估，因此目前应视为一项已宣布的研发计划，而非经验证的能力提升。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**「开放模型与跨机构科研协作」** Mistral Discovery 的技术背景是将开放、主权自主的前沿 AI 模型接入实际科研协作：团队由领域科学家、AI 研究员和工程师组成，强调可复现性、开放工具，以及与 CNRS、INRIA、CERN 等机构合作。该计划以跨学科团队解决科学难题为出发点，但现有材料尚未给出具体研究成果或性能基准。

**「对合作研究者的实际影响」** Mistral Discovery 为 CNRS、INRIA、各大学、CERN、ASML 和三星等合作方参与科研工具开发提供了明确路径，合作中遇到的科学和工业难题也将反向进入 Mistral 的模型研发。不过，官方目前仅表示正在“奠定基础”，尚未公布工具的上线时间、开放方式或验证结果，因此参与团队暂不能将其视为可直接使用或已能提升科研产出的能力。

**「社区关注项目定位与模型表现」** 评论者将该计划与 OpenAI 的 Voyager 项目类比，认为两者宣传目标相近，而公众认知和信任可能是主要区别；也有人希望面向计算化学和结构生物学的研究工具能成为 Codex 和 Claude 之外的另一种选择。讨论还转向 Mistral Nano，有用户称赞其智能表现并期待更大的 Mistral 5 模型，但没有提供基准数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery: Open Science Research Team | Mistral</a></li>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery : Open Science Research Team | Mistral</a></li>
<li><a href="https://news.ycombinator.com/item?id=51008586">Mistral Discovery : Frontier AI in the hands of scientists | Hacker News</a></li>

</ul>
</details>

**标签**: `#AI for science`, `#Mistral AI`, `#frontier models`, `#research agents`, `#industry partnerships`

---

<a id="item-tech-news-4"></a>
### [OpenRouter 推出 Verified ZDR 标识](https://openrouter.ai/blog/announcements/verified-zdr/) ⭐️ 7.0/10

OpenRouter 推出“Verified ZDR”标识，供开发者在选择 AI 模型 API 提供商和路由时，识别提供更强数据留存保护的供应商。该变化主要解决提供商的识别与筛选问题；现有材料未说明其判定标准、验证范围或是否排除自动化内容筛查，因此它更适合作为筛选信号，而非已经独立证明的“零数据留存”保证。

hackernews · Seattle3503 · 12月22日 20:33 · [社区讨论](https://news.ycombinator.com/item?id=51012951)

**「“零数据保留”标签的既有背景」** “零数据保留”（ZDR）是 API 服务商不持久保留用户请求数据的承诺；在路由平台中，该承诺还需覆盖实际处理请求的下游提供商。Horizon 11 月 22 日的日报曾报道，OpenRouter 因 MiniMax 提示词可能被第三方读取而撤下相关端点的 ZDR 标签，但当时缺少各方完整声明，影响范围与成因尚未获得独立确认；此次“可验证 ZDR”由此前的标签调整与验证需求延伸而来。

**「对 API 使用者的实际影响」** 开发者现在可以按“Verified ZDR”标识识别 OpenRouter 端点；OpenRouter 称，符合该层级的服务商须通过季度独立审计或严格第三方风险管理审查，为发送敏感提示词的 API 工作流提供了更明确的选型条件。该标识并非永久保证：OpenRouter 近期曾撤销三家推理商的 125 个端点的 ZDR 资格，因此调用前仍需核对具体端点的当前状态，并自行确认地域路由和性能要求。

**「评论者质疑实际保障」** nwlieb 认为，自动且可能误报的 CSAM 检测机制不符合严格的零数据保留定义；Fergusonb 则表示该功能省去了手工维护“更可信”提供商名单的工作，并希望进一步加入量化指标。teruakohatu 指出网站未清楚说明请求的地理路由，BOOSTERHIDROGEN 仍无法确认中转 API 端点是否会拖慢模型，markasoftware 则建议直接选择采用可信执行环境的 tinfoil.sh 等服务商；这些疑虑和建议尚无验证数据支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50585962">2026-11-22 — OpenRouter 警告 MiniMax 提示词或遭第三方读取</a></li>
<li><a href="https://openrouter.ai/blog/announcements/verified-zdr/">Introducing Verified ZDR on OpenRouter</a></li>
<li><a href="https://www.ipcrime.com/2026/11/22/openrouter-three-providers-removed-125-zdr-endpoints-ai-prompt-privacy-2026/">OpenRouter Privacy Probe: MiniMax Explains URL Logging and...</a></li>

</ul>
</details>

**标签**: `#AI APIs`, `#Privacy`, `#Zero Data Retention`, `#OpenRouter`, `#LLM Infrastructure`

---

<a id="item-tech-news-5"></a>
### [Aurora Silicon 开放 M1–M6 Linux 测试版](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon 宣布其面向 Apple Silicon M1–M6 的 Linux 支持进入 beta 阶段，面向希望在 Mac 硬件上运行 Linux 的用户。当前材料未提供发行镜像、系统要求、逐芯片兼容性矩阵或安装流程，因此不能将“覆盖 M1–M6”理解为所有型号都已实现无缺陷支持。早期用户称 M1 Air、M4 Air、M5 Max MacBook Pro 和 M6 Mac mini 已能运行，并认可速度、续航和睡眠表现，但 M3 游戏体验仍待优化，M6 最初还需手动修补显示和 GPU 问题。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「Apple Silicon 的 Linux 移植基础」** Apple Silicon 上的 Linux 支持需要专门将 Linux 内核和驱动适配到 M 系列芯片及 Mac 硬件，而不只是运行通用 ARM64 镜像；Asahi Linux 文档正是面向这一移植平台。Horizon 在 11 月 8 日的摘要中曾记录 Asahi Linux 在 Linux 7.3 周期继续推进 Apple Silicon 支持，并同步发布 Fedora Asahi Remix，表明相关内核与发行版适配在 Aurora 此次测试版之前已持续进行。

**「M1 至 M6 Mac 可原生运行 Linux」** Aurora Silicon 的公开测试版使多数配备 M1 至 M6 芯片的 Mac 用户无需虚拟机即可将 Linux 与 macOS 并存安装，为双系统开发、测试和日常 Linux 使用提供了可行方案。安装器已针对显示、扬声器和 Wi-Fi 等硬件适配内核与驱动，但早期用户仍报告 M3 游戏表现不佳、M6 安装及显示和 GPU 补丁不够顺畅，因此部署前应按具体机型验证兼容性并保留 macOS。

**「能否作为日常主力系统」** 评论者 erikwb 认为 M1 Air、M4 Air 和 M5 Max MacBook Pro 已可日常驱动，同时指出 M3 游戏体验仍不理想；zamadatix 称 M6 Mac mini 能运行，但最初需要修补显示和 GPU。frostbyte64 因 Omarchy 基础而暂不尝试，abc42 则肯定 Asahi 对 Linux ARM 的先驱作用，并预测其拒绝 LLM 代码的立场可能使项目继续落后；这些均为社区评价和预测，并非发布方承诺。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/11/progress-report-7-3/">2026-11-08 — Asahi Linux Progress Linux 7.3</a></li>
<li><a href="https://asahilinux.org/docs/">Porting Linux to Apple Silicon - Asahi Linux Documentation</a></li>
<li><a href="https://appleinsider.com/articles/26/12/22/aurora-silicon-beta-brings-linux-to-every-apple-silicon-generation">Aurora Silicon beta brings Linux to all Apple Silicon variants</a></li>
<li><a href="https://www.macrumors.com/2026/12/22/linux-beta-supports-macbook-neo-and-m6/">New Linux Beta Supports MacBook Neo and M 6 Macs - MacRumors</a></li>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#ARM64`, `#hardware compatibility`

---

<a id="item-tech-news-6"></a>
### [Gemini 后训练问答引发前沿竞争力争议](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/) ⭐️ 7.0/10

Google DeepMind 发布了一篇面向开发者和研究者的问答，讨论 Gemini 的后训练与提示词工作。现有材料未提供具体训练方法、模型版本、评测数字或发布安排，因此无法据此确认 Gemini 已重返公开可用的前沿水平。

hackernews · xnx · 12月22日 19:47 · [社区讨论](https://news.ycombinator.com/item?id=51012173)

**「背景」** Horizon 12 月 4 日日报曾报道，Google 已开始向 Google 搜索 AI 模式的 Pro 和 Ultra 订阅用户推送 Gemini 4 Neon，但当时未公布架构细节或性能基准。此次问答展示的 Gemini 模型卡已包括 Helium 和 Neon，讨论重点因而是这些公开模型背后的后训练能力：Melvin Johnson 称其团队重建了 Gemini 后训练流程、构建安全代理，并让 10 万名 Google 工程师通过日常工作持续进行测试。

**「模型选型应按工作流复测」** 这次 Gemini 后训练问答不能单独作为“重回前沿”的采购依据：有评论者称 Neon 在 Zapier 商业工作流中胜过 Claude Opus 5.6，但 Artificial Analysis 仍将 Opus 5.6 列为综合榜首，并称其相对 Opus 5.5 的最大增幅出现在科学、编程和代理自动化；Anthropic 模型页还标注 Terminal-Bench-Science 0.1 的每模型标准误差为 ±3.5–5 分。开发团队应先在自身工作流上对 Gemini 与竞品进行复测，再决定是否迁移生产流量；若通过 OpenRouter 使用 Opus 5.6，则可利用 Google Vertex、Claude Platform on AWS、Azure、Amazon Bedrock 和 Anthropic 五个提供商，以及自动故障转移和路由固定或排除能力。

**「评论者质疑公开竞争力」** 评论者 tgtweak 认为 Google 的强模型可能长期仅供内部使用，公开产品目前至多接近其所说的中档前沿水平。hbarka 则援引一份未经当前材料核实的 Zapier 报告，称 Neon 在特定业务流程评测中胜过 Claude Opus 5.6；这些观点显示，基准测试与实际任务表现之间的差异仍是争论核心。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/">How Google got Gemini back to the frontier</a></li>
<li><a href="https://x.com/Google/status/2128672364518887798">2026-12-04 — 谷歌搜索全球推送 Gemini 4 Neon</a></li>
<li><a href="https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6">Claude Opus 5 . 6 takes the #1 spot on the Artificial... | Artificial Analysis</a></li>
<li><a href="https://www.anthropic.com/claude/opus">Claude Opus \ Anthropic</a></li>
<li><a href="https://openrouter.ai/anthropic/claude-opus-5.6">Claude Opus 5 . 6 - API Pricing &amp; Benchmarks | OpenRouter</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#LLM post-training`, `#Google DeepMind`, `#model evaluation`

---

<a id="item-tech-news-7"></a>
### [Git 2.98 发布并为 Git 3.0 铺路](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 已发布，版本号从 2.56.1 跳至 2.98；新版改进了向大型仓库推送的速度，以及通过 alternates 共享对象时的仓库性能。其包含 707 个非合并提交，并为 git history 新增 squash 子命令。按 GitHub 博客所述的现有计划，2.99 之后将推出 Git 3.0，新仓库届时默认采用 SHA-256 和 reftable，从源码构建则需 Rust，但具体发布时间仍未确定。

telegram · zaihuapd · 12月22日 05:53

**「Git 3.0 过渡背景」** Git 2.98 并非 Git 3.0 本身，而是 3.0 前的过渡节点：版本从 2.56.1 跳至 2.98，按现有规划，2.99 之后才会发布 3.0。3.0 计划让新仓库默认采用 SHA-256 和 reftable 引用后端，并要求源码构建具备 Rust，但发布时间未定；这些仍是 3.0 的计划条件，而非 Git 2.98 已实施的默认变化。

**「大型仓库可降低连通性检查开销」** 维护大型单体仓库的团队可选择启用 Git 2.98 新增的增量连通性检查；GitHub 称，在 11 个单体仓库的测试中，该检查的 CPU 使用量降低了 68%–98%。这是项目方报告的测试结果而非独立测量，而且该功能需要显式启用，未采用它的现有工作流不会自动获得这一性能变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.github.com/open-source/git/highlights-from-git-2-98/">Highlights from Git 2 . 98 - The GitHub Blog</a></li>
<li><a href="https://byteiota.com/git-3-0-sha-256-default-rust-required-reftable-ships/">Git 3 . 0 : SHA - 256 Default, Rust Required, reftable Ships | byteiota</a></li>
<li><a href="https://siliconpost.tech/articles/git-2-98-large-repo-push-speedup/">Git 2.98: Faster Pushes, and Git 3.0 Looms | SiliconPost</a></li>

</ul>
</details>

**标签**: `#Git`, `#版本控制`, `#开源软件`, `#软件工程`, `#SHA-256`

---

<a id="item-tech-news-8"></a>
### [MiniMax M4 完成百万门级芯片设计流程](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

MiniMax 宣布与华大九天、概伦电子、鸿芯微纳和芯和半导体开展合作，分别涉及芯片设计智能体、模拟与数字芯片设计以及封装方案探索。MiniMax 称，M4 模型调用七款国产 EDA 工具，完成了一款百万门级加速器从 RTL 到 55 nm 版图的设计，并通过 FPGA 验证。该结果目前仅为公司披露，芯片尚未流片，也未完成签核。

telegram · zaihuapd · 12月22日 10:15

**「M4 的既有基础与验证边界」** Horizon 12 月 4 日摘要称，MiniMax 已发布 M4 技术报告：这是总参数量 2.74 万亿、每个 token 激活 660 亿参数、上下文窗口达 100 万 token 的原生多模态 MoE 模型，官方重点强调其长周期编程和智能体任务能力，这构成此次让 M4 串联多款 EDA 工具的直接产品背景。公开项目数据包括约 427.5 万个逻辑门、12.05 平方毫米版图，以及在两类 FPGA 平台上通过 4920 万组测试激励；FPGA 验证用于检查可编程器件上的功能表现，并不等同于完成流片、物理验证和签核。

**「国产 EDA 集成仍止步于流片前验证」** 对计划采用国产 EDA 工具链的芯片团队，MiniMax 宣称 M4 已形成一条可调用的集成流程：使用七款工具完成百万门级加速器从 RTL 到 55 nm 版图的设计，并通过 FPGA 验证，合作方包括华大九天、概伦电子、鸿芯微纳和芯和半导体。该成果目前仍属于流片前验证，尚未完成流片签核，因此不能视为已验证的可量产芯片；项目团队仍需取得实际后端实现和签核结果后再决定流片。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">2026-12-04 — MiniMax M4 发布多模态 MoE 技术报告</a></li>
<li><a href="https://www.ithome.com/1/045/673.htm">MiniMax 与 四 家 国 产 EDA ...</a></li>
<li><a href="https://www.ithome.com/1/045/673.htm">MiniMax 与四家 国 产 EDA ...</a></li>

</ul>
</details>

**标签**: `#AI for EDA`, `#LLM agents`, `#chip design`, `#semiconductor automation`, `#MiniMax M4`

---

<a id="item-tech-news-9"></a>
### [OpenWrt 25.12.7 修复 uhttpd 未授权 root 命令执行漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 7.0/10

OpenWrt 已发布 25.12.7，修复 uhttpd 中 CVSS 评分为 9.8 的漏洞：能够访问路由器网页界面的攻击者无需登录，即可以 root 身份执行命令。项目称，相关代码可追溯至 2013 年，所有包含 uhttpd-mod-ubus 的版本均受影响。默认防火墙规则不允许从互联网直接访问该服务，因此攻击者必须处于可访问网页界面的网络；目前仅在一个构建上演示了 root 命令执行。已停止支持的 OpenWrt 24.10 分支没有获得专门修复，仍使用该分支的部署需要评估升级到包含修复的受维护版本。

telegram · zaihuapd · 12月22日 11:40

**「uhttpd/ubus 漏洞背景」** 要理解这项修复，关键是 OpenWrt 的 LuCI 通过 uhttpd 的 \`/ubus\` JSON-RPC 端点调用 ubus 服务；此次缺陷位于该端点的 \`list\` 方法，造成堆破坏。OpenWrt 官方以 GHSA-788h-w5m4-j5xv 标识该问题（CVSS 9.8，尚未分配 CVE），并记录在 25.12.6 上已演示以 root 执行命令，25.12.7（2026 年 12 月 21 日）纳入修复。受影响构建需包含 \`uhttpd-mod-ubus\`，且攻击者必须先能访问路由器网页界面；默认防火墙并不允许从互联网直接访问该服务。

**「升级要求与暴露条件」** 凡安装 uhttpd-mod-ubus、且网页管理界面可被不可信网络访问的 OpenWrt 设备，都应升级至 OpenWrt 25.12.7 或更高版本；自 2026 年 11 月 6 日起的快照构建也已包含修复。否则，能够访问该界面的攻击者可能无需登录就以 root 身份执行命令（CVSS 9.8）。默认防火墙会阻止互联网侧直接访问该服务，因此主要风险来自局域网或其他可达路径，但防火墙不能替代补丁；仍在已停止支持且没有专门修复的 OpenWrt 24.10 分支上的设备，应迁移至受支持版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openwrt.org/releases/25.12/notes-25.12.7">[OpenWrt Wiki] OpenWrt 25.12.7 - Service Release - 21 ...</a></li>
<li><a href="https://computingforgeeks.com/openwrt-25-12-7-uhttpd-vulnerability/">OpenWrt 25.12.7 Fixes Critical uhttpd Flaw: Check and Update</a></li>
<li><a href="https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html">OpenWrt Patches 13 - Year -Old Router Web Interface Flaw That Can...</a></li>
<li><a href="https://github.com/openwrt/uhttpd/security/advisories/GHSA-788h-w5m4-j5xv">uhttpd : unauthenticated heap corruption in the ubus list method allows...</a></li>

</ul>
</details>

**标签**: `#open-source`, `#security-vulnerability`, `#embedded-linux`, `#networking`, `#CVE`

---

<a id="item-tech-news-10"></a>
### [堪萨斯州失业保险系统遭 AI 攻击后进入紧急状态](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

堪萨斯州州长劳拉·凯利于 12 月 21 日宣布州级紧急状态并签署行政令，临时放宽失业金补报期限，以应对导致失业保险系统下线的网络攻击。州劳工部将事件称为“AI 网络攻击”，但现有材料未说明 AI 在攻击中的具体作用；2018 年 7 月 1 日至 2026 年 12 月 9 日申领者的社会安全号码、银行账户等信息可能外泄。州政府称攻击已得到控制，但系统全面恢复时间尚未确定；行政令还称，30 多个州的失业保险系统受到此类攻击影响。

telegram · zaihuapd · 12月22日 12:01

**「失业保险系统下线背景」** 堪萨斯州劳工部在网络安全事件后主动关闭失业保险系统，以保护个人信息并开展事件调查与安全升级，而不只是暂停部分申报功能。因此，系统恢复前需要完成每周认证的申领人必须改用替代认证路径；州长随后签署的行政令正是在这一服务中断背景下提供临时救济。

**「申领中断与个人资料风险」** 攻击已造成失业保险服务中断和救济金延迟：CNBC 援引美联社称，至少 17 个州报告了相关攻击，多个州的系统仍受干扰。堪萨斯州因此临时放宽补报期限，以减轻无法在线申报者的程序损失，但系统全面恢复时间尚未确定；该州劳工部还警告，2018 年 7 月 1 日至 2026 年 12 月 9 日申领者的社会安全号码和银行账户信息可能外泄，而其他受影响州已出现申领者邮箱及银行资料被异常修改的报告，申领者需要核查这些信息。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.dol.ks.gov/unemployment/latest-updates">Latest Updates | State of Kansas Department of Labor, KS</a></li>
<li><a href="https://www.dol.ks.gov/unemployment/faq">Unemployment Offline FAQs | State of Kansas Department of ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/17/cyberattacks-unemployment-benefits.html">Cyberattacks delay unemployment benefits in some states .</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/texas-maryland-confirm-cyber-incidents-as-unemployment-sites-go-dark/">Texas, Maryland confirm cyber incidents as unemployment sites go...</a></li>

</ul>
</details>

**标签**: `#网络安全`, `#AI安全`, `#数据泄露`, `#关键基础设施`, `#政府系统`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [京东集团拟向追觅科技注资纾困](https://wap.cj.sina.cn/7x24/5296547) ⭐️ 7.0/10

京东集团 12 月 22 日宣布决定向追觅科技注资，以帮助其缓解供应商欠款和股权冻结风波、恢复经营连续性，但未披露注资金额、持股比例及具体执行安排。

telegram · zaihuapd · 12月22日 09:30

**「背景」** 此前，追觅科技陷入供应商欠款和股权冻结风波，其核心扫地机器人业务 2026 年第三季度出货量环比下降超 40%；据凤凰网转引《华尔街见闻》报道，京东除注资外还将折价接手追觅库存。

**「潜在影响」** 此次注资若按计划落地，将缓解追觅上万名员工和数千家中小企业供应商的资金与经营压力；据凤凰网报道，供应商货款拟分 24 期偿还。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.ifeng.com/c/8z4FVWl8mVG">京 东 出手救 追 觅 ： 注 资 之外，还折价接手库存_凤凰网</a></li>
<li><a href="https://finance.ifeng.com/c/8z4FVWl8mVG">京东 出 手救 追 觅 ：注资之外，还折价接手库存_凤凰网</a></li>

</ul>
</details>

**标签**: `#京东集团`, `#追觅科技`, `#企业注资`, `#供应链纾困`, `#智能家电`

---

<a id="item-finance-news-2"></a>
### [美国国会通过《死亡押注法案》](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

美国国会于 12 月 21 日通过《死亡押注法案》，禁止受美国商品期货交易委员会（CFTC）监管的预测市场提供涉及死亡、恐怖主义、暗杀、战争及美军行动的合约。

telegram · zaihuapd · 12月22日 10:32

**「背景」** 此前，美国商品期货交易委员会（CFTC）可暂停违背公共利益的预测市场押注；《死亡押注法案》则把涉及恐怖主义、暗杀、战争和美军行动的合约直接列为禁售对象。

**「直接影响」** 法案生效后，受美国商品期货交易委员会（CFTC）监管的预测市场运营商及其用户将受到直接影响，Kalshi 和 Polymarket 美国业务不得再提供涉及死亡、暗杀、恐怖主义、战争或美军行动的合约。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.usatoday.com/story/news/politics/2026/12/21/death-bets-bill-passes/93340320007/">&#x27;Death Bets&#x27; bill passes Congress, bans bets on war, terror ...</a></li>
<li><a href="https://thehill.com/policy/technology/6295274-house-passes-death-bets-act/">House passes DEATH BETS Act to ban wagers on war and death</a></li>
<li><a href="https://polymarket.com/crypto">Crypto Odds &amp; Predictions 2026 | Polymarket</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#U.S. regulation`, `#CFTC`, `#Kalshi`, `#Polymarket`

---

<a id="item-finance-news-3"></a>
### [标普下调英伟达长期信用评级至 AA-](https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3679945) ⭐️ 7.0/10

标普全球评级于 12 月 22 日将英伟达长期发行人信用评级由 AA 下调一档至 AA-，展望设为负面，理由包括内部控制重大缺陷、高管监督不足和持续调查。标普同时称英伟达业务和财务基本面仍强劲，但若出口管制相关调查显示声誉或业务前景严重受损，评级可能进一步下调。

telegram · zaihuapd · 12月23日 01:43

**「背景」** 此次调整主要针对英伟达的治理、出口管制合规及调查风险，而非其业务或财务基本面转弱。

**「影响」** 现有材料显示，影响主要集中在英伟达自身的信用与治理风险，尚无量化财务影响或明确的外部行业传导。

**标签**: `#英伟达`, `#信用评级`, `#公司治理`, `#出口管制`, `#调查风险`

---