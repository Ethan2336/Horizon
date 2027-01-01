---
layout: default
title: "Horizon Summary: 2027-01-02 (ZH)"
date: 2027-01-02
lang: zh
---

{% raw %}
> 从 26 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [nv-uefi-unlocker：UEFI 预驱动解锁 NVIDIA GPU](#item-tech-news-1) ⭐️ 8.0/10
2. [Grok 5 与 River-1-Base 同日发布，披露万亿级参数与训练算力](#item-tech-news-2) ⭐️ 8.0/10
3. [Hugging Face speech-to-speech 登上 GitHub 每日趋势榜](#item-tech-news-3) ⭐️ 7.0/10
4. [NVIDIA 开源 SkillEvaluator，用于评估 AI 智能体技能与插件](#item-tech-news-4) ⭐️ 7.0/10
5. [微软 TRELLIS.3 项目页上线，模型权重暂未开放](#item-tech-news-5) ⭐️ 7.0/10
6. [Travis CI 托管平台将于 2027 年 6 月 30 日后停用](#item-tech-news-6) ⭐️ 7.0/10
7. [unkernel：将 Linux 内核编译为 WebAssembly](#item-tech-news-7) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [nv-uefi-unlocker：UEFI 预驱动解锁 NVIDIA GPU](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

GitHub 上的开源项目 physicsdolphin/nv-uefi-unlocker 提供一套用 Rust 编写的 UEFI 预驱动 NVIDIA GPU 解锁工具，面向 Windows、Linux、Hackintosh 及其他 EFI 启动系统，用于开启 SS、Resizable BAR 和调整 GPC/TPC 等配置。项目说明给出的处理链为 SEC2 scrubber → FWSEC/WPR2 → 签名 Booter → 通用任意 PLM 攻击 falcgen-payload，并称已在多数 RTX 20/30/40 与 GTX 16 系列显卡上验证；这些验证属于项目方的陈述，而非独立测试结果。该仓库正在 GitHub 日趋势榜上，页面显示 9,405 个星标、当天新增 1,568 个星标。

github · physicsdolphin · 1月1日 22:26

**「背景」** UEFI 预驱动阶段位于固件初始化之后、操作系统显卡驱动接管之前，可在系统启动前对 GPU 固件或配置状态进行操作。项目 README 将流程列为 SEC2 scrubber、FWSEC/WPR2、签名 Booter 和通用任意 PLM 攻击 falcgen-payload 四步；检索到的项目页面还称工具可从 U 盘启动，解锁后进入 Windows、Linux 或任意操作系统，无需刷写 VBIOS，且断电后恢复原状。

**「影响」** 对使用已列明型号的用户，这提供了一种在操作系统显卡驱动加载前开启 Resizable BAR、SS 或调整 GPC/TPC 的途径；兼容性应严格按项目的验证范围判断，多数 RTX 20/30/40 与 GTX 16 之外型号并未被作者声称已验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/README.en.md">nv - uefi - unlocker /README.en.md at main...</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/tree/main">GitHub - physicsdolphin/nv-uefi-unlocker: UEFI pre-driver ...</a></li>

</ul>
</details>

**标签**: `#UEFI`, `#NVIDIA GPU`, `#firmware unlocking`, `#Rust`, `#systems programming`

---

<a id="item-tech-news-2"></a>
### [Grok 5 与 River-1-Base 同日发布，披露万亿级参数与训练算力](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 8.0/10

2026 年最后一天，SpaceX Super Intelligence 发布 Grok 5，新公司 River 同时发布 River-1-Base，两者都罕见地公开了训练算力与架构细节。Grok 5 是 1.8 万亿参数的循环 Transformer（looped transformer），用 100 万亿 token 训练，基于其新 C++ 栈在 22 万块 NVIDIA GPU 上耗时 11 天完成；Artificial Analysis 给出 60 分，与 Gemini 4 Neon 持平、落后于 OpenAI 与 Anthropic 的最强模型，但比 SpaceX 此前最强的 Grok 4.7 高 25 分。River-1-Base 是 2.66 万亿参数的开源权重模型（每 token 激活 52.8B、1M 上下文），由 4 人团队约 60 天在 NVIDIA GB300 上训练完成，全程约 138 万 GB300 GPU 小时，按示例 5.45 美元/小时市价折算约 750 万美元。Simon Willison 已在 Grok Build 中拿到 Grok-5 测试版权限，但尚未试用 River-1，在等它出现在 OpenRouter 上，最好是 instruct 调优变体。

rss · Simon Willison · 12月31日 23:33

**「背景」** 循环 Transformer 让同一组权重在网络中重复使用多个步骤，而不是为每一层配置独立参数，这使得模型能在不按比例增加参数量的前提下加深有效计算；Grok 4.7 则一直是 SpaceX Super Intelligence 此前最强、也是此次比较的基准线。据 TestingCatalog 报道，Grok 5 以闭源测试形式开放给 Ultra 用户，主打编程与工程场景，Willison 的访问权限正来自这一渠道。

**「影响」** River-1-Base 以预训练 base 模型而非 instruct 调优版本发布，Willison 因此表示要等 OpenRouter 上的 instruct 变体才打算试用；而对想自行部署的团队，Hugging Face 上约 5.32 TB 的权重需要相应的存储与多卡环境，其开放权重许可还要求任何下游模型名称中明确带有“River”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.testingcatalog.com/spacexsi-launches-grok-5-in-closed-beta-and-ultra-users/">SpaceXSI launches Grok 5 in beta for coding and engineering</a></li>
<li><a href="https://kie.ai/blog/what-is-river-1-base">What Is River-1-Base? 2.66T Params, 1M Context - kie.ai</a></li>

</ul>
</details>

**标签**: `#Grok 5`, `#frontier models`, `#model training`, `#AI benchmarks`, `#looped transformers`

---

<a id="item-tech-news-3"></a>
### [Hugging Face speech-to-speech 登上 GitHub 每日趋势榜](https://github.com/huggingface/speech-to-speech) ⭐️ 7.0/10

Hugging Face 的开源 Python 工具包 speech-to-speech 出现在 GitHub 每日趋势榜上，页面显示其累计获得 14,711 颗星，当天新增 225 颗星。仓库的描述为“Build voice agents with open-source models”，面向希望用开源模型构建语音代理的开发者。此次仅被列为趋势仓库，来源没有公布新版本、功能更新或发布计划，因此不能据此判断项目发生了技术变更。

github · huggingface · 1月1日 22:26

**「背景」** 根据项目页面，用户可以通过 pip 安装 speech-to-speech；安装后，用户在本地说话并停顿，助手就会通过扬声器回应（tool-1-1）。另有第三方项目介绍称，该仓库通过 WebSocket 和 WebRTC 支持 OpenAI Realtime 协议，因此为现有 OpenAI Realtime API 开发的客户端无需修改即可连接本地服务器（tool-1-2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/huggingface/speech-to-speech">GitHub - huggingface / speech - to - speech : Build voice agents with...</a></li>
<li><a href="https://trend.ondo.sh/github/r/huggingface--speech-to-speech/en.html">Run a local voice conversation agent with open - source models ...</a></li>

</ul>
</details>

**标签**: `#open-source`, `#voice-agents`, `#speech`, `#huggingface`, `#python`

---

<a id="item-tech-news-4"></a>
### [NVIDIA 开源 SkillEvaluator，用于评估 AI 智能体技能与插件](https://github.com/NVIDIA/SkillEvaluator) ⭐️ 7.0/10

NVIDIA 的 SkillEvaluator 是一个用 Python 编写的开源框架，用于系统评估 AI 智能体技能和插件，其 GitHub 仓库当前显示 5,804 个星标并出现在每日热门榜单中。按仓库说明，它提供质量门禁、安全扫描、运行框架兼容性检查、语义重叠检测、合成评测数据集生成，以及衡量技能如何影响智能体行为的实时评估，并附带可复用的 CI 模板。上述能力来自项目仓库的自述，现有材料未提供独立评测结果或生产部署证据。

github · NVIDIA · 1月1日 22:26

**「背景」** 项目采用分层评估流程：先做质量检查，再比较启用与不启用某项技能时的运行结果，从而把静态质量判断与技能是否真正改变智能体行为的判断分开。

**「影响」** 对维护智能体技能或插件仓库的团队来说，可复用 CI 模板将质量和安全检查移到合并前自动执行，团队不必自己维护评测代码，但需要把模板接入现有 CI 流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/NVIDIA/SkillEvaluator">NVIDIA / SkillEvaluator : Multi-tier framework for evaluating AI agent ...</a></li>
<li><a href="https://github.com/NVIDIA/SkillEvaluator/blob/main/README.md">SkillEvaluator /README.md at main · NVIDIA / SkillEvaluator · GitHub</a></li>
<li><a href="https://github.com/NVIDIA/SkillEvaluator">NVIDIA / SkillEvaluator : Multi-tier framework for evaluating AI agent ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#evaluation`, `#security scanning`, `#CI/CD`, `#open source`

---

<a id="item-tech-news-5"></a>
### [微软 TRELLIS.3 项目页上线，模型权重暂未开放](https://microsoft.github.io/TRELLIS.3/) ⭐️ 7.0/10

微软已上线 TRELLIS.3 项目页，将其作为 TRELLIS 图像转 3D 生成模型系列的新一代版本。该页面目前没有提供可下载的模型权重，因此用户还无法直接部署或复现这一代模型。相关讨论主要围绕现有 3D 建模、游戏资产和 3D 打印工作流展开，而非对新模型的直接测试。

hackernews · lasajar · 1月1日 17:06 · [社区讨论](https://news.ycombinator.com/item?id=51148915)

**「背景」** TRELLIS 是微软的图像转 3D 生成模型系列；初代项目页展示了从图像生成的 3D 资产，其外观与几何分别由 3D 高斯和网格渲染，TRELLIS.2-4B 已在 Hugging Face 上提供。TRELLIS.3 的 GitHub 页面则将其描述为可在推理时组合几何操作的统一 3D 生成模型，并注明预训练权重发布需经批准，目前配置文件仅描述网络架构。

**「影响」** 对已把 TRELLIS 2 纳入生产流程的团队来说，TRELLIS.3 目前不能作为可下载依赖接入，现有管线也不会因为项目页上线而立即升级，仍需沿用旧版权重或其他工具，直到新权重实际发布。

**「社区讨论」** 有开发者报告，自己用 TRELLIS 2 构建从图像生成游戏皮肤、再以多段动画视频做骨骼映射的流程，并称可适配不同身体结构；另一位开发者提醒，原始 3D 生成模型若缺少低多边形处理等工作流，结果常有偏差或面数过高，未必能达到游戏可用标准。还有用户分享了用 AI 生成模型制作圣诞玩具部件和带名字的餐巾架并打印成品的经验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/microsoft/TRELLIS.3">GitHub - microsoft / TRELLIS . 3 · GitHub</a></li>
<li><a href="https://microsoft.github.io/TRELLIS/">TRELLIS : Structured 3 D Latents for Scalable and Versatile...</a></li>
<li><a href="https://huggingface.co/microsoft/TRELLIS.2-4B">microsoft / TRELLIS .2-4B · Hugging Face</a></li>

</ul>
</details>

**标签**: `#3D generation`, `#image-to-3D`, `#generative AI`, `#Microsoft research`, `#model release`

---

<a id="item-tech-news-6"></a>
### [Travis CI 托管平台将于 2027 年 6 月 30 日后停用](https://news.ycombinator.com/item?id=51150413) ⭐️ 7.0/10

Travis CI 已通知客户，其托管式在线 CI/CD 平台将在 2027 年 6 月 30 日之后停止提供，届时平台不再可用。通知称，在截止日期之前服务保持正常。

hackernews · smsm42 · 1月1日 18:48

**「背景」** Travis CI 是托管式 CI 服务，团队同步项目后可在其中运行测试并交付应用。Travis CI 社区还设有本地部署安装的讨论区，而本次通知只点名“在线 CI/CD 平台”；通知没有说明本地部署产品是否会受影响。

**「影响」** 仍在 Travis CI 托管平台上运行构建的团队需要在 2027 年 6 月 30 日前迁移测试与交付流程；一篇面向 R 包的迁移指南把 GitHub Actions 列为替代方案。

**「社区讨论」** 评论主要分享怀旧和迁移经验：klardotsh 称 Travis 在约 2015 年是主流 CI 服务，mariocesar 则回忆其界面和细节很有个性。dmurfet70 另报告称，自己已从高额 GitHub Actions 账单转向工作站上的自托管 runner。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://app.travis-ci.com/">Travis CI</a></li>
<li><a href="https://travis-ci.community/">Travis CI Community</a></li>
<li><a href="https://deanattali.com/blog/migrating-travis-to-github/">Migrating from Travis CI to GitHub Actions for R packages</a></li>

</ul>
</details>

**标签**: `#CI/CD`, `#Travis CI`, `#developer tools`, `#open source infrastructure`, `#software industry`

---

<a id="item-tech-news-7"></a>
### [unkernel：将 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

由 Pooya Parsa 创建的 unkernel 将真实 Linux 内核编译为 WebAssembly，目标是在浏览器和服务端提供比整机模拟更轻量的沙箱。项目于 11 月发布，配套的 unkernel-rs 提供 Rust 和 Python 包，可通过 Wasmtime 运行 Linux 7.x micro-VM；uv 单行示例输出显示为 Linux unkernel 7.3.4+、aarch64。目前它已在浏览器中运行，并被 Steve Faulkner 的 computerplease 用于在 Cloudflare Durable Objects 中运行低成本完整 Linux 环境。

rss · Simon Willison · 12月31日 23:47

**「背景」** Simon Willison 此前曾用 v86 在 WebAssembly 中运行 Linux，但 v86 需要模拟整台计算机；unkernel 的路线是把 Linux 7.x 内核编译成单个 WebAssembly 模块，让系统调用、调度、内存管理、ext4 文件系统和 TCP/IP 网络栈直接作为编译后的 WASM 代码执行。

**「影响」** 对需要频繁创建隔离环境的服务端用户，unkernel 文档宣称内核可在不到一秒内启动到 shell，从而缩短每次 micro-VM 的启动等待；computerplease 已在 Cloudflare Durable Objects 中用它运行完整 Linux 环境，说明该方案不仅限于浏览器演示。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.to/jamilxt/linux-compiled-to-webassembly-how-unkernel-works-and-how-to-try-it-22ec">Linux Compiled to WebAssembly : How unkernel ... - DEV Community</a></li>
<li><a href="https://github.com/jauntsh/awesome-unkernel">GitHub - jauntsh/awesome-unkernel: Curated list of tools ...</a></li>
<li><a href="https://docs.unkernel.dev/how-it-works">Introduction - unkernel</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux`, `#sandboxing`, `#virtualization`, `#open source`

---
{% endraw %}
