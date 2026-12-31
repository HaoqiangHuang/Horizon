---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 32 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [NIST Cryptographic Algorithm Transitions 后量子迁移时间表](#item-tech-news-1) ⭐️ 8.0/10
2. [美国五机构加速后量子密码迁移并设定禁用期限](#item-tech-news-2) ⭐️ 8.0/10
3. [Ladybird 发布 Windows Alpha 版](#item-tech-news-3) ⭐️ 7.0/10
4. [USB-C 的互操作与线缆识别难题](#item-tech-news-4) ⭐️ 7.0/10
5. [40C3：终端模拟器的转义序列与时序指纹](#item-tech-news-5) ⭐️ 7.0/10
6. [Qwen-Image-3.5 发布图像生成与编辑模型](#item-tech-news-6) ⭐️ 7.0/10
7. [小米发布 Xiaomi-Robotics-2 具身模型](#item-tech-news-7) ⭐️ 7.0/10
8. [中国首个 L2 辅助驾驶强制性国标将实施](#item-tech-news-8) ⭐️ 7.0/10
9. [nv-uefi-unlocker 解锁部分 RTX 40 系核心](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [市场监管总局规范外卖平台补贴行为](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NIST Cryptographic Algorithm Transitions 后量子迁移时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST 的“Cryptographic Algorithm Transitions”项目为遗留密码算法弃用和后量子密码采用设定迁移指南与时间线，影响需要更新安全软件和加密实现的开发者与组织。迁移重点是让 RSA、椭圆曲线等传统方案按阶段退场，并转向后量子算法，而不只是换用更大的曲线；现有材料描述的是迁移安排，并非算法已经完成替换，也没有提供独立测量的安全结果。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「迁移背景」** Horizon 的 12 月 5 日日报曾报道，NSA 建议相关机构依据 CNSA 2.0 尽快优先迁移至后量子密码，以应对量子计算威胁；该建议并不等于确认 ECC P-256 已被攻破。当前 NIST 的过渡页面则给出分阶段期限：2027 年底后禁用部分椭圆曲线，仅允许对既有受保护信息进行签名验证和密钥重算等遗留用途；2028 年底后，RSA 以及使用 P-384 和更大曲线的椭圆曲线密码将被列为弃用。

**「密码迁移的行动要求」** 组织现在需要盘点仍在使用的 RSA、ECDSA 和椭圆曲线密钥，并为 TLS、SSH、证书及代码签名制定后量子迁移计划。按该路线，相关公钥算法将在 2030 年后逐步弃用，并于 2035 年后被禁用；短期内可优先评估混合后量子密钥交换方案。

**「社区讨论」** 评论区最明显的分歧是期限是否足够紧迫：一名评论者转述，项目安排在 2028 年 12 月 31 日后弃用 RSA，以及基于 P-384 和更大曲线的椭圆曲线密码，并认为两年仍然太慢；这属于评论者对所引安排的评价。另一位用户询问现在生成 SSH 密钥和 JWT 应使用哪些算法，说明时间表尚未解决实际选型问题；另有关于 1 月中旬会有更具体公告的说法，但只是个人猜测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html">2026-12-05 — NSA 催促转向后量子密码，P-256 失陷传闻未获证实</a></li>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions/timelines">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://www.stingrai.io/blog/rsa-quantum-computing-threat-2026">Is RSA Quantum Safe? RSA -2048 and Q-Day Estimates 2026</a></li>
<li><a href="https://irmcon.com/blog/post-quantum-cryptography/">Post - Quantum Cryptography Migration | IRM Consulting &amp; Advisory</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#cryptographic migration`, `#cybersecurity`

---

<a id="item-tech-news-2"></a>
### [美国五机构加速后量子密码迁移并设定禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局（NSA）等五个政府机构于 12 月 30 日发布联合声明，呼吁加速迁往后量子密码，并点名 DSA、已弃用的 Diffie-Hellman 组、配对密码以及 P-256、Ed25519；声明称前三类最脆弱，需要立即缓解。NIST 同日更新指南，将小于 384 位的椭圆曲线算法标为弃用，并设定 2027 年 12 月 31 日后的禁用期限。指南还给出 RSA 等算法的分阶段退出安排：2028 年底后弃用，2032 年底后拟全面禁用，依赖这些算法的证书、协议和软件需据此规划替换。

telegram · zaihuapd · 12月31日 01:54

**「从迁移倡议到算法级期限」** Horizon 12 月 5 日的日报曾报道，NSA 已建议相关机构尽快优先实施 CNSA 2.0 后量子密码标准，但当时并未确认 P-256 已被攻破。此次五机构联合声明与 NIST 更新在此基础上进一步明确算法范围和禁用期限，包括除 P-384、P-521 外的素域椭圆曲线（如 P-256、Ed25519）将于 2027 年 12 月 31 日后禁用。

**「密码迁移的时间表影响」** 联邦机构及其技术供应商需要立即盘点证书、协议和密码组件对 DSA、已弃用的 Diffie-Hellman 组、配对密码、小于 384 位的椭圆曲线算法及 RSA 的依赖，并安排替换或升级；NIST 已要求组织现在应用后量子密码标准，以应对 2027 年 12 月 31 日后的椭圆曲线算法禁用期限，以及 RSA 在 2028 年底弃用、2032 年底全面禁用的安排。面向联邦市场的产品、服务和协议开发者应将这些期限纳入量子就绪路线图；这些要求首先适用于联邦机构，并非所有非联邦系统会自动在同一天禁用相关算法。

**「社区关注算法范围与合规影响」** Hacker News 用户 LawnGnome 认为此次并非简单重复此前公告，而是提供了按算法类别划分的更具体官方指引；minimaltom 则指出对 Diffie-Hellman 和配对密码的强调比以往更集中。另有评论者 alhirzel 提出尚未解答的问题：这些安排将如何影响涉及 NIST 800-171 和 CMMC 2.0 的 FIPS 要求；“相关弱点已被主动利用”只是评论者的推断，不能视为联合声明已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html">2026-12-05 — NSA 催促转向后量子密码，P-256 失陷传闻未获证实</a></li>
<li>USG Follow-Up Joint Statement on Post-Quantum Cryptography &gt; National Security Agency/Central Security Service &gt; Press Release View</li>
<li>USG Follow-Up Joint Statement on Post Quantum Cryptography | NIST</li>
<li><a href="https://www.nist.gov/pqc">Post-quantum cryptography | NIST</a></li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/ipd">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC Post-Quantum Cryptography | CSRC NIST Report Provides Guidelines for Transition to Post ... Transition to Post-Quantum Cryptography Standards NIST IR 8547 Post Quantum Cryptography Migration Timeline Guide NIST IR 8547 Final: Post-Quantum Deadlines Become Vendor ...</a></li>

</ul>
</details>

**标签**: `#后量子密码`, `#密码迁移`, `#NIST`, `#网络安全`, `#政府标准`

---

<a id="item-tech-news-3"></a>
### [Ladybird 发布 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird 已发布 Windows Alpha 版，将其独立于 Chromium 的浏览器引擎带到 Windows 桌面平台。Windows 用户现在可以试用这一新引擎，开发者也可将其作为桌面应用嵌入式渲染后端的候选方案。它仍处于 Alpha 阶段，早期体验暴露出重度 Canvas 和 WebAssembly 场景的性能差距及较高内存占用风险，尚不能据此认定它能稳定替代 Chrome。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「跨平台扩展背景」** Ladybird 此前已在 macOS 和 Linux 上提供桌面构建，此次 Windows alpha 是将同一套浏览器引擎扩展到 Windows，而不是引入另一套独立实现。Windows 原生构建从 2026.53.0 开始提供，使用 Direct3D 绘制页面、由 GPU 解码视频，并让网页内容在沙箱中运行，显示其沿用了既有引擎并针对 Windows 图形与安全机制进行了适配。

**「对开发者与用户的影响」** Windows 开发者现在可以评估 Ladybird 作为嵌入式渲染后端；支持者称其 API、较小的运行时和许可证适合此类用途，并期待出现类似 Electron、Tauri 的封装方案。不过，Alpha 状态及社区反馈的性能、内存问题意味着采用者应先测试目标网站和资源占用，不能直接假定其与 Chromium 后端等效。

**「社区反馈」** Rezo 认为 Ladybird 是首个“非 Chromium 且很适合嵌入”的引擎，并称已在 tgk.dev 中用它作为终端图形框架的渲染后端；另一位 macOS 用户则报告重度 Canvas 页面略慢于 Chrome，某个 WebAssembly 乐器延迟多约 50–100 毫秒。另一位用户测得空载约 112MB、打开 Google 后 204MB、播放 YouTube 后 570MB、打开 5–6 个重型站点时约 1.5GB，但关闭重型站点后降至约 180MB；这些数字属于个人体验，而非独立基准测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>

</ul>
</details>

**标签**: `#Ladybird`, `#browser engines`, `#Windows`, `#web platform`, `#alpha software`

---

<a id="item-tech-news-4"></a>
### [USB-C 的互操作与线缆识别难题](https://chuck.is/usb-c/) ⭐️ 7.0/10

这篇技术文章深入拆解了 USB-C 在设备互操作、USB Power Delivery（USB PD）合规性和线缆能力识别上的复杂性，面向需要解释 USB-C 设备为何仍会充电失败的技术读者。文章并未宣布新标准或新产品，而是说明接口外形统一后，兼容问题仍可能来自设备、充电器与线缆的能力组合。其讨论涵盖供电协商、线缆支持模式及能力检测工具，核心提醒是仅有 USB-C 接口并不能证明设备之间可以互操作或正常供电。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「USB-C 兼容性的技术前提」** USB-C 的实际可用性不只取决于接口形状，还取决于设备、线缆和充电器是否正确配合 USB Power Delivery。此前 Horizon 的《Embracing USB-C》摘要以一台非合规的 USB-C 供电交换机为例：由于另一端缺少相关电阻，交换机无法获得电力；本次文章则进一步梳理了设备兼容性、充电合规和线缆能力识别等问题。

**「实际影响：兼容性仍需逐项验证」** USB-C 统一接口并不意味着所有设备、充电器和线缆都能自动互通，因为 USB PD 功率需要由连接双方协商；评论中还出现了部分廉价设备无法从合规 PD 充电器充电的实例。采购和部署时应验证完整的“设备＋充电器＋线缆”组合，而不能只看接口形状；Android GMS 规则虽要求 2019 年起发布的新设备与合规 USB-C 充电器完全互操作，但实际产品仍可能因实现或线缆能力出现差异。

**「评论者分享兼容故障与检测工具」** 多名评论者认为，USB-C 只是把复杂度从物理插口不匹配推进到了更难诊断的静默失败；其中一名用户还称，一些廉价 USB-C 设备无法接受符合 PD 的充电器，并认为问题与两只电阻有关。另有评论者表示，经过逐项查证后，统一使用同一套充电器和线缆仍能带来便利，并推荐 macOS 工具 WhatCable 和 Linux 工具 usbeehive 检测线缆能力；这些属于评论者经验和工具建议，并非独立测试结论。

<details><summary>参考链接</summary>
<ul>
<li>Embracing USB-C | Chuck Carroll</li>
<li><a href="https://superuser.com/questions/1555007/does-usb-c-power-delivery-also-support-data-transfer">usb c - Does USB C Power Delivery also support data... - Super User</a></li>
<li><a href="https://www.slashgear.com/googles-android-gms-rule-flex-for-usb-c-standard-fast-charging-08594595/">Google&#x27;s Android GMS Rule Flex For USB - C Standard Fast Charging</a></li>

</ul>
</details>

**标签**: `#USB-C`, `#USB Power Delivery`, `#hardware interoperability`, `#charging standards`

---

<a id="item-tech-news-5"></a>
### [40C3：终端模拟器的转义序列与时序指纹](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

这场 40C3 演讲展示了终端指纹识别方法：向终端发送数 KB 精心构造的转义序列，并利用 Unicode 字符宽度处理、光标位置报告（CPR）自动响应延迟等行为差异，尝试识别终端模拟器并推断用户的软件环境。该方法尤其针对不会主动报告自身型号的终端，其效果依据不同模拟器对查询的细微实现差异。现有的摘要和评论材料未给出识别准确率、适用终端范围或指纹代码的公开发布时间，因此尚不足以证明该方法能在任意环境中稳定工作。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 这项工作将终端环境与浏览器指纹作类比，并指出终端的信任模型仍不成熟：\`TERM=xterm-256color\` 等环境变量只能概括部分能力，终端对转义序列的实际响应才可能区分具体实现。其可观察信号包括 Unicode 字符宽度、光标位置报告的响应延迟以及终端的 answerback；相关介绍称，这些响应可能暴露终端版本、字体甚至用户名。

**「实际影响」** 对 SSH、远程聊天及其他与终端交互的服务，维护者应将终端行为视为可识别信号，而不能当作匿名的“普通终端”数据：讨论者称，Unicode 宽度测量和光标位置报告的响应延迟能够区分不主动自报型号的终端，另有 Hacker News 参与者报告其指纹服务实际依赖 TCP、SSH 与终端之间的时序差异。服务若不需要识别终端，应避免发送专门的探测序列或记录相关时序；确需适配字体或终端能力时，宜让用户显式选择，而非仅凭启发式探测自动判定。

**「社区观点」** 评论者 jquast 表示自己已研究这一主题数年，称即使终端不主动自报身份，也可通过 Unicode 宽度测量加以区分，而 CPR 自动响应时间还能指示具体模拟器。nuc1e0n 质疑自动检测 256 位或 24 位 ANSI 能力的可靠性与必要性，认为应让用户自行选择显示效果；icecheese 则提出字体识别对 Durdraw 将 Unicode 艺术准确导出为 PNG 或动态 GIF 具有实际价值。

<details><summary>参考链接</summary>
<ul>
<li>Fingerprinting the Terminally Online: Lies, Damned Lies, and TERM=xterm-256color - media.ccc.de</li>
<li>Fingerprinting the Terminally Online: Lies, Damned Lies | Tech Bytes</li>
<li><a href="https://news.ycombinator.com/item?id=51118740">Fingerprinting the Terminally Online : Lies, Damned... | Hacker News</a></li>

</ul>
</details>

**标签**: `#terminal-emulators`, `#fingerprinting`, `#escape-sequences`, `#unicode`, `#privacy`

---

<a id="item-tech-news-6"></a>
### [Qwen-Image-3.5 发布图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen 于 12 月 30 日发布 Qwen-Image-3.5，覆盖文生图、图生图和多轮图像编辑。官方称，该模型经过 100 轮以上编辑仍能保持像素级一致，最多可参考 10 张图片，并原生输出 RGBA 透明图像及渲染数十种语言。API 输入价格为每张 0.008 美元，1K 与 2K 同价；输出价格为 1K 每张 0.012 美元、2K 每张 0.024 美元。目前公开信息未提供模型架构、基准测试、独立效果验证以及开源或许可证情况。

telegram · zaihuapd · 12月30日 09:56

**「同类能力背景」** 作为同期能力参照，Horizon 的 12 月 9 日摘要记录，Google 的 Nano Banana 3 已宣称改善多轮与主体一致性，并支持透明背景和自定义字体；11 月 10 日摘要则记录，字节跳动的 Seedream 5.5 支持最多 100 轮连续编辑并原生生成透明通道素材。Qwen-Image-3.5 并非延续上述产品，而是进一步将长轮次一致性、RGBA 输出和多参考图整合到同一模型并提供 API 定价；但其“100 轮以上保持像素级一致”仍是官方说法，尚缺独立效果验证、架构说明、许可证和基准测试。

**「对开发者的直接影响」** 素材制作与自动化流水线团队可通过同一个 Qwen-Image-3.5 API 完成文生图、图生图和多轮编辑，并直接获得 RGBA 透明图像；需要合成多个素材的流程最多可提供 10 张参考图。调用成本应按输入每张 0.008 美元、输出 1K 每张 0.012 美元及 2K 每张 0.024 美元预算；由于长轮次一致性仍是官方声明，缺少独立效果验证，上线前应使用自身素材进行回归测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/">2026-12-09 — Google 发布 Nano Banana 3 图像模型</a></li>
<li><a href="https://seed.bytedance.com/zh/blog/%E7%94%9F%E6%88%90%E6%9B%B4%E7%9C%9F%E5%AE%9E-%E7%99%BE%E8%BD%AE%E7%BC%96%E8%BE%91%E6%9B%B4%E7%A8%B3%E5%AE%9A-seedream-5-5-%E5%8F%91%E5%B8%83">2026-11-10 — Seedream 5.5 发布，支持百轮连续编辑</a></li>
<li><a href="https://platform.qianwenai.com/docs/models/qwen-image-3-5">qwen-image-3.5 - 千问AI平台</a></li>
<li><a href="https://platform.qianwenai.com/pricing/api">API 定价 - 模型按量付费价格 - 千问AI平台</a></li>

</ul>
</details>

**标签**: `#Qwen`, `#图像生成`, `#图像编辑`, `#生成式AI`, `#多模态模型`

---

<a id="item-tech-news-7"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布面向真实工业场景的具身模型 Xiaomi-Robotics-2，并称其为首款“真实场景开箱即用”的具身模型；在 48 项开放任务评测中，该模型的平均任务进度为 78.1%，成功率为 54.2%。在小米汽车工厂拆料箱工位，模型驱动两台机器人连续自主作业 20 小时并折叠 3,294 个料箱；小米还宣称，使用五分之一微调数据即可达到上一代使用全量数据的表现，并计划开源模型及提供 API 服务。上述性能与“国内首个”定位均来自小米自述，来源尚未提供技术细节或独立验证。

telegram · zaihuapd · 12月30日 11:40

**「代际背景」** 此次发布承接小米此前的 Xiaomi-Robotics-1；小米 Robotics 官网称，针对训练中未见的真实场景，Robotics-1 的成功率可经“可编辑演示”方法由 11.1% 提升至 82.2%。本次“用五分之一微调数据达到上一代全量数据表现”是小米给出的代际对比，来源尚未提供两代模型采用相同任务和评测协议的技术细节。

**「对机器人落地的影响」** 对计划在真实工位部署机器人的团队，Xiaomi-Robotics-2 展示了更具体的数据效率依据：小米称其仅用上一代全量数据五分之一的微调数据即可达到上一代表现，并在拆料箱工位驱动两台机器人连续自主作业 20 小时、折叠 3,294 个料箱；这些结果仍主要是厂商自述。模型全面开源和 API 服务目前仍属计划，开发者不宜将其视为已可直接集成的接口，接入前应核查正式开源时间、许可证、API 规范及评测结果能否复现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://robotics.xiaomi.com/">Xiaomi Robotics</a></li>
<li><a href="https://github.com/XiaomiRobotics/Xiaomi-Robotics-2">XiaomiRobotics/Xiaomi-Robotics-2 - GitHub</a></li>
<li><a href="https://news.qq.com/rain/a/20261230A0BXQQ00">小米发布并开源 新一代通用机器人基座模型 Xiaomi-Robotics-2</a></li>
<li><a href="https://cj.sina.com.cn/articles/view/7096020433/1a6f4add106801u0vh">小米发布Xiaomi-Robotics-2，雷军称将开源并提供API_新浪财经</a></li>

</ul>
</details>

**标签**: `#具身智能`, `#机器人`, `#AI模型`, `#工业自动化`

---

<a id="item-tech-news-8"></a>
### [中国首个 L2 辅助驾驶强制性国标将实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局于 2026 年 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）将于 2027 年 1 月 1 日起实施，这是我国首个针对 L2 级组合驾驶辅助的强制性国家标准。标准按功能将相关系统划分为基础单车道、基础多车道和领航驾驶辅助三类，并对驾驶员状态检测、人机交互、系统与驾驶员责任边界以及数据记录作出规定。试验场景纳入施工区域识别与响应、环岛通行等国内典型道路场景，为相关整车和系统开发、测试验证及合规工作提供统一要求。报道未披露具体技术指标和实施细则，因此目前能够确认的是标准分类、关键安全要求与生效时间，尚不能据此判断各类系统的具体性能门槛。

telegram · zaihuapd · 12月30日 13:38

**「L2 组合驾驶辅助的监管前提」** L2 组合驾驶辅助仍以驾驶员持续观察并随时接管为前提，不等同于由系统独立完成驾驶的自动驾驶。GB 47955—2026 将领航、基础单车道和基础多车道三类系统分别纳入安全要求，并规定同一型式判定及相应的检验、试验方法。

**「L2 系统开发与测试需按强制国标调整」** 对车企、供应商和测试机构而言，GB 47955—2026 将 L2 组合驾驶辅助纳入统一强制约束，相关产品和测试流程需要围绕三类功能完善驾驶员状态检测、人机交互、施工区域与环岛等场景响应以及数据记录，并自 2027 年 1 月 1 日起按标准执行；具体适用范围和过渡安排仍以实施文件为准。报道指出，此前相关单车道、多车道辅助驾驶主要依据推荐性标准，因此新国标预计将压缩车企安全策略、交互逻辑不一致以及夸大宣传和功能注水的空间，消费者也应核查车辆是否符合 GB 47955—2026，而不能仅凭“L2”标签判断系统能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jxt.hubei.gov.cn/bmdt/rdjj/202607/t20260713_5975299.shtml">jxt.hubei.gov.cn/bmdt/rdjj/202607/t20260713_5975299.shtml</a></li>
<li><a href="https://www.hnbzw.com/Standard/StdDetail.aspx?ekdHR4nH7qpOntcQPOPON+mEQafHG7/J">【标准信息】 GB 47955 - 2026 -湖南省标准信息公共服务平台</a></li>
<li><a href="https://news.qq.com/rain/a/20260706A03OIJ00">news.qq.com/rain/a/20260706A03OIJ00</a></li>
<li><a href="https://www.chinanews.com.cn/cj/2026/07-02/10651093.shtml">chinanews.com.cn/cj/ 2026 /07-02/10651093.shtml</a></li>

</ul>
</details>

**标签**: `#L2辅助驾驶`, `#强制性国家标准`, `#自动驾驶安全`, `#驾驶员监测`, `#智能网联汽车`

---

<a id="item-tech-news-9"></a>
### [nv-uefi-unlocker 解锁部分 RTX 40 系核心](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 开源工具 nv-uefi-unlocker 据称可在 UEFI 阶段临时修改寄存器，解除部分 RTX 40 系显卡被软件屏蔽的计算核心，无需硬件改卡或刷写 VBIOS，断电后即可恢复原厂状态。转述的社区实测称，移动版 RTX 4050 可增加 20% 核心、达到 3072 个，跑分提升 13%；RTX 4080 据称可追平 4080 Super，RTX 4090 的核心数则可增至 16896 个。该工具需要调整安全启动设置，且无法绕过物理熔断或改变显存规格；目前消息来自 Telegram 对 Tom&\#x27;s Hardware 的转述，具体适用范围和性能数据仍需独立验证。

telegram · zaihuapd · 12月31日 00:00

**「固件软锁与 UEFI 预驱动」** “开核”可行的前提是计算单元并未从硬件中被移除，而是被 GPU 初始化固件以软锁方式限制；nv-uefi-unlocker 的 UEFI 预驱动会在操作系统加载前修改这些限制，其作用点并非刷写 VBIOS。项目 README 将支持范围写作 RTX 16/20/40 系并提示存在“silicon lottery”，第三方报道则说明同类 UEFI 工具也用于解除 RTX 20/30/40 系的张量性能限制；因此，核心数能否增加仍取决于具体型号及其固件限制，并非该系列所有显卡都可复现。

**「用户影响与使用限制」** 对核心被软屏蔽且兼容的 RTX 40 系显卡用户，nv-uefi-unlocker 可在本次启动中恢复 CUDA 核心：据社区测试，RTX 4050 笔记本版由 2,560 个核心增至 3,072 个，图形测试成绩提高约 13%；RTX 4080 可恢复至 10,240 个核心，与 RTX 4080 Super 相同。使用者需要修改 UEFI 启动环境并调整 Secure Boot（安全启动）设置；断电后核心会恢复锁定状态，而且该工具无法绕过物理熔断或增加显存，因此它主要是可逆的临时性能尝试，并不适用于所有 RTX 40 系型号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin / nv - uefi - unlocker : UEFI pre-driver NVIDIA...</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/README.en.md">nv - uefi - unlocker /README.en.md at main...</a></li>
<li><a href="https://www.siliconreport.com/open-source-uefi-tool-unlocks-nvidia-gpu-tensor-performance">Open-source UEFI tool unlocks Nvidia GPU tensor performance</a></li>
<li><a href="https://innovative-production.jp/en/news/nv-uefi-unlocker-rtx40-cuda-cores-4080-super-4050-guide">nv-uefi-unlocker Re-Enables RTX 40 CUDA Cores Without Flashing</a></li>
<li><a href="https://www.ma-no.org/en/news-and-events/technology/nv-uefi-unlocker-activates-hidden-cuda-cores-in-rtx-40">nv-uefi-unlocker activates hidden CUDA cores in RTX 40</a></li>

</ul>
</details>

**标签**: `#RTX 40系列`, `#GPU硬件`, `#UEFI`, `#开源工具`, `#计算核心解锁`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [市场监管总局规范外卖平台补贴行为](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 7.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，明确平台不得强制或变相强制商家参加补贴，也不得要求商家或外卖骑手承担补贴成本；开展补贴须至少提前 7 日公开补贴金额、类型和起止时间等规则。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 外卖平台补贴通常通过红包、满减、价款减免或返现降低实际交易价格；监管部门认为“拼补贴、拼价格、控流量”可能损害经营者、骑手和消费者利益，挤压实体经济并加剧行业非理性竞争。

**「商家与骑手成本负担受限」** 外卖平台内的商家和骑手不得被强制或变相强制承担补贴成本，平台还须至少提前 7 日公开补贴金额、类型和起止时间，以减少成本转嫁并约束排挤性补贴。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://www1.xinhuanet.com/fortune/20261230/6131723618c849df9c924a5dd217a821/c.html">市场监管总局关于发布外卖平台补贴行为规范十条的公告-新华网</a></li>
<li><a href="https://www.cnfin.com/gs-lb/detail/20261230/4516045_1.html">市场监管总局关于发布外卖平台补贴行为规范十条的公告 - 中国金融信息...</a></li>

</ul>
</details>

**标签**: `#外卖平台`, `#补贴监管`, `#反垄断`, `#平台经济`

---