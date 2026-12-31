---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: "en"
---

{% raw %}
> From 187 items, 13 important content pieces were selected

---

**Technology News**
1. [Qwen releases Qwen-Audio-4 series: full-duplex Live, 153-language ASR, 138-language TTS](#item-tech-news-1) ⭐️ 7.0/10
2. [Letta swarm test: peer-to-peer message board beat manager-plus-workers on vLLM decoding task](#item-tech-news-2) ⭐️ 6.0/10
3. [Alibaba's Qwen team releases Qwen-Image-3.5 image generation and editing model](#item-tech-news-3) ⭐️ 5.0/10
4. [Unsloth Creative Studio bundles local image, video and audio generation in one desktop app](#item-tech-news-4) ⭐️ 5.0/10
5. [Post claims Qwen4-35B-A3B quantizations cut weight memory from 69GB to 12–15GB](#item-tech-news-5) ⭐️ 5.0/10
6. [Ant Group's Agent-Venus computer-use agents land in 125B and 35B open weights](#item-tech-news-6) ⭐️ 5.0/10
7. [Developer reports local MiniMax H3 video generation times on Apple Silicon and RTX 2070](#item-tech-news-7) ⭐️ 5.0/10
8. [Latent Space Programming: LLM rewrites a video model's latents mid-generation](#item-tech-news-8) ⭐️ 5.0/10
9. [BLACKBOX AI claims CPU-only WeightGuard-4B scans and heals model-weight backdoors](#item-tech-news-9) ⭐️ 5.0/10
10. [Unverified post: China Telecom's AI unit open-sources Xing4.1-Flash, a 285B Ascend-trained MoE](#item-tech-news-10) ⭐️ 4.0/10
11. [Roundup: reported Oracle–Broadcom loan for OpenAI chips; Qwen ships image and audio models](#item-tech-news-11) ⭐️ 4.0/10
12. [Tweet pitches router ranking 83 abliterated models by multi-turn loop rate](#item-tech-news-12) ⭐️ 4.0/10
13. [4.2GB Q4\_0 checkpoint is not the full VRAM requirement for Qwen-Image-2.1 Omni v0.2](#item-tech-news-13) ⭐️ 4.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Qwen releases Qwen-Audio-4 series: full-duplex Live, 153-language ASR, 138-language TTS](https://x.com/Alibaba_Qwen/status/2138470285439598687) ⭐️ 7.0/10

Alibaba's Qwen team announced the Qwen-Audio-4 series, three separately named models covering real-time speech interaction, recognition, and synthesis: Qwen-Audio-4-Live, Qwen-Audio-4-ASR, and Qwen-Audio-4-TTS. The team describes Live as a native full-duplex model that listens and speaks simultaneously and runs conversation and task execution in parallel; ASR claims multimodal context-enhanced recognition in 153 languages with real-time speaker diarization, visual context, and controllable text refinement; TTS claims controllable generation in 138 languages with independent control of voice identity and speaking style. The post states the series is available now with links to each model, but it provides no benchmarks, architecture or training details, licensing terms, or technical report, so the capability and language-coverage figures are vendor claims rather than independently measured results.

twitter · Alibaba\_Qwen · Dec 31, 03:00

**「Earlier Qwen speech models」** Qwen's speech work previously included the open-source Qwen3-ASR family, whose 1.7B and 0.6B models supported language identification and recognition in 52 languages and dialects and were built on the audio understanding of the Qwen3-Omni foundation model. Against that earlier recognition line, the announced 153-language ASR coverage and the bundling of full-duplex dialogue and controllable synthesis into one series represent a substantially broader scope than Qwen's prior audio releases.

**「What developers should check」** Because the three capabilities ship as separate models, teams building voice agents can adopt only the piece they need — for example Qwen-Audio-4-ASR for transcription with diarization — but the announcement gives no accuracy figures, latency numbers, or license terms, so anyone evaluating it for production or commercial use will need the model documentation and their own testing before committing.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/QwenLM/Qwen3-ASR">GitHub - QwenLM/ Qwen 3- ASR : Qwen 3- ASR is an open-source series ...</a></li>

</ul>
</details>

**Tags**: `#speech-ai`, `#model-release`, `#alibaba-qwen`, `#text-to-speech`, `#voice-agents`

---

<a id="item-tech-news-2"></a>
### [Letta swarm test: peer-to-peer message board beat manager-plus-workers on vLLM decoding task](https://x.com/LLLMagentic/status/2138496723458609190) ⭐️ 6.0/10

A post summarizing a Letta experiment reports that changing only how agents coordinated — not the model or hardware — moved results from +12.6% to +42.3% on a task of speeding up vLLM decoding, run with Claude Opus 5.5 at max effort on 8 B300 GPUs over 6 hours. The three designs compared were a Message Board \(workers post to a shared channel and DM each other\), a Metaharness \(one manager with isolated workers, described as the default in most agent products\), and Dynamic Workflows \(an orchestrator that writes code to spawn workers\); the peer-to-peer message board came out ahead, with the post citing instances of one worker flagging a teammate's broken optimization and another DMing an edge-case fix 36 seconds later. The post also flags two caveats: chatty swarms cost more because communication consumes tokens, and the gains scale with model capability — GPT-6.3 Astra went from +13.7% solo to +33.6% in a swarm, while DeepSeek V4.1 Flash went only from +6.8% to +11.3%. This is a vendor's own experiment relayed through a social-media post: the supplied material includes no methodology, benchmark definition, run counts, or variance, and the figures cannot be independently verified from it.

twitter · LLLMagentic · Dec 31, 04:45

**「Coordination topologies as a design choice」** Multi-agent systems have to decide how agents exchange information, and Letta's own write-up on swarm architectures describes Message Board, Metaharness, and Dynamic Workflows as distinct options, including code-based orchestration through purpose-built SDKs that define how agents are spawned and communicate. The manager-plus-isolated-workers pattern the post calls out as the common default routes all coordination through a single orchestrator, so workers cannot see or correct each other's work directly.

**「What builders should weigh」** Teams building on orchestrator-routed designs may need to test whether letting workers message each other improves outcomes on their own tasks, while budgeting for the higher token spend that peer-to-peer traffic implies. The tradeoff is not one-sided: practitioner write-ups note that direct agent-to-agent communication is simpler to implement but harder to debug at scale, and that distributing control removes the single point of failure a supervisor topology creates — so a topology change should be evaluated against observability and cost, not just task score.

**Tags**: `#multi-agent-systems`, `#agent-orchestration`, `#llm-inference-optimization`, `#benchmarks`, `#ai-engineering`

---

<a id="item-tech-news-3"></a>
### [Alibaba's Qwen team releases Qwen-Image-3.5 image generation and editing model](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 5.0/10

Alibaba's Qwen team announced Qwen-Image-3.5, a single model for text-to-image, image-to-image, and multi-turn editing, available through QwenCloud. The company claims it holds pixel-level consistency across 100+ successive edit rounds, accepts up to 10 reference images fused into one output, produces native four-channel RGBA images with transparency, and renders text in dozens of languages. Listed API pricing is $0.008 per input image \(both 1K and 2K\), $0.012 per 1K output image, and $0.024 per 2K output image. Every capability claim in the announcement is self-reported: the post provides no benchmarks, evaluation methodology, architecture details, license terms, or comparison against the previous version.

twitter · Alibaba\_Qwen · Dec 30, 08:05

**「Where it fits」** Qwen-Image is Alibaba's image model line, and QwenCloud's model page describes Qwen-Image-3.5 as a unified generation-and-editing model that, compared with its predecessor, delivers faster inference and improved visual consistency. The model is listed as proprietary rather than open-weight, and the Image Edit Arena leaderboard ranks it \#4 of 68 models with a score of 1,481.

**「Cost and access implications」** Because the model is billed per image on both the input and output side, editing workflows cost more than the headline output price suggests: at the posted rates a single 1K edit runs $0.020 \($0.008 input + $0.012 output\) and a 2K edit $0.032, so a 100-round chain that re-uploads the previous image each round would total roughly $2.00 to $3.20. Teams that need self-hosted or locally run weights cannot use this release, since access is through the QwenCloud API; third-party listings describe the model as building on Qwen Image 3.0 Pro with a dedicated successive-edit mode, up to 10 reference images, and native transparency, and one API provider documents up to six images per text request at sizes up to 2048 × 2048.

**「Pushback on the pricing framing」** A Chinese-language post included in the supplied material argues that the release is being misread: the author says they checked Hugging Face, QwenCloud, and Google's pricing pages and found no open weights for Qwen-Image-3.5, so it is API-only, and that the widely circulated "about $0.01 per image" figure understates editing costs because input images are billed separately. The same post claims Gemini Nano Banana 3 outputs at $0.0336 for 1K and $0.0504 for 2K, which would make Qwen cheaper for ordinary generation but roughly comparable at 10-reference 2K fusion; those comparisons are the author's own checking and are not independently verified here.

<details><summary>References</summary>
<ul>
<li><a href="https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1">Qwen - Image - 3 . 5 - QwenCloud</a></li>
<li><a href="https://arena.ai/leaderboard/image/image-edit/single-image/models/qwen-image-3.5-xom5">Qwen - Image - 3 . 5 : rank, score, and price on the Image Edit Arena</a></li>
<li><a href="https://nanobanana.io/models/qwen-image-3-5">Qwen Image 3 . 5 AI Image Generator &amp; Editor | Nano Banana</a></li>
<li><a href="https://www.atlascloud.ai/">AI Creation Engine: Video, Image &amp; LLM APIs | Atlas Cloud</a></li>

</ul>
</details>

**Tags**: `#generative-ai`, `#image-generation`, `#model-release`, `#alibaba-qwen`, `#multimodal-ai`

---

<a id="item-tech-news-4"></a>
### [Unsloth Creative Studio bundles local image, video and audio generation in one desktop app](https://x.com/superalesha/status/2138298541118501258) ⭐️ 5.0/10

Unsloth has released Creative Studio, described in the announcement as a free, open-source desktop app for Mac, Windows and Linux that runs image generation, video with audio, speech and voice cloning, music stem separation and chat locally. The headline packaging change is that chat, image, video and audio now run on GGUF models by default, so new Windows and Linux installs skip the 1–2 GB PyTorch download and fetch PyTorch only when the user starts LoRA training. Vendor-reported speedups include Qwen4 decode more than 10% faster, small safetensors 2.5–12x faster on an RTX 5090, Wan 2.2 5B video up to 1.4x faster on two 16 GB NVIDIA GPUs, and Krea-2-Turbo image generation dropping from 32–55 seconds to about 15 seconds on a 16 GB AMD RX 9060 XT. These claims come from a third-party enthusiast post quoting Unsloth's own announcement, and the post supplies no benchmarks, licensing detail or independent verification.

twitter · superalesha · Dec 30, 15:37

**「Why the GGUF default matters」** Unsloth's existing tooling is centered on accelerating model fine-tuning and training with custom kernels, so Creative Studio extends that work into a single end-user desktop application. The packaging change is significant because PyTorch has been the usual runtime dependency for local generative workloads, whereas GGUF is a quantized model format that lets inference run without it. The post frames the friction being removed as the need to maintain separate Python environments per tool and rely on ComfyUI working out of the box.

**「What users should check」** Windows and Linux users no longer face a multi-gigabyte PyTorch download before first use, but the practical limits are hardware- and stage-dependent: the post's own follow-up notes the desktop app is beta, video generation requires a GPU or Apple Silicon Mac, and only small models such as Kokoro and PocketTTS run offline without a GPU. Anyone weighing it against paid image, video or music subscriptions should treat the quoted speedups as vendor-reported and unverified rather than measured.

**Tags**: `#local-ai`, `#open-source`, `#generative-ai`, `#model-inference`, `#developer-tools`

---

<a id="item-tech-news-5"></a>
### [Post claims Qwen4-35B-A3B quantizations cut weight memory from 69GB to 12–15GB](https://x.com/lemonDefi1/status/2138497175042560500) ⭐️ 5.0/10

An X thread by @lemonDefi1 walks through GGUF quantization variants of Qwen4-35B-A3B, stating that weight memory drops from roughly 69GB to about 12–15GB and that the IQ2\_S file is 11.88GB while "reportedly" retaining 95.3% of reference performance, with IQ3\_XXS or IQ3\_S offered as a better memory-versus-benchmark balance depending on hardware. The post claims the smaller quants can run on GPUs with as little as 4GB of VRAM by keeping part of the model in system RAM, while recommending roughly 16GB of VRAM for a more comfortable deployment. It stresses that file size is not runtime memory — KV cache, inference buffers, temporary tensors and backend overhead add on top — and that RAM/GPU offloading raises latency depending on CPU, memory bandwidth, GPU, PCIe connection and inference engine. The key figures are hedged as "reportedly," and the excerpt supplies no benchmark tables, methodology or links to primary evidence.

twitter · lemonDefi1 · Dec 31, 04:47

**「Background: quantization and GGUF variants」** Quantization stores model weights at lower precision to reduce the memory needed to load a model, and GGUF — the format used by llama.cpp — labels these variants with names such as IQ2\_S and IQ3\_XXS. Third-party Qwen4-35B-A3B GGUF repositories already publish IQ2\_XXS and IQ1\_S files, and one reports that calibration against plain llama-quantize lowers KL divergence by 4% at Q6\_K\_XL up to 25% at IQ1\_S, showing that quality loss varies by quantization type rather than being uniform.

**「What to check before trying it」** Developers should verify runtime support before downloading, since the low-VRAM offloading setup depends on an engine that handles the model. Unsloth's documentation lists GGUF files, RAM/VRAM requirements and llama.cpp instructions for Qwen4-35B-A3B, while a hardware-requirements page frames the model as one for 32GB cards and up and warns that LM Studio or older llama.cpp builds may not support Qwen 4 until updated.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B-GGUF">bottlecapai/ThinkingCap- Qwen 4 - 35 B - A 3 B - GGUF · Hugging Face</a></li>
<li><a href="https://canitrun.dev/models/qwen4-35b-a3b/">Qwen 4 35 B - A 3 B VRAM Requirements</a></li>
<li><a href="https://unsloth.ai/docs/models/qwen4">Qwen 4 35 B - A 3 B : How to Run Locally | Unsloth Documentation</a></li>

</ul>
</details>

**Tags**: `#model-quantization`, `#llm-inference`, `#consumer-gpus`, `#open-source-ai`, `#gguf`

---

<a id="item-tech-news-6"></a>
### [Ant Group's Agent-Venus computer-use agents land in 125B and 35B open weights](https://x.com/Dejavufs/status/2138497518535143691) ⭐️ 5.0/10

A post summarizing Ant Group's Venus team release describes two open-weight computer-use agent models published on December 23: Agent-Venus-125BA6B \(125B total parameters, 6B active\) and Agent-Venus-35BA3B \(35B total, 3B active\), both of which can call tools and work with files, browsers, and desktop applications. The two carry different licenses — Apache 2.0 for the 35B model and the Qwen Community License for the 125B model — a distinction the author flags explicitly for anyone planning commercial use. The author's own caveats are that the 35B weights alone occupy roughly 113.7GB, that the official vLLM example is not end-to-end GPU-verified, and that all benchmark figures are vendor claims he has not reproduced himself.

twitter · Dejavufs · Dec 31, 04:48

**「Background」** Computer-use agents are models that operate a machine the way a person would — clicking, typing, running commands — rather than only returning text, which is why scope limits and tool access are the central safety concerns. Agent-Venus is published by Ant Group's Venus team as a family of multimodal agents that use tools, work in terminals, search the web, and operate desktop apps \(tool-2-3\). Both variants are mixture-of-experts models, so the quoted active-parameter counts \(6B and 3B\) describe per-token compute while the full 125B/35B weights still have to be stored; the Hugging Face card for the 35B model includes a vLLM serving example using BF16 weights and a 256K context window \(tool-2-1\).

**「What it means in practice」** For teams considering self-hosting, the binding constraints are memory and licensing rather than capability: at roughly 113.7GB for the 35B weights, even the smaller model needs quantization or a rented multi-GPU instance, and only the 35B variant is Apache 2.0. Anyone trying to reproduce the reported scores should also account for the fact that computer-use results depend heavily on the evaluation harness — OSWorld now ships an "OSWorld-Verified" variant that fixed community-reported examples and updated its benchmark results — so vendor-reported numbers should be checked against a verified setup before being treated as comparable.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/inclusionAI/Agent-Venus-35BA3B">inclusionAI/ Agent - Venus -35BA 3 B · Hugging Face</a></li>
<li><a href="https://www.inclusion-ai.org/Agent-Venus/">Agent - Venus — Venus Team, Ant Group</a></li>
<li><a href="https://osworld-v1.xlang.ai/?ref=ai-360.online">OSWorld : Benchmarking Multimodal Agents for Open-Ended Tasks...</a></li>

</ul>
</details>

**Tags**: `#ai-agents`, `#open-source-models`, `#computer-use`, `#model-release`, `#self-hosting`

---

<a id="item-tech-news-7"></a>
### [Developer reports local MiniMax H3 video generation times on Apple Silicon and RTX 2070](https://x.com/ishinao/status/2138493185966133758) ⭐️ 5.0/10

Developer @ishinao published a 51.5-second short video built with local tools, generating each shot with MiniMax H3 running through Phosphene 5.2.35 \(Compact Fast\) rather than a hosted service. The post gives concrete timings for a single ~5.17-second clip at 448×768 and 24fps: about 9.5 minutes on an M1 Max Mac Studio \(32GB\) and about 17 minutes on an M4 MacBook \(32GB\), with the two machines generating shots in parallel so that the first 10 shots were ready in a little over an hour and the finished piece — including extra shots, fixes, audio, subtitles and editing — took roughly 2.5 hours from concept. Opening frames came from OpenAI's image API and audio from Qwen3-TTS, both local, with editing done in Palmier Pro. An attempt to use an older HP OMEN 15 laptop \(Core i7-9750H, RTX 2070 Max-Q with 8GB VRAM, 16GB RAM\) via the H3 Vulkan build did run, but a 1.625-second clip at 256×448 took 22 minutes 26 seconds, which the author attributes to heavy SSD offload under memory pressure. These are one person's measurements with no stated methodology, quality comparison, or explanation of the hardware differences.

twitter · ishinao · Dec 31, 04:31

**「Background on MiniMax H3」** MiniMax H3 is described by MiniMax and its hosting partners as an open-weights, general-purpose omni-modal model that takes text, image, video and audio in a single context and can generate video with native stereo audio at resolutions up to 2K and durations up to 15 seconds. Because the weights are open, the model can be run on personal machines — which is what makes the author's local-only workflow possible in the first place.

**「What it means for people running this locally」** The practical constraint reported here is memory rather than whether the model runs at all: the 8GB-VRAM RTX 2070 laptop completed the Vulkan build but spent most of its time offloading to SSD, while two 32GB Apple Silicon machines produced clips in parallel at roughly 9.5 and 17 minutes per shot. That lines up with how local H3 documentation is now organized — setup guides for ComfyUI focus specifically on VRAM and system RAM requirements, including GGUF, AMD and Apple Silicon configurations — so anyone planning a local pipeline should budget for memory capacity and offload behavior before expecting usable throughput.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/MiniMaxAI/MiniMax-H3">MiniMaxAI/ MiniMax - H 3 · Hugging Face</a></li>
<li><a href="https://fal.ai/minimax-h3">MiniMax H 3 - Open - Weights General -Purpose Multimodal Video Model</a></li>
<li><a href="https://kingy.ai/ai/ai-guides/minimax-h3-comfyui-local-guide/">MiniMax H 3 ComfyUI Guide: Setup, VRAM , Workflows &amp; Fixes</a></li>

</ul>
</details>

**Tags**: `#video-generation`, `#local-inference`, `#apple-silicon`, `#benchmarks`, `#ai-tooling`

---

<a id="item-tech-news-8"></a>
### [Latent Space Programming: LLM rewrites a video model's latents mid-generation](https://x.com/h_a_t_a_r_a_k_e/status/2138488417935864226) ⭐️ 5.0/10

A Japanese-language post summarizes a 3-minute-44-second explainer video on "Latent Space Programming" \(LSP\), a method attributed to Deepak Pathak and colleagues at Carnegie Mellon University in which a separate LLM reads and writes a generative model's latent states through code while generation is underway, adjusting camera motion, lighting, and object trajectories rather than pixels directly. The research team states that applying LSP to the MiniMax H3 video model raised its Physics-IQ Verified score from 39.8% to 64.9%, ahead of previous best results, with no retraining and no changes to model weights. The post also lists example applications — altering the physics of a filmed scene, turning a photo into an interactable world, audio editing, and steering protein folding — and frames LSP as a general-purpose idea usable with specialized models. It flags the limits explicitly: the numbers are currently the team's own claims, the paper is only slated for upcoming release, no third-party reproduction has been published, and inserting an LLM into the generation loop adds cost and latency.

twitter · h\_a\_t\_a\_r\_a\_k\_e · Dec 31, 04:12

**「Background」** The prerequisite idea is treating the intermediate representations a model computes during generation as "latent states" that can be programmed rather than treated as fixed internal plumbing. The project page for Latent Space Programming lists the authors as Shantanu Jaiswal, Anurag Bagchi, Martial Hebert, and Deepak Pathak, and depicts an LLM writing programs against those latent states while the generative model produces output and feedback flows back.

**「What to watch」** Anyone comparing the reported 64.9% against Physics-IQ Verified rankings should note that leaderboard aggregators collect best scores per model from every source, including labs' own numbers and claims, and that labs pick their own evaluation settings — so a self-reported figure can outrank an independent run of the same model. Until the paper and a reproduction appear, the result should be treated as a vendor-style claim, and teams considering the approach also have to weigh the added cost and latency of running an LLM inside the generation loop.

**Tags**: `#generative-models`, `#video-generation`, `#interpretability`, `#research-digest`, `#unverified-claims`

---

<a id="item-tech-news-9"></a>
### [BLACKBOX AI claims CPU-only WeightGuard-4B scans and heals model-weight backdoors](https://x.com/HBDS791095/status/2138246088486449638) ⭐️ 5.0/10

A post on X says BLACKBOX AI published BLACKBOX-WeightGuard-4B on Hugging Face under an Apache-2.0 license: a 4B model built on Qwen3-4B-Instruct-2507 that, per the post, runs on CPU alone and inspects weight matrices for hidden backdoors, removes trigger directions from poisoned LoRAs without retraining, and hardens weights against abliteration. The post relays figures from the vendor's own model card — 1.3-second detection, 0.46-second "heal", jailbreak success falling from 30.35% to 0.32% after white-box abliteration with MMLU-Pro moving from 50.0% to 50.5% and MBPP holding at 83.0%, plus 100% trojan recall \(42/42\) and 0.00% false positives \(0/39\) on an 81-model test set and 0.9621 macro AUROC across 1,224 unseen attack families in PADBench. It also claims CI integration through exit codes, GitHub Code Scanning SARIF v2.1.0 reports and OWASP CycloneDX v1.6 ML-BOM output. None of these numbers are independently verified: the post is promotional in tone, truncated mid-sentence, and provides no reproduction details, so the claims should be read as vendor-reported rather than measured.

twitter · HBDS791095 · Dec 30, 12:09

**「Background」** Inspecting model weights directly is an established response to supply-chain risk in open model distribution: practitioners have compared every tensor of a downloaded checkpoint against the official base it claims to derive from in order to spot backdoors, measuring per-tensor change \(tool-1-2\). Poisoned checkpoints are also openly hosted — Hugging Face carries models explicitly presented as trojaned Qwen variants, such as WWTCyberLab/trojan-qwen-4b \(tool-1-1\). What the announcement adds, if the claims hold, is packaging that inspection as a CPU-only scanner plus a no-retraining repair step for LoRAs.

**「Why it matters」** The claimed abliteration hardening is scoped to a single base model, while uncensored derivatives of Qwen3-4B-Instruct-2507 are already widely distributed — including an abliterated build on Ollama \(tool-3-2\) and uncensored Qwen3-4B-2507-Instruct variants on Hugging Face \(tool-3-1\) — and the Heretic tool can apply refusal removal to arbitrary models \(tool-3-3\). Teams that gate model imports on the tool's SARIF and CycloneDX ML-BOM output would therefore be covering one specific checkpoint rather than the broader ecosystem of fine-tunes and LoRAs, and should treat the reported detection and repair figures as unverified until reproduced independently.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/WWTCyberLab/trojan-qwen-4b">WWTCyberLab/trojan-qwen- 4 b · Hugging Face</a></li>
<li><a href="https://agentspulse.github.io/tutorials/llm-backdoor-detection/">LLM Backdoor Detection : Lessons From a Poisoned... | AgentsPulse</a></li>
<li><a href="https://huggingface.co/DreamFast/Qwen3-4B-2507-Instruct-Uncensored-HauhauCS-Aggressive-Safetensor-Benchmark">DreamFast/ Qwen 3 - 4 B - 2507 - Instruct -Uncensored...</a></li>
<li><a href="https://ollama.com/richardyoung/qwen3-4b-instruct-2507-abliterated">richardyoung/ qwen 3 - 4 b - instruct - 2507 -abliterated</a></li>
<li><a href="https://github.com/rebrma/heretic-jailbreak">GitHub - rebrma/heretic- jailbreak : Fully automatic censorship removal...</a></li>

</ul>
</details>

**Tags**: `#ai-security`, `#model-supply-chain`, `#open-source`, `#llm-fine-tuning`, `#devops-tooling`

---

<a id="item-tech-news-10"></a>
### [Unverified post: China Telecom's AI unit open-sources Xing4.1-Flash, a 285B Ascend-trained MoE](https://x.com/SmartNFC/status/2138496586472935539) ⭐️ 4.0/10

A post on X says China Telecom's AI unit released Xing4.1-Flash under Apache 2.0, describing a 285-billion-parameter mixture-of-experts model with 17B active parameters, trained on 8,192 Huawei Ascend 910C accelerators using the MindSpore framework, with native 1M-token context. It also reports a score of 65.6 on SWE-Bench ProMax against 45 for a DeepSeek-V4.1-Flash-1017 baseline. The supplied material is a single tweet with no repository link, model card, license file, or benchmark methodology attached, so the parameter counts, accelerator count, and benchmark comparison remain unverified claims rather than confirmed release details.

twitter · SmartNFC · Dec 31, 04:44

**「Background」** The release follows an earlier Xing 4.1-Preview from China Telecom's Xingchen AGI Lab, described as a reported 285-billion-parameter sparse MoE trained on Huawei Ascend 910C accelerators with native 1M context and Apache-2.0 licensing \(tool-2-1, tool-2-3\). The Flash model's Hugging Face listing under XingChen-AGI corroborates the core specifications in the post: 8,192 Ascend 910C chips, the MindSpore training framework, 285B total parameters with 17B activated per token, native 1M context, and a stated focus on agentic coding and long-horizon agent tasks \(tool-2-2\).

**「What teams should check before relying on the numbers」** The model card states that SWE-Bench ProMax results were produced with the mini-swe-agent 2.4.6 harness at max\_turns=300 and a 200K context window, and that all scores are internal evaluation results rather than entries on an external leaderboard \(tool-3-1\). That means the 65.6 figure is self-reported and was measured at a 200K context window rather than the native 1M context the release advertises, so teams considering the model for agentic coding work should reproduce the result on their own harness before treating it as a comparison point against other open-weight models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nexusai-tech.com/ai-insights/china-telecom-xing4-1-ascend-910c-preview">Xing 4 . 1 -Preview Trained on Ascend 910 C : Implications for Chips...</a></li>
<li><a href="https://huggingface.co/XingChen-AGI/Xing4.1-Flash">XingChen-AGI/ Xing 4 . 1 - Flash · Hugging Face</a></li>
<li><a href="https://getaibook.com/news/china-telecom-xing4-1-preview-285b-ascend-910c-open-weights/">China Telecom open - sources Xing 4 . 1 -Preview: a 285 B model...</a></li>

</ul>
</details>

**Tags**: `#open-source-ai`, `#model-release`, `#china-ai-ecosystem`, `#ai-hardware`, `#llm-benchmarks`

---

<a id="item-tech-news-11"></a>
### [Roundup: reported Oracle–Broadcom loan for OpenAI chips; Qwen ships image and audio models](https://x.com/ChaiWithAi/status/2138494782255280571) ⭐️ 4.0/10

This social-media digest aggregates several December 29–30 items, headlined by The Information's report that Oracle arranged to borrow up to $15.7 billion from Broadcom to buy OpenAI's custom "Jalapeño" inference chips, in a structure that could leave Oracle owning the hardware and leasing it back to OpenAI. The post notes that Oracle and Broadcom filings do disclose matching $15.7 billion supplier-loan terms drawable through March 29, 2029 at a fixed 5.5% with nothing drawn as of November 30, but that neither filing names the counterparty or the chips, Reuters could not verify the report, and none of the three companies has confirmed it. It also covers Alibaba's December 30 release of Qwen-Image-3.5 and Qwen-Audio-4 as hosted APIs with no open weights announced, and a Reuters report citing a source familiar with the matter that Anthropic detected and foiled break-in attempts around the time of the Google Gemini code theft, with no indication anything was stolen. Shorter entries cover Moonshot's Kimi Life Sciences plugin, Xiaomi-Robotics-2, and ByteDance SeedWorld 1.0 Preview, with the post explicitly flagging most performance and language-coverage figures as vendor-reported rather than independently reproduced.

twitter · ChaiWithAi · Dec 31, 04:37

**「Where Qwen-Image-3.5 fits」** Qwen-Image-3.5 is not a new product line: QwenCloud's model page describes it as a unified model for image generation and editing supporting text-to-image and image-to-image workflows that, compared with its predecessor, delivers faster inference and improved visual consistency. Alibaba's Qwen catalog is tracked as separate Qwen-Image and Qwen-Audio families, so the two December 30 releases extend existing model lines rather than introducing new ones.

**「Credential-based intrusions, not model flaws」** The Anthropic item only makes sense alongside Google's disclosure that an attacker used an employee credential to reach a standalone cloud testing environment hosting Gemini models and steal code. Reporting from the same period indicates this is not isolated: Mistral AI had its own security incident in November, and in September Anthropic said it found an attacker targeting multiple AI companies in an unsuccessful attempt to access prerelease models. The common thread in the reported cases is access to isolated test and staging environments through compromised or misused credentials rather than any flaw in the models themselves, which is the exposure organizations hosting weights or prerelease artifacts should be checking.

<details><summary>References</summary>
<ul>
<li><a href="https://newaimodels.org/organizations/alibaba">Alibaba Qwen AI Model Release History (80 Entries)</a></li>
<li><a href="https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1">Qwen - Image - 3 . 5 - QwenCloud</a></li>
<li><a href="https://www.breitbart.com/tech/2026/12/30/google-says-hacker-stole-gemini-ai-code-in-cloud-breach/">Google Says Hacker Stole Gemini AI Code in Cloud Breach</a></li>
<li><a href="https://appleinsider.com/articles/26/12/29/google-gemini-models-stolen-in-major-ai-code-breach">Google Gemini models stolen in major AI code breach</a></li>

</ul>
</details>

**Tags**: `#ai-industry`, `#ai-hardware`, `#model-releases`, `#ai-security`, `#news-roundup`

---

<a id="item-tech-news-12"></a>
### [Tweet pitches router ranking 83 abliterated models by multi-turn loop rate](https://x.com/zjohnny_sp/status/2138266574670921858) ⭐️ 4.0/10

A post from the account @zjohnny\_sp promotes an OpenAI-compatible router that serves 83 abliterated \(refusal-removed\) models and ranks them by a self-published score rather than by price, with "DeepSeek-RSI" at 62.4 as its top entry. The post says that model answered 75% of 36 "edgy" probes with zero hard-line refusals and, across five multi-turn tool tasks of 24 to 30 turns, completed 60% of them, ran out of turns on 40%, looped 0% and crashed 0% — against a 20% loop rate it attributes to Venice Uncensored. The described harness flags a loop when the same tool call repeats three times identically, and the post cites 7,970 abliterated models on Hugging Face in September against the 83 served, arguing that hosting and measuring the damage now matter more than the edit itself. Every quantitative figure is self-reported by the vendor being advertised, with no methodology, harness code, or independent corroboration supplied, and the post is truncated mid-sentence.

twitter · zjohnny\_sp · Dec 30, 13:30

**「Background」** Abliterated models are open models whose refusal behavior has been edited out — the post itself calls the edit "cheap to remove" — and community versions of them are commonly distributed through OpenAI-compatible routers and hosts such as Featherless, OpenRouter and NanoGPT \(tool-2-3\). Venice, named in the post as the comparison point, also sells its own uncensored models rather than only reselling others' \(tool-2-2\).

**「Why it matters for agent builders」** For teams routing agent workloads to uncensored models, the practical gap is that refusal-rate leaderboards say nothing about whether a model can sustain tool calls over many turns; the post's framing matches documented findings that chat-format safety and alignment benchmarks do not predict behavior on agentic tasks \(tool-3-2\) and that multi-turn tool-calling evaluation requires scenarios with tool inter-dependencies and temporal depth \(tool-3-1\). Because the loop-rate numbers here are vendor-reported and unverified, teams would need to run their own multi-turn harness before treating such a ranking as a selection criterion.

<details><summary>References</summary>
<ul>
<li><a href="https://cms.orcarouter.ai/posts/uncensored-llm-api-providers-compared">Uncensored LLM API providers compared: prices and gates</a></li>
<li><a href="https://brutal.ai/en/models/guides/uncensored-llm-api-providers-compared">Uncensored LLM API providers compared (2026) | Brutal AI</a></li>
<li><a href="https://www.emergentmind.com/topics/multi-turn-tool-calling-llms">Multi - Turn Tool - Calling LLMs: Advances &amp; Challenges</a></li>
<li><a href="https://www.guardml.io/posts/llm-alignment-2/">LLM Alignment Evaluation: Why Benchmarks Don&#x27;t Predict Safety</a></li>

</ul>
</details>

**Tags**: `#abliteration`, `#llm-evaluation`, `#agentic-tool-calling`, `#model-serving`, `#uncensored-models`

---

<a id="item-tech-news-13"></a>
### [4.2GB Q4\_0 checkpoint is not the full VRAM requirement for Qwen-Image-2.1 Omni v0.2](https://x.com/lemonDefi1/status/2138491691426275674) ⭐️ 4.0/10

A post about the Qwen-Image-2.1-Uncensored-Omni-Quantized v0.2 release on Hugging Face stresses that the widely quoted 4.2GB figure applies only to the quantised main model file \(Q4\_0\), not to total runtime memory: the text encoder, VAE, intermediate tensors, and resolution or workflow settings all add further VRAM use, so a 4.2GB GPU should not be assumed to run the whole pipeline. The post says the release is built for ComfyUI and ships six ready-made workflows, and that the repository holds only the merged, quantised main weights, with users able to reuse the official Qwen-Image-2.1 text encoder and VAE instead of ChatR Labs' replacements. It also flags that those official components are provided under a non-commercial research licence, and cites a developer-reported 80.6 Omni-Eval score at eight generation steps versus the official 35-step baseline — a vendor evaluation claim, not an independently measured result. The post is a fragment of a longer thread and contains no benchmarks of its own.

twitter · lemonDefi1 · Dec 31, 04:25

**「Background」** The ChatR Labs repository on Hugging Face hosts Qwen-Image-2.1-Uncensored-Omni-Quantized, with the original v0.1 release kept at the repository root and the newer Omni v0.2 files in a separate folder, including a Q4\_0 GGUF file of the main model. Quantising weights to roughly four bits shrinks the checkpoint file substantially, but a diffusion pipeline still loads a separate text encoder and VAE and allocates activation memory that scales with resolution, which is why file size and VRAM requirement diverge.

**「Licensing and setup implications」** The practical constraint for anyone assembling this pipeline is licensing rather than memory: because the official Qwen-Image-2.1 text encoder and VAE are non-commercial research components, a quantised checkpoint on Hugging Face does not make the complete stack commercially usable. That matches reporting that Qwen-Image-2.1 is the first model in the line listed on Hugging Face under a non-commercial licence, while the Qwen-Image-Edit models and Qwen-Image-2512 are listed under Apache 2.0 — so teams should verify each component's terms before commercial deployment, and size GPUs from the full pipeline rather than the checkpoint file.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized">chatrlabs/ Qwen - Image - 2 . 1 - Uncensored - Omni - Quantized · Hugging ...</a></li>
<li><a href="https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized/tree/main/omni_v0.2">huggingface.co/chatrlabs/ Qwen - Image - 2 . 1 - Uncensored - Omni ...</a></li>
<li><a href="https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized/blob/main/omni_v0.2/qwen-image-2.1-omni-v0.2-Q4_0.gguf">omni _ v 0 . 2 / qwen - image - 2 . 1 - omni - v 0 . 2 - Q 4 _ 0 .gguf...</a></li>
<li><a href="https://www.thefrontier.dev/articles/qwen-image-2-1-research-licence">Qwen - Image - 2 . 1 moves Alibaba&#x27;s image model line to... | The Frontier</a></li>

</ul>
</details>

**Tags**: `#ai-image-generation`, `#model-quantization`, `#comfyui`, `#gpu-memory`, `#open-source-release`

---
{% endraw %}
