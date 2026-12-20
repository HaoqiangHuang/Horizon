---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

> 从 27 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [OpenAI 称模型 28 小时将 Etched 内核优化至 roofline 的 97%](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude API 成本的替代方案](#item-tech-news-2) ⭐️ 7.0/10
3. [MITNC-1.0 提议在 MIT 许可中排除 Claude](#item-tech-news-3) ⭐️ 7.0/10
4. [1Password 停止在公司使用 Linux 设备](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic 将限制下一代 Claude 预训练研究](#item-tech-news-5) ⭐️ 7.0/10
6. [复旦团队研制可吞服“面条电池”原型](#item-tech-news-6) ⭐️ 7.0/10
7. [微软收紧 Windows 生产驱动认证，2027 年下半年实施](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [英伟达董事会称无明显接任人选，黄仁勋复职](#item-finance-news-1) ⭐️ 7.0/10
2. [银行保险金融消费投诉处理办法发布](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 称模型 28 小时将 Etched 内核优化至 roofline 的 97%](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI 称，其模型在此前未见过 Etched 架构、仅获得架构文档的情况下，约用 28 小时从零编写并优化 Kimi-K3 Gated MLA 推理内核，性能达到 roofline 的 97%。据 OpenAI 与 Etched 合作结果的二手转述，模型对已调优的 Kimi-K3 继续优化 30 小时，使单芯片 prefill 吞吐提高 14.2%，输出余弦相似度超过 0.999；DeepSeek-V3.1 671B 解码吞吐在并发 1、16、256 时分别提高 27%、49%、116%，Kimi KDA Decode 内核在并发 8 时提高 21.25%。这些数字目前均为 OpenAI 公布的合作结果，现有材料未提供所用模型、基准方法、复现实验或独立验证，因而尚不能视为已获外部确认的突破。

telegram · zaihuapd · 12月19日 04:18

**「推理内核与性能上限」** 模型要在新芯片上运行，通常仍需针对其架构编写并调优推理内核；OpenAI 与 Etched 的测试让模型在未曾见过的 Etched 架构上从零完成了这项工作。OpenAI 所称“28 小时达到 roofline 的 97%”是指 Kimi-K3 内核接近按芯片资源估算的性能上限，并不等同于吞吐提高 97%；相较原有已调优内核，prefill 吞吐增幅为 14.2%。

**「对推理优化的实际影响」** 如果这些结果可复现，Etched 芯片的模型部署团队可能用模型辅助生成和优化推理内核，从而缩短定制硅片的软件适配时间；OpenAI 称，模型在约 28 小时内将未见架构上的 Kimi-K3 Gated MLA 内核优化至 roofline 的 97%，并报告已调优的 Kimi-K3 单芯片 prefill 吞吐提升 14.2%，DeepSeek-V3.1 671B 解码在并发 1、16、256 下分别提升 27%、49% 和 116%。部署团队仍应在自身模型、并发和工作负载上复测，并验证输出正确性；这些数字目前主要来自 OpenAI 的报告和转述，公开材料缺少完整基准方法、模型细节及独立复现，不能直接外推到其他芯片或模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/faster-inference-with-etched/">From better models to faster inference with Etched | OpenAI</a></li>
<li><a href="https://t3chbillion.com/ai-and-automation/how-to-think-about-ai-inference-speed-with-etched/">How To Think About AI Inference Speed With Etched - T3chBillion</a></li>
<li>From better models to faster inference with Etched | OpenAI</li>
<li>OpenAI models get unfamiliar chips to 97% of peak speed in 28 hours</li>
<li>OpenAI Models Write Etched Chip Kernels: 97% Roofline in 28 Hours - i10X News</li>

</ul>
</details>

**标签**: `#AI for chip optimization`, `#inference kernels`, `#custom silicon`, `#performance benchmarking`, `#OpenAI`

---

<a id="item-tech-news-2"></a>
### [Claude API 成本的替代方案](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html) ⭐️ 7.0/10

文章主张，开发者和组织可通过改用更便宜的模型、购买月度订阅或切换供应商，避免直接承担 Anthropic Claude API 的按量费用；主要比较维度是模型能力对应的订阅成本与使用成本。文章以 Artificial Analysis 的智能评分和“每项任务成本”为依据，而非对真实生产工作负载的实测，因此这些结果是值得测试的候选方案，而非已经验证的普遍最优解。在多轮或分布外任务上，基准成本可能偏离实际支出，使用者仍需用自身任务样本验证切换后的总成本与模型表现。

hackernews · lukasschwab · 12月19日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=50971112)

**「单任务成本的比较口径」** 评估 LLM API 性价比时，不能只看每百万 token 的标价，因为不同模型完成同一任务所需的 token 数可能差异很大，更合适的指标是“单任务成本”（cost per task）。Horizon 2026 年 12 月 12 日的摘要曾援引 Artificial Analysis 称，GPT-6.3 Astra 的智能基准仅比 Claude Fable 5.2 低 1 分，而单任务成本约为后者的四分之一；不过该材料缺少评测方法与独立复核。

**「可执行的降本路径」** Anthropic API 用户可以比较“月度订阅、按量付费和切换模型或供应商”的实际总成本；一名 Hacker News 评论者称，拆分使用多个按月方案后支出更低且更可预测，但这只是个人经验。2026 年 11 月 17 日的价格表显示，Claude Fable 5.2 在 Anthropic 和 OpenRouter 上均为每百万输入 token 8 美元、输出 token 40 美元，因此经 OpenRouter 调用该模型本身不会自动省钱；用户应使用自身的多轮真实任务测试替代模型和订阅方案，并同时比较质量、迁移成本与用量限制，而非只依赖“每项任务成本”基准。

**「社区讨论」** 评论者质疑文章所用 Artificial Analysis“每项任务成本”的代表性：热门基准可能已被模型后训练覆盖，模型也可能识别出基准题，因此单轮基准分数难以代表分布外、多轮的真实任务。另有人认为模型供应商的替换性较强，并分享了用多个按月订阅替代按量 API 的个人经验；这属于个案反馈，不能证明该方式对所有工作负载都更便宜。

<details><summary>参考链接</summary>
<ul>
<li>Don’t Pay Claude API Rates</li>
<li><a href="https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence">2026-12-12 — GPT-6.3 Astra 与 Claude Fable 5.2 的性价比对比</a></li>
<li>Anthropic vs OpenRouter LLM API Pricing 2026</li>
<li>Anthropic API and Models | OpenRouter</li>

</ul>
</details>

**标签**: `#LLM API pricing`, `#AI model economics`, `#model switching`, `#cost optimization`

---

<a id="item-tech-news-3"></a>
### [MITNC-1.0 提议在 MIT 许可中排除 Claude](https://github.com/the-shop/mitnc) ⭐️ 7.0/10

the-shop 在 GitHub 上提出 MITNC-1.0，这是一项源自 MIT 的许可证草案，拟允许一般使用，但排除 Anthropic 的 Claude。围绕该方案的讨论集中于 AI 编程工具的防护限制、企业消费开源代码的方式，以及针对特定公司的伦理限制能否实际执行；现有材料仅表明它是一项提案，尚未显示已有项目采用或形成实际约束。

hackernews · grej · 12月19日 16:14 · [社区讨论](https://news.ycombinator.com/item?id=50966598)

**「MITNC-1.0 的许可背景」** MITNC-1.0 以 MIT 的宽松条款为底稿，但加入了针对 Anthropic 及其 Claude 产品的使用限制，因此它探索的是能否在标准开源许可上附加特定受益人或用途条件，而不是一种已经获得广泛采用的新开源许可证。项目的 Habr 介绍称，这一构想源于对开放软件被企业模型利用、而贡献者未参与相关商业化的顾虑，这也说明为何许可证措辞及其法律效力会成为讨论重点。

**「采用者面临许可证合规与效力风险」** MITNC-1.0 是自定义的源码可见许可证，而非 OSI 认可许可证，因此采用它的企业代码库或要求严格 OSI 合规的软件注册与分发流程，可能面临合规审查和集成阻力。其禁止 Anthropic 使用相关代码和数据集的条款能否执行尚未经司法验证，项目 README 也明确声明“不构成法律建议”；因此，维护者不能将其视为已经确立的排他或追责机制，依赖该许可证阻止 AI 系统访问的团队应核查下游工具链的许可证政策并寻求法律审查。

**「社区讨论」** 评论者 ksec 认为这种限制可能缺乏法律效力，也可能主要是立场表达，并将其类比为 Douglas Crockford 对标准 MIT 许可加入“为善而非为恶”的措辞。另有评论者主张转向 Copyleft；mickdarling 表示自己主要采用 AGPL，以便用户仍能取得代码，并通过双重许可提供商业授权选项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://habr.com/ru/articles/1122464/">mitnc — лицензия против Anthropic &amp;Co / Хабр</a></li>
<li>MITNC-1.0 license bans Anthropic from code, datasets — AICrier</li>
<li>&#x27;MIT + No Claude&#x27; License Drew 664 GitHub Stars in 6 Hours - FourWeekMBA</li>

</ul>
</details>

**标签**: `#open-source licensing`, `#AI coding assistants`, `#Anthropic Claude`, `#software law`, `#developer policy`

---

<a id="item-tech-news-4"></a>
### [1Password 停止在公司使用 Linux 设备](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

据《The Register》报道，1Password 将停止在公司环境中使用 Linux 设备，这一决定被关联到一场据称由虚假求职面试引发的安全事件。现有材料未说明具体攻击链、受影响的数据或系统、暴露规模，以及新规是否仅适用于公司管理的设备，因此不能据此认定 Linux 本身存在普遍安全缺陷。

hackernews · taubek · 12月19日 15:15 · [社区讨论](https://news.ycombinator.com/item?id=50965782)

**「远程访问与设备管控背景」** 理解这一决定的关键，是企业终端安全不仅取决于员工是否遵守“禁止从外部访问公司设备”的政策，还取决于网络与设备管理控制能否真正阻断入站连接；多名评论者因此认为，主要缺口在远程访问控制和 Linux 企业设备管理（MDM），而不是 Linux 本身必然更不安全。评论者还质疑企业凭证为何会出现在个人设备上，并指出 macOS、Windows 和 Linux 都可能通过 SSH 等方式被远程接入；现有材料未披露完整入侵链或最终根因，不能仅凭弃用 Linux 推断其他操作系统没有同类风险。

**「Linux 端点管理面临调整」** 1Password 已将 Linux 设备移出内部设备组合，并从技术上阻断此前仅靠政策禁止的企业设备入站远程连接，意味着相关员工将需要改用受支持的设备与访问流程。对于同样采用 Linux 端点的组织，1Password 的说明指出，常规 MDM 与 Linux 并不兼容，因而应单独落实端点防护，并验证外部入站连接和凭据访问限制确由配置强制执行。

**「社区争论指向控制缺口」** 评论者主要将责任归因于控制失效而非 Linux：一项评论称，入站远程连接过去虽受政策禁止，却未被技术阻断；另一项则质疑开发者为何在公司个人设备上持有公司凭据。也有人认为 Linux 的企业 MDM 支持薄弱是现实约束，但反驳者指出 macOS、SSH 和 WSL 同样面临类似风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662">1Password to ditch corporate Linux devices after bogus job ...</a></li>
<li><a href="https://cryptonews.net/news/security/33920885/">1Password retires corporate Linux devices after fake ...</a></li>
<li><a href="https://1password.com/blog/no-mdm-for-linux">Why there&#x27;s no such thing as MDM for Linux, and what to do ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#1Password`, `#Linux security`, `#device management`, `#credential security`

---

<a id="item-tech-news-5"></a>
### [Anthropic 将限制下一代 Claude 预训练研究](https://www.anthropic.com/news/expanding-safeguards-ai-research) ⭐️ 7.0/10

Anthropic 宣布，从下一代 Opus 模型开始限制针对 Claude 预训练数据、分词器、模型架构、优化器和扩展扩展规律的研究；该限制对用户可见，应用会自动回退到较早的 Claude 模型，API 开发者可选择启用。公司称，大部分强化学习和内核研究暂不受影响，但未来可能扩大限制范围，甚至波及强化学习。Anthropic 还表示，自 Claude Fable 5.2 发布以来已调整公开模型的训练，目标是使其在相关领域不大幅超过 Claude Opus 5.5；不涉及大模型的编程和机器学习工作不在此次限制范围内，内部研究模型也不受这些限制。

telegram · zaihuapd · 12月19日 02:45

**「预训练限制的背景」** 这里的“预训练”是构建大语言模型的第一阶段；Anthropic 的官方说明将此次措施界定为从下一代 Opus 模型起，阻止使用 Claude 开展预训练研究。Horizon 11 月 10 日的日报曾报道 Anthropic 发布 Claude Fable 5.2 与 Mythos 5.2；本次公告则称，自 Fable 5.2 发布以来，公司已调整公开模型的训练，目标是使其在该研究领域不大幅超过 Claude Opus 5.5。

**「研究与 API 兼容性」** 按 Anthropic 的公告，下一代 Opus 将限制 Claude 协助开展大模型预训练研究，覆盖预训练数据、分词器、模型架构、优化器和扩展；Claude 应用中触发限制的请求会自动回退到较早模型，API 开发者则可选择启用这项保护，相关研究流程需预先验证模型回退和 API 行为。目前大多数强化学习与内核研究不受影响，但 Anthropic 预计未来可能扩大限制，依赖 Claude 执行这些研究的团队应预留兼容性调整空间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/claude-fable-and-mythos-5-2">2026-11-10 — Anthropic 发布 Claude Fable 5.2 与 Mythos 5.2</a></li>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/anthropic-claude-restricts-llm-research-capabilities">Anthropic limits Claude &#x27;s LLM research capabilities over safety risks</a></li>

</ul>
</details>

**标签**: `#Claude`, `#AI safety`, `#model training`, `#research restrictions`

---

<a id="item-tech-news-6"></a>
### [复旦团队研制可吞服“面条电池”原型](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 7.0/10

复旦大学团队研制出可吞服的“B-noodle”面条电池原型：单条长 5 厘米、储能 11 毫瓦时，以胃液为电解质，目标是给起搏器等植入设备供电。其储能量约为起搏器等设备每日能耗的 18 倍，但受胃肠蠕动和消化液影响，目前只能工作 24 小时。该电池已在啮齿动物和猪身上测试且未见不良反应，但锌用量接近人体安全摄入上限、测试仅 30 天，而植入设备需使用数年至数十年，因此尚不能用于人体，仍是待验证安全性和稳定性的研究原型。

telegram · zaihuapd · 12月19日 11:44

**「技术前提」** 植入式医疗设备的电池需要维持数年至数十年的稳定供电，而可吞食电池还必须适应胃酸等消化液以及胃肠蠕动造成的机械扰动。B-noodle 的研究思路是以胃液作为电解质，利用消化道环境参与供电，但目前仍是尚未满足长期植入应用要求的实验原型。

**「尚不能替代长期植入式电源」** 这项锌-金 B-noodle 方案已发表于《Science》，但对起搏器、神经刺激器等设备开发者而言，现阶段仍不能作为可替换植入式电源的方案：受胃肠蠕动和消化液影响，供电仅约 24 小时，测试仅持续 30 天，且锌用量接近人体安全摄入上限。进入人体试验前，研究团队仍需验证长期稳定性并降低锌暴露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.163.com/dy/article/LEHP45E80511B8LM.html">复旦大学把电池做成“面条”，吃下去就能给体内医疗设备供电|电刺激|关...</a></li>
<li><a href="https://finance.sina.com.cn/tech/digi/2026-12-19/doc-inkespau4137701.shtml">复旦大学把电池做成“面条”：吃下去就能给体内医疗设备供电，成果登 Sc...</a></li>

</ul>
</details>

**标签**: `#植入式医疗设备`, `#可吞服电池`, `#能源技术`, `#生物医学工程`, `#研究原型`

---

<a id="item-tech-news-7"></a>
### [微软收紧 Windows 生产驱动认证，2027 年下半年实施](https://techcommunity.microsoft.com/blog/hardware-dev-center/driver-certification-requirements-are-changing-attestation-signing-for-testing-w/4583417) ⭐️ 7.0/10

微软宣布，自 2027 年下半年起，面向零售 Windows 设备的正式生产驱动须通过硬件实验室套件（HLK）测试并获得 Windows 硬件兼容性计划（WHCP）签名，Attestation 签名将仅保留用于测试和预发布验证。微软计划在 2028 年上半年逐步取消非即插即用（non-PnP）软件驱动的 Attestation 签名，并让新合作伙伴从 2027 年下半年开始过渡。已经签名并安装的驱动不受影响，但零售设备未来如何处理现有 Attestation 签名驱动仍未明确。

telegram · zaihuapd · 12月19日 13:16

**「驱动签名路径的变化」** 微软现有文档显示，驱动二进制文件此前可通过硬件开发中心申请 Attestation 签名，但提交账户须至少关联一张 EV 证书。此次调整后，面向零售设备的正式驱动需改走“HLK 测试加 WHCP 签名”路径，Attestation 签名仅保留用于测试和预发布验证；非即插即用软件驱动则另有过渡期。

**「量产驱动厂商需完成认证切换」** 按微软公布的过渡安排，独立硬件供应商（IHV）、PnP 驱动发布者以及向 OEM、ISV 供应量产驱动的厂商，需从 2027 年下半年起确保随零售 Windows 设备出货的驱动通过 HLK 测试并取得 WHCP 签名；相关厂商应在此前完成测试、签名及供应链准备。微软还计划在 2028 年上半年逐步弃用非即插即用（non-PnP）软件驱动的 Attestation 签名，但已签名并安装的现有驱动不受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/code-signing-reqs">Driver Code Signing Requirements - Windows... | Microsoft Learn</a></li>
<li><a href="https://joho-todai.com/en/microsoft-whcp-signature-required-2027-attestation/">Microsoft to Require WHCP Signing for Production Drivers in ...</a></li>
<li><a href="https://www.elevenforum.com/t/driver-certification-requirements-are-changing-attestation-signing-for-testing-whcp-for-production.51702/">Driver Certification Requirements Are Changing: Attestation ...</a></li>

</ul>
</details>

**标签**: `#Windows drivers`, `#WHCP`, `#HLK`, `#hardware certification`, `#Microsoft`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [英伟达董事会称无明显接任人选，黄仁勋复职](https://yro.slashdot.org/story/26/12/19/018254/nvidias-board-tells-congress-it-had-to-bring-jensen-huang-back) ⭐️ 7.0/10

英伟达董事会在致美国参议员布克的信中称，首席执行官黄仁勋于 11 月 11 日辞职后，因没有明显接任人选且董事会担忧其离开后的公司前景，于 11 月 22 日决定让其复职。信中称，美国副总统万斯的国家安全顾问西姆斯答复称复职不构成国家安全风险，董事会当天作出决定。

telegram · zaihuapd · 12月19日 05:34

**「背景」** 黄仁勋于 2026 年 11 月辞去英伟达总裁、首席执行官和董事职务，11 天后复职；据董事会致国会的信，辞职后其与美国政府就国家安全风险进行了沟通。

**「对股东与国会的直接影响」** 对英伟达股东而言，董事会确认黄仁勋复职这一消息本身带来直接的市场影响：纽约时报中文网报道，宣布复职后英伟达股价单日收涨逾 31%；但同一决定也遭美国两党议员一致质疑，使公司治理与国家安全审查问题继续留在国会视野内。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261125A0B43D00">黄仁勋辞职11天后复职特朗普力挺、硅谷声援，英伟达为何改口？</a></li>
<li><a href="https://cn.nytimes.com/business/20261124/nvidia-jensen-huang/">黄仁勋复职重掌英伟达，美股大涨但两党批评声不断 - 纽约时报中文网</a></li>

</ul>
</details>

**标签**: `#英伟达`, `#高管变动`, `#公司治理`, `#美国政府`, `#半导体`

---

<a id="item-finance-news-2"></a>
### [银行保险金融消费投诉处理办法发布](https://weibo.com/1642634100/RwGmKiR1G) ⭐️ 7.0/10

国家金融监督管理总局发布《银行保险机构金融消费投诉处理管理办法》，要求事实清楚、争议简单的投诉在 10 个工作日内解决，情况复杂的可延长至 30 天。

telegram · zaihuapd · 12月19日 10:20

**「背景」** 该办法是对自 2020 年 3 月 1 日起施行的原投诉处理办法的修订，新版于 2026 年 12 月 18 日发布，并将于 2027 年 4 月 1 日起施行。

**「直接影响」** 对因银行保险产品或服务发生纠纷的消费者而言，10 个工作日办结、复杂案件最长 30 天及不满意后逐级核查，提供了更明确的维权路径；银行保险机构也需承担更具体的投诉处理和核查义务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nfra.gov.cn/cn/view/pages/rulesDetail.html?docId=886173">国家金融监督管理总局</a></li>
<li><a href="https://app.xinhuanet.com/news/article.html?articleId=202612185947b755314e4cfaaf3061fbf7954d0f">国家金融监督管理总局修订发布《银行保险机构金融消费投诉处理管理办...</a></li>
<li><a href="https://bank.eastmoney.com/a/202612183959189932.html">金融监管总局修订发布《银行保险机构金融消费投诉处理管理办法》 _ 东...</a></li>
<li><a href="https://h5.ifeng.com/c/vivoArticle/v002WXVspvBsgpIjcnxEhwtI2OZA9pvpsRYPqOeONuh2wzk__?isNews=1&amp;showComments=0">监 管 酝酿 金 融 消 费 投 诉 新规：封堵恶意骗 保 ，完善多元化 解 机 制</a></li>

</ul>
</details>

**标签**: `#中国金融监管总局`, `#消费者保护`, `#银行与保险机构`, `#监管政策`, `#投诉处理`

---