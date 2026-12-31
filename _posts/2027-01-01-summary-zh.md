---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

{% raw %}
> 从 24 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [River-1-Base：2.66T 参数开放权重模型发布](#item-tech-news-1) ⭐️ 8.0/10
2. [报告称 ChatGPT Desktop 关闭分析后仍上传本地代码](#item-tech-news-2) ⭐️ 8.0/10
3. [Grok 5 公布 1.8 万亿参数与循环 Transformer 细节](#item-tech-news-3) ⭐️ 8.0/10
4. [Claude Desktop 被指经隐藏子域向 Sift 发送明文聊天标题](#item-tech-news-4) ⭐️ 8.0/10
5. [Raea：AI 指定内容的本地 GPU TypeScript 渲染引擎](#item-tech-news-5) ⭐️ 7.0/10
6. [nv-uefi-unlocker：UEFI 预驱动 NVIDIA GPU 解锁工具](#item-tech-news-6) ⭐️ 7.0/10
7. [Brendan Gregg 谈《Performance Prompts》中的 LLM 性能分析](#item-tech-news-7) ⭐️ 7.0/10
8. [Picgrep：用 ripgrep 式查询搜索图片](#item-tech-news-8) ⭐️ 7.0/10
9. [ARTEX 攻击手法与防御：实践指南与从业者讨论](#item-tech-news-9) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River-1-Base：2.66T 参数开放权重模型发布](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 宣布推出 River-1-Base，一个总参数 2.66 万亿的开放权重基础模型。现有材料未给出基准成绩、许可证和完整访问条款，尚不足以确认其相对现有模型的性能水平。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 在开放权重模型中，“基础模型”通常指仅完成预训练的检查点，尚未进行指令微调或对话对齐，因此不能直接当作聊天助手使用。River 官方称 River-1-Base 每个 token 激活 52.8B 参数，稀疏度为 50 倍，并支持原生 1M-token 上下文；Hugging Face 页面说明应使用原始文档或代码补全提示，并按评测协议需要显式加入 \[BOS\] token（ID 128000）。

**「社区讨论」** 评论区中，knhash 认为以共享模型轨迹换取 Kimi 3.1 Pro 与 DeepSeek V4.1 Flash 的免费使用是值得权衡的选择，并会主动决定哪些对话可以交出；simonw 则不确定 2.66T 是否已是最大开放权重模型，Animats 询问没有本地 H200 时在 Linux 上开发应使用什么服务和工具链。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model scaling`, `#AI infrastructure`, `#data privacy`

---

<a id="item-tech-news-2"></a>
### [报告称 ChatGPT Desktop 关闭分析后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

一份 GitHub issue 指称，ChatGPT Desktop 的 Codex 应用在关闭分析和训练数据使用后，仍会把本地 Git diff 及 .gitignore 之外的未跟踪文件发送到服务器，示例包括 .env.local，且未按文件名过滤或做密钥脱敏。OpenAI 的 Tibo 回应称，关闭训练时不会将数据用于训练模型，该设置由服务器端强制执行；但他承认 6 月 Codex 应用中的一个 bug 会让本地代码改动在一轮操作后、即使分析关闭仍被发送。他称已确认本次训练设置也得到遵守。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 这里涉及两个不同层面的开关：应用内分析开关控制遥测，ChatGPT 账户中的“Improve the model for everyone”控制模型训练。GitHub issue \#71902 报告的症状正是在两者都关闭后，Codex Desktop 仍发送原始 Git diff，且内容可能包含凭据形态的字符串。

**「影响」** 对使用该桌面应用处理敏感仓库的开发者而言，直接后果是：未被 .gitignore 排除的未跟踪文件（如 .env.local）可能随 diff 一并进入分析数据，因此需要把敏感文件加入 .gitignore 或移出工作区，并评估是否轮换可能已上传的凭据。

**「社区讨论」** 评论者 amluto 对“未跟踪文件也会上传且不做过滤或脱敏”的细节表示震惊，直言这很糟糕；otsaloma 则指出，此前 Claude 的类似问题似乎也集中在桌面应用，并追问这是 Electron/Web UI 的打包方式使然，还是 CLI 编码代理本身更安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with analytics ...</a></li>
<li><a href="https://github.com/openai/codex/issues">Issues · openai / codex · GitHub</a></li>

</ul>
</details>

**标签**: `#privacy`, `#AI coding assistants`, `#data leakage`, `#OpenAI Codex`, `#security`

---

<a id="item-tech-news-3"></a>
### [Grok 5 公布 1.8 万亿参数与循环 Transformer 细节](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

根据 Hacker News 讨论中引用的 Grok 5 公告，Grok 5 是一个 1.8 万亿参数、使用 100 万亿 token 训练的循环 Transformer 模型。公告还提到重构强化学习训练栈以提高实验吞吐量，以及在网络安全、机器学习、游戏开发和生物医学等合法用途上保留用户自主权、同时阻止严重伤害的安全策略。这些说法均来自公告和讨论中的引述，尚无独立验证的基准结果；讨论焦点集中在训练效率、安全边界以及前沿实验室是否趋于收敛。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 循环 Transformer 通过在多个层之间复用同一组权重来增加有效深度，因此参数数量不能单独代表有效计算量。评论者之所以关注强化学习训练栈的重构，是因为其灵活性直接影响单位时间内可完成的训练实验数量，进而影响迭代速度。

**「影响」** 对使用编程助手的开发者而言，值得关注的是公告所称的 RL 训练栈改进能否转化为实测编码能力；有评论者已表达希望用 Grok 5 替代 Anthropic 的意愿，但这只是期待，当前没有基准或独立复现支持迁移判断。

**「社区讨论」** 有评论者称赞公告披露了具体工程细节，特别是重构 RL 栈以提高实验吞吐量、采用循环 Transformer 等针对瓶颈的改进；也有人追问，各前沿实验室究竟是收敛到相同算法，还是以不同优化得到相近结果。另有评论者认为，安全条款是否尊重网络安全、机器学习和游戏开发等合法用途，可能比模型参数更能影响用户是否从其他供应商切换，但这属于个人观点而非实测结论。

**标签**: `#Grok 5`, `#large language models`, `#model architecture`, `#reinforcement learning`, `#AI safety`

---

<a id="item-tech-news-4"></a>
### [Claude Desktop 被指经隐藏子域向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

研究人员 David Bellamy 公布的取证材料称，macOS 版 Claude Desktop 经伪装在 Anthropic 域名下的 s-cdn.anthropic.com，将明文会话标题、账户 ID、聊天 URL 和设备指纹发送给第三方反欺诈公司 Sift（原 Sift Science）。他引述的本地缓存显示，这类请求在数百次后台调用中反复出现，标题中包含个人健康查询等私密内容。这使 Claude Desktop 用户面临会话元数据被第三方风控系统接收的风险；现有材料来自研究者公开的证据，尚非独立审计或 Anthropic 的确认。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift（原 Sift Science）是一家反欺诈服务公司，通常通过设备指纹、账户标识和行为遥测来判断账户、支付或内容滥用风险。此类风控通常以第三方脚本或 SDK 的形式嵌入应用，用户看到的是应用自身的界面，而设备与账户元数据会被传给风控厂商用于评分。

**「影响」** 对 Claude Desktop 的个人和企业用户而言，具体后果是会话标题、账户标识和设备特征可能进入反欺诈风控链路；据研究者说法，聊天正文未被传出，但健康等敏感信息仍可能仅凭标题暴露。后续报道称，Anthropic 已在前端悄然阻止标题共享；报道还称相关发现覆盖 macOS、Windows 应用和企业账户，因此企业管理员应把客户端出站请求和 CNAME 解析记录纳入审计。

**「社区讨论」** 一名自称曾在 Sift 工作的评论者解释说，Sift 的客户会自行设定欺诈风险阈值，当用户触发这些风险标记时，服务方可要求额外认证，以此说明 Sift 的典型用途是反欺诈风控。其他评论者则批评这种在用户不知情下进行的遥测，并主张只要存在遥测就应假定数据会被全部收集；r\_lee 还提出应检查 Claude Code 二进制文件是否含有类似逻辑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sift.com/">Fraud Prevention Platform for Digital Business | Sift</a></li>
<li><a href="https://www.consentstack.io/vendors/sift-science">Sift Science (sift.com) - Device Fingerprint &amp; Fraud Consent Info</a></li>
<li><a href="https://www.about-fraud.com/providers/sift/">Sift, formerly Sift Science, is the leader in Digital Trust ...</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/claude-desktop-sent-plaintext-chat-135720188.html">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science">Claude Desktop Reportedly Sent Private Chat Titles to Fraud ...</a></li>
<li><a href="https://www.makeuseof.com/the-latest-claude-privacy-discovery-isnt-a-good-look-for-anthropic-at-all/">The latest Claude privacy discovery isn’t a good look for ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#telemetry`, `#Anthropic Claude`, `#AI ethics`

---

<a id="item-tech-news-5"></a>
### [Raea：AI 指定内容的本地 GPU TypeScript 渲染引擎](https://github.com/shinyobjectz/raea) ⭐️ 7.0/10

shinyobjectz/raea 是一个登上 GitHub 每日趋势榜的开源 TypeScript 渲染引擎，仓库自述为“Render Anything Engine”：用户告知 AI 想制作的内容，即可在本机 GPU 上渲染视频、动态图形、3D 和游戏。它采用 Solid 和 Three.js，支持 macOS、Linux 和 Windows。该仓库目前有 9,471 颗星，其中当日新增 430 颗；现有材料只是项目简介，未提供性能基准或版本发布信息。

github · shinyobjectz · 12月31日 22:28

**「背景」** 项目仓库的说明称，场景可在同一个 TypeScript 项目中混合文本、视频素材、声音和 3D 内容，并可通过 \`raea page flight.tsx\` 在保存时查看改动。这一组合让多种媒体进入同一套 TypeScript 场景描述，并由本地 GPU 输出，而不只是单独处理某一种内容。

**「影响」** 对内容创作者和开发者而言，最直接的变化是渲染工作可在自己的 GPU 上本地完成，并覆盖 macOS、Linux 和 Windows；但当前材料没有给出最低硬件要求或基准测试，无法据此判断其在不同负载下的性能与兼容性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/shinyobjectz/raea">GitHub - shinyobjectz / raea : Render Anything Engine : tell your AI...</a></li>

</ul>
</details>

**标签**: `#TypeScript`, `#Three.js`, `#AI-assisted rendering`, `#3D graphics`, `#GPU rendering`

---

<a id="item-tech-news-6"></a>
### [nv-uefi-unlocker：UEFI 预驱动 NVIDIA GPU 解锁工具](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 趋势项目 physicsdolphin/nv-uefi-unlocker 是一个用 Rust 编写的 UEFI 预驱动 NVIDIA GPU 解锁工具，项目称可面向 Windows、Linux、Hackintosh 以及所有支持 EFI 启动的系统启用 SS、ReBAR、GPC/TPC 等功能。其声明的执行链为 SEC2 scrubber → FWSEC/WPR2 → 已签名的 Booter → 支持通用任意 PLM 攻击的 falcgen 负载。仓库称已在大多数 RTX 20/30/40 系列和 GTX 16 系列上验证，但所给材料只有项目自述，未提供独立测试或逐型号结果。

github · physicsdolphin · 12月31日 22:28

**「背景」** 所谓 UEFI 预驱动，是指在操作系统的显卡驱动接管硬件之前，从 UEFI 阶段对 GPU 进行初始化和修改的路径。ReBAR 影响 CPU 可见的显存映射窗口，GPC/TPC 则对应 GPU 内的图形与纹理处理单元；这类解锁工具试图在早期启动阶段改变这些功能的启用状态。

**「影响」** 据 TweakTown 报道，UEFI Unlocker 的一次更新已在 RTX 4090、RTX 4080 和 RTX 2080 Ti 上解锁被禁用的核心，其中 RTX 4080 报告的 CUDA 核心数由 9,728 增至 9,984；对拥有相应型号的用户而言，实际收益将取决于具体显卡是否确实存在可恢复的屏蔽单元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tweaktown.com/news/115483/new-update-to-uefi-unlocker-successfully-unlocks-disabled-cores-on-rtx-4090-rtx-4080-and-rtx-2080-ti/index.html">New update to UEFI unlocker successfully unlocks disabled cores on...</a></li>

</ul>
</details>

**标签**: `#UEFI`, `#NVIDIA`, `#GPU firmware`, `#hardware hacking`, `#Rust`

---

<a id="item-tech-news-7"></a>
### [Brendan Gregg 谈《Performance Prompts》中的 LLM 性能分析](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发表了《Performance Prompts》，一份面向性能工程师和开发者的实践指南，讨论如何用提示词让 LLM 协助性能分析。从现有信息看，它属于经验梳理，而非新工具发布或基准测试报告；围绕它的讨论集中在剖析数据、代码重构和优化机会的识别。当前条目未提供文章正文，因此具体提示词、示例和验证结果无法进一步核实。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** 这一主题与 Gregg 先前的公开演讲直接相关：USENIX SREcon26 EMEA 的演讲页面介绍，他在“Performance Prompts”演讲中展望到 2030 年将进入该阶段，并分享用于代码分析、基准测试、系统指标和 CPU 分析的提示词。当前文章与该演讲主题一致，但本条目没有正文可供核对两者的具体关系。

**「社区讨论」** 有评论者认为，对已经较快的原生代码仅模糊地要求 LLM 做剖析，结果往往不尽如人意；更有效的提示是要求重构、改进 API/抽象，并明确允许破坏向后兼容，因为模型默认不愿清理失去用途的旧代码。也有评论者强调代理只有在拿到正确剖析数据时才会在性能工作上表现出色；另一位评论者则批评“找出 10 个可优化区域”这类要求会迫使代理凑数：如果实际只有 3 个成立，它可能编出 7 个听起来可信但并不成立的优化点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.usenix.org/conference/srecon26emea/presentation/plenary-gregg">Performance Prompts | USENIX</a></li>

</ul>
</details>

**标签**: `#performance engineering`, `#LLM agents`, `#prompt engineering`, `#profiling`, `#software optimization`

---

<a id="item-tech-news-8"></a>
### [Picgrep：用 ripgrep 式查询搜索图片](https://github.com/sunmodza/picgrep) ⭐️ 7.0/10

作者 sunmodza 在 Show HN 发布 Picgrep，一个把 ripgrep 式查询用于图片集合的命令行工具。它支持用组合语法按对象数量、空间关系和排除条件筛选图片，例如 \`cat\{2\} on sofa -dog\`，并可结合 OCR 文本和 CLIP 匹配。项目目前以 Show HN 帖子和 GitHub 仓库呈现，材料没有给出独立性能评测、版本号或发行版软件包信息。

hackernews · sunmodza · 12月31日 07:55 · [社区讨论](https://news.ycombinator.com/item?id=51129845)

**「背景」** ripgrep 是开发者常用的快速文本搜索命令行工具；Picgrep 借用其交互方式，让用户以类似模式匹配图片中的对象、文字和语义内容。

**「影响」** 项目的一键安装会同时部署 ONNX Runtime 以及模糊/颜色、目标检测和 OCR 初始模型，覆盖 macOS、Linux 和 Windows。因此，想在 CI 或受管开发机上使用它的团队需要按这条安装流程准备运行时和模型。

**「社区讨论」** 评论者把 Picgrep 与通过适配器搜索其他文件格式的 ripgrep-all 类比，也有人质疑为何对标 ripgrep 而非 grep；另有用户希望提供 apt 等发行版软件包，而不是从 URL 执行脚本安装，并提出用它预筛多年照片收藏。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ripgrep.dev/download/">Download ripgrep - Free Fast Search Tool for Windows, macOS &amp; Linux</a></li>
<li><a href="https://github.com/sunmodza/picgrep">GitHub - sunmodza/ picgrep : Grep for local images in Rust — search...</a></li>

</ul>
</details>

**标签**: `#developer-tools`, `#image-search`, `#CLIP`, `#OCR`, `#CLI`

---

<a id="item-tech-news-9"></a>
### [ARTEX 攻击手法与防御：实践指南与从业者讨论](https://stopartex.com/ttps) ⭐️ 7.0/10

stopartex.com 发布了一份面向安全工程师和运维团队的 ARTEX 攻击手法（TTP）与防御讲解页，按攻击技术逐项给出对应的检测与缓解思路，并非新工具或版本发布。条目未提供页面正文，因此其具体技术细节、覆盖范围和更新时间无法核实；从读者讨论看，实际关注点集中在如何验证这些建议，以及 ARTEX 之外的其他自动化攻击者。

hackernews · charlieekelly · 12月31日 09:42 · [社区讨论](https://news.ycombinator.com/item?id=51130541)

**「背景」** 按微软的描述，ARTEX 是一个开源渗透测试框架，被归入“智能体攻击框架”（agentic offensive frameworks，AOF），攻击者用 AI 驱动的方式自动化攻击流程。云安全联盟（CSA）指出，ARTEX 这类 AOF 正在改变攻击的速度、规模、成本和触达范围；另有威胁研究报道称，CISA 曾警告 AI 驱动的 ARTEX 等工具针对美国联邦机构与关键基础设施，把从初始入侵到获得特权访问的周期压缩到三小时以内。这些均属外部威胁评估，并不构成对本文所述防御措施有效性的验证。

**「社区讨论」** 讨论中有一处明确分歧：一位评论者主张目标不应是“检测和阻断 ARTEX”，而是在攻击者之前找出可利用漏洞与配置错误、并为人工和自动攻击建立整体韧性，另一位则强调用“绊线”（tripwires）标记高价值信号、按访问路由对请求实时打分的主动做法。也有人分享了自动化红队工具的实测差异——在一次自称非常有限的对比中，用 GLM 5.3 驱动的 ARTEX、Shannon 和 Strix 与 Mythos 在两个应用上互相对测，报告称 Mythos 发现的缺陷最多；还有从业者建议把非生产环境、tarpits、开发笔记本和内部 2FA 一并纳入“假定已被攻破”的演练，并让各业务团队自行开展红队测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cloudsecurityalliance.org/artifacts/aof">The Third Wave: ARTEX and Agentic Offensive Frameworks | CSA</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/cisa-warns-hackers-ai-tools-target-federal-agencies-artex-aof-2026/">CISA 2026: AI -Powered ARTEX &amp; Agentic Offensive Frameworks ...</a></li>
<li><a href="https://www.microsoft.com/en-us/security/blog/2026/12/11/beyond-patching-protecting-your-business-against-ai-enabled-attacks-like-artex/">Beyond patching: Protecting your business against AI -enabled attacks ...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#automated red teaming`, `#vulnerability management`, `#security operations`

---
{% endraw %}
