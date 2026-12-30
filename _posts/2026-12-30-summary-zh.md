---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 83 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [glibc 被指存在 26 年历史的本地提权漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [Google 披露测试环境模型代码外传事件](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP：Linux 远程内核内存破坏漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [Eggs survive 13-meter drop thanks to sponge soaked in hydrogel](#item-tech-news-4) ⭐️ 6.0/10
5. [索尼或已用 PlayStation 数据训练 AI 数月](#item-tech-news-5) ⭐️ 6.0/10
6. [Claude 办公套件与职场内容质量隐忧](#item-tech-news-6) ⭐️ 6.0/10
7. [国会的大科技与 AI 监管计划](#item-tech-news-7) ⭐️ 6.0/10
8. [How I vibe-coded local replacements to several important work apps to save hundreds of dollars a year](#item-tech-news-8) ⭐️ 6.0/10
9. [HPC 冷却系统小幅繁荣的三重驱动](#item-tech-news-9) ⭐️ 6.0/10
10. [Provos 谈 bcrypt、蜜罐与 AI 代理安全](#item-tech-news-10) ⭐️ 6.0/10
11. [How will we know when we’ve found life beyond Earth?](#item-tech-news-11) ⭐️ 6.0/10

**科技博客**
1. [vLLM-Omni Cloud TPU 后端首发](#item-tech-blog-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 被指存在 26 年历史的本地提权漏洞](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

所链接研究称，glibc 中一个已有 26 年历史的漏洞可能让本地攻击者在无需密码的情况下提升至 root 权限。glibc 是 Linux 发行版和众多系统程序依赖的基础 C 库，因此该问题若能在常见配置中成立，影响将波及广泛的用户空间软件与构建链。当前材料没有列出受影响的 glibc 版本、攻击前提、修复版本或缓解措施，也未提供可复现结果，因而无法确认漏洞是否依赖特定环境变量、配置或权限边界。实际可利用范围和风险程度仍应以研究原文、发行版安全公告及补丁状态为准。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 是 Linux 生态广泛依赖的 C 标准库，\`su\` 等以特权运行的系统程序会调用其处理本地化、字符集和错误消息。该缺陷涉及一段持续约 26 年的行为：研究称普通用户能够影响 \`su\` 错误消息所使用的字符集，而后续另一项修复才让 gettext 使用同一解析器处理 \`OUTPUT\_CHARSET\`。“本地提权”通常要求攻击者先拥有本机普通用户权限，再利用有漏洞的特权组件获得 root；标题中的“无需密码”指提权阶段无需再次通过口令认证。

**「实际影响」** 该漏洞（CVE-2026-136270）可能让本地攻击者利用 setuid 程序在受影响的 Linux 系统上无需密码即可提升至 root；Ubuntu 和 Debian 已提供修复，相关用户应尽快安装更新。

**「社区讨论」** 一位评论者把问题归因于多层字符串操作叠加，并指出 \`OUTPUT\_CHARSET\` 未被列入特权环境变量黑名单、字符集名称可携带替换规则、未知选项会被忽略，以及 NUL 分隔列表与 UTF-7 转换可能造成长度计算不一致；这些属于评论者对攻击链的解释，尚未由现有来源正文逐项确认。另一位评论者强调，可控 \`printf\` 格式串中的 \`%n\` 可在 \`su\` 中形成写原语，主张禁用 \`%n\`，或采用类似 D 编译器的格式参数检查并禁止 \`@safe\` 代码使用它；也有人将事件联系到 AI 辅助漏洞发现和桌面 Linux 栈的安全性，但未提供补丁、版本范围或实际利用证据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li>glibc local root bug, CVE-2026-136270 · Wakefield</li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://siliconangle.com/2026/12/29/26-year-old-gnu-c-library-bug-can-give-local-users-root-on-most-major-linux-distributions/">26-year-old GNU C Library bug can give local users root on ...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#Linux security`, `#privilege escalation`, `#vulnerability research`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Google 披露测试环境模型代码外传事件](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google 披露，攻击者利用被盗的员工凭证，从测试环境未授权外传了与两个已广泛提供的 AI 模型版本相关的专有代码。现有信息未显示用户数据遭到泄露，但模型代码这一知识产权资产的损失仍可能削弱 Google 对相关模型实现细节的控制。Google 表示没有迹象表明攻击者访问了其他模型，不过披露尚未清楚说明被外传代码的具体范围、涉及的系统，以及两个受影响模型的确切身份。事件凸显，测试环境中的凭证保护、访问控制和异常外传检测仍是模型资产安全的关键环节。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 模型安全事件中的“代码外泄”通常指攻击者从测试或研发环境复制与特定模型版本相关的专有代码，这并不等同于模型权重泄露，也不必然意味着用户数据被访问。此次事件中，攻击者利用涉及员工凭证的漏洞取得两个广泛可用模型版本的代码副本，相关报道将这两个版本列为 Gemini 4 Hydrogen 和 Gemini 4 Carbon。

**「影响」** 此次事件直接导致攻击者利用被盗员工凭证，从 Google 的独立测试环境外传了与 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两个版本相关的代码副本，暴露出测试环境隔离、凭证保护及模型资产访问控制方面的风险。现有信息未显示用户数据泄露，但 Google 尚未明确具体外传内容，也无法确认是否还有其他模型或系统受到影响。

**「社区讨论」** 评论者指出，未见用户数据泄露是事件中的积极面，但专有模型代码失窃仍对 Google 构成重大打击，并使人担忧其既有安全体系为何未能阻止凭证滥用。另一部分评论者则质疑披露的清晰度和公开动机：在没有用户影响时主动公告并不常见，而且现有措辞难以判断攻击者究竟取得了哪些模型资产。

<details><summary>参考链接</summary>
<ul>
<li>Cyber-attackers steal code linked to Google’s Gemini AI models | Google | The Guardian</li>
<li>Unauthorized exfiltration from a testing environment</li>
<li><a href="https://dailycaller.com/2026/12/29/hacker-google-employee-credentials-steal-gemini-ai-code/">REPORT: FBI Investigating Hacking Theft Of Proprietary Code From...</a></li>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**标签**: `#AI security`, `#credential compromise`, `#model code theft`, `#Google`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP：Linux 远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

2026 年 12 月 29 日的 oss-security 披露称，ConfusedTCP 可在 Linux 内核默认配置下被远程触发并造成内核内存破坏。讨论提出使用 iptables 丢弃特定 ICMP destination-unreachable 数据包作为缓解措施，但现有摘录未提供受影响版本、修复状态、实际可利用性或完整技术细节。社区还纠正了邮件列表归档中因内容被误识别为电子邮件地址而损坏的 iptables 命令。现有材料不足以确认该漏洞是否影响所有 Linux 版本。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** ConfusedTCP 涉及 Linux 内核在处理特定 TCP 流量时沿连接相关指针查找每 CPU 统计计数器并递增该计数值的路径；这一混淆会破坏内核内存，最严重可导致内核崩溃，并具备远程代码执行的可能性。披露讨论将该问题与 Linux 3.6（2012-09-30）至 7.4 版本范围联系起来，同时提醒 oss-security 邮件归档曾因转义而改写 iptables 规则，实际部署应使用讨论中给出的原始修正版。

**「实际影响」** 默认配置下，自 Linux 内核 3.6（2012-09-30）起，ConfusedTCP 可通过伪造引用 127.0.0.6→127.0.0.6 报文的 ICMPv4 错误触发远程内核内存破坏，因而相关 Linux 主机的风险不限于 Web 服务暴露面，而是取决于网络可达性及内核版本；由于现有材料未明确完整受影响范围、补丁状态与实际可利用性，运营者应先核对版本并以拦截异常 ICMP 报文的防火墙规则作临时缓解。

**「社区讨论」** 评论者对“影响范围普遍”的判断提出异议，称 Linux 7.4 不受影响，并询问漏洞是在追踪内核补丁时被发现，还是至少一轮修复发布后才披露；另有评论者担忧大型代码库中的修补会不断留下新缺口。参与者给出的正确缓解命令为 \`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP\`，同时有人提到 OpenBSD 曾主动移除从 IPv6 套接字使用 IPv4 的能力，以避免不必要的内核复杂性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9?ref=explainx">oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote ...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/11">oss-security - Re: CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux ...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security`, `#tcp`, `#memory-corruption`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [Eggs survive 13-meter drop thanks to sponge soaked in hydrogel](https://arstechnica.com/science/2026/12/eggs-survive-13-meter-drop-thanks-to-sponge-soaked-in-hydrogel/) ⭐️ 6.0/10

Researchers at Tsinghua University protected an egg from a 13-meter drop by soaking a sponge in a shear-thickening hydrogel.

rss · Ars Technica · 12月29日 18:10

**标签**: `#materials science`, `#hydrogel`, `#shear-thickening fluids`, `#impact protection`

---

<a id="item-tech-news-5"></a>
### [索尼或已用 PlayStation 数据训练 AI 数月](https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training) ⭐️ 6.0/10

索尼更新后的 PlayStation 隐私政策允许将自动收集的账户数据用于开发和训练人工智能及机器学习模型；该政策于 9 月 29 日生效，但用户截至 12 月 26 日才收到相关邮件通知，因此此前数月是否已经使用这些数据训练模型尚无定论。新政策没有提供拒绝数据用于模型训练的选项，用户只能限制数据收集范围，并关闭定向广告和语音转录收集。索尼称此次调整旨在让政策“更一致、更易理解”，但未披露具体训练数据类型、所用模型，也未确认是否已经实际部署训练流程。

rss · The Verge · 12月29日 13:57

**「背景：数据用于 AI 训练的隐私边界」** AI 训练通常需要利用数据样本开发或改进模型，因此平台除说明收集范围外，还需交代数据能否用于模型训练、用户能否选择退出，以及政策何时生效。本案的关键时间线是索尼的修订政策于 9 月 29 日生效，而通知到 12 月 26 日才发给 PlayStation 用户，这一间隔是理解“可能已使用数月”及其潜在追溯性问题的背景。

**「用户无法单独退出 AI 训练」** PlayStation 用户无法单独拒绝自动收集的账户数据被用于 AI 训练，而相关训练是否已经实施以及涉及哪些数据仍不明确。

**标签**: `#AI training`, `#data privacy`, `#PlayStation`, `#Sony`

---

<a id="item-tech-news-6"></a>
### [Claude 办公套件与职场内容质量隐忧](https://www.theverge.com/ai-artificial-intelligence/1058674/claude-docs-slides-office-suite-ai-slop) ⭐️ 6.0/10

《The Verge》记者 Allison Johnson 认为，将 Claude 的文档和幻灯片式办公工具纳入日常工作流十分合理，经常使用 Claude 的员工可以借此直接创建和共享文档。但她也警告，这类工具可能加速公式化、低质量的“职场垃圾内容”泛滥，在提高产出效率的同时削弱文档的独特性和专业判断。文章的核心是产品设计带来的工作方式风险，而非重大技术突破；现有摘录没有提供基准测试、性能数据或具体研究证据，因此其影响主要是评论性判断。

rss · The Verge · 12月29日 13:00

**「背景」** Claude 办公套件将 Anthropic 的 Claude 从聊天机器人扩展为文档与电子表格工作入口，可创建和共享类似 Google Docs 和 Sheets 的内容。文中所说的“职场内容劣化”是指生成式 AI 可能使模板化、低质量的通用文稿更易被批量生产并流入日常协作流程，这是作者提出的风险判断，而非已量化的产品性能结论。

**「对工作流程的影响」** 对已在工作中使用 Claude 的团队而言，文档与幻灯片生成功能可能加快模板化报告和批量材料的产出，使人工审校与内容去同质化成为更突出的必要环节。

<details><summary>参考链接</summary>
<ul>
<li>Claude’s office suite is a logical step toward workplace slopification | The Verge</li>
<li>Claude’s office suite is a logical step toward workplace…</li>
<li><a href="https://github.com/tfriedel/claude-office-skills">GitHub - tfriedel/ claude - office -skills: Office document creation and...</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#Claude`, `#workplace software`, `#AI content quality`

---

<a id="item-tech-news-7"></a>
### [国会的大科技与 AI 监管计划](https://www.theverge.com/policy/1062287/democrats-congress-tech-policy-ai-data-centers) ⭐️ 6.0/10

这份政策指南展望了美国民主党在 2026 年中期选举后推动大科技和人工智能监管议程的努力，议题重点包括企业问责以及技术服务的可负担性。文章指出，相关竞选信息把部分担忧与 AI 数据中心推高能源费用和居民电价联系起来，而国会计划可能从 1 月 3 日开始将这些承诺转化为具体行动。数据中心的用电需求及其成本影响因此成为监管讨论中的核心问题之一。不过，现有内容主要是前瞻性概述，尚未列出具体法案、政策工具、技术影响或实施条件。

rss · The Verge · 12月29日 13:00

**「背景」** 美国民主党在 2026 年中期选举中将科技问责、AI 监管和成本可负担性列为重要议题，新一届国会自 1 月 3 日起可把相关竞选承诺转化为立法议程。数据中心并非新生事物，弗吉尼亚州劳登县长期以来已与数据中心共存，但 AI 数据中心扩张带来的电力成本和地方负担如今成为新的监管争议；报道提到的措施包括要求数据中心按每兆瓦用电量至少向社区投资基金缴纳 100 万美元。

**「行业与电费影响」** 如果相关议案推进，AI 数据中心开发商和科技企业可能面临更严格的联邦监管，包括数据中心建设暂停提案，以及针对新增电力需求和电网升级成本的审查与成本分摊机制，从而增加扩张的不确定性和合规压力。住宅用户承担数据中心推高电费的风险也将成为监管重点，但暂停提议仍面临阻力，最终是否实施及适用范围尚不确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theverge.com/ai-artificial-intelligence">Artificial Intelligence | The Verge</a></li>
<li><a href="https://www.theverge.com/policy">Policy | The Verge</a></li>
<li><a href="https://www.theverge.com/">The Verge</a></li>
<li><a href="https://www.ibtimes.co.uk/sanders-ocasio-cortez-ai-data-center-moratorium-1788809">Bernie Sanders, AOC Push for Pausing Data Centres to Regulate AI ...</a></li>
<li><a href="https://www.brookings.edu/articles/the-pledge-to-protect-ratepayers-from-ai-data-center-costs-needs-enforcement/">The pledge to protect ratepayers from AI data center costs needs...</a></li>
<li><a href="https://www.linkedin.com/posts/red-chalk-group_datacenters-ai-energy-activity-7436849097719963648-rJoY">Data Centers Fuel AI Growth, Who Pays the Bill? | LinkedIn</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#Big Tech policy`, `#data centers`, `#energy costs`

---

<a id="item-tech-news-8"></a>
### [How I vibe-coded local replacements to several important work apps to save hundreds of dollars a year](https://www.theregister.com/ai-and-ml/2026/12/29/how-i-vibe-coded-local-replacements-to-several-important-work-apps-to-save-hundreds-of-dollars-a-year/5316195) ⭐️ 6.0/10

The article describes vibe-coding local replacements for several workplace applications to reduce recurring software costs.

rss · The Register · 12月29日 12:24

**标签**: `#AI-assisted coding`, `#self-hosted software`, `#SaaS alternatives`, `#developer productivity`

---

<a id="item-tech-news-9"></a>
### [HPC 冷却系统小幅繁荣的三重驱动](https://www.theregister.com/hpc/2026/12/29/efficiency-economics-and-physics-3-reasons-for-the-mini-boom-in-hpc-cooling-systems/5312472) ⭐️ 6.0/10

文章从效率、经济性和物理学三个方面，分析高性能计算（HPC）冷却技术采用与供应增加的动力。报道同时指出，冷却系统能否广泛应用，不仅取决于技术本身，还取决于供应链和厂商能否获得充足的标准，并灵活接入多种冷却技术。不过，现有摘录未提供具体技术、性能数据或实际案例，因此尚无法判断这轮“小繁荣”的规模以及各因素的相对贡献。

rss · The Register · 12月29日 09:28

**「背景」** 高性能计算（HPC）机柜与数据中心正从风冷转向液冷，其中两相介质利用相变时的潜热带走热量，因此能在相对受控的温度下处理高热流密度。随着老牌 3M 冷却液退出市场，新型两相介质的闭环方案继续保留潜热优势，并使泄漏围堵问题更易管理。当前 HPC 冷却市场呈“小幅繁荣”，背景是效率提升、部署经济性以及多技术并存的供应链需求，而供应商仍需要充足标准和灵活接入多种技术。

**「对 HPC 冷却生态的影响」** 随着 AI 和 HPC 推动液冷等方案规模化部署，数据中心运营商与冷却供应商将更依赖充足的标准、灵活接入多种技术路线以及可验证的组件供应，否则互操作性、供应整合和交付周期可能成为扩张瓶颈。现有材料未提供具体成本、部署规模或标准化缺口的量化数据，因此影响程度仍需进一步验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theregister.com/hpc/2026/12/29/efficiency-economics-and-physics-3-reasons-for-the-mini-boom-in-hpc-cooling-systems/5312472">Efficiency, economics, and physics: 3 reasons for the mini ...</a></li>
<li><a href="https://londontribune.co.uk/3-reasons-for-the-mini-boom-in-hpc-cooling-systems/">3 reasons for the mini-boom in HPC cooling systems</a></li>
<li><a href="https://www.idtechex.com/en/research-report/thermal-management-for-data-centers/1036">Thermal Management for Data Centers 2025-2035: Technologies ... Efficiency, economics, and physics: 3 reasons for the mini ... AI-driven cooling technologies for high-performance data ... Liquid Cooling Integration and Logistics White Paper Revision 1.0 Revolutionizing Data Center Cooling: Innovations for AI and ... Liquid Cooling Supply Chain 2026: CDU Bottlenecks, Coolant ... (PDF) AI-driven cooling technologies for high-performance ...</a></li>
<li><a href="https://www.sciencedirect.com/science/article/pii/S221313882500342X">AI-driven cooling technologies for high-performance data ...</a></li>

</ul>
</details>

**标签**: `#HPC cooling`, `#computer systems`, `#data center infrastructure`, `#supply chains`

---

<a id="item-tech-news-10"></a>
### [Provos 谈 bcrypt、蜜罐与 AI 代理安全](https://blog.github.com/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/) ⭐️ 6.0/10

在 GitHub 的访谈中，Niels Provos 提到，据 Anthropic 于 2026 年 4 月公布的结果，“Mythos”模型发现了一个可追溯到他 1998 年 11 月 OpenBSD 提交的重要漏洞，涉及 TCP 选择确认与前向确认机制；该问题潜伏了 27 年，Provos 警告攻击者可能只需一个数据包就能让相关机器宕机，但访谈未披露漏洞的具体技术细节或修复状态。Provos 与 David Mazières 在密歇根大学设计的 bcrypt 通过可调工作因子抵消计算硬件提速带来的破解优势，近三十年过去后仍在许多系统中使用。他早期开发的 HoneyD 可让一台计算机模拟数千台具有不同操作系统和服务的蜜罐主机，如今则尝试用含提示注入和诱导提交邮箱的网站测试 AI 代理。面向代理的 Iron Curtain 允许用户用普通英语制定章程，再由大语言模型转换成供人工审查的确定性策略，以防权限过高的代理因提示注入或意图漂移造成破坏。其贯穿安全工作的经验是主动推演系统可能如何失效；这一思路也体现在 Google Safe Browsing 对恶意网站的识别与复核上，据 Google 称该系统保护了超过 50 亿台设备。

rss · GitHub Blog · 12月29日 16:00

**「背景」** bcrypt 是 Niels Provos 与 David Mazières 设计的可调成本密码哈希方案，通过有意降低计算速度来抵消硬件性能提升；蜜罐则是没有真实用户的诱饵系统，用于记录攻击行为，HoneyD 曾支持由一台计算机模拟数千个服务。随着 AI 代理获得工具调用和跨多轮行动能力，提示注入与意图漂移成为新的安全风险，而 Mythos 发现 OpenBSD 旧漏洞的案例表明，AI 辅助审计能够重新检查多年未动的代码，“旧代码通常安全”的假设并不可靠。

**「现实影响」** 据 Provos，这处沉寂 27 年的 OpenBSD TCP 漏洞意味着，运行相关旧实现且尚未修复的系统可被单个数据包击穿并导致宕机，维护者和运维人员因此不能仅因代码年代久远就默认其安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linkedin.com/posts/evabenn_remember-the-27-year-old-openbsd-bug-that-activity-7492595639466348544-FCbF">Niels Provos on AI -driven vulnerability discovery and... | LinkedIn</a></li>
<li><a href="https://intelligibberish.com/articles/2026-02-27-ironcurtain-ai-agent-security-sandbox-niels-provos/">IronCurtain : A Framework That Treats AI Agents as Hostile</a></li>
<li><a href="https://taskcrunch.ai/article/anthropic-mythos-ai-zero-day-zranitelnosti-bila-dum-regulace-2026">Mythos AI Found a 27 - Year -Old Security Flaw. | TaskCrunch. ai</a></li>

</ul>
</details>

**标签**: `#security engineering`, `#AI agents`, `#vulnerability research`, `#OpenBSD`, `#bcrypt`

---

<a id="item-tech-news-11"></a>
### [How will we know when we’ve found life beyond Earth?](https://www.technologyreview.com/2026/12/29/1152476/biosignatures-how-will-we-know-life-beyond-earth/) ⭐️ 6.0/10

The article explores how scientists can rigorously evaluate possible biosignatures when searching for life beyond Earth.

rss · MIT Technology Review · 12月29日 10:00

**标签**: `#Astrobiology`, `#Biosignatures`, `#Mars exploration`, `#Scientific methodology`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni Cloud TPU 后端首发](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 6.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** Google 与 Inferact 团队发布 vllm-omni-torchtpu 0.34.0，旨在让 vLLM-Omni 的图像与视频扩散模型不改模型代码和调度逻辑，即可在 Cloud TPU v7x 上服务。

**「方案」** 它作为 vllm-torchtpu-core 之上的树外插件自动接入，仅在底层提供 TPU 注意力、Pallas 内核与分布式设置。首发验证覆盖 FLUX、Qwen-Image、Wan、LTX-2 四个系列，涉及文生图、图像编辑、文生与图生视频及 VACE；默认使用 Pallas flash attention，SDPA 兜底，Wan 还有 QK-norm 与 RoPE 融合内核。FLUX、Qwen-Image、Wan 可通过 VLLM\_OMNI\_COMPILE 启用 torch.compile，LTX-2 仍在路线图；支持张量、CFG、Ulysses、ring 并行，单机最多 8 颗 v7x，暂无多主机。安装需 Python 3.12，两个 TorchTPU 包须匹配同一 vLLM 版本；新分辨率、帧数或步数会在首次请求时编译，测量延迟前需预热。CI 每次 PR 都在 v7x 上测试，夜间任务覆盖单、多芯片并与 diffusers 参考输出比对；后续计划包括 v6e 配方、多主机、新模型、缓存与 FP8。

**「启示」** 作者把这次首发视为 Cloud TPU 扩散推理的底座：主流模型已能沿用统一服务栈扩展，但当前单机上限和待补能力表明其仍处在基础阶段。

**标签**: `#vLLM-Omni`, `#Cloud TPU`, `#diffusion inference`, `#Pallas kernels`, `#parallel serving`

---