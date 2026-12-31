---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: "en"
---

{% raw %}
> From 207 items, 14 important content pieces were selected

---

**Technology News**
1. [Post debunks "instant root" framing of 26-year-old glibc flaw CVE-2026-136270](#item-tech-news-1) ⭐️ 7.0/10
2. [Qwen-Image-3.5: 100+ edit rounds, 10 references, native RGBA output](#item-tech-news-2) ⭐️ 6.0/10
3. [Open-source AI character reference workbench bundles 7,162 pose, clothing and character-sheet entries](#item-tech-news-3) ⭐️ 5.0/10
4. [Roundup: two no-card free API offers — Adaption's 1,000 credits and DeepL's 1M characters](#item-tech-news-4) ⭐️ 5.0/10
5. [Saladday claims 73.2B tokens distilled into a 20,916-line rule-based English-to-Chinese translator](#item-tech-news-5) ⭐️ 5.0/10
6. [X post claims AI video models need far less VRAM than LLMs](#item-tech-news-6) ⭐️ 5.0/10
7. [YiMu v1 open weights: text-directed real-time talking avatars](#item-tech-news-7) ⭐️ 5.0/10
8. [Unsloth adds Creative Studio desktop app for local image, video and audio generation](#item-tech-news-8) ⭐️ 5.0/10
9. [Qwen-Audio-4-ASR tops Artificial Analysis ASR ranking by 0.01 points](#item-tech-news-9) ⭐️ 4.0/10
10. [FreeVideo claims local MiniMax H3 video generation on 8GB VRAM](#item-tech-news-10) ⭐️ 4.0/10
11. [Ry: single-file coding agent for macOS, Linux and WSL](#item-tech-news-11) ⭐️ 4.0/10
12. [Report: Alibaba's HappyWan undercuts Seedance on price; Seedance 3.0 planned](#item-tech-news-12) ⭐️ 4.0/10
13. [Claim: four DGX Sparks serve stock DeepSeek-V4.1-Flash-1214 at 1M-token context](#item-tech-news-13) ⭐️ 4.0/10
14. [Unverified post claims BLACKBOX AI open-sourced CPU-only backdoor scanner WeightGuard-4B](#item-tech-news-14) ⭐️ 4.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Post debunks "instant root" framing of 26-year-old glibc flaw CVE-2026-136270](https://x.com/chengfu588728/status/2138516753013674360) ⭐️ 7.0/10

A Chinese-language post analyzing CVE-2026-136270 argues that the widely shared "root without a password prompt" framing of a 26-year-old glibc bug overstates what is actually a local privilege escalation flaw affecting glibc 2.2 through 2.44. The post traces the defect to a line of code added in November 2000: the OUTPUT\_CHARSET environment variable is not sanitized and is passed into AT\_SECURE \(setuid\) programs such as su, so a local attacker can supply a crafted character set — UTF-7, ISO-2022 or EBCDIC — that changes translated printf output and in some cases injects attacker-controlled format directives that run with root privileges. It puts the severity at CVSS 7.8, says the upstream fix is glibc 2.45 with distribution backports, and notes that musl-based systems such as stock Alpine fall outside the affected range. The post stresses that exploitation still requires an existing local shell and the ability to run setuid binaries, which makes multi-user hosts the priority, and attributes the discovery to AI-assisted fuzzing that hit a UTF-7-related error — a claim it sources only vaguely, without links to the original research or advisories.

twitter · chengfu588728 · Dec 31, 06:05

**「The underlying advisory」** CVE-2026-136270 was published on December 8, 2026, describing how the unsanitized OUTPUT\_CHARSET environment variable is passed to AT\_SECURE programs in GNU C Library versions 2.2 to 2.44, which may allow an attacker to supply a crafted value and escalate privileges \(tool-1-1\). Reporting the following day said fixes were available for Ubuntu and Debian \(tool-1-2\), and one research write-up states that the researchers reproduced the bug on Debian, Ubuntu, RHEL, Fedora, Amazon Linux and Arch and helped glibc fix it \(tool-1-3\).

**「What operators should do」** Operators of multi-user Linux hosts should apply the distribution glibc updates and reboot, since Ubuntu's USN-9730-1 notice from December 8, 2026 lists corrected package versions and states that a standard system update will make the necessary changes \(tool-3-1\). Because the Ubuntu and Debian notices bundle several glibc CVEs together, a routine update brings in more than this single fix \(tool-3-3\). Machines that skip automatic security updates, or that update without rebooting, keep running the old library in memory.

<details><summary>References</summary>
<ul>
<li><a href="https://ubuntu.com/security/CVE-2026-136270">CVE-2026-136270 | Ubuntu</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://ubuntu.com/security/notices/USN-9730-1">USN-9730-1: GNU C Library vulnerabilities | Ubuntu security ...</a></li>
<li><a href="https://protect.computer/news/2026-12-09-glibc-output-charset-setuid-cve-2026-136270/">26-Year-Old glibc Flaw CVE-2026-136270 Fixed in Ubuntu, Debian</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#local-privilege-escalation`, `#linux-security`, `#patch-management`, `#ai-assisted-fuzzing`

---

<a id="item-tech-news-2"></a>
### [Qwen-Image-3.5: 100+ edit rounds, 10 references, native RGBA output](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 6.0/10

Alibaba's Qwen team released Qwen-Image-3.5 on December 30, an image generation and editing model that supports text-to-image, image-to-image, and multi-turn editing. The team claims pixel-level consistency in unedited regions across more than 100 successive edit rounds, fusion of up to 10 reference images \(people, objects, scenes, styles\) into one output, native four-channel RGBA output intended for posters and game engines, and native rendering of dozens of languages. Pricing is per image: $0.008 for input at both 1K and 2K, and $0.012 for 1K output or $0.024 for 2K output. The announcement supplies no benchmarks, architecture details, or license terms, and the capability figures are vendor claims rather than independently measured results.

twitter · Alibaba\_Qwen · Dec 30, 08:05

**「Predecessor」** Alibaba shipped Qwen Image 3.0 in July 2026 without benchmark numbers, a technical report, or open model weights, a departure from earlier releases in the family that came with technical reports and, for the first generation, permissively licensed weights \(tool-2-1\). The 3.5 post continues that pattern of announcing capabilities and pricing without published evaluation data, directing readers instead to a blog post and QwenCloud.

**「What it means for adopters」** The published rates make long iterative edit chains cheap to prototype: a 100-step chain that feeds each output back as the next input costs roughly $1.20 in 1K output plus $0.80 in input fees, about $2 total. Third-party API platforms already list the model with output up to 2K and up to 10 references, so teams can evaluate it outside QwenCloud \(tool-3-1\). Because the 100-round consistency figure comes only from vendor demonstrations, and one account in the supplied material reports that the consistency-editing mode and forced transparent-background output cannot be enabled at the same time, teams needing transparent assets in long edit chains should test round 1 versus round 100 output on their own images before building workflows on it.

<details><summary>References</summary>
<ul>
<li><a href="https://reapi.ai/models/qwen-image-3">Qwen Image 3 .0 — Dense Layouts &amp; Readable Text</a></li>
<li><a href="https://nanobanana.io/models/qwen-image-3-5">Qwen Image 3 . 5 AI Image Generator &amp; Editor | Nano Banana</a></li>

</ul>
</details>

**Tags**: `#generative-ai`, `#image-generation`, `#model-release`, `#alibaba-qwen`, `#multimodal-ai`

---

<a id="item-tech-news-3"></a>
### [Open-source AI character reference workbench bundles 7,162 pose, clothing and character-sheet entries](https://x.com/AIAIISWANG/status/2138518354172534846) ⭐️ 5.0/10

A Chinese-language open-source project promoted in a post as an "AI character reference and synthesis workbench" bundles character sheets, poses, clothing and portrait references into a searchable library that auto-composes a reference image and writes Chinese and English prompts. The post claims 13,395 GitHub stars \(up 2,377 in one week\) and 7,162 data entries: 1,000 original character sheets with front, side and back views plus clothing breakdowns, 1,439 pose white models with matching depth maps, more than 3,000 clothing sets, and roughly 1,500 portrait and hairstyle references. Generated output can be routed to Gemini, GPT Image, Qwen, Doubao or a local ComfyUI install, and the project ships a ComfyUI plugin plus a keyless MCP interface, so users without an API key can copy the prompts into other tools. The code is MIT-licensed while the images stay under their original authors' copyright, and the gallery includes a small number of adult-oriented body references that safety mode hides by default; the star and dataset figures are the post's own claims and were not independently verified.

twitter · AIAIISWANG · Dec 31, 06:11

**「Background」** Chinese-language pose reference galleries already serve this workflow: ai-pose-gallery-zh merged pose, clothing and portrait galleries into one searchable library with thousands of white-model poses, installed by cloning into ComfyUI's custom-nodes directory so its nodes can be called directly on the canvas \(tool-1-3\). Its PoseGalleryNode outputs a pose image plus prompt and can toggle between a plain model and a depth map, delivered through a ComfyUI plugin built in Python with a LiteGraph frontend extension \(tool-1-1\). The project described in the post follows the same gallery-plus-plugin pattern while adding character setting cards and automatic reference-sheet composition.

**「Impact」** The MIT license covers the code only — the post states the images remain under their original authors' copyright — so teams cannot assume the bundled reference sheets are cleared for commercial reuse. Adoption is otherwise low-friction, since the MCP interface needs no API key and prompts can be copied into other tools, but the gallery does include adult-oriented body references that are hidden only while safety mode is enabled. It is a reference-and-prompting approach rather than a trained model; other ComfyUI workflows attack the same consistency problem by training a LoRA from a character sheet or generating multi-angle, identity-locked variations from a single prompt \(tool-3-1, tool-3-3\).

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anhao/ai-pose-gallery-zh">GitHub - anhao/ ai -pose-gallery-zh: Open-source AI Character...</a></li>
<li><a href="https://www.sucaizy.com/13828/html">Github 上斩获7.3K stars，超宝藏的 AI ...</a></li>
<li><a href="https://www.runflow.io/blog/comfyui-consistent-characters-flux">ComfyUI Consistent Character With FLUX (2026 Guide)</a></li>
<li><a href="https://github.com/hexclouds14/comfyui-character-workflow/tree/main">ComfyUI Character Sheet Workflow - GitHub</a></li>

</ul>
</details>

**Tags**: `#ai-image-generation`, `#open-source`, `#character-consistency`, `#comfyui`, `#mcp`

---

<a id="item-tech-news-4"></a>
### [Roundup: two no-card free API offers — Adaption's 1,000 credits and DeepL's 1M characters](https://x.com/chuhaiaaa/status/2138516057799180634) ⭐️ 5.0/10

A Chinese-language roundup by @chuhaiaaa describes two free API allowances circulating on the timeline that require no credit card: Adaption's 1,000 credits for new accounts, usable against DeepSeek, GLM, Qwen and Gemma through OpenAI-compatible endpoints, and DeepL's API Developer free tier, which the post says is now a one-time 1,000,000-character allowance replacing an earlier tier of 500,000 characters per month. The post's main value is cautionary rather than technical: it flags that the credit's dollar value is disputed, with some posts claiming 1 Credit = $1 \(about $1,000\) while others read the documentation as implying roughly $0.01 per credit \(about $10\), and it attributes token estimates — such as roughly 3.33 billion input tokens for DeepSeek V4.1 Flash — to bloggers working from the official price list rather than to the author's own testing. The post also reports free-tier rate limits of 25 requests and 250,000 tokens per minute for Adaption, and states that its figures reflect the time of writing and should be checked against official pages.

twitter · chuhaiaaa · Dec 31, 06:02

**「Background」** DeepL's API Developer plan is the vendor's free tier for testing its translation API; DeepL's help center states that it carries a total translation limit of 1,000,000 characters that does not reset, after which users must upgrade to the paid Growth plan. Adaption Labs is a platform for adapting data and building model-ready training datasets, and is listed as giving new sign-ups 1,000 free credits with no card required.

**「What to check before claiming」** Developers wiring either allowance into automated pipelines should confirm the actual credit value in their own console and DeepL's per-document billing rules first: the post reports that Word, PPT, Excel and PDF files are charged a 50,000-character minimum each, which would cap the 1,000,000 characters at roughly 20 small files, while plain text, HTML and subtitle formats are billed by actual character count. It also warns that DeepL lists "delete text immediately after translation" as a paid Growth-tier benefit and that datasets exported from Adaption's free tier to Hugging Face or Kaggle default to public, so confidential documents and customer data should not be routed through the free tiers.

<details><summary>References</summary>
<ul>
<li><a href="https://onehack.st/t/adaption-labs-1-000-free-credits-no-card-deepseek-qwen-model-training/328085">Adaption Labs — 1,000 free credits , no card: DeepSeek , Qwen ...</a></li>
<li><a href="https://support.deepl.com/hc/en-us/articles/360021200939-DeepL-API-plans">DeepL API plans – DeepL Help Center | How Can We Help You?</a></li>

</ul>
</details>

**Tags**: `#free API credits`, `#LLM APIs`, `#DeepL`, `#open-source models`, `#pricing transparency`

---

<a id="item-tech-news-5"></a>
### [Saladday claims 73.2B tokens distilled into a 20,916-line rule-based English-to-Chinese translator](https://x.com/saladday/status/2138515899762237756) ⭐️ 5.0/10

MiniMax researcher saladday says the team spent 73.2B tokens with an internal MiniMax model to build an English-to-Chinese translator that consumes zero model tokens at runtime, delivered as 20,916 lines of Python made up of dictionaries and if-else statements. The post frames this as a new kind of scaling curve — one plotted over a piece of code rather than model weights — and says the team will keep investing compute to see whether a rule-based translator can beat a neural one. The headline claim that translation is "solved" is asserted rather than demonstrated: the post offers no benchmarks, no quality or latency comparison against neural baselines, no methodology, and only a link as a demo.

twitter · saladday · Dec 31, 06:01

**「Heuristic Learning」** The post credits Jiayi Weng's \(@Trinkle23897\) "Heuristic Learning" as its inspiration: a paradigm in which an LLM iteratively writes and revises explicit code and rules instead of relying on gradient updates to model weights, which Weng has argued makes anything continuously iterable on a candidate for the next paradigm. Related work in that line includes HL-ImageNet, which uses a non-neural code pipeline to test how far code-based heuristic updates can go on a constrained ImageNet-style perception task, and Medical Heuristic Learning, an LLM-driven framework for building interpretable, auditable clinical decision rules.

**「What it means in practice」** If the approach holds up, the cost structure of translation changes: a large one-time token spend is replaced at runtime by deterministic Python execution with no per-request model inference. On the evidence in this post, though, there is nothing to evaluate or adopt — no quality scores, no neural baseline, and no described method — so anyone wanting to check the claim would need the linked demo or a fuller technical writeup.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/Trinkle23897">Trinkle23897 (Jiayi Weng) · GitHub GitHub - Trinkle23897/learning-beyond-gradients: Heuristic ... Learning Beyond Gradients - trinkle23897.github.io Jiayi Weng - n+e&#x27;s blog Jiayi Weng on X: &quot;@ColinYu14116982 That’s exact why you need ... Medical Heuristic Learning: An LLM-Driven Framework for ... Medical Heuristic Learning: An LLM-Driven Framework for ...</a></li>
<li><a href="https://trinkle23897.github.io/learning-beyond-gradients/">Learning Beyond Gradients - trinkle23897.github.io</a></li>

</ul>
</details>

**Tags**: `#machine-translation`, `#program-synthesis`, `#knowledge-distillation`, `#symbolic-ai`, `#llm-research`

---

<a id="item-tech-news-6"></a>
### [X post claims AI video models need far less VRAM than LLMs](https://x.com/lxfater/status/2138513740303884385) ⭐️ 5.0/10

A post by @lxfater argues that AI video generation is far less constrained by GPU memory than text LLM inference, citing two open-source examples: h3-ncnn-vulkan running the 128GB MiniMax-H3 video model at, per the project's official estimate table, under 3GB of VRAM for a 5-second 480P clip with stereo audio on any Vulkan-capable GPU, and AtomicChat's 3-bit quantization of the 482B-parameter MAGI-2 video model peaking at 7.8GB on a 12GB RTX 5070 while producing a video with stereo audio in 11 minutes. The post's explanation is that autoregressive text decoding re-reads the weights for every token and is therefore limited by memory bandwidth, whereas video models compute tens of thousands of patches per step and reuse loaded weights, making them compute-bound. That difference, the post argues, is why weights can be streamed from system memory and disk in blocks and why small-VRAM setups can still render video. The post supplies no links, benchmarks or methodology, so its specific figures are the author's secondhand assertions rather than verified measurements.

twitter · lxfater · Dec 31, 05:53

**「What the cited projects document」** The projects behind the post's numbers do exist and document low-VRAM operation: coverage of h3-ncnn-vulkan describes it as running MiniMax H3 video and stereo audio on any Vulkan GPU without CUDA or PyTorch, with Apache-2.0 builds for Linux, macOS and Windows starting from 3.5 GB of VRAM — a floor slightly above the post's "under 3GB" figure — and the project repository confirms the Vulkan pipeline, the base MiniMax H3 model and 24 fps output with generated stereo audio. AtomicChat's MAGI-2-W3A8 model card reports its 3-bit W3A8 quantization of Sand AI's MAGI-2 rendering one video with stereo audio on a 12GB RTX 5070 in 11m 23s at 7.80 GiB peak GPU use, while also drawing 27.12 GB of system memory during the graph and 46.63 GB during setup with file caching. Sand AI released MAGI-2, a 482B audio-video model, as open weights on December 28, 2026, with official local-run guidance of 8 GPUs at roughly 240GB of memory and about 1TB of disk.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/nihui/h3-ncnn-vulkan/blob/master/">MiniMax-H3 ncnn Vulkan - GitHub</a></li>
<li><a href="https://comfyui-wiki.com/en/news/2026-12-01-h3-ncnn-vulkan">MiniMax H3 on Any Vulkan GPU: No CUDA, No PyTorch, No Python</a></li>
<li><a href="https://huggingface.co/AtomicChat/MAGI-2-W3A8">AtomicChat/MAGI-2-W3A8 · Hugging Face</a></li>
<li><a href="https://cldnavi.com/en/blog/magi-2-open-weights-guide-2026/">MAGI-2 Complete Guide (2026): A 482B Audio-Video Model Goes ...</a></li>

</ul>
</details>

**Tags**: `#ai-video-generation`, `#model-quantization`, `#gpu-memory`, `#inference-optimization`, `#open-source-ai`

---

<a id="item-tech-news-7"></a>
### [YiMu v1 open weights: text-directed real-time talking avatars](https://x.com/UPD000/status/2138512444918046953) ⭐️ 5.0/10

YiMu v1 has been released with open weights as a 4.15 GB LoRA that sits on top of MiniMax-H3 Ref2VA, letting one reference photo set the person and scene and a 15-second voice sample set the timbre, while text instructions direct dialogue, pauses, gestures and scene changes in order. According to the post, each instruction covers 17 frames, every audio-video chunk is generated in four steps with the Pika H3 Flex LoRA loaded alongside, and output is 1344x768 at 24 fps with 32 kHz stereo audio; the author claims it covers photorealistic people and stylized characters, full-body motion such as leaning forward or standing up, object interaction like picking up a mug, and mid-stream scene edits such as changing a jacket color. The setup is heavy: with the MiniMax-H3 base and the Pika LoRA the checkpoints need roughly 140 GiB of disk on Linux with Python 3.12 and a CUDA 12.6 NVIDIA driver. The weights follow the MiniMax H3 Community License, which excludes the EU, the UK, South Korea and the US, and the post supplies no benchmarks or measured latency figures to back the real-time claim.

twitter · UPD000 · Dec 31, 05:47

**「Base model and reported results」** YiMu v1 is an adapter rather than a standalone model: its Hugging Face repository describes it as a 4.15 GB LoRA for MiniMax-H3 Ref2VA, matching the post's description of directing what the avatar says, when it pauses, how it moves and interacts with objects, and how the scene changes over time. The project page reports 78.98 for instruction following, 2.42 points above MiniMax-H3, but MiniMax-H3 scored higher on temporal grounding, 60.49 versus 46.17 for YiMu, indicating a trade-off between following instructions and starting actions at their scheduled times.

**「Licensing limits who can deploy it」** For many teams the binding constraint is licensing rather than disk space: the MiniMax H3 Community License defines an Applicable Territory that explicitly excludes the United States, the European Union, the United Kingdom and South Korea, and it is not an Apache 2.0 or MIT grant. Reporting on the agreement says it took effect on August 2, 2026. Developers in those four regions therefore need separate authorization before running YiMu v1 or the MiniMax-H3 base it depends on.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/YiMu-VidGen/YiMu-v1">YiMu -VidGen/ YiMu - v 1 · Hugging Face</a></li>
<li><a href="https://yimu-vidgen.github.io/">YiMu : Direct Your Avatar in Real Time with Versatile Control</a></li>
<li><a href="https://minimaxh3.co/open-source/license">MiniMax H3 License Explained: Commercial Use &amp; Restrictions</a></li>
<li><a href="https://www.techtimes.com/articles/322904/20260804/minimax-h3-open-weights-exclude-us-eu-uk-korea-local-deployment.htm">MiniMax H3 Open Weights Exclude US, EU, UK, and Korea From ...</a></li>
<li><a href="https://minimax-h3.wiki/local/minimax-h3-license/">MiniMax H3 license for local deployment</a></li>

</ul>
</details>

**Tags**: `#generative-ai`, `#video-generation`, `#open-weights`, `#real-time-inference`, `#avatars`

---

<a id="item-tech-news-8"></a>
### [Unsloth adds Creative Studio desktop app for local image, video and audio generation](https://x.com/OLDPANN/status/2138511401841033353) ⭐️ 5.0/10

Unsloth's v0.1.944-beta release introduces Creative Studio, a free desktop app for Mac, Windows and Linux that runs image generation, video with sound, TTS, voice cloning, music stem splitting and local chat offline in a single program, with installers of roughly 28.8 MB for Windows x64 and 29.1 MB for the macOS dmg. The most practical change is that new Windows and Linux installs no longer bundle PyTorch: chat, images, video and audio run on GGUF models out of the box, and PyTorch is only downloaded if you click Train for LoRAs, saving 1–2 GB. Models cited include MiniMax-H3, FLUX 3, Qwen-Image-2.1, LTX-2.5, Kokoro, PocketTTS and Qwen3-TTS voice cloning from about 10 seconds of audio, with the core licensed Apache-2.0 and the desktop/UI AGPL-3.0. The headline speedups — Qwen4 decode over 10% faster, small safetensors 2.5–12× faster on an RTX 5090 on Windows, Wan 2.2 5B up to 1.4× on two 16 GB NVIDIA GPUs, and Krea-2-Turbo dropping from 32–55 seconds to about 15 seconds on a 16 GB RX 9060 XT on Linux — are vendor-reported figures with no published benchmark methodology, and the release is still beta.

twitter · OLDPANN · Dec 31, 05:43

**「Background」** Unsloth is an open-source project for running and training LLMs and diffusion models, offered in three forms: the Unsloth Desktop app, the Unsloth Studio web UI, and the code-based Unsloth Core \(tool-2-2\); its Creative Studio page describes the app as free, open-source and running on your own computer \(tool-2-1\). Earlier betas in the same series have shipped incremental desktop fixes — v0.1.924-beta restored smooth chat scrolling on Linux with NVIDIA driver 590 and newer under X11, and made the Linux installer install ROCm torch instead of CPU torch for the RX 9060 XT \(tool-2-3\).

**「What it means for users」** For anyone consolidating local generative tooling, the on-demand PyTorch install means a fresh Windows or Linux machine starts far lighter, but LoRA training now requires a separate 1–2 GB download before it can run, and GGUF-first defaults mean existing PyTorch-format workflows are not the out-of-the-box path. The speedup figures are the project's own claims, repeated in its release notes rather than independently measured \(tool-3-1\), so users should benchmark on their own hardware before switching; the same releases page lists further AMD work, including Krea-2 INT8 reloads up to 14 seconds faster on AMD Strix Halo and more reliable GPU memory detection with better recovery when multi-GPU setups run out of memory \(tool-3-3\).

<details><summary>References</summary>
<ul>
<li><a href="https://unsloth.ai/creative">Unsloth Creative Studio</a></li>
<li><a href="https://github.com/unslothai/unsloth">GitHub - unslothai/ unsloth : Run and train LLMs and diffusion models...</a></li>
<li><a href="https://whatsnew.fyi/product/unsloth/releases/v0.1.924-beta">unsloth v 0 . 1 .924- beta release notes · What&#x27;s New</a></li>
<li><a href="https://newreleases.io/project/github/unslothai/unsloth/release/v0.1.944-beta">unslothai/unsloth v0.1.944-beta on GitHub - NewReleases.io</a></li>
<li><a href="https://github.com/unslothai/unsloth/releases">Releases · unslothai/unsloth · GitHub</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#generative-ai`, `#local-inference`, `#release-announcement`, `#ai-tooling`

---

<a id="item-tech-news-9"></a>
### [Qwen-Audio-4-ASR tops Artificial Analysis ASR ranking by 0.01 points](https://x.com/Starmanwhoo/status/2138518357481787842) ⭐️ 4.0/10

A post about Alibaba's Qwen-Audio-4-ASR claims the model ranks first on Artificial Analysis's speech-to-text leaderboard with a 1.58% word error rate, and the accompanying Chinese text specifies that the margin over Seed ASR 2.5 is just 0.01 percentage points \(1.58% versus 1.59%\). The same post reports that for one hour of English audio Qwen finished in roughly 94 seconds against about 128 seconds for Seed, a figure converted from a chart's speed multipliers, and stresses that this is a non-streaming test that cannot be used to estimate real-time captioning latency. It also notes that Alibaba shipped Qwen-Image and Qwen-Audio a day apart. No model card, dataset breakdown, licensing terms, or availability details are provided.

twitter · Starmanwhoo · Dec 31, 06:11

**「Background」** Artificial Analysis's non-streaming speech-to-text leaderboard ranks systems by a Word Error Rate Index \(AA-WER v2.2\) that blends three datasets — AA-AgentTalk at 50%, VoxPopuli-Cleaned-AA at 25%, and Earnings22-Cleaned-AA at 25% — where a lower percentage is better. A third-party write-up on the release describes Qwen-Audio-4-ASR as supporting 153 languages with 42.2% fewer errors than the prior version, a claim the post itself does not substantiate.

**「Impact」** For teams selecting a batch transcription model, the leaderboard gap is effectively a tie at 1.58% versus 1.59%, so the post's throughput comparison — roughly 94 seconds versus 128 seconds for an hour of English audio — is the more practical differentiator, even though it comes from the poster's own reading of a chart rather than from Artificial Analysis. Because the measurement is non-streaming, neither the word error rate nor the transcription time supports decisions about live captioning or real-time subtitle latency, and the post offers no licensing or availability information to act on.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/speech-to-text/non-streaming">Speech to Text ( ASR ) Providers Leaderboard ... | Artificial Analysis</a></li>
<li><a href="https://neuroservicesnews.ru/post/alibaba-qwen-audio-4-sintez-rechi-live-asr-obzor-ceny-dostup">Qwen - Audio - 4 от Alibaba: TTS, Live и ASR — обзор · Нейроньюс</a></li>

</ul>
</details>

**Tags**: `#speech-recognition`, `#alibaba-qwen`, `#model-releases`, `#benchmarks`, `#ai-industry`

---

<a id="item-tech-news-10"></a>
### [FreeVideo claims local MiniMax H3 video generation on 8GB VRAM](https://x.com/0xLorne94/status/2138515433812549684) ⭐️ 4.0/10

A post promoting FreeVideo says the Apache 2.0-licensed tool runs MiniMax H3 on a personal machine with a minimum of 8GB VRAM and 16GB RAM, generating video with audio from text or from a photo used as the opening frame, and producing one video per prompt line for batch runs. It also says FreeVideo can be driven by Claude Code or Codex: given a prompt such as "a puppy sees the ocean for the first time," the agent writes a story, draws reference images, generates individual shots and stitches them into a short film, with video, audio and subtitles editable on a timeline. Windows and Linux require an RTX 30-series or newer NVIDIA GPU, Mac support is limited to Apple silicon, installers exist for both, and the first generation downloads the model. The post cites 6,000+ GitHub stars; the memory figures, star count and workflow claims come from a promotional post and are not independently verified here.

twitter · 0xLorne94 · Dec 31, 05:59

**「Background」** FreeVideo is an open-source project from FlashML-org that advertises creating videos with sound from text, pictures and reference clips on a canvas, running MiniMax H3 with as little as 8GB of VRAM and 16GB of RAM while adapting to available hardware automatically \(tool-1-1\). Third-party coverage dated October 8, 2026 described it as an open-source app from FlashML-org that runs the MiniMax H3 text-and-image-to-video model with audio locally, starting at 8GB VRAM and 16GB RAM \(tool-1-2\). A separate GitHub project page for FreeVideo-MiniMax-H3 describes the engine as built on OpenVDN's 8-step VDN-H3 model with Video DeltaNet hybrid attention, coordinating VRAM, system memory and disk by adjusting weight placement, compute precision and attention kernels to the hardware \(tool-1-3\).

**「Licensing, not hardware, is the constraint」** The practical question for anyone considering local generation is licensing rather than GPU capacity: MiniMax released Hailuo 3's weights openly on August 3, 2026, but under a license that reportedly excludes local deployment in the US, EU, UK and South Korea \(tool-3-2\). H3 is also the model running inside MiniMax's consumer Hailuo AI app \(tool-3-1\), so users in those regions who want to swap credit-based hosted generation for a local tool should check the model's license terms before relying on a wrapper such as FreeVideo.

**Tags**: `#video generation`, `#open source`, `#local inference`, `#AI tooling`, `#consumer hardware`

---

<a id="item-tech-news-11"></a>
### [Ry: single-file coding agent for macOS, Linux and WSL](https://x.com/OharaNiko/status/2138512286524314029) ⭐️ 4.0/10

A post by @OharaNiko describes Ry, a coding agent distributed as a single file that needs no Node.js installation and runs on macOS, Linux and WSL after being built with one command. It can be pointed at Codex, MiniMax or OpenRouter as its model backend, and can also take a git diff as input for read-only code review. The post is a summary of the project's own documentation with an outbound link, and it gives no version, license, benchmark or adoption data, so the claims are unverified.

twitter · OharaNiko · Dec 31, 05:47

**「Background」** Ry's pluggable backends follow a pattern already common in terminal coding agents: OpenAI's Codex CLI is an open-source local coding agent that runs in the terminal and supports multiple model providers, including OpenRouter's unified API with provider failover. Against Node-based CLI tooling that requires installing packages, a single-file build removes that setup step, though the post supplies no detail on how Ry is packaged or distributed.

**「Practical constraint」** The two limitations the post itself flags — network calls made through the system curl that ignore proxy settings, and no sandbox isolation — make Ry a poor fit for machines behind mandatory proxies or for repositories containing credentials; the author explicitly advises against pointing it at repos with keys or that you do not trust.

<details><summary>References</summary>
<ul>
<li><a href="https://openrouter.ai/docs/cookbook/coding-agents/codex-cli">Codex CLI Integration - OpenRouter</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#developer tools`, `#open source`, `#CLI tooling`, `#security`

---

<a id="item-tech-news-12"></a>
### [Report: Alibaba's HappyWan undercuts Seedance on price; Seedance 3.0 planned](https://x.com/xtralite_ai/status/2138510342569226408) ⭐️ 4.0/10

A post relaying LatePost reporting says Alibaba's HappyWan is priced at RMB 1.2 per second for 1080p text-to-video generation — one-third of Seedance 2.5's public rate — and that ByteDance launched Seedance 2.6 ten days after HappyWan's release. The post's competitive claims rest on anonymous sourcing: a "ByteDance insider" said internal evaluations found HappyWan already outperformed Seedance 2.5 in certain scenarios, and the author adds that users at one video tool provider recently spent more credits on HappyWan than on Seedance 2.5. It frames the market's dividing line as cost per second for e-commerce advertisers and short-drama buyers rather than visual fidelity, while saying the Seedance team's stated priority is pushing capability to stay first rather than fighting a price war. Separately, and as an unshipped plan, LatePost is cited saying ByteDance aims to release a larger-parameter Seedance 3.0 around Chinese New Year 2027, with language and vision sharing one backbone, direct understanding of short prompts instead of a separate prompt-expansion model, and chat-based iterative editing after generation.

twitter · xtralite\_ai · Dec 31, 05:39

**「Background」** HappyWan is a shipped product rather than an announcement: it has been available since December 7, 2026 on Alibaba Cloud Model Studio and Higgsfield, producing clips of 2 to 45 seconds at up to 1080p with native audio from text, start and end frames, or reference inputs, and can also edit or extend existing video. Alibaba Cloud's documentation describes it as a reference video generation model for text, image, and video inputs supporting up to 1080P and 45-second output, with published billing and rate limits.

**「Impact」** For buyers who purchase video generation by the second — e-commerce advertisers and short-drama producers — the reported RMB 1.2 per second 1080p rate against a Seedance 2.5 price roughly three times higher, combined with a ten-day competitive response, means per-second pricing and model versions are shifting on a weeks-long cadence rather than a stable annual cycle. The post also warns that US regulatory policies could sharply shrink the advanced compute available to Chinese companies overseas within months; reporting on tightened US AI export controls similarly suggests Chinese developers could face delays in advancing and rolling out new models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.datacamp.com/blog/happy-wan">Happy Wan: Alibaba&#x27;s Video Model, Benchmarks, and Pricing</a></li>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/happywan">HappyWan reference video generation model - Alibaba Cloud</a></li>
<li><a href="https://www.npr.org/2026/12/22/g-s1-160810/china-warns-of-countermeasures-if-u-s-enacts-congress-ai-export-controls">China warns of countermeasures if U . S . enacts Congress&#x27; AI export ...</a></li>

</ul>
</details>

**Tags**: `#ai-video-generation`, `#competitive-landscape`, `#model-pricing`, `#china-ai-industry`, `#industry-analysis`

---

<a id="item-tech-news-13"></a>
### [Claim: four DGX Sparks serve stock DeepSeek-V4.1-Flash-1214 at 1M-token context](https://x.com/bonellisystems/status/2138338031123787867) ⭐️ 4.0/10

A post from @bonellisystems opens a seven-part thread describing a four-node NVIDIA DGX Spark cluster — 512 GiB of combined unified memory, wired as a switchless ConnectX-7 ring — that it says serves the stock DeepSeek-V4.1-Flash-1214 weights at 1M-token context entirely locally. The author states there is no fine-tuning, no LoRA, and no abliteration involved. Only the first post of the thread is available, and it contains no benchmarks, throughput or latency figures, software stack details, or methodology, so the serving claim is currently unverified.

twitter · bonellisystems · Dec 30, 18:14

**「Background」** DeepSeek-V4.1-Flash-1214 is an open-weight multimodal reasoning model released December 14, 2026, accepting image and text input with text output and a 1M-token context window. DeepSeek describes it as building on the earlier V4.1-Flash-1017 release, keeping comparable total output length while using parallel tool calling to reduce tool-call round trips and wait time. The 1M-token context is therefore a model-level specification, which is what makes the post's claim about running that full context across four DGX Spark nodes the relevant question.

**「Impact」** The topology described is an officially documented one rather than a bespoke build: NVIDIA's DGX Spark HPC Developer Kit, announced at SC26, connects four DGX Sparks each directly to its two neighbors in a ring over ConnectX-7 with no network switch to buy or configure, and NVIDIA's own guidance covers scaling to eight nodes using ConnectX-7 RDMA over Converged Ethernet to fit larger models in memory and improve throughput. For anyone attempting a comparable local setup, that means the hardware configuration is reproducible without a switch, but the post supplies no throughput or latency numbers to compare against, so the 1M-token serving claim cannot be checked from the material given.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214">deepseek-ai/DeepSeek-V4.1-Flash-1214 · Hugging Face</a></li>
<li><a href="https://lmstudio.ai/models/deepseek-v4.1-flash-1214">DeepSeek V4.1 Flash 1214 - lmstudio.ai</a></li>
<li><a href="https://whitepapers.openzeka.com/papers/dgx-spark-switchless-ring-tensor-parallel/">TP 4 Inference on a 4 × DGX Spark Cluster Without a Switch</a></li>
<li><a href="https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/">Running Frontier-Class AI Models Across 8 NVIDIA DGX Spark Nodes</a></li>

</ul>
</details>

**Tags**: `#local-llm-inference`, `#nvidia-dgx-spark`, `#gpu-clustering`, `#model-serving-infrastructure`, `#open-weight-models`

---

<a id="item-tech-news-14"></a>
### [Unverified post claims BLACKBOX AI open-sourced CPU-only backdoor scanner WeightGuard-4B](https://x.com/HBDS791095/status/2138246088486449638) ⭐️ 4.0/10

An X post from @HBDS791095 claims BLACKBOX AI published "BLACKBOX-WeightGuard-4B" on Hugging Face under Apache-2.0, described as a CPU-only tool that inspects model weight matrices for hidden backdoors, removes trigger directions from poisoned LoRA adapters without retraining, and includes an abliteration-hardened variant based on Qwen3-4B-Instruct-2507. The post cites precise figures — 1.3-second detection, 0.46-second "heal", jailbreak success dropping from 30.35% to 0.32% while MMLU-Pro moves from 50.0% to 50.5% and MBPP holds at 83.0%, plus 100% backdoor recall \(42/42\) and 0.00% false positives \(0/39\) on an 81-model test set and 0.9621 Macro AUROC on 1,224 unknown attack families — but attributes none of them and links only to a t.co URL rather than a model card or repository. Nothing in the supplied evidence independently confirms the release or its benchmarks, so these should be treated as unverified claims until the model card, code, and evaluation harness can be checked.

twitter · HBDS791095 · Dec 30, 12:09

**「Background」** Weight-level inspection targets a gap in earlier backdoor research: work such as AEVA addressed black-box detection where the model is fully opaque and only its final output label is observable \(tool-1-3\). Abliteration is likewise an established community practice rather than a new idea, with adapters published on Hugging Face that remove a model's refusal direction from a base checkpoint \(tool-1-2\).

**「Impact」** If the tool works as described, CPU-only weight screening plus SARIF v2.1.0 output would let teams scan third-party checkpoints and LoRA adapters inside GitHub Actions without GPUs or trigger-revealing test data — a workflow the research literature is pursuing independently: a February 2026 paper proposes static, weight-only detection over LoRA adapters because running models with test inputs is impractical for screening thousands of adapters whose triggers are unknown \(tool-3-2, tool-3-1\), building on the premise that backdoors concentrate singular values in the weight matrices \(tool-3-3\). Until the model card, code, and benchmark setup are published and reproducible, teams should not treat the quoted recall, false-positive, or AUROC numbers as grounds for gating model imports.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/MachineElves/Qwen4-35B-A3B-abliteration-LoRA">MachineElves/Qwen4-35B-A3B- abliteration - LoRA · Hugging Face</a></li>
<li><a href="https://arxiv.org/abs/2110.14880">[2110.14880] AEVA: Black - box Backdoor Detection Using...</a></li>
<li><a href="https://arxiv.org/pdf/2602.15195">Weight space Detection of Backdoors in LoRA Adapters</a></li>
<li><a href="https://arxiv.org/abs/2602.15195">Weight space Detection of Backdoors in LoRA Adapters</a></li>
<li><a href="https://openreview.net/pdf?id=x1UDCd6Pjp">WEIGHT SPACE DETECTION OF BACKDOORS IN LORA ADAPTERS</a></li>

</ul>
</details>

**Tags**: `#ai-security`, `#model-supply-chain`, `#open-source-ai`, `#backdoor-detection`, `#mlops-ci-cd`

---
{% endraw %}
