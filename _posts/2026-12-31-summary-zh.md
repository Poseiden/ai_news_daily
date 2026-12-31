---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 207 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [glibc OUTPUT\_CHARSET 提权漏洞：26 年老洞的真实威胁模型](#item-tech-news-1) ⭐️ 7.0/10
2. [阿里发布 Qwen-Image-3.5：支持百轮编辑与原生 RGBA 输出](#item-tech-news-2) ⭐️ 6.0/10
3. [AI 角色参考与合成工作台开源，收录 7,162 条角色与姿势参考](#item-tech-news-3) ⭐️ 5.0/10
4. [免绑卡免费 API 额度：Adaption 1000 Credits 与 DeepL 一次性 100 万字符](#item-tech-news-4) ⭐️ 5.0/10
5. [MiniMax 研究员称用 732 亿 token 蒸馏出零推理 token 的英中规则翻译器](#item-tech-news-5) ⭐️ 5.0/10
6. [开发者称 AI 视频模型比文字模型更不挑显存](#item-tech-news-6) ⭐️ 5.0/10
7. [YiMu v1 开放权重：用文本指令实时控制说话头像](#item-tech-news-7) ⭐️ 5.0/10
8. [Unsloth v0.1.944-beta 推出 Creative Studio：本地一体化图像、视频与语音生成](#item-tech-news-8) ⭐️ 5.0/10
9. [千问 Qwen-Audio-4-ASR 以 1.58% 词错率居 Artificial Analysis 非流式榜第一](#item-tech-news-9) ⭐️ 4.0/10
10. [推文推荐 FreeVideo：称 8GB 显存即可本地运行 MiniMax H3](#item-tech-news-10) ⭐️ 4.0/10
11. [单文件编码 Agent Ry：免装 Node，但无沙盒隔离](#item-tech-news-11) ⭐️ 4.0/10
12. [HappyWan 被指以三分之一价格压价，字节十天推出 Seedance 2.6](#item-tech-news-12) ⭐️ 4.0/10
13. [四台 DGX Spark 环形组网，声称本地服务 1M 上下文 DeepSeek-V4.1-Flash-1214](#item-tech-news-13) ⭐️ 4.0/10
14. [BLACKBOX AI 宣称开源权重后门检测工具 WeightGuard-4B](#item-tech-news-14) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc OUTPUT\_CHARSET 提权漏洞：26 年老洞的真实威胁模型](https://x.com/chengfu588728/status/2138516753013674360) ⭐️ 7.0/10

一篇中文技术帖梳理了被称为「潜伏 26 年」的 glibc 本地提权漏洞：帖中称问题源自 2000 年 11 月写入的一行代码，OUTPUT\_CHARSET 环境变量未经净化即被传入 setuid/AT\_SECURE 程序（如 su），影响 glibc 2.2 至 2.44，CVSS 评分 7.8，修复版本为 2.45，使用 musl 的系统（标准 Alpine）不在受影响范围内。帖子的主要价值在于纠偏：它指出「普通账号不弹密码框就秒拿 root」属于夸大，真实攻击前提是攻击者已取得本地 shell、能影响进程环境并可执行 setuid 程序，属于本地提权而非远程打穿。帖中还称补丁已进入各发行版安全通道（Ubuntu 22.04/24.04/26.04/26.10 对应 USN-9730-1，Debian Bookworm 与 Trixie 亦有修复版本），并把发现过程归因于 AI 辅助 fuzzing 时撞上的 UTF-7 异常报错。需要注意的是，这是一条社交媒体帖子，未附原始公告或研究链接，文中引用的评分、修复版本与公告编号在所给证据中无法核实，正文结尾亦被截断。

twitter · chengfu588728 · 12月31日 06:05

**「背景」** glibc 是绝大多数主流 Linux 发行版共用的底层 C 库，因此其中的缺陷会同时波及大量系统。Ubuntu 安全页面的 CVE-2026-136270 条目（2026 年 12 月 8 日）描述：GNU C Library 2.2 至 2.44 版本中 OUTPUT\_CHARSET 环境变量未被净化并被传入 AT\_SECURE 程序，攻击者可构造该环境变量的值实现提权；媒体报道称 Ubuntu 与 Debian 已提供修复。第三方研究方 Wakefield 表示，其在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 与 Arch 上复现了该缺陷，并协助 glibc 完成修复。

**「运维该做什么」** 对多用户 Linux 主机（跳板机、共享开发机、实验室服务器）而言，最直接的行动是尽快安装发行版补丁并重启，让运行中的服务加载新库：Ubuntu 已发布 USN-9730-1 修复公告并给出对应的包版本，第三方整理还列出 Debian DSA-6693-1 / DLA-4975-1 与上游修复提交 360590d3。由于 Ubuntu、Debian 的公告把多个 glibc CVE 打包在一起，一次常规系统更新会带入不止这一项修复；而发行版回迁补丁通常不改变上游版本号，因此不能仅凭 ldd --version 判断是否已修复，应查看发行版的包变更日志。使用 musl 的系统（标准 Alpine 及嵌入式 musl 构建）不在受影响范围内。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ubuntu.com/security/CVE-2026-136270">CVE-2026-136270 | Ubuntu</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://ubuntu.com/security/notices/USN-9730-1">USN-9730-1: GNU C Library vulnerabilities | Ubuntu security ...</a></li>
<li><a href="https://dev.to/axrisi/cve-2026-136270-how-glibc-outputcharset-and-utf-7-grant-linux-root-4bpj">CVE-2026-136270: how glibc OUTPUT_CHARSET and UTF-7 grant ...</a></li>
<li><a href="https://protect.computer/news/2026-12-09-glibc-output-charset-setuid-cve-2026-136270/">26-Year-Old glibc Flaw CVE-2026-136270 Fixed in Ubuntu, Debian</a></li>

</ul>
</details>

**标签**: `#glibc`, `#local-privilege-escalation`, `#linux-security`, `#patch-management`, `#ai-assisted-fuzzing`

---

<a id="item-tech-news-2"></a>
### [阿里发布 Qwen-Image-3.5：支持百轮编辑与原生 RGBA 输出](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 6.0/10

阿里巴巴 Qwen 团队于 12 月 30 日发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图与多轮编辑，官方称单次最多可输入 10 张参考图、连续修改 100 轮以上仍能保持未修改区域的像素级一致性，并可直接输出四通道 RGBA 透明图，原生渲染数十种语言的图内文字。API 按张计价：输入每张 0.008 美元（1K 与 2K 同价），输出 1K 每张 0.012 美元、2K 每张 0.024 美元。上述能力与稳定性表述均来自官方发布说明，帖子本身未提供基准测试、架构细节或许可证信息；随附的中文评述还指出，百次修改的表现主要来自官方展示，且 API 的一致性编辑模式与强制透明背景输出目前不能同时启用。

twitter · Alibaba\_Qwen · 12月30日 08:05

**「上一代产品」** Qwen-Image 系列的上一代 Qwen Image 3.0 于 2026 年 7 月发布。第三方模型平台 reapi.ai 的介绍页称，该版本没有公布基准数据、没有技术报告，也没有开放模型权重，与该家族早期版本附带技术报告、初代提供宽松许可权重的做法不同。

**「对使用者的影响」** 按张计价让迭代式修图的成本可以直接估算：随附评述按每轮输入上一版图片、再输出一张新图的方式推算，连续修改 100 次的 1K 图片费用约为 2 美元。但由于公告未说明权重与许可证，团队短期内只能按 API 服务来评估接入；且据评述，一致性编辑与强制透明背景输出无法同时开启，需要透明底素材的创作者必须在两种模式之间取舍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://reapi.ai/models/qwen-image-3">Qwen Image 3 .0 — Dense Layouts &amp; Readable Text</a></li>

</ul>
</details>

**标签**: `#generative-ai`, `#image-generation`, `#model-release`, `#alibaba-qwen`, `#multimodal-ai`

---

<a id="item-tech-news-3"></a>
### [AI 角色参考与合成工作台开源，收录 7,162 条角色与姿势参考](https://x.com/AIAIISWANG/status/2138518354172534846) ⭐️ 5.0/10

一条推文介绍了中文开源项目「AI 角色参考与合成工作台」，把角色设定、姿势、服装、人像四类参考图整合成可检索图库，面向需要保持原创角色一致性的绘画与 AI 出图用户。按推文说法，库内合计 7,162 条数据：1,000 张带正面、侧面、背面三视图和服装拆解的原创角色设定卡，1,439 组姿势白模及对应深度图，三千多套服装，以及近 1,500 位人像发型参考；合成台可自动拼出一张参考图并写好中英文提示词，也能直接调用 Gemini、GPT Image、Qwen、豆包或本地 ComfyUI 出图，另附 ComfyUI 插件和免密钥的 MCP 接口。推文称项目已获 13,395 星、一周新增 2,377 星，这些星数与数据量都是单一来源自述，未经独立核实。图库含少量成人向人体参考，默认开启安全模式隐藏；代码为 MIT 许可，图片版权归原作者。

twitter · AIAIISWANG · 12月31日 06:11

**「此前的姿势参考图库」** 这类工具建立在已有的 AI 姿势参考图库之上：ai-pose-gallery 的 ComfyUI 插件用 Python（aiohttp + Pillow + torch）加 LiteGraph 前端扩展实现，可输出姿势图、图片 ID 和姿势提示词，并支持一键切换素体白模或深度图（tool-1-1）。其中文版本 ai-pose-gallery-zh 把姿势、服装、人像三个图库合并为中文版，收录上千组白模姿势，插件克隆到 ComfyUI 自定义节点目录后即可在画布内直接调用（tool-1-3）。

**「对出图流程的影响」** ComfyUI 上的角色一致性流程通常以角色设定图或三视图为起点，例如用于检查跨角度身份稳定性的三视图一致性工作流（tool-3-2），以及从设定图延伸到 LoRA 训练的流程（tool-3-1）；这批现成的三视图设定卡、姿势白模与深度图可以直接接入此类流程，省去自行搜集参考的环节。不过推文只说明素材可用于拼参考图和生成提示词，并未给出这些素材在下游模型上的一致性实测结果，最终效果仍取决于所选模型与工作流。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anhao/ai-pose-gallery-zh">GitHub - anhao/ ai -pose-gallery-zh: Open-source AI Character...</a></li>
<li><a href="https://www.sucaizy.com/13828/html">Github 上斩获7.3K stars，超宝藏的 AI ...</a></li>
<li><a href="https://www.runflow.io/blog/comfyui-consistent-characters-flux">ComfyUI Consistent Character With FLUX (2026 Guide)</a></li>
<li><a href="https://civitai.com/models/2194148/3-view-character-consistency-sheet-comfyui-workflow">3-View Character Consistency Sheet (ComfyUI Workflow)</a></li>

</ul>
</details>

**标签**: `#ai-image-generation`, `#open-source`, `#character-consistency`, `#comfyui`, `#mcp`

---

<a id="item-tech-news-4"></a>
### [免绑卡免费 API 额度：Adaption 1000 Credits 与 DeepL 一次性 100 万字符](https://x.com/chuhaiaaa/status/2138516057799180634) ⭐️ 5.0/10

中文技术时间线这两天在传两笔无需绑卡的免费 API 额度：模型平台 Adaption 给新号送 1000 Credits，DeepL 的 API Developer 免费档则被老用户发现从每月 50 万字符改为一次性 100 万字符，两者都不按月刷新。博主 @chuhaiaaa 的整理帖重点不在领取步骤，而在提醒容易算错账的地方：Adaption 的 Credits 价值说法不一，有帖子称 1 Credit 等于 1 美元、合计相当于 1000 美元，也有人称按文档约 0.01 美元、实际约 10 美元；DeepL 的 Word、PPT、Excel、PDF 文件翻译每份最低按 5 万字符扣费，100 万字符最多只够约 20 份小文件。帖中引用的 Token 换算（如 DeepSeek V4.1 Flash 约 33.3 亿 Token）、免费版每分钟 25 次请求等数字，均来自博主与第三方账号的公开帖子，作者本人也注明数据为发帖时点信息、以官方页面为准。

twitter · chuhaiaaa · 12月31日 06:02

**「背景」** DeepL 帮助中心的 API 计划说明写明，API Developer 档可免费试用，翻译总量上限为 100 万字符，达到上限后不会重置，需要升级到 API Growth 档才能继续使用；DeepL 开发者页面也说明申请免费 API key 不需要信用卡。Adaption 方面，外部帖子称新用户注册 adaptionlabs.ai 即赠 1000 credits、同样无需绑卡，可用于 DeepSeek、Qwen 等开源模型的调用与训练数据准备。

**「影响」** 对准备接入的开发者来说，两笔额度都是一次性发放、不按月刷新，挂到高频自动任务上可能一晚耗尽，接入前应先确定用途。DeepL 免费档不含语音转文字翻译，且“译完立即删除文本”被列为付费 Growth 档权益，商业合同、客户资料等敏感文件在免费档上处理前需要评估；纯文本、HTML、字幕等格式按实际字符计费、无最低扣费，先把内容转成文本更省额度。作者还提醒，涉及密码和验证码的“Agent 自动注册”提示词、带邀请码的链接和号商代领都不宜使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://onehack.st/t/adaption-labs-1-000-free-credits-no-card-deepseek-qwen-model-training/328085">Adaption Labs — 1,000 free credits , no card: DeepSeek , Qwen ...</a></li>
<li><a href="https://support.deepl.com/hc/en-us/articles/360021200939-DeepL-API-plans">DeepL API plans – DeepL Help Center | How Can We Help You?</a></li>
<li><a href="https://www.deepl.com/en/developers">DeepL for Developers</a></li>

</ul>
</details>

**标签**: `#free API credits`, `#LLM APIs`, `#DeepL`, `#open-source models`, `#pricing transparency`

---

<a id="item-tech-news-5"></a>
### [MiniMax 研究员称用 732 亿 token 蒸馏出零推理 token 的英中规则翻译器](https://x.com/saladday/status/2138515899762237756) ⭐️ 5.0/10

MiniMax 研究员 saladday 在推文中称，团队用一个 MiniMax 内部模型消耗 732 亿 token，把英译中能力蒸馏成 20,916 行 Python 代码——由词典和大量 if-else 分支构成，运行时不消耗任何模型 token。他称现在可以为一段 Python 代码绘制“缩放曲线”，且尚未看到上限，接下来会继续投入更多算力，看规则式翻译器能否超过神经翻译模型。这条推文没有给出基准测试、与神经基线的质量或延迟对比、方法细节，除 token 数与代码行数外也没有可复现材料，因此“我们解决了翻译”是作者的主张，而非已验证的结果。

twitter · saladday · 12月31日 06:01

**「Heuristic Learning 是什么」** 该做法受 Trinkle23897（Jiayi Weng）提出的 Heuristic Learning 启发：让模型持续改写显式代码与规则，而不是依赖梯度更新；作者认为在线学习与持续学习可以由此部分解决，并称其为“下一个范式”的候选。据其 GitHub 与博客，这一思路已被扩展到符号化视觉分类（HL-ImageNet，用非神经网络代码流水线在受限的 ImageNet 式感知任务上测试代码式启发式更新能走多远）和医疗领域（Medical Heuristic Learning，用 LLM 从结构化医疗数据学习可解释、可审计的临床决策规则）。

**「对使用者的实际意义」** 对考虑采用的团队而言，目前可判断的只有一种成本结构：一次性投入 732 亿 token 的离线生成，换取运行时零模型 token 的规则式程序。由于推文未提供与神经翻译基线在质量或延迟上的对比，也未说明所附 demo 的覆盖范围，尚无法据此评估它能否替代现有机器翻译方案；任何评估都需要等待基准数据或技术报告。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Trinkle23897">Trinkle23897 (Jiayi Weng) · GitHub GitHub - Trinkle23897/learning-beyond-gradients: Heuristic ... Learning Beyond Gradients - trinkle23897.github.io Jiayi Weng - n+e&#x27;s blog Jiayi Weng on X: &quot;@ColinYu14116982 That’s exact why you need ... Medical Heuristic Learning: An LLM-Driven Framework for ... Medical Heuristic Learning: An LLM-Driven Framework for ...</a></li>
<li><a href="https://trinkle23897.github.io/learning-beyond-gradients/">Learning Beyond Gradients - trinkle23897.github.io</a></li>

</ul>
</details>

**标签**: `#machine-translation`, `#program-synthesis`, `#knowledge-distillation`, `#symbolic-ai`, `#llm-research`

---

<a id="item-tech-news-6"></a>
### [开发者称 AI 视频模型比文字模型更不挑显存](https://x.com/lxfater/status/2138513740303884385) ⭐️ 5.0/10

开发者 @lxfater 发帖称，本地运行 AI 视频模型对显存的要求反而低于文字模型，并列举 h3-ncnn-vulkan 运行 MiniMax-H3、以及 AtomicChat 的 3-bit 量化版 MAGI-2 两个例子。帖文给出的解释是：文字模型逐词生成，每吐一个词都要重新搬运一遍权重，卡在显存带宽上；视频模型每步把几万个画面块打包一起算，权重搬进来一次可反复复用，瓶颈更多是计算量，因此个人端可以把权重放在内存和硬盘里按块送进显卡。这是一条个人观察帖，未附代码、基准测试或可复现数据，其中的显存数字分别引自帖文所称的"官方估算表"和 AtomicChat 的量化版本。

twitter · lxfater · 12月31日 05:53

**「相关项目与已记录数据」** MAGI-2 是 Sand.ai 于 2026 年 12 月 28 日以开放权重发布的 482B 音视频模型，官方给出的本地运行硬件要求为 8 张 GPU、约 240GB 显存和约 1TB 磁盘（tool-2-3）。AtomicChat 的 MAGI-2-W3A8 是其 3-bit 量化版本，模型卡记录在 12GB 显存的 RTX 5070 上生成一条带立体声视频耗时 11 分 23 秒、GPU 峰值占用 7.80 GiB，但系统内存在建图阶段达到 46.63 GB、推理过程中为 27.12 GB（tool-2-1）。h3-ncnn-vulkan 的仓库示例使用 MiniMax H3 基础模型输出 24 fps、带生成式立体声音频的视频（tool-1-1），另有第三方报道称它无需 CUDA、PyTorch 或 Python 即可在任意支持 Vulkan 的 GPU 上运行，最低显存要求为 3.5 GB，略高于帖文所称的"不到 3GB"（tool-1-3）。

**「对本地部署的影响」** 如果帖文的判断成立，本地跑视频模型的选卡逻辑会从"显存能否装下模型"转向"算力是否足够、内存与磁盘能否支撑权重分块读取"。但帖文本身没有给出可复现的测试，据此规划硬件前仍需自行验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/nihui/h3-ncnn-vulkan/blob/master/">MiniMax-H3 ncnn Vulkan - GitHub</a></li>
<li><a href="https://comfyui-wiki.com/en/news/2026-12-01-h3-ncnn-vulkan">MiniMax H3 on Any Vulkan GPU: No CUDA, No PyTorch, No Python</a></li>
<li><a href="https://huggingface.co/AtomicChat/MAGI-2-W3A8">AtomicChat/MAGI-2-W3A8 · Hugging Face</a></li>
<li><a href="https://cldnavi.com/en/blog/magi-2-open-weights-guide-2026/">MAGI-2 Complete Guide (2026): A 482B Audio-Video Model Goes ...</a></li>

</ul>
</details>

**标签**: `#ai-video-generation`, `#model-quantization`, `#gpu-memory`, `#inference-optimization`, `#open-source-ai`

---

<a id="item-tech-news-7"></a>
### [YiMu v1 开放权重：用文本指令实时控制说话头像](https://x.com/UPD000/status/2138512444918046953) ⭐️ 5.0/10

开发者 UPD000 发帖称，YiMu v1 已开放权重，这是一个 4.15 GB 的 LoRA，叠加在 MiniMax-H3 Ref2VA 之上：一张参考图确定人物与场景，一段 15 秒语音样本确定音色，随后由文本指令按顺序控制台词、停顿、手势和场景切换。按帖中描述，生成以分块方式进行，每条指令覆盖 17 帧，配合 Pika H3 Flex LoRA 时每个音视频块用四步生成，输出为 1344x768、24 fps 与 32 kHz 立体声，适用于写实人物与风格化角色，并支持前倾、起身等全身动作、拿起杯子等物体交互以及中途更换外套颜色的场景编辑。帖中同时列出限制：连同 MiniMax-H3 基座与 Pika LoRA，检查点约需 140 GiB 磁盘空间，环境要求为 Linux、Python 3.12 与 CUDA 12.6 的 NVIDIA 驱动，权重遵循排除欧盟、英国、韩国和美国的 MiniMax H3 社区许可证。上述规格与效果均为该帖自述，帖中未提供基准测试或评测数据。

twitter · UPD000 · 12月31日 05:47

**「基座模型与自测指标」** YiMu v1 并非独立模型，而是挂在 MiniMax-H3 Ref2VA 这一视频-音频基座上的适配器，Hugging Face 上的 YiMu-VidGen/YiMu-v1 仓库同样说明其提供的是用于 MiniMax-H3 Ref2VA 的 4.15 GB LoRA。项目主页给出的自测结果显示，YiMu v1 的指令跟随得分为 78.98，比 MiniMax-H3 高 2.42 分，但在时间定位（动作是否按预定时间开始）上为 46.17，低于 MiniMax-H3 的 60.49；这些数字来自项目方页面，尚无独立复现。

**「部署门槛」** 对考虑自托管的团队，最直接的障碍是许可地域限制：MiniMax H3 并非 Apache 2.0 或 MIT 授权，其社区许可证把适用地域限定为排除美国、欧盟、英国和韩国的范围，这四个地区若要本地部署需另行取得授权。据 TechTimes 报道，该社区许可协议自 2026 年 8 月 2 日生效。叠加帖中提到的约 140 GiB 检查点占用与 CUDA 12.6 驱动要求，这些地区的开发者在评估 YiMu v1 之前需要先解决授权与硬件预算问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/YiMu-VidGen/YiMu-v1">YiMu -VidGen/ YiMu - v 1 · Hugging Face</a></li>
<li><a href="https://yimu-vidgen.github.io/">YiMu : Direct Your Avatar in Real Time with Versatile Control</a></li>
<li><a href="https://minimaxh3.co/open-source/license">MiniMax H3 License Explained: Commercial Use &amp; Restrictions</a></li>
<li><a href="https://www.techtimes.com/articles/322904/20260804/minimax-h3-open-weights-exclude-us-eu-uk-korea-local-deployment.htm">MiniMax H3 Open Weights Exclude US, EU, UK, and Korea From ...</a></li>
<li><a href="https://minimax-h3.wiki/local/minimax-h3-license/">MiniMax H3 license for local deployment</a></li>

</ul>
</details>

**标签**: `#generative-ai`, `#video-generation`, `#open-weights`, `#real-time-inference`, `#avatars`

---

<a id="item-tech-news-8"></a>
### [Unsloth v0.1.944-beta 推出 Creative Studio：本地一体化图像、视频与语音生成](https://x.com/OLDPANN/status/2138511401841033353) ⭐️ 5.0/10

开源项目 Unsloth 在 v0.1.944-beta 中推出跨平台桌面工作台 Creative Studio，把图像生成、带声音的视频、语音合成与音色克隆、音乐分轨和本地聊天整合进一个应用，支持 macOS、Windows 和 Linux，Windows x64 安装包 28.8 MB、macOS dmg 29.1 MB。模型侧统一调用 MiniMax-H3、FLUX 3、Qwen-Image-2.1、LTX-2.5、Kokoro 与 PocketTTS，Qwen3-TTS 可用约 10 秒音频克隆音色，聊天界面提供 OpenAI 兼容 API；Windows/Linux 新装默认不再打包 PyTorch（下载量减少 1–2 GB），只有在点击 Train 训练 LoRA 时才按需下载，日常推理默认走 GGUF。项目方称 Qwen4 解码提速超过 10%、RTX 5090（Windows）上小 safetensors 快 2.5–12 倍、Linux 下 16 GB RX 9060 XT 跑 Krea-2-Turbo 从 32–55 秒降到约 15 秒，但这些数字均为项目自述、未附测试方法；核心为 Apache-2.0、桌面/UI 为 AGPL-3.0，且仍是 beta 版本。

twitter · OLDPANN · 12月31日 05:43

**「背景」** Unsloth 是用于运行与训练 LLM 和扩散模型的开源项目，提供 Unsloth Desktop 桌面应用、Unsloth Studio 网页界面和 Unsloth Core 代码版三种使用方式（tool-2-2），官方 Creative Studio 页面也将其描述为免费开源、可在本机运行（tool-2-1）。在此之前的 v0.1.924-beta 修复了 Linux 上 NVIDIA 驱动 590 及更新版本、X11 环境下桌面端聊天滚动卡顿的问题，并让 Linux 安装包为 RX 9060 XT 安装 ROCm 版 torch 而非 CPU 版（tool-2-3）。

**「影响」** 对希望把多个本地生成工具合并的用户，最直接的行动点是依赖方式的变化：Windows/Linux 新装不再默认下载 PyTorch，需要训练 LoRA 时才按需安装，因此首次训练前需要额外的下载时间和网络条件。第三方汇总的 v0.1.944-beta 发布说明列出了与推文相同的 RTX 5090 与 RX 9060 XT 数字（tool-3-1），说明这些性能声明可追溯到项目发布说明，但仍属项目方自述、未公开测试方法；重度视频渲染依旧依赖本机显卡与磁盘空间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://unsloth.ai/creative">Unsloth Creative Studio</a></li>
<li><a href="https://github.com/unslothai/unsloth">GitHub - unslothai/ unsloth : Run and train LLMs and diffusion models...</a></li>
<li><a href="https://whatsnew.fyi/product/unsloth/releases/v0.1.924-beta">unsloth v 0 . 1 .924- beta release notes · What&#x27;s New</a></li>
<li><a href="https://newreleases.io/project/github/unslothai/unsloth/release/v0.1.944-beta">unslothai/unsloth v0.1.944-beta on GitHub - NewReleases.io</a></li>

</ul>
</details>

**标签**: `#open-source`, `#generative-ai`, `#local-inference`, `#release-announcement`, `#ai-tooling`

---

<a id="item-tech-news-9"></a>
### [千问 Qwen-Audio-4-ASR 以 1.58% 词错率居 Artificial Analysis 非流式榜第一](https://x.com/Starmanwhoo/status/2138518357481787842) ⭐️ 4.0/10

一条社交帖引述 Artificial Analysis 对 Qwen-Audio-4-ASR 的测试结果称，该模型以 1.58% 的词错率排在榜单第一，与 Seed ASR 2.5 的 1.59% 仅差 0.01 个百分点。帖中另给出一组转写速度对比：一小时英文录音，千问约 94 秒转完，Seed 约 128 秒。发帖者同时强调这是非流式测试，不能用来估算实时字幕延迟，并提到阿里在相隔一天的时间内先后发布了 qwen-image 与 qwen-audio。需要注意的是，这些数字来自单条帖子的转述，帖内没有模型卡、测试数据集、对比基线，也没有授权与可用性信息。

twitter · Starmanwhoo · 12月31日 06:11

**「背景」** 词错率（WER）指被错误转写的词占全部词数的百分比，是语音识别的通用指标，数值越低越好。Artificial Analysis 的非流式语音转文字榜单使用词错率指数 AA-WER v2.2 排名，由三个数据集加权构成：AA-AgentTalk 占 50%、VoxPopuli-Cleaned-AA 占 25%、Earnings22-Cleaned-AA 占 25%。

**「影响」** 对要做实时字幕或语音交互的团队来说，1.58% 不能当作延迟指标：该测试是非流式的，帖中"一小时音频约 94 秒"描述的是批量转写吞吐，而非流式场景下的响应延迟。另外，与 Seed ASR 2.5 的差距只有 0.01 个百分点，单凭这一项榜单排名不足以在两者之间做出选型判断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/speech-to-text/non-streaming">Speech to Text ( ASR ) Providers Leaderboard ... | Artificial Analysis</a></li>

</ul>
</details>

**标签**: `#speech-recognition`, `#alibaba-qwen`, `#model-releases`, `#benchmarks`, `#ai-industry`

---

<a id="item-tech-news-10"></a>
### [推文推荐 FreeVideo：称 8GB 显存即可本地运行 MiniMax H3](https://x.com/0xLorne94/status/2138515433812549684) ⭐️ 4.0/10

一条 2026 年 12 月 31 日的推文推荐了开源项目 FreeVideo，称它能在自己电脑上运行 MiniMax H3 视频模型，最低只需 8GB 显存和 16GB 内存。推文列出的能力包括：用文字生成带声音的视频、用一张照片作为开头、多写几行提示词批量生成（每行出一个视频），以及接入 Claude Code 或 Codex 后由智能体写故事、画参考图、生成各镜头并拼成短片，视频、声音和字幕还能在时间线上继续剪辑。硬件门槛方面，Windows 和 Linux 需要 RTX 30 系列或更新的 N 卡，Mac 仅支持 Apple 芯片，两端都有安装包，首次生成需要下载模型。推文还称项目已有六千多星、代码采用 Apache 2.0，但这些数字和“8GB 显存就能跑”的说法都出自这条推广帖本身，帖中没有给出显存占用、生成速度或画质的实测数据。

twitter · 0xLorne94 · 12月31日 05:59

**「背景」** FreeVideo 并不是这条推文才带出来的项目：其 GitHub 仓库（FlashML-org/FreeVideo）自述可在低至 8GB 显存、16GB 内存的机器上运行 MiniMax H3，并自动适配硬件（tool-1-1）。有第三方介绍称它是一个面向消费级 GPU 的本地推理引擎，基于 OpenVDN 的 8 步 VDN-H3 模型与 Video DeltaNet 的混合注意力，通过协调显存、系统内存与磁盘来调整权重放置、计算精度和注意力核（tool-1-3）；早在 2026 年 10 月就有报道称该项目可在 8GB 显存的 GPU 上本地运行 MiniMax H3（tool-1-2）。

**「影响」** 对考虑本地部署的用户来说，除了硬件门槛还有一层许可问题：有报道称 MiniMax 于 2026 年 8 月 3 日开放了 Hailuo 3（H3）权重，但其许可排除了在美国、欧盟、英国和韩国的本地部署（tool-3-2）。推文所说的 Apache 2.0 指的是 FreeVideo 的代码，并未涉及模型权重本身的许可条款，因此跨地区用户在下载模型前需要先确认自己是否被允许本地运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/FlashML-org/FreeVideo">GitHub - FlashML-org/ FreeVideo : Make videos on the computer you...</a></li>
<li><a href="https://artrealmai.com/article/freevideo-minimax-h3-8gb-vram-local-video">FreeVideo Runs MiniMax H3 Locally on 8 GB GPUs - ArtRealmAI</a></li>
<li><a href="https://github.com/warkshow/FreeVideo-MiniMax-H3">GitHub - warkshow/FreeVideo-MiniMax-H3: Make videos on the ...</a></li>
<li><a href="https://hermosso.com/blog/hailuo-3-guide">Hailuo 3 ( MiniMax H 3 ): What It Is and How to Try It ( 2026 ) | Hermosso</a></li>

</ul>
</details>

**标签**: `#video generation`, `#open source`, `#local inference`, `#AI tooling`, `#consumer hardware`

---

<a id="item-tech-news-11"></a>
### [单文件编码 Agent Ry：免装 Node，但无沙盒隔离](https://x.com/OharaNiko/status/2138512286524314029) ⭐️ 4.0/10

开发者 @OharaNiko 发推介绍了一个名为 Ry 的编码 Agent，称其全部功能集中在单个文件中，无需安装 Node 或折腾依赖包，一条命令编译后即可在 macOS、Linux 和 WSL 上运行。按推文转述的说明，Ry 可接入 Codex、MiniMax 或 OpenRouter 作为模型后端，也支持把 git diff 直接喂给它做只读代码审查。推文同时列出两项限制：它调用系统 curl 时会无视代理设置，且没有沙盒隔离，作者建议不要用于含密钥或自己不放心的仓库。这条推文本质上是对外部链接内容的转述，没有附带独立测试、版本信息或采用情况的数据。

twitter · OharaNiko · 12月31日 05:47

**「后端是什么」** 推文提到的 Codex CLI 是 OpenAI 的开源本地编码 Agent，运行在终端中，支持包括 OpenRouter 在内的多家模型提供商，可通过 OpenRouter 的统一 API 调用不同模型。因此“可接 Codex、MiniMax 或 OpenRouter”指的是模型后端的可替换性，而非 Ry 自带模型。

**「试用前需注意」** 推文自述的两条限制直接决定了适用场景：由于没有沙盒隔离，Agent 执行的命令不受约束，不宜指向含密钥或来源不可信的仓库；由于调用系统 curl 时忽略代理设置，在必须走代理的网络环境中可能无法正常访问模型接口。推文除一个外链外未说明项目的成熟度、版本或来源，这些结论目前只来自推文转述的说明文档，尚无第三方验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/docs/cookbook/coding-agents/codex-cli">Codex CLI Integration - OpenRouter</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#developer tools`, `#open source`, `#CLI tooling`, `#security`

---

<a id="item-tech-news-12"></a>
### [HappyWan 被指以三分之一价格压价，字节十天推出 Seedance 2.6](https://x.com/xtralite_ai/status/2138510342569226408) ⭐️ 4.0/10

一条 X 帖子转述《晚点 LatePost》的报道，称阿里巴巴新发布的视频模型 HappyWan 在 1080p 文生视频上的公开定价为每秒 1.2 元人民币，约为字节跳动 Seedance 2.5 的三分之一；帖子引述"字节内部人士"称内部评测发现 HappyWan 在部分场景已优于 Seedance 2.5，并称 HappyWan 正式发布十天后字节即推出 Seedance 2.6。同一报道还称，字节计划在 2027 年春节前后推出参数更大的 Seedance 3.0，原方案是让语言与视觉共享同一骨干网络、用两个输出头分别生成文本与视频，从而直接理解短提示词（此前需由独立语言模型先把短提示扩写成详细视觉描述），并支持视频生成后继续对话式逐段修改。需要强调的是，这些说法全部来自匿名信源和"据我们了解"，帖子未提供基准测试、架构细节或可复现证据；Seedance 3.0 的形态属于尚未发布的计划，而非已交付能力。

twitter · xtralite\_ai · 12月31日 05:39

**「HappyWan 是什么」** HappyWan 是阿里巴巴已上线的视频生成模型：外部资料显示它自 2026 年 12 月 7 日起在阿里云 Model Studio 与 Higgsfield 上可用，支持文本、首尾帧及参考图/视频输入，可生成 2 至 45 秒、最高 1080p 且带原生音频的片段，也能对已有视频进行编辑或延长。这为帖子中的价格比较提供了一个真实存在的产品对象，但外部资料并未证实"每秒 1.2 元"这一具体数字。

**「算力约束是现实变量」** 帖子提到，随着美国政府多项监管政策落地，中国公司在海外可获得的高端算力可能在几个月内显著收缩；外部报道同样显示，有分析人士认为若美国进一步收紧 AI 出口管制，中国 AI 开发者可能在包括新模型发布在内的进展上遭遇延迟。对需要大规模算力训练视频模型的团队来说，这直接影响 Seedance 3.0 这类更大参数模型的排期——而按帖子所述，字节目前把绝大部分高性能算力投向下一代大语言模型，视频模型内部争抢算力的压力会更大。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.datacamp.com/blog/happy-wan">Happy Wan: Alibaba&#x27;s Video Model, Benchmarks, and Pricing</a></li>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/happywan">HappyWan reference video generation model - Alibaba Cloud</a></li>
<li><a href="https://www.npr.org/2026/12/22/g-s1-160810/china-warns-of-countermeasures-if-u-s-enacts-congress-ai-export-controls">China warns of countermeasures if U . S . enacts Congress&#x27; AI export ...</a></li>

</ul>
</details>

**标签**: `#ai-video-generation`, `#competitive-landscape`, `#model-pricing`, `#china-ai-industry`, `#industry-analysis`

---

<a id="item-tech-news-13"></a>
### [四台 DGX Spark 环形组网，声称本地服务 1M 上下文 DeepSeek-V4.1-Flash-1214](https://x.com/bonellisystems/status/2138338031123787867) ⭐️ 4.0/10

X 账号 @bonellisystems 在一条七段推文的开头帖中称，他用 4 台 NVIDIA DGX Spark（合计 512 GiB 统一内存）通过 ConnectX-7 组成无交换机的环形网络，在本地以未经修改的 DeepSeek-V4.1-Flash-1214 权重提供服务，支持 100 万 token 上下文，且没有做微调、LoRA 或 abliteration。目前可获得的只有这条开头帖，其中没有吞吐、延迟等基准数据，也没有软件栈、并行方式或测试方法的说明，因此该配置的实际表现无法核实。

twitter · bonellisystems · 12月30日 18:14

**「背景」** DeepSeek-V4.1-Flash-1214 是 2026 年 12 月 14 日发布的开放权重多模态推理模型，在 V4.1 Flash 与 1017 版本基础上改进，支持图像与文本输入、文本输出，并带有 100 万 token 的上下文窗口。DeepSeek 的说明称，相比 V4.1-Flash-1017，1214 版本在保持总输出长度相当的同时，通过并行工具调用减少了工具调用往返与等待时间。

**「影响」** 对想自建本地推理集群的人，这类四机拓扑已有官方与第三方参照：NVIDIA 在 SC26 公布的 DGX Spark HPC Developer Kit 支持四台设备各自通过 ConnectX-7 直连相邻两个节点组成环形、无需购买或配置交换机，官方博客也描述了借助 ConnectX-7 与 RoCE 扩展到 8 节点，以便把模型放进内存并提升吞吐；第三方也已发布四机环形与交换机方案的搭建、NCCL 设置与结果记录。但这条推文没有给出任何基准，读者暂时无法据此判断该配置能否在 1M 上下文下达到可用的性能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214">deepseek-ai/DeepSeek-V4.1-Flash-1214 · Hugging Face</a></li>
<li><a href="https://lmstudio.ai/models/deepseek-v4.1-flash-1214">DeepSeek V4.1 Flash 1214 - lmstudio.ai</a></li>
<li><a href="https://petronellatech.com/blog/4-dgx-sparks-switch-or-switchless-ring/">DGX Spark Cluster : 4 to 8 Nodes , Switch vs Ring</a></li>
<li><a href="https://whitepapers.openzeka.com/papers/dgx-spark-switchless-ring-tensor-parallel/">TP 4 Inference on a 4 × DGX Spark Cluster Without a Switch</a></li>
<li><a href="https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/">Running Frontier-Class AI Models Across 8 NVIDIA DGX Spark Nodes</a></li>

</ul>
</details>

**标签**: `#local-llm-inference`, `#nvidia-dgx-spark`, `#gpu-clustering`, `#model-serving-infrastructure`, `#open-weight-models`

---

<a id="item-tech-news-14"></a>
### [BLACKBOX AI 宣称开源权重后门检测工具 WeightGuard-4B](https://x.com/HBDS791095/status/2138246088486449638) ⭐️ 4.0/10

社交媒体账号 @HBDS791095 发帖称，BLACKBOX AI 已在 Hugging Face 开源 Apache-2.0 许可的权重安全工具 BLACKBOX-WeightGuard-4B（基于 Qwen3-4B-Instruct-2507），主打纯 CPU 的权重级后门检测、LoRA 免重训修复与抗消融（abliteration）加固。该帖转述的官方模型卡数据包括：无需后门样本、纯 CPU 1.3 秒检出隐藏触发器并反向合成可复现的触发文本；0.46 秒剔除危险的输出耦合与触发方向以“修复”被投毒的 LoRA；加固版在白盒强行消融后的越狱成功率从 30.35% 降至 0.32%，同时 MMLU-Pro 由 50.0% 升至 50.5%、MBPP 保持 83.0%。帖子还称工具会输出 CI 退出码、GitHub Code Scanning 的 SARIF v2.1.0 报告与 OWASP CycloneDX v1.6 ML-BOM，并在 1,305 个真实模型/LoRA 上报告 42/42 召回、0/39 误报以及 PADBench 盲测 Macro AUROC 0.9621。需要强调的是，该帖未附模型卡或仓库链接、正文在中途被截断，上述性能与评测数字目前均无独立佐证，应视为发帖者转述的主张而非已验证结果。

twitter · HBDS791095 · 12月30日 12:09

**「背景」** 后门检测研究长期以黑盒路线为主，例如 AEVA 处理的是模型完全黑盒、只能访问最终输出标签的硬标签检测问题，而帖子所推的“权重级”检测则直接分析权重矩阵本身（tool-1-3）。另一条相关线索是社区常用的 abliteration（消融去审查）：通过移除模型的拒绝方向来消除拒答行为，Hugging Face 上已存在此类现成的 abliteration LoRA 适配器（tool-1-2）。

**「影响」** 对需要在 CI 中筛查大量第三方模型与 LoRA 的团队而言，“无需运行模型、无需已知触发器”的权重静态筛查确实对应真实痛点：现有检测方法多需带测试输入运行模型，在触发器未知、要筛查上千个适配器时并不实用（tool-3-2），而已有的权重空间方法正是直接分析 LoRA 权重矩阵、不运行模型（tool-3-3）。但在 Hugging Face 上的模型卡、代码仓库与可复现评测得到核实之前，这些召回率、误报率和越狱率数字不宜直接作为接入或采购依据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/MachineElves/Qwen4-35B-A3B-abliteration-LoRA">MachineElves/Qwen4-35B-A3B- abliteration - LoRA · Hugging Face</a></li>
<li><a href="https://arxiv.org/abs/2110.14880">[2110.14880] AEVA: Black - box Backdoor Detection Using...</a></li>
<li><a href="https://arxiv.org/abs/2602.15195">Weight space Detection of Backdoors in LoRA Adapters</a></li>
<li><a href="https://openreview.net/pdf?id=x1UDCd6Pjp">WEIGHT SPACE DETECTION OF BACKDOORS IN LORA ADAPTERS</a></li>

</ul>
</details>

**标签**: `#ai-security`, `#model-supply-chain`, `#open-source-ai`, `#backdoor-detection`, `#mlops-ci-cd`

---
{% endraw %}
