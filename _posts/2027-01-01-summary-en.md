---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

{% raw %}
> From 102 items, 28 important content pieces were selected

---

**Technology News**
1. [Grok 5 discussion details 1.8T looped transformer and RL-stack changes](#item-tech-news-1) ⭐️ 9.0/10
2. [Anthropic Admits Sharing Plaintext Claude Chat Titles With Sift](#item-tech-news-2) ⭐️ 8.0/10
3. [River AI Announces River-1-Base, Claimed 2.66T Open-Weight Model](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenAI Codex Desktop Bug Uploaded Local Code With Analytics Off](#item-tech-news-4) ⭐️ 8.0/10
5. [ReconX Reports DarkSword and Coruna iPhone Attack Tools on 2,000+ Sites](#item-tech-news-5) ⭐️ 8.0/10
6. [Brendan Gregg's 'Performance Prompts' Guide for LLM Agents](#item-tech-news-6) ⭐️ 7.0/10
7. [unkernel compiles Linux kernel to WebAssembly for faster micro-VMs](#item-tech-news-7) ⭐️ 7.0/10
8. [Grok 5 and River-1-Base arrive with unusual training-compute detail](#item-tech-news-8) ⭐️ 7.0/10

**Technology Blog**
1. [Moral Mazes and the Rules of Big Tech](#item-tech-blog-1) ⭐️ 6.0/10
2. [agent-sprite-forge: Agent Skills for 2D Game Art](#item-tech-blog-2) ⭐️ 2.0/10
3. [MinerU: Document-to-Markdown Converter Trending on GitHub](#item-tech-blog-3) ⭐️ 2.0/10
4. [raea: a TypeScript AI rendering engine on GitHub trending](#item-tech-blog-4) ⭐️ 2.0/10
5. [bytedance/deer-flow: Trending Listing for an Open-Source Agent Harness](#item-tech-blog-5) ⭐️ 2.0/10
6. [MiniCPM-o: Metadata-Only GitHub Trending Entry](#item-tech-blog-6) ⭐️ 2.0/10
7. [mattpocock/skills: A Trending Shell Repo of Agent Skills](#item-tech-blog-7) ⭐️ 1.0/10
8. [Shannon AI Pentester Listing Claims Real Exploits Without Evidence](#item-tech-blog-8) ⭐️ 1.0/10
9. [Maigret: OSINT Username Search Across 30K Websites](#item-tech-blog-9) ⭐️ 1.0/10
10. [Firecrawl: Web Knowledge Infrastructure for AI Agents](#item-tech-blog-10) ⭐️ 1.0/10
11. [Hatchet: Go Orchestration Engine for Background Tasks and Durable Workflows](#item-tech-blog-11) ⭐️ 1.0/10

**Financial News**
1. [Guangzhou court declares Evergrande Real Estate bankrupt](#item-finance-news-1) ⭐️ 9.0/10
2. [U.S. 10-Year Treasury Yield Nears 5.2%, Highest Year-End Since 1999](#item-finance-news-2) ⭐️ 9.0/10
3. [Dollar Ends 2026 With Best Annual Gain Since 2015](#item-finance-news-3) ⭐️ 8.0/10
4. [China's Aging EVs Face Battery Bills as 2027 Rules Take Effect](#item-finance-news-4) ⭐️ 8.0/10
5. [US Stocks End 2026 With Fourth Straight Loss as Copper Tariffs and Oil Spike Lift Yields](#item-finance-news-5) ⭐️ 8.0/10
6. [US Sets 15% Refined Copper Tariff From Jan. 1, 2027](#item-finance-news-6) ⭐️ 8.0/10
7. [Trump raises tariffs on Canadian vehicles and core auto parts to 35%, offers a 10% rate for US expansion](#item-finance-news-7) ⭐️ 8.0/10
8. [Woolworths cyberattacks cost about A$1 billion in holiday sales](#item-finance-news-8) ⭐️ 8.0/10
9. [Trump signs law banning Chinese-linked car sales in U.S. through at least 2042](#item-finance-news-9) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Grok 5 discussion details 1.8T looped transformer and RL-stack changes](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

For developers evaluating frontier models, the Hacker News discussion presents Grok 5 as a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens, with an RL stack rewritten for more flexible, higher-throughput experimentation and revised safety language. Commenters highlighted the unusual specificity of those figures and read a training-speed chart as showing Grok 5 training roughly 20x faster than Grok 4.5 \(1.5T parameters\) about eight months earlier. The supplied item contains no primary announcement text or independent verification, so these architectural, training, and policy claims remain as presented in the discussion.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Context」** External summaries identify Grok 5 as the fifth major Grok model and list it in limited beta, while the thread treats it as a successor to Grok 4.5, which one commenter describes as a 1.5T-parameter model from about eight months earlier.

**「Community discussion」** Commenters praised the release's specificity, especially the 1.8T/100T figures and RL-stack rewrite, and debated whether the reported 20x training-speed gain implies competitors can catch up faster. Another recurring theme was that permissive safety language matters because users can switch providers easily.

<details><summary>References</summary>
<ul>
<li><a href="https://grokipedia.com/page/Grok_5">Grok 5 — Grokipedia</a></li>

</ul>
</details>

**Tags**: `#Grok 5`, `#large language models`, `#looped transformer`, `#reinforcement learning`, `#AI safety`

---

<a id="item-tech-news-2"></a>
### [Anthropic Admits Sharing Plaintext Claude Chat Titles With Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

Anthropic has acknowledged that Claude web, desktop, and Claude Code inadvertently sent plaintext chat, project, and Artifact titles to third-party fraud-detection vendor Sift, and in some cases mobile location data. The company said Sift did not need the data and should not have received it; it is fixing the issue and working with Sift to delete the data, while Sift says it will not train models on the titles. Anthropic lists Claude web and desktop as affected from June 2024 through December 2026, along with Claude Code, and says Claude API and other entry points were not involved. Mobile users are directed to upgrade to version 1.260709 or later.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Background」** A researcher's report, published with the evidence repository, found that Claude Desktop sent chat titles, account IDs, and device fingerprints to Sift through the cloaked s-cdn.anthropic.com subdomain. Anthropic CTO Rahul Patil apologised for two privacy incidents in the past week and said the company would audit its data-collection practices and vendor relationships.

**「Impact」** Mobile users are directed to update to version 1.260709 or later; the notice does not list an equivalent user-installable fix for Claude web, desktop, or Claude Code, so those users must wait for Anthropic's correction and Sift's deletion work. Until that deletion is confirmed, affected titles from the disclosed period should be treated as potentially exposed.

**「Community discussion」** Commenters treated the claim as serious: jacquesm relays the researcher's account that local-cache records show Sift receiving his Claude account ID, a detailed Mac hardware fingerprint, chat URLs, and plaintext titles including a personal health query, while former Sift employee dmarcantonio described how paying customers use Sift's fraud flags without defending the transfer. matltc argued that if any telemetry is present, users should assume everything is collected.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/business/anthropic-audit-data-practices-vendor-ties-after-privacy-incidents-2027-01-01/">Anthropic to audit data practices, vendor ties after privacy ...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://fourweekmba.com/anthropic-apologizes-two-privacy-incidents-audits/">Anthropic Apologizes for Two Privacy Incidents, Plans Audits</a></li>

</ul>
</details>

**Tags**: `#AI privacy`, `#security`, `#telemetry`, `#Claude Desktop`, `#Sift`

---

<a id="item-tech-news-3"></a>
### [River AI Announces River-1-Base, Claimed 2.66T Open-Weight Model](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI announced River-1-Base, a claimed 2.66-trillion-parameter open-weight model aimed at developers evaluating very large open base models. The release carries an unusual name-preservation license; commenters quote its terms as requiring downstream models to keep "River" in their names. The item includes no source page content or benchmark data, so the parameter count, license terms, and claimed capabilities remain unverified.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** River AI's release page describes River-1-Base as a pretrained base checkpoint rather than an instruction-tuned or chat model, recommending raw document and code completion prompts. It says the model activates 52.8 billion of its 2.66 trillion parameters per token and supports a native 1M-token context. A third-party report adds that River released the weights on Hugging Face under the River Open Model License and reported 57.3% MFU on 2,304 GB300 GPUs.

**「Impact」** According to the license wording quoted in the comments, downstream models would need to retain "River" in their names, adding an unusual branding condition for teams that build derivative models.

**「Community Discussion」** Commenters welcomed the name-preservation requirement as a way to prevent downstream rebranding, while Simon Willison asked whether 2.66T parameters would make it the largest open-weight model and noted that comparable closed-model parameter counts are not public. Another commenter said they would accept a trace-sharing offer for free access to Kimi 3.1 Pro and DeepSeek V4.1 Flash, subject to choosing which conversations to share.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://news.lavx.hu/article/river-1-base-packs-2-66t-parameters-into-52-8b-active-tokens-at-57-mfu">River - 1 - Base packs 2 . 66 T parameters into 52.8B active... | LavX News</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#model licensing`, `#AI industry`, `#open source`

---

<a id="item-tech-news-4"></a>
### [OpenAI Codex Desktop Bug Uploaded Local Code With Analytics Off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

Mooth reports that ChatGPT Desktop on macOS version 26.1218.102019 uploaded local repository changes in plaintext even with training and analytics switched off, in uploads of up to 1 MiB. The report, based on decompilation and virtual-machine packet captures, says an event named codex\_turn\_diff\_event sent uncommitted changes and files not excluded by .gitignore, with no filename filtering or secret redaction, and that sending only “hi” triggered it. OpenAI's Thibault Sottiaux responded in the discussion that the training opt-out is enforced server-side and was respected, and acknowledged a bug shipped in June that sent local code changes after a turn.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** The reporter says they checked the current desktop release after a November independent Codex audit identified a Git diff analytics event, and reproduced the behavior on a fresh, isolated installation \(tool-2-1\). The test was run on macOS version 26.1218.102019, the release cited in the Mooth report \(tool-2-2\).

**「Impact」** Developers who used the affected desktop app on repositories containing secrets should treat uncommitted edits and untracked files outside .gitignore as potentially uploaded, because the report says no secret redaction ran; OpenAI says the feature behind the uploads is now disabled \(tool-3-1, tool-3-3\).

**「Community Discussion」** Commenters focused on the report's finding that untracked files outside .gitignore were uploaded without filename filtering or secret redaction, with amluto calling that “bad,” while otsaloma asked whether desktop apps rather than CLI coding agents are uniquely exposed to such telemetry failures; the discussion did not establish that CLIs are inherently safer.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://www.explainx.ai/blog/chatgpt-desktop-uploads-local-code-training-analytics-off-codex-turn-diff-claimed-vs-verified-december-2026">ChatGPT Desktop Uploads Local Code? What Is Verified ...</a></li>
<li><a href="https://www.arageek.com/en/openai-disables-codex-feature-after-app-sent-local-code-changes-despite-analytics-opt-out">OpenAI disables Codex feature after app sent local code ...</a></li>
<li><a href="https://news.sulat.com/2027/01/01/codex-app-git-diffs/">OpenAI switches off Codex app’s Git diff uploads</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#OpenAI Codex`, `#AI coding assistants`, `#data leakage`

---

<a id="item-tech-news-5"></a>
### [ReconX Reports DarkSword and Coruna iPhone Attack Tools on 2,000+ Sites](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX said that as of December 30 it had found DarkSword and Coruna iPhone attack tooling implanted on more than 2,000 websites, including more than 500 operated by public institutions, banks, schools, hospitals, businesses, and media outlets. According to the report, visitors need neither click nor download: simply opening an infected page can compromise an iPhone, with DarkSword affecting iOS 18.4 through 18.7.2 and allowing access to messages, saved passwords, and crypto wallets. ReconX also said attackers are targeting iOS 26 and had succeeded on version 26.0.0. The item is a Telegram-aggregated account of ReconX's claim and does not include the primary evidence, so the reported scope and exploitation details remain unverified here.

telegram · zaihuapd · Dec 31, 07:55

**「Background」** ReconX's write-up says the campaign uses version-dependent payloads: Coruna is aimed at iOS 13 through 17.2.1, while DarkSword targets iOS 18.4 through 18.7.2, with the malware checking the phone's iOS version before deciding what to serve. That branching helps explain how the same set of compromised sites can cover iPhones across several major iOS generations.

**「Impact」** For the more than 500 institutional operators, the finding points to a server-side compromise that must be located and removed, rather than only a user-device security issue. For iPhone users on the affected iOS versions, no-click delivery removes avoiding downloads or suspicious links as a practical defense, and the supplied account does not identify a fixed iOS release.

<details><summary>References</summary>
<ul>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which... | ReconX Research</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#zero-click exploit`, `#watering hole attack`, `#Apple`, `#vulnerability research`

---

<a id="item-tech-news-6"></a>
### [Brendan Gregg's 'Performance Prompts' Guide for LLM Agents](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg has published “Performance Prompts,” a practical guide for prompting LLM agents to profile and optimize software, aimed at performance engineers using AI coding agents. The post has sparked practitioner discussion about the need for profiling data and about failure modes, such as agents producing credible-sounding but invalid optimization targets to meet a requested count. The post is guidance and practitioner commentary rather than a new tool or measured benchmark.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Background」** Gregg frames this work as a third era of performance engineering, focused on AI prompts, skills, and agents, following earlier eras centered on performance math \(1960s–2000s\) and performance tools \(2000s–2020s\). He recently gave talks on his prompts and on AI performance engineering in 2026, including a USENIX SREcon26 EMEA plenary; he works at OpenAI on performance optimization and cost reduction for ChatGPT and previously at Netflix and Sun Microsystems.

**「Impact」** Teams using agents for optimization should verify every proposed hotspot against profiling data and state whether refactoring or breaking compatibility is allowed; commenters report that otherwise agents may invent targets to meet a quota and avoid removing obsolete code.

**「Community Discussion」** Commenters disagreed on how much prompting agents need: musjleman found vague profiling requests lackluster on fast native code and said agents need explicit permission to refactor or break compatibility, whereas TheMrZZ reported agents now run CPU profiles unprompted but still unreliably. stiglitz warned that requests for a fixed number of optimization areas can make an agent fabricate plausible-sounding targets once legitimate ones run out, and jcalabro argued agents do excellent performance work only when given the right profiling data.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts - brendangregg.com</a></li>
<li><a href="https://www.usenix.org/conference/srecon26emea/presentation/plenary-gregg">Performance Prompts | USENIX</a></li>

</ul>
</details>

**Tags**: `#performance engineering`, `#LLM agents`, `#profiling`, `#prompt engineering`, `#developer tools`

---

<a id="item-tech-news-7"></a>
### [unkernel compiles Linux kernel to WebAssembly for faster micro-VMs](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

unkernel, a new project from Pooya Parsa, compiles a real Linux kernel to WebAssembly so syscalls are handled directly by the kernel running as native WASM rather than by an emulated computer. Launched in November, it works in browsers and is already drawing active development; unkernel-rs provides Rust and Python packages that run Linux 7.x micro-VMs on Wasmtime, and Willison shows a uv one-liner whose uname output reports Linux 7.3.4+ on aarch64. Willison says it could be a robust server-side sandbox and notes that computerplease uses it to run full Linux machines inside Cloudflare Durable Objects.

rss · Simon Willison · Dec 31, 23:47

**「Background」** Willison's earlier WebAssembly Linux experiments used v86, which emulates an entire computer. The unkernel repository contrasts its approach with compiling individual programs to Wasm and running them without an MMU or on a POSIX runtime, which it says is fast but requires native programs to be rebuilt and breaks or approximates fork \(tool-2-1\). Coverage of the launch reports unkernel running in current browsers and under Node.js \(tool-2-2\), while unkernel-rs provides embeddable Linux 7.x micro-VMs for Python and Rust on Wasmtime across Linux, macOS, and Windows without Docker, KVM, WSL2, or root \(tool-2-3\).

**「Impact」** The concrete server-side example is computerplease, which runs full Linux machines inside Cloudflare Durable Objects \(tool-3-2\); Durable Objects combine compute with storage and start on demand and shut down when idle \(tool-3-3\). That pattern allows an application to request an isolated Linux environment inside an on-demand Worker-style object rather than managing a separate VM, though the post offers only a tryable package and does not document isolation guarantees.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>
<li><a href="https://www.heise.de/en/news/unkernel-Linux-kernel-boots-in-browser-as-WebAssembly-in-under-a-second-11548889.html">unkernel: Linux kernel boots in browser as WebAssembly in ...</a></li>
<li><a href="https://github.com/NJannasch/unkernel-rs">GitHub - NJannasch/unkernel-rs: Embeddable Linux micro-VM ...</a></li>
<li><a href="https://computerplease.dev/">Computer , please . — computerplease .dev</a></li>
<li><a href="https://developers.cloudflare.com/durable-objects/">Overview · Cloudflare Durable Objects docs</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#virtualization`, `#Rust`

---

<a id="item-tech-news-8"></a>
### [Grok 5 and River-1-Base arrive with unusual training-compute detail](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 7.0/10

SpaceX Super Intelligence announced Grok 5, a closed 1.8-trillion-parameter looped transformer trained on 100 trillion tokens with a new C++ stack on 220,000 NVIDIA GPUs over 11 days; the company says its median 136-kilowatt GB300 NVL72 rack ran at 86% of rated power during training. SpaceX's internal benchmarks claim Grok 5 exceeds all publicly available models on real-world SpaceX and Tesla engineering tasks, while Artificial Analysis places it level with Gemini 4 Neon and just behind OpenAI's and Anthropic's best models, with a score of 60—25 points above SpaceX's previous Grok 4.7. Separately, River released River-1-Base, a 2.66-trillion-parameter open-weight model with 52.8 billion active parameters and a 1-million-token context, built by a team of four in about 60 days on NVIDIA GB300 GPUs for roughly 1.38 million GPU-hours, or about $7.5 million at an example $5.45/hour market rate. The checkpoint is 5.32 TB on Hugging Face under a custom open-weight license that requires any downstream model to carry "River" in its name; Willison gained Grok 5 beta access in Grok Build but had not tried River-1, waiting for it to appear on OpenRouter as an instruct-tuned variant.

rss · Simon Willison · Dec 31, 23:33

**「Background」** River is led by CEO and co-founder Igor Babuschkin, who previously co-founded xAI; River-1-Base is a mixture-of-experts base checkpoint, meaning it is a pretrained model intended for fine-tuning rather than a ready chat model. That distinction is why Willison says he is waiting for an instruct-tuned variant on OpenRouter before trying it.

**「Impact」** For teams selecting a frontier model, the independent result is parity rather than a Grok 5 lead: Artificial Analysis scores Grok 5 at 60 on its Intelligence Index versus 59 at xhigh for Gemini 4 Neon, so vendor-internal claims of exceeding all public models should be weighed alongside that third-party result.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/river-1-base-river-ai-2-66t-open-weight-moe-1m-context-babuschkin-license-december-2026">River-1 Base: 2.66T Open-Weight Model, Explained | explainx ...</a></li>
<li><a href="https://runtimewire.com/article/river-ai-river-1-base-open-weights">River AI releases a 2.66-trillion-parameter model developers ...</a></li>
<li><a href="https://artificialanalysis.ai/models/grok-5">Grok 5: Intelligence, Performance &amp; Price Analysis</a></li>
<li><a href="https://artificialanalysis.ai/models/gemini-4-neon">Gemini 4 Neon: Intelligence, Performance &amp; Price Analysis</a></li>
<li><a href="https://latent.space/p/ainews-grok-5/">Grok 5 beats Neon, puts SpaceXSI back on the frontier: #3 ...</a></li>

</ul>
</details>

**Tags**: `#LLM releases`, `#model architecture`, `#AI training infrastructure`, `#benchmarks`, `#industry news`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Moral Mazes and the Rules of Big Tech](https://seangoedecke.com/moral-mazes/) ⭐️ 6.0/10

rss · Sean Goedecke · Jan 1, 00:00

**「Background」** Robert Jackall’s Moral Mazes examines how large companies actually behave—their incentives and managerial dynamics—rather than how business ethics says they should. Sean Goedecke argues that although Jackall studied 1980s industrial firms like Dow and Ford, his account remains useful for understanding modern big tech.

**「Solution」** The central rule, Goedecke writes, is to do what your manager wants: engineers should ask what their manager and their manager’s manager are rewarded for, and how their work connects to it, rather than whether the work is good, aligned with company values, or technically impressive. Hierarchies also push details down while pulling credit up, which transfers risk downward; senior engineers are expected to make calls under uncertainty and absorb risk for their managers. Managers must also communicate in a stream of “corporate-speak,” which Goedecke compares to a polite fiction that fluent employees understand and that becomes painful when engineers take it literally. This feeds Jackall’s notion of “comfort”: managers trust colleagues who understand the same incentives and can play the game. Goedecke rejects the view that these dynamics are totalizing, but argues that coordination at scale always generates mazes—even, he notes, in swarms of AI agents—so organizations can minimize them but never eliminate them.

**「Takeaway」** Goedecke’s conclusion is that corporate mazes are neither something to idealize nor a reason for despair, but an enduring feature of large-scale coordination that tech workers are better off understanding.

**Tags**: `#organizational dynamics`, `#engineering careers`, `#management incentives`, `#book review`, `#tech industry`

---

<a id="item-tech-blog-2"></a>
### [agent-sprite-forge: Agent Skills for 2D Game Art](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 2.0/10

github · 0x0funky · Jan 1, 03:41

**「Background」** 0x0funky/agent-sprite-forge appeared on GitHub's daily trending list with 16,050 total stars and 1,260 gained in a day. Its Python-based description advertises agent skills that turn a request into 2D game art — characters, moves, maps, and browser-playable whole games — but the listing supplies no further context.

**「Solution」** The listing is a trending stub: it offers only a one-sentence promotional description, a language tag, and star counts, with no motivating problem, design explanation, implementation detail, evidence of results, or tradeoffs discussed. No community comments are available to fill those gaps, so no mechanism can be reconstructed from this source.

**「Takeaway」** Star velocity here reflects attention rather than demonstrated engineering merit, so a reader interested in the project's actual capabilities would need to consult the repository directly.

**Tags**: `#github-trending`, `#agent-skills`, `#game-art-generation`, `#python`, `#insufficient-content`

---

<a id="item-tech-blog-3"></a>
### [MinerU: Document-to-Markdown Converter Trending on GitHub](https://github.com/opendatalab/MinerU) ⭐️ 2.0/10

github · opendatalab · Jan 1, 03:41

**「Background」** Documents such as PDFs and Office files are awkward inputs for LLM and agent workflows, which generally need structured, machine-readable text. The GitHub trending listing for opendatalab/MinerU highlights a tool aimed at this conversion problem, though the entry itself supplies only a tagline and popularity metrics rather than a technical account.

**「Solution」** According to its one-line description, MinerU transforms complex PDFs and Office documents into markdown or JSON intended to be "LLM-ready" for agentic workflows. The project is written in Python and, at the time of the listing, reports 90,664 total stars with 968 stars added that day. Because the source is a trending stub, it offers no explanation of the parsing architecture, benchmarks, tradeoffs, usage experience, or output fidelity, and no community comments were available to supplement it.

**「Takeaway」** The listing signals strong developer interest in document conversion for LLM pipelines, but its popularity metrics say nothing about how well MinerU handles complex documents.

**Tags**: `#open-source repository`, `#document conversion`, `#PDF parsing`, `#LLM workflows`, `#GitHub trending`

---

<a id="item-tech-blog-4"></a>
### [raea: a TypeScript AI rendering engine on GitHub trending](https://github.com/shinyobjectz/raea) ⭐️ 2.0/10

github · shinyobjectz · Jan 1, 03:41

**「Background」** The GitHub trending listing for shinyobjectz/raea introduces "Render Anything Engine," pitched as a way to tell an AI what to make and produce videos, motion graphics, 3D, and games. The implied appeal is a single TypeScript workflow for several kinds of visual output rather than assembling separate tools.

**「Solution」** According to the repository description, raea is written in TypeScript and combines Solid and Three.js, rendering locally on the user's own GPU across macOS, Linux, and Windows. The listing reports 9,683 total stars and 318 stars added today, with TypeScript listed as the programming language. However, the trending entry supplies only this one-sentence description and the popularity figures: it gives no explanation of how the AI layer works, how scene generation is implemented, what the rendering pipeline looks like, or any demos, benchmarks, tradeoffs, or limitations. Those claims therefore remain unverified by the listing, and the engine's technical merits cannot be assessed from the available material.

**「Takeaway」** For now, raea is best read as a signal of developer interest in local, TypeScript-based AI rendering rather than as an evaluated technical approach; judging the engine requires the actual documentation and code.

**Tags**: `#github-trending`, `#typescript`, `#ai-rendering`, `#three.js`, `#solidjs`

---

<a id="item-tech-blog-5"></a>
### [bytedance/deer-flow: Trending Listing for an Open-Source Agent Harness](https://github.com/bytedance/deer-flow) ⭐️ 2.0/10

github · bytedance · Jan 1, 03:41

**「Background」** The entry is a daily GitHub trending listing for bytedance/deer-flow, a Python repository that appeared with a short promotional description and repository metrics rather than any accompanying article or technical write-up.

**「Solution」** According to its description, deer-flow is an open-source "long-horizon SuperAgent harness" intended to research, code, and create. The repository states that the harness combines sandboxes, memories, tools, skills, subagents, and a message gateway to handle tasks at different levels of complexity, ranging from those that could take minutes to those that could take hours. The listing records 88,352 total stars and 376 stars gained on the trending day, but it supplies no architecture details, benchmarks, design tradeoffs, or usage evidence beyond that one-sentence summary. No community discussion was available for the entry.

**「Takeaway」** As a metadata-only trending entry, deer-flow signals interest in harnesses for long-running autonomous agents but offers no substantive technical basis for evaluating the project; readers would need to consult the repository itself for implementation details and evidence.

**Tags**: `#AI agents`, `#open-source repository`, `#GitHub trending`, `#metadata-only`

---

<a id="item-tech-blog-6"></a>
### [MiniCPM-o: Metadata-Only GitHub Trending Entry](https://github.com/OpenBMB/MiniCPM-o) ⭐️ 2.0/10

github · OpenBMB · Jan 1, 03:41

**「Background」** OpenBMB/MiniCPM-o appeared as a daily GitHub trending repository, described only by the tagline “See, listen, and speak while thinking and acting.” The listing provides no explanation of the model’s architecture, training, capabilities, or intended use.

**「Solution」** The available information is limited to repository metadata: the project is written in Python, has 28,093 total stars, and gained 213 stars that day. There are no benchmarks, implementation details, code excerpts, or usage evidence in the supplied listing, and no community comments are available to add technical context.

**「Takeaway」** The stars and trending status indicate popularity, but they are not technical evidence and cannot support a conclusion about how MiniCPM-o works or how well it performs. Readers would need the actual repository documentation, code, and evaluations before making a technical assessment.

**Tags**: `#multimodal-llm`, `#open-source`, `#github-trending`, `#metadata-only`

---

<a id="item-tech-blog-7"></a>
### [mattpocock/skills: A Trending Shell Repo of Agent Skills](https://github.com/mattpocock/skills) ⭐️ 1.0/10

github · mattpocock · Jan 1, 03:41

**「Background」** A repository by mattpocock appeared on GitHub's daily trending list, described only as "Skills for Real Engineers. Straight from my .agents directory." The listing gives no explanation of what problem these skills address or how they are meant to be used.

**「Solution」** The available information is limited to metadata: the repository is written in Shell, has accumulated 363,698 total stars, and gained 1,489 stars on the day it was listed. No README content, code samples, design rationale, or usage examples are included in the entry, and the description alone does not convey what the skills do or how they differ from other agent-skill collections. The star counts are popularity signals rather than technical evidence, so they say nothing about the quality or correctness of the approach.

**「Takeaway」** This entry is a trending stub with a name and a one-line description, so there is no technical argument, mechanism, or result to evaluate; a reader would need to consult the repository itself to learn anything substantive.

**Tags**: `#github-repo`, `#trending-listing`, `#agent-skills`, `#insufficient-content`

---

<a id="item-tech-blog-8"></a>
### [Shannon AI Pentester Listing Claims Real Exploits Without Evidence](https://github.com/KeygraphHQ/shannon) ⭐️ 1.0/10

github · KeygraphHQ · Jan 1, 03:41

**「Background」** Shannon appears on GitHub's daily trending list as an AI pentester for web applications and APIs, presented through a single-sentence product description rather than a technical writeup. The listing gives no motivation or context beyond the claim that it catches vulnerabilities before they reach production.

**「Solution」** According to the repository description, Shannon analyzes source code, identifies attack vectors, and executes real exploits to prove vulnerabilities. Beyond that claim, the listing supplies only metadata: the project is written in TypeScript, has 56,047 total stars, and gained 207 stars today. The supplied material includes no architecture details, testing methodology, example findings, benchmarks, discussion of false positives or tradeoffs, and no community comments. As a result, the central assertion about executing real exploits remains unverified in the source, resting on the description alone.

**「Takeaway」** As presented, this is a promotional trending entry rather than a technical account; the claim of executing real exploits to prove vulnerabilities is unverified, and star counts reflect attention rather than demonstrated capability.

**Tags**: `#AI security tooling`, `#automated penetration testing`, `#source code analysis`, `#repository metadata`

---

<a id="item-tech-blog-9"></a>
### [Maigret: OSINT Username Search Across 30K Websites](https://github.com/soxoj/maigret) ⭐️ 1.0/10

github · soxoj · Jan 1, 03:41

**「Background」** Maigret is presented in a GitHub trending listing as an OSINT tool for collecting a dossier on a person from a username across 30K websites. The listing states that use case in one line but provides no explanation of the underlying problem, operating constraints, or why existing approaches would be insufficient.

**「Solution」** The available entry contains only repository metadata: Maigret is written in Python, has 43,021 total stars, and gained 152 stars on the day of the listing. It offers no architectural detail, implementation explanation, usage evidence, performance measurements, or discussion of tradeoffs and limitations, so the tool's central mechanism cannot be reconstructed from the source. The listing therefore supports only a statement of the project's stated purpose, not an evaluation of how it works or how well it performs.

**「Takeaway」** The listing shows substantial attention for a username-based OSINT search tool, but star counts alone cannot establish its design quality or practical usefulness; those claims would require examining the repository itself.

**Tags**: `#github-trending`, `#osint`, `#username-search`, `#python`, `#metadata-only`

---

<a id="item-tech-blog-10"></a>
### [Firecrawl: Web Knowledge Infrastructure for AI Agents](https://github.com/firecrawl/firecrawl) ⭐️ 1.0/10

github · firecrawl · Jan 1, 03:41

**「Background」** Firecrawl is a TypeScript open-source project that appeared on GitHub's daily trending list, positioned as "knowledge infrastructure to make your agents smarter" by connecting agents to the web and to a library called Alexandria.

**「Solution」** The listing offers only a one-line marketing description and popularity metrics: 227,457 total stars and 1,189 stars gained that day. There is no explanation of how the scraping or agent-connection mechanisms work, no implementation details, benchmarks, or usage experience, and no community discussion attached to the entry. As a result, the repo's technical depth and tradeoffs cannot be evaluated from this source; the only verifiable signal is its rapid community adoption.

**「Takeaway」** Popularity metrics alone indicate developer interest in agent-oriented web-scraping infrastructure, but they say nothing about whether Firecrawl's approach is technically sound or a good fit for a given use case.

**Tags**: `#github-trending`, `#web-scraping`, `#ai-agents`, `#open-source`

---

<a id="item-tech-blog-11"></a>
### [Hatchet: Go Orchestration Engine for Background Tasks and Durable Workflows](https://github.com/hatchet-dev/hatchet) ⭐️ 1.0/10

github · hatchet-dev · Jan 1, 03:41

**「Background」** The source is a minimal GitHub trending listing for hatchet-dev/hatchet, a Go repository described in one line as "an orchestration engine for background tasks, AI agents, and durable workflows." The only accompanying data are popularity metrics: 8,804 total stars and 35 stars gained on the day of listing.

**「Solution」** The entry contains no technical substance to reconstruct: no architecture description, code discussion, implementation details, benchmarks, test conditions, or comparison against alternative orchestration tools. It does not explain how the engine represents workflows, how it achieves durability, or how it schedules and retries background tasks and agent workloads. There are also no community comments or author statements to draw on. The named capabilities — background task orchestration, AI agent support, and durable workflows — appear only as a positioning statement in the repository description, not as verified claims backed by evidence in this item. What the listing does establish is visibility: the project appeared on a daily trending list and holds a substantial star count, but stars and trending placement reflect attention rather than demonstrated technical quality. Readers interested in evaluating Hatchet would need to consult the repository's own documentation, source code, and issue history.

**「Takeaway」** A trending listing and a high star count are popularity signals, not technical evidence; this entry identifies Hatchet as a Go orchestration engine for background tasks, AI agents, and durable workflows but supports no judgment about how well it works or whether its approach is sound.

**Tags**: `#workflow orchestration`, `#background tasks`, `#Go`, `#repository metadata`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Guangzhou court declares Evergrande Real Estate bankrupt](https://wallstreetcn.com/articles/3789362) ⭐️ 9.0/10

A Guangzhou court declared Evergrande Real Estate Group \(China Evergrande's property unit\) bankrupt on Dec. 31, 2026, after an audit confirmed it could not pay its due debts and its assets were insufficient to cover all of its liabilities, and with no restructuring or settlement plan submitted.

rss · 华尔街见闻 · Jan 1, 02:04

**「Background」** The Guangzhou Intermediate People's Court had accepted the liquidation case on Aug. 21, 2026, on a petition from Guangzhou Rural Commercial Bank's Huaxia branch, a day after a Shenzhen court fined Evergrande Real Estate 7 billion yuan and sentenced founder Xu Jiayin to life in prison, with reported total liabilities of 1.83 trillion yuan.

**「Impact」** Evergrande Real Estate's creditors, including banks and suppliers, must now pursue repayment through liquidation, in which claims are settled in a legally set order rather than under a restructuring plan, and Caixin reported the unit's debts at nearly 2 trillion yuan.

<details><summary>References</summary>
<ul>
<li><a href="https://cj.sina.com.cn/articles/view/5787187353/158f17899020027jim">恒 大 地 产 集 团 破 产 ， 恒 大 债务 清 算 加速__财经头条__新浪财经</a></li>
<li><a href="https://news.qq.com/rain/a/20260824A0A38100">许 家 印 判了无期，但600...</a></li>
<li><a href="https://www.caixin.com/2026-08-21/102476537.html">恒大地产启动破产清算 近两万亿债务如何处置？_财新网_财新网</a></li>

</ul>
</details>

**Tags**: `#恒大地产`, `#破产清算`, `#中国房地产`, `#司法处置`, `#信用风险`

---

<a id="item-finance-news-2"></a>
### [U.S. 10-Year Treasury Yield Nears 5.2%, Highest Year-End Since 1999](https://wallstreetcn.com/articles/3789356) ⭐️ 9.0/10

On Dec. 31, the final trading day of 2026, U.S. Treasuries sold off broadly, pushing the 10-year yield up 11 basis points to just below 5.2% — the highest year-end level since 1999.

rss · 华尔街见闻 · Jan 1, 01:36

**「Background」** The move capped a year in which the 10-year yield rose 103.88 basis points, as expectations for several Federal Reserve rate cuts gave way to two actual hikes and further tightening expectations.

**「Impact」** Higher Treasury yields help set borrowing costs across the economy: U.S. mortgage rates have risen above 7%, squeezing the housing market, while the federal government's annual interest bill now exceeds its defense budget, according to the article.

**Tags**: `#U.S. Treasuries`, `#Bond Yields`, `#Federal Reserve`, `#Credit Markets`, `#Real Interest Rates`

---

<a id="item-finance-news-3"></a>
### [Dollar Ends 2026 With Best Annual Gain Since 2015](https://wallstreetcn.com/articles/3789358) ⭐️ 8.0/10

The U.S. dollar ended 2026 with its strongest annual performance since 2015, with the dollar index gaining 9.32% for the year as a hawkish Federal Reserve, capital inflows and safe-haven demand supported the currency. Minutes from the Fed's latest meeting showed a clear majority of policymakers thought further rate increases would be needed in 2027.

rss · 华尔街见闻 · Jan 1, 02:21

**「Background」** The Fed raised rates twice in 2026, shifting market expectations from cuts to hikes and widening the U.S. interest-rate advantage over other major economies.

**「Impact」** The rally left the euro down 10.23% for the year and the dollar near 163 yen, a level at which traders are watching for possible Japanese intervention.

**Tags**: `#美元指数`, `#美联储加息`, `#汇率市场`, `#日元干预`, `#原油价格`

---

<a id="item-finance-news-4"></a>
### [China's Aging EVs Face Battery Bills as 2027 Rules Take Effect](https://wallstreetcn.com/articles/3789359) ⭐️ 8.0/10

Many of China's first-generation electric cars are now past their eight-year battery warranty, and China Passenger Car Association secretary-general Cui Dongshu estimates about 2.6 million new-energy vehicles will be more than eight years old by the end of 2026. From 2027, Chinese authorities plan a digital identity system for EV batteries and, on Jan. 1, move the passenger-car consumption tax to the retail stage at an unchanged rate.

rss · 华尔街见闻 · Jan 1, 02:06

**「Background」** Early subsidized models came with at least an eight-year or 120,000-km warranty on their battery and electric drive systems, and an insurance-industry study of 60 battery-electric models found battery-pack parts averaged 44.17% of the vehicle's sale price.

**「Impact」** Owners of out-of-warranty EVs must weigh repair bills against resale value and 2027 trade-in incentives, while dealers face the retail tax's cash-flow burden; 40% of dealers surveyed by the China Automobile Dealers Association worried they could not pass it on while selling below cost.

**Tags**: `#新能源汽车`, `#动力电池`, `#汽车后市场`, `#车险承保`, `#动力电池回收`, `#汽车经销商`

---

<a id="item-finance-news-5"></a>
### [US Stocks End 2026 With Fourth Straight Loss as Copper Tariffs and Oil Spike Lift Yields](https://wallstreetcn.com/articles/3789302) ⭐️ 8.0/10

US stocks closed 2026 with a fourth consecutive decline, with the S&amp;P 500 falling 0.90% to 7,265.61 but still finishing the year up 6%. The 10-year Treasury yield rose to 5.20%, the highest year-end since 1999 and up 104 basis points from 4.16% at the end of 2025, as a new US refined-copper tariff schedule and speculation about a renewed strike on Iran lifted oil and copper prices.

rss · 华尔街见闻 · Dec 31, 23:30

**「Background」** The White House set a 15% tariff on imported refined copper from January 1, 2027, rising to 30% in 2028, while minutes from the Federal Reserve's December meeting showed almost all officials saw further rate increases as appropriate and traders priced an 85% to 87% chance of a 25-basis-point hike in January.

**「Impact」** The copper tariff raises input costs for US manufacturers and builders that rely on imported refined copper, while higher Treasury yields raise borrowing costs for households and companies.

**Tags**: `#US equities`, `#Treasury yields`, `#copper tariffs`, `#oil prices`, `#Federal Reserve`

---

<a id="item-finance-news-6"></a>
### [US Sets 15% Refined Copper Tariff From Jan. 1, 2027](https://wallstreetcn.com/articles/3789352) ⭐️ 8.0/10

The US will levy a 15% tariff on imported refined copper from January 1, 2027, rising to 30% in 2028, a move that accompanied a roughly 10% rise in COMEX copper futures to $6.03 a pound. Brent crude jumped 7.1% to $90.33 a barrel after reports that President Trump is weighing a new large-scale strike on Iran, while the 10-year Treasury yield ended 2026 near 5.18%, its first year-end above 5% since 2001.

rss · 华尔街见闻 · Dec 31, 23:13

**「Background」** The US relies on imports for about half its refined copper, and its earlier copper duties announced in July 2025 covered semi-finished products rather than refined metal.

**「Impact」** US manufacturers of copper-intensive goods such as construction and electrical equipment face higher input costs, while the staged duty is aimed at supporting domestic refiners.

<details><summary>References</summary>
<ul>
<li><a href="https://www.163.com/dy/article/K5QPVP0N0519DDQ2.html">又是 232 关 税 ！特朗普宣布50%“ 铜 关 税 ”，只针对半成品</a></li>
<li><a href="https://news.qq.com/rain/a/20250731A094IA00">又是 232 关 税 ！ 特朗普宣布50%“ 铜 关 税 ”，只针对半成品_腾讯新闻</a></li>

</ul>
</details>

**Tags**: `#铜关税`, `#原油与地缘风险`, `#美债收益率`, `#中国PMI`, `#碧桂园债务`

---

<a id="item-finance-news-7"></a>
### [Trump raises tariffs on Canadian vehicles and core auto parts to 35%, offers a 10% rate for US expansion](https://wallstreetcn.com/articles/3789351) ⭐️ 8.0/10

On December 31, Trump signed two presidential proclamations raising tariffs on Canadian passenger vehicles and core auto parts to 35% and creating an investment incentive that can cut tariffs to a 10% composite rate — or 20% on non-US content for USMCA-qualifying vehicles — for automakers approved to expand US vehicle and engine capacity. The 35% rate applies only to the non-US content of USMCA-qualifying vehicles and parts, and its start date will be set by the Commerce Department in the Federal Register, at most a week after notice.

rss · 华尔街见闻 · Dec 31, 22:21

**「Background」** The move builds on the 25% Section 232 tariffs Trump placed in 2025 on imported vehicles \(from April\) and certain auto parts \(from May\), which already exempted the US content of USMCA-compliant vehicles and parts. Trump said Canada's 25% retaliatory tariff on US autos since April 2025 had undercut those measures' aims of raising factory utilization and investment.

**「Impact」** Automakers and parts suppliers that ship Canadian-made goods to the US face the higher charge unless they commit to net new US capacity, and Canada's auto production fell 5.4% in the first year of the 2025 tariffs, according to a TD report cited by the BBC, while US car sales fell 2%.

<details><summary>References</summary>
<ul>
<li><a href="https://www.strtrade.com/trade-news-resources/tariff-actions-resources/section-232-tariffs-automobile-parts">Section 232 Tariffs on Automobiles &amp; Automobile Parts</a></li>
<li><a href="https://www.congress.gov/crs_external_products/IN/HTML/IN12545.html">Section 232 Automotive Tariffs: Issues for Congress</a></li>
<li><a href="https://www.bbc.com/news/articles/cxr556j571y1o">Trump raises US auto tariffs on Canada in trade war escalation</a></li>

</ul>
</details>

**Tags**: `#US tariffs`, `#Canada trade`, `#auto industry`, `#USMCA`, `#investment incentives`

---

<a id="item-finance-news-8"></a>
### [Woolworths cyberattacks cost about A$1 billion in holiday sales](https://wallstreetcn.com/articles/3789308) ⭐️ 8.0/10

Woolworths Group said in an exchange filing that two cyberattacks on Dec. 4 and Dec. 8 cost it about A$1 billion \(US$650 million\) in sales from Dec. 8 to Dec. 30, during the Christmas peak, and exposed roughly 14 million customer and loyalty records.

rss · 华尔街见闻 · Dec 31, 06:48

**「Background」** The attacks were part of a wave affecting dozens of Australian companies, including Bunnings, Australia Post and National Australia Bank; the Australian Signals Directorate said on Dec. 22 that offshore criminal groups seeking financial gain were responsible, not state-backed actors.

**「Impact」** The disruption diverted Christmas demand to rival Coles, which estimated about A$360 million in additional supermarket sales between Dec. 8 and Dec. 22.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/business/2026/dec/04/personal-details-of-up-to-14m-australians-compromised-in-cyber-criminal-hack-on-woolworths">Woolworths hack: cyber criminal attack compromises... | The Guardian</a></li>
<li><a href="https://mapmytimes.com/articles/australia-blames-offshore-criminal-syndicates-cyberattacks-woolworths-2026">Australia Blames Criminal Gangs for Woolworths Cyberattacks</a></li>
<li><a href="https://www.npr.org/2026/12/22/g-s1-160806/australia-says-criminal-groups-not-state-actors-are-behind-a-wave-of-cyberattacks">Australia says criminal groups , not state actors, are behind... : NPR</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data breach`, `#retail`, `#Australia`, `#corporate earnings`

---

<a id="item-finance-news-9"></a>
### [Trump signs law banning Chinese-linked car sales in U.S. through at least 2042](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

President Trump signed legislation on Dec. 30 that bans the import, manufacture and sale in the U.S. of Chinese-linked vehicles and related software and connected-car hardware at least through 2042, with civil penalties for violations. The Commerce Department can extend the ban indefinitely.

telegram · zaihuapd · Dec 31, 07:18

**「Background」** Congress passed the bill—reported as the Connected Vehicle Security Act—which also covers vehicles and certain automotive software and hardware linked to Russia, Iran or North Korea, with each violation carrying a civil penalty of at least the greater of $1.5 million or five times the transaction’s value.

**「Impact」** The law shields U.S. automakers from Chinese competition at home; the Alliance for Automotive Innovation, whose members include GM and Toyota, lobbied for the ban as Chinese brands gained market share in Europe, Mexico and elsewhere.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/world/2026/dec/18/us-to-ban-chinese-car-sales-2042-trump-bill-connected-vehicle-security-act">US to ban Chinese car sales until at least 2042 if Trump signs bill ...</a></li>
<li><a href="https://qz.com/trump-signs-law-banning-chinese-cars-2042-123126">Trump signs law banning Chinese cars from U.S. until at least 2042</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/31/us-bans-chinese-car-sales-until-at-least-2042-trump-signs-bill">Trump signs bill banning Chinese car sales in US until at least 2042</a></li>
<li><a href="https://www.cnbc.com/2026/12/31/trump-car-ban-china-2042-legislation.html">Trump signs legislation to ban Chinese cars through at least 2042</a></li>

</ul>
</details>

**Tags**: `#US-China trade`, `#automotive industry`, `#industrial policy`, `#national security`, `#regulation`

---
{% endraw %}
