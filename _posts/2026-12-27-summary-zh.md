---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

{% raw %}
> 从 55 条内容中筛选出 18 条重要资讯。

---

**科技新闻**
1. [黑客借 AI 入侵 50 多家支付机构银企直连结算账户](#item-tech-news-1) ⭐️ 8.0/10
2. [Proxmox VE spiceterm 漏洞可致容器控制台用户取得宿主机 root](#item-tech-news-2) ⭐️ 7.0/10
3. [朝鲜黑客借美国 AI 窃取逾 1400 人文件](#item-tech-news-3) ⭐️ 7.0/10
4. [agent-wechat 宣称以纯 Rust 从零复刻微信原生协议](#item-tech-news-4) ⭐️ 7.0/10

**科技博客**
1. [reverse-api-engineer：将网站逆向为类型化 API 客户端](#item-tech-blog-1) ⭐️ 2.0/10
2. [thesysdev/openui：仅有 Trending 元数据的仓库条目](#item-tech-blog-2) ⭐️ 2.0/10
3. [阿里开源 Go 编写的混合架构代码审查工具](#item-tech-blog-3) ⭐️ 2.0/10
4. [google-gemini/demolab：仅有元数据的 Gemini 演示仓库](#item-tech-blog-4) ⭐️ 2.0/10
5. [agegr/pi-web：pi 编程代理的 Web UI](#item-tech-blog-5) ⭐️ 2.0/10
6. [Horizon：AI 驱动的双语新闻雷达](#item-tech-blog-6) ⭐️ 1.0/10
7. [agent-sprite-forge：用 Agent 技能生成 2D 游戏美术](#item-tech-blog-7) ⭐️ 1.0/10
8. [UI/UX Pro Max Skill：AI 设计技能仓库](#item-tech-blog-8) ⭐️ 1.0/10
9. [google/or-tools 登上 GitHub 每日趋势榜](#item-tech-blog-9) ⭐️ 1.0/10
10. [Anthropics/claude-code-action GitHub 趋势条目](#item-tech-blog-10) ⭐️ 1.0/10

**财经新闻**
1. [美银调查：56%受访基金经理预计半年内头部 AI 投资方将削减开支](#item-finance-news-1) ⭐️ 8.0/10
2. [摩根士丹利 2027 年展望：AI 仍是核心动力，但电力缺口扩大](#item-finance-news-2) ⭐️ 7.0/10
3. [国家统计局：1—11 月规模以上工业企业利润同比增长 14.8%，电子行业利润增长 1.0 倍](#item-finance-news-3) ⭐️ 7.0/10
4. [财新：50 多家第三方支付机构银企直连接口遭 AI 辅助入侵，个别企业被盗划数百万元](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [黑客借 AI 入侵 50 多家支付机构银企直连结算账户](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 8.0/10

财新 12 月 26 日援引多位支付行业人士报道，50 多家中国第三方支付机构的银企直连业务端口结算账户遭黑客借助 AI 工具入侵，个别企业账户被盗划数百万元，最近一波攻击发生在 12 月 24 日夜间。报道称，攻击路径指向企业侧 ERP、OA 系统：黑客利用漏洞进入并修改系统代码后，向银行下发划款指令；两名人士证实，一家出现资金损失的企业所用银企直连接口由上海某第三方支付机构的代理商（即第四方机构）提供。财新称，这是 2026 年 9 月末以来黑客借 AI 密集攻击全球金融系统浪潮中的首个中国内地案例。上述信息来自行业人士，报道未披露涉事机构名称、具体漏洞或攻击技术细节。

telegram · zaihuapd · 12月26日 15:08

**「背景」** 银企直连通常让企业 ERP 或财务系统与银行系统直接对接，用于查询账户和发起划款指令，因此企业侧系统一旦失陷，攻击者可能沿接口向银行发送转账请求。报道所称的第四方机构是支付机构代理商，通常位于支付机构与商户之间，提供接口集成或技术服务；本案中受损企业使用的银企直连接口即由这类代理商提供。

**「影响」** 这一路径表明，使用银企直连的企业即使银行账户本身未被直接攻破，只要 ERP、OA 系统及接口权限失守，仍可能被伪造划款指令。相关企业需要核查接口的划款权限、审批控制和操作日志，支付服务商也需排查其代理接入环节的安全责任边界。

**标签**: `#cybersecurity`, `#AI-assisted attacks`, `#payment systems`, `#fintech`, `#China`

---

<a id="item-tech-news-2"></a>
### [Proxmox VE spiceterm 漏洞可致容器控制台用户取得宿主机 root](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) ⭐️ 7.0/10

Proxmox VE 披露的 CVE-2026-157312 涉及 spiceterm 控制台服务，可让已登录宿主机并对容器拥有 VNC/SPICE 控制台权限的用户以 root 身份在宿主机执行命令。该问题需要特定的委派权限，并非无需认证的默认容器逃逸。

hackernews · acossta · 12月26日 17:35 · [社区讨论](https://news.ycombinator.com/item?id=51063954)

**「背景」** 公开漏洞记录显示，CVE-2026-157312 是 Proxmox VE 的 spiceterm 3.4.3 之前版本中的整数溢出，而 spiceterm 在宿主机上以 root 运行。研究人员称已在 Proxmox VE 9.3（spiceterm 3.4.2）上复现从容器或 VM 控制台接管宿主机，更早版本的情况则依据源码分析。

**「影响」** Proxmox 的 LXC 容器直接运行在宿主机内核上，因此把容器控制台权限委派给低信任用户时，该漏洞会把风险从单个容器扩大到整个宿主机节点；管理员应将这类控制台权限按宿主机级权限管理并限制委派范围。

**「社区讨论」** 评论者 Normal\_gaussian 澄清，利用前提是已登录 Proxmox 宿主机且拥有容器的 VNC/SPICE 控制台读取权限，因此这不是容器逃逸，并认为对多数部署影响有限；prateevk 则担心在容器化恶意软件沙箱中会危及宿主机。另一些评论者争论 LXC 是否应被 microVM 取代，lousken 表示自己尚未在生产环境见过 LXC，认为它更适合家庭实验室和测试环境。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root">Proxmox VE CVE - 2026 - 157312 : Console Flaw Lets Container Users...</a></li>
<li><a href="https://brandefense.io/knowledge-hub/vulnerabilities/cve-2026-157312/">CVE - 2026 - 157312 : Proxmox Console RCE, Fix Status</a></li>
<li><a href="https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/">CVE - 2026 - 157312 | Proxmox VE &lt;= 9.3: hypervisor... | John Jean</a></li>
<li><a href="https://www.techeia.com/blog/install-configure-proxmox-ve-8-home-lab">Proxmox VE 8 Installation &amp; Configuration Guide ( 2026 ) | Techeia</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#Proxmox VE`, `#privilege escalation`, `#virtualization`, `#containers`

---

<a id="item-tech-news-3"></a>
### [朝鲜黑客借美国 AI 窃取逾 1400 人文件](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 7.0/10

《华尔街日报》调查报道称，朝鲜黑客使用美国 AI 工具开发恶意软件，其相关服务器存有从逾 1,400 名受害者处窃取的文件。报道称，在今年 10 月币安 60 亿美元失窃案之前，该团伙已入侵至少 5 名币安员工的电脑，其中 2 人为高管。黑客的 Claude 聊天标题显示，他们试图窃取密码和键盘输入；常见手法是借虚假视频通话偷录受害者，并诱导对方“更新”应用以植入恶意软件，盗取加密货币后再用录像诱骗下一人。目前提供的转述仅包含调查摘要，未给出更多技术细节。

telegram · zaihuapd · 12月26日 05:56

**「背景」** 据 TechCrunch 转述，此次报道涉及的美国 AI 工具包括 Google 的 Gemini、Anthropic 的 Claude、OpenAI 的 ChatGPT 和 xAI 的 Grok。
《华尔街日报》调查还称，10 月的 60 亿美元币安失窃案并非朝鲜操作人员首次侵入这家全球最大加密货币交易所。

**「影响」** 美国联邦调查局将 10 月逾 60 亿美元的币安失窃案归因于朝鲜，而《福布斯》报道称，该案始于一名工程师的笔记本电脑。对加密货币交易所及其员工而言，这意味着看似普通的视频通话和“应用更新”请求已成为高风险入口，需要通过官方渠道核验更新来源并限制员工设备权限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/26/north-korean-crypto-hacks-are-reportedly-powered-by-ai-and-social-engineering/">North Korean crypto hacks are reportedly powered by AI and ...</a></li>
<li><a href="https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b">North Korea’s Hackers Used American AI to Steal Faces, Files ...</a></li>
<li><a href="https://www.fbi.gov/investigate/cyber/alerts/2026/north-korea-responsible-for-6-billion-binance-attack">North Korea Responsible for $6 Billion+ Binance Attack — FBI</a></li>
<li><a href="https://www.forbes.com/sites/digital-assets/2026/10/30/binances-63-billion-hack-started-with-one-engineers-laptop/">Binance $6.3 Billion Crypto Hack: What Happened - Forbes</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI misuse`, `#nation-state threats`, `#cryptocurrency theft`, `#malware`

---

<a id="item-tech-news-4"></a>
### [agent-wechat 宣称以纯 Rust 从零复刻微信原生协议](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10

一条 Telegram 科技投稿帖文介绍了名为 thisnick/agent-wechat 的 GitHub 项目。帖文称该项目是纯 Rust 从零实现的独立微信客户端：它不使用官方客户端、DLL Hook 或 RPA，而是自行复刻微信原生协议栈，并直接对官方 Linux 版加密数据库做原地读写；它不依赖 OpenSSL，还可以编译到 WASM 供第三方复用。帖文列出的功能范围包括一对一及群组音视频通话、SILK 语音、视频号、朋友圈、收藏笔记、转账红包、公众号和小程序；架构上，它以同一套 Rust 实现同时提供跨平台桌面端、CLI、HTTP/SSE/WebSocket API 与 AI Agent 插件。帖文还称，作者在不到 11 个月内以几乎单人加 AI 协作的方式写下约 75 万行代码。上述说法仅来自这一条帖文，未附第三方验证；代码规模与功能完整性仍属未经独立核实的声明。

telegram · zaihuapd · 12月26日 14:33

**「背景」** 此前在微信上实现自动化，通常需要借助 GUI 点击、无障碍抓取、VNC 容器或 Windows DLL/内存 Hook 等手段，而这些手段会随着官方客户端更新而失效（tool-1-1）。agent-wechat 的做法是跳过这些中间层，直接在 Rust 中与微信通信；项目 Releases 页面显示，它以 wechat-protocol、wechat-profile 等 Rust crate 形式发布，并持续加入与朋友圈置顶相关的协议编解码及读取接口（tool-1-3）。

**「影响」** 对打算把它当作自动化客户端的开发者或 AI Agent 通道的人来说，它目前只适合列为待验证的候选方案：帖文未提及许可证、账号合规与风控后果，也没有给出功能覆盖范围的逐项证据或可复现的测试结果。因此，采用前应自行审查代码，并逐项核对宣称能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/thisnick/agent-wechat">GitHub - thisnick/agent-wechat: Open source WeChat client ...</a></li>
<li><a href="https://github.com/thisnick/agent-wechat/releases">Releases · thisnick/agent-wechat · GitHub</a></li>

</ul>
</details>

**标签**: `#Rust`, `#reverse engineering`, `#open source`, `#WeChat`, `#AI agents`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [reverse-api-engineer：将网站逆向为类型化 API 客户端](https://github.com/kalil0321/reverse-api-engineer) ⭐️ 2.0/10

github · kalil0321 · 12月27日 03:46

**「背景」** 把网站变成可编程调用的接口，通常需要人工分析其请求、鉴权与响应结构，再手写带类型定义的客户端并长期维护。

**「方案」** GitHub 每日趋势榜上的 kalil0321/reverse-api-engineer 是一个用 Python 编写的工具，仓库描述称它可以把任意网站逆向为带类型的 API 客户端，并可与 Claude Code、Codex、Cursor 和 OpenCode 等编程助手配合使用。该仓库合计获得 13,073 个星标，其中单日新增 1,380 个。需要注意的是，当前可见的信息仅是一条趋势榜单条目，包含名称、一句话简介、语言和星标数，没有提供任何实现细节、使用示例、效果验证或局限性讨论，因此无法从这份材料判断其具体的类型生成方式、支持的认证场景或逆向过程的可靠性。

**「启示」** 这条记录只说明有一个把网站转为类型化 API 客户端的工具受到大量关注，星标增长代表的是热度而非能力证明，要评估它是否值得使用仍需阅读仓库本身的文档与代码。

**标签**: `#developer-tools`, `#api-client-generation`, `#reverse-engineering`, `#github-trending`

---

<a id="item-tech-blog-2"></a>
### [thesysdev/openui：仅有 Trending 元数据的仓库条目](https://github.com/thesysdev/openui) ⭐️ 2.0/10

github · thesysdev · 12月27日 03:46

**「背景」** 该条目是 GitHub 日榜上的仓库 thesysdev/openui，描述只有一句“The Open Standard for Generative UI”，语言为 TypeScript，累计约 26,893 星、当日新增 938 星。生成式 UI 指由模型生成界面结构而非固定模板，但条目本身没有给出任何问题背景或约束说明。

**「方案」** 条目未提供作者的设计思路、核心机制、实现细节或验证结果：既没有说明所谓“开放标准”包含什么规范、由谁维护、与其他 UI 方案如何取舍，也没有性能、兼容性或采用情况的证据。因此可复述的事实仅限仓库名、单句描述、编程语言和星标数字，无法据此重建其技术方案或判断其成熟度。

**「启示」** 星标数只是流行度信号，不能替代规范文档与实现证据；要评估该项目，需直接查看仓库内容后再作判断。

**标签**: `#generative UI`, `#TypeScript`, `#GitHub trending`, `#metadata-only`, `#open standard`

---

<a id="item-tech-blog-3"></a>
### [阿里开源 Go 编写的混合架构代码审查工具](https://github.com/alibaba/open-code-review) ⭐️ 2.0/10

github · alibaba · 12月27日 03:46

**「背景」** 这是一条 GitHub 每日趋势榜上的仓库条目：阿里巴巴开源的 open-code-review，用 Go 编写。条目把它定位为面向大规模使用场景的代码审查工具，但没有说明它要解决的具体痛点，也没有交代既有纯静态分析或纯 LLM 审查方案为何不够用。

**「方案」** 按条目的说法，该工具的核心是一套“混合架构”：把确定性流水线与 LLM Agent 结合起来，在代码行级别输出精确评论；内置多语言规则集，覆盖空指针、线程安全、XSS 和 SQL 注入等类别，并兼容 OpenAI 与 Anthropic 的模型接口。这些优势来自项目方的宣传性描述，条目只把它们列成功能要点：确定性规则与 LLM Agent 如何分工、如何合并两者的结论，都没有展开；规则集的具体语言范围和检测能力级别也没有给出。对“安全、快速、高效、在阿里规模下久经考验”这类说法，条目同样没有提供架构细节、对比基线、基准测试数据或使用经验来支撑。条目唯一给出的量化信息是仓库热度：约 6.2 万星标、单日新增 433 星，这反映的是关注度而非技术效果。

**「启示」** 这条趋势榜条目说明，大厂开源的“规则引擎 + LLM Agent”混合代码审查方案受到较多关注，但在缺少架构说明、规则覆盖细节和评测证据之前，读者只能把它当作功能宣传，而无法据此判断它是否值得引入实际工程流程。

**标签**: `#static-analysis`, `#code-review`, `#llm-agents`, `#go`, `#github-trending`

---

<a id="item-tech-blog-4"></a>
### [google-gemini/demolab：仅有元数据的 Gemini 演示仓库](https://github.com/google-gemini/demolab) ⭐️ 2.0/10

github · google-gemini · 12月27日 03:46

**「背景」** 该条目来自 GitHub 每日趋势榜，展示的是 google-gemini/demolab 仓库，而非一篇技术文章。页面仅提供仓库名称、一句话描述、编程语言和星标数据，因此无法据此了解其设计动机或工程背景。

**「方案」** 仓库描述称，其包含用于构建和复现 Gemini 模型演示的技能、提示词和脚本，主要语言为 JavaScript。条目显示其总星标数为 10,840，当日新增 740 星。不过，所给内容没有代码示例、实现细节、设计说明、基准测试或权衡讨论，也没有社区评论，无法判断这些演示如何组织、复现效果如何或存在哪些限制。

**「启示」** 这些信息只表明该仓库受到关注，并不能证明其技术深度或可迁移洞见；要评估其价值，仍需查看原始仓库中的代码与文档。

**标签**: `#Gemini API`, `#prompt engineering`, `#demo scripts`, `#GitHub trending`, `#metadata only`

---

<a id="item-tech-blog-5"></a>
### [agegr/pi-web：pi 编程代理的 Web UI](https://github.com/agegr/pi-web) ⭐️ 2.0/10

github · agegr · 12月27日 03:46

**「背景」** agegr/pi-web 出现在 GitHub 每日 trending 榜单上，描述只有一句“pi 编程代理的 Web UI”，编程语言为 TypeScript。榜单条目没有交代它要解决什么问题，也没有说明现有方案哪里不足或具体约束是什么。

**「方案」** 现有信息只显示这是一个用 TypeScript 写的、面向 pi 编程代理的网页界面。榜单给出的热度数字是总星标 9,342、当日新增 157 星，但没有社区评论，也没有设计动机、架构说明、实现细节、取舍或实测结果。由于只是热门仓库列表，读者无法评估它的技术深度或可迁移经验，星标数也只能反映关注度。

**「启示」** 这个条目更适合当作线索，而不是技术参考：在星标数字背后，还需要直接阅读仓库源码与文档，才能判断它的实际价值。

**标签**: `#insufficient-content`, `#typescript`, `#coding-agent`, `#web-ui`, `#repository-listing`

---

<a id="item-tech-blog-6"></a>
### [Horizon：AI 驱动的双语新闻雷达](https://github.com/Thysrael/Horizon) ⭐️ 1.0/10

github · Thysrael · 12月27日 03:46

**「背景」** 持续跟踪新闻的成本很高，因此个性化、自动化的每日摘要成了一种常见需求；Horizon 正是面向这一场景的仓库。

**「方案」** Horizon 是一个用 Python 编写的开源仓库，自我描述为“你自己的 AI 驱动的新闻雷达”，会生成英文与中文的每日简报。该仓库出现在 GitHub 每日趋势榜上，共有 19,777 个星标，当日新增 1,276。但这个列表条目只提供了一句话简介和仓库元数据，没有说明它如何抓取新闻源、调用哪些模型、如何调度任务或实际效果，因此无法据此判断其实现质量。

**「启示」** 星标增长只能说明关注度，不能替代技术证据；要评估这类 AI 摘要工具，仍需查看项目文档与实现细节。

**标签**: `#GitHub repository`, `#AI news summarization`, `#metadata only`, `#no technical content`

---

<a id="item-tech-blog-7"></a>
### [agent-sprite-forge：用 Agent 技能生成 2D 游戏美术](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 1.0/10

github · 0x0funky · 12月27日 03:46

**「背景」** 2D 游戏中的角色、动作与地图素材通常依赖专门的美术制作，因此有项目尝试让 AI Agent 直接从自然语言请求生成这些资源。

**「方案」** 0x0funky/agent-sprite-forge 是一个用 Python 编写的 GitHub 项目，按项目描述，它提供一组 Agent 技能，能把一次请求转成二维游戏美术，包括角色、动作和地图，并进一步扩展为可在浏览器中直接游玩的完整游戏。仓库数据方面，该项目在趋势榜上显示总星标数为 8,141，当日新增 512 星，说明这一方向受到较多关注。不过现有材料只提供了趋势榜元数据和一句功能说明，没有给出实现机制、所用模型、生成流程或示例产出，因此无法评估其生成质量、可复现性或实际可用程度。

**「启示」** 目前它更适合被看作一个反映“Agent 技能直接产出游戏美术”这一方向热度的信号，而不是已经被验证的工程方案。

**标签**: `#GitHub repository`, `#game art generation`, `#agent skills`, `#metadata only`

---

<a id="item-tech-blog-8"></a>
### [UI/UX Pro Max Skill：AI 设计技能仓库](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) ⭐️ 1.0/10

github · nextlevelbuilder · 12月27日 03:46

**「背景」** 这是 GitHub 每日趋势榜上的一个仓库，作者 nextlevelbuilder 将其描述为一项 AI“技能”，声称能为跨平台构建专业 UI/UX 提供“设计智能”。项目使用 Python，页面显示总星标 173,136，单日新增 1,299，但当前条目只包含这些元数据，没有社区评论。

**「方案」** 从给出的信息中，无法重建作者的实现思路：仓库介绍只给出一句定位说明和编程语言，没有说明这项“设计智能”如何工作、依赖什么模型或工具链、覆盖哪些平台，也没有提供示例、测试条件、性能数据或已知取舍。因此，读者目前只能确认它是一个受关注的 AI 设计辅助项目，尚无法判断其技术深度或实际可用性，需要查看仓库正文和代码才能进一步评估。

**「启示」** 高星标和单日增长说明该项目获得了关注，但仅凭趋势榜元数据不足以评估其技术价值；在缺少实现细节和证据的情况下，应把它当作待进一步查证的线索，而不是已验证的结论。

**标签**: `#github`, `#ai-skill`, `#ui-ux`, `#metadata-only`, `#trending`

---

<a id="item-tech-blog-9"></a>
### [google/or-tools 登上 GitHub 每日趋势榜](https://github.com/google/or-tools) ⭐️ 1.0/10

github · google · 12月27日 03:46

**「背景」** 该条目取自 GitHub 每日趋势榜，只包含仓库名 google/or-tools 和一句简介“Google's Operations Research tools”，没有交代所解决的问题、设计动机或适用场景，因此缺乏可供技术评估的实质信息。

**「方案」** 榜单显示该仓库的主要语言为 C++，累计星标 15,397 颗，当天新增 207 颗。条目未说明其求解器实现、接口形态、性能对比或任何取舍权衡，也没有社区评论补充说明；星标增速只是关注度元数据，不能作为技术论据。

**「启示」** 对这类仅含名称与星标数据的趋势条目，宜将其当作发现线索而非技术依据，是否值得深入阅读仍需回到仓库文档与实际代码判断。

**标签**: `#github-trending`, `#operations-research`, `#repository-listing`, `#no-technical-content`

---

<a id="item-tech-blog-10"></a>
### [Anthropics/claude-code-action GitHub 趋势条目](https://github.com/anthropics/claude-code-action) ⭐️ 1.0/10

github · anthropics · 12月27日 03:46

**「背景」** 该条目仅为 GitHub 每日趋势榜上的一条仓库记录：anthropics/claude-code-action，主要语言为 TypeScript，累计约 11,050 颗星，当日新增 253 颗。来源未提供 README、代码说明、文章正文或社区评论，也没有任何可核验的技术论证与证据。

**「方案」** 因此不存在可供重构的核心洞见、机制或实现细节：条目中没有描述该 Action 如何工作、解决什么问题、采用何种设计取舍，也没有基准测试、对比数据或使用条件。唯一可陈述的信息是仓库所属组织、语言标签与星标计数，而这些都属于仓库元数据而非技术内容。

**「启示」** 星标总量与单日增幅只是热度指标，无法支撑对技术质量的判断；在缺乏正文与文档材料的情况下，读者若需评估该仓库，应直接查阅其代码、Issue 与文档，而非依赖趋势榜条目。

**标签**: `#github-trending`, `#repository-listing`, `#no-substantive-content`, `#typescript`, `#claude-code`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美银调查：56%受访基金经理预计半年内头部 AI 投资方将削减开支](https://wallstreetcn.com/articles/3788970) ⭐️ 8.0/10

美国银行 12 月全球基金经理调查显示，56%的受访者预计，未来六个月内至少有一家头部 AI 投资方将宣布削减资本开支。

rss · 华尔街见闻 · 12月26日 07:49

**「背景」** 这项调查于 12 月 15 日公布，覆盖 161 位管理合计 4640 亿美元资产的基金经理；持此预期的受访者比例从 10 月的 30%升至 56%，市场关注点也从 AI 估值转向相关项目的融资与债务。

**「影响」** 一旦高度依赖融资的数据中心项目停工，贷款方、场地出租方、芯片供应商和公用事业公司可能同时承压。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://chipdispatch.com/articles/56-of-fund-managers-expect-big-tech-ai-spending-cuts">56% of fund managers expect Big Tech AI spending cuts</a></li>

</ul>
</details>

**标签**: `#AI资本开支`, `#基金经理调查`, `#信用风险`, `#科技巨头`, `#债务融资`

---

<a id="item-finance-news-2"></a>
### [摩根士丹利 2027 年展望：AI 仍是核心动力，但电力缺口扩大](https://wallstreetcn.com/articles/3788985) ⭐️ 7.0/10

摩根士丹利在 2027 年展望中仍将 AI 视为市场核心驱动力，但预计 2026 至 2028 年美国数据中心电力缺口为 38 吉瓦、高于此前估计的 33 吉瓦，并预计超大规模云厂商和新型云服务商 2027 年资本开支（含新增租赁）达 1.58 万亿美元、同比增长约 60%。

rss · 华尔街见闻 · 12月27日 02:54

**「背景」** 该行给出标普 500 指数 8700 点目标并维持股票超配，同时把电力供应和建设瓶颈导致 2027 年 AI 资本开支下降列为下行情景之一。

**「影响」** 该行认为，电力短缺会抬高基础设施成本并可能拖慢数据中心建设，能够快速部署的现场发电供应商和拥有可快速接入电力场地的企业将获得溢价。

**标签**: `#AI基础设施`, `#电力缺口`, `#资本开支`, `#融资风险`, `#摩根士丹利`

---

<a id="item-finance-news-3"></a>
### [国家统计局：1—11 月规模以上工业企业利润同比增长 14.8%，电子行业利润增长 1.0 倍](https://wallstreetcn.com/articles/3788981) ⭐️ 7.0/10

国家统计局 12 月 27 日公布，1—11 月全国规模以上工业企业利润总额 74548.5 亿元，同比增长 14.8%；其中 11 月单月利润同比增长 4.9%。统计局称，电子行业利润同比增长 1.0 倍，拉动全部规模以上工业企业利润增长 10.0 个百分点，是利润较快增长的主要支撑。

rss · 华尔街见闻 · 12月27日 02:02

**「背景」** 这是国家统计局按月发布的工业企业财务数据，其中“规模以上工业企业利润”统计的是规模以上工业企业在一定时期内的盈亏情况，累计到 11 月的数据反映前 11 个月的盈利走势；统计局同时公布，同期营业收入 131.27 万亿元、增长 6.6%，营业收入利润率 5.68%，同比提高 0.41 个百分点。

**「影响」** 利润增长的行业来源较集中：统计局称，算力需求带动光纤制造、光缆制造利润分别增长 6.6 倍和 1.7 倍，有色金属冶炼压延、化学原料利润分别增长 62.4%和 47.2%，而汽车制造业利润下降 28.5%、电气机械下降 7.9%、非金属矿物制品业下降 44.5%，行业间盈利分化仍然明显。

**标签**: `#China economy`, `#industrial profits`, `#electronics manufacturing`, `#high-tech manufacturing`, `#NBS data`

---

<a id="item-finance-news-4"></a>
### [财新：50 多家第三方支付机构银企直连接口遭 AI 辅助入侵，个别企业被盗划数百万元](https://wallstreetcn.com/articles/3788979) ⭐️ 7.0/10

据财新报道，12 月 24 日夜间，中国大陆 50 多家第三方支付机构的银企直连业务端口结算账户遭黑客借助 AI 工具入侵，个别企业被盗划资金达数百万元。报道称，这是 2026 年 9 月末全球金融系统遭遇 AI 辅助攻击潮以来，中国大陆首个相关案例。

rss · 华尔街见闻 · 12月27日 01:11

**「背景」** 自 2026 年 9 月以来，全球金融机构遭网络攻击的案例加速多点爆发，波及欧美、日本、加拿大、拉美、韩国、中国香港等地的主流金融机构。

**「影响」** 该案显示，企业资源计划（ERP）和办公自动化（OA）系统以及第三方支付机构和代理商都可能成为入侵入口，安全风险并不局限于银行系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://weekly.caixin.com/2026-12-11/102514343.html">封面报道｜金融黑客风暴 银行如何应对AI攻击_财新周刊频道_财新网</a></li>

</ul>
</details>

**标签**: `#网络安全`, `#第三方支付`, `#AI风险`, `#银行业成本`, `#金融科技`

---
{% endraw %}
