---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 55 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [vLLM v0.36.0 扩展模型与推理优化](#item-tech-news-1) ⭐️ 8.0/10
2. [伪装成 Nix 更新服务的 Linux 后门](#item-tech-news-2) ⭐️ 7.0/10
3. [日本数字厅称约 30 万人个人信息可能外泄](#item-tech-news-3) ⭐️ 7.0/10
4. [构建并发布 Datasette 插件的完整流程](#item-tech-news-4) ⭐️ 6.0/10
5. [烟雾报警器报废揭示维修权困境](#item-tech-news-5) ⭐️ 6.0/10
6. [黄仁勋回归与英伟达创始人神话的阴暗面](#item-tech-news-6) ⭐️ 6.0/10
7. [微型追踪器揭示昆虫迁徙](#item-tech-news-7) ⭐️ 6.0/10
8. [Trump Reportedly Will Sign AI Chip Control Bill Despite Reservations—As Congress Plans Much More Action - Forbes Middle East](#item-tech-news-8) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 扩展模型与推理优化](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 发布 v0.36.0，包含来自 427 位贡献者的 1,055 次提交，其中 107 位为新贡献者，重点扩展了模型、多模态以及 NVIDIA、AMD ROCm、Intel XPU 等硬件支持。新增 Qwen4 MoE、Molmo3、Cohere Transcribe 2.0、Sirocco-ASR-v1 等模型支持，并为 Amazon-FMR Ergo 等模型加入专用内核。推理核心引入 Hopper SM90 上基于 FlashAttention 4 的原生 FP8-KV attention、完整注意力层使用 NVFP4 KV cache，以及 CAKE、Intel XPU\_ATTN 等后端，同时增加多种推测解码路径。发布说明报告 GLM-5.3-Flash 专用解码的端到端吞吐提升 11.8%–12.0%、分组 CuTeDSL MoE 提升 4.2%、Humming WNA16 提升 1.1–3.4 倍，以及精确 Triton top-k/top-p 采样器约 3 倍提速，但这些数字对应特定模型、硬件和实现，不能视为所有工作负载的通用收益。发行物提供 CUDA 13.2、ROCm 10.1、XPU 和 CPU 镜像以及 cp311-abi3 wheels，其中默认 CUDA 镜像使用 Python 3.14。

github · khluu · 12月25日 10:21

**「技术背景」** vLLM 是用于大语言模型推理与服务的开源引擎，KV cache 保存注意力键值以避免重复计算，而 attention backend 决定这些运算的具体执行方式。推测解码由草稿模型先生成候选 token，再交由目标模型验证；量化 KV cache 可降低缓存的数据精度和潜在存储开销，但相关路径依赖特定硬件、模型格式与内核。

**「实际影响」** 采用受支持模型和 NVIDIA、AMD 或 Intel 加速器的服务团队可利用新增后端、量化 KV 缓存和推测解码路径优化部署，但升级前仍需针对目标硬件验证性能、功能与兼容性。

**标签**: `#vLLM`, `#LLM inference`, `#model serving`, `#KV cache`, `#GPU acceleration`

---

<a id="item-tech-news-2"></a>
### [伪装成 Nix 更新服务的 Linux 后门](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

一名 NixOS 用户在官方论坛发帖称，其笔记本电脑被发现存在一个伪装成 Nix 更新服务的 Linux 后门。现有材料没有给出恶意程序样本、具体安装来源、持久化方式、受影响范围或攻击者归因，也没有证据表明 Nix 项目、NixOS 官方渠道或软件仓库遭到入侵。评论者指出，若恶意程序是静态链接的 Go 二进制，它同样可能运行在其他 Linux 发行版上，安装脚本、第三方代理或 npm、PyPI 等供应链环节都可能是入口。因而，这一事件目前更适合被视为第三方安装与软件供应链风险案例，而不是已经证实的 NixOS 特有漏洞。

hackernews · aendruk · 12月25日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**「NixOS 更新机制」** NixOS 的正常系统更新由自动升级定时器触发，用户级配置也可由 Home Manager 管理升级；因此，伪装成“更新服务”的可疑后门必须与这些合法组件区分，不能仅凭名称认定 Nix 或 NixOS 官方更新渠道被攻破。该案例尚不能证明恶意程序来自 Nix 仓库，它也可能经由不受信任的安装脚本、软件包或代理工具进入系统。

**「影响范围与处置」** 对出现该单元的设备，不能只通过正常更新 \`fwupd\` 来恢复可信，而应按系统级持久化入侵进行隔离、取证并重建；该恶意程序并非用户配置的一部分，且本不应作为用户级服务存在。评论者指出其静态链接 Go 载荷也可在其他 Linux 发行版上运行，但目前没有证据表明官方 Nix 通道被攻破，因此不应将该事件归因于 NixOS 或 Nix 本身。

**「社区讨论」** 讨论的核心分歧在于问题是否针对 NixOS：多名评论者强调没有证据显示攻击利用了官方 Nix 渠道，静态链接的 Go 恶意程序可以跨 Linux 发行版工作，入口更可能来自用户执行的安装脚本、恶意包或第三方代理。有人批评社区长期接受 \`curl ... \| sh\` 式安装以及供应商缺少发行版专用仓库，也对传统软件仓库、QubesOS 和 GrapheneOS 等方案能否提供更可靠的防护表达担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wiki.nixos.org/wiki/Automatic_system_upgrades">Automatic system upgrades - Official NixOS Wiki</a></li>
<li><a href="https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793">Found a backdoor on my NixOS laptop disguised as a &quot; nix - update ...&quot;</a></li>

</ul>
</details>

**标签**: `#NixOS security`, `#Linux malware`, `#backdoor analysis`, `#software supply chain`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [日本数字厅称约 30 万人个人信息可能外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

日本数字厅 12 月 25 日通报，其运营的 Mynaportal 电子申请系统和法人设立一站式服务遭外部非法访问，约 30 万人的个人信息可能外泄。涉及数据包括姓名、住址，其中约 9000 人的个人编号和约 1.1 万人的账户号码可能受到影响。数字厅于 12 月 19 日检测到异常并在当天停用相关服务，目前尚未确认出现二次损害，正争取于次年 1 月尽早恢复服务。通报强调，泄露人数和范围可能随调查进展调整，攻击细节及最终影响仍待确认。

telegram · zaihuapd · 12月25日 09:10

**「事件背景」** Mynaportal 是日本数字厅运营的电子申请服务，个人编号和银行账户号码等数据可用于身份核验及办理行政、金融相关业务。此次外部非法访问于 12 月 19 日被发现后，相关服务即被停用；截至 12 月 25 日通报时，受影响人数和泄露范围仍在调查，数字可能随后续结果调整。

**「直接影响」** Mynaportal 电子申请和法人设立一站式服务已被停用，社会保险与税务手续申请 API、在留手续申请 API 也处于暂停状态，相关居民与机构通过这些渠道的在线申报因此中断，业务办理可能延迟。约 30 万人的信息外泄范围及是否已造成二次损害仍在调查，具体数字可能调整。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.digital.go.jp/press/20261225_01">マイナポータルを利用した电子申请システム及び法人设立等ワンストッ...</a></li>
<li><a href="https://abe-legal.jp/ja/news/digital-agency-corporate-setup-one-stop-unauthorized-access-suspension-2026-12">マイナポータルの电子申请・法人设立ワンストップサービスが不正アク...</a></li>

</ul>
</details>

**标签**: `#数据泄露`, `#网络安全`, `#数字政府`, `#日本`, `#Mynaportal`

---

<a id="item-tech-news-4"></a>
### [构建并发布 Datasette 插件的完整流程](https://simonwillison.net/2026/Dec/25/building-datasette-plugins/) ⭐️ 6.0/10

Simon Willison 分享了他构建并发布 Datasette 插件的完整流程，涵盖 \`datasette-plugin\` cookiecutter 模板、GitHub Actions 以及 Claude Code 的辅助使用。视频以 \`datasette-sparklines\` 为示例，该插件可将包含数字的 JSON 数组转换为小型内嵌图表。这个示例插件已经发布到 PyPI，并可在 Datasette Lite 中试用。对 Datasette 开发者而言，这套流程将项目脚手架、自动化和发布步骤串联起来，展示了如何结合模板与 AI 工具简化插件开发和交付。

rss · Simon Willison · 12月25日 11:31

**「背景」** Datasette 是一个用于探索和发布数据的开源多用途工具，其插件机制可增加专门功能；datasette-sparklines 就是一个把 JSON 数字数组转换为嵌入式小型图表的示例。Datasette Lite 是基于 WebAssembly 的浏览器版本，无需运行 Python Web 应用服务器；Willison 此前也已展示过从 datasette-plugin Cookiecutter 模板出发，借助 Claude Code 和 uv 开发插件的流程。

**「对插件开发者的影响」** Datasette 插件开发者可复用这套基于 cookiecutter、GitHub Actions 和 Claude Code 的完整流程来搭建并发布插件，减少从本地原型到 PyPI 上架之间的重复配置工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi-tool for exploring...</a></li>
<li><a href="https://simonwillison.net/2025/Oct/8/claude-datasette-plugins/">Claude can write complete Datasette plugins now</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#Python packaging`, `#GitHub Actions`, `#Claude Code`, `#software release workflows`

---

<a id="item-tech-news-5"></a>
### [烟雾报警器报废揭示维修权困境](https://arstechnica.com/gadgets/2026/12/my-smoke-alarm-expired-like-a-carton-of-milk-your-holiday-gadgets-dont-have-to/) ⭐️ 6.0/10

一名作者的 Google Nest Protect 烟雾报警器在 September 通过扬声器提示即将到期；由于其二氧化碳传感器会老化，Google 为满足认证标准，要求在设备制造满 10 年后更换整机，并建议支付 120 美元。拆解显示，处理器、无线通信模块、扬声器、烟雾腔、电池托盘和外壳均仍可正常工作，只有直接焊在主板上的小型电化学一氧化碳传感器已到寿命终点。尽管网上能找到低于 10 美元的替换传感器，作者仍拒绝自行焊接，因为对承担救火安全功能的设备进行改装过于危险。这一案例具体体现了电子产品寿命、可维修性与更换成本之间的矛盾；PIRG 估算，若能在零件磨损时维修而非替换设备，美国家庭每年用于电子产品和家电的支出可减少 21.6%，约节省 382 美元。作者修复微波炉的微动开关和保险丝仅花费 11.89 美元，但无法重新封闭电动牙刷的电池仓，说明不同产品的可维修性差异很大。

rss · Ars Technica · 12月25日 11:00

**「背景：Nest Protect 的十年强制更换期限」** 烟雾和一氧化碳报警器中的传感器并非无限寿命：一氧化碳传感器属于电化学元件，工作到一定年限后会失效，因此当 Nest Protect（第二代）传感器过期或故障时，设备会发出提示音。按照 Google 的说明，为满足 UL 认证等安全标准，Nest Protect 必须在制造日期满 10 年时整体更换，而不能仅更换传感器。Nest Protect 已于 2025 年 3 月停止生产，这使得仍在使用中的旧设备在到达更换期限时缺少同型号替换选项。

**「整机更换限制维修权」** Google Nest Protect 用户在设备制造满 10 年后，即使其余电子元件仍正常，也可能因电化学一氧化碳传感器到期而被要求整机更换（美国建议价为 120 美元），而自行焊接替换传感器存在安全与认证风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.google.com/googlehome/answer/15731767?hl=en">Replace your Nest Protect after expiration - Google Help</a></li>
<li><a href="https://support.google.com/googlehome/answer/9249296?hl=en&amp;co=GENIE.Platform=Android">Learn when to replace your Nest Protect</a></li>
<li><a href="https://sirenandsafe.com/smoke-detectors/nest-protect-discontinued-what-to-buy">Nest Protect Discontinued: What to Buy Instead | Siren &amp; Safe</a></li>

</ul>
</details>

**标签**: `#right-to-repair`, `#consumer electronics`, `#hardware teardown`, `#sensor longevity`, `#Google Nest Protect`

---

<a id="item-tech-news-6"></a>
### [黄仁勋回归与英伟达创始人神话的阴暗面](https://www.theverge.com/ai-artificial-intelligence/1057707/jensen-huang-founder-myth) ⭐️ 6.0/10

《The Verge》评论作者伊丽莎白·洛帕托质疑英伟达让黄仁勋重新掌舵的决定，认为公司再次将战略押注于一位强势创始人，可能加剧个人权力集中和判断失误风险。她指出，黄仁勋本人希望回归，其公开表态也透露出对先前辞职的悔意，但董事会最终仍作出了让他复职的决定。不过，现有内容主要是批判性观点，未提供具体技术案例、经营数据或可验证证据来量化相关风险，因此文章更接近对英伟达创始人文化及 AI 行业治理结构的评论，而非基于新数据的技术分析。

rss · The Verge · 12月25日 12:00

**「背景」** “创始人神话”是指把创始人的个人能力视为公司持续领先的关键，并倾向于让创始人重新掌握战略与治理。英伟达董事会于 2026 年 11 月 23 日一致投票让黄仁勋重新出任 CEO、总裁兼董事；由于他此前已经卸任，这一决定逆转了公司的领导权交接，也将“创始人是否不可替代”的讨论带回这家规模化的 AI 芯片公司。文章质疑的正是让公司命运重新集中于单一创始人时可能产生的权力集中与继任安排风险。

**「对 Nvidia 生态的影响」** 在 Nvidia 已成为 AI GPU 核心供应商的情况下，黄仁勋重新主导公司可能进一步放大创始人集中治理的风险，使客户、员工及合作伙伴更直接地受单一领导者的战略变化和强势管理风格影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1057707/jensen-huang-founder-myth">Jensen Huang and the dark side of the founder myth - The Verge</a></li>
<li><a href="https://www.theverge.com/tech/1039937/nvidia-ceo-jensen-huang-reinstated">Jensen Huang is back as Nvidia’s CEO - The Verge</a></li>
<li><a href="https://www.theguardian.com/technology/2026/nov/12/rise-and-fall-of-nvidia-ceo-jensen-huang-profile">From washing dishes at Denny’s to rockstar of AI : the... | The Guardian</a></li>
<li><a href="https://www.nytimes.com/2026/11/20/technology/jensen-huang-nvidia-culture.html">How Jensen Huang Made Humiliation Routine at Nvidia - The New...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#Jensen Huang`, `#AI industry`, `#corporate leadership`, `#founder culture`

---

<a id="item-tech-news-7"></a>
### [微型追踪器揭示昆虫迁徙](https://www.technologyreview.com/2026/12/25/1151688/tiny-trackers-unlocking-lives-insects/) ⭐️ 6.0/10

佛罗里达大学昆虫学家 Jaret Daniels 正利用一种“互联网昆虫”网络追踪帝王蝶和熊蜂：测试中的 BluMorpho 发射器重量不足一粒米，配备小型太阳能板和两英寸天线，可让研究人员近乎实时查看迁徙路线。美国鱼类及野生动物管理局（USFWS）在伊利诺伊州一片近期修复的草原附近用同类标签追踪熊蜂，观察到一只熊蜂四天内穿越密西西比河 30 次，提示其可能在一侧觅食、另一侧筑巢；另一只熊蜂一天移动 14 英里，相当于人类旅行超过 1000 英里。这些数据可能帮助科学家在栖息地破坏和气候变化加剧传粉昆虫衰退的背景下，识别迁徙、觅食和筑巢规律，从而支持保护决策。不过，BluMorpho 类似 Apple AirTag，定位依赖附近启用蓝牙的智能手机，因此难以覆盖人烟稀少地区；每个标签售价 200 美元，佛罗里达大学仅有 20 个、USFWS 仅部署 18 个，与美国数万亿只昆虫相比仍十分稀少，但现有样本已从几乎没有位置数据提升到可收集数千个位置点。

rss · MIT Technology Review · 12月25日 10:00

**「昆虫追踪技术背景」** 过去几十年，研究者主要依靠无线电项圈和 GPS 标签追踪哺乳动物与候鸟，但这类设备通常过大、过重，难以用于昆虫个体。类似 Apple AirTag 的微型蓝牙标签可由附近启用蓝牙的智能手机探测并上传位置，从而构建可扩展的“昆虫互联网”，但其监测效果也依赖手机与网络在野外的覆盖。

**「对保护工作的实际影响」** 对传粉昆虫研究者而言，BluMorpho 等微型标签首次提供了大批量迁飞、觅食和筑巢位置数据，可用于改进栖息地保护与传粉昆虫管理决策；但设备依赖附近的蓝牙设备且单价约 200 美元，目前仍难以覆盖偏远地区和大规模种群。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.technologyreview.com/2026/12/25/1151688/tiny-trackers-unlocking-lives-insects/">Tiny trackers are unlocking the lives of insects | MIT ...</a></li>
<li><a href="https://www.technologyreview.com/2026/12/25/1151688/tiny-trackers-unlocking-lives-insects/">Tiny trackers are unlocking the lives of insects | MIT ...</a></li>
<li><a href="https://karlobag.eu/en/technology/tiny-trackers-reveal-monarch-butterfly-migration-routes-and-show-how-far-bumbleb-10bcy/">Tiny trackers reveal butterfly and bumblebee migrations</a></li>
<li><a href="https://www.archyde.com/tiny-rice-grain-trackers-reveal-monarch-butterfly-migration-bumblebee/">Tiny Rice‑Grain Trackers Reveal Monarch Butterfly Migration ...</a></li>

</ul>
</details>

**标签**: `#insect tracking`, `#Internet of Things`, `#conservation technology`, `#miniature hardware`

---

<a id="item-tech-news-8"></a>
### [Trump Reportedly Will Sign AI Chip Control Bill Despite Reservations—As Congress Plans Much More Action - Forbes Middle East](https://news.google.com/rss/articles/CBMikAJBVV95cUxOVUdfN1VxeVMxRWtqckRrU0VzZUpMMk5YVWhlRmo3dWhJbEpvRkwtcTNkaHZwMEVmVU1vSUtFLXBwRDFvZWpFVThVNGlSOVZlVlp0Z0hTQnluaEF2N2FTZ2Q2MDZqc3U1aE9hSE1sbTZ6THVsdDZjNlNBajdHd1l1OWw2NktPdEdYVWNmc3dnVEt1NkZYTlZvWHp4VmVVWDV5d1JQaWZ5b21ReU00bmw2TFg4VzJMOTF5STdfVHg5Ql9mcHlab0wweFl1cExtWGZOSUVvSHR5LUJVbEI0MW9xRXJ1Wk12aWdZNUpDRWJFTW1mVXJlMnJaSU85aHNkZmdPQUZyOEdveWhyMmUtZ2VOWA?oc=5) ⭐️ 6.0/10

Trump is reportedly set to sign an AI-chip control bill amid plans for further congressional action on semiconductor policy.

google\_news · Forbes Middle East · 12月25日 11:11

**标签**: `#AI chips`, `#export controls`, `#semiconductor policy`, `#US Congress`

---