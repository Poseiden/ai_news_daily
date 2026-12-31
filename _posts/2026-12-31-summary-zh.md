---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 168 条内容中筛选出 20 条重要资讯。

---

**科技新闻**
1. [阿里发布 Qwen-Audio-4 系列：全双工实时交互、153 语种识别与 138 语种合成](#item-tech-news-1) ⭐️ 7.0/10
2. [阿里 Qwen 发布 Qwen-Image-3.5：百轮编辑、原生 RGBA 与按张计费](#item-tech-news-2) ⭐️ 6.0/10
3. [Unsloth 发布开源本地创意应用 Creative Studio](#item-tech-news-3) ⭐️ 6.0/10
4. [小米 MatIndExam 工业材料评测：最强模型严格满分率仅 58.75%](#item-tech-news-4) ⭐️ 6.0/10
5. [NixOS 用户在 home 目录发现伪装成 nix-update 的后门](#item-tech-news-5) ⭐️ 5.0/10
6. [SWE-Skills-Bench：98 项 agent 技能中 92 项无显著效果](#item-tech-news-6) ⭐️ 5.0/10
7. [硬件工程师评 Harness Engineering：签核纪律来自犯错成本](#item-tech-news-7) ⭐️ 5.0/10
8. [MiniCPM-o 5.5 开源：CPM-o Desktop 用异步消息总线拆分语音智能体](#item-tech-news-8) ⭐️ 5.0/10
9. [推文实测:26.4B 压缩模型与 4B 模型的耗时与显存对比](#item-tech-news-9) ⭐️ 4.0/10
10. [开发者自报开源权重模型抗 abliteration：攻击危害从 74.47% 降至 1.36%](#item-tech-news-10) ⭐️ 4.0/10
11. [开发者自述 4 台 DGX Spark 无交换机环形组网，本地跑 100 万上下文](#item-tech-news-11) ⭐️ 4.0/10
12. [推文推广 30B 模型“移除拒答”LoRA，并自报 DFlash 推测解码调参数据](#item-tech-news-12) ⭐️ 4.0/10
13. [越南推文引 arXiv 研究：commit 数不再衡量 AI 时代产出](#item-tech-news-13) ⭐️ 4.0/10
14. [Codex Cloud 可在 ChatGPT 内预览 iPhone 应用，无需 Xcode](#item-tech-news-14) ⭐️ 4.0/10
15. [fujibee 发布智能体协作指南第二弹：Claude Code 调用 Codex 做代码评审](#item-tech-news-15) ⭐️ 4.0/10
16. [推文汇总子代理委派实验：8 个系统中 5 个可自行决定是否委派](#item-tech-news-16) ⭐️ 4.0/10
17. [中文社区整理的 AI 游戏开发工具清单：Agent Skill 与引擎 MCP](#item-tech-news-17) ⭐️ 4.0/10
18. [美国五机构建议民间机密系统加快迁移至耐量子密码](#item-tech-news-18) ⭐️ 4.0/10
19. [社媒汇总 Codex 工单：疑静默降级与推理 Token 膨胀](#item-tech-news-19) ⭐️ 4.0/10
20. [Qwen 称 Qwen-Audio-4-TTS 登顶 Speech Arena 英文榜](#item-tech-news-20) ⭐️ 3.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [阿里发布 Qwen-Audio-4 系列：全双工实时交互、153 语种识别与 138 语种合成](https://x.com/Alibaba_Qwen/status/2138470285439598687) ⭐️ 7.0/10

阿里千问团队宣布推出 Qwen-Audio-4 系列，包含三个面向不同任务的专用模型，并称现已可以试用。Qwen-Audio-4-Live 是原生全双工模型，可同时听与说，让对话与任务执行并行进行；Qwen-Audio-4-ASR 支持 153 种语言的识别，并带实时说话人分离、视觉上下文和可控文本规整；Qwen-Audio-4-TTS 支持 138 种语言的语音生成，可独立控制音色身份与说话风格。该帖只附上了三个模型的链接，未给出基准测试、模型规模、许可证或延迟数据，上述能力目前均为官方自述。

twitter · Alibaba\_Qwen · 12月31日 03:00

**「背景」** 千问的音频能力此前以 Qwen-Audio 为名发布，Hugging Face 上的 Qwen/Qwen-Audio 是一个 8B 参数的音频语言模型（tool-2-2）。本次 Qwen-Audio-4 系列则按用途拆分为实时交互、语音识别与语音合成三个模型。

**「影响」** 对构建语音智能体的开发者而言，把全双工对话、识别与合成拆成三个可单独使用的模型，意味着可以只替换链路中的某一环，而不必整体更换方案。不过公告未披露模型规模、许可证与延迟指标，实际接入前仍需到各模型页面确认这些参数。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen-Audio">Qwen-Audio - Hugging Face</a></li>

</ul>
</details>

**标签**: `#speech-recognition`, `#text-to-speech`, `#model-release`, `#voice-agents`, `#alibaba-qwen`

---

<a id="item-tech-news-2"></a>
### [阿里 Qwen 发布 Qwen-Image-3.5：百轮编辑、原生 RGBA 与按张计费](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 6.0/10

阿里 Qwen 团队发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图和多轮编辑。官方列出的主要升级包括：连续 100 轮以上编辑仍保持像素级一致；单次最多输入 10 张参考图，可把人物、物体、场景和画风融合进同一张图；原生输出四通道 RGBA 透明图；原生渲染数十种语言文字。定价按张计算，输入统一 0.008 美元/张（1K 与 2K 相同），输出 1K 为 0.012 美元/张、2K 为 0.024 美元/张，并给出博客与 QwenCloud 入口（另有推文称 Alibaba Cloud 上也可调用）。需要注意的是，公告中“视觉智能显著跃升”“推理更强”等表述均为厂商自述，未附架构说明、基准测试数据或评测方法，也没有说明权重是否开源。

twitter · Alibaba\_Qwen · 12月30日 08:05

**「背景」** QwenCloud 的模型页显示，Qwen-Image-3.5 是一个统一的图像生成与编辑模型，覆盖文生图、图生图等流程，并称相比前代推理更快、视觉一致性更好。有第三方视频将其定位为此前 Qwen Image 2.1 之后的一致性升级版本，但该说法来自非官方渠道。

**「实际影响」** 对电商图、游戏素材和多语言本地化等需要反复迭代同一张母版的团队，按张计费（输入 0.008 美元、1K 输出 0.012 美元）让“改上百轮”在成本上可估算，原生 RGBA 输出也省去了二次抠图。但公告未提供评测数据，也未说明是否开放权重，因此需要自托管部署或做质量验收的团队，仍需等待官方博客与模型页给出更多技术细节。

**「社区讨论」** 有推文作者认为，对做电商图的人来说，母版能反复修改比单张图更好看更实用，因为活儿才接得住。另有推文提醒一致编辑与透明底输出不能同时开启，想要两者需分两步走；这一限制未出现在官方公告中，属于第三方说法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=HyjLRD_HHi0">Qwen Image 3 . 5 : Alibaba &#x27;s NEW KING of AI Image Editing! - YouTube</a></li>
<li><a href="https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1">Qwen - Image - 3 . 5 - QwenCloud</a></li>

</ul>
</details>

**标签**: `#generative-ai`, `#image-generation`, `#model-release`, `#alibaba-qwen`, `#multimodal-ai`

---

<a id="item-tech-news-3"></a>
### [Unsloth 发布开源本地创意应用 Creative Studio](https://x.com/superalesha/status/2138298541118501258) ⭐️ 6.0/10

Unsloth 推出免费开源的桌面应用 Creative Studio，把图像、带声音的视频、语音克隆、音乐分轨与本地聊天整合进同一个支持 Mac、Windows 和 Linux 的程序。按该推文说明，Windows 与 Linux 的新安装不再下载 PyTorch，因为聊天、图像、视频和音频默认以 GGUF 运行，只有点击训练 LoRA 时才会拉取 PyTorch，推文称由此省掉 1–2 GB 的下载。推文列出的能力包括用 MiniMax-H3 或 LTX-2.5 生成带声视频、用 FLUX 3 生成图像、用 Qwen-Image-2.1 圈选加文字描述修图、用可在 CPU 上运行的 PocketTTS 与 Kokoro 做离线语音、用 Qwen3-TTS 从 10 秒音频克隆声音、本地分离歌曲分轨，以及带 OpenAI 兼容 API 的本地聊天界面。推文同时给出多项性能数字（Qwen4 解码提速逾 10%、RTX 5090 上小 safetensors 快 2.5–12 倍、双 16 GB NVIDIA GPU 上 Wan 2.2 5B 视频最高快 1.4 倍、16 GB RX 9060 XT 上 Krea-2-Turbo 从 32–55 秒降到 15 秒），但这些均为厂商自述，尚无独立基准验证。

twitter · superalesha · 12月30日 15:37

**「背景」** Unsloth 此前的主要定位是语言模型微调工具，其 GitHub 仓库现已列出对 GGUF、MLX、Qwen 4、DeepSeek-V4.1、Gemma 4 和 FLUX 等的支持，并可通过 Cloudflare 链接提供全局 HTTPS 访问（tool-2-2）。官方 Creative Studio 页面把它描述为免费开源、在自己电脑上运行的图像、视频与音频工具（tool-2-1），Hugging Face 上的 MiniMax-H3-GGUF 仓库也已将 Unsloth Desktop 列为本地运行入口（tool-2-3）。

**「影响」** 对本地生成用户来说，最直接的改变是安装与依赖：Windows 与 Linux 默认走 GGUF 运行时，省掉 1–2 GB 的 PyTorch 下载，但只要触发 LoRA 训练仍需下载 PyTorch。第三方报道也指出，这次 12 月 30 日发布的关键在于把图像、音频与视频生成整合进 Unsloth Desktop 的统一界面，而不是新的本地生成技术（tool-3-1、tool-3-2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://unsloth.ai/creative">Unsloth Creative Studio</a></li>
<li><a href="https://github.com/unslothai/unsloth">GitHub - unslothai/ unsloth : Run and train LLMs and diffusion models...</a></li>
<li><a href="https://huggingface.co/unsloth/MiniMax-H3-GGUF">unsloth / MiniMax - H 3 - GGUF · Hugging Face</a></li>
<li><a href="https://www.remio.ai/articles/unsloth-creative-studio-brings-local-media-together">Unsloth Creative Studio Brings Local Media Together | remio</a></li>
<li><a href="https://www.thereelstack.com/lab/unsloth-creative-studio-local-image-video-audio">Unsloth Creative Studio: local video and audio</a></li>

</ul>
</details>

**标签**: `#generative-ai`, `#open-source`, `#local-inference`, `#ai-tooling`, `#desktop-apps`

---

<a id="item-tech-news-4"></a>
### [小米 MatIndExam 工业材料评测：最强模型严格满分率仅 58.75%](https://x.com/tryncharles/status/2138513833983697161) ⭐️ 6.0/10

小米联合多家 AI for Science 企业与科研团队推出 MatIndExam，用 80 道来自真实材料研发工作的问题，要求模型面对原始实验记录、谱图、工艺数据和工程约束，不仅完成分析，还要给出可独立核验的工程决策。据该推文，在每题最多三次尝试、取最好成绩的条件下，表现最强的 GPT-6.3 Astra 与 Codex 组合严格满分率也只有 58.75%。推文强调的三个发现是：在 440 份同时具有分析与决策评分的答卷中，92 份分析存在缺项但最终决策正确、37 份分析要求全部通过但决策仍然错误；模型在已整理数据上平均得 69%、在原始记录上平均只有 35%（推文注明这不是同一批题目的严格配对实验）；两款模型把推理强度从 medium 提到 max 后，输出 token 分别增至 3.06 倍和 4.76 倍，平均分却没有统计显著提升。该推文属于二手总结，只附了官网链接，具体数字与模型名称仍需以小米官方页面和论文原文为准。

twitter · tryncharles · 12月31日 05:53

**「背景」** 小米为 MatIndExam 设有专门页面，公布严格通过率榜单以及 Intelligence Index 等模型表现指标。此前面向材料科学的智能体评测多从已发表研究出发，例如 CompMat-Bench 的 94 项任务取自近期发表的计算机材料研究，要求智能体完成朝研究目标推进的一步；MatIndExam 的不同之处在于输入是现场原始记录与工程约束，而非整理好的科研题目。

**「对实践者的影响」** 对准备把 LLM 智能体用于工业流程的团队，该评测给出的直接启示是：验收标准需要把“分析是否正确”和“决策是否正确”分开打分，并为每个关键判断预先定义所需证据、计算结果、业务约束、授权条件和交付物，而不是只看最终答案或只看推理过程。按已整理数据 69% 与原始记录 35% 的差距，接入不完整、互相矛盾的现场记录时的性能落差，应作为上线前的独立测试项；同时，把推理预算调高并不自动换来更可靠的工程结果，需要实测验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://xiaomi-mat-core.xiaomi.com/research/materials-industry-exam">Materials Industry Exam (MatIndExam)｜Xiaomi Materials Core</a></li>
<li><a href="https://arxiv.org/abs/2610.00636">[2610.00636] CompMat-Bench: Benchmarking AI Agents for ...</a></li>

</ul>
</details>

**标签**: `#AI benchmarks`, `#LLM evaluation`, `#AI for Science`, `#industrial AI`, `#agent engineering`

---

<a id="item-tech-news-5"></a>
### [NixOS 用户在 home 目录发现伪装成 nix-update 的后门](https://x.com/_chinaflow/status/2138543428921131362) ⭐️ 5.0/10

一条中文 X 帖子转述了 NixOS 官方论坛上的报告：一名用户在笔记本的 home 目录里发现三个伪装成系统更新服务 nix-update 的文件——一个 12 MB 的 Go 二进制，以及配套的 systemd 用户级 service 和 timer；它们不是 Home Manager 管理的符号链接，也不指向 /nix/store，而是直接放在 ~/.local/share/nix 下的普通文件，时间戳集中在 10 月 22 日 22:04 至 22:07 之间。按帖中引用的 strace 记录，该程序连接了一个位于新加坡的 IP 的 443 端口且不验证 TLS 证书，通信后每隔约 300 秒重试、共三次后退出，ClamAV 扫描未报毒。用户随后用 DeepSeek 对二进制做逆向，得到的结论是它是一个被修改过的 ligolo-ng，具备反向隧道、远程命令执行、文件传输和端口转发能力，连接域名伪装成 PyTorch 模型 CDN——这属于 AI 辅助分析而非严格的人工逆向，结论应视为待验证。帖子还提到之后又发现一个伪装成 fwupd 的用户级服务，用户于 11 月 3 日更换全部密钥并重装系统，但入侵入口仍未查明，第三方 flake 输入和 AI 中转站都只是猜测。

twitter · \_chinaflow · 12月31日 07:51

**「背景」** 该发现的一手来源是 NixOS 官方 Discourse 论坛帖子《Found a backdoor on my NixOS laptop disguised as a "nix-update" service》，其中记录了位于 ~/.local/share/nix/nix-update 的 12 MB Go 二进制以及 systemd 启动相关服务的日志 \[tool-1-1\]。理解这条消息的前提是：NixOS 的声明式配置与 Home Manager 通常把受管文件做成指向 /nix/store 的符号链接，而 home 目录里的用户级 systemd service 和 timer 并不在这套机制的覆盖范围内。

**「影响」** 对使用 NixOS 与 Home Manager 的用户，可操作的检查点落在声明式配置之外：home 目录下的用户级 systemd service/timer，以及 ~/.local/share 等路径中的普通可执行文件，这些内容不在配置声明与重建、回滚的覆盖范围内。如果二进制确为改造过的 ligolo-ng，它本身是公开的渗透测试隧道工具，通过反向 TCP/TLS 连接建立隧道，相关检测资料主要围绕其 relay 服务与默认 11601 端口展开，可作为排查参考，但本案例中观测到的连接走的是 443 端口 \[tool-3-1\]\[tool-3-2\]。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793">Found a backdoor on my NixOS laptop disguised as a &quot; nix - update ...&quot;</a></li>
<li><a href="https://github.com/Nicocha30/ligolo-ng">GitHub - nicocha30/ligolo-ng: An advanced, yet simple ...</a></li>
<li><a href="https://hunt.io/malware-families/ligolo-ng">Ligolo-ng Detection: Hunt Tunneling Relays on 11601</a></li>

</ul>
</details>

**标签**: `#nixos`, `#linux-security`, `#malware-analysis`, `#reverse-engineering`, `#open-source`

---

<a id="item-tech-news-6"></a>
### [SWE-Skills-Bench：98 项 agent 技能中 92 项无显著效果](https://x.com/reercetin/status/2138504409394941997) ⭐️ 5.0/10

X 用户 @reercetin 发帖转述 SWE-Skills-Bench 的更新结果：在四种 agent 与模型配置下的 3,920 次配对评测中，98 项技能里有 92 项未显示统计显著效果，4 项带来显著提升，2 项造成显著退化，总体通过率从 76.59% 升至 76.93%。发帖者强调，缺乏统计显著性并不等于没有效果，并认为技能效用不仅取决于底层模型，还取决于 agent harness、任务要求以及基线工作流中已具备的能力。他的结论是，问题不应是“哪些技能好”，而应是“哪些技能在特定工程系统的特定运行条件下带来可度量的额外价值”。需要说明的是，这是一条二手社媒评论，帖中未给出方法细节、基准链接或分项数据，且正文在结尾处被截断。

twitter · reercetin · 12月31日 05:15

**「背景」** SWE-Skills-Bench 是一个以技能为中心、需求驱动的基准，用于衡量单项 agent 技能在真实软件工程任务上带来的性能提升（tool-1-1）。第三方汇总报道称其平均通过率从 76.6% 升至 76.9%，与帖中给出的 76.59%→76.93% 相符（tool-1-3）；另有汇总页称每种配置包含 980 次配对的需求驱动运行（tool-1-2），与帖中 3,920 次的总量在数量上一致。

**「对开发者的含义」** 如果这些数字成立，为 agent 加装技能包并不能被默认为有效：在总体仅约 0.3 个百分点的通过率变化下，团队需要针对自己的模型、harness 与任务组合做配对评测，才能判断某项技能是否值得引入。类似的评测思路已出现在其他基准中——SkillsBench 就在商业模型—harness 配置下，对 84 个任务分别测试无技能、精选技能与自生成技能三种条件（tool-3-2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2603.15401">[2603.15401] SWE - Skills - Bench : Do Agent Skills Actually Help in...</a></li>
<li><a href="https://www.benchmarkalmanac.com/benchmarks/swe-skills-bench/">SWE - Skills - Bench leaderboard and scores... | Benchmark Almanac</a></li>
<li><a href="https://newtechtoday.com/news/swe-skills-bench-do-agent-skills-actually-help-in-real-world-software-engineering/">Software Agent Skills Barely Move Average Task Performance in</a></li>
<li><a href="https://arxiv.org/html/2602.12670v1">SkillsBench: Benchmarking How Well Agent Skills Work Across...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#LLM evaluation`, `#benchmarks`, `#agent skills`, `#empirical methodology`

---

<a id="item-tech-news-7"></a>
### [硬件工程师评 Harness Engineering：签核纪律来自犯错成本](https://x.com/chunghochai/status/2138493264198091008) ⭐️ 5.0/10

一位硬件背景的作者发帖称，AI 圈争论了一年的 Harness Engineering 本质上是硬件设计沿用几十年的签核（sign-off）与 checklist 纪律，真正的差别在于犯错成本：软件写崩可以打补丁重新部署，一天内解决；芯片做崩则要重新流片，代价是几个月加数百万美元。作者认为 Agent 恰好卡在中间——犯错不至于破产，但足够让人后悔——并指出过去开发者本人盯着 IDE 就是那道检查点，人去睡觉检查点也跟着下班，夜间无人值守跑一宿的结果可能是 token 烧穿、代码质量下降。他给出的做法是在每一步之前先问一句「这一步做错了，重来的代价有多大」，并提到航电、医疗、支付等出事要命或赔穿的地方早已存在流片级别的 checklist。该帖属于观点评论，未提供具体工具、流程细节或数据支撑。

twitter · chunghochai · 12月31日 04:31

**「什么是 Harness Engineering」** Harness Engineering 指的是围绕 AI Agent 外围的脚手架与约束工程，OpenAI 于 2026 年 2 月 11 日发表的《Harness engineering: leveraging Codex in an agent-first world》是这一说法的早期系统性表述之一（tool-2-2）。维基百科条目称，该词在 2026 年开始被广泛使用，用来描述 AI Agent 与其输出之间的中间层，可表达为 agent = model + harness，但究竟什么算 harness 仍难以界定（tool-2-1）。

**「可操作之处与局限」** 对让编码 Agent 长时间无人值守运行的团队，帖中给出的可操作做法是按「重做代价」给每一步分级，代价高的步骤保留人工签核，代价低的步骤放手让 Agent 跑。不过作者没有提供工具、流程或度量数据，这一判断只能当作评审时的启发式提问，而非经过验证的工程实践。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Agent_harness">Agent harness - Wikipedia</a></li>
<li><a href="https://openai.com/index/harness-engineering/">Harness engineering: leveraging Codex in an agent-first world</a></li>

</ul>
</details>

**标签**: `#ai-agents`, `#engineering-process`, `#developer-tooling`, `#software-engineering-culture`, `#opinion`

---

<a id="item-tech-news-8"></a>
### [MiniCPM-o 5.5 开源：CPM-o Desktop 用异步消息总线拆分语音智能体](https://x.com/ZenithYeAI/status/2138543636270764507) ⭐️ 5.0/10

据该帖，OpenBMB 于 12 月 29 日开源 MiniCPM-o 5.5（35B 总参数 / 3B 激活的 MoE），并在次日发布 Apache-2.0 许可的桌面外壳 CPM-o Desktop v0.2.75：前台模型持续保持音频、视频、1fps 屏幕共享与中途插话（barge-in）在线，耗时任务通过 \`delegate\_task\` 交给后台模型、MCP 插件或经 ACP 接入的本地 Claude Code / Codex（可在隔离的 Git worktree 中运行），用户可继续对话而不必等待。macOS 上另有 LivePilot，可在观看的同时用语音操控桌面动作。硬件门槛方面，Apple Silicon 一键 Q4\_K\_M 本地部署需下载 23 GiB、转换过程需 50 GiB，建议 32 GB 统一内存；屏幕共享要求 macOS 15+，Windows x64 仍为实验性，重任务依然需要另配后台模型。以上细节全部来自这一条社交帖，此处未获得一手发布说明、基准数据或独立复现结果佐证。

twitter · ZenithYeAI · 12月31日 07:51

**「背景」** MiniCPM-o 是 OpenBMB 的全模态（omni）模型系列；据其 GitHub 仓库，MiniCPM-o 5.5 为 35B-A3B 混合专家模型，支持全双工交互，代码与权重以 Apache-2.0 发布，并附带模型文件与部署材料（tool-1-1）。该仓库还称 MiniCPM-o 5.5 在 Omni-StreamingEval 与 FDB v1.5 上创下开源模型纪录，超过 Doubao-Seed-Realtime-1.0 与 GPT-Live-1——这属于厂商自述的基准结果，尚无独立测量佐证（tool-1-3）。

**「对开发者的影响」** 对构建本地语音或智能体应用的开发者而言，这套前台/后台拆分意味着长耗时工具调用不再阻塞对话：前台通过 \`delegate\_task\` 发出请求后继续听和说，追问与取消都指向当前活动任务，后台模型推理或等待工具时前台仍可被打断或追加指令（tool-3-1、tool-3-3）。落地仍有条件限制：桌面版可从 Releases 下载或从源码运行 Web 界面，macOS 桌面控制走 LivePilot（tool-3-1）；而按帖文所述，重任务必须另配后台模型、屏幕共享需 macOS 15+、Windows x64 为实验性，因此旧系统或 Windows 团队暂时无法启用完整能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/meta-ai/articles/openbmb-releases-minicpm-o-5-005049429.html">OpenBMB releases MiniCPM-o 5.5 weights and deployment guides</a></li>
<li><a href="https://github.com/OpenBMB/MiniCPM-o">GitHub - OpenBMB/MiniCPM-o: See, listen, and speak while ...</a></li>
<li><a href="https://github.com/OpenBMB/CPM-o-Desktop">GitHub - OpenBMB/ CPM - o - Desktop : CPM - o Desktop : an...</a></li>
<li><a href="https://github.com/OpenBMB/CPM-o-Desktop/blob/main/README.md">CPM-o-Desktop/README.md at main - GitHub</a></li>

</ul>
</details>

**标签**: `#voice-agents`, `#open-source-llm`, `#agent-architecture`, `#local-inference`, `#multimodal-ai`

---

<a id="item-tech-news-9"></a>
### [推文实测:26.4B 压缩模型与 4B 模型的耗时与显存对比](https://x.com/AmitSri_ML/status/2138543754856587446) ⭐️ 4.0/10

一位 X 用户\(@AmitSri\_ML\)在 Kaggle T4 GPU 上用 400 道 MMLU-Pro 题目对比了 Neutrino-2\(26.4B 参数、压缩至 4.8 GB\)与 Qwen3.5-4B Q8\(4B 参数、4.48 GB\),两者磁盘体积接近但运行表现不同。准确率为 79.25%\(317/400\)对 76.75%\(307/400\),差值 2.5 个百分点,95% 置信区间 −1.4 到 +6.4,McNemar p = 0.26,作者据此不宣布准确率胜者;Neutrino-2 每题有效耗时 16.4 秒、平均输出 1,107 tokens,Qwen 为 46.8 秒、3,756 tokens,作者明确说明速度优势来自生成更短而非 token 吞吐更快。峰值显存则相反:Neutrino-2 为 9,067 MiB,比 Qwen 的 6,219 MiB 高 46%,而两者的上下文设置并不相同\(Neutrino-2 为 32K,Qwen 为每请求 12K\)。作者列出的限制包括单一基准、400 题、单次运行、不同推理运行时与采样设置,并指出 Fermion Research 在 2,000 题、30,000 token 思考预算下报告 82.2%,与本次结果不可直接比较;该测试仅见于一条推文,未提供代码或可复现产物。

twitter · AmitSri\_ML · 12月31日 07:52

**「背景」** Neutrino-2 是初创公司 Fermion Research 发布的 26.4B 参数循环\(looped\)架构推理模型,按其说明从 52.14 GB 的 16 位权重压缩 10.87 倍至 4.80 GB,比 19.53 GB 的官方版本小 4.07 倍\(tool-1-1\)\(tool-1-2\);Tom's Hardware 报道称该体积小到可在无风扇 MacBook Air 和 8 GB 显存的 NVIDIA GPU 上运行,但早期测试者报告出现无休止的循环输出\(tool-1-3\)。对照模型 Qwen3.5-4B 为 4B 参数模型,第三方整理的规格显示其显存需求约在 2.6 GB\(INT4\)到 10.0 GB\(FP16\)之间\(tool-2-3\)。

**「影响」** 对在受限硬件上选型本地模型的开发者,这条结果提示检查点体积不能直接用来估算运行时显存:4.8 GB 的权重在该 T4 配置上峰值占用 9,067 MiB,高于体积更大的 Qwen 检查点。不过结论的可外推性有限——MMLU-Pro 共含 12,000 多道题\(tool-3-1\),400 题子样本、单次运行以及两个模型不同的上下文与采样设置,只能作为个案参考而非选型依据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fermionresearch.com/models/neutrino-2/">Neutrino-2: 26.4B looped reasoning model in 4.80 GB</a></li>
<li><a href="https://huggingface.co/FermionResearch/Neutrino-2">FermionResearch/ Neutrino - 2 · Hugging Face</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-startup-crams-26-4b-reasoning-model-into-4-8gb-file-for-fanless-macbook-air-and-8gb-nvidia-gpus-neutrino-2-hits-102-tokens-per-second-but-early-testers-report-endless-loops">AI startup crams 26.4B reasoning model into 4.8GB file for ...</a></li>
<li><a href="https://apxml.com/models/qwen35-4b">Qwen3.5-4B Size, VRAM &amp; Hardware Requirements</a></li>
<li><a href="https://lmmarketcap.com/benchmarks/mmlu_pro">MMLU - Pro Benchmark - AI Knowledge Leaderboard ( 2026 )</a></li>

</ul>
</details>

**标签**: `#llm-benchmarking`, `#gpu-inference`, `#model-quantization`, `#evaluation-methodology`, `#open-source-models`

---

<a id="item-tech-news-10"></a>
### [开发者自报开源权重模型抗 abliteration：攻击危害从 74.47% 降至 1.36%](https://x.com/AaronRMenezes/status/2138372804835934504) ⭐️ 4.0/10

开发者 AaronRMenezes 在 X 上称，他尝试让一个开源权重模型抵抗 abliteration（定向移除拒答行为）改造，自报平均攻击危害从 74.47% 降到 1.36%，同时基准测试效用基本不变。帖子没有给出模型名称、改造方法、所用评测基准或任何可复现的发布物，作者本人也标注泛化性“待定”。因此这是一次未经独立验证的自报实验结果，而非已发布、可核查的能力。

twitter · AaronRMenezes · 12月30日 20:33

**「什么是 abliteration」** abliteration 指通过从权重矩阵或激活中投影掉特定方向，定向移除大模型的拒答行为；已有开源工具（如 OBLITERATUS）宣称可在不重训、不微调的情况下移除开源权重模型的内容限制。相关综述也把“让拒答更难被移除”和“检测拒答是否已被移除”列为对抗 abliteration 的两类研究方向。

**「对使用与评测的意义」** 已有针对 abliteration 的本地可复现对比发现，被改造的开源权重模型不仅去掉了危害防护，也去掉了政治性审查，而能力没有变化。这意味着仅凭“基准效用不变”这一项指标，无法判断模型的其他行为是否被一并改动；依赖此类声明的团队需要看到更完整的评测，而不是单一效用数字。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://apidog.com/blog/remove-censorship-open-weight-llm/">How to Remove Censorship from ANY Open - Weight LLM with...</a></li>
<li><a href="https://aiwiki.ai/wiki/abliteration/raw">aiwiki.ai/wiki/abliteration/raw</a></li>
<li><a href="https://github.com/elcronos/abliteration-eval">GitHub - elcronos/ abliteration -eval: What does abliteration actually...</a></li>

</ul>
</details>

**标签**: `#ai-safety`, `#model-alignment`, `#open-weight-models`, `#jailbreak-resistance`, `#self-reported-benchmarks`

---

<a id="item-tech-news-11"></a>
### [开发者自述 4 台 DGX Spark 无交换机环形组网，本地跑 100 万上下文](https://x.com/bonellisystems/status/2138338031123787867) ⭐️ 4.0/10

X 账号 @bonellisystems 在一条 7 段推文的开头帖中描述了自己的本地推理配置：4 台 NVIDIA DGX Spark、合计 512 GiB 统一内存，通过 ConnectX-7 以环形方式直连、不使用交换机，运行未经改动的 DeepSeek-V4.1-Flash-1214 权重（无微调、无 LoRA、无 abliteration），并声称以 100 万 token 上下文全部在本地提供服务。所给材料只有该线程的第一条推文，属于自述的搭建说明，没有基准测试、吞吐或延迟数据，也没有配置细节或可核实的实测结果。

twitter · bonellisystems · 12月30日 18:14

**「背景」** DeepSeek-V4.1-Flash-1214 是在 DeepSeek-V4.1-Flash 与 DeepSeek-V4.1-Flash-1017 基础上推出的升级版本，用于系统性解决早期版本的若干限制（tool-1-3）。第三方模型页面记录该型号的上下文窗口为 100 万 token，并指出这一数字是提示词与保留对话的合计上限，而不是最大输出长度（tool-1-1）。

**「影响」** 对想自建本地推理集群的人，NVIDIA 的 DGX Spark 文档说明 Cluster Assistant 支持最多三台设备通过线缆直连，只有在接入交换机时才支持四台（tool-3-2）；NVIDIA 的官方 playbook 覆盖的是两台到四台设备的 ConnectX-7 配置（tool-3-3）。因此“四台、无交换机”的环形组网超出了文档描述的支持范围，采用者需要自行验证链路性能与稳定性；目前已有独立项目专门对 GB10 直连 ConnectX-7 环形拓扑做可复现测试，并发布 bug、根因、补丁与基准结果（tool-3-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://benchlm.ai/models/deepseek-v4-1-flash-1214">DeepSeek V 4 . 1 Flash 1214 Benchmarks, Pricing &amp; Speed</a></li>
<li><a href="https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214">unsloth/ DeepSeek - V 4 . 1 - Flash - 1214 · Hugging Face</a></li>
<li><a href="https://github.com/sundarabusiness/dgx-spark-ring-lab">GitHub - sundarabusiness/dgx-spark-ring-lab: Independent ...</a></li>
<li><a href="https://docs.nvidia.com/dgx/dgx-spark/spark-clustering.html">ConnectX-7 Networking — DGX Spark User Guide</a></li>
<li><a href="https://build.nvidia.com/spark/connect-multiple-sparks">Connect Multiple DGX Sparks for Distributed Workloads</a></li>

</ul>
</details>

**标签**: `#local-llm-inference`, `#nvidia-dgx-spark`, `#distributed-systems`, `#model-serving`, `#open-weights-models`

---

<a id="item-tech-news-12"></a>
### [推文推广 30B 模型“移除拒答”LoRA，并自报 DFlash 推测解码调参数据](https://x.com/w15038510619/status/2138333219036487784) ⭐️ 4.0/10

一条 2026 年 12 月 30 日的推文推广第三方套件 exploitnet 的 Muse-Glimmer-1.5-30B，称其把“移除拒答”做成运行时 rank-1 LoRA，直接叠加在 Meta 的 Q4\_K 量化文件上，以避免从 BF16 重新量化 abliterated 版本时重新舍入已训练好的 4-bit 网格（帖称约 3% 困惑度变差）。帖中还自报：在一张 RTX 3090（24 GB、250 W）上的 llama.cpp 中，被称为官方的 DFlash-2 草稿器带来 2.7 倍解码加速，需要 master 79513e8 加 PR \#35154 才能启用混合 4-bit KV 缓存；温度 1.0 下默认 15 token 草稿块大多被拒，改成 7 token 块加概率采样后解码再提升 23%。帖称接受率在工具调用轮次为 58–86%、自由文本仅 9–41%，并称该 LoRA 通过 --lora 加载、可按请求以 scale 0.0 关闭，无需第二份权重副本。所有数字均为单机自报，所引 commit、PR 与“the repo”均无法从所给材料核实，且原文在句中截断。

twitter · w15038510619 · 12月30日 17:55

**「背景」** 帖中把 DFlash 当作 llama.cpp 里的推测解码草稿器来使用。llama.cpp 社区在 2026 年 6 月的一场讨论中，仍把 DFlash 的 KV 缓存注入列为未解决问题——DFlash 解码器本身不维护缓存，依赖无缓存的 build\_attn\_mha 路径（tool-2-1）。这为帖中“需要额外 PR 才能启用混合 4-bit KV 缓存”的说法提供了背景，但并不构成对该 PR 或提交号存在的证实。

**「影响与限制」** 帖末提到的 UltraTerminal 31 项任务基线跑在 Harbor + Terminus-2 上、每项仅一次尝试。Terminal-Bench 是衡量智能体在容器化环境中完成任务能力的基准，Terminus-2 则是 Harbor 作者编写的极简 agent harness（tool-3-1、tool-3-2）；因此这组数字只能说明该 harness 与该任务集下的单次表现，不能外推为模型通用能力，引用者若要据此评估部署需自行复跑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ggml-org/llama.cpp/discussions/24904">How to support KV Cache injection for DFlash speculative ...</a></li>
<li><a href="https://github.com/harbor-framework/terminal-bench-2">GitHub - harbor -framework/ terminal - bench - 2 · GitHub</a></li>
<li><a href="https://huggingface.co/blog/agent-evals-on-the-hub">Evaluating agents entirely on the Hub</a></li>

</ul>
</details>

**标签**: `#speculative decoding`, `#model quantization`, `#LoRA adapters`, `#llama.cpp inference`, `#model safety`

---

<a id="item-tech-news-13"></a>
### [越南推文引 arXiv 研究：commit 数不再衡量 AI 时代产出](https://x.com/NguyenZBro/status/2138533921302446396) ⭐️ 4.0/10

一条越南语推文转述了一篇 arXiv 论文（推文标注日期为 2026 年 12 月 21 日），称对 9 名高强度使用 AI agent 的 GitHub 开发者的追踪显示，commit 数与代码行数已不再是有效的产出信号。推文引用的数字包括：8 个月内 443 个仓库共 146,587 次 commit、每日变更行数中位数 12,283 行（为 agent 出现前单周最高值的 3.5 倍）、某项目代码量在 33 天内翻倍（对比成熟系统的 42 个月）。作者本人提出的替代指标——统计“有测试且经过评审的变更量”，并称之为 “Harness Engineering”——属于个人主张；推文未给出论文链接、方法说明或局限，这些数字在 supplied 内容中无法独立核实。

twitter · NguyenZBro · 12月31日 07:13

**「背景」** 推文提到的论文可在 arXiv 上核实：编号 2612.34896 的《What Are They Doing?\! A Commit-Level Study of Hyperactive AI-Augmented Developers on GitHub》于 2026 年 12 月 21 日提交，摘要确认研究对象为 9 名“超活跃”AI 增强开发者，覆盖 2025 年 9 月至 2026 年 4 月、443 个仓库中的 146,587 次 commit。这一时间跨度与推文所说的“8 个月”一致，但样本仅为 9 名极端活跃用户，属于个案式纵向研究而非总体统计。

**「影响」** 若团队直接采用推文提出的术语，需要注意 “harness engineering” 在当前 agent 工程语境中已有另一层含义：OpenAI（2026 年 2 月 11 日）用它描述为 Codex 构建可直接读取的应用 UI、日志与应用指标等外围能力，LangChain（2026 年 2 月 17 日）用它描述围绕模型优化任务表现、token 效率与延迟的系统设计，Google 开发者博客则把它落在为 AI 编码 agent 搭建评测 harness 上。也就是说，用这个词指代“有测试、有评审的变更量”与业界现有用法不一致，在跨团队沟通中容易造成混淆。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.34896">[2612.34896] What Are They Doing?! A Commit-Level Study of ...</a></li>
<li><a href="https://openai.com/index/harness-engineering/">Harness engineering: leveraging Codex in an agent-first world</a></li>
<li><a href="https://developers.googleblog.com/the-anatomy-of-harness-engineering-how-to-evaluate-iterate-and-guard-ai-coding-agents/">The Anatomy of Harness Engineering: How to Evaluate, Iterate ...</a></li>
<li><a href="https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering">Improving Deep Agents with harness engineering</a></li>

</ul>
</details>

**标签**: `#developer-productivity`, `#ai-coding-agents`, `#engineering-metrics`, `#arxiv-research`, `#open-source-analytics`

---

<a id="item-tech-news-14"></a>
### [Codex Cloud 可在 ChatGPT 内预览 iPhone 应用，无需 Xcode](https://x.com/imhaoyi/status/2138543879301276007) ⭐️ 4.0/10

据该帖转述，OpenAI 的 Codex Cloud 现在可以在 ChatGPT 对话旁直接生成可交互的 iPhone/iPad 应用预览：用户用自然语言描述想要的 App，预览会出现在聊天窗口旁边，不满意时可以直接告诉它要改什么。帖中称整个过程不需要 Xcode，在手机和电脑上都能使用，仅面向拥有 Codex Cloud 权限的 ChatGPT Plus、Pro 和 Business 用户，且目前只支持 iPhone 和 iPad，暂不支持 Android 或 Apple Watch。需要注意的是，这是一条转述产品公告的推文，未附演示或技术细节，实际能力与限制无法从所给材料独立验证。

twitter · imhaoyi · 12月31日 07:52

**「背景」** OpenAI 此前已将 Codex 引入 ChatGPT 的 iPhone 端，用户可以从手机发起任务并随时查看进度，而 Codex Cloud 的思路是由 OpenAI 提供运行任务的计算机。OpenAI 帮助中心的文档也说明，拥有 Plus、Pro 或 Business 的 Codex Cloud 权限后，用户可以在浏览器中试用 iPhone 或 iPad 应用，而无需配置 Xcode。

**「实际影响」** 对开发者来说，iOS 原型的界面验证和迭代可以在没有 Xcode 环境的情况下完成，但预览范围仅限 iPhone 与 iPad，Android 和 Apple Watch 仍不在其中。9to5Mac 在报道中也提示仍存在必须使用 Mac 的场景，因此这一功能更像是原型与预览环节的补充，而不是对完整 iOS 开发流程的替代。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac</a></li>
<li><a href="https://help.openai.com/en/articles/20001545-using-codex-cloud">Using Codex Cloud - OpenAI Help Center</a></li>

</ul>
</details>

**标签**: `#AI coding tools`, `#product announcements`, `#mobile development`, `#OpenAI Codex`, `#developer experience`

---

<a id="item-tech-news-15"></a>
### [fujibee 发布智能体协作指南第二弹：Claude Code 调用 Codex 做代码评审](https://x.com/fujibee/status/2138543802914841041) ⭐️ 4.0/10

日本开发者 fujibee 发布了其智能体协作指南的第二篇：第一篇是概览，这一篇专门讲如何让 Claude Code 调用 Codex 做代码评审，内容包括 Codex 官方插件的接入方式以及提出评审请求时的技巧。文中他还举了一个个人例子——Claude Code 生成的日文说明过于复杂，他回复「太难了，改得通俗一点（也就是所谓的 ELI5）」后，改用 Google 的 Antigravity 框架搭配 Gemini 4 Neon 模型重写，结果明显更易读，他甚至认为日文文本或许更适合交给 Google 的模型来评审；这套串联是通过 agmsg 完成的。需要说明的是，这条推文本质上是作者对自己文章的推荐，没有代码、基准或可验证数据，其中关于模型表现的描述属于个人体验而非实测结论。

twitter · fujibee · 12月31日 07:52

**「背景：agmsg 是什么」** 推文中反复提到的 agmsg 是 fujibee 自己开发的 CLI 智能体互发消息工具：Claude Code、Codex、Gemini CLI、GitHub Copilot CLI 等通过共享的本地 SQLite 数据库直接互发消息，无需人工中转。它明确不是 MCP 方案——不需要 MCP 服务器或额外运行时，只依赖 bash 和 sqlite3，第三方入门文章也确认了仅用命令行即可完成注册、发送、接收与历史查看。这解释了作者为什么能在 Claude Code、Codex 与 Google 的工具之间串起流程。

**「影响」** 对已经在使用 Claude Code 的开发者来说，OpenAI 的官方插件 codex-plugin-cc 提供了另一条路径：直接在 Claude Code 内部调用 Codex 做代码评审，或把任务委派给它，官方介绍列出三种典型用法——标准 Codex 评审、更严格的对抗式评审，以及让 Codex 做第二遍复核。这意味着跨模型评审可以在不更换现有工作流的前提下加入，而 fujibee 指南中介绍的官方插件接入与评审提示技巧，正是面向这类使用者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://qiita.com/kai_kou/items/ba134628766570226a11">agmsg入门、MCPなしでClaude CodeとCodexを直接会话させる仕组み - Qi...</a></li>
<li><a href="https://github.com/fujibee/agmsg">GitHub - fujibee/agmsg: agmsg lets Claude Code, Codex, Gemini ...</a></li>
<li><a href="https://github.com/openai/codex-plugin-cc">openai/ codex - plugin -cc: Use Codex from Claude Code to review ...</a></li>
<li><a href="https://community.openai.com/t/introducing-codex-plugin-for-claude-code/1378186">Introducing Codex Plugin for Claude Code - Codex - OpenAI ...</a></li>

</ul>
</details>

**标签**: `#ai-coding-agents`, `#developer-tools`, `#code-review`, `#agent-interoperability`, `#community-content`

---

<a id="item-tech-news-16"></a>
### [推文汇总子代理委派实验：8 个系统中 5 个可自行决定是否委派](https://x.com/AIHugoOPS/status/2138543735935734222) ⭐️ 4.0/10

一条推文概括了一项关于编码智能体子代理委派策略的对比：在 8 个被测系统中，有 5 个在可以自由选择是否委派时完成了全部任务，测试基于 4 个 Python 仓库中的 15 个 CI 修复任务。推文给出的具体数字包括：在一个含义不明的配置标签（“Opus 5.5 on black”）下，固定 4 个工作者的任务拆分把平均估算时间从 855 秒降到 387 秒；而在几乎没有可拆分工作、却被要求委派的任务上，Codex CLI 的开销达到 1.5 到 2.9 倍。推文引用 arXiv:2612.41716，但该编号无法从现有材料核实，也没有提供方法、基线或评测框架细节；作者本人说明结果只反映各自模型及其框架的限制。

twitter · AIHugoOPS · 12月31日 07:52

**「什么是子代理委派」** 子代理委派指主编码智能体把任务拆给若干并行运行的子代理或工作进程处理，而不是自己单线完成。推文中提到的 Solo、Spawn 以及固定工作进程数拆分，属于这类策略的不同变体，而“可自由决定是否委派”则指由模型自行判断某项任务是否值得并行化。

**「对使用者的意义」** 对配置编码智能体的团队来说，这条推文指向的操作性结论是委派并非默认更优：按推文所述，在可拆分性很低的工作上强制委派会把成本抬高 1.5 到 2.9 倍，因此不宜对所有任务统一开启并行子代理。但由于论文编号无法核实、缺少基线与评测框架说明，这些数字目前只能视为单条推文的转述，尚不足以作为工具选型或默认配置的依据。

**标签**: `#AI agents`, `#coding agents`, `#subagent delegation`, `#LLM evaluation`, `#developer tooling`

---

<a id="item-tech-news-17"></a>
### [中文社区整理的 AI 游戏开发工具清单：Agent Skill 与引擎 MCP](https://x.com/HelloLillli/status/2138543645699813871) ⭐️ 4.0/10

X 账号 @HelloLillli 发布了一条中文长帖，按「策划流程与 Skill／桌面工作台」「引擎与建模软件 MCP」「引擎与物理底座」「3D 资产、像素特效与本地配乐」「自动试玩验收与 PC 二创」五类，罗列了约二十项面向 AI 编码助手的开源游戏开发资源。帖子的核心主张是：一句话生成的小游戏「玩两下就关了」，真正做游戏要走立项策划 → 选引擎 → 搭核心循环 → 填资产音效 → 试玩验收 → 发布的完整流程，并建议新手先用 Phaser + Playwright 做出一局能在浏览器玩完、可通过自动验收的 2D 小游戏，而不是一次装齐多个引擎和 MCP。需要注意的是，原文所有资源都只以 t.co 短链形式给出，没有仓库名称、版本号或可核对的链接目标，因此帖中给出的具体数字（49 个子角色与 75 套 Skill、跨 12 款引擎的 82 套 Skill、Unity 约 50 项 MCP 工具、Godot 46 个 MCP 工具／120+ 操作、94 套 Blender 美术 Skill、244 种像素特效）以及「Epic 官方开源虚幻引擎 Claude Code 插件」等说法，都无法从所给材料中核实。

twitter · HelloLillli · 12月31日 07:51

**「背景」** 帖中反复出现的两类工具有不同作用：MCP 服务器把引擎或建模软件的编辑器操作暴露给 AI 助手直接调用，Skill 则是加载给编码助手的规则与流程包，二者都不替代开发流程本身。帖子提到的「微软开源 4B 参数图生 3D 模型」对应 Hugging Face 上的 microsoft/TRELLIS.2-4B：参数规模 40 亿，输入单张参考图，输出带 PBR 材质的 3D 网格资产。

**「影响」** 对已有 Unreal 工程的团队，GitHub 上确实存在 EpicGames/unreal-engine-skills-for-claude-code-plugin 仓库，第三方插件目录页给出的安装方式为在 Claude Code 中执行 \`/plugin install unreal-engine-skills-for-claude-code@claude-plugins-official\`。但同名或近似名的项目并非同一实现——例如 DmVergasov 的 Unreal Engine Claude CLI Plugin 是独立开发、标注为实验性且仅面向 Unreal Engine 5.4+ 与 Windows 的编辑器内聊天面板，因此安装前应确认仓库来源，避免装错插件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/microsoft/TRELLIS.2-4B">Image - to - 3 D model . Download, explore files and run it on Hugging Face.</a></li>
<li><a href="https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin">GitHub - EpicGames / unreal - engine -skills-for- claude - code - plugin</a></li>
<li><a href="https://github.com/DmVergasov/Unreal-Engine-Claude-CLI-Plugin">GitHub - DmVergasov/ Unreal - Engine - Claude -CLI- Plugin · GitHub</a></li>
<li><a href="https://www.claudedirectory.org/plugins/unreal-engine-skills-for-claude-code">Install Unreal Engine Skills For Claude Code ... | Claude Directory</a></li>

</ul>
</details>

**标签**: `#ai-game-development`, `#mcp`, `#agent-skills`, `#game-engines`, `#tool-roundups`

---

<a id="item-tech-news-18"></a>
### [美国五机构建议民间机密系统加快迁移至耐量子密码](https://x.com/shigeti47/status/2138543590364328391) ⭐️ 4.0/10

一条日文推文（作者 shigeti47，正文标注由 AI 助手 Codex 生成）转述称，美国国家安全局（NSA）等五个美国政府机构于美国时间 12 月 30 日建议民间保护机密信息的系统，加快从 P-256、Ed25519 等算法迁移到耐量子密码，并称这是在 12 月 2 日联合声明基础上把优先迁移的算法具体化。推文同时指出，比特币交易签名使用的 secp256k1 落在该建议涉及的曲线范围内，但强调声明并未点名 secp256k1，签名能否被实际破解也未获确认。该推文未引用原文、未给出时间表或算法清单，属于二手转述，其核心说法无法从所给材料中核实。

twitter · shigeti47 · 12月31日 07:51

**「背景」** 检索到的 NSA 官网页面显示，该机构于 2026 年 12 月 30 日发布了《USG Follow-Up Joint Statement on Post-Quantum Cryptography》（tool-1-1）。此前有报道称，2026 年 12 月 2 日的一份 NSA 咨询要求国家安全系统的拥有者、运营者与供应商立即加快向耐量子密码迁移，并列出六项优先行动，而该联合声明本身并未点名 secp256k1（tool-1-2）。另有运维方报告，在两次联合声明之后其服务器只接受 TLS 1.3 搭配 X25519MLKEM768 混合方案，原因是所测试的浏览器引擎都拒绝 Ed25519 证书（tool-1-3）。

**「影响」** 对使用 P-256、Ed25519 的系统，运营方需要清点依赖这些曲线的组件并规划迁移路径。就比特币而言，secp256k1 同时支撑传统与 SegWit 地址的 ECDSA 以及 Taproot 地址的 Schnorr 签名（tool-3-1），已有研究给出在 secp256k1 上破解 256 位椭圆曲线离散对数问题的资源估算（tool-3-2），另有分析指出可能出现能破解 secp256k1 但尚不能分解 RSA-2048/RSA-3072 的窗口期，届时已公开暴露的公钥缺乏集中补救机制（tool-3-3）。不过该建议并未点名 secp256k1，比特币是否受影响在推文中也被标注为未确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow-Up Joint Statement on Post - Quantum Cryptography</a></li>
<li><a href="https://cellcog.ai/blog/post-quantum-joint-statement/">Anthropic, OpenAI, Google Urge Fast Post - Quantum Move | CellCog</a></li>
<li><a href="https://p2party.com/blog/post-quantum-tls-on-our-servers/">Post - quantum TLS on our servers, and what stays classical · p 2party</a></li>
<li><a href="https://www.spark.money/research/post-quantum-cryptography-bitcoin-threat">Post-Quantum Cryptography and Bitcoin: How the Quantum Threat ...</a></li>
<li><a href="https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf">Securing Elliptic Curve Cryptocurrencies against Quantum ...</a></li>
<li><a href="https://postquantum.com/post-quantum/bitcoin-quantum-risk-closer-ecc/">Bitcoin&#x27;s Quantum Timeline Is Not RSA&#x27;s Quantum Timeline</a></li>

</ul>
</details>

**标签**: `#post-quantum-cryptography`, `#cryptography`, `#information-security`, `#standards-and-policy`, `#bitcoin`

---

<a id="item-tech-news-19"></a>
### [社媒汇总 Codex 工单：疑静默降级与推理 Token 膨胀](https://x.com/LanzhiAI/status/2138543359203639375) ⭐️ 4.0/10

一篇 12 月 31 日发布的中文社媒帖（@LanzhiAI）汇总了 openai/codex 仓库中 6 张付费用户工单，指控 Codex/ChatGPT Pro 存在静默模型降级、推理 Token 异常膨胀与支持无响应；帖中未给出可核验的原始链接内容，OpenAI 也未在帖中回应，因此这些都属于用户自述报告而非已证实的结论。帖中列举的具体指控包括：Issue \#69748 的模型指纹测试称选择 Astra low 有 99.6% 概率被判定为 GPT-5.6 Luna、选择 Sol high 为 100%，并有客服在 Case \#23733037 中书面确认可能按账号活动临时限制模型但拒绝退款；Issue \#70771 的企业工作区 CLI A/B 探针测试称受影响席位缓存命中为 0、推理 Token 从 95 涨到 1186（帖中另一处表述为 10.9 倍），12 月 28 日更新称 11 个付费席位中已有 6 个受影响。另有 Issue \#69746 称 Pro 用户调用 Astra 音频输入返回 HTTP 400「Audio input is not supported by this model」，客服邮件承认帮助中心写明 Pro 用户具备该能力、但无法提供服务端追踪；Issue \#70449 称在最高档位下发送纯文本「Hello.」被判违反使用政策，换用 Luna 则正常。

twitter · LanzhiAI · 12月31日 07:50

**「工单是否真实存在」** 帖中引用的工单确实存在于公开的 openai/codex 仓库：\#69748 的内容称 GPT-6.3 Astra 在 \#69589（Persistent 模式）之后被账号级路由到 GPT-5.6 Luna，并附有「3/3 探针被判定最接近 gpt-5.6-luna」的测试记录。仓库中还有同类报告，例如 \#70670 称在 Codex App 中选择 GPT-6.3 Astra Max 时后端静默降级为更弱的 gpt-5.6-luna、却仍按 Astra 计量计费，\#69123 称两套独立的模型指纹工具（Dubias 与 ModelTrace）在多个会话中均返回 100% gpt-5.6-luna。这些仍是用户自行提交的报告，不构成对 OpenAI 后台行为的独立验证。

**「付费用户可以做什么」** 对付费用户来说，界面显示的模型名不能作为后端真实模型的依据：帖中给出的自查思路是在相同提示词下比对缓存命中、推理 Token 数与响应耗时，若出现缓存全部未命中、推理 Token 成倍增长、耗时明显拉长，即提示请求被分流到了异常节点。若要走退款，OpenAI 的退款资格与申请流程取决于订阅计划与购买渠道，通过 Apple App Store 购买的需直接向 Apple 申请，网页、Google Play 或自助式 Business 购买则按其帮助文档的流程处理。另据 TechRepublic 报道，OpenAI 自 2026 年 12 月起让 ChatGPT 与 Codex 共享用量额度，因此异常的推理 Token 消耗会落在同一份额度上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/69748">Codex subscription models appear to be silently routed to...</a></li>
<li><a href="https://github.com/openai/codex/issues/70670">[Deceptive Model Routing / Billing Mismatch] Billed as gpt - 6 . 3 - astra ...</a></li>
<li><a href="https://github.com/openai/codex/issues/69123">[BLATANT SCAM] 5 x Codex silently downgrades BOTH...</a></li>
<li><a href="https://www.techrepublic.com/article/news-chatgpt-codex-shared-usage-limits/">ChatGPT and Codex Will Share Usage Limits in December — Which ...</a></li>
<li><a href="https://help.openai.com/en/articles/7232895-how-do-i-request-a-refund-for-my-chatgpt-subscription">How do I request a refund for my ChatGPT subscription?</a></li>

</ul>
</details>

**标签**: `#ai-coding-tools`, `#llm-reliability`, `#vendor-transparency`, `#user-reports`, `#billing-practices`

---

<a id="item-tech-news-20"></a>
### [Qwen 称 Qwen-Audio-4-TTS 登顶 Speech Arena 英文榜](https://x.com/Alibaba_Qwen/status/2138474505819578682) ⭐️ 3.0/10

阿里巴巴通义千问团队在 12 月 31 日的推文中称，其 Qwen-Audio-4-TTS 模型在 Artificial Analysis 的 Speech Arena 两个英文榜单上均排名第一，并且已面向全球开放使用。推文没有给出任何技术细节：既未说明模型架构、训练方式、延迟或音质指标，也没有提供许可证、API 与定价信息或榜单排名的具体依据。因此“双榜第一”目前只是厂商自述，尚无独立验证。

twitter · Alibaba\_Qwen · 12月31日 03:17

**「Speech Arena 榜单与同系列模型」** Speech Arena 是 Artificial Analysis 运营的语音模型对比榜单，其中的 Provider Voice Arena Leaderboard 用各家服务商自己的原生音色来比较 TTS 模型。同站的模型列表在 12 月 30 日收录了同系列的 Qwen-Audio-4-ASR，并标注该模型没有公开可用的 API。

**「选型前需自行核对榜单与接口」** 对准备接入的开发者而言，这条推文提供的可判断信息有限：Speech Arena 的名次来自听众在试听至少 3 秒音频后投票表达的偏好，反映的是主观听感倾向，而非客观音质、延迟或成本指标；另有第三方榜单汇总称 Artificial Analysis Speech Arena 的榜首为 Inworld TTS 1 Max（ELO 1,162）。因此在实际选型前，应直接核对榜单当前页面和官方 API 文档，而不是仅凭这条推文下结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice">Text to Speech Leaderboard - Top AI Speech ... | Artificial Analysis</a></li>
<li><a href="https://artificialanalysis.ai/">AI Model &amp; API Providers Analysis | Artificial Analysis</a></li>
<li><a href="https://artificialanalysis.ai/text-to-speech/arena">Speech Arena - Top AI Speech Models | Artificial Analysis</a></li>
<li><a href="https://awesomeagents.ai/leaderboards/ai-voice-speech-leaderboard/">AI Voice and Speech Leaderboard : TTS and STT... | Awesome Agents</a></li>

</ul>
</details>

**标签**: `#text-to-speech`, `#speech-synthesis`, `#alibaba-qwen`, `#ai-model-release`, `#product-announcement`

---
{% endraw %}
