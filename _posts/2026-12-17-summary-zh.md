---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 37 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [吉林大学两项氢基超导研究刷新纪录](#item-tech-news-1) ⭐️ 9.0/10
2. [CVE-2026-86990：iOS 相机权限绕过](#item-tech-news-2) ⭐️ 8.0/10
3. [四州起诉中美 AI 公司申请前沿模型禁令](#item-tech-news-3) ⭐️ 8.0/10
4. [Oracle 修复 Oracle24Shell 未授权命令执行漏洞](#item-tech-news-4) ⭐️ 8.0/10
5. [加拿大通过 C-22，Windscribe 宣布退出](#item-tech-news-5) ⭐️ 7.0/10
6. [AI 会削弱人类的问题发现能力吗](#item-tech-news-6) ⭐️ 7.0/10
7. [谷歌发布受限访问的 Gemini Titanium 网络安全模型](#item-tech-news-7) ⭐️ 7.0/10
8. [Own Your Phone：用户应掌控购机后的软件执行](#item-tech-news-8) ⭐️ 7.0/10
9. [Opensky：面向本地语音工作流的开源替代方案](#item-tech-news-9) ⭐️ 7.0/10
10. [Gemini Live 1 与 Duplex 1 发布](#item-tech-news-10) ⭐️ 7.0/10
11. [Redis 确认 26 个客户数据库的 8.4 MB 备份被窃取](#item-tech-news-11) ⭐️ 7.0/10
12. [小米披露面向 6G 候选频段的低压 GaN 功放芯片](#item-tech-news-12) ⭐️ 7.0/10

**财经新闻**
1. [苹果与美光据报达成 85 亿美元内存供货协议](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [吉林大学两项氢基超导研究刷新纪录](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 9.0/10

据新华社报道，吉林大学刘广韬和黄晓丽两个团队分别独立观测到 270 K 及以上的氢基超导转变，两篇论文同期发表于《自然》。刘广韬团队在高压下制备笼型富氢化合物 LaSc₂H₂₄，并在十余组样品中重复观测到 270 K 以上转变；黄晓丽团队则证实立方结构 La-Sc-H 体系达到同等温度，氢氘同位素替换使转变温度降低约 72 K，支持氢原子振动在超导机制中的关键作用。当前材料属于新华社对论文的摘要报道，未提供论文链接、完整方法或独立核验。

telegram · zaihuapd · 12月17日 00:46

**「高压富氢超导的研究基础」** 氢基超导的一条既有路线，是在高压下研究富氢材料的金属化与超导性；2022 年《Nature Communications》的论文《The metallization and superconductivity of dense hydrogen sulfide》已以致密硫化氢为研究对象。此次工作将对象推进到镧—钪—氢体系，并以氢—氘同位素替换检验超导机制：同期《自然》论文报告了可重复的超导转变证据，以及同位素替换后转变温度下移的现象。

**「第三方复现与同位素基准」** 这两项《自然》论文的可复现性仍需外部检验：一篇 arXiv 预印本《Stability Analysis of Superconductivity in P6/mmm-LaSc₂H₂₄ and…》记录了在 254–280 GPa、以 La:Sc＝1:2 合金为前驱体合成 La-Sc-H 体系时七次未能复现室温超导的尝试，意味着其他实验室必须在相同成分配比与压强范围内重复出 270 K 以上转变，才能确认这一纪录。同时，黄晓丽团队用氢氘同位素替换使转变温度下降约 72 K，这一量化差值提供了可供其他组直接对照的机制检验标尺；此外，Research Square、alphaXiv 上的预印本（未经同行评审）此前已声称 LaSc₂H₂₄ 在 298 K 出现室温超导，因此“刷新纪录”的具体幅度仍应按《自然》论文给出的实测转变温度与判定标准来比较。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nature.com/articles/s41467-022-33743-6?error=cookies_not_supported&amp;code=82d18aee-9aee-494f-938f-632a02f40bc9">Giant enhancement of superconducting... | Nature Communications</a></li>
<li>Evidence for superconductivity onset at about 270 K in pressurized ternary La–Sc–H | Nature</li>
<li>Evidence for superconductivity above 270 K in pressurized ternary La–Sc–H | Nature</li>
<li><a href="https://arxiv.org/pdf/2605.29985">Stability Analysis of Superconductivity in P 6/ mmm - LaSc 2 H 24 and...</a></li>
<li><a href="https://www.researchsquare.com/article/rs-7755852/v1">Room-Temperature Superconductivity at 298 K in... | Research Square</a></li>

</ul>
</details>

**标签**: `#高温超导`, `#氢基材料`, `#《自然》论文`, `#高压物理`, `#科研突破`

---

<a id="item-tech-news-2"></a>
### [CVE-2026-86990：iOS 相机权限绕过](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

技术文章称，CVE-2026-86990 涉及 iOS 应用在用户点选“Don’t Allow（不允许）”后仍可访问摄像头，若属实将直接破坏用户拒绝授权的预期。讨论中一名评论者称，Apple 已于 2026 年 10 月 26 日在 iOS 和 iPadOS 27.2、26.7.2、18.7.11，macOS 27.2、26.7.2 以及 visionOS 27.2 中修复该漏洞，并将其与 Secure Enclaves 关联。当前材料没有说明受影响应用范围、是否存在实际利用或具体受影响的硬件范围，因此修复覆盖面和影响程度仍无法独立确认。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「相关背景」** 理解这一问题需要区分两层相机保护机制：应用级权限决定第三方应用能否调用摄像头，系统显示的绿色指示灯则用于提示摄像头正在使用。Apple 的安全公告将 CVE-2026-86990 描述为可在未获用户许可时访问摄像头的漏洞，并将 iOS/iPadOS 27.2、26.7.2、18.7.11，macOS 27.2、26.7.2 及 visionOS 27.2 列为相关修复版本。

**「摄像头权限绕过的隐私后果」** 该缺陷可能允许恶意应用在用户未明确授予摄像头权限时查询或启动摄像头，从而在用户不知情下拍摄图像和视频，形成隐蔽监控和隐私泄露风险。NVD 列出的修复版本包括 iOS 和 iPadOS 18.7.11、26.7.2、27.2，macOS Tahoe 26.7.2、Golden Gate 27.2 以及 visionOS 27.2；目前没有已知的活跃利用案例，但用户应及时更新到相应版本以降低风险。

**「摄像头指示器能否证明越权」** 评论者 neuralkoi 称，Camera 应用的时限功能结束后绿色指示灯仍会亮起，并认为该指示器由具备相机访问权限的进程控制，因此仅凭绿灯不能证明某应用绕过了权限拒绝。另一名评论者 hnburnsy 则根据 Apple 的 Secure Enclaves 页面称，似乎只有 iPhone 18 和 Duo 强制执行相关摄像头指示机制；这一硬件范围在现有材料中未经核实。

<details><summary>参考链接</summary>
<ul>
<li>CVE-2026-86990: A Camera Permission Bypass on iOS · DBG.RE</li>
<li><a href="https://app.opencve.io/cve/CVE-2026-86990">CVE-2026-86990 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-86990">NVD-CVE-2026-86990</a></li>
<li><a href="https://cvebrief.com/cve/cve-2026-86990/">CVE-2026-86990: iOS and iPadOS (also macOS and visionOS, CVSS 5.1</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#camera permissions`, `#privacy`, `#CVE-2026-86990`, `#Secure Enclaves`

---

<a id="item-tech-news-3"></a>
### [四州起诉中美 AI 公司申请前沿模型禁令](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

美国罗德岛、肯塔基、新墨西哥和新罕布什尔四州总检察长已在罗德岛联邦地区法院起诉 Anthropic、OpenAI、Meta、SpaceX、Alphabet，以及阿里巴巴、DeepSeek、月之暗面和智谱。四州指控这些公司竞相开发更先进模型却未妥善处理既有安全问题，并要求法院推动独立安全监管、认定企业须为模型造成的损害负责，同时保护举报人。原告还申请初步禁令，希望禁止美国被告在证明其系统足够安全前继续训练或发布前沿模型；目前这只是诉讼请求，并非法院已经实施的限制。

telegram · zaihuapd · 12月16日 15:33

**「相关公司的既有 AI 业务」** SpaceX 出现在被告名单，与其在 AI 算力领域的扩张有关：2026 年 11 月 24 日的 Horizon 日报援引《纽约时报》称，SpaceX 自当年 5 月起向 Anthropic、Google 等公司出租数据中心算力，每月收入达数十亿美元。被诉的中国公司之一月之暗面也已公开发布模型：2026 年 11 月 5 日的 Horizon 日报称其在 Hugging Face 发布 Kimi K3.1 Pro 开放权重，并提供兼容 OpenAI 和 Anthropic 接口的 API，但现有材料未说明该模型是否涉及本次诉讼。

**「可能影响前沿模型发布流程」** 如果法院批准初步禁令，Anthropic、OpenAI、Meta、SpaceX 和 Alphabet 在训练或发布前沿模型前将需要证明其系统足够安全，相关企业还可能面临独立安全监管、模型损害责任和举报人保护等合规要求。依赖这些企业模型发布节奏的开发团队应关注法院裁定及后续执行范围；目前这只是四州提出的诉讼请求，并不等于前沿模型已经停训或停发。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">2026-11-05 — Kimi K3.1 Pro 开放权重发布</a></li>
<li><a href="https://www.nytimes.com/2026/11/23/business/elon-musk-ai-anthropic-google.html">2026-11-24 — SpaceX 据报向外出租 AI 算力</a></li>
<li>States sue OpenAI, Anthropic, other labs to halt frontier AI development</li>
<li>Anthropic, OpenAI, Meta, SpaceX, Alphabet sued by four states over safety concerns</li>
<li>Four US States Sue 10 AI Firms, Seek Halt on Advanced Models - World Today Journal</li>

</ul>
</details>

**标签**: `#AI监管`, `#前沿模型`, `#司法诉讼`, `#模型安全`, `#法律责任`

---

<a id="item-tech-news-4"></a>
### [Oracle 修复 Oracle24Shell 未授权命令执行漏洞](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle 已在 2026 年 12 月关键补丁更新中修复 Oracle XML DB 漏洞 CVE-2026-127507（Oracle24Shell）；据报道，这一潜伏约 24 年的缺陷可让未认证攻击者通过网络在服务器执行系统命令，CVSS 评分达 9.8。漏洞源于解析 HTTP 认证头时发生整数下溢并导致越界写，除常规 Web 接口外还可经默认 1521 端口的数据库监听器触发，且据称不会留下常规登录失败审计记录。受影响版本包括 Oracle Database 19.3 至 19.32、21.3 至 21.24 及 23.4.0 至 23.26.3（含 Free 版）；管理员需将 19c 和 23ai 分别升级至 19.33、23.26.4 及以上版本，并为 21c 安装 12 月补丁。目前尚无明确在野利用证据，但已有技术分析和第三方利用代码流出；9.2、10.2 等停止支持的版本没有常规补丁，应尽快升级或严格限制 1521 端口访问。

telegram · zaihuapd · 12月16日 16:25

**「Oracle24Shell 的技术前提」** Oracle24Shell 的技术前提是 Oracle Database 的 XML DB 组件可经 HTTP 接口或数据库监听器（默认 1521 端口）触达；漏洞发生在身份认证之前，因此“无需登录”指攻击者不需要有效的 Oracle 账号或 SQL 会话，并不表示无需网络可达。这里的“预认证远程代码执行”还需结合部署条件理解：只有暴露相关入口且运行受影响版本的环境，才需要按 Oracle 的修复指引升级或收紧访问控制。

**「立即修补并隔离数据库暴露面」** 运行受影响版本 Oracle Database 的组织面临未认证远程攻击者通过 XML DB（可经 TCP 1521 监听器或 HTTP 路径）在服务器执行系统命令的风险；受影响范围包括 19.3–19.32、21.3–21.24 和 23.4.0–23.26.3（含 Free 版）。应立即将 19c 升至 19.33、将 23.x 升至 23.26.4 或更高版本，并为 21c 安装 2026 年 12 月补丁；修补前应限制 1521 端口及 HTTP 接口的网络访问，而已停止支持的 9.2、10.2 等版本因无常规补丁，需优先迁移至受支持版本并严格隔离网络暴露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tenable.com/blog/oracle24shell-cve-2026-127507-frequently-asked-questions-about-remote-code-execution">Oracle24Shell (CVE-2026-127507): Oracle DB FAQ | Tenable®</a></li>
<li><a href="https://vinish.dev/oracle24shell-database-xml-db-cve-2026-127507">Oracle24Shell: Pre-Login Oracle Database XML DB Flaw CVE-2026 ...</a></li>
<li><a href="https://www.lupovis.io/blog/oracle24shell-cve-2026-127507-what-we-know-virtual-patch">Lupovis - Blog | Oracle24Shell (CVE-2026-127507): what we ...</a></li>
<li><a href="https://www.dynatrace.com/news/security-alert/oracle24shell-oracle-database-vulnerability-cve-2026-127507/">Oracle24Shell: Oracle Database vulnerability (CVE-2026-127507)</a></li>

</ul>
</details>

**标签**: `#Oracle Database`, `#未授权代码执行`, `#CVE-2026-127507`, `#关键补丁更新`, `#网络安全`

---

<a id="item-tech-news-5"></a>
### [加拿大通过 C-22，Windscribe 宣布退出](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

该 Hacker News 提交援引加拿大民权协会（CCLA）的说法称，加拿大已通过 C-22 法案，允许政府在无需司法授权且命令可秘密下达的情况下，要求数字服务加入监控能力，并追踪个人位置、联系人和应用使用情况，相关数据最长保存 6 个月。Windscribe 随即宣布不遵守该法案并将撤出加拿大市场，而加拿大所有反对党议员均投了反对票。这些技术细节来自民权组织的倡议材料及公司声明的转述，提交中并未附上法案全文以供核对。

hackernews · slopinthebag · 12月16日 23:44

**「“合法访问”立法的争议脉络」** 据该帖转述的加拿大公民自由协会（CCLA），C-22 的“合法访问”机制可允许政府命令数字服务开放通信或用户数据、建设监控能力并留存相关记录，争议因此同时涉及内容访问以及位置、联系人和应用使用等元数据。通过前，已有评论文章警告元数据留存风险并要求参议员修订条款；Windscribe 员工 Yegor 则称法案于 2026 年 3 月提出，此前在媒体和公众中几乎无声。这些说法分别来自外部评论和利益相关者的陈述，不能替代对正式法案文本及立法记录的核验。

**「加拿大用户与服务商面临直接冲击」** 据 CCLA 对 C-22 的摘要，加拿大境内数字服务可能被要求加入监控能力，记录用户的位置、互动对象和应用使用情况并保存最长 6 个月，相关命令还可不经司法授权且保密实施。Windscribe 已选择不遵守并退出加拿大市场，相关报道还称其将把总部迁出加拿大；加拿大用户因此应核对官方的服务迁移与终止安排并评估替代 VPN，但公司宣布退出并不等于服务会在公告当天立即中断。

**「公众关注与法律挑战」** 来自 Windscribe 的 Yegor 称，法案在 2026 年 3 月提交后，几乎在媒体和公众的沉默中走完议会流程，因此他主张公众应更早关注立法并向议员反映意见。部分评论者将 CALEA 合法监听系统与 Salt Typhoon 入侵联系起来，认为政府强制接入机制会扩大攻击面；另有评论者援引《权利与自由宪章》第 8 条，推测法案中限制最严的条款可能面临司法挑战，但这些均属讨论者的判断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ca.news.yahoo.com/jay-goldberg-senators-must-stand-210037302.html">JAY GOLDBERG: Senators must stand up to... - Yahoo News Canada</a></li>
<li><a href="https://news.ycombinator.com/item?id=50927980">Canada just passed privacy destroying Bill C - 22 , and... | Hacker News</a></li>
<li>Windscribe is Leaving Canada</li>
<li>Canadian tech company leaving country over Liberal ‘lawful access’ bill | CFJC Today Kamloops</li>

</ul>
</details>

**标签**: `#lawful access`, `#digital surveillance`, `#privacy`, `#cybersecurity`, `#Canada`

---

<a id="item-tech-news-6"></a>
### [AI 会削弱人类的问题发现能力吗](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

这项材料围绕一篇 fast.ai 分析展开，核心议题是 AI 是否会削弱人类寻找、界定和验证“正确问题”的能力，而不是发布了一项已经定论的技术突破。现有材料呈现相互竞争的解释：AI 仍需人类负责框定问题和验证结果，但也有人认为当前模型已能从很少的方向信息出发解决棘手的软件问题。讨论没有提供可复现实验或一致结论，因此不能据此断言 AI 已普遍降低人类的问题发现能力。

hackernews · eigenBasis · 12月16日 16:23 · [社区讨论](https://news.ycombinator.com/item?id=50921804)

**「问题求解的核心前提」** 理解这项讨论，需要先区分“寻找证据”与“寻找假设”：文章以生物学、艺术和工业设计中数十年的问题求解研究为基础，认为真正困难的一步不是为既定问题生成答案，而是判断什么问题值得解决、应如何界定。借此，它审视当前 AI 的发展方向是否忽略了人类对问题本身的探索。

**「保留人工判断并记录模型上下文」** 使用 AI 辅助软件问题求解的团队仍应让人负责界定问题和验证假设，而不能直接采用模型自行选定的目标。一项涉及 22 名专业工程师的 ChatGPT 协作研讨将其视为从“工具”走向“协作伙伴”的实践；同时，相关综述指出，结果的可复现性取决于模型更新和提示上下文，因此团队还应记录模型版本与提示内容，并复核关键结论。

**「评论区对协作前提存在分歧」** iainmerrick 认为，当前 AI 无法独自找出应解决的问题，但只要人仍负责界定问题并投入探索，它就能利用广泛背景知识核查假设；here\_to\_learn 则反驳“模型必须接收定义完善的问题”这一前提，称 AI 能从很少的方向信息出发处理棘手软件问题，类似与同事反复讨论。gavmor 认为原题与正文主旨相反：文章更像是在批评 AI 忽视既有问题解决研究，而非证明这些研究已被 AI 推翻。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving ...</a></li>
<li><a href="https://dl.acm.org/doi/10.1145/3643690.3648236">Human-AI Collaboration in Software Engineering: Lessons ...</a></li>
<li><a href="https://arxiv.org/html/2502.08108">Generative AI and Empirical Software Engineering:</a></li>

</ul>
</details>

**标签**: `#AI-assisted problem solving`, `#problem formulation`, `#software engineering`, `#human-AI collaboration`, `#AI limitations`

---

<a id="item-tech-news-7"></a>
### [谷歌发布受限访问的 Gemini Titanium 网络安全模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

谷歌宣布推出网络安全模型 Gemini Titanium，并称其具备业界领先的网络防御性能；该模型目前通过 Fairwind Program 新增的 Fairwind Beacon 层级，仅向经过额外审查的获批合作伙伴开放。谷歌称，Titanium 已在部分内部团队开始部署，并与 Wiz、Mandiant 及谷歌安全运营团队开展测试。在谷歌披露的早期测试中，五组安全研究人员于 48 小时内用该模型发现并报告了 100 多个零日漏洞，相关发现正在按负责任披露流程处理；这些性能与测试结果目前均为厂商披露，尚无独立验证。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**「背景」** Horizon 在 10 月 29 日的日报中曾报道，Google 推出以网络防御和长时程漏洞定位、修复为重点的 Gemini 4 Carbon；该模型采取受限开放策略，首发仅面向部分网络防御者和可信伙伴。Titanium 延续这条专用模型路线，并通过 Fairwind Program 新增的 Fairwind Beacon 层级向经过额外审查的获批合作伙伴开放，而非作为普通开发者可自行使用的通用模型发布。

**「实际采用受准入审批约束」** Gemini Titanium 并非面向所有企业自助开放：Fairwind Beacon 仅向经过审查的关键基础设施运营方、盟国政府及获授权的红队和安全研究机构提供直接访问，并配套强化治理与定制防护措施。因此，需要渗透测试、对抗模拟或二进制分析的组织必须先确认自身是否具备准入资格并接受审核，不能仅凭发布公告就假定可以立即调用该模型。

**「开发者质疑访问限制与能力边界」** 评论者质疑为何逆向工程会被视为比渗透测试更危险，并认为快速解码恶意脚本或可执行文件对判断其影响、缩短人工分析时间很重要；这是评论者的观点，并非谷歌确认的限制标准。另有评论者担忧 Fairwind Beacon 的审核制主要惠及大型成熟组织，使小团队和普通开发者难以使用，并追问“获批合作伙伴”的具体范围及实际可用性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/">2026-10-29 — Google 发布 Gemini 4 Carbon，先限网络安全伙伴测试</a></li>
<li>Introducing Gemini Titanium for frontier cyber defense</li>
<li><a href="https://www.wiz.io/blog/gemini-titanium-offensive-security-wiz">Gemini Titanium: Frontier AI for Penetration Testing | Wiz Blog</a></li>
<li><a href="https://deepmind.google/fairwind-program/">The Fairwind Program: Gemini Cyber Models for Defenders ...</a></li>
<li><a href="https://aisecuritywire.com/news-brief/gemini-titanium-fairwind-beacon-gated-cyber-model-deepmind-wiz-2026/">DeepMind Launches Gemini Titanium, a… | AI Security Wire</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#AI security`, `#cyber defense`, `#specialized AI models`, `#access controls`

---

<a id="item-tech-news-8"></a>
### [Own Your Phone：用户应掌控购机后的软件执行](https://www.ownyourphone.org/) ⭐️ 7.0/10

Own Your Phone 提出两项面向手机购买者的权利主张：设备所有者在购机后对代码执行的控制力应至少与制造商相当、绝不能更少，并应受到保护，不因应用或服务而受到歧视。现有材料仅说明这些倡议目标，未交代具体实现、适用范围或行业采用情况，因此不能将其视为已经上线的技术能力或已产生广泛影响的变化。

hackernews · todsacerdoti · 12月16日 19:58 · [社区讨论](https://news.ycombinator.com/item?id=50925154)

**「设备所有权与软件控制权」** 这里的“拥有手机”被具体化为两层权利：设备买断后，用户应保有不弱于厂商的软件执行控制权，而银行、公共服务和身份类应用也不得借封闭接口排除非官方系统。Horizon 的 12 月 14 日日报曾报道，豆包手机助手宣布下线系统级智能体服务并转向由应用主动开放接口，微信、淘宝、支付宝等此前拒绝接入；这表明“能够执行代码”与“关键服务愿意合作”是需要分别解决的问题。Own Your Phone 的欧洲公民倡议草案援引欧盟消费者保护规则以及《数字市场法》中关于硬件互操作和安全元件访问的原则。

**「影响与兼容性」** 对使用独立或定制操作系统的用户，该倡议主张银行、公共服务和身份应用不得仅因设备不是厂商原生系统而拒绝服务。其欧洲公民倡议草案进一步要求基本公共服务及 PSD2 监管的消费者服务（如银行业）保持可访问；若定制系统无法通过原生应用认证，服务方应提供功能完整的网页认证或 FIDO2 认证路径。因此，相关服务商需要增加网页或 FIDO2 后备通道以避免兼容性缺口，但这些目前仍是倡议草案要求，并非已经生效的普遍义务。

**「社区讨论」** 社区支持者认为，在 LLM 让更多人尝试开发新工具之际，用户掌握设备代码执行权可以减少平台公司压制创新空间的风险。质疑者则指出，运营商融资会削弱用户对硬件的“所有权”，而智能车钥匙、网约车和停车等关键服务依赖特定应用，第三方 Android 厂商也未必有动力兼容这些应用；这些均是评论者提出的实施障碍，并非已经得到验证的行业结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://o.doubao.com/NaviX-Ultra">2026-12-14 — 豆包手机助手下线系统级智能体服务</a></li>
<li><a href="https://www.ownyourphone.org/en/eci/">European Citizens&#x27; Initiative Draft | Own Your Phone</a></li>
<li><a href="https://www.ownyourphone.org/">They take your phone. We fight back. | Own Your Phone</a></li>
<li><a href="https://www.ownyourphone.org/en/eci/">European Citizens&#x27; Initiative Draft | Own Your Phone</a></li>

</ul>
</details>

**标签**: `#mobile-platform-control`, `#user-ownership`, `#Android`, `#device-freedom`, `#app-ecosystems`

---

<a id="item-tech-news-9"></a>
### [Opensky：面向本地语音工作流的开源替代方案](https://github.com/saadkamal/opensky) ⭐️ 7.0/10

Opensky 被定位为 OpenAI Skydive 的开源替代方案，重点支持在本地执行语音识别和语音工作流，以减少对外部模型服务的依赖。项目强调低延迟和隐私敏感场景中的应用价值，但现有材料没有提供可核验的性能基准，其代码质量、架构成熟度及与能够直接处理音视频流的模型之间的差距仍不明确。

hackernews · alfanick · 12月16日 15:19 · [社区讨论](https://news.ycombinator.com/item?id=50920909)

**「Opensky 的技术背景」** Horizon 的 12 月 15 日日报曾报道，OpenAI Skydive 的演示将整块桌面的实时视频持续送入模型，并把语音作为音频 token 流输入，以实现免手桌面操作；当时公开材料没有实现细节、可靠性、误差率或公众可用性，因此它仍是一项交互演示，而非经过验证的通用产品能力。Opensky 将自身定位为该方案的开源替代品，其 GitHub 仓库当前列出 0.7.0 版本，支持 macOS、Windows 和 Linux，可连接 ChatGPT 或 Gemini Live，也可用 Ollama 加 Whisper 离线运行。离线视觉路径还要求本地模型具备视觉能力，文本模型、云端标签或指向远程模型的别名均不适用。

**「本地推理提供替代路径，但性能仍需实测」** Opensky 让开发者能够将语音识别和语音交互工作流放在本地运行，减少把设备音频交给云端模型提供商的需要；OpenAI 官方则称 Skydive 在使用期间不保存屏幕图像、视频或麦克风音频，因此本地化的主要差异是数据处理位置和供应商依赖，而非弥补已确认的留存缺口。现有演示被评论者指出存在加速播放且处理步骤仍为串行，因此团队不应直接据此宣称达到 Skydive 的实时交互性能，而应使用目标硬件和真实工作流测试端到端延迟后再决定是否采用。

**「社区评价」** 评论者对项目两天内出现 356 次非微小提交、且有多个贡献者参与感到惊讶，并认为本地推理对无障碍语音工具及避免向大型平台提供设备数据具有实际价值。不过，有评论者指出演示经过加速：文档称处理耗时 73 秒，而视频缩短至 33 秒，后期还加入了 AI 配音；另一位评论者也质疑其所谓毫秒级延迟仅针对转录，整体流程仍是顺序执行。这些观察和质疑来自社区评论，并不等同于独立验证的性能结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">2026-12-15 — OpenAI Skydive 免手语音操作电脑演示</a></li>
<li><a href="https://github.com/saadkamal/opensky">GitHub - saadkamal/ opensky : The best open -source alternative to...</a></li>
<li><a href="https://github.com/saadkamal/opensky/releases">Releases · saadkamal/ opensky · GitHub</a></li>
<li><a href="https://github.com/saadkamal/opensky/blob/main/docs/local.md">opensky /docs/local.md at main · saadkamal/ opensky · GitHub</a></li>
<li>Meet Skydive | OpenAI</li>

</ul>
</details>

**标签**: `#open-source AI`, `#local inference`, `#speech recognition`, `#voice interfaces`, `#privacy`

---

<a id="item-tech-news-10"></a>
### [Gemini Live 1 与 Duplex 1 发布](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google 宣布推出 Gemini Live 1 和更侧重自然对话的 Gemini Live Duplex 1，面向实时语音应用的开发者。公告称，gemini-live-1 可通过 Google AI Studio 和 Gemini API 供全球生产环境使用；gemini-live-duplex-1 可在 AI Studio 体验，并可通过 Live Interactions API 使用 WebRTC 或 WebSocket 接入，支持异步工具调用和 Google Search grounding。公告未提供基准测试或广泛效果验证，早期用户反馈还暴露出音频延迟和反馈等实际问题。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「从语音转录到实时语音代理」** 12 月 11 日的日报曾报道 Google 的 Gemini Transcribe 1，重点是专业词汇定制和说话人转录；同一材料仅援引社区估算，给出 Live 1 每小时 0.38 美元的价格，尚非官方定价核验。相比这一“语音转文本”用途，本次公告将产品线扩展到面向生产语音代理的 Gemini Live 1 和更适合实时对话的 Gemini Live Duplex 1，后者支持异步工具调用、Google Search grounding，以及通过 WebRTC 和 WebSocket 接入。

**「开发与部署影响」** 开发者现在可在 Google AI Studio 试用 \`gemini-live-duplex-1\`，并通过 Live Interactions API 的 WebRTC 或 WebSocket 接口构建支持异步工具调用和 Google Search grounding 的实时语音应用；生产语音代理则可在 Gemini API 中使用 \`gemini-live-1\`。不过，社区试用者报告 AI Studio 对话数分钟后出现转写快于音频的延迟，外放设备也可能引发回声，因此上线前应使用目标麦克风、扬声器和网络条件验证实时性；这些属于个案反馈，并非已证实的普遍缺陷。

**「社区讨论」** 一位用户称对话数分钟后出现音频滞后，屏幕文字转录仍保持同步，导致自己依据文字作答时听到的语音却落后几句；另一位用户用 USB 麦克风和扬声器测试时遇到模型与自身声音互相回应的问题。也有用户表示短暂试用效果良好，因此这些只是相互不一致的初步体验，不能据此判断模型的普遍表现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/">2026-12-11 — Gemini Transcribe 1：专业词汇与说话人转录</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1 - The Keyword</a></li>
<li><a href="https://agentpedia.codes/blog/gemini-live-duplex-1-guide">Gemini Live Duplex 1 and Gemini Live 1 Guide: Full-Duplex ...</a></li>

</ul>
</details>

**标签**: `#voice AI`, `#multimodal models`, `#real-time APIs`, `#Gemini`, `#developer tools`

---

<a id="item-tech-news-11"></a>
### [Redis 确认 26 个客户数据库的 8.4 MB 备份被窃取](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 确认，攻击者共取走 26 个客户数据库的 8.4 MB 备份数据；这是 Redis 方面的确认，并非独立测量结论。现有材料未披露入侵路径、备份所含的具体字段、相关客户是否收到通知，或泄露数据是否已被使用，因此无法据此判断更深层的数据暴露风险。已确认的外泄量较小，但涉及 26 个客户环境，事件凸显了限制访问凭证范围与有效期的重要性。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**「事件背景」** 此次事件发生于 12 月 14 日；Redis 官方说明已对相关软件发布进行核查，并单独列出 Redis Cloud 备份问题供客户核对。理解影响范围时，应以攻击者实际取得的备份数据及其对应数据库为边界；官方要求客户检查账户，必要时在支持请求中提供订阅 ID 和数据库 ID。

**「受影响客户与安装用户需立即核验凭据与包签名」** 对于使用 Redis 托管存储的受影响客户，攻击者已利用被盗的 GitHub 令牌取走了 26 个入门级数据库共 8.4 MB 的备份数据，因此这些备份内容应按已泄露处理：客户需核对备份中是否包含密钥、会话或业务数据，并轮换曾在内部 CI 工作流中暴露的凭据（tool-2-1、tool-2-2）。同时，12 月 14 日有 27 个工作流被推送到 9 个 Redis 仓库，其中 26 个用于导出密钥、两个在未受保护的环境中执行签名 packages.redis.io 的任务，加上 Redis 正在轮换其 APT 签名密钥，通过 apt 安装 Redis 包的开发者和运维人员应改用新公钥验证签名，并预期旧密钥签名的软件包出现校验失败，同时检查自身 CI 中工作流定义与令牌权限范围是否被外部修改（tool-2-2、tool-2-3）。社区评论者 koolba 进一步建议为临时访问令牌增加按数据量（quantity）设限的能力，使一次凭据泄露无法下载全部历史数据；这是个人提出的设计改进方向，而非 Redis 已发布的功能（tool-2-1）。

**「社区对访问控制与透明度的讨论」** 评论者 koolba 主张让短期访问令牌支持更细粒度的数据量和读取范围限制，避免只想获取少量数据的凭证下载全部历史记录；Lucasoato 则称赞 Redis 披露安全事件时的清晰与透明。另有评论者对仅有 8.4 MB 的数据外泄规模感到意外，但这属于个人反应，不能替代对备份实际内容及使用情况的核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident : Redis development systems | Redis</a></li>
<li>Security Incident: Redis development systems | Redis</li>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://vinish.dev/redis-security-incident-github-tokens-26-backups-apt-key">Redis Security Incident: Stolen GitHub Tokens, 26 Exposed ...</a></li>
<li><a href="https://www.stepsecurity.io/blog/redis-ci-account-compromise-timeline">Redis CI Compromise: Secret-Dumping Workflows Pushed From Two ...</a></li>

</ul>
</details>

**标签**: `#Redis`, `#security breach`, `#data exfiltration`, `#access control`, `#cloud security`

---

<a id="item-tech-news-12"></a>
### [小米披露面向 6G 候选频段的低压 GaN 功放芯片](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 7.0/10

小米手机部、苏州能讯高能半导体与香港科技大学联合完成的论文入选第 72 届 IEDM 2026，这是该团队连续第二年在此会议亮相。小米称，论文首次报告覆盖 U6G 候选频段（6.425–7.125 GHz）的宽带低压氮化镓射频功放芯片；在 10V 供电和连续波测试下，芯片实现 57%功率附加效率及 39 dBm 饱和输出功率，以改善传统 GaN 功放电压较高、难以适配手机供电系统的问题。上述指标目前来自小米披露，尚未获得论文全文或独立验证，应视为会议入选及厂商公布的原型测试结果，而非已经量产并经第三方确认的技术突破。

telegram · zaihuapd · 12月16日 13:37

**「技术背景」** 射频功放负责放大发射链路的射频信号；在手机场景中，功放既要覆盖更宽频段并维持较高功率附加效率，又要适配手机较受限的供电条件，因此降低氮化镓功放的工作电压是核心工程约束。此次论文覆盖的 U6G（6.425–7.125 GHz）属于 6G 候选频段，但当前披露的是会议论文入选及实验指标，尚不代表芯片已量产、导入手机或经过独立验证。

**「手机射频功放适配」** 对手机射频研发团队而言，这项工作提供了 U6G 候选频段（6.425–7.125 GHz）下以 10 V 供电运行的 GaN 功放指标：连续波测试中功率附加效率达到 57%，饱和输出功率达到 39 dBm，可作为评估低电压供电和系统集成的实验依据。公开信息目前仅表明相关论文入选 IEDM 2026，尚未证明芯片已量产、装入手机或通过实际调制与整机性能验证，因此设计或采购决策不应将其视为现成的 6G 手机能力。

**标签**: `#6G`, `#射频功放`, `#GaN半导体`, `#IEDM 2026`, `#小米`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [苹果与美光据报达成 85 亿美元内存供货协议](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 7.0/10

据 MacRumors 经 Telegram 转述，苹果与美光达成 85 亿美元协议，美光将从 2028 年起在美国弗吉尼亚州马纳萨斯工厂为苹果未来的自研 5G 调制解调器生产 LPDDR5X 内存，生产预计持续至下个十年。

telegram · zaihuapd · 12月16日 15:15

**「背景」** 苹果正推进自研 5G 蜂窝调制解调器，美光马纳萨斯工厂将采用 1α工艺生产配套的低功耗 LPDDR5X 内存，项目预计 2028 年启动并持续至 2030 年以后。

**「影响」** 对苹果而言，这意味着其未来 5G 调制解调器所需内存将从 2028 年起由美光美国工厂供应；对美光而言，至少 10 亿美元的工厂扩建预计将支持逾 3100 个岗位，并扩大美国本土的 LPDDR5X 产能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/043/155.htm">苹果与美光扩大合作：斥资约 85 亿美元采购首个美国制造 LPDDR5X 内存...</a></li>

</ul>
</details>

**标签**: `#苹果`, `#美光`, `#半导体供应链`, `#5G调制解调器`, `#美国制造业`

---