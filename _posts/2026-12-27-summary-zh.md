---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

{% raw %}
> 从 55 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [Epoch AI：笔记本级开源模型约落后前沿 AI 11 个月](#item-tech-news-1) ⭐️ 7.0/10
2. [《生物学中的苦涩教训》：算力并非总能取胜](#item-tech-news-2) ⭐️ 7.0/10
3. [朝鲜黑客被指用美国 AI 窃取 1,400 余人文件](#item-tech-news-3) ⭐️ 7.0/10
4. [蚂蚁百灵开源 Ling-3.3-flash：1M 上下文，AA 指数居开源模型第二](#item-tech-news-4) ⭐️ 7.0/10
5. [开源项目 agent-wechat 声称以纯 Rust 重写微信客户端](#item-tech-news-5) ⭐️ 7.0/10
6. [黑客借 AI 攻击 50 余家支付机构银企直连账户](#item-tech-news-6) ⭐️ 7.0/10
7. [小红书小工具 CLI 向 AI Agent 开放开发与上架](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [中国 1—11 月规模以上工业企业利润增长 14.8%，电子行业增长 1.0 倍](#item-finance-news-1) ⭐️ 8.0/10
2. [摩根士丹利发布 2027 年底展望：11 个主题中 7 个聚焦 AI，预计美国数据中心电力缺口 38 吉瓦](#item-finance-news-2) ⭐️ 7.0/10
3. [50 多家第三方支付机构银企直连端口遭 AI 辅助入侵](#item-finance-news-3) ⭐️ 7.0/10
4. [中国前 11 个月芯片设备进口额达 315 亿美元创纪录](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Epoch AI：笔记本级开源模型约落后前沿 AI 11 个月](https://epoch.ai/data-insights/laptop-open-models-eci-gap) ⭐️ 7.0/10

Epoch AI 的数据分析指出，能在笔记本上运行的开源模型在能力上平均约落后前沿 AI 11 个月，而不是与当前前沿模型同步。这个时间差以综合基准和硬件可运行性为衡量依据，因此争论集中在：基准分数接近是否足以代表真实任务中的可替代性。

hackernews · ksec · 12月26日 16:19 · [社区讨论](https://news.ycombinator.com/item?id=51062875)

**「背景」** 这一比较使用 Epoch AI 的 Epoch Capabilities Index（ECI），该指数把 50 多项 AI 测试合并成单一分数。根据 Epoch AI 页面及相关报道，参数不超过 400 亿、可装入 48GB MacBook Pro 的开源权重模型，平均在 11.2 个月后追平当时的前沿能力；报道同时指出，这些模型在编程和科学任务上的滞后约为 5–7 个月，在事实性任务上则超过两年。

**「影响」** 对打算用本地开源模型替代云端前沿模型的开发者来说，这一 11 个月滞后意味着部署计划应建立在“追平较早前沿能力”的预期上，并应单独验证上下文长度、函数调用和长任务稳定性，而不能只凭综合分数判断。

**「社区讨论」** 评论区对 ECI 这类总分能否代表替代能力分歧明显：有评论者举例称，被图表视为接近 GPT-5 的 Qwen 3.8 27B 在上下文窗口、上下文崩塌、函数调用和循环问题上仍明显更弱。另有评论者把 30B 级模型的流行归因于内存与量化限制，并有人报告在 128GB M3 Max 上用 omlx 运行 Mistral 5 Nano 的体验，认为 M5 之前机型的主要瓶颈在提示处理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://epoch.ai/data-insights/laptop-open-models-eci-gap">Laptop - sized open models match frontier 11 months later | Epoch AI</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/a-macbook-pro-could-run-ai-as-capable-as-claude-fable-5-by-mid-2027-laptop-sized-models-are-five-to-seven-months-behind-on-coding-and-science-but-more-than-two-years-behind-on-facts">Frontier AI capabilities reach 48GB laptops in 11 .2 months on...</a></li>

</ul>
</details>

**标签**: `#AI models`, `#open-source AI`, `#model benchmarks`, `#AI hardware`, `#Epoch AI`

---

<a id="item-tech-news-2"></a>
### [《生物学中的苦涩教训》：算力并非总能取胜](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) ⭐️ 7.0/10

Aaron Feller 的随笔《生物学中的苦涩教训》主张，AI 领域“依赖算力的通用方法终将胜过手工领域知识”的苦涩教训在生物学中受到物理复杂性和脏数据的限制。文章指出，生物数据稀缺、噪声大，许多关键数据点必须通过湿实验合成和测量，不能仅靠扩大模型与算力获得。Hacker News 上具有合成生物学和时间生物学背景的评论者以缺乏“API”边界、分子功能随环境变化、多数研究只有单一时间点等经验，补充了标准化与规模化为何难奏效的具体理由。

hackernews · JohnHammersley · 12月26日 14:51 · [社区讨论](https://news.ycombinator.com/item?id=51061657)

**「背景」** 这一讨论针对 Rich Sutton 的“苦涩教训”：依赖算力的通用方法长期会胜过手工设计的领域知识。该文将这一 AI 方法论命题移到生物学语境，强调这里的瓶颈是稀缺、嘈杂且必须在湿实验中产生和测量的数据；相关检索结果还提到，临床前肿瘤药物在人体试验中的成功率不足 8%。

**「影响」** 对计算生物学和 AI for science 团队而言，直接扩大模型和算力难以弥补实验数据在时间分辨率、测量标准和分子上下文上的缺口；若要训练可泛化的生物预测模型，需在实验设计和数据采集阶段投入，而非只在建模端扩展规模。

**「社区讨论」** 一位有五年合成生物学系统构建经验的评论者认为，生物学缺乏计算机领域默认的“API”边界：DNA 是物理分子，RNA 有时充当酶，蛋白质和酶的效能与功能还受多种因素影响。另一位时间生物学背景的评论者补充说，多数小鼠或人类研究默认只取单一时间点，日周期中的相位结构被抹平，不能指望 AI 自动修复；也有评论者以神经符号系统和智能体护栏为例，认为近期实际进展并非纯粹来自规模化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://daily.dev/posts/the-bitter-lesson-of-biology-compute-doesn-t-always-win-4jfsnpgee">The bitter lesson of biology: Compute doesn’t always win</a></li>

</ul>
</details>

**标签**: `#AI limits`, `#computational biology`, `#machine learning`, `#scientific computing`, `#technology criticism`

---

<a id="item-tech-news-3"></a>
### [朝鲜黑客被指用美国 AI 窃取 1,400 余人文件](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 7.0/10

《华尔街日报》的一项调查经 Telegram 帖子转述称，朝鲜黑客利用美国 AI 工具开发恶意软件，相关服务器存有窃自 1,400 多名受害者的文件。转述称，黑客的 Claude 聊天标题显示他们试图窃取密码和键盘输入；常见手法是用虚假视频通话偷录受害者，诱导其“更新”应用以植入恶意软件，盗取加密货币后再用录像诱骗下一人。报道还称，在今年 10 月币安 60 亿美元失窃案之前，该团伙已入侵至少 5 名币安员工的电脑，其中包括 2 名高管。该 Telegram 转述没有说明 AI 具体如何被用于编写恶意软件或如何绕过防护，也未提供证据把上述员工电脑入侵与 60 亿美元失窃直接关联。

telegram · zaihuapd · 12月26日 05:56

**「背景」** 据 Koinbulteni 对《华尔街日报》调查的报道，调查人员是在检查与名为 FaceStealer 的行动相关服务器时发现这些入侵记录的；服务器中还包括攻击者的浏览历史、搜索查询和 AI 聊天标题。

**「影响」** 对币安员工及其他加密货币用户而言，报道所描述的攻击链把虚假视频通话和“更新应用”的提示作为入口；若收到此类请求，应通过官方渠道独立核验安装来源，而不是在通话中直接安装。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://koinbulteni.com/en/at-least-5-employees-computers-hacked-before-6-billion-binance-heist-296330.html">At Least 5 Employees’ Computers Hacked Before $ 6 Billion Binance ...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#cybersecurity`, `#LLM misuse`, `#malware`, `#cryptocurrency`

---

<a id="item-tech-news-4"></a>
### [蚂蚁百灵开源 Ling-3.3-flash：1M 上下文，AA 指数居开源模型第二](https://www.bjnews.com.cn/detail/1798260168129048.html) ⭐️ 7.0/10

12 月 26 日，蚂蚁百灵发布并开源 Ling-3.3-flash，支持 1M Token 上下文，定价为每百万 Token 输入 2.2 元、输出 8.8 元，缓存命中 0.22 元。根据第三方机构 Artificial Analysis 的智能指数，该模型得分从上一代的 30 分升至 41 分，在全球开源模型中排名第二，在开源「Flash」模型中排名第一。报道未披露模型参数量、架构或评测方法细节，主要依据是这一项第三方基准。

telegram · zaihuapd · 12月26日 07:55

**「背景」** Artificial Analysis 的公开页面显示，Ling 3.3 Flash 的智能指数为 41 分，明显高于参数规模超过 1500 亿的开源权重模型的中位数 30 分。同一指数上，上一代 Ling-3.2-flash 得分为 30 分，另有报道指出 41 分与 30 分这组对比最初由蚂蚁方面给出，宜与独立测试结果对照阅读；该报道还提到模型卡中 Terminal-Bench-Science 0.1 从 19.1% 提升至 39.0%。

**「影响」** 对需要长上下文的开发者而言，该模型以 1M Token 上下文配合每百万 Token 输入 2.2 元、输出 8.8 元、缓存命中 0.22 元的价格开放，缓存命中价约为输入价的十分之一，便于在重复前缀场景中控制成本。不过目前排名与分数仅来自 Artificial Analysis 一项智能指数，选型时仍需按自身任务补充验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/ling-3-3-flash">Ling 3 . 3 Flash - Intelligence , Performance... | Artificial Analysis</a></li>
<li><a href="https://mmlong818.github.io/ai-pulse/articles/ling-33-flash-open-source-release.html">Ant Group open - sources Ling - 3 . 3 - flash for agent tasks — Uncle Cat...</a></li>
<li><a href="https://temperature2.com/p/2026-12-26-ling-3-3-flash-scores-41-at-560b/">Ling - 3 . 3 - flash scores 41 at the same 560B size</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model release`, `#benchmarks`, `#long context`, `#LLM pricing`

---

<a id="item-tech-news-5"></a>
### [开源项目 agent-wechat 声称以纯 Rust 重写微信客户端](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10

GitHub 项目 agent-wechat 声称用纯 Rust 从零复刻微信原生协议栈，提供跨平台桌面端、CLI、HTTP/SSE/WebSocket API 和 AI Agent 插件，且不依赖官方客户端、DLL Hook 或 RPA。投稿称其可原地读写微信官方 Linux 版加密数据库，并覆盖 1:1 与群组音视频通话、SILK 语音、视频号、朋友圈、收藏笔记、转账红包、公众号和小程序。作者还表示项目在不到 11 个月内、几乎单人借助 AI 完成了约 75 万行代码，但这些功能和规模说法均来自单一帖文，尚缺独立验证与兼容性测试细节。

telegram · zaihuapd · 12月26日 14:33

**「背景」** 公开仓库信息显示，agent-wechat 自述“基于微信官方 Linux 版实现”，这与投稿强调的完全“从零”复刻存在差异；它沿用微信自身的数据格式、可接续已有的 Linux 版配置与历史记录，目标是无需运行官方微信即可通过桌面应用、终端命令、HTTP API 或 AI Agent 使用微信。其桌面端、wx CLI、OpenClaw 插件等客户端都通过同一 HTTP API 工作。其 Rust 库 4.16.0 的发布说明还提到，公众号、服务通知和企业消息改为按官方 Linux 客户端的规则写入 message/biz\_message\_0.db，而不是 message/message\_0.db。

**「影响」** 对希望把微信接入自动化流程和 AI Agent 的开发者，这类客户端若兼容性成立，可让现有 Linux 版配置与历史记录直接由桌面端、CLI 或 API 接续，无需常驻官方客户端或做界面自动化；但项目尚缺独立验证，投稿摘要也提示服务条款与账号安全顾虑，生产使用前应先评估合规和封号风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/thisnick/agent-wechat">GitHub - thisnick/agent-wechat: Open source WeChat client ...</a></li>
<li><a href="https://thisnick.github.io/agent-wechat/">agent-wechat | agent-wechat - thisnick.github.io</a></li>
<li><a href="https://github.com/thisnick/agent-wechat/releases">Releases · thisnick/agent-wechat · GitHub</a></li>

</ul>
</details>

**标签**: `#rust`, `#wechat`, `#reverse-engineering`, `#open-source`, `#protocols`

---

<a id="item-tech-news-6"></a>
### [黑客借 AI 攻击 50 余家支付机构银企直连账户](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 7.0/10

财新 12 月 26 日报道，多位支付行业人士称，50 多家中国第三方支付机构的银企直连业务端口结算账户遭黑客借助 AI 工具入侵，最近一波攻击发生在 12 月 24 日夜间。攻击者利用漏洞进入企业侧 ERP、OA 系统，修改系统代码后直接向银行下发划款指令；个别企业账户被盗划数百万元，其中一例所用银企直连接口由上海某第三方支付机构的代理商（第四方机构）提供。财新称，这是 2026 年 9 月末以来黑客借 AI 密集攻击全球金融系统浪潮中的首个中国内地案例；相关说法来自行业人士，报道未披露涉事机构名称及官方确认。

telegram · zaihuapd · 12月26日 15:08

**「背景」** 银企直连让企业的 ERP、财务或 OA 系统与银行系统直接对接，可在系统内发起付款指令，因此企业侧系统的代码与权限完整性直接关系到资金安全。财新将此次事件置于 2026 年 9 月末以来针对全球金融系统的 AI 辅助攻击浪潮中，称其为首个中国内地案例。

**「影响与应对」** 此次事件表明，企业即使不直接对接银行，只通过第三方支付机构的代理商接入银企直连，也可能因 ERP 或 OA 系统被入侵、代码被篡改而遭资金盗划；报道中受损企业的接口即由上海某支付机构的代理商提供。使用此类接口的企业应把 ERP/OA 代码完整性、接口权限和代理商接入日志纳入排查。

**标签**: `#cybersecurity`, `#AI misuse`, `#fintech`, `#payments`, `#China`

---

<a id="item-tech-news-7"></a>
### [小红书小工具 CLI 向 AI Agent 开放开发与上架](https://miniapp-sandbox.xiaohongshu.com/minitool/guide/docs/agent-setup) ⭐️ 7.0/10

小红书发布面向 AI Agent 的小工具官方 CLI（redminitool v0.2.2），并配套开源 Skill 与 MCP Server，支持扫码登录、本地模拟器、真机预览及传包提审。个人实名账号可申请开通付费与赞赏功能；工具容器内置 DeepSeek 等大模型接口，调用无需 API Key、也免收开发者 Token 费用，但该接口目前仍处于内测加白阶段。实测显示，CLI 仅用于小工具开发、预览和上架管理，不支持站内搜索或笔记文案抓取；首次发布选定的免费或付费模式在上线后不可切换。

telegram · zaihuapd · 12月27日 02:23

**「背景」** 小红书小工具运行在离线的 H5 容器中，创作者使用 HTML、CSS 和 JavaScript 实现界面与交互，将入口和所需静态资源打包为 ZIP，并在创作服务平台预览和上传。容器能力清单显示，平台还提供 AI 文本生成、发笔记、存相册等平台 JS API。

**「影响」** 开发者在首次发布前必须确定免费或付费模式，因为上线后无法切换；若要把 AI Agent 用于站内搜索或笔记文案抓取，也仍需另配工具，当前 CLI 不提供这些能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://miniapp-sandbox.xiaohongshu.com/minitool/doc">小工具容器能力清单 · 小红书</a></li>
<li><a href="https://miniapp-sandbox.xiaohongshu.com/minitool/guide">小工具开发者文档 · 小红书</a></li>

</ul>
</details>

**标签**: `#AI Agents`, `#MCP`, `#Developer Tools`, `#Xiaohongshu`, `#Mini-programs`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国 1—11 月规模以上工业企业利润增长 14.8%，电子行业增长 1.0 倍](https://wallstreetcn.com/articles/3788981) ⭐️ 8.0/10

国家统计局 12 月 27 日公布，1—11 月全国规模以上工业企业实现利润总额 74548.5 亿元，同比增长 14.8%，其中电子行业利润同比增长 1.0 倍，拉动整体利润增长 10.0 个百分点。

rss · 华尔街见闻 · 12月27日 02:02

**「背景」** 国家统计局称，人工智能发展和算力需求释放带动电子行业利润高速增长；该指标为累计口径，11 月单月规模以上工业企业利润同比增长 4.9%。

**标签**: `#中国宏观经济`, `#工业企业利润`, `#国家统计局`, `#电子制造`, `#人工智能算力`

---

<a id="item-finance-news-2"></a>
### [摩根士丹利发布 2027 年底展望：11 个主题中 7 个聚焦 AI，预计美国数据中心电力缺口 38 吉瓦](https://wallstreetcn.com/articles/3788985) ⭐️ 7.0/10

据 ZeroHedge 报道，摩根士丹利在平安夜向客户发送了 89 页年度展望，提出 11 个全球投资主题，其中 7 个直接聚焦 AI；该行还预计，2026 至 2028 年美国数据中心的电力需求将达到 116 吉瓦（此前预测为 97 吉瓦），电力缺口将达到 38 吉瓦。尽管存在这一约束，该行仍给予股票超配评级，标普 500 指数目标位为 8700 点。

rss · 华尔街见闻 · 12月27日 02:54

**「背景」** 这份展望属于机构预测，并非已发生的事件。摩根士丹利今年 8 月已提示 AI 数据中心面临约 38 吉瓦的电力缺口，12 月中旬又把 AI 投资回报、信贷与通胀列为明年需要重点关注的信号。

**「影响」** 该行预计，标普 500 成分股中 42 家 AI 相关公司 2027 年盈利将增长 25%（其余公司仅 4%），并贡献指数全部盈利增量的 78%，因此 AI 资本开支一旦放缓，受影响的并非只有科技板块，整个美股的盈利预期和持有指数基金的投资者也会受到连带冲击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/ai/articles/morgan-stanley-says-ai-data-122500052.html?fr=sycsrp_catchall">Morgan Stanley Says AI Data Centers Face a 38-Gigawatt Power ...</a></li>
<li><a href="https://www.morganstanley.com/insights/articles/signals-shaping-2027-market-outlook-institute">Signal vs. Noise: The 2027 Market Outlook for Investors ...</a></li>

</ul>
</details>

**标签**: `#AI资本开支`, `#数据中心电力`, `#全球市场展望`, `#融资风险`, `#美股盈利`

---

<a id="item-finance-news-3"></a>
### [50 多家第三方支付机构银企直连端口遭 AI 辅助入侵](https://wallstreetcn.com/articles/3788979) ⭐️ 7.0/10

据财新 12 月 26 日报道，50 多家中国第三方支付机构的银企直连业务端口结算账户遭黑客借助 AI 工具入侵，个别企业被盗划资金达数百万元。

rss · 华尔街见闻 · 12月27日 01:11

**「背景」** 银企直连是企业财务系统与银行结算账户直接对接的通道；报道称，这是自 2026 年 9 月末全球金融系统遭遇 AI 辅助攻击潮以来，中国大陆首个相关案例。

**「影响」** 案例显示，使用银企直连的企业，以及企业 ERP、OA 软件和第三方支付代理商，都可能成为攻击入口，因为攻击者可从企业侧系统修改代码并向银行下发划款指令。

**标签**: `#网络安全`, `#第三方支付`, `#银行业`, `#AI风险`, `#金融科技`

---

<a id="item-finance-news-4"></a>
### [中国前 11 个月芯片设备进口额达 315 亿美元创纪录](https://www.tomshardware.com/tech-industry/semiconductors/chinas-chipmaking-equipment-imports-hit-a-record-usd31-5-billion-us-suppliers-pivot-to-southeast-asia-as-tight-asml-supply-limits-lithography-buys) ⭐️ 7.0/10

据 SemiAnalysis 数据，中国 2026 年前 11 个月半导体生产设备进口额达到创纪录的 315 亿美元。市场此前预期中国芯片厂商会在 MATCH 法案生效前加快购买光刻设备，但实际采购转向刻蚀与沉积设备，光刻系统购买有所放缓；同时，随着美国供应商扩大在东南亚的生产，新加坡和马来西亚已成为中国晶圆厂设备的重要来源地。

telegram · zaihuapd · 12月26日 12:13

**「背景」** MATCH 法案（全称为 Multilateral Alignment of Technology Controls on Hardware）拟对盟国的半导体制造设备出口施加更严格的管制，预计 2026 年底生效（tool-1-2）；有报道称，受全球供应有限和美国出口限制前景不明影响，中国光刻机进口已经下降（tool-2-2）。

**「影响」** 中国采购越发依赖东南亚渠道，使美国设备供应商的对华业务更受区域化的生产与物流安排，以及出口合规审查的约束（tool-3-2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://newsletter.doomberg.com/p/match-kings">The US looks set to reignite the trade war with China . - Doomberg</a></li>
<li><a href="https://insight.tmcnet.com/insight/chinas-chip-equipment-imports-hit-a-record-315-billion-7bc575">China’s Chip Equipment Imports Hit a Record $31.5 Billion</a></li>
<li><a href="https://eastasiaforum.org/2026/06/20/chinas-chipmaking-supply-chain-runs-through-southeast-asia/">China’s chipmaking supply chain runs through Southeast Asia</a></li>

</ul>
</details>

**标签**: `#半导体设备`, `#中国进口`, `#半导体供应链`, `#光刻设备`, `#中美技术贸易`

---
{% endraw %}
