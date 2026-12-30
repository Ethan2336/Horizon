---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 31 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [nv-uefi-unlocker：Rust 编写的 UEFI 预驱动 NVIDIA GPU 解锁器](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird 独立引擎推出 Windows 版](#item-tech-news-2) ⭐️ 8.0/10
3. [终端指纹识别：转义序列与 TERM=xterm-256color](#item-tech-news-3) ⭐️ 8.0/10
4. [Cursor 官方插件仓库登上 GitHub 日趋势榜](#item-tech-news-4) ⭐️ 7.0/10
5. [agent-sprite-forge 可生成 2D 游戏素材与可玩网页游戏](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenBMB/VoxCPM 成 GitHub 每日热门 TTS 项目](#item-tech-news-6) ⭐️ 7.0/10
7. [开源工具 MinerU 将复杂文档转为 LLM 可用的 Markdown/JSON](#item-tech-news-7) ⭐️ 7.0/10
8. [USB-C 线缆与充电合规深挖](#item-tech-news-8) ⭐️ 7.0/10
9. [加州将要求企业提供人工客服通道](#item-tech-news-9) ⭐️ 7.0/10
10. [报道称 SpaceX 用 Anthropic 模型训练 Grok](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 云 TPU 图像视频后端发布](#item-tech-blog-1) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [nv-uefi-unlocker：Rust 编写的 UEFI 预驱动 NVIDIA GPU 解锁器](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

GitHub 日榜上的 physicsdolphin/nv-uefi-unlocker 是一个用 Rust 编写的 UEFI 预驱动 NVIDIA GPU 解锁器，面向 Windows、Linux、Hackintosh 及其他可 EFI 启动的系统，目标功能包括 SS、ReBAR、GPC/TPC 等。其处理链为 SEC2 scrubber → FWSEC/WPR2 → 签名 Booter → 通用任意 PLM 攻击 falcgen-payload。项目描述称已在多数 RTX 20/30/40 与 GTX 16 系列上验证；截至榜单快照，仓库有 5,746 星，单日新增 1,217 星。

github · physicsdolphin · 12月30日 22:30

**「背景」** 外部项目索引 HotRepo 将该项目概括为：解除 GeForce GTX 16 与 RTX 20/30/40 显卡上的半速 Tensor Core 上限。该索引还称其不通过刷写 VBIOS 实现，这为理解项目为何采用 UEFI 预驱动加载链提供了参照。

**「影响」** 对用户的具体影响是，修改发生在 EFI 启动层而非驱动或 VBIOS 层：据外部报道，该项目不含 VBIOS 刷写或驱动补丁，而是由自有 EFI 引导器在 NVIDIA 驱动识别显卡之前运行。这也意味着使用范围受限于支持 EFI 启动的系统；项目描述的验证仅覆盖多数 RTX 20/30/40 与 GTX 16 系列，其他型号不能据此假定可用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hotrepo.ai/physicsdolphin/nv-uefi-unlocker">physicsdolphin / nv - uefi - unlocker : Unlock GeForce tensor... | HotRepo</a></li>
<li><a href="https://devtrends.ru/rust/physicsdolphin-nv-uefi-unlocker">Флешка против маркетингового скальпеля - как UEFI -загрузчик...</a></li>

</ul>
</details>

**标签**: `#UEFI`, `#NVIDIA GPU`, `#Firmware Security`, `#Rust`, `#Hardware Hacking`

---

<a id="item-tech-news-2"></a>
### [Ladybird 独立引擎推出 Windows 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird 项目现已推出 Windows 版独立浏览器引擎，使这一非 Chromium 引擎可在 Windows 上运行。该项目以从零编写的开源引擎为核心，Windows 版本目前标记为 alpha。对开发者和用户而言，新增平台意味着可在 Windows 环境中测试这一实现，但 alpha 状态仍要求谨慎看待其稳定性。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个不基于 Chromium 的独立开源浏览器项目，其渲染引擎从零编写。与多数依赖现成引擎的浏览器不同，它需要自行实现渲染与嵌入接口，因此扩展到新平台通常需要可观的工程投入。

**「影响」** Windows 开发者和希望嵌入网页内容的项目现在可以实际测试 Ladybird 的渲染与嵌入能力，但在 alpha 阶段更适合评估和试验，而非直接作为稳定的生产依赖。

**「社区讨论」** 有评论者认为 Ladybird 是目前少有的适合嵌入的非 Chromium 引擎，称赞其性能、较小的运行时、API 和许可证，并预计会出现基于它的 Electron/Tauri 类方案；也有用户报告在 macOS 上重度 canvas 与 WASM 场景比 Chrome 慢，且有人批评项目在 Linux 上捆绑旧版 fontconfig 等私有库副本。另有用户称其启动时没有立即发起出站请求，并将此视为隐私方面的积极信号。

**标签**: `#browser-engine`, `#open-source`, `#windows`, `#ladybird`, `#rendering-engine`

---

<a id="item-tech-news-3"></a>
### [终端指纹识别：转义序列与 TERM=xterm-256color](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 8.0/10

在 CCC 40C3 的这场演讲中，讲者展示了如何对终端模拟器进行指纹识别：向终端发送精心构造的转义序列，再根据终端对这些序列的响应、Unicode 宽度测量差异以及响应时延，区分不同的模拟器。演讲还演示了客户端侧的信息泄露。对终端用户、模拟器开发者和安全研究者而言，这意味着即使终端软件不主动自报身份，远程端也可能将其区分出来。现有材料显示，这是会议演讲与演示，并非已公开发布、经独立复现的工具或测量结果。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端程序通常依赖 \`TERM\` 环境变量判断模拟器支持哪些能力；例如，\`xterm-256color\` 是 xterm 在加入 256 色支持后引入的标识。该演讲在 CCC 的 40C3 上由 Ryan Castellucci 呈现。

**「影响」** 对终端用户和安全工程师而言，一个具体的后果是终端并不只是被动显示输出：远程会话可以主动发送查询并测量响应，从而在用户不知情时识别其使用的终端软件；在涉及匿名性或隐私的场景中，需要把这种识别能力纳入威胁模型。

**「社区讨论」** 评论者 jquast 表示自己已研究该方向多年，并提供了通过 Unicode 宽度测量和 Cursor Position Report 响应时延识别终端的项目链接；piekvorst 则称自己的用法不依赖传统终端模拟器，而是把 /bin/sh 经标准流接入类似 Notepad 的文本区域，因此不泄露信息，但代价是不使用 vim、shell 历史或其他 TUI 工具。Bender 称客户端泄露演示最精彩，并询问指纹识别代码是否会公开；kator 提到看到“Public Keys”部分后意识到需要清理 ~/.ssh 中的旧密钥，an-unknown 则给出了在线演示地址。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://streaming.media.ccc.de/40c3/distribute">Live streaming from the 40th Chaos Communication Congress</a></li>
<li><a href="https://unix.stackexchange.com/questions/118806/tmux-term-and-256-colours-support">terminal - tmux, TERM and 256 colours support - Unix &amp; Linux Stack...</a></li>

</ul>
</details>

**标签**: `#terminal-emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape-sequences`

---

<a id="item-tech-news-4"></a>
### [Cursor 官方插件仓库登上 GitHub 日趋势榜](https://github.com/cursor/plugins) ⭐️ 7.0/10

GitHub 日趋势榜显示，Cursor 的官方插件仓库 cursor/plugins 单日新增 2,631 个星标，总星标数达到 32,532；仓库以 TypeScript 编写，定位为 Cursor 插件规范及官方插件。截至该条目发布，能确认的是仓库的热度和元数据，未给出具体插件清单、版本号、安装方式或兼容范围。

github · cursor · 12月30日 22:30

**「背景」** 按仓库说明，官方插件面向流行的开发者工具、框架和 SaaS 产品，每个插件在仓库根目录下都是独立目录，并带有自己的 .cursor-plugin/plugin.json 清单。Cursor 文档还说明，多插件仓库可使用 .cursor-plugin/marketplace.json，并提供完整清单模式及提交检查清单的参考。

**「影响」** 第三方介绍称，该插件生态包含 30 多个官方和第三方集成，并采用 TypeScript 规范；需要为 Cursor 增加工具或 SaaS 集成的开发者可据此查找接入模式，但当前趋势条目未给出各集成的版本与兼容矩阵，实际采用前仍应核对对应插件和文档。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/cursor/plugins">GitHub - cursor / plugins : Cursor plugin specification and official ...</a></li>
<li><a href="https://cursor.com/docs/plugins">Plugins | Cursor Docs</a></li>
<li><a href="https://www.coddykit.com/blog/cursor-plugins-the-open-source-plugin-ecosystem-with-3-896-github-stars-that-ext-513016">Cursor Plugins : The Open-Source Plugin Ecosystem With 3,896...</a></li>
<li><a href="https://kongchang.com/en/articles/cursor-opens-its-plugin-ecosystem-evolving-from-an-ai-editor-to-an-extensible-development-platform">Cursor Opens Its Plugin Ecosystem : Evolving from an AI Editor to an...</a></li>

</ul>
</details>

**标签**: `#cursor`, `#plugins`, `#ai-coding`, `#typescript`, `#developer-tools`

---

<a id="item-tech-news-5"></a>
### [agent-sprite-forge 可生成 2D 游戏素材与可玩网页游戏](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 7.0/10

在 GitHub 日趋势榜上，0x0funky/agent-sprite-forge 以 Python 项目出现，项目描述称其 Agent 技能可把请求转为 2D 游戏美术，包括角色、动作、地图，并已扩展到可在浏览器中游玩的完整游戏。页面显示该仓库共有 14,699 颗星，其中 2,252 颗来自当天。现有证据只有项目简介和榜单信息，未提供生成效果、兼容性或独立评测。

github · 0x0funky · 12月30日 22:30

**「背景」** 据项目资料，该仓库提供一对 Codex 技能 $generate2dsprite 和 $generate2dmap，可从自然语言提示生成游戏可用的 2D 素材，包括精灵表、地图、透明 PNG 帧和动画 GIF。当前项目描述进一步称，这套能力已从素材生成延伸到生成可直接在浏览器运行的完整游戏。

**「影响」** 对使用 Codex 技能制作游戏原型的人来说，可生成的内容从角色、动作和地图素材扩展为浏览器可玩的游戏；但现有材料没有给出图像质量、浏览器或引擎兼容性以及生成性能数据，采用前需要自行测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/0x0funky/agent-sprite-forge">GitHub - 0 x 0 funky / agent - sprite - forge : Agent skills that turn a request...</a></li>
<li><a href="https://github.com/0x0funky/agent-sprite-forge/blob/main/LICENSE">agent - sprite - forge / LICENSE at main · 0 x 0 funky / agent - sprite - forge</a></li>
<li><a href="https://heatdrop.ai/repo/0x0funky/agent-sprite-forge">0 x 0 funky / agent - sprite - forge — heatdrop</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#generative AI`, `#game development`, `#2D art`, `#open source`

---

<a id="item-tech-news-6"></a>
### [OpenBMB/VoxCPM 成 GitHub 每日热门 TTS 项目](https://github.com/OpenBMB/VoxCPM) ⭐️ 7.0/10

OpenBMB 的 VoxCPM 仓库进入 GitHub 每日热门榜单；页面显示该项目使用 Python 编写，总星标为 46,639，当日新增 487。项目描述称，VoxCPM2 提供无需分词器的多语言语音生成、创意语音设计和逼真声音克隆。当前条目仅包含仓库元数据和项目描述，未提供基准测试、发布说明或可核验的技术细节。

github · OpenBMB · 12月30日 22:30

**「背景」** 公开页面显示，VoxCPM2 是该项目的 2B 参数扩散自回归文本转语音模型，训练语料超过 200 万小时，支持 30 种语言、语音设计、可控声音克隆和 48kHz 音频输出。项目在 2025 年 9 月 16 日的发布说明中还提到，使用有状态的 StreamingVAEDecoder 改进流式 VAE 解码，以减少冗余的重叠解码和流式解码开销。

**「影响」** 对需要多语言语音合成或声音克隆的 Python 开发者而言，VoxCPM 是一个关注度很高的开源候选；但当前条目没有基准测试或版本说明，因此选型时仍需自行验证音质、语言覆盖和运行资源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/OpenBMB/VoxCPM/">GitHub - OpenBMB/VoxCPM: VoxCPM2: Tokenizer-Free TTS for ...</a></li>
<li><a href="https://huggingface.co/openbmb/VoxCPM2">openbmb/VoxCPM2 · Hugging Face</a></li>
<li><a href="https://github.com/OpenBMB/VoxCPM/releases">Releases · OpenBMB/VoxCPM · GitHub</a></li>

</ul>
</details>

**标签**: `#text-to-speech`, `#open-source AI`, `#multilingual speech`, `#voice cloning`, `#Python`

---

<a id="item-tech-news-7"></a>
### [开源工具 MinerU 将复杂文档转为 LLM 可用的 Markdown/JSON](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

在 2026 年 12 月 30 日的 GitHub 每日趋势榜上，开源 Python 项目 opendatalab/MinerU 以 89,643 总星标和单日新增 487 星标入榜。该项目的定位是把 PDF、Office 等复杂文档转换为面向大语言模型（LLM）和 Agentic 工作流的 Markdown 或 JSON。此次条目仅为 Trending 榜单收录，并未附带新版本发布、性能数据或功能变更信息，因此星标增长只能说明关注度，不能作为文档解析质量的独立验证。

github · opendatalab · 12月30日 22:30

**「背景」** 根据项目说明，MinerU 支持解析 PDF、OFD、Microsoft Office、WPS Office、OpenDocument、Apple iWork、LaTeX、EPUB 以及网页文档，并可对扫描件和文档图片执行 OCR，最终输出 Markdown 或结构化 JSON（tool-2-1）。也就是说，它覆盖的输入不限于纯文本 PDF，还包括需要光学字符识别的图像型文档。

**「影响」** 对于要把扫描件或排版复杂的文档接入检索、问答或 Agent 流程的用户，该工具的开源属性意味着转换可以直接在自有环境中完成，而不必依赖托管解析服务；不过项目说明只描述支持范围，未在本次条目中给出解析精度或吞吐方面的量化指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/opendatalab/MinerU">opendatalab / MinerU : Transforms complex documents like PDFs and...</a></li>

</ul>
</details>

**标签**: `#document-parsing`, `#llm-tooling`, `#python`, `#open-source`, `#pdf-to-markdown`

---

<a id="item-tech-news-8"></a>
### [USB-C 线缆与充电合规深挖](https://chuck.is/usb-c/) ⭐️ 7.0/10

这篇实用深挖文章面向硬件和系统读者，梳理 USB-C 线缆能力、充电合规与互操作性问题，并介绍排障思路。文章的核心提醒是，部分廉价 USB-C 设备无法从符合 USB PD 规范的充电器取电，问题往往与受电端的电阻配置有关，而非充电器本身。对希望精简线缆的用户来说，这意味着 USB-C 接口外观一致并不代表充电行为兼容，仍需核对设备与线缆规格。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景」** USB-C 受电设备通常需要在配置通道（CC）上配置 5.1kΩ 下拉电阻，向供电端表明自己是可供电的受电设备；合规的 USB PD 充电器检测不到这一条件时，可能不会输出。缺少该电阻是小型 USB-C 设备无法通过 C-to-C 线缆从 PD 充电器取电的常见原因之一。

**「影响」** 需要给多台小设备充电的用户，应把“明确支持 USB-C to USB-C/PD 充电”作为购买核对项，并准备 USB-A 转 USB-C 线作为兼容性兜底；仅凭接口形状或标称 USB-C 不能保证能用合规 PD 充电器。

**「社区讨论」** 评论区的实用补充包括两款线缆能力检测工具：macOS 上的 whatcable（含付费专业版，GitHub README 解释其原理），以及 Linux 上用 Rust 实现的 usbeehive 和配套 GNOME 扩展 usbee。也有读者提醒，厂商广泛生产不合规设备，使“全面转向 USB-C”存在风险，并呼吁建立可查询合规性的登记库和更明确的监管执行；这些都只是评论者的经验与主张。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.lideraccessories.com/press/usb-c-charging-issues-why-small-devices-fail-with-c-to-c-cables/">USB - C Charging Issues : Why Small Devices Fail with C-to-C Cable</a></li>

</ul>
</details>

**标签**: `#USB-C`, `#hardware`, `#power delivery`, `#standards compliance`, `#open source tools`

---

<a id="item-tech-news-9"></a>
### [加州将要求企业提供人工客服通道](https://www.washingtonpost.com/nation/2026/12/30/california-is-giving-customers-right-speak-human/) ⭐️ 7.0/10

加利福尼亚州正推进一项要求企业不得只让客户面对 AI 或自动化客服、而应允许其联系到真人的规定。报道和讨论提到，该规则还设定了等待与转接时限，适用于采用自动化客服的企业及其消费者；具体豁免与执行细节仍以法案文本为准。

hackernews · cainxinth · 12月30日 14:15 · [社区讨论](https://news.ycombinator.com/item?id=51119124)

**「法案背景」** 这项措施对应加州第 1609 号议会法案（AB 1609），定于 2027 年 1 月 1 日生效，适用于年收入超过 5 亿美元的企业。法案要求企业在客户与 AI 交互时予以告知，并在客户提出要求后尽力在 15 分钟内转接真人、将单次等待控制在 15 分钟以内且总等待不超过 1 小时；这是一项“善意努力”义务，并非保证一定接通。该法案由美国通信工人工会第九区等劳动组织支持，理由是确保遇到问题的消费者能够获得人工协助。

**「实际影响」** 对部署 AI 客服的企业来说，这意味着必须设计一条可被客户发现并触发的人工转接路径，同时跟踪排队和转接时长，不能把自动化渠道当作唯一终点。

**「社区讨论」** 有评论者报告，在数字银行和汽车销售等场景中，AI 客服会拖延甚至阻断必须由人工处理的交易；也有人担心，强制保留“真人”只是锁定手段，若真人只能照脚本回答，实际效果仍有限。另有评论者根据条款解读称，免费层级可能被排除在人工服务义务之外，并指出规则设定了单次等待 15 分钟、总等待 1 小时的限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://callab.ai/resources/blog/post/right-to-human-customer-service-act-how-to-stay-compliant">Right to Human Customer Service Act: How to Stay... | Callab AI</a></li>
<li><a href="https://apcp.assembly.ca.gov/system/files/2026-04/ab-1609-zbur-apcp-analysis.pdf">Assembly Bill Policy Committee Analysis</a></li>
<li><a href="https://noverica.com/right-to-human-customer-service-california-ab-1609/">Right to Human Customer Service : California AB 1609</a></li>

</ul>
</details>

**标签**: `#AI customer service`, `#consumer protection`, `#California regulation`, `#automation policy`, `#human support`

---

<a id="item-tech-news-10"></a>
### [报道称 SpaceX 用 Anthropic 模型训练 Grok](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

《纽约时报》一篇被 Hacker News 讨论的报道称，SpaceX 使用 Anthropic 的 AI 模型训练 Grok，由此引发对模型蒸馏、训练数据使用和法律责任的争论。现有材料没有给出 SpaceX 具体如何训练的技术细节，评论者也质疑报道在“使用 Claude 工作”与“用其输出做蒸馏”之间表述不清。

hackernews · mraniki · 12月30日 18:09 · [社区讨论](https://news.ycombinator.com/item?id=51121955)

**「背景」** 模型蒸馏通常指用一个模型的输出来训练另一个模型；这里的争议在于，第三方模型输出能否被用于训练其他模型，以及会带来何种合同或法律风险。报道称，Anthropic 发现 SpaceX 的做法后切断了访问；在 Anthropic 高管投诉后，SpaceX 关闭了涉及数百名员工、用 Anthropic 模型训练 Grok 的项目，而特斯拉员工的访问在数日内恢复。

**「影响」** 对使用第三方模型的团队而言，这一报道提示，把模型输出用于训练自有模型前应确认合同是否允许此类用途；若被认定越界，可能面临合同纠纷或诉讼。

**「社区讨论」** 评论者争论的焦点是，用模型输出训练新模型是否构成不当使用。有评论者认为模型输出不受版权保护或可归使用者所有，并称马斯克在庭审中承认 xAI 蒸馏过前沿模型；另一些评论者则指出报道没有直接说明 SpaceX 是否真的在做蒸馏，也有人质疑《纽约时报》起诉 SpaceX 和 OpenAI 却未起诉 Anthropic，反映出媒体与 AI 公司之间可能存在的不同法律和商业关系。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html">How Elon Musk Copied Anthropic ’s A.I. and Got Caught - The New ...</a></li>
<li><a href="https://finance.yahoo.com/technology/article/spacex-stopped-using-anthropics-ai-to-train-grok-after-getting-caught-nyt-reports-164029343.html">SpaceX stopped using Anthropic &#x27;s AI to train Grok after getting...</a></li>

</ul>
</details>

**标签**: `#AI industry`, `#model distillation`, `#Anthropic`, `#xAI`, `#AI legal issues`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 云 TPU 图像视频后端发布](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等多模态模型，Google 与 Inferact 团队现已发布其 Cloud TPU 后端 vllm-omni-torchtpu 0.34.0，目标是让 vLLM-Omni 的模型覆盖范围延伸到 TPU。该后端构建在此前发布的 vllm-torchtpu 之上，并让扩散推理流水线在 TPU v7x（Ironwood）上运行。

**「方案」** 这一首版让 vLLM-Omni 的扩散引擎、worker、模型运行器、调度器及 OpenAI 兼容 API 服务器无需改动即可运行，插件作为 vLLM-Omni 的树外平台插件位于 vllm-torchtpu-core 之上并被自动检测。它能守护的模型家族包括 FLUX、Qwen-Image、Wan 和 LTX-2，覆盖文生图、图像编辑、文生视频、图生视频和 VACE；安装要求 Python 3.12，且 vllm-torchtpu 与 vllm-omni-torchtpu 必须同版本，因为二者都会在运行时修补 vLLM。加速主要来自 Pallas 内核、可选编译和并行执行：Pallas flash attention 是默认扩散注意力后端，PyTorch SDPA 作为回退，Wan 另有融合的 QK-norm/RoPE 内核。模型默认以 eager 模式运行，可通过 VLLM\_OMNI\_COMPILE 为 FLUX、Qwen-Image 和 Wan 开启 torch.compile，LTX-2 的编译尚在路线图中。并行支持张量并行、CFG 并行、Ulysses 序列并行和 ring attention 四个维度，单台 TPU v7x 主机最多扩展到 8 个设备，暂不支持多主机。一个关键使用注意事项是 TPU 会在每个新分辨率、帧数或步数下首次请求时编译模型，因此测量延迟前应先发送预热请求；CI 和 nightly 测试会将输出与 diffusers 参考结果核对，但公告没有给出加速比、基线或与既有后端的性能对比。

**「启示」** 这次发布主要把 vLLM-Omni 的扩散推理栈带到 Cloud TPU，并明确了受支持模型、内核开关和并行布局，重点在于建立可用的功能基线，而非证明性能优势。对已部署 vLLM-Omni 的团队而言，版本锁定、按需开启编译以及延迟评估前的预热，是目前最直接的落地要点。

**标签**: `#TPU`, `#vLLM`, `#diffusion inference serving`, `#Pallas kernels`, `#release announcement`

---
{% endraw %}
