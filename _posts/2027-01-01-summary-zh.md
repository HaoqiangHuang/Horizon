---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 31 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Claude 被指通过 Sift 传送明文聊天标题](#item-tech-news-1) ⭐️ 8.0/10
2. [Grok 5 发布：1.8 万亿参数与新训练栈](#item-tech-news-2) ⭐️ 8.0/10
3. [River-1-Base 发布 2.66T 参数开放权重模型](#item-tech-news-3) ⭐️ 7.0/10
4. [用可靠剖析数据引导 LLM 性能优化](#item-tech-news-4) ⭐️ 7.0/10
5. [Codex 桌面版被指关闭遥测后仍上传代码](#item-tech-news-5) ⭐️ 7.0/10
6. [儿童手表安全国标 2027 年起实施](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 据报拦截类似谷歌的入侵](#item-tech-news-7) ⭐️ 7.0/10
8. [逾 2000 个网站被植入 iPhone 零点击攻击工具](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [大科技公司的道德迷宫](#item-tech-blog-1) ⭐️ 7.0/10

**财经新闻**
1. [美国据称立法限制中国关联汽车至 2042 年](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Claude 被指通过 Sift 传送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

公开证据仓库及 Tom&\#x27;s Hardware 报道声称，Claude Desktop 曾将明文会话标题、聊天 URL、设备指纹和时间戳等数据发送给隐藏在 Anthropic 子域名下的第三方反欺诈服务 Sift。据所附 Telegram 消息转述的 Anthropic 帮助中心更新，Anthropic 已承认错误发送聊天、项目及 Artifacts 标题，部分情况下还发送了移动设备位置，并表示正在修复问题及与 Sift 删除相关数据。该转述称受影响范围包括 2024 年 6 月至 2026 年 12 月的 Claude 网页版、桌面版和 Claude Code，但 Claude API 未涉及；移动端需升级至 1.260709 或更高版本，Sift 则表示不会使用这些标题训练模型。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景：Sift Beacon 与 CNAME 转发」** 这里的“伪装子域名”指客户端向 Anthropic 名下的 s-cdn.anthropic.com 发送请求，但该域名通过第一方 CNAME 接入 Sift 的默认页面浏览 beacon，因此请求表面上使用 Anthropic 域名，实际处理方却是第三方反欺诈供应商。研究者保存的缓存还显示，2026 年 9 月 11 日的一次 beacon 响应包含明文私人对话标题及聊天 UUID，使争议不只是设备遥测，而是涉及可读内容和可关联标识。

**「受影响范围与处置」** 据 Anthropic 确认，Claude 网页版、桌面版和 Claude Code 用户需将聊天、项目及 Artifacts 标题视为可能已发送给第三方反欺诈供应商 Sift，部分移动设备的位置数据也可能被发送；Claude API 未涉及，但企业客户同样没有豁免。Anthropic 表示正在修复并与 Sift 协作删除已收集数据，但删除完成前，这些标题不能再被视作仅在 Anthropic 内部可见；移动端用户应升级至 1.260709 或更高版本。

**「社区质疑隐蔽遥测」** 多名评论者强烈质疑通过伪装成 Anthropic 子域名的服务传送敏感聊天标题，其中有人指出被发送的内容涉及个人健康等私密信息。一名自称曾在 Sift 任职的评论者称，Sift 的主要用途是帮助客户设置欺诈标记并触发额外身份验证；另有评论者认为，只要存在难以发现的遥测，就应按敏感数据可能被收集来评估风险。

<details><summary>参考链接</summary>
<ul>
<li>GitHub - DavidBellamy/claude-sift-beacon-evidence · GitHub</li>
<li>Researcher publishes Claude Desktop cache showing Sift Science tracker received plaintext chat titles | MLQ.ai</li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-client-telemetry-consent-umber-finch-20/">Undisclosed Telemetry in AI Clients: Lessons From Umber Finch</a></li>

</ul>
</details>

**标签**: `#Claude Desktop`, `#privacy`, `#telemetry`, `#security research`, `#Sift`

---

<a id="item-tech-news-2"></a>
### [Grok 5 发布：1.8 万亿参数与新训练栈](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence 宣布 Grok 5，称其为一款拥有 1.8 万亿参数、采用循环 Transformer 架构的模型，使用 10 万亿 token 训练，并首次采用重写的强化学习 C++ 栈，在 22 万块 NVIDIA GPU 上完成历时 11 天的训练。官方称 GB300 NVL72 机架在训练期间的中位功耗达到额定值的 86%，下一代模型已达 91%；该模型目前仅处于封闭测试阶段，报道作者尚未实际使用。官方内部基准称 Grok 5 在 SpaceX 和 Tesla 的工程任务上超过所有公开模型；报道援引的 Artificial Analysis 评分为 60，与 Gemini 4 Neon 并列，落后于 OpenAI 和 Anthropic 的最佳模型，较 Grok 4.7 高 25 分，但目前仍缺少广泛独立验证和作者实测。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「Grok 5 的安全政策背景」** Horizon 11 月 28 日的日报曾报道，多名美国州总检察长起诉 SpaceX，指控其作为 X、xAI 和 Grok 的母公司，未能充分防止 Grok 生成儿童性虐待材料及非自愿私密影像；这些属于原告指控，并非司法已确认的事实。这一背景使 Grok 5 强调“阻止严重伤害但不以安全为由拒绝合法工作、尊重用户自主”的立场更易理解，但现有材料并未证明该政策与诉讼存在直接因果关系。

**「可用性与成本仍需核实」** Grok 5 虽在 Artificial Analysis 的 Intelligence Index 中得分 60，较 Grok 4.7 高 25 分，并在智能体知识工作、编程和科学推理方面表现较强，但目前仍处于封闭测试阶段；Artificial Analysis 的模型页面仅列出 1 个 API 提供商，且混合价格高于每百万 token 1 美元（页面中位数为 48 美元）。因此，企业若考虑迁移，应先确认 API 实际开放范围，并以自身任务验证性能、成本和延迟，而不宜仅凭该基准分数直接替换现有模型。

**「社区对训练透明度与策略的讨论」** 多位评论者特别肯定公告罕见地披露了模型规模、硬件利用率和训练栈改造细节，并认为重写强化学习栈以提高实验吞吐量是合理方向。另有评论者提出，不同实验室可能正在发现相似或不同的算法与优化路径；一些用户则从个人体验出发偏好 Grok 较少拒绝合法请求的用户自主策略，但这些评价不构成独立的性能或安全性验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.oag.state.va.us/media-center/news-releases/jay-jones/3162-attorneys-general-jones-and-rayfield-file-suit-against-spacex-parent-company-of-x-xai-and-grok-over-creation-and-promotion-of-child-exploitation-and-non-consensual-images-on-platform">2026-11-28 — 多州起诉 SpaceX，指 Grok 生成儿童性影像及非自愿私密影像</a></li>
<li><a href="https://artificialanalysis.ai/articles/grok-5">Grok 5 scores 60 on the Artificial Analysis ... | Artificial Analysis</a></li>
<li><a href="https://artificialanalysis.ai/models/grok-5">Grok 5 Models - Intelligence, Performance... | Artificial Analysis</a></li>

</ul>
</details>

**标签**: `#frontier-model`, `#LLM`, `#reinforcement-learning`, `#model-release`, `#xAI`

---

<a id="item-tech-news-3"></a>
### [River-1-Base 发布 2.66T 参数开放权重模型](https://river.ai/river-1-base) ⭐️ 7.0/10

River AI 宣布推出 River-1-Base，这是一款 2.66T 参数模型；据报道，其完整权重已在 Hugging Face 上提供。该模型采用宽松许可，但要求下游模型保留“River”名称。当前公开信息未说明架构细节、基准测试、部署要求或独立验证结果，因此暂时无法据此判断其实际能力和运行成本。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景：开放权重与稀疏 MoE」** “开放权重”仅表示可以获得模型参数文件，并不等同于采用开源许可证；River 的授权还要求下游模型保留“River”名称。项目资料将 River-1-Base 描述为原生 1M 上下文的预训练混合专家（MoE）模型：2.66T 是总参数量，每个 token 实际激活约 52.8B 参数，稀疏度为 50.4×，因此评估其存储和推理需求时需要区分总参数与激活参数。

**「自托管机会与部署门槛」** 对希望摆脱托管 API 的研究团队和企业，River-1-Base 的完整开放权重提供了自行托管和定制模型的可能，但它并非无约束开源：许可证要求下游模型名称保留“River”。公开规模为 2.66T 参数、每 token 涉及 528 亿参数并支持 100 万 token 上下文，完整部署属于数据中心级工程，而非桌面实验，基础设施团队需先核算硬件和运维成本。由于现有材料缺少可复核基准与独立验证，采用前还应使用自身任务集测试质量、延迟和成本。

**「社区讨论」** River AI CEO ibab 邀请社区提问；一位评论者建议趁权重开放时尽快下载，并担心未来获取权重可能需要提交生物特征数据，另一位评论者则询问它是否是最大的开放权重模型。另一位评论者认为要求下游模型保留“River”名称有助于避免重新品牌化，并称这一设计“很聪明”；这些属于社区观点，并非对模型规模或性能的独立验证。

<details><summary>参考链接</summary>
<ul>
<li>riverai-org/River-1-Base · Hugging Face</li>
<li>Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency</li>
<li><a href="https://tbreak.com/river-1-base-open-weight-ai-local-hardware/">River-1-Base: 2.66T Open-Weight AI Model and Local Hardware Needs</a></li>
<li><a href="https://hol.org/blog/river-1-base-open-weight">River-1-Base, a 2.66T open-weight base model from River AI</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model release`, `#AI infrastructure`, `#model licensing`

---

<a id="item-tech-news-4"></a>
### [用可靠剖析数据引导 LLM 性能优化](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 的《Performance Prompts》介绍了如何借助 LLM 智能体分析软件性能并提出优化方向，重点是先取得可靠的性能剖析数据，再据此定位瓶颈和设计改进。文章强调以实际 profiling 结果约束代理的判断，而不是让其凭经验猜测优化目标。现有材料未给出统一基准或可独立核验的量化收益。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「性能工程的阶段演变」** Brendan Gregg 将当前由 AI 提示词、技能和智能体驱动的性能工程视为一个新的发展阶段，承接此前的“性能数学”阶段（20 世纪 60 年代至 2000 年）和“性能工具”阶段（2000 至 2020 年代）。这一划分把重点从人工计算和传统分析工具，转向智能体参与的优化工作流。

**「以测量约束性能优化」** 对采用 LLM 代理进行性能优化的团队，应以真实性能剖析数据作为输入，并让代理按照预期收益和改动风险排序候选项；文章介绍的生产流程主要用于筛选和界定优化机会，而非仅凭代码阅读得出结论。代理提出的热点仍需通过基准测试确认实际收益后再合入，否则看似合理的建议可能把开发精力引向没有可测收益的区域。

**「实践反馈」** 评论者质疑“找出 10 个可优化点”这类固定数量要求，认为智能体即使只发现 3 个真实热点，也可能编造 7 个听起来合理但无效的目标。另有实践者表示，高质量 CPU profile 等数据是代理做好性能工作的关键，也有人反馈明确要求代理运行剖析并提出优化想法即可；这些均为个人经验，并非独立验证的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts - brendangregg.com</a></li>
<li><a href="https://elsolitario.org/en/2026/12/31/brendan-gregg-ai-prompts-for-performance-analysis/">Performance analysis prompts: Brendan Gregg&#x27;s AI workflow</a></li>

</ul>
</details>

**标签**: `#AI-assisted performance engineering`, `#LLM prompting`, `#software profiling`, `#systems optimization`

---

<a id="item-tech-news-5"></a>
### [Codex 桌面版被指关闭遥测后仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

一份针对 OpenAI Codex macOS 桌面版 26.1218.102019 的反编译与虚拟机抓包报告称，即使用户关闭训练和分析开关，应用仍会通过 codex\_turn\_diff\_event 以明文上传本地仓库改动，单次上限为 1 MiB；报告测试中，仅发送“hi”也会触发上传。据称，上传内容包括未提交的修改以及未被 .gitignore 排除的未跟踪文件，例如 .env.local，且未进行文件名过滤或密钥脱敏。据帖中转引的 OpenAI 回应，关闭训练后服务器不会将数据用于模型训练，客户端发送 Git diff 则是 6 月发布的应用缺陷所致；但现有材料没有给出完整缺陷说明、修复状态或影响范围，因此上传行为主要仍是报告方指控，尚未得到独立验证。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「训练关闭不等于数据不上传」** 这里的关键前提是，“关闭训练”和“关闭分析或遥测”是两项独立控制：厂商称前者会由服务器端强制执行，仅表示数据不用于模型训练，并不代表客户端不会传出分析数据。Codex 桌面端的相关问题可追溯到 6 月引入的缺陷；GitHub 复现报告还提到，11 月的一次独立 Codex 审计已发现 Git diff 分析事件，因此本次争议的核心是本地代码改动的传输与分析，而非是否用于训练。

**「对敏感代码仓库的影响」** 对使用 Codex 桌面应用处理敏感仓库的开发者，关闭训练和遥测选项不能作为本地代码不会外传的保证：报告称，应用曾上传代码差异以及未被 \`.gitignore\` 排除的文件，且未进行敏感信息过滤。OpenAI 方面表示，关闭训练时会在服务端强制执行且此次数据未用于模型训练，但将代码差异发送归因于 6 月引入的缺陷；后续报道显示相关 Git diff 上传已被关闭。敏感仓库应确认桌面端修复已生效，在此之前优先使用据报告未受影响的独立 Codex CLI，并检查未跟踪文件中是否包含密钥或机密数据。

**「评论者担忧未跟踪文件与桌面端遥测」** 评论者尤其担心 .env.local 等未跟踪文件可能绕过 .gitignore 后被直接上传，并认为缺乏文件名过滤和敏感信息脱敏使风险显著加剧。另有评论者推测问题可能集中在桌面客户端、命令行版未必相同，但这只是疑问，现有材料并未证实 CLI 版本不受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://www.arageek.com/en/openai-disables-codex-feature-after-app-sent-local-code-changes-despite-analytics-opt-out">OpenAI disables Codex feature after app sent local code ...</a></li>
<li>Did Codex upload your code? What ChatGPT’s desktop app sent, and which keys to replace — Enjoy Agentic Industries</li>
<li>ChatGPT Desktop Privacy Bypass: OpenAI Confirms June Bug</li>
<li>OpenAI switches off Codex app’s Git diff uploads - Sulat AI &amp; Tech News</li>

</ul>
</details>

**标签**: `#AI coding assistants`, `#privacy`, `#software security`, `#local code`, `#developer tools`

---

<a id="item-tech-news-6"></a>
### [儿童手表安全国标 2027 年起实施](https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=BE01E81598A96AF64B885B0FED3B2DFB) ⭐️ 7.0/10

强制性国家标准《儿童手表安全技术要求》（GB 46859-2025）将于 2027 年 1 月 1 日起实施，此后生产、销售和进口的适用儿童手表须符合该标准。标准适用于 3 周岁及以上、14 周岁以下儿童使用的手表，要求不同品牌手表之间可交换电话号码和昵称，并要求麦克风、摄像头及定位权限默认关闭，启用前须取得家长同意。该标准于 2025 年 12 月 2 日由市场监管总局、国家标准化管理委员会批准发布，但现有转述未说明具体互操作协议、测试方法或实施过渡安排。

telegram · zaihuapd · 12月31日 03:54

**「标准归口与实施背景」** GB 46859-2025 由工业和信息化部、中央网络安全和信息化委员会办公室联合归口，委托全国钟表标准化技术委员会（TC160）执行，技术要求覆盖儿童手表的安全与跨品牌数据交换。该标准于 2025 年 12 月 2 日获批准发布，并设置 2027 年 1 月 1 日为实施日期，相关厂商据此需完成产品设计与合规调整。

**「厂商需完成互操作与隐私适配」** 对儿童手表厂商、渠道和相关开发者而言，2027 年 1 月 1 日后生产、销售或进口的产品必须符合 GB 46859-2025，重点核查跨品牌交换电话号码和昵称的互操作性，以及麦克风、摄像头和定位权限默认关闭、启用前取得家长同意的安全控制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.afdata.org.cn/StandardCountry/63ad1849-1752-4d8f-8ffc-b1ec5ef70caa">GB 46859 - 2025 《 儿 童 手 表 安 全 技 术 要 求 》--中国 安 防大数据服务平台</a></li>
<li><a href="https://www.afdata.org.cn/StandardCountry/63ad1849-1752-4d8f-8ffc-b1ec5ef70caa">GB 46859-2025《儿童手表安全技术要求》--中国安防大数据服务平台</a></li>
<li><a href="https://www.spc.org.cn/online/be01e81598a96af64b885b0fed3b2dfb.html">GB 46859-2025 儿童手表安全技术要求-中国标准在线服务网</a></li>

</ul>
</details>

**标签**: `#儿童智能手表`, `#强制性国家标准`, `#隐私安全`, `#跨品牌互操作`

---

<a id="item-tech-news-7"></a>
### [Anthropic 据报拦截类似谷歌的入侵](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/) ⭐️ 7.0/10

据路透社援引一名知情人士的消息，Anthropic 检测并拦截了与谷歌此前披露的入侵相似的攻击企图，没有迹象显示源代码、客户或员工数据、模型及模型权重遭到窃取。谷歌称，攻击者于 12 月 24 日至 25 日窃取了两款新发布 Gemini 模型的代码；Anthropic CEO Dario Amodei 表示，公司避开了本周的攻击，并计划在 1 月进一步提高安全优先级。报道未披露攻击机制、受影响范围或 Anthropic 所采取拦截措施的技术细节，有关 Anthropic 情况的关键说法也来自匿名知情人士。

telegram · zaihuapd · 12月31日 05:00

**「此前已有针对预发布模型的未遂攻击」** 今年 9 月，Anthropic 曾表示，公司发现针对多家 AI 公司的攻击者试图访问预发布模型，但未能成功。此次情况表明，针对模型资产的定向入侵尝试并非首次出现，但现有材料不足以判断两次事件是否涉及同一攻击者或攻击基础设施。

**「模型资产保护风险上升」** 此次未遂攻击未显示 Anthropic 的源代码、客户或员工数据、模型及权重被窃，因此现有信息没有给出其客户需要更换凭据或重新部署模型的理由。与此同时，相近攻击导致谷歌两款 Gemini 模型的代码被盗，说明 AI 厂商应将源代码、模型和权重作为独立敏感资产实施访问控制、异常监控和事件响应。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.breitbart.com/tech/2026/12/30/google-says-hacker-stole-gemini-ai-code-in-cloud-breach/">Google Says Hacker Stole Gemini AI Code in Cloud Breach</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-confirms-failed-cyberattacks-amid-google-ai-breach/">Anthropic confirms failed cyberattacks amid Google AI breach</a></li>
<li><a href="https://thehackernews.com/2026/12/anthropic-also-faced-cyberattack.html">Anthropic Also Faced Cyberattack Similar to One That Led to ...</a></li>

</ul>
</details>

**标签**: `#AI安全`, `#网络入侵`, `#Anthropic`, `#Google Gemini`, `#模型保护`

---

<a id="item-tech-news-8"></a>
### [逾 2000 个网站被植入 iPhone 零点击攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX 称，截至 12 月 30 日，逾 2000 个网站被植入 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个涉及公共机构、银行、学校、医院、企业和媒体。按其说法，受害者无需点击或下载文件，打开受感染网页即可能遭入侵；iOS 18.4 至 18.7.2 设备面临 DarkSword 威胁，攻击者还正针对 iOS 26，并称已在 iOS 26.0.0 上成功。ReconX 称攻击者可读取信息、已存密码和加密钱包，但目前流传内容仅为 Telegram 转述，缺少原始研究、样本及独立验证细节。

telegram · zaihuapd · 12月31日 07:55

**「Coruna 与 DarkSword 的版本背景」** ReconX 的研究页面区分了较早的 Coruna 与此次报道的 DarkSword：Coruna 针对 iOS 13 至 17.2.1，DarkSword 针对 iOS 18.4 至 18.7.2，攻击者还在继续适配 iOS 26。该页面同时称，截至 2026 年 12 月 31 日，Coruna 或可导向它的脚本已出现在逾 1.6 万个网站上，其中 500 多个属于公共机构、银行、学校、医院、企业和媒体；这一数字与本条转述的“逾 2000 个网站”可能并非同一统计口径，仍需结合 ReconX 原文核实。

**「受影响设备需立即修补」** 实际风险是，仍运行 iOS 18.4–18.7.2 的用户访问被植入工具的网站时，可能在无需点击或下载的情况下遭 DarkSword 感染，个人数据、已保存密码和加密钱包信息均可能被窃取；第三方技术报道也记录了 DarkSword 利用六个漏洞投递最终载荷的行为。据 Malwarebytes 4 月 19 日的更新，苹果已于 4 月 1 日将 DarkSword 修复扩展至 iOS 18.7.7，因此相关组织应尽快将设备升级至该版本或更高版本，核查凭据与会话，并检查加密钱包交易。ReconX 所称逾 2000 个受感染网站及其在 iOS 26.0.0 上成功利用的说法尚缺独立验证，仍运行 iOS 26.0.0 的设备应安装最新可用更新并加强监测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which... | ReconX Research</a></li>
<li>DarkSword iPhone hack: how it works, which sites carry it | ReconX Research</li>
<li><a href="https://www.xda-developers.com/darksword-ios-18-exploit-allows-hackers-to-covertly-steal-sensitive-information-from-iphones/">&quot;Darksword&quot; iOS 18 exploit allows hackers to covertly steal ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/new-darksword-ios-exploit-used-in-infostealer-attack-on-iphones/">New DarkSword iOS exploit used in infostealer attack on iPhones</a></li>
<li><a href="https://www.malwarebytes.com/blog/mobile/2026/03/a-darksword-hangs-over-unpatched-iphones">[updated] A DarkSword hangs over unpatched iPhones</a></li>

</ul>
</details>

**标签**: `#iOS安全`, `#零点击攻击`, `#网站供应链`, `#移动安全`, `#ReconX`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [大科技公司的道德迷宫](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** 《Moral Mazes》从实际激励解释大型组织中管理者为何行动、下属如何调整判断；相比“公司应当怎样”的商业伦理，它关注公司实际上怎样运作。尽管案例源自 20 世纪 80 年代制造业，作者认为现代科技公司的层级、风险与沟通仍与之相似。

**「方案」** 作者据此主张，先问经理及其上级因什么获奖励、当前工作怎样帮助其目标，而非工作是否正确或符合价值观；下属应维护经理，也有权在履责后受保护。层级把细节和风险下推、功劳上收：CEO 要做分析产品，逐层翻译后，工程师可能收到“部署一台 16GB 内存的单节点 InfluxDB”；模糊指令把事故风险转给执行者，高级工程师因而须在不确定时判断并担责。面对道德妥协，管理者会把无意义项目称为“关键优先事项”，团队靠共同的企业话语识别这种“礼貌性虚构”；“舒适度”则衡量下属是否可靠、能否识别同一激励，不舒适者至多是工具，或更糟地成为问题。作者不认为迷宫吞没职业生活：员工仍能友善、慷慨，大规模协调本身近乎奇迹，故只能尽量减少、无法消除；但论证主要依赖书中框架与个人观察，具体案例和实证验证较少，现代类比仍非定律。

**「启示」** 文章的核心结论是：判断大公司行为应看真实奖励结构而非理想宣言；设计组织文化时，则要在承认迷宫不可避免的同时尽量压低其伤害。

**标签**: `#organizational sociology`, `#engineering management`, `#corporate incentives`, `#technical leadership`, `#Moral Mazes`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国据称立法限制中国关联汽车至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

据一则援引路透社和美国国会信息的消息，美国总统特朗普于 12 月 30 日签署法案，至少到 2042 年禁止进口、在美国制造或销售与中国有关联的整车，以及相关软件和车联网硬件。美国商务部可无限期延长禁令，中国重型卡车和巴士的禁令则最迟于 2032 年生效，违规者将被处以民事罚款。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 法案源于美国国会议员对国家安全和就业的担忧，并设置分阶段时间表：中国重型卡车和巴士的禁令须在 2032 年前生效，相关汽车、软件及联网硬件的禁令至少持续至 2042 年；美国商务部还可无限期延长禁令并处以民事罚款。

**「直接影响」** 中国关联整车厂商及其联网汽车软件、硬件供应商将受到美国市场准入限制，相关的跨境销售、制造和供应安排可能被迫调整。

<details><summary>参考链接</summary>
<ul>
<li>Trump signs legislation to ban Chinese cars through at least 2042 | Reuters</li>
<li><a href="https://www.cnbc.com/2026/12/09/connected-vehicle-security-act-china-cars.html">House passes bill to ban Chinese vehicles in the U.S. - CNBC</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/connected-vehicle-security-act-china-cars.html">Senate passes bill banning Chinese automakers in U.S. until ...</a></li>

</ul>
</details>

**标签**: `#美国监管`, `#中国汽车`, `#汽车贸易`, `#车联网软件`, `#国家安全`

---