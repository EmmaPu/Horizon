---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 126 条内容中筛选出 31 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7 发布：大量安全修复与经典密码学应对](#item-tech-news-1) ⭐️ 8.0/10
2. [Ansible Galaxy 官方仓库遭入侵，组织需核查集合完整性](#item-tech-news-2) ⭐️ 8.0/10
3. [CCC 演讲披露 Starlink 用户终端安全研究](#item-tech-news-3) ⭐️ 8.0/10
4. [Linux man-pages 项目因资金不足停止维护](#item-tech-news-4) ⭐️ 7.0/10
5. [Claymation：基于 Three.js 的浏览器黏土定格动画工具](#item-tech-news-5) ⭐️ 7.0/10
6. [DeepSeek 工程师随笔引发翻译与开源讨论](#item-tech-news-6) ⭐️ 7.0/10
7. [中国发现 Windows AI 开发环境挖矿窃密木马](#item-tech-news-7) ⭐️ 7.0/10
8. [中国首部人工智能法草案提请人大初次审议](#item-tech-news-8) ⭐️ 7.0/10
9. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](#item-tech-news-9) ⭐️ 7.0/10
10. [谷歌工程师用 Rust 重写 Chrome 顶部界面，原型尚未合入](#item-tech-news-10) ⭐️ 7.0/10
11. [摩尔线程发布夸娥 3.0 十万卡智算集群](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 上的首日支持](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：跨硬件的高性能可靠 RL 训练](#item-tech-blog-2) ⭐️ 8.0/10
3. [agent-sprite-forge：将需求转为 2D 游戏美术的智能体技能](#item-tech-blog-3) ⭐️ 2.0/10
4. [agent-wechat：Rust 编写的开源微信客户端替代方案](#item-tech-blog-4) ⭐️ 2.0/10
5. [NVIDIA/warp：GitHub 趋势榜上的 GPU 仿真框架](#item-tech-blog-5) ⭐️ 2.0/10
6. [google/or-tools 的 GitHub 趋势条目](#item-tech-blog-6) ⭐️ 2.0/10
7. [Moltskin-Browser：反检测指纹浏览器仓库](#item-tech-blog-7) ⭐️ 2.0/10
8. [MinerU：将复杂文档转换为 LLM 可用的 Markdown/JSON](#item-tech-blog-8) ⭐️ 2.0/10
9. [Thysrael/Horizon：AI 新闻雷达仓库条目](#item-tech-blog-9) ⭐️ 1.0/10
10. [Decepticon：Python 红队自主黑客代理](#item-tech-blog-10) ⭐️ 1.0/10
11. [lusor-ai/lusor：云端真机部署移动智能体](#item-tech-blog-11) ⭐️ 1.0/10
12. [Agent-Reach：让 AI 智能体读取多平台内容的 CLI](#item-tech-blog-12) ⭐️ 1.0/10

**财经新闻**
1. [特朗普称美军对古巴发动精确打击 哈瓦那港军事设施被摧毁](#item-finance-news-1) ⭐️ 9.0/10
2. [上海印发“模塑申城”方案，提出 2028 年人工智能产业规模超 8500 亿元](#item-finance-news-2) ⭐️ 8.0/10
3. [OpenAI 增长放缓，2027 年营收或较承诺少 440 亿美元](#item-finance-news-3) ⭐️ 8.0/10
4. [Anthropic 据报直接接手得州数据中心十年租约，合同收入约 52 亿美元](#item-finance-news-4) ⭐️ 8.0/10
5. [圣诞三天全球至少 10 国银行报告网络安全事件，中国银企直联端口遭入侵](#item-finance-news-5) ⭐️ 8.0/10
6. [蚂蚁灵波完成 60 亿元 A 轮融资](#item-finance-news-6) ⭐️ 7.0/10
7. [巴克莱测算：Anthropic 每 1 美元收入算力成本将升至 1.17 美元](#item-finance-news-7) ⭐️ 7.0/10
8. [金价年内自高点回落逾 30%，与股市相关性升至约 0.41](#item-finance-news-8) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 发布：大量安全修复与经典密码学应对](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布。根据社区引述的发布说明，从 10.6 到 10.7 的约 2.5 个月内提交的变更超过 2025 年全年，修复数量“前所未有”，其中部分具有安全影响。该版本还构成项目对经典密码学不确定性的初步回应，尤其涉及有限域密码学和 256 位素数域上的椭圆曲线密码学；发布说明未展开具体技术方案，也不代表替代方案已经落地。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** 后量子密码学通常指旨在抵御量子计算攻击的公钥密码算法；这类算法目前被认为具有抗量子潜力，但尚未获得证明。OpenSSH 此次提及的有限域和椭圆曲线密码学属于经典公钥体系，因此该版本被定位为对相关长期安全担忧的初步回应，而不是一次算法切换。

**「影响」** 由于 10.7 只是对有限域和 256 位素数域椭圆曲线密码学不确定性的初步回应，组织在规划 SSH 密码套件迁移时不应把它当作已完成的后量子迁移。实际部署后量子测试时还需核验客户端行为：有测量显示，macOS 自带的 SSH 客户端即使服务器提供后量子密钥交换也会选择经典方式，而且 OpenSSH 的警告保持静默。

**「社区讨论」** 有评论者称，项目终于要在这一层不再使用压缩，认为这符合关注点分离，并可避免其带来的密码学风险；另有评论者提到 Ubuntu 24.04 LTS 的早期后量子预览 PPA（其中的 openssh-pq 当前为 10.6p2），并询问回归 ECDSA 是否重新带来 nonce 重用风险以及是否需要诸如 virtio-rng 的运行指引。还有评论者希望找到只保留现代密码与认证协议、去除向后兼容的最小化 OpenSSH 功能子集。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/release- 10 . 7</a></li>
<li><a href="https://velofy.co/journal/macos-ssh-post-quantum-key-exchange/">macOS SSH skips post - quantum key exchange, silently | Velofy</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#post-quantum cryptography`, `#open source`, `#release`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy 官方仓库遭入侵，组织需核查集合完整性](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy 官方仓库发生已确认的重大供应链安全事件，自 12 月 7 日以来下载过集合的组织需要采取行动。无论这些集合是直接获取，还是通过镜像或缓存获得，相关组织都应核查其完整性。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 的官方公共仓库，用户从中获取集合和角色用于自动化部署。Lava 研究团队在 12 月 26 日发现攻击者利用一个零日漏洞攻陷了 Galaxy 的生产基础设施，并于同日向 Red Hat 产品安全团队报告；Galaxy 此后一直处于离线状态。

**「影响」** 受影响组织需要核查自 12 月 7 日以来从直接、镜像和缓存渠道获取的集合的完整性，不能仅因内容来自 Galaxy 就默认可信。Galaxy 自 12 月 26 日起离线，依赖其在线拉取最新集合的构建和部署流程可能受阻。

**「社区讨论」** 评论者 andreashaerter 提供了检查本机已安装集合和角色（包括版本、路径、来源和日期）的方法，并将其转发到 Ansible 论坛；frostbyte64 则认为包管理器仓库目前风险最高。这些是评论者的个人经验和判断，并非官方结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://securityboulevard.com/2026/12/lava-uncovers-major-breach-of-ansibles-official-registry-raising-software-supply-chain-risks/">Lava Uncovers Major Breach of Ansible’s Official Registry ...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://csoh.org/breaches/ansible-galaxy.html">Ansible Galaxy 2026 Breach Kill Chain - CSOH</a></li>

</ul>
</details>

**标签**: `#supply-chain security`, `#Ansible Galaxy`, `#open-source infrastructure`, `#package registry security`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [CCC 演讲披露 Starlink 用户终端安全研究](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

CCC 2026 的一场演讲《A SpaceX Odyssey: Hacking the Starlink User Terminal》公开了对 Starlink 用户终端的安全研究，面向关注终端与嵌入式系统安全的工程师。Hacker News 提交主要指向会议录像，评论则称 SpaceX 在收到报告当天修复了 TFTP 守护进程、支付 10 万美元，并安排两名学生前往雷德蒙德用 PAC、MDWE 和 seccomp 加固其余软件栈。上述厂商响应细节来自社区评论，提交内容本身未提供独立验证。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 此前针对 Starlink 终端的攻击需要侵入式物理接触；据 CCC 2026 演讲页面，研究人员称展示了首个仅需本地网络访问、无需物理接触的远程全链路漏洞利用，并称其绕过了 SpaceX 已实现的防护。演讲者还称，从安全角度看，用户终端很可能是进入整个 Starlink 生态的第一个入口。

**「影响」** 对使用 Starlink 终端的用户和集成方来说，评论所称的快速修复并不自动意味着每台设备已更新；应核查终端固件是否包含针对 TFTP 守护进程的修复，并确认 PAC、MDWE 和 seccomp 加固是否已部署。

**「社区讨论」** 有评论者称赞 SpaceX 当天修复 TFTP 守护进程、支付 10 万美元并安排两名学生赴雷德蒙德进行 PAC、MDWE 和 seccomp 加固，认为多数 IoT 和路由器厂商不会如此响应；另一名评论者则质疑为何向 SpaceX 而不是乌克兰方面披露。另有评论指出，视频约 34:30 处提到 SpaceX 在提交报告的同一天修复了 TFTP 守护进程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey: Hacking the Starlink User Terminal - 40C3</a></li>
<li><a href="https://www.heise.de/en/news/40C3-Researchers-demonstrate-root-access-to-Starlink-user-terminal-11572731.html">40C3: Researchers demonstrate root access to Starlink user ...</a></li>
<li><a href="https://fahrplan.events.ccc.de/congress/2026/fahrplan/speaker/HRDBRKP">0x6fe1be2 - 40C3 - fahrplan.events.ccc.de</a></li>

</ul>
</details>

**标签**: `#security`, `#Starlink`, `#embedded systems`, `#vulnerability disclosure`, `#hardware hacking`

---

<a id="item-tech-news-4"></a>
### [Linux man-pages 项目因资金不足停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

Linux man-pages 项目因缺乏资金而不再维护。该项目提供 Linux 系统调用和接口相关的手册页，受影响的是依赖这些文档的开发者和 Linux 发行版。停止维护意味着新接口文档和现有页面的统一修改变得没有项目层面的保障。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 此前由 Michael Kerrisk 在 2004 年至 2021 年间维护，之后移交给其他维护者。据搜索结果，Alejandro Colomar 在与企业赞助方的协议下维护了两年，并表示由于资金不再足以覆盖工作，他将暂时且无限期停止 man-pages 和 shadow 项目的工作。

**「影响」** man 手册页是 Unix 和类 Unix 系统上查阅系统调用与接口行为的重要文档形式，开发者常将其作为本地参考。项目停止维护后，使用者需要更多依赖内核文档、发行版补丁或在线镜像，并核对文档与当前内核及发行版之间的差异；该项目的在线 HTML 页面目前仍可访问。

**「社区讨论」** 有评论者认为技术文档岗位受 AI 冲击最大，相关从业者被裁后难以重新就业；也有评论者称，用 Claude 为大量改动生成文档时，输出混杂了有用信息、过度解释和把缺陷当特性的内容，仍需大量人工指导。另一些人则回顾了 Michael Kerrisk 长期维护 man-pages 的贡献，并对项目移交后再次停止维护表示惋惜。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/man-pages-dies-of-a-funding-model-not-neglect">Man-pages dies of a funding model, not neglect | StartupHub.ai</a></li>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>

</ul>
</details>

**标签**: `#Linux`, `#open-source maintenance`, `#technical documentation`, `#funding sustainability`, `#man-pages`

---

<a id="item-tech-news-5"></a>
### [Claymation：基于 Three.js 的浏览器黏土定格动画工具](https://github.com/fournarin/claymation) ⭐️ 7.0/10

开源项目 Claymation 基于 Three.js，让用户在浏览器中直接塑造黏土风格角色并制作定格动画。它提供自定义的黏土塑形与绘制界面，并通过程序化表面痕迹、紧凑的坐标数据打包等实现来生成黏土质感和动画。项目以开源形式发布，面向希望尝试黏土定格动画的创作者和开发者。

hackernews · \_doctor\_love · 12月28日 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**「背景」** 传统黏土定格动画依赖实体黏土逐个姿态拍摄；Claymation 则把角色和场景写成 Three.js 代码，所有形状都由代码生成，不依赖下载的 3D 模型或视频生成 AI。项目还附带一个供编码代理使用的技能（skill）：安装后，Claude Code、Codex 或 Cursor 可根据描述编写 Three.js 场景、布光，以每秒 12 个姿态制作动画并渲染 MP4。

**「影响」** 对采用编码代理工作流的 Three.js 开发者，黏土场景可以表现为可生成、修改和渲染的代码文件，直接输出 MP4，并复用于循环短片、4K 静帧或网页实时展示。要使用这条路径，仍需安装工具包并配合受支持的编码代理，场景也以代码而非手工界面操作为主要交付形式。

**「社区讨论」** 多位评论者称赞其黏土绘制界面的体验：amadeusw 表示孩子很喜欢玩，之后还去捏了真实黏土，bensyverson 则称该界面的交互“非常令人愉悦”。技术讨论中，pmorita 指出 recipe.js 的表面痕迹调用 pair\(p\[2\], 0\)，在将 x/y 坐标打包为 24 位对的格式里每个采样浪费了 12 位；AntonyGarand 则认为成片过于完美、缺少人类逐帧操作带来的材质差异，更像“黏土风格的定格动画”而非传统黏土动画。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/fournarin/claymation">GitHub - fournarin / claymation : Draw something and it comes alive in...</a></li>
<li><a href="https://fournarin.github.io/claymation/">claymation : draw something and it comes alive in clay</a></li>
<li><a href="https://github.com/fournarin/claymation">GitHub - fournarin / claymation : Draw something and it comes alive in...</a></li>
<li><a href="https://fournarin.github.io/claymation/">claymation : draw something and it comes alive in clay</a></li>

</ul>
</details>

**标签**: `#Three.js`, `#WebGL`, `#creative coding`, `#3D graphics`, `#open source`

---

<a id="item-tech-news-6"></a>
### [DeepSeek 工程师随笔引发翻译与开源讨论](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

一篇从中文译出的 DeepSeek 工程师第一人称随笔在 Hacker News 上引发讨论，内容涉及中美 AI 竞赛、开源模型和工程师的工作心态，而非新模型发布或技术突破。讨论焦点之一是译文准确性：有评论者对照中文原文指出，“人类黄金时代的错觉”被译成了更乐观的“几乎相信身处黄金时代”。另一部分评论则争论开源模型能否通过本地运行削弱大型科技公司的优势，以及随笔把 AI 工作置于地缘对抗框架中的语气是否恰当。

hackernews · airhangerf15 · 12月28日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51093131)

**「背景」** 据 Fred Gao 的页面介绍，这篇随笔由 DeepSeek 工程师 Liu Shengyu 撰写，回顾中美 AI 竞赛、人类未来和一个如今感觉像“失去的黄金时代”的夏天。另有报道称，该文最初于 2026 年 9 月中旬发布在作者的微信个人账号，数日内阅读量超过 10 万并登上知乎热榜，随后被译成英文和日文。当前条目对应的是英文译本在 Hacker News 上的传播与讨论。

**「影响」** 对只读英文译本的读者来说，译文措辞会直接影响对作者态度的判断：评论者指出，原文的“错觉”被弱化后，文章显得比实际更乐观，引用前应核对中文原文或更直译的版本。该文仍是第一人称个人随笔，不能当作 DeepSeek 的官方立场、产品路线图或技术成果声明。

**「社区讨论」** 支持开源路线的评论者认为，当开源模型好到能在本地机器上处理简单任务时，普通劳动者可减少对大型数据中心的依赖，大型科技公司的优势也会随之减弱。另有评论者把这篇随笔与 Anthropic 工程师在社交平台上的公开言论作对比，认为前者更克制；也有人质疑文中“前线士兵等待美军越过太平洋”式的叙事，并指出所附译文带有明显主观色彩、已有更直译版本可参考。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer">Inside the Mind of a DeepSeek Engineer - by Fred Gao</a></li>
<li><a href="https://breezedong.substack.com/p/the-engineer-who-is-automating-his">DeepSeek Engineer&#x27;s Viral Essay on AI, Grief and Work</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#AI industry`, `#open-source models`, `#engineering culture`, `#translation`

---

<a id="item-tech-news-7"></a>
### [中国发现 Windows AI 开发环境挖矿窃密木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构近日通报，境内发现一款针对 Windows 平台 AI 开发环境的木马病毒。该病毒伪装成 Windows 系统服务长期驻留后台，通过延时休眠和反调试规避检测，可调用 CPU 与 GPU 算力运行 7 款挖矿程序、挖掘 30 余个币种，并窃取 Claude Code、Cursor IDE、Telegram、Discord 以及 18 款浏览器保存的登录凭据。通报称这可能造成敏感信息泄露和经济损失；本条通报未列出感染指标或清除步骤。

telegram · zaihuapd · 12月28日 06:00

**「背景」** 国家计算机病毒应急处理中心是承担计算机病毒监测与预警的国家级机构，此次预警由该中心等机构发布。AI 编程助手、即时通信软件和浏览器通常会把登录令牌或会话凭据保存在本机；主机一旦被植入可长期驻留的后门，这些本地凭据就会暴露。

**「影响」** 对这些开发者而言，风险不限于算力被占用：木马读取的是保存在本机的 Claude Code、Cursor IDE、Telegram、Discord 和浏览器凭据，受影响 Windows 主机上的相关账号应视为可能已泄露，需排查异常 CPU/GPU 占用并轮换凭据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.guancha.cn/ZhengZhi/2026_12_28_914254.shtml">我 国 境 内 发 现针对AI 开 发 环 境 的 木 马 病 毒</a></li>

</ul>
</details>

**标签**: `#security`, `#malware`, `#ai-developer-tools`, `#credential-theft`, `#windows`

---

<a id="item-tech-news-8"></a>
### [中国首部人工智能法草案提请人大初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

《中华人民共和国人工智能法（草案）》12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，这是中国首部人工智能专门法律草案，共 6 章 81 条。草案围绕人工智能发展、治理和国际合作作出规定，并为各行业应用预留制度空间；在治理上要求建立人工智能协调机制、覆盖全生命周期的安全风险防治体系，以及分级分类治理和动态适应的监管体系。草案还明确，对不履行安全义务、导致安全风险或严重后果的行为追究法律责任，但公开报道尚未披露具体义务、监管细则和时间表。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 此次进行的是初次审议，属于草案进入全国人大常委会审议程序的第一步，目前仍是草案而非已生效法律。按立法程序，草案还需经过后续审议、修改和表决，相关具体要求也可能在配套规则中进一步明确。

**「影响」** 对在中国开发或部署人工智能的企业而言，草案释放的合规方向是按风险分级分类承担覆盖全生命周期的安全义务；但公开报道未给出具体义务、处罚幅度、生效时间或过渡安排，企业目前只能进行框架性准备，尚不能据此确定逐条合规要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.eastmoney.com/a/202612283965427194.html">人 工 智 能 法 草 案 提请 全 国 人 大 常 委 会 会 议初次审议 _ 东方财富网</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI governance`, `#China AI policy`, `#legislation`, `#AI safety`

---

<a id="item-tech-news-9"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti 网络监控工具存在一个被跟踪为 GHSA-qpc4-4j9q-wc9g、评分 9.8 的严重漏洞，攻击者无需登录即可创建永久管理员账户。该漏洞仅在 nginx 把请求转交 PHP-FPM 前未先检查所请求文件是否存在的配置下成立，受影响版本为 1.2.0 至 1.2.31。目前尚无修复版本，概念验证代码已公开，也还没有分配 CVE 编号。研究人员在实验室中复现了该问题，并指出有三种配置可以阻断攻击；截至目前没有已确认的实际攻击。

telegram · zaihuapd · 12月28日 13:57

**「背景」** 此类绕过通常源于 PHP 的路径解析行为：当 nginx 把请求交给 PHP-FPM 时若不对目标文件做存在性检查，指向不存在脚本的路径仍可能被解析到入口 PHP 文件并执行。Cacti 的安全公告 GHSA-qpc4-4j9q-wc9g 于 2026 年 12 月 27 日在 GitHub 发布，列明受影响版本范围为 1.2.0 至 1.2.31，并说明当时尚无可用补丁。

**「影响与应对」** 由于没有修复版本，使用受影响版本且通过 nginx + PHP-FPM 提供服务的 Cacti 运维方只能依靠配置层面的缓解：在 PHP location 中添加文件存在性检查、设置 cgi.fix\_pathinfo=0，或限制对 Cacti 的访问范围。同时应审查现有管理员账户与 SNMP 字符串，以排查是否已被植入持久账户或读取敏感配置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>
<li><a href="https://siberhavadis.com/siber-guvenlik-haber/cacti-ghsa-qpc4-4j9q-wc9g-nginx-kimlik-dogrulamasiz-yonetici/">Cacti Güvenlik Açığı GHSA - qpc 4 - 4 j 9 q - wc 9 g | Siber Havadis</a></li>

</ul>
</details>

**标签**: `#Cacti`, `#security vulnerability`, `#nginx`, `#PHP-FPM`, `#open source`

---

<a id="item-tech-news-10"></a>
### [谷歌工程师用 Rust 重写 Chrome 顶部界面，原型尚未合入](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

谷歌工程师正在用 Rust 重写 Chrome 的标签页、地址栏和工具栏。Chromium 公开代码评审中出现两份独立的 Rust 界面原型，其中一份于 12 月 18 日提交，覆盖 Windows、macOS、Linux 和 ChromeOS。两份原型均未合入正式版本，工具栏原型默认关闭；早期测试显示，新标签页启动时界面显示慢约 13 至 14 毫秒。谷歌同时在探索用 HTML、CSS 和 TypeScript 实现顶层界面，这些重写都不涉及 Blink 和 V8。

telegram · zaihuapd · 12月29日 01:11

**「背景」** Chrome 的标签页、地址栏和工具栏属于浏览器的人框架（顶层界面）代码，重写对象只限于这一层，不触及负责网页渲染的 Blink 和负责脚本执行的 V8。此类改动通常先以未合入的评审原型存在，因此现在还无法判断它是否会进入正式版本。

**「影响」** 目前这对用户没有可感知的收益：原型尚未合入，工具栏原型默认关闭。对关注 Chromium 的开发者而言，13 至 14 毫秒的新标签页启动延迟是已知回归，如果 Rust 方案后续要推进，需要先解决这一开销。

**标签**: `#Rust`, `#Chromium`, `#Chrome UI`, `#Web-based UI`, `#Browser engineering`

---

<a id="item-tech-news-11"></a>
### [摩尔线程发布夸娥 3.0 十万卡智算集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

12 月 29 日，摩尔线程在 MUSA 开发者大会·2026 上发布夸娥 3.0 十万卡超级智算集群，面向需要超大规模 AI 训练的客户。官方称该集群支持 10 万亿参数以上模型训练，AI 算力 240 EFLOPS，系统内存 25PB、存储 350PB，并采用十万卡单体液冷超节点设计，运行稳定性 95% 以上，系统功率 185MW。摩尔线程同时发布 AI 训练套件，包含训练诊断工具 KUAE Insight 和性能仿真工具 SimuMax 等，并称支持强化学习常用框架。上述指标均为厂商口径，来源未披露独立基准测试、交付时间或实际部署案例。

telegram · zaihuapd · 12月29日 04:22

**「背景」** 摩尔线程此前已在首届 MUSA 开发者大会上公布新架构及万卡训练相关成果，本次将集群规模推进到十万卡。

**「影响」** 对计划部署超大规模训练集群的机构，185MW 的系统功率和单体液冷超节点设计是供电与散热规划的关键约束；开发者则可使用随附的 KUAE Insight 与 SimuMax 进行训练诊断和性能仿真。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260616A09TUG00">摩 尔 线 程 MUSA ...</a></li>
<li><a href="https://post.smzdm.com/p/apwn9nqx/">摩 尔 线 程 举办 MUSA 开 发 者 大 会 ：&quot;花港&quot;新架构与 万 卡 集群让AI...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#GPU clusters`, `#Moore Threads`, `#AI training`, `#China tech`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 上的首日支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482B 参数 MoE 扩散 Transformer，可联合生成视频与立体声音频；vLLM-Omni 在其发布首日提供支持，核心挑战是把 463.86B 路由专家参数与长序列注意力分摊到多卡，并控制通信和显存。

**「方案」** vLLM-Omni 将 40 层 DiT 中 36 个 MoE 层按 16 个路由头切分：每头从 256 个专家中选 8 个，每 token 共激活 128 个专家。八卡 Ulysses 下每卡负责两个头及全部 512 个专家，先把 token 投影为 16 个 512 维向量，经 all-to-all 换取全序列，本地选专家、归约后再换回，因此每头激活 8 个专家也不会放大通信负载。作者在八张 B300 上用同一 10 秒咖啡馆提示词测试 FlashInfer 专家精度：FlashInfer BF16→NVFP4 使峰值显存从 173.42 GiB 降到 89.41 GiB，减少 84.01 GiB（48.4%），但耗时仅从 113.36 秒变为 111.58 秒；由于每种配置只计时一次，不能认定这 1.78 秒加速可复现。以原生 BF16 帧为参考，RGB 平均绝对误差由 1.44 升至 7.23（0–255 标度），音频质量与口型同步未评估。注意力方面，Sol-Attn 按 64-token 块估计哪些视频块需要完整计算，同时让含音频、文本或参考 token 的块保持双向稠密；在 93,795 token 的合成 BF16 输入上，它比 FlashAttention-2 快约 3.3–3.55 倍。H100 八卡流式卸载中，Sol-Attn 让 6.25% 预取未能按时完成，但 4 秒请求的服务时间从 62.16 降到 39.81 秒；B300 八卡优化把三组中位延迟从 131.12 降到 120.57 秒（8.0%），四卡从 306.87 降到 246.03 秒（19.8%），但两种卡数的解码与权重放置不同，差异不能单独归因于 GPU 数量。Ascend 950 上则用 MindIE-SD 的 EagleQBSA 稀疏注意力和 fused\_mhmoe 做对应优化。

**「启示」** MAGI-2 的首日支持表明，按路由头切分专家、配合低精度专家和块稀疏注意力，可把超大 MoE 扩散模型压进多卡显存并改善服务时间；但现有数据多来自单次运行或混杂变量，且精度与音频质量验证仍不完整，部署时应把这些限制视为待验证项。

**标签**: `#MoE diffusion`, `#inference optimization`, `#quantization`, `#distributed inference`, `#vLLM-Omni`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨硬件的高性能可靠 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 多节点异步 RL 训练受限于单 worker 调度、整模型权重同步、草稿模型随策略漂移以及训练-rollout 数值不一致；vime 原有的全异步 rollout 也仍受单 worker 与全量同步制约。

**「方案」** v0.4.0 把请求调度、评分与样本过滤分散到 Ray 节点，由全局调度器组批，并配合 PipelineRL 在权重同步时保留请求状态和 KV cache；作者在 2×16 NPU 上运行 Qwen3.5-35B-A3B，单步 rollout 时间从 451.65 秒降至 383.24 秒，端到端吞吐提高 19.22%。权重同步接入 vLLM 原生 Weight Transfer，Megatron worker 保存分片快照并逐位比较，只发送变化值与索引；在 Qwen3-30B-A3B 上平均载荷从 56.87 GiB 降至 0.38 GiB，双方关闭打包时同步时间下降 60.2%，且 token 序列、对数概率与结束原因同完整检查点一致，但打包优化尚未启用。在线投机解码利用 Actor 阶段收集的特征训练 DSpark/EAGLE3 草稿模型并热更新到 vLLM，DSpark 使 rollout 和整步分别提速 2.02 倍、1.21 倍，在线更新也让 EAGLE3 相对冻结草稿的接受率优势扩大。可靠性方面，Weight Checker 通过清零目标权重并核对校验和验证首次同步，Trace Replay 固定输入输出以定位首个概率分歧，Score Centering 缓解策略梯度漂移；同时支持请求级恢复、故障引擎重启和检查点回滚。这些能力与新增的原生 Ascend NPU 支持、ROCm 改进共同构成跨硬件统一工作流。

**「启示」** 作者认为，把异步调度、稀疏同步、在线投机解码与一致性诊断作为一体化系统能力，可同时缩短 RL 训练步并提升容错；不过这些收益来自首方自测，独立复现及打包传输等后续优化仍待验证。

**标签**: `#asynchronous RL rollout`, `#sparse delta weight synchronization`, `#online speculative decoding`, `#train-rollout consistency`, `#vLLM`

---

<a id="item-tech-blog-3"></a>
### [agent-sprite-forge：将需求转为 2D 游戏美术的智能体技能](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 2.0/10

github · 0x0funky · 12月29日 04:36

**「背景」** 该仓库在 GitHub 每日趋势榜上出现，定位为把一句需求转化为 2D 游戏美术资源的智能体技能，面向需要产出角色、动作与地图等素材的游戏开发者。由于列表页只提供描述与热度数据，具体的痛点界定与设计动机并未在来源中展开。

**「方案」** 根据仓库描述，这是一组以 Python 编写的智能体技能（agent skills），可将请求直接生成为 2D 游戏美术内容，覆盖角色、动作、地图，并已扩展到可在浏览器中直接游玩的完整游戏。该条目于 2026 年 12 月 29 日登上趋势榜，累计获得 11,251 颗星，单日新增 1,492 颗星，说明其在游戏美术生成方向上获得了较高关注。但列表页未给出实现机制、生成质量、测试条件或与既有方案的对比较据，因此这些能力主张目前仅来自作者的自述，尚无法从来源本身评估其技术成色。

**「启示」** 该条目反映出“用智能体把需求直接变成可玩 2D 游戏资产”这一方向正受到开发者关注，但热度并不等同于工程验证，是否值得深入阅读仍需回到仓库查看其实现与证据。

**标签**: `#GitHub trending`, `#AI agents`, `#2D game art`, `#metadata-only`

---

<a id="item-tech-blog-4"></a>
### [agent-wechat：Rust 编写的开源微信客户端替代方案](https://github.com/thisnick/agent-wechat) ⭐️ 2.0/10

github · thisnick · 12月29日 04:36

**「背景」** 微信官方客户端长期缺少面向自动化的开放接口，因此有开发者尝试提供可替代的桌面端、命令行与 API 入口，让脚本和 AI 代理也能操作微信。

**「方案」** GitHub 项目 thisnick/agent-wechat 的定位是「面向桌面、CLI、API 与 AI 代理（OpenClaw）的开源微信客户端替代品」，以 Rust 实现。该条目来自 GitHub 每日趋势榜，披露的信息仅有一句简介、编程语言以及热度数据：累计 4,026 颗星、当日新增 841 颗星，且没有社区评论。条目未包含架构说明、代码走读、协议实现方式、风控与合规取舍，也没有作者的一手工程经验，因此无法据此判断它如何与微信通信、支持哪些功能，或热度背后是否有实质技术支撑。

**「启示」** 这只是一个元数据层面的趋势榜条目：星数反映关注度而非技术质量，在缺少实现细节的情况下，尚不足以支撑任何技术结论或迁移借鉴。

**标签**: `#open-source`, `#WeChat`, `#Rust`, `#GitHub trending`, `#metadata-only`

---

<a id="item-tech-blog-5"></a>
### [NVIDIA/warp：GitHub 趋势榜上的 GPU 仿真框架](https://github.com/NVIDIA/warp) ⭐️ 2.0/10

github · NVIDIA · 12月29日 04:36

**「背景」** 该条目来自 GitHub 每日趋势榜，指向 NVIDIA/warp 仓库；其一句话简介称它是面向 GPU 加速仿真、机器人和机器学习的 Python 框架。榜单只提供语言与星标数据，未说明该框架要解决的具体工程问题或现有方案的不足。

**「方案」** 因此，这条记录能确认的主要是项目存在及受关注程度：仓库以 Python 为主要语言，累计约 8,784 个星标，当日新增 680 个。除此之外，条目没有解释框架如何实现 GPU 加速、支持哪些仿真场景、与其他工具如何比较，也没有代码示例、基准测试、工程权衡或使用限制，读者无法据此判断其技术优劣。

**「启示」** 这条 Trending 记录只能作为发现项目的线索，不能支撑对其技术能力的判断；是否值得深入阅读，仍需查看仓库文档、代码和基准结果。

**标签**: `#GPU simulation`, `#Python framework`, `#GitHub trending`, `#metadata-only`, `#robotics`

---

<a id="item-tech-blog-6"></a>
### [google/or-tools 的 GitHub 趋势条目](https://github.com/google/or-tools) ⭐️ 2.0/10

github · google · 12月29日 04:36

**「背景」** 该条目是 GitHub 每日趋势榜中的仓库 google/or-tools，只给出一行简介、主要语言和星标统计，没有配套文章或社区讨论。

**「方案」** 页面将该项目描述为“Google 的运筹学（Operations Research）工具”，标注的主要语言为 C++；当前总星标数为 16,637，单日新增 605。除这些元数据和流行度信号外，条目没有提供功能说明、实现机制、基准测试或使用案例，因此无法据此判断其具体能力、性能或适用场景。

**「启示」** 这条记录只能说明该开源项目在当日趋势榜上受到关注，不足以支撑任何技术评估或可迁移的工程结论。

**标签**: `#operations-research`, `#open-source`, `#github-trending`, `#cpp`

---

<a id="item-tech-blog-7"></a>
### [Moltskin-Browser：反检测指纹浏览器仓库](https://github.com/yushui2022/Moltskin-Browser) ⭐️ 2.0/10

github · yushui2022 · 12月29日 04:36

**「背景」** 该条目针对的问题是：在多账号或浏览器自动化场景中，往往需要彼此隔离的浏览器指纹环境，并配合代理与本地运行时来运行 AI 代理。

**「方案」** 据仓库描述，Moltskin-Browser 是一个开源的反检测指纹浏览器，基于打过补丁的 Chromium 构建，提供隔离配置文件、代理支持，以及面向 Claude、GPT/Codex、Antigravity 和 MCP 等 AI 代理的本地运行时。趋势榜条目显示，该仓库使用 Python，累计约 1,808 颗星，单日新增 532 颗星。但条目只包含元数据与一句话简介，没有解释 Chromium 的补丁内容、指纹伪装或隔离与代理的具体机制，也没有给出性能、检测绕过效果或已知限制的证据，因此这些能力目前只能看作项目方的自我说明。

**「启示」** 较多星标和单日快速增长说明该仓库受到关注，但仅凭趋势榜条目无法判断其技术深度与实际反检测效果，仍需阅读源码或实测数据才能得出结论。

**标签**: `#github-trending`, `#fingerprint-browser`, `#chromium`, `#browser-automation`, `#ai-agents`

---

<a id="item-tech-blog-8"></a>
### [MinerU：将复杂文档转换为 LLM 可用的 Markdown/JSON](https://github.com/opendatalab/MinerU) ⭐️ 2.0/10

github · opendatalab · 12月29日 04:36

**「背景」** 把 PDF、Office 等格式复杂且版式多变的文档转成适合大模型使用的结构化文本，是 Agentic 工作流中常见的一环。

**「方案」** GitHub 上趋势榜上的 opendatalab/MinerU 是一个 Python 项目，其自我描述是：将 PDF、Office 等复杂文档转换为 LLM 可直接使用的 Markdown 或 JSON，并服务于 Agentic 工作流。该条目仅提供了仓库简介和热度数据：项目当前约有 88,525 个星标，并在当日新增 1,071 个星标。由于来源只有趋势榜的仓库卡片和描述，未包含实现原理、转换质量、性能数据或权衡讨论，因此这里只能确认它被定位为面向 LLM 的文档解析与转换工具，无法据此评估其具体效果。

**「启示」** MinerU 的热度反映出“文档到 LLM 可用结构化文本”这一环节需求旺盛，但仅凭趋势榜的热度数据不足以判断它的技术优劣。

**标签**: `#document parsing`, `#PDF conversion`, `#LLM workflows`, `#GitHub trending`

---

<a id="item-tech-blog-9"></a>
### [Thysrael/Horizon：AI 新闻雷达仓库条目](https://github.com/Thysrael/Horizon) ⭐️ 1.0/10

github · Thysrael · 12月29日 04:36

**「背景」** GitHub 每日趋势榜收录了 Thysrael/Horizon：一个用 Python 编写的 AI 新闻聚合器，仓库简介称其为“个人 AI 新闻雷达”，主打“更少噪音，更多信号”。

**「方案」** 但当前条目只提供仓库名、一句话简介、编程语言，以及 22,886 个总星标和当日新增 1,853 个星标等元数据，没有正文、架构说明、实现细节或效果数据，也没有社区评论。因此无法据此还原它如何筛选与聚合新闻，或评估其技术取舍。

**「启示」** 这类趋势榜条目只能说明关注度，不能支撑技术判断；要评估该项目，仍需回到仓库文档和代码本身。

**标签**: `#github-repository`, `#ai-news-aggregator`, `#metadata-only`, `#no-technical-content`

---

<a id="item-tech-blog-10"></a>
### [Decepticon：Python 红队自主黑客代理](https://github.com/BitterSecurity/Decepticon) ⭐️ 1.0/10

github · BitterSecurity · 12月29日 04:36

**「背景」** 红队工作中的侦察、验证与攻击链编排往往需要大量人工操作，用自主代理承接这类流程是安全工具的一个探索方向。Decepticon 以 GitHub 每日趋势仓库的形式出现，其描述仅一句话：“Autonomous Hacking Agent for Red Team”。

**「方案」** 该仓库使用 Python 编写，仓库描述自称是面向红队的自主黑客代理。趋势榜显示其总星标为 28,585，单日新增 1,546。除此之外，目前可获取的信息只有仓库名、编程语言、这一句描述和星标数据：没有架构说明、所依赖的模型或工具链、实测效果，也没有讨论误报、权限边界或代理失控风险，社区评论区同样为空。因此无法核实它“自主”到什么程度、在真实红队任务中是否可靠，也无法判断它与其他安全工具链的集成方式。较高的星标增速只能说明它在短时间内受到大量关注。

**「启示」** 对这类在趋势榜上获得热度的安全代理项目，星标数只是关注度信号，并不能作为技术能力的证据。要判断它的实际价值，仍需回到仓库本身检查代码、文档与可复现的评测结果。

**标签**: `#github-trending`, `#no-substantive-content`, `#security-tooling`, `#insufficient-evidence`

---

<a id="item-tech-blog-11"></a>
### [lusor-ai/lusor：云端真机部署移动智能体](https://github.com/lusor-ai/lusor) ⭐️ 1.0/10

github · lusor-ai · 12月29日 04:36

**「背景」** lusor-ai/lusor 出现在 GitHub 每日趋势榜上，仓库描述只有一句话：把智能体带到移动端，在云端大规模部署真实的 iPhone 和 Android 设备。除这条宣传性描述和 TypeScript 语言标签外，条目没有交代它针对的具体问题或使用场景。

**「方案」** 目前能核实的只有仓库元数据：总星标约 2,740，单日新增 920。条目没有提供文档、架构说明、性能数据或与其他方案的对比，因此无法还原它如何调度真机、如何与智能体框架对接，也看不到成本、稳定性或扩展性方面的取舍。仓库描述提出了"规模化部署真实移动设备"的主张，但缺少实现机制和验证证据；星标增速只是社区关注度指标，本身不构成技术论证。

**「启示」** 就现有信息而言，这个条目反映的是社区热度而非可评估的工程方案；在出现文档或代码级细节之前，技术读者还无法据此判断它的实际能力与适用边界。

**标签**: `#github-trending`, `#metadata-only`, `#mobile-agents`, `#no-technical-content`

---

<a id="item-tech-blog-12"></a>
### [Agent-Reach：让 AI 智能体读取多平台内容的 CLI](https://github.com/Panniantong/Agent-Reach) ⭐️ 1.0/10

github · Panniantong · 12月29日 04:36

**「背景」** AI 智能体通常无法直接读取互联网上的内容，而接入各平台的官方 API 可能需要付费，Agent-Reach 的项目描述正针对这一问题。

**「方案」** Agent-Reach 是一个用 Python 编写的命令行工具，项目描述称它能给 AI 智能体装上“眼睛”，使其读取并搜索 Twitter、Reddit、YouTube、GitHub、Bilibili 和小红书，并强调“一个 CLI、零 API 费用”。该仓库在 GitHub 每日趋势榜上显示总星标 128,950、当日新增 2,232。不过，该条目只包含营销式简介和仓库元数据，没有提供实现方式、数据获取机制、效果证据或限制说明，因此这些能力声明无法仅凭条目内容验证。

**「启示」** 该项目的热度说明跨平台读取能力对智能体开发者有吸引力，但在缺少代码与文档细节的情况下，其实际可用性仍需进一步核查。

**标签**: `#github-trending`, `#ai-agents`, `#cli`, `#web-scraping`, `#promotional`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普称美军对古巴发动精确打击 哈瓦那港军事设施被摧毁](https://wallstreetcn.com/articles/3789040) ⭐️ 9.0/10

美国总统特朗普 12 月 28 日称，他已下令美军对古巴发动“精确打击”，摧毁哈瓦那港的军事设施、海军造船厂以及进攻性无人机和导弹项目，并称行动“完全成功”。古巴国家主席迪亚斯-卡内尔则表示，美方袭击哈瓦那人口稠密地区一处设施，造成一人受伤，古巴已决定与美国断绝外交关系。

rss · 华尔街见闻 · 12月28日 11:27

**「背景」** 此次行动是自 1961 年美国中央情报局支持的猪湾事件以来，美国首次对古巴发动军事打击；此前特朗普政府已通过不断升级的制裁和事实上的石油封锁向古巴施压。

**「影响」** 白宫在打击后暗示，哈瓦那可能把美国墨西哥湾沿岸的液化天然气出口列为目标，这使美国能源出口面临潜在风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.politico.com/news/2026/12/28/trumps-cuba-strike-risk-u-s-energy-exports-01228439">Trump’s Cuba strikes expose risks to US oil and gas exports</a></li>

</ul>
</details>

**标签**: `#US-Cuba conflict`, `#military strike`, `#sanctions`, `#market reaction`, `#energy crisis`

---

<a id="item-finance-news-2"></a>
### [上海印发“模塑申城”方案，提出 2028 年人工智能产业规模超 8500 亿元](https://wallstreetcn.com/articles/3789099) ⭐️ 8.0/10

上海市政府办公厅印发《上海市关于深入推进“模塑申城”加快智能经济发展的实施方案》，提出到 2028 年带动人工智能产业规模超过 8500 亿元，并部署十万亿参数级基础模型攻关以及算力券、模型券等支持措施。

rss · 华尔街见闻 · 12月29日 03:38

**「背景」** 上海在 2024 年底已印发人工智能“模塑申城”实施方案，提出建设智能算力集群和语料供给体系等行业基础底座；此次文件是在此基础上进一步提出的深入推进方案，并将目标明确到 2028 年。

**「影响」** 方案提出的算力券、模型券和场景开放措施直接面向上海本地算力服务商、模型开发企业和具身智能机器人厂商，但相关指标是 2028 年前的规划目标，并非已实现结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.shanghai.gov.cn/nw12344/20241227/670ecb743f954adfbc4fa60aaf3c688b.html">上海市人民政府办公厅印发《关于人工智能“模塑申城”的实施方案》的通...</a></li>

</ul>
</details>

**标签**: `#人工智能`, `#产业政策`, `#上海`, `#算力基础设施`, `#具身智能`

---

<a id="item-finance-news-3"></a>
### [OpenAI 增长放缓，2027 年营收或较承诺少 440 亿美元](https://wallstreetcn.com/articles/3789076) ⭐️ 8.0/10

据《金融时报》和《华尔街日报》报道，OpenAI 收入增长放缓，按 11 月增速推算，其 2027 年营收将比向投资者承诺的 1050 亿美元少约 440 亿美元。

rss · 华尔街见闻 · 12月29日 00:13

**「背景」** 这一缺口源于增速落差：要从 11 月底 500 亿美元的年化收入达到 2027 年 1050 亿美元，需连续 12 个月每月环比增长约 11%，而 11 月实际增速仅 3%。

**「影响」** 据 The Information 测算，若 2027 年收入缺口兑现且不削减成本，OpenAI 当年现金消耗将升至约 840 亿美元，到 2028 年初现金储备降至约 410 亿美元，进而加大其算力账单支付和 IPO 融资压力。

**标签**: `#OpenAI`, `#IPO`, `#AI行业`, `#融资与估值`, `#市场风险`

---

<a id="item-finance-news-4"></a>
### [Anthropic 据报直接接手得州数据中心十年租约，合同收入约 52 亿美元](https://wallstreetcn.com/articles/3789074) ⭐️ 8.0/10

据 The Information 周一报道，Anthropic 已与数据中心开发商 Cipher Digital 达成协议，在 Fluidstack 现有十年租约到期后，直接承租其位于得克萨斯州的 Barber Lake 数据中心设施。Cipher 此前披露，这份新增十年租约预计将带来约 52 亿美元的合同收入。

rss · 华尔街见闻 · 12月28日 22:35

**「背景」** Cipher 于去年 9 月与美国云计算服务商 Fluidstack 签署了这座数据中心的初始十年租约；今年 9 月，Cipher 将租期延长至 20 年，并取消 Fluidstack 两次各五年的续租选择权，当时只把新增租户称为“头部 AI 实验室”。

**「影响」** 依靠先租入数据中心、再向 AI 实验室出租算力的中间商，将面临大客户直接与数据中心业主签约、被绕过的压力；Fluidstack 已取消在法国北部和得州 Odessa 等地的项目，转向在印第安纳、得州和弗吉尼亚自建数据中心。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sec.gov/Archives/edgar/data/1819989/000181998926000043/barberlakeleaseamendmentpr.htm">Document - SEC.gov</a></li>
<li><a href="https://www.datacenterdynamics.com/en/news/cipher-extends-barber-lake-data-center-lease-commitments-to-20-years/">Cipher extends Barber Lake data center lease commitments to ...</a></li>
<li><a href="https://www.sec.gov/Archives/edgar/data/1819989/000181998926000043/cifr-20260924.htm">cifr-20260924 - SEC.gov</a></li>

</ul>
</details>

**标签**: `#AI基础设施`, `#数据中心`, `#Anthropic`, `#Fluidstack`, `#长期租约`

---

<a id="item-finance-news-5"></a>
### [圣诞三天全球至少 10 国银行报告网络安全事件，中国银企直联端口遭入侵](https://wallstreetcn.com/articles/3789060) ⭐️ 8.0/10

据 Cointelegraph 12 月 27 日汇总，圣诞节前后三天内，全球至少 10 个国家和地区的银行报告网络安全事件或可疑活动，涉及客户数据泄露和未经授权转账。中国内地方面，据《中国新闻周刊》报道，数家支付机构的银企直联端口遭入侵，部分企业出现千万元级损失，部分国有大行通知企业客户当日拔除银企直联 U 盾。

rss · 华尔街见闻 · 12月28日 13:47

**「背景」** 银企直联是银行为企业批量管理资金提供的服务；据披露，此次攻击主要针对企业端财务、办公自动化及司库系统而非银行核心系统，部分老旧系统缺乏更新、自动签名机制减少人工复核，放大了资金风险。

**「影响」** 新加坡马来亚银行确认约 1,160 名客户受影响，其中 138 名发生未经授权转账，合计 22.7 万新元（约合人民币 116.8 万元），并承诺向相关客户赔付。

**标签**: `#banking cybersecurity`, `#cyberattacks`, `#AI-enabled threats`, `#financial stability`, `#China payments`

---

<a id="item-finance-news-6"></a>
### [蚂蚁灵波完成 60 亿元 A 轮融资](https://wallstreetcn.com/articles/3789101) ⭐️ 7.0/10

12 月 29 日，蚂蚁集团旗下具身智能公司蚂蚁灵波宣布完成 60 亿元 A 轮融资，超 20 家产业及财务投资机构参投，蚂蚁集团持续参投，资金将主要用于具身原生基础模型研发及商业化落地。据全天候科技获悉，本轮投资机构按 100 亿元、150 亿元和 200 亿元三档估值同时签约，能否提供产业资源是影响入股价格的重要因素。

rss · 华尔街见闻 · 12月29日 04:01

**「背景」** 蚂蚁灵波成立于 2024 年 12 月，由蚂蚁集团全资设立，专注具身智能基础模型研发，试图为不同形态的机器人打造通用的“大脑”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.lanjinger.com/d/1785728849068344025">独家｜ 蚂 蚁 灵 波 将开启独 立 融资_资讯-蓝鲸财经</a></li>

</ul>
</details>

**标签**: `#具身智能`, `#融资`, `#蚂蚁集团`, `#人工智能`, `#估值`

---

<a id="item-finance-news-7"></a>
### [巴克莱测算：Anthropic 每 1 美元收入算力成本将升至 1.17 美元](https://wallstreetcn.com/articles/3789090) ⭐️ 7.0/10

巴克莱测算，Anthropic 每 1 美元收入对应的算力支出将从今年第四季度的 0.99 美元升至明年一季度的 1.17 美元，尽管其营收仍在增长。

rss · 华尔街见闻 · 12月29日 04:00

**「背景」** 公司今年前三季度 332 亿美元收入中，有 263 亿美元为可随客户用量增减的按量计费，而截至 9 月 30 日的算力与数据中心承诺达 9009 亿美元，使收入确定性弱于长期支出义务。

**「影响」** 对投资者而言，巴克莱预计公司现金消耗将延续至 2030 年，IPO 后 1661 亿美元资金中 76%将在 2029 年底前耗尽；若 AI 需求放缓，还可能面临产能过剩风险。

**标签**: `#Anthropic`, `#AI算力成本`, `#巴克莱`, `#现金流与估值`, `#AI行业竞争`

---

<a id="item-finance-news-8"></a>
### [金价年内自高点回落逾 30%，与股市相关性升至约 0.41](https://wallstreetcn.com/articles/3789078) ⭐️ 7.0/10

据《华尔街日报》12 月 28 日报道，金价 1 月底一度突破每盎司 5500 美元后已自盘中高点回落逾 30%，正走向十多年来最差的年度表现；同期黄金与标普 500 指数的相关系数从 2005 年至 2025 年平均约 0.04 升至约 0.41。

rss · 华尔街见闻 · 12月28日 23:59

**「背景」** 通常情况下，中东战事和顽固通胀、叠加美联储降息预期，都会支撑黄金等避险资产；报道指出，2026 年美联储反而转向加息以应对通胀，这一政策预期反转压制了金价。

**「影响」** 对于用黄金对冲股市下跌的投资者而言，黄金在抛售中常被卖出变现，使其组合缓冲效果减弱——9 月以来标普 500 指数下跌的交易日中，黄金有超过 70%的时间同步下跌，而历史水平约为一半。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wsj.com/finance/commodities-futures/in-a-weird-2026-gold-often-traded-more-like-a-stock-than-a-safe-haven-34a7342f">In a Weird 2026, Gold Often Traded More Like a Stock Than a ...</a></li>

</ul>
</details>

**标签**: `#黄金`, `#美联储政策`, `#市场相关性`, `#大宗商品`, `#避险资产`

---
{% endraw %}
