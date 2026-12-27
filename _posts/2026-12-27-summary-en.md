---
layout: default
title: "Horizon Summary: 2026-12-27 (EN)"
date: 2026-12-27
lang: en
---

{% raw %}
> From 55 items, 11 important content pieces were selected

---

**Technology News**
1. [Epoch AI estimates 11-month lag for laptop-sized open models](#item-tech-news-1) ⭐️ 7.0/10
2. [The Bitter Lesson of Biology: Compute Doesn’t Always Win](#item-tech-news-2) ⭐️ 7.0/10
3. [WSJ: North Korean Hackers Used US AI to Steal Files From 1,400+ Victims](#item-tech-news-3) ⭐️ 7.0/10
4. [Ant Ling open-sources Ling-3.3-flash with 1M-token context](#item-tech-news-4) ⭐️ 7.0/10
5. [agent-wechat claims from-scratch Rust WeChat client with full protocol](#item-tech-news-5) ⭐️ 7.0/10
6. [Hackers Use AI to Breach Settlement Accounts at 50+ Chinese Payment Firms](#item-tech-news-6) ⭐️ 7.0/10
7. [Xiaohongshu Releases AI-Agent CLI for Mini-Tool Development and Publishing](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [China Jan–Nov Industrial Profits Rise 14.8%, Led by Electronics](#item-finance-news-1) ⭐️ 8.0/10
2. [Morgan Stanley Flags 38-Gigawatt AI Power Gap in 2027 Outlook](#item-finance-news-2) ⭐️ 7.0/10
3. [AI-Assisted Attack Hits Bank Links of 50-Plus Chinese Payment Institutions](#item-finance-news-3) ⭐️ 7.0/10
4. [China's chip equipment imports hit record $31.5 billion in first 11 months of 2026](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Epoch AI estimates 11-month lag for laptop-sized open models](https://epoch.ai/data-insights/laptop-open-models-eci-gap) ⭐️ 7.0/10

Epoch AI data indicate that laptop-sized open models trail frontier AI by roughly 11 months. The comparison is an index-based capability estimate rather than a newly shipped model or a claim that the models behave identically in practice.

hackernews · ksec · Dec 26, 16:19 · [Discussion](https://news.ycombinator.com/item?id=51062875)

**「Background」** Epoch AI's comparison uses the Epoch Capabilities Index \(ECI\), which aggregates results from more than 50 AI tests into a single score; Epoch AI puts the average lag for open-weight models under 40 billion parameters at 11.2 months, while Tom's Hardware frames the hardware class as models that fit on a 48GB MacBook Pro \[tool-2-1\]\[tool-2-3\]. Tom's Hardware also reports that the lag varies by task, at five to seven months for coding and science but more than two years for factual tasks \[tool-2-3\].

**「Impact」** For teams considering laptop-sized open models as substitutes for frontier systems, the disagreement indicates that an aggregate score is not enough: evaluations should cover context length, function calling, loop behavior, and the quantization that fits available memory.

**「Community discussion」** Commenters challenged the headline equivalence, with one arguing that Qwen 3.8 27B is far from GPT-5 on context window, context collapse, function calling, and loop behavior, and questioning ECI's aggregation of other benchmarks. Others focused on hardware constraints: they argued that available memory and usable quantization explain the concentration around 30B models, while a 128GB M3 Max owner reported that a local Mistral 5 Nano rivaled GPT-6 Luna but noted prompt-processing limits on pre-M5 Macs.

<details><summary>References</summary>
<ul>
<li><a href="https://epoch.ai/data-insights/laptop-open-models-eci-gap">Laptop - sized open models match frontier 11 months later | Epoch AI</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/a-macbook-pro-could-run-ai-as-capable-as-claude-fable-5-by-mid-2027-laptop-sized-models-are-five-to-seven-months-behind-on-coding-and-science-but-more-than-two-years-behind-on-facts">Frontier AI capabilities reach 48GB laptops in 11 .2 months on...</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#open-source AI`, `#model benchmarks`, `#AI hardware`, `#Epoch AI`

---

<a id="item-tech-news-2"></a>
### [The Bitter Lesson of Biology: Compute Doesn’t Always Win](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) ⭐️ 7.0/10

A new essay by Aaron Feller, “The Bitter Lesson of Biology,” argues that biology is a domain where the compute-centric AI “bitter lesson”—the expectation that general, compute-heavy methods eventually beat hand-engineered knowledge—runs into physical complexity, messy data, and weak standardization. For researchers applying AI to biology, the piece is an argument and synthesis rather than a report of new experimental results.

hackernews · JohnHammersley · Dec 26, 14:51 · [Discussion](https://news.ycombinator.com/item?id=51061657)

**「Background」** The essay engages the “bitter lesson” associated with Rich Sutton, which holds that general methods leveraging compute tend to outperform approaches built on hand-engineered domain knowledge as scale increases. Feller applies that framing to biology and argues that the domain’s physical constraints and data problems complicate the usual scaling story.

**「Impact」** For computational biologists and machine-learning teams, the argument implies that model scaling should be paired with better experimental design and data collection—such as time-resolved sampling—before compute is expected to compensate for noisy measurements.

**「Community Discussion」** A commenter who spent five years in synthetic biology agreed that biology lacks the clean “API” boundaries computer science assumes, and a chronobiologist said most mouse and human studies use single time points that smear meaningful daily phase information. Another commenter argued that recent practical AI progress often comes from neurosymbolic systems and agentic harnesses that add deterministic validation and course correction, so hand-engineered structure has not disappeared.

<details><summary>References</summary>
<ul>
<li><a href="https://daily.dev/posts/the-bitter-lesson-of-biology-compute-doesn-t-always-win-4jfsnpgee">The bitter lesson of biology: Compute doesn’t always win</a></li>

</ul>
</details>

**Tags**: `#AI limits`, `#computational biology`, `#machine learning`, `#scientific computing`, `#technology criticism`

---

<a id="item-tech-news-3"></a>
### [WSJ: North Korean Hackers Used US AI to Steal Files From 1,400+ Victims](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 7.0/10

The Wall Street Journal reported, in a summary relayed by a Telegram channel, that North Korean hackers used US AI tools including Claude to develop malware and that servers linked to the operation held files stolen from more than 1,400 victims. The summary says the group had compromised at least five Binance employees' computers, including two executives, before a $6 billion Binance theft in October. It also cites Claude chat titles indicating attempts to steal passwords and keystrokes, and describes fake video calls used to record victims and lure them into installing malware through a bogus app “update.” The secondary account provides no technical detail on how the AI contributed or how safeguards were bypassed, and it does not substantiate the $6 billion loss figure.

telegram · zaihuapd · Dec 26, 05:56

**「Context」** Other summaries of the Journal's investigation identify the operation as the FaceStealer campaign and report that it stole more than $400 million in cryptocurrency from over 1,400 victims. The Journal examined servers linked to the campaign that contained the stolen files and the attackers' browsing histories, search queries and AI chat titles, and it reported that Gemini was opened on 121 days and ChatGPT on 107.

**「Impact」** Because the Journal's account relies on AI chat titles and attacker search records, security teams investigating similar intrusions may need to preserve AI-provider logs and account metadata as evidence. Anthropic's September 2026 threat-intelligence report separately documented Claude being used for reconnaissance, exploitation and data theft, including in autonomous cyber operations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aa.com.tr/en/asia-pacific/north-korean-hackers-use-us-ai-tools-to-steal-over-400m-in-crypto-report/4171981">North Korean hackers use US AI tools to steal over $ 400 M in crypto...</a></li>
<li><a href="https://koinbulteni.com/en/at-least-5-employees-computers-hacked-before-6-billion-binance-heist-296330.html">At Least 5 Employees’ Computers Hacked Before $ 6 Billion Binance ...</a></li>
<li><a href="https://agenccy.ai/news/north-korean-hackers-opened-gemini-on-121-days-but-the-400m-is-not-an-ai-tally/">FaceStealer hackers opened Gemini on 121 days</a></li>
<li><a href="https://www.anthropic.com/threat-intelligence-report-september-2026">Countering misuse of AI: September 2026 / Anthropic</a></li>
<li><a href="https://thehackernews.com/2026/09/claude-used-to-automate-exploitation.html">Claude Used to Automate Exploitation and Data Theft Across ...</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cybersecurity`, `#LLM misuse`, `#malware`, `#cryptocurrency`

---

<a id="item-tech-news-4"></a>
### [Ant Ling open-sources Ling-3.3-flash with 1M-token context](https://www.bjnews.com.cn/detail/1798260168129048.html) ⭐️ 7.0/10

Ant Ling has released and open-sourced Ling-3.3-flash, a model with a 1M-token context window. The listed price is 2.2 RMB per million input tokens and 8.8 RMB per million output tokens, with cache hits at 0.22 RMB. Artificial Analysis's intelligence index gives it 41 points, up from 30 for the previous generation, ranking it second among open-source models globally and first among open-source Flash models. The announcement gives no architecture or evaluation-methodology details, so the ranking rests on that single index.

telegram · zaihuapd · Dec 26, 07:55

**「Background」** Ling-3.3-flash is the successor to Ling-3.2-flash, which scored 30 on the Artificial Analysis Intelligence Index. Artificial Analysis's model listing places the new release at 41 on Intelligence Index v5.1.1, above the median of 30 for open-weight models with more than 150 billion parameters.

**「Impact」** The 1M-token window and published rates make Ling-3.3-flash a candidate for long-document or agent workloads; teams should independently verify task performance because the headline position comes from a single index and the brief provides no architecture or deployment details.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/ling-3-3-flash">Ling 3 . 3 Flash - Intelligence , Performance... | Artificial Analysis</a></li>
<li><a href="https://temperature2.com/p/2026-12-26-ling-3-3-flash-scores-41-at-560b/">Ling - 3 . 3 - flash scores 41 at the same 560B size</a></li>

</ul>
</details>

**Tags**: `#open-source LLM`, `#model release`, `#benchmarks`, `#long context`, `#LLM pricing`

---

<a id="item-tech-news-5"></a>
### [agent-wechat claims from-scratch Rust WeChat client with full protocol](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10

The GitHub project thisnick/agent-wechat is presented as an open-source, standalone WeChat client written in pure Rust, claiming to reimplement the native protocol stack from scratch without the official client, DLL hooks, or RPA. The post says it supports 1:1 and group audio/video calls, SILK voice, Channels, Moments, saved notes, transfers and red packets, official accounts, and mini programs, along with in-place read/write access to the official Linux encrypted database and compilation to WASM. It also claims a single Rust codebase delivering a native desktop app, CLI, HTTP/SSE/WebSocket API, and AI-agent plugin, with 750,000 lines written in under 11 months largely by one developer using AI. These scope and feature-parity claims come from a single Telegram post and remain unverified.

telegram · zaihuapd · Dec 26, 14:33

**「Background」** According to the project's GitHub repository, agent-wechat is based on the official WeChat for Linux implementation and aims to provide full client features across desktop, CLI, API, and AI-agent use without running the official app. Its documentation says every client goes through an HTTP API and that it can pick up an existing WeChat for Linux profile with its history.

**「Impact」** Because the project claims to operate without the official WeChat app and to read and write its encrypted database, anyone considering connecting a real profile faces unresolved account-safety and WeChat terms-of-service questions, while independent confirmation of protocol coverage and feature parity is absent.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/thisnick/agent-wechat">GitHub - thisnick/agent-wechat: Open source WeChat client ...</a></li>
<li><a href="https://thisnick.github.io/agent-wechat/">agent-wechat | agent-wechat - thisnick.github.io</a></li>

</ul>
</details>

**Tags**: `#rust`, `#wechat`, `#reverse-engineering`, `#open-source`, `#protocols`

---

<a id="item-tech-news-6"></a>
### [Hackers Use AI to Breach Settlement Accounts at 50+ Chinese Payment Firms](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 7.0/10

Caixin reported on Dec. 26 that hackers used AI tools to breach the bank-enterprise direct-link settlement accounts of more than 50 Chinese third-party payment institutions, with the most recent wave occurring on the night of Dec. 24. According to unidentified payment-industry sources, attackers entered enterprise-side ERP or OA systems, modified their code, and sent fraudulent transfer instructions to banks, with individual enterprise accounts losing several million yuan. Two of those sources said the direct-link interface used by one company that suffered losses was provided by an agent—a fourth-party institution—of a Shanghai third-party payment provider. Caixin described the episode as the first mainland China case in a wave of AI-assisted attacks on financial systems since late September 2026; the report did not name the institutions or cite an official confirmation.

telegram · zaihuapd · Dec 26, 15:08

**「Background」** Bank-enterprise direct connection is an interface that lets a company's ERP or treasury system send payment instructions directly to its bank, making the enterprise's own software part of the payment-control chain. In the arrangement described by Caixin, a third-party payment institution can be separated from the customer-facing interface by an agent, or fourth-party institution, that supplies the direct link.

**「Impact」** For companies and payment providers using such links, the attack path means the enterprise-side ERP or OA environment is part of the payment boundary: altered code can produce transfer instructions sent through the legitimate direct-link channel. Caixin did not identify the affected payment institutions or report whether the stolen funds were recovered.

**Tags**: `#cybersecurity`, `#AI misuse`, `#fintech`, `#payments`, `#China`

---

<a id="item-tech-news-7"></a>
### [Xiaohongshu Releases AI-Agent CLI for Mini-Tool Development and Publishing](https://miniapp-sandbox.xiaohongshu.com/minitool/guide/docs/agent-setup) ⭐️ 7.0/10

Xiaohongshu has released an official mini-tool CLI, redminitool v0.2.2, alongside an open-source Skill and MCP Server for AI agents. The tooling supports QR-code login, a local simulator, real-device preview, and package submission for review; individually verified accounts can also apply to enable paid features and tipping. The mini-tool container provides built-in access to models including DeepSeek without requiring an API key or developer token fees, but this interface remains in a closed, allowlisted beta. The CLI is limited to development, preview, and publishing management—it does not support in-site search or note-copy scraping—and the free or paid model selected at first release cannot be changed after launch.

telegram · zaihuapd · Dec 27, 02:23

**「Background」** Xiaohongshu mini-tools run in an offline H5 container and are built with HTML, CSS, and JavaScript; creators package the entry point and static assets as a ZIP and preview and upload it through the creator platform. The new CLI brings that workflow into an agent-oriented command-line tool.

**「Impact」** Developers building agent-driven mini-tools can automate preview and submission through the CLI, Skill, and MCP Server, but must decide on free or paid monetization before the first release because that choice is permanent. Access to the no-API-key model interface will also depend on allowlist approval while it remains in beta.

<details><summary>References</summary>
<ul>
<li><a href="https://miniapp-sandbox.xiaohongshu.com/minitool/guide">小工具开发者文档 · 小红书</a></li>

</ul>
</details>

**Tags**: `#AI Agents`, `#MCP`, `#Developer Tools`, `#Xiaohongshu`, `#Mini-programs`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China Jan–Nov Industrial Profits Rise 14.8%, Led by Electronics](https://wallstreetcn.com/articles/3788981) ⭐️ 8.0/10

China's above-scale industrial enterprises earned combined profits of 7.45485 trillion yuan in January–November, up 14.8% from a year earlier, while November profits rose 4.9%, the National Bureau of Statistics said. Electronics-industry profits doubled \(up 1.0-fold\), contributing 10.0 percentage points to overall profit growth, which the bureau attributed to demand linked to artificial intelligence and computing.

rss · 华尔街见闻 · Dec 27, 02:02

**「Background」** The statistics bureau's monthly industrial profit report covers enterprises above a designated size and compares cumulative results with the same period a year earlier.

**Tags**: `#中国宏观经济`, `#工业企业利润`, `#国家统计局`, `#电子制造`, `#人工智能算力`

---

<a id="item-finance-news-2"></a>
### [Morgan Stanley Flags 38-Gigawatt AI Power Gap in 2027 Outlook](https://wallstreetcn.com/articles/3788985) ⭐️ 7.0/10

Morgan Stanley's annual outlook treats AI as the core market driver for 2027 but estimates a 38-gigawatt U.S. data-center power gap over 2026–2028, up from its prior 33-gigawatt estimate, which could curb AI capital spending and U.S. corporate earnings. The bank still rates equities overweight with an S&amp;P 500 target of 8,700, while listing power and construction bottlenecks as a downside risk.

rss · 华尔街见闻 · Dec 27, 02:54

**「Background」** The outlook is part of Morgan Stanley's 2027 series, which argues that continued AI infrastructure investment should support growth and corporate earnings even as inflation poses challenges.

**「Impact」** Because hardware is expected to make up 65% of new data-center capacity costs in 2027 and loans secured by chips are projected to reach $350 billion, a power-driven construction slowdown could also feed into credit markets if chip collateral values fall.

<details><summary>References</summary>
<ul>
<li><a href="https://www.morganstanley.com/Themes/outlooks">2027 Outlooks: Market and Economic Forecasts | Morgan Stanley</a></li>

</ul>
</details>

**Tags**: `#AI资本开支`, `#数据中心电力`, `#全球市场展望`, `#融资风险`, `#美股盈利`

---

<a id="item-finance-news-3"></a>
### [AI-Assisted Attack Hits Bank Links of 50-Plus Chinese Payment Institutions](https://wallstreetcn.com/articles/3788979) ⭐️ 7.0/10

Hackers using AI tools breached the bank-enterprise direct-link settlement accounts of more than 50 Chinese third-party payment institutions, and one company had several million yuan transferred out, Caixin reported; the latest attacks occurred on the night of Dec. 24. It was mainland China's first such case since a global wave of AI-assisted attacks began in late September 2026, and total losses were not disclosed.

rss · 华尔街见闻 · Dec 27, 01:11

**「Background」** Bank-enterprise direct links let companies send payment instructions to banks through online-banking interfaces, often connected to enterprise resource planning \(ERP\) software such as Kingdee and Yonyou; attackers reportedly entered those systems and office-automation software, altered code and issued transfer orders.

**Tags**: `#网络安全`, `#第三方支付`, `#银行业`, `#AI风险`, `#金融科技`

---

<a id="item-finance-news-4"></a>
### [China's chip equipment imports hit record $31.5 billion in first 11 months of 2026](https://www.tomshardware.com/tech-industry/semiconductors/chinas-chipmaking-equipment-imports-hit-a-record-usd31-5-billion-us-suppliers-pivot-to-southeast-asia-as-tight-asml-supply-limits-lithography-buys) ⭐️ 7.0/10

China imported a record $31.5 billion of semiconductor manufacturing equipment in the first 11 months of 2026, according to SemiAnalysis data cited by Tom's Hardware, a total that excludes December shipments. Purchases shifted toward etching and deposition tools while lithography buys slowed, even though the market expected Chinese chipmakers to stock up on lithography systems before the US MATCH Act takes effect at the end of 2026.

telegram · zaihuapd · Dec 26, 12:13

**「Background」** The MATCH Act, short for Multilateral Alignment of Technology Controls on Hardware, is a US proposal that would extend tougher export controls to allied makers of chipmaking equipment; reporting on it says sales of deep-ultraviolet immersion lithography machines to China would be banned nationwide.

**「Impact」** As US equipment suppliers expand production in Southeast Asia, Singapore and Malaysia have become significant sources for Chinese fabs, a shift that makes China's access to US-origin tools more regional and more sensitive to export-compliance checks.

<details><summary>References</summary>
<ul>
<li><a href="https://asiatimes.com/2026/11/us-match-act-may-idle-asmls-duv-machines-in-china/">US MATCH Act may idle ASML&#x27;s DUV machines in China - Asia Times</a></li>
<li><a href="https://newsletter.doomberg.com/p/match-kings">The US looks set to reignite the trade war with China . - Doomberg</a></li>
<li><a href="https://eastasiaforum.org/2026/06/20/chinas-chipmaking-supply-chain-runs-through-southeast-asia/">China’s chipmaking supply chain runs through Southeast Asia</a></li>

</ul>
</details>

**Tags**: `#半导体设备`, `#中国进口`, `#半导体供应链`, `#光刻设备`, `#中美技术贸易`

---
{% endraw %}
