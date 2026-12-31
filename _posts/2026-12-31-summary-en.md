---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: "en"
---

{% raw %}
> From 11 items, 4 important content pieces were selected

---

**Technology News**
1. [Qwen releases Qwen-Audio-4 series: full-duplex Live, 153-language ASR, 138-language TTS](#item-tech-news-1) ⭐️ 7.0/10
2. [Alibaba releases Qwen-Image-3.5 with 100+ round editing and per-image pricing](#item-tech-news-2) ⭐️ 6.0/10
3. [Unsloth Creative Studio: open-source local app for images, video and audio](#item-tech-news-3) ⭐️ 6.0/10
4. [Qwen4-35B-A3B speedup thread: dated community benchmarks on consumer GPUs](#item-tech-news-4) ⭐️ 4.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Qwen releases Qwen-Audio-4 series: full-duplex Live, 153-language ASR, 138-language TTS](https://x.com/Alibaba_Qwen/status/2138470285439598687) ⭐️ 7.0/10

Alibaba's Qwen team announced the Qwen-Audio-4 series, three specialized models covering real-time speech, recognition, and synthesis, and said they are available now. Qwen-Audio-4-Live is described as a native full-duplex model for real-time voice interaction and agent collaboration that listens and speaks at the same time while running conversation and task execution in parallel. Qwen-Audio-4-ASR targets multimodal context-enhanced recognition in 153 languages with real-time speaker diarization, visual context, and controllable text refinement, and Qwen-Audio-4-TTS offers controllable speech generation in 138 languages with independent control of voice identity and speaking style. The announcement is a first-party launch post: it lists feature highlights and links to the three models but provides no benchmarks, model sizes, architecture details, latency figures, pricing, or licensing terms, so those claims cannot be verified from the post itself.

twitter · Alibaba\_Qwen · Dec 31, 03:00

**「Background」** Qwen-Audio is the audio-capable branch of Alibaba Cloud's Qwen \(Tongyi Qianwen\) model series, accepting human speech, natural sound, music, and text as input and returning text \(tool-2-1\). The line has previously included Qwen-Audio-3.1-TTS Plus, a text-to-speech model supporting natural-language style instructions, SSML, and emotion tags for voice broadcasting and narration \(tool-2-3\), so the Qwen-Audio-4 series is the next generation of that audio family rather than a new product line.

**「What it means for builders」** Developers building voice agents now have another vendor option in a market already served by OpenAI's Realtime API, Google's Gemini Live \(whose Live Duplex track is built for full-duplex, overlapping audio-visual peers\), Amazon Nova Sonic, and Azure Voice Live \(tool-3-1, tool-3-2, tool-3-3\). Because the launch post omits benchmarks, latency, pricing, and licensing, teams cannot yet judge whether Qwen-Audio-4-Live's full-duplex behavior or the ASR and TTS language coverage fits their requirements, and would need to evaluate the released models directly before committing to them.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/QwenLM/Qwen-Audio">GitHub - QwenLM/ Qwen - Audio : The official repo of Qwen - Audio ...</a></li>
<li><a href="https://openrouter.ai/qwen/qwen3.8-max-0902">Qwen 3.8 Max (0902) - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://www.forasoft.com/learn/ai-for-video-engineering/articles-ai/speech-to-speech-realtime-api-gemini-live-seamless">Speech-to-Speech (S2S) 2026: OpenAI Realtime vs Gemini Live</a></li>
<li><a href="https://getstream.io/blog/speech-apis/">Top 6 Real-Time Speech-to-Speech APIs for Voice Agents (2026)</a></li>
<li><a href="https://aistudio.google.com/docs/live-api">Gemini Live API overview - Gemini API | Google AI Studio</a></li>

</ul>
</details>

**Tags**: `#speech-recognition`, `#text-to-speech`, `#multimodal-ai`, `#model-release`, `#voice-agents`, `#open-source-ai`

---

<a id="item-tech-news-2"></a>
### [Alibaba releases Qwen-Image-3.5 with 100+ round editing and per-image pricing](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 6.0/10

Alibaba's Qwen team announced Qwen-Image-3.5, an image generation and editing model that supports text-to-image, image-to-image, and multi-turn editing. The release post lists four upgrades: pixel-level consistency claimed to hold through 100+ successive edit rounds, fusion of up to 10 reference images \(people, objects, scenes, styles\) with targeted edits, native four-channel RGBA output intended for posters and game engines, and native text rendering across dozens of languages. Pricing is per image: $0.008 input for both 1K and 2K, and $0.012 output at 1K or $0.024 at 2K. The post provides no benchmarks, architecture details, or evaluation methodology, so the capability claims are vendor assertions rather than independently measured results.

twitter · Alibaba\_Qwen · Dec 30, 08:05

**「Where the model comes from」** Qwen-Image-3.5 sits in Alibaba's existing Qwen-Image line; one model listing describes it as building on Qwen-Image-3.0 Pro and adding a dedicated mode for successive edits, support for up to 10 reference images, and native transparency. For context on how it compares to rivals, a third-party Image Edit Arena leaderboard page lists Qwen-Image-3.5 at \#4 of 68 models with a score of 1,481, with the ranking updated December 29, 2026.

**「What it means for builders」** Third-party comparisons published shortly after the release report that Qwen-Image-3.5 undercuts Nano Banana 3 on image editing cost — one puts it at roughly a third of the price, another at less than half the output cost — while trailing on text-to-image quality and capping output at 2K. One analysis also notes the model became generally available on QwenCloud and Alibaba Cloud Model Studio on December 30, 2026, and warns that the low per-image headline price can shift in practice once a production editing pipeline attaches multiple reference photos, so teams should model real workflow costs rather than the sticker rate.

<details><summary>References</summary>
<ul>
<li><a href="https://nanobanana.io/models/qwen-image-3-5">Qwen Image 3 . 5 AI Image Generator &amp; Editor | Nano Banana</a></li>
<li><a href="https://arena.ai/leaderboard/image/image-edit/single-image/models/qwen-image-3.5-xom5">Qwen - Image - 3 . 5 : rank, score, and price on the Image Edit Arena</a></li>
<li><a href="https://www.orcarouter.ai/blog/qwen-image-3-5-vs-nano-banana-3">Qwen-Image-3.5 vs Nano Banana 3: Cheaper Editor or Better?</a></li>
<li><a href="https://commandlyne.ai/resources/blog/qwen-image-3-5-pricing-and-benchmarks-vs-nano-banana-3/">Qwen-Image-3.5 pricing and benchmarks vs Nano Banana 3</a></li>

</ul>
</details>

**Tags**: `#generative-ai`, `#image-generation`, `#model-release`, `#alibaba-qwen`, `#multimodal`

---

<a id="item-tech-news-3"></a>
### [Unsloth Creative Studio: open-source local app for images, video and audio](https://x.com/UnslothAI/status/2138283930663149622) ⭐️ 6.0/10

Unsloth has released Unsloth Creative Studio, a free, open-source desktop app for Mac, Windows and Linux that generates images, video with sound, speech and music stems entirely on the local machine, and exposes an OpenAI-compatible API for chat models. According to the announcement, new Windows and Linux installs no longer download PyTorch — roughly 1 to 2 GB — because chat, image, video and audio now run on GGUF out of the box, with PyTorch fetched only if the user clicks Train for LoRAs. Named models include FLUX 3 and Qwen-Image-2.1 for image generation and circling-based photo editing, MiniMax-H3 and LTX-2.5 for video with sound, and PocketTTS and Kokoro \(which runs on CPU\) plus Qwen3-TTS, which the post says clones a voice from 10 seconds of audio. The post also lists vendor-reported engine gains — Qwen4 decode over 10% faster, small safetensors 2.5 to 12x faster on an RTX 5090, Wan 2.2 5B video up to 1.4x faster on two 16 GB NVIDIA GPUs, and Krea-2-Turbo image generation in 15s instead of 32 to 55s on a 16 GB AMD RX 9060 XT — none of which is independently measured in the supplied material.

twitter · UnslothAI · Dec 30, 14:39

**「Background」** Unsloth's open-source GitHub repository already covers running and training LLMs and diffusion models, so Creative Studio extends an existing local training and inference stack rather than starting from scratch. The product page confirms the app is free and open-source and offers OpenAI-compatible endpoints for images, speech, transcription and video, so the same models can be called from other applications.

**「What it means for users」** Teams with existing ComfyUI pipelines should not assume a straight swap: a third-party comparison of Unsloth's local GGUF/MLX runtime found it is not a ComfyUI replacement, lacking sampler nodes, a ControlNet bridge and video diffusion scheduling. The training path also remains separate — Unsloth documents GGUF LoRA fine-tuning as its own workflow, which matches the announcement's note that PyTorch is only pulled down when a user chooses to train.

<details><summary>References</summary>
<ul>
<li><a href="https://unsloth.ai/creative">Unsloth Creative Studio</a></li>
<li><a href="https://github.com/unslothai/unsloth">GitHub - unslothai/ unsloth : Run and train LLMs and diffusion models...</a></li>
<li><a href="https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training">Train and Fine-tune GGUFs | Unsloth Documentation</a></li>
<li><a href="https://pyvren.com/blog/unsloth-local-ui-gguf-mlx-diffusion-vs-comfyui">Unsloth Local UI: GGUF/MLX Diffusion Runtime vs ComfyUI ...</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#generative-ai`, `#local-inference`, `#developer-tools`, `#product-launch`

---

<a id="item-tech-news-4"></a>
### [Qwen4-35B-A3B speedup thread: dated community benchmarks on consumer GPUs](https://x.com/yume_arasaki/status/2138424912595288193) ⭐️ 4.0/10

A thread by @yume\_arasaki consolidates dated, community-reported benchmarks showing Qwen4-35B-A3B running faster on consumer hardware, and it doubles as a warning about how those numbers are produced. The thread says the model landed on 3 December and lists recipes including @sudoingX's patched llama.cpp branch at 170.5 tok/s chat on an RTX 3060 versus 108.1 on stock with the same UD-IQ4\_XS weights, Strata 0.2.40 at 83.9 vs 36.7 tok/s on a 1M-token context but needing 43 GB of system RAM instead of 32 GB, and a 30 December probe measuring MTP-2 at 269.4 tok/s median on an RTX 5090 against 210.4 without it. Every figure is self-reported by whoever ran it — the author's own RTX 4090 result of 223.8 tok/s is the only one he says he checked against his own results ledger — and he explicitly cautions that each lane compares complete recipes rather than engines, since quantization, drafter, KV cache and context window all differ, and that versions move weekly \(Strata went from 0.2.40 to 0.2.46 within days\).

twitter · yume\_arasaki · Dec 31, 00:00

**「The model」** Qwen4-35B-A3B is an open-source sparse mixture-of-experts model in Alibaba's Qwen series with 35 billion total parameters, roughly 3 billion activated per step, and a 1-million-token context window, released in December 2026. That combination of few active parameters and very long context is what makes it a target for local-inference tuning on consumer GPUs and unified-memory machines.

**「What users should check before copying a recipe」** The gains are configuration-specific rather than engine-wide, and one documented llama.cpp feature shows why: multi-token prediction \(MTP\) speculative decoding lifted an MoE model from 98 to 144 tok/s in one reported test while making a dense model 42% slower, and it needs bandwidth headroom to help at all. Anyone reusing the thread's setups should therefore verify each build's memory footprint — the 1M-context option cited needs 43 GB of system RAM versus 32 GB for the patched llama.cpp branch — and re-check the numbers, since the author notes tool versions changed within days.

<details><summary>References</summary>
<ul>
<li><a href="https://help.aliyun.com/en/model-studio/qwen4-35b-a3b">qwen4-35b-a3b Model Info - Alibaba Cloud Model Studio (Model ...</a></li>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen4-35b-a3b">qwen4-35b-a3b model capabilities and pricing - Alibaba Cloud</a></li>
<li><a href="https://njannasch.dev/blog/mtp-speculative-decoding-qwen-3-6-5060ti/">MTP Speculative Decoding Actually Works on MoE : 144 t/s on...</a></li>

</ul>
</details>

**Tags**: `#local-llm-inference`, `#llama.cpp`, `#model-optimization`, `#open-source-ai`, `#benchmarking`

---
{% endraw %}
