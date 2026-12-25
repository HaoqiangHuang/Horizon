---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 30 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [Backdoor in upstream anacron since Dec 2025](#item-tech-news-1) ⭐️ 8.0/10
2. [TLS 漏洞串联 PDF 与沙箱缺陷实现零点击 AirDrop](#item-tech-news-2) ⭐️ 8.0/10
3. [英伟达称将转型为前沿 AI 模型公司](#item-tech-news-3) ⭐️ 8.0/10
4. [Arm Hackintosh 通过自定义 Metal 驱动运行 RDNA3 GPU](#item-tech-news-4) ⭐️ 7.0/10
5. [荷兰法院禁止 Meta 在当地销售智能眼镜](#item-tech-news-5) ⭐️ 7.0/10
6. [Fireworks 称 DeepSeek V4.1 Flash 编程成本约为 Astra 的 1/44](#item-tech-news-6) ⭐️ 7.0/10
7. [腾讯开源 Hy4.1 flash，强化电脑操作能力](#item-tech-news-7) ⭐️ 7.0/10
8. [美国芯片新规冲击二手英伟达市场](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [路透社：从 142 亿元国资承诺到京东纾困，追觅扩张梦碎](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Backdoor in upstream anacron since Dec 2025](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Reported backdoors in recent anacron releases affect some non-stable Linux distributions and have prompted active security scrutiny.

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**标签**: `#open-source security`, `#supply-chain compromise`, `#Linux`, `#anacron`, `#backdoor`

---

<a id="item-tech-news-2"></a>
### [TLS 漏洞串联 PDF 与沙箱缺陷实现零点击 AirDrop](https://calif.io/research/airdrop) ⭐️ 8.0/10

calif.io 发布的研究描述了一条以 TLS 漏洞为起点的零点击 AirDrop 利用链，并分析它如何与 PDF 利用及 iOS 沙箱缺陷组合。攻击链可能利用伪造的 AirDrop 身份绕过用户接收确认，但现有材料未提供具体漏洞编号、受影响系统版本或修复状态，也没有证据表明该链已被大规模利用或造成普遍设备入侵。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「此前：Calif 的锁定模式越狱演示」** 这条链条可追溯到同一团队此前的一次公开演示：据 11 月 5 日的日报转述，Calif 当时在 X 上发布视频，声称一台启用「锁定模式」的 iPhone 18 Pro 已被越狱，且越狱状态在升级至 iOS 27.2 后仍然保留，演示正是先用 AirDrop 接收一份 PDF 触发更新。当时他们未公开漏洞与利用代码，只表示正在向苹果披露，因此苹果所称锁定模式自 2022 年以来防护成功率 100% 一说尚未被独立验证。本次研究把此前仅有视频的成果展开为从 TLS 缺陷到内核代码执行的五阶段利用链描述，并另附一条使用被盗设备凭据的攻击路径。

**「对 iOS 用户与安全团队的直接影响」** 对使用 iOS 27.3 的用户而言，这条链的后果非常具体：即使 AirDrop 的接收范围被设为「仅联系人」，攻击链也能在无交互的情况下静默打开文件，随后触发 PDF 解析器漏洞、逃出沙箱，并经由内核漏洞接管设备；作为入口环节的 TLS 漏洞 CVE-2026-114015 已被 Apple 修复，因此可行的处置动作是尽快升级到包含该修复的 iOS 版本（相关报道指向 27.3 及之后的版本），而不是仅仅依赖 AirDrop 的可见范围设置。需要注意边界条件：该链依赖 PDF 解析、沙箱逃逸等多个利用组件的组合，目前公开材料显示的是已被修复的漏洞与研究披露，尚不足以证明已出现大规模在野利用，也不能据此判定某台具体设备已经失陷。对安全与移动开发团队的意义在于，此前把「仅联系人」或类似用户确认当作缓解手段的部署假设需要重新评估，因为研究者的测试表明该设置在此链下并不构成有效拦截。

**「社区讨论」** 评论者认为 PDF 与 AirDrop 漏洞的组合尤其危险，并质疑 iOS 的 PDF 查看组件为何仍会暴露于此类攻击；也有人指出 PDF 利用并非 iOS 独有，不能据此将问题归因于单一平台。评论者还担忧相关研究方是否已向苹果披露包括沙箱逃逸在内的关键利用，并称开启 Lockdown Mode 后系统虽会先请求用户确认接收文件，伪造的 AirDrop 身份仍可能有效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://appleinsider.com/articles/26/11/04/apples-lockdown-mode-thwarted-by-a-new-persistent-iphone-jailbreak">2026-11-05 — Calif 声称绕过 iPhone 锁定模式并维持越狱</a></li>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li>AirDrop Me If You Can | Calif</li>
<li>AirDrop Me If You Can | Calif</li>
<li>Apple fixes CVE-2026-114015 linked to 0-click AirDrop chain on iOS 27.3 — The Factum</li>
<li>Calif researchers chain Apple TLS flaw CVE-2026-114015 into 0-click AirDrop iOS exploit - GoKawiil</li>

</ul>
</details>

**标签**: `#iOS security`, `#AirDrop`, `#TLS vulnerabilities`, `#zero-click exploits`, `#exploit chaining`

---

<a id="item-tech-news-3"></a>
### [英伟达称将转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

据报道，Jensen Huang 表示，英伟达将把自己定位为“前沿 AI 模型公司”，在 AI 芯片基础设施之外拓展模型、服务和机器人业务。这可能使英伟达与 OpenAI、Anthropic 等现有客户或合作伙伴直接竞争；评论区转述的 Huang 说法还提到，将在终端用途存在疑问时保有全供应链技术所有权，并倾向把芯片“租出去”而非出售。不过，现有材料未披露具体模型、版本、时间表、性能、价格、可用性或组织安排，因此目前只能视为公司战略表态和拟议方向，不能视为已上线能力。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「此前的模型布局」** Horizon 11 月 24 日的日报曾报道，英伟达董事会重新任命黄仁勋为总裁、CEO 兼董事；12 月 1 日，英伟达又公布了包括 Nemotron 4 在内的开放权重模型，其中 Nemotron 4 面向编程与智能体场景。黄仁勋此次将公司定位为“前沿 AI 模型公司”，是在复位后既有模型布局上的进一步战略表述，而非英伟达首次涉足自研前沿模型。

**「英伟达与芯片客户形成竞合」** 如果黄仁勋所称的转型落地，英伟达将在继续供应 GPU 的同时成为 OpenAI、Anthropic 等大模型公司的潜在竞争者，既依赖其芯片又推进自研芯片的客户将处于直接竞合关系。OpenAI 的 Jalapeño 定制 AI 芯片预计于 2026 年底部署，相关报道并引述分析师称其可能对英伟达形成压力；不过现有材料未披露英伟达模型或服务的上线时间及商业条款，采购方目前不能据此判断 GPU 供应或现有软件兼容性会立即改变。

**「竞争、客户关系与本地推理」** Hacker News 评论者对英伟达与 OpenAI、Anthropic 等现有客户直接竞争褒贬不一：有人认为这会增加模型市场竞争，也有人担忧其重演 3dfx 的结局，并认为招募和留住前沿模型人才是更大障碍。机器人讨论中，有评论者强调工厂内的大规模部署需要本地推理，以降低延迟、避免光纤中断影响安全并保证连续性；另有人将芯片订阅化与芯片追踪带来的市场及监管需求联系起来，但没有给出该商业模式的结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html">2026-11-24 — 英伟达恢复黄仁勋 CEO 职务</a></li>
<li><a href="https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html">Nvidia announces Nemotron 4 open models with Huang back as CEO</a></li>
<li><a href="https://www.businessinsider.com/openai-google-anthropic-use-ai-challenge-nvidia-chip-dominance-2026-11">OpenAI, Google, Anthropic Use AI to Challenge Nvidia&#x27;s Chip ...</a></li>
<li><a href="https://www.cnbc.com/2026/08/26/openai-jalapeno-ai-chip-nvidia.html">OpenAI Jalapeño AI chip challenges Nvidia in inference - CNBC</a></li>

</ul>
</details>

**标签**: `#frontier AI models`, `#Nvidia`, `#AI hardware`, `#robotics`, `#AI industry strategy`

---

<a id="item-tech-news-4"></a>
### [Arm Hackintosh 通过自定义 Metal 驱动运行 RDNA3 GPU](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

该实验性 Arm Hackintosh 项目展示了让 AMD RDNA3 GPU 通过自定义 Metal 驱动工作，主要面向研究非传统 macOS 硬件组合和 GPU 底层驱动的开发者。现有材料将其定位为实验性成果，未说明具体兼容的 GPU 型号、驱动版本、性能、发布方式或生产可用性，因此不能视为面向一般用户的通用 RDNA3 支持方案。其核心内容是打通 Arm Hackintosh、Metal 图形接口与 AMD RDNA3 硬件之间的自定义驱动链路，而非发布已有通用驱动。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「前置适配与驱动范围」** 该项目首先补齐了 Arm 版 macOS 的开发环境：Jeff Geerling 与 Pectin 和 Project Malum 的维护者合作，让 Xcode 和 iPhone 模拟器能够在 System76 Thelio Astra 上运行，并报告 126/128 个 CPU 核心可用、NVMe 性能达到约 20 万 IOPS。配套的自定义 Metal 驱动覆盖范围也不止 RDNA 3，相关报道列出了对离散 AMD Polaris、RDNA 2 和 RDNA 3 显卡的支持，并称树莓派可通过外接盒使用这些驱动及其自身的 VideoCore VII GPU。

**「实际影响」** 该项目为开发者提供了一个在 Arm Hackintosh 上验证自定义 Metal 驱动、让 AMD 独显参与 Metal 计算的实验平台。报道显示该驱动可覆盖 AMD Polaris、RDNA 2 和 RDNA 3，Thelio Astra 中的 RX 6700 XT 在 Metal 计算测试中超过了 M4 Pro；但它仍属实验性项目，现有证据不足以表明普通用户能获得通用、稳定或量产级的支持。

**「社区关注验证与成本」** steelbrain 认为 Metal 非常复杂且缺少供驱动作者参考的公开规范，并建议用其 metal2vulkan 一致性测试套件验证该驱动；这属于测试建议，不能据此认定项目已经通过验证。orthogonal\_cube 表示，Apple 转向自研 Arm 芯片并停止 Intel 支持曾让他认为 Hackintosh 已近尾声，如今该项目又让他看到这种实践仍可延续，同时担忧其成本可能高于以往；这些均属于个人体验和判断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD ... - Jeff Geerling</a></li>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA 3 GPUs</a></li>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>

</ul>
</details>

**标签**: `#GPU drivers`, `#Metal`, `#AMD RDNA3`, `#Arm`, `#Hackintosh`

---

<a id="item-tech-news-5"></a>
### [荷兰法院禁止 Meta 在当地销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰法院已下令 Meta 停止在荷兰销售智能眼镜，争议焦点是佩戴者在日常生活中录制旁观者时带来的隐私风险。所给材料未说明禁令涵盖的具体型号、有效期限、法律依据或后续程序，因此无法判断这是全面、永久禁售还是临时措施。此次裁决的直接影响是 Meta 的相关销售活动必须在荷兰暂停，但实际波及的产品和商业范围仍待案件细节确认。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「隐私与程序背景」** 所供材料转述的判决理由认为，普通眼镜外观可能迫使路人判断眼前设备是否正在录制，甚至需要辨认 LED 灯；因此，法律争议不只是设备能否录像，而是旁人能否合理察觉隐蔽录制。荷兰法院据报道将这一风险与 GDPR 义务联系起来，Meta 已表示将上诉，相关罚款则据称从 1 月 18 日起计算。

**「荷兰新机销售将立即停止」** 法院命令 Meta 立即停止在荷兰销售智能眼镜，荷兰消费者通过 Meta 购买新设备将因此受阻；现有设备是否需要召回、已售设备能否继续使用，现有报道并未说明。裁定还指出这类眼镜可能在他人不知情或未同意时录人，隐私风险已直接转化为 Meta 在荷兰销售安排的合规问题。

**「评论者质疑适用一致性」** 评论区中有人质疑，商店监控和其他小型摄像设备同样普遍存在，为何 Meta 眼镜会受到特殊限制；这是评论者提出的公平性意见，并非材料已经证实的法律结论。另一名评论者声称，在公共场合秘密拍摄或录音可能违反荷兰法律并产生民事责任，同时转述判决指出旁观者可能需要辨认眼镜类型并检查指示灯；其法律判断尚未由所给材料独立核验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over ...</a></li>
<li><a href="https://www.usnews.com/news/business/articles/2026-12-24/dutch-court-bans-sales-of-meta-glasses-in-the-netherlands-citing-privacy-concerns">Dutch Court Bans Sales of Meta Glasses in the Netherlands ...</a></li>
<li><a href="https://www.yahoo.com/news/world/articles/dutch-court-orders-meta-pull-155929967.html?fr=sycsrp_catchall">Dutch Court Orders Meta to Pull Smart Glasses From Sale in ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal ...</a></li>
<li><a href="https://www.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in ...</a></li>

</ul>
</details>

**标签**: `#smart glasses`, `#AI wearables`, `#privacy`, `#technology regulation`, `#Meta`

---

<a id="item-tech-news-6"></a>
### [Fireworks 称 DeepSeek V4.1 Flash 编程成本约为 Astra 的 1/44](https://fireworks.ai/blog/open-models-are-rapidly-changing-the-economics-of-building-ai-agents) ⭐️ 7.0/10

Fireworks AI 在 12 月 23 日发布的评测中称，DeepSeek V4.1 Flash 在 DeepSWE 编程基准上的得分为 80%，GPT-6.3 Astra 为 77.8%，两者差距被其判定为统计误差内。单次尝试推理成本分别为 0.16 美元和 6.98 美元，前者约为后者的 1/44；但按“每次尝试都解出”的任务衡量，Astra 的稳定性更高。上述结果来自 Fireworks AI 的自有评测，成本口径不含人工审核，且所给信息缺少完整方法细节与独立验证，因此“表现相当”和约 44 倍成本差应视为厂商测试结论。

telegram · zaihuapd · 12月24日 03:00

**「Astra 的前期能力背景」** 12 月 12 日的 Horizon 日报回顾了 GPT‑6.3 Astra 的发布，称 OpenAI 为 Responses API 加入可选、最长 24 小时的持续推理功能，并自报该模型在 Terminal-Bench 4.1 上领先 Gemini 4 Neon 和 Claude Fable 5.2。这一材料补充了 Astra 的编程与持续代理能力背景，但相关成绩仍属厂商自报，不能作为本次 Fireworks AI DeepSWE 对比或约 44 倍成本差的独立验证。

**「低成本模型可优先试用，但需验证稳定性」** 按 Fireworks AI 的评测数据，AI 编程代理团队可优先测试 DeepSeek V4.1 Flash 的成本效益：在单次尝试推理费约为 GPT-6.3 Astra 的 1/44 的条件下，同等推理预算理论上可支持约 44 次尝试。但选型时应同时验证任务连续成功率和端到端成本，因为该对比仅覆盖 DeepSWE，成本不含人工审核，且 Astra 在“每次尝试均解出任务”的稳定性指标上领先。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-6-3-astra/">2026-12-12 — GPT-6.3 Astra 发布：3 倍用量与 24 小时持续推理</a></li>
<li>Open models are changing the economics of AI agents</li>
<li>Fireworks AI Study: DeepSeek V4.1 Flash Nears Frontier Closed Models While Cutting Inference Costs by Up to 98% | AIBase</li>

</ul>
</details>

**标签**: `#AI 编程代理`, `#LLM 基准测试`, `#推理成本`, `#DeepSeek`, `#Fireworks AI`

---

<a id="item-tech-news-7"></a>
### [腾讯开源 Hy4.1 flash，强化电脑操作能力](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

腾讯 Hy 团队于 12 月 24 日发布并开源 Hy4.1 flash，重点增强日常办公、前端开发和电脑操作能力。该模型拥有 2200 亿总参数，每个 token 激活 120 亿参数，支持图文输入和 100 万 token 上下文；发布方披露其在 OSWorld 2.1 上的任务成功率为 74.9%，较 Hy4 flash 提高 6.8 个百分点。Hy4.1 flash 定价与 Hy4 flash 持平，旗舰 Hy4 也同步更新，以减少过度思考和 token 消耗并维持原价；但当前信息未提供许可证、模型卡、完整评测方法或独立验证，上述能力与性价比数据仍主要来自发布方口径。

telegram · zaihuapd · 12月24日 07:34

**「前代 Hy4 Flash 的本地部署基础」** Horizon 11 月 26 日的日报曾报道，腾讯此前通过 AngelSlim 开源 224B 参数 Hy4 Flash 的多档 GGUF 量化权重，其中最小 IQ2-AH 版本为 125.73 GiB，厂商称可在 64 GB Mac mini 上运行。Hy4.1 Flash 延续并升级了这一模型系列，但现有公告未说明新版本是否提供同等量化权重与本地运行支持。

**「落地影响与采用注意事项」** 对需要处理长文档、制作简单前端演示或执行电脑操作任务的开发团队，Hy4.1 flash 可作为 Hy4 flash 的升级候选：厂商披露其支持图文输入和 100 万 token 上下文、每 token 激活 120 亿参数，OSWorld 2.1 成功率为 74.9%，较 Hy4 flash 提高 6.8 个百分点，且 API 定价不变；前代 Hy4-flash 的官方 README 已将深度检索、文档与幻灯片制作、简单前端和电脑使用列为推荐场景。生产采用前应核查 Hy4.1 flash 的许可证、模型卡和 OSWorld 测试设置，并在自身任务上复测，因为当前信息仅给出厂商结果，未证明接口兼容或提供独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mp.weixin.qq.com/s/o0xxShVQX6g2UllrrEv1WQ">2026-11-26 — 腾讯开源 Hy4 Flash GGUF 量化权重</a></li>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4-flash/blob/main/README.md">Hy4-flash/README.md at main · Tencent-Hunyuan/Hy4-flash - GitHub</a></li>

</ul>
</details>

**标签**: `#腾讯混元`, `#开源大模型`, `#多模态`, `#电脑操作智能体`, `#长上下文`

---

<a id="item-tech-news-8"></a>
### [美国芯片新规冲击二手英伟达市场](https://www.tomshardware.com/pc-components/gpus/nvidia-ai-chips-hit-glut-in-the-wake-of-fresh-us-government-restrictions-used-market-shocked-with-fewer-customers-to-buy-servers) ⭐️ 7.0/10

据报道，美国收紧对华 AI 芯片出口限制并由国会通过新管制法案后，部分转售商持有的二手英伟达芯片因无法合法出口而形成积压，GPU Mart 创始人 Jack Duhamel 将其称为“供应冲击”。风险还可能延伸至 GPU 抵押融资：机构投资者和养老基金据报持有以这些 GPU 抵押的数十亿美元债务。分析人士认为外溢风险有限，并估计二手市场年交易额约为 10 亿美元，但这一判断及报道涉及的交易规模均未说明具体统计口径。

telegram · zaihuapd · 12月25日 02:17

**「出口管制如何传导至二手市场」** 此次政策变化涉及两层机制：Sky News 报道称，美国参议院一致通过一项法案，扩大国会对先进芯片出口的控制权，并要求企业追踪芯片流向以防走私；The Guardian 指出，BIS 出口管制生效后，英伟达的部分订单已无法完成。出口许可或交付受阻会使原本面向受限市场的设备转而寻求二手买家，因此渠道积压并不等同于芯片产量过剩。

**「二手 GPU 交易与抵押融资承压」** 新出口管制使部分二手英伟达 GPU 因无法合法出口而积压，压缩转售商的可服务买家范围，并增加以 GPU 为抵押品的相关债务在估值和处置流动性方面的不确定性；相关报道显示，机构投资者和养老基金持有的此类抵押债务规模达数十亿美元。转售商与融资方需在交易前核验出口许可、最终用户资格及芯片所在地，并评估二手 GPU 折价和处置路径；不过受影响二手市场的年交易额估计仅约 10 亿美元，报道引述分析人士认为风险外溢有限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/23/cancelled-nvidia-orders-spark-glut-in-secondhand-ai-chip-market">Cancelled Nvidia orders spark glut in secondhand AI chip market</a></li>
<li><a href="https://news.sky.com/story/us-congress-approves-bill-to-tighten-ai-export-controls-amid-nvidia-turmoil-13626660">US Congress approves bill to tighten AI export controls amid Nvidia ...</a></li>
<li>Export controls create a glut of secondhand Nvidia AI chips</li>
<li>Nvidia AI GPUs blocked from China are showing up on the resale market, with whole servers listed as &quot;ready to ship&quot; - TechSpot</li>

</ul>
</details>

**标签**: `#AI芯片`, `#出口管制`, `#英伟达`, `#半导体市场`, `#中美科技政策`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [路透社：从 142 亿元国资承诺到京东纾困，追觅扩张梦碎](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

据报道，追觅在地方国资输血受阻和业务收缩后搁置赴港 IPO 并转向京东纾困，暴露其依赖政府资本推动激进扩张的风险。

telegram · zaihuapd · 12月24日 10:17

**标签**: `#追觅科技`, `#赴港IPO`, `#地方政府资本`, `#京东纾困`, `#裁员与业务收缩`

---