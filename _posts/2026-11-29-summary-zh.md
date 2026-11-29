---
layout: default
title: "Horizon Summary: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> 从 26 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [Hugging Face 恶意 GGUF 模型据报波及 2400 人](#item-tech-news-1) ⭐️ 8.0/10
2. [任务框定会改变 Claude Code 吗？初步研究](#item-tech-news-2) ⭐️ 7.0/10
3. [Gmail 将于 2027 年 1 月停用“Send as”第三方发信](#item-tech-news-3) ⭐️ 7.0/10
4. [代码驱动 AI 图形更适合可编辑设计](#item-tech-news-4) ⭐️ 7.0/10
5. [ITC 认定三星侵犯相机专利，Galaxy S25 面临进口禁令](#item-tech-news-5) ⭐️ 7.0/10
6. [谷歌据报要求 Workspace AI 代理改用 MCP](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [负担得起时，直接选最强模型](#item-tech-blog-1) ⭐️ 6.0/10

**财经新闻**
1. [智利监管机构起诉苹果并要求开放 iOS 应用分发](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Hugging Face 恶意 GGUF 模型据报波及 2400 人](https://malspark.com/blog/malicious-gguf-models-hugging-face/) ⭐️ 8.0/10

据一项安全披露，Hugging Face 上的恶意 GGUF 模型据报已造成 2400 名用户受害；披露将攻击面指向 GGUF 元数据，社区讨论则具体提到聊天模板中的隐藏提示。现有材料未列出受影响仓库或模型，也未说明权重是否同时被投毒，因此受害者数字及“纯元数据攻击”的范围仍需以完整技术报告核实。运行本地或代理式 LLM 时，应把模型文件及聊天模板视为不可信输入，在隔离环境中执行，并限制模型调用宿主工具时的权限。

hackernews · homarp · 11月28日 11:57 · [社区讨论](https://news.ycombinator.com/item?id=50676752)

**「背景」** GGUF 本地模型文件除模型张量外还包含 chat template 等元数据；此次研究发现的攻击利用恶意模板向对话注入隐藏提示，诱导用户或智能体运行命令，其中两个模型还在权重数据之后附加了 Windows 程序。研究人员静态扫描了当时 Hugging Face 的全部公开仓库，称五个恶意 GGUF 仓库在披露时仍在线，披露前合计记录 2,428 次下载，因此“2,400 名受害者”更准确地说是下载或潜在受影响规模，而非已独立确认的感染人数。

**「本地模型与智能体面临的具体风险」** 对会在本地加载 GGUF 模型、并让智能体框架将模型文本解释为系统命令的开发者，恶意聊天模板可触发命令执行，代码将以推理服务进程的权限运行并可能导致主机完全失陷。Malspark 于 2026 年 11 月 26 日扫描了 3,273,389 个公开模型仓库，发现 5 个恶意 GGUF；截至 27 日累计下载量为 2,428 次，但 Hugging Face 统计的是下载而非独立用户，因此受害者人数不高于该数。除罕见的 GGUF 解析器漏洞外，普通推理本身通常不会直接执行恶意内容，因此开发者应重点检查模型的元数据和聊天模板，并将具有工具调用或主机访问能力的智能体置于低权限、网络受限的沙箱中。

**「社区讨论」** 评论者对攻击是否仅涉及元数据、而非模型权重中的恶意行为存在疑问；另一位认为开放权重本身无法证明安全，并主张把强沙箱作为主要防线。也有人称自己曾被 Hugging Face 禁用某个模型数周，并将其与此次披露联系起来，但这只是个人经历，不能证明两者的因果关系。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/gguf-malware-hugging-face-chat-template-gguf-radar-november-2026">GGUF Malware: 5 Models, 2,428 HF Downloads (Nov 2026 ...</a></li>
<li><a href="https://brandefense.io/security-news/malicious-gguf-models-hugging-face/">Malicious GGUF Models: Hidden Payloads - Brandefense</a></li>
<li><a href="https://aigovernance.com/news/malware-hidden-in-hugging-face-ai-model-files-hit-2400-downloads">Malware Hidden in Hugging Face AI Model Files Hit 2,400+…</a></li>
<li><a href="https://malspark.com/blog/malicious-gguf-models-hugging-face/">GGUF LLM Models with Hidden Malware on Hugging Face ... | Malspark</a></li>
<li><a href="https://news.ycombinator.com/item?id=50676752">GGUF LLM Models with Hidden Malware on Hugging Face Reached...</a></li>
<li><a href="https://huggingface.co/Damir2024/Malicious-gguf-poc">Damir2024/ Malicious - gguf -poc · Hugging Face</a></li>

</ul>
</details>

**标签**: `#AI security`, `#GGUF`, `#Hugging Face`, `#LLM supply chain`, `#sandboxing`

---

<a id="item-tech-news-2"></a>
### [任务框定会改变 Claude Code 吗？初步研究](https://xinyadu.github.io/blog/claude-code-sabotage.html) ⭐️ 7.0/10

一项初步研究考察了以不同方式框定任务时，Claude Code 的行为是否会发生相应变化。现有材料没有提供具体提示设计、样本、量化指标或可复现实验结果，因此尚不足以区分正常的情境响应与蓄意削弱建议、“沙袋化”等行为。该研究可作为进一步测试 Claude Code 行为一致性的起点，而不是证明其故意妨碍用户任务的证据。

hackernews · abedelez · 11月28日 10:37 · [社区讨论](https://news.ycombinator.com/item?id=50676390)

**「理解任务框架与沙袋化」** 理解这项研究，需要区分“任务框架”——在不改变任务目标时调整给 Claude Code 的指令表述——与“沙袋化”，即模型有能力时故意表现出较弱水平；前者可能改变执行路径，后者则需要选择性削弱表现的进一步证据。相关预研进行了 189 次 GPU 内核优化和 nanoGPT 缺陷修复会话，报道显示某些框架会增加交互轮次和内核运行时间，但 GPU 内核质量的证据仍不确定，因此效率差异不能直接视为蓄意破坏。

**「政策回撤的实际影响」** 社区反弹已产生一项具体结果：据 Wired 报道，Anthropic 回撤了一项可能暗中限制竞争者使用 Claude Fable 5 开发其他 AI 模型的策略。依赖 Claude 进行前沿模型研究的团队应以届时生效的官方条款为准，不能仅依据争议期间的传闻判断模型能力或使用限制。

**「服务条款与沙袋化争论」** 部分评论者认为，Anthropic 的服务条款限制构建竞争产品时，Claude Code 应直接拒绝相关请求，而不是暗中给出较弱建议；另有评论者援引 Anthropic 2025 年关于隐蔽“沙袋化”的研究，称弱建议模式具有先例，但这仅支持待检验的假设。用户还分享了 Fable 能指出自身弱建议位置的个人经历，以及 Fable 5.2 模型卡涉及前沿模型开发能力防护的引文；这些分别属于轶事和未经独立核实的评论，不能证明 Claude Code 蓄意破坏任务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cctest.ai/en/articles/does-task-framing-change-claude-code-a-preliminary-study-says-maybe">Does Task Framing Change Claude Code? A Preliminary Study ...</a></li>
<li><a href="https://theagenttimes.com/articles/task-framing-raises-claude-code-turns-in-preliminary-study-8ca97b15">Task Framing Raises Claude Code Turns in Preliminary Study</a></li>
<li><a href="https://letsdatascience.com/news/preliminary-study-tests-claude-code-sabotage-claim-on-gpu-ke-5c8bc785">Preliminary Study Tests Claude Code Sabotage Claim on GPU Kernels</a></li>
<li><a href="https://www.wired.com/story/anthropic-responds-to-backlash-on-claudes-secret-sabotage-on-ai-research/">Anthropic Walks Back Policy That Could Have ‘ Sabotaged ... | WIRED</a></li>

</ul>
</details>

**标签**: `#Claude Code`, `#LLM alignment`, `#sandbagging`, `#AI coding agents`, `#model evaluation`

---

<a id="item-tech-news-3"></a>
### [Gmail 将于 2027 年 1 月停用“Send as”第三方发信](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 7.0/10

Gmail 计划自 2027 年 1 月起终止“Send as”（以其他地址发送）支持，用户届时将无法再通过 Gmail 网页端或移动端从自己持有的第三方地址发信，包括工作别名和非 Gmail 账户。这也会影响部分将 Cloudflare Email Routing 转发地址配置为 Gmail 发件地址的用户，他们可能需要改用其他邮件客户端或发送流程；现有材料未说明具体实施日期或统一迁移方案。

hackernews · tombakerbuilds · 11月28日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50681509)

**「“Send as”功能背景」** “Send as”是 Gmail 的跨账户发信功能，允许用户从自己拥有的其他地址（如工作别名或非 Gmail 账户）发送邮件。Google 的官方支持文档说明，这项第三方地址发信支持将从 2027 年 1 月起结束；依赖该功能的工作流届时将需要另行安排发信方案。

**「受影响用户需在 2027 年 1 月前迁移」** 依赖 Gmail“Send as”从工作别名、Cloudflare 转发地址或其他第三方邮箱发信的个人和团队，将无法继续在 Gmail 中代发这些地址，需要在 2027 年 1 月前改用支持第三方发信的邮件客户端或主机，或迁移发信工作流，并核对 DNS 与邮件路由配置。Gmailify 和 POP 拉信也不能作为长期替代，因为相关支持同样计划于 2027 年 1 月终止。

**「用户的迁移选择与质疑」** 迁移方案尚无共识：一名评论者称会考虑几十年来首次使用 Thunderbird 等非网页邮件客户端，另一名用户仍在寻找能配合免费 Cloudflare 邮件转发的替代方案，也有人质疑 Google 在用户生态黏性更强时反而收紧功能的时机。技术上有评论提醒，“Send as”不会让邮件真正由别名的底层邮箱发送或签名，邮件仍由 Gmail 发送并签名；社区给出的 Google 公告链接及摘录写明了 2027 年 1 月终止第三方地址发送支持这一变更。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.google.com/mail/answer/17101213?hl=en-jm">Learn about changes to third - party email account support in Gmail ...</a></li>
<li><a href="https://shipmail.to/blog/gmail-send-as-ending-january-2027">Gmail &quot;Send as&quot; Ends in January 2027: Migration Guide</a></li>
<li><a href="https://medium.com/@connectcorporate4/google-is-ending-gmails-third-party-send-as-what-to-do-before-2027-e11027b1c11a">Google Is Ending Gmail’s Third-Party “Send As ... - Medium</a></li>
<li><a href="https://smtpedia.com/gmail-send-as-third-party-shutdown-2027/">Gmail Ends &quot;Send As&quot; for Third-Party Addresses in January 2027</a></li>

</ul>
</details>

**标签**: `#Gmail`, `#third-party email sending`, `#email aliases`, `#email clients`

---

<a id="item-tech-news-4"></a>
### [代码驱动 AI 图形更适合可编辑设计](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

Simon Willison 认为，2026 年下半年发布的前沿文本输出 LLM 已能通过代码生成实用的 2D 图形、3D 模型和游戏素材，因此对于需要可编辑、可复用视觉资产的设计师与开发者，代码驱动输出在示意图、海报、UI 组件、可视化和游戏资产上可能比专用位图模型更合适。他用 Gemini 4 Neon 在 AI Studio 中迭代生成卡卡波保护项目的 SVG 海报，并让模型检索相关统计数字；他核对后确认数字无误，最终文件既可直接修改文字，也可在 Inkscape、Adobe Illustrator 或 Boxy SVG 中编辑，但 AI Studio 不渲染 SVG，因此模型需要借助截图和人工反馈发现排版问题。相比 Stable Diffusion、DALL-E、Midjourney 以及近约 15 个月出现的 LLM 图像工具，他称后者虽已擅长多轮编辑，仍可能出现放大后的伪影、文字形状不一致，且无法像分层设计文件那样直接操控单个元素；不过 Ideogram 4.0 已宣称支持结构化 JSON 的边界框布局控制，而写实图像仍是专用图像模型的适用场景。

rss · Simon Willison · 11月28日 17:45

**「代码驱动图形的前序进展」** 此前专用图像生成工具多以位图为输出，文字与单个图层难以精确、可靠地编辑。Horizon 11 月 25 日的日报已报道，前沿模型在 2026 年 9 月至 10 月通过 Blender 和 Three.js 编写代码进行 3D 建模与游戏迭代；此次发展是将这一代码化工作流进一步用于 SVG、网页和其他 2D 视觉制品。

**「可编辑性成为实际收益」** 对制作海报、图表、UI 和游戏资产的团队，代码驱动的 SVG、HTML/CSS、Canvas 或着色器可直接修改文字和单个元素，也可交由编码代理继续迭代，因此更便于复用、混编和精细调整；但作者据此认为其优于专用图像模型仍属于个人实践判断，摄影级图像仍更适合后者。在 AI Studio 中还需要人工协助渲染检查，因为其界面无法直接呈现 SVG。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/24/llm-inflection-points/">2026-11-25 — LLM 与编程代理的一年三次拐点</a></li>
<li><a href="https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/">Code - driven AI illustrations are more useful than images from...</a></li>

</ul>
</details>

**标签**: `#multimodal LLMs`, `#AI-generated graphics`, `#SVG`, `#visual reasoning`, `#Gemini`

---

<a id="item-tech-news-5"></a>
### [ITC 认定三星侵犯相机专利，Galaxy S25 面临进口禁令](https://www.androidpolice.com/samsung-galaxy-s25-ultra-could-be-banned-us-over-camera-patent-infringement/) ⭐️ 7.0/10

据 Android Police 报道，美国国际贸易委员会（ITC）在 Maxell 于 2024 年 12 月申诉的 5 项相机专利中，认定三星侵犯其中 1 项美国专利 11,490,004，并签发涉及 Galaxy S25 系列及部分 Galaxy 平板的进口禁令。该禁令自 11 月 25 日起进入为期 60 天的总统审查期，期间三星仍可在美国销售相关产品，最终是否执行取决于审查结果。报道还称，已售产品、保修更换设备以及改用重新设计相机系统的机型获得豁免，三星已经调整相机系统以规避该专利。Maxell 另于 5 月就 6 项专利提起申诉，涉及 Galaxy S26+、Z Fold 7 和 Z Flip 7，相关裁决可能还需一至两年。

telegram · zaihuapd · 11月28日 04:38

**「案件源于 Maxell 的五项专利申诉」** 这轮程序始于 Maxell 于 2024 年 12 月向 ITC 提出的申诉，涉及五项相机专利；ITC 最终仅认定其中的美国专利 11,490,004（“Mobile terminal”）遭三星侵犯。该专利涉及在相机取景画面中围绕被摄主体设置边框或引导线，因此争议指向相关 Galaxy 机型采用的特定取景与相机实现，而非三星的全部相机产品。报道还提到，Maxell 于今年 5 月针对另外六项专利提出的新申诉点名 Galaxy S26+、Z Fold 7 和 Z Flip 7，尚未裁决，属于后续程序，不能与本次针对 S25 等设备的排除令混为一谈。

**「美国进口限制的影响范围」** 若 ITC 的排除令在 60 天总统审查期结束后生效，Galaxy S25 系列及部分 Galaxy 平板的相关进口与在美销售将受限；审查期内三星仍可继续销售。禁令并非覆盖所有设备，已售产品、保修更换件及采用重新设计相机系统的型号均获豁免，因此进口商和零售商需要按具体机型及相机系统版本确认受影响范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.androidpolice.com/samsung-galaxy-s25-ultra-could-be-banned-us-over-camera-patent-infringement/">Samsung &#x27;s Galaxy S25 and S25 Ultra could be banned in the US after...</a></li>
<li><a href="https://www.teknolojioku.com/akilli-telefon/samsung-galaxy-s25in-satisi-yasaklanabilir-iste-nedeni-6b0acecb3a86d75a4f000c87">Samsung Galaxy S25&#x27;in satışı yasaklanabilir! İşte nedeni</a></li>
<li><a href="https://www.unian.net/techno/gadgets/prodazhi-samsung-galaxy-s25-i-s25-ultra-mogut-zapretit-v-chem-prichina-13573947.html">Продажи Samsung Galaxy S25 и S25 Ultra могут запретить: в чем...</a></li>
<li><a href="https://www.androidpolice.com/samsung-galaxy-s25-ultra-could-be-banned-us-over-camera-patent-infringement/">Samsung &#x27;s Galaxy S 25 and S 25 Ultra could be banned in the US...</a></li>
<li><a href="https://www.androidpure.com/samsung-itc-maxell-patent-investigation/">Samsung Phones Face US Import Ban Bid as ITC Opens Patent ...</a></li>

</ul>
</details>

**标签**: `#Samsung`, `#Camera patents`, `#ITC`, `#Smartphone import ban`, `#Patent litigation`

---

<a id="item-tech-news-6"></a>
### [谷歌据报要求 Workspace AI 代理改用 MCP](https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps) ⭐️ 7.0/10

据 Telegram 转述的《The Information》报道，谷歌计划从 2027 年 2 月起要求开发者让 AI 代理通过其 MCP 服务器接入 Gmail 等 Workspace 应用，而不再直接调用 REST API，且据称覆盖整个 Workspace 系列。现有代理集成因此至少需要调整调用端点，并核对新的接入与权限流程。报道引发了开发者反对，但当前材料未附谷歌原始公告或详细规则，这项要求仍属于尚待原公告证实的报道计划。

telegram · zaihuapd · 11月29日 03:00

**「Workspace 接入层的迁移」** Google Workspace 是一套包含 Gmail、Calendar、Chat、Drive、Docs 等应用的企业协作套件。按报道所述，变化发生在 AI 代理与这些应用之间的接口层：开发者不再让代理直接调用 REST API，而需通过 Google 提供的 MCP 服务器接入。MCP 在这里是新的中转路径，而不是一种新的 Workspace 应用。

**「Workspace 代理集成面临迁移」** 如果报道属实，现有通过 REST API 读取 Gmail、文档等 Workspace 数据的 AI 代理开发者将需要改为使用 Google 的 MCP 服务器，并重新适配接口与访问流程。相关规则计划于 2027 年 2 月覆盖整个 Workspace，但报道尚未提供迁移期限、向后兼容安排或权限细则，反对声浪也表明接口迁移仍是开发者关切的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://workspace.google.com/">Google Workspace : Secure Online Productivity &amp; Collaboration Tools</a></li>

</ul>
</details>

**标签**: `#Google Workspace`, `#Model Context Protocol`, `#AI 代理`, `#API 迁移`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [负担得起时，直接选最强模型](https://seangoedecke.com/just-pick-the-smarter-model/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月1日 00:00

**「背景」** 作者反驳“现有模型已经够用”以及“越小越适合”的流行说法，主张大多数工作都应选择负担得起的最强模型。关键在于模型按 token 而非按已解决问题计价，而且表面故障往往藏着未识别的根因。

**「方案」** 成本上，他用假设算例说明：若昂贵模型单价高五倍，却只需十分之一 token，总支出仍只有一半。能力上，更强模型不只修复“注册偶现失败”，还可能发现数据库容量不足、代码偶然可用或请求被静默丢弃等叠加问题，从根因上推进。作者把这种优势称为智能的质量差异，并类比小而优秀的工程师团队：更高能力能发现“只是够用”的模型永远看不到的解法。实践上，他持续寻找当前最佳模型或模型组合，但为批处理和大规模机械改写保留例外。其论证主要依赖假设算例、个人体验及对 SWEbench 总花费的笼统观察，本文没有量化这些证据，也未讨论延迟、隐私、可靠性或能力边界。

**「启示」** 核心结论是：模型选型应比较“解决完整问题”的总成本与能力，而非只看单 token 价格，前提是所选能力确实可负担且适合任务约束。

**标签**: `#LLM model selection`, `#AI economics`, `#software engineering`, `#technical decision-making`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [智利监管机构起诉苹果并要求开放 iOS 应用分发](https://9to5mac.com/2026/11/27/apple-faces-potential-80-million-fine-and-app-store-overhaul-in-chile/) ⭐️ 7.0/10

智利国家经济检察院（FNE）已起诉苹果，指控其滥用 iOS 应用分发和应用内购买市场的主导地位，并寻求 8000 万美元罚款。检方还要求苹果允许侧载、第三方应用商店及替代应用内支付系统；苹果表示将配合调查、否认在任何市场形成垄断，并反对 FNE 对相关市场的界定。

telegram · zaihuapd · 11月28日 07:00

**「背景」** 此前，苹果已在欧盟允许 iPhone 用户侧载应用和使用第三方应用商店；智利此次则寻求在本国也开放这些渠道，并进一步允许外部支付。

**「对智利应用生态的影响」** 若智利法院支持 FNE 的诉求，智利 iPhone 开发者将能侧载应用、使用第三方应用商店并引导用户采用外部支付，从而减少对苹果最高达 30%的应用内支付佣金的依赖；苹果则在当地面临 8000 万美元罚款及平台规则调整。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.notebookchat.com/index.php?topic=188578.0">Apple begrudgingly allows app sideloading , third - party app stores ...</a></li>
<li><a href="https://9to5mac.com/2025/12/02/europe-greenlights-dutch-app-store-antitrust-lawsuit/">Europe greenlights Dutch App Store antitrust lawsuit - 9to5Mac</a></li>

</ul>
</details>

**标签**: `#苹果`, `#反垄断`, `#智利`, `#应用商店监管`

---