---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24
lang: zh
---

> 从 31 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [Moonshot 发布 Kimi K3.2 Flash](#item-tech-news-1) ⭐️ 8.0/10
2. [Rust SIMD 在特定基准中挑战 CUDA](#item-tech-news-2) ⭐️ 7.0/10
3. [Shellvetica：将字体变成响应式 Shell](#item-tech-news-3) ⭐️ 7.0/10
4. [Claude Code 称 Anthropic 近全部代码由其编写](#item-tech-news-4) ⭐️ 7.0/10
5. [美国芯片管制收紧，S.6088 尚待签署](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic 放宽 Claude 5.6 JSON 模式保证，失败响应仍计费](#item-tech-news-6) ⭐️ 7.0/10
7. [ElNino 越狱支持 PS5 14.23 固件](#item-tech-news-7) ⭐️ 7.0/10
8. [苹果修复 iOS/macOS 证书验证漏洞](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [美方宣布中美贸易休战延长六个月](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Moonshot 发布 Kimi K3.2 Flash](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart) ⭐️ 8.0/10

Moonshot 已为 Kimi K3.2 Flash 上线快速入门文档，面向准备在 Kimi 平台使用该新模型的开发者。现有条目未披露参数量、MoE 架构、激活参数、上下文长度、定价、API 兼容性或实测性能，因此无法据此判断其相对 Kimi 3.1 Pro 的能力提升。据评论者所述，发布材料还提到浏览器使用能力和“范围越界”限制，但具体工具、适用条件与表现尚未得到可核实说明。

hackernews · ma2kx · 12月23日 06:27 · [社区讨论](https://news.ycombinator.com/item?id=51019176)

**「前代 Kimi K3.1 Pro 背景」** Horizon 11 月 5 日的日报曾报道，月之暗面开放了 Kimi K3.1 Pro 权重；官方称其为原生多模态智能体模型，总参数量为 2.8T、激活参数量为 104B、上下文长度约 100 万 token，并提供兼容 OpenAI 和 Anthropic 接口的 API，这些数据可作为比较后续 K3.2 Flash 架构变化的参照。10 月 24 日的日报还记录，K3.1 Pro 是 K3.1 系列首款模型，已接入 Kimi、Work、Code 和 API，重点强化长流程编程与复杂智能体任务。

**「对代理式与多模态工作流的影响」** 对于需要处理超长文档、图像和视频并执行代理式编码的开发者，Kimi K3.2 Flash 可进入候选模型测试范围：官方称其支持 100 万 token 上下文和原生图像、视频输入，Artificial Analysis 则测得其 AA-Briefcase Elo 为 1,747；在其评测中，Kimi K3.2 Flash 的 FrontierPhysics 得分较 Kimi K3.1 Pro 翻倍至 10%，FrontierCode-AA 2.0 上升 5 个百分点至 30%。团队在替换现有模型前，仍应使用自身的长上下文、代理任务和成本数据做回归测试，因为这些公开评测不能证明其在具体工作流中全面更优。

**「社区讨论」** 评论者以一则基准轨迹为亮点，称 Kimi 3.1 Pro 逆向分析了简单 C 程序，并在不重启的情况下现场修补闭源键值服务器；他们也承认模型可能事先掌握源码，因此该案例不能替代独立验证。其他人则追问 K3.2 Flash 是否采用 MoE、激活参数量及 engram 等架构设计，并质疑浏览器使用工具是什么，以及“范围越界”限制会如何影响实际使用，但帖内没有给出确定答案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">2026-11-05 — Kimi K3.1 Pro 开放权重发布</a></li>
<li><a href="https://www.kimi.ai/blog/kimi-k3-1-pro">2026-10-24 — Kimi K3.1 Pro 发布，完整权重待 11 月 4 日前公开</a></li>
<li><a href="https://artificialanalysis.ai/articles/kimi-k3-2-flash">Kimi K3.2 Flash scores 43 on the Artificial Analysis ...</a></li>
<li><a href="https://www.kimi.ai/blog/kimi-k3-2-flash">Kimi K3.2 Flash Tech Blog: Cost-Efficient and Fast AI</a></li>

</ul>
</details>

**标签**: `#LLM Release`, `#Moonshot AI`, `#Agentic AI`, `#Model Architecture`, `#AI Hardware`

---

<a id="item-tech-news-2"></a>
### [Rust SIMD 在特定基准中挑战 CUDA](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 7.0/10

VectorWare 的文章以一项基准比较普通 Rust 与 CPU 风格 SIMD 实现和经过优化的 CUDA 实现，并声称前者在这组测试中更快。这一结果是特定工作负载和实现条件下的作者主张，不能外推为 Rust 普遍优于 CUDA；现有材料也未提供文章正文中的硬件配置、基线参数或完整复现步骤。

hackernews · solaarphunk · 12月23日 16:29 · [社区讨论](https://news.ycombinator.com/item?id=51025260)

**「理解“普通 Rust”比较的前提」** 这里的“普通 Rust”并非指一般 Rust 代码天然快于 CUDA，而是指由 VectorWare 的 GPU 原生 Rust 运行时承载、按 CPU 的数据并行与 SIMD 思路编写的 Rust；社区评论将其核心概括为把 GPU warp 当成类似 CPU 的向量单元，而非逐线程暴露 SIMT lane。该比较针对 Smith–Waterman 序列搜索，以手工调优的 CUDASW++ 4.0 为 CUDA 基线，并用开源 Rust 库 hyalite 在五种 NVIDIA GPU 上测试，因此衡量的是特定工作负载、硬件和基线实现，而非两种语言的一般性高低。

**「影响」** 开发者不应据此直接认定 Rust 普遍快于 CUDA，而应把充分优化的 CUDA 和 C++ SIMD 方案纳入同场基准测试。一名评论者称其 CUDA 优化使 CUDASW++ 性能提升约 30%，达到并超过文中 Rust 实现；另一名评论者则报告 C++26 \`std::simd\` 版本耗时 5.0–5.2 秒，略快于 Rust 的 5.2–5.8 秒且校验和一致。这些是有限的社区复现而非普遍结论，但生产选型还需考虑兼容性：评论者指出 Rust 版本依赖仅限 nightly 的 \`portable\_simd\`，而 C++26 \`std::simd\` 已是标准接口。

**「社区讨论」** 社区对结果的可复现性提出了不同实测：shihab 称其用 Fable 5.2 优化 CUDASW++ CUDA 基线约两至三小时后性能提升 30%，达到并超过 Rust 的优势；npalli 将代码移植到 C++26 std::simd 后得到相同校验和 66468411924，C++ 耗时约 5.0–5.2 秒、Rust 约 5.2–5.8 秒。npalli 还指出 Rust 版本依赖目前仅限 nightly 的 \#\!\[feature\(portable\_simd\)\]，而 C++26 std::simd 已标准化；JonChesterfield 则认为，将 GPU warp 视为类似 CPU 向量单元是理解该结果的关键，这些均是评论者的观点和实验，并非文章的独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/">Beating optimized CUDA by 18% with ordinary Rust - VectorWare</a></li>
<li><a href="https://news.lavx.hu/article/vectorware-beats-hand-tuned-cuda-smith-waterman-by-18-with-ordinary-rust">VectorWare beats hand-tuned CUDA Smith-Waterman by 18% with ...</a></li>
<li><a href="https://ogamei.com/vectorware-rust-beats-cuda/">VectorWare says ordinary Rust code beat hand-tuned CUDA on ...</a></li>

</ul>
</details>

**标签**: `#Rust`, `#CUDA`, `#SIMD`, `#performance optimization`

---

<a id="item-tech-news-3"></a>
### [Shellvetica：将字体变成响应式 Shell](https://eieio.games/shellvetica/) ⭐️ 7.0/10

Shellvetica 将字体变成一个交互式、类似 Shell 的环境：命令结果和显示出的文件系统状态会随着前面的命令被编辑而实时更新。项目提供可在浏览器中操作的交互演示，并据报道支持 Python；评论者称其实现没有使用 HarfBuzz 或 WebAssembly，但这一技术细节尚未得到独立验证。它目前更像一种新颖的字体与交互原型，实际用途和更广泛影响仍不明确。

hackernews · samwho · 12月23日 17:13 · [社区讨论](https://news.ycombinator.com/item?id=51025885)

**「字体内置 Shell 交互」** 理解 Shellvetica 的关键，是把它视为安装到系统并在文本编辑器中选用的交互式字体，而非仅用于排版的静态字形；官方页面说明其字形来自 Wei Huang 的 Fragment Mono。其 \`man shellvetica\` 文档列出了重定向、退出码、通配符、变量、命令替换、算术表达式和 brace expansion 等 Shell 语法，说明该项目试图在字体交互中提供有限的 Shell 语义。

**「浏览器演示的输入限制」** 评论者 pimlottc 报告，Shellvetica 的浏览器演示不会让用普通换行分隔的命令按常规 shell 方式共享文件状态；其示例需要把命令写成同一行并用分号连接，例如 \`$ echo hi &gt; art/example.txt; cd art; cat example.txt\`。因此，用户可以回溯修改命令并让此前输出即时更新，但测试文件操作时应使用单行命令，不能将其视为兼容标准多行 shell 语义的执行环境。

**「社区讨论」** 评论者 xg15 展示了一个具体例子：执行 \`echo foo &gt; bla.txt\` 和 \`cat bla.txt\` 后，修改前面的 \`foo\`，\`cat\` 的输出会立即变化；修改目标文件名，\`ls\` 的输出也会同步更新。ilaksh 认为“不使用 HarfBuzz 和 WebAssembly”很令人印象深刻，pimlottc 则报告浏览器演示中普通换行会让文件操作看似失败，但使用单行命令可以正常工作；datagreed 仍追问字体如何承载这类脚本逻辑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51025885">Shellvetica | Hacker News</a></li>
<li><a href="https://eieio.games/shellvetica/">The Shellvetica Font Operating System</a></li>

</ul>
</details>

**标签**: `#font engineering`, `#shell`, `#reactive programming`, `#browser-based tools`, `#Python`

---

<a id="item-tech-news-4"></a>
### [Claude Code 称 Anthropic 近全部代码由其编写](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 7.0/10

Claude Code 负责人 Boris Cherny 称，Claude 在 2025 年 2 月发布时仅生成了 Anthropic 合并代码中的低个位数比例，15 个月后升至 80% 以上，目前接近 100%；他还表示自己已一年多没有手写代码。他同时称，Claude Code 团队的首版路线图周期约为 4—6 个月，随后缩短至 2—3 个月和 1 个月，最终放弃长期路线图，转而通过快速迭代流程决定下一步开发内容。这些比例和流程变化均来自 Cherny 的第一人称披露，摘录未提供统计方法或独立佐证。

rss · Simon Willison · 12月23日 10:29

**「发展背景」** Claude Code 于 2025 年 2 月推出时，据 Boris Cherny 的自述，它生成的代码只占 Anthropic 合并代码的低个位数百分比；15 个月后这一比例超过 80%，到 2026 年 12 月已接近 100%。伴随这一变化，Claude Code 团队的首版六个月路线图用了 4 至 6 个月完成，第二版缩短至 2 至 3 个月，随后又压缩至一个月，促使团队放弃长期路线图，转而持续改进迭代流程；这些比例和流程数据均来自团队负责人的叙述，文中未提供测量方法或独立核验。

**「工程重点转向验证与审查」** 对计划采用 Claude Code 的团队，若要复制 Anthropic 的近全代理化开发模式，就必须把测试、代码审查和发布把关置于产能扩张之前。Cherny 称 Claude 已生成 Anthropic 近 100% 的合并代码，后续报道也记录了同一说法；有分析进一步指出，代理生成比例上升后，每名审查者需要信任和核验的代码量也会增加。因此，团队不应只按生成代码量衡量生产率，而应先建立相应的验证与责任机制；不过，原文未披露统计口径或独立生产率数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.arageek.com/en/claude-code-creator-boris-cherny-says-the-software-singularity-has-arrived">Claude Code Creator Boris Cherny Says the ‘Software ...</a></li>
<li><a href="https://mindpattern.ai/s/boris-cherny-says-anthropic-has-entered-the-software-singularity-with-claude-writing-nearly-all">Boris Cherny says Claude writes nearly all Anthropic code</a></li>

</ul>
</details>

**标签**: `#AI-assisted coding`, `#Claude Code`, `#software development`, `#developer productivity`, `#Anthropic`

---

<a id="item-tech-news-5"></a>
### [美国芯片管制收紧，S.6088 尚待签署](https://newsletter.semianalysis.com/p/congress-is-sleepwalking-into-war) ⭐️ 7.0/10

美国在 2026 年末连续收紧先进芯片出口与远程访问规则：BIS 于 11 月 19 日发布临时最终规则，关闭远程访问漏洞并设定 2 月 17 日合规期限，要求向马来西亚、新加坡、泰国、印度尼西亚和巴西运输相关芯片取得许可证。实体清单随后于 11 月 23 日新增 7 个实体、12 月 18 日再增 47 个实体，使包括 Megaspeed 印尼分支在内的多家东南亚 GPU 云无法继续获得部分零部件与支持。立法方面，S.6088 于 12 月 20 日经参议院一致同意通过、12 月 21 日以众议院 331 票对 0 票通过后送交特朗普；该法案把 Super RASA 远程访问管制写入法律并要求 BIS 在 60 天内制定最终规则，同时纳入 MATCH、BLADE、AI OVERWATCH、Chip Security 及 4 倍 ECRA 处罚，已获国会通过的 Chip EQUIP 则禁止 CHIPS Act 受资助方购买“受关注外国实体”制造的晶圆厂设备。据作者判断，这些措施将提高相关 GPU 云及其客户、芯片交易方和 AI 硬件供应商的许可核验与供应保障压力；作者同时认为国会可能升级过快，并提出 BIS 缺少执行新权力所需预算和技术人员的担忧，但将规则升级推导为战争风险属于该文的政策判断，而非已经证实的因果结果。

rss · Semianalysis · 12月23日 14:03

**「出口管制升级脉络」** 这轮升级的基础是美国商务部工业与安全局（BIS）于 2026 年 11 月 19 日发布的先进半导体“远程访问”临时最终规则，将先进计算资源的远程使用纳入出口管制，并针对运往马来西亚、新加坡、泰国、印度尼西亚和巴西的相关芯片增加许可要求，合规期限为 2 月 17 日。Horizon 11 月 24 日日报还记录了 Megaspeed 等东南亚实体因涉嫌转移受限英伟达芯片而被列入实体清单，以及新加坡对此展开调查；本次报道所称的 12 月 18 日再增 47 家实体，以及 S.6088 将远程访问控制写入法律并要求 BIS 在 60 天内发布最终规则，延续并扩大了这条既有监管路径。

**「跨境 GPU 云的合规与供应链风险上升」** 依赖跨境 GPU 云的企业应立即审查远程算力架构和最终用户：BIS 的 2026 年 11 月 19 日规则已把向 D:5 国家或澳门企业远程供应“显著算力”的境外数据中心纳入出口、再出口和国内转移限制，并对马来西亚、新加坡、泰国、印度尼西亚和巴西的芯片装运设置许可要求，2 月 17 日为合规期限；将服务器部署在第三国并不构成自动豁免。据本文，12 月 18 日新增的实体清单又使部分东南亚 GPU 云失去零部件和支持，相关云厂商及客户需要核查备件、维修和迁移风险；BIS 依靠美方及盟友在半导体生态中的技术优势实施“瓶颈式”管制，也提高了交易归类、最终用户和供应链追踪要求。S.6088 当时仅已送交总统待签署，其新增授权尚不能视为现行义务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-24/singapore-won-t-be-conduit-to-skirt-us-chip-curbs-wong-says">2026-11-24 — 新加坡调查 Megaspeed 采购英伟达芯片案</a></li>
<li><a href="https://www.federalregister.gov/documents/2026/11/19/2026-23529/addressing-remote-access-to-advanced-semiconductors">Federal Register :: Addressing Remote Access to Advanced...</a></li>
<li><a href="https://regulations.ai/regulations/RAI-US-NA-SEMICON-2026">US Advanced Semiconductor Remote Access Rule</a></li>
<li><a href="https://www.federalregister.gov/documents/2026/11/19/2026-23529/addressing-remote-access-to-advanced-semiconductors">Addressing Remote Access to Advanced ... - Federal Register</a></li>
<li><a href="https://www.gibsondunn.com/bis-expands-advanced-computing-controls-to-address-data-center-remote-access-and-third-country-diversion/">BIS Expands Advanced Computing Controls to Address Data ...</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#export controls`, `#AI hardware`, `#US-China policy`, `#supply chains`

---

<a id="item-tech-news-6"></a>
### [Anthropic 放宽 Claude 5.6 JSON 模式保证，失败响应仍计费](https://www.notebookcheck.net/Anthropic-announced-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html) ⭐️ 7.0/10

据 Notebookcheck 转述的 Anthropic 结构化输出文档更新，Claude 5.6 等版本号高于 Claude 5.5 的模型不再保证按指定 schema 生成 JSON，而 Claude 5.5 等模型不受影响。Claude 5.6 发生模式匹配失败时，直连 API 仍返回 HTTP 200，并通过 schema\_enforcement\_failed 标记失败，官方 SDK 不会自动重试。失败响应会照常计费，部分未返回给用户的输出 token 也会计费；Anthropic 建议将 max\_tokens 设为预期输出 token（含思考 token）的约两倍，以降低输出被截断的风险。目前该消息属于二手转述，具体影响范围仍应以 Anthropic 原始文档为准。

telegram · zaihuapd · 12月23日 06:15

**「Claude 5.6 结构化输出背景」** 结构化输出（structured outputs）是让模型按 JSON Schema 返回可解析数据的能力；Claude 5.6 的文档调整意味着这种格式约束不再被视为必然成功。Horizon 的 12 月 22 日摘要记录了 Anthropic 发布 Claude Opus 5.6 和 Sonnet 5.6，而此次变化是同一代模型发布后的行为文档更新；Claude 5.5 等较低版本不受影响。

**「结构化输出失败需自行处理」** 依赖 Claude 5.6 结构化输出的生产系统不能再把 HTTP 200 直接视为成功：模式匹配失败时，响应仍会返回并带有 \`schema\_enforcement\_failed\` 标记，而官方 SDK 不会自动重试。调用方需要显式检查该标记、校验输出并设置重试或降级路径，同时将失败响应及部分未展示输出 token 可能产生的费用纳入成本控制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6">2026-12-22 — Claude Opus 5.6 与 Sonnet 5.6 发布及防护争议</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#结构化输出`, `#API计费`

---

<a id="item-tech-news-7"></a>
### [ElNino 越狱支持 PS5 14.23 固件](https://videocardz.com/newz/ps5-jailbreak-reaches-firmware-14-23-developers-claim-full-14-42-support-ahead-of-christmas) ⭐️ 7.0/10

据报道，BreadJS、Ascend 和 GK1899 发布的 PS5 越狱工具 ElNino 利用 WebKit 漏洞链，支持 14.00、14.10、14.22 和 14.23 固件，其中 14.20 版本仍在适配。演示称主机约 20 秒即可完成越狱，随后可启用调试设置并运行自制软件，PS5 Pro 也有成功案例，但配套 Kstuff 尚在开发，完整 FPKG 支持仍待完善。开发者 Jordy 另行预告 CLANKER 计划于澳洲圣诞节发布并覆盖现有全部固件，但这属于尚未交付的后续计划，而非已经验证的能力。

telegram · zaihuapd · 12月23日 15:34

**「既有 14.x 越狱工具链」** 公开的 Kraken 项目已面向 PS5 14.00–14.10 固件，提供 Inkjet Web 启动器、AniketosHEN 以及实验性的 kstuff 14.x 自制软件载荷，因此 14.x 上的越狱与 FPKG 相关工具已有先例。现有材料未表明 ElNino 是否直接继承 Kraken；可以确认的是，ElNino 将支持范围扩展至 14.22 和 14.23，但适配新固件的 Kstuff 与完整 FPKG 支持仍待交付。

**「实际可用范围与兼容风险」** 运行 14.22/14.23 固件的 PS5 用户现在可用 ElNino 开启调试并运行自制软件，但尚不能据此安装 FPKG，因为完整 FPKG 支持和 Kstuff 适配仍未完成。外部报道将已发布范围列为 14.22/14.23，并称 14.00、14.10、14.20 仍“即将推出”，因此尝试越狱前应核对实时兼容表，避免仅凭预告操作其他固件。CLANKER 虽被开发者声称覆盖包括 14.42 在内的现有固件并提供更完整功能，但这仍是预告而非已交付能力，不能替代 ElNino 的实际兼容结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/MotoSquid/PS5-Kraken-Jailbreak/blob/main/artifacts/kstuff/README.md">PS 5 -Kraken- Jailbreak /artifacts/ kstuff /README.md at main...</a></li>
<li><a href="https://gbatemp.net/news/ps5-firmware-14-23-jailbreak-elnino-released-by-breadjs.687835/">PS 5 firmware 14 . 23 jailbreak &quot; ElNino &quot; released by... | GBAtemp.net</a></li>
<li><a href="https://ixbt.games/en/news/2026/12/23/elnino-jailbreak-released-for-ps5-while-clanker-with-support-for-all-firmwares-is-promised-for-christmas.html">ElNino jailbreak released for PS 5 , while CLANKER with support for all...</a></li>

</ul>
</details>

**标签**: `#PS5`, `#越狱`, `#WebKit漏洞`, `#自制软件`, `#硬件安全`

---

<a id="item-tech-news-8"></a>
### [苹果修复 iOS/macOS 证书验证漏洞](https://support.apple.com/en-mide/150287) ⭐️ 7.0/10

苹果于 12 月 21 日为 iOS 和 macOS 发布系统更新，修复证书验证漏洞 CVE-2026-114015；苹果称，处于特权网络位置的攻击者可能借此拦截网络流量。更新改进了证书验证机制，消息称 27.3.1 之前的 iOS 和 macOS 版本可能受影响，建议用户尽快升级至最新安全版本。次日有 GitHub 用户向开源代理工具 mitmproxy 提交 \#8731 拉取请求，尝试加入对该漏洞的支持，但这属于工具化尝试，并不代表相关功能已经正式发布或漏洞已被证实遭到利用。当前材料主要是 Telegram 对苹果公告的转述，且缺少完整的逐版本受影响范围，具体兼容性仍应以苹果官方更新说明为准。

telegram · zaihuapd · 12月23日 15:58

**「证书验证与中间人攻击」** 这类网络截获的前提是攻击者先处于可操纵流量路径的特权网络位置，再利用客户端的证书验证缺陷冒充服务端；否则，仅能访问网络并不足以截获受 TLS 保护的流量。GitHub 拉取请求 \#8731 尝试为 mitmproxy 加入对 CVE-2026-114015 的支持，并将受影响范围描述为 iOS 和 macOS 27.3.1 之前的版本，但这只是工具化尝试，并非已经独立验证的公开利用。

**「升级要求与兼容性影响」** 受影响的 iOS 和 macOS 用户应升级到所在系统分支的最新安全版本；公开 PoC 资料列出的修复版本包括 iOS/iPadOS 27.3.1、iPadOS 17.7.12 和 18.7.13，以及相应的 macOS 更新，因此不宜仅按“27.3.1 之前”判断是否仍存在风险。修复后，畸形叶证书的 TLS 握手会失败，至少在 MitmCat 的测试中依赖该验证缺陷的流量截获路径已无法按原方式工作，代理和证书检查工具需要针对新的握手行为进行兼容测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/acheong08/CVE-2026-114015">GitHub - acheong08/ CVE - 2026 - 114015 : IOS MITM exploit.</a></li>
<li><a href="https://github.com/missuo/MitmCat">GitHub - missuo/MitmCat: A minimal iOS Network Extension app with...</a></li>

</ul>
</details>

**标签**: `#网络安全`, `#Apple`, `#iOS`, `#macOS`, `#CVE-2026-114015`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美方宣布中美贸易休战延长六个月](https://www.zaobao.com.sg/news/world/story20261224-10199781) ⭐️ 7.0/10

美国财政部长贝森特 12 月 23 日宣布，中美已同意将釜山贸易协议再延长六个月至 2027 年 7 月 10 日，但中方暂未证实。协议此前约定维持较低关税并放宽稀土等出口限制，美方称此次延期可避免对经济造成不必要的干扰。

telegram · zaihuapd · 12月24日 01:32

**「背景」** 中美双方于 2025 年 10 月达成釜山贸易协议，维持较低关税并放宽稀土等出口限制，后于 2026 年 9 月将休战期延至 2027 年 1 月。

**「企业影响」** 按美方说法，休战延长将使现行较低关税及稀土出口放宽安排继续适用至 2027 年 7 月 10 日，暂时降低中美贸易商和依赖稀土供应的制造商遭遇加税或出口中断的风险，但中方尚未证实该安排。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sohu.com/a/1119053034_122743419">贝森特正式声明，中美贸易休战延至7月！芯片稀土战，引线还没拆_特朗...</a></li>

</ul>
</details>

**标签**: `#中美贸易`, `#贸易休战`, `#关税`, `#出口管制`, `#稀土`

---