---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

{% raw %}
> From 126 items, 31 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7 ships security fixes and starts post-quantum response](#item-tech-news-1) ⭐️ 8.0/10
2. [Official Ansible Galaxy Registry Breached; Verify Collections Since Dec. 7](#item-tech-news-2) ⭐️ 8.0/10
3. [Starlink Terminal Hack Draws Reported Same-Day SpaceX Fix](#item-tech-news-3) ⭐️ 8.0/10
4. [Linux man-pages project no longer maintained for lack of funding](#item-tech-news-4) ⭐️ 7.0/10
5. [Claymation: Browser-Based Clay Sculpting and Stop-Motion Animation in Three.js](#item-tech-news-5) ⭐️ 7.0/10
6. [DeepSeek Engineer Essay Spurs Debate on Translation and Open Models](#item-tech-news-6) ⭐️ 7.0/10
7. [China Warns of Trojan Targeting Windows AI Development Environments](#item-tech-news-7) ⭐️ 7.0/10
8. [China Submits First Dedicated AI Law Draft to NPC for Initial Review](#item-tech-news-8) ⭐️ 7.0/10
9. [Critical Cacti flaw allows admin account creation under certain nginx setups](#item-tech-news-9) ⭐️ 7.0/10
10. [Google Prototypes Rust Rewrite of Chrome's Top Interface](#item-tech-news-10) ⭐️ 7.0/10
11. [Moore Threads unveils Kuae 3.0 100,000-GPU cluster, claims 10T+ parameter training](#item-tech-news-11) ⭐️ 7.0/10

**Technology Blog**
1. [Serving MAGI-2 Joint Video-Audio MoE Diffusion on vLLM-Omni](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0: Faster, More Reliable Asynchronous RL Training](#item-tech-blog-2) ⭐️ 8.0/10
3. [Agent Sprite Forge: Trending Repo for Agent-Generated 2D Game Art](#item-tech-blog-3) ⭐️ 2.0/10
4. [agent-wechat: Rust WeChat Client Alternative for Desktop, CLI, API and AI Agents](#item-tech-blog-4) ⭐️ 2.0/10
5. [NVIDIA/warp: GPU Simulation Framework Trending on GitHub](#item-tech-blog-5) ⭐️ 2.0/10
6. [google/or-tools: GitHub Trending Metadata Only](#item-tech-blog-6) ⭐️ 2.0/10
7. [Moltskin-Browser: anti-detect patched Chromium for AI agents](#item-tech-blog-7) ⭐️ 2.0/10
8. [MinerU: Turning complex documents into LLM-ready markdown](#item-tech-blog-8) ⭐️ 2.0/10
9. [Horizon: A Personal AI News Radar on GitHub Trending](#item-tech-blog-9) ⭐️ 1.0/10
10. [Decepticon: A Trending Python Autonomous Hacking Agent Repository](#item-tech-blog-10) ⭐️ 1.0/10
11. [lusor-ai/lusor: Cloud Device Access for Mobile Agents](#item-tech-blog-11) ⭐️ 1.0/10
12. [Agent-Reach: One CLI for AI Agents to Read Social Platforms](#item-tech-blog-12) ⭐️ 1.0/10

**Financial News**
1. [Trump Says U.S. Struck Havana Military Sites as Cuba Cuts Ties](#item-finance-news-1) ⭐️ 9.0/10
2. [Shanghai Sets 2028 AI Industry Target and Ten-Trillion-Parameter Model Goal](#item-finance-news-2) ⭐️ 8.0/10
3. [OpenAI Faces $44 Billion 2027 Revenue Gap at November Pace](#item-finance-news-3) ⭐️ 8.0/10
4. [Anthropic reportedly to lease Texas data center directly in $5.2 billion deal](#item-finance-news-4) ⭐️ 8.0/10
5. [Christmas cyberattacks hit banks in at least 10 countries as China's corporate payment links are breached](#item-finance-news-5) ⭐️ 8.0/10
6. [Ant Lingbo closes 6 billion yuan Series A at three different valuations](#item-finance-news-6) ⭐️ 7.0/10
7. [Barclays: Anthropic's compute spending to reach $1.17 per $1 of revenue](#item-finance-news-7) ⭐️ 7.0/10
8. [Gold Set for Worst Year in Over a Decade as Stock-Market Link Grows](#item-finance-news-8) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 ships security fixes and starts post-quantum response](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 has been released with what the project calls an unprecedented number of bug fixes, some with security impact; the notes say more changes were committed in the 2.5 months since 10.6 than in all of 2025. The release also begins OpenSSH's response to growing uncertainty about classical cryptography, especially finite-field and elliptic-curve cryptography in 256-bit prime fields, which the project describes as an initial step.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** Post-quantum cryptography refers to public-key algorithms that are currently thought, but not proven, to resist attacks by quantum computers. The concern is distinct from ordinary implementation bugs because it affects the underlying classical finite-field and elliptic-curve algorithms themselves.

**「Impact」** Because the release notes describe the post-quantum work as an initial response, 10.7 does not by itself remove reliance on classical finite-field or 256-bit elliptic-curve cryptography; operators should treat it as a first step and track later releases.

**「Community discussion」** One commenter welcomed leaving compression behind at this layer as a separation-of-concerns and cryptographic-surface improvement. Others asked whether moving back to ECDSA revives nonce-reuse concerns—one suggested Linux's improved boot-time urandom initialization makes that less likely—and whether a minimal modern OpenSSH subset exists for small deployments.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/release- 10 . 7</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#security`, `#post-quantum cryptography`, `#open source`, `#release`

---

<a id="item-tech-news-2"></a>
### [Official Ansible Galaxy Registry Breached; Verify Collections Since Dec. 7](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy, the widely used official registry for Ansible content, suffered a security breach that is being treated as a supply-chain incident. Organizations that downloaded collections from Galaxy since December 7—directly or through a mirror or cache—should verify their integrity. The concern is that collections obtained through the compromised registry may no longer be trustworthy.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the official registry for Ansible collections and roles. Lava's report says it discovered on December 26, 2026 that an attacker exploited a zero-day to compromise Galaxy's production infrastructure and reported it to Red Hat Product Security the same day, after which Galaxy was taken offline. Red Hat's CVE-2026-130644 entry says RHEL's ansible-core in AppStream is affected when a user or automated process installs a collection from an untrusted or compromised source, while collections installed from trusted, verified sources are not affected.

**「Impact」** Organizations should audit installed collections, caches, and mirrors populated since December 7, since the integrity warning covers indirect sources as well as direct downloads. Galaxy's outage also means automated installs and updates that depend on the registry are unavailable until service is restored.

**「Community Discussion」** Commenters focused on practical auditing: andreashaerter cross-posted instructions to the Ansible forum for listing installed collections and roles, their versions, paths, sources, and dates, while frostbyte64 argued that package-manager repositories are currently the highest-risk targets. bognition described AI-assisted attacks as a new dimension that circumvents older protections, and devsda said the incident prompted plans to reduce exposed self-hosted services behind a VPN.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-130644">CVE-2026-130644 - Red Hat Customer Portal</a></li>
<li><a href="https://securityboulevard.com/2026/12/lava-uncovers-major-breach-of-ansibles-official-registry-raising-software-supply-chain-risks/">Lava Uncovers Major Breach of Ansible’s Official Registry ...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://csoh.org/breaches/ansible-galaxy.html">Ansible Galaxy 2026 Breach Kill Chain - CSOH</a></li>
<li><a href="https://www.wirebyte.co.in/tech/ansible-galaxy-breached-via-zero-day-red-hat-confirms-supply-chain-risk/">Ansible Galaxy Breached via Zero-Day, Red Hat Confirms Supply ...</a></li>

</ul>
</details>

**Tags**: `#supply-chain security`, `#Ansible Galaxy`, `#open-source infrastructure`, `#package registry security`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [Starlink Terminal Hack Draws Reported Same-Day SpaceX Fix](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

At 40C3, researchers presented a security talk on hacking the Starlink User Terminal; according to commenters summarizing the recording, SpaceX fixed the affected TFTP daemon the same calendar day, paid $100,000, and brought two students to Redmond to help harden the rest of the stack with PAC, MDWE, and seccomp. Those vendor-response details are community reports from the discussion, not independently confirmed in the supplied material.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** The terminal is a gateway into the wider Starlink system: the researchers described it as “probably the first entry point into the entire Starlink ecosystem.” Their talk abstract claims the first remote full-chain exploit against the terminal that requires only local-network access and no physical access, defeating protections SpaceX had implemented; previous attacks described by the speakers had required invasive physical access.

**「Community Discussion」** Commenters praised the reported response, with one contrasting the same-day TFTP fix, $100,000 payment, and Redmond hardening work with typical IoT and router vendors that might not reply until nine months later. Another commenter noted the TFTP fix is discussed around 34:30 in the recording, while a third asked why the researchers reported to SpaceX rather than Ukraine.

<details><summary>References</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey: Hacking the Starlink User Terminal - 40C3</a></li>
<li><a href="https://www.heise.de/en/news/40C3-Researchers-demonstrate-root-access-to-Starlink-user-terminal-11572731.html">40C3: Researchers demonstrate root access to Starlink user ...</a></li>
<li><a href="https://fahrplan.events.ccc.de/congress/2026/fahrplan/speaker/HRDBRKP">0x6fe1be2 - 40C3 - fahrplan.events.ccc.de</a></li>

</ul>
</details>

**Tags**: `#security`, `#Starlink`, `#embedded systems`, `#vulnerability disclosure`, `#hardware hacking`

---

<a id="item-tech-news-4"></a>
### [Linux man-pages project no longer maintained for lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

The Linux man-pages project is no longer maintained because of a lack of funding, according to the Hacker News submission. The project publishes manual pages used as reference documentation across Linux systems. The item provides the announcement and community reaction but no full maintainer statement or plan for resuming maintenance.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** The Linux man-pages project was maintained by Michael Kerrisk from 2004 to 2021, after which he handed it over, according to discussion of the announcement. A report on the announcement says Alejandro Colomar then maintained it for two years under an agreement with corporate sponsors and is stopping work on both man-pages and the shadow project “temporarily and indefinitely” because the money no longer covers the job.

**「Impact」** Existing man pages remain available, including the HTML renderings at man7.org, but the project will not provide ongoing upstream updates; fixes and documentation for new interfaces would need to come from downstream contributors or a future maintainer.

**「Community discussion」** Commenters debated whether AI can replace documentation work: one said technical-writing roles have been hit hardest and that teams already claim “AI can do this,” while another reported that a Claude-assisted documentation project produced useful material mixed with over-explanation and descriptions of bugs as features and needed more human guidance than the features it documented. Others focused on the loss of expertise, recalling Michael Kerrisk’s long stewardship of the project and calling his departure a major loss.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/man-pages-dies-of-a-funding-model-not-neglect">Man-pages dies of a funding model, not neglect | StartupHub.ai</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#open-source maintenance`, `#technical documentation`, `#funding sustainability`, `#man-pages`

---

<a id="item-tech-news-5"></a>
### [Claymation: Browser-Based Clay Sculpting and Stop-Motion Animation in Three.js](https://github.com/fournarin/claymation) ⭐️ 7.0/10

Claymation is an open-source Three.js project that lets users draw, sculpt, and animate clay-like figures directly in the browser, with a custom clay interface, procedural surface marks, and compact 24-bit x/y coordinate packing. The project drew a 720-point, 121-comment Hacker News discussion focused on its playful UX and implementation.

hackernews · \_doctor\_love · Dec 28, 16:52 · [Discussion](https://news.ycombinator.com/item?id=51090336)

**「Background」** According to its project pages, Claymation also ships as a skill for coding agents such as Claude Code, Codex, and Cursor. In that workflow, a user describes a scene, and the agent writes it in Three.js, animates it at twelve poses per second, and renders an MP4; the project says every shape is made in code, with no downloaded models or video AI.

**「Impact」** For developers, the kit offers a code-generated route to clay-style stop-motion video: scenes are written as Three.js code and rendered as MP4 without downloaded 3D models or video-generation AI. That makes the scene reviewable and editable as source code rather than as bundled assets.

**「Community discussion」** Commenters called the clay-drawing interface delightful; one parent reported that kids enjoyed it and then played with physical clay, while another found an uncanny quality in the too-perfect frames and said the result reads more like clay-styled stop motion than usual claymation. A technical commenter flagged that recipe.js calls pair\(p\[2\], 0\) for surface marks, wasting 12 bits per sample in a format that packs x/y coordinates into 24-bit pairs.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/fournarin/claymation">GitHub - fournarin / claymation : Draw something and it comes alive in...</a></li>
<li><a href="https://fournarin.github.io/claymation/">claymation : draw something and it comes alive in clay</a></li>
<li><a href="https://threejsamples.com/skills/claymation">claymation : a three . js skill for Claude Code and Codex · threejsamples</a></li>
<li><a href="https://github.com/fournarin/claymation">GitHub - fournarin / claymation : Draw something and it comes alive in...</a></li>
<li><a href="https://fournarin.github.io/claymation/">claymation : draw something and it comes alive in clay</a></li>

</ul>
</details>

**Tags**: `#Three.js`, `#WebGL`, `#creative coding`, `#3D graphics`, `#open source`

---

<a id="item-tech-news-6"></a>
### [DeepSeek Engineer Essay Spurs Debate on Translation and Open Models](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

A translated first-person essay on the mindset of a DeepSeek engineer is circulating on Hacker News, where discussion has focused on open models, translation accuracy, and the geopolitical framing of AI work. The item supplied here contains no essay text, so the essay's specific claims could not be verified beyond the linked translation and commenters' quotations.

hackernews · airhangerf15 · Dec 28, 19:51 · [Discussion](https://news.ycombinator.com/item?id=51093131)

**「Background」** The essay is attributed to DeepSeek engineer Liu Shengyu and is described in a summary of the piece as reflecting on the China-US AI race, the future of humanity, and a summer that already feels like a lost golden age. A separate account says the original was posted on his personal WeChat account in mid-September 2026, passed 100,000 reads, topped Zhihu's hot list, and was translated into English and Japanese.

**「Community discussion」** Commenters disputed the translation, with one arguing that the original Chinese calls the "golden age" an illusion rather than something the author almost believed, and another calling the linked translation opinionated and posting a more literal Gemini version. Others focused on geopolitics and open models, with one reader saying the essay reads like a frontline soldier awaiting U.S. forces and another arguing that capable local open models would reduce reliance on large data centers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer">Inside the Mind of a DeepSeek Engineer - by Fred Gao</a></li>
<li><a href="https://breezedong.substack.com/p/the-engineer-who-is-automating-his">DeepSeek Engineer&#x27;s Viral Essay on AI, Grief and Work</a></li>

</ul>
</details>

**Tags**: `#DeepSeek`, `#AI industry`, `#open-source models`, `#engineering culture`, `#translation`

---

<a id="item-tech-news-7"></a>
### [China Warns of Trojan Targeting Windows AI Development Environments](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

China's National Computer Virus Emergency Response Center and partner agencies said they found a trojan targeting Windows-based AI development environments in networks in China. According to the advisory, the malware disguises itself as a Windows system service, uses delayed sleep and anti-debugging techniques to evade detection, and can run seven mining programs across more than 30 cryptocurrencies. It also steals login credentials saved by AI coding assistants including Claude Code and Cursor IDE, messaging apps such as Telegram and Discord, and 18 browsers, with the report warning of possible sensitive-data leaks and financial loss. The supplied account gives no indicators of compromise or remediation steps, and the finding was not independently corroborated.

telegram · zaihuapd · Dec 28, 06:00

**「Background」** Windows services can run continuously in the background without a visible window, and AI coding assistants and chat clients typically store reusable login tokens on the local machine. A service-level trojan that persists on a developer's Windows system can therefore both consume local CPU and GPU resources and collect several sets of credentials from one host.

**「Impact」** For Windows developers using these tools, an infection could expose the credentials saved in AI assistants, messaging apps, and browsers at once. Because the report provides no indicators of compromise or removal guidance, confirming exposure and rotating affected credentials would depend on separate endpoint investigation.

**Tags**: `#security`, `#malware`, `#ai-developer-tools`, `#credential-theft`, `#windows`

---

<a id="item-tech-news-8"></a>
### [China Submits First Dedicated AI Law Draft to NPC for Initial Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

China's first dedicated artificial intelligence law draft was submitted on December 28 to the 14th NPC Standing Committee's 26th session for initial review. The draft contains 6 chapters and 81 articles covering AI development, governance, and international cooperation, while leaving institutional room for sector-specific applications. It calls for coordinating development and safety, establishing an AI coordination mechanism, building a full-lifecycle safety risk prevention system, and adopting tiered, classified governance with a dynamically adaptive regulatory system. The draft also specifies legal liability for failing to perform safety duties that create safety risks or serious consequences.

telegram · zaihuapd · Dec 28, 08:18

**「Background」** The text remains a draft at first reading rather than an enacted statute, so the governance mechanisms and liabilities it describes are proposals that can still change before taking effect.

**「Impact」** If enacted as described, organizations covered by the law would face classified, lifecycle-based safety obligations and potential legal liability for safety failures, while sector-specific rules would still need to be filled in. The first-reading report gives no concrete obligations, effective dates, or penalty levels, so compliance planning will depend on later text.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.eastmoney.com/a/202612283965427194.html">人 工 智 能 法 草 案 提请 全 国 人 大 常 委 会 会 议初次审议 _ 东方财富网</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#AI governance`, `#China AI policy`, `#legislation`, `#AI safety`

---

<a id="item-tech-news-9"></a>
### [Critical Cacti flaw allows admin account creation under certain nginx setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti versions 1.2.0 through 1.2.31 are affected by a critical vulnerability that lets unauthenticated attackers create a permanent administrator account when nginx hands requests to PHP-FPM without first checking whether the requested file exists. The flaw is tracked as GHSA-qpc4-4j9q-wc9g and rated 9.8, and no fixed release is available. Public proof-of-concept code exists, but no attacks have been confirmed and no CVE has been assigned. Researchers reproduced the issue in a lab and identified three configurations that block the attack.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** In affected deployments, nginx forwards requests under a PHP location to PHP-FPM without first checking that the requested file exists, so requests for nonexistent files can still be passed to PHP. A secondary report dates the GitHub advisory GHSA-qpc4-4j9q-wc9g to December 27, 2026.

**「Impact」** Operators of affected Cacti installations should restrict access to the service, add a file-existence check to the PHP location, or set cgi.fix\_pathinfo=0, and should review administrator accounts and SNMP strings for unauthorized changes.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>

</ul>
</details>

**Tags**: `#Cacti`, `#security vulnerability`, `#nginx`, `#PHP-FPM`, `#open source`

---

<a id="item-tech-news-10"></a>
### [Google Prototypes Rust Rewrite of Chrome's Top Interface](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

Google engineers are prototyping a Rust rewrite of Chrome's tabs, address bar, and toolbar; two independent Rust interface prototypes have appeared in public Chromium code review, one submitted on December 18, and neither has been merged into the browser. The prototypes target Windows, macOS, Linux, and ChromeOS, and the toolbar prototype is disabled by default. Early testing showed that the new-tab page appears roughly 13–14 ms slower at startup, and the rewrite does not involve Blink or V8. Google is also exploring an HTML, CSS, and TypeScript implementation of the top-level interface.

telegram · zaihuapd · Dec 29, 01:11

**「Background」** Chrome's top-level interface—its tabs, address bar, and toolbar—is a separate layer from the engine and JavaScript runtime that render web pages. The source notes that this Rust work does not touch Blink or V8, meaning it concerns the browser's own interface code rather than how websites are rendered.

**「Impact」** Chrome users see no change yet, since the Rust prototypes are unmerged and the toolbar prototype is off by default. For Chromium developers, the reported 13–14 ms new-tab startup slowdown is a measured cost that would need to be addressed before any Rust-based interface could replace the existing implementation.

**Tags**: `#Rust`, `#Chromium`, `#Chrome UI`, `#Web-based UI`, `#Browser engineering`

---

<a id="item-tech-news-11"></a>
### [Moore Threads unveils Kuae 3.0 100,000-GPU cluster, claims 10T+ parameter training](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

At its MUSA Developer Conference 2026 on December 29, Moore Threads announced Kuae 3.0, a 100,000-GPU supercomputing cluster that it says can support AI training at more than 10 trillion parameters. The company lists 240 EFLOPS of AI compute, 25 PB of system memory and 350 PB of storage, using what it calls a 100,000-GPU single liquid-cooled supernode design. Moore Threads also claims more than 95% operating stability and 185 MW system power, and launched a training suite that includes KUAE Insight diagnostics and SimuMax performance simulation, with support for common reinforcement-learning frameworks. The figures remain vendor claims, with no independent benchmarks or deployment details provided.

telegram · zaihuapd · Dec 29, 04:22

**「Background」** Kuae is Moore Threads' AI computing cluster line, and the 3.0 design scales a single liquid-cooled supernode to 100,000 GPUs. At that scale, diagnostics and performance simulation are intended to help operators identify failing components and predict training throughput before committing to long runs across the whole system.

**「Impact」** For organizations evaluating domestic Chinese AI infrastructure, the announcement sets a concrete target of 10T+ parameter training at 240 EFLOPS, but the lack of interconnect specifications, precision definitions, independent throughput measurements and named customer deployments means the system cannot yet be compared directly with alternatives. Buyers would also need details of which reinforcement-learning frameworks and libraries the new training suite actually supports.

**Tags**: `#AI infrastructure`, `#GPU clusters`, `#Moore Threads`, `#AI training`, `#China tech`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Serving MAGI-2 Joint Video-Audio MoE Diffusion on vLLM-Omni](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Sand.ai’s MAGI-2 is a 482B-parameter diffusion transformer that denoises video and stereo audio jointly. Its 36 middle layers use 16 routing heads, each selecting eight of 256 experts, creating huge routed-weight and long-sequence attention costs.

**「Solution」** vLLM-Omni’s day-0 integration shards experts by routing head: with eight-way Ulysses, each worker owns two heads and their 512 experts, while two all-to-all exchanges move one 512-element vector per head per token in each direction. FlashInfer groups rows by expert and batches the matmuls. On eight B300s with the same ten-second 1280×720 prompt, switching FlashInfer routed experts from BF16 to NVFP4 reduced the highest peak GPU allocation from 173.42 to 89.41 GiB \(48.4%, or 84.01 GiB\) while generation time moved only from 113.36 to 111.58 seconds. The author warns this was one run per configuration, so the 1.78-second gain is not established as repeatable; RGB mean absolute error rose from 1.44 with FlashInfer BF16 to 7.23 with NVFP4 on a 0–255 scale, with audio quality and lip sync unscored. Sol-Attn attacks attention separately, using 64-token block summaries while keeping audio, text and reference blocks dense; it reached 3.55× and 3.31× speedups at 93,795 tokens on RTX PRO 6000 and RTX 5090, but only at operator level on synthetic inputs, while B300 video runs used dense attention. B200 profiling also showed that raising resident layers from 8 to 22 cut per-step weight traffic 43.6% but saved just 0.9% of the 40-layer pass in a three-step trace.

**「Takeaway」** The integration shows how head-sharded routing makes a 482B joint video-audio MoE practical, while showing that memory and latency gains remain coupled to output changes and configuration-specific tradeoffs that need broader validation.

**Tags**: `#MoE diffusion`, `#inference optimization`, `#quantization`, `#distributed inference`, `#vLLM-Omni`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0: Faster, More Reliable Asynchronous RL Training](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** RL training must continually push updated policy weights to rollout engines and schedule long generations, and scaling models and clusters makes synchronization, scheduling, consistency, and fault recovery harder.

**「Solution」** vime v0.4.0 distributes fully asynchronous rollout across Ray nodes, using on-demand workers and a global scheduler to batch completed sample groups, while PipelineRL keeps in-flight requests and KV caches alive across weight updates; on 2×16 NPUs with Qwen3.5-35B-A3B, the authors report rollout time per step dropping 15.15% and end-to-end throughput rising 19.22% to 6,648 tokens/s. For updates, vime integrates vLLM’s native Weight Transfer framework and adds sparse delta sync: Megatron workers compare shards bit for bit against a snapshot and send only changed values and indices; on Qwen3-30B-A3B, the authors report a 99.33% payload reduction \(56.87 to 0.38 GiB\) and 60.2% faster sync \(31.63 to 12.58 s\) after the initial sync, with outputs identical to a full checkpoint although transfers remain unpacked. Online speculative decoding trains DSpark or EAGLE3 drafts on actor features and pushes new weights to running engines, cutting rollout time 2.02× and full step time 1.21× with DSpark on 8 GPUs over 30 GRPO rounds, while an online draft retained acceptance that a frozen draft lost. Reliability and portability additions include Weight Checker and Trace Replay for train–rollout mismatches, request abort and checkpoint rollback, and native Ascend NPU support plus ROCm fixes.

**「Takeaway」** The release’s benchmarks suggest that co-designing rollout scheduling, sparse weight transfer, and online drafting can deliver substantial end-to-end gains rather than merely faster generation, while consistency tools aim to make those gains dependable across hardware.

**Tags**: `#asynchronous RL rollout`, `#sparse delta weight synchronization`, `#online speculative decoding`, `#train-rollout consistency`, `#vLLM`

---

<a id="item-tech-blog-3"></a>
### [Agent Sprite Forge: Trending Repo for Agent-Generated 2D Game Art](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 2.0/10

github · 0x0funky · Dec 29, 04:36

**「Background」** The source item is a daily GitHub trending listing for 0x0funky/agent-sprite-forge, a Python repository whose description claims it offers agent skills that turn a request into 2D game art: characters, moves, maps, and browser-playable games. The listing supplies only that promotional description and popularity counts, with no article, README detail, or implementation evidence to evaluate.

**「Solution」** The repository was listed at 11,251 total stars with 1,492 stars added that day. No design, architecture, model choice, prompt or skill format, output pipeline, test conditions, limitations, or performance results are provided in the supplied content, and there are no community comments. Consequently, the mechanism behind the claimed request-to-sprite workflow cannot be reconstructed or assessed from this listing alone.

**「Takeaway」** A strong one-day star gain indicates attention for agent-driven 2D game-asset generation, but without technical detail or evidence the listing supports no conclusion about how the tool works or whether it delivers on its claim.

**Tags**: `#GitHub trending`, `#AI agents`, `#2D game art`, `#metadata-only`

---

<a id="item-tech-blog-4"></a>
### [agent-wechat: Rust WeChat Client Alternative for Desktop, CLI, API and AI Agents](https://github.com/thisnick/agent-wechat) ⭐️ 2.0/10

github · thisnick · Dec 29, 04:36

**「Background」** The repository thisnick/agent-wechat presents itself in a single tagline as an open-source WeChat client alternative covering desktop, CLI, API, and AI agents \(OpenClaw\).

**「Solution」** As a daily GitHub trending entry, the source offers only that tagline plus metadata: the implementation language is Rust, the project lists 4,026 total stars with 841 gained in a day. No code walkthrough, architecture description, API design, tradeoff discussion, or first-hand engineering account accompanies the listing. Those star figures indicate attention on the trending page rather than verified capability, and there is no community discussion supplied to test the claims.

**「Takeaway」** For now the listing signals developer interest in a Rust-based WeChat client aimed at automation and AI agents, but it supplies no technical substance on which to base an evaluation.

**Tags**: `#open-source`, `#WeChat`, `#Rust`, `#GitHub trending`, `#metadata-only`

---

<a id="item-tech-blog-5"></a>
### [NVIDIA/warp: GPU Simulation Framework Trending on GitHub](https://github.com/NVIDIA/warp) ⭐️ 2.0/10

github · NVIDIA · Dec 29, 04:36

**「Background」** NVIDIA/warp appeared as a daily GitHub trending entry, where a one-line description and star counts are all the listing provides. For a technical reader, the open question is whether the project behind those numbers is worth investigating further.

**「Solution」** The repository is described as a Python framework for GPU-accelerated simulation, robotics, and machine learning. The listing shows 8,784 total stars and 680 stars gained that day, with Python as the primary language. Beyond that, the entry contains no explanation of the framework's design, no code samples, benchmarks, or discussion of engineering tradeoffs, and no community comments were available. The daily star gain reflects visibility on the trending page rather than any demonstrated technical merit.

**「Takeaway」** A trending placement establishes that NVIDIA/warp exists and is attracting attention, but the listing alone offers nothing transferable about how the framework works or where it fits technically; that evaluation has to come from the repository itself.

**Tags**: `#GPU simulation`, `#Python framework`, `#GitHub trending`, `#metadata-only`, `#robotics`

---

<a id="item-tech-blog-6"></a>
### [google/or-tools: GitHub Trending Metadata Only](https://github.com/google/or-tools) ⭐️ 2.0/10

github · google · Dec 29, 04:36

**「Background」** The item is a daily GitHub trending listing entry for google/or-tools, a C++ repository described only as "Google's Operations Research tools." It contains no article text, technical explanation, or evidence to evaluate beyond that one-line description and its popularity signals.

**「Solution」** The only concrete data supplied is repository metadata: the C++ implementation language, 16,637 total stars, and 605 stars gained that day. Because the entry offers no account of the project's mechanisms, design choices, benchmarks, or use cases, there is no technical approach to reconstruct or assess.

**「Takeaway」** This listing signals popularity and language only, not technical merit; any judgment about google/or-tools would require consulting the repository itself.

**Tags**: `#operations-research`, `#open-source`, `#github-trending`, `#cpp`

---

<a id="item-tech-blog-7"></a>
### [Moltskin-Browser: anti-detect patched Chromium for AI agents](https://github.com/yushui2022/Moltskin-Browser) ⭐️ 2.0/10

github · yushui2022 · Dec 29, 04:36

**「Background」** The repository yushui2022/Moltskin-Browser appeared on GitHub's daily trending list, described as an open-source anti-detect fingerprint browser built on patched Chromium. Its stated feature set is isolated profiles, proxies, and a local runtime for AI agents such as Claude, GPT/Codex, Antigravity, and MCP, suggesting a browser environment meant to present separate identities while hosting agent workloads.

**「Solution」** Beyond that one-line description, the listing supplies only repository metadata: Python as the programming language, roughly 1,808 total stars, and 532 stars gained that day. It contains no account of how Chromium is patched, how profile isolation is enforced, how proxy routing or fingerprint consistency is handled, what tradeoffs are accepted, or any measured results. Star counts and a trending placement are popularity signals rather than technical evidence, and no community comments are available to supplement the claims. As presented, the description's assertions about isolation and agent support remain unverified marketing statements from the project itself, so a reader cannot assess its architecture, robustness, or fitness for a given use case from this entry alone.

**「Takeaway」** The listing indicates visible interest in combining anti-detect browser isolation with local AI agent runtimes, but without documentation, code-level detail, or independent evaluation it supports no technical conclusions beyond the project's own description.

**Tags**: `#github-trending`, `#fingerprint-browser`, `#chromium`, `#browser-automation`, `#ai-agents`

---

<a id="item-tech-blog-8"></a>
### [MinerU: Turning complex documents into LLM-ready markdown](https://github.com/opendatalab/MinerU) ⭐️ 2.0/10

github · opendatalab · Dec 29, 04:36

**「Background」** PDFs and Office documents remain awkward inputs for LLM and agent pipelines, which typically work best on clean, structured text. MinerU, a Python repository from opendatalab, appeared on GitHub's daily trending list as a tool aimed at that conversion problem.

**「Solution」** The repository's description states that it transforms complex documents such as PDFs and Office files into LLM-ready markdown or JSON for agentic workflows, positioning it as a preprocessing layer rather than a model or agent framework. The trending listing records 88,525 total stars and 1,071 stars gained that day, indicating substantial and current community interest. However, the listing contains only this one-line description and the popularity metrics: it provides no implementation details, parsing techniques, benchmarks, accuracy figures, comparisons against alternatives, or discussion of tradeoffs. Readers therefore cannot judge from this source how well the conversion handles tables, formulas, multi-column layouts, or scanned pages, nor how it differs technically from related document-parsing tools.

**「Takeaway」** The listing shows strong community traction for document-to-markdown tooling in LLM pipelines, but the source itself offers only a description and star counts, so the repository's actual capabilities would need to be assessed from its documentation and code.

**Tags**: `#document parsing`, `#PDF conversion`, `#LLM workflows`, `#GitHub trending`

---

<a id="item-tech-blog-9"></a>
### [Horizon: A Personal AI News Radar on GitHub Trending](https://github.com/Thysrael/Horizon) ⭐️ 1.0/10

github · Thysrael · Dec 29, 04:36

**「Background」** Keeping up with fast-moving AI news means filtering a high volume of headlines for a small amount of relevant signal, a problem that increasingly attracts tooling built around AI-assisted curation.

**「Solution」** Thysrael/Horizon appeared on GitHub's daily trending list described as "your personal AI news radar," pitched as delivering "less noise, more signal" and framed as a radar built with AI; the repository is tagged as Python and had accumulated 22,886 stars, including 1,853 in a single day. Beyond that tagline and language label, the supplied listing contains no article body or documentation, so the ranking or summarization mechanism, news sources, architecture, setup requirements, and any accuracy or latency tradeoffs are all absent. The available evidence is therefore limited to popularity metrics, which show rapid attention but say nothing about how the radar actually selects or presents news.

**「Takeaway」** Horizon signals strong interest in AI-assisted news filtering, but without implementation details or evaluation, its star velocity reflects attention rather than demonstrated technical merit.

**Tags**: `#github-repository`, `#ai-news-aggregator`, `#metadata-only`, `#no-technical-content`

---

<a id="item-tech-blog-10"></a>
### [Decepticon: A Trending Python Autonomous Hacking Agent Repository](https://github.com/BitterSecurity/Decepticon) ⭐️ 1.0/10

github · BitterSecurity · Dec 29, 04:36

**「Background」** BitterSecurity's Decepticon appears on GitHub's daily trending list as a Python project described only as an "Autonomous Hacking Agent for Red Team." The listing gives no explanation of the problem it targets or the context in which it would be used.

**「Solution」** What is available is limited to surface metadata: the repository name, a one-line description, the implementation language, and popularity figures. At the time of the listing, the project showed 28,585 total stars and had gained 1,546 stars that day. Those numbers indicate strong attention, but they do not describe the agent's architecture, supported workflows, dependencies, evaluation results, or safety and operational constraints. No article text, implementation detail, benchmarks, tradeoffs, limitations, or community discussion accompanies the entry, so a technical reader cannot verify how the autonomous red-team capability works or whether the description is substantiated.

**「Takeaway」** A GitHub trending entry with large star counts signals visibility, not technical merit; Decepticon cannot be assessed as a security tool until its actual design, evidence, and limitations are available.

**Tags**: `#github-trending`, `#no-substantive-content`, `#security-tooling`, `#insufficient-evidence`

---

<a id="item-tech-blog-11"></a>
### [lusor-ai/lusor: Cloud Device Access for Mobile Agents](https://github.com/lusor-ai/lusor) ⭐️ 1.0/10

github · lusor-ai · Dec 29, 04:36

**「Background」** Running AI agents on real mobile hardware rather than a simulator is a common obstacle: physical iPhones and Android devices are hard to provision, scale, and keep available for automated workloads. The repository lusor-ai/lusor surfaces on GitHub's daily trending list with a tagline aimed squarely at that problem.

**「Solution」** The listing's entire technical claim is its one-line description: "Bring agents to mobile. Deploy real iPhones and Android devices in the cloud at scale." The project is tagged as TypeScript and has accumulated 2,740 total stars, including 920 in a single day. That is all the trending entry provides — no architecture, no explanation of how devices are virtualized, scheduled, or exposed to agents, no deployment model, no pricing, and no tradeoffs or benchmarks. The star velocity indicates a burst of attention, not demonstrated capability, so nothing in the listing shows whether the promise holds up.

**「Takeaway」** A trending entry like this reflects engagement metadata rather than technical substance, so the author's premise — scaling real mobile devices for agents in the cloud — remains an unverified marketing statement until the repository's actual contents are examined.

**Tags**: `#github-trending`, `#metadata-only`, `#mobile-agents`, `#no-technical-content`

---

<a id="item-tech-blog-12"></a>
### [Agent-Reach: One CLI for AI Agents to Read Social Platforms](https://github.com/Panniantong/Agent-Reach) ⭐️ 1.0/10

github · Panniantong · Dec 29, 04:36

**「Background」** The repository appears as a bare GitHub trending entry rather than a technical write-up, so the only stated motivation is the description's claim that AI agents lack "eyes to see the entire internet." Beyond that promotional framing, the listing offers no explanation of what problem the tool addresses in practice or how existing approaches fall short.

**「Solution」** According to its description, Agent-Reach is a Python CLI that lets an AI agent read and search Twitter, Reddit, YouTube, GitHub, Bilibili, and XiaoHongShu through a single command-line interface, with the author claiming "zero API fees." The repository reports 128,950 total stars and 2,232 stars gained in a day. The listing supplies no implementation details, supported workflows, rate-limit or access considerations, or evidence behind the zero-fee claim, and no community discussion is available to fill those gaps.

**「Takeaway」** On the strength of the listing alone, Agent-Reach is a widely starred CLI that proposes consolidating cross-platform social reading for AI agents without API fees; whether that works, and under what constraints, cannot be assessed from the available metadata.

**Tags**: `#github-trending`, `#ai-agents`, `#cli`, `#web-scraping`, `#promotional`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump Says U.S. Struck Havana Military Sites as Cuba Cuts Ties](https://wallstreetcn.com/articles/3789040) ⭐️ 9.0/10

President Trump said the U.S. military carried out a “precision strike” on Cuba on Dec. 28, destroying military facilities and a naval shipyard in Havana Harbor and what he described as offensive drone and missile programs, and that Washington did not plan another strike unless Cuba retaliated. Cuba’s president, Díaz-Canel, denied the weapons claims, said the strike injured one person at a facility in a densely populated area, and announced Cuba was severing diplomatic relations with the U.S.

rss · 华尔街见闻 · Dec 28, 11:27

**「Background」** The strike on Havana Harbor was the first U.S. military attack on Cuba since the 1961 Bay of Pigs invasion and formed part of a yearlong U.S. sanctions and de facto fuel blockade that forced Havana to ration fuel and impose planned blackouts.

**「Impact」** The White House suggested Havana could target U.S. liquefied natural gas \(LNG\) exports from the Gulf Coast, creating a potential retaliation risk for U.S. energy exporters.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_United_States_attack_on_Cuba">2026 United States attack on Cuba - Wikipedia</a></li>
<li><a href="https://www.politico.com/news/2026/12/28/trumps-cuba-strike-risk-u-s-energy-exports-01228439">Trump’s Cuba strikes expose risks to US oil and gas exports</a></li>

</ul>
</details>

**Tags**: `#US-Cuba conflict`, `#military strike`, `#sanctions`, `#market reaction`, `#energy crisis`

---

<a id="item-finance-news-2"></a>
### [Shanghai Sets 2028 AI Industry Target and Ten-Trillion-Parameter Model Goal](https://wallstreetcn.com/articles/3789099) ⭐️ 8.0/10

Shanghai's municipal government has issued an implementation plan that targets an AI industry scale of more than 850 billion yuan by 2028 and calls for developing a foundation model with 10 trillion parameters.

rss · 华尔街见闻 · Dec 29, 03:38

**「Background」** The plan is an update to Shanghai's December 2024 "Modeling Shanghai" initiative, which set out to build local computing clusters, data-supply systems, and foundation models to support its AI industry.

<details><summary>References</summary>
<ul>
<li><a href="https://www.shanghai.gov.cn/nw12344/20241227/670ecb743f954adfbc4fa60aaf3c688b.html">上海市人民政府办公厅印发《关于人工智能“模塑申城”的实施方案》的通...</a></li>

</ul>
</details>

**Tags**: `#人工智能`, `#产业政策`, `#上海`, `#算力基础设施`, `#具身智能`

---

<a id="item-finance-news-3"></a>
### [OpenAI Faces $44 Billion 2027 Revenue Gap at November Pace](https://wallstreetcn.com/articles/3789076) ⭐️ 8.0/10

OpenAI faces an approximately $44 billion shortfall against its $105 billion 2027 revenue target if its November growth pace persists, according to Financial Times and Wall Street Journal reports, intensifying scrutiny of a $1 trillion IPO valuation.

rss · 华尔街见闻 · Dec 29, 00:13

**「Background」** Closing the gap would require about 11% month-on-month growth for 12 straight months, but November's monthly growth was 3%, with annualized revenue at $50 billion.

**「Impact」** Investors are conditioning the $1 trillion valuation on proof that OpenAI can turn more than 1 billion users into revenue, not just on user growth.

**Tags**: `#OpenAI`, `#IPO`, `#AI行业`, `#融资与估值`, `#市场风险`

---

<a id="item-finance-news-4"></a>
### [Anthropic reportedly to lease Texas data center directly in $5.2 billion deal](https://wallstreetcn.com/articles/3789074) ⭐️ 8.0/10

Anthropic has reportedly agreed to take over a ten-year lease on Cipher Digital’s Barber Lake data center in Texas directly from the developer after Fluidstack’s initial ten-year lease expires, a contract expected to generate about $5.2 billion in revenue.

rss · 华尔街见闻 · Dec 28, 22:35

**「Background」** Cipher said in September that it had extended the Barber Lake lease to 20 years and raised total contracted revenue there from $3.8 billion to more than $9 billion, without naming the AI customer; The Information identified it as Anthropic.

**「Impact」** The deal is part of a broader shift in which AI labs contract directly with data-center owners, pushing Fluidstack—which leases facilities and supplies compute to Anthropic—to build its own data centers and take on more capital and construction risk.

<details><summary>References</summary>
<ul>
<li><a href="https://www.datacenterdynamics.com/en/news/cipher-extends-barber-lake-data-center-lease-commitments-to-20-years/">Cipher extends Barber Lake data center lease commitments to ...</a></li>

</ul>
</details>

**Tags**: `#AI基础设施`, `#数据中心`, `#Anthropic`, `#Fluidstack`, `#长期租约`

---

<a id="item-finance-news-5"></a>
### [Christmas cyberattacks hit banks in at least 10 countries as China's corporate payment links are breached](https://wallstreetcn.com/articles/3789060) ⭐️ 8.0/10

Over the three days around Christmas, banks and payment systems in at least 10 countries reported cyber incidents including data leaks and unauthorized transfers, according to a tally by crypto outlet Cointelegraph cited by Chinese media. In mainland China, several payment institutions' direct links to corporate banking systems were breached, with some companies reporting losses in the tens of millions of yuan, China Newsweek reported.

rss · 华尔街见闻 · Dec 28, 13:47

**「Background」** Bank-enterprise direct connection is a service letting companies send batch payment instructions to a bank straight from their in-house treasury or ERP software; investigators quoted by China Newsweek said the attacks came through corporate finance and office systems and payment-agency intermediaries, not bank core systems. Cybersecurity firm Group-IB reported that AI-driven attack activity against financial institutions rose to 54 in August–early December from 1 in the first half of the year.

**「Impact」** The breaches prompted some Chinese software vendors to tell customers to shut down servers used for bank payments and some state-owned banks to ask corporate clients to unplug their payment USB keys, while cybersecurity providers reported a jump in orders and security inquiries.

**Tags**: `#banking cybersecurity`, `#cyberattacks`, `#AI-enabled threats`, `#financial stability`, `#China payments`

---

<a id="item-finance-news-6"></a>
### [Ant Lingbo closes 6 billion yuan Series A at three different valuations](https://wallstreetcn.com/articles/3789101) ⭐️ 7.0/10

Ant Group's embodied-intelligence unit Ant Lingbo said on Dec 29 that it closed a 6 billion yuan Series A with more than 20 industrial and financial investors, with Ant Group investing again. The report's 全天候科技 account says the round was signed simultaneously in three tranches at valuations of 10 billion, 15 billion and 20 billion yuan, with investors able to contribute industrial resources allowed in at the lower valuations.

rss · 华尔街见闻 · Dec 29, 04:01

**「Background」** Ant Lingbo was set up in December 2024 with 100 million yuan of registered capital and is wholly owned by Ant Group; it develops foundation models intended as a general-purpose "brain" for robots of different shapes.

<details><summary>References</summary>
<ul>
<li><a href="https://www.lanjinger.com/d/1785728849068344025">独家｜ 蚂 蚁 灵 波 将开启独 立 融资_资讯-蓝鲸财经</a></li>

</ul>
</details>

**Tags**: `#具身智能`, `#融资`, `#蚂蚁集团`, `#人工智能`, `#估值`

---

<a id="item-finance-news-7"></a>
### [Barclays: Anthropic's compute spending to reach $1.17 per $1 of revenue](https://wallstreetcn.com/articles/3789090) ⭐️ 7.0/10

Barclays estimates Anthropic's compute spending will rise to $1.17 for every $1 of revenue in the first quarter of next year, from $0.99 in the fourth quarter.

rss · 华尔街见闻 · Dec 29, 04:00

**「Background」** About $26.3 billion of Anthropic's $33.2 billion in first-three-quarter revenue was usage-based and stoppable, while its $900.9 billion in compute and data-center commitments as of Sept. 30 is mostly payable whether capacity is used or not.

**「Impact」** Barclays projects cash consumption will continue through 2030, including $61.1 billion in 2027, and estimates 76% of the $166.1 billion in post-IPO funding will be used by the end of 2029.

**Tags**: `#Anthropic`, `#AI算力成本`, `#巴克莱`, `#现金流与估值`, `#AI行业竞争`

---

<a id="item-finance-news-8"></a>
### [Gold Set for Worst Year in Over a Decade as Stock-Market Link Grows](https://wallstreetcn.com/articles/3789078) ⭐️ 7.0/10

Gold is heading for its worst annual performance in more than a decade in 2026, down over 30% from a January record above $5,500 an ounce, as its link to the S&amp;P 500 surged: the correlation between the world's largest gold ETF and the index rose to about 0.41 from a 2005-2025 average of about 0.04, The Wall Street Journal reported.

rss · 华尔街见闻 · Dec 28, 23:59

**「Background」** Before the Iran war, traders expected the Federal Reserve to cut rates two to three times; by mid-March 2026, they were betting on rate hikes as higher oil prices threatened to lift inflation.

**「Impact」** Investors who use gold as a hedge against stock selloffs have received less protection: since September, gold fell on more than 70% of days when the S&amp;P 500 declined, compared with about half historically.

**Tags**: `#黄金`, `#美联储政策`, `#市场相关性`, `#大宗商品`, `#避险资产`

---
{% endraw %}
