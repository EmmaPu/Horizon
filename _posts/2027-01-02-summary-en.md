---
layout: default
title: "Horizon Summary: 2027-01-02 (EN)"
date: 2027-01-02
lang: en
---

{% raw %}
> From 57 items, 24 important content pieces were selected

---

**Technology News**
1. [OoOpsie: Interactive Out-of-Order CPU Pipeline Simulator and Explorer](#item-tech-news-1) ⭐️ 8.0/10
2. [Codemanship essay asks whether software's bottleneck is demand, not AI code supply](#item-tech-news-2) ⭐️ 7.0/10
3. [Microsoft's TRELLIS.3 3D model discussed; weights not yet available](#item-tech-news-3) ⭐️ 7.0/10

**Technology Blog**
1. [Ten Reasons to Be Optimistic About Software Engineering and AI](#item-tech-blog-1) ⭐️ 5.0/10
2. [UEFI pre-driver NVIDIA GPU unlocker in Rust](#item-tech-blog-2) ⭐️ 2.0/10
3. [mattpocock/skills GitHub Trending Listing](#item-tech-blog-3) ⭐️ 2.0/10
4. [Motty: Go Desktop App Bundling SSH, SFTP, and Remote Desktop](#item-tech-blog-4) ⭐️ 2.0/10
5. [Maigret: username OSINT dossier tool spanning 30K sites](#item-tech-blog-5) ⭐️ 2.0/10
6. [Ladybird Browser Repository on GitHub Trending](#item-tech-blog-6) ⭐️ 2.0/10
7. [Hatchet: Go Orchestration Engine for Background Tasks and Durable Workflows](#item-tech-blog-7) ⭐️ 2.0/10
8. [Firecrawl: TypeScript knowledge infrastructure for AI agents](#item-tech-blog-8) ⭐️ 1.0/10
9. [AlexsJones/llmfit: One-Line Pitch for Hardware-Matched LLMs](#item-tech-blog-9) ⭐️ 1.0/10
10. [OpenBMB/MiniCPM-o GitHub Trending Listing](#item-tech-blog-10) ⭐️ 1.0/10
11. [Shannon: AI Pentester for Web Apps and APIs](#item-tech-blog-11) ⭐️ 1.0/10

**Financial News**
1. [Gold and Silver End 2026 With Record Annual Declines](#item-finance-news-1) ⭐️ 8.0/10
2. [South Korea December exports double on chip demand](#item-finance-news-2) ⭐️ 8.0/10
3. [2026 Review: Oil Shock, Fed Hikes and AI Financing Strain](#item-finance-news-3) ⭐️ 8.0/10
4. [Several Chinese automakers lengthen model cycles as sector profit margin falls to 3.1%](#item-finance-news-4) ⭐️ 8.0/10
5. [Evergrande declared bankrupt; Country Garden halts offshore debt payments](#item-finance-news-5) ⭐️ 7.0/10
6. [US and Israel launch new airstrikes on Iran](#item-finance-news-6) ⭐️ 7.0/10
7. [Incoming House Speaker Jeffries Calls for Pause on Advanced AI Models](#item-finance-news-7) ⭐️ 7.0/10
8. [Meta to Lease Most of Crux AI's 2027 TPU Capacity; Nvidia Order Impact Unclear](#item-finance-news-8) ⭐️ 7.0/10
9. [OpenAI Reports $13.5 Billion Q3 Operating Loss, Still Targets 2027 IPO](#item-finance-news-9) ⭐️ 7.0/10
10. [BYD's 2026 vehicle sales hit record as overseas sales jump 76.5%](#item-finance-news-10) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OoOpsie: Interactive Out-of-Order CPU Pipeline Simulator and Explorer](https://ooopsie.dev/) ⭐️ 8.0/10

Matt Godbolt has launched OoOpsie, an interactive visualizer and simulator for exploring out-of-order CPU execution across a selection of different CPU types. The site is presented as a hands-on way to experiment with CPU microarchitecture behavior, with Godbolt noting that it was written with heavy AI assistance. It is available at ooopsie.dev.

hackernews · mattgodbolt · Jan 1, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51146566)

**「Background」** Out-of-order CPUs issue instructions as their operands become ready rather than strictly in program order, which makes pipeline timing difficult to reason about from source code alone. Godbolt is known for Compiler Explorer and Decompiler Explorer, and commenters framed OoOpsie as a teaching and exploration tool in that vein.

**「Impact」** Users can experiment with multiple CPU models directly in the browser, but the interface is information-dense on smartphone screens, and at least one user found the 3D presentation blurry and slower than a 2D view.

**「Community Discussion」** Commenters welcomed OoOpsie as a teaching tool and pointed to LLVM's llvm-mca as a command-line way to inspect similar instruction timelines. One commenter suggested that the demo's sum-array loop could be made faster by checking whether the pointer reached its final value, while acknowledging that the current form may be intentional for teaching.

**Tags**: `#cpu-microarchitecture`, `#out-of-order-execution`, `#interactive-visualization`, `#performance-engineering`, `#developer-tools`

---

<a id="item-tech-news-2"></a>
### [Codemanship essay asks whether software's bottleneck is demand, not AI code supply](https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/) ⭐️ 7.0/10

In a January 1, 2027 post, the Codemanship blog argues that the software industry's binding constraint may be limited demand for new software rather than the supply of code, just as AI tooling makes code production cheaper and faster. The author points to app store data as an informal, ongoing experiment testing that hypothesis, following decades of treating software development as supply-constrained. It is a speculative essay rather than a measured result, and the Hacker News thread debates how far the thesis extends beyond consumer mobile apps into business software.

hackernews · lokicik · Jan 1, 15:43 · [Discussion](https://news.ycombinator.com/item?id=51147917)

**「The assumption being tested」** The post revisits a long-standing framing in which software development was expensive, uncertain and slow enough that speeding it up and making it cheaper would unlock unmet demand. Now that AI-assisted development has lowered the cost of producing software, the essay treats app store listings as the observable evidence for whether that unmet demand actually materializes.

**「Why it matters to builders」** For teams investing in AI-assisted development, the argument implies that cheaper code production may not convert into proportionally more software revenue, because adoption is capped by users' willingness to install, pay for, or pay attention to yet another product rather than by the ability to build it.

**「Debate in the comments」** Several commenters rejected the supply-versus-demand framing: duzer65657 argued software was always about solving problems rather than producing code, with app stores already flooded by low-value copycat apps before AI, while vmg12 contended that B2B demand for measurable efficiency gains is effectively unlimited and B2C is closer to zero-sum. simonw offered a concrete consumer-side limit, reporting that a notable subset of coworkers declined to install an alpha of a new consumer app because their phones were already full of photos they would have to delete.

<details><summary>References</summary>
<ul>
<li><a href="https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/">What If The Bottleneck Is Software Demand, Not Supply?</a></li>

</ul>
</details>

**Tags**: `#software economics`, `#AI and software development`, `#mobile apps`, `#tech industry analysis`, `#B2B vs B2C software`

---

<a id="item-tech-news-3"></a>
### [Microsoft's TRELLIS.3 3D model discussed; weights not yet available](https://microsoft.github.io/TRELLIS.3/) ⭐️ 7.0/10

Microsoft's TRELLIS.3 3D generative model is drawing Hacker News discussion, with commenters focusing on how 3D generators fit into asset-production workflows. The immediately relevant constraint is that no model weights are currently available, as one commenter notes. The comments describe hands-on use of TRELLIS 2 and other 3D tools rather than results from TRELLIS.3 itself.

hackernews · lasajar · Jan 1, 17:06 · [Discussion](https://news.ycombinator.com/item?id=51148915)

**「Background」** TRELLIS.3 follows the earlier TRELLIS project, whose page described a 3D generative model that produces results from text or image conditions and offers local 3D editing. The current GitHub repository says release of pretrained weights is subject to approval; its shape configuration describes only network architecture, not a checkpoint, and inference examples require a separate checkpoint directory.

**「Community discussion」** jjcm reports using TRELLIS 2 in a skin-prompting battle-royale game, with an image-to-model, multi-video animation, and bone-mapping workflow that the commenter says can animate varied body structures. kodefreeze argues that such models can look good at a distance but often need a careful low-poly workflow to produce game-ready assets, and says alternative tools can replace 3D generators in some cases.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/microsoft/TRELLIS.3">GitHub - microsoft / TRELLIS . 3 · GitHub</a></li>
<li><a href="https://microsoft.github.io/TRELLIS/">TRELLIS : Structured 3 D Latents for Scalable and Versatile...</a></li>

</ul>
</details>

**Tags**: `#3D generative models`, `#Microsoft Research`, `#game development`, `#AI-generated assets`, `#model release`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Ten Reasons to Be Optimistic About Software Engineering and AI](https://seangoedecke.com/reasons-to-be-optimistic/) ⭐️ 5.0/10

rss · Sean Goedecke · Jan 2, 00:00

**「Background」** Sean Goedecke notes that his own job shifted from typing code in 2018 to writing only a few hundred lines by hand in 2026, and wonders whether tech companies will still pay engineers by 2030. Despite that pessimism, he offers ten reasons to think software engineering may remain a viable career.

**「Solution」** His central argument is that AI capability alone does not determine the outcome: expertise, company context, maintenance, and new demand all matter. Drawing on chess, he suggests a decades-long “centaur” period in which human-AI partnerships outperform AI alone, and argues that LLMs reward domain expertise because experienced engineers are best placed to direct them. Software engineering is also about aligning code with a company’s values, while bugs are socially constructed and require knowledge of the people running the business—context the author says models still absorb poorly. Current agents can produce impressive demos but have gaps in taste, and pure vibe-coding is unproven as multi-year maintenance, requiring substantial babysitting. If AI does replace engineers, it may also create vastly more software, so Jevons-paradox-style demand growth could sustain human roles; similarly, AI cyberattacks could force previously non-technical companies to keep standing engineering teams, potentially doubling the industry. He also considers possible brakes: training may hit a wall of fuzzy, taste-based skills; safety limits may block agents powerful enough to replace engineers when coding capability is linked to cyberattack capability; regulation or anti-AI politics could constrain labs; and predictions during great change are historically unreliable.

**「Takeaway」** Goedecke concludes that expertise, organizational context, maintenance needs, security pressures, and unpredictable demand leave plausible room for software engineers even in an AI-heavy future. The essay is explicitly speculative, offering framing arguments rather than firm evidence.

**Tags**: `#AI and software engineering`, `#future of work`, `#AI risk`, `#software maintenance`, `#technology forecasting`

---

<a id="item-tech-blog-2"></a>
### [UEFI pre-driver NVIDIA GPU unlocker in Rust](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 2.0/10

github · physicsdolphin · Jan 2, 03:16

**「Background」** The project targets the UEFI pre-driver stage, where a firmware module can act before the operating system or its graphics driver loads, with the aim of unlocking NVIDIA GPU features such as SS, ReBAR, and GPC/TPC.

**「Solution」** In the repository description, the author presents a Rust implementation built around a claimed sequence: a SEC2 scrubber, FWSEC/WPR2 handling, a signed Booter, and a general-purpose falcgen payload described as an arbitrary-PLM attack. The result is claimed to work for Windows, Linux, Hackintosh, and any EFI-bootable system, and to be verified on most RTX 20, 30, and 40 series and GTX 16 series cards. The supplied listing gives no explanation of how those stages interact, what security assumptions they rely on, or any benchmarks, failure modes, or rollback guidance. It offers only the concise description, the language, and popularity figures of 9,765 total stars and 1,564 stars that day, so the mechanism cannot be assessed from the listing alone.

**「Takeaway」** The author's thesis is that a signed, multi-stage UEFI payload can unlock NVIDIA GPU features before the driver loads and work across operating systems. The supplied listing provides only that claim and popularity signals, leaving the technical mechanism and its safety unevaluated.

**Tags**: `#UEFI`, `#NVIDIA GPUs`, `#Rust`, `#firmware`, `#GitHub repository`

---

<a id="item-tech-blog-3"></a>
### [mattpocock/skills GitHub Trending Listing](https://github.com/mattpocock/skills) ⭐️ 2.0/10

github · mattpocock · Jan 2, 03:16

**「Background」** A GitHub daily trending entry for mattpocock/skills appears as a repository listing rather than a technical essay, so the available context is limited to its name, description, language, and popularity counters.

**「Solution」** The entry describes the project in one line as “Skills for Real Engineers. Straight from my .agents directory.” and lists Shell as its programming language. It reports 364,983 total stars and 1,051 stars added that day. No post body, problem statement, implementation details, examples, tradeoffs, or community discussion are included in the supplied material, so the mechanism and actual contents of the skills cannot be evaluated from this listing. The star totals are popularity metadata, not evidence of technical quality or transferability.

**「Takeaway」** For a technical reader, this is a pointer to a repository whose significance must be assessed from the repository itself; the trending listing alone does not establish what the skills do or whether they are useful.

**Tags**: `#github-trending`, `#agent-skills`, `#shell`, `#metadata-only`

---

<a id="item-tech-blog-4"></a>
### [Motty: Go Desktop App Bundling SSH, SFTP, and Remote Desktop](https://github.com/t8y2/motty) ⭐️ 2.0/10

github · t8y2 · Jan 2, 03:16

**「Background」** Remote access work often spans separate tools for shell sessions, file transfer, port forwarding, and graphical desktops. The repository t8y2/motty pitches itself as a way to collapse those into a single window, though the listing offers no discussion of the workflow problems that motivated the project.

**「Solution」** According to its GitHub description, motty is a Go desktop application that combines SSH, SFTP, port forwarding, VNC/RDP, an AI assistant, and MCP support in one native window. It is built on Viva and explicitly avoids a webview, and it can also run in a browser via Docker. The listing reports the project in Go with 6,985 total stars and 124 stars added on the day it trended. Beyond that feature list and language, the source provides no design rationale, implementation details, benchmarks, security model, or tradeoff discussion, and no community comments were available. The star counts are a popularity signal rather than technical evidence, so the project's engineering quality cannot be assessed from what is supplied.

**「Takeaway」** The project's stated appeal is consolidating remote access and AI tooling into one native Go application, but a trending listing with a feature summary and star counts is not enough to judge whether it delivers. Evaluating motty requires the repository itself.

**Tags**: `#github-trending`, `#open-source-metadata`, `#developer-tools`, `#go`, `#incomplete-content`

---

<a id="item-tech-blog-5"></a>
### [Maigret: username OSINT dossier tool spanning 30K sites](https://github.com/soxoj/maigret) ⭐️ 2.0/10

github · soxoj · Jan 2, 03:16

**「Background」** Investigators trying to link a single online handle to accounts across many services face a sprawling, manual search problem, since one username can appear on thousands of unrelated sites with no central index.

**「Solution」** Maigret, a Python project by soxoj, is presented as a tool that collects a dossier on a person by username from 30K websites. Its GitHub trending listing shows 43,834 total stars and 684 stars added in a day, a level of attention that suggests strong interest in lightweight username-based OSINT tooling. However, the listing carries only a one-line description and star counts: it offers no explanation of how the 30K-site coverage is built or maintained, no accuracy or false-positive results, and no discussion of rate limits, legal or ethical constraints, or tradeoffs versus alternatives. Readers should therefore treat the star count as a signal of popularity rather than an evaluation of the tool's technical merit.

**「Takeaway」** The entry documents the demand for broad, low-friction username correlation, but without implementation detail or evidence it supports only a pointer to the project, not a judgment about how well it works.

**Tags**: `#GitHub trending`, `#OSINT`, `#username lookup`, `#Python`, `#metadata only`

---

<a id="item-tech-blog-6"></a>
### [Ladybird Browser Repository on GitHub Trending](https://github.com/LadybirdBrowser/ladybird) ⭐️ 2.0/10

github · LadybirdBrowser · Jan 2, 03:16

**「Background」** A GitHub daily trending listing surfaced the LadybirdBrowser/ladybird repository, described as a "Truly independent web browser." The entry is only a metadata stub, not an article or technical write-up, so it provides no explanation of the project's architecture, goals, or current state.

**「Solution」** The listing identifies the repository as Rust-based and reports 73,655 total stars with 161 stars gained that day. It includes no implementation details, performance data, release notes, contributor information, or links to design documentation beyond the repository itself. The star count and daily gain are engagement signals recorded by the trending page, not verified evidence of technical quality or browser independence, and the summary explicitly offers no substantive technical content to assess.

**「Takeaway」** The trending entry shows only that the Ladybird repository attracted measurable attention on GitHub; any judgment about whether it is a viable independent browser would require examining the repository's code, documentation, and development activity directly.

**Tags**: `#github-trending`, `#web-browser`, `#rust`, `#open-source`, `#metadata-only`

---

<a id="item-tech-blog-7"></a>
### [Hatchet: Go Orchestration Engine for Background Tasks and Durable Workflows](https://github.com/hatchet-dev/hatchet) ⭐️ 2.0/10

github · hatchet-dev · Jan 2, 03:16

**「Background」** Coordinating background jobs, long-running AI agents, and durable workflows typically demands infrastructure that can track state across failures and retries. hatchet-dev/hatchet appears on GitHub's daily trending list and positions itself at exactly that intersection, though the listing supplies little beyond that framing.

**「Solution」** The entry offers only a tagline and repository metadata, so any assessment has to stop at that level. Hatchet describes itself as "An orchestration engine for background tasks, AI agents, and durable workflows" and is written in Go, per the listing's language field. The snapshot records 9,176 total stars and 309 stars gained in a single day, which is the sole available signal of community attention. No release notes, architecture write-up, benchmarks, usage documentation, or author commentary accompany the entry, and the trending listing offers no evidence to evaluate how Hatchet handles durability, retries, or agent execution. Its implementation approach and tradeoffs therefore remain unverified from this source.

**「Takeaway」** A trending placement shows attention, not technical merit: the tagline identifies the problem space Hatchet targets, but its actual design, reliability, and suitability would need to be checked in the project's documentation and code before adoption.

**Tags**: `#workflow orchestration`, `#background tasks`, `#durable workflows`, `#AI agents`, `#Go`

---

<a id="item-tech-blog-8"></a>
### [Firecrawl: TypeScript knowledge infrastructure for AI agents](https://github.com/firecrawl/firecrawl) ⭐️ 1.0/10

github · firecrawl · Jan 2, 03:16

**「Background」** Firecrawl is a TypeScript repository described as "the knowledge infrastructure to make your agents smarter," connecting agents to the web and to Alexandria, a library the project says covers "everything else." It appeared as a daily GitHub trending entry, and that description is the only substantive information the listing provides.

**「Solution」** The entry offers no technical account of how Firecrawl works: no architecture, features, benchmarks, or tradeoffs are described, and no community comments were available. What the listing does show is traction, with 228,438 total stars and 909 added that day, suggesting strong interest in tooling that gives agents web access. Evaluating the actual mechanism or its limitations would require consulting the repository itself.

**「Takeaway」** Agent-oriented web-access infrastructure can command enormous attention on GitHub, but a trending listing with a one-sentence pitch is not evidence of how a system works or what it costs.

**Tags**: `#GitHub repository`, `#web scraping`, `#agent tooling`, `#promotional listing`

---

<a id="item-tech-blog-9"></a>
### [AlexsJones/llmfit: One-Line Pitch for Hardware-Matched LLMs](https://github.com/AlexsJones/llmfit) ⭐️ 1.0/10

github · AlexsJones · Jan 2, 03:16

**「Background」** The GitHub trending listing for AlexsJones/llmfit addresses a common practical question: which of the many available LLM models and providers will actually run on a given machine. Its entire pitch is a single sentence: "Hundreds of models &amp; providers. One command to find what runs on your hardware."

**「Solution」** The listing identifies the project as written in Rust and reports 42,514 total stars, with 45 earned that day. Beyond that, it supplies no technical account of how the matching is performed: no supported hardware or provider list, no explanation of compatibility checks, and no benchmarks, tradeoffs, installation notes, or documentation. There is also no community discussion attached to the entry. Consequently, the one-command workflow remains an unverified claim rather than a describable mechanism, and the star figures are engagement metrics, not evidence of correctness or durability.

**「Takeaway」** For now, llmfit is a high-visibility repository with an appealing one-line promise but no visible substance to assess, so readers should treat its star count as a signal of attention rather than proof that it solves hardware-model matching.

**Tags**: `#github-trending`, `#llm-tooling`, `#rust`, `#hardware-compatibility`, `#no-content`

---

<a id="item-tech-blog-10"></a>
### [OpenBMB/MiniCPM-o GitHub Trending Listing](https://github.com/OpenBMB/MiniCPM-o) ⭐️ 1.0/10

github · OpenBMB · Jan 2, 03:16

**「Background」** OpenBMB/MiniCPM-o appears as a daily GitHub trending repository, classified as a Python project.

**「Solution」** The listing provides only the slogan “See, listen, and speak while thinking and acting,” plus metadata showing 28,405 total stars and 362 stars gained that day. It contains no technical explanation, implementation details, evidence, tradeoffs, or lessons, so the repository’s approach cannot be reconstructed from this item.

**「Takeaway」** The item signals popularity and a multimodal positioning, but it does not provide enough substance to evaluate MiniCPM-o technically; readers would need to consult the original repository.

**Tags**: `#GitHub trending`, `#repository metadata`, `#multimodal AI`, `#MiniCPM-o`, `#Python`

---

<a id="item-tech-blog-11"></a>
### [Shannon: AI Pentester for Web Apps and APIs](https://github.com/KeygraphHQ/shannon) ⭐️ 1.0/10

github · KeygraphHQ · Jan 2, 03:16

**「Background」** Shannon appeared as a daily GitHub trending repository, described as an AI pentester for web applications and APIs. The listing gives only the repository's pitch, its language \(TypeScript\), and its popularity figures \(56,512 total stars, 444 gained in a day\).

**「Solution」** According to the project description, Shannon analyzes a codebase, identifies attack vectors, and then executes real exploits to demonstrate vulnerabilities before they reach production. That claim is the entirety of the technical detail available here: the trending entry offers no architecture, no explanation of how the exploit execution is scoped or contained, no benchmark or accuracy data, and no tradeoffs. It is also not accompanied by community discussion that might test the claim. The popularity signal — over 56,000 stars and several hundred added in a single day — is the only evidence the source supplies, and it measures attention rather than effectiveness.

**「Takeaway」** Shannon positions itself as an agent that proves vulnerabilities by exploiting them rather than merely flagging them, but the available evidence is star count alone; assessing whether that claim holds would require reading the repository itself.

**Tags**: `#GitHub trending`, `#AI security`, `#pentesting`, `#repository metadata`, `#insufficient content`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Gold and Silver End 2026 With Record Annual Declines](https://wallstreetcn.com/articles/3789370) ⭐️ 8.0/10

Comex gold fell 17.13% in 2026 to $3,584.70 an ounce and silver tumbled 39.48% to $42.442, record annual declines in dollar terms and the biggest percentage drops since 2013 and 1981, respectively.

rss · 华尔街见闻 · Jan 1, 07:20

**「Background」** The slide began after President Trump nominated Kevin Warsh on Jan. 30, 2026 to succeed Jerome Powell as Fed chair, a move Bloomberg linked to a sharp unwind of leveraged bets; the Fed raised rates twice in 2026 and a stronger dollar made gold costlier for overseas buyers.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260303A05NNT00">news.qq.com/rain/a/20260303A05NNT00</a></li>
<li><a href="https://news.10jqka.com.cn/20260130/c674451429.shtml">news.10jqka.com.cn/20260130/c674451429.shtml</a></li>

</ul>
</details>

**Tags**: `#黄金`, `#白银`, `#美联储加息`, `#美元`, `#铜关税`

---

<a id="item-finance-news-2"></a>
### [South Korea December exports double on chip demand](https://wallstreetcn.com/articles/3789369) ⭐️ 8.0/10

South Korea's December exports rose 103.3% from a year earlier to a record $141.3 billion, with semiconductors contributing about three-quarters of the increase and the trade surplus reaching a record $61.58 billion. The Bank of Korea raised its 2027 growth forecast to 4.1% from 2.9% in August.

rss · 华尔街见闻 · Jan 1, 05:30

**「Background」** The December figures capped a record 2026 export year in which shipments rose 68.2% to $1.19 trillion, with semiconductors accounting for about 45% of the total.

**「Impact」** The Bank of Korea expects the chip boom's benefits to spread to Korean households through higher income and a recovery in consumption.

**Tags**: `#South Korea exports`, `#semiconductors`, `#AI infrastructure`, `#trade surplus`, `#economic growth forecast`

---

<a id="item-finance-news-3"></a>
### [2026 Review: Oil Shock, Fed Hikes and AI Financing Strain](https://wallstreetcn.com/articles/3789365) ⭐️ 8.0/10

A Wall Street CN review of 2026 says the year was dominated by an oil-supply shock, the Federal Reserve's shift from rate cuts to hikes, and financing pressure on AI capital spending. It notes the S&amp;P 500 still gained 6% for the year, while the Fed raised its policy rate to 4.00%-4.25% on Dec. 9 and the 10-year Treasury yield ended at 5.20%, the highest year-end level since 1999.

rss · 华尔街见闻 · Jan 1, 05:30

**「Background」** The review says late-2025 expectations had been for six rate cuts; instead, under Kevin Warsh, the Fed raised twice and signaled more to come, after the closure of the Strait of Hormuz disrupted about 17% of global oil supply at its peak.

**「Impact」** Companies with the weakest credit ratings face sharply higher borrowing costs: the review says spreads on CCC-rated junk bonds—the riskiest corporate debt—widened by about 450 basis points in 2026, a level of stress previously seen only in 2000, 2008 and 2015.

**Tags**: `#市场回顾`, `#美联储`, `#油价冲击`, `#AI资本开支`, `#信用市场`

---

<a id="item-finance-news-4"></a>
### [Several Chinese automakers lengthen model cycles as sector profit margin falls to 3.1%](https://wallstreetcn.com/articles/3789366) ⭐️ 8.0/10

Several Chinese automakers are stretching model update cycles after National Bureau of Statistics data showed January-November 2026 auto-manufacturing profit fell 28.5% from a year earlier and the sector's profit margin dropped to 3.1%, down from 6.2% in the same period of 2021.

rss · 华尔街见闻 · Jan 1, 03:17

**「Background」** For years automakers followed a consumer-electronics playbook of frequent facelifts; two Zeekr 001 model years were launched just 168 days apart in 2024. In October 2026, the Ministry of Industry and Information Technology and three other departments proposed stricter validation rules, including at least 30,000 km of reliability testing and a year of environmental testing covering "two winters and one summer."

**「Impact」** The shift matters for parts suppliers, which amortize mold and production-line investments over a model's life, and for buyers, since rapid hardware changes have accelerated used-car depreciation.

**Tags**: `#中国汽车业`, `#车型改款`, `#行业利润率`, `#研发验证`, `#产能利用率`

---

<a id="item-finance-news-5"></a>
### [Evergrande declared bankrupt; Country Garden halts offshore debt payments](https://wallstreetcn.com/articles/3789378) ⭐️ 7.0/10

A Guangzhou court declared China Evergrande Group bankrupt on Dec. 31, and Country Garden said it will stop paying principal, redemption payments and interest on some offshore debt from Dec. 30.

rss · 华尔街见闻 · Jan 1, 23:23

**「Background」** The moves mark another step in China's multi-year property downturn; Country Garden had completed an offshore debt restructuring plan in December 2025, and dozens of Evergrande-affiliated companies had already entered bankruptcy proceedings.

**「Impact」** Offshore creditors face further losses, and Evergrande's remaining assets will be handled through bankruptcy proceedings.

<details><summary>References</summary>
<ul>
<li><a href="https://c.m.163.com/news/a/K7IULLLL0514R9P4.html">恒 大 地 产 广 东公司被 广 州 市 中 级人民法 院 裁 定 破 产 清算</a></li>
<li><a href="https://wap.eastmoney.com/a/202612313969394572.html">碧桂园宣布暂停偿付部分境外债务本息 _ 东方财富网</a></li>

</ul>
</details>

**Tags**: `#地缘政治与市场`, `#中国房地产债务`, `#AI与半导体`, `#汽车与新能源`, `#医保与医药`

---

<a id="item-finance-news-6"></a>
### [US and Israel launch new airstrikes on Iran](https://wallstreetcn.com/articles/3789384) ⭐️ 7.0/10

The US and Israel launched a new wave of airstrikes on Iran early on Jan. 2 local time, with strikes reported near the Pickaxe Mountain nuclear site by Natanz and on the supreme leader's bunker; an Israeli source said the operation is expected to last three to seven days. Iran said its forces fired missiles at US and Israeli targets in response.

rss · 华尔街见闻 · Jan 1, 22:56

**「Background」** The US and Israel have been at war with Iran since Feb. 28, 2026, and a US official described this new campaign as a restart of Operation Epic Fury, the air campaign that began that day.

**「Impact」** Oil importers and shipping firms face heightened risk because the fighting threatens the Strait of Hormuz, a major energy-trade chokepoint that has been largely blocked since the war began.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Iran_war">2026 Iran war - Wikipedia</a></li>
<li><a href="https://www.war.gov/Topics/Operation-Epic-Fury/">Operation Epic Fury | U.S. Department of War</a></li>
<li><a href="https://aerospaceglobalnews.com/news/operation-epic-fury-us-israel-air-campaign-iran/">Operation Epic Fury: How the US &amp; Israeli attack on Iran unfolded</a></li>
<li><a href="https://en.wikipedia.org/wiki/2026_Strait_of_Hormuz_crisis">2026 Strait of Hormuz crisis - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#geopolitics`, `#Iran`, `#Middle East conflict`, `#energy markets`, `#oil`

---

<a id="item-finance-news-7"></a>
### [Incoming House Speaker Jeffries Calls for Pause on Advanced AI Models](https://wallstreetcn.com/articles/3789381) ⭐️ 7.0/10

In a Financial Times interview published Friday, incoming House Speaker Hakeem Jeffries urged AI companies to pause development of advanced models until safety is put first, a personal appeal rather than a binding ban. He said he is monitoring "AI bubble" risks as Democrats take control of Congress this Sunday and advance AI oversight plans.

rss · 华尔街见闻 · Jan 1, 20:13

**「Background」** The call follows a non-binding, 10-point "AI Bill of Rights" that Jeffries and other House Democratic leaders released in December 2026, which included a proposal for government review before frontier models are deployed \(tool-1-2, tool-1-3\). It also comes ahead of a Feb. 9 House Energy and Commerce Committee hearing at which the CEOs of Anthropic, OpenAI, Alphabet, Meta and SpaceX are due to testify on AI safety \(tool-2-1, tool-2-3\).

<details><summary>References</summary>
<ul>
<li><a href="https://huggingnews.com/us-politics/jeffries-ai-plan-would-give-local-communities-right-to-reject-data-cente-0bc005ec">Jeffries AI Plan Would Give Local Communities Right ... | HuggingNews</a></li>
<li><a href="https://www.techtimes.com/articles/332682/20261217/ai-bill-rights-jeffries-seeks-ai-companion-ban-minors-names-no-age-check-method.htm">AI Bill of Rights : Jeffries Seeks AI Companion Ban for Minors but...</a></li>
<li><a href="https://www.axios.com/2026/12/29/ai-anthropic-amodei-altman-musk-meta-hearing">Amodei, Altman, Musk and Zuckerberg to testify to Congress in...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-29/musk-altman-pichai-and-amodei-to-sit-for-house-ai-hearing">Tech CEOs Including Musk, Altman, Pichai to Testify at US House AI ...</a></li>

</ul>
</details>

**Tags**: `#人工智能监管`, `#美国国会`, `#科技巨头`, `#AI泡沫`, `#数据中心`

---

<a id="item-finance-news-8"></a>
### [Meta to Lease Most of Crux AI's 2027 TPU Capacity; Nvidia Order Impact Unclear](https://wallstreetcn.com/articles/3789380) ⭐️ 7.0/10

Meta has agreed to rent most of the 2027 TPU capacity held by Crux AI, a Google- and Blackstone-backed joint venture; Bloomberg previously reported the deal could cover about 375 megawatts over five years and be worth tens of billions of dollars. Public information does not show that Meta has canceled, cut, or delayed Nvidia GPU orders because of the rental.

rss · 华尔街见闻 · Jan 1, 18:11

**「Background」** In February 2026 Nvidia announced a multi-year, multi-generation partnership under which Meta would deploy millions of Blackwell and Rubin GPUs. TPU leasing is a separate supply route, and the source cautions that reported Google deals, including discussions not yet finalized, cannot be summed or converted into reduced Nvidia orders.

**「Impact」** If Google's TPU leases capture new AI computing budgets rather than replace existing GPU purchases, they could still give large buyers like Meta more bargaining power and gradually erode Nvidia's dominance in AI infrastructure.

**Tags**: `#AI chips`, `#Meta`, `#Nvidia`, `#Google TPU`, `#AI infrastructure`

---

<a id="item-finance-news-9"></a>
### [OpenAI Reports $13.5 Billion Q3 Operating Loss, Still Targets 2027 IPO](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 7.0/10

OpenAI reported a $13.5 billion third-quarter operating loss, including stock-based compensation, exceeding Anthropic's cumulative operating losses since 2021, and still plans to list in the first half of 2027, the Financial Times reported.

telegram · zaihuapd · Jan 1, 04:56

**「Background」** The figures are media-reported and have not been confirmed in audited filings; OpenAI confidentially submitted IPO paperwork in June 2026. For comparison, Anthropic posted a $567 million operating loss on nearly $17 billion in revenue in the same quarter, while OpenAI's revenue was about $10 billion.

**Tags**: `#OpenAI`, `#IPO`, `#AI industry`, `#corporate losses`, `#Anthropic`

---

<a id="item-finance-news-10"></a>
### [BYD's 2026 vehicle sales hit record as overseas sales jump 76.5%](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

BYD reported 2026 vehicle sales of 4,605,774, up 0.073% from 2025 and a new record, while overseas sales of passenger vehicles and pickups rose 76.5% to 1,852,552. December sales climbed 15.1% to 483,860.

telegram · zaihuapd · Jan 1, 11:44

**「Background」** BYD had raised its 2026 overseas sales target from 1.3 million to 1.8 million vehicles, and its final overseas total was slightly above that goal.

**Tags**: `#BYD`, `#electric vehicles`, `#vehicle sales`, `#overseas expansion`, `#China auto market`

---
{% endraw %}
