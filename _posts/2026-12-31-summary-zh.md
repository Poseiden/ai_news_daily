---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 187 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [阿里 Qwen 发布 Qwen-Audio-4 系列:全双工实时语音、ASR 与 TTS 三款模型](#item-tech-news-1) ⭐️ 7.0/10
2. [Letta 实验：点对点智能体协作在 vLLM 解码优化上大幅领先](#item-tech-news-2) ⭐️ 6.0/10
3. [阿里发布 Qwen-Image-3.5：主打百轮连续编辑与原生透明输出](#item-tech-news-3) ⭐️ 5.0/10
4. [Unsloth 开源 Creative Studio：本地生图、视频与音频，默认改用 GGUF 推理](#item-tech-news-4) ⭐️ 5.0/10
5. [推文称 Qwen4-35B-A3B 量化版权重内存降至 12–15GB](#item-tech-news-5) ⭐️ 5.0/10
6. [蚂蚁开源 Agent-Venus 电脑操作 agent：125B/35B 双版本与许可证差异](#item-tech-news-6) ⭐️ 5.0/10
7. [开发者实测 MiniMax H3 本地生成：M1 Max 约 9 分半出 5 秒片段](#item-tech-news-7) ⭐️ 5.0/10
8. [Latent Space Programming：LLM 用代码改写生成模型的潜在状态](#item-tech-news-8) ⭐️ 5.0/10
9. [BLACKBOX AI 开源 WeightGuard-4B：纯 CPU 检测并移除权重后门](#item-tech-news-9) ⭐️ 5.0/10
10. [中国电信开源 Xing4.1-Flash：285B MoE、17B 激活参数](#item-tech-news-10) ⭐️ 4.0/10
11. [Oracle 或借款 157 亿美元采购 OpenAI 芯片，Qwen 同日发布图像与语音模型](#item-tech-news-11) ⭐️ 4.0/10
12. [推文宣传按“循环率”排名的 83 个去审查模型路由服务](#item-tech-news-12) ⭐️ 4.0/10
13. [推文澄清:4.2GB 量化权重不等于完整显存需求](#item-tech-news-13) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [阿里 Qwen 发布 Qwen-Audio-4 系列:全双工实时语音、ASR 与 TTS 三款模型](https://x.com/Alibaba_Qwen/status/2138470285439598687) ⭐️ 7.0/10

阿里通义千问团队宣布推出 Qwen-Audio-4 系列,包含三款专用模型:Qwen-Audio-4-Live 是原生全双工模型,可同时听与说,使对话与任务执行并行进行;Qwen-Audio-4-ASR 支持 153 种语言的上下文增强识别,并具备实时说话人分离、视觉上下文和可控文本规整能力;Qwen-Audio-4-TTS 支持 138 种语言的可控语音生成,可独立控制音色与说话风格。团队表示该系列现已可用,并附上了三款模型的体验链接。公告本身未给出基准测试成绩、模型架构与训练细节、许可证信息或技术报告,因此上述能力目前仍属厂商自述,尚无独立评测佐证。

twitter · Alibaba\_Qwen · 12月31日 03:00

**「背景」** 千问此前的开源语音识别工作 Qwen3-ASR 系列包含 Qwen3-ASR-1.7B 与 Qwen3-ASR-0.6B 两个版本,支持语言识别以及 52 种语言和方言的语音识别,二者都依托基础模型 Qwen3-Omni 的大规模语音训练数据与音频理解能力。本次 Qwen-Audio-4 系列则把识别语言范围扩展到 153 种,并将实时全双工语音交互与语音合成一并纳入同一家族。

**「对开发者的影响」** 计划把该系列接入语音智能体的开发者,目前只能凭公告中的功能描述做初步选型:语言覆盖数、并行任务执行等关键指标都缺少可核验的数据。全双工对话模型的轮次切换能力已有公开评测维度可依,例如 Qwen-Audio-Agent 技术报告提出的 Full-Duplex-Bench 用于评估全双工口语对话模型的轮次切换表现,开发者可据此自行测试,而不是直接采信厂商结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/QwenLM/Qwen3-ASR">GitHub - QwenLM/ Qwen 3- ASR : Qwen 3- ASR is an open-source series ...</a></li>
<li><a href="https://arxiv.org/pdf/2609.25195">Qwen - Audio - Agent Technical Report</a></li>

</ul>
</details>

**标签**: `#speech-ai`, `#model-release`, `#alibaba-qwen`, `#text-to-speech`, `#voice-agents`

---

<a id="item-tech-news-2"></a>
### [Letta 实验：点对点智能体协作在 vLLM 解码优化上大幅领先](https://x.com/LLLMagentic/status/2138496723458609190) ⭐️ 6.0/10

一条社交媒体帖子转述了 Letta 的实验结论：在模型、8 张 B300 GPU 和 6 小时时限都相同的情况下，只改变多智能体的协作方式，就把 vLLM 解码加速任务的结果从 +12.6% 提升到 +42.3%。帖子列出三种被测试的 swarm 设计——Message Board（工作智能体向共享频道发帖并互相私信）、Metaharness（一个管理者加彼此隔离的工作智能体，也是多数智能体产品的默认形态）和 Dynamic Workflows（编排者写代码来生成工作智能体），并称点对点方式胜出，举例说有智能体发现队友的优化写错后由另一个修复、第三个在 36 秒内私信送来了边界情况修复。帖子同时给出两点保留：话多的 swarm 更贵，因为交流本身就消耗 token；swarm 也会拉大模型之间的差距——GPT-6.3 Astra 从单体的 +13.7% 升到 swarm 的 +33.6%，而 DeepSeek V4.1 Flash 只从 +6.8% 升到 +11.3%。这些数字来自 Letta 自己的实验、经一条被截断的推文转述，未给出方法、运行次数或方差，也没有独立验证。

twitter · LLLMagentic · 12月31日 04:45

**「背景」** Letta 在博客《Studying Swarm Architectures》中描述了这三类 swarm 架构：Message Board、Metaharness 与 Dynamic Workflows，并指出智能体也可以通过专用 SDK 写代码来编排 swarm。帖子所说的“管理者加隔离工作智能体”对应其中的 Metaharness，即多数智能体产品的默认做法。

**「影响」** 对已经在搭多智能体系统的团队来说，这条结论把“智能体之间能否直接通信”变成需要显式权衡的设计项：点对点拓扑通常实现更简单，但在规模变大后更难调试，而点对点网络分散控制权、避免单点故障，代价是失去中心协调者带来的可控性。按帖子的说法，放开智能体间通信还会直接抬高 token 开销，因此需要在结果提升、成本与可观测性之间做取舍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.letta.com/blog/studying-swarm-architectures/">Studying Swarm Architectures | Letta</a></li>
<li><a href="https://www.naxtre.com/blogs/multi-agent-ai-system-architecture-production">Multi - Agent AI System: Architecture for Production Apps</a></li>
<li><a href="https://inferensys.com/differences/agentic-workflow-orchestration-frameworks/multi-agent-topology-patterns/supervisor-worker-topology-vs-peer-to-peer-agent-networks">Supervisor- Worker vs Peer - to - Peer Agent Networks</a></li>

</ul>
</details>

**标签**: `#multi-agent-systems`, `#agent-orchestration`, `#llm-inference-optimization`, `#benchmarks`, `#ai-engineering`

---

<a id="item-tech-news-3"></a>
### [阿里发布 Qwen-Image-3.5：主打百轮连续编辑与原生透明输出](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 5.0/10

阿里千问团队于 2026 年 12 月 30 日发布 Qwen-Image-3.5，一个统一的图像生成与编辑模型，支持文生图、图生图和多轮编辑。官方列出的主要升级包括：连续 100 轮以上编辑仍保持像素级一致性、最多融合 10 张参考图、直接输出 RGBA 四通道透明图，以及原生渲染数十种语言的文字。定价按张计算：输入图 0.008 美元（1K 与 2K 同价），输出 1K 为 0.012 美元、2K 为 0.024 美元，并提供了官方博客与 QwenCloud 入口。上述能力与稳定性均为厂商自述，公告本身未给出评测方法、架构细节或与上一版本的对比数据。

twitter · Alibaba\_Qwen · 12月30日 08:05

**「背景」** QwenCloud 模型页把 Qwen-Image-3.5 描述为面向图像生成与编辑的统一模型，并称相比前代推理更快、视觉一致性更好。第三方榜单 Image Edit Arena 显示，它是一个来自阿里的专有（非开放权重）模型，在 68 个模型中以 1,481 分排名第 4。

**「影响」** 按官方单价推算，实际单次成本高于宣传中"每张一分钱"的直觉：编辑时输入图要单独计费，单张 1K 图改一次为 0.020 美元、2K 为 0.032 美元，若连续 100 轮且每轮都回传上一张图，累计约 2 至 3.2 美元。第三方梳理还称目前 Hugging Face 官方仓库尚无 Qwen-Image-3.5 权重，只能通过云端 API 调用，因此需要本地部署或自带商用授权的团队暂时用不上它，只能考虑此前版本。第三方介绍也指出，该模型建立在 Qwen Image 3.0 Pro 之上，新增了连续编辑专用模式、最多 10 张参考图与原生透明输出。

**「社区讨论」** 转发的第三方推文中，一位中文博主指出评论区把价格误传成"约 0.01 美元一次"，实际改图要同时计入输入图费用，并称官方仓库尚未放出权重；日文博主则提醒"100 轮编辑不崩"来自官方演示，日语细字排版和实际素材的耐受度仍需自行实测。另有土耳其博主称官方语言列表中没有土耳其语，属于厂商公告未覆盖的限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1">Qwen - Image - 3 . 5 - QwenCloud</a></li>
<li><a href="https://arena.ai/leaderboard/image/image-edit/single-image/models/qwen-image-3.5-xom5">Qwen - Image - 3 . 5 : rank, score, and price on the Image Edit Arena</a></li>
<li><a href="https://nanobanana.io/models/qwen-image-3-5">Qwen Image 3 . 5 AI Image Generator &amp; Editor | Nano Banana</a></li>

</ul>
</details>

**标签**: `#generative-ai`, `#image-generation`, `#model-release`, `#alibaba-qwen`, `#multimodal-ai`

---

<a id="item-tech-news-4"></a>
### [Unsloth 开源 Creative Studio：本地生图、视频与音频，默认改用 GGUF 推理](https://x.com/superalesha/status/2138298541118501258) ⭐️ 5.0/10

Unsloth 推出免费开源的桌面应用 Creative Studio，把本地生图、带声音的视频生成、语音合成与声音克隆、音乐分轨（stem）分离和聊天整合进同一个界面，支持 Mac、Windows 和 Linux。最实际的改动是打包方式：聊天、图像、视频和音频默认走 GGUF 推理，因此新的 Windows 与 Linux 安装不再下载 PyTorch（约 1 到 2 GB），只有在点击训练 LoRA 时才会拉取。功能上，帖子列出的模型包括用 MiniMax-H3 或 LTX-2.5 生成带声音的视频、用 Qwen-Image-2.1 圈选区域加文字描述来改图、用 FLUX 3 生图，以及 PocketTTS 与 Kokoro（可在 CPU 上运行）和可从 10 秒音频克隆音色的 Qwen3-TTS；聊天界面还提供 OpenAI 兼容 API。帖子同时转述了 Unsloth 引擎侧的官方性能数据，例如 Qwen4 解码提速超过 10%、RTX 5090 上小 safetensors 快 2.5 到 12 倍、16 GB RX 9060 XT 上 Krea-2-Turbo 出图从 32 到 55 秒降到约 15 秒——这些都是厂商自述结果，尚无独立验证。

twitter · superalesha · 12月30日 15:37

**「背景」** GGUF 是一种常用于本地推理的量化模型文件格式，可以在不依赖 PyTorch 运行时的情况下加载模型，这也是本次安装体积变化的技术前提。此前把本地生成拼成完整工作流，通常意味着为不同工具分别配置 Python 环境、处理 CUDA 依赖，或依赖 ComfyUI 能否直接跑通——原帖正是把这种分散状态作为对比对象。

**「对使用者的影响」** 对 Windows 和 Linux 用户来说，首次上手不再需要先等 1 到 2 GB 的 PyTorch 下载，Kokoro、PocketTTS 这类小模型甚至可以在无独立 GPU 的机器上离线运行；但按其中一条转述帖的说法，视频生成仍需 GPU 或 Apple Silicon Mac，且桌面版目前处于 beta 阶段，因此把它当作云端服务的完整替代并不合适。想沿用 LoRA 训练流程的用户则要注意，PyTorch 仍会在触发训练时被下载。

**标签**: `#local-ai`, `#open-source`, `#generative-ai`, `#model-inference`, `#developer-tools`

---

<a id="item-tech-news-5"></a>
### [推文称 Qwen4-35B-A3B 量化版权重内存降至 12–15GB](https://x.com/lemonDefi1/status/2138497175042560500) ⭐️ 5.0/10

一条被截断的推文串在罗列 Qwen4-35B-A3B 的 GGUF 量化档位：其中 IQ2\_S 约 11.88GB，被称为所列配置中体积最小、并“据称”保留 95.3% 的参考性能；帖子称权重内存需求从约 69GB 降到 12–15GB，使开发者可以借助显存加系统内存的组合在低至 4GB 显存的显卡上运行，而舒适部署的建议约为 16GB 显存。帖子同时提醒，模型文件大小不等于运行时内存，KV 缓存、推理缓冲、临时张量与后端开销都会额外占用内存，RAM 与显存之间反复搬运权重会增加延迟，实际速度取决于 CPU、内存带宽、GPU、PCIe 连接和推理引擎。这些数字在原文中均以“据称”表述，未附基准测试表、测试方法或指向一手证据的链接，属于社区转述而非官方发布说明。

twitter · lemonDefi1 · 12月31日 04:47

**「背景」** 量化通过降低表示模型参数所需的位数来压缩权重体积，GGUF 则是 llama.cpp 生态使用的模型文件格式，IQ2\_S、IQ3\_XXS 等名称指的是不同的量化档位。社区已在 Hugging Face 上发布多种 Qwen4-35B-A3B 的 GGUF 量化文件（如 IQ2\_XXS、IQ3\_XXS），有发布者在相同张量类型下报告，加入校准与重要性矩阵可使 358 轮测试上的 KL 偏差按档位不同下降 4%（Q6\_K\_XL）到 25%（IQ1\_S），说明各档位的实际质量差异需要实测，不能只看文件名。

**「影响」** 帖子给出的“4GB 显存即可运行”没有一手证据支撑，而第三方硬件查询站点的口径明显更保守：canitrun.dev 称 Qwen4-35B-A3B 面向 32GB 及以上显卡，并需要约 12GB 空闲系统内存用于 n-gram 表。可以确认的是运行路径本身存在——Unsloth 文档说明该模型可通过 GGUF 在 llama.cpp 与 Unsloth Desktop 中运行——因此打算本地部署的开发者应先确认所用推理引擎版本是否已支持该模型，并以本机实测的加载与生成速度为准，而不是直接采用推文中的显存门槛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B-GGUF">bottlecapai/ThinkingCap- Qwen 4 - 35 B - A 3 B - GGUF · Hugging Face</a></li>
<li><a href="https://canitrun.dev/models/qwen4-35b-a3b/">Qwen 4 35 B - A 3 B VRAM Requirements</a></li>
<li><a href="https://unsloth.ai/docs/models/qwen4">Qwen 4 35 B - A 3 B : How to Run Locally | Unsloth Documentation</a></li>

</ul>
</details>

**标签**: `#model-quantization`, `#llm-inference`, `#consumer-gpus`, `#open-source-ai`, `#gguf`

---

<a id="item-tech-news-6"></a>
### [蚂蚁开源 Agent-Venus 电脑操作 agent：125B/35B 双版本与许可证差异](https://x.com/Dejavufs/status/2138497518535143691) ⭐️ 5.0/10

蚂蚁 Venus 团队在 12 月 23 日放出两套开源权重的电脑操作 agent 模型：Agent-Venus-125BA6B（总参数 125B、激活 6B）与 Agent-Venus-35BA3B（总参数 35B、激活 3B），两者都能调用工具、处理文件、操作浏览器和桌面应用。两个版本的许可证不同：35B 版为 Apache 2.0，125B 版为 Qwen Community License，商用前需分别确认。推文作者同时提醒，35B 权重约 113.7GB，官方 vLLM 示例自述未做端到端 GPU 验证，而他本人尚未实跑，所引用的成绩均为官方口径。

twitter · Dejavufs · 12月31日 04:48

**「背景」** computer-use agent 指能看屏幕、操作鼠标键盘并调用工具完成多步任务的模型，其能力通常靠 OSWorld 这类桌面任务基准衡量。Agent-Venus 由蚂蚁集团 Venus 团队发布，官方项目页将其描述为可使用工具、在终端工作、联网搜索并操作桌面应用的多模态 agent 家族；Hugging Face 模型卡给出的 vLLM 示例是在单张 GPU 上以 BF16 权重、256K 上下文提供 Agent-Venus-35BA3B 服务，并提示需按硬件调整并行度与上下文长度。

**「影响」** 对考虑自托管的团队，现实门槛在硬件与许可：35B 权重约 113.7GB，个人显卡难以承载，需要先考虑量化或租用服务器，商用则要在 Apache 2.0 的 35B 与 Qwen Community License 的 125B 之间做选择。官方公布的分数在自行复现前也应谨慎对待——computer-use 基准本身存在样例错误问题，OSWorld 已推出 OSWorld-Verified 版本，修正社区报告的样例并更新基准结果，说明榜单数字需要按具体评测环境核对。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/inclusionAI/Agent-Venus-35BA3B">inclusionAI/ Agent - Venus -35BA 3 B · Hugging Face</a></li>
<li><a href="https://www.inclusion-ai.org/Agent-Venus/">Agent - Venus — Venus Team, Ant Group</a></li>
<li><a href="https://osworld-v1.xlang.ai/?ref=ai-360.online">OSWorld : Benchmarking Multimodal Agents for Open-Ended Tasks...</a></li>

</ul>
</details>

**标签**: `#ai-agents`, `#open-source-models`, `#computer-use`, `#model-release`, `#self-hosting`

---

<a id="item-tech-news-7"></a>
### [开发者实测 MiniMax H3 本地生成：M1 Max 约 9 分半出 5 秒片段](https://x.com/ishinao/status/2138493185966133758) ⭐️ 5.0/10

开发者 @ishinao 用本地视频生成模型 MiniMax H3（Phosphene 5.2.35 / Compact Fast）制作了一条 51.5 秒的短片，并给出实测耗时：在 448×768、24fps 条件下，一个约 5.17 秒的镜头在 32GB 的 M1 Max Mac Studio 上约需 9 分半，在 32GB 的 M4 MacBook 上约需 17 分钟。他用这两台机器并行生成，前 10 个镜头一小时出头完成，加上追加镜头、修改、配音、字幕与剪辑，从策划到成片约 2.5 小时；起始帧图来自 OpenAI 图像 API，视频与语音（Qwen3-TTS）在本地运行，剪辑使用 Palmier Pro。他还把 H3 的 Vulkan 版本装到一台 HP OMEN 15（Core i7-9750H、RTX 2070 Max-Q 8GB 显存、16GB 内存）上尝试，虽然能运行，但生成 256×448、1.625 秒的片段花了 22 分 26 秒，他判断是内存不足导致 SSD 卸载开销过大。需要注意的是，这是一次个人单点实测，未说明测试方法，也没有与其他模型或画质指标做对比。

twitter · ishinao · 12月31日 04:31

**「背景：MiniMax H3 是什么」** MiniMax H3 是一个开放权重的通用全模态生成模型，可在单一上下文中接受文本、图像、视频与音频输入，并生成带原生立体声音频、最高 2K 分辨率、最长 15 秒的视频。由于单次生成时长上限在 15 秒以内，几十秒的短片通常需要按镜头分段生成再拼接，这也是该帖按“镜头”统计耗时的原因。

**「对本地部署的意义」** 就这组数据而言，32GB 的 Apple Silicon 机器生成一个约 5 秒的低分辨率片段需要 10 到 17 分钟，要做几十秒的短片就必须依赖多镜头并行；而 8GB 显存、16GB 内存的旧笔记本会因内存不足触发 SSD 卸载，按作者的说法在当前配置下不可用。显存与系统内存需求（包括 GGUF 量化、AMD 与 Apple Silicon 平台的情况）也是本地部署 MiniMax H3 时需要先确认的配置项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/MiniMaxAI/MiniMax-H3">MiniMaxAI/ MiniMax - H 3 · Hugging Face</a></li>
<li><a href="https://fal.ai/minimax-h3">MiniMax H 3 - Open - Weights General -Purpose Multimodal Video Model</a></li>
<li><a href="https://kingy.ai/ai/ai-guides/minimax-h3-comfyui-local-guide/">MiniMax H 3 ComfyUI Guide: Setup, VRAM , Workflows &amp; Fixes</a></li>

</ul>
</details>

**标签**: `#video-generation`, `#local-inference`, `#apple-silicon`, `#benchmarks`, `#ai-tooling`

---

<a id="item-tech-news-8"></a>
### [Latent Space Programming：LLM 用代码改写生成模型的潜在状态](https://x.com/h_a_t_a_r_a_k_e/status/2138488417935864226) ⭐️ 5.0/10

卡内基梅隆大学 Deepak Pathak 等人提出的「Latent Space Programming（LSP）」，让另一个 LLM 在生成模型产出的过程中读取并改写其潜在状态，用代码而非直接改动像素来调整镜头运动、光照和物体轨迹。研究团队称，配合视频模型 MiniMax H3 使用时，Physics-IQ Verified 分数从 39.8% 升至 64.9%，超过此前最高记录，且无需再训练或修改权重。这些数字目前仍属团队自述，论文标注为即将公开，尚无第三方复现；在生成循环中加入 LLM 也会增加成本与延迟。本条内容本身是日语要点整理，转述一段 3 分 44 秒的讲解视频，未提供代码或独立验证。

twitter · h\_a\_t\_a\_r\_a\_k\_e · 12月31日 04:12

**「背景」** 潜在状态（latent states）指模型在生成过程中计算出的中间表示，而不是最终输出。项目主页将 LSP 描述为由 LLM 编写程序去写入这些潜在状态、并接收输出反馈的闭环，作者列为 Shantanu Jaiswal、Anurag Bagchi、Martial Hebert 与 Deepak Pathak。

**「影响」** 对关注 Physics-IQ Verified 的团队而言，64.9% 在论文与复现出现前只能算自报成绩：第三方榜单收录页指出，各实验室自选评测设置，自报数字可能高于同一模型的独立运行结果，且榜单也会收录仅见于预印本或发布公告、尚无公开可用版本的模型。若考虑在视频或 3D 制作流程中采用 LSP，需要把额外 LLM 调用带来的成本与延迟一并计入。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://latent-space-programming.github.io/">Latent Space Programming</a></li>
<li><a href="https://www.benchmarkalmanac.com/benchmarks/physics-iq-verified/">Physics - IQ Verified leaderboard and scores ... | Benchmark Almanac</a></li>
<li><a href="https://physics-iq-verified.anates.ai/">Physics - IQ Verified</a></li>

</ul>
</details>

**标签**: `#generative-models`, `#video-generation`, `#interpretability`, `#research-digest`, `#unverified-claims`

---

<a id="item-tech-news-9"></a>
### [BLACKBOX AI 开源 WeightGuard-4B：纯 CPU 检测并移除权重后门](https://x.com/HBDS791095/status/2138246088486449638) ⭐️ 5.0/10

BLACKBOX AI 以 Apache-2.0 协议在 Hugging Face 上发布了 4B 规模的 BLACKBOX-WeightGuard-4B，声称无需 GPU、纯 CPU 即可分析模型权重矩阵、检测隐藏后门，并对被投毒的 LoRA 做免重训的"剔除"修复。据推文转述的官方模型卡，该模型基于 Qwen3-4B-Instruct-2507，检测耗时 1.3 秒、修复耗时 0.46 秒；被白盒消融后的越狱成功率从 30.35% 降至 0.32%，MMLU-Pro 由 50.0% 升至 50.5%、MBPP 保持 83.0%；在 1,305 个真实模型/LoRA 的测试中报告 42/42 的木马召回、0/39 的干净微调误报，以及 PADBench 未知攻击家族盲测 0.9621 的 Macro AUROC。推文还称该工具会输出标准 CI 退出码、GitHub Code Scanning 的 SARIF v2.1.0 报告和 OWASP CycloneDX v1.6 ML-BOM 清单。需要强调的是，上述全部数字都来自厂商自己的模型卡，由单一账号转述，目前没有独立复现或第三方验证。

twitter · HBDS791095 · 12月30日 12:09

**「背景：权重后门与常见排查方式」** 模型权重后门指在微调或合并阶段被植入的隐藏触发行为，一种常见排查思路是把下载模型的每个张量与其声称的基座模型做权重差分比对，逐张量衡量偏移量（tool-1-2）。WeightGuard 声称走的是另一条路线：不依赖黑名单或后门样本，直接分析权重矩阵本身，并额外提供"抗消融"加固，对应社区中用脚本移除模型安全拒绝行为的 abliteration 做法。

**「对使用者的实际影响」** 对要把模型纳入供应链把关的团队，SARIF v2.1.0 与 CycloneDX v1.6 ML-BOM 输出意味着结果可以进入现有的 GitHub Code Scanning 流程，但鉴于所有性能与召回数字仅有厂商自测，采用前应在自己的模型集上复现。该工具声称加固的对象也确有现实需求：Qwen3-4B-Instruct-2507 的消融（abliterated）衍生版本已通过 Ollama、GitHub 上的 Heretic 等渠道公开分发（tool-3-2、tool-3-3），使用这类权重的开发者是直接的受影响群体。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://agentspulse.github.io/tutorials/llm-backdoor-detection/">LLM Backdoor Detection : Lessons From a Poisoned... | AgentsPulse</a></li>
<li><a href="https://ollama.com/richardyoung/qwen3-4b-instruct-2507-abliterated">richardyoung/ qwen 3 - 4 b - instruct - 2507 -abliterated</a></li>
<li><a href="https://github.com/rebrma/heretic-jailbreak">GitHub - rebrma/heretic- jailbreak : Fully automatic censorship removal...</a></li>

</ul>
</details>

**标签**: `#ai-security`, `#model-supply-chain`, `#open-source`, `#llm-fine-tuning`, `#devops-tooling`

---

<a id="item-tech-news-10"></a>
### [中国电信开源 Xing4.1-Flash：285B MoE、17B 激活参数](https://x.com/SmartNFC/status/2138496586472935539) ⭐️ 4.0/10

一条推文称，中国电信的 AI 团队以 Apache 2.0 许可开源了 Xing4.1-Flash：一个总参数 2850 亿、每 token 激活 170 亿的 MoE 模型，在 8192 颗华为升腾 910C 上用 MindSpore 训练，原生支持 100 万 token 上下文。推文同时给出 SWE-Bench ProMax 65.6 分、对比 DeepSeek-V4.1-Flash-1017 的 45 分，但这一成绩为自报数据，所引材料中没有第三方榜单或评测方法说明。除规格与许可声明外，该推文未提供训练细节、评测口径或复现说明。

twitter · SmartNFC · 12月31日 04:44

**「背景」** 中国电信此前已发布 Xing 4.1-Preview，同样是一个 2850 亿参数的稀疏 MoE 模型，在升腾 910C 上训练、原生 100 万上下文并采用 Apache 2.0 许可，其技术报告还说明了芯片约束如何影响架构选择（tool-2-1、tool-2-3）。本次的 Xing4.1-Flash 属于同一产品线的后续版本，其规格已出现在 Hugging Face 的 XingChen-AGI/Xing4.1-Flash 模型卡上，标注 8192 颗升腾 910C 加 MindSpore 训练框架、2850 亿总参数与 170 亿激活参数，并称面向智能体式编码与长程复杂任务（tool-2-2）。

**「对使用者的影响」** 模型卡说明，SWE-Bench ProMax 成绩是用 mini-swe-agent 2.4.6 评测框架、max\_turns=300、200K 上下文窗口跑出的内部结果，而非外部榜单成绩（tool-3-1）；对比基线一侧，DeepSeek 的编码智能体分数使用的是 Claude Code 框架，相关榜单行在独立机构测试前仅作展示、不参与排名（tool-3-2）。因此 65.6 对 45 的差距不能视为同条件对比，考虑采用该模型的团队应以自有任务重跑评测，再判断其是否满足需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nexusai-tech.com/ai-insights/china-telecom-xing4-1-ascend-910c-preview">Xing 4 . 1 -Preview Trained on Ascend 910 C : Implications for Chips...</a></li>
<li><a href="https://huggingface.co/XingChen-AGI/Xing4.1-Flash">XingChen-AGI/ Xing 4 . 1 - Flash · Hugging Face</a></li>
<li><a href="https://getaibook.com/news/china-telecom-xing4-1-preview-285b-ascend-910c-open-weights/">China Telecom open - sources Xing 4 . 1 -Preview: a 285 B model...</a></li>
<li><a href="https://benchlm.ai/models/deepseek-v4-1-flash-1214">DeepSeek V 4 . 1 Flash 1214 Benchmarks , Pricing &amp; Speed</a></li>

</ul>
</details>

**标签**: `#open-source-ai`, `#model-release`, `#china-ai-ecosystem`, `#ai-hardware`, `#llm-benchmarks`

---

<a id="item-tech-news-11"></a>
### [Oracle 或借款 157 亿美元采购 OpenAI 芯片，Qwen 同日发布图像与语音模型](https://x.com/ChaiWithAi/status/2138494782255280571) ⭐️ 4.0/10

这是一份社交媒体聚合日报，其中最具体的一条是：The Information 于 12 月 29 日报道，甲骨文安排从博通借入最多 157 亿美元，用于购买 OpenAI 自研的 Jalapeño 推理芯片，结构上可能由甲骨文持有硬件再回租给 OpenAI。双方的备案文件确实披露了金额相符的 157 亿美元供应商贷款条款（可在 2029 年 3 月 29 日前提取、固定利率 5.5%，截至 11 月 30 日尚未提取），但两份文件都没有点名对方公司或芯片，路透社无法核实该报道，三家公司也均未确认，因此交易对手身份仍属“报道”而非“已确认”。同样在 12 月 30 日，阿里发布 Qwen-Image-3.5 与 Qwen-Audio-4 两个模型家族，两者均为托管 API、未公布开放权重，语言覆盖与排名等指标为阿里自述、未经独立复现。路透社 12 月 30 日援引知情消息人士称，Anthropic 检测并挫败了入侵尝试，称源代码、客户与员工数据、模型及权重均未受影响，但无法确认是否与谷歌 Gemini 代码失窃事件出自同一攻击者。

twitter · ChaiWithAi · 12月31日 04:37

**「背景」** Qwen-Image 与 Qwen-Audio 是阿里已有的模型产品线，此次是两条线各自更新一代。QwenCloud 的模型页把 Qwen-Image-3.5 描述为统一图像生成与编辑的模型，支持文生图、图生图等流程，并称相比前代推理更快、视觉一致性更好。

**「影响」** 谷歌在 12 月 29 日的博文中披露，攻击者利用一名员工的凭证进入托管 Gemini 模型的独立云端测试环境；此前 Mistral AI 在 11 月发生过安全事件，9 月 Anthropic 也曾称发现有攻击者试图访问未发布模型。把这些事件放在一起看，对使用前沿模型的组织而言，现实的风险点在于预发布模型所在测试环境的凭证管理与隔离，而不只是边界防护；Anthropic 方面则表示未发现任何数据被窃取。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://newaimodels.org/organizations/alibaba">Alibaba Qwen AI Model Release History (80 Entries)</a></li>
<li><a href="https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1">Qwen - Image - 3 . 5 - QwenCloud</a></li>
<li><a href="https://www.breitbart.com/tech/2026/12/30/google-says-hacker-stole-gemini-ai-code-in-cloud-breach/">Google Says Hacker Stole Gemini AI Code in Cloud Breach</a></li>
<li><a href="https://appleinsider.com/articles/26/12/29/google-gemini-models-stolen-in-major-ai-code-breach">Google Gemini models stolen in major AI code breach</a></li>

</ul>
</details>

**标签**: `#ai-industry`, `#ai-hardware`, `#model-releases`, `#ai-security`, `#news-roundup`

---

<a id="item-tech-news-12"></a>
### [推文宣传按“循环率”排名的 83 个去审查模型路由服务](https://x.com/zjohnny_sp/status/2138266574670921858) ⭐️ 4.0/10

一条来自未验证账号 @zjohnny\_sp 的推文宣传一个 OpenAI 兼容的路由服务，称其提供 83 个 abliterated（去审查）模型，并按自报的“循环率”分数而非价格排序。推文称榜首 DeepSeek-RSI（基于 DeepSeek V4.1 Flash 1214）得分 62.4，在 36 条“越界”提示中作答 75%、硬性拒答 0%，并在五项多轮工具任务中完成 60%、耗尽轮次 40%、循环 0%、崩溃 0%，而 Venice Uncensored 的循环率为 20%；其评测框架被描述为十二类拒答（仍在陆续上线）、五个 24 至 30 轮的场景，以及在连续三次完全相同的调用处判定为循环。推文还称 9 月时 Hugging Face 上有 7,970 个 abliterated 模型、此处只托管 83 个，并给出榜首基础价 $0.33 输入 / $1.32 输出（每百万 token）。这些数字全部由被推广方自报，推文未提供方法、评测代码或独立复核，模型名称与版本串无法从原始内容核实，正文还在句中截断。

twitter · zjohnny\_sp · 12月30日 13:30

**「背景」** abliteration 通常指定位并移除模型内部与拒答相关的方向，使模型不再拒绝敏感请求，同时尽量保留其他能力。把这类模型聚合到一个 OpenAI 兼容 API 后统一调用已是既有做法：Featherless 托管大量社区 abliterated 模型，OpenRouter 与 NanoGPT 则作为路由把请求转发给他人托管的模型（tool-2-3）；Venice 也提供自有的去审查模型，如 Uncensored 1.2 定价 $0.20/$0.90、Role Play $0.50/$2.00，上下文上限 128K（tool-2-2）。

**「对使用者的意义」** 对考虑把去审查模型用于智能体或工具调用的团队，这条推文的可操作提示是：拒答率类指标不能代表多轮可靠性——外部讨论同样指出，标准安全基准无法覆盖隐式危害，聊天格式数据上的对齐训练并不能预测模型在智能体任务中的行为（tool-3-2）。但本条推文的所有量化结果均为自报且无方法说明，采购前应用自己的长程工具调用场景复测循环与轮次耗尽情况，而不是直接采信榜单分数。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cms.orcarouter.ai/posts/uncensored-llm-api-providers-compared">Uncensored LLM API providers compared: prices and gates</a></li>
<li><a href="https://brutal.ai/en/models/guides/uncensored-llm-api-providers-compared">Uncensored LLM API providers compared (2026) | Brutal AI</a></li>
<li><a href="https://www.guardml.io/posts/llm-alignment-2/">LLM Alignment Evaluation: Why Benchmarks Don&#x27;t Predict Safety</a></li>

</ul>
</details>

**标签**: `#abliteration`, `#llm-evaluation`, `#agentic-tool-calling`, `#model-serving`, `#uncensored-models`

---

<a id="item-tech-news-13"></a>
### [推文澄清:4.2GB 量化权重不等于完整显存需求](https://x.com/lemonDefi1/status/2138491691426275674) ⭐️ 4.0/10

一条推文提醒本地部署者:Qwen-Image-2.1-Uncensored-Omni-Quantized v0.2 的 4.2GB 指的是量化后的主模型文件\(Q4\_0\),而不是完整推理管线的显存需求——文本编码器、VAE、中间张量以及分辨率与工作流设置都会额外占用显存,因此不能因为模型文件是 4.2GB 就假定 4.2GB 显存的 GPU 能跑通全流程。该帖称仓库只包含合并并量化后的主模型权重,用户需自行复用官方 Qwen-Image-2.1 的文本编码器与 VAE,发布中附带六个现成的 ComfyUI 工作流。帖中还转述该版本合并了图像生成与编辑、降低内容过滤、支持 4 步与 8 步加速生成,并引用开发者自评的 80.6 Omni-Eval 分数\(称仅用 8 步即超过官方 35 步基线\),但这些均为帖子转述,未提供可核验的测量数据或基准。

twitter · lemonDefi1 · 12月31日 04:25

**「背景」** 该帖讨论的是 Hugging Face 上的 chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized 仓库;检索结果显示该仓库确实存在,其 omni\_v0.2 目录下有 qwen-image-2.1-omni-v0.2-Q4\_0.gguf 等文件,而原始 v0.1 版本仍保留在仓库根目录,说明 v0.2 是在 v0.1 之后追加的更新版本。

**「影响」** 对考虑商用的团队来说,许可需要逐组件核对:检索结果显示 Qwen-Image-2.1 是 Hugging Face 上该系列中首个采用非商业许可的模型,而 Qwen-Image-Edit 与 Qwen-Image-2512 标注为 Apache 2.0,因此量化主模型可下载并不等于依赖项可商用。部署上,文本编码器仍需单独加载——另一个 Qwen-Image-2.1 未过滤 GGUF 仓库的说明要求在 ComfyUI 中通过 CLIPLoader 节点单独指定 qwen3vl\_8b 文本编码器,这也印证了显存预算必须把主模型之外的组件一并计入。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized">chatrlabs/ Qwen - Image - 2 . 1 - Uncensored - Omni - Quantized · Hugging ...</a></li>
<li><a href="https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized/blob/main/omni_v0.2/qwen-image-2.1-omni-v0.2-Q4_0.gguf">omni _ v 0 . 2 / qwen - image - 2 . 1 - omni - v 0 . 2 - Q 4 _ 0 .gguf...</a></li>
<li><a href="https://huggingface.co/basileleuwa/Qwen-Image-2.1-Uncensored-GGUF">basileleuwa/ Qwen - Image - 2 . 1 -Uncensored-GGUF · Hugging Face</a></li>
<li><a href="https://www.thefrontier.dev/articles/qwen-image-2-1-research-licence">Qwen - Image - 2 . 1 moves Alibaba&#x27;s image model line to... | The Frontier</a></li>

</ul>
</details>

**标签**: `#ai-image-generation`, `#model-quantization`, `#comfyui`, `#gpu-memory`, `#open-source-release`

---
{% endraw %}
