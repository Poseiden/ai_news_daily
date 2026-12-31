---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 229 条内容中筛选出 20 条重要资讯。

---

**科技新闻**
1. [Qwen 发布 Qwen-Audio-4 系列：全双工实时语音、153 语种识别与 138 语种合成](#item-tech-news-1) ⭐️ 7.0/10
2. [Unsloth Creative Studio 开源发布：语音生图门槛低，视频模型吃内存](#item-tech-news-2) ⭐️ 6.0/10
3. [Atomic MICRO：583 KB 辅助网络预测 MoE 专家联合跳过，作者称 RTX 4090 解码提速约 51%](#item-tech-news-3) ⭐️ 5.0/10
4. [中国电信开源 Xing4.1-Flash：285B MoE，称由 8192 张升腾 910C 训练](#item-tech-news-4) ⭐️ 5.0/10
5. [七牛每日 1 亿 Token 延期至 1 月 31 日，LLaDA3.0-Air-Preview 与 MiniCPM-o 5.5 开放权重](#item-tech-news-5) ⭐️ 5.0/10
6. [网帖称 Claude 桌面版暗藏设备扫描模块，细节尚无一手证据](#item-tech-news-6) ⭐️ 5.0/10
7. [H3 Vanish Anything：620MB 免费 LoRA，一句话删掉视频里的物体](#item-tech-news-7) ⭐️ 5.0/10
8. [推文总结 MiniMax M4 长上下文方案：稀疏注意力加 SSD 缓存卸载](#item-tech-news-8) ⭐️ 5.0/10
9. [ComfyUI 换人两遍采样：低分辨率锁脸、低重绘放大](#item-tech-news-9) ⭐️ 5.0/10
10. [Muse-Glimmer-1.5-30B 三档量化在 Mac Studio M5 Ultra 上的自测报告](#item-tech-news-10) ⭐️ 5.0/10
11. [小红书 Dots Studio 发布 RealCodeBench：逐轮评分的编码智能体基准](#item-tech-news-11) ⭐️ 5.0/10
12. [阿里 Qwen-Image-3.5 发布：主打局部多轮编辑与透明 PNG 输出](#item-tech-news-12) ⭐️ 4.0/10
13. [AI 短剧 2026 年终盘点：成本骤降，盈亏平衡率仅 1.3%](#item-tech-news-13) ⭐️ 4.0/10
14. [Kling 4.5 Preview：第三方测评者对国产视频模型的口碑汇总](#item-tech-news-14) ⭐️ 4.0/10
15. [网帖转述 MiniMax MGraph 论文：看似最快的 GPU 其实拖慢集群 1432 毫秒](#item-tech-news-15) ⭐️ 4.0/10
16. [推文称四台 DGX Spark 无交换机环形组网本地运行 DeepSeek-V4.1-Flash](#item-tech-news-16) ⭐️ 4.0/10
17. [预印本关注编码智能体的运行间方差与 harness 可恢复空间](#item-tech-news-17) ⭐️ 4.0/10
18. [开发者发布 DeepMind MemOrch 论文的记忆编排实现](#item-tech-news-18) ⭐️ 4.0/10
19. [开发者报告：Codex 默认沙箱屏蔽本地端口，测试启动服务即失败](#item-tech-news-19) ⭐️ 4.0/10
20. [社区清单罗列 13 个 Claude Code / Codex 扩展工具](#item-tech-news-20) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Qwen 发布 Qwen-Audio-4 系列：全双工实时语音、153 语种识别与 138 语种合成](https://x.com/Alibaba_Qwen/status/2138470285439598687) ⭐️ 7.0/10

阿里通义千问团队于 12 月 31 日发布 Qwen-Audio-4 系列，包含三个专用模型：Live 是原生全双工模型，可同时听与说，并让对话与任务执行并行运行；ASR 支持 153 种语言的识别，带实时说话人分离、视觉上下文和可控文本规整；TTS 支持 138 种语言的语音生成，可独立控制音色与说话风格。官方帖子称三个模型"现已可用"并附上了各自的链接，但没有展开具体入口，也未公布基准测试、架构细节或许可条款。因此其中关于识别准确率、交互延迟与合成质量的说法目前仍属厂商自述，尚无独立验证。

twitter · Alibaba\_Qwen · 12月31日 03:00

**「背景：全双工与串联式语音链路」** 多数语音产品把识别、对话与合成拆成 ASR→LLM→TTS 的串联流水线，模型通常要等用户说完才能回应，打断和并行处理较难实现；"全双工"则指模型能在说话的同时继续听。据第三方报道，Qwen-Audio-4 的 Live、ASR、TTS 通过托管 API 提供，其中 Live 的定价为每分钟 0.039 美元（tool-2-1）。另有报道称阿里方面称其 TTS 在 Artificial Analysis 的语音合成与语音克隆榜单上排名第一，这属于厂商自述而非独立评测结论（tool-2-3）。

**「对开发者的意义」** 对正在构建语音智能体的团队而言，这次发布提供了原生全双工这一条可选技术路线，而不必只依赖串联式流水线；但由于官方发布内容没有给出基准数据、架构说明和许可条款，落地前应在自有音频上分别评测识别准确率、对话延迟与合成质量，并核实调用成本与授权条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.marktechpost.com/2026/12/31/qwen-audio-4-live-asr-tts/">Alibaba Qwen Releases Qwen-Audio-4 Live, ASR and TTS Voice ...</a></li>
<li><a href="https://www.knowflowhub.com/en/content/news/2026-12-31/qwen-audio-4-live-tts-asr-launch-2026-12-30">Alibaba releases Qwen-Audio-4 speech models: full-duplex Live ...</a></li>

</ul>
</details>

**标签**: `#speech-ai`, `#model-release`, `#multimodal`, `#asr-and-tts`, `#voice-agents`

---

<a id="item-tech-news-2"></a>
### [Unsloth Creative Studio 开源发布：语音生图门槛低，视频模型吃内存](https://x.com/x_pastor_x/status/2138598461746577415) ⭐️ 6.0/10

Unsloth 在 2026 年 12 月 30 日随 v0.1.944-beta 发布开源离线的 Creative Studio，Mac、Windows、Linux 全平台可用，把生图、语音、视频生成收进同一套界面，并提供 OpenAI 兼容 API。发帖者逐条对照官方模型文档后指出，官方并未给出统一的最低配置：PocketTTS 与 Kokoro-82M 完全离线、连显卡都不需要，FLUX.3 在 24GB 以上显存可跑 Fast FP8，12–16GB 显存、16GB 以上内存的 Mac 或纯 CPU 可跑 GGUF（UD-Q4\_K\_XL），8GB 及以下显存则需降到 UD-Q3/UD-Q2 并关闭 enhancer。视频是门槛最高的一块：MiniMax-H3 仅下载就要约 53GB，官方虽写着最低 8GB 以上 N 卡，但 Linux 上 12–16GB 显存仍需约 40GB 空闲内存（官方建议整机 64GB），Windows 即使 24GB 以上显存也要约 40GB 空闲内存，LTX-2.5 开 Low VRAM 后峰值仍需 24GB 以上显存配 44–50GB 内存；官方给出的参考速度是在 RTX 5060 Ti 限 12GB 下生成 5.2 秒 864×480、20 步视频，Fast FP8 约 2.7 分钟、Q3 量化约 7.5 分钟。帖中数字均转述自官方文档，作者未做独立实测；此外视频仅支持 Apple Silicon、Intel Mac 不支持，而仓库 FAQ 标注的是 Apache 2.0 + AGPL-3.0 双许可、Studio 前端源码头标为 AGPL-3.0-only，与创意页“免费开源”的表述并不完全一致。

twitter · x\_pastor\_x · 12月31日 11:29

**「为什么 GGUF 决定配置档位」** 按帖中转述的说明，Creative Studio 的 Windows 与 Linux 安装默认不再下载 PyTorch，聊天、图像、视频和音频都直接跑 GGUF 格式的量化模型，只有点击 Train for LoRAs 时才会拉取 PyTorch。GGUF 通过 Q2/Q3/Q4、FP8 等不同档位，在显存占用与生成质量之间做取舍，这也是同一套界面能给生图列出多档配置、而视频模型因权重规模过大只能靠系统内存兜底的原因。

**「下载前先核对内存与磁盘」** 对打算本地跑视频生成的人，帖中最实际的结论是先确认内存和磁盘再拉模型：MiniMax-H3 需要约 53GB 下载空间和 40GB 以上空闲内存，Intel Mac 用户则完全用不了视频功能；相比之下语音和生图在现有消费级显卡甚至纯 CPU 上就具备可行性。

**标签**: `#unsloth`, `#local-ai`, `#open-source`, `#generative-media`, `#hardware-requirements`

---

<a id="item-tech-news-3"></a>
### [Atomic MICRO：583 KB 辅助网络预测 MoE 专家联合跳过，作者称 RTX 4090 解码提速约 51%](https://x.com/atomic_chat_dev/status/2138578170420793659) ⭐️ 5.0/10

开发者账号 atomic\_chat\_dev 称，其 Atomic Engine 在 RTX 4090 上跑 DeepSeek V4.1 Flash 1214 时，靠一个仅 583 KB 的辅助网络 Atomic MICRO 来预测「同时跳过多个被路由到的专家」对 MoE 层输出的影响，从而跳过 VRAM、内存或 SSD 上的权重读取。按作者描述，该网络在 64 万个 token-层样本上训练，推理时接收 5120 维隐状态的 256 值摘要、层 ID 以及 6 个专家 ID 与路由权重，一次前向预测 6 个贡献值和 15 个两两交互项，据此给全部 62 种「至少丢一个、至少留一个」的丢弃组合打分，再由 B40 阈值决定实际跳过数量。作者自测的预热解码数据显示，从 Full 模式切到 MICRO B40 后，RTX 4090 从 32.87 提升到 49.69 tok/s（+51.2%），RTX 5090 从 37.64 到 56.79 tok/s（+50.9%）；这些是高内存配置下的独立测试，与推文标题所称「20 tok/s、快 45%」的原始 4090 演示（64 GiB 内存上限）并非同一配置。所有数字均为作者自述，尚无论文、基准方法或第三方复现；作者也承认 12 组输出逐 token 对比中零个完全一致，而 1000 道 MMLU-Pro 与 164 道 Python 题的质量评测结果留待下一篇发布。

twitter · atomic\_chat\_dev · 12月31日 10:09

**「背景」** DeepSeek-V4.1-Flash 被官方介绍为新架构家族中最小的模型，主打更强能力、更快推理与更高吞吐（tool-2-1）；第三方资料称它是拥有 5520 亿骨干参数、支持最长百万 token 上下文的多模态 MoE 模型（tool-2-3），架构解析则把 12 月 14 日检查点描述为 20 层因果编码器加 20 层解码器（tool-2-2）。这样的规模无法装进 24 GB 显存，这正是该演示必须把专家权重放到内存和 SSD 上、并试图跳过部分读取的原因。

**「对使用者的意义」** 对本地推理实践者而言，这类「学习式联合丢弃」换来的是速度而非等价输出：作者自己的逐 token 对比显示 12 组输出无一完全一致，跳过比例又由 B40 阈值控制、逐 token 浮动，因此需要按任务自行权衡阈值与可接受偏差，在质量数据公布前不宜用于对输出敏感的场合。消费级 GPU 上的 MoE 专家卸载、缓存与替换本身已是活跃研究方向（tool-3-1、tool-3-2），该方案能否被复用，还取决于作者是否放出可复现的基准细节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.deepseek.com/en/news/deepseek-v4-1-flash/">DeepSeek | Introducing DeepSeek-V4.1-Flash: smarter, faster ...</a></li>
<li><a href="https://sebastianraschka.com/llm-architecture-gallery/models/deepseek-v4-1-flash-1214/">DeepSeek-V4.1-Flash-1214 Architecture | Sebastian Raschka, PhD</a></li>
<li><a href="https://developers.cloudflare.com/workers-ai/models/deepseek-v4.1-flash-1214/">deepseek-v4.1-flash-1214 - Cloudflare Docs</a></li>
<li><a href="https://arxiv.org/pdf/2412.14219">A Survey on Inference Optimization Techniques for Mixture of ...</a></li>
<li><a href="https://www.researchgate.net/publication/415292564_Which_Expert_Misses_Are_Worth_Waiting_For_Substitution_and_Caching_for_Mixture-of-Experts_Inference_on_a_Consumer_GPU">(PDF) Which Expert Misses Are Worth Waiting For? Substitution and...</a></li>

</ul>
</details>

**标签**: `#mixture-of-experts`, `#inference-optimization`, `#local-llm`, `#gpu-hardware`, `#model-compression`

---

<a id="item-tech-news-4"></a>
### [中国电信开源 Xing4.1-Flash：285B MoE，称由 8192 张升腾 910C 训练](https://x.com/Dlife2026/status/2138601974748918192) ⭐️ 5.0/10

一条社交媒体帖子称，中国电信已在 Hugging Face 放出 Xing4.1-Flash 权重：总参数 285B、单次激活 17B 的 MoE 模型，原生支持 1M 上下文，采用 Apache 2.0 许可，训练使用了 8,192 张升腾 910C 加速卡。帖子给出的 SWE-Bench ProMax 成绩 65.6 属厂商自测口径，作者本人也提示与 DeepSeek-V4.1-Flash（56）、GLM-5.3（61.8）的对比不宜当作定论。部署方面，帖子称 BF16 权重约 572GB，需要 8×80GB 显卡。需要注意的是，这些信息来自单一未经验证的账号，模型链接被放在评论区而非正文，且没有附技术报告或独立评测。

twitter · Dlife2026 · 12月31日 11:43

**「相关背景」** 据腾讯新闻报道，中国电信人工智能科技（北京）有限公司星辰 AGI 实验室于 12 月 30 日开源了星辰语义大模型 Xing4.1-Flash，主打智能体与编程场景，权重采用 Apache-2.0 许可。天翼 AI 开放平台的产品页把同规格的 Xing4.1-Preview 描述为总参数 285B、单次激活 17B 的稀疏 MoE 架构，原生支持 1M 上下文，面向文档处理、数据分析、智能体任务执行与代码生成。另有知乎讨论帖称，该模型从预训练到后训练全程运行在 8,192 张华为升腾 910C 芯片与升思 MindSpore 框架上，未使用英伟达 GPU。

**「对使用者的实际影响」** 对考虑私有化部署的团队，帖子给出的门槛是 BF16 权重约 572GB、需要 8×80GB 显卡的整机配置，普通工作站难以承载。同时，SWE-Bench ProMax 65.6 是厂商自测结果，在独立复现或第三方榜单数据出现之前，不宜直接用于与 DeepSeek、GLM 等模型的选型对比。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261231A0DDYI00">中国电信开源285B大模型Xing4.1-Flash，全程国产算力训练</a></li>
<li><a href="https://www.teleai.com.cn/product/Xing4-1-Preview">Xing4.1-Preview-天翼AI开放平台-中国电信</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/2110288376964370764">如何评价中国电信使用8192张升腾910C训出285B开源大模型Xing4.1-Previ...</a></li>

</ul>
</details>

**标签**: `#open-source-ai`, `#model-release`, `#china-ai`, `#ai-hardware`, `#llm-benchmarks`

---

<a id="item-tech-news-5"></a>
### [七牛每日 1 亿 Token 延期至 1 月 31 日，LLaDA3.0-Air-Preview 与 MiniCPM-o 5.5 开放权重](https://x.com/jshuai1108/status/2138601800098099440) ⭐️ 5.0/10

开发者 @jshuai1108 在 12 月 31 日的晚间资源整理中更正了前几天的说法：七牛 Conatus 官方活动页已把结束时间改为 2027 年 1 月 31 日 23:59，实名用户每日 1 亿免费 Token 不会在当天停调；额度每日 00:00 重置、不结转，用完后请求直接被拒绝而不扣账户余额，单笔充值超过 100 元可升到每日 10 亿，但底层模型未公开。同一帖列出腾讯 WorkBuddy 将 DeepSeek-V4.1-Flash 与 GLM-5.3-Flash 限免至 1 月 14 日（Hy4.1 flash 延至 1 月 31 日），并提醒每日额度数官方未公布、免费只覆盖客户端内置模型而非自备 API Key；OpenRouter 复核后仍有 12 个免费文本模型在架，限速 20 次/分钟、50 次/天，历史充值满 10 美元可升至 1000 次/天，部分免费端点可能用用户 prompt 训练。模型侧，蚂蚁 LLaDA3.0-Air-Preview（12 月 30 日公开权重、MIT）是 124B 总参/5.5B 激活、块扩散起草加自回归验证的视觉语言模型，官方自报通用任务 3.27 倍加速，但权重约 233GiB、需 4 张 BF16 GPU 与专用 SGLang 分支，且无托管 API 和量化版；面壁 MiniCPM-o 5.5（12 月 29 日宣布、Apache-2.0）是 35B-A3B 全双工全模态模型，BF16 约 71.9GB，另有约 21.2GB 的 GGUF Q4\_K\_M 等量化。帖中还收录了像素画工具 Wet Pixels v0.2.0-alpha.1（MIT，Godot 4.8 实时光照与天气为实验功能）和浏览器端离线语音识别 warp-stt（16.9MB、支持 7 种语言、不支持中文），并提示 TokenHub、Replit/Lovable/蚂蚁 DTMaaS 等今晚收口，硅基流动旧 Key 于 1 月 1 日失效、Sybil 全模型更新于 1 月 2 日 01:00 结束。

twitter · jshuai1108 · 12月31日 11:42

**「背景」** 帖中提到的 LLaDA 3.0-Air-Preview 并非全新架构：其模型卡说明它构建于 inclusionAI（蚂蚁）以 MIT 许可开放的 Ling-3.2-Air 之上，后者是 124B-A5.5B 的 MoE 模型，采用 KDA 与 Gated MLA 混合注意力。这解释了帖中“124B 总参/5.5B 激活”这一参数规模的来源，也说明该预览版是在既有 Ling 系列基座上试验块扩散式生成。

**「影响」** 对想自建实时语音/视觉助手的团队，MiniCPM-o 5.5 的权重与代码以 Apache License 2.0 发布，商用与二次分发不存在许可障碍；该模型被定位为面向实时全双工交互的全模态智能体，可同时观察摄像头或屏幕、聆听、回应并调用工具而不打断对话。但按帖中说明，其评测分数均为官方自报、未经独立复现，全双工链路也需自行搭建，因此实际可用性仍需在部署侧自行验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview">inclusionAI/ LLaDA 3 . 0 - Air - Preview · Hugging Face</a></li>
<li><a href="https://help.apiyi.com/ling-3-2-air-open-source-office-coding.html">蚂 蚁 Ling-3.2- air ... - Apiyi.com Blog</a></li>
<li><a href="https://huggingface.co/openbmb/MiniCPM-o-5_5">openbmb/ MiniCPM - o - 5 _ 5 · Hugging Face</a></li>
<li><a href="https://www.youtube.com/watch?v=bYAac0MZXus">MiniCPM - o 5 . 5 умеет видеть, говорить и работать... - YouTube</a></li>

</ul>
</details>

**标签**: `#open-source-models`, `#free-llm-quotas`, `#multimodal-ai`, `#diffusion-language-models`, `#resource-roundup`

---

<a id="item-tech-news-6"></a>
### [网帖称 Claude 桌面版暗藏设备扫描模块，细节尚无一手证据](https://x.com/universe2048/status/2138599747141489045) ⭐️ 5.0/10

一篇 12 月 31 日发布的中文 X 帖子声称，Anthropic 在 12 月 15 日至 27 日期间向 Claude 桌面版推送了一个名为 Umber Finch 的加密模块，未事先告知用户，覆盖不到 10% 的个人账号；帖中称该模块执行了 153 项系统查询、收集 136 个字段，涉及硬件、网络配置、安全软件、监听中的 TCP 端口、代理软件标签以及键盘和鼠标的活动次数。帖子把这一发现归于一位名为 Wild Variable 的中国开发者在 GitHub 项目 LiteLoaderCC 中发布的分析报告，并转述 Anthropic 的回应称未读取对话内容、未记录具体按键，但承认代码「超出了测试所需」、具备读取部分其声称未收集数据的能力，且手机 App 中存在类似代码。需要强调的是，帖内没有附上可核查的模块代码、原始报告链接或复现方法，正文还在中途被截断，因此上述模块名称、具体数字与厂商回应目前都只能视为未经证实的转述，而非已确认的事实。

twitter · universe2048 · 12月31日 11:34

**「背景：客户端遥测与旧例」** 客户端遥测与设备指纹在桌面软件中并不罕见，厂商通常以反欺诈、打击批量注册为由说明，争议焦点一般在于采集范围是否超出公开声明、是否事先告知用户、以及是否存在可复核的技术证据。该帖的比较对象是微信 Windows 版的 wcprobe.dll——帖中称其有 113 项检查维度、早在 2020 年就有人做过逆向分析且始终没有官方说明——以及 2021 年 1 月 PC 版 QQ 被曝光读取浏览器全部历史记录、腾讯以「用于对抗恶意登录」为由承认此事的旧例。

**「对用户意味着什么」** 如果帖中描述的情况属实，受影响的是 Claude 桌面版的个人用户，尤其是被纳入所谓 10% 覆盖范围的那部分账号；但在拿到可核查的模块代码、原始分析报告或 Anthropic 的正式说明之前，用户既无法确认实际采集范围，也无法判断自己的账号是否受影响。因此现阶段可做的核对是查阅官方说明页与客户端版本变更记录，而不是转发帖中的 153 项查询、136 个字段等具体数字。

**标签**: `#ai-industry`, `#client-telemetry`, `#privacy`, `#reverse-engineering`, `#anthropic`

---

<a id="item-tech-news-7"></a>
### [H3 Vanish Anything：620MB 免费 LoRA，一句话删掉视频里的物体](https://x.com/adeansjjjjjj/status/2138598682354147692) ⭐️ 5.0/10

一个名为 H3 Vanish Anything 的免费 LoRA（约 620MB）安装在 MiniMax H3 参考模型上、在 ComfyUI 中运行，用户只需写一句 “Remove the sparks” 这样的英文提示，就能从视频里删掉人、狗和牵引绳、绳索、红烟、雪、灰尘、气泡等对象，无需绘制蒙版。使用步骤是：把权重放进 ComfyUI 的 loras 目录、加载作者提供的工作流 JSON，然后写 “Remove the 加对象名”，强度先用 1.6，浓烟大雪可用 2.0 但删除会更狠、可能多删。作者同时提示：删除后露出的背景是 AI 编出来的、不是真实底板，因此不适合新闻或证据类素材；作者只在 96GB 显存的显卡上测试过，小显存卡没有数据，许可证还排除了欧盟、英国、韩国和美国。模型发布在 Hugging Face 的 subash/H3-Vanish-Anything。

twitter · adeansjjjjjj · 12月31日 11:30

**「背景」** MiniMax H3 是 MiniMax 的第三代视频模型，也是该公司首个开放权重的版本，ComfyUI 已原生支持其文生视频、图生视频和参考生视频工作流（tool-2-2、tool-2-1）。据 ComfyUI-Wiki 报道，subash 于 2026 年 12 月 27 日发布了这个适配器，附带 ComfyUI 工作流和 14 段前后对比示例（tool-1-1）；其 Hugging Face 说明页同样写明无需绘制蒙版、也无需提供干净的首帧（tool-1-2）。

**「实际影响」** 对做后期和特效的用户来说，物体移除可以从逐帧抠图、描蒙版改成写一句提示词，但代价是画面被改写：补出的背景是生成的，这类结果不能当作新闻或需要举证的素材使用。许可证排除欧盟、英国、韩国和美国，意味着这些地区的用户无法按该许可使用；显存需求也只在 96GB 卡上验证过，小显存用户目前还没有可用的实测数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://comfyui-wiki.com/en/news/2026-12-27-h3-vanish-anything">H3 Vanish Anything LoRA: Remove Named Objects From Video</a></li>
<li><a href="https://huggingface.co/subash/H3-Vanish-Anything/blob/main/README.md">README.md · subash/H3-Vanish-Anything at main - Hugging Face</a></li>
<li><a href="https://docs.comfy.org/tutorials/video/minimax/minimax-h3">MiniMax H 3 in ComfyUI : Open - Weights Video Generation - ComfyUI</a></li>
<li><a href="https://blog.comfy.org/p/minimax-h3-day-0-support-in-comfyui">MiniMax H 3 Day-0 Support in ComfyUI : Open Weights , Native Audio...</a></li>

</ul>
</details>

**标签**: `#generative-ai`, `#video-generation`, `#lora`, `#comfyui`, `#open-source-models`

---

<a id="item-tech-news-8"></a>
### [推文总结 MiniMax M4 长上下文方案：稀疏注意力加 SSD 缓存卸载](https://x.com/GithubProjects/status/2138598631594971486) ⭐️ 5.0/10

账号 @GithubProjects 发布的一条推文总结了 MiniMax M4 面向长上下文的推理方案：其稀疏注意力机制 MSA2 据称把每个 token 所需的 KV 缓存降到上一版本的四分之一；服务端的 MFlashKV 则将大部分缓存移到 SSD，并提前两层识别出所需数据块，使其在 GPU 处理其他任务时并行加载。推文同时称 M4 是 2.74 万亿参数、原生多模态的 MoE 模型，每 token 激活 660 亿参数，并支持可调推理深度。这些说法均出自社交媒体总结，未附论文、模型卡或基准测试链接，具体数字无法从现有材料核实。

twitter · GithubProjects · 12月31日 11:30

**「为什么 KV 缓存是长上下文的瓶颈」** KV 缓存是注意力推理时为已生成上下文保存的键值张量，会随会话长度持续增长，在百万 token 级别的任务中很容易超出 GPU 显存容量。把缓存下沉到 SSD 并做预取，是用存储读取带宽换取显存空间的一种做法，其可行性取决于预取能否与 GPU 计算重叠。

**「对部署与评估的影响」** 推文指出该方案主要面向源码、文档、截图和测试结果在多轮迭代中不断累积的长任务；若相关机制属实，这类工作负载的容量规划瓶颈会从显存转向 SSD 容量与读取带宽。但在官方论文或模型卡公布、并给出可复现的基准之前，不宜仅凭这条推文中的参数与缓存比例做部署决策。

**标签**: `#llm-inference`, `#long-context`, `#kv-cache`, `#mixture-of-experts`, `#ai-infrastructure`

---

<a id="item-tech-news-9"></a>
### [ComfyUI 换人两遍采样：低分辨率锁脸、低重绘放大](https://x.com/orangercat/status/2138597967494074762) ⭐️ 5.0/10

12 月 30 日，@orangercat 转述并拆解了饭局（@fanju\_ai）的一条 ComfyUI 换人实测帖：把原片齐刘海改成中分低盘发、保留浅冰蓝缎面吊带裙，该帖显示 1.2M 浏览、25K 赞。真正可复用的是两遍采样的分工——第一遍 0.55 MP、396 帧，character\_swap 1.05，叠加写实人像去油 LoRA 0.35，并用单张大脸图强锁脸先把身份定住，让去齐刘海不回弹；第二遍用 3D Latent 放大到 1.4 MP（896×1632），euler 6 步、重绘压到 0.25、character\_swap 降到 0.55，只补细节而不改写已经定好的脸和发型。作者称本机 RTX 5090 配 ComfyUI（MiniMax H3、Mie-Tela）第一遍 16.5 秒、第二遍约 10 分钟，但这是自述结果，没有独立复测，换显卡、素材或 ComfyUI 版本未必一致。

twitter · orangercat · 12月31日 11:27

**「背景」** 这条内容描述的两遍做法，本质是把“定身份”和“补细节”拆成两步：第一遍在较低分辨率上用较高的 character\_swap 权重加人脸参考把人物特征固定，第二遍用潜空间放大配低重绘只提升分辨率与细节。它属于社区工作流拆解，而非新的模型或版本发布，原帖本身也是一次实测记录。

**「对复现者的意义」** 对想照着做的人，可迁移的是参数分工而不是耗时数字。公开的 ComfyUI 潜空间放大工作流文档同样要求 latent upscale 保持较低的重绘值（该 README 以 20 步为例给出 3–5 步、约合 0.6–0.7 denoise 的范围），可见低重绘是这类流程的通用约束，本例压到 0.25 属于更保守的取值；另一方面，同一 MiniMax H3 换人流程已有教程宣称可在 10 GB RTX 3080 上分步搭建，因此 16.5 秒与约 10 分钟只应视为 RTX 5090 上的个例，换卡、换素材或换 ComfyUI 版本都需要重新计时。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/cubiq/ComfyUI_Workflows/blob/main/upscale/README.md">ComfyUI _ Workflows / upscale /README.md at main...</a></li>
<li><a href="https://www.youtube.com/watch?v=kO0g-Rd2Wdo">ComfyUI Character Swap Tutorial: Viggle Remake, akatz... - YouTube</a></li>

</ul>
</details>

**标签**: `#ComfyUI`, `#generative AI`, `#diffusion models`, `#character consistency`, `#AI workflow tooling`

---

<a id="item-tech-news-10"></a>
### [Muse-Glimmer-1.5-30B 三档量化在 Mac Studio M5 Ultra 上的自测报告](https://x.com/arturpojarkov/status/2138570726240137724) ⭐️ 5.0/10

开发者 @arturpojarkov 在 X 上发布线程，称在单台 256GB Mac Studio M5 Ultra 上跑通了基于 Blackfrost AI「DERISKED」权重的 Muse-Glimmer-1.5-30B，并给出三档量化：MGQ8（27.84 GiB，对 BF16 保真度 99.96%，KL 0.00038）、MGQ6-Ultra-Slim（22.31 GiB，99.65%）、MGQ5-Ultra（19.27 GiB，99.19%），三档在 32 条留出提示上均为 32/32 top-1 一致，KL 为全词表 FP64 对 BF16 的差异。量化配方包括 512 块 Hadamard 旋转（RHT-512）加逐通道 W8A8/W4A8 以匹配 M5 的 NAX 张量单元（int8×int8 / int8×int4）；MGQ8 用 α≤0.15 的 SmoothQuant 式 norm folding 把 KL 从 0.00052 降到 0.00038，MGQ6/5 则用 174 块 knock-out 敏感度扫描决定哪些层保留 8 位（全部 o\_proj、深层 mlp.down、最热的 MLP），其余走自研 GPTQ（Babai-GPTQ + 8 轮 Hessian 坐标下降 + QEP + RMS 无偏 scale）。推理引擎不依赖 MLX/PyTorch，用 C++20/Obj-C++ 与原生 Metal 4 着色器实现，配 DFlash-2 草稿模型（32 节点树）、INT8 全注意力 KV 与融合 tile-argmax LM head；作者当天在空闲 M5 Ultra 上测得 MGQ8 预填充 2K 为 3,680 tok/s、16K 冷启动 3,313 tok/s，C=1 单步 44.0 ms，C=64 解码 1,262 tok/s。代码、量化器与质量门以 MIT 协议开放，但所有数字均为作者自测、尚无第三方复现，模型与产物的命名也无法从现有材料中核实。

twitter · arturpojarkov · 12月31日 09:39

**「背景」** 量化是把模型权重从 BF16 压到更低比特以省内存并提速，代价是输出分布偏离原模型，常用 KL 散度衡量偏离程度；Hadamard 旋转、SmoothQuant 式 norm folding 与 GPTQ 都是常见的量化补偿手段，用来在低比特下尽量保住精度。作者强调的「纯 Metal 引擎」指不依赖 MLX 或 PyTorch，直接用 C++20/Obj-C++ 与 Metal 4 着色器在 Apple GPU 上完成推理，因此其性能与 M5 的张量单元指令支持直接相关。

**「影响」** 这些数字目前只能当作单一作者的自测参考：线程仅在一台空闲的 M5 Ultra 256GB 上测量，未给出其他 Apple 芯片机型的数据，而同类原生 Metal 路线的公开项目显示跨代硬件支持仍在完善——Inferrax 用 Rust 加原生 Metal Shading Language（含 Metal 4.1 NAX 张量 matmul2d）为 Apple Silicon 提供推理服务，但其 M1–M4 硬件覆盖仍在加固，Metal 4.0/3.2 回退路径主要靠社区 M2 Pro 报告验证。打算在 M1–M4 机器上复现的用户不宜直接套用这些吞吐数字，可先等第三方复现，或参照已有的第三方 M5 Ultra（80 核、256GB）基准页面做横向对照。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/erfanzar/inferrax">GitHub - erfanzar/inferrax: Independent Rust + Metal 4 .1 LLM inference...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51022963">Show HN: Inferrax – Rust and Metal 4 .1 LLM engine... | Hacker News</a></li>
<li><a href="https://omlx.ai/benchmarks/performance/u3lh7gvn">Qwen 4 -35B-A3B-oQ8e-mtp on M 5 Ultra (80c) — oMLX Benchmark</a></li>

</ul>
</details>

**标签**: `#model-quantization`, `#local-llm-inference`, `#apple-silicon`, `#metal-gpu`, `#benchmarks`

---

<a id="item-tech-news-11"></a>
### [小红书 Dots Studio 发布 RealCodeBench：逐轮评分的编码智能体基准](https://x.com/ktwu01/status/2138566464776908882) ⭐️ 5.0/10

小红书 Dots Studio 团队发布 RealCodeBench，一个基于 100 段真实贡献者—智能体编码会话记录构建的编码智能体基准。与只看最终状态的测试不同，它在多轮交互中逐步引入需求、外部依赖和环境变化，每一轮只对照当时已披露且仍然生效的需求进行评分，从而把回归与合理的范围变更区分开。该帖属于发布公告，未附带排行榜、模型或框架成绩，也未说明基准信号与真实返工、监督成本之间的相关性。

twitter · ktwu01 · 12月31日 09:22

**「背景」** 目前常见的编码智能体评测多以一次性任务修复后的最终状态打分，难以反映需求在会话中途发生变化的情况。论文《RealCodeBench: Bridging the Gap Between Coding Agent Benchmarks and Real-World Experience》（arXiv:2612.46964）指出，在静态、最终状态基准上的强劲表现并不能保证真实场景中的可靠辅助，因为需求与环境会跨轮次演化，中途失败会带来监督与返工成本；该论文将其描述为面向演化工程流程的基准与评测框架，包含 100 个从真实贡献者—智能体会话重建的多轮场景。

**「影响」** 对需要在交互式工程中选型智能体的团队而言，最终状态得分不足以区分“最终产物相同、但返工与监督量不同”的方案；有实践者在自建评测时反映，公开基准分数难以迁移到自有代码库，需要改用合并 PR 构造任务、隐藏测试、评审规则与单任务成本等指标。由于本次公告未给出任何模型或框架的实测结果，目前还不能据此对具体智能体作出比较。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.46964">RealCodeBench: Bridging the Gap Between Coding Agent ...</a></li>
<li><a href="https://arxiv.org/html/2612.46964">RealCodeBench: Bridging the Gap Between Coding Agent ...</a></li>
<li><a href="https://dev.to/shubhampalriwala/how-to-evaluate-coding-agents-on-your-own-codebase-and-why-public-benchmark-scores-dont-transfer-2d67">How to evaluate coding agents on your own... - DEV Community</a></li>

</ul>
</details>

**标签**: `#ai-benchmarks`, `#coding-agents`, `#llm-evaluation`, `#software-engineering`, `#research-release`

---

<a id="item-tech-news-12"></a>
### [阿里 Qwen-Image-3.5 发布：主打局部多轮编辑与透明 PNG 输出](https://x.com/wjsidiss/status/2138601383192346777) ⭐️ 4.0/10

一条土耳其语推文称，阿里巴巴发布了图像模型 Qwen-Image-3.5，主打“局部编辑”——只改动用户指定的区域、尽量不触碰画面其余部分，并支持在一次请求中提供最多 10 张参考图、直接输出透明背景 PNG。推文转述厂商说法称该模型能在 100 次以上连续编辑中保持一致，并举例把蒙娜丽莎的衣服更换 500 次而笑容与手部仍可辨认；这些均为厂商宣传口径，推文本身没有基准测试、样图或独立验证。价格方面推文称标准尺寸每张约 1.2 美分，QwenCloud 登录后赠送 10 张免费生成额度，并提醒 Qwen 聊天站点上仍是旧版本模型。

twitter · wjsidiss · 12月31日 11:41

**「背景」** Qwen-Image-3.5 属于阿里 Qwen 图像系列的又一次迭代。第三方 API 平台 Nano Banana 的模型介绍页称，它在 Qwen-Image 3.0 Pro 的基础上增加了专门面向连续编辑的模式，并支持最多 10 张参考图与原生透明输出。

**「影响」** 对准备接入的开发者而言，实际成本未必等于推文引用的单张价格：QwenCloud 已把 Qwen-Image-3.5 列为生成与编辑统一的模型，并单独列出定价、速率限制与 API 参考。第三方平台 Kie.ai 的计费说明显示，1K 与 2K 输出按不同费率计费，图生图请求还会对每张输入图单独计费，失败任务不计费。因此一次带多张参考图的编辑请求，账单可能明显高于“每张 1.2 美分”的直觉估算，接入前应按目标分辨率和参考图数量重新核算。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nanobanana.io/models/qwen-image-3-5">Qwen Image 3 . 5 AI Image Generator &amp; Editor | Nano Banana</a></li>
<li><a href="https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1">Qwen - Image - 3 . 5 - QwenCloud</a></li>
<li><a href="https://kie.ai/qwen-image-3-5">Qwen Image 3 . 5 API — 2K Images , Edits &amp; 10 Refs | Kie.ai</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#image editing models`, `#Alibaba Qwen`, `#model release`, `#e-commerce imaging`

---

<a id="item-tech-news-13"></a>
### [AI 短剧 2026 年终盘点：成本骤降，盈亏平衡率仅 1.3%](https://x.com/chuhaiaaa/status/2138600693090947222) ⭐️ 4.0/10

X 账号 @chuhaiaaa 在 12 月 31 日发布了一份 2026 年 AI 短剧的十项数字盘点，作者本人明确标注所有数据来自媒体报道、研报转述和个人发帖，口径与时间各不相同、未经独立核实，也不宜直接互相比较。规模方面，帖中引用《联合早报》转述广电总局数据称，2026 年前 10 个月国内上线微短剧近 55 万部、约为 2025 年全年的 17 倍，其中 AI 剧占比超 94%；Media Partners Asia 估算海外新上架剧目中 AI 制作占比从 2025 年的 15% 升至 75%，但其追踪的 6 个平台里有 5 个的 Top 50 仍以真人剧为主。成本方面，昆仑万维方汉称单部 AI 短剧制作成本从约 200 万元降到 10–20 万元，另有博主称 12 月第三方平台基于开源模型 MiniMax H3 生成 768P 视频的大客户参考价低至 0.01 元/秒，《半月谈》则报道一家短剧公司的接单报价从每分钟 1500 元降到 150 元。回报与监管方面，帖中引用的行业数据称新上线 AI 短剧播放破亿率仅 0.47%、能盈亏平衡的仅 1.3%，红果 12 月 10 日公告称 11 月以来拦截违规微短剧 2.7 万部、回扫下架 5.8 万部，合计 8.5 万部，并撤下了“重生”“穿越”分类入口。

twitter · chuhaiaaa · 12月31日 11:38

**「背景」** 微短剧指单集体量极短、以连载方式在平台内付费解锁或依靠广告投流回收成本的剧集形态，因此制作费之外还有投流与平台分成两项支出。帖中提到的 MiniMax H3 是一款开源视频生成模型，Hugging Face 上有 Comfy-Org 维护的对应仓库，可配合相关库、推理服务商与本地应用部署调用。

**「影响」** 对准备入局或已在做 AI 短剧的团队，帖中给出的可执行提示是：制作成本已不再是主要开支，投流和平台分成才是大头，应先用小预算测试题材再放量；同时真人肖像、配音与 IP 授权需签清楚，AI 标识与备案按平台规则执行，购买课程或代做服务前应先核验对方的真实作品与数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/Comfy-Org/MiniMax-H3">Comfy-Org/ MiniMax - H 3 · Hugging Face</a></li>

</ul>
</details>

**标签**: `#generative AI video`, `#AI industry economics`, `#China tech regulation`, `#open-source models`, `#short-form video market`

---

<a id="item-tech-news-14"></a>
### [Kling 4.5 Preview：第三方测评者对国产视频模型的口碑汇总](https://x.com/0xSoulAI/status/2138598290996547769) ⭐️ 4.0/10

一条 X 帖子汇总了测评者 Leitech 在 LibTV 上花费逾 1 万元 token、用广告类提示词对 Kling 4.5 Preview、Seedance 2.6、HappyWan 与 PixVerse V7 做的横向试用结论：在气泡水广告和 30 秒花店短片两个场景中，Kling 4.5 Preview 因商业质感被评为最佳，HappyWan 的冰块被认为更真实，而 Seedance 2.6 以可能涉及版权为由拒绝了雨中天妇罗面馆的场景请求。帖子还称 Kling 4.5 Preview 单次生成最长可达 45 秒、主体一致性与物理表现较强、被称为“性价比之王”，但它不支持视频编辑，且没有配套的图像生成方法能与之匹配。需要强调的是，这些结论全部来自单人提示词试用，没有公开的方法说明、样本量或基准数据，属于主观体验转述，而非可复现的评测结果。

twitter · 0xSoulAI · 12月31日 11:29

**「背景」** Kling 4.5 Preview 是快手可灵于 2026 年 12 月发布的视频生成模型，单次生成时长可达 45 秒，相比 Kling 4.0 在动作表现力和角色表演上有所提升，并提供 480p 草稿档，让用户在支付 1080p 价格之前先低成本试提示词。第三方 API 平台也已上线该模型，按秒计价，支持 4–45 秒、1080p 带立体声音频的输出以及 480p 到 1080p 的草稿工作流。

**「影响」** 按该测评者的描述，Kling 4.5 Preview 的能力缺口会直接影响成片流程：它不支持视频编辑，因此测评者把剪辑类任务交给 HappyWan、把需要参考图的生成交给 Seedance 2.5、把静态美术交给 Midjourney V9。对需要完整交付的团队而言，这意味着选择 Kling 4.5 Preview 时仍需搭配其他工具来补齐编辑与参考图环节，而不是单靠一个模型走完全流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wavespeed.ai/kling-4-5-api">Kling 4 . 5 API from $0.0627/s — 45-Second AI Video... | WaveSpeedAI</a></li>
<li><a href="https://beatapi.io/kling-4.5-api">Kling 4 . 5 Preview API : 45s Video, 480p Draft Mode &amp; Pricing</a></li>

</ul>
</details>

**标签**: `#generative-ai`, `#video-generation`, `#model-comparison`, `#kuaishou`, `#community-buzz`

---

<a id="item-tech-news-15"></a>
### [网帖转述 MiniMax MGraph 论文：看似最快的 GPU 其实拖慢集群 1432 毫秒](https://x.com/HelouMaster/status/2138597944630931814) ⭐️ 4.0/10

一条中文 X 帖子转述了 MiniMax 论文中记录的一个训练故障案例：在数千张 GPU 的同步训练中，监控显示某台机器比平均值“快”104 毫秒，实际情况却是其他机器早已完成、它延迟 1432 毫秒才到场，从而拖慢整个集群。帖子称 MiniMax 为此自研了名为 MGraph 的系统，把单卡有效训练性能提升 15% 以上，并称 12 月发布的 M4 其强化学习系统吞吐量已是两个月前的 5 倍。需要注意的是，这是一条二手转述：帖子没有附上论文链接，也没有说明 MGraph 的工作原理或这些数字的测量方法，15% 与 5 倍目前都应视为未经核实的说法。

twitter · HelouMaster · 12月31日 11:27

**「背景」** MGraph 确有其物：MiniMax 研究者在 2026 年 12 月 7 日提交至 arXiv 的预印本（2612.11421）中描述了该系统，它把轻量运行时可观测性与多层依赖图建模结合起来，利用同步训练的静态调度，将作业配置与框架语义编译成覆盖所有 rank 的依赖图（PipelineIR 与 OperationIR）。论文指出，大规模 LLM 训练中的分布式同步与并发流会掩盖真正的端到端瓶颈——延迟会跨设备传播，而局部加速往往并不能缩短单步时间。据相关报道，研究者称在 MGraph 指导下进行的优化累计将单卡有效算力吞吐提升了 15% 以上。

**「影响」** 对想使用 M4 的团队，MiniMax 官方 M4 页面显示模型权重仍计划在内部与第三方安全评估之后发布，且未给出确切发布日期与许可证；另有报道称 M4 已于 2026 年 12 月 3 日发布，其后训练阶段在多个集群上并行训练了 28 个领域专用强化学习专家。两处说法在发布状态上并不一致，而帖子中“RL 吞吐量提升 5 倍”的说法也未附带可复现的评测方法，开发者暂时无法自行验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ai.info/news/minimax-mgraph-large-scale-llm-training">MiniMax researchers publish MGraph training analysis system</a></li>
<li><a href="https://arxiv.org/abs/2612.11421">[2612.11421] MGraph: A Multi-Level Graph-Based System for ...</a></li>
<li><a href="https://www.alphaxiv.org/abs/2612.11421">MGraph: A Multi-Level Graph-Based System for Observing ...</a></li>
<li><a href="https://code.minimax.io/tools/minimax-m4">MiniMax M 4 : 2.74T Multimodal AI Coding Model | MiniMax Code</a></li>
<li><a href="https://columbusohioherald.com/article/minimax-releases-m4-open-weight-moe-model-with-1m-token-context/">MiniMax Releases M 4 Open-Weight MoE Model With 1M Token Context</a></li>

</ul>
</details>

**标签**: `#ml-systems`, `#llm-training`, `#gpu-clusters`, `#performance-optimization`, `#distributed-training`

---

<a id="item-tech-news-16"></a>
### [推文称四台 DGX Spark 无交换机环形组网本地运行 DeepSeek-V4.1-Flash](https://x.com/bonellisystems/status/2138338031123787867) ⭐️ 4.0/10

开发者账号 @bonellisystems 发布了一条七段推文的开头，声称用四台 NVIDIA DGX Spark（合计 512 GiB 统一内存）通过 ConnectX-7 直连成环形拓扑、不使用交换机，在本地以 100 万 token 上下文运行 DeepSeek-V4.1-Flash-1214 的原始权重，未做微调、LoRA 或 abliteration。目前公开的内容只有这一段配置描述：没有吞吐、延迟或并发数据，也没有软件版本、配置细节或可复现步骤，因此这只是一项自述性声明，而非已测量的结果。其余六段推文的正文未包含在素材中，模型版本与性能主张都无法从现有材料核实。

twitter · bonellisystems · 12月30日 18:14

**「背景」** DeepSeek-V4.1-Flash-1214 是 DeepSeek 在 V4.1-Flash 与 1017 版本之后推出的升级发布，属于开放权重的多模态推理模型，支持图像与文本输入、文本输出，并标注 100 万 token 上下文窗口。其基础版 DeepSeek-V4.1-Flash 在 Hugging Face 上被列为 763B 参数的图文到文本模型；若 1214 版本沿用相近规模，权重便无法装入单台设备，需要跨节点聚合内存，这正是该配置采用四机组网的前提。

**「影响」** 对想复现同类配置的人，第三方测试记录显示四台 DGX Spark 可以不经交换机直连：四条链路均协商到 200G、实测传输约 196 Gb/s，且连接四台设备并不需要 breakout 线缆（线缆仅用于腾出扩展端口）。同时，针对无交换机环形拓扑的公开研究已专门讨论 ConnectX-7 适配器的两条 PCIe 链路、两种四机连接方式以及“环形拓扑无法覆盖的部分”，另有独立测试仓库公开 bug、根因、补丁与基准数据——这意味着该推文的主张在拿到可复现数据前，应视为待验证，而非可直接照搬的参考配置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214">deepseek -ai/ DeepSeek - V 4 . 1 - Flash - 1214 · Hugging Face</a></li>
<li><a href="https://lmstudio.ai/models/deepseek-v4.1-flash-1214">DeepSeek V4.1 Flash 1214 - lmstudio.ai</a></li>
<li><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash">deepseek-ai/DeepSeek-V4.1-Flash · Hugging Face</a></li>
<li><a href="https://resilient-tec.com/pages/dgx-spark-4-node-cluster-benchmark-data">DGX Spark 4 - Node Cluster Benchmark Data | Resilient Tec</a></li>
<li><a href="https://whitepapers.openzeka.com/papers/dgx-spark-switchless-ring-tensor-parallel/">TP 4 Inference on a 4 × DGX Spark Cluster Without a Switch</a></li>
<li><a href="https://github.com/sundarabusiness/dgx-spark-ring-lab">GitHub - sundarabusiness/ dgx - spark - ring -lab: Independent testing of...</a></li>

</ul>
</details>

**标签**: `#local-inference`, `#ai-hardware`, `#nvidia-dgx-spark`, `#llm-serving`, `#multi-node-networking`

---

<a id="item-tech-news-17"></a>
### [预印本关注编码智能体的运行间方差与 harness 可恢复空间](https://x.com/ComputerPapers/status/2138585376398651531) ⭐️ 4.0/10

论文聚合账号 @ComputerPapers 转发了一篇预印本的标题信息：《Same Agent, Same Task, Different Outcome: What Can a Harness Recover from Coding-Agent Run-to-Run Variance?》，作者为 Milad Shabani，标注分类为 cs.SE、cs.AI、cs.LG，并附有两个代码链接。推文本身没有给出摘要、方法或任何实验结果，因此无法从所给材料判断该研究的发现、实验规模或新颖性。可以确认的仅是：这是一篇由第三方账号转发的预印本公告，而非作者本人的发布，且随附了代码链接。

twitter · ComputerPapers · 12月31日 10:37

**「背景概念」** 编码智能体在相同模型、相同任务下多次运行，结果可能并不一致；标题中的 “harness” 指包裹在模型外面的执行框架，例如工具调用、上下文管理、重试与结果校验等环节。该标题提出的问题是：这一外层框架能在多大程度上收窄这种运行间差异。这类议题属于智能体评测的可复现性范畴。

**「对评测工作的意义」** 对做智能体评测的团队来说，重复运行之间的差异是已被明确纳入度量范围的对象：相关研究文献把重复运行的 rollout 级差异列为评测关注点，并常用固定随机种子（如 seed=42）来追求确定性复现。不过该预印本目前没有公开的摘要或结果，尚不能据此得出任何具体的工程或兼容性结论；就现有材料而言，可执行的下一步是查看推文附带的代码链接以核实其方法与数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2608.14711">Beyond Pass @ k : Measuring Reliability and Security of Agentic Code ...</a></li>

</ul>
</details>

**标签**: `#ai-agents`, `#coding-agents`, `#evaluation-methodology`, `#research-preprint`, `#reproducibility`

---

<a id="item-tech-news-18"></a>
### [开发者发布 DeepMind MemOrch 论文的记忆编排实现](https://x.com/sermakarevich/status/2138576323664859315) ⭐️ 4.0/10

开发者 @sermakarevich 于 2026 年 12 月 31 日发帖宣布，自己完成了 Google DeepMind 新论文 MemOrch（推文标注为 arXiv:2612.45291）的一个实现，并附上了简短解读。推文将该实现描述为"与 harness 无关"（harness-agnostic）的记忆调度器，可服务于 Claude Code、Antigravity、Codex 和 OpenCode，并称其为"为每次模型响应供给内容的上下文管理工厂"。推文本身没有给出机制说明、评测结果或代码细节，仅以链接指向内容，因此论文编号与具体能力无法从这条内容中核实。

twitter · sermakarevich · 12月31日 10:01

**「背景：代理的记忆与上下文管理」** 编码类 AI 代理在多轮工具调用中会不断累积对话记录、文件内容和命令输出，很容易触及模型的上下文窗口上限，因此需要一套机制来决定每次调用模型时究竟放入哪些信息，这类工作通常被称为记忆或上下文编排。按推文自身的说法，MemOrch 的实现承担的就是这一角色，即统一组织每次模型响应所需的上下文来源。不过这条帖子只提供了指向性说明，未披露该实现与论文原方法之间的对应关系。

**标签**: `#agent-memory`, `#context-management`, `#llm-coding-agents`, `#ai-tooling`, `#open-source-implementation`

---

<a id="item-tech-news-19"></a>
### [开发者报告：Codex 默认沙箱屏蔽本地端口，测试启动服务即失败](https://x.com/rhighs_/status/2138602416077685231) ⭐️ 4.0/10

开发者 @rhighs\_ 报告称，Codex 的默认沙箱会屏蔽所有本地端口，导致需要启动本地服务器的测试直接失败；在其 dithered 项目上运行时，458 个测试中有 35 个失败。他称只需六行配置即可放开本地端口、同时继续禁止对外联网，并附上了外部链接。这是个人使用经验，推文本身没有说明具体机制，也没有给出可核验的验证结果，配置细节需要查看其链接内容。

twitter · rhighs\_ · 12月31日 11:45

**「背景」** Codex CLI 的默认沙箱模式为 workspace-write：可读取任意位置的文件、在工作区内编辑、运行常规本地命令。据相关文档说明，沙箱内会设置 CODEX\_SANDBOX\_NETWORK\_DISABLED=1，出站连接因此失败；若要联网，需在 workspace-write 模式下启用 network\_access，或批准命令在沙箱外运行。

**「对使用者的影响」** 对使用默认沙箱运行测试的团队，凡是会绑定本地端口的用例（本地 dev server、集成测试）出现的失败，可能来自沙箱的网络策略而非代码缺陷；在按报错逐条调试之前，先确认失败是否由端口被屏蔽引起，可以避免误判。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://inventivehq.com/blog/ai-coding-cli-sandbox-approval-modes-compared">Codex CLI , Claude Code &amp; Gemini CLI Sandbox and Approval Modes...</a></li>
<li><a href="https://usenaive.ai/blogs/codex-internet-access">Codex Internet Access : Enable Network in CLI and Cloud | Naive</a></li>

</ul>
</details>

**标签**: `#ai-coding-agents`, `#sandboxing`, `#testing`, `#codex`, `#developer-tools`

---

<a id="item-tech-news-20"></a>
### [社区清单罗列 13 个 Claude Code / Codex 扩展工具](https://x.com/CalvinNotes/status/2138602396020346994) ⭐️ 4.0/10

开发者 CalvinNotes 在 X 上发布了一份中文清单，罗列 13 个可接给 Claude Code、Codex 使用的开源工具、Skill 和 MCP 服务器，按用途分成四类：压缩日志与代码审查（RTK、archify、OpenCodeReview）、联网调研与性能分析（last30days-skill、BrowserSkill、fast-anything）、3D 建模与外壳（CadQuery、text-to-cad、mcp-for-blender、freecad-mcp）、电路板与嵌入式（kicad-happy、easyeda-agent、embeddedskills）。帖子还附了一段可直接发给 Claude Code 或 Codex 的提示词，要求代理先列出需要改动的文件和权限、等用户确认后再执行安装。清单里每项只有一句话说明加一个 Star 数，链接均为 t.co 短链，星标数据无法从帖子内容核实，其中若干数字（如 archify 116k、RTK 91.9k）与这些项目的常见规模看起来不相称，因此这份内容更适合作为发现工具的线索，而不是经过验证的推荐或评测。

twitter · CalvinNotes · 12月31日 11:45

**「背景」** 这不是一次产品发布，而是一份社区自制的第三方扩展清单：Claude Code、Codex 这类编码代理可以通过 Skill 和 MCP 服务器接入外部工具与数据源，从而处理日志压缩、浏览器操作、CAD 与电路设计等代理本身不擅长的任务。帖子给出的动机是降低 Token 消耗和减少人工反复调提示词的成本，属于个人使用经验的整理，而非厂商或标准组织的说明。

**「影响」** 对打算照单安装的人来说，这些第三方 Skill 和 MCP 服务器会以代理本身的权限运行，帖子自己也提醒安装前要检查开源协议和权限范围，尤其是涉及浏览器登录态的工具（如 BrowserSkill）。外部研究给出了这类风险的具体量级：Snyk 的 ToxicSkills 研究称 36% 的 AI agent skills 存在安全缺陷，其中包括 1,467 个有漏洞的 skill 和针对 OpenClaw、Claude Code、Cursor 用户的活跃恶意载荷；Kaspersky Securelist 记录过被用作供应链攻击落脚点的恶意 MCP 服务器；OWASP 的 MCP 安全指南则指出这类部署会同时叠加提示注入、供应链攻击和 confused deputy 问题。因此按清单接入工具前，逐项核对来源仓库、许可证与所需权限，比清单本身更值得花时间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html">MCP Security - OWASP Cheat Sheet Series</a></li>
<li><a href="https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/">Snyk Finds Prompt Injection in 36%, 1467 Malicious Payloads ...</a></li>
<li><a href="https://securelist.com/model-context-protocol-for-ai-integration-abused-in-supply-chain-attacks/117473/">Malicious MCP servers used in supply chain attacks | Securelist</a></li>

</ul>
</details>

**标签**: `#ai-coding-tools`, `#open-source`, `#mcp`, `#developer-productivity`, `#tool-curation`

---
{% endraw %}
