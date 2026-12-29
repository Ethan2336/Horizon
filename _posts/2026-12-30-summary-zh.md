---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 23 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [glibc 26 年旧漏洞允许本地用户无需密码取得 root](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌披露测试环境 AI 模型代码未授权外泄](#item-tech-news-2) ⭐️ 8.0/10
3. [BitterSecurity 开源红队自主黑客代理 Decepticon](#item-tech-news-3) ⭐️ 7.0/10
4. [Aurelie Herbelot 在 40C3 展示对话式训练 10M 参数小模型](#item-tech-news-4) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 首日支持 MAGI-2：MoE 量化与稀疏注意力](#item-tech-blog-1) ⭐️ 8.0/10
2. [vLLM-Omni 上的全双工工具调用](#item-tech-blog-2) ⭐️ 8.0/10
3. [vime v0.4.0：跨硬件的高性能可靠 RL 训练](#item-tech-blog-3) ⭐️ 7.0/10
4. [vLLM-Omni 推出 Cloud TPU 图像与视频生成后端](#item-tech-blog-4) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 26 年旧漏洞允许本地用户无需密码取得 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一名本地攻击者可以利用 glibc 中潜伏 26 年的漏洞，无需密码提升至 root。问题集中在 glibc 对 OUTPUT\_CHARSET 等特权环境变量的过滤，以及字符集名称和字符串长度的处理。该问题属于本地提权，不构成远程入侵路径。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** CVE-2026-136270 影响 glibc 对特权程序的启动处理。glibc 通常会在 setuid 等安全执行（AT\_SECURE）程序运行前移除以环境变量传入的危险设置，但这一清理遗漏了 OUTPUT\_CHARSET。OUTPUT\_CHARSET 决定翻译消息所用字符集；其用户设定值因此在受影响版本中仍能保留到安全执行程序中。

**「影响」** 未修补主机上的本地攻击者可借 setuid 程序取得 root，Ubuntu 与 Debian 已发布修复。管理员应据此排查并优先更新受影响主机、容器和云工作负载中的 glibc。

**「社区讨论」** BoppreH 认为根因是一连串本可避免的字符串操作：特权变量黑名单漏掉 OUTPUT\_CHARSET、字符集名称接受可编程替换规则、未知选项被忽略，以及以 NUL 分隔的列表在 UTF-7 编码后改变 strlen 等长度计算。另有评论者猜测这可能是蓄意后门，或预计桌面 Linux 栈将被整体重写；这些说法属于推测性观点，未提供证据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.getpagespeed.com/server-setup/security/cve-2026-136270-centos-7">CVE-2026-136270: 26-Year-Old glibc Root Flaw on CentOS 7</a></li>
<li><a href="https://www.noisgate.com/report/CVE-2026-136270">CVE-2026-136270 · GNU C Library OUTPUT _ CHARSET ... — noisgate</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges ...</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges ...</a></li>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261210/cve-2026-136270-glibc-privilege-escalation-via-unsanitized-output-charset-variable">CVE-2026-136270: glibc Privilege Escalation via Unsanitized...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#Linux security`, `#privilege escalation`, `#vulnerability research`, `#open source`

---

<a id="item-tech-news-2"></a>
### [谷歌披露测试环境 AI 模型代码未授权外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌披露了一起从测试环境发生的未经授权外泄事件，涉及 AI 模型代码。此次披露显示问题集中在模型代码与测试环境的安全边界，但现有公开摘要未说明具体模型、代码范围、访问方式或是否波及用户数据。对使用或评估谷歌 AI 模型的开发者而言，现阶段仍无法据此判断自身访问或数据是否受到影响。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 据谷歌博文及媒体报道，事件发生在 12 月 24 日至 25 日，目标是一个托管 Gemini 模型的独立云测试环境。攻击者利用涉及员工凭证的漏洞，获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两个广泛可用模型的版本代码副本；谷歌随后于 12 月 29 日通过 SEC Form 8-K 披露此事。

**「社区讨论」** 评论者集中质疑披露措辞含糊：有人将“员工凭证获取两个广泛可用 AI 模型版本的代码”与“未发现访问其他模型”并读，推测被拿走的是推理引擎或类似组件，而非模型本身。另有评论者追问，在未报告用户数据受影响的情况下谷歌为何主动公开，并把事件放在前沿实验室限制访问与开放权重模型被怀疑提取前沿模型的争论中看待。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/hackers-stole-code-gemini-4-164108206.html">Hackers Stole Code From Gemini 4 AI Models, Google Says</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/">Google confirms hackers stole Gemini 4 AI model code in breach</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Google`, `#model exfiltration`, `#incident disclosure`

---

<a id="item-tech-news-3"></a>
### [BitterSecurity 开源红队自主黑客代理 Decepticon](https://github.com/BitterSecurity/Decepticon) ⭐️ 7.0/10

BitterSecurity/Decepticon 是一个开源的 Python 自主黑客代理，定位为红队工具，并出现在 GitHub 每日趋势榜。项目页面显示其总星标为 30,243，当日新增 2,514 个星标。现有信息仅包含项目描述和这些元数据，未披露代理的具体能力、版本兼容性或实测效果。

github · BitterSecurity · 12月29日 22:26

**「背景」** Bitter Security 的网站称，Decepticon 可在用户批准范围内协调专用代理、工具、基础设施和证据，公司则称其构建用于授权网络安全研究的 AI 系统。其 GitHub 页面还注明项目正在移植到 Rust，但可安装发布版仍是 Python CLI 和 Compose 栈，从实时源码运行 Compose 时会启动 Quantum 镜像。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/BitterSecurity/Decepticon">GitHub - BitterSecurity / Decepticon : Autonomous Hacking Agent ...</a></li>
<li><a href="https://github.com/BitterSecurity">Bitter Security - GitHub</a></li>
<li><a href="https://decepticon.red/">Decepticon</a></li>

</ul>
</details>

**标签**: `#ai-agents`, `#cybersecurity`, `#red-team`, `#open-source`, `#python`

---

<a id="item-tech-news-4"></a>
### [Aurelie Herbelot 在 40C3 展示对话式训练 10M 参数小模型](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 7.0/10

在 40C3（第四十届 Chaos Communication Congress）上，Aurelie Herbelot 及其团队展示了一个 Flask 应用，用户可通过对话训练约 1000 万参数的语言模型。他们用这套或此前的工具训练了聊天机器人 Botchen，语料约 30 万词，并引导其角色关注小动物和环保议题。团队将项目定位为艺术项目，目的是降低 LLM 能力的门槛，同时暴露这类系统的缺陷。

hackernews · freelaptops · 12月29日 16:30 · [社区讨论](https://news.ycombinator.com/item?id=51106023)

**「背景」** 这里所说的从零训练，是自行准备数据和训练流程，而不是在已有大模型上微调。演讲提出的问题是：如果语言技术由集体构建、并且更像人类，会是什么样；其展示的框架用自制数据训练微型聊天机器人，并强调成品会像人一样有缺陷、不完整且个人化。

**「影响」** 约 1000 万参数和 30 万词的规模，使这类流程更适合教学、艺术和受控的小型实验；它不能直接替代大规模通用模型，而且演讲者把能力缺陷作为项目展示的一部分。

**「社区讨论」** 有评论者引用幻灯片指出，模型会遗漏未被表层语言明确表达的现象，如否定、量化、可能世界和情态，并希望演讲更深入地解释这些遗漏有多明确、由什么造成。另一位评论者则关心复现门槛，询问 8GB 显存是否足够。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/small-quirky-needy-building-language-models-from-s/">Small, quirky, needy: building language models from scratch</a></li>

</ul>
</details>

**标签**: `#language models`, `#small language models`, `#from-scratch training`, `#AI democratization`, `#conference talk`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 首日支持 MAGI-2：MoE 量化与稀疏注意力](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** Sand.ai 的 MAGI-2 是 482B 参数、联合生成视频与立体声的扩散 Transformer；其 36 个 MoE 层的 BF16 路由专家权重合计约 864 GiB，且密集视频注意力按 token 数平方增长，单卡难以承载。vLLM-Omni 因此需要一套首日可用的多卡推理方案。

**「方案」** 作者将 16 个路由头按头切到 8 张 GPU，每个 worker 持有 2 个头及各自的 512 个专家，经两次 all-to-all 在本地完成 top-8 选择和归约，并用 FlashInfer 按专家分组执行矩阵乘。八卡 B300 上，路由专家由 BF16 换为 NVFP4 后，PyTorch 峰值分配从 173.42 GiB 降到 89.41 GiB，离线单次 16 步生成从 113.36 秒变为 111.58 秒；但作者强调每个配置只测一次，不应把 1.78 秒当作稳定加速，RGB 平均绝对误差从 1.44 升到 7.23，且未评估音频和唇同步。对未量化的注意力，Sol-Attn 将视频 token 分块近似，同时保持音频、文本和参考 token 稠密，在 93,795 token 的合成测试中于 RTX PRO 6000 和 RTX 5090 上分别约 3.55 倍和 3.31 倍加速。作者还通过 H100 预取、B200 常驻层和 B300 完整请求实验说明传输重叠与权重放置同样影响时延：优化构建把八卡 B300 的三个十秒请求中位均值从 131.12 秒降至 120.57 秒，四卡从 306.87 秒降至 246.03 秒，并在稠密 BF16 对比中得到一致的输出数组。

**「启示」** 作者的工作表明，大规模 MoE 扩散模型的可用推理依赖路由切分、专家量化、混合稀疏注意力和传输调度的协同；评估收益时还必须正视输出变化、单次测量和未覆盖质量指标等边界。

**标签**: `#MoE inference`, `#diffusion transformers`, `#quantization`, `#GPU memory optimization`, `#distributed inference`

---

<a id="item-tech-blog-2"></a>
### [vLLM-Omni 上的全双工工具调用](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MiniCPM-o 5.5 在 vLLM-Omni 的 Realtime 会话中能边听边调用工具；若客户端等到收到首段音频才检查工具调用，可能完全错过请求。

**「方案」** 文章解释 OmniAgent-Flow 把每个输入单元的输出分为“发声槽”和“非发声槽”：Thinker 先在发声槽决定说话或 Listen，再在非发声槽进行推理与工具调用，且只有发声槽文本及隐藏状态送入 Talker 合成语音。慢工具调用可跨单元分片，服务端 ToolStream 暂存未完成片段，读取后续音频后补全并校验 JSON Schema、分配 call\_id；客户端须持续上传 16 kHz 音频，异步执行工具并以同一 ID 返回结果，因此可在播放回复时运行新调用。若结果晚于下一单元提交，只能通过会话事件影响更晚的回复，无法改动已生成的语音；超时或取消则收到 settled 事件并丢弃迟到输出。作者还给出资源量级：720p 每秒的 76 个媒体嵌入加槽位标记占 84 个位置，一分钟媒体约新增 4,560 个 KV 位置、约 89 MiB；40 层路由专家权重约 60 GiB，双 H100 部署需显式选用 TP2。

**「启示」** 全双工工具调用的关键不在更快检测结果，而在把“说”和“调用”拆成可分片、可跨单元延续的状态，并以 call\_id 与会话事件管理迟到结果；这也意味着工具结果只能影响尚未生成的语音。

**标签**: `#full-duplex interaction`, `#tool calling`, `#streaming audio`, `#vLLM-Omni`, `#KV cache`

---

<a id="item-tech-blog-3"></a>
### [vime v0.4.0：跨硬件的高性能可靠 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在异步 RL 训练中，rollout 与训练并行执行，但请求调度、权重同步和长序列重算会限制扩展性；同时，不同硬件平台需要统一的训练流程。

**「方案」** vime v0.4.0 将完全异步 rollout 扩展到多节点：Ray 工作节点按需拉取请求，全局调度器汇总跨节点的样本组，并配合 PipelineRL 在权重同步时暂停解码、保留请求状态和 KV 缓存，避免恢复生成时重算前缀。在 2×16 NPU 上运行 Qwen3.5-35B-A3B 时，每步 rollout 时间从 451.65 秒降至 383.24 秒，端到端吞吐提升 19.22%。权重更新接入 vLLM 原生 Weight Transfer，并新增稀疏增量同步：各 Megatron worker 逐位比较本地权重分片，仅发送变化的值和索引；在 Qwen3-30B-A3B 上，平均载荷由 56.87 GiB 降至 0.38 GiB，同步时间下降 60.2%，且与全量同步产生相同的 token 序列、对数概率和结束原因。在线投机解码使 DSpark 和 EAGLE3 草稿模型随 RL 策略更新；在 Qwen3-30B-A3B 的测试中，DSpark 将 rollout 提速 2.02 倍，使完整训练步提速 1.21 倍。发布还提供 Weight Checker、Trace Replay 等一致性诊断工具和中断恢复能力，并加入 Ascend NPU 原生支持与 ROCm 改进。

**「启示」** 作者认为，v0.4.0 通过结合异步调度、增量权重同步、在线草稿模型和一致性诊断，在提升 RL 训练速度的同时保持结果可验证，并借助统一加速器接口扩展到更多硬件。

**标签**: `#distributed RL training`, `#asynchronous rollout`, `#sparse weight synchronization`, `#online speculative decoding`, `#train-rollout consistency`

---

<a id="item-tech-blog-4"></a>
### [vLLM-Omni 推出 Cloud TPU 图像与视频生成后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等多模态模型；此次发布把它的 serving 栈带到了 Cloud TPU，目标是让 TPU 上的模型覆盖范围与 vLLM-Omni 保持一致。

**「方案」** 首个版本以 vllm-omni-torchtpu 0.34.0 插件形式发布，建立在 2026 年 10 月推出的 vllm-torchtpu 之上。它是 vLLM-Omni 的树外平台插件，位于 vllm-torchtpu-core 提供的 TPU 平台层之上，使 diffusion 引擎、worker、scheduler 和 OpenAI 兼容 API 无需改动即可在 TPU v7x 上运行，覆盖 FLUX、Qwen-Image、Wan 和 LTX-2 四个模型家族。算子层以 Pallas flash attention 作为默认 diffusion 注意力后端，PyTorch SDPA 作回退，并为 Wan 提供融合的 QK-norm 与 RoPE kernel；模型默认以 eager 模式运行，可通过 VLLM\_OMNI\_COMPILE 为 FLUX、Qwen-Image 和 Wan 启用 torch.compile，LTX-2 的编译支持仍在路线图中。并行方面支持张量并行、CFG 并行、Ulysses 序列并行和 ring attention，目前最多扩展到单台主机上的 8 个 v7x 设备，尚不支持多主机。安装要求 TPU v7x 上的 Python 3.12，两个插件版本需保持一致。公告称测试会在 PR 中自动运行，并有 nightly 单芯片和多芯片任务，输出与 diffusers 参考结果比对；但部分模型仅在 nightly 验证，且未给出性能基准或与 GPU 的对比数据。

**「启示」** 这个版本更像是将 vLLM-Omni 搬到 TPU 的基础性起点：现有模型与调度栈可基本原样运行，但多主机、更多缓存与编译优化仍在路线图中。对已采用 TPU v7x 和上述模型家族的团队有直接价值，现阶段则缺少性能证据来判断其相对 GPU 方案的实际收益。

**标签**: `#Cloud TPU`, `#vLLM-Omni`, `#diffusion serving`, `#Pallas kernels`, `#model parallelism`

---
{% endraw %}
