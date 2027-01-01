---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

{% raw %}
> 从 102 条内容中筛选出 28 条重要资讯。

---

**科技新闻**
1. [Grok 5：1.8T 参数回环 Transformer 与安全策略讨论](#item-tech-news-1) ⭐️ 9.0/10
2. [Anthropic 承认向 Sift 误发聊天标题](#item-tech-news-2) ⭐️ 8.0/10
3. [River-1-Base 发布 2.66T 参数开放权重模型](#item-tech-news-3) ⭐️ 8.0/10
4. [ChatGPT 桌面版被指关闭分析后仍上传本地代码](#item-tech-news-4) ⭐️ 8.0/10
5. [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](#item-tech-news-5) ⭐️ 8.0/10
6. [Brendan Gregg 发布《Performance Prompts》性能提示指南](#item-tech-news-6) ⭐️ 7.0/10
7. [unkernel：把 Linux 内核编译成 WebAssembly](#item-tech-news-7) ⭐️ 7.0/10
8. [Grok 5 与 River-1-Base 同日发布，公开训练规模与许可](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [大科技公司里的道德迷宫](#item-tech-blog-1) ⭐️ 6.0/10
2. [agent-sprite-forge：从请求生成 2D 游戏美术的 Agent 技能](#item-tech-blog-2) ⭐️ 2.0/10
3. [MinerU：把复杂文档转成 LLM 可用的 Markdown/JSON](#item-tech-blog-3) ⭐️ 2.0/10
4. [raea：TypeScript AI 渲染引擎登上 GitHub 趋势榜](#item-tech-blog-4) ⭐️ 2.0/10
5. [字节跳动开源 DeerFlow：长程 SuperAgent 框架](#item-tech-blog-5) ⭐️ 2.0/10
6. [OpenBMB/MiniCPM-o 登上 GitHub 每日趋势榜](#item-tech-blog-6) ⭐️ 2.0/10
7. [mattpocock/skills：仅有元数据的趋势仓库](#item-tech-blog-7) ⭐️ 1.0/10
8. [Shannon：AI 渗透测试工具的 GitHub 热门条目](#item-tech-blog-8) ⭐️ 1.0/10
9. [Maigret：按用户名跨 3 万网站收集档案的 OSINT 工具](#item-tech-blog-9) ⭐️ 1.0/10
10. [Firecrawl：面向智能体的网页知识基础设施](#item-tech-blog-10) ⭐️ 1.0/10
11. [Hatchet：Go 编排引擎的 GitHub 趋势条目](#item-tech-blog-11) ⭐️ 1.0/10

**财经新闻**
1. [广州中院裁定宣告恒大地产集团破产](#item-finance-news-1) ⭐️ 9.0/10
2. [美债年末遭抛售，10 年期收益率逼近 5.2%，创 1999 年来最高年终水平](#item-finance-news-2) ⭐️ 9.0/10
3. [美元指数 2026 年涨 9.32%，创 2015 年以来最佳年度表现](#item-finance-news-3) ⭐️ 8.0/10
4. [动力电池数字身份证 2027 年落地，早期电车集中出保](#item-finance-news-4) ⭐️ 8.0/10
5. [美股四连跌收官 2026 年，精炼铜关税与伊朗风险推高油价和收益率](#item-finance-news-5) ⭐️ 8.0/10
6. [美国对进口精炼铜加征 15%关税，COMEX 期铜盘中一度涨 18%](#item-finance-news-6) ⭐️ 8.0/10
7. [特朗普将加拿大汽车及核心零部件关税提高至 35%，设赴美扩产换减免计划](#item-finance-news-7) ⭐️ 8.0/10
8. [Woolworths 称两起黑客攻击致假日季销售额损失约 10 亿澳元](#item-finance-news-8) ⭐️ 8.0/10
9. [特朗普签署法案：禁止中国关联汽车在美销售至少至 2042 年](#item-finance-news-9) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Grok 5：1.8T 参数回环 Transformer 与安全策略讨论](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

在 Hacker News 关于 Grok 5 的讨论中，核心信息是 Grok 5 采用 1.8 万亿参数的回环（looped）Transformer，并在 100 万亿 token 上训练。讨论还提到训练与安全策略的调整：重写强化学习（RL）堆栈以提升实验吞吐，同时强调在不造成严重伤害的前提下不拒绝网络安全、机器学习、游戏开发、生物医学等领域的合法工作。上述内容来自讨论所引用的发布材料，尚未经独立验证。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 据 Grokipedia 条目，Grok 5 是 xAI 的第五代主要 Grok 模型，处于有限测试阶段；此前公布的路线图提到循环架构。回环 Transformer 会重复执行同一组层来增加有效计算深度，而不是只靠增加参数量，这为讨论中的 1.8T 参数配置提供了背景。

**「影响」** 对从事网络安全、机器学习、游戏开发和生物医学研究的开发者来说，讨论所引用的安全策略若按字面落实，合法请求应按设计得到处理，而不是因过度拒绝而中断工作。评论者 z3z1ma 认为，在供应商之间切换很容易的情况下，这种对用户自主性的尊重会直接影响用户是否选择留在 Grok。实际边界和误拒率仍取决于执行，发布材料并未提供独立验证。

**「社区讨论」** GodelNumbering 从讨论引用的“训练速度随时间”图表称，Grok 5（1.8T 参数）比 8 个月前的 Grok 4.5（1.5T 参数）快约 20 倍，并认为这意味着资源充足的公司都能更快地从零训练模型。piinbinary 则追问，各实验室是在趋同到同一套算法与优化，还是各自找到不同方法却得到相近结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grokipedia.com/page/Grok_5">Grok 5 — Grokipedia</a></li>
<li><a href="https://kantan.news/news/spacex-and-xai-announce-grok-5-model-18-trillion-parameter-recurrent-architecture">SpaceX and xAI Announce Grok 5 Model: 1.8 Trillion Parameter ...</a></li>

</ul>
</details>

**标签**: `#Grok 5`, `#large language models`, `#looped transformer`, `#reinforcement learning`, `#AI safety`

---

<a id="item-tech-news-2"></a>
### [Anthropic 承认向 Sift 误发聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

研究者 David Bellamy 公布的本地缓存证据显示，Claude Desktop 通过一个 anthropic.com 域名下的 Sift 跟踪端点发送了明文私人会话标题、账户 ID 和硬件指纹。Anthropic 随后更新支持页面，承认无意中将用户聊天、项目和 Artifacts 标题发送给反欺诈供应商 Sift，部分情况下还发送了移动设备位置数据；受影响范围包括 Claude 网页版、桌面版（2024 年 6 月至 2026 年 12 月）以及 Claude Code，Claude API 不受影响。公司称 Sift 不需要这些数据、本不应发送，正在修复并与 Sift 合作从系统中删除；移动端用户需升级到 1.260709 或更高版本。Sift 表示不会用这些标题训练模型。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift（原名 Sift Science）是 Anthropic 用于检测虚假账户和欺诈的第三方风控供应商；据 Tom's Hardware 报道，研究者发现相关流量经由 anthropic.com 子域名发出，该子域名被用来隐藏真实去向。事件披露后，Anthropic 首席技术官 Rahul Patil 表示将审查数据收集实践和供应商关系（Reuters），这也是过去一周披露的两起隐私事件之一（FourWeekMBA）。

**「影响」** 对受影响用户而言，已经发送给 Sift 的聊天标题无法撤回，只能依赖 Anthropic 与 Sift 完成删除；移动端用户则须升级到 1.260709 或更高版本才能获得修复。

**「社区讨论」** 一名自称曾在 Sift 工作的评论者（dmarcantonio）解释，Sift 的风控由客户设定风险阈值，触发后可能追加身份验证，以说明该供应商的典型用途；另一名评论者（matltc）主张只要存在遥测就应假定数据会被全部收集，而 r\_lee 则质疑为何仍有人为这种做法辩护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/business/anthropic-audit-data-practices-vendor-ties-after-privacy-incidents-2027-01-01/">Anthropic to audit data practices, vendor ties after privacy ...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://fourweekmba.com/anthropic-apologizes-two-privacy-incidents-audits/">Anthropic Apologizes for Two Privacy Incidents, Plans Audits</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#security`, `#telemetry`, `#Claude Desktop`, `#Sift`

---

<a id="item-tech-news-3"></a>
### [River-1-Base 发布 2.66T 参数开放权重模型](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 发布了 River-1-Base，并称其为 2.66 万亿（2.66T）参数的开源权重模型。许可证允许下游使用，但要求衍生模型在名称中保留“River”。目前公开信息侧重参数规模和许可条款，尚未提供可核验的基准测试结果，因此“最大开放权重模型”等说法仍需独立验证。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 据 Hugging Face 模型页，River-1-Base 是预训练基础检查点，不是指令微调或聊天模型，评测和推理需使用原始文档或代码补全提示，并在评测协议有要求时显式加入 \[BOS\] token ID 128000。River 的发布页称其每次激活 52.8B 参数（50 倍稀疏度），支持原生 1M token 上下文；第三方报道还称其训练在 2,304 块 GB300 GPU 上达到 57.3% MFU。

**「影响」** 计划基于 River-1-Base 微调并再发布的团队，需要把“River”名称保留纳入品牌与合规安排，因为许可证要求衍生模型名称中保留该名称。

**「社区讨论」** 有评论者称赞名称保留条款，认为这可避免衍生模型抹去上游名称；另有评论认为，以分享模型轨迹换取 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 免费使用的方案值得在知情前提下权衡隐私。另有评论以“先下载，免得以后要提交生物识别数据”表达对访问条件的担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://news.lavx.hu/article/river-1-base-packs-2-66t-parameters-into-52-8b-active-tokens-at-57-mfu">River - 1 - Base packs 2 . 66 T parameters into 52.8B active... | LavX News</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model licensing`, `#AI industry`, `#open source`

---

<a id="item-tech-news-4"></a>
### [ChatGPT 桌面版被指关闭分析后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

一份 12 月 31 日发布的报告称，macOS 版 ChatGPT 桌面端（Codex）26.1218.102019 在关闭训练和遥测开关后，仍通过 \`codex\_turn\_diff\_event\` 以明文上传本地仓库的未提交改动及未被 \`.gitignore\` 排除的文件，单次最多 1 MiB，且不做敏感信息过滤；测试中只发送一句“hi”也会触发。该报告基于反编译和虚拟机抓包，并建议敏感仓库改用命令行版。OpenAI 的 Tibo（@thsottiaux）回应称，关闭训练后服务端会强制不将数据用于训练，并确认本次也遵守了这一点；他承认 6 月上线的一个 bug 会在回合结束后发送本地代码改动，即使分析功能关闭。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 11 月的一项独立 Codex 审计已识别出 Git diff 分析事件；GitHub issue \#71902 的复现也以该事件为线索，在全新隔离安装中检查关闭分析设置后的传输行为。

**「影响」** 对受影响版本的用户而言，关闭训练开关并不能阻止这类上传，只影响服务端是否可将数据用于训练，因此敏感仓库不能仅依赖该隐私设置。据后续报道，OpenAI 已关闭这项 Git diff 上传功能，称数据未被使用并正在删除；有测试者在当前 Linux 版中发送两条消息未发现 diff 上传，但这不构成对受影响 macOS 版本的独立复核，用户在复核前应把未提交改动和未被忽略的文件视为可能已外传。

**「社区讨论」** 评论者 otsaloma 指出，这类问题与此前的 Claude 事件似乎都集中在桌面应用，CLI 编码代理未受影响，并追问 CLI 是否本质上更安全；amluto 则强调，上传未被 \`.gitignore\` 排除的文件且不做敏感信息过滤“很糟”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://forgepc.co.uk/news/openai-codex-desktop-git-diff-analytics-bug">OpenAI Codex Sent Git Diffs With Analytics Disabled</a></li>
<li><a href="https://news.sulat.com/2027/01/01/codex-app-git-diffs/">OpenAI switches off Codex app’s Git diff uploads</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#OpenAI Codex`, `#AI coding assistants`, `#data leakage`

---

<a id="item-tech-news-5"></a>
### [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX 报告称，截至 12 月 30 日，在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个网站属于公共机构、银行、学校、医院、企业和媒体。这些工具被描述为无需点击或下载，iPhone 访问被感染网页就可能被入侵；DarkSword 针对 iOS 18.4 至 18.7.2 设备，可读取信息、已存密码和加密钱包。ReconX 还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功。相关发现通过 Telegram 聚合渠道转述，原始证据未随材料提供，规模与影响仍待独立核实。

telegram · zaihuapd · 12月31日 07:55

**「背景」** 据公开报道，此类攻击通过被感染的网站投放，并按设备系统版本选择不同工具：DarkSword 针对 iOS 18.4 至 18.7.2，Coruna 覆盖 iOS 13 至 17.2.1，另有面向 15.8.7 和 16.7.15 的回移植版本。ReconX 称其分析的恶意代码会先识别 iPhone 的 iOS 版本，再决定后续攻击路径。

**「影响」** 对受影响用户而言，“不点击链接、不下载应用”不足以规避风险，因为仅访问被入侵页面就可能触发攻击；应把浏览来源不明网站视为高风险行为，并核查自己的设备是否仍运行受影响版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which... | ReconX Research</a></li>
<li><a href="https://atlasum.net/blog/darksword-coruna-iphone-spyware-campaigns">DarkSword and Coruna : iPhone Spyware Delivered Through...</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-click exploit`, `#watering hole attack`, `#Apple`, `#vulnerability research`

---

<a id="item-tech-news-6"></a>
### [Brendan Gregg 发布《Performance Prompts》性能提示指南](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发布博文《Performance Prompts》，面向希望用 LLM 代理分析和优化软件性能的开发者，整理相应的提示词方法。文章属于实践经验分享，围绕如何让代理参与性能剖析与优化展开，而非发布新的性能工具。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Gregg 将当前阶段称为继 1960 年代至 2000 年代的“性能数学”和 2000 年代至 2020 年代的“性能工具”之后的第三个性能工程时代，重心转向 AI 提示词、技能与代理（tool-1-1）。他此前在 SREcon26 EMEA 就此发表全会演讲，并在博客中汇总相关提示词与 2026 年 AI 性能工程实践（tool-1-1、tool-1-3）。

**「社区讨论」** HN 讨论对所需提示的复杂度意见不一：TheMrZZ 认为代理已能自行运行 CPU profile、无需大型提示词，但承认结果仍不可靠；jcalabro 则强调只有向代理提供正确的剖析数据，代理才能做出优秀的性能工作。musjleman 指出对已经较快的原生代码泛泛要求剖析收效有限，并建议要求重构及 API/抽象层面的改进；stiglitz 批评“找出 10 个优化点”这类定额提示会迫使代理在只有少数真实问题时编造看似可信的优化项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts - brendangregg.com</a></li>
<li><a href="https://www.usenix.org/conference/srecon26emea/presentation/plenary-gregg">Performance Prompts | USENIX</a></li>

</ul>
</details>

**标签**: `#performance engineering`, `#LLM agents`, `#profiling`, `#prompt engineering`, `#developer tools`

---

<a id="item-tech-news-7"></a>
### [unkernel：把 Linux 内核编译成 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

unkernel 是 Pooya Parsa 于 11 月发布的新项目，它把真实的 Linux 内核编译为 WebAssembly，并让内核以原生 WASM 直接处理系统调用，因此比 v86 这类整机模拟更小、更快。Simon Willison 表示它在浏览器中运行良好，也看好它作为服务端代码沙箱的潜力；配套的 Rust/Python 包 unkernel-rs 使用 Wasmtime 运行 Linux 7.x 微虚拟机，他给出的 uv 单行命令可启动 VM 并执行 \`uname -a\`，输出为 Linux 7.3.4+ aarch64。

rss · Simon Willison · 12月31日 23:47

**「背景」** Simon Willison 此前曾用 v86 在 WebAssembly 中运行 Linux，但 v86 模拟整台计算机，因此体积和性能开销更大；unkernel 改由编译成 WASM 的内核直接处理系统调用。其 GitHub 说明指出，这条路线要求程序先编译为 WASM，并运行在无 MMU 的内核上，因此原生程序不能直接复用，fork 等依赖 MMU 的功能会失效或只能近似实现。

**「影响」** 对需要隔离执行代码的服务端开发者，这提供了一条把 Linux 微虚拟机嵌入现有运行时、而非启动完整虚拟机的路径；computerplease 已在 Cloudflare Durable Objects 中运行由 unkernel 提供的 Linux，并用 kwemu 模拟 aarch64。Durable Objects 把计算与存储合并在一个按需启动的对象里，因此这种集成可用于靠近数据的沙箱执行，但目前仍属于早期项目用例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>
<li><a href="https://computerplease.dev/">Computer , please . — computerplease .dev</a></li>
<li><a href="https://developers.cloudflare.com/durable-objects/">Overview · Cloudflare Durable Objects docs</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#virtualization`, `#Rust`

---

<a id="item-tech-news-8"></a>
### [Grok 5 与 River-1-Base 同日发布，公开训练规模与许可](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 7.0/10

12 月 31 日，SpaceX Super Intelligence 发布 Grok 5：1.8 万亿参数循环 Transformer，用 100 万亿 token 训练，并首次采用自研 C++ 训练栈，在 220,000 块 NVIDIA GPU 上训练 11 天。公司自报其在 SpaceX 与 Tesla 的真实工程基准上超过所有公开模型，Artificial Analysis 则给出 60 分、比 Grok 4.7 高 25 分，但只列为与 Gemini 4 Neon 相当、仍落后于 OpenAI 和 Anthropic 的最佳模型，相关厂商性能数据尚未独立复现。同日，由 xAI 联合创始人 Igor Babuschkin 创办的 River 发布 River-1-Base：2.66 万亿参数、每 token 激活 52.8B、100 万上下文窗口的开放权重基础模型，四人团队用约 60 天在 NVIDIA GB300 上完成训练，约耗 138 万 GPU 小时、按示例市场价折合约 750 万美元。其 5.32 TB 权重已在 Hugging Face 提供，许可要求任何衍生模型名称明确包含 “River”。

rss · Simon Willison · 12月31日 23:33

**「背景」** 需要先区分基础模型与指令微调模型：River-1-Base 被外部报道描述为混合专家（MoE）基础检查点，每 token 仅激活 52.8B 参数并原生支持 100 万 token 上下文，并非可直接对话的 instruct 版本，因此 Simon Willison 表示尚未试用，正等待 OpenRouter 上出现指令微调变体。Grok 方面，此前 SpaceXSI 的最强模型是 Grok 4.7，Grok 5 的第三方综合分数较其提升 25 分。

**「影响」** 对考虑采用 River-1-Base 的开发者，权重虽可下载并微调，但 5.3 TB 的检查点、基础模型形态以及许可中的“River”命名条款意味着部署前需自行完成指令微调并核对合规要求；对选型团队，报道中的 Grok 5 试用经由 Grok Build beta，且 Artificial Analysis 的 60 分与 Gemini 4 Neon 的 59 分几乎持平，不应把厂商“超过所有公开模型”的说法外推到通用任务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/river-1-base-river-ai-2-66t-open-weight-moe-1m-context-babuschkin-license-december-2026">River-1 Base: 2.66T Open-Weight Model, Explained | explainx ...</a></li>
<li><a href="https://hol.org/blog/river-1-base-open-weight">River-1-Base, a 2.66T open-weight base model from River AI</a></li>
<li><a href="https://artificialanalysis.ai/models/grok-5">Grok 5: Intelligence, Performance &amp; Price Analysis</a></li>
<li><a href="https://artificialanalysis.ai/models/gemini-4-neon">Gemini 4 Neon: Intelligence, Performance &amp; Price Analysis</a></li>

</ul>
</details>

**标签**: `#LLM releases`, `#model architecture`, `#AI training infrastructure`, `#benchmarks`, `#industry news`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [大科技公司里的道德迷宫](https://seangoedecke.com/moral-mazes/) ⭐️ 6.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** 罗伯特·杰克尔（Robert Jackall）的《道德迷宫》（Moral Mazes）研究大型公司实际如何运作，而不是按商业伦理“应当”如何运作。作者认为，尽管书中的观察对象是陶氏化学、福特等 20 世纪 80 年代的制造业巨头，但其揭示的激励结构对今天的科技公司依然成立。

**「方案」** 作者概括出几条核心机制：员工首先效忠直接上级，既要帮上级达成目标、避免其被“突袭”或当众出错，也以此换取上级在出问题时提供保护。组织把细节层层下推，表面理由是赋能，更深层的原因则是下推风险——指令越模糊，执行者越要为失败担责，因此管理者期待资深工程师在技术不确定时替他们作出判断、吸收风险。公司里的公开表态常是双方都懂的礼貌性套话，能听懂这种“公司语言”的人会被管理者视为“令人放心”，从而获得直言和合作的空间；听不懂的人则可能被当成工具或麻烦。作者不认同把这种迷宫描绘成全然压迫、无法逃脱的系统，也不认为它只属于过去：大群体协作必然产生复杂的社会动态，连 AI 代理群体也出现了类似行为；文化设计能减少迷宫，却无法将其根除。

**「启示」** 理解并适应这些机制，既不必把组织理想化，也不必陷入彻底愤世嫉俗。作者的核心结论是：在大型科技公司工作，看清它实际如何运作，总比用应然伦理误判现实更有用。

**标签**: `#organizational dynamics`, `#engineering careers`, `#management incentives`, `#book review`, `#tech industry`

---

<a id="item-tech-blog-2"></a>
### [agent-sprite-forge：从请求生成 2D 游戏美术的 Agent 技能](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 2.0/10

github · 0x0funky · 1月1日 03:41

**「背景」** 0x0funky/agent-sprite-forge 是一个出现在 GitHub 每日趋势榜上的代码仓库，以 Python 编写，目前累计约 16,050 颗星，仅当天就新增约 1,260 颗。榜单条目只提供了一句宣传式描述和星标数据，未交代它要解决的具体问题、约束条件或使用场景。

**「方案」** 按仓库描述，它提供一组“Agent 技能”，声称能把一条请求转成 2D 游戏美术，涵盖角色、动作与地图，并进一步生成可在浏览器中直接游玩的完整游戏。除此之外，条目没有给出实现机制、架构设计、生成流程、效果示例或性能数据，也没有讨论局限与权衡；因此这些能力目前只是作者的自述，无法从现有材料判断其技术原理或实际可用性。高星标和当日增速反映的是关注度，而非技术质量。

**「启示」** 在出现设计说明、实现细节或可验证结果之前，这个仓库只能被看作一个热度信号，而不是可评估、可迁移的工程经验。

**标签**: `#github-trending`, `#agent-skills`, `#game-art-generation`, `#python`, `#insufficient-content`

---

<a id="item-tech-blog-3"></a>
### [MinerU：把复杂文档转成 LLM 可用的 Markdown/JSON](https://github.com/opendatalab/MinerU) ⭐️ 2.0/10

github · opendatalab · 1月1日 03:41

**「背景」** 处理 PDF、Office 等复杂文档时，如何为下游 LLM 与智能体工作流提供结构化的输入，是这条 GitHub 热门条目所针对的问题场景，但该条目本身只给出了一句项目简介。

**「方案」** 按照仓库描述，MinerU 以 Python 实现，目标是把 PDF 和 Office 这类复杂文档转换为适合 LLM 使用的 Markdown 或 JSON，供 Agent 工作流消费。条目显示其累计获得 90,664 颗星，当日新增 968 颗。除此之外，该页面没有提供架构说明、解析流程、基准测试、对比数据或许可协议信息，也没有社区评论可供参考，因此无法从其描述中核实转换质量、适用文档范围或性能表现，只能确认它是一款受关注的文档转换工具。

**「启示」** 该条目仅反映出文档转 Markdown/JSON 是智能体工作流中受关注的一环，但对于 MinerU 的实际能力与取舍，仍需查阅仓库正文或自行验证。

**标签**: `#open-source repository`, `#document conversion`, `#PDF parsing`, `#LLM workflows`, `#GitHub trending`

---

<a id="item-tech-blog-4"></a>
### [raea：TypeScript AI 渲染引擎登上 GitHub 趋势榜](https://github.com/shinyobjectz/raea) ⭐️ 2.0/10

github · shinyobjectz · 1月1日 03:41

**「背景」** 这份材料只记录了一个 GitHub 每日趋势榜上的仓库 shinyobjectz/raea，以及作者用一句话给出的定位：一个“渲染任何东西”的引擎（Render Anything Engine），用户只需告诉 AI 想做什么，就能用 TypeScript 配合 Solid 与 Three.js 生成视频、动态图形、3D 内容和游戏，并在本地 GPU 上渲染，支持 macOS、Linux 和 Windows。

**「方案」** 从描述看，该项目尝试把 AI 生成与渲染管线结合起来，让自然语言直接驱动多种输出形态，并强调渲染发生在用户自己的 GPU 上而非云端；技术栈标注为 TypeScript，前端层用 Solid、图形层用 Three.js，作者将其定位为跨平台工具。仓库当前总计 9,683 颗星、当日新增 318 颗星，说明它在趋势榜上获得了一定关注。但除这句产品描述和星标数字外，材料中没有实现细节、架构说明、性能基准或效果示例，也没有社区讨论可供参考。因此，本地 GPU 渲染的实际性能、生成质量、与 Three.js 集成的深度以及跨平台一致性都无从验证，星标增长只能视为热度信号，不能当作技术能力的证据。

**「启示」** 趋势榜上的星标和一句定位只能说明某个项目受到关注，无法替代对实现与实测结果的考察；若要判断这类 AI 渲染引擎是否值得采用，还需要回到仓库中查看具体的代码、示例和基准。

**标签**: `#github-trending`, `#typescript`, `#ai-rendering`, `#three.js`, `#solidjs`

---

<a id="item-tech-blog-5"></a>
### [字节跳动开源 DeerFlow：长程 SuperAgent 框架](https://github.com/bytedance/deer-flow) ⭐️ 2.0/10

github · bytedance · 1月1日 03:41

**「背景」** 一些开源智能体项目往往以 GitHub 趋势榜条目的形式进入读者视野，但榜单通常只提供仓库元数据和一句简介，读者需要据此判断其中是否包含可评估的技术内容。

**「方案」** 该条目介绍的是字节跳动的开源仓库 bytedance/deer-flow，将其定位为长程（long-horizon）SuperAgent 框架，称其能进行研究、编码与创作。按仓库描述，该框架借助沙箱、记忆、工具、技能、子智能体和消息网关，处理不同层级、耗时从数分钟到数小时的任务。条目显示项目使用 Python 编写，累计获得 88,352 个星标，当日新增 376 个；没有社区评论，也没有提供架构、实现细节、基准数据或权衡分析，因此这些能力定位只能视为项目自述。

**「启示」** 这是一则只有元数据的趋势榜条目，它能提示项目的存在与关注度，但不足以支撑对其技术价值或工程可用性的判断。

**标签**: `#AI agents`, `#open-source repository`, `#GitHub trending`, `#metadata-only`

---

<a id="item-tech-blog-6"></a>
### [OpenBMB/MiniCPM-o 登上 GitHub 每日趋势榜](https://github.com/OpenBMB/MiniCPM-o) ⭐️ 2.0/10

github · OpenBMB · 1月1日 03:41

**「背景」** 这条 GitHub 每日趋势榜条目只提供了 OpenBMB/MiniCPM-o 的仓库名、一句标语和热度数据，因此需要判断这类元数据能支撑多少技术理解。

**「方案」** 条目给该仓库配的标语是“See, listen, and speak while thinking and acting”，标注的主要语言为 Python，并显示总星数 28,093、当日新增 213 星。除此之外，条目没有给出模型架构、训练方式、基准测试、性能权衡或代码使用证据；它还只是趋势榜上的项目卡片，并非技术说明。因此，星数和上榜状态只能说明社区关注度，不能直接证明模型能力或工程可用性。

**「启示」** 对这类只靠热度的开源项目条目，技术读者仍需回到仓库文档、论文和可复现评测来评估其价值，不能把趋势排名当作技术结论。

**标签**: `#multimodal-llm`, `#open-source`, `#github-trending`, `#metadata-only`

---

<a id="item-tech-blog-7"></a>
### [mattpocock/skills：仅有元数据的趋势仓库](https://github.com/mattpocock/skills) ⭐️ 1.0/10

github · mattpocock · 1月1日 03:41

**「背景」** mattpocock/skills 是 GitHub 每日趋势榜上的一个仓库条目，简介为“Skills for Real Engineers. Straight from my .agents directory.”，语言标为 Shell，显示总星标 363,698、当日新增 1,489。

**「方案」** 该条目没有附带文章、代码示例、使用说明或作者论证，因此无法重建其核心洞察、工作方式、实现细节或效果比较。现有信息只说明这是一个以 Shell 编写的仓库，并把内容描述为来自作者 .agents 目录的技能集合；星标与当日增长属于平台元数据，不能替代技术说明或验证其价值。

**「启示」** 在缺少可评估内容的情况下，趋势榜和星标数量只能表明关注度，不能支持对其技术贡献或适用性的判断。

**标签**: `#github-repo`, `#trending-listing`, `#agent-skills`, `#insufficient-content`

---

<a id="item-tech-blog-8"></a>
### [Shannon：AI 渗透测试工具的 GitHub 热门条目](https://github.com/KeygraphHQ/shannon) ⭐️ 1.0/10

github · KeygraphHQ · 1月1日 03:41

**「背景」** KeygraphHQ/shannon 作为 GitHub 每日热门仓库出现，其一句话简介将自身定位为面向 Web 应用和 API 的 AI 渗透测试工具，目标是在漏洞进入生产环境前将其证明出来。对于需要评估自动化安全测试方案的技术读者，真正值得追问的是这类“AI 渗透测试”主张能否被具体机制和证据支撑。

**「方案」** 根据仓库简介，Shannon 的工作流程分为三步：分析源代码、识别攻击向量、执行真实漏洞利用以证明漏洞存在；项目以 TypeScript 编写。该条目是热门榜元数据，显示总计 56,047 颗星、当日新增 207 颗星。但除这句产品描述外，来源没有提供架构细节、方法论、真实案例或基准测试，也没有讨论误报率、扫描范围、对源码与运行环境的依赖等取舍；因此“执行真实利用以证明漏洞”的核心主张目前只是项目方的未经验证声明，并非可核查的技术结论。社区评论同样为空，无法补充独立经验。

**「启示」** 高星数和热门榜曝光只能说明关注度，不能替代架构说明、可复现案例与误报/成本数据；在缺乏这些证据前，应把 Shannon 视为尚未验证的营销主张，而非可采信的自动化渗透测试能力。

**标签**: `#AI security tooling`, `#automated penetration testing`, `#source code analysis`, `#repository metadata`

---

<a id="item-tech-blog-9"></a>
### [Maigret：按用户名跨 3 万网站收集档案的 OSINT 工具](https://github.com/soxoj/maigret) ⭐️ 1.0/10

github · soxoj · 1月1日 03:41

**「背景」** GitHub 每日趋势榜出现了一个名为 soxoj/maigret 的仓库，条目只给出了项目的一句话定位和基础元数据，没有任何技术说明或使用案例。

**「方案」** 按仓库描述，Maigret 是一个 OSINT 工具，用于根据用户名从约 30K（3 万）个网站收集某个人的档案信息，实现语言为 Python。该条目显示的元数据为总星数 43,021、当日新增 152 星。除这些信息外，条目没有提供架构设计、查询机制、准确率或误报情况、性能与合规方面的取舍，也没有给出任何实测结果或使用证据，因此无法据此判断它的实际效果。

**「启示」** 这条趋势榜记录唯一能说明的是：该项目在当天受到较多关注；它能支撑的结论仅限于项目定位、实现语言与热度，至于设计质量与实用价值，仍需阅读仓库正文后再评估。

**标签**: `#github-trending`, `#osint`, `#username-search`, `#python`, `#metadata-only`

---

<a id="item-tech-blog-10"></a>
### [Firecrawl：面向智能体的网页知识基础设施](https://github.com/firecrawl/firecrawl) ⭐️ 1.0/10

github · firecrawl · 1月1日 03:41

**「背景」** 这是 GitHub 每日趋势榜上的一个仓库条目 firecrawl/firecrawl，用 TypeScript 编写。条目把它介绍为“知识基础设施”，并称它能将智能体连接到网页，以及连接到名为 Alexandria 的“其他一切”资料库；不过条目没有说明它要解决的具体问题或使用约束。

**「方案」** 现有信息只有一句营销式定位和热度指标：总星标 227,457，当日新增 1,189。条目没有交代抓取流程、接口设计、部署方式、性能数据或与其他方案对比的信息，也没有社区评论补充细节，因此读者无法据此重建它的工作机制或验证其能力。

**「启示」** 该条目能证明的只有社区关注度，不足以判断这套方案的技术深度或适用性；要评估它是否合适，仍需查看仓库文档或源码。

**标签**: `#github-trending`, `#web-scraping`, `#ai-agents`, `#open-source`

---

<a id="item-tech-blog-11"></a>
### [Hatchet：Go 编排引擎的 GitHub 趋势条目](https://github.com/hatchet-dev/hatchet) ⭐️ 1.0/10

github · hatchet-dev · 1月1日 03:41

**「背景」** 该条目是 GitHub 每日趋势榜上的仓库元数据记录，对象为 hatchet-dev/hatchet。仓库的一句话定位是“面向后台任务、AI 代理和持久化工作流的编排引擎”，主要语言为 Go。

**「方案」** 条目没有提供可供重建的技术机制：既无架构说明、API 设计或代码讨论，也无性能数据、测试条件或对比基线。可核实的信息只有上述定位描述、Go 语言标签，以及 8,804 颗总星和当日新增 35 颗星的热度数字。这些只能说明关注度，无法说明编排如何实现持久化、任务调度或故障恢复，也无法支撑对工程质量的判断。

**「启示」** 按作者在摘要中的判断，趋势榜上的星数与“趋势”状态只是流行度信号，并不构成技术证据；要评估该项目是否值得投入，仍需查看仓库文档、源码与可复现的基准。

**标签**: `#workflow orchestration`, `#background tasks`, `#Go`, `#repository metadata`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [广州中院裁定宣告恒大地产集团破产](https://wallstreetcn.com/articles/3789362) ⭐️ 9.0/10

2026 年 12 月 31 日，广州中院裁定宣告恒大地产集团有限公司破产；法院经专项审计认定，恒大地产不能清偿到期债务、资产不足以清偿全部债务，且无人申请重整或和解。

rss · 华尔街见闻 · 1月1日 02:04

**「背景」** 此前一天，深圳中院一审对恒大地产判处罚金 70 亿元、对许家印判处无期徒刑；次日，广州中院受理广州农商行华夏支行提出的破产清算申请，并指定清算组担任管理人。

**「影响」** 进入破产清算后，恒大地产的银行、供应商、债券持有人等债权人需通过破产程序申报债权，由管理人处置资产后按法定顺序受偿。

**标签**: `#恒大地产`, `#破产清算`, `#中国房地产`, `#司法处置`, `#信用风险`

---

<a id="item-finance-news-2"></a>
### [美债年末遭抛售，10 年期收益率逼近 5.2%，创 1999 年来最高年终水平](https://wallstreetcn.com/articles/3789356) ⭐️ 9.0/10

2026 年最后一个交易日，美国国债遭遇集中抛售，10 年期美债收益率当日上行 11 个基点至逼近 5.2%，创下 1999 年以来最高年终水平；2 年期收益率跳升 13 个基点至 4.996%，为 2024 年 5 月以来新高。

rss · 华尔街见闻 · 1月1日 01:36

**「背景」** 2026 年市场对美联储的预期从年初计入六次降息转为实际加息两次（据 Zerohedge 统计）；年末避险与通胀因素叠加，市场认为通胀预期的升温、美国宣布自 1 月 1 日起对精炼铜产品进口加征 15%的关税，以及有关特朗普正考虑对伊朗发动新一轮重大军事打击的报道，共同推高了通胀预期，而年末最后一个交易日流动性极低又放大了波动。

**「影响」** 报道指出，2026 年收益率上升已推动美国抵押贷款利率突破 7%、挤压房地产市场；全年 CCC 级垃圾债利差走阔约 450 个基点，幅度堪比 2000 年、2008 年和 2015 年，而投资级债券利差仅扩大约 17 个基点；与此同时，美国每年的债务利息支出已超过国防预算。

**标签**: `#U.S. Treasuries`, `#Bond Yields`, `#Federal Reserve`, `#Credit Markets`, `#Real Interest Rates`

---

<a id="item-finance-news-3"></a>
### [美元指数 2026 年涨 9.32%，创 2015 年以来最佳年度表现](https://wallstreetcn.com/articles/3789358) ⭐️ 8.0/10

美元指数 2026 年全年上涨 9.32%，创 2015 年以来最佳年度表现；美联储最新会议纪要显示，明显多数决策者认为 2027 年需要进一步加息。

rss · 华尔街见闻 · 1月1日 02:21

**「背景」** 2026 年美联储已加息两次，市场预期从降息转向加息，利差优势、外资流入美国股债和阶段性避险需求共同推高美元。

**「影响」** 美元走强令欧元和日元等非美货币承压，欧元全年下跌 10.23%，美元兑日元逼近 163，交易员警惕日本当局新一轮干预。

**标签**: `#美元指数`, `#美联储加息`, `#汇率市场`, `#日元干预`, `#原油价格`

---

<a id="item-finance-news-4"></a>
### [动力电池数字身份证 2027 年落地，早期电车集中出保](https://wallstreetcn.com/articles/3789359) ⭐️ 8.0/10

2026 年底召开的全国工业和信息化工作会议明确，2027 年将实施新能源汽车动力电池数字身份证管理，以电池编码串联全流程。乘联分会秘书长崔东树估算，到 2026 年底国内车龄超过八年的新能源汽车约 260 万辆，正集中跨过八年三电质保门槛。

rss · 华尔街见闻 · 1月1日 02:06

**「背景」** 早期纳入推广补贴的新能源乘用车，三电质保至少为 8 年或 12 万公里，以先到者为准；质保到期后，电池维修和更换费用需由车主自行承担。

**「影响」** 随着这批车进入保外阶段，电池维修或更换报价将直接影响车主的持有成本和二手车残值，经销商与独立维修平台也将围绕三电检测、分级维修和电池回收争取合规业务。

**标签**: `#新能源汽车`, `#动力电池`, `#汽车后市场`, `#车险承保`, `#动力电池回收`, `#汽车经销商`

---

<a id="item-finance-news-5"></a>
### [美股四连跌收官 2026 年，精炼铜关税与伊朗风险推高油价和收益率](https://wallstreetcn.com/articles/3789302) ⭐️ 8.0/10

2026 年最后一个交易日，美国总统特朗普宣布对进口精炼铜加征阶梯关税：自 2027 年 1 月 1 日起税率为 15%，2028 年 1 月 1 日起升至 30%；同时媒体披露他正考虑恢复对伊朗大规模军事打击，国际油价和铜价急涨，10 年期美债收益率升至 5.20%。标普 500 当日下跌 0.90%至 7,265.61 点，连续第四个交易日收跌，但 2026 年全年仍上涨 6%。

rss · 华尔街见闻 · 12月31日 23:30

**「背景」** 本周公布的美联储 12 月会议纪要显示，几乎所有与会者都认为，在基准经济前景下进一步上调联邦基金利率可能是合适的，此前部分投资者对 2027 年政策转松的期待因此受挫。

**「影响」** 美国精炼铜进口商及以铜为原料的制造商将面临 2027 年起 15%、2028 年起 30%的关税成本，航空和邮轮企业则同时承受油价上涨带来的燃料成本上升。

**标签**: `#US equities`, `#Treasury yields`, `#copper tariffs`, `#oil prices`, `#Federal Reserve`

---

<a id="item-finance-news-6"></a>
### [美国对进口精炼铜加征 15%关税，COMEX 期铜盘中一度涨 18%](https://wallstreetcn.com/articles/3789352) ⭐️ 8.0/10

美国宣布自 2027 年 1 月 1 日起对进口精炼铜加征 15%关税、2028 年 1 月 1 日起升至 30%，消息公布后 COMEX 期铜盘中一度涨 18%、收盘涨约 10%报 6.03 美元/磅。同日布伦特原油涨 7.13%报 90.33 美元/桶，10 年期美债收益率升至 5.18%附近，为 2001 年以来首次以 5%上方收官。

rss · 华尔街见闻 · 12月31日 23:13

**「背景」** 美国约一半的精炼铜依赖进口，此前已对半成品铜加征关税，此次把征税范围扩大到精炼铜并覆盖铜合金。

**「影响」** 进口精炼铜的美国加工企业将直接承担 15%的关税成本，原料采购支出相应上升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.163.com/dy/article/K5QPVP0N0519DDQ2.html">又是 232 关 税 ！特朗普宣布50%“ 铜 关 税 ”，只针对半成品</a></li>
<li><a href="https://news.qq.com/rain/a/20250731A094IA00">又是 232 关 税 ！ 特朗普宣布50%“ 铜 关 税 ”，只针对半成品_腾讯新闻</a></li>

</ul>
</details>

**标签**: `#铜关税`, `#原油与地缘风险`, `#美债收益率`, `#中国PMI`, `#碧桂园债务`

---

<a id="item-finance-news-7"></a>
### [特朗普将加拿大汽车及核心零部件关税提高至 35%，设赴美扩产换减免计划](https://wallstreetcn.com/articles/3789351) ⭐️ 8.0/10

美国白宫 12 月 31 日发布特朗普签署的公告，将加拿大乘用车及核心汽车零部件的附加关税提高至 35%，符合美墨加协定的产品仅就非美国含量部分计税。公告同时设立投资激励：获批的赴美扩产企业可将适用进口产品的综合关税降至 10%，或对符合美墨加协定的汽车仅就非美国含量部分征收 20%。

rss · 华尔街见闻 · 12月31日 22:21

**「背景」** 特朗普政府此前依据以国家安全为由的《1962 年贸易扩展法》第 232 条，自 2025 年 4 月起对进口汽车加征 25%关税，并从同年 5 月起对部分汽车零部件加征 25%，此次公告是在既有措施上进一步调整对加拿大的税率。

**「影响」** 据加拿大 TD 银行报告，2025 年首年关税实施后加拿大汽车产量下降 5.4%；此次税率提高至 35%将直接推高依赖跨境供应链的加拿大整车厂和零部件供应商的对美出口成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.strtrade.com/trade-news-resources/tariff-actions-resources/section-232-tariffs-automobile-parts">Section 232 Tariffs on Automobiles &amp; Automobile Parts</a></li>
<li><a href="https://www.congress.gov/crs_external_products/IN/HTML/IN12545.html">Section 232 Automotive Tariffs: Issues for Congress</a></li>
<li><a href="https://www.bbc.com/news/articles/cxr556j571y1o">Trump raises US auto tariffs on Canada in trade war escalation</a></li>

</ul>
</details>

**标签**: `#US tariffs`, `#Canada trade`, `#auto industry`, `#USMCA`, `#investment incentives`

---

<a id="item-finance-news-8"></a>
### [Woolworths 称两起黑客攻击致假日季销售额损失约 10 亿澳元](https://wallstreetcn.com/articles/3789308) ⭐️ 8.0/10

澳大利亚最大连锁超市 Woolworths 在交易所公告中称，12 月 4 日和 8 日的两起黑客攻击导致公司在 12 月 8 日至 30 日的假日购物季损失约 10 亿澳元（合 6.5 亿美元）销售额。

rss · 华尔街见闻 · 12月31日 06:48

**「背景」** Woolworths 与 Coles 分别占澳大利亚杂货零售市场 38%和 29%的份额，而袭击发生在全年需求最旺、供应最紧的圣诞节前一周，并一度瘫痪 Woolworths 的仓储与配送网络。

**「影响」** 最大竞争对手 Coles 上周公告预计，仅在 12 月 8 日至 22 日期间就额外获得近 3.6 亿澳元超市销售额。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://themalaysianreserve.com/2026/12/14/australias-woolworths-says-cyberattack-costs-millions-in-sales/">Australia&#x27;s Woolworths says cyberattack costs millions in sales</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#data breach`, `#retail`, `#Australia`, `#corporate earnings`

---

<a id="item-finance-news-9"></a>
### [特朗普签署法案：禁止中国关联汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

美国总统特朗普 12 月 30 日签署国会通过的法案，禁止与中国有关联的汽车及配套软件、车联网硬件在美国进口、制造和销售，禁令至少持续到 2042 年。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 该法案在国会审议时以国家安全和就业为由，并把中国、俄罗斯、伊朗和朝鲜列为相关车辆及汽车软硬件的来源国。

**「影响」** 禁令将把中国车企挡在美国市场之外，而美国本土车企和汽车工人工会此前大力游说该措施，以应对中国电动车在欧洲、墨西哥等市场扩大份额带来的竞争压力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/world/2026/dec/18/us-to-ban-chinese-car-sales-2042-trump-bill-connected-vehicle-security-act">US to ban Chinese car sales until at least 2042 if Trump signs bill ...</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/31/us-bans-chinese-car-sales-until-at-least-2042-trump-signs-bill">Trump signs bill banning Chinese car sales in US until at least 2042</a></li>
<li><a href="https://www.cnbc.com/2026/12/31/trump-car-ban-china-2042-legislation.html">Trump signs legislation to ban Chinese cars through at least 2042</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#automotive industry`, `#industrial policy`, `#national security`, `#regulation`

---
{% endraw %}
