---
layout: default
title: "Horizon Summary: 2027-01-02 (ZH)"
date: 2027-01-02
lang: zh
---

> 从 24 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [TRELLIS.3](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic 承认向 Sift 误共享 Claude 标题和位置数据](#item-tech-news-2) ⭐️ 7.0/10
3. [特斯拉首次演示第三代 Optimus 的自主动作](#item-tech-news-3) ⭐️ 7.0/10

**科技博客**
1. [软件工程与 AI 的十个乐观理由](#item-tech-blog-1) ⭐️ 5.0/10

**财经新闻**
1. [OpenAI 三季度运营亏损 135 亿美元，仍计划 2027 年上半年上市](#item-finance-news-1) ⭐️ 7.0/10
2. [比亚迪 2026 年销量创新高，海外销量增长 76.5%](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [TRELLIS.3](https://microsoft.github.io/TRELLIS.3/) ⭐️ 8.0/10

TRELLIS.3 is a notable generative-3D release with strong practitioner interest, though current availability and workflow limitations constrain immediate adoption.

hackernews · lasajar · 1月1日 17:06 · [社区讨论](https://news.ycombinator.com/item?id=51148915)

**标签**: `#generative 3D`, `#artificial intelligence`, `#game development`, `#3D assets`

---

<a id="item-tech-news-2"></a>
### [Anthropic 承认向 Sift 误共享 Claude 标题和位置数据](https://x.com/AnthropicAI/status/2138823726552809906) ⭐️ 7.0/10

Anthropic 更新官方支持页面承认，其反欺诈流程曾将部分 Claude 用户的聊天、项目及 Artifacts 标题发送给外部供应商 Sift，部分情况下还包括移动设备位置数据；公司称 Sift 不需要这些数据，也不应接收。通报涉及 Claude 网页版和桌面版（2024 年 6 月至 2026 年 12 月）、Claude Code 等入口，Claude API 未涉及；移动端用户需升级至 1.260709 或更高版本。Anthropic 正与 Sift 合作删除相关数据，Sift 表示不会使用这些标题训练模型，并称正配合删除。首席技术官 Rahul Patil 已就过去一周披露的两起隐私事件道歉，并承诺在数天至数周内公布隐私工作原则、审查供应商关系及数据收集实践。

telegram · zaihuapd · 1月1日 03:23

**「Claude 的反欺诈数据处理」** Anthropic 说明，Sift 是其用于识别虚假账户与欺诈的外部供应商；此次涉及的数据包括聊天、项目和 Artifacts 的标题，部分移动设备位置数据也曾被发送，但 Claude API 未涉及。Anthropic 称 Sift 不需要这些标题，本不应接收它们；移动端用户需升级至 1.260709 或更高版本。

**「用户影响与处置」** 使用受影响版本 Claude 网页版、桌面版或 Claude Code 的用户，其风险并非完整聊天记录被共享，而是自动生成的聊天标题有时会包含提示词原文，另有少量移动设备位置数据被提供给 Sift。移动端用户应升级至 1.260709 或更高版本，并等待 Anthropic 与 Sift 完成相关数据删除；Claude API 未受影响，使用 API 的组织无需因此修改或迁移现有集成。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-shared-claude-chat-titles-163119199.html">Anthropic Shared Claude Chat Titles With Fraud Vendor for ...</a></li>
<li><a href="https://www.xda-developers.com/anthropic-claims-that-it-erroneously-shared-claude-chat-names-and-locations-with-sift/">Anthropic claims that it “erroneously shared” Claude chat ...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#数据隐私`, `#第三方供应商`, `#安全事件`

---

<a id="item-tech-news-3"></a>
### [特斯拉首次演示第三代 Optimus 的自主动作](https://x.com/Tesla/status/2138675713834365309) ⭐️ 7.0/10

特斯拉当地时间 12 月 31 日首次公开展示第三代人形机器人 Optimus，视频中它进行 1 对 1 踢足球，并协作抬起三人座沙发。特斯拉称这些动作依靠机载摄像头和本地 AI 算力自主完成、没有人工远程操控；但现有报道主要转述特斯拉声明，尚未提供算法、性能指标、失败案例或独立验证。加州弗里蒙特工厂据称已于 2026 年 10 月启动早期生产，马斯克预计 2027 年底开始向外部企业客户交付；目前该版本尚未开放销售，售价也未公布。

telegram · zaihuapd · 1月1日 05:58

**「理解“自主”与协作搬运」** 这里的“自主”并非泛指会做动作，而是特斯拉所称由机载摄像头与本地 AI 完成感知和控制、没有人工远程操控；“协作搬运”还意味着多台机器人需共同完成同一件负载。外部报道对两台机器人进行一对一足球比赛、其他机器人搬运沙发的描述与这一表述相符，但未提供独立验证，因此这些说法界定的是演示声称覆盖的能力范围，而非经过量化的性能结果。

**「对采购与部署判断的影响」** 潜在企业客户目前无法采购该版本：第三代 Optimus 尚未开放销售或公布价格，特斯拉仅预计到 2027 年底才开始向外部企业客户交付。因此，足球和协作搬沙发目前只能视为厂商展示的自主操作能力；开发与采购方在评估实际部署时，仍需等待量产节奏、每周产量以及可复现的性能和安全指标。

<details><summary>参考链接</summary>
<ul>
<li>Tesla Unveils Optimus Gen 3 With No Teleoperation — From Soccer to Carrying Sofas, All Autonomous — BigGo Finance</li>
<li>Tesla Reveals Optimus Gen 3 With Robots Playing Soccer and Carrying a Sofa | Humanoids Daily</li>
<li>Tesla Optimus Gen 3 debuts with zero remote control: pure-vision outdoor soccer, a 22-DOF dexterous hand that tightens screws, and a push for external deliveries by the end of 2027 - King of Computer Media</li>
<li>Optimus Gen 3 Debuts as Tesla Claims Fully Autonomous Operation | TMC Insight</li>
<li>Tesla Shows Optimus Gen 3 Working With No Remote Operator, but at 182 Times Forward Earnings, Investors Still Need a Robots-Per-Week Number - QUE.com</li>

</ul>
</details>

**标签**: `#人形机器人`, `#具身智能`, `#自主控制`, `#机器人操作`, `#特斯拉`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件工程与 AI 的十个乐观理由](https://seangoedecke.com/reasons-to-be-optimistic/) ⭐️ 5.0/10

rss · Sean Goedecke · 1月2日 00:00

**「背景」** 作者从个人经历切入：2018 年主要靠手写代码谋生，到 2026 年手写量可能只剩几百行；他据此追问，到 2030 年科技公司是否仍有理由雇用软件工程师。

**「方案」** 他以国际象棋类比：AI 达到超人水平后，人类棋手与 AI 协作往往仍强于 AI 单独行动，因此软件工程或会经历持续数十年的协作期。另外三项理由强调人类优势：LLM 放大专业经验；代码须对齐公司价值；缺陷及业务语境由人决定，品味仍是模型短板。当前 AI 也只能写好演示，长期维护尚未验证，代理仍需人工照看。需求侧则靠杰文斯悖论与安全压力：代码量激增可抵消每百万行所需人数下降，AI 攻击也可能迫使企业保留灾备工程师；作者据此猜测科技行业规模甚至可能翻倍。训练能力瓶颈、安全与对齐风险、监管或政治阻力构成三道可能阻止全面替代的刹车，尽管作者认为它们都不太可能。最后，他借工业革命提醒人们，大变局预测常错且好坏难料；但本文没有数据、实现细节或工程案例，主要是概念性观点论证。

**「启示」** 作者的核心判断是，AI 更可能重塑并扩大软件工程需求；在人机协作、领域判断和组织语境仍然关键的前提下，软件工程职业的韧性可能强于悲观叙事所暗示的程度，但绝非确定。

**标签**: `#ai-assisted-development`, `#software-engineering-careers`, `#ai-economics`, `#labor-market-forecasting`, `#opinion-essay`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [OpenAI 三季度运营亏损 135 亿美元，仍计划 2027 年上半年上市](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 7.0/10

据英国《金融时报》12 月 28 日援引未经审计数据报道，OpenAI 第三季度运营亏损 135 亿美元（含股权激励支出），同期收入约 100 亿美元，同期竞争对手 Anthropic 收入近 170 亿美元、运营亏损 5.67 亿美元。公司仍计划 2027 年上半年上市，并已于 2026 年 6 月秘密提交 IPO 文件；上述数字来自媒体报道，尚未经审计文件确认。

telegram · zaihuapd · 1月1日 04:56

**「背景」** OpenAI 已于 2026 年 6 月秘密提交 IPO 文件，拟于 2027 年上半年上市；报道中的 135 亿美元既被描述为包含股权激励的季度运营亏损，也被描述为现金消耗，两种口径的差异尚未说明。

**「对 OpenAI 融资与上市定价的冲击」** 潜在 IPO 投资者据报道已因担忧 OpenAI 的收入难以支撑其 10 万亿美元目标估值而对认购产生动摇，Benzinga 亦称投资者对其估值、融资前景和现金消耗的顾虑正重新升温，压力直接落在公司完成融资与推进 2027 年上市计划的能力上，而竞争对手 Anthropic 创纪录的纳斯达克首秀又为这次 AI 发行定价设下更高基准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.vcpost.com/articles/131466/20261229/openai-burned-135-billion-one-quarter-investors-doubt-it-can-go-public-2027-ft-reports.htm">OpenAI Burned $13.5 Billion in a Quarter as Investors ...</a></li>
<li><a href="https://timesof.ai/2026/12/openai-makes-revenue-its-north-star-in-brockman-memo-after-wsj-reports-q4-shortfall">FT: OpenAI Missed Q4 Targets, Burned $13.5 Billion</a></li>
<li><a href="https://www.benzinga.com/markets/tech/26/12/63734266/biggest-loser-from-anthropics-ipo-sam-altmans-openai-reportedly-struggles-to-secure-20-billion-funding-as-investor-concerns-mount">&#x27;Biggest Loser From Anthropic&#x27;s IPO&#x27;: Sam Altman&#x27;s OpenAI ...</a></li>
<li><a href="https://siliconangle.com/2026/12/28/stalled-growth-and-soaring-costs-reportedly-threaten-openais-1t-ipo-plan/">Stalled growth and soaring costs reportedly threaten OpenAI’s ...</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/articles/openais-cash-burn-raises-stakes-190022937.html?fr=sycsrp_catchall">OpenAI&#x27;s cash burn raises the stakes before its own IPO</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI产业`, `#IPO计划`, `#运营亏损`, `#财务披露`

---

<a id="item-finance-news-2"></a>
### [比亚迪 2026 年销量创新高，海外销量增长 76.5%](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

据该社交平台转述，比亚迪公布的 2026 年累计销量为 4,605,774 辆，同比增长 0.073%，创历史新高；乘用车及皮卡海外销量为 1,852,552 辆，同比增长 76.5%，首次超过 180 万辆。

telegram · zaihuapd · 1月1日 11:44

**「背景」** 比亚迪 2026 年海外销量目标年初为 130 万辆，随后上调至 180 万辆；其海外扩张主要依靠多元化产品、海外基地和海运运力配套，IT 之家报道则称截至发稿时公司尚未公布 2026 年 12 月产销快报。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.autohome.com.cn/news/202701/1319330.html">【图】 海 外 销 售 1852552 辆 比 亚 迪 2026 年 乘用车 销 售4531885...</a></li>
<li><a href="https://www.ithome.com/1/050/791.htm">全球冠军： 比 亚 迪 汽车 2026 年 销 售超 460...</a></li>

</ul>
</details>

**标签**: `#比亚迪`, `#新能源汽车`, `#汽车销量`, `#海外销售`, `#销量增长`

---