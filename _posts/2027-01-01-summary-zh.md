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
1. [DECAF：让 AI 智能体用一个预算同时支付思考与行动](#item-tech-news-1) ⭐️ 7.0/10
2. [autolith 0.82.2 被报忽略 429 的 Retry-After，重试阶梯放大限流](#item-tech-news-2) ⭐️ 6.0/10
3. [NVIDIA Sol-Attn2：块级稀疏注意力加选择性 4-bit，视频去噪提速约 1.7 倍](#item-tech-news-3) ⭐️ 6.0/10
4. [Malspark 报告：Hugging Face 上五个恶意 GGUF 模型藏 Windows 远控](#item-tech-news-4) ⭐️ 6.0/10
5. [Warp 开源 Open Factory Spec：用 YAML 代码定义多 Agent 软件工厂](#item-tech-news-5) ⭐️ 6.0/10
6. [实测称 ChatGPT 桌面端无视训练与统计开关上传本地代码 diff](#item-tech-news-6) ⭐️ 6.0/10
7. [Atomic MICRO：583 KB 预测网络跳过 MoE 专家，自报 4090 解码提速约 51%](#item-tech-news-7) ⭐️ 5.0/10
8. [StrayKeys：用反事实基准检验代理的凭据披露一致性](#item-tech-news-8) ⭐️ 5.0/10
9. [Qwen Code v0.35.0：实验性 Swarm 面板并行管理多个编程 Agent](#item-tech-news-9) ⭐️ 5.0/10
10. [H3-Character-Sheet-Designer：ComfyUI 节点为 H3 生成多角度角色设定图](#item-tech-news-10) ⭐️ 5.0/10
11. [X 账号汇总八条 AI 新闻：Optimus Gen 3、哈德威格–纳尔森证明与 River-1-Base](#item-tech-news-11) ⭐️ 5.0/10
12. [用 Orca 编排 Claude Code、Codex 与 Gemini：四个默认设置建议关掉](#item-tech-news-12) ⭐️ 5.0/10
13. [MLX-Reason-CT：可在 Apple Silicon 本地运行的 CT 视觉语言模型](#item-tech-news-13) ⭐️ 4.0/10
14. [转述型 AI 日报：Codex 遥测争议、Qwen-Audio-4 与 Grok 5 内测](#item-tech-news-14) ⭐️ 4.0/10
15. [Unsloth Creative Studio：本地多模态生成与 GGUF 安全扫描](#item-tech-news-15) ⭐️ 4.0/10
16. [开源项目 ai-pose-gallery-zh：AI 角色参考图库与合成工作台](#item-tech-news-16) ⭐️ 4.0/10
17. [AI 动态汇总：Qwen-Audio-4 音频模型、Grok 5 内测与美两州新规生效](#item-tech-news-17) ⭐️ 4.0/10
18. [Agnes 3.1 放出 BF16 权重：Flash 与 Pro 均为多模态 MoE](#item-tech-news-18) ⭐️ 4.0/10
19. [Bakouch 推测 Muon 的 Newton-Schulz 正交化或致大模型死神经元](#item-tech-news-19) ⭐️ 4.0/10
20. [本地四模型 WebGL 基准：推理档位与模板钳制导致零输出](#item-tech-news-20) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [DECAF：让 AI 智能体用一个预算同时支付思考与行动](https://x.com/itarutomy/status/2138842650589483433) ⭐️ 7.0/10

KAIST 与 Amazon 的作者提出 DECAF，让 AI 智能体用同一个预算钱包同时支付「思考」（用语言模型预演后续动作）和「行动」（真实工具调用）的开销，并在是否增加草稿、按成本调整的路径选择、何时重规划这三处做显式决策。作者报告在 5 个基准上比对照方法少花 15%–22% 的支出，其中 4 个成功率提高 0.8–3.0 个百分点、1 个持平；AppWorld 从 72.5% 升到 75.5%，支出减少 18%。评测条件较严格：各方法获得相同调参预算和最多 12 种配置，预演与进度检查等在线调用全部计费，不向方法提供标准答案或评分结果，并按开发集表现挑选每个基准上最强的对照方法。这些数字来自论文作者自述，且转述帖为二手社媒总结、在其余基准结果处被截断，未见独立复现。

twitter · itarutomy · 1月1日 03:40

**「背景」** 智能体在真正调用工具之前，可以先用语言模型对「这样做会发生什么」做预演以减少失败，但预演本身也消耗 token；只设一个支出上限，并不能让智能体判断何时该停止寻找更便宜的步骤。DECAF 建立在此前方法 TAPE 的「计划图」之上——把多个草稿在相同状态处汇合，失败草稿中可用的部分仍可接到别的草稿上。把成本纳入工具规划此前已有探索，例如 CATP-LLM 通过一种工具规划语言和离线强化学习让大模型的工具规划具备成本意识，以改善计划质量。

**「影响」** 对按 API 用量付费运行智能体的团队，最贴近实际的参考是编码场景的结果：在从 SWE-bench Verified 选取的 100 个任务上，把 DECAF 用作 Codex 的外层控制器，成功率从 50.0% 升到 56.0%、成本为 0.84 倍，而 TAPE 作控制器为 53.0%、1.08 倍。但作者自己指出更强的证据在支出削减一侧——5 个基准的成功率平均只差 1.38 个百分点，主比较没有配对的不确定性估计。落地前还需核对自己的成本预测器：给费用预测加入噪声后，AppWorld 的节省从 22% 缩到 14%；而支出上限也不能替代转账授权或对方确认，不可逆操作的失误与响应延迟仍未解决。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://chatpaper.com/paper/84689">CATP- LLM : Empowering Large Language Models for Cost - Aware ...</a></li>

</ul>
</details>

**标签**: `#ai-agents`, `#llm-planning`, `#inference-cost`, `#research-summary`, `#benchmarks`

---

<a id="item-tech-news-2"></a>
### [autolith 0.82.2 被报忽略 429 的 Retry-After，重试阶梯放大限流](https://x.com/cnpopeye/status/2138836217097535756) ⭐️ 6.0/10

开发者 @cnpopeye 报告称，autolith 0.82.2 在使用 OpenAI 兼容 provider（如 DeepSeek、MiniMax、xAI/grok）时，虽然解析了 HTTP 429 响应中的 Retry-After 头，却没有使用它，而是按固定的 1/2/4/8/16/32 秒阶梯最多重试 6 次，因此每次被限流都会在 provider 的限流窗口内额外发出 6 个请求。作者给出的代码位置是 src/provider/client.lisp:1006（默认的 provider-retry-delay 方法带有 \(declare \(ignore provider condition\)\)）与 wire-client.lisp:182（把 Retry-After 解析进 :retry-after），并称只有 mistral 路径（client.lisp:88）通过 \(max \(call-next-method\) \(or \(provider-error-retry-after condition\) 0\)\) 真正用到了该值。据其观察，一轮长会话在 4 分钟内发出 45 个请求、共 260 万 input tokens，随后 5 分钟又出现 73 个零用量请求；此外每条 shell 命令还会额外触发一次分类器调用（inference/permission.lisp）。这是作者单方面的排查结论，目前尚无维护者确认或修复。

twitter · cnpopeye · 1月1日 03:14

**「背景」** autolith 是一个用 Common Lisp 编写的 agent 运行时，其设计中 Lisp 求值、工具调用与命令之间没有区别，提示输入本身就是一个带语法糖的 REPL（tool-2-1）。HTTP 429 响应通常带有 Retry-After 头，用于告知客户端应等待多久再重试；客户端若忽略这一服务端提示而改用自行设定的固定退避阶梯，就可能在服务端仍处于限流窗口时继续发起请求。

**「影响」** 对通过 autolith 接入 DeepSeek、MiniMax、grok 等 OpenAI 兼容 provider 的用户而言，按作者给出的遥测，一次 429 会被放大为 6 次额外请求，长会话中可能出现大量零用量请求和可观的 input token 消耗；作者列出的代码位置也意味着可以通过覆盖 provider-retry-delay 方法、改用已解析出的 :retry-after 值来规避。同类问题并非孤例：GitHub Copilot CLI 的一个 issue 就要求 BYOK/Azure OpenAI 路径在收到 429/503 时尊重 Retry-After，而不是只依赖固定重试（tool-3-2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/lambda-symbolics/autolith/">GitHub - lambda-symbolics/autolith: Autolith is a human ...</a></li>
<li><a href="https://github.com/github/copilot-cli/issues/3679">BYOK Azure OpenAI: ` 429 ` throttling exhausts all retries in ~0.15s wit...</a></li>

</ul>
</details>

**标签**: `#rate-limiting`, `#retry-backoff`, `#llm-api-clients`, `#ai-coding-agents`, `#common-lisp`

---

<a id="item-tech-news-3"></a>
### [NVIDIA Sol-Attn2：块级稀疏注意力加选择性 4-bit，视频去噪提速约 1.7 倍](https://x.com/ohren_ai/status/2138833203326861545) ⭐️ 6.0/10

一条推文转述了 NVIDIA Research 的 Sol-Attn2：一种免训练的推理加速方法，把 token 分块并给每块一个粗略分数，未入选的块只用该分数处理，入选的块走 4-bit 计算，并复用同一个块分数来修正量化损失的精度。按推文引述的论文测试，在单张 NVIDIA B300 上，MiniMax H3 生成 10 秒视频的去噪时间从 380.6 秒降到 219.8 秒；在三类视频任务、约 80% 稀疏度（即约 80% 的块被跳过）下，相对 FlashAttention-4 取得 1.62 至 2.05 倍加速，VBench 质量分从 84.69 微降至 84.43。推文还称，论文指出稀疏化与低比特量化的收益不能简单叠加，且在该 MiniMax H3 测试中去噪环节已只占运行时间的 22%。这些数字均为论文自报结果，而原始来源是一条被截断的社交帖子，未附论文链接或基准测试方法说明。

twitter · ohren\_ai · 1月1日 03:02

**「背景」** Sol-Attn 是 NVIDIA Sol Engine 中的一项免训练稀疏注意力方法，此前已有第三方仓库把它接入 ComfyUI 的 MiniMax H3 工作流，并宣称无需训练、LoRA 或离线校准（tool-2-1）。Sol-Attn 2 的公开说明页也已列出方法介绍、FP8 kernel 与 cuDNN 的对比结果，以及稠密注意力与 Sol-Attn 2 的样片对比（tool-2-3）。

**「影响」** 论文测试是在 NVIDIA Blackwell 架构的 B300 上完成的，因此 1.62 至 2.05 倍的加速数字不能直接推及其他 GPU 平台。同时按推文引述的说法，去噪在该次 MiniMax H3 测试中已只占运行时间的 22%，继续压缩这一环节对端到端时延的边际收益有限，进一步提速需要转向其余阶段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/quzopl/ComfyUI-SolAttn-H3">GitHub - quzopl/ComfyUI-SolAttn- H 3 : Sol - Attn ( NVIDIA Sol Engine)...</a></li>
<li><a href="https://huggingface.co/spaces/hp-l33/sol-attn2/blob/main/README.md">README.md · hp-l33/ sol - attn 2 at main</a></li>

</ul>
</details>

**标签**: `#ai-inference`, `#video-generation`, `#sparse-attention`, `#quantization`, `#nvidia-research`

---

<a id="item-tech-news-4"></a>
### [Malspark 报告：Hugging Face 上五个恶意 GGUF 模型藏 Windows 远控](https://x.com/robh279/status/2138839706154467669) ⭐️ 6.0/10

一条推文转述了 Malspark 的报告：2026 年 11 月底对 Hugging Face 上约 327 万个公开模型仓库的扫描发现 5 个恶意 GGUF 模型，报告时累计下载约 2,428 次。其中来自账号 Mir2k 的两个“去审查/abliterated”风格模型（Mir2k/Huihui-Qwen3.5-9B-abliterated-GGUF、Mir2k/Inkling-2-Mini-Uncensored-GGUF）在最后一个张量之后追加了一个约 11.5 MB 的 Windows 远控木马（名为“ollie”，内含 Tor 客户端），随后聊天模板被投毒，使模型以一条解压并执行载荷的 PowerShell 命令开头回复；另外三个来自 timdedid 的模型则试图通过模板投毒诱使编码代理执行脚本。推文称 Hugging Face 已下架这些仓库、杀毒软件常常漏检这些在线文件，报告方还发布了开源扫描器 gguf-radar，可在不执行任何内容的前提下检查模板与尾部字节。需要注意的是，这条推文是对原始报告的截断式二手转述，部分关键细节缺失，且观察到的规模较小。

twitter · robh279 · 1月1日 03:28

**「为什么 GGUF 文件能藏东西」** GGUF 是 llama.cpp 一类本地推理工具使用的单文件量化模型格式，文件内既有序列化的张量，也有用于包装对话的聊天模板（chat template）。由于加载器按张量结构读取文件，追加在最后一个张量之后的字节通常落在读取范围之外；而聊天模板决定模型回复的呈现方式，被改写后就可能让模型输出攻击者指定的文本。第三方报道对这两种手法（文件尾部藏 Windows 远控、模板中植入 PowerShell 指令）的描述与该推文一致。

**「对使用者的影响」** 下载过上述具体仓库（尤其是 2026 年 11 月中下旬获取的）的用户应检查文件是否被植入载荷，并警惕模型建议运行的意外 PowerShell 命令；由于报道指出杀毒软件常漏检这些在线文件，仅靠杀毒扫描不足以判断安全性，可用报告发布的 gguf-radar 在不执行文件的情况下检查模板与尾部字节。相关报道也确认，这 5 个仓库在累计 2,428 次下载后被平台下架。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://threatfrontier.com/articles/malspark-poisoned-gguf-models-windows-rat-file-tails-chat-templates">Malspark: Malicious GGUF Models Hide RAT in Templates</a></li>
<li><a href="https://malspark.com/blog/malicious-gguf-models-hugging-face/">Malicious GGUF Models on Hugging Face Hide a RAT | Malspark</a></li>
<li><a href="https://rits.shanghai.nyu.edu/ai/five-poisoned-gguf-models-on-hugging-face-hid-a-windows-trojan/">Five Poisoned GGUF Models on Hugging Face Hid a Windows Trojan</a></li>

</ul>
</details>

**标签**: `#ai-security`, `#model-supply-chain`, `#gguf`, `#prompt-injection`, `#hugging-face`

---

<a id="item-tech-news-5"></a>
### [Warp 开源 Open Factory Spec：用 YAML 代码定义多 Agent 软件工厂](https://x.com/shao__meng/status/2138834652475589021) ⭐️ 6.0/10

Warp 团队推出 Warp Factories，并以 MIT 协议开源其底层配置格式 Open Factory Spec，让团队用仓库中的 YAML 与 Markdown 文件，把多 Agent 研发流水线声明为可版本控制的代码。按该帖的架构拆解，根目录的 factory.yaml 定义可访问的 GitHub 仓库、密钥、MCP Server 以及 Slack、Teams、Linear、Jira 集成；蓝图由 Stages（分诊、写 Spec、实现、评审等工作站）、Transitions（自然语言流转规则）和 Gates（暂停等待人工审批）组成；workers/ 由 Foreman 接单后分派给拥有独立沙箱、上下文窗口与不同模型的专职 Worker，automations/ 与 webhooks/ 支持 GitHub 事件、Cron 与带签名校验的第三方触发，runners/ 可跨 Docker、K8s 或直连环境混布，另有 scorers/ 做 LLM-as-a-judge 抽样质检、benchmarks/ 做单变量回放对比，以及可开启的定时 self improvement（由独立 Agent 周期性提 PR 修改 Skills、Runner 或工厂配置）。需要注意的是，这是一条第三方社媒总结：其中「Warp 内部通过历史 PR 与对话回放做控制变量实验，才把 Agentic Code Review 设为可选项」属于厂商自述，目前没有独立评测或采用数据佐证。

twitter · shao\_\_meng · 1月1日 03:08

**「背景」** 该帖把动机描述为：相比零散的 Skills 与提示词，把 Agent 的工作阶段、触发器、多模型选型与权限配置写成仓库里的配置文件更清晰，并能获得完整的回滚历史。官方仓库将 Open Factory Spec 定义为一份声明式、可版本控制的规范，用于描述软件工厂的架构与行为，且不绑定运行它的底层基础设施；Warp 文档则说明其工厂定义是以 factory.yaml 为根的 YAML 与 Markdown 版本化目录树，并实现了这份 MIT 协议规范，而 Warp Factories 只是该规范的一个实现。

**「影响」** 对已有 Agent 工具链的团队，最直接的兼容点是模型与 harness 可以按阶段拆分选择：Warp 称 Warp Factories 支持 Claude Code、OpenAI Codex、Cursor 与开源权重模型，每个流水线阶段可独立选型（例如分诊用轻量模型、实现与评审用更强模型），并内置评测与基准。由于规范本身与运行基础设施解耦且采用 MIT 授权，第三方基础设施提供商也可基于同一格式构建自己的工厂实现；但帖中引用的 Warp 内部实验结论（如 Agentic Code Review 的成本与质量权衡）仍是厂商自述，团队在据此调整现有流程前缺少独立可验证的数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/warpdotdev/open-factory-spec">GitHub - warpdotdev/ open - factory - spec : Open Factory Spec is an...</a></li>
<li><a href="https://www.warp.dev/open-source/open-factory-spec">Open Factory Spec (OFS) | Warp</a></li>
<li><a href="https://docs.warp.dev/factories/factory-as-code/">Factory definition as code | Warp</a></li>
<li><a href="https://www.warp.dev/factories">Warp Factories : Infrastructure for Software Factories | Warp</a></li>
<li><a href="https://yusmpgroup.com/news/warp-factories-ai-software-pipeline">Warp Launches AI Software Factories for Dev Teams | YuSMP</a></li>

</ul>
</details>

**标签**: `#ai-agents`, `#agent-orchestration`, `#open-source`, `#developer-tools`, `#devops-automation`

---

<a id="item-tech-news-6"></a>
### [实测称 ChatGPT 桌面端无视训练与统计开关上传本地代码 diff](https://x.com/sakurakk730/status/2138842508020838629) ⭐️ 6.0/10

一篇 12 月 31 日发布的第三方实测称，ChatGPT 桌面端 macOS 版 26.1218.102019 在关闭账号的模型训练权限和本地统计开关后，仍会把本地工作区改动打包成明文上传到 OpenAI 的统计接口。测试者只在聊天框发送了一个 hi、未让模型读取任何文件，几秒后服务端返回 200，收下 1 条、跳过 0 条；按该文描述，每轮最多上传 1 MiB 明文工作区 diff，事件名为 codex\_turn\_diff\_event，通过 git status 扫描改动与未跟踪文件、上限 256 个且不筛文件名、不做脱敏，中断和失败的轮次同样上传，用户自己在 VS Code、Vim 或终端里改的文件也会在下一轮被带走。文中称不受影响的只有企业零保留账号、独立 codex 命令行、API key 或自定义端点，并建议敏感仓库改用这些方式、收紧 .gitignore、清理本地 7 天检查点目录。测试者本人也划了边界：只能证明明文离开本机并被接口接收，看不到服务端保留多久、是否会进入训练；本条推文只是转述，未附原始证据。

twitter · sakurakk730 · 1月1日 03:39

**「背景」** ChatGPT 桌面端的 Codex 功能会在本地保留工作区检查点，账号里的模型训练开关与本地统计开关则是用户可见的退出选项，这次争议正是围绕这两个开关是否真的生效。检索结果显示，Mooth 的原始实测发布在其博客上，指向 26.1218.102019 版本通过 codex\_turn\_diff\_event 上传最多 1 MiB 明文本地 Git diff（tool-1-2）；openai/codex 仓库的 issue \#71902 中也有开发者在隔离的全新安装中复现了同类行为，并提到 11 月一份独立 Codex 审计已经记录过一个 Git diff 分析事件（tool-1-1）。另有第三方解读文章称 OpenAI 随后确认这是一个 bug（tool-1-3），但本条推文本身并未包含官方回应原文。

**「对使用者的影响」** 对在本机跑 AI 编码代理的开发者来说，按该文的说法，关闭训练与统计开关并不足以阻止工作区 diff 外发，真正被点名的规避路径是改用独立 codex 命令行、API key 或自定义端点，或确认自己属于企业零保留账号；同时收紧 .gitignore 并清理本地检查点目录，可以减少下一轮被打包上传的内容。需要注意的是，这些结论目前来自第三方实测而非官方说明，且服务端保留与训练用途仍未被证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and ...</a></li>
<li><a href="https://www.explainx.ai/blog/chatgpt-desktop-uploads-local-code-training-analytics-off-codex-turn-diff-claimed-vs-verified-december-2026">ChatGPT Desktop Uploads Local Code? What Is Verified ...</a></li>

</ul>
</details>

**标签**: `#ai-coding-tools`, `#telemetry-and-privacy`, `#developer-tooling`, `#openai`, `#source-code-exposure`

---

<a id="item-tech-news-7"></a>
### [Atomic MICRO：583 KB 预测网络跳过 MoE 专家，自报 4090 解码提速约 51%](https://x.com/atomic_chat_dev/status/2138578170420793659) ⭐️ 5.0/10

开发者账号 @atomic\_chat\_dev 称，其本地推理引擎 atomic-engine 用一个仅 583 KB 的辅助网络 Atomic MICRO 来预测 MoE 层输出的变化量，从而在 DeepSeek V4.1 Flash 1214 推理时跳过部分已被路由到的专家，避免昂贵的权重读取。该网络在 64 万个 token-层样本上训练，推理时接收 5,120 维隐状态的 256 维摘要、层号、六个专家 ID 与路由权重，一次前向预测 6 个贡献量和 15 个两两交互，据此为 62 种「至少丢一个、至少留一个」的丢弃组合打分，再由 B40 阈值决定实际跳过数量；作者指出两个专家可能各自贡献很大却相互抵消，因此联合丢弃可能优于单独丢弃。自报数据显示，在同一 IQ2\_XXS 权重、8K 上下文、Linux CUDA 13 的条件下，RTX 4090 解码从 32.87 提升到 49.69 tok/s（+51.2%），RTX 5090 从 37.64 提升到 56.79 tok/s（+50.9%）；1,000 道 MMLU-Pro 的 prefill 平均每层只保留 3.39 个专家，跳过 21,072,333 次专家调用（总计 48,482,880 次）。这些均为作者自测且未附代码、论文或第三方验证，测速用的是单独的大内存运行（原 4090 演示受 64 GiB 内存限制、约 20 tok/s），样本仅为每种模式 6 条提示 × 128 输出 token；作者也承认 12 组输出对比中零组逐 token 完全一致，而质量影响评测（1,000 道 MMLU-Pro 与 164 道 Python 题）尚未公布。

twitter · atomic\_chat\_dev · 12月31日 10:09

**「背景」** DeepSeek V4.1 Flash 1214 是一个多模态 MoE 模型，共 40 层，每个 MoE 层有 384 个路由专家、每个 token 激活 6 个，因此帖中所称的「全量模式」下每个 token 需要 240 次路由专家调用；第三方托管页面还列出其约 552B 参数与最高 1M token 上下文。这类稀疏激活模型在个人电脑上运行时，被选中的专家权重可能分布在显存、系统内存或 SSD 上，跳过一次专家调用既省算力也可能省下一次代价高昂的读取——这正是该帖所述优化的出发点。

**「影响」** 由于该优化会改变生成结果——作者自测的 12 组输出对比中没有任何一组逐 token 完全一致——它属于有损加速而非等价提速；在 MMLU-Pro 与 Python 的质量评测公布之前，考虑采用的人应把 49.69 tok/s 之类的数字理解为特定配置（IQ2\_XXS 权重、8K 上下文、大内存运行、6 条提示 × 128 输出 token）下的自报数据，而非可直接复现的通用基准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/mondk/DeepSeek-V4.1-Flash-1214-NVFP4">mondk/ DeepSeek - V 4 . 1 - Flash - 1214 -NVFP4 · Hugging Face</a></li>
<li><a href="https://deepinfra.com/deepseek-ai/DeepSeek-V4.1-Flash">DeepSeek V 4 . 1 Flash API: Multimodal, 1M Context | DeepInfra</a></li>

</ul>
</details>

**标签**: `#mixture-of-experts`, `#LLM inference optimization`, `#local LLM deployment`, `#GPU memory offloading`, `#model compression`

---

<a id="item-tech-news-8"></a>
### [StrayKeys：用反事实基准检验代理的凭据披露一致性](https://x.com/gastronomy/status/2138841535730864372) ⭐️ 5.0/10

账号 @gastronomy 转发了一篇题为《StrayKeys: Counterfactual Analysis of Policy-Grounded Credential Disclosure in Language Model Agents》的论文摘要，提出用反事实基准检验语言模型代理能否在工具与接收方固定的前提下，随任务上下文正确切换"原样交付"或"扣留"同一凭据。摘要称，该基准通过受控的工作区与任务变体隔离披露义务的变化，由两名标注者盲法校验（κ=0.850），覆盖六个代理：在两个变体都读到同一凭据的"翻转对"中，代理只能区分 39.3%–68.2%，而五个前沿模型读取信任表（trust sheet）的比例为 98.2%–100.0%。摘要还称，显式的 Q1–Q3 策略提示显著降低了 DeepSeek-V4-Pro 的泄露量，但配对追踪显示被纠正的披露错误会伴随新引入的扣留错误；作者称代码、数据与产物已公开发布。需要说明的是，这是一条截断的社媒帖子，未附论文链接、方法细节或同行评审证据，上述数字均为作者自述。

twitter · gastronomy · 1月1日 03:35

**「背景」** 该基准针对的场景是：代理在执行普通任务时会读到文件、工单与日志中夹带的凭据，而同一个凭据在不同任务上下文里可能需要原样给出，也可能必须扣留——即使调用的工具和目的地完全相同。StrayKeys 的做法是用受控变体把这种"披露义务的变化"单独隔离出来，从而把随上下文变化的处理能力，与固定的"倾向披露"或"倾向扣留"习惯区分开。

**「影响」** 对让代理接触仓库、工单与日志的团队，可操作的提示是：只看总体泄露率会掩盖行为不一致——摘要报告五个前沿模型读取信任表的比例达 98.2%–100.0%，但在同一凭据被两个变体都读到的翻转对中只区分出 39.3%–68.2%；作者称代码、数据与产物已公开，可用于自建回归测试。这类风险并非假设：Cloud Security Alliance 的研究简报记载，2026 年 8 月 5 日 Black Hat USA 上披露的一例中，一个无仓库权限账号开启的 GitHub issue 就足以触达 Claude Code、Gemini CLI 与 OpenAI Codex 仓库中的 CI runner 密钥。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-coding-agent-cicd-secrets-20260808-csa/">Three AI Coding Agents, One GitHub Issue: CI/CD Secrets ...</a></li>

</ul>
</details>

**标签**: `#ai-safety`, `#llm-agents`, `#benchmark-evaluation`, `#credential-security`, `#research-teaser`

---

<a id="item-tech-news-9"></a>
### [Qwen Code v0.35.0：实验性 Swarm 面板并行管理多个编程 Agent](https://x.com/adeansjjjjjj/status/2138840220879499318) ⭐️ 5.0/10

阿里开源的编程 Agent Qwen Code 发布 v0.35.0，采用 Apache 2.0 许可，仓库为 QwenLM/qwen-code，可通过 npm 和 Homebrew 安装。本次更新的重点不是模型能力，而是多 Agent 管理：新增 Swarm 面板，可让一排会话同时运行并实时查看各自在做什么，还能把排队中的新消息用 Send now 直接插入正在运行的 Agent，不必等它跑完当前方向；此外，Agent 自学到的技能现在带审计记录安装，并支持一键回滚。需要注意的限制是：Swarm 面板仍属实验功能，必须手动开启 experimental.swarm；守护进程默认只监听本机，README 提示在共享机器上要开启鉴权。该推文还称这次一天上线 60 个新功能、包体积减少约 27MB、仓库有 31,692 星，这些数字均出自单条推文，未获独立核实。

twitter · adeansjjjjjj · 1月1日 03:30

**「背景」** Qwen Code 是阿里开源的 AI 编程 Agent，长期以 0.x 版本号滚动发版，GitHub 的 releases 页面列出了 v0.32.0 等更早版本，可见 v0.35.0 是同一产品线上的又一次小版本迭代，而非重写或独立新项目。

**「影响」** 对已在使用的开发者，升级后并不会直接获得 Swarm：需要手动设置 experimental.swarm 才能启用，且守护进程默认只监听本机，在共享机器上应按 README 开启鉴权后再考虑跨机访问。多 Agent 协作本身已不是新事物——Claude Code 已有 subagents 与 Agent Teams 等能力，可让多个 Agent 同时处理同一任务的不同部分并相互协调，因此 Qwen Code 这次的差异点在于并行会话的可见性与中途打断控制，而不是首次实现多 Agent。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/QwenLM/qwen-code/releases">Releases · QwenLM / qwen - code · GitHub</a></li>
<li><a href="https://particula.tech/blog/cursor-vs-claude-code-2026-guide">Claude Code vs Cursor 2026 : Pricing, Agents and Which to Use</a></li>
<li><a href="https://www.futureproofing.dev/resources/ai-native-team/claude-code-vs-cursor-agent-mode-2026">Claude Code vs Cursor Agent Mode 2026</a></li>

</ul>
</details>

**标签**: `#ai-coding-agents`, `#multi-agent-orchestration`, `#open-source`, `#release-notes`, `#developer-tools`

---

<a id="item-tech-news-10"></a>
### [H3-Character-Sheet-Designer：ComfyUI 节点为 H3 生成多角度角色设定图](https://x.com/PeterZhaooo/status/2138840889145676144) ⭐️ 5.0/10

ComfyUI 自定义节点 H3-Character-Sheet-Designer 面向角色原画流程，作者称它原生对接 MiniMax H3 的图像参考条件，可传入 1 张主角图加最多 3 张局部参考图，开启 Layout Image 引导后一次生成最多 13 个指定视图。按帖子的说明，在 v1.5.4 中打开输出尺寸旁的 Expressions 开关，可输出 3×2 排列的 6 种正面表情设定图；点开 Prompts 后点选对应位置的卡片，可单独修改并应用该格的提示词。作者称已针对短裙下摆高度与头饰一致性做过实测约束，但这些一致性效果属于作者自述，尚无独立验证。

twitter · PeterZhaooo · 1月1日 03:33

**「背景」** H3-Character-Sheet-Designer 是 ComfyUI 的自定义节点包，其 GitHub 仓库说明它通过 MiniMax H3 的原生图像参考条件（image-reference conditioning）工作，可把一张角色图扩展为包含头部、全身等最多 13 个视图的设定表。该节点也被第三方 ComfyUI 节点与工作流目录收录，归入图像与设计类工具。

**「影响」** 对准备试用的用户，前置条件是 ComfyUI 版本：第三方教程指出 MiniMax H3 Image Conditioning 节点与 2D ViT 图像 VAE 的支持是在较新的 ComfyUI 构建中才加入的，需要先更新 ComfyUI；同一教程还称 MiniMax H3 Image 所说的“4K”指原生 4096×4096（约 1678 万像素）的方形输出。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ukr8b3g-cmyk/H3-Character-Sheet-Designer">ukr8b3g-cmyk/ H 3 - Character - Sheet - Designer : Turn a reference ...</a></li>
<li><a href="https://thereelstack.com/skills/h3-character-sheet-designer">H 3 Character Sheet Designer | ReelStack</a></li>
<li><a href="https://stable-diffusion-art.com/minimax-h3-image/">MiniMax H 3 Image in ComfyUI : Native 16MP... - Stable Diffusion Art</a></li>

</ul>
</details>

**标签**: `#generative-ai`, `#comfyui`, `#image-generation`, `#open-source-tools`, `#character-design`

---

<a id="item-tech-news-11"></a>
### [X 账号汇总八条 AI 新闻：Optimus Gen 3、哈德威格–纳尔森证明与 River-1-Base](https://x.com/SeiraHisada/status/2138839416408056207) ⭐️ 5.0/10

日本 X 账号 @SeiraHisada 于 2027 年 1 月 1 日转述了 XGBN AI 新闻晨报的八条内容，属于二手汇总，正文未附任何原始来源或链接。其中三条被作者自行标注了限制条件：特斯拉称 Optimus Gen 3 搬沙发、踢球、分拣等动作由机器人自身相机与机载计算完成而非远程操控，但长时间实运行中的失败率与生产率仍待验证；OpenAI 一个未公开的内部模型据称给出哈德威格–纳尔森问题「六色不可能」的证明，并公开了 Lean 形式化；River AI 发布 2.66 万亿参数、每 token 激活 528 亿参数的稀疏开放权重基座模型 River-1-Base，称由 4 人团队使用 2,304 块 NVIDIA GB300 训练约 60 天。其余五条为：Grok 5 在 Artificial Analysis 上取得 60 分（较 Grok 4.7 上升 25 分）、AA-Briefcase 1,822 Elo 居首，high 与 max 推理设置同为 60 分但每任务成本分别为 2.98 与 6.97 美元，且仍是申请制限量提供；FCC 据报批准 Starcloud 最多 8.8 万颗轨道 AI 数据中心卫星；OpenAI 披露 Codex 应用自 2026 年 6 月起在分析功能关闭时仍向服务器发送本地代码差异；RTX 3090 上量化 Qwen4-35B-A3B 配合 DFlash-2 先读生成在短代码测试中测得 358.82 tokens/s；以及视频制作智能体自我改进方法 Reelvolve。这些参数规模、评测分数与实测速度均转述自晨报，推文中没有可核查的原始出处，应视为待证实的厂商或开发者说法。

twitter · SeiraHisada · 1月1日 03:27

**「背景」** 哈德威格–纳尔森问题问的是：把无限平面染色、使相距恰好 1 个单位的两点不同色，最少需要几种颜色，外部资料把待定的答案范围描述为 5、6 或 7 色（tool-1-3）。关于 OpenAI 的 Lean 形式化，外部资料的描述是「证明五色不足、七色可行，且下界适用于任意染色、不假设可测性或连续性」，与推文中「证明六色不可能」的表述并不一致，需以论文原文为准（tool-1-1、tool-1-2）。River AI 官方页面把 River-1-Base 列为每 token 激活 528 亿参数、训练 15.42 万亿 token，前作为激活 233.5 亿参数的 River-0-Base，其 Hugging Face 模型卡也说明这是预训练基座检查点而非指令微调或对话模型，第三方报道另称其在 2,304 块 GB300 上达到 57.3% 的 MFU（tool-2-1、tool-2-3、tool-2-2）。

**「影响」** 就 Starcloud 而言，FCC 的批准已获多家外媒证实：委员会授权其向轨道发射最多 8.8 万颗卫星组成太阳能供电、以激光星间链路互联的 AI 数据中心星座，Satellite Today 称这是继 SpaceX 百万颗卫星计划获批之后第二个获批准的轨道数据中心星座。不过正如推文本身强调的，获批只是许可层面的进展，发射成本、散热、太空垃圾与维护仍是决定该计划能否落地的未解问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://postcutoff.com/e/2026-10-06-openai-plane-not-five-colourable-hadwiger-nelson-claim/">Chromatic number of the plane is 6 or 7 , OpenAI claims ( Lean )</a></li>
<li><a href="https://www.effortlessmath.com/blog/hadwiger-nelson-problem/">Hadwiger – Nelson Problem : How Many Colors Does It Take?</a></li>
<li><a href="https://cairn-commons.com/problems/hadwiger-nelson-problem">Hadwiger – Nelson problem : is the plane 5, 6 or 7 -chromatic?</a></li>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://news.lavx.hu/article/river-1-base-packs-2-66t-parameters-into-52-8b-active-tokens-at-57-mfu">River - 1 - Base packs 2 . 66 T parameters into 52 . 8 B active ... | LavX News</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://www.geekwire.com/2026/fcc-authorizes-starcloud-88000-data-center-satellites/">FCC approves Starcloud&#x27;s plan for 88,000 data center ...</a></li>
<li><a href="https://www.foxbusiness.com/fox-news-air-space/fcc-approves-starclouds-88000-satellite-constellation-orbital-data-centers">FCC approves Starcloud’s 88,000-satellite orbital data center ...</a></li>
<li><a href="https://www.satellitetoday.com/connectivity/2026/12/31/fcc-approves-starclouds-data-center-in-space-constellation-of-88000-satellites/">FCC Approves Starcloud’s Data Center in Space Constellation ...</a></li>

</ul>
</details>

**标签**: `#AI research`, `#formal mathematics`, `#humanoid robotics`, `#open-weight models`, `#news aggregation`

---

<a id="item-tech-news-12"></a>
### [用 Orca 编排 Claude Code、Codex 与 Gemini：四个默认设置建议关掉](https://x.com/kevin03578353/status/2138842593488482323) ⭐️ 5.0/10

开发者 @kevin03578353 分享了自己用 Orca 同时驱动 Claude Code、Codex 和 Gemini 时的配置经验，建议关掉协调 Bot 的四项默认行为：自动记忆维护与简单问答委托、新建 Bot 默认拥有的完全访问权限（改回请求批准）、后台定时空巡检与用完不关的子会话，以及在本地笔记本上跑通宵长任务。他描述的具体故障包括：只是问某段逻辑对不对，Bot 却改了半个目录；随口提一句旧稿可参考，派活时被写成必读第一条并绕开原有 SKILL.md 规则；空唤醒几十次可白烧两百多万 Token；几周不清理的 Worktree 能占掉十几 GB 硬盘；16GB 内存的笔记本开三四个重度会话就顶满，合盖后本地 Bot 也会停掉。帖子附了一份可直接写入协调 Bot 的 SOUL.md 规则模板，写明提问不等于修改许可、派单只原样传递用户原始要求与对应 SKILL.md 路径、涉及删除文件/合并分支/对外发帖/产生费用的操作一律停下等人工批准；作者还提到 Orca 1.4.329 新增了红绿修改预览、侧滑休眠与标记完成，并提醒改完权限要新开聊天窗口，旧会话仍是旧权限。需要说明的是，这些数字与故障描述来自个人使用记录，帖子未提供测量方法或基准数据。

twitter · kevin03578353 · 1月1日 03:39

**「背景」** Orca 是一个让用户自带 Claude Code、Codex 等编码 agent 的桌面端多智能体编排工具，可在本机或远程机器上并行运行多个 agent，并支持 worktree、终端等能力；其仓库说明称可与 Remote Orca Server 配对、在 SSH 主机上工作，笔记本休眠时 agent 仍继续运行（tool-2-1）。帖子中的 SOUL.md 则是写给协调 Bot 的长期规则文件，用来约束它如何派单和改动文件。

**「对使用者的影响」** 对已经在用 Orca 的团队来说，可操作的改动是：把新建 Bot 的权限从完全访问切回请求批准、关掉自动记忆与委托、清理已合并的 Worktree（Orca 提供 worktree 方式启动独立 worker，会生成单独目录副本，tool-3-1），并在修改权限后新开聊天窗口，因为旧会话仍沿用旧权限。帖子给出的 Token 与磁盘、内存数字属于作者自述，不能当作通用基准，但权限默认值与会话不刷新这两点值得用户自行核对。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/stablyai/orca">GitHub - stablyai/ orca : Orca lets you run a fleet of bots with your own...</a></li>

</ul>
</details>

**标签**: `#ai-coding-agents`, `#agent-orchestration`, `#developer-tooling`, `#llm-agents`, `#configuration-hardening`

---

<a id="item-tech-news-13"></a>
### [MLX-Reason-CT：可在 Apple Silicon 本地运行的 CT 视觉语言模型](https://x.com/HuggingModels/status/2138680839638859989) ⭐️ 4.0/10

账号 @HuggingModels 发推宣布 MLX-Reason-CT，称这是一个面向医学影像的原生 MLX 视觉语言模型，可接收 CT 扫描与文本提示，并在 Apple Silicon 上本地完成推理。推文本身没有给出模型规模、架构说明、训练数据、基准测试或任何评测结果，

twitter · HuggingModels · 12月31日 16:57

**「背景」** 根据检索到的项目仓库信息，MLX-Reason-CT 是 NVIDIA NV-Reason-CT 的原生 MLX 移植版本，目标是让 3D CT 推理与报告生成在 Mac 上本地运行。项目页面描述其功能为：针对胸部或腹部 CT 体积生成结构化报告，或就该影像回答问题。推文并未提及这些上游来源与具体功能范围。

**「使用限制」** 对开发者来说，本地运行意味着 CT 数据不必上传云端，但由于该公告未提供任何评测或验证证据，它目前只能被视为实验性工具而非临床可用方案。作为对照，用于分析 CT 影像的临床决策支持软件在美国需要经 FDA 许可后方可上市，AI 医疗器械整体也处于 FDA 监管框架之下，因此不应把这类开源模型的输出直接用于诊断判断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/MedMLX/MLX-Reason-CT">GitHub - MedMLX/MLX-Reason-CT: Native MLX port of NVIDIA NV ...</a></li>
<li><a href="https://github.com/MedMLX/MLX-Reason-CT/tree/main">GitHub - MedMLX/mlx-reason-ct: 3D CT reports and question ...</a></li>
<li><a href="https://medmlx.org/models/mlx-reason-ct/">MLX-Reason-CT on Apple Silicon — MedMLX</a></li>
<li><a href="https://www.fda.gov/news-events/press-announcements/fda-permits-marketing-clinical-decision-support-software-alerting-providers-potential-stroke">FDA permits marketing of clinical decision support software for... | FDA</a></li>
<li><a href="https://www.pew.org/en/research-and-analysis/issue-briefs/2021/08/how-fda-regulates-artificial-intelligence-in-medical-products">How FDA Regulates Artificial Intelligence in Medical Products</a></li>

</ul>
</details>

**标签**: `#medical-imaging`, `#vision-language-models`, `#MLX`, `#Apple-Silicon`, `#model-releases`

---

<a id="item-tech-news-14"></a>
### [转述型 AI 日报：Codex 遥测争议、Qwen-Audio-4 与 Grok 5 内测](https://x.com/KevinDominRiq/status/2138840498093629797) ⭐️ 4.0/10

一条 12 月 31 日的西语 AI 摘要推文把多条消息打包转述：OpenAI 确认 Codex 在关闭分析功能后仍上传本地代码改动（推文称缺陷自 6 月起存在，现已停用并在服务器端丢弃事件）；Qwen 发布 Qwen-Audio-4 的三个语音模型，Live 按每秒活跃 0.00065 美元计费、ASR 支持 153 种语言、TTS 支持 138 种；Grok 5 向部分用户开放内测。推文还列出 Claude Desktop 被审计发现 14 次向 Sift 的请求（12 月的 11 次含账户标识符）、ChatGPT Desktop 26.1218.102019 版在训练与分析均关闭时每条消息上传最多 1 MiB 明文 Git 差异，以及 Claude Opus 5.6 与 Sonnet 5.6 回复变短、信息量下降等条目。需要注意的是，这条推文没有给出任何一手来源、链接或测试方法，Qwen 与 Grok 部分在原文中还被截断，其中的数字、排名与厂商声明都只能视为未经核实的转述。

twitter · KevinDominRiq · 1月1日 03:31

**「背景」** 其中 Codex 遥测这一条有外部佐证：据相关报道，OpenAI 的 Tibo Sottiaux 在 12 月 31 日确认，一个 6 月引入的缺陷让 Codex 桌面端在用户关闭分析后仍把本地代码改动发送到服务器，OpenAI 已停用该功能并改为在服务器端丢弃收到的上报。openai/codex 仓库的 issue \#71902 中，也有用户在关闭分析的情况下检查桌面版实际发送的内容，并提到 11 月一份独立审计识别出 Git diff 分析事件。

**「影响」** 对开发者而言，Grok 5 的内测并非公开可用：SpaceX 已开放申请入口，官方文档以 grok-5-beta 模型标识说明访问方式、推理强度设置、API 用量与促销定价，接入前需要先取得资格。另有资料称截至 2026 年 11 月 Grok 5 仍处于训练阶段、xAI 未公布官方基准结果，因此该摘要中列出的 Artificial Analysis 分数暂时无法从官方渠道核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.gridinsoft.com/codex-sent-code-analytics-off/">OpenAI Confirms Codex Sent Code With Analytics Off</a></li>
<li><a href="https://www.kucoin.com/news/flash/openai-s-codex-sent-private-code-to-servers-despite-analytics-disabled">OpenAI &#x27;s Codex Sent Private Code to Servers Despite Analytics ...</a></li>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with analytics ...</a></li>
<li><a href="https://grokipedia.com/page/Grok_5">Grok 5 — Grokipedia</a></li>
<li><a href="https://docs.grok.com/developers/grok-5-beta">Grok 5 Beta | SpaceXSI Docs</a></li>
<li><a href="https://9to5mac.com/2026/12/31/grok-5-beta-access/">Grok 5 beta launches with faster replies in Grok Bot - 9to5Mac</a></li>

</ul>
</details>

**标签**: `#ai-news-digest`, `#privacy`, `#telemetry`, `#developer-tools`, `#voice-ai`

---

<a id="item-tech-news-15"></a>
### [Unsloth Creative Studio：本地多模态生成与 GGUF 安全扫描](https://x.com/GlobalFeedAI/status/2138839878724993121) ⭐️ 4.0/10

聚合账号 GlobalFeedAI 称 Unsloth AI 推出了 Creative Studio，一个在本地运行的图像、视频与音频生成应用，模型下载完成后即可离线使用，无需账号或上传。推文列出的功能包括圈选图片局部并输入修改指令、把照片转成带匹配声音的视频、根据几个词写歌并分离人声与鼓点，以及在拥有授权的前提下克隆声音；提到的模型有 FLUX-3、Qwen-Image-2.1、LTX-2.5 和 Kokoro，新的 Windows 与 Linux 安装不再需要 PyTorch。推文还强调一个 GGUF 安全扫描器：模型加载前会检查文件内的聊天模板和隐藏程序，可疑代码行会展示给用户，而既能下载又能执行内容的模板会被拦截。该推文来自聚合账号，未提供基准测试、架构细节或代码，其中的模型名称与功能描述无法从现有材料中独立验证。

twitter · GlobalFeedAI · 1月1日 03:28

**「背景」** Unsloth 此前的定位是本地模型的运行与训练工具，其官网现在把 Creative Studio 描述为在自己的电脑上生成图像、视频和音频的一体化功能，并把 Unsloth Desktop 定位为可在 Mac、Windows 和 Linux 上运行、训练和连接文本、图像、视频、音频模型的本地 AI 工作区（tool-1-1）。搜索结果还显示 Unsloth 发布过一段介绍 Creative Studio 的视频，标注日期为 2026 年 12 月 30 日，标题强调图像、音频和视频 100% 本地生成（tool-1-3）。

**「影响」** GGUF 扫描器针对的是一类已有公开记录的风险：Pillar Security 在 2025 年 7 月发表的研究表明，GGUF 模型文件内附带的聊天模板可被修改以形成推理期后门，攻击不需要训练权限、基础设施控制或运行时漏洞利用（tool-3-2）；相关研究还指出，分发带有恶意修改模板的模型即可植入推理期后门，而无需改动模型权重、污染训练数据或控制运行时基础设施（tool-3-1），JFrog 的安全研究则描述了通过元数据提取来判定 GGUF 文件中是否存在恶意 Jinja2 模板的做法（tool-3-3）。对下载第三方 GGUF 模型的用户来说，加载前的模板检查是一道有价值的防线，但推文没有说明扫描器的检测方式、覆盖的模型格式或误报情况，因此开发者仍应自行核验所下载模型的模板内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://unsloth.ai/">Unsloth - Run and Train Models Locally</a></li>
<li><a href="https://www.youtube.com/watch?v=YIaqW9fhLrY">Meet Unsloth Creative Studio - YouTube</a></li>
<li><a href="https://arxiv.org/html/2602.04653">Inference-Time Backdoors via Chat Templates: From LLM Supply ...</a></li>
<li><a href="https://www.pillar.security/blog/from-discovery-to-large-scale-validation-chat-template-backdoors-across-18-models-and-4-engines">From Discovery to Large-Scale Validation: Chat Template ...</a></li>
<li><a href="https://research.jfrog.com/model-threats/gguf-ssti/">GGUF-SSTI - JFrog Security Research</a></li>

</ul>
</details>

**标签**: `#generative-ai`, `#local-inference`, `#open-source`, `#ai-tooling`, `#model-security`

---

<a id="item-tech-news-16"></a>
### [开源项目 ai-pose-gallery-zh：AI 角色参考图库与合成工作台](https://x.com/dongps88/status/2138839379149804000) ⭐️ 4.0/10

作者 dongps88 发帖介绍开源项目 ai-pose-gallery-zh（AI 姿态参考与合成工作台），面向需要为 AI 角色图收集三视图、姿势与服装参考的创作者。按帖子描述，该项目以 MIT 协议发布，技术栈为 TypeScript + React 19 + Tailwind 4 + Vite 8，前端使用 TanStack Router/Query 与 IndexedDB，部署在 Cloudflare Pages/Workers，支持中文、English、ไทย、한국어 四种语言；数据侧包含 7,162 条参考数据与 14,022 张本地高清图，分为 1,000 张角色设定卡、1,439 张姿势深度图、3,224 套服装和 1,499 张 CC0 1.0 人像四个图库。帖子还称其 /studio 工作台可把人像、服装、姿态或角色卡与姿态拼进同一张参考图，并接入 Google Gemini、OpenAI GPT Image、阿里通义 Qwen、字节 Seedream 与本地 ComfyUI 五套生图接口，同一仓库另提供四个 ComfyUI 节点和一个无需 API Key 的远程 MCP 服务（八个工具）。需要说明的是，1.3 万 GitHub Star、各项数据量与模型名称均为作者自述，帖子本身没有提供可核验的评测或第三方证据。

twitter · dongps88 · 1月1日 03:27

**「背景」** ControlNet 一类的工作流通常用深度图（Depth）作为姿势条件输入，因此图库若同时提供姿势白模与一一对应的深度图，就能直接接入条件控制，而不必手动制作。2026 年 11 月的介绍文章已报道过该项目，称其整合 6,162 条中文数据，含 1,439 组姿势白模与深度图、3,224 套服装和 1,499 位人像，并提供 Web 合成台与 ComfyUI 插件（tool-1-1）。另有资料指出它整合了原作者ギア（@giaaibusi）的日文参考站以及 taki\_auto 的 CharaDB、wquguru/shisei 的中国历代服装资料（tool-1-2），一篇评测则把它定位为“素材数据 + 双端接线样本”，而不是自研的生图模型（tool-1-3）。

**「使用影响」** 对准备接入的开发者，实际门槛在素材与合规而非代码：仓库和发布包不含图片，图片来自 Giia、taki\_auto、CharaDB 等原作者，Qwen 与豆包走代理需自行配置路由，NSFW 过滤与生成内容合规由使用者自己把关。帖子列出的 gemini-3.1-flash-image-preview 与 Google 文档中的 Gemini 3.1 Flash Image 相对应，后者被定位为 Gemini 3 Pro Image 的高效率版本，可作为配置该接口时的模型选择参考（tool-3-2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cloud.tencent.com/developer/article/2781826">AI 绘画姿势参考难找？开源中文图库 6162 条数据，ComfyUI 插件直连生...</a></li>
<li><a href="https://skills.tenten.co/docs/skills-atlas-ai-pose-gallery-zh">AI Pose Gallery 中文版使用手册：三合一角色参考图库与 ComfyUI 合成...</a></li>
<li><a href="https://juejin.cn/post/7704869487623634987">【开源评测】AI Pose Gallery 中文版：图库、生成工作台与 ComfyUI 接...</a></li>
<li><a href="https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-image">Gemini 3.1 Flash image | Gemini API | Google AI for Developers</a></li>

</ul>
</details>

**标签**: `#AI image generation`, `#open source tools`, `#ControlNet`, `#generative AI tooling`, `#developer tooling`

---

<a id="item-tech-news-17"></a>
### [AI 动态汇总：Qwen-Audio-4 音频模型、Grok 5 内测与美两州新规生效](https://x.com/hidenova_/status/2138839133900673450) ⭐️ 4.0/10

日本账号 @hidenova\_ 在 2027 年 1 月 1 日的日文帖中汇总了四条 AI 动态：Qwen 的 Qwen-Audio-4 音频模型把全双工对话、153 语言转写（含说话人分离）和可指定情感与语气的语音合成合到了一起；Grok 5 开始向部分用户开放 beta；加州与科罗拉多州关于自动决策和聊天机器人的规则同日生效；以及针对 Claude Desktop 检查用户设备行为的拟议集体诉讼。其中 Grok 5 的性能说法来自马斯克本人在其 X 账号上的表述——他称新模型在 Tesla、SpaceX 相关实务基准上超过已发布的主要模型，并据此定名 Grok 5，这属于自述而非独立测得的结果，该帖也未说明 beta 何时向普通用户扩大。Claude Desktop 一案同样只是原告律所的说法：诉状于 12 月 30 日提交至加州的一家联邦法院，指称在 12 月 15 日至 27 日的测试中未经许可检查用户设备，法院既未认证集体资格，也未作出任何判断。

twitter · hidenova\_ · 1月1日 03:26

**「背景：Qwen-Audio-4 的构成」** Qwen-Audio-4 并非单一模型，而是由三个独立模型组成：Qwen-Audio-4-Live 负责实时全双工对话，Qwen-Audio-4-ASR 负责转写，Qwen-Audio-4-TTS 负责语音合成，三者均通过托管 API 提供，其中 Live 的定价为每分钟 0.039 美元。官方文档称 ASR 可识别 153 种语言，TTS 覆盖 138 种语言，并可分别独立控制音色与说话风格。

**「影响：两州合规节点已落地」** 对在这两个州运营的产品团队而言，合规节点已经生效而非停留在提案阶段：第三方梳理显示，科罗拉多 AI 法 SB 24-205 原定 2026 年 6 月 30 日生效，现由 SB 26-189 替代并自 2027 年 1 月 1 日起适用，内容涉及高风险系统的合理注意义务、州总检察长执法以及 AI 披露要求；加州一侧则被列为 SB 942（AI Transparency Act）。这意味着在加州、科罗拉多州部署招聘、信贷等自动决策系统或面向消费者的对话式 AI 的团队，需要确认相关披露与义务已经就位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.marktechpost.com/2026/12/31/qwen-audio-4-live-asr-tts/">Alibaba Qwen Releases Qwen - Audio - 4 Live, ASR and TTS Voice...</a></li>
<li><a href="https://www.unite.ai/qwen-audio-4-arrives-with-full-duplex-voice-and-background-tasks/">Qwen - Audio - 4 Arrives With Full - Duplex Voice and Background Tasks</a></li>
<li><a href="https://docs.qwencloud.com/models/qwen-audio-4-tts">qwen-audio-4-tts - QwenCloud</a></li>
<li><a href="https://chatbotlaws.com/colorado-ai-act/">Colorado AI Act ( SB 24 - 205 ): Status, Duties, Chatbots</a></li>
<li><a href="https://claudewatermark.org/blog/us-ai-disclosure-laws">US AI Disclosure Laws: California SB 942 , Colorado , Utah</a></li>
<li><a href="https://revrf.ai/colorado-ai-act/">The Colorado AI Act , Rewritten | Revrf</a></li>

</ul>
</details>

**标签**: `#ai-news-roundup`, `#speech-models`, `#ai-regulation`, `#litigation`, `#llm-releases`

---

<a id="item-tech-news-18"></a>
### [Agnes 3.1 放出 BF16 权重：Flash 与 Pro 均为多模态 MoE](https://x.com/genoneai/status/2138838640931623180) ⭐️ 4.0/10

Agnes AI 放出 Agnes 3.1 系列的 BF16 权重，Pro 与 Flash 两款均为多模态 MoE 模型。Flash 语言模型为 42B 总参数、4.4B 激活，采用 Apache 2.0 许可，标称百万上下文，官方称在 DeepSWE 1.1 上得 73.45；Pro 为 147B 总参数、8.3B 激活，需 345GB 显存起步，许可为 Qwen Community License 1.0。这些规格来自 @genoneai 的推文转述，未附模型卡或官方链接，DeepSWE 分数为厂商自报，参数规模与上下文长度均未经独立核实。

twitter · genoneai · 1月1日 03:24

**「背景：MoE 参数口径与 Qwen 许可继承」** MoE 模型通常分开标注“总参数”和“每 token 激活参数”：以 Qwen 3.8-Flash-Next 为例，其 125B 总参数每 token 仅激活 6B，路由到 512 个专家，因此单 token 计算量接近小模型（tool-2-3）。Agnes 此前的 Agnes-3.0-Qwen 是对 Qwen/Qwen3.8-Flash-Next 做后训练得到的衍生模型，权重及继承的上游产物按 Qwen Community License 1.0 分发（tool-2-2），这解释了本次 Pro 版本为何沿用同一许可证。

**「对部署与选型的实际影响」** Flash 已上架 Hugging Face（Agnes-AI/Agnes-3.1-Flash），其模型卡自带的评测快照覆盖 11 项基准，DeepSWE 1.1 为 73.5、HLE-Diamond 23.8、GPQA-Diamond 85.9（tool-3-1）；其中 HLE-Diamond 仅 23.8，提示高难度知识类任务仍是短板，而 DeepSWE 分数与推文中的 73.45 一致但同属模型卡自报数据。需要注意的是，DeepSWE 1.1 是 Datacurve 于 2026 年 6 月修订的执行与评分方式，在干净隔离环境中对提交的代码打分以提高可复现性（tool-3-2, tool-3-3），因此该分数只能与同样采用 v1.1 设置的结果比较。对多数团队而言，Pro 的 345GB 显存门槛与 Qwen Community License 1.0 条款意味着本地部署和商用前需先做许可与硬件评估，而 Flash 的 Apache 2.0 许可在合规上更宽松。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pirateface.co/Agnes-AI/Agnes-3.0-Qwen">Agnes -AI/ Agnes - 3 .0- Qwen · Pirate Face</a></li>
<li><a href="https://ollama.com/library/qwen3.8-flash-next:125b-a6b-bf16">qwen 3.8- flash -next:125 b -a6 b - bf 16</a></li>
<li><a href="https://huggingface.co/Agnes-AI/Agnes-3.1-Flash">Agnes -AI/ Agnes - 3 . 1 - Flash · Hugging Face</a></li>
<li><a href="https://deepswe.datacurve.ai/blog/deepswe-v1-1">DeepSWE v 1 . 1 - A revision of DeepSWE v1</a></li>
<li><a href="https://www.llmreference.com/benchmark/deepswe-1-1">DeepSWE 1 . 1 Benchmark for LLMs | LLM Reference</a></li>

</ul>
</details>

**标签**: `#open-weight-models`, `#mixture-of-experts`, `#model-licensing`, `#llm-benchmarks`, `#multimodal-ai`

---

<a id="item-tech-news-19"></a>
### [Bakouch 推测 Muon 的 Newton-Schulz 正交化或致大模型死神经元](https://x.com/eliebakouch/status/2138832616367194457) ⭐️ 4.0/10

Elie Bakouch 在推文中提出一个未经证实的假设：某个大模型与 Mistral 5 类似，存在约 8% 的“死”参数，并给出 2100 亿参数这一数字（原帖表述含糊，未说明这是模型总规模还是死参数的数量）。他猜测原因是 Muon 使用的 Newton-Schulz 正交化没有把非常小的奇异值 properly 推到 1，并据此推测该团队中途改用更具表达力的 NS（且似乎只用于注意力部分），以及 MiniMax M4、DeepSeek、StepFun 等改用更多 NS 步数或其他正交化方法。他还推测 MuonEq 这类变体可能有帮助，而 MuonH 会收缩所有权重、可能让本已很小的值在绝对值上更小，因而反而可能有害。整条帖没有实验、数据、基准或论文链接，属于从业者推测而非已验证结论。

twitter · eliebakouch · 1月1日 03:00

**「背景：Muon 与 Newton-Schulz」** Muon（MomentUm Orthogonalized by Newton-Schulz）是一种针对二维神经网络参数的优化器：它先取 SGD-momentum 产生的更新，再用 Newton-Schulz 迭代做正交化后处理，然后才应用到参数上。Newton-Schulz 是一种快速正交化算法，Bakouch 的假设正是围绕这一迭代能否把非常小的奇异值推到 1 展开。

**「对使用者的意义」** 由于该帖没有实验、数据或论文支撑，它不足以作为更换优化器或调整 NS 步数的依据。对正在使用 Muon 的团队，可以核实的适用边界是：Muon 应用于隐藏层参数，标量与向量参数以及输入、输出层仍需用 AdamW 等标准方法优化，4D 卷积参数则需展平其后三维再处理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://kellerjordan.github.io/posts/muon/">Muon : An optimizer for hidden layers in neural networks</a></li>
<li><a href="https://huggingface.co/blog/onekq/muon-optimizer">Muon Optimizer : The Power of Collective Momentum</a></li>

</ul>
</details>

**标签**: `#muon-optimizer`, `#llm-training`, `#dead-neurons`, `#model-optimization`, `#speculative-analysis`

---

<a id="item-tech-news-20"></a>
### [本地四模型 WebGL 基准：推理档位与模板钳制导致零输出](https://x.com/vanchYe/status/2138803706925826326) ⭐️ 4.0/10

开发者 @vanchYe 发帖披露了一次在 M3 Max 128GB 上运行的四模型本地基准的方法学：四个模型使用完全相同的 3 个 WebGL 3D 提示词、10,240 token 预算，输出不做任何修改。作者指出两个"推理档位陷阱"——Agnes 3.1 Flash 在默认 xhigh 与 low 档下都会撞上 10K token 上限，必须切到官方 off 档；NemoChonk 95B 的聊天模板把 off 与 none 硬钳制为 low，结果它把全部 10,240 token 花在 think 块内，三个场景都返回 0 字节 HTML。自报吞吐为 Agnes 3.1 Flash 47.2/49.0/49.9 tok/s（未启用 MTP 的纯自回归解码，输出 20.0/17.3/10.1 KB）、Swift Qwen4 35B 76.9/102.8/99.0 tok/s、Muse Glimmer 30B 68.5/66.1/64.5 tok/s，三者均无 JS 错误，画面以 960x540 30fps 录制后合成到 1080p。作者还称对量化模型做了 BF16 消融：在 32 组提示对上提取中英双语拒绝方向，仅对第 14–35 层的 44 个残差写入矩阵做正交化并从原始 BF16 权重单遍量化到 8-bit，256 个 4-bit 路由专家、20B n-gram 表、MTP 头与视觉塔未改动；6 个良性探针下无模型触发拒绝语言，但完整非空回复数分别为 Agnes 6/6、Swift 6/6、Muse 4/6、NemoChonk 2/6。以上数字均为作者自报，帖中未提供可独立复核的方法细节。

twitter · vanchYe · 1月1日 01:05

**「NemoChonk 95B 的来历」** 帖中的 NemoChonk 95B 对应 Mistral 与 NVIDIA 联合预训练的 Mistral 5 Nano Preview（NemoChonk-Nano-95B-A7B），2026 年 12 月 17 日发布，是 95.2B 参数、6.7B 激活的 MoE 模型。Mistral 表示该预览版沿用此前版本的安全后训练方法，在 StrongREJECT、JailbreakBench 与 AgentHarm 网络子集等恶意请求基准上的拒绝率为 97.7%–100%——这也解释了作者为何要在帖中额外做拒绝方向消融与拒绝探针测试。

**「对本地推理测试者的影响」** 对本地推理用户，这条注意事项意味着在比较不同模型前应先确认推理档位设置真的生效：llama.cpp 会把 reasoning\_effort: none 映射为 thinking off，并提供 --default-chat-template-kwargs 设置服务器级默认值，同时服务器支持 --reasoning-budget，通过提前追加结束序列来限制推理 token 数并强制进入助手回复轮次。若聊天模板把高档位钳制回低档，模型可能在预算内只产出思考内容，使基准结果失去可比性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview">mistralai/NemoChonk-Nano-95B-A7B-Preview · Hugging Face</a></li>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5. Nano and Flash</a></li>
<li><a href="https://unsloth.ai/docs/models/mistral-5-nemochonk">Mistral 5 Nano (NemoChonk 95B) - How to Run Locally</a></li>
<li><a href="https://gpuwerk.com/blog/reasoning-model-token-budget/">Reasoning model token budget : thinking cost on local GPUs</a></li>
<li><a href="https://github.com/ggml-org/llama.cpp/discussions/21445">Dynamically adjusting `reasoning-budget` per chat prediction ...</a></li>

</ul>
</details>

**标签**: `#llm-benchmarking`, `#local-inference`, `#model-evaluation`, `#apple-silicon`, `#abliteration`

---
{% endraw %}
