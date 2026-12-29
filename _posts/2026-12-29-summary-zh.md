---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 33 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 遭入侵，需核验 12 月 7 日后下载的 collection](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7：创纪录修复与后量子迁移准备](#item-tech-news-2) ⭐️ 8.0/10
3. [中国首部人工智能法草案首次提请审议](#item-tech-news-3) ⭐️ 8.0/10
4. [Cacti 严重漏洞可在特定 nginx 配置下免登录创建管理员](#item-tech-news-4) ⭐️ 8.0/10
5. [Claude Desktop 隐藏设备检查检测工具](#item-tech-news-5) ⭐️ 7.0/10
6. [Linux man-pages 因资金不足停止维护](#item-tech-news-6) ⭐️ 7.0/10
7. [调查称 Morris Worm 原始源码在 38 年后寻回](#item-tech-news-7) ⭐️ 7.0/10
8. [Starlink 用户终端漏洞研究与修复披露](#item-tech-news-8) ⭐️ 7.0/10
9. [Windows AI 开发木马窃取凭据并挖矿](#item-tech-news-9) ⭐️ 7.0/10
10. [Codex Cloud 支持在 iPhone 预览 iOS 应用](#item-tech-news-10) ⭐️ 7.0/10
11. [摩尔线程发布夸娥 3.0 十万卡智算集群](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 的 vLLM-Omni 多卡部署](#item-tech-blog-1) ⭐️ 9.0/10
2. [vime v0.4.0：跨硬件异步强化学习训练](#item-tech-blog-2) ⭐️ 8.0/10

**财经新闻**
1. [长鑫存储被移出美国“中国军事企业”名单](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 遭入侵，需核验 12 月 7 日后下载的 collection](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

据事件摘要，Ansible 官方包仓库 Ansible Galaxy 遭入侵，攻击发生于 12 月 7 日。任何自此以后下载过 collection 的组织都应核验软件包完整性，并审查可能造成的暴露风险。当前材料未列出受影响的具体 collection、恶意载荷、修复范围或攻击者身份，因此无法据此判断哪些软件包已被替换或利用。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible 是一种广泛用于大规模管理 IT 基础设施的开源自动化工具，而 Ansible Galaxy 是其官方的集合（collections）仓库，负责向自动化环境提供可安装内容。理解此次事件需要区分上游仓库的完整性风险与下游实际暴露：组织是否在 12 月 7 日后通过 Galaxy、镜像或缓存取得相关集合，决定了需要核验和排查的范围。

**「立即排查 Ansible 集合」** 使用 Ansible Galaxy 的组织应立即盘点自 2026 年 12 月 7 日以来直接下载或经镜像、缓存获取的 collection，核验其版本、来源和完整性。第三方核查覆盖了该窗口内发布的 1,026 个 collection 版本，但是否存在恶意改动仍未确定；由于此次事件还涉及用户的 GitHub OAuth 令牌，相关凭据应被视作可能泄露并予以检查、轮换或撤销。

**「评论者建议核对本地安装记录」** 评论者建议记录系统中已安装的 collection 和 role 的名称、版本、路径、来源及日期，以核对暴露范围；一名用户称原有检查指南链接无法访问，因此已将同类内容转帖至 Ansible 论坛。另有评论者认为包管理器仓库当前风险很高，并讨论收紧自托管服务的暴露面，但这些属于个人判断，不能替代此次事件的取证结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’ s Official Registry | LAVA</a></li>
<li>Ansible Galaxy compromise on 7 December 2026, collections to check</li>
<li>Ansible Galaxy Compromise: What We Verified Across 1,026 Collection Versions, and How to Check Your Exposure - StepSecurity</li>

</ul>
</details>

**标签**: `#Ansible`, `#supply-chain security`, `#open source`, `#package registries`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7：创纪录修复与后量子迁移准备](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布，面向系统管理员和安全工程师，核心变化是一次规模异常庞大的缺陷修复批次。发布说明称，从 10.6 到 10.7 的约 2.5 个月内提交的变更数量超过 2025 年全年，修复规模“前所未有”，其中一些具有安全影响；这一数量对比是项目方陈述，并非独立测量结果。该版本还启动了对经典密码不确定性的初步应对，重点涉及有限域密码学和 256 位素域椭圆曲线密码学，并包含面向后量子迁移准备的压缩相关工作，但现有材料未展开这些改动的具体实现。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「前期开发脉络」** 12 月 6 日的 Horizon 日报曾报道，OpenSSH 上游提交 5b63da24 将 ssh-keygen 未显式指定类型时的默认密钥改为 NIST P-384 ECDSA；当时尚无证据说明该提交已进入哪个稳定版，因此不能直接将其算作 10.7 已交付的功能。此前的 10.6 发布说明已包含针对使用 musl libc 且禁用 PAM 的 Linux 系统的关键安全规避措施，以及 V\_10\_6 稳定分支中已提交的修复，构成了理解 10.7 此次扩大维护范围并调整密码学方向的近期版本背景。

**「升级前需复核密钥交换兼容性」** OpenSSH 10.7 将默认的非后量子密钥交换顺序改为优先 \`ecdh-sha2-nistp384\` 和 \`ecdh-sha2-nistp521\`，FIDO 密钥也采用相同排序，因此升级后实际协商的算法可能不同于 10.6。管理员应在部署前检查自定义算法白名单，并验证新旧客户端与服务器组合的握手兼容性，尤其是依赖固定算法清单的安全基线。

**「社区讨论」** OneManHorde 认为在 SSH 层放弃压缩符合关注点分离原则，也能避免压缩带来的密码学副作用；throw0101c 则提到 Ubuntu 24.04 LTS 的后量子密码预览 PPA，其中可安装的 \`openssh-pq\` 包当时仍为 10.6p2。其他讨论者追问 ECDSA nonce 复用、Linux 启动时 \`urandom\` 初始化和 \`virtio-rng\` 等运维要求，并寻求适合小型部署和 Tailscale 的精简现代实现；这些均是社区提出的疑问或建议，材料没有提供验证结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/releasenotes.html">OpenSSH : Release Notes</a></li>
<li><a href="https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8">2026-12-06 — OpenSSH 默认密钥生成类型改为 ECDSA P-384</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/release- 10 . 7</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#Security`, `#Cryptography`, `#Post-Quantum Cryptography`, `#Release Notes`

---

<a id="item-tech-news-3"></a>
### [中国首部人工智能法草案首次提请审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，拟从人工智能发展、治理和国际合作等方面建立国家层面的法律框架，并为各行业应用预留制度空间。草案共 6 章 81 条，明确统筹发展与安全，提出建立协调机制、覆盖全生命周期的安全风险防治体系，以及分级分类、动态适应的监管机制，并规定不履行安全义务、造成安全风险或严重后果等行为的法律责任。该文件目前仍是草案，尚未成为现行法律，具体条款仍待后续审议。

telegram · zaihuapd · 12月28日 08:18

**「AI 专项规则与综合立法」** Horizon 12 月 27 日的日报曾报道，中国国家数据局拟加快制定合法数据用于 AI 训练和推理的细化指引，涉及数据权属、收益分配与安全治理；当时尚未公布具体条文、发布日期或实施时间表。此次《人工智能法（草案）》转向发展、治理、行业应用和国际合作的国家层面综合框架；前述数据指引仍只是拟议中的专项规则，草案本身也仍待后续审议，二者均不能视为已经生效的统一合规义务。

**「对 AI 开发与部署方的合规影响」** 若草案最终通过并实施，AI 开发、部署及行业应用主体将需要按照全生命周期安全风险防治和分级分类监管要求调整合规流程，并评估未履行安全义务、导致安全风险或严重后果所承担的法律责任。不过，该草案目前仅处于全国人大常委会初次审议阶段，尚不构成现行法，具体责任边界和执行标准仍取决于最终文本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-26/china-to-speed-up-data-rules-to-back-ai-training-cctv-reports">2026-12-27 — 中国拟细化 AI 合法数据使用规则</a></li>
<li><a href="https://cn.chinadaily.com.cn/a/202612/28/WS6b31f9c5e4b0e14252fd38fc.html">人 工 智 能 法 草 案 提请全 国 人 大常委会会议初次审议 - 中 国 日报网</a></li>

</ul>
</details>

**标签**: `#人工智能监管`, `#中国立法`, `#AI安全治理`, `#科技政策`

---

<a id="item-tech-news-4"></a>
### [Cacti 严重漏洞可在特定 nginx 配置下免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 网络监控工具曝出一个 CVSS 评分为 9.8 的严重漏洞：当 nginx 未先检查请求目标文件是否存在便将请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。受影响版本为 1.2.0 至 1.2.31，概念验证代码已经公开，但截至公告发布尚无修复版本或确认攻击事件，也尚未分配 CVE，漏洞以 GHSA-qpc4-4j9q-wc9g 跟踪。

telegram · zaihuapd · 12月28日 13:57

**「漏洞的触发前提」** Cacti 的 Web 界面依赖 PHP 脚本，而该漏洞能否触发，取决于 nginx 是否在把请求交给 PHP-FPM 前验证脚本文件确实存在；未执行这项检查时，相关请求可能被 PHP 路径解析机制继续处理。该问题以 GHSA-qpc4-4j9q-wc9g 跟踪，公告建议在 PHP location 中加入文件存在检查，或设置 cgi.fix\_pathinfo=0，以阻断此类利用。

**「运维应对」** 使用受影响版本及上述 nginx/PHP-FPM 配置的组织应限制相关端点的访问、为 PHP location 添加文件存在性检查，或设置 cgi.fix\_pathinfo=0，并审查现有管理员账户和 SNMP 字符串；研究人员称这些措施可阻止实验环境中的漏洞利用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>
<li><a href="https://meteoraweb.com/tr/news/cacti-1-2-31-acik-cvss-9-8-nginx-girissiz-yonetici-hesabi">Cacti 1.2.31 girişsiz yönetici açığı, nasıl korunursun | Meteora Web</a></li>

</ul>
</details>

**标签**: `#Cacti`, `#网络安全`, `#漏洞披露`, `#nginx`, `#开源软件`

---

<a id="item-tech-news-5"></a>
### [Claude Desktop 隐藏设备检查检测工具](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

GitHub 社区项目 Umber-Finch-check 提供一种检查方式，帮助用户判断 Claude Desktop 是否运行过据称未在隐私政策中披露的“设备检查”。该工具面向桌面用户和开发者，用于核查本机是否存在相关检查活动；现有材料未说明其具体检测逻辑、涉及的数据范围，也不能证明 Claude Desktop 在所有设备上都会执行此类检查。围绕其合法性、披露程度以及是否不同于常规遥测的争议，目前主要来自社区观点，尚无独立验证结论。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景」** 社区脚本检查的是 Claude Desktop 中名为“umber-finch”的设备检查模块；它并不复现该模块，而是读取应用保存在本机的记录，检索模块启动时写入的日志行。相关逆向报告分别检查了 macOS 19.39161.7 的 app.asar 和 Windows 19.39161.4 的设备检查封装及加密文件；另有报道称 Claude Desktop 20.3155.2 已移除该模块，并指其曾扫描硬件、网络和安全设置，但这些材料的来源标题与说明仍不足以独立确认其完整行为。

**「提供本地核查入口，但不足以认定违规」** Claude Desktop 用户可用该开源 GitHub 工具检查本机是否运行过被指称的“隐藏设备检查”，开发者也可将其作为遥测排查的初步线索；但现有材料并未独立说明该检查收集了哪些数据或是否违反政策，因此不能仅凭脚本结果作出合规结论。用户宜先审阅代码及其访问的本地路径，再将发现与 Anthropic 法律中心中适用于 Claude 的条款和披露逐项核对。

**「社区质疑披露与遥测边界」** 评论者对风险定性并不一致：risphere 认为隐私政策未提及意味着此举“很可能违法”，puttycat 和 \_ink\_ 则质疑它与普通应用联网遥测或操作系统行为究竟有何本质区别。lacoolj 建议直接公开检查步骤及涉及的电脑位置，而不是仅提供可下载脚本；这些均是社区意见，不能据此认定违法或确认该检查的实际目的。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML / Umber - Finch - check : Check whether Claude ...</a></li>
<li><a href="https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md">claude -risk-control-report/ README .en.md at main...</a></li>
<li><a href="https://shiftdelete.net/en/claude-desktop-umber-finch-device-check-removed">Claude Desktop update removes hidden &#x27; umber - finch &#x27; device check</a></li>
<li><a href="https://www.anthropic.com/legal">Legal Center \ Anthropic</a></li>

</ul>
</details>

**标签**: `#Claude Desktop`, `#AI privacy`, `#telemetry`, `#security`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Linux man-pages 因资金不足停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

据 Hacker News 收录的邮件列表消息，Linux man-pages 项目已因资金不足而停止维护，Linux 用户和开发者因而无法再依赖该项目获得持续的手册更新。现有材料没有说明停止日期、具体资金或人员缺口、手册覆盖范围及后续维护安排，因此目前无法量化停更的持续时间或影响程度，也不能断言已有手册内容已经失效。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「此前的企业赞助模式」** Linux man-pages 此前采用企业赞助协议维持维护，Alejandro Colomar 已按该模式负责项目约两年。赞助收入不再足以覆盖维护成本后，他宣布暂时且无限期停止 man-pages 及其 shadow 项目的工作，因此此次停更直接源于原有资金安排难以延续。

**「手册页更新可能滞后」** Linux man-pages 记录用户态程序使用的 Linux 内核与 C 库接口，主要侧重 glibc。因此，若报道所称的维护停摆持续，新接口说明、既有页面的修订及不同 C 库之间的差异信息可能滞后，开发者不应默认现有手册页会随上游接口同步更新。man7.org 仍提供该项目的 HTML 页面，但这只保证内容可查阅，不代表项目会继续维护。

**「维护者生计与人工写作价值」** 评论者将其视为技术文档维护者可持续性的警讯；wqtz 认为 AI 对技术写作岗位的冲击迫使许多文档工程师转行，但相关裁员情况属于个人观察。protortyp 和 NordSteve 都认为 man page 清晰且面向读者的写作难以直接复制，NordSteve 试用 Claude 时得到的内容混杂了有用信息、错误和过度解释，最终仍需大量人工指导；SEJeff 则追忆 Michael Kerrisk 在 2004 至 2021 年间的长期贡献，以此强调维护交接和停更带来的损失。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/man-pages-dies-of-a-funding-model-not-neglect">Man-pages dies of a funding model, not neglect | StartupHub.ai</a></li>
<li><a href="https://www.kernel.org/doc/man-pages/">The Linux man-pages project - The Linux Kernel Archives</a></li>
<li><a href="https://www.man7.org/linux/man-pages/">Linux man pages online - man7.org</a></li>

</ul>
</details>

**标签**: `#Linux`, `#man-pages`, `#open source`, `#documentation`, `#project sustainability`

---

<a id="item-tech-news-7"></a>
### [调查称 Morris Worm 原始源码在 38 年后寻回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

Stratosphere IPS 的技术调查称，研究人员经过 38 年追溯，终于找回了 1988 年 Morris Worm 的原始源代码。调查以当年的报告、论文和参与分析的 30 多名人员为线索，但现有材料没有交代代码的具体版本、档案来源或获取授权，因此其“原始源码”身份及来源链仍有待核实。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「从反编译版本到原始源码」** Morris Worm 的原始源码曾为 Robert Morris 的庭审而取得，但因被认为过于危险而未公开发布，后来下落不明；在此次恢复之前，外界对该程序的认识主要依赖反编译版本。此次项目首次公开原始源码以及相关二进制程序和文件，使研究者可以直接核对原始实现，而不再只能从反编译结果中推断。

**「研究与取证影响」** 按 Stratosphere Labs 的说法，找回原始源代码使安全研究人员首次能够直接检查 Morris Worm 的实际实现，而不必再完全依赖 1988 年的报告、论文和逆向重建，从而可以核验此前不完整或错误的代码行为描述。由于社区对资料来源、获取授权和档案链仍有疑问，研究团队在把该代码作为历史或取证证据前，应独立核验其真实性与使用权限。

**「评论聚焦来源与授权」** 一名评论者补充了 Internet Archive 的源码发布页；其他评论者则追问作者是否联系过 Robert T. Morris、是否尝试通过 FOIA 获取材料，以及文章所称“未获授权”的相关档案为何仍能被查阅。另有评论提到 Morris 后来参与创办 ViaWeb 和 Y Combinator，但这属于人物背景，不能独立验证本次源码恢复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm &#x27;s original source code , after 38...</a></li>
<li>The recovery of the Morris Worm&#x27;s original source code, after 38 years — Stratosphere Laboratory</li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm&#x27;s original source code, after ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#malware archaeology`, `#reverse engineering`, `#computer history`, `#source-code recovery`

---

<a id="item-tech-news-8"></a>
### [Starlink 用户终端漏洞研究与修复披露](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

40C3 收录的《A SpaceX Odyssey: Hacking the Starlink User Terminal》聚焦对 SpaceX Starlink 用户终端的嵌入式安全研究，并讨论一个漏洞的报告与修复过程，会议页面同时提供录像。现有议题说明没有列出漏洞编号、受影响固件或硬件型号，也未说明利用前提，因此尚不能界定风险范围。评论中提到的同日修复 tftp 守护进程、10 万美元奖金以及 PAC、MDWE、seccomp 加固，应视为待核实的评论者说法，而非来源材料已独立确认的技术结论。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** Starlink 用户终端（通常称为“Dish”）是地面设备接入卫星星座的入口，40C3 演示页称其采用签名固件安全启动等多层防护。此次披露的嵌入式漏洞可经局域网触发远程代码执行，SpaceX 随后已部署修复；TU Wien 将研究结果描述为研究人员取得卫星天线控制权。TU Wien 还报道称，两位研究者获得了金额未披露的漏洞赏金及带研究人员访问权限的安全硬件，并在 40C3 介绍了这项成果。

**「Starlink 终端修复与暴露面限制」** 此次漏洞 CVE-2026-90478 已由 SpaceX 在 2026.02.25 固件中修复；终端用户应确认设备已包含该修复，并限制不可信主机访问终端所在的局域网。接管演示需要局域网访问，且未展示从开放互联网直接发起的攻击，因此现有证据支持的是同网段攻击者可能接管终端，而非已证实的公网远程接管。

**「社区讨论」** george\_max 称 SpaceX 当天完成修补、支付 10 万美元奖金，并让两名学生赴 Redmond 使用 PAC、MDWE 和 seccomp 加固其余技术栈；walrus01 则指出录像约 34:30 处提到了当天修复 tftp 守护进程。solyin 对只向 SpaceX 而非乌克兰方面通报提出质疑，但评论没有提供这一选择的技术或政策背景，也没有给出回应。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal">A SpaceX Odyssey : Hacking the Starlink User Terminal</a></li>
<li><a href="https://techora.ru/news/starlink-udalennoe-vypolnenie-koda-cherez-lokalnuyu-2026-11-07">Starlink : удаленное выполнение кода через локальную сеть...</a></li>
<li><a href="https://www.tuwien.at/en/tu-wien/news/news-articles/news/starlink-gehackt-studierende-der-tu-wien-uebernehmen-die-volle-kontrolle-ueber-die-satellitenantenne">Starlink hacked: TU Wien students take full control of the... | TU Wien</a></li>
<li><a href="https://windowsforum.com/news/starlink-terminal-takeover-cve-2026-90478-fixed-in-firmware-2026-02-25-local-access-required.458891/">Starlink Terminal Takeover: CVE-2026-90478 Fixed in Firmware ...</a></li>
<li><a href="https://shattered.io/starlink-dishy-rce-flaw-fixed-same-day-tu-wien-40c3-dec-29/">Starlink Dishy Flaw Fixed in 24 Hours: What to Know</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#Starlink`, `#embedded systems`, `#hardware reverse engineering`, `#responsible disclosure`

---

<a id="item-tech-news-9"></a>
### [Windows AI 开发木马窃取凭据并挖矿](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构称，境内发现一款面向 Windows 人工智能开发环境的木马，可伪装成系统服务长期驻留，并通过延时休眠、反调试规避检测。该恶意程序可运行 7 款挖矿程序、挖掘 30 余个币种，同时窃取 Claude Code、Cursor IDE、Telegram、Discord 及 18 款浏览器保存的登录凭据。报道未提供感染规模、样本指标、完整攻击链或修复建议，也未说明受影响账户是否已被滥用。

telegram · zaihuapd · 12月28日 06:00

**「背景」** 此次发现的木马并非单纯的挖矿程序：它先以 Windows 服务形式长期驻留，通过延时休眠、反调试等手段规避检测，再执行 CPU/GPU 挖矿和凭据窃取。报道中的“针对 AI 开发环境”指的是宿主级恶意软件同时瞄准 AI 编程助手、即时通信客户端和浏览器凭据库，并非指 Claude Code 或 Cursor IDE 本身出现了产品漏洞。

**「凭据与算力同时受影响」** 对使用上述 AI 编程助手、即时通信软件或浏览器的开发者而言，相关账户凭据可能泄露并遭到冒用，主机的 CPU 和 GPU 也会被持续占用用于挖矿。由于木马能够长期驻留并规避检测，凭据泄露和资源盗用可能同时发生。

**标签**: `#AI开发环境`, `#恶意软件`, `#凭据窃取`, `#GPU挖矿`, `#Windows安全`

---

<a id="item-tech-news-10"></a>
### [Codex Cloud 支持在 iPhone 预览 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers 于 12 月 28 日称，Codex Cloud 已支持用户在 iPhone 上通过对话构建、预览并迭代 iOS 应用，无需配置 Xcode。用户可在桌面端或移动端描述应用需求，并在对话旁查看实时预览；演示中，模型为 iOS 游戏修改了 Tricks.swift 文件并新增 Flip 按钮，可在角色半空中点按。不过，现有材料仅展示了简短效果，未说明功能的开放范围、使用限制或具体技术实现。

telegram · zaihuapd · 12月29日 02:35

**「云端对话式开发延伸至 iPhone」** Codex Cloud 将代码生成与迭代置于对话中，而 iOS 开发通常还需要配置 Xcode 工具链。此次演示进一步把操作入口放到 iPhone：用户描述需求后，可在对话旁查看实时预览，并通过自然语言继续要求模型修改 Swift 代码；现有材料尚未说明预览的运行环境、适用范围及具体限制。

**「开发流程的直接影响」** 对于在 ChatGPT Plus、Pro 或 Business 套餐中拥有 Codex Cloud 访问权限的用户，iOS 原型开发的部分前置工作可从本地配置 Xcode 转移到浏览器：用户可在 iPhone 或 iPad 上预览并迭代从零搭建的 SwiftUI 应用。开发者能据此更快验证界面和交互，但官方用例目前明确侧重新建 SwiftUI 项目，现有材料不足以确认复杂现有项目以及签名、发布等完整流程同样适用。

<details><summary>参考链接</summary>
<ul>
<li>Build and preview iPhone apps from your iPhone - Codex - OpenAI Developer Community</li>
<li>Using Codex Cloud | OpenAI Help Center</li>
<li>Build for iOS | ChatGPT use cases</li>

</ul>
</details>

**标签**: `#Codex Cloud`, `#AI编程`, `#iOS开发`, `#移动开发`

---

<a id="item-tech-news-11"></a>
### [摩尔线程发布夸娥 3.0 十万卡智算集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

摩尔线程在 MUSA 开发者大会·2026 上发布夸娥 3.0 十万卡超级智算集群，并同步推出 AI 训练套件。该集群采用十万卡单体液冷超节点设计；厂商宣称其具备 240 EFLOPS AI 算力、25PB 系统内存、350PB 存储、95% 以上运行稳定性和 185MW 系统功率。参数规模门槛的来源表述并不一致：标题写“10 万亿参数以上”，正文写“一万亿参数以上”；训练套件包含诊断工具 KUAE Insight、性能仿真工具 SimuMax，并支持强化学习常用框架。相关性能、稳定性和训练能力均为厂商披露，尚无第三方基准、部署进度、客户案例或可用性信息，因此不能视为已经得到验证的集群能力。

telegram · zaihuapd · 12月29日 04:22

**「超大规模训练的工程前提」** 超大规模模型训练不仅取决于加速卡数量，还依赖统一互连、内存与存储、供电散热和故障诊断能力；按官方口径，“十万卡单体液冷超节点”意在将这些资源整合为一个系统，而非仅指服务器数量。KUAE Insight 与 SimuMax 分别用于训练诊断和性能仿真，但“10 万亿参数以上训练能力”及“95% 以上稳定性”仍属于发布方声明，需通过运营商集采验收、实际部署或第三方测试进一步验证。

**「落地前需验证规模与能效」** 对智算中心和模型训练团队，夸娥 3.0 提供了可评估的十万卡单体液冷方案：官方给出的系统功率为 185MW、设计 PUE 为 1.12，供电、液冷及机房基础设施需要纳入容量和成本核算；训练套件中的 KUAE Insight、SimuMax 以及强化学习框架支持可作为软硬件兼容性和诊断流程的测试项。由于“支持 10 万亿参数以上训练”和“运行稳定性 95% 以上”仍属厂商宣称，且缺少第三方基准、部署进度、客户案例和可用性信息，采购或迁移前应要求实机规模测试，并确认集群、工具及框架的实际支持范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261229A08EU000">摩尔线程发布夸娥3.0十万卡集群，AI算力达240 EFLOPS</a></li>
<li><a href="https://www.sohu.com/a/1121277644_128075">摩尔线程发布夸娥3.0十万卡集群，AI算力达240 EFLOPS</a></li>
<li><a href="https://www.163.com/dy/article/LFAGMGCD0556I485.html">摩尔线程发布夸娥3.0十万卡超级智算集群：支持10万亿参数AI训练|算法|...</a></li>
<li><a href="https://news.qq.com/rain/a/20261229A07XQ700">摩尔线程夸娥 3.0 十万卡超级智算集群发布，支持 10 万亿参数 AI 训练</a></li>
<li><a href="https://www.163.com/dy/article/LFAGMGCD0556I485.html">摩尔线程发布夸娥3.0十万卡超级智算集群：支持10万亿参数AI训练|算法|...</a></li>

</ul>
</details>

**标签**: `#AI算力基础设施`, `#十万卡集群`, `#大模型训练`, `#液冷超节点`, `#摩尔线程`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 的 vLLM-Omni 多卡部署](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 9.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482.26B 参数联合视频—立体声音频扩散 Transformer；10 秒、720p 片段含 226,800 个视频 token，音视频每轮共同做注意力。多卡部署须同时解决专家路由、跨模态注意力、权重搬运与显存峰值。

**「方案」** 团队按路由头切分 MoE：16 个头各从 256 个专家中选 top-8，八路 Ulysses 下每卡负责两个头和 512 个专家；按头交换每 token 一个 512 维激活，本地完成路由与归约后再交换，通信量不随八个活跃专家膨胀。FlashInfer 在八张 B300 上以 NVFP4 路由专家把最高 PyTorch 显存从 FlashInfer BF16 的 173.42 GiB 降至 89.41 GiB，耗时从 113.36 秒变为 111.58 秒，但相对原生 BF16 的 RGB 平均绝对误差为 7.23/255。每种配置仅计时一次，作者不把这 1.78 秒差值当作可靠加速，也未评分音质或唇形同步；Sol-Attn 的 RTX 算子测试最高约 3.55 倍，但随机输入相对 L2 差异约 0.73–0.76。四秒 B200 请求中，常驻层从 8 层增至 22 层虽令每步权重传输量下降 43.6%，初始复制却每卡增加 608.7 毫秒，40 层计算只快 0.9%；B300 整体优化在八卡、四卡上分别快 8.0%和 19.8%，但涵盖多项改动，无法单独归因。

**「启示」** 作者的核心结论是：超大联合扩散模型的可部署性来自路由布局、注意力稀疏化、专家精度与权重放置的协同，而非单一快速内核。现有证据仍局限于特定软硬件栈和离线场景，音质、复现性及各项收益的独立归因尚未解决。

**标签**: `#mixture-of-experts`, `#diffusion transformers`, `#multi-GPU inference`, `#quantization`, `#attention optimization`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨硬件异步强化学习训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 分布式强化学习训练受 rollout 调度、权重同步、长序列重算和训练与推理偏差拖累；vime v0.4.0 借 vLLM 集成同时改善性能与可靠性。

**「方案」** vime 将调度、评分和过滤分散到多个 Ray 节点并动态组批；配合 PipelineRL，同步权重时保留 KV cache，避免重算长前缀。作者在 2×16 NPU 的 GRPO 测试中报告，rollout 时间减少 15.15%，吞吐增加 19.22%。权重侧接入 vLLM 原生 Weight Transfer，逐位比较后仅传变化值和索引；Qwen3-30B-A3B 的三次更新中，载荷减少 99.33%、同步缩短 60.2%，结果与同一步完整检查点一致，但尚未打包传输。在线训练的 DSpark、EAGLE3 草稿模型可适应策略变化；8×GPU、30 轮 GRPO 中，DSpark 将平均 rollout 从 93.1 秒降至 46.0 秒（2.02×）、整步加速 1.21×，而 EAGLE3 分别为 1.83×、1.13×。Weight Checker、Trace Replay、Score Centering 和故障恢复进一步补强诊断与容错；新版还支持 Ascend NPU，并改进 ROCm 共置环境。

**「启示」** 作者认为三类优化可组成高效、可诊断的跨平台 RL 工作流；但证据主要来自团队自测，尚缺独立复现，分片级同步和更大规模异步训练仍是路线图。

**标签**: `#reinforcement learning systems`, `#asynchronous rollout`, `#speculative decoding`, `#weight synchronization`, `#vLLM`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [长鑫存储被移出美国“中国军事企业”名单](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

美国国防部决定将长鑫存储（CXMT）从 1260H 条款规定的“中国军事企业”名单中移除，以遵守美国哥伦比亚特区联邦巡回上诉法院 8 月 18 日在禾沙科技诉国防部案中的判决；国防部仍可基于其他或补充理由将其重新列入。

telegram · zaihuapd · 12月29日 01:50

**「背景」** 长鑫存储此前于 2026 年 8 月起诉美国国防部，主张对其列名缺乏充分证据和正当程序；国防部称，此次移出是为遵循美国哥伦比亚特区联邦巡回上诉法院 8 月 18 日在“禾赛科技诉国防部”案中的判决。

**「美国市场准入」** 对长鑫存储及其美国客户而言，移出“1260H”名单可能降低 DRAM 和 NAND 产品进入美国消费电子供应链的监管障碍，但国防部仍可基于其他理由重新列名，实际商业影响尚无量化数据。

<details><summary>参考链接</summary>
<ul>
<li>长鑫存储被移出美国防部“中国军事企业”清单 - 最新消息 - cnBeta.COM</li>
<li>美国国防部将「长鑫存储」移出1260H清单 - 今日头条</li>
<li><a href="https://www.eetop.cn/semi/6965205.html">长 存 、 长 鑫 移 出 黑 名 单 ！ - 半 导 体 /EDA - -EETOP-创芯网</a></li>
<li><a href="https://m.chinaaet.com/article/3000176261">曝 美 国 将 长 存 和 长 鑫 两大 存 储 厂商 移 除黑 名 单 -AET-电子技术 应 用</a></li>

</ul>
</details>

**标签**: `#长鑫存储`, `#半导体`, `#美国国防部`, `#军事企业名单`, `#监管政策`

---