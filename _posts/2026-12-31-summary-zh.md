---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 11 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [Qwen 发布 Qwen-Audio-4 系列：全双工实时对话、153 语种 ASR 与 138 语种 TTS](#item-tech-news-1) ⭐️ 7.0/10
2. [阿里 Qwen 发布 Qwen-Image-3.5:百轮编辑、原生 RGBA 与按图计价](#item-tech-news-2) ⭐️ 6.0/10
3. [Unsloth 发布开源本地创意工具 Creative Studio](#item-tech-news-3) ⭐️ 6.0/10
4. [Qwen4-35B-A3B 本地推理提速：社区一周实测汇总](#item-tech-news-4) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Qwen 发布 Qwen-Audio-4 系列：全双工实时对话、153 语种 ASR 与 138 语种 TTS](https://x.com/Alibaba_Qwen/status/2138470285439598687) ⭐️ 7.0/10

阿里 Qwen 团队宣布推出 Qwen-Audio-4 系列，包含三个专用模型：Qwen-Audio-4-Live 是原生全双工模型，可同时听与说，并让对话与任务执行并行运行；Qwen-Audio-4-ASR 支持 153 种语言的识别，带实时说话人分离、视觉上下文和可控文本规整；Qwen-Audio-4-TTS 支持 138 种语言的语音合成，可独立控制音色与说话风格。团队称该系列"现已可用"并给出三个模型的链接，但这条发布帖没有提供基准测试、模型规模、架构细节或许可条款，因此上述能力目前只有厂商自述，尚无独立验证。

twitter · Alibaba\_Qwen · 12月31日 03:00

**「背景」** Qwen-Audio 是阿里 Qwen（通义千问）系列的多模态音频分支，可接受人类语音、自然声音、音乐与文本作为输入并输出文本（tool-2-1）。此前该团队已推出偏语音合成方向的 Qwen-Audio-3.1-TTS Plus，支持自然语言风格指令、SSML 与情感标签（tool-2-3）；本次 Qwen-Audio-4 则把实时对话、识别与合成拆成三个模型分别发布。

**「对开发者的影响」** 对构建语音智能体的团队而言，把全双工对话与识别、合成拆成三个可单独取用的模型，意味着可以只替换 ASR 或 TTS 环节，而不必整体切换到单一语音到语音模型；全双工也已是多家厂商的竞争点，例如 Google 的 Gemini Live Duplex 1 面向全双工重叠音视频场景，OpenAI Realtime、Amazon Nova Sonic 等同样属于实时语音到语音方案（tool-3-3、tool-3-2）。不过发布帖只写了"现已可用"并附链接，未说明权重开放方式、许可与调用价格，接入前需先查看模型页面确认这些条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/QwenLM/Qwen-Audio">GitHub - QwenLM/ Qwen - Audio : The official repo of Qwen - Audio ...</a></li>
<li><a href="https://openrouter.ai/qwen/qwen3.8-max-0902">Qwen 3.8 Max (0902) - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://getstream.io/blog/speech-apis/">Top 6 Real-Time Speech-to-Speech APIs for Voice Agents (2026)</a></li>
<li><a href="https://aistudio.google.com/docs/live-api">Gemini Live API overview - Gemini API | Google AI Studio</a></li>

</ul>
</details>

**标签**: `#speech-recognition`, `#text-to-speech`, `#multimodal-ai`, `#model-release`, `#voice-agents`, `#open-source-ai`

---

<a id="item-tech-news-2"></a>
### [阿里 Qwen 发布 Qwen-Image-3.5:百轮编辑、原生 RGBA 与按图计价](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 6.0/10

阿里通义千问团队发布 Qwen-Image-3.5,一款支持文生图、图生图与多轮编辑的图像生成与编辑模型,面向需要反复修改同一张图的开发者和创作者。官方列出的升级包括:宣称经过 100 轮以上编辑仍保持像素级一致性、最多可融合 10 张参考图并"指哪改哪"、直接输出四通道 RGBA 透明图以便用于海报和游戏引擎,以及原生渲染数十种语言的文字。定价为输入每张 0.008 美元\(1K 与 2K 同价\),输出 1K 每张 0.012 美元、2K 每张 0.024 美元。该帖未提供基准测试、架构或评测方法,上述能力均为厂商自述,尚无法从公告本身核实。

twitter · Alibaba\_Qwen · 12月30日 08:05

**「前代与外部排名」** Qwen-Image 是千问家族的图像模型系列,第三方介绍称 Qwen-Image-3.5 在此前 Qwen Image 3.0 Pro 的基础上增加了专门的连续编辑模式,并支持最多 10 张参考图与原生透明输出\(tool-2-2\)。在 Image Edit Arena 榜单上,Qwen-Image-3.5 以 1481 分排在 68 个模型中的第 4 位,该榜单更新于 2026 年 12 月 29 日\(tool-2-3\)。

**「可用性与选型注意」** 据第三方报道,该模型已于 2026 年 12 月 30 日在 QwenCloud 与阿里云 Model Studio 正式可用,开发者可按图计费直接调用\(tool-3-2\)。另有对比文章认为它在图像编辑上略优于 Nano Banana 3 且价格更低,但文生图方面落后、分辨率上限为 2K\(tool-3-1\),因此以文生图或更高分辨率为主的团队需要先实测再决定是否迁移。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nanobanana.io/models/qwen-image-3-5">Qwen Image 3 . 5 AI Image Generator &amp; Editor | Nano Banana</a></li>
<li><a href="https://arena.ai/leaderboard/image/image-edit/single-image/models/qwen-image-3.5-xom5">Qwen - Image - 3 . 5 : rank, score, and price on the Image Edit Arena</a></li>
<li><a href="https://www.orcarouter.ai/blog/qwen-image-3-5-vs-nano-banana-3">Qwen-Image-3.5 vs Nano Banana 3: Cheaper Editor or Better?</a></li>
<li><a href="https://commandlyne.ai/resources/blog/qwen-image-3-5-pricing-and-benchmarks-vs-nano-banana-3/">Qwen-Image-3.5 pricing and benchmarks vs Nano Banana 3</a></li>

</ul>
</details>

**标签**: `#generative-ai`, `#image-generation`, `#model-release`, `#alibaba-qwen`, `#multimodal`

---

<a id="item-tech-news-3"></a>
### [Unsloth 发布开源本地创意工具 Creative Studio](https://x.com/UnslothAI/status/2138283930663149622) ⭐️ 6.0/10

Unsloth 发布 Unsloth Creative Studio，一款免费开源的桌面应用，可在 Mac、Windows、Linux 上完全本地生成图像、音频与视频。官方说明中最具体的变化是：新的 Windows 与 Linux 安装不再下载 PyTorch，聊天、图像、视频与音频默认以 GGUF 格式运行，只有点击 Train for LoRAs 时才会下载 PyTorch，从而省去 1 至 2 GB 的预下载体积。功能包括用 MiniMax-H3 或 LTX-2.5 生成带声音的视频、用 Qwen-Image-2.1 圈选加文字描述修图、用 FLUX 3 生图、用 PocketTTS 与 Kokoro 离线语音（可在 CPU 上运行）、用 Qwen3-TTS 从 10 秒音频克隆声音、本地歌曲分轨，以及带 OpenAI 兼容 API 的本地聊天界面。官方同时列出一批性能数字——Qwen4 解码提速超过 10%、RTX 5090 上小 safetensors 快 2.5 至 12 倍、双 16 GB NVIDIA GPU 上 Wan 2.2 5B 视频生成最高快 1.4 倍、16 GB AMD RX 9060 XT 上 Krea-2-Turbo 生图从 32–55 秒降至 15 秒——但这些均为厂商自述，尚无独立测量结果。

twitter · UnslothAI · 12月30日 14:39

**「背景」** GGUF 是本地运行量化模型的常见格式，而 Unsloth 的 GitHub 仓库本身就支持在本地运行与训练 LLM 及扩散模型。Creative Studio 的官方页面将其描述为免费开源应用，并称可通过 OpenAI 兼容端点在自己的应用中复用同样的图像、语音、转录与视频模型。

**「影响」** 对 Windows 与 Linux 用户来说，最直接的改变是安装体积：推理不再需要预下载 1 至 2 GB 的 PyTorch，但要做 LoRA 训练仍会触发 PyTorch 下载（Unsloth 文档显示其支持在本地对 GGUF 模型做 LoRA 微调）。已有 ComfyUI 节点式工作流的用户则需注意，第三方评测认为 Unsloth 的本地 UI 并非 ComfyUI 的替代品，缺少采样器节点、ControlNet 桥接与视频扩散调度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://unsloth.ai/creative">Unsloth Creative Studio</a></li>
<li><a href="https://github.com/unslothai/unsloth">GitHub - unslothai/ unsloth : Run and train LLMs and diffusion models...</a></li>
<li><a href="https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training">Train and Fine-tune GGUFs | Unsloth Documentation</a></li>
<li><a href="https://pyvren.com/blog/unsloth-local-ui-gguf-mlx-diffusion-vs-comfyui">Unsloth Local UI: GGUF/MLX Diffusion Runtime vs ComfyUI ...</a></li>

</ul>
</details>

**标签**: `#open-source`, `#generative-ai`, `#local-inference`, `#developer-tools`, `#product-launch`

---

<a id="item-tech-news-4"></a>
### [Qwen4-35B-A3B 本地推理提速：社区一周实测汇总](https://x.com/yume_arasaki/status/2138424912595288193) ⭐️ 4.0/10

推特用户 @yume\_arasaki 在 12 月 31 日的长帖中，把过去一周社区围绕 Qwen4-35B-A3B 的本地推理提速记录按日期整理成一份清单，供想在消费级硬件上跑该模型的人参考。帖中列出的代表性数字包括：@sudoingX 打过补丁的 llama.cpp 分支在 RTX 3060 上用同样的 UD-IQ4\_XS 权重跑出 170.5 tok/s（原版 108.1 tok/s）；@MiaAI\_lab 的一键 EXL3 套件经 @AktorLab 在 5060 Ti 上测得 182.1 tok/s、首 token 0.3 秒、峰值显存 14.1 GiB；seppia 引擎在 RTX 4090 上达到 427 tok/s（散文）与 879 tok/s（代码）；长上下文方面，Vok 在单张 RTX 4090 上读取 1,048,576 token 的提示、以 6,560 tok/s 处理并在 22.85 GiB 内以 140.6 tok/s 继续解码。多 token 预测（MTP）部分给出两次测量：12 月 23 日在 RTX 5090 上为 210.6 至 329.6 tok/s，12 月 30 日的复测中 MTP-2 中位数 269.4 tok/s，对比未启用时的 210.4 tok/s，约 28% 提升。作者本人明确提醒，这些数字全部来自构建者自报，各条对比的是"配方"而非引擎——量化、drafter、KV 缓存与上下文窗口都不同，Strata 的版本一周内就从 0.2.40 变成 0.2.46，因此应视为现场报告而非结论；他并称 VokBench 已积累 179 次带日期的运行记录可供对照。

twitter · yume\_arasaki · 12月31日 00:00

**「背景」** Qwen4-35B-A3B 是 2026 年 12 月发布的开源稀疏 MoE 模型，总参数 350 亿、每步激活约 30 亿，并支持 100 万 token 上下文窗口（tool-2-2、tool-2-3）。由于每 token 只需计算约 30 亿参数，这类模型成为社区在消费级显卡上做本地推理调优的对象；该帖把它归入 Qwen 小模型"以弱胜强"的路线，并给出 12 GB 显存等量化档位。

**「对使用者的意义」** 帖中最可操作的一条是 MTP 投机解码：llama.cpp 的多 token 预测已有独立实测记录，在 Qwen 3.6 上使 MoE 模型从 98 t/s 提升到 144 t/s，但稠密模型反而变慢约 42%，且 MTP 需要带宽余量（tool-3-1）；另有教程记录在 RTX 3090 上运行 Qwen3.6 27B 时，MTP 带来接近两倍的提速（tool-3-3）。因此想复现帖中数字的用户，应先确认引擎版本与量化、KV 缓存、上下文设置是否一致，再比较 tok/s，而不是直接照搬排名。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://help.aliyun.com/en/model-studio/qwen4-35b-a3b">qwen4-35b-a3b Model Info - Alibaba Cloud Model Studio (Model ...</a></li>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen4-35b-a3b">qwen4-35b-a3b model capabilities and pricing - Alibaba Cloud</a></li>
<li><a href="https://njannasch.dev/blog/mtp-speculative-decoding-qwen-3-6-5060ti/">MTP Speculative Decoding Actually Works on MoE : 144 t/s on...</a></li>
<li><a href="https://www.datacamp.com/tutorial/multi-token-prediction-llama-cpp">Multi-Token Prediction Tutorial: How To Speed Up LLMs</a></li>

</ul>
</details>

**标签**: `#local-llm-inference`, `#llama.cpp`, `#model-optimization`, `#open-source-ai`, `#benchmarking`

---
{% endraw %}
