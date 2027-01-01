---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: "zh"
---

{% raw %}
> 从 232 条内容中筛选出 20 条重要资讯。

---

**科技新闻**
1. [上海开源 GWM-Elysium-v1：16.6GB LoRA 让视频边播边改](#item-tech-news-1) ⭐️ 7.0/10
2. [h3-ncnn-vulkan：Vulkan 移植让 MiniMax H3 在低显存显卡本地运行](#item-tech-news-2) ⭐️ 7.0/10
3. [UNVEIL：从权重反推伪装，识别被改过的开源模型](#item-tech-news-3) ⭐️ 7.0/10
4. [llama.cpp 分支为 Snapdragon X2 笔记本新增 Qwen4 低比特量化](#item-tech-news-4) ⭐️ 6.0/10
5. [推文汇总主力模型 API 输出单价，最高相差 6.7 倍](#item-tech-news-5) ⭐️ 5.0/10
6. [40 镜头 AI 像素 MV：四个角色与场景一致性修复](#item-tech-news-6) ⭐️ 5.0/10
7. [davinci-resolve-mcp：让 Claude Code、Codex 操作 DaVinci Resolve](#item-tech-news-7) ⭐️ 5.0/10
8. [Obscura 配 Claude Code/Codex 测本地页面的两个默认配置坑](#item-tech-news-8) ⭐️ 5.0/10
9. [bsf-olmo-3-1025-7b：带块稀疏特征器的 7B OLMo-3 模型](#item-tech-news-9) ⭐️ 4.0/10
10. [聚合账号推介 MLX-Reason-CT：可在 Apple Silicon 本地运行的 CT 视觉语言模型](#item-tech-news-10) ⭐️ 4.0/10
11. [推文解读：大模型参数量的“零头”来自硬件对齐与词表](#item-tech-news-11) ⭐️ 4.0/10
12. [Rattlesnake 中文视频：LLM 沙箱独立实现 Solana SIMD-0676 的实验](#item-tech-news-12) ⭐️ 4.0/10
13. [开发者称本地 Qwen 32B 把批处理月成本从 620 美元降到 40 元](#item-tech-news-13) ⭐️ 4.0/10
14. [Qwen-Image-3.5 发布：宣称百次编辑不失真，但仅 API 无权重](#item-tech-news-14) ⭐️ 4.0/10
15. [PewDiePie 的 Ajax 本地模型：Qwen 3.5 9B 微调，GAIA 分数系自报](#item-tech-news-15) ⭐️ 4.0/10
16. [推文称 CMU「潜空间编程」不改权重提升视频模型物理表现，来源待核实](#item-tech-news-16) ⭐️ 4.0/10
17. [离线 14B 模型执行企业规则：自报 5 场景零违规](#item-tech-news-17) ⭐️ 4.0/10
18. [Qwen Code v0.36.0 收紧只读命令审批与路径限制](#item-tech-news-18) ⭐️ 4.0/10
19. [MiniMax H3 Studio：把 MiniMax H3 与 ComfyUI 封装成桌面视频工作台](#item-tech-news-19) ⭐️ 4.0/10
20. [自测 4 模型本地基准：推理档位陷阱与消融方法](#item-tech-news-20) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上海开源 GWM-Elysium-v1：16.6GB LoRA 让视频边播边改](https://x.com/adeansjjjjjj/status/2138961030977835293) ⭐️ 7.0/10

上海人工智能实验室开源了 GWM-Elysium-v1，核心是一个 16.6GB 的 LoRA 适配器，挂载在 MiniMax-H3 的 144GB 底座上，以 17 帧为一个 chunk、按 24fps 同时输出画面与 32kHz 立体声，并支持接入摄像头做实时编辑——用户看着画面下指令，下一帧即生效。项目页放了 60 多条演示，装好包后可在 CPU 上用一条 timeline 命令预览每条指令在哪一帧生效；但按帖子说法，完整渲染需要单张 H200 起步，参考批次约 97GiB 显存。许可方面，代码为 Apache-2.0，权重则沿用 MiniMax H3 社区许可，欧盟、英国、韩国、美国不在授权范围内。需要说明的是，上述参数与演示均来自单条社交媒体帖子，目前没有论文、基准测试或第三方复现可供核对。

twitter · adeansjjjjjj · 1月1日 11:30

**「背景」** LoRA 是一种只训练少量附加权重、再挂载到大模型底座上的微调方式，因此 16.6GB 的适配器可以叠加在 144GB 的 MiniMax-H3 底座之上，而无需重新分发整个模型。项目页与 Hugging Face 仓库确认 GWM-Elysium-v1 已公开发布，官方将其描述为“智能体驱动的全流式世界模型”，在单一模型中统一七类生成、编辑、渲染与交互任务，输出实时 720p 视频并同步音频（tool-1-1、tool-1-2）；Hugging Face 页面的署名单位为 SII-OpenGWM Elysium Team（Shanghai Innovation Institute）（tool-1-2）。

**「影响」** 对准备实际部署的团队，许可是第一道硬门槛：MiniMax H3 社区许可（2026 年 8 月 2 日版）在“地域”定义中明确排除美国、欧盟、英国和韩国，这些地区的用户需先取得 MiniMax 的单独授权（tool-3-2、tool-3-3）。同时，开放权重并不等于可商用——商业权利由许可文件单独规定，可能限制地域、营收、托管或输出用途，落地前应逐条核对模型卡（tool-3-1）。硬件方面，按帖子给出的参数，完整渲染需要单张 H200 与约 97GiB 显存，个人开发者短期内只能使用 CPU 上的 timeline 预览功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://opengwm.github.io/GWM-Elysium-v1/">GWM - Elysium - v 1 : Towards Agent-Driven World Models for...</a></li>
<li><a href="https://huggingface.co/OpenGWM/GWM-Elysium-v1">OpenGWM/ GWM - Elysium - v 1 · Hugging Face</a></li>
<li><a href="https://skewpeople.com/blog/open-weights-closed-licence-model-cards/">Open weights , closed licence : read the model card first — Skew Studios</a></li>
<li><a href="https://aibestat.com/articles/minimax-h3-local/">MiniMax H 3 (Local Video Generation) — aibestat.com</a></li>
<li><a href="https://sloptvnews.com/minimax-h3-open-weights-license-explained/">MiniMax H 3 &#x27;s free license excludes the US , EU , UK and South Korea</a></li>

</ul>
</details>

**标签**: `#world models`, `#real-time video generation`, `#open-source AI`, `#LoRA fine-tuning`, `#model licensing`

---

<a id="item-tech-news-2"></a>
### [h3-ncnn-vulkan：Vulkan 移植让 MiniMax H3 在低显存显卡本地运行](https://x.com/xiaolong_aigc/status/2138960213159846090) ⭐️ 7.0/10

ncnn 开发者 nihui 公开了 h3-ncnn-vulkan，把 MiniMax H3 移植到基于 Vulkan 的 ncnn 运行时，保持 BF16 原始精度不做量化，靠从硬盘顺序读取权重把显存需求压到消费级显卡可承受的范围。按推文列出的官方估算，约 5 秒（124 帧）视频在 640×352 下约需 1.75GiB 显存、832×480 约 2.88GiB、1280×736 约 4.50GiB、1920×1088 约 9.13GiB；约 10 秒（243 帧）则分别升至 2.88GiB、3.88GiB、8.13GiB 和 17.00GiB，且这些数字不含系统与驱动占用。该移植不需要 CUDA、Python、PyTorch 或 FFmpeg，支持 Windows/Linux/macOS 与 NVIDIA、AMD、Intel 的 Vulkan 显卡，并支持 LoRA、首尾帧指定以及图片/视频/音频参考输入。推文引用的 12 月 22 日版基准（832×480、124 帧、单步耗时、内存上限 14GiB、显存约 12GB 与 16GB 环境）显示，RTX 3060 上为 40.40 秒、RX 9060 XT 上为 16.52 秒，均快于同环境的 ComfyUI、DiffSynth-Studio 与 stable-diffusion.cpp——这些是推文转述的官方数据，尚未经独立复现。

twitter · xiaolong\_aigc · 1月1日 11:27

**「背景」** MiniMax H3 是 MiniMax 于 2026 年 7 月 31 日发布的开放权重全模态生成模型，可在一次生成中输出带原生立体声音频的视频，官方称最高支持 2K 分辨率与 15 秒时长（tool-3-1）。此前社区主要通过 ComfyUI 等 Python 工作流运行它（tool-3-3）；nihui 的 h3-ncnn-vulkan 仓库与 Hugging Face 上的 h3-ncnn 转换权重提供了 ncnn/Vulkan 这条路线，其权重目录包含文生视频、首尾帧条件与多模态参考条件（含立体声音频）所需的运行时文件（tool-2-2、tool-2-3）。

**「对使用者的影响」** 对本地部署者而言，这意味着没有 CUDA 的 AMD/Intel 显卡、以及显存有限的消费级显卡也能跑 H3，代价是时间：推文本身指出显存预算越小、从硬盘搬运数据的负担越重，低配环境达不到上述速度。规划硬件时需注意，推文给出的显存数字是估算值且不含系统与驱动占用，基准数字是单步耗时而非整段视频的完成时间，而模型权重本身据推文约 128GB，需要相应的磁盘空间与顺序读取带宽。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/nihui-szyl/h3-ncnn">nihui -szyl/ h 3 - ncnn · Hugging Face</a></li>
<li><a href="https://github.com/nihui/h3-ncnn-vulkan/releases">Releases · nihui/h3-ncnn-vulkan · GitHub</a></li>
<li><a href="https://www.minimax.io/blog/minimax-h3">MiniMax H3: An Open Model Breaking the Boundaries Between ...</a></li>
<li><a href="https://docs.comfy.org/tutorials/video/minimax/minimax-h3">MiniMax H3 in ComfyUI: Open-Weights Video Generation</a></li>

</ul>
</details>

**标签**: `#local-inference`, `#video-generation`, `#ncnn-vulkan`, `#model-optimization`, `#open-source-tooling`

---

<a id="item-tech-news-3"></a>
### [UNVEIL：从权重反推伪装，识别被改过的开源模型](https://x.com/shi3z/status/2138866411866890488) ⭐️ 7.0/10

日本技术账号 shi3z 用一条长帖介绍了 UNVEIL——一种在权重空间里检测开源模型 checkpoint 是否被编辑过的方法。其做法是先把可疑 checkpoint 与原始模型「对齐」：MLP 单元重排、符号翻转、缩放以及残差流旋转都可以在完全不改变输出的前提下施加，因此只看原始权重差分的传统审计会被轻易骗过；坐标对齐后，UNVEIL 检查原始模型写入、而候选模型不再写入的内容是否集中在少数几个方向上——abliteration 用投影抽掉少数方向所以会集中，普通微调则是广泛而微弱的变化。按帖中给出的数字，在 9B 及以下的公开 checkpoint（25 个 abliterated、60 个良性）上，209 个伪装／修复／诱饵组合案例检出率 97%、良性零误报，全部攻击共用单一阈值时仍有 96%；在 84 个重新参数化案例中检出 81 个，而已知最强的既有审计工具 Cleave-Audit 只找到 32 个。需要注意的是，这是一条二手的社交媒体总结而非论文本身，上述数字无法从所给内容中独立核实。

twitter · shi3z · 1月1日 05:14

**「背景」** abliteration 指通过直接编辑权重移除模型拒答行为的做法，这类「去审查」模型通常以完整精度 checkpoint 的形式发布在 Hugging Face 等平台上（tool-2-1、tool-2-3）。由于权重差分审计是最直接的核查手段，此前已有研究尝试自动识别被剥离拒答机制的开源权重模型——检索到的资料称 2026 年 7 月有一项研究提出了无需设定阈值的审计方法、AUROC 为 0.95，并指出了这类审计可被欺骗的具体位置（tool-2-2）。UNVEIL 针对的正是这类审计在输出保持型变换下的失效问题。

**「影响」** 对下载开源模型的人来说，这套方法的边界很明确：必须先拿到原始模型才能做对齐，只编辑了被打分那 5 层之外的模型会得到零分，而把拒答摊薄到许多方向上的改动（如 mlabonne/Qwen3-8B-abliterated）会落在阈值边缘被漏掉——7~9B 上的 6 个漏检全部来自这一个模型。因此 UNVEIL 给出零分并不等于模型干净：帖中称它检测的是投影编辑留下的痕迹，与拒答消失程度的相关性只有 0.21。作者还估算 7~8B 模型只需读取候选与原始两份权重、无需生成，在 RTX 3090/4090 级别配置上似乎可行，但论文未报告运行时间，且 MLP 层匹配在 14,336 个单元下是三次方成本，实际开销仍需实测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ablivra.com/blog/what-is-an-abliterated-model">What Is an Abliterated AI Model ? | Ablivra</a></li>
<li><a href="https://www.llm-hacking.com/hacks/abliteration-checkpoint-audit.md/">Detecting abliterated checkpoints ... — LLM-Hacking</a></li>
<li><a href="https://privatellm.app/blog/heretic-vs-abliterated-uncensored-llm-comparison">Heretic vs Abliterated : Compare Uncensored LLM Methods</a></li>

</ul>
</details>

**标签**: `#ai-safety`, `#model-provenance`, `#abliteration`, `#llm-weights`, `#open-source-ai`

---

<a id="item-tech-news-4"></a>
### [llama.cpp 分支为 Snapdragon X2 笔记本新增 Qwen4 低比特量化](https://x.com/ProfMatsuoka/status/2138962299612451139) ⭐️ 6.0/10

开发者 ProfMatsuoka 发布了一个面向 Windows 版 Snapdragon X2 笔记本、独立于上游 llama.cpp 的分支，新增 3 比特（IQ3\_XXS）与 2 比特（IQ2\_S）的 Qwen4 量化文件，分别面向 32 GB 与 24 GB 内存机器，并修复了仅用 CPU 运行时的崩溃。按其自报数据，在 48 GB 的 Zenbook A16 上 Qwen4-35B-A3B 读取 343 tok/s、写入 43 tok/s；624 项任务中 48/32/24 GB 配置分别解出 553/558/549 项，Python、日语常识、阅读、数学与长文档几项的总分差异不显著，但在关闭思考、需要从长文档中综合多条事实时，4 比特为 28/36、3 比特 22/36、2 比特 23/36（3 比特在低思考设置下为 34/36）。需要注意，作者没有 32 GB 或 24 GB 机器，相关速度是在 48 GB 机器上预留内存模拟得出，对更慢芯片给出的 13–29 tok/s（32 GB）与 12–21 tok/s（24 GB）写入速度只是推算而非实测；16 GB 内存仍无法运行这些文件。

twitter · ProfMatsuoka · 1月1日 11:35

**「背景」** 量化通过降低模型权重的存储精度来压缩内存占用，代价通常是精度或速度损失，因此 35B 级模型能否在 24–32 GB 的笔记本上运行，取决于量化文件与推理框架的配合。本次一并支持的 Agnes 3.1 Flash 是 Agnes AI 发布在 Hugging Face 上的 42B 模型（tool-2-1）；作者称它把同一个 4 层结构重复三次执行，该分支只在内存中保留一份副本，因此需要 22.0 GiB 而非 25.7 GiB。

**「对用户的影响」** 对 Snapdragon X2 Windows 笔记本用户来说，这意味着 32 GB 甚至 24 GB 内存的机器也可能本地运行 Qwen4-35B，但全部数据来自一台机器、低内存配置还是模拟结果，实际速度需要自行验证——作者提供了约 4 分钟的 oryon-check.ps1 脚本，请其他 X2 机器用户回报芯片、内存与速度。作者也明确说明这是独立分支、不属于上游 llama.cpp，因此不能按上游项目的支持范围来对待；而 Unsloth 的文档显示 Qwen4-35B-A3B 已可在 llama.cpp 中运行（tool-3-1），该分支的增量主要在于 Snapdragon X2 的调优与更低比特的文件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/Agnes-AI/Agnes-3.1-Flash">Agnes - AI / Agnes - 3 . 1 - Flash · Hugging Face</a></li>
<li><a href="https://unsloth.ai/docs/models/qwen4">Qwen4 35B-A3B: How to Run Locally | Unsloth Documentation</a></li>

</ul>
</details>

**标签**: `#local-llm-inference`, `#llama.cpp`, `#model-quantization`, `#arm-windows`, `#open-source-tools`

---

<a id="item-tech-news-5"></a>
### [推文汇总主力模型 API 输出单价，最高相差 6.7 倍](https://x.com/ai_hacks_akira/status/2138962685106737549) ⭐️ 5.0/10

日本账号 @ai\_hacks\_akira 发帖汇总多家前沿模型的 API 标准单价（每百万 token）与 Artificial Analysis 综合分：GPT-6.3 Astra 输入 8 美元／输出 40 美元（超过 272K 后为 16／60 美元）、缓存 0.40 美元、综合 61；Claude Opus 5.6 输入 4 美元／输出 20 美元、缓存 0.20 美元、综合 65；处于限定测试的 Grok 5 输入 2 美元／输出 6 美元（半价期间 1／3 美元）、缓存 0.20 美元、综合 60。按输出单价计算，最贵与最便宜相差约 6.7 倍，而三家的综合分集中在 60–65 的窄区间内。帖中还引用 MirrorCode 无源码重构成绩（Claude Fable 5.2 98.9%、GPT-Ada 91.1%、DeepSeek V4.1 Flash 64.4%、Gemini 4 Neon 61.1%，相差 37.8 个百分点），并建议不要只用单一主力模型，而应把长周期重构任务交给高能力模型、把大量输出与研究辅助交给低单价模型。需要强调的是，这是一条未附原始来源的社交媒体二次汇总，帖中数字无法从内容本身核实。

twitter · ai\_hacks\_akira · 1月1日 11:36

**「背景」** 帖中对比的两款旗舰都是 2026 年 12 月发布的新模型：Claude Opus 5.6 于 12 月 21 日发布，GPT-6.3 Astra 于 12 月 11 日发布。第三方对比页面显示，Astra 在单次 40 万 token 的请求上按每百万输入 16 美元、输出 60 美元计价，而 Opus 5.6 在整个上下文窗口内维持 4 美元／20 美元，与推文提到的长上下文加价相符；这些站点的基准分同样取自 Artificial Analysis。

**「影响」** 帖中引用的 MirrorCode 确为 Epoch AI 与 METR 的公开基准，要求编码智能体在未看到源码的情况下重新实现整个程序，并通过包含留出用例的端到端测试验证输出。第三方榜单显示，截至 2026 年 12 月 18 日 Claude Fable 5.2 以 98.9% 位居第一（45 个模型参评），与推文数字一致；但检索到的榜单中第二名是 Claude Sonnet 5.5（97.8%），与推文列出的 GPT-Ada 91.1% 并不吻合，较低名次的数字未能核实。因此，在按输出单价做模型分流之前，长周期编码任务的能力差距应直接查榜单确认，而非依赖单一帖子的排名。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/compare/anthropic/claude-opus-5.6/openai/gpt-6.3-astra">Claude Opus 5.6 vs GPT-6.3 Astra: Benchmarks &amp; Pricing ...</a></li>
<li><a href="https://zengliangyi.com/en/blog/opus-5-6-vs-gpt-6-3-astra/">Opus 5.6 vs GPT-6.3 Astra: Benchmarks, Pricing &amp; Codex</a></li>
<li><a href="https://www.datastudios.org/post/claude-opus-5-6-vs-gpt-6-3-astra-comparison">Claude Opus 5.6 vs GPT-6.3 Astra: Prices, Cost per Task and ...</a></li>
<li><a href="https://llmrun.dev/benchmark/mirrorcode">MirrorCode Leaderboard — LLM Scores | llmrun</a></li>
<li><a href="https://benchlm.ai/benchmarks/mirrorcode">MirrorCode Leaderboard &amp; Scores — December 2026 | BenchLM.ai</a></li>
<li><a href="https://benchgecko.ai/benchmark/mirrorcode">Mirrorcode Leaderboard · #1 Claude Fable 5.2 98.9% | BenchGecko</a></li>

</ul>
</details>

**标签**: `#llm-pricing`, `#model-benchmarking`, `#model-routing`, `#ai-inference-costs`, `#llm-comparison`

---

<a id="item-tech-news-6"></a>
### [40 镜头 AI 像素 MV：四个角色与场景一致性修复](https://x.com/hzt889/status/2138957156028498322) ⭐️ 5.0/10

推文 @hzt889 转述了 @kayshen\_xu 公开的翻车记录：用 GPT Image 出定妆图、本地 MiniMax H3 生成镜头，把 40 个镜头拼成 3 分 46 秒的像素风 MV 时，角色换脸和空镜“凭空长人”才是主要难题。给出的四个做法包括：先定双人定妆照再出正/侧/背三视图，每个新镜头的首帧都回锚定妆照，只改局部（如眼镜腿）时明确写出保留项；把空镜首帧换成贴水面微距、把岸边缩进角落，直接删掉让模型脑补人物的空间，而不是反复抽卡；把 2:15 处疑似掉帧判定为两镜重复走同一段台阶造成的“回弹”（查 PTS 24fps 完全正常），剪掉重复段后用 7 帧短补帧衔接并放大核查体素边缘；以及用 ffprobe 验收源片，因为 ComfyUI 的连线容易覆盖手填宽高——作者直出 1920×1088（帧长按 17k+5 取值，如 124 帧以留剪点），最后用 FFmpeg 上下各裁 4px 得到真 1080p。这些均为作者自述的实操经验，该推文本身是二手摘要，未附独立验证。

twitter · hzt889 · 1月1日 11:15

**「背景」** MiniMax H3 是开放权重的全模态视频模型，原生支持立体声音频与 2K 输出，ComfyUI 已提供原生支持，并可在 3060 级别的显卡上本地运行。这正是个人用“本地 MiniMax H3 + 图像模型”搭长片流水线的前提。

**「影响」** 原始教程已公开发布：作者称这支为朋友婚礼制作的 MV 首版用了 40 段 H3 素材，最终交付 3 分 46 秒、1920×1080、24 fps，并附上了 40 个镜头的做法、角色三视图、H3 实测参数与翻车修复对照，因此想复现的人可直接取用参数而不必依赖这条二手推文。另需注意，三视图参考表在其他 AI 角色一致性指南中也是常见做法，本文的价值更多在于长片拼接阶段的排错细节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.comfy.org/p/minimax-h3-day-0-support-in-comfyui">MiniMax H 3 Day-0 Support in ComfyUI : Open Weights, Native Audio...</a></li>
<li><a href="https://x.com/kayshen_xu/status/2119621143292506484">xkayshen（K 神） on X: &quot;GPT+Minimax H3 从 0-1 跑通一部像素婚礼 MV...</a></li>
<li><a href="https://soulnexus.top/blog/consistent-ai-characters-three-view-sheet">AI Character Consistency: How to Make a Three-View Reference ...</a></li>
<li><a href="https://golden-prompts.com/guides/consistent-ai-characters">How to Keep an AI Character Consistent Across Shots</a></li>

</ul>
</details>

**标签**: `#ai-video-generation`, `#generative-ai`, `#character-consistency`, `#comfyui`, `#video-post-production`

---

<a id="item-tech-news-7"></a>
### [davinci-resolve-mcp：让 Claude Code、Codex 操作 DaVinci Resolve](https://x.com/yutakobayan/status/2138964550565204359) ⭐️ 5.0/10

开发者 @yutakobayan 发推推荐开源项目 davinci-resolve-mcp，称它是一个 MCP 服务器，可让 Claude Code、Codex 等 AI 编码助手直接操作 DaVinci Resolve，处理导出设置、打标记这类每次都要手动重复的工作；推文给出的安装方式是一行 npx 命令，采用 MIT 许可，并标注约 5.1k 星。推文同时提醒：外部控制以付费的 DaVinci Resolve Studio 为前提，并建议在把项目交给 AI 之前先复制一份副本。这条推文本身没有提供功能清单、实测结果或对星数的核实，属于工具推荐，而非产品发布或独立验证的结论。

twitter · yutakobayan · 1月1日 11:44

**「背景」** MCP（Model Context Protocol）服务器的作用是把已有软件包装成 AI 助手可调用的工具，这类封装在编辑器、终端等开发工具上已很常见。据 GitHub 仓库页面，davinci-resolve-mcp 的安装程序会创建虚拟环境、检测 Resolve 的安装路径，并可配置 Claude Desktop、Claude Code、Cursor、VS Code、Windsurf、Zed、Codex CLI 等客户端（tool-1-1）。值得注意的是，Blackmagic 自 DaVinci Resolve Studio 21.1 起已随 Studio 提供官方 MCP 集成，而第三方指南在 2026 年 12 月记录该社区仓库约 4,675 星、并称 Studio 为一次性付费 295 美元，与推文所称的 5.1k 星略有差异（tool-1-2、tool-1-3）。

**「影响」** 最直接的门槛是版本与运行条件：DaVinci Resolve 是 Blackmagic Design 面向 macOS、Windows、iPadOS 和 Linux 的专有软件（tool-3-1），而 Python 与外部连接需要 Studio 版，免费版 21.1 只保留存在诸多限制的 Lua（tool-3-2）；同时 Resolve 必须处于运行状态脚本才能被调用，从外部目录执行脚本还需要让脚本知道 API 的位置（tool-3-3）。因此想让 AI 代理接管剪辑流程的用户，要么已有 Studio 授权，要么只能在其免费版可支持的操作范围内工作，并需按推文建议先备份项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/samuelgursky/davinci-resolve-mcp">GitHub - samuelgursky/ davinci - resolve - mcp : MCP server integration...</a></li>
<li><a href="https://enjoy.dev/blog/davinci-resolve-mcp/">How to set up an AI assistant and MCP server in DaVinci Resolve in...</a></li>
<li><a href="https://getkeyframes.com/blogs/guides/davinci-resolve-mcp">DaVinci Resolve MCP setup: Claude on Free and Studio (2026)</a></li>
<li><a href="https://en.wikipedia.org/wiki/DaVinci_Resolve">DaVinci Resolve - Wikipedia</a></li>
<li><a href="https://davinciresolveclub.com/davinci-resolve-scripting-api/">DaVinci Resolve Scripting API: Setup, Python, Lua, Free 21.1</a></li>
<li><a href="https://wiki.dvresolve.com/developer-docs/scripting-api">Scripting API | DaVinci Resolve Wiki</a></li>

</ul>
</details>

**标签**: `#mcp`, `#ai-coding-agents`, `#video-editing`, `#developer-tools`, `#open-source`

---

<a id="item-tech-news-8"></a>
### [Obscura 配 Claude Code/Codex 测本地页面的两个默认配置坑](https://x.com/ikookwang/status/2138964530336088232) ⭐️ 5.0/10

开发者 @ikookwang 在读完 Obscura 仓库说明后提醒：把这款无头浏览器接到 Claude Code 或 Codex 上测试本地页面时，有两个默认配置容易踩坑——默认开启的 SSRF 防护会屏蔽 localhost 与局域网地址，需要显式加上 \`--allow-private-network\`；默认二进制不带 stealth 与 WebGL，跑重型 SPA 或 Vite 热更新时还可能撞上脚本执行时间预算。他给出的落地建议是分层使用：批量抓取、正文转 Markdown 交给 Obscura 以节省资源，遇到强风控或复杂登录态再回退到 Chromium。该帖属于个人实践笔记，未附基准测试、代码或验证过程，其中关于默认行为的描述无法从帖子内容本身核实。

twitter · ikookwang · 1月1日 11:44

**「背景」** Obscura 是一个用 Rust 编写、面向网页抓取与 AI agent 自动化的无头浏览器引擎，通过 V8 执行 JavaScript，并暴露 Chrome DevTools Protocol 端点以兼容 Puppeteer 与 Playwright（tool-1-1）。它对页面的脚本执行阶段设有上限，默认预算为 30 秒，以避免单个卡死或超慢的页面拖住 worker，提前跑完的页面会立即返回（tool-1-2）——这对应了帖中提到的“脚本执行时间预算”。

**「影响」** 对把浏览器自动化接入 AI 编码 agent 的开发者来说，这是一个具体的兼容性动作项：测试 localhost 或局域网上的开发服务器时必须显式传入 \`--allow-private-network\`，否则默认 SSRF 防护会拦下请求。同时要注意构建差异——有第三方介绍称 Obscura 内置 stealth、跟踪拦截与 SSRF 防护（tool-3-3），因此帖中“默认二进制不带 stealth”的说法可能只适用于特定构建，选型前应核对自己实际使用的版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/h4ckf0r0day/obscura">GitHub - h4ckf0r0day/obscura: The headless browser for AI ...</a></li>
<li><a href="https://github.com/gastonmorixe/obscura">GitHub - gastonmorixe/obscura: The headless browser for AI ...</a></li>
<li><a href="https://pyshine.com/Obscura-Headless-Browser-for-AI-Agents/">Obscura : Rust Headless Browser &amp; Browser Harness for AI Agents</a></li>

</ul>
</details>

**标签**: `#browser-automation`, `#ai-coding-agents`, `#developer-tools`, `#web-scraping`, `#open-source`

---

<a id="item-tech-news-9"></a>
### [bsf-olmo-3-1025-7b：带块稀疏特征器的 7B OLMo-3 模型](https://x.com/HuggingModels/status/2138945079779922395) ⭐️ 4.0/10

Hugging Face 官方账号 Hugging Models 发帖宣布 bsf-olmo-3-1025-7b：一个 7B 参数的 OLMo-3 模型，附带块稀疏特征器（block-sparse featurizer，BSF），据称这是一种把模型激活分解为人类可读特征的稀疏自编码器。帖子本身没有给出训练方法、基准结果或特征质量证据，只提到该模型已有约 8,800–9,000 次下载，且同一帖中两处给出的数字并不一致（8,811 与 8,979）。

twitter · HuggingModels · 1月1日 10:27

**「背景」** OLMo 3 是 Allen Institute for AI 的开放语言模型系列，包含 7B 与 32B 的 Base、Instruct、Think 变体，在 Dolma 3 数据集上训练（tool-1-3）。该模型的 Hugging Face 仓库显示，其 JumpReLU 块稀疏特征器是在 allenai/Olmo-3-1025-7B 的残差流上训练的，而加载需要支持块稀疏特征器的 SAELens，目前依赖尚未发布的开放拉取请求 decoderesearch/SAELens \#844（tool-1-1）。

**「对使用者的影响」** 对做机制可解释性研究的人来说，这类特征器输出的特征标签需要谨慎对待：2026 年 8 月 27 日的一篇 arXiv 分析发现，块稀疏特征器仍在一定程度上存在经典稀疏自编码器的失效模式，例如特征分裂与组合（tool-3-3）。该分析在评估可解释性时，是把数据集中的每个特征与相关性最高的单个块进行匹配（tool-3-2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/chanind-goodfire/bsf-olmo-3-1025-7b">chanind-goodfire/bsf-olmo-3-1025-7b · Hugging Face</a></li>
<li><a href="https://huggingface.co/allenai/Olmo-3-1025-7B">allenai/Olmo-3-1025-7B · Hugging Face</a></li>
<li><a href="https://arxiv.org/html/2608.27515">A Deeper Analysis of Block-Sparse Featurizers - arXiv.org</a></li>
<li><a href="https://arxiv.org/abs/2608.27515">[2608.27515] A Deeper Analysis of Block-Sparse Featurizers</a></li>

</ul>
</details>

**标签**: `#interpretability`, `#sparse-autoencoders`, `#open-source-llms`, `#model-release`, `#mechanistic-interpretability`

---

<a id="item-tech-news-10"></a>
### [聚合账号推介 MLX-Reason-CT：可在 Apple Silicon 本地运行的 CT 视觉语言模型](https://x.com/HuggingModels/status/2138680839638859989) ⭐️ 4.0/10

模型聚合账号 @HuggingModels 发文推介 MLX-Reason-CT，称这是一个面向医学影像的原生 MLX 视觉语言模型：输入 CT 扫描与文本提示，即可在 Apple Silicon 上完成推理，主打本地运行与隐私保护，并称其“已可用于 3D 医学 AI”。该帖只有一句宣传性描述并附带一个链接，没有给出基准测试、模型架构、训练数据或任何评估结果，因此“可用于 3D 医学 AI”属于发布方主张，而非已验证或独立测量的结论。

twitter · HuggingModels · 12月31日 16:57

**「背景」** 据 MedMLX 的 GitHub 仓库，MLX-Reason-CT 是 NVIDIA NV-Reason-CT 面向 Apple Silicon 的原生 MLX 移植版本，目标是在 Mac 上本地运行 3D CT 推理与报告生成（tool-1-3）。它以 PyPI 包 mlx-reason-ct 分发，可通过 \`from mlx\_reason\_ct import load\_model\` 加载（tool-1-2）；MedMLX 的文档说明其在设备端用 MLX 运行，并把结果写入 report/report.txt、report/model\_response.json 与 report/run.json，还可通过 anatomy\_region=abdomen 指定腹部 CT（tool-1-1）。

**「对使用者的意义」** 对想在 Mac 上试用该模型的开发者来说，关键限制在于这条公告没有提供任何评估证据：医学 AI 的临床验证指的是确认系统在真实临床病例上准确、安全，而不只是在训练所用的整理数据集上表现良好（tool-3-3）。因此在其模型卡或论文给出此类证据之前，本地生成的 CT 报告只能视为未经临床验证的输出。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://medmlx.org/models/mlx-reason-ct/">MLX - Reason - CT on Apple Silicon — MedMLX</a></li>
<li><a href="https://pypi.org/project/mlx-reason-ct/">mlx - reason - ct · PyPI</a></li>
<li><a href="https://github.com/MedMLX/MLX-Reason-CT">GitHub - MedMLX/MLX-Reason-CT: Native MLX port of NVIDIA NV ...</a></li>
<li><a href="https://nexusexpertresearch.co/blog/radiologists-in-ai-validation/">Radiologists in AI Validation : What the Work Involves</a></li>

</ul>
</details>

**标签**: `#medical-imaging`, `#vision-language-models`, `#apple-silicon`, `#local-inference`, `#model-releases`

---

<a id="item-tech-news-11"></a>
### [推文解读：大模型参数量的“零头”来自硬件对齐与词表](https://x.com/Rakel076/status/2138964442905780237) ⭐️ 4.0/10

一条中文推文提出解释：大模型参数量之所以常落在 7B、8B、32B、70B、671B 这类带“零头”的数字上，是因为隐藏层维度和注意力头数通常要取 128 或 256 的倍数、层数也要选便于多卡切分的数值，这些对齐硬件的维度相乘之后再叠加词表参数，总数就自然出现零头。推文以 DeepSeek 的 671B 模型为例，称其为 61 层、隐藏维 7168 的 MoE 结构，上百个专家模块合计 671B，推理时每个词元只唤醒其中约 37B。这是社交媒体上的科普性说法，推文本身未给出计算过程或引用来源，也未展开嵌入层填充、并行切分约束等更细的限制。

twitter · Rakel076 · 1月1日 11:43

**「背景：671B 与 37B 的出处」** 推文举例的模型对应 DeepSeek-V3，其技术报告写明这是一个总参数 671B、每个词元激活 37B 的混合专家（MoE）语言模型（tool-1-2）；Ollama 的模型库条目也沿用同一组数字（tool-1-1）。理解“总参数”与“每词元激活参数”的区别，是看懂这条推文举例的前提。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ollama.com/library/deepseek-v3">deepseek - v 3</a></li>
<li><a href="https://arxiv.org/abs/2412.19437">[2412.19437] DeepSeek - V 3 Technical Report</a></li>

</ul>
</details>

**标签**: `#llm-architecture`, `#gpu-hardware`, `#mixture-of-experts`, `#deepseek`, `#explainer`

---

<a id="item-tech-news-12"></a>
### [Rattlesnake 中文视频：LLM 沙箱独立实现 Solana SIMD-0676 的实验](https://x.com/RattleSnake_sol/status/2138963382728319096) ⭐️ 4.0/10

Solana 项目账号 RattleSnake\_sol 发布了一条本地化公告：为已有的实验视频配上普通话旁白与中文字幕，面向中文社区，并附上其开源的源代码、测试数据与研究结果链接。帖子复述了实验内容——在跨年夜，让两个 Claude 与一个 DeepSeek 在彼此隔离、无法联网的沙箱中，仅依据官方提案和项目方自己的引擎代码（未提供提案作者的原型代码）分别实现 Solana SIMD-0676 升级；项目方称 DeepSeek 用 24 分钟完成第一版，两个 Claude 在完全独立的情况下都提出了同一个疑问：验证者佣金到账的同时收款账户恰好在同一区块被关闭，这笔钱是否还在。按项目方自述，三套实现在 183 个自建测试网络上逐块比对：53 个常规场景的 535 个区块从第一版起结果完全一致，130 个边界场景在修复后有 120 个完全一致，最终三套实现分别通过了全部 259 份执行记录的检查；但其中一次三套实现生成了完全相同的区块，DeepSeek 版本仍藏有一个内存错误，只有项目方用 Lean 编写、经数学证明的检查器发现。项目方明确表示这仍是尚未经外部独立复核的实验，并邀请中文社区的开发者复现、挑战其结论；帖子末尾另附有一个 Solana 代币地址。

twitter · RattleSnake\_sol · 1月1日 11:39

**「背景」** SIMD-0676 是 Solana 改进提案（SIMD）中的一份核心标准文档，标题为 On-Chain Epoch Stakes，作者为 sam0x17，公开状态仍为 Review（tool-2-1）。SIMD 文档描述的是对 Solana 协议的提议或已接受的变更（tool-2-3），提案文本本身并不等同于实现，这正是该实验试图检验的"同一份提案可能对应多种实现"的前提。

**「影响」** 对中文开发者与 Solana 生态研究者而言，这次实验能否成立取决于是否可复现：项目方称源代码、测试数据与研究结果已开源并公开邀请质疑，但在外部独立复核完成之前，183 个测试网络、259 份执行记录以及"规范存在歧义"等结论只能视为项目方自述，不宜作为 Solana 升级决策或规范修订的依据。该团队本身从事形式化验证工作——Rattlesnake 是一个用 Rattle 编写、声称与形式化 sBPF 规范等价证明的 Solana sBPF 解释器，并与 Agave 4.3.2 做过对比测试、报告 0 差异（tool-3-1），作者为 Bastian Milan（tool-3-3）——这为"用 Lean 检查器发现内存错误"的说法提供了背景，但并不构成对该实验结论的验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://app.vx.tools/simd/676">Solana SIMD - 0676 : On-Chain Epoch Stakes: status and activation</a></li>
<li><a href="https://simd.live/">SIMD — Solana Improvement Documents</a></li>
<li><a href="https://rattlesnake.codes/">rattlesnake : a proved Solana sBPF interpreter</a></li>
<li><a href="https://devrels.xyz/articles/rattlesnake-proved-solana-sbpf-interpreter">Rattlesnake : a Solana sBPF interpreter written in Rattle ... | devrels.xyz</a></li>

</ul>
</details>

**标签**: `#solana`, `#formal-verification`, `#llm-agents`, `#differential-testing`, `#promotional-content`

---

<a id="item-tech-news-13"></a>
### [开发者称本地 Qwen 32B 把批处理月成本从 620 美元降到 40 元](https://x.com/XiaotiaoWang/status/2138964498136310240) ⭐️ 4.0/10

一位开发者称，其后台一条每天批处理 2 万条长网页提取与标签归类的定时管道，原先调用云端中档模型每月固定支出 620 美元；2027 年初他花 2.2 万元买入一台二手 M2 Max、64GB 统一内存的 Mac Studio，在本地以 4bit 量化运行 Qwen 32B 并发改跑该任务。按他的自述，跑满一个月核对后准确率与云端持平，月成本降到不足 40 元电费，约五个月收回整机成本。该帖没有给出吞吐、延迟或评测方法，"准确率持平"是作者自述而非可复现的测量结果，属于个案经验而非经过验证的结论。

twitter · XiaotiaoWang · 1月1日 11:44

**「背景」** 把 32B 级模型搬到本地跑，前提是统一内存装得下量化后的权重。已有面向 Apple M2 Max 64GB 的部署教程给出以 MLX 4bit 运行 Qwen3-32B 的配置：约需 19GB 空闲磁盘（GGUF Q4\_K\_M 路径约 20GB），系统要求 macOS Sonoma 14 或 Sequoia 15 及以上、Python 3.10 以上。

**「影响」** 对考虑同样替换的团队，帖中"五个月回本"完全取决于机器成交价：第三方二手估价把 M2 Max 64GB Mac Studio 的合理价定在约 2,000 美元（区间 1,700–2,350 美元，截至 2026-07-26），而苹果官方翻新渠道的 M2 Max Mac Studio（12 核 CPU、30 核 GPU）标价 20,999 元，因此回本周期需按实际买入价重算。加上原帖未提供吞吐与延迟数据，要判断本地方案能否承接每天 2 万条的批量负载，仍需自行压测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://smeltcore.com/recipes/qwen3-32b-m2-max/">Qwen 3- 32 B on Apple M 2 Max : 32 B local chat with MLX 4 - bit in 64 GB ...</a></li>
<li><a href="https://siliconcomps.com/mac/mac-studio-m2-max-64gb/">Mac Studio M2 Max (64GB) price: used market value</a></li>
<li><a href="https://www.apple.com.cn/shop/product/g17z5ch/a">翻新 Mac Studio Apple M2 Max 芯片 (配备 12 核中央处理器和 30 核图...</a></li>

</ul>
</details>

**标签**: `#local-llm-inference`, `#cost-optimization`, `#mlops`, `#model-quantization`, `#apple-silicon-hardware`

---

<a id="item-tech-news-14"></a>
### [Qwen-Image-3.5 发布：宣称百次编辑不失真，但仅 API 无权重](https://x.com/mavic_ai/status/2138962461940433161) ⭐️ 4.0/10

阿里巴巴发布了面向长编辑链路的图像模型 Qwen-Image-3.5。据推文转述的官方说法，该模型可在 100 次以上的连续编辑中保持像素级细节，最多接受 10 张参考图，并能输出透明背景。推文同时强调，该模型目前仅通过 API 提供，没有开放权重，也尚无独立基准测试——这些都是厂商宣称，未经第三方验证。

twitter · mavic\_ai · 1月1日 11:36

**「背景」** Qwen-Image 是阿里巴巴的通义千问图像模型系列，3.5 版本主打多轮编辑一致性。第三方推理平台已经上线该模型的接口：fal.ai 的页面列出 Qwen Image 3.5 Edit 支持文字指令加 1 至 10 张参考图、最高 4.2 百万像素分辨率、迭代编辑、透明背景以及单次最多 6 张输出；WaveSpeed 的报价为每次运行 0.02 美元起；ToAPIs 的说明则称其支持原生 RGBA 透明 PNG 输出和 1K/2K 分辨率档位。

**「影响」** 对需要私有化部署或自行微调的团队而言，仅 API 提供意味着无法在本地运行该模型；在缺少独立评测的情况下，“百次编辑保持像素级细节”只能靠自建测试来验证，正如推文建议的十次编辑实测。作为对照，早期 Qwen-Image 曾随技术报告在 GEdit、ImgEdit、GSO 等公开图像编辑基准上给出评测结果，因此一份可比的 3.5 评测是判断该宣称的关键依据。另有第三方评论文章指出，Qwen 的声誉部分建立在其开放权重路线之上，这与 3.5 的闭源 API 供给方式形成对比。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fal.ai/models/alibaba/qwen-image-3.5/edit">Qwen Image 3 . 5 Edit ( Image to Image ) API on fal</a></li>
<li><a href="https://wavespeed.ai/models/alibaba/qwen-image-3.5/edit">Qwen Image 3 . 5 Edit API | WaveSpeed</a></li>
<li><a href="https://toapis.com/model-guide/qwen-image-3-5">Qwen Image 3 . 5 API – Consistent Editing , 10 Refs &amp; Native... | ToAPIs</a></li>
<li><a href="https://genlovers.com/models/qwen-image-3">Qwen-Image-3.0: the open-weight champion that went behind a ...</a></li>
<li><a href="https://arxiv.org/html/2508.02324v1">Qwen-Image Technical Report - arXiv.org</a></li>

</ul>
</details>

**标签**: `#image-generation`, `#qwen`, `#alibaba`, `#model-release`, `#open-weights`

---

<a id="item-tech-news-15"></a>
### [PewDiePie 的 Ajax 本地模型：Qwen 3.5 9B 微调，GAIA 分数系自报](https://x.com/petercat721/status/2138961919549509781) ⭐️ 4.0/10

一条 X 帖子转述了 PewDiePie 发布的 Ajax——一个基于 Qwen 3.5 的 9B 参数微调模型，GGUF 文件最小 5.8 GB，采用 Apache 2.0 许可，可在本地硬件上运行，并为其自建的 Odysseus 应用打造。帖子列出的 GAIA 分数（基座模型在 OpenClaw 中 26.2、基座模型在 Odysseus 中 39.7、Ajax 在 Odysseus 中 54.7）被明确标注为发布者自报，未附评测方法、训练数据或测试条件。帖子还称该模型移除了拒绝行为（refusal behavior）。

twitter · petercat721 · 1月1日 11:33

**「背景」** Ajax 并非这条推文当天的新发布：外部报道显示它于 2026 年 10 月初上线，官方页面把发布时间定在 2026 年 10 月 3 日（tool-1-2、tool-1-3）。其 Hugging Face 仓库将 Ajax 描述为面向网页搜索与智能体任务微调的 Qwen 3.5 9B，并称它最适合通过 Odysseus 运行（tool-1-1）。因此这条 2027 年 1 月的帖子属于对既有发布的转述，而非首发公告。

**「影响」** 想据此评估模型的开发者不能把这些分数跨框架直接比较：同一个基座模型在 OpenClaw 中得 26.2、在 Odysseus 中得 39.7，而 OpenClaw 是一个通过大语言模型驱动计算机、以消息平台为主要交互界面的开源智能体框架（tool-3-1、tool-3-2），说明智能体脚手架本身就会明显改变测得分数。帖子中唯一可比的对照是 Odysseus 环境内的 39.7 与 54.7，且两者均为发布者自报。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/pewdsiepie/Ajax-9B">pewdsiepie/Ajax-9B · Hugging Face</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/pewdiepie-ajax-ai-model-local-pc-openai-ban">PewDiePie launches AJAX AI model after an alleged ban by OpenAI</a></li>
<li><a href="https://www.popularai.org/p/pewdiepie-ajax-ai-model">Ajax local AI: PewDiePie’s 9B Odysseus model explained ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/OpenClaw">OpenClaw - Wikipedia</a></li>
<li><a href="https://openclaw.ai/">OpenClaw — Open -Source AI Assistant</a></li>

</ul>
</details>

**标签**: `#local-ai`, `#open-weights-models`, `#fine-tuning`, `#self-reported-benchmarks`, `#ai-safety`

---

<a id="item-tech-news-16"></a>
### [推文称 CMU「潜空间编程」不改权重提升视频模型物理表现，来源待核实](https://x.com/xiangxiang103/status/2138960930436202735) ⭐️ 4.0/10

一条中文推文声称，CMU 研究者提出「潜空间编程」（Latent Space Programming）：让语言模型在视频生成过程中写代码，直接读写底层模型正在计算的内部潜变量，从而在不改动任何权重的情况下改变输出行为。推文给出的数字包括：MiniMax-H3 在 Physics-IQ Verified 图生视频测试中裸跑 39.8%，由「Sol 6.2」编写程序后升至 61.1%、由「Astra 6.3」升至 64.9%，并称此前最高分为 Cosmos3-Super 的 55.1%；视频生视频从 47.9% 升至 72.2%，另一项物理测试从 54.9% 升至 70.5%。推文只附了一个短链接，没有论文、作者或项目页面，所涉及的模型与基准名称也无法从现有材料中核实，因此这些分数应视为未经证实的说法，而非已发表或可复现的测量结果。

twitter · xiangxiang103 · 1月1日 11:30

**「背景」** 扩散类视频模型在生成过程中会经过一系列中间潜变量张量；推文强调这与「让 AI 写代码调用视频 API」不同——后者面对的是黑盒接口，只能通过提示词影响结果，而潜空间编程要求能在生成中途读写模型内部状态。推文把 Physics-IQ 当作衡量生成视频物理合理性的基准来引用。另有一条俄语帖子同样提到 MiniMax-H3 在 Physics-IQ 图生视频测试中从 39.8% 升至 64.9%，但两者都不是原始论文或实验记录。

**「影响」** 按推文自述的前提，这套方法要求能实时读写模型生成时的内部状态，因此只适用于可以自行运行、可以插桩的开源权重模型；只有提示词接口的闭源 API 无法照此改造。推文也承认这些结果是在高强度推理、最多迭代 5 轮的条件下取得的——模型虽未重训，但额外的推理算力与时间成本是实打实的开销。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://max.ru/channel_qubx/AaLNWDMyVic">Метод Latent Space Programming от исследователей CMU ...</a></li>

</ul>
</details>

**标签**: `#latent space editing`, `#video generation`, `#LLM code generation`, `#unverified benchmark claims`, `#open source models`

---

<a id="item-tech-news-17"></a>
### [离线 14B 模型执行企业规则：自报 5 场景零违规](https://x.com/OharaNiko/status/2138960068980994116) ⭐️ 4.0/10

一条推文转述了一个本地化项目：在 48GB 内存的 Mac 上完全离线运行 Qwen 2.5 14B，用「核心铁律常驻内存、合同条款按需检索、折扣上限这类硬约束在工具调用处直接拦截、规则冲突时停下交人工」的方式执行企业制度，而不是把整套规则塞进提示词。按该项目仓库记录的 5 个场景，这种做法违规为零、耗时 16.6 秒、每轮只传 305 字节；推文给出的对照是传统提示词硬塞方式合规率 33%、越权 3 次、耗时 37.4 秒。这些数字均为作者自报，样本只有 5 个场景，推文本身也没有给出架构细节或方法说明，作者同时承认这只是 Mac 上的验证原型。

twitter · OharaNiko · 1月1日 11:26

**「背景」** Qwen 2.5 是阿里巴巴发布的模型系列，参数规模从 0.5B 到 72B，同时提供基座模型与指令微调模型。14B 属于其中适合本地部署的中等档位，有部署指南称在 Q4\_K\_M 量化下约需 9GB 显存即可运行，这也是这类模型能在单台 Mac 上离线跑通的前提。

**「影响」** 该项目体现的思路是把策略执行放在模型之外，与 NVIDIA NeMo Guardrails 等开源护栏框架的做法一致——在执行前校验工具名与参数 schema、按工具应用策略再决定是否放行。对开发者的具体含义是：要复现「硬规矩卡死在工具门口」的效果，agent 的动作必须经过一个可拦截的工具层；仍靠提示词约束、或允许模型直接执行动作的系统需要先补上这一层。但 5 个自报场景不足以作为选型或合规依据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen2.5-14B-Instruct">Qwen/Qwen2.5-14B-Instruct · Hugging Face</a></li>
<li><a href="https://aicomputerguide.com/models/qwen2.5-14b/">Qwen 2.5 14B Local Setup Guide &amp; Hardware Requirements</a></li>
<li><a href="https://github.com/NVIDIA-NeMo/Guardrails">GitHub - NVIDIA- NeMo / Guardrails : NeMo Guardrails is an...</a></li>
<li><a href="https://docs.nvidia.com/nemo/guardrails/home">NVIDIA NeMo Guardrails Library</a></li>

</ul>
</details>

**标签**: `#local-llm`, `#llm-agents`, `#guardrails-and-policy-enforcement`, `#prompt-engineering`, `#edge-inference`

---

<a id="item-tech-news-18"></a>
### [Qwen Code v0.36.0 收紧只读命令审批与路径限制](https://x.com/likehua/status/2138959877972349287) ⭐️ 4.0/10

据 @likehua 转述的更新日志，阿里通义千问于 1 月 1 日 15:03 发布开源 AI 编程 CLI Qwen Code v0.36.0，重点是权限与沙箱收紧：只读命令若带不认识的参数、或读取工作区与产品目录之外的路径，需要先获得批准；Auto 模式按真实搜索目录判定，~ 简写、软链接和外部 Shell 工作目录都算在内，一次性运行未指定审批模式时默认进入 Ask Permissions 逐条判定。该版本还让 Web Shell 的运行时重载把权限、工具、钩子等变更应用到已打开的 ACP 会话，托管会话则可在输入框预览并切换推理强度、开关 thinking。安全方面，依赖 ws 升到 7.5.16 与 8.23.4，Swarm 的 diff/patch 拒绝尾斜杠和 glob 路径，以避免目录路径把子树和嵌套软链接带进工作树；官方称无已知破坏性变更，推文也未提及价格变化。以上细节来自推文对更新日志的转述，尚未与官方发布说明逐条核对。

twitter · likehua · 1月1日 11:25

**「背景」** Qwen Code 是面向终端、IDE 与桌面的开源 AI 编程智能体，自 v0.1 起停止与上游同步、转为独立开发，作为多协议、多平台的智能体框架并深度集成通义千问等模型。其 GitHub Releases 页面同时记录正式版本与 nightly 构建（例如 2027 年 1 月 1 日的 v0.35.1-nightly），本次 v0.36.0 属于该持续发布节奏中的一次点版本更新。

**「影响」** 升级到 v0.36.0 会一并带上 ws 7.5.16 与 8.23.4 所修复的 CVE-2026-162251：该问题可使接收进程的事件循环被阻塞数秒并造成拒绝服务，官方修复版本为 5.2.10、6.2.9、7.5.16 和 8.23.4，仍停留在旧版 ws 的部署需要自行核对依赖版本。另一方面，只读命令的审批范围扩大后，涉及工作区外路径或未知参数的读取会新增确认提示，而推文提到一次性运行若未指定审批模式会默认进入 Ask Permissions，因此无人值守的调用需要显式指定审批模式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/QwenLM/qwen-code/releases">Releases · QwenLM / qwen - code · GitHub</a></li>
<li><a href="https://github.com/QwenLM/qwen-code">GitHub - QwenLM / qwen - code : Open-source AI coding agent for...</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-162251">CVE-2026-162251 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-162251/">CVE-2026-162251: websockets ws: ws is an open source ... - Rapid7</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#open source release`, `#agent sandboxing`, `#dependency security`, `#Qwen`

---

<a id="item-tech-news-19"></a>
### [MiniMax H3 Studio：把 MiniMax H3 与 ComfyUI 封装成桌面视频工作台](https://x.com/dhonglangll/status/2138957083517039043) ⭐️ 4.0/10

博主 @dhonglangll 在推文中推荐了一个名为 MiniMax H3 Studio 的开源桌面项目，称其以 MIT 许可发布，把 MiniMax H3 模型与 ComfyUI 后端封装成图形化视频工作台，面向需要反复制作同类产品展示视频的用户。推文列出的功能包括最多 9 张参考图、镜头预设、任务排队、实时显存监控，以及保存项目与历史生成参数，便于沿用同一套参数继续生成不同镜头。作者同时说明目前主要支持 Windows + NVIDIA、建议 8GB 显存、模型下载需数十 GB 磁盘空间，Linux 与 Intel Arc 仍属实验性支持，并称实际生成速度与可用分辨率尚待实测、商用需核对模型授权。以上均为该推文作者的描述，尚无独立测试数据或官方发布说明佐证。

twitter · dhonglangll · 1月1日 11:14

**「背景」** ComfyUI 是以节点方式搭建工作流、在本地运行扩散与视频模型的常用工具，而 MiniMax H3 是开放权重（open-weight）的全模态视频模型，已可通过 ComfyUI 运行，覆盖文生视频、图生视频、首尾帧和参考图生视频等模式。围绕 H3 的 ComfyUI 集成此前已有多例，例如为官方 8 步 PDD 加速 LoRA 提供原生 ComfyUI 支持的第三方项目，因此这类桌面封装属于既有生态之上的界面层，而非新的模型能力。

**「影响」** 对打算商用的用户来说，需要区分两层许可：推文提到的 MIT 只覆盖这个封装应用，而底层模型另有约束——第三方整理的资源列表指出 H3 权重采用 H3 Community License，属开放权重而非 OSI 开源，商用前应阅读许可条款；另有资料称该许可排除美国、欧盟、英国和韩国。硬件方面，推文建议的 8GB 显存与外部资料中“8GB 显卡即可运行、默认 INT8 模型约 21GB”的说法方向一致，但实际显存需求取决于量化与卸载设置，速度仍需自行实测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/teskor-hub/minimax-h3-skill">GitHub - teskor-hub/ minimax - h 3 -skill: A Claude Code skill for...</a></li>
<li><a href="https://github.com/Jalen-Brunson/ComfyUI-MiniMax-H3-PDD-Acc">GitHub - Jalen-Brunson/ ComfyUI - MiniMax - H 3 -PDD-Acc: Official...</a></li>
<li><a href="https://github.com/iSk2y/awesome-minimax-h3">GitHub - iSk2y/awesome- minimax - h 3 : Curated resources for MiniMax ...</a></li>
<li><a href="https://vdf.ai/blog/minimax-h3-local-comfyui/">MiniMax H 3 ComfyUI : Run It Locally , VRAM and Licence</a></li>
<li><a href="https://www.dailenai.com/blog/minimax-h3-comfyui-workflow">MiniMax H 3 ComfyUI : VRAM &amp; Workflow | DailenAI</a></li>

</ul>
</details>

**标签**: `#ai-video-generation`, `#open-source-tools`, `#comfyui`, `#developer-tooling`, `#gpu-hardware`

---

<a id="item-tech-news-20"></a>
### [自测 4 模型本地基准：推理档位陷阱与消融方法](https://x.com/vanchYe/status/2138802764776190389) ⭐️ 4.0/10

开发者 @vanchYe 公布了一次自测的本地基准：在 M3 Max 128GB 上，用完全相同的 3 个 WebGL 3D 提示词、10,240 token 预算和“不修改输出”的规则跑了 4 个模型，并强调其中两个模型是被推理档位设置而非模型能力拖垮的——Agnes 3.1 Flash 在默认 xhigh 与 low 档下都撞上 1 万 token 上限，直到切到官方 off 档；NemoChonk 95B 的聊天模板会把 off/none 强制改写为 low，导致它把全部 10,240 token 花在 think 块里，3 个场景的 HTML 输出均为 0 字节。作者给出的吞吐为 Agnes 3.1 Flash 47.2/49.0/49.9 tok/s（未启用 MTP，输出 20.0/17.3/10.1 KB）、Swift Qwen4 35B 76.9/102.8/99.0 tok/s、Muse Glimmer 30B 68.5/66.1/64.5 tok/s，三者均报告 0 个 JS 错误，录屏统一为 960x540 30fps 再合成到 1080p。他还描述了对量化模型做“外科式”BF16 消融的流程：在 32 组提示对上提取中英双语拒答方向，只把第 14 至 35 层的 44 个残差写入矩阵从原始 BF16 权重正交化后单次量化到 8-bit，256 个 4-bit 路由专家、20B n-gram 表、MTP 头和视觉塔均未改动；在 6 个良性探针（512 token 上限）下没有模型触发拒答措辞，但非空回复数分别为 Agnes 6/6、Swift 6/6、Muse 4/6、NemoChonk 2/6（后两者多因 think 被截断）。所有数字均为作者自测、尚无独立复现，原帖在句中截断，所提模型名称也无法从所给材料核实。

twitter · vanchYe · 1月1日 01:01

**「背景」** 消融（abliteration）指从权重中定位并移除模型的拒答方向，社区已发布过此类衍生版本，例如 Hugging Face 上的 NemoChonk-Nano-95B-A7B-OBLITERATED 就以 1:1 配对方式与原版 NemoChonk 在相同 vLLM 服务栈、T=0.4/top\_p=0.95/max\_tokens=2048 设置下做了三轮能力对比。同一平台上还有名为 Agnes-3.1-Flash-Uncensored-oQ4e-mtp 的仓库，被描述为 64B 参数的图文到文本模型，其命名同时对应帖中的消融与 MTP 两项设置。另需注意，第三方报道指出 NemoChonk 系列公开的基准表来自厂商自报，截至 2026 年 12 月 18 日 Artificial Analysis 的公开模型页尚未收录相关模型，因此没有外部复现。

**「影响」** 对自行做本地评测的人，最直接的可操作结论是：不能只看请求里传入的 reasoning-effort 参数，聊天模板可能把它改写成别的档位，因此需要确认实际生效的设置，并把“零字节/空回复”单列为失败指标——否则模型可能把整个 token 预算耗在思考块上，使横向对比失真。此外，工具结果显示 Muse Glimmer 1.5 30B 与 Swift Qwen 4 35B A3B 的消融或量化衍生版本已在模型索引站点和仓库列表中出现，取用这类权重的使用者需要自行确认哪些矩阵被改动过。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/OBLITERATUS/NemoChonk-Nano-95B-A7B-OBLITERATED">NemoChonk-Nano-95B-A7B-OBLITERATED - Hugging Face</a></li>
<li><a href="https://www.orcarouter.ai/blog/nemochonk-nano-flash-open-weights">NemoChonk Nano and Flash: Open Weights, Big Hardware</a></li>
<li><a href="https://huggingface.co/vanch007/Agnes-3.1-Flash-Uncensored-oQ4e-mtp">Agnes-3.1-Flash-Uncensored-oQ4e-mtp - Hugging Face</a></li>
<li><a href="https://abliteratedmodels.org/method/heretic/">Heretic — 768 Models Indexed</a></li>
<li><a href="https://worldairankings.com/new/">Newly listed open-source AI models and projects</a></li>

</ul>
</details>

**标签**: `#llm-benchmarking`, `#local-inference`, `#model-evaluation`, `#abliteration`, `#apple-silicon`

---
{% endraw %}
