---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 30 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [匿名 Lean 提交声称形式化证明奇点消解](#item-tech-news-1) ⭐️ 8.0/10
2. [腾讯 Hy4 与 HyProver 解出 65 道数学基准题](#item-tech-news-2) ⭐️ 8.0/10
3. [DeepMind 开源 Formal Papers 形式化语料](#item-tech-news-3) ⭐️ 8.0/10
4. [NSA 拟限制 AI 密码学研究，三家实验室已暂停](#item-tech-news-4) ⭐️ 8.0/10
5. [天问二号首次采样小行星 2016HO3](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [梅赛德斯-奔驰与劳方达成初步劳资协议](#item-finance-news-1) ⭐️ 7.0/10
2. [纳斯达克据报启动“23/5”交易模式](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [匿名 Lean 提交声称形式化证明奇点消解](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 8.0/10

一项匿名提交通过 IAS 域名下的网页公开了 Lean 形式化成果，声称完成代数几何中“奇点消解”（resolution of singularities）的证明，面向代数几何研究者与形式化数学用户。但当前材料未交代所覆盖的定理范围、Lean 版本、依赖、公理使用或核验过程，也未说明匿名提交者的身份。因此，这一成果目前只能表述为“匿名提交者声称的 Lean 证明”，尚不能据此断言该长期问题已经由机器检查或经独立确认解决。

hackernews · fireflysentinel · 12月7日 01:58 · [社区讨论](https://news.ycombinator.com/item?id=50790089)

**「奇异点解消的形式化范围」** “奇异点解消”是代数几何的核心问题，指通过适当的代数变换把有奇点的簇改造成更光滑的模型；2026 年 10 月 6 日的 resolution.org 文章以“Formalizing Hironaka’s Resolution of Singularities”为题介绍 Lean 形式化，表明相关公开讨论聚焦于经典奇异点解消成果的形式化。项目概览把本次工作的头条定理写成“通过单次爆破实现严格对数解消”：对象是约化 Noetherian 准优秀概形 X，并要求闭集 B 包含 Sing X、具有空内部，且 B 中正剩余特征点具有 F-有限剩余域。概览由此界定了拟议定理的范围与假设，但它本身不是对匿名提交正确性的独立验证。

**「独立验证是采用前提」** 这项匿名提交目前不能让研究者把“奇点可解性已由 Lean 证明”当作既定结论，因为现有材料未说明验证状态、匿名性或证明范围。要使其成为可依赖成果，应公开可复核的证明文件，并像 tool-3-1 报道的黎曼猜想 Lean 验证案例一样，先由 Lean 内核重放、再由多个独立检查器复核，同时确认所用假设及实际涵盖的奇点类型。

**「社区评价与疑问」** 一位自称并非该领域专家的评论者认为这可能是代数几何中的突破性成果，并援引了 Hironaka 因相关受限结果获得菲尔兹奖以及该问题约 60 年未解的说法。另有评论者因提交匿名且似乎并非来自大型实验室而猜测其动机及可能耗费数百万美元的推理成本；这些均属评论者的推测，不能替代对定理陈述、Lean 依赖和证明检查状态的审查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.math.ias.edu/~bhatt/resolutions/overview.pdf">An overview of the Resolution Lean project: statements and ...</a></li>
<li><a href="https://resolution.org/post/formalizing-resolution-of-singularities">Formalizing Hironaka’s Resolution of Singularities</a></li>
<li><a href="https://mathoverflow.net/questions/518109/after-the-lean-verification-of-the-riemann-hypothesis-proof-what-residual-trust">computer science - After the Lean verification of the... - MathOverflow</a></li>

</ul>
</details>

**标签**: `#Lean theorem prover`, `#formal mathematics`, `#algebraic geometry`, `#resolution of singularities`, `#AI-assisted verification`

---

<a id="item-tech-news-2"></a>
### [腾讯 Hy4 与 HyProver 解出 65 道数学基准题](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

腾讯称，其开源模型 Hy4 在 140 道数学基准题中直接解出 52 道，与多智能体定理证明系统 HyProver 配合后又解出 13 道，合计 65 道。这一成绩展示了开源模型在数学定理证明及 Lean 形式化辅助中的潜力，但证据主要来自厂商报告，尚未独立确认其复现性、计算成本及对其他数学问题的泛化能力。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**「Hy 4 与 Lean 形式化证明」** 这项评测涉及两种需要区分的能力：Hy 4 能否直接生成 Lean 可检查的证明，以及接入多代理定理证明系统 HyProver 后能否覆盖更多问题；Lean 在其中提供形式化表达和验证反馈，而不是把自然语言答案本身当作证明。腾讯官方发布资料称，Hy 4 与 Hy 4 Preview 均支持 1,048,576 token 的上下文窗口，最大输出为 64,000 token，这为处理长证明上下文提供了产品基础，但规格本身并不能说明输出的数学正确性。

**「研究与验证影响」** Hy4 与 HyProver 的公开产物为 HYM140 的 65 个结果提供了可复核材料，包括 52 个 Hy4 解题结果、13 个 HyProver 解题资产、416 条原始推理轨迹和公开模型权重，研究者无需只能依赖腾讯的结论。不过，腾讯评测同时报告了 9.5% 的 false-proof rate，因此这些结果用于研究或引用前仍应由 Lean 等形式化检查器验证，不能直接把“65/140”视为无误证明率。

**「社区初步测试与争议」** 一名测试者在 AutoFormBench 的 74 题子集上报告，Hy4-Flash 得分 32%，低于 Astra 6.2 的 74% 和 6.0 的 63%，但高于其测试中的 GLM5.3 Flash（9.5%）等模型；这是个人测试，不能视为对腾讯 65 道解题结果的独立复现。另有评论者认为，模型依靠 Lean 进行反复试错，实际表现可能很大程度取决于运行时长和 token 预算，而不能简单归因于模型本身更擅长数学推理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hy4ai.com/">Hy 4 ( Tencent Hunyuan 4) — Official Release, Specs, API &amp; Pricing</a></li>
<li><a href="https://github.com/Tencent-Hunyuan/Hyra-results/tree/main/AI4Science/Results+of+benchmark+HYM140">Hyra-results/AI4Science/Results of benchmark HYM140 ... - GitHub</a></li>
<li><a href="https://www.gate.com/news/detail/tencent-hy4-solves-52-open-math-problems-hyprover-adds-13-for-65-total-26115834">Tencent Hy4 Solves 52 Open Math Problems, HyProver Adds 13 ...</a></li>
<li><a href="https://www.zeniteq.com/news/tencent-s-hy4-and-hyprover-claim-65-math-results-5lv5c2">Tencent’s Hy4 and HyProver Claim 65 Math Results | Zeniteq</a></li>

</ul>
</details>

**标签**: `#AI-assisted mathematics`, `#theorem proving`, `#Lean`, `#open-source AI models`, `#multi-agent systems`

---

<a id="item-tech-news-3"></a>
### [DeepMind 开源 Formal Papers 形式化语料](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

谷歌 DeepMind 在 GitHub 开源 Formal Papers，首批包含 43 个仓库，收录近 2.8 万篇由 AI 自主生成的数学与计算机科学论文 Lean 4 形式化代码，供形式化验证、AI 辅助证明和数学自动化研究使用。代码据称已通过 Lean 4 内核检查，其中 1,109 篇论文被标注为“关键结论被证伪”；DeepMind 预计其中存在错误，或因定理表述偏离原论文所致。当前信息来自 Telegram 转述，尚缺少项目生成与筛选方法、验证覆盖率及独立复核结果，相关数量和判断仍需结合项目文档验证。

telegram · zaihuapd · 12月7日 00:19

**「背景：Lean 4 形式化验证的含义」** Lean 4 是一种证明助手，而 Formal Papers 使用其内核检查形式化代码，并以 PaperLib 提供可复用的定义、结构和定理。机器检查确认的是 Lean 中陈述与证明是否成立，并不等同于确认其与原论文语义完全一致，因此“关键结论被证伪”可能反映原文与形式化版本之间的偏差，而不代表原论文本身已被推翻。

**「对使用者的实际影响」** 研究人员可将 27,939 份 Lean 4 形式化及配套的 PaperLib 用作候选证明语料和可复用组件，但“证明通过 Lean 检查”并不等于“已验证原论文结论”：形式化命题是否忠实对应论文仍未经核验，i10X 对元数据的检查还显示没有人工审阅或作者确认，且已有 1,109 项被标为“关键结论被证伪”。因此，引用或集成这些证明前应逐项检查命题对应关系和 refuted 标记，不能把编译成功直接当作原论文正确性的认证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google - deepmind / formal - papers : Open collection of...</a></li>
<li><a href="https://lean-lang.org/">Lean Programming Language</a></li>
<li><a href="https://i10x.ai/news/deepmind-formal-papers-lean-4-gemini-4-27939-papers-refuted-results">DeepMind Formal Papers: 27,939 Papers in Lean 4 - i10X News</a></li>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google-deepmind/formal-papers: Open collection of ...</a></li>
<li><a href="https://getaibook.com/news/deepmind-formal-papers-27939-lean-formalizations-paperlib/">DeepMind quietly releases Lean formalizations of about 27,900 ...</a></li>

</ul>
</details>

**标签**: `#形式化验证`, `#Lean 4`, `#AI 辅助证明`, `#开源项目`, `#Google DeepMind`

---

<a id="item-tech-news-4"></a>
### [NSA 拟限制 AI 密码学研究，三家实验室已暂停](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

路透社援引两名知情人士称，美国国家安全局（NSA）正考虑要求 AI 密码学研究人员持有安全许可，并优先查看 AI 取得的重大密码破解成果；限制尚未实施，具体规则也未披露。谷歌、OpenAI 和 Anthropic 据报已应 NSA 要求暂停部分相关研究。OpenAI 和 Anthropic 表示，放慢合法研究无法阻止对手取得类似发现；路透社称，若安全许可要求获实施，将是 1990 年代以来美国最严格的密码技术限制。

telegram · zaihuapd · 12月7日 01:24

**「此前的密码学披露与政策信号」** 12 月 6 日的 Horizon 日报此前报道，Anthropic 与 OpenAI 在 12 月 5 日发表联合声明，称测试尚未发布的模型时，两家公司研究人员各自发现部分互联网加密机制存在既有数学弱点；由于未披露攻击方法和资源需求，这些发现能否转化为实用破解仍未确认（tool-2-2）。12 月 5 日的另一篇日报还记录，NSA 当时正敦促机构优先采用 CNSA 2.0 后量子密码标准，同时明确这不等于确认 ECC P-256 已被攻破（tool-2-3）。

**「研究与合规流程受影响」** 目前已发生的直接影响是，谷歌、OpenAI 和 Anthropic 已应美国国家安全局要求暂停部分 AI 密码学研究；若拟议限制落地，参与研究人员将需持有安全许可，实验室还须建立让 NSA 优先查看重大破解发现的流程。现有 NIST 后量子标准未受该消息影响，但研究暂停可能拖慢相关密码学弱点的确认与修复进度；OpenAI 和 Anthropic 则主张，减缓合法研究也无法保证对手不会取得类似发现，而完整的许可、审查和适用边界尚未公布。

**「法律依据与政府动机引争议」** 评论者对其法律依据和动机存在明显分歧：有人将其与 20 世纪 90 年代的加密出口管制相提并论，并追问 NSA 限制密码学研究的权限；另一些人推测，NSA 可能担心 AI 揭示更广泛且适用于主流算法的经典密码弱点。也有人担忧前沿实验室与政府合作会强化政府挑选研究赢家的控制力，这些均属评论者观点，而非已证实事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-cryptography">2026-12-06 — Anthropic 与 OpenAI 披露密码弱点并提前后量子迁移</a></li>
<li><a href="https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html">2026-12-05 — NSA 催促转向后量子密码，P-256 失陷传闻未获证实</a></li>
<li><a href="https://www.zerohedge.com/markets/its-about-keeping-it-you-massie-warns-ai-will-expose-nsas-secret-encryption-backdoors-labs">Amid Encryption Panic, Trump&#x27;s NSA Mulls Lockdown For AI Labs...</a></li>
<li><a href="https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html">OpenAI and Anthropic Confirm Internet Cryptography Weaknesses...</a></li>
<li><a href="https://www.axios.com/2026/12/05/openai-anthropic-odni-ai-encryption-fears">Trump admin, OpenAI , Anthropic issue statements to quell encryption...</a></li>

</ul>
</details>

**标签**: `#AI安全`, `#密码学`, `#政策监管`, `#安全研究`

---

<a id="item-tech-news-5"></a>
### [天问二号首次采样小行星 2016HO3](https://www.globaltimes.cn/page/202612/1375665.shtml) ⭐️ 7.0/10

中国天问二号探测器首次从小行星 2016HO3 获取样本，并已顺利升空。国家航天局确认，探测器从距小行星表面 30 米处自主对准采样区，于 11 时 59 分垂直下降触地并完成采样。报道说，天问二号自 2026 年 7 月 1 日与目标交会以来已获取高分辨率图像、光谱和热辐射数据，计划继续开展采样和科学探测，并于 2027 年 4 月启程返回地球；报道未披露样本量、采样装置性能或科学发现。

telegram · zaihuapd · 12月6日 07:39

**「交会观测后的任务中段」** 2016HO3 被报道为迄今最小的采样目标天体；天问二号自 2026 年 7 月 1 日与其交会后，已先获取高分辨率图像、光谱和热辐射数据。国家航天局于 12 月 5 日确认首次采样成功，意味着探测器仍处于“抵近观测与采样”阶段，后续还将继续科学探测并计划于 2027 年 4 月启程返航。

**「任务进入接触采样阶段」** 天问二号已在距小行星表面约 30 米处自主对准、垂直下降并完成 2016HO3 首次采样和顺利升空，使任务从抵近观测推进到实际接触采样阶段；探测器还将继续采样和开展科学探测，并于 2027 年 4 月启程返航。2016HO3 是迄今最小的采样目标，此次操作构成对弱引力天体表面自主导航、接触采样和复飞能力的一次任务级验证，但公开信息尚未披露样本量、采样装置性能或科学发现，因而暂不能评价样本质量与科学价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/037/487.htm">我 国 天 问 二 号 探测器 首 次 成功开展小行星 采 样 ，2027...</a></li>
<li><a href="https://www.ithome.com/1/037/487.htm">我国 天 问 二 号 探 测 器首次成功开展小行星 采 样 ， 2027 ...</a></li>
<li><a href="https://www.bjnews.com.cn/detail/1748480111129509.html">bjnews.com.cn/detail/1748480111129509.html</a></li>

</ul>
</details>

**标签**: `#天问二号`, `#小行星采样`, `#深空探测`, `#自主导航`, `#中国航天`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [梅赛德斯-奔驰与劳方达成初步劳资协议](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 7.0/10

梅赛德斯-奔驰与劳方代表达成初步协议，将保留德国全部工厂；员工每周将比现行 35 小时工作制多工作 2.5 小时，且不另付薪。联合声明称，公司还计划向德国整车组装和零部件工厂投资超过 70 亿欧元。

telegram · zaihuapd · 12月6日 13:46

**「背景」** 此前德国员工实行每周 35 小时工作制；由于当地制造成本高企，梅赛德斯-奔驰于 2026 年 11 月暂停德国工厂投资并评估关厂，双方谈判期间还发生过罢工。

**「影响」** 按初步协议，德国工厂员工每周工时将从 35 小时增至 37.5 小时且不另付薪酬，据 Tarantas 估算，这将降低梅赛德斯-奔驰 6.7%的计算时薪成本；作为交换，公司保留德国全部工厂，并承诺向整车及零部件工厂投资逾 70 亿欧元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.usatoday.com/story/business/autos/foreign/2026/12/05/mercedes-benz-reaches-labor-deal-in-germany-after-strikes/93102504007/">Mercedes-Benz reaches labor deal in Germany after strikes</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-05/mercedes-reaches-deal-to-end-35-hour-week-keep-plants-open">Mercedes-Benz to End 35-Hour Week, Invest €7 Billion to Keep ...</a></li>
<li><a href="https://www.reuters.com/world/mercedes-benz-halts-german-investments-plant-closures-loom-2026-11-12/">Mercedes-Benz halts German investments as plant closures loom</a></li>
<li><a href="https://tarantas.news/posts/id73039-mercedes-benz-soglasovala-snizhenie-stoimosti-rabochego-chasa-na-6-7">Mercedes - Benz увеличит рабочую неделю на 2,5 часа без...</a></li>
<li><a href="https://zeronum.online/nulevoy-nomer/mercedes-benz-germany-plants">Mercedes - Benz сохранит все заводы в Германии и вложит в них...</a></li>

</ul>
</details>

**标签**: `#梅赛德斯-奔驰`, `#劳资协议`, `#德国汽车工业`, `#工厂投资`, `#工作时长`

---

<a id="item-finance-news-2"></a>
### [纳斯达克据报启动“23/5”交易模式](https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading?hl=zh-CN) ⭐️ 7.0/10

据 Telegram 消息转述，纳斯达克于当地时间 2026 年 12 月 6 日启动每周 5 天、每天 23 小时交易；按北京时间，隔夜交易为 10:00—17:00、盘前为 17:00—22:30、常规交易为 22:30—次日 05:00、盘后为 05:00—09:00，09:00—10:00 进行每日维护暂停。

telegram · zaihuapd · 12月7日 02:41

**「背景」** 此前，纳斯达克已于 2026 年 9 月宣布新增美东时间 21:00 至次日 4:00 的隔夜交易时段，并保留每日一小时维护暂停，将美股交易扩展为每周五天、每天 23 小时，以覆盖更多时区的投资者。

**「中美市场交易时段重叠」** 报道的编辑注称，延长交易时间使 A 股与纳斯达克有数小时重叠交易，A 股投资者可在自身交易时段直接观察美股价格变化，跨市场联动将更直接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nasdaq.com/newsroom/sec-24-hour-trading-roundtable-chuck-mack-on-resilient-overnight-market">Inside the SEC&#x27;s 24‑Hour Trading Roundtable ... - Nasdaq</a></li>

</ul>
</details>

**标签**: `#纳斯达克`, `#延长交易时段`, `#市场基础设施`, `#美股`, `#跨市场联动`

---