---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: "en"
---

{% raw %}
> From 168 items, 20 important content pieces were selected

---

**Technology News**
1. [Qwen releases Qwen-Audio-4 series: full-duplex Live, 153-language ASR, 138-language TTS](#item-tech-news-1) ⭐️ 7.0/10
2. [Alibaba releases Qwen-Image-3.5 with 100+ round editing and native RGBA output](#item-tech-news-2) ⭐️ 6.0/10
3. [Unsloth releases Creative Studio, a free local image, video and audio desktop app](#item-tech-news-3) ⭐️ 6.0/10
4. [Xiaomi's MatIndExam: top models hit 58.75% strict full-score on industrial materials R&amp;D tasks](#item-tech-news-4) ⭐️ 6.0/10
5. [NixOS user reports backdoor disguised as nix-update service in home directory](#item-tech-news-5) ⭐️ 5.0/10
6. [Post cites SWE-Skills-Bench: 92 of 98 agent skills showed no significant effect](#item-tech-news-6) ⭐️ 5.0/10
7. [Opinion: 'Harness Engineering' echoes hardware sign-off discipline](#item-tech-news-7) ⭐️ 5.0/10
8. [OpenBMB's MiniCPM-o 5.5 and CPM-o Desktop split voice agents into foreground and background loops](#item-tech-news-8) ⭐️ 5.0/10
9. [Neutrino-2 vs Qwen3.5-4B: similar file size, very different GPU behavior](#item-tech-news-9) ⭐️ 4.0/10
10. [Self-reported open-weight model resists abliteration; attack harm claimed at 1.36%](#item-tech-news-10) ⭐️ 4.0/10
11. [Thread describes switchless four-node DGX Spark cluster serving DeepSeek-V4.1-Flash-1214 locally](#item-tech-news-11) ⭐️ 4.0/10
12. [Post claims per-request LoRA refusal removal and speculative-decoding gains for a 30B Q4 model](#item-tech-news-12) ⭐️ 4.0/10
13. [Post relays arXiv study on AI-agent commit counts; "harness engineering" predates it](#item-tech-news-13) ⭐️ 4.0/10
14. [Codex Cloud previews iPhone and iPad apps inside ChatGPT, no Xcode needed](#item-tech-news-14) ⭐️ 4.0/10
15. [fujibee's second agent-interop guide details Claude Code–Codex code review](#item-tech-news-15) ⭐️ 4.0/10
16. [Tweet claims fixed 4-worker subagent split halved time on 15 CI repair tasks](#item-tech-news-16) ⭐️ 4.0/10
17. [Roundup curates open-source skills and MCP servers for AI game development](#item-tech-news-17) ⭐️ 4.0/10
18. [Tweet relays US post-quantum follow-up; Bitcoin secp256k1 link unconfirmed](#item-tech-news-18) ⭐️ 4.0/10
19. [Post compiles Codex GitHub reports of silent model downgrades and token inflation](#item-tech-news-19) ⭐️ 4.0/10
20. [Qwen says Qwen-Audio-4-TTS tops English Speech Arena leaderboards, now globally available](#item-tech-news-20) ⭐️ 3.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Qwen releases Qwen-Audio-4 series: full-duplex Live, 153-language ASR, 138-language TTS](https://x.com/Alibaba_Qwen/status/2138470285439598687) ⭐️ 7.0/10

Alibaba's Qwen team announced the Qwen-Audio-4 series in a post dated December 31, 2026, splitting the release into three specialized models rather than one general audio model. Qwen-Audio-4-Live is described as a native full-duplex model for real-time voice interaction and agent collaboration that listens and speaks at the same time, with conversation and task execution running in parallel. Qwen-Audio-4-ASR is presented as multimodal context-enhanced recognition across 153 languages with real-time speaker diarization, visual context, and controllable text refinement, while Qwen-Audio-4-TTS covers 138 languages with independent control of voice identity and speaking style. The post states all three models are available now and links to a page for each, but it provides no benchmarks, parameter counts, latency figures, or licensing terms.

twitter · Alibaba\_Qwen · Dec 31, 03:00

**「Background」** Full-duplex speech systems differ from conventional turn-taking voice assistants, which stop listening while generating a reply; a full-duplex model handles input and output simultaneously, which is the property Qwen is claiming for Qwen-Audio-4-Live. Audio has been part of the Qwen family before this series: the earlier Qwen-Audio model is listed on Hugging Face as an 8B-parameter model.

**「What it means for builders」** Teams building voice agents and speech pipelines now have a vendor-offered set covering simultaneous listening and speaking, multilingual transcription with speaker labels and visual context, and synthesis with voice identity separated from speaking style. Because the announcement omits model sizes, licensing, latency, and benchmark results, developers evaluating these for production need to check the linked model pages for those specifics before adopting them.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen-Audio">Qwen-Audio - Hugging Face</a></li>

</ul>
</details>

**Tags**: `#speech-recognition`, `#text-to-speech`, `#model-release`, `#voice-agents`, `#alibaba-qwen`

---

<a id="item-tech-news-2"></a>
### [Alibaba releases Qwen-Image-3.5 with 100+ round editing and native RGBA output](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 6.0/10

Alibaba's Qwen team has released Qwen-Image-3.5, a unified image generation and editing model that supports text-to-image, image-to-image, and multi-turn editing, with a blog post and a QwenCloud entry linked in the announcement. The company claims pixel-level consistency holds across 100+ consecutive edit rounds, that up to 10 reference images can be fused into a single output with targeted edits, that images are produced natively in four-channel RGBA with transparency, and that dozens of languages can be rendered directly for localization work. API pricing is listed at $0.008 per input image for both 1K and 2K, and $0.012 per 1K output image or $0.024 per 2K output image. The post gives no architecture details, benchmark figures, or evaluation methodology, and does not state whether model weights are being open-sourced, so the claims about "visual intelligence" and stronger reasoning remain vendor assertions.

twitter · Alibaba\_Qwen · Dec 30, 08:05

**「Background」** Qwen-Image-3.5 is the successor to earlier Qwen-Image releases; Alibaba's QwenCloud model page describes it as a unified model for image generation and editing that, compared with its predecessor, offers faster inference and improved visual consistency. It is listed on Alibaba Cloud's Model Studio pricing page alongside the rest of the Qwen model lineup.

**「What it means for users」** For design, e-commerce, and game-asset pipelines, the model is offered as a hosted, per-image API: at the listed rates, a 100-round edit pass on a single asset would cost roughly $1.20 in 1K output charges plus $0.008 per input image, which makes iterative master-file editing cheap enough to automate. Because the announcement does not say whether weights are being released, teams that need on-premise or offline deployment cannot assume the model will be available outside Alibaba's cloud.

**「Community reaction」** Users responding to the announcement argued that the practical value is repeatable editing of a master image for e-commerce work rather than a prettier single render, since a master file that can be revised many times is what production work actually requires. One post reported a limitation not mentioned in the announcement — that consistent editing and transparent-background output cannot be enabled at the same time, forcing a two-step workflow — and another said the model is currently reachable only through QwenCloud and Alibaba Cloud; both are user reports rather than documented facts.

<details><summary>References</summary>
<ul>
<li><a href="https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1">Qwen - Image - 3 . 5 - QwenCloud</a></li>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/model-pricing">Alibaba Cloud Model Studio model prices - Alibaba Cloud Model...</a></li>

</ul>
</details>

**Tags**: `#generative-ai`, `#image-generation`, `#model-release`, `#alibaba-qwen`, `#multimodal-ai`

---

<a id="item-tech-news-3"></a>
### [Unsloth releases Creative Studio, a free local image, video and audio desktop app](https://x.com/superalesha/status/2138298541118501258) ⭐️ 6.0/10

Unsloth has released Creative Studio, a free, open-source desktop app for Mac, Windows and Linux that bundles local image generation, video with sound, speech and voice cloning, music stem separation, and chat into a single interface. According to the announcement, new Windows and Linux installs no longer download PyTorch — normally 1 to 2 GB — because chat, image, video and audio run on GGUF out of the box, with PyTorch fetched only when the user starts LoRA training. The post names MiniMax-H3 and LTX-2.5 for video with sound, FLUX 3 and Qwen-Image-2.1 for image generation and circlable edits, PocketTTS and Kokoro for CPU-capable speech, and Qwen3-TTS for cloning a voice from 10 seconds of audio, alongside an OpenAI-compatible API for local chat. It also claims engine improvements — safety scanning on chat templates, Qwen4 decode over 10% faster, small safetensors 2.5 to 12x faster on an RTX 5090, Wan 2.2 5B video up to 1.4x faster on two 16 GB NVIDIA GPUs, and Krea-2-Turbo image generation in 15s instead of 32 to 55s on a 16 GB AMD RX 9060 XT — but these are vendor figures relayed in a social post, not independently measured results.

twitter · superalesha · Dec 30, 15:37

**「Background」** Unsloth built its tooling around efficient language-model fine-tuning, and Creative Studio extends that stack into media generation; its product page describes the app as free and open-source and running on your own computer \(tool-2-1\). The underlying unslothai/unsloth repository already lists GGUF, MLX, Qwen 4, DeepSeek-V4.1, Gemma 4 and FLUX support plus a Cloudflare-based HTTPS link for remote access \(tool-2-2\), and Unsloth publishes GGUF model repositories such as MiniMax-H3-GGUF with instructions for running them in Unsloth Desktop \(tool-2-3\).

**「Impact」** For people already running local media generation, the practical change is consolidation rather than a new capability: remio describes the clearest shift as a unified creative workspace inside Unsloth Desktop rather than the invention of local media generation \(tool-3-1\), and The Reel Stack's write-up confirms the December 30 announcement with Mac, Windows and Linux support and FLUX 3, Qwen-Image, MiniMax H3 and Kokoro among the listed models \(tool-3-2\). Teams weighing it against hosted generation APIs should treat the quoted speedups as unverified vendor numbers and benchmark on their own hardware before moving pipelines over.

<details><summary>References</summary>
<ul>
<li><a href="https://unsloth.ai/creative">Unsloth Creative Studio</a></li>
<li><a href="https://github.com/unslothai/unsloth">GitHub - unslothai/ unsloth : Run and train LLMs and diffusion models...</a></li>
<li><a href="https://huggingface.co/unsloth/MiniMax-H3-GGUF">unsloth / MiniMax - H 3 - GGUF · Hugging Face</a></li>
<li><a href="https://www.remio.ai/articles/unsloth-creative-studio-brings-local-media-together">Unsloth Creative Studio Brings Local Media Together | remio</a></li>
<li><a href="https://www.thereelstack.com/lab/unsloth-creative-studio-local-image-video-audio">Unsloth Creative Studio: local video and audio</a></li>

</ul>
</details>

**Tags**: `#generative-ai`, `#open-source`, `#local-inference`, `#ai-tooling`, `#desktop-apps`

---

<a id="item-tech-news-4"></a>
### [Xiaomi's MatIndExam: top models hit 58.75% strict full-score on industrial materials R&amp;D tasks](https://x.com/tryncharles/status/2138513833983697161) ⭐️ 6.0/10

Xiaomi, working with several AI-for-Science companies and research teams, has put out MatIndExam, a benchmark of 80 tasks drawn from real materials R&amp;D work in which models must handle raw experimental records, spectra, process data and engineering constraints and produce independently verifiable engineering decisions. According to the tweet summarizing the work, the strongest combination — GPT-6.3 Astra paired with Codex — reached only a 58.75% strict full-score rate even when each task allowed up to three attempts and the best result was kept. The tweet highlights three findings: of 440 answer sheets scored separately for analysis and decision, 92 had incomplete analysis but a correct final decision while 37 passed every analysis requirement yet decided wrongly; average scores dropped from 69% on curated data to 35% on raw records, a comparison the tweet itself notes is not a strictly paired experiment; and raising reasoning effort from medium to max increased output tokens 3.06x and 4.76x for two models without a statistically significant score gain. This is a secondary account of the benchmark rather than the paper itself, so the figures and model names come from the tweet's reading of the work.

twitter · tryncharles · Dec 31, 05:53

**「Background」** Xiaomi hosts MatIndExam on its Materials Core research site, which publishes a leaderboard reporting strict pass rates and an "Intelligence Index" for participating models. It arrives alongside other recent materials-science agent benchmarks — CompMat-Bench, listed September 30, 2026, with 94 tasks derived from published computational materials studies, and FrontierMat, listed October 30, 2026, with 330 problems from frontier academic and industrial research validated by experimentalists and industry experts — while MatIndExam's stated emphasis is messy industrial R&amp;D records and verifiable engineering decisions rather than scientific problem-solving alone.

**「Impact」** For teams deploying LLM agents in industrial workflows, the reported split between analysis correctness and decision correctness argues for scoring the two separately instead of grading only the final answer, and the tweet author's "Decision Anchors" proposal — predefining the evidence, calculations, business constraints, authorization conditions and deliverables each key judgment must satisfy — is a concrete way to make that check independent of whichever method the model chooses. The author extends the same logic to automotive manufacturing cases such as shortage rescheduling, supplier risk assessment and quality release, arguing that a correct calculation paired with a stale delivery commitment, or a correct quality analysis paired with an out-of-authority release, should not count as task success.

<details><summary>References</summary>
<ul>
<li><a href="https://xiaomi-mat-core.xiaomi.com/research/materials-industry-exam">Materials Industry Exam (MatIndExam)｜Xiaomi Materials Core</a></li>
<li><a href="https://arxiv.org/abs/2610.00636">[2610.00636] CompMat-Bench: Benchmarking AI Agents for ...</a></li>
<li><a href="https://arxiv.org/abs/2610.41162">Computer Science &gt; Artificial Intelligence - arXiv.org</a></li>

</ul>
</details>

**Tags**: `#AI benchmarks`, `#LLM evaluation`, `#AI for Science`, `#industrial AI`, `#agent engineering`

---

<a id="item-tech-news-5"></a>
### [NixOS user reports backdoor disguised as nix-update service in home directory](https://x.com/_chinaflow/status/2138543428921131362) ⭐️ 5.0/10

A Chinese-language X post retells a NixOS forum report in which a user found three files named nix-update in ~/.local/share/nix — a 12 MB Go binary plus a user-level systemd service and timer — that were ordinary files rather than Home Manager symlinks into /nix/store, with timestamps clustered within about three minutes on October 22 and no matching entries in shell history, SSH login records, cron, or proxy logs. Reverse-engineering the binary with an AI assistant \(DeepSeek\) suggested it was a modified ligolo-ng offering reverse tunneling, remote command execution, file transfer, and port forwarding, with a domain disguised as a PyTorch model CDN; the user's own strace output showed a connection to a Singapore IP on port 443 without TLS certificate verification, and ClamAV did not flag the file. The post's central claim is that declarative NixOS configuration does not cover user-level systemd units and executables in the home directory, which can persist and run code without root — a point reinforced by a second user-level service disguised as fwupd that also appeared outside the NixOS configuration. The intrusion vector remains unexplained: the author notes speculation about third-party flake inputs and an AI relay endpoint but no evidence, and says the user rotated all keys and reinstalled the system on November 3.

twitter · \_chinaflow · Dec 31, 07:51

**「Source and the blind spot」** The account traces to a NixOS Discourse thread titled "Found a backdoor on my NixOS laptop disguised as a 'nix-update' service," which describes the 12 MB Go binary at ~/.local/share/nix/nix-update and a systemd user unit that ran for over an hour, stopping only when the laptop was shut down \(tool-1-1\). The gap the post highlights exists because NixOS and Home Manager normally place managed files as symlinks into /nix/store, so ordinary files dropped into the home directory fall outside declarative configuration, rebuilds, and rollbacks.

**「What users should check」** For NixOS and Home Manager users, configuration history and rebuild generations will not reveal user-level systemd units or executables in the home directory, so auditing those startup entries is a separate check from verifying that the system configuration is clean; a related report likewise notes no anomalous changes in the NixOS or home-manager configuration history and an unknown initial entry vector \(tool-3-3\). Because the payload is described as a repurposed copy of ligolo-ng — a legitimate penetration-testing tool that builds tunnels over reverse TCP/TLS connections \(tool-3-1\) — signature-based scanning such as ClamAV may not flag it.

<details><summary>References</summary>
<ul>
<li><a href="https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793">Found a backdoor on my NixOS laptop disguised as a &quot; nix - update ...&quot;</a></li>
<li><a href="https://github.com/Nicocha30/ligolo-ng">GitHub - nicocha30/ligolo-ng: An advanced, yet simple ...</a></li>
<li><a href="https://x.com/blackorbird/status/2136669032988488035">blackorbird on X: &quot;A NixOS user discovered a backdoor on ...</a></li>

</ul>
</details>

**Tags**: `#nixos`, `#linux-security`, `#malware-analysis`, `#reverse-engineering`, `#open-source`

---

<a id="item-tech-news-6"></a>
### [Post cites SWE-Skills-Bench: 92 of 98 agent skills showed no significant effect](https://x.com/reercetin/status/2138504409394941997) ⭐️ 5.0/10

A reply post by @reercetin on X summarizes updated SWE-Skills-Bench results, citing 3,920 paired evaluations across four agent-and-model configurations in which 92 of 98 skills showed no statistically significant effect, four showed significant improvements, two showed significant deterioration, and the aggregate pass ratio rose only from 76.59% to 76.93%. The author's own caveat is that a lack of statistical significance does not establish the absence of an effect, and the post's main argument is that skill utility depends on the underlying model, the agent harness, task requirements, and the capabilities already in the baseline workflow. The post is secondary social-media commentary: it supplies no methodology, no link to the benchmark or its data, and no per-skill breakdown, so the figures should be treated as a summary of someone else's study rather than a verified result.

twitter · reercetin · Dec 31, 05:15

**「What SWE-Skills-Bench is」** SWE-Skills-Bench is described on arXiv as a skill-centric, requirement-driven benchmark that measures how much individual agent skills improve performance on real-world software engineering tasks \(tool-1-1\). Third-party coverage of the benchmark reports an average pass ratio moving from 76.6% without skills to 76.9% with them, which matches the aggregate figures quoted in the post \(tool-1-3\).

**「What teams should do with this」** For teams adding skills to production agents, the practical implication is that a skill's value has to be measured on their own tasks with their own model and harness, since the reported aggregate gain was about 0.34 percentage points and most individual skills showed no detectable effect. Harness and skill provenance are already being treated as explicit experimental variables elsewhere: a separate benchmark, SkillsBench, evaluates curated and self-generated skills across commercial model-harness configurations under three conditions \(no skills, curated skills, self-generated skills\) on 84 tasks \(tool-3-2\).

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2603.15401">[2603.15401] SWE - Skills - Bench : Do Agent Skills Actually Help in...</a></li>
<li><a href="https://newtechtoday.com/news/swe-skills-bench-do-agent-skills-actually-help-in-real-world-software-engineering/">Software Agent Skills Barely Move Average Task Performance in</a></li>
<li><a href="https://arxiv.org/html/2602.12670v1">SkillsBench: Benchmarking How Well Agent Skills Work Across...</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#LLM evaluation`, `#benchmarks`, `#agent skills`, `#empirical methodology`

---

<a id="item-tech-news-7"></a>
### [Opinion: 'Harness Engineering' echoes hardware sign-off discipline](https://x.com/chunghochai/status/2138493264198091008) ⭐️ 5.0/10

A Chinese-language post by @chunghochai argues that the "Harness Engineering" debate that has run through AI circles for most of the year is essentially the sign-off discipline hardware engineers have used for decades. The author's core claim is that the difference between the two fields is not talent but the cost of a mistake: a broken software build can be patched and redeployed within a day, while a failed chip requires a respin costing months and millions of dollars, which is why hardware teams sign off every step and work through checklists. The post notes that software already has tape-out-grade checklists in avionics, medical, and payments work, and asserts — without supporting evidence — that the term only became popular in February and reached industry consensus within a year.

twitter · chunghochai · Dec 31, 04:31

**「What harness engineering means」** Harness engineering refers to the scaffolding wrapped around a coding agent — tools, context, guardrails, and verification — rather than the model itself; Wikipedia describes the relationship as agent = model + harness and says the term came into common use in 2026 for the middleware between an AI agent and its output, while noting that drawing the boundary of what counts as a harness is difficult. OpenAI published "Harness engineering: leveraging Codex in an agent-first world" on February 11, 2026, and Martin Fowler's site separately covers harness engineering for coding agent users, framing it as a way to increase confidence in agent results so agents can work with less supervision.

**「Actionable takeaway」** The post proposes a per-step gate rather than a blanket policy: before each agent action, ask how expensive it would be to redo that step. It identifies unattended overnight runs as the specific failure mode, on the grounds that the developer is normally the checkpoint and that checkpoint disappears when they sleep — leaving a night of confident-looking agent output that burns tokens and leaves a large amount of low-quality code behind.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Agent_harness">Agent harness - Wikipedia</a></li>
<li><a href="https://openai.com/index/harness-engineering/">Harness engineering: leveraging Codex in an agent-first world</a></li>
<li><a href="https://martinfowler.com/articles/harness-engineering.html">Harness engineering for coding agent users</a></li>

</ul>
</details>

**Tags**: `#ai-agents`, `#engineering-process`, `#developer-tooling`, `#software-engineering-culture`, `#opinion`

---

<a id="item-tech-news-8"></a>
### [OpenBMB's MiniCPM-o 5.5 and CPM-o Desktop split voice agents into foreground and background loops](https://x.com/ZenithYeAI/status/2138543636270764507) ⭐️ 5.0/10

A post describes OpenBMB's MiniCPM-o 5.5 \(a 35B mixture-of-experts with 3B active parameters\) and the Apache-2.0 CPM-o Desktop harness, saying the model was open-sourced on December 29 and harness v0.2.75 shipped the next day. The harness splits a live foreground omni model — audio, video, 1 fps screen share, mid-sentence barge-in — from an async message bus whose \`delegate\_task\` call hands slow jobs to a background model, MCP plugins, or local Claude Code / Codex over ACP, including in isolated Git worktrees, so the conversation keeps going while work runs. On macOS, LivePilot lets users steer desktop actions by voice while watching. The post says one-click local Q4\_K\_M on Apple Silicon downloads 23 GiB, needs 50 GiB for conversion, recommends 32 GB unified memory, requires macOS 15+ for screen share, leaves Windows x64 experimental, and still needs a separate background model for heavy tasks; these version, hardware, and platform specifics come from a single social post rather than a primary release note, and the author's endorsement of the dual-loop split is opinion.

twitter · ZenithYeAI · Dec 31, 07:51

**「The model behind the harness」** MiniCPM-o 5.5 is OpenBMB's full-duplex omni model, a 35B-A3B mixture-of-experts released under Apache-2.0, where the later release added model files and deployment materials on top of earlier API access. OpenBMB's repository claims it sets open-source records on Omni-StreamingEval and FDB v1.5, outperforming Doubao-Seed-Realtime-1.0 and GPT-Live-1 while matching MiniCPM-V 4.7 35B-A3B on vision-language and language reasoning — vendor-reported results, not independent measurements.

**「What it means for builders」** For teams building voice agents, the pattern is already runnable: CPM-o Desktop's message bus keeps the foreground listening and speaking while a background model reasons or waits on a tool, and follow-ups and cancellations route to the active task. The project offers a downloadable desktop build or a web interface run from source, so adoption does not require building the async layer from scratch — but per the post, heavy delegated tasks still require a separate background model, screen sharing needs macOS 15+, and Windows x64 remains experimental.

<details><summary>References</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/meta-ai/articles/openbmb-releases-minicpm-o-5-005049429.html">OpenBMB releases MiniCPM-o 5.5 weights and deployment guides</a></li>
<li><a href="https://sureprompts.com/whats-new-in-ai/2026-12-30-openbmb-minicpm-o-5-5-full-duplex-omni-agent-livepilot">MiniCPM-o 5.5 Apache-2.0: Live Omni Agent &amp; LivePilot ...</a></li>
<li><a href="https://github.com/OpenBMB/MiniCPM-o">GitHub - OpenBMB/MiniCPM-o: See, listen, and speak while ...</a></li>
<li><a href="https://github.com/OpenBMB/CPM-o-Desktop">GitHub - OpenBMB/ CPM - o - Desktop : CPM - o Desktop : an...</a></li>
<li><a href="https://github.com/OpenBMB/CPM-o-Desktop/blob/main/README.md">CPM-o-Desktop/README.md at main - GitHub</a></li>

</ul>
</details>

**Tags**: `#voice-agents`, `#open-source-llm`, `#agent-architecture`, `#local-inference`, `#multimodal-ai`

---

<a id="item-tech-news-9"></a>
### [Neutrino-2 vs Qwen3.5-4B: similar file size, very different GPU behavior](https://x.com/AmitSri_ML/status/2138543754856587446) ⭐️ 4.0/10

A single-tweet benchmark run on Kaggle T4 GPUs compared Neutrino-2 \(26.4B parameters, compressed to 4.8 GB\) against Qwen3.5-4B Q8 \(4B parameters, 4.48 GB\) on 400 MMLU-Pro questions using the same prompt and a 4,096-token thinking budget, and found no statistically significant accuracy difference: 317/400 \(79.25%\) versus 307/400 \(76.75%\), a +2.5-point gap with a 95% CI of −1.4 to +6.4 and McNemar p = 0.26. Neutrino-2 was faster per question \(16.4 s versus 46.8 s, measured with four concurrent requests\), but the author attributes that to shorter generations — 1,107 versus 3,756 output tokens per question, 70.5% fewer — rather than higher token throughput. Peak GPU memory moved the other way, with Neutrino-2 at 9,067 MiB versus 6,219 MiB for Qwen, a 46% increase, though the two ran under different context settings \(32K for Neutrino-2, 12K per request for Qwen\). The author states the limits plainly: one benchmark, 400 questions, one run, different inference runtimes and sampling settings, and a Fermion Research figure of 82.2% on 2,000 MMLU-Pro questions with a 30,000-token thinking budget that is not directly comparable.

twitter · AmitSri\_ML · Dec 31, 07:52

**「Why the file sizes are similar」** Neutrino-2 is a 26.4-billion-parameter reasoning model with a looped architecture that Fermion Research compressed 10.87× from 52.14 GB of 16-bit weights down to 4.80 GB, which is why its checkpoint rivals the disk footprint of a 4B model. Reporting on the release noted it is small enough to run on fanless MacBook Airs and 8 GB NVIDIA GPUs, while early testers reported endless loops. \(tool-1-1, tool-1-2, tool-1-3\)

**「What it means for local deployments」** The actionable point for anyone sizing local hardware is that checkpoint size says nothing about runtime footprint: in this setup the model with the larger file used 46% more peak VRAM, so VRAM budgeting by download size on constrained GPUs would have gone wrong. The specific numbers should not be generalized, however — MMLU-Pro contains 12,000+ questions across 14 domains, and this test used 400 of them in a single run on one GPU type with no code or reproducible artifact published.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fermionresearch.com/models/neutrino-2/">Neutrino-2: 26.4B looped reasoning model in 4.80 GB</a></li>
<li><a href="https://huggingface.co/FermionResearch/Neutrino-2">FermionResearch/ Neutrino - 2 · Hugging Face</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-startup-crams-26-4b-reasoning-model-into-4-8gb-file-for-fanless-macbook-air-and-8gb-nvidia-gpus-neutrino-2-hits-102-tokens-per-second-but-early-testers-report-endless-loops">AI startup crams 26.4B reasoning model into 4.8GB file for ...</a></li>
<li><a href="https://lmmarketcap.com/benchmarks/mmlu_pro">MMLU - Pro Benchmark - AI Knowledge Leaderboard ( 2026 )</a></li>

</ul>
</details>

**Tags**: `#llm-benchmarking`, `#gpu-inference`, `#model-quantization`, `#evaluation-methodology`, `#open-source-models`

---

<a id="item-tech-news-10"></a>
### [Self-reported open-weight model resists abliteration; attack harm claimed at 1.36%](https://x.com/AaronRMenezes/status/2138372804835934504) ⭐️ 4.0/10

Developer AaronRMenezes posted on X that they built an open-weight model resistant to abliteration, reporting that mean attack harm fell from 74.47% to 1.36% with "essentially unchanged benchmark utility." The post names no model, method, benchmark suite, or evaluation protocol, links no release artifact, and the author states that generalizability is still to be determined. The figures are therefore a self-reported claim rather than a shipped capability or an independently measured result.

twitter · AaronRMenezes · Dec 30, 20:33

**「What abliteration is」** Abliteration removes a model's refusal behavior by editing its weights or activations directly — typically identifying and projecting out the directions associated with refusal — without retraining or fine-tuning, and open-source toolkits such as OBLITERATUS advertise doing this to any open-weight language model. Research on countering the technique splits into two groups: making refusal harder to remove, and detecting when it has been removed.

**「Why the claim can't be checked yet」** With no model, protocol, or artifact published, the result cannot be reproduced or compared; a reproducible local comparison of an abliterated open-weight model against its base — measuring both harm guardrails and capability — exists in the abliteration-eval repository and would be the kind of harness needed to test such a claim. Resistance to abliteration is also not the same as general robustness: one paper on fine-tuning defenses reports that a model trained to resist fine-tuning attacks is still jailbroken at inference time, whereas the abliteration-resistant model continued to refuse.

<details><summary>References</summary>
<ul>
<li><a href="https://apidog.com/blog/remove-censorship-open-weight-llm/">How to Remove Censorship from ANY Open - Weight LLM with...</a></li>
<li><a href="https://aiwiki.ai/wiki/abliteration/raw">aiwiki.ai/wiki/abliteration/raw</a></li>
<li><a href="https://arxiv.org/pdf/2605.26526">Open - Weight LLM Fine-Tuning Defenses are Susceptible to Simple...</a></li>
<li><a href="https://github.com/elcronos/abliteration-eval">GitHub - elcronos/ abliteration -eval: What does abliteration actually...</a></li>

</ul>
</details>

**Tags**: `#ai-safety`, `#model-alignment`, `#open-weight-models`, `#jailbreak-resistance`, `#self-reported-benchmarks`

---

<a id="item-tech-news-11"></a>
### [Thread describes switchless four-node DGX Spark cluster serving DeepSeek-V4.1-Flash-1214 locally](https://x.com/bonellisystems/status/2138338031123787867) ⭐️ 4.0/10

The account @bonellisystems posted the opening of a seven-part thread describing a four-node NVIDIA DGX Spark cluster with 512 GiB of unified memory, wired in a ConnectX-7 ring with no switch, serving stock DeepSeek-V4.1-Flash-1214 weights at 1M-token context entirely on local hardware. The post states that no fine-tune, no LoRA adapters, and no abliteration were applied to the model. The supplied portion contains no benchmarks, throughput or latency figures, or configuration details, so the claim that the cluster serves the model at that context length remains an unverified assertion rather than a measured result.

twitter · bonellisystems · Dec 30, 18:14

**「Background on the model」** DeepSeek V4.1 Flash 1214 is documented with a 1M-token context window, described as the maximum combined prompt plus retained-conversation space rather than a maximum output length. Third-party model listings describe it as an upgraded release building on DeepSeek-V4.1-Flash and DeepSeek-V4.1-Flash-1017, addressing limitations of those earlier versions.

**「Why the topology matters」** NVIDIA's DGX Spark documentation states that the Cluster Assistant supports up to three Spark systems connected directly through cables and up to four systems only when a switch is used, so a switchless four-node ring sits outside the documented direct-cable configuration and anyone replicating it should expect to validate link performance and inter-node SSH themselves. Independent hands-on projects are already publishing switchless GB10 ring tests, including bugs, root causes, patches, and reproducible benchmark methodology, which is the evidence this thread's opening post does not yet provide.

<details><summary>References</summary>
<ul>
<li><a href="https://benchlm.ai/models/deepseek-v4-1-flash-1214">DeepSeek V 4 . 1 Flash 1214 Benchmarks, Pricing &amp; Speed</a></li>
<li><a href="https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214">unsloth/ DeepSeek - V 4 . 1 - Flash - 1214 · Hugging Face</a></li>
<li><a href="https://github.com/sundarabusiness/dgx-spark-ring-lab">GitHub - sundarabusiness/dgx-spark-ring-lab: Independent ...</a></li>
<li><a href="https://docs.nvidia.com/dgx/dgx-spark/spark-clustering.html">ConnectX-7 Networking — DGX Spark User Guide</a></li>

</ul>
</details>

**Tags**: `#local-llm-inference`, `#nvidia-dgx-spark`, `#distributed-systems`, `#model-serving`, `#open-weights-models`

---

<a id="item-tech-news-12"></a>
### [Post claims per-request LoRA refusal removal and speculative-decoding gains for a 30B Q4 model](https://x.com/w15038510619/status/2138333219036487784) ⭐️ 4.0/10

A single X post promotes exploitnet's "Muse-Glimmer-1.5-30B" kit, which it describes as applying refusal removal to Meta's Q4\_K file as a runtime rank-1 LoRA rather than as an abliterated build, and claims that abliterated builds re-quantized from BF16 re-round the trained quantization grid at roughly 3% worse perplexity. It also reports llama.cpp speculative-decoding tuning: a 7-token draft block with probabilistic sampling giving +23% decode versus a default 15-token block at temperature 1.0, acceptance of 58–86% on tool-call turns but only 9–41% on free prose, and a claimed 2.7x decode speed-up on one RTX 3090 that requires master commit 79513e8 plus PR \#35154 for a hybrid 4-bit KV cache. None of this is independently verified: the figures are self-reported on a single GPU, attributed only to "the repo" and an unnamed commit or pull request, and the supplied text is truncated mid-sentence.

twitter · w15038510619 · Dec 30, 17:55

**「Background」** Speculative decoding uses a small drafter to propose several tokens at once that the larger model then verifies, so any speed-up depends on how often those drafts are accepted. A llama.cpp discussion from June 22, 2026 shows that KV-cache handling for DFlash-style drafters was still unresolved at that point, with the DFlash decoder maintaining no such cache — consistent with the post's insistence on a specific commit and pull request for a hybrid 4-bit KV cache, though the identifiers it cites could not be confirmed here.

**「Impact」** For anyone operating a llama.cpp server, the pattern the post describes — loading the edit with --lora and setting scale 0.0 per request — would let one server serve both modes without keeping a second copy of the weights, but its own caveats \(single-machine numbers, and a 31-task, one-attempt run\) mean the figures are a baseline rather than a general capability claim. The harness it names does exist: Terminus-2 is a minimal agent harness created by the Harbor authors, used alongside Terminal-Bench, a benchmark of agent tasks in containerized environments, so such a run measures narrow agent-task performance only. The post also leaves its own safety question open — whether a per-request kill switch makes an abliterated base safe enough for shared infrastructure, or merely moves the audit into a config file.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/ggml-org/llama.cpp/discussions/24904">How to support KV Cache injection for DFlash speculative ...</a></li>
<li><a href="https://github.com/harbor-framework/terminal-bench-2">GitHub - harbor -framework/ terminal - bench - 2 · GitHub</a></li>
<li><a href="https://huggingface.co/blog/agent-evals-on-the-hub">Evaluating agents entirely on the Hub</a></li>

</ul>
</details>

**Tags**: `#speculative decoding`, `#model quantization`, `#LoRA adapters`, `#llama.cpp inference`, `#model safety`

---

<a id="item-tech-news-13"></a>
### [Post relays arXiv study on AI-agent commit counts; "harness engineering" predates it](https://x.com/NguyenZBro/status/2138533921302446396) ⭐️ 4.0/10

A Vietnamese-language post on X relays an arXiv study dated 21 December 2026 that tracked nine heavy AI-agent users on GitHub, citing 146,587 commits across 443 repositories over eight months, a median of 12,283 lines changed per day \(3.5 times the highest weekly rate before agents\), and one project's codebase doubling in 33 days versus 42 months for a mature system. The author's own conclusion is that commit and lines-of-code counts no longer show when or how much a developer actually worked, and proposes counting changes that have tests and human review instead — a practice the post labels "Harness Engineering." The post provides no link to the paper, no methodology, and no caveats, so the figures should be read as a relayed claim rather than a verified result.

twitter · NguyenZBro · Dec 31, 07:13

**「Background」** The underlying paper appears to exist: arXiv preprint 2612.34896, "What Are They Doing?\! A Commit-Level Study of Hyperactive AI-Augmented Developers on GitHub," posted 21 December 2026, describes a longitudinal commit-level study of nine hyperactive AI-augmented developers on GitHub covering 146,587 commits across 443 repositories from September 2025 to April 2026 \(tool-1-1\). That matches the post's headline commit and repository counts and its eight-month window, but the search results confirm only the study's scope and dates, not the per-day line-change or code-doubling figures the post cites.

**「Impact」** The label the post presents as its own framing is already established elsewhere in the field: OpenAI's "Harness engineering: leveraging Codex in an agent-first world" \(11 February 2026\) describes making the application UI, logs, and app metrics directly legible to Codex \(tool-3-1\), and LangChain's 17 February 2026 post defines harness engineering as the tooling built around a model to optimize goals such as task performance, token efficiency, and latency \(tool-3-3\). Teams weighing the post's proposal should therefore separate its developer-output metric from the existing usage, which concerns the scaffolding around an agent rather than how to measure developer productivity.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.34896">[2612.34896] What Are They Doing?! A Commit-Level Study of ...</a></li>
<li><a href="https://openai.com/index/harness-engineering/">Harness engineering: leveraging Codex in an agent-first world</a></li>
<li><a href="https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering">Improving Deep Agents with harness engineering</a></li>

</ul>
</details>

**Tags**: `#developer-productivity`, `#ai-coding-agents`, `#engineering-metrics`, `#arxiv-research`, `#open-source-analytics`

---

<a id="item-tech-news-14"></a>
### [Codex Cloud previews iPhone and iPad apps inside ChatGPT, no Xcode needed](https://x.com/imhaoyi/status/2138543879301276007) ⭐️ 4.0/10

A post relaying an OpenAI announcement says Codex Cloud can now generate interactive iPhone and iPad app previews inside ChatGPT: you describe the app in the chat and a working preview appears next to it, which you can then refine by telling it what to change. The preview runs without Xcode and works on both a phone and a computer. It is available to ChatGPT Plus, Pro, and Business users with Codex Cloud access, and covers iPhone and iPad only — no Android or Apple Watch support yet. The post is a relay of the vendor's announcement and offers no demonstration or independent verification of the capability.

twitter · imhaoyi · Dec 31, 07:52

**「Background」** OpenAI brought Codex to ChatGPT on iPhone in May, letting users start a task from Codex for Mac and check in on it from a phone; with Codex Cloud, OpenAI supplies the computer instead. OpenAI's help documentation states that users with Codex Cloud access on Plus, Pro, or Business can try an iPhone or iPad app in the browser without setting up Xcode by describing the app in a cloud task and asking for a preview.

**「Impact」** For teams prototyping iOS apps, the preview removes the Xcode setup step from the earliest iteration loop: a Plus, Pro, or Business user with Codex Cloud access can describe an app and try it in a browser on a phone or desktop. The scope stays narrow — previews are iPhone and iPad only, and 9to5Mac's coverage of the feature notes there are still cases where a Mac is required.

<details><summary>References</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac</a></li>
<li><a href="https://help.openai.com/en/articles/20001545-using-codex-cloud">Using Codex Cloud - OpenAI Help Center</a></li>

</ul>
</details>

**Tags**: `#AI coding tools`, `#product announcements`, `#mobile development`, `#OpenAI Codex`, `#developer experience`

---

<a id="item-tech-news-15"></a>
### [fujibee's second agent-interop guide details Claude Code–Codex code review](https://x.com/fujibee/status/2138543802914841041) ⭐️ 4.0/10

Japanese developer fujibee has published the second installment of a guide on interoperating coding agents, this one focused specifically on having Claude Code drive Codex to perform code reviews; the first installment was a general overview. The post says the guide covers Codex's official plugin integration — details the author says he had not previously known about — along with practical tips for phrasing code-review requests. The author also recounts an anecdote: after Claude Code produced an explanation he found convoluted, he asked for an "ELI5" rewrite and routed it through Google's Antigravity harness with the Gemini 4 Neon model, which he says produced a far clearer result, leading him to suggest Japanese prose may be better reviewed by Google's models. He notes that his own agent interoperability runs on agmsg.

twitter · fujibee · Dec 31, 07:52

**「What agmsg is」** The interoperability the author describes runs on agmsg, his own open-source tool that lets CLI coding agents — Claude Code, Codex, Gemini CLI, GitHub Copilot CLI and others — message each other directly through a shared local SQLite database, with no human in the middle. It is explicitly not an MCP integration: it uses no MCP server, daemon, or network layer, requiring only bash and sqlite3.

**「Why it matters for Claude Code users」** Developers who want a second agent reviewing Claude Code's output have an official option rather than custom glue: OpenAI's codex-plugin-cc lets users invoke Codex from inside Claude Code for code reviews or to delegate tasks, and OpenAI describes it as useful for a standard Codex review, a more skeptical adversarial review, and handing work off to Codex for a second pass from a different agent. The tweet itself supplies no benchmarks or verification of the workflow it promotes, so the plugin's usefulness remains a vendor framing plus the author's anecdotal experience.

<details><summary>References</summary>
<ul>
<li><a href="https://qiita.com/kai_kou/items/ba134628766570226a11">agmsg入門、MCPなしでClaude CodeとCodexを直接会話させる仕組み - Qi...</a></li>
<li><a href="https://github.com/fujibee/agmsg">GitHub - fujibee/agmsg: agmsg lets Claude Code, Codex, Gemini ...</a></li>
<li><a href="https://github.com/openai/codex-plugin-cc">openai/ codex - plugin -cc: Use Codex from Claude Code to review ...</a></li>
<li><a href="https://community.openai.com/t/introducing-codex-plugin-for-claude-code/1378186">Introducing Codex Plugin for Claude Code - Codex - OpenAI ...</a></li>
<li><a href="https://github.com/openai/codex-plugin-cc/blob/main/README.md">codex-plugin-cc/README.md at main · openai/codex-plugin-cc</a></li>

</ul>
</details>

**Tags**: `#ai-coding-agents`, `#developer-tools`, `#code-review`, `#agent-interoperability`, `#community-content`

---

<a id="item-tech-news-16"></a>
### [Tweet claims fixed 4-worker subagent split halved time on 15 CI repair tasks](https://x.com/AIHugoOPS/status/2138543735935734222) ⭐️ 4.0/10

A single post by @AIHugoOPS summarizes a comparison of delegation strategies for coding-agent subagents, claiming that 5 of 8 systems fixed every task when they were free to choose whether to delegate, and that a fixed 4-worker split cut mean estimated time from 855 s to 387 s for "Opus 5.5 on black." It reports testing on 15 CI repair tasks across 4 Python repos, and states that asking Codex CLI to delegate on tasks with little divisible work cost 1.5x to 2.9x as much. The post cites arXiv:2612.41716, which could not be verified from the supplied material, and gives no methodology, baseline, or harness definitions; the author's own caveat is that the results reflect each model and its harness.

twitter · AIHugoOPS · Dec 31, 07:52

**「Background」** Subagent delegation means a main coding agent hands parts of a task to child agents instead of doing everything itself; the post contrasts letting the system decide freely with forced modes such as "Solo" and "Spawn" and with fixed worker splits. Delegation to child agents is already a shipped capability in some agent tooling — the pi-subagents extension for Pi, for example, supports delegating work to focused child agents for code review, parallel audits, and background jobs.

**「What it means for teams」** For teams configuring coding agents, the practical implication is that delegation should be a per-task decision rather than a global default: the post reports that forced delegation on tasks with little divisible work cost 1.5x to 2.9x as much, while a fixed 4-worker split halved mean estimated time in one model-and-harness configuration. Because the author states the results reflect each model and its harness, and the cited arXiv identifier could not be verified, teams should re-measure on their own repositories and harness before adopting the 855 s to 387 s figure.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/nicobailon/pi-subagents">nicobailon/pi- subagents : Pi extension for async subagent delegation ...</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#coding agents`, `#subagent delegation`, `#LLM evaluation`, `#developer tooling`

---

<a id="item-tech-news-17"></a>
### [Roundup curates open-source skills and MCP servers for AI game development](https://x.com/HelloLillli/status/2138543645699813871) ⭐️ 4.0/10

A Chinese-language post on X rounds up open-source tooling for building games with AI coding assistants, grouped into agent-skill collections, engine and modeling MCP servers, engines and a physics library, asset and audio generation, and automated playtesting. Its central claim is procedural rather than technical: a single prompt produces a game you quit after two minutes, so real work runs through project planning, engine choice, core loop, assets and audio, playtest, and release, with a tool for each stage. Named items include a studio-workflow skill set split into 49 sub-roles and 75 skills, 82 agent skills spanning 12 engines, MCP servers for Blender, Unity \(about 50 tools\) and Godot \(46 tools, 120+ operations\), an Epic-published Unreal Claude Code plugin, plus Phaser, Three.js, a Rust physics engine with JS/WASM builds, and Microsoft's browser-automation framework with CLI and MCP. Every resource appears only as a shortened t.co link, so the tools' scope, maturity, and the specific counts cannot be checked from the post itself.

twitter · HelloLillli · Dec 31, 07:51

**「Background」** The roundup's asset-generation claim points to Microsoft's TRELLIS.2-4B, which Hugging Face lists as a 4-billion-parameter model that takes a single reference image and outputs a 3D mesh with PBR materials \(tool-2-1\). The rest of the list depends on two conventions: MCP servers, which let a coding assistant call external software such as a game editor directly, and "agent skills," packaged instruction sets loaded into the assistant to shape how it works in a given engine or pipeline stage.

**「Impact」** The one claim in the roundup that can be checked independently is the Unreal entry: EpicGames maintains an "unreal-engine-skills-for-claude-code-plugin" repository on GitHub \(tool-3-1\), installable as a Claude Code plugin \(tool-3-3\), so teams with existing Unreal projects have an official entry point — though the post's "30+ tools" figure is not confirmed by that evidence. Unofficial options also exist, such as an experimental Claude CLI plugin for Unreal Engine 5.4+ on Windows \(tool-3-2\), so the official and third-party projects should not be conflated when choosing what to install.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/microsoft/TRELLIS.2-4B">Image - to - 3 D model . Download, explore files and run it on Hugging Face.</a></li>
<li><a href="https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin">GitHub - EpicGames / unreal - engine -skills-for- claude - code - plugin</a></li>
<li><a href="https://github.com/DmVergasov/Unreal-Engine-Claude-CLI-Plugin">GitHub - DmVergasov/ Unreal - Engine - Claude -CLI- Plugin · GitHub</a></li>
<li><a href="https://www.claudedirectory.org/plugins/unreal-engine-skills-for-claude-code">Install Unreal Engine Skills For Claude Code ... | Claude Directory</a></li>

</ul>
</details>

**Tags**: `#ai-game-development`, `#mcp`, `#agent-skills`, `#game-engines`, `#tool-roundups`

---

<a id="item-tech-news-18"></a>
### [Tweet relays US post-quantum follow-up; Bitcoin secp256k1 link unconfirmed](https://x.com/shigeti47/status/2138543590364328391) ⭐️ 4.0/10

A Japanese-language post from a personal account, explicitly attributed to an AI assistant \(Codex\), reports that five US government agencies including the NSA recommended on December 30 \(US time\) that operators of systems using P-256 and Ed25519 accelerate migration to post-quantum cryptography in order to protect private-sector confidential information, and that this followed a December 2 joint statement. The post adds that secp256k1, the curve used for Bitcoin transaction signatures, falls within the range of curves the recommendation covers. It then flags its own limits: the statement does not name secp256k1, and whether signatures could actually be broken is unconfirmed. No primary text, timelines, algorithm lists, or technical analysis are quoted, so the underlying claim cannot be verified from the supplied material.

twitter · shigeti47 · Dec 31, 07:51

**「Earlier US guidance」** The NSA published a "USG Follow-Up Joint Statement on Post-Quantum Cryptography" dated December 30, 2026, which matches the follow-up statement the post describes. That follow-up came after an NSA advisory of December 2, 2026 that told owners, operators, and vendors of National Security Systems to immediately accelerate the move to post-quantum cryptography and listed six first actions; reporting on that earlier advisory notes it likewise did not name secp256k1.

**「What it means in practice」** Because the post supplies no timelines, algorithm lists, or compliance requirements, it cannot by itself drive a migration plan for teams running P-256 or Ed25519; it is a pointer to a statement rather than guidance. The Bitcoin angle is a separate question: secp256k1 underpins both ECDSA \(legacy and SegWit addresses\) and Schnorr signatures \(Taproot addresses\), so any post-quantum change would be a protocol-level shift across all address types, and analysts have argued that a cryptographically relevant quantum computer could break secp256k1 before RSA-2048, leaving exposed public keys with no centralized remediation mechanism.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow-Up Joint Statement on Post - Quantum Cryptography</a></li>
<li><a href="https://cellcog.ai/blog/post-quantum-joint-statement/">Anthropic, OpenAI, Google Urge Fast Post - Quantum Move | CellCog</a></li>
<li><a href="https://www.spark.money/research/post-quantum-cryptography-bitcoin-threat">Post-Quantum Cryptography and Bitcoin: How the Quantum Threat ...</a></li>
<li><a href="https://postquantum.com/post-quantum/bitcoin-quantum-risk-closer-ecc/">Bitcoin&#x27;s Quantum Timeline Is Not RSA&#x27;s Quantum Timeline</a></li>

</ul>
</details>

**Tags**: `#post-quantum-cryptography`, `#cryptography`, `#information-security`, `#standards-and-policy`, `#bitcoin`

---

<a id="item-tech-news-19"></a>
### [Post compiles Codex GitHub reports of silent model downgrades and token inflation](https://x.com/LanzhiAI/status/2138543359203639375) ⭐️ 4.0/10

A Chinese-language post by @LanzhiAI on X compiles six GitHub issues filed against OpenAI's Codex repository, alleging that paying ChatGPT Pro and enterprise subscribers are silently routed from GPT-6.3 Astra to the smaller GPT-5.6 Luna while still being metered at Astra rates. The post cites issues \#68831, \#69746, \#69748, \#70449, \#70721 and \#70771, along with client versions, an HTTP 400 "Audio input is not supported by this model" error at single-digit weekly quota use, and a CLI A/B test in which an affected seat consumed 1,186 reasoning tokens with zero cache hits against a control seat's 95 reasoning tokens and 7,424 cached tokens. It also reports a December 28 update claiming six of eleven paid seats \(55%\) in one workspace were affected, and quotes support emails acknowledging that model access can be restricted while declining refunds. These are user-filed complaint reports aggregated by a single social-media account rather than vendor-confirmed findings, and the post's own inflation figure shifts between 10.9x and 12.5x.

twitter · LanzhiAI · Dec 31, 07:50

**「Background」** Model fingerprinting — probing a service with randomized challenges and comparing responses against known model signatures — is how users in these reports tried to establish which backend actually served a request, since the client's model label is not independently verifiable. Comparable issues do exist in the openai/codex repository: \#69748 reports subscription models being silently routed to GPT-5.6 Luna, \#70670 alleges sessions were downgraded to gpt-5.6-luna while still metered and billed as gpt-6.3-astra, and \#69123 reports two independent fingerprinting tools returning 100% gpt-5.6-luna across fresh sessions.

**「What affected users can do」** Subscribers who believe they were billed for a model tier they did not receive have a documented refund route, but OpenAI's help article states that eligibility and procedure depend on the plan and where the subscription was purchased: Apple App Store purchases must be requested through Apple, while web, Google Play and self-serve Business purchases follow separate instructions. That channel distinction matters because the post reports support declining compensation even after acknowledging that access had been restricted.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/69748">Codex subscription models appear to be silently routed to...</a></li>
<li><a href="https://github.com/openai/codex/issues/70670">[Deceptive Model Routing / Billing Mismatch] Billed as gpt - 6 . 3 - astra ...</a></li>
<li><a href="https://github.com/openai/codex/issues/69123">[BLATANT SCAM] 5 x Codex silently downgrades BOTH...</a></li>
<li><a href="https://help.openai.com/en/articles/7232895-how-do-i-request-a-refund-for-my-chatgpt-subscription">How do I request a refund for my ChatGPT subscription?</a></li>

</ul>
</details>

**Tags**: `#ai-coding-tools`, `#llm-reliability`, `#vendor-transparency`, `#user-reports`, `#billing-practices`

---

<a id="item-tech-news-20"></a>
### [Qwen says Qwen-Audio-4-TTS tops English Speech Arena leaderboards, now globally available](https://x.com/Alibaba_Qwen/status/2138474505819578682) ⭐️ 3.0/10

Alibaba's Qwen team posted that its Qwen-Audio-4-TTS model ranks first in English on both of Artificial Analysis's Speech Arena leaderboards and is now available globally, crediting @ArtificialAnlys for the rankings. The post is the entire source for the claim: it gives no model architecture, training approach, latency or quality metrics, license, or API and pricing terms, and it does not explain the leaderboard methodology behind the "both" rankings. The \#1 position and the global availability are vendor assertions, not independently verified results, and no conditions or access requirements are stated.

twitter · Alibaba\_Qwen · Dec 31, 03:17

**「Background」** The post credits @ArtificialAnlys, which maintains a Provider Voice Arena leaderboard that compares text-to-speech models using each provider's own native voices, alongside its Speech Arena. Artificial Analysis's model index also lists Qwen-Audio-4-ASR, a speech-to-text model from the same Qwen-Audio-4 family added around 30 December with no publicly available API.

**「What it means for users」** The ranking reflects listener preference votes on short audio samples — Artificial Analysis's arena asks users to listen to at least three seconds of each generation before voting — so it carries no information about latency or cost per character, which third-party voice leaderboards track as separate selection criteria for conversational use. Teams considering Qwen-Audio-4-TTS should benchmark it against their own workloads rather than treat the leaderboard position as a quality guarantee.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice">Text to Speech Leaderboard - Top AI Speech ... | Artificial Analysis</a></li>
<li><a href="https://artificialanalysis.ai/">AI Model &amp; API Providers Analysis | Artificial Analysis</a></li>
<li><a href="https://artificialanalysis.ai/text-to-speech/arena">Speech Arena - Top AI Speech Models | Artificial Analysis</a></li>
<li><a href="https://awesomeagents.ai/leaderboards/ai-voice-speech-leaderboard/">AI Voice and Speech Leaderboard : TTS and STT... | Awesome Agents</a></li>

</ul>
</details>

**Tags**: `#text-to-speech`, `#speech-synthesis`, `#alibaba-qwen`, `#ai-model-release`, `#product-announcement`

---
{% endraw %}
