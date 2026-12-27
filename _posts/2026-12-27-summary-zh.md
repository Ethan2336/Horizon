---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

{% raw %}
> 从 31 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [Asahi Linux 7.4 进展报告：触控板与音频逆向](#item-tech-news-1) ⭐️ 8.0/10
2. [开源文档解析工具 MinerU 登上 GitHub 每日趋势榜](#item-tech-news-2) ⭐️ 7.0/10
3. [SHA-512 缩减步数碰撞攻击成本下降](#item-tech-news-3) ⭐️ 7.0/10
4. [GPU 上的 JSON 解析：前缀和算法与 pleasant 库](#item-tech-news-4) ⭐️ 7.0/10
5. [dav1d 1.6.0“Concorde”聚焦多线程调度优化](#item-tech-news-5) ⭐️ 7.0/10
6. [Google DeepMind 为 Gemini 增加密码分析防护](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 进展报告：触控板与音频逆向](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布了 Linux 7.4 进展报告，披露针对 Apple Silicon 触控板 Taptic Engine 触觉反馈与音频采样处理的逆向工程细节，面向跟踪该平台硬件支持的开发者和用户。该文属于进展报告，并未说明这些能力已作为稳定版本功能提供给普通用户。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** 报告由 James Calligeros 撰写、日期为 2026 年 12 月 27 日；文中称项目在上游化取得进展后，已将注意力转回硬件支持。Apple 触控板集成的 Taptic Engine 是一种力反馈装置，最初为 iPhone 开发，用于替代振动马达并实现更细粒度的触觉反馈，因此成为此次逆向拆解的对象。

**「社区讨论」** 多位评论者称赞报告的技术深度：一位认为其中的触控板拆解比此前见过的资料更深入，另一位对“采样率问题”的细节印象深刻。也有在 M1 Pro 上使用 NixOS 的用户表示更偏好 Asahi Linux，并希望明年有更多进展；另一位则表示在 Touch ID 获得支持前会暂缓安装。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report: Linux 7.4 - Asahi Linux</a></li>
<li><a href="https://news.lavx.hu/article/asahi-linux-s-linux-7-4-report-spans-m3-vms-msr-video-offload-and-trackpad-fixes">Asahi Linux&#x27;s Linux 7.4 report spans M3 VMs, MSR video ...</a></li>

</ul>
</details>

**标签**: `#asahi-linux`, `#apple-silicon`, `#reverse-engineering`, `#linux-kernel`, `#hardware-support`

---

<a id="item-tech-news-2"></a>
### [开源文档解析工具 MinerU 登上 GitHub 每日趋势榜](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

开源项目 opendatalab/MinerU 以 87,096 个总星标、当日新增 962 个星标登上 GitHub 每日趋势仓库榜。仓库描述称，这个用 Python 编写的工具可将 PDF、Office 等复杂文档转换为面向智能体工作流的、可供 LLM 使用的 Markdown 或 JSON。该条目只是趋势榜收录，不包含新版本、功能发布、兼容性变化或可用性信息。

github · opendatalab · 12月27日 22:25

**「背景」** 据项目 GitHub 仓库介绍，MinerU 除转换文档格式外，还可对扫描件和文档图片执行 OCR，提取文本、表格、公式与图表，并保留页码或内容块引用，以便追溯原文位置。项目文档称，它既可在 Python 进程内运行，也可作为独立服务接收文件，并提供 Python SDK 与 HTTP 调用方式 \[tool-2-3\]；Hugging Face 上还提供 MinerU 2.5-Pro 文档解析模型 \[tool-2-2\]。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/opendatalab/MinerU">opendatalab / MinerU : Transforms complex documents like PDFs and...</a></li>
<li><a href="https://huggingface.co/opendatalab/MinerU2.5-Pro-2605-1.2B">opendatalab / MinerU 2.5-Pro-2605-1.2B · Hugging Face</a></li>
<li><a href="https://opendatalab.github.io/MinerU/">MinerU - MinerU</a></li>

</ul>
</details>

**标签**: `#open-source`, `#document-parsing`, `#LLM`, `#Python`, `#GitHub-trending`

---

<a id="item-tech-news-3"></a>
### [SHA-512 缩减步数碰撞攻击成本下降](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

一篇 IACR ePrint 论文报告了对大幅缩减步数的 SHA-512 的改进碰撞攻击；社区讨论称，约 38 步版本的成本已降至约 2^53.58，明显低于此前的 2^99 量级。完整 80 步 SHA-512 并未被攻破，因此这项结果的意义在于分析简化版本的安全余量，而不是标准算法的实际碰撞。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** 在 SHA-512 分析中，“步”对应压缩函数的一轮，研究者常先攻击缩减步数的版本，以衡量完整算法的安全余量。完整 SHA-512 有 80 步；据 ePrint 摘要，此前标准初始值下的实际碰撞最高达到 36 步，而 37、38、39 步攻击仍只有约 2^75.2、2^99.0、2^101 次压缩的理论成本。

**「影响」** 对于安全评估和密码分析工作，需要把约 38 步、约 2^53.58 的成本作为新的参考，而不能继续沿用旧的理论成本；但运行标准 80 步 SHA-512 的部署无需据此更换算法或参数。

**「社区讨论」** 多名评论者强调完整 SHA-512 有 80 步且尚未被攻破，并有人指出已有针对约 57 步的攻击，因此 38 步结果离实际威胁尚远。也有评论者认为进展很快、猜测 AI 正在加速密码分析，并主张选择更大的内部状态和安全参数；这些关于 AI 的说法属于评论者推测，而非论文结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA-512 - eprint.iacr.org</a></li>
<li><a href="https://eprint.iacr.org/2026/2991">A Practical Collision for 36-Step SHA-512 - eprint.iacr.org</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#cryptanalysis`, `#hash functions`, `#SHA-512`, `#security research`

---

<a id="item-tech-news-4"></a>
### [GPU 上的 JSON 解析：前缀和算法与 pleasant 库](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

作者发表文章，介绍一种在 GPU 上解析 JSON 的算法：先用并行前缀和完成分词，再由状态机处理生成的 token，并同时发布了配套的 pleasant 库。文章尚未给出与 simdjson 的基准测试结果；作者称正在本地优化，目标是在原始吞吐量和能效上超过 simdjson，并用 graph.profile\(\) 观察计算图中各阶段的 GPU 耗时。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** CPU 上的并行 JSON 解析已有 simdjson 这类实现，它利用 SIMD 指令和微并行算法达到数 GB/s 的吞吐量。同一作者的 slurpjson 项目也尝试把 JSON 解析完全放到 GPU 上，通过 wgpu 计算着色器将解析拆成并行前缀扫描流水线；本次文章继续围绕 GPU 上的前缀扫描与状态机设计展开，并把 simdjson 作为性能对照。

**「影响」** 在作者给出包含主机与设备间数据传输、批量处理和文档大小阈值的测量之前，开发者应把它视为并行扫描的演示，而非可直接替换 simdjson 的方案；小文档很可能因启动和传输开销而得不偿失，尤其需要验证解析结果能否留在 GPU 上继续使用。

**「社区讨论」** 评论者赞赏将前缀和并行计算与状态机结合的讲解，但也指出状态机尚未处理 \\uXXXX 这类多字符 Unicode 转义；另有开发者报告 StringZilla v6 候选版已提供面向 NVIDIA、AMD 和 Apple GPU 的 SIMD/GPU 后端。作者回应称已收到不少与 simdjson 对比的请求，正在本地优化，而其他评论者则强调只有计入数据传输的大文件或批处理测量才能说明实用性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/simdjson/simdjson">GitHub - simdjson/simdjson: Parsing gigabytes of JSON per ...</a></li>
<li><a href="https://github.com/friendlymatthew/slurpjson">GitHub - friendlymatthew/slurpjson: slurp through json using ...</a></li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#performance engineering`, `#SIMD`

---

<a id="item-tech-news-5"></a>
### [dav1d 1.6.0“Concorde”聚焦多线程调度优化](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

dav1d 1.6.0“Concorde”发布，这是一次以多线程调度和解码性能为重点的版本更新，面向依赖该开源 AV1 解码器的播放器与视频处理工具。该版本针对线程领取任务后额外唤醒其他线程、导致无效上下文切换的问题进行优化。现有材料未提供完整的官方基准，实际收益需按线程数、分辨率和硬件条件分别评估。

hackernews · ksec · 12月27日 06:48 · [社区讨论](https://news.ycombinator.com/item?id=51071146)

**「背景」** dav1d 是 VideoLAN 社区开发的 AV1 解码器，项目将其定位为小巧、快速、可移植且正确。1.5.5 中，线程每领取一个任务就会唤醒另一个线程，而被唤醒者常发现队列为空后再次睡眠；Hacker News 讨论中有读者称，1.6.0 的调度器重写在 1080p、64 线程下相比 1.5.5 带来约 40% 提升，但这是社区报告而非独立测试。

**「影响」** 对在多核 CPU 上使用软件解码播放 AV1 的用户和播放器开发者，减少无效唤醒可降低调度开销，并使高线程数配置更有机会从并行中获益；实际收益仍取决于分辨率、线程数和负载，部署前应做针对性基准测试。

**「社区讨论」** 有评论者把这种“唤醒后无事可做”的线程模式类比为 PostgreSQL 19 之前 LISTEN/NOTIFY 的上下文切换开销，认为两者解决的是同一类问题。另有评论者期待更多流媒体平台采用 AV1，并建议进一步转向汇编实现；这些是个人看法，不代表项目计划或性能结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jbkempf.com/blog/2026/dav1d-1.6.0/">dav 1 d 1 . 6 . 0 Concorde | Jean-Baptiste Kempf</a></li>
<li><a href="https://news.ycombinator.com/item?id=51071146">Dav 1 d 1 . 6 . 0 Concorde | Hacker News</a></li>

</ul>
</details>

**标签**: `#av1`, `#dav1d`, `#video-decoding`, `#performance-optimization`, `#open-source`

---

<a id="item-tech-news-6"></a>
### [Google DeepMind 为 Gemini 增加密码分析防护](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

Google DeepMind 宣布为 Gemini 推出专门的密码分析防护措施，旨在阻止模型被用于削弱广泛使用的密码学。该措施适用于 Gemini，具体执行范围和误报率仍不清楚。公告引发讨论：限制是否会波及合法的密码学与算法复杂度研究，以及执行时如何界定边界。

hackernews · rbinv · 12月27日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51074534)

**「背景」** 据 DeepMind 博客，这项防护旨在防止 Gemini 被用于破解广泛使用的密码方案；Google 同时在更新生成式 AI 禁止使用政策，并先从 Carbon 和 Neon 两款最新 Gemini 模型开始部署。现代密码学支撑互联网通信、金融系统和软件更新，这使模型被滥用来破坏加密体系成为直接的安全问题。

**「影响」** 使用 Gemini 进行密码学或算法复杂度研究的开发者和研究者，可能因相关提示触发拒绝或限制；由于具体判定标准尚不清楚，他们在依赖该模型的工作流中需要考虑误报并准备替代方案。

**「社区讨论」** 评论者质疑限制范围可能过宽：有人指出，证明现有方案是否足够强本身就是密码学研究，而“缩小计算复杂度类差距”的措辞可能被理解为对寻找更快困难问题算法的广泛禁令。也有评论认为安全性不应依赖保密，并指出实际影响将主要取决于误报率；一位评论者称，在网络安全场景中 Gemini 的误报率在前沿实验室中较低，这属于个人经验而非共识。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/">Dedicated cryptanalysis safeguards for Gemini - deepmind.google</a></li>
<li><a href="https://opentools.ai/news/google-deepmind-gemini-cryptanalysis-safeguards-carbon-neon">DeepMind adds cryptanalysis safeguards to Gemini | OpenTools</a></li>
<li><a href="https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/">Google says it’s adding guardrails to prevent Gemini from ...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#Gemini`, `#cryptanalysis`, `#AI policy`, `#model safeguards`

---
{% endraw %}
