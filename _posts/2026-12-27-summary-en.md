---
layout: default
title: "Horizon Summary: 2026-12-27 (EN)"
date: 2026-12-27
lang: en
---

{% raw %}
> From 55 items, 18 important content pieces were selected

---

**Technology News**
1. [Hackers Use AI to Breach Settlement Accounts at 50+ Chinese Payment Firms](#item-tech-news-1) ⭐️ 8.0/10
2. [Proxmox VE Flaw Lets Console-Permitted Container Users Gain Host Root](#item-tech-news-2) ⭐️ 7.0/10
3. [WSJ: North Korean hackers used U.S. AI tools to steal 1,400+ victims' files](#item-tech-news-3) ⭐️ 7.0/10
4. [Unverified GitHub project claims pure-Rust WeChat client](#item-tech-news-4) ⭐️ 7.0/10

**Technology Blog**
1. [kalil0321/reverse-api-engineer: Website-to-Typed-API-Client Tool](#item-tech-blog-1) ⭐️ 2.0/10
2. [thesysdev/openui: A Generative UI Standard Listing](#item-tech-blog-2) ⭐️ 2.0/10
3. [Alibaba open-code-review: hybrid pipeline and LLM agent](#item-tech-blog-3) ⭐️ 2.0/10
4. [google-gemini/demolab: Gemini Demo Skills, Prompts, and Scripts](#item-tech-blog-4) ⭐️ 2.0/10
5. [pi-web: TypeScript Web UI for the pi Coding Agent](#item-tech-blog-5) ⭐️ 2.0/10
6. [Horizon: AI-Powered News Radar on GitHub Trending](#item-tech-blog-6) ⭐️ 1.0/10
7. [agent-sprite-forge: 2D Game Art Agent Skills on GitHub](#item-tech-blog-7) ⭐️ 1.0/10
8. [Metadata-Only Trending Listing for an AI UI/UX Skill](#item-tech-blog-8) ⭐️ 1.0/10
9. [google/or-tools: A GitHub Trending Entry Without Technical Detail](#item-tech-blog-9) ⭐️ 1.0/10
10. [anthropics/claude-code-action Appears on GitHub Trending](#item-tech-blog-10) ⭐️ 1.0/10

**Financial News**
1. [BofA Survey: 56% of Fund Managers Expect AI Capex Cuts Within Six Months](#item-finance-news-1) ⭐️ 8.0/10
2. [Morgan Stanley flags AI power and financing constraints in 2027 outlook](#item-finance-news-2) ⭐️ 7.0/10
3. [China Jan–Nov industrial profits up 14.8%, led by electronics](#item-finance-news-3) ⭐️ 7.0/10
4. [Caixin: Over 50 Chinese payment firms hacked with AI tools](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Hackers Use AI to Breach Settlement Accounts at 50+ Chinese Payment Firms](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 8.0/10

Caixin reported on December 26 that multiple payment-industry sources said hackers used AI tools to breach the settlement accounts on bank-enterprise direct-connection ports at more than 50 Chinese third-party payment institutions, with individual enterprise accounts losing several million yuan; the latest attack wave occurred on the night of December 24. According to those sources, attackers exploited vulnerabilities in enterprise-side ERP and OA systems, modified system code, and then sent transfer instructions to banks. Two sources confirmed that one company that suffered losses used an interface provided by an agent, or fourth-party provider, of a third-party payment institution based in Shanghai. The report relies on industry sources, gives no technical detail on the vulnerabilities or AI tools used, and names neither the payment institutions nor the affected company.

telegram · zaihuapd · Dec 26, 15:08

**「Context」** Bank-enterprise direct connection links a company's internal systems directly to bank payment interfaces, allowing payment instructions to be sent without manual entry through a bank portal. Caixin says the reported attacks are the first mainland China cases in a global wave of AI-assisted attacks on financial systems that began in late September 2026.

**「Why it matters」** The reported attack path means that compromising ERP or OA code can generate transfer instructions that travel to the bank over an otherwise legitimate direct-connection link, shifting settlement security concerns beyond the payment institution's own platform to enterprise systems and any fourth-party intermediary. The report does not identify the institutions involved or say whether the stolen funds were recovered, leaving companies to determine whether their bank links depend on the affected providers.

**Tags**: `#cybersecurity`, `#AI-assisted attacks`, `#payment systems`, `#fintech`, `#China`

---

<a id="item-tech-news-2"></a>
### [Proxmox VE Flaw Lets Console-Permitted Container Users Gain Host Root](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) ⭐️ 7.0/10

A reported Proxmox VE vulnerability, CVE-2026-157312, lets an authenticated user with console permission on a container execute commands as root on the host, according to StepSecurity. The issue is a privilege escalation from delegated console access rather than an automatic or unauthenticated container escape, so exposure depends on whether a deployment grants non-root users VNC or SPICE console access to containers.

hackernews · acossta · Dec 26, 17:35 · [Discussion](https://news.ycombinator.com/item?id=51063954)

**「Background」** An external vulnerability summary describes CVE-2026-157312 as an integer overflow in Proxmox VE's spiceterm console service before version 3.4.3, and a separate advisory lists Proxmox VE 9.3 and earlier as affected. Because spiceterm runs as root on the Proxmox host, the console service sits outside the container's isolation boundary and a flaw there can cross into host privileges.

**「Impact」** For affected deployments, delegated container console access should be treated as equivalent to host root until the console component is fixed: administrators should review which non-root accounts have VNC or SPICE console permission and remove it where it is not required.

**「Community Discussion」** Commenters pushed back on treating the flaw as a general container-escape problem; one summarized it as host-root escalation for logged-in Proxmox users with read console \(VNC, SPICE\) permission and called it a "non event" for most systems they had worked on. Others argued more broadly that microVMs should replace LXC-style containers, while another commenter said they had not seen LXC in production and considered it mainly suitable for homelabs and testing.

<details><summary>References</summary>
<ul>
<li><a href="https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root">Proxmox VE CVE - 2026 - 157312 : Console Flaw Lets Container Users...</a></li>
<li><a href="https://brandefense.io/knowledge-hub/vulnerabilities/cve-2026-157312/">CVE - 2026 - 157312 : Proxmox Console RCE, Fix Status</a></li>
<li><a href="https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/">CVE - 2026 - 157312 | Proxmox VE &lt;= 9.3: hypervisor... | John Jean</a></li>

</ul>
</details>

**Tags**: `#security vulnerability`, `#Proxmox VE`, `#privilege escalation`, `#virtualization`, `#containers`

---

<a id="item-tech-news-3"></a>
### [WSJ: North Korean hackers used U.S. AI tools to steal 1,400+ victims' files](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 7.0/10

According to a Wall Street Journal investigation cited in this report, North Korean hackers used U.S. AI tools to develop malware and stored files stolen from more than 1,400 victims on related servers. Before October's $6 billion Binance theft, the group had reportedly breached at least five Binance employee computers, including those of two executives. The report says Claude chat titles show attempts to steal passwords and keyboard input, and describes a tactic of using fake video calls to covertly record victims, persuade them to install a malicious "update," steal cryptocurrency, and reuse the recordings to lure the next target.

telegram · zaihuapd · Dec 26, 05:56

**「Background」** The Journal said October's $6 billion Binance heist was not the first time North Korean operatives had breached the exchange \(tool-1-2\). Coverage of the same Journal investigation says the hackers used several U.S.-made AI tools, including Google Gemini, Anthropic's Claude, OpenAI's ChatGPT and xAI's Grok \(tool-1-1\).

**「Impact」** For crypto exchanges, the reported compromise of employee machines shows that staff endpoints remain a direct path to exchange systems; Forbes reported the Binance hack began with one engineer's laptop \(tool-3-3\). Employees should treat unsolicited video calls and app-"update" prompts as potential malware delivery.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/26/north-korean-crypto-hacks-are-reportedly-powered-by-ai-and-social-engineering/">North Korean crypto hacks are reportedly powered by AI and ...</a></li>
<li><a href="https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b">North Korea’s Hackers Used American AI to Steal Faces, Files ...</a></li>
<li><a href="https://www.forbes.com/sites/digital-assets/2026/10/30/binances-63-billion-hack-started-with-one-engineers-laptop/">Binance $6.3 Billion Crypto Hack: What Happened - Forbes</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI misuse`, `#nation-state threats`, `#cryptocurrency theft`, `#malware`

---

<a id="item-tech-news-4"></a>
### [Unverified GitHub project claims pure-Rust WeChat client](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10

A GitHub project called thisnick/agent-wechat is being promoted as a complete, independent WeChat client written in pure Rust, with no OpenSSL dependency and the ability to compile to WASM for third-party reuse. According to the Telegram post, it reimplements WeChat's native protocol stack from scratch and can read and write the official Linux client's encrypted database in place, abandoning the official client, DLL hooks, and RPA. Claimed feature coverage includes 1:1 and group audio/video calls, SILK voice messages, Channels, Moments, saved notes, transfers and red packets, official accounts, and mini programs, delivered as a cross-platform native desktop app, a CLI, an HTTP/SSE/WebSocket API, and AI agent plugins. The author is said to have written roughly 750,000 lines of code in under 11 months, largely solo with AI assistance; none of these claims has been independently verified.

telegram · zaihuapd · Dec 26, 14:33

**「Prior approaches」** The project's own description frames it as an alternative to methods that drive the official WeChat client, such as GUI clicking, accessibility scraping, VNC containers, or Windows DLL and memory hooks that break when the client updates, and pitches the result as API and CLI access to a WeChat account. Its stated goal is to let AI agents read messages, send replies, manage conversations, and handle media directly, and GitHub release notes for the Rust crates show active work on Moments and profile features.

**「Who it matters to」** Developers who want programmatic WeChat access for tooling or agent integrations would gain a Rust crate, CLI, and multi-protocol API instead of brittle client automation, but the project's own description and the source post rest on vendor claims, so feature completeness, protocol stability, and security should be checked against the code before any production use.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/thisnick/agent-wechat">GitHub - thisnick/agent-wechat: Open source WeChat client ...</a></li>
<li><a href="https://thisnick.me/projects/agent-wechat/">Agent WeChat — Nick</a></li>
<li><a href="https://github.com/thisnick/agent-wechat/releases">Releases · thisnick/agent-wechat · GitHub</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#reverse engineering`, `#open source`, `#WeChat`, `#AI agents`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [kalil0321/reverse-api-engineer: Website-to-Typed-API-Client Tool](https://github.com/kalil0321/reverse-api-engineer) ⭐️ 2.0/10

github · kalil0321 · Dec 27, 03:46

**「Background」** Building a typed API client from an existing website normally means manually mapping undocumented endpoints into typed code. The repository kalil0321/reverse-api-engineer is listed as addressing that task, described as a tool that reverse engineers any website into a typed API client.

**「Solution」** The listing offers only a one-line description and metadata: the project is written in Python and is said to work with Claude Code, Codex, Cursor, and OpenCode. It appeared on GitHub's daily trending list with 13,073 total stars and 1,380 stars gained that day. No implementation details, generated client examples, benchmarks, or limitations accompany the entry, so the tool's actual mechanism and output quality cannot be assessed from this source.

**「Takeaway」** The repository's rapid trending indicates strong interest in automated, AI-assisted reverse engineering of websites into typed clients, but the listing alone provides no technical evidence to evaluate the approach.

**Tags**: `#developer-tools`, `#api-client-generation`, `#reverse-engineering`, `#github-trending`

---

<a id="item-tech-blog-2"></a>
### [thesysdev/openui: A Generative UI Standard Listing](https://github.com/thesysdev/openui) ⭐️ 2.0/10

github · thesysdev · Dec 27, 03:46

**「Background」** Thesysdev's openui appears as a daily GitHub trending entry described only as "The Open Standard for Generative UI," written in TypeScript. The listing reports 26,893 total stars and 938 stars added that day, but provides no explanation of the problem it addresses or the context behind the standard.

**「Solution」** No central insight, architecture, or implementation is available in the supplied material. The only technical signals are the one-line description and the TypeScript language tag; how the standard represents generative interfaces, what it specifies, or how it is used cannot be determined from this page alone. The star figures indicate attention, not verified technical merit, and no community commentary or supporting evidence accompanies them.

**「Takeaway」** Popularity signals such as trending placement and star counts cannot substitute for documentation, so the repository's actual design and durability remain unassessed pending its README and specification.

**Tags**: `#generative UI`, `#TypeScript`, `#GitHub trending`, `#metadata-only`, `#open standard`

---

<a id="item-tech-blog-3"></a>
### [Alibaba open-code-review: hybrid pipeline and LLM agent](https://github.com/alibaba/open-code-review) ⭐️ 2.0/10

github · alibaba · Dec 27, 03:46

**「Background」** Alibaba's open-code-review is a Go repository that appeared on GitHub's daily trending list \(61,954 total stars, 433 gained that day\). Its listing presents it as a code review tool built around a hybrid deterministic-pipeline and LLM-agent architecture.

**「Solution」** The source describes the tool as secure, fast, efficient, and battle-tested at Alibaba's scale, with precise line-level comments and a built-in multi-language ruleset covering NPE, thread-safety, XSS, and SQL injection; it also says the tool is compatible with OpenAI and Anthropic. However, the listing offers no implementation detail on how the deterministic pipelines and LLM agent interact, no benchmarks, no tradeoff discussion, and no evidence for the scale or security claims. Those are therefore claims to verify in the repository itself, not established findings.

**「Takeaway」** For now, the listing identifies a Go code-review project worth inspecting, but its marketing description is not enough to judge whether the hybrid architecture delivers on its claims.

**Tags**: `#static-analysis`, `#code-review`, `#llm-agents`, `#go`, `#github-trending`

---

<a id="item-tech-blog-4"></a>
### [google-gemini/demolab: Gemini Demo Skills, Prompts, and Scripts](https://github.com/google-gemini/demolab) ⭐️ 2.0/10

github · google-gemini · Dec 27, 03:46

**「Background」** This item is a GitHub daily-trending listing for google-gemini/demolab, a JavaScript repository described as "Skills, prompts, and scripts used to build and reproduce Gemini model demos." It arrived with only metadata, so there is no accompanying article, design rationale, or benchmark to weigh.

**「Solution」** The listing reports the repository's stated purpose — packaging reusable skills, prompts, and scripts for constructing and reproducing Gemini model demos — alongside popularity figures of 10,840 total stars and 740 stars added that day. Nothing beyond that one-line description is included: no code samples, no account of how the skills or prompts are structured, no discussion of the Gemini API specifics involved, and no evidence about output quality or reproduction fidelity. The star counts reflect attention rather than verified technical substance, and the listing itself gives no way to confirm what the demo scripts actually do or how well they reproduce results.

**「Takeaway」** The repository may be a useful collection of Gemini demo assets, but a trending card with a one-line description and star counts can only signal interest, not support any judgment about technical depth or practical value.

**Tags**: `#Gemini API`, `#prompt engineering`, `#demo scripts`, `#GitHub trending`, `#metadata only`

---

<a id="item-tech-blog-5"></a>
### [pi-web: TypeScript Web UI for the pi Coding Agent](https://github.com/agegr/pi-web) ⭐️ 2.0/10

github · agegr · Dec 27, 03:46

**「Background」** This GitHub trending entry presents agegr/pi-web, described only as a "Web UI for the pi coding agent" written in TypeScript. It appears as a repository listing with popularity figures rather than an article explaining a problem, motivation, or design context.

**「Solution」** The listing identifies the project as a TypeScript-based web interface for the pi coding agent and reports 9,342 total stars, including 157 stars gained that day. No implementation details, architecture choices, tradeoffs, limitations, or measured results are provided, so the listing alone does not explain how the web UI works or what it offers beyond that one-line description.

**「Takeaway」** The project's trending status reflects attention rather than demonstrated engineering quality; evaluating pi-web would require reading its repository documentation and source code.

**Tags**: `#insufficient-content`, `#typescript`, `#coding-agent`, `#web-ui`, `#repository-listing`

---

<a id="item-tech-blog-6"></a>
### [Horizon: AI-Powered News Radar on GitHub Trending](https://github.com/Thysrael/Horizon) ⭐️ 1.0/10

github · Thysrael · Dec 27, 03:46

**「Background」** The item is a GitHub daily trending listing for Thysrael/Horizon rather than a technical article, so it offers only a tagline and repository metadata, with no implementation details, benchmarks, or design discussion to evaluate.

**「Solution」** The repository is described as a self-hosted AI news radar that generates daily briefings in both English and Chinese. It is written in Python and was listed with 19,777 total stars and 1,276 stars gained that day. The listing provides no explanation of how the summarization works, which models or data sources it uses, or how the daily briefings are produced, and there were no community comments to add context.

**「Takeaway」** A trending listing and star count indicate visibility, but without technical documentation they cannot establish whether Horizon's AI news-radar approach is effective or well designed.

**Tags**: `#GitHub repository`, `#AI news summarization`, `#metadata only`, `#no technical content`

---

<a id="item-tech-blog-7"></a>
### [agent-sprite-forge: 2D Game Art Agent Skills on GitHub](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 1.0/10

github · 0x0funky · Dec 27, 03:46

**「Background」** The source is a GitHub daily trending listing for 0x0funky/agent-sprite-forge, a Python repository described as providing agent skills that turn requests into 2D game art.

**「Solution」** The listing says the project covers characters, moves, and maps, and has expanded to producing whole games playable in the browser. It reports 8,141 total stars and 512 stars gained that day. However, the source contains only trending metadata: it offers no implementation details, architecture, examples, benchmarks, or evidence for the description, and there are no community comments to add context.

**「Takeaway」** High trending visibility indicates attention, not verified capability; evaluating the project would require consulting the repository itself.

**Tags**: `#GitHub repository`, `#game art generation`, `#agent skills`, `#metadata only`

---

<a id="item-tech-blog-8"></a>
### [Metadata-Only Trending Listing for an AI UI/UX Skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) ⭐️ 1.0/10

github · nextlevelbuilder · Dec 27, 03:46

**「Background」** A GitHub daily trending listing surfaced nextlevelbuilder/ui-ux-pro-max-skill, described as an AI skill that aims to supply design intelligence for building professional UI/UX across multiple platforms. The listing is the only available account of the project; no README, documentation, or community discussion accompanies it.

**「Solution」** What the listing actually conveys is metadata: the project is written in Python, has accumulated 173,136 total stars, and gained 1,299 stars in a single day. It offers no description of how the skill encodes design intelligence, which platforms it targets, how it is invoked by an AI system, or what evidence supports its claims of professional-grade output. No tradeoffs, limitations, comparisons, or community commentary are present, so the author's mechanism and results cannot be reconstructed or evaluated from this entry alone. The one substantive signal is the star velocity, which indicates rapid attention rather than demonstrated technical merit.

**「Takeaway」** A trending listing with strong daily star growth shows interest, not verified capability; determining whether this AI UI/UX skill has durable value requires examining the repository's documentation, implementation, and any evaluation evidence.

**Tags**: `#github`, `#ai-skill`, `#ui-ux`, `#metadata-only`, `#trending`

---

<a id="item-tech-blog-9"></a>
### [google/or-tools: A GitHub Trending Entry Without Technical Detail](https://github.com/google/or-tools) ⭐️ 1.0/10

github · google · Dec 27, 03:46

**「Background」** google/or-tools appeared on GitHub's daily trending list, identified only as "Google's Operations Research tools" and classified under C++. The entry reports 15,397 total stars and 207 stars gained that day, with no community comments attached.

**「Solution」** The listing supplies no explanation of the problem the library addresses, how it is designed or used, what tradeoffs it makes, or any evidence behind its standing. Operations research in general concerns applying mathematical optimization to decision-making problems, but the entry does not say which solvers or components the project covers, what alternatives it competes with, or how it performs. The only quantitative signal available is star velocity, which is engagement metadata rather than a technical claim, so there is no mechanism or result to reconstruct and no basis for evaluating the repository's merits from this item alone.

**「Takeaway」** A trending listing of this kind signals visibility and nothing more; a reader deciding whether to adopt google/or-tools would need to consult the repository's own documentation and code rather than its star counts.

**Tags**: `#github-trending`, `#operations-research`, `#repository-listing`, `#no-technical-content`

---

<a id="item-tech-blog-10"></a>
### [anthropics/claude-code-action Appears on GitHub Trending](https://github.com/anthropics/claude-code-action) ⭐️ 1.0/10

github · anthropics · Dec 27, 03:46

**「Background」** This item is a GitHub daily trending listing for anthropics/claude-code-action, a TypeScript repository by Anthropic. It records only metadata: roughly 11,050 total stars and 253 stars gained that day, with no repository description, article, or technical explanation attached.

**「Solution」** The listing provides no account of what the action does, how it is implemented, or what problem it solves. The only signals available are the language label, the cumulative star count, and the single-day gain — popularity metrics that indicate attention but say nothing about technical merit, design choices, or measured results. No community discussion accompanies the entry to supply missing context.

**「Takeaway」** A trending placement and star counts alone cannot support a technical judgment; a reader would need to consult the repository itself for any substantive evaluation of the tool.

**Tags**: `#github-trending`, `#repository-listing`, `#no-substantive-content`, `#typescript`, `#claude-code`

---

## Financial News

<a id="item-finance-news-1"></a>
### [BofA Survey: 56% of Fund Managers Expect AI Capex Cuts Within Six Months](https://wallstreetcn.com/articles/3788970) ⭐️ 8.0/10

A Bank of America survey found that 56% of fund managers expect at least one leading AI investor to announce capital-spending cuts within six months, even as five tech giants’ latest quarterly capital spending totaled $239.6 billion, up 91% year over year.

rss · 华尔街见闻 · Dec 26, 07:49

**「Background」** The share expecting a cut rose from 30% in October and 52% in November, according to reports on the December survey released Dec. 15.

**「Impact」** Survey respondents see AI debt as the most likely source of a systemic credit event \(42%\), ahead of private credit \(35%\) and government debt \(13%\), which would put lenders, data-centre landlords, chip suppliers and utilities under pressure if financing-dependent projects stall.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/markets/stocks/articles/56-fund-managers-now-expect-192024836.html?fr=sycsrp_catchall">56% of Fund Managers Now Expect Big Tech to Cut AI Spending</a></li>
<li><a href="https://chipdispatch.com/articles/56-of-fund-managers-expect-big-tech-ai-spending-cuts">56% of fund managers expect Big Tech AI spending cuts</a></li>

</ul>
</details>

**Tags**: `#AI资本开支`, `#基金经理调查`, `#信用风险`, `#科技巨头`, `#债务融资`

---

<a id="item-finance-news-2"></a>
### [Morgan Stanley flags AI power and financing constraints in 2027 outlook](https://wallstreetcn.com/articles/3788985) ⭐️ 7.0/10

Morgan Stanley's 2027 outlook, sent to clients in an 89-page note, says AI remains the market's core driver but warns that power shortages, financing needs and uncertain returns could constrain it; the bank raised its forecast US data-center power shortfall for 2026-2028 to 38 gigawatts from 33.

rss · 华尔街见闻 · Dec 27, 02:54

**「Background」** Morgan Stanley says grid power costs $89 per megawatt-hour but connection can take six years, and counting idle GPUs raises the effective cost to $323, versus $131 for faster fuel-cell supply.

**「Impact」** Morgan Stanley estimates AI-linked companies will account for 78% of the S&amp;P 500's 2027 earnings growth, so a slowdown in AI capital spending could affect the index beyond tech stocks.

**Tags**: `#AI基础设施`, `#电力缺口`, `#资本开支`, `#融资风险`, `#摩根士丹利`

---

<a id="item-finance-news-3"></a>
### [China Jan–Nov industrial profits up 14.8%, led by electronics](https://wallstreetcn.com/articles/3788981) ⭐️ 7.0/10

Profit at large industrial enterprises in China rose 14.8% from a year earlier in January–November to 7.45 trillion yuan, National Bureau of Statistics data showed, as electronics profits doubled and contributed 10.0 percentage points to the overall gain.

rss · 华尔街见闻 · Dec 27, 02:02

**「Background」** The NBS industrial-profit survey covers firms above a designated revenue threshold, and the same release reported profit growth of 4.9% for November alone.

**Tags**: `#China economy`, `#industrial profits`, `#electronics manufacturing`, `#high-tech manufacturing`, `#NBS data`

---

<a id="item-finance-news-4"></a>
### [Caixin: Over 50 Chinese payment firms hacked with AI tools](https://wallstreetcn.com/articles/3788979) ⭐️ 7.0/10

Caixin reported that hackers using AI tools breached the bank-enterprise direct-connection settlement accounts of more than 50 third-party payment institutions in China, with one affected company losing several million yuan; the latest wave of attacks occurred on the night of Dec. 24, reportedly the first such case in mainland China since a global wave of AI-assisted attacks began in late September 2026. The report cited unnamed payment-industry sources and did not name the institutions or specify total losses.

rss · 华尔街见闻 · Dec 27, 01:11

**「Background」** Since late September 2026, financial institutions worldwide have been hit by a wave of attacks that Caixin reported appears to have used clusters of AI agents, affecting major banks in Europe, the U.S., Japan, Canada, Latin America, South Korea and Hong Kong.

**「Impact」** Boston Consulting Group estimates that accelerating security upgrades could cost global banks up to $25 billion, roughly double the $12 billion cost of an orderly transition, and Goldman Sachs traders warned such spending amounts to a new "cyber tax" that would squeeze IT budgets at banks and smaller lenders and erode savings from AI.

<details><summary>References</summary>
<ul>
<li><a href="https://weekly.caixin.com/2026-12-11/102514343.html">封面报道｜金融黑客风暴 银行如何应对AI攻击_财新周刊频道_财新网</a></li>

</ul>
</details>

**Tags**: `#网络安全`, `#第三方支付`, `#AI风险`, `#银行业成本`, `#金融科技`

---
{% endraw %}
