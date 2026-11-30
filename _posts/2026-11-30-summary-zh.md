---
layout: default
title: "Horizon Summary: 2026-11-30 (ZH)"
date: 2026-11-30
lang: zh
---

> 从 55 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [近 20 亿条凭据暴露于公开数据库](#item-tech-news-1) ⭐️ 8.0/10
2. [Cloudflare 后量子加密采用率](#item-tech-news-2) ⭐️ 7.0/10
3. [TrojanMaxxing：用权重编程植入 VLM 后门](#item-tech-news-3) ⭐️ 7.0/10
4. [编码代理普及后，工程师的核心职责](#item-tech-news-4) ⭐️ 7.0/10
5. [《RuneScape》遭入侵，Jagex 敦促玩家立即改密](#item-tech-news-5) ⭐️ 7.0/10
6. [黄仁勋本周将赴美国国会作证](#item-tech-news-6) ⭐️ 6.0/10
7. [印度 Astrobase 融资 7500 万美元研发可重复使用火箭](#item-tech-news-7) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [近 20 亿条凭据暴露于公开数据库](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 8.0/10

据 ExpressVPN 的研究页面，安全研究人员发现一个公开可访问的数据库，其中包含近 20 亿条暴露的凭据记录。如此庞大的数据规模增加了攻击者进行撞库和账户接管尝试的潜在风险，但现有材料未说明这些凭据是否仍然有效。公开信息也缺少数据库的具体构成、数据来源、覆盖服务及去重情况，因此无法准确评估实际可利用程度。

hackernews · basilgohar · 11月29日 17:26 · [社区讨论](https://news.ycombinator.com/item?id=50690043)

**「背景」** “凭据暴露”通常指用户名、密码或其哈希值被泄露并汇总在数据库中，攻击者可利用这些数据在多个网站尝试登录，即实施撞库攻击。声称包含近 20 亿条凭据并不一定代表近 20 亿个不同用户或仍然有效的账户，因为其中可能存在重复记录、过期数据，且目前缺乏足够信息确认数据集的构成与时效性。

**「潜在影响」** 据报道，该未加密数据库中的约 20 亿条记录包含密码、邮箱、Cookie、会话令牌、设备详情及已保存的应用凭据，可能加剧密码撞库、账号接管和会话劫持风险；由于记录存在大量重复，实际受影响的独立用户人数可能明显少于 20 亿。

**「社区讨论」** 有评论者开玩笑把“20 亿”与模型参数规模相混淆，也有人询问该数据集是否已收录进 Have I Been Pwned（HIBP），并分享了其他大规模凭据泄露的报道和密码管理方案。讨论尚未就数据有效性、实际影响或防护措施形成明确共识。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybernews.com/security/supersized-dataset-2-billion-records-exposed/">2 Billion Records Exposed in Massive Credential Leak | Cybernews</a></li>
<li><a href="https://www.digitaljournal.com/article/nearly-two-billion-login-credentials-exposed-in-unsecured-database-raising-new-cybersecurity-concerns/">Nearly two billion login credentials exposed in unsecured ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#credential exposure`, `#data breach`, `#password security`, `#infosec research`

---

<a id="item-tech-news-2"></a>
### [Cloudflare 后量子加密采用率](https://radar.cloudflare.com/post-quantum) ⭐️ 7.0/10

Cloudflare Radar 的后量子加密采用数据表明，在其衡量的源站中，28.7% 已支持后量子加密，说明相关 TLS 部署已经展开，但覆盖面仍然有限。这是一项采用进展快照，而非新的加密技术突破；评估实际可用性时还需考虑地域准备度以及源站密钥交换（origin KEX）等因素。该数据可帮助网站运营者和安全团队判断后量子迁移进度并安排后续规划。

hackernews · mfiguiere · 11月29日 23:31 · [社区讨论](https://news.ycombinator.com/item?id=50693569)

**「后量子 TLS 基础」** 后量子密码用于应对量子计算机可能对现行公钥密码体系造成的威胁；在 TLS 中，Cloudflare 采用经典算法与后量子算法并行的混合密钥交换，以兼顾安全迁移和兼容性。Cloudflare Radar 会衡量 HTTPS 请求中后量子密钥交换的使用比例并按国家或网络细分，但浏览器到 Cloudflare 边缘的支持并不代表源站同样就绪，完整的源站链路还需配置后量子认证或密钥交换。

**「对源站部署的影响」** 按该项统计口径，28.7% 的源站支持后量子加密，意味着多数源站仍需具备 TLS 1.3 和混合密钥交换能力；Cloudflare 的自动密钥交换虽会在源站支持时优先采用后量子连接，但访客到源站的链路不会仅因边缘支持而自动获得端到端后量子保护。Cloudflare 客户可通过 Logpush、Log Explorer 和 HTTP Traffic Analytics 查看访客连接协商的算法与后量子使用情况，用于审计部署，但这类边缘遥测不能替代对源站配置的单独核验。

**「社区讨论」** 评论者对 28.7% 的采用率偏低感到意外，并质疑现代服务器和操作系统是否本应默认支持，以及低采用率究竟源于少数大型服务商还是缺少 TLS 的长尾网站；也有人担忧后量子安全无法抵御尚未发现的数学突破，甚至可能受到前沿 AI 探索新算法的影响。实务反馈包括设置紧急升级提醒、希望 Cloudflare 在 /cdn-cgi/trace 中暴露 origin KEX 状态，以及报告新西兰按国家维度达到 81% 就绪，并希望提供可输入具体 HTTPS 域名直接判断支持情况的工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://radar.cloudflare.com/post-quantum">Post - Quantum Encryption Worldwide | Cloudflare Radar</a></li>
<li><a href="https://radar.cloudflare.com/post-quantum/us">Post - Quantum Encryption in the United States | Cloudflare Radar</a></li>
<li><a href="https://radar.cloudflare.com/post-quantum/as212238">Post - Quantum Encryption from AS212238 | Cloudflare Radar</a></li>
<li><a href="https://blog.cloudflare.com/automatic-key-exchange-for-origins/">Automatic Key Exchange: faster, post-quantum secure origin ...</a></li>
<li><a href="https://blog.cloudflare.com/post-quantum-visibility/">Is your domain using post-quantum encryption? Now you can see ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#TLS`, `#web security`, `#encryption adoption`, `#Cloudflare`

---

<a id="item-tech-news-3"></a>
### [TrojanMaxxing：用权重编程植入 VLM 后门](https://arxiv.org/abs/2611.27425) ⭐️ 7.0/10

题为《TrojanMaxxing: One-shotting VLM backdoors with weight-space programming》的 arXiv 预印本（编号 2611.27425）提出，通过直接操纵视觉语言模型（VLM）的权重空间来植入后门。该方法与模型供应链安全直接相关：如果部署的模型因后门而在特定输入下产生攻击者预设结果，依赖该 VLM 的系统可能受到影响。不过，现有材料未提供触发规则、具体编程流程、基准测试、成功率、隐蔽性或迁移能力数据，因此无法判断“一次注入”的实际可行性，也无法确认其与传统对抗样本或普通模型异常行为之间存在本质差异。

hackernews · hvp1621 · 11月29日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50689903)

**「背景：权重空间编程与模型后门」** 权重空间编程（weight-space programming, WSP）是近期由 Takehi 等人提出的能力：只需给出自然语言目标，前沿大语言模型即可直接读取并编辑另一个神经网络的权重来实现该目标，无需基于梯度的训练，这项技术此前已被用于提升模型在数学推理、医学问答等基准上的表现。模型后门（backdoor）则是指在权重或训练流程中植入隐蔽的触发机制，使模型在遇到特定输入时输出攻击者预先指定的结果，而其他正常行为不受影响。TrojanMaxxing 正是把为视觉语言模型（VLM）植入后门这一任务重新表述为 WSP 任务，声称可借此在不使用梯度、也不额外训练的情况下植入视觉触发型后门。

**「影响」** 对下载或部署第三方视觉语言模型权重的团队，最直接的风险是恶意权重可能在特定触发输入下操纵输出，因此应将模型检查点纳入软件供应链验证；但现有材料不足以证明该方法的实际成功率、隐蔽性或其与普通对抗行为的本质差异。

**「社区讨论」** 评论者对“后门”的定义和威胁模型存在分歧：jameshart 认为，如果攻击者本来就能控制模型输入，系统就不应信任模型对该输入的任意输出，因此这未必是传统意义上的后门。其他人则把模型权重类比为不可信程序文件，认为能够读写模型文件的攻击者最终可能植入或逆向出后门；SCHiM 还提出，国家级行为者可能通过故意削弱开源网络安全模型来扩大攻防优势，但这些内容属于观点与设想，现有材料不足以验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.27425">[2611.27425] TrojanMaxxing: One-shotting VLM Backdoors with ...</a></li>
<li><a href="https://arxiv.org/pdf/2611.27425v1">TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space ...</a></li>
<li><a href="https://www.catalyzex.com/paper/trojanmaxxing-one-shotting-vlm-backdoors-with">TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space ...</a></li>
<li><a href="https://www.researchgate.net/publication/356203501_Hidden_Backdoors_in_Human-Centric_Language_Models">Hidden Backdoors in Human-Centric Language Models | Request PDF</a></li>

</ul>
</details>

**标签**: `#AI security`, `#vision-language models`, `#model backdoors`, `#weight-space programming`, `#model supply chain`

---

<a id="item-tech-news-4"></a>
### [编码代理普及后，工程师的核心职责](https://simonwillison.net/2026/Nov/29/lennys-podcast/) ⭐️ 7.0/10

Simon Willison 在 Lenny Rachitsky 的播客中第二次亮相，节目于 11 月 16 日录制，延续两人 4 月的访谈，重点讨论过去一年编码代理广泛采用后软件工程的变化。Willison 认为，手工编写代码这一能力正在逐渐淡出，但判断什么值得构建、权衡取舍，以及确保系统性能和安全的责任仍属于工程师，而他的工程能力也是高效驾驭这些代理的前提。节目还讨论了 AI 热潮、提示注入、代理是否具有自主性、递归自我改进和 2027 年速度提升等议题。Willison 提到此前关于“50%的工程师将用 AI 编写 95%的代码”的预测，并表示在其观察范围内这一状态已经出现，但对哪类工程师最受冲击仍不确定，可能是初级工程师而非中级工程师。

rss · Simon Willison · 11月29日 23:58

**「背景」** 编程智能体是通过自然语言交互来生成或修改代码的 AI 工具，其普及让“亲手敲代码”更快被自动化，但产品取舍、性能、安全和工程判断仍需要工程师负责。这次节目是 Simon Willison 第二次做客 Lenny Rachitsky 的播客，录于 11 月 16 日，延续双方 4 月的对话，回顾过去 12 个月中软件工程因编程智能体广泛采用而发生的变化。

**「代理式编码的团队影响」** Simon Willison 认为，编码代理普及后，开发者的关键产出将更多转向需求取舍、方案权衡、性能与安全验证和代理协调，而不只是手写代码；Anthropic 的 2026 年趋势报告称，掌握全开发生命周期中的代理协调可让团队将功能交付周期从数天缩短到数小时。 “数天到数小时”的对比来自厂商报告，另一项纵向混合方法研究的摘要也未提供统一的交付周期改善数据，因此这一提速更适合作为潜力信号，而非普遍保证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/29/lennys-podcast/">Lenny’s Podcast: Coding is solved—now what do we do?—Simon ...</a></li>
<li><a href="https://www.lennysnewsletter.com/p/coding-is-solvednow-what-do-we-do">Coding is solved—now what do we do? | Simon Willison</a></li>
<li><a href="https://arxiv.org/abs/2605.23135">[2605.23135] The Impact of AI Coding Assistants on Software ...</a></li>
<li><a href="https://resources.anthropic.com/hubfs/2026+Agentic+Coding+Trends+Report.pdf">2026 Agentic Coding Trends Report - resources.anthropic.com</a></li>

</ul>
</details>

**标签**: `#coding agents`, `#software engineering`, `#AI-assisted development`, `#developer skills`

---

<a id="item-tech-news-5"></a>
### [《RuneScape》遭入侵，Jagex 敦促玩家立即改密](https://www.theverge.com/tech/1045947/runescape-breach) ⭐️ 7.0/10

Jagex 检测到系统遭到未经授权访问后，于周六暂停《RuneScape》和《Old School RuneScape》服务。公司随后确认此次入侵暴露了数百万名玩家的邮箱地址，并可能涉及哈希密码和验证器信息。由于公开报道尚未提供完整技术细节，密码及验证器数据实际泄露的范围仍不明确。目前服务已经恢复，Jagex 建议所有玩家立即更改密码。

rss · The Verge · 11月29日 20:02

**「事件背景」** RuneScape 和 Old School RuneScape 均为 Jagex 运营的网络游戏服务，本次事件中两套服务因检测到未授权访问而短暂离线。哈希密码并非明文，但泄露后仍可能被离线破解；至于可能暴露的身份验证器数据具体包含哪些信息，现有报道尚未说明，因此无法判断玩家账户被直接接管的程度。

**「对玩家的直接影响」** 此次入侵已暴露数百万 RuneScape 玩家的邮箱地址，并可能波及哈希密码和验证器令牌，所有玩家应立即重置密码以降低账户安全风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.polygon.com/runescape-hack-exposes/">RuneScape hack potentially exposes millions of player account ...</a></li>
<li><a href="https://gameriv.com/runescape-data-breach-jagex-password-reset/">RuneScape Suffers Major Data Breach as Jagex Urges Players to ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#data breach`, `#credential security`, `#RuneScape`, `#Jagex`

---

<a id="item-tech-news-6"></a>
### [黄仁勋本周将赴美国国会作证](https://www.theverge.com/ai-artificial-intelligence/1046023/jensen-huang-scheduled-to-testify-before-congress-this-week) ⭐️ 6.0/10

英伟达 CEO 黄仁勋计划于本周赴美国国会两院作证，12 月 1 日参加包括众议院情报委员会和外交事务委员会在内的三个众议院委员会联合简报，并于 12 月 3 日出席参议院银行委员会公开听证。英伟达总法律顾问蒂姆·泰特（Tim Teter）还将在周三的众议院闭门会议中接受选定委员会质询。此次安排与英伟达首次在华盛顿举行 GTC 开发者大会（11 月 30 日至 12 月 3 日）重叠，黄仁勋预计将打破自 2009 年以来的惯例，缺席 GTC 主旨演讲，改由副总裁伊恩·巴克（Ian Buck）等四位高管主讲物理 AI、智能体和主权 AI。随附摘要称相关国会活动涉及 AI 芯片出口管制与国家安全，但目前尚未公布具体证词、议员问题或政策结果。

rss · The Verge · 11月29日 21:43

**「背景」** 此次国会问询源于围绕英伟达及一项被指涉及中国的企业间谍活动的国家安全争议；黄仁勋是在共和党议员威胁传票后，同意出席公开及闭门听证。相关安排与英伟达首次在华盛顿举办的 GTC 开发者大会重叠，黄仁勋预计因此缺席大会主旨演讲，改赴众议院闭门简报和参议院公开听证，议题包括国家安全与芯片出口管制。

**「国会质询将聚焦芯片出口与国家安全」** 黄仁勋及英伟达总法律顾问蒂姆·泰特赴国会作证，意味着英伟达的 AI 芯片出口管制与国家安全问题将直接进入立法者审查范围；不过目前仅有日程，尚无证词或政策结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehill.com/policy/technology/6243816-jensen-huang-congress-hearings-nvidia-conference/">Jensen Huang set to face Congress over national security ...</a></li>
<li><a href="https://www.cbsnews.com/news/house-republicans-nvidia-jensen-huang-testimony/">Ex-Nvidia CEO Jensen Huang agrees to testify as Congress ...</a></li>
<li><a href="https://thehill.com/homenews/house/6216614-jensen-huang-congress-testimony/">Jensen Huang to testify before Congress over alleged ...</a></li>
<li><a href="https://www.youtube.com/watch?v=_6H7bLBjOYg">Why Did Trump Push To Bring Nvidia &#x27;s CEO Back? - YouTube</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI chips`, `#U.S. Congress`, `#AI policy`

---

<a id="item-tech-news-7"></a>
### [印度 Astrobase 融资 7500 万美元研发可重复使用火箭](https://techcrunch.com/2026/11/29/indias-astrobase-raises-75m-to-build-spacex-style-reusable-rockets/) ⭐️ 6.0/10

位于班加罗尔的印度初创公司 Astrobase 融资 7500 万美元，用于研发可重复使用的轨道火箭。该公司计划采用与 SpaceX“猛禽”（Raptor）发动机采用相同燃烧循环的发动机，并瞄准在 2029 年完成首次轨道发射。目前这些仍处于开发规划阶段，现有简讯尚未提供充分的技术验证、试验进展或商业化证据。

rss · TechCrunch · 11月30日 00:00

**「可复用火箭与 FFSC 发动机」** 全流量分级燃烧（FFSC）是一种技术难度较高的液体火箭发动机燃烧循环，SpaceX 的猛禽（Raptor）也采用这一路线；可重复使用火箭的开发重点则是让发动机或运载器级段在回收后再次使用。Astrobase 是约两年前成立、位于印度班加罗尔的初创公司，正研发使用液氧和甲烷、推力达 800 千牛的模块化可复用 FFSC 发动机，计划以七台发动机组成中型可复用运载火箭，并将首次轨道发射目标定在 2029 年；相关支持还与阶段性技术里程碑挂钩。

**「行业影响」** Astrobase 的 7500 万美元 A 轮融资将用于扩建班加罗尔制造设施并推进可重复使用轨道火箭研发，若规划落实，其发动机年产能将达到 40 台，为印度商业航天产业增加一个具备规模化制造潜力的参与者。不过，其首次轨道发射仍以 2029 年初为目标，目前尚无充分证据表明相关发动机和复用系统已通过关键工程验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://min.news/en/tech/86dfbf29b844ff56f2488068fd5b597a.html">India is developing a full-flow staged combustion cycle liquid...</a></li>
<li><a href="https://www.indiandefensenews.in/2026/07/can-astrobase-pull-off-indias-first.html">Can Astrobase Pull Off India &#x27;s First Full‑Flow Staged‑ Combustion ...</a></li>
<li><a href="https://yourstory.com/2026/07/astrobase-reusable-rocket-engine-launch-vehicle">Astrobase is building a reusable rocket engine and... | YourStory</a></li>
<li><a href="https://techcrunch.com/2026/11/29/indias-astrobase-raises-75m-to-build-spacex-style-reusable-rockets/">India’s Astrobase raises $75M to build SpaceX-style reusable ...</a></li>
<li><a href="https://www.business-standard.com/companies/start-ups/astrobase-space-technologies-raises-75-million-in-series-a-funding-126112900436_1.html">Astrobase Space Technologies raises $75 million in Series A ...</a></li>

</ul>
</details>

**标签**: `#space technology`, `#reusable rockets`, `#startup funding`, `#India`

---