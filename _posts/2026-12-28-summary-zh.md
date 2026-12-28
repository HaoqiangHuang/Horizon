---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 29 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [SK 海力士提前量产 HBM4E，先行 32GB 八层版](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 称 AI 证明 BSD 猜想更强形式](#item-tech-news-2) ⭐️ 8.0/10
3. [特朗普不签也不否决，芯片出口管制法 2027 年生效](#item-tech-news-3) ⭐️ 8.0/10
4. [JSON Huang：面向 GPU 的 JSON 解析算法](#item-tech-news-4) ⭐️ 7.0/10
5. [Asahi Linux 7.4 进展报告解析苹果硬件](#item-tech-news-5) ⭐️ 7.0/10
6. [英伟达 AI 芯片 EUV 产能份额估算升至 6%–9%](#item-tech-news-6) ⭐️ 7.0/10
7. [AI 相关债务保险成本创纪录](#item-tech-news-7) ⭐️ 7.0/10
8. [代理式工程：开源社区的阵痛与参与](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [中国前 11 个月工业企业利润增长 14.8%](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SK 海力士提前量产 HBM4E，先行 32GB 八层版](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

据 SK 海力士 12 月 27 日公告及彭博相关报道，公司已提前启动下一代 AI 用 DRAM“HBM4E”的量产，首批为八层 32GB 版本，由 8 颗 32Gb DRAM 裸片垂直堆叠。该版本采用第六代 10 纳米级 DRAM 工艺、12 纳米基底芯片和 Advanced MR-MUF 封装；SK 海力士称其每引脚速度超过 16Gbps，能效较上一代 HBM4 提升逾 20%。12 层 48GB 版本已于 6 月开始送样。上述量产进展与性能指标目前主要来自公司公告及媒体转述，仍需原始公告和独立报道核实。

telegram · zaihuapd · 12月27日 06:06

**「技术背景」** 这里的“8 层 32 GB”指将 8 颗 32 Gb（约 4 GB）DRAM 裸片垂直堆叠后形成 32 GB 容量；HBM4E 是 SK 海力士继 HBM4 后的高带宽内存版本，采用 12 nm 基础裸片和 Advanced MR-MUF 封装。12 层 48 GB 版本已于 6 月送样，因此此次先行量产的是 8 层 32 GB 型号，两者对应不同的堆叠高度与容量配置。

**「HBM4E 量产提前进入供应链」** 对 AI 加速器与服务器供应链而言，HBM4E 的供应时间提前：SK 海力士已启动 8 层、32 GB 版本量产，外部报道确认其引脚速率超过 16 Gbps。SK 海力士称，相较 HBM4，该产品能效提升逾 20%，采用它的系统有望降低内存功耗；但 12 层、48 GB 版本仍处于送样阶段，暂不能视为已全面量产。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.skhynix.com/en/mass-production-hbm4e/">SK hynix Completes Development and Begins Mass Production of...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry">SK Hynix Starts Mass Output of HBM 4 E Early Amid... - Bloomberg</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/sk-hynix-completes-development-begins-233100318.html">SK hynix Completes Development and Begins Mass Production of...</a></li>
<li><a href="https://shiftdelete.net/en/sk-hynix-hbm4e-mass-production-8-high-32gb">SK hynix starts HBM 4 E mass production with 8 -High 32 GB AI memory</a></li>
<li><a href="https://wccftech.com/sk-hynix-hbm4e-memory-enters-mass-production-8-hi-16-gbps/">SK hynix &#x27;s HBM 4 E Memory Enters Mass Production Early With 8 -Hi...</a></li>

</ul>
</details>

**标签**: `#HBM4E`, `#SK海力士`, `#AI内存`, `#高带宽DRAM`, `#半导体封装`

---

<a id="item-tech-news-2"></a>
### [OpenAI 称 AI 证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI 称，其内部 AI 已在 GitHub 发布对伯奇和斯温纳顿-戴尔（BSD）猜想更强形式的证明，并提出两套新的数学理论，其中一套包含 4 篇配套长文。OpenAI 表示，这次结果距离 12 月 19 日公布较弱形式的证明仅 6 天；伦敦数学教授 Abhishek Saha 认为，该过程呈现出类似递归自我改进的迹象。两份证明目前仍需独立审查和验证，因此应视为 OpenAI 宣布的研究成果主张，而非已经确立的数学证明。

telegram · zaihuapd · 12月27日 13:53

**「BSD 证明主张的前置进展」** BSD 猜想中的“秩等式”断言，任意定义在有理数 Q 上的椭圆曲线 E，其 E\(Q\) 的秩等于 L\(E,s\) 在 s=1 处的零点阶数。Horizon 12 月 21 日的日报转述 12 月 19 日发布的论文及 GitHub 材料称，OpenAI 当时已提出这一较弱形式及若干相关结论，并称部分内容已用 Lean 形式化验证，但尚无独立复核。12 月 27 日来源所说的“更强形式”是在这组前置成果之后、间隔六天提出的新主张，两份证明目前均仍待独立审查。

**「验证前不宜视为定论」** 在独立审查完成前，研究者不宜把 BSD 猜想的更强形式视为已经解决；数学家和自动定理证明开发者应重点核查 GitHub 上的证明、配套论文及完整推导链条，以判断其是否构成有效证明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture">2026-12-21 — OpenAI 宣称证明 BSD 秩猜想并用 Lean 验证</a></li>

</ul>
</details>

**标签**: `#AI辅助数学`, `#自动定理证明`, `#BSD猜想`, `#OpenAI`, `#递归自我改进`

---

<a id="item-tech-news-3"></a>
### [特朗普不签也不否决，芯片出口管制法 2027 年生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

据 Telegram 转述的 AP 报道，美国总统特朗普拒绝签署《2026 年出口管制现代化法案》，认为该法案没有必要且损害美中关系和美国国家安全，但同时表示不会行使否决权，因此法案据称将于 2027 年 1 月 1 日成为法律。报道所述草案将把部分 AI 芯片性能门槛写入联邦法，明确禁止英伟达 Blackwell 级芯片对华出口，并要求商务部在 60 天内为境外云端远程访问受控 AI 芯片建立许可制度；代工厂对华及澳门出货还受其美国境内交付量 50%上限约束。法案还拟要求盟友在 150 天内、最多延长 90 天内对齐管制，将已售半导体设备的维修服务纳入许可，并把未经授权的模型提取行为纳入国家安全执法范围。现有材料未提供法案编号、正式发布日期或完整文本，因此上述生效时间、性能门槛及豁免范围仍需以正式法案和最终规则核验。

telegram · zaihuapd · 12月28日 01:01

**「此前依赖行政规则的远程算力管制」** 此前美国对华 AI 芯片限制主要依赖商务部行政规则，境外数据中心的远程算力访问是其中一个待补监管缺口。Horizon 11 月 13 日日报援引《The Information》称，商务部当时正敲定限制中国 AI 企业通过境外数据中心远程使用先进芯片的规则，拟覆盖包括马来西亚、新加坡和泰国在内的七国，但文本、适用范围和时间表尚未公布；此次报道所述法案则将远程访问纳入法定许可框架，并要求商务部在 60 天内制定最终规则。

**「芯片与云算力合规需前置」** 特朗普排除否决后，未签署的法案仍将于 2027 年 1 月 1 日生效；工具结果亦显示国会已于 2026 年 12 月 21 日通过该法案。对按报道门槛向中国提供“Blackwell 级”AI 芯片、境外云算力、晶圆代工或设备维修的企业，相关限制将从可调整的行政措施转为法定约束：同型号受控芯片对华及澳门的累计出货量不得超过美国境内交付量的 50%，放宽规则则需经国会修法。企业应立即盘点直接交付、第三国转运、云端访问和维修合同，并为远程算力许可的 60 天规则制定期预留准备；由于现有转述未附法案编号且存在年份表述冲突，签订长期合同或提交许可证前仍应以最终法案文本和商务部规则为准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theinformation.com/articles/commerce-department-finalizing-long-awaited-ai-remote-access-rule">2026-11-13 — 美商务部据报拟封堵中国 AI 远程用芯</a></li>
<li><a href="https://gsmglobalnews.com/article/d20261222-gap0727-mofcomchip1.html">Follow-Up: China&#x27;s Commerce Ministry Slams the U.S. Export Control ...</a></li>
<li><a href="https://www.zerohedge.com/markets/shocks-and-chaos-beijing-vows-hit-back-trumps-chip-bill-here-are-4-ways-it-could-and-how-it">&quot;Shocks And Chaos&quot;: Beijing Vows To Hit Back At Trump&#x27;s Chip Bill...</a></li>

</ul>
</details>

**标签**: `#AI芯片出口管制`, `#英伟达Blackwell`, `#半导体设备`, `#远程算力`, `#美国科技政策`

---

<a id="item-tech-news-4"></a>
### [JSON Huang：面向 GPU 的 JSON 解析算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

《JSON Huang》介绍了一种在 GPU 上并行解析 JSON 的算法，并通过作者的 \`pleasant\` 开源实现展示吞吐量和能耗优化思路。针对 simdjson 的正式基准尚未公布：作者称正在本地尝试同时超过其原始吞吐量与能源效率，因此目前不能把相关性能表述视为已复现的结论。现有讨论认为，该方案更适合可批处理的大文档，但小文档的 GPU 固定开销，以及数据传入和结果取回的传输成本，仍需通过端到端测量加以量化。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「GPU JSON 解析的技术背景」** 在 GPU 上解析 JSON，核心难点是如何把串行字符扫描与结构状态转换转化为适合并行执行的计算；JSON Huang 试图以 GPU 算法处理这一过程，而非仅调用现成的 CPU 解析器。作者表示，相关文章主要用于分享底层算法并展示 \`pleasant\`，而与 simdjson 的吞吐量和能效对比仍在本地优化阶段，现有材料尚不足以确认相对性能。

**「采用前需做端到端基准测试」** 对处理大批量或流式 JSON 的团队，JSON Huang 提供了一个值得评估的 GPU 解析方案，但现有证据不足以说明它能普遍取代 CPU 解析器：simdjson 已用 SIMD CPU 指令实现高吞吐 JSON 解析，而 metal-json 0.1.0 的文档也宣称其 GPU 解析在“大输入”上快于 simdjson。实际选型应使用代表性负载比较端到端吞吐与能耗，并把主机与 GPU 之间的数据传输计入；社区评论者 resarytrew 认为，小文档很可能被额外开销抵消，更适合大文件、批量处理或结果可留在 GPU 上的场景，这一判断仍需完整基准测试验证。

**「社区讨论」** 评论者质疑该方案是否重复了 cuJSON；作者则表示，与 simdjson 的吞吐量和能耗对比仍在本地优化中，尚无可核验的正式结果。resarytrew 认为，小文档很可能被 GPU 固定开销抵消，更应测试大文件或批处理，并确认结果留在 GPU 上时的收益；若不计入数据传输成本，就无法判断其相对 CPU 方案的实际价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51075712">JSON Huang : an algorithm for parsing JSON on GPUs | Hacker News</a></li>
<li><a href="https://github.com/simdjson/simdjson">GitHub - simdjson / simdjson : Parsing gigabytes of JSON per second...</a></li>
<li><a href="https://docs.rs/crate/metal-json/latest">metal- json 0.1.0 - Docs.rs</a></li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#performance optimization`, `#SIMD`, `#systems programming`

---

<a id="item-tech-news-5"></a>
### [Asahi Linux 7.4 进展报告解析苹果硬件](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux 发布 Progress Linux 7.4 进展报告，继续记录在 Apple Silicon 上运行 Linux 所需的硬件逆向与适配工作。报告涉及 Taptic Engine 触控输入原理以及音频采样率行为等细节，但现有证据表明这仍是研发进展，而非已经交付的完整硬件支持。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「触控板触觉硬件原理」** 理解报告中的触控板逆向工作，关键在于 Apple 触控板集成了 Taptic Engine：这是苹果最早为 iPhone 开发的精密触觉反馈装置，通过电磁感应驱动微型弹簧负载，以取代传统振动马达。因而，相关逆向工程不仅要处理触控输入，还要研究如何精确控制振动及其在面板表面形成的波。

**「为输入与音频适配提供逆向依据」** 对 Apple Silicon Linux 开发者而言，报告梳理的 Taptic Engine 输入机制和音频采样率差异可直接用于改进触控板交互及音频兼容性。不过，现有材料不足以证明 Touch ID 已获支持，也不足以将该版本视为对相关 Mac 型号的全面可用版本。

**「社区认可技术细节，但更关心完整可用性」** 多位评论者特别称赞项目对 Taptic Engine 与音频采样率问题的深入逆向；一名使用 M1 Pro 和 NixOS 的用户表示更偏好 Asahi Linux，但会等到 Touch ID 得到支持后再安装。评论中关于其他 Linux-on-ARM 项目孰优孰劣的提问属于个人观察和疑问，并非已验证的产品比较结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report: Linux 7.4 - Asahi Linux</a></li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux on ARM`, `#reverse engineering`, `#open-source hardware support`

---

<a id="item-tech-news-6"></a>
### [英伟达 AI 芯片 EUV 产能份额估算升至 6%–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 估算，英伟达 AI 芯片如今消耗全球 EUV（极紫外光刻）制造产能的 6%–9%，而 2023 年约为 1%。该数字来自 Epoch AI 的估算，并非英伟达或设备厂商披露的官方统计，因此不能视为已经独立核实的产能份额。若估算成立，芯片制造商与云服务商将更直接地受到先进光刻产能分配约束，AI 加速器扩产也会面临更高的资源竞争压力。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「EUV 产能占比的含义」** EUV（极紫外）光刻是这项分析用来衡量供给压力的分母：它估算的是英伟达 AI 芯片生产占全球 EUV 光刻产能的比例，而非英伟达在 AI 芯片市场中的市占率。Epoch AI 的区间估算为 2026 年的 5.8%–8.9%，而 2023 年为 0.6%–1.2%；文章据此强调，随着占用比例扩大，AI 芯片产量将越来越受全球 EUV 产能增长速度约束。

**「对 AI 基础设施采购的影响」** 对云服务商和数据中心运营方而言，EUV 应成为英伟达 AI 加速器扩容计划中的关键上游依赖：据该项分析估算，相关芯片已占用全球 EUV 产能的约 6%–9%，而 HBM、DDR5 投资以及 2nm 及以下节点增加的 EUV 层数也在推高产能需求。采购方不应只按 GPU 订单量承诺算力上线时间，还应把先进节点产能、HBM 配套和 ASML 的 EUV 生产率纳入供应链检查；ASML 虽已于 2025 年 4 月演示 1,000 瓦 EUV 光源、探索更高生产率，但这并不能消除上游供应集中的风险。

**「供应链集中度引发担忧」** 多位评论者把这种产能集中视为供应链脆弱点，认为高度依赖一家荷兰光刻设备企业会形成可能被单点中断的瓶颈。另有评论声称 HBM 已占约一半 EUV 产能，并担忧面向 AI 的高资本密集型硬件会削弱初创公司依靠通用硬件进行创新的能力；这些比例和判断属于评论观点，并非已核实事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://epoch.ai/data-insights/nvidia-euv-capacity-share">Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% ...</a></li>
<li><a href="https://daily.dev/posts/nvidia-s-ai-chips-use-6-9-of-world-euv-capacity-up-from-1-in-2023-7iuu6yqh0">Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% ...</a></li>
<li><a href="https://www.emergenresearch.com/industry-report/extreme-ultraviolet-lithography-market">Extreme Ultraviolet Lithography Market Size, Share &amp; Trends</a></li>
<li><a href="https://ourbrand.asml.com/m/8ab959d4926657b/original/asml-2025-annual-report-strategic-report-section.pdf">ASML 2025 Annual Report … Strategic report section</a></li>

</ul>
</details>

**标签**: `#AI accelerators`, `#EUV lithography`, `#semiconductor supply chains`, `#AI infrastructure`

---

<a id="item-tech-news-7"></a>
### [AI 相关债务保险成本创纪录](https://www.ft.com/content/919bc3ef-13a5-41d0-8871-afe4666240de) ⭐️ 7.0/10

《金融时报》于 2026 年 12 月 27 日报道，AI 相关债务的保险成本已升至有记录以来的最高水平。现有摘要没有披露具体涨幅、统计周期、适用工具或样本范围，因此无法确认这一纪录代表单笔交易、某一类 AI 债务还是更广泛的市场指标。报道提出的核心问题是市场将如何为 AI 与网络风险定价；相关贷款方、债权投资者和借款人面临的潜在影响是风险对冲及融资成本增加，但目前没有数据可量化成本传导。

hackernews · cs702 · 12月27日 19:28 · [社区讨论](https://news.ycombinator.com/item?id=51077249)

**「背景：CDS 与 AI 债务融资」** 这里的“债务保险”更准确地说是信用违约互换（CDS）：投资者支付保费，以在借款人违约时获得补偿，因此保费上涨反映的是市场要求更高的违约风险对价，而不是 AI 系统或网络事件保险费率上升。背景是，AI 基础设施投资推动科技企业大规模举债；据 StockAnalysis 转述《金融时报》，12 月为 1000 万美元 Oracle 债务投保的年成本首次超过 42 万美元，即承保金额的 4.2% 以上，随后略有回落。

**「融资方需提高 AI 债务风险定价」** 对持有或承做大型科技公司及 AI 数据中心相关债务的贷款方和投资者，信用保护成本飙升将抬高对冲违约风险的费用，并促使其采用更高的融资风险溢价。Swiss Re 还指出，数据中心扩张和技术复杂性已使保险业更难满足融资所需的承保额度，因此借款方可能面临更高保费、承保条件收紧或保障额度受限，但现有材料尚未量化这些变化。

**「社区将其与金融危机类比」** 一名评论者援引图表，将该指标与金融危机时期银行 CDS 略高于 400 个基点的峰值比较；另一名用户则称其个人超额责任险（umbrella policy）新增条款排除了“网络事件”损失。这两项分别是未经核验的历史类比和个人承保经历，不能证明 AI 债务保险成本已与全球金融危机可比；另有评论将上涨解读为市场参与者正在押注或对冲 AI 风险，并提到“CoreWeave 1400”，但因缺少单位和统计口径，只能视为情绪性旁证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ft.com/content/919bc3ef-13a5-41d0-8871-afe4666240de?syn-25a6b1a6=1">AI debt insurance cost surges to record level - Financial Times</a></li>
<li><a href="https://stockanalysis.com/news/ai-default-insurance-records-oracle-softbank/">Cost to insure Oracle and SpaceX debt hits records, SoftBank ...</a></li>
<li><a href="https://tradersunion.com/news/companies/show/4876718-ai-debt-insurance-costs-hit-records/">Cost of insuring AI debt hits records as borrowing rises</a></li>
<li><a href="https://www.swissre.com/institute/research/sigma-research/sigma-insights-07-2026-insuring-ai-data-centre-risks.html">sigma insights 07/2026: Insuring AI: data centre value ...</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/articles/ai-credit-default-insurance-costs-140727215.html?fr=sycsrp_catchall">AI Credit Default Insurance Costs Surge as Investors Assess ...</a></li>
<li><a href="https://www.cnbc.com/2026/04/06/ai-data-centers-financing-insurance-deals-gpu-debt.html">AI data center boom ‘stress tests’ insurers as private ...</a></li>

</ul>
</details>

**标签**: `#artificial-intelligence`, `#insurance`, `#debt`, `#risk-pricing`

---

<a id="item-tech-news-8"></a>
### [代理式工程：开源社区的阵痛与参与](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 7.0/10

Armin Ronacher 在年终回顾中警告，代理式工程和大语言模型即将对 Python、Rust 和 JavaScript 等软件社区造成痛苦影响，但部分变化也延续了自由软件所追求的开放共享理念。 他指出，模型训练使用了开放信息，而领先公司却在收紧相关能力，因此开源与自由软件社区既面临生存威胁，也需要重新审视自身的价值与行动。 Ronacher 尤其呼吁那些选择退出这场讨论的同行参与进来；Simon Willison 表示认同这一诉求，因为社区现在最需要的正是这些人的声音与经验。

rss · Simon Willison · 12月27日 11:54

**「从模型见顶判断到社区转型」** Ronacher 在同篇年末回顾中说，自己 1 月时曾确信模型能力已经见顶、软件开发的大部分变化也已发生，但年末他承认这一判断“非常错误”。他的讨论因此并非把代理式工程视为现有开发工具的简单延伸，而是预期大语言模型重塑软件劳动分工；其背景还包括开源与自由软件社区过去争取自由获取和宽松许可的成果，如今却面临模型利用开放信息训练、领先企业反而收紧访问的矛盾。

**「开源社区需参与代理式工程治理」** Armin Ronacher 判断，编码代理与大模型对开放信息的利用以及企业随后收紧访问，可能对 Python、Rust 和 JavaScript 社区造成冲击，并重新配置开发者劳动。维护者和贡献者即使选择不采用这项技术，也需要参与相关伦理与社区讨论，否则可能无法影响即将形成的规则和方向。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/">Endings and Beginnings | Armin Ronacher &#x27;s Thoughts and Writings</a></li>
<li><a href="https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/">Endings and Beginnings | Armin Ronacher &#x27;s Thoughts and Writings</a></li>

</ul>
</details>

**标签**: `#agentic engineering`, `#AI-assisted development`, `#open source software`, `#software communities`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 个月工业企业利润增长 14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局 12 月 27 日公布，2026 年前 11 个月中国工业企业利润同比增长 14.8%，利润总额达 7.45 万亿元；其中电子设备制造商利润同比增长 103.1%，11 月单月工业企业利润同比增长 4.9%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 国家统计局称，人工智能相关设备需求带动了利润增长；同期规模以上工业企业每百元营业收入成本同比下降 0.36 元，营业收入利润率提高 0.41 个百分点至 5.68%。

**「产业影响」** 人工智能相关需求持续释放，算力芯片、智能终端、自动化制造和基础材料等环节因此受益，并带动电子行业利润保持高速增长。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stats.gov.cn/zwfwck/sjfb/202612/t20261227_1966159.html">国家统计局工业司首席统计师于卫宁解读2026年1—11月份工业企业利润数...</a></li>
<li><a href="https://www.stats.gov.cn/sj/zxfbhjd/202612/t20261227_1966159.html">国家统计局工业司首席统计师于卫宁解读2026年1—11月份工业企业利润数...</a></li>

</ul>
</details>

**标签**: `#中国工业利润`, `#国家统计局`, `#电子设备行业`, `#宏观经济数据`

---