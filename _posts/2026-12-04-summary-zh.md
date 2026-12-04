---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 42 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [MiniMax M4 发布多模态 MoE 技术报告](#item-tech-news-1) ⭐️ 8.0/10
2. [Chrome 2027 年起停止信任 P-256 CA 密钥](#item-tech-news-2) ⭐️ 8.0/10
3. [单张 RTX 4090 上的 748B DeepSeek-v4.1-Flash 卸载实验](#item-tech-news-3) ⭐️ 7.0/10
4. [FLUX 3.1 图像模型发布](#item-tech-news-4) ⭐️ 7.0/10
5. [Tailscale v1.106 引入后量子密钥交换](#item-tech-news-5) ⭐️ 7.0/10
6. [开放权重模型究竟落后多少](#item-tech-news-6) ⭐️ 7.0/10
7. [作者称：AI 代理将工程物理引擎流程从 89 步缩至 15 步](#item-tech-news-7) ⭐️ 7.0/10
8. [Cloudflare 计划 2027 年全面转向后量子密码](#item-tech-news-8) ⭐️ 7.0/10
9. [Qwen4-35B-A3B 开源：多模态与百万词元上下文](#item-tech-news-9) ⭐️ 7.0/10
10. [Prelude 9B 发布开放训练全链路](#item-tech-news-10) ⭐️ 7.0/10
11. [Trainium3 登陆 InferenceX，外部销售计划明年启动](#item-tech-news-11) ⭐️ 7.0/10
12. [谷歌搜索全球推送 Gemini 4 Neon](#item-tech-news-12) ⭐️ 7.0/10

**科技博客**
1. [Qwen4-35B-A3B 在 vLLM 的首日支持](#item-tech-blog-1) ⭐️ 8.4/10
2. [AI 数学并非依赖蛮力](#item-tech-blog-2) ⭐️ 6.0/10

**财经新闻**
1. [美国签署法案放宽电力设施建设监管](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [MiniMax M4 发布多模态 MoE 技术报告](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布 M4 技术报告，公布原生多模态混合专家（MoE）模型：总参数量为 2.74 万亿，每个 token 激活 660 亿参数，上下文窗口达到 100 万 token。官方称 M4 在长周期编程和智能体任务上居开源模型前列，并报告其在华为升腾 950DT 上的单芯片解码吞吐为 1589 tps、每用户吞吐为 100 tps，高于在英伟达 GB300 上运行的更小开源模型。技术报告并不等同于模型开放：M4 权重尚未公布，上述排名与性能主要来自 MiniMax 自述，缺少充分的基准细节和独立验证。

telegram · zaihuapd · 12月3日 15:09

**「背景」** Horizon 11 月 17 日的日报曾报道，vLLM v0.34.0 已加入 MiniMax-M3.1-Flash 支持，并在 CUDA 和 ROCm 上默认启用可扩展 KV 缓存；M4 延续了 MiniMax 的 M 系列，但本次材料仅称已发布技术报告，模型权重尚未公布，也未说明 vLLM 支持时间。MiniMax M4 采用混合专家模型架构，2.74 万亿是总参数，而每个 token 实际激活 660 亿参数，因此评估推理成本和吞吐时不能将总参数直接视为每次生成的计算量。

**「落地仍需等待权重发布」** 对开发者和采用国产算力的组织，M4 目前仍处于技术报告阶段：官方资料给出 2.74 万亿总参数、每 token 激活 660 亿及 100 万 token 上下文，并将其描述为开放权重模型，但模型权重尚未发布，因此开发者暂时无法下载部署或独立复现官方基准与升腾 950DT 吞吐数据。实践上应等待权重及评测细节公开，再用真实编程和智能体负载验证兼容性，不能将厂商榜单直接视为已复现的性能结论。

**「社区关注国产芯片效率与真实表现」** 部分评论者对 M4 在国产芯片上的服务效率评价很高；一名评论者援引官方博客称，在 100 TPS 输出速度下，升腾 950DT 上的 M4 吞吐是英伟达 GB300 上 Kimi K3.1 的 3 倍，但这仍属于官方口径下的比较。也有人根据 M2、M3 的个人使用经验提醒，早期模型可能过度拟合基准、真实编程表现不及预期，因此评估 M4 时应保持谨慎。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/vllm-project/vllm/releases/tag/v0.34.0">2026-11-17 — vLLM v0.34.0 默认启用可扩展 KV 缓存</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://code.minimax.io/tools/minimax-m4">MiniMax M 4 : 2 . 74 T Multimodal AI Coding Model | MiniMax Code</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>

</ul>
</details>

**标签**: `#多模态大模型`, `#混合专家模型`, `#百万token上下文`, `#AI推理性能`, `#开源模型`

---

<a id="item-tech-news-2"></a>
### [Chrome 2027 年起停止信任 P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google Chrome 安全团队宣布，计划自 2027 年 3 月 15 日起停止信任使用 ECDSA P-256（secp256r1）的证书颁发机构（CA）密钥；依赖此类 CA 密钥链的网站需要更换证书，否则 Chrome 将显示全屏警告页。该措施针对 CA 密钥，并不等于全面停止信任所有采用 P-256 的网站证书。同日 Mozilla 表示，因美国国家安全局建议立即迁移后量子密码，Firefox 将调整密钥共享配置，在无法使用混合后量子方案时优先选择 P-384 而非 P-256；来源材料未提供 Firefox 的具体生效版本或完整兼容范围。

telegram · zaihuapd · 12月4日 06:27

**「证书信任与算法迁移背景」** 这里的“停止信任”针对的是使用 ECDSA P-256（secp256r1）密钥的 CA，并非宣布 P-256 在所有 TLS 或加密用途中失效；官方说明，证书链依赖此类 CA 的网站需要更换证书，才能继续在 Chrome 中获得默认信任。Firefox 同日提到的 P-384 优先级调整属于密钥共享配置的后量子迁移，与 Chrome 的证书链信任变化是相关但不同的措施。

**「受影响网站须在截止日前换证」** 自 2027 年 3 月 15 日起，Chrome 计划不再默认信任使用 ECDSA P-256（secp256r1）密钥的 CA；证书链连接到此类 CA 的网站若未部署不依赖 P-256 CA 的新证书，将触发全屏安全警告。网站运维人员应在此日期前检查完整证书链的 CA 密钥并完成换证，避免 Chrome 用户访问时被拦截。

**「社区质疑 P-256 变更原因」** 部分评论者把此次时间点与 ECC P-256 可能遭到破解的传言联系起来，但发言者承认不清楚具体细节，现有材料也没有提供独立密码学证据来验证这一判断。另有评论追问浏览器为何普遍采用 X25519MLKEM768、而非社区所称尚无浏览器支持的 SecP384r1MLKEM1024，并猜测可能涉及消息传输单元等实际部署限制；这些属于社区疑问，并非官方给出的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://cybersecuritynews.com/chrome-stop-trusting-https-certificates-in-2027/">Google Chrome to Issue Security Warnings for Websites Using ...</a></li>

</ul>
</details>

**标签**: `#TLS`, `#证书基础设施`, `#后量子密码`, `#Chrome`, `#Firefox`

---

<a id="item-tech-news-3"></a>
### [单张 RTX 4090 上的 748B DeepSeek-v4.1-Flash 卸载实验](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

这篇文章展示了一个面向超大模型实验者的方案：借助大规模主机内存卸载，在单张 RTX 4090 上运行未修改的 748B 参数 DeepSeek-v4.1-Flash，而非将全部权重直接装入显存。现有材料缺少可独立复核的完整方法、成本拆分和验证结果，因此该能力应被视为作者报告的工程演示，而不是 748B 模型已能在普通消费级硬件上普遍高效运行。其实际可用性仍高度依赖主机内存容量、卸载路径、是否量化以及可实现的吞吐量。

hackernews · bobbitybobob · 12月3日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50751970)

**「“单卡运行”的技术前提」** 理解这一演示的关键，是区分“使用单张 GPU 推理”和“模型权重全部驻留显存”：Axel 的说明称，大部分权重仍存放在系统内存，由一块 24GB RTX 4090 配合主机内存卸载来服务；公开配置使用 AMD EPYC 9534 插槽和 468.1GiB 主机内存，并加载官方 FP8/MXFP4 权重。11 月 3 日的日报还记录，SGLang v0.5.23 已加入可在单张消费级 GPU 上运行超出显存容量的 MoE 模型的 Paged Experts，项目方称其最高比 CPU 卸载快 30 倍；这表明超大模型的分层卸载已是既有推理方向，但该数字并非本次 Axel 演示的独立验证。

**「单卡推理仍受主机内存约束」** Axel Labs 的演示表明，配合大规模主机内存卸载，单张 RTX 4090 可以运行未经重新量化的 748B DeepSeek-V4.1-Flash；官方 FP8 与 MXFP4 权重的 52 个文件均通过 SHA-256 校验，因此这不是缩小版模型。这把完整模型的实验环境压缩到一张 GPU，但并未消除内存容量、PCIe 带宽和卸载吞吐瓶颈，社区评论甚至提到约 2 万美元的 RAM 成本。实际选型仍需核算主机内存与 token/s，不能把这项单卡演示直接视为普通 4090 工作站方案。

**「社区更关注卸载效率与实际速度」** 评论者认为 RAM 卸载虽然可行，但更期待针对 NVMe 卸载的进一步优化；有人报告多卡运行 DeepSeek 4.1 Flash 可达约 300 tok/s，而另一套采用 512GB DDR4、双 3090 和双 4090 的量化配置约为 40 tok/s 解码速度，显示实现方式会显著影响性能。另有人受此启发，在 6GB 2060、64GB DDR4 和老 Xeon 上运行 Qwen4 28B MoE，报告约 30 tok/s 和约两分钟预填充；这些个人实测不能独立验证原文的 4090 方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090 · Axel Labs</a></li>
<li><a href="https://letsdatascience.com/news/axel-runs-unmodified-748b-deepseek-v41-flash-on-one-rtx-4090-d1056e3d">Axel runs unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090</a></li>
<li><a href="https://tldr.tech/story/4f9ca82a-1c44-491a-9dde-ba1e8a8daba8">Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090 · Axel Labs</a></li>
<li><a href="https://github.com/sgl-project/sglang/releases/tag/v0.5.23">2026-11-03 — SGLang v0.5.23 新增多模型与低延迟推理支持</a></li>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748 B DeepSeek - V 4 . 1 - Flash on one RTX 4090 · Axel Labs</a></li>

</ul>
</details>

**标签**: `#large-language-models`, `#LLM inference`, `#GPU offloading`, `#RTX 4090`, `#DeepSeek`

---

<a id="item-tech-news-4"></a>
### [FLUX 3.1 图像模型发布](https://bfl.ai/blog/flux-3-1) ⭐️ 7.0/10

Black Forest Labs 推出 FLUX 3.1 图像生成模型更新，面向进行图像生成和编辑的用户；现有材料仅确认版本发布，未提供模型架构、授权方式、价格、基准测试或具体上线范围。讨论主要涉及 Fast 变体、编辑质量、人体解剖伪影以及与 Google Nano Banana 的比较，但“仅快 15%”和可替代后者等说法来自评论者观察或预期，并非官方实测结论。由于缺少发布页正文和样例说明，目前无法确认这些能力是否已普遍可用。

hackernews · leumon · 12月3日 18:30 · [社区讨论](https://news.ycombinator.com/item?id=50750293)

**「FLUX 3.1 的生成与编辑能力」** FLUX 3.1 Image 同时覆盖文生图与图像编辑，其 API 支持最多输入 10 张参考图进行多参考编辑，并提供从 1K（约 1MP）到 4K（约 16MP）的六个分辨率档位。该模型另有面向高吞吐编辑的 Fast Edit 模式；厂商称 FLUX 3.1 Image 生成 1MP 图像约需 3 秒、16MP 图像少于 15 秒，但现有材料未提供独立基准，速度数据仍应视为厂商声明。

**「高分辨率图像工作流的实测重点」** 对需要生成或编辑 1MP 至 16MP 图像的用户，FLUX 3.1 Image 提供了 fast 和 quality 两种模式；按 Black Forest Labs 的数据，1MP 生成约需 3 秒，16MP 低于 15 秒，可用于评估高分辨率素材的迭代延迟。厂商展示的第三方 Elo 对比称其较 FLUX 3 Image 上升 14 位并超过 Nano Banana 2.1，但该比较仍由厂商呈现，接入现有工作流前应使用自有提示词、编辑任务和延迟预算进行对照测试。

**「社区对质量与用途看法不一」** 部分评论者认为样例表现平庸，并希望 FLUX 3.1 能改善 Klein 3 在生成时出现的严重人体变形与幻觉；这些属于用户观感，不能据此确认新版已经解决问题。也有人认为 Fast 版本仅提升约 15% 的速度仍值得尝试，并可能用于三维建模流程，同时有评论者质疑将 AI 生成的产品图用于食品广告是否构成虚假宣传。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bfl.ai/blog/flux-3-1">FLUX 3 . 1 Image is the fastest frontier image model in the world.</a></li>
<li><a href="https://openrouter.ai/black-forest-labs/flux-3-1-image">FLUX 3 . 1 Image - Image Generation API Pricing | OpenRouter</a></li>
<li><a href="https://fal.ai/explore/recently-added">Newly added models across image , video, audio, and more. | fal</a></li>
<li><a href="https://www.unite.ai/black-forest-labs-releases-flux-3-1-image-with-4k-editing/">Black Forest Labs Releases FLUX 3.1 Image with 4K ...</a></li>
<li><a href="https://www.techcityauthority.com/2026/12/black-forest-labs-flux-3-1.html">Black Forest Labs launches FLUX 3.1 Image with three-second ...</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#image generation`, `#image editing`, `#model release`

---

<a id="item-tech-news-5"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 引入后量子密钥交换，为隧道流量提供针对未来量子计算机解密已截获通信这一“先收集、后解密”（HNDL）风险的部分防护。评论者指出，这并不代表 WireGuard 的整个 Noise 握手都已实现后量子保护；现有材料也未说明具体算法、部署方式或兼容性细节。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「后量子密钥交换的背景」** 这里的“后量子”不是把 WireGuard 协议整体替换，而是给现有连接增加 ML-KEM-768 密钥交换，以应对“先截获、以后再解密”（harvest now, decrypt later）这类威胁。Tailscale 官方说明，攻击者若要恢复录制流量中的密钥，需要同时攻破 WireGuard 和 ML-KEM-768，因此这项改动针对的是密钥交换层面的部分防护，而非整个 Noise 握手的全面后量子化。

**「隧道流量的抗量子保护范围」** 升级到 Tailscale 1.106 后，支持该功能的对等节点之间的 WireGuard 握手可采用 ML-KEM-768（Noise IKhfs），从而降低“现在收集、以后解密”攻击对隧道内流量的长期风险。该改动仅提供局部后量子保护，并不意味着 WireGuard/Noise 握手的所有安全属性都已抗量子化；部署方仍应确认两端支持该握手，并单独保护隧道外链路和静态数据。

**「防护范围与实际用途」** 评论者 tptacek 认为，这项改动提供量子抗性的临时密钥交换，理论上仍存在中间人攻击风险，但中间人攻击不属于 HNDL 的威胁范围。另一个评论者 gz5 认为，其实际价值在于让不具备后量子能力的应用和基础设施通过 Tailscale 隧道传输，从而缓解隧道内流量被截获后的解密风险，但隧道外链路和静态数据仍需另行防护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post - quantum key exchange in Tailscale v 1 . 106</a></li>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post - quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://apps.apple.com/us/app/tailscale/id1470499037">Tailscale App - App Store</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-tech-news-6"></a>
### [开放权重模型究竟落后多少](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Raschka 的文章围绕开放权重模型与领先闭源模型在基准测试上的差距，评估开放模型究竟落后多少，并讨论分数差距能否代表真实任务能力。现有材料未给出具体模型版本、测试集、分数或测算方法，因此无法独立验证其量化结论，也不能据此认定两者在所有工作负载上已经等同。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「比较口径」** 这里的“开放权重模型”指可下载参数的模型，而“专有模型”通常只能通过 API 使用；能力差距并不等同于成本、吞吐量或特定任务的实际效果。该文采用 Artificial Analysis Progress Index v1 统一不同模型的得分，并计算“发布时滞”：以开放权重模型发布当日的得分为基准，找出首个达到或超过该分数的专有模型，再用两个发布日期相差的天数衡量当时的落后幅度。

**「选型应转向任务级成本验证」** 对 AI 工程团队而言，选型不必只追逐闭源前沿模型的基准排名；一位社区用户报告，在美国服务商上使用 Deepseek Flash 1017 并命中缓存时达到每美元 1 亿 token、持续使用月成本约 7 美元，说明部分工作负载采用较旧或开放权重模型并配合护栏可能更经济，但这只是个人案例，不能外推为普遍性能结论。团队应按自身任务验证准确率、延迟和总成本，并计入输入、缓存命中与写入、推理及答案 token；Artificial Analysis 的成本指标也采用这种逐任务计价方式。

**「社区对“落后”的不同判断」** 讨论的主要分歧在于“落后”应按基准还是实用价值衡量：shermantanktop 认为配有护栏的两年前模型在特定任务上已完全够用，DCKing 则认为模型会针对基准优化，因而基准分数几乎无用。agnosticmantis 强调开放模型的创新（如 GRPO）也会反哺闭源实验室，gpt5 按其对近期性能曲线的判断给出约 6 至 7 个月的落后估计；syntaxing 则报告使用 DeepSeek Flash 1017 并结合缓存命中、按需切换 Kimi 或 GLM 的方式，显示实际性价比可能比追逐最高基准更重要。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open-Weight Models? | Sebastian Raschka, PhD</a></li>
<li><a href="https://sebastianraschka.com/blog/">Blog and Notes - Sebastian Raschka, PhD How Far Behind Are Open-Weight Models? A 2024-2026 Analysis Open-Weight Models Are 93 Days Behind. What Can They Do? Open-Weight Models Trail Closed-Source by 93 Days: Raschka&#x27;s ... With all the cryptography announcements today, I got curious ... How far behind are open models? — LessWrong</a></li>
<li><a href="https://artificialanalysis.ai/models">Comparison of AI Models across Intelligence, Performance , and Price</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#LLM benchmarks`, `#model distillation`, `#AI efficiency`, `#open-source AI`

---

<a id="item-tech-news-7"></a>
### [作者称：AI 代理将工程物理引擎流程从 89 步缩至 15 步](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

一名有 23 年硬件从业经历、从事机械与产品设计的工程师称，他于 4 月离开大厂后独自开发工程物理引擎，这是他的第一个真正的软件项目：LLM 编程代理将问题形式化为符号残差方程 R\(x\)=0，独立的确定性求解器负责数学运算和目标搜索。作者自述，整个过程经历 1,000 多个代理会话、累计约 30 万行代码，测试套件规模约为产品代码的 75%；到开发第二周，Fable 5.2 和 Carbon 4 等新一代模型让原有历时 5 个月、89 步的无状态流程大部分过时，他随后将其重构为 15 步并删除约 10 万行代码，同时称引擎覆盖新领域的能力也更强。这些规模、效率变化及“能力更强”的结论均来自作者的第一手报告，来源未提供独立测量、可复现实验或完整方法学，因此不能据此推断普遍生产率。

hackernews · James\_Stryker\_D · 12月4日 00:55 · [社区讨论](https://news.ycombinator.com/item?id=50754860)

**「代理模型能力跃迁的工程背景」** 该项目采用分层架构：LLM 将问题形式化为符号残差方程 R\(x\)=0，独立确定性求解器则负责全部数学计算与目标寻优，因此模型升级主要影响代理流程和脚手架，而不是求解器本身。Horizon 11 月 25 日的日报曾将过去一年编程代理的连续跃迁概括为从日常编码更可靠到“Fable 类模型”能够自主使用工具，这为作者所称新版前沿模型在开发第二周便淘汰其 89 步流水线多数环节提供了背景；但前者是个人经验汇编，后者也是单人项目自述，均不构成受控的普遍性能结论。

**「对代理开发流程的影响」** 据作者自述，前沿模型升级后的第二周就使其历时 5 个月、89 步的无状态代理流水线可缩减为 15 步，并删除约 10 万行代码，说明既有代理脚手架可能因模型能力提升而迅速失去价值。采用编码代理的团队因此需要预留重构和迁移成本，并保留足够的架构边界与测试保障；作者的测试套件规模约为产品代码的 75%，社区讨论者也报告，例行开发任务减少后，人类反而要承担更多架构取舍。

**「讨论焦点：决策负荷与旧脚手架价值」** fathermarz 和 kstenerud 认为，代理减少了重复编码，却把更多架构取舍与困难决策留给人；kstenerud 表示自己通过延后部分决策缓解这一负荷，但仍认为其强度存在上限。hologramofham 则质疑原有脚手架是否真是浪费，认为它可能为代理解决问题提供了必要上下文；binarymax 认为大量简单的业务流程和组件拼接岗位更直接面临自动化风险，这些属于评论者观点，而非已经证实的就业结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/24/llm-inflection-points/">2026-11-25 — LLM 与编程代理的一年三次拐点</a></li>
<li><a href="https://drawsolve.com/blog/building-with-ai">5 Months Building With AI — Both the Doomers &amp; Hype Crowd Are ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50754860">I quit big tech to build with AI | Hacker News</a></li>
<li><a href="https://news.ycombinator.com/item?id=50754860">I quit big tech to build with AI | Hacker News</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#LLM orchestration`, `#software architecture`, `#deterministic solvers`, `#engineering productivity`

---

<a id="item-tech-news-8"></a>
### [Cloudflare 计划 2027 年全面转向后量子密码](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 7.0/10

Cloudflare 宣布计划在 2027 年前全面转向后量子密码，但现有材料未解释“全面”的具体范围，也未说明协议、部署覆盖率或验证结果。因此，这应被视为一项尚未完成的迁移路线图，而不是已经交付并经独立验证的安全能力。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「前情背景」** “后量子”指采用能够抵抗量子计算机攻击的密码算法，而不是证明系统可以抵抗所有形式的 AI 辅助攻击。Cloudflare 称其推动后量子密码学已有近十年，原定于 2029 年实现全面迁移；此次将期限提前至 2027 年，意味着按计划比原方案提前两年完成部署。

**「客户需提前检查 TLS 兼容性」** Cloudflare 将其“全面后量子化”的目标从 2029 年提前至 2027 年；据报道，第二阶段将在 2027 年把 TLS 证书替换为量子安全的 Merkle Tree Certificates。依赖 Cloudflare TLS 的客户应检查客户端、代理和证书处理工具能否支持新的证书与握手链路，而不应把 2027 年目标视为已经完成的现状；现有资料也尚未明确“全面”具体涵盖哪些服务。

**「评论者质疑迁移依据与标准强度」** frostbyte64 援引一篇文章，质疑 NSA 与 IETF 的标准化流程是否会促成较弱密码；edstarch 则以“尚无实用量子计算机”和后量子算法可能被削弱为出发点，质疑立即迁移的必要性。beala 还追问 AI 密码分析是否构成不同于量子算法的独立威胁，而 neuwirth 认为 Cloudflare 的行动不应成为其他组织维持现状或将其营销化的理由；这些都是评论者提出的观点，并非已获证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/cloudflare-accelerates-full-shift-to-post-quantum-encryption-amid-ai-driven-cracking-fears-tls-certificates-to-be-replaced-with-quantum-safe-merkle-tree-certificates-in-2027">Cloudflare accelerates full shift to post-quantum encryption ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#cryptographic security`, `#infrastructure`

---

<a id="item-tech-news-9"></a>
### [Qwen4-35B-A3B 开源：多模态与百万词元上下文](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 7.0/10

12 月 4 日，千问团队在魔搭社区和 Hugging Face 开源 Qwen4-35B-A3B 模型权重，开发者可按 Apache 2.0 协议免费下载、部署和商用。该原生多模态模型采用混合专家架构，支持 100 万词元上下文，每次推理激活 30 亿个参数；“量化版本可在单张显卡上运行”是千问团队公布的说法。Artificial Analysis 页面显示其 Intelligence Index v5.0.2 得分为 25，低于社区列出的 Mistral Large 4（26）和 Qwen3.8-Flash-Next（28），实际表现仍需结合具体任务与部署环境评估。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**「混合专家架构与本地量化背景」** Qwen4-35B-A3B 采用混合专家架构，35B 是总参数规模，而每次推理仅激活约 30 亿参数，以较低计算开销承载较大的模型容量，并进一步支持百万词元上下文和原生多模态输入。11 月 24 日的 Horizon 日报曾报道，Nari Labs 为较早的 Qwen3.8-27B 提供约 10GB 的 3-bit、2.5-bit 和 2-bit GGUF 量化版本，表明 Qwen 模型的本地部署一直依赖量化压缩；此次 Qwen4 的单卡运行能力则是厂商声称，仍取决于具体量化格式与硬件环境。

**「对本地部署的影响」** Qwen4-35B-A3B 采用 Apache 2.0 协议开放权重，并为多模态、百万词元上下文场景提供了本地部署选项；千问团队称其量化版本可在一张显卡上运行，Unsloth 也已提供 GGUF 量化权重，便于开发者下载和接入。不过，Unsloth 页面显示该模型的基准结果仍在最终整理中，用户仍应针对自己的显卡和具体任务验证量化后的速度、显存占用与精度损失。

**「社区实测与反馈」** 一名用户报告称，在 RTX 6000 MaxQ 96GB 上使用 NVFP4 和 DFlash2 四通道、启用 1M 上下文时，模型达到 438 token/s，FP8 配置为 359 token/s，并支持视觉和视频；相关基准显示 NVFP4 的精度损失处于测量误差范围内。另一位用户对图像转 HTML 的效果印象深刻，但认为其复杂任务提示遵循能力不及 Qwen3.8-Flash-Next；社区还发现 Unsloth 已提供 GGUF 量化权重及量化分析图表。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF">2026-11-24 — NariQ：将 Qwen3.8-27B 压缩至约 10GB</a></li>
<li><a href="https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF">unsloth / Qwen 4 - 35 B - A 3 B - GGUF · Hugging Face</a></li>

</ul>
</details>

**标签**: `#large-language-models`, `#Qwen`, `#model-benchmarks`, `#local-inference`, `#multimodal-ai`

---

<a id="item-tech-news-10"></a>
### [Prelude 9B 发布开放训练全链路](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B 以 Apache 2.0 许可发布，定位为完整开放的欧洲语言模型；发布内容涵盖基础模型、退火前后检查点、中间检查点、训练数据、训练配置与代码，以及 Weights &amp; Biases（W&amp;B）训练日志和评测结果。其指令微调检查点仍待发布，现有材料也未提供具体架构或基准测试成绩，因此暂时无法判断模型能力及实际影响。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「Prelude 的“完全开放”范围」** OpenEuroLLM 将 Prelude 9B 称为该联盟的首个官方模型；与仅公开推理权重的做法不同，这次还发布基座模型、预退火与后退火检查点、中间检查点、训练数据及配置、训练代码、W&amp;B 日志和评测结果，指令微调检查点则仍待推出。模型卡称基座模型使用 10 万亿 token 训练，其中 80% 为英语、代码和数学内容，20% 为多语言内容，使研究者可以检查数据构成并追踪训练阶段。

**「研究与接入影响」** 对开放模型研究团队而言，这次发布把可审计、复现和续训所需的中间检查点及训练资源一并公开；社区引述发布说明称这些材料均采用 Apache 2.0，模型卡还披露基础模型训练量为 10T tokens，其中 80% 为英语、代码与数学，20% 为多语内容。实际接入方应按“实验性 9B 多语稠密基础模型”评估：社区引述的发布信息显示 instruct checkpoint 尚待发布，依赖聊天模板或指令微调的流程需要自行适配或等待后续版本。

**「社区评价」** 多位评论者将训练数据、数据准备与训练代码、检查点和训练日志全部公开视为其区别于仅开放权重模型的关键，并认可这种公开训练过程对复现研究的价值。另有评论者称 32B 后继模型即将推出并可监控训练进度，也有人质疑欧洲同类项目的实际影响和资助动机，并有人希望后续加入视觉模型；这些属于社区判断、计划或期待，并非已验证的发布结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM ... | OpenEuroLLM</a></li>
<li><a href="https://news.ycombinator.com/item?id=50749376">Prelude 9 B open European model | Hacker News</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude">openeurollm / prelude · Hugging Face</a></li>
<li><a href="https://openeurollm.eu/prelude">Prelude 9 B | OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM ... | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude">openeurollm / prelude · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model reproducibility`, `#European AI`, `#training transparency`

---

<a id="item-tech-news-11"></a>
### [Trainium3 登陆 InferenceX，外部销售计划明年启动](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 7.0/10

Amazon Trainium3 现已登陆 AWS 的 InferenceX，面向 AI 推理客户；SemiAnalysis 称其自测微基准显示每美元性能优于 NVIDIA GB300，但文中未提供完整测试配置与数据，因此该结论尚不能视为独立验证。Annapurna 还发布了 SRAM 型低延迟解码芯片 Trainium3SR，进入 Cerebras 和 Groq 等厂商主导的快速推理市场。Trainium3 对外销售目前仍是计划：Amazon 在 2026 年第三季度财报电话会上表示预计次年开始外部销售；Annapurna 则自 2025 年 12 月重组后改为直接向 CEO Andy Jassy 汇报。

rss · Semianalysis · 12月4日 04:01

**「此前的架构拆解与测试边界」** Horizon 的 11 月 28 日简报曾报道，SemiAnalysis 已拆解 Trainium3 在 InferenceX 上的推理架构：其核心是以 tile 为计算单元并配有 Descriptor Generation Engines（DGE），在 AWS 架构团队协助的测试环境中，小消息尺寸下可接近峰值 HBM 带宽。该报告同时指出，Trainium3 的单 token 成本和 p90 交互延迟能否领先 GB300 等方案取决于模型与工作负载，且测试并非独立认证；因此，本次新增的“每美元性能”比较仍应限定理解为特定推理微基准上的结论，而非对所有工作负载的普遍证明。

**「当前可用性与采购影响」** Trainium3 已登陆 InferenceX，AWS 基础设施用户可将其纳入推理硬件选项，但文中所称相较 GB300 的更高每美元性能仅来自该分析的微基准，仍应按实际模型与工作负载复测。Trainium3 对外销售尚未开始，Amazon 仅计划于 2027 年面向外部客户销售，因此当前不能将其视为可立即采购的商用芯片。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/trainium3-inferencex">2026-11-28 — SemiAnalysis 深度拆解 Trainium3 推理架构</a></li>
<li><a href="https://cryptobriefing.com/amazon-annapurna-trainium3-external-chip-sales/">Amazon prepares to sell Annapurna’s Trainium chips to outside ...</a></li>
<li><a href="https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna">The Everything Store Now Sells Annapurna Silicon</a></li>

</ul>
</details>

**标签**: `#Amazon Annapurna`, `#Trainium3`, `#AI accelerators`, `#AWS infrastructure`, `#hardware benchmarking`

---

<a id="item-tech-news-12"></a>
### [谷歌搜索全球推送 Gemini 4 Neon](https://x.com/Google/status/2128672364518887798) ⭐️ 7.0/10

谷歌于 12 月 4 日宣布，开始在全球 Google 搜索的 AI 模式中向 Google AI Pro 和 Ultra 订阅用户推送 Gemini 4 Neon。订阅用户可在模型下拉菜单中选择该模型，用于处理需要多步分析的较复杂问题。公告未提供架构细节、性能基准或与现有模型的对比，因此暂时无法量化其能力提升。

telegram · zaihuapd · 12月4日 05:52

**「既有发布基础」** Horizon 11 月 19 日的日报曾报道，谷歌已发布 Gemini 4 Neon，主打复杂软件工程、知识工作和科研工作流中的端到端执行，并向开发者、企业及 Google AI Pro/Ultra 订阅用户开放。此次变化是在该模型已有订阅资格的基础上，将其进一步接入全球搜索 AI 模式的模型选择器，而非首次发布该模型。

**「订阅用户可在 AI 模式中选用 Neon」** Google AI Pro 和 Ultra 订阅者现在可以在全球 Search AI Mode 的模型下拉菜单中手动选择 Gemini 4 Neon，用于处理需要多步分析的查询；这为付费用户提供了直接使用新模型的入口，但公告并未声称所有搜索或非订阅用户都会默认获得该能力。Google 称 Neon 能快速完成复杂软件工程、知识工作和科学工作流，但当前材料没有基准测试或独立验证，无法据此量化其相对旧模型的速度或质量提升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">2026-11-19 — 谷歌发布 Gemini 4 Neon，支持 100 万 token 上下文</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">Introducing Gemini 4 Neon - The Keyword</a></li>

</ul>
</details>

**标签**: `#Gemini 4 Neon`, `#Google Search`, `#AI Mode`, `#model rollout`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [Qwen4-35B-A3B 在 vLLM 的首日支持](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.4/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen4-35B-A3B 是 350 亿总参数、30 亿激活参数的多模态 MoE，另有 200 亿 N-gram 嵌入和 20 亿 MTP 模块，原生支持 1M-token 上下文；vLLM 首日覆盖 NVIDIA Blackwell/Hopper、AMD MI350X/MI355X 和 T-Head Zhenwu。作者称难点是在单卡容纳超长上下文，并避免小模型解码被 CPU、采样和内核启动开销主导。

**「方案」** 40 层中，30 层 Gated DeltaNet 只保存固定状态，10 层 QSA 才需要 KV cache；vLLM 用 NVFP4 将其缩至 BF16 的约 1/3.6，并把 20B N-gram 表放在 pinned host memory、由侧流预取所需行，因此作者报告单 GPU 的 1M 上下文 cache 约 8 GiB，而全 BF16 注意力约需 80 GiB。为削减每步约 4 ms 的固定开销，团队让 MTP 第 2、3 次草稿在 GPU 原地更新元数据后合为一个 CUDA graph 重放，并行化 top-k/top-p mask，并以 PDL 重叠短内核链。在单块 B300、FP8 检查点和 SPEED-Bench 提示下，作者自测单请求为 514 token/s、P50 TPOT 1.91 ms，4 并发为 336 token/s、2.81 ms，但该结果仅覆盖特定提示与采样设置。更关键的是，在 GB200 上，作者称开启 VLLM\_BATCH\_INVARIANT 后，vLLM rollout 与 Megatron-LM（mLite）在 10 步 DAPO 中实现 682,536 个 logprob 位点零位级不匹配，关闭时 4,096 个生成 token 的 97.8% 会发散；开启后仍保留 NVFP4 cache、FP8 indexer、MTP-3、前缀缓存和 CUDA graph，所列 RL rollout 工作负载吞吐为普通模式的 89.2%–92.7%。

**「启示」** 作者的核心结论是：Qwen4 的首日支持来自架构、存储与调度的协同，而非单一量化优化；vLLM 因而兼顾百万上下文和可复现 RL，但代价是约一成吞吐。

**标签**: `#vLLM`, `#Qwen4`, `#LLM inference optimization`, `#mixture-of-experts`, `#batch-invariant reinforcement learning`

---

<a id="item-tech-blog-2"></a>
### [AI 数学并非依赖蛮力](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月4日 00:00

**「背景」** 一种常见解释认为，AI 生成海量候选证明，再由 Lean（可自动检查形式化证明的语言）检验并碰巧命中；这种“蛮力搜索”叙事把 AI 描述成高速随机试错者。

**「方案」** Goedecke 认为，至少头条成果更符合另一流程：先用自然语言发现并写清证明，再把证明形式化验证。OpenAI 称其 8 月成果先整理成论文、之后才形式化；10 月的 ETH 反例于 16 日以自然语言发现、17 日才形式化，局部平滑猜想也在发现次日完成形式化。据 Buzzard 转述，Unit Distance 反例未用 Lean，形式化由另一团队一周后完成；Akhil Mathew 也先用 Sol 生成重要反例，再到 Fable 做 Lean 形式化。Anthropic 的黎曼猜想下界工作据称先非形式化讨论，再由 Claude 写成人类语言结果后形式化；公开子代理记录没有 Lean 或 Lean 代码，却有大量自然语言推理。不过作者也承认，闭门实验使证据有限且多为二手；DeepMind 的 AlphaProof 与 Harmonic 的 Aristotle 则确实采用形式搜索或混合方式。他认为 AI 会尝试多种人类式思路、目前尚未产出全新数学洞见，可能只是组合既有思想，但这仍不同于先生成海量形式候选再碰运气。

**「启示」** 因此，作者的结论是：Lean 更像事后验证器而非发现引擎，AI 数学至少不能被“蛮力候选”叙事轻易解释掉。

**标签**: `#AI-assisted theorem proving`, `#Lean formalization`, `#LLM reasoning`, `#proof discovery`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国签署法案放宽电力设施建设监管](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 8.0/10

美国总统特朗普签署《两党减负与就业法案》，放宽发电站、输电网和管道项目监管，缩短环境审查和许可时间，并原则上禁止政府事后干预已获批项目。法案还要求数据中心运营商承担全部输电费用；特朗普称美国将借此赶上中国。

telegram · zaihuapd · 12月4日 01:20

**「监管背景」** 《两党减负与就业法案》通过缩短环境审查和许可时间、原则上禁止政府事后干预，降低发电、输电和管道项目的监管负担；数据中心运营者须承担全部输电费用。特朗普称美国将借此赶上中国，但材料未提供中美建设进度或成本的可比数据。

**「影响」** 数据中心运营商须承担全部输电费用，其项目成本因此面临上升压力；发电、输电和管道开发商则可受益于更快的环境审查和许可流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theverge.com/policy/1048405/bipartisan-infrastructure-bill-baaja-passes-energy-data-centers">Congress passed a giant infrastructure bill | The Verge</a></li>
<li><a href="https://www.yahoo.com/news/politics/articles/senate-vote-bill-speed-permitting-020439514.html">Senate approves bill to speed up permitting reviews , force data ...</a></li>

</ul>
</details>

**标签**: `#美国能源政策`, `#电力基础设施`, `#监管放宽`, `#数据中心`, `#输电成本`

---