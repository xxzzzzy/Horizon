---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 103 条内容中筛选出 17 条重要资讯。

---

**科技新闻**
1. [SGLang v1.0.1 发布：扩展多模态模型支持并优化推理性能](#item-tech-news-1) ⭐️ 8.0/10
2. [SpaceX 星舰 Flight 16 成功捕获](#item-tech-news-2) ⭐️ 8.0/10
3. [Dirty Wrap 曝 Linux 内核本地提权漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [Congress just made it a lot harder for Trump to keep his trade truce with China](#item-tech-news-4) ⭐️ 8.0/10
5. [Bringing real-time security oversight to AI agents](#item-tech-news-5) ⭐️ 8.0/10
6. [Samba 修复可匿名窃取密码哈希的严重漏洞](#item-tech-news-6) ⭐️ 8.0/10
7. [英国税务部门延迟补丁后丢失 850 万条客户记录](#item-tech-news-7) ⭐️ 7.0/10
8. [苹果赶在圣诞节前修复又一个 iPhone 零日漏洞](#item-tech-news-8) ⭐️ 7.0/10
9. [Ivanti 因凭证被盗暂停 ITSM 云服务](#item-tech-news-9) ⭐️ 7.0/10
10. [Qubot 通过请求间学习提升数据分析能力](#item-tech-news-10) ⭐️ 7.0/10
11. [AI 重塑科学发现的五个根本问题](#item-tech-news-11) ⭐️ 7.0/10
12. [ChatGPT 金融服务升级，引入 GPT‑6.3 Astra](#item-tech-news-12) ⭐️ 7.0/10
13. [Using OpenTelemetry Traces in Datasette to fix slow SQL \(Datasette Advent Day 22\)](#item-tech-news-13) ⭐️ 6.0/10
14. [datasette-export-database 0.3a3 修复代码执行漏洞](#item-tech-news-14) ⭐️ 6.0/10
15. [NASA 拟借紧急太空行走修复 ISS 热控故障](#item-tech-news-15) ⭐️ 6.0/10
16. [OpenAI 推理研究安全案例新规](#item-tech-news-16) ⭐️ 6.0/10
17. [Epic Games 据报禁止用其产品训练生成式 AI](#item-tech-news-17) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SGLang v1.0.1 发布：扩展多模态模型支持并优化推理性能](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

SGLang v1.0.1 汇集 485 位贡献者的 2256 个 PR，新增 Qwen4-35B-A3B、Mistral-Large-4、Nemotron 3.5 系列以及 Vidu S3、MAGI-2 等 LLM/VLM、扩散和 VLA 模型支持。新版本加入无需重新训练即可重复运行模型中间层的 --training-free-loop，并带来多轮智能体吞吐、KV 缓存、AMD 推理及 NVFP4 部署等优化。该版本要求使用面向 CUDA 13.4 的 PyTorch 2.15，并调整了各平台 Docker 镜像仓库布局。

github · Fridge003 · 12月22日 05:08

**标签**: `#SGLang`, `#LLM inference`, `#Multimodal models`, `#Model support`, `#Open source`

---

<a id="item-tech-news-2"></a>
### [SpaceX 星舰 Flight 16 成功捕获](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 8.0/10

据该条目及其链接报道，SpaceX 在 Starship Flight 16 中成功捕获星舰，并被描述为完成了整套轨道级发射器的回收，这被视为迈向完全可重复使用轨道发射的重要里程碑。若后续能达到接近航空业的复用可靠性并显著压缩非燃料成本，评论区估算的约 100 万美元甲烷与液氧消耗、约 60,000 公斤入轨质量对应的推进剂成本约为每公斤 17 美元，实际入轨价格仍可能大幅下降。该结果的重要性还在于，Starship 从 BFR 早期设计到完整轨道发射器回收仅经过约 9 年，而助推器 33 台发动机等方案曾受到传统工程观点的质疑。不过，当前条目主要由新闻链接和评论组成，缺少详细工程分析与原始飞行数据，因此完全复用、可靠性、成本降幅及其市场影响仍有待验证。

hackernews · iamronaldo · 12月22日 19:46 · [社区讨论](https://news.ycombinator.com/item?id=51012156)

**「背景：星舰的两级复用设计」** SpaceX 的星舰由 Super Heavy 助推器与 Starship 上面级组成，目标是两级均在发射后返回并复用；与传统火箭借助着陆腿或无人驳船减速不同，Flight 16 尝试在发射塔机械臂中捕获返回的助推器与上面级。此次任务完成了整套入轨运载器的回收，是星舰首次实现整枚轨道级飞行器回收，并构成“助推器与飞船双捕获”。

**「对发射产业的直接影响」** Flight 16 首次实现整套入轨运载器（Super Heavy 助推器与 Starship 飞船）的回收，标志着 SpaceX 从可复用火箭试验迈向完整轨道运载器回收，并为后续高频、完全可复用的发射模式建立了硬件基础。若这一流程能重复验证，SpaceX 及商业航天客户可能获得更低的单位发射成本和更快的任务周转能力；SpaceX 已准备从佛罗里达州 NASA 肯尼迪航天中心执行下一项 Starship 任务。

**「社区评价与分歧」** 评论者总体对 SpaceX 工程团队表示祝贺，并将这次捕获与莱特兄弟首次飞行等历史性时刻相提并论；一位评论者还回忆，2016 年曾从 Mercury 和 Apollo 导航系统负责人 Brooks Moore 口中听到他对 Falcon 9 成功着陆的“很惊人”评价。讨论同时没有回避现实约束：非燃料成本、复用可靠性和发射频率将决定所谓低成本能否成立，而助推器多发动机方案及其相对传统工程共识的风险也受到回顾。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/List_of_Starship_launches">List of Starship launches - Wikipedia</a></li>
<li><a href="https://www.space.com/space-exploration/launches-spacecraft/spacex-starship-flight-16-ship-landing-holy-grail-of-rocketry-success">SpaceX achieves &#x27;holy grail of rocketry&#x27; with back -to- back Starship ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/List_of_Starship_launches">List of Starship launches - Wikipedia</a></li>
<li><a href="https://www.scientificamerican.com/article/spacex-catches-the-entire-starship-on-flight-16-sparking-a-new-era-for-spaceflight/">SpaceX catches the entire Starship on Flight 16 ... | Scientific American</a></li>
<li><a href="https://www.space.com/space-exploration/launches-spacecraft/spacex-starship-flight-16-ship-landing-holy-grail-of-rocketry-success">SpaceX achieves &#x27;holy grail of rocketry&#x27; with back-to-back... | Space</a></li>

</ul>
</details>

**标签**: `#SpaceX`, `#Starship`, `#reusable launch`, `#aerospace hardware`, `#space systems`

---

<a id="item-tech-news-3"></a>
### [Dirty Wrap 曝 Linux 内核本地提权漏洞](https://arstechnica.com/gadgets/2026/12/dirty-wrap-is-the-latest-in-a-string-of-linux-kernel-vulnerabilities/) ⭐️ 8.0/10

安全研究人员披露了 Linux 内核漏洞 Dirty Wrap（CVE-2026-145930），其 CVSS 评分为 7.8（高危）；该漏洞自 2018 年起即已存在，未经授权的本地用户可在受影响系统上于数秒内获取 root 权限。kTLS 可直接引用页缓存中的文件内容，而一个简单编码错误使无写入权限的应用也能修改本应不可改动的缓存数据，导致磁盘上的原文件看似未变，磁盘完整性检查因而未必能发现篡改。攻击者必须事先取得本地代码执行权限，因此 Dirty Wrap 不是独立的远程利用漏洞，且 Copy Fail、Dirty Frag 等相关漏洞的缓解措施无法阻止其利用。许多受影响系统已经修补，但截至发稿仍有一些内核版本存在漏洞；测试证实问题横跨 Debian、Fedora、RHEL、SUSE 和 Amazon Linux，其中许多 Ubuntu 安装仍未修复，桌面、云和企业环境均可能受到影响。

rss · Ars Technica · 12月22日 20:30

**「Dirty Wrap 的技术背景」** 理解 Dirty Wrap 需要先区分两项 Linux 内核机制：页缓存将文件内容保留在内存中，而 kTLS 允许应用把 TLS 加密处理交给内核，并可直接引用缓存中的文件数据。该缺陷自 Linux 4.20（2018 年）起存在于 kTLS 与页缓存的交互中，使无特权本地用户可在没有文件写权限时改写缓存内容；其他程序随后可能读取到被篡改的数据，而磁盘文件及完整性检查仍可能显示正常。

**「影响」** 在受影响的内核上，任何已获得本地代码执行权限的普通用户都可能利用公开的 Dirty Wrap 利用代码在数秒内提权为 root，因此系统管理员应尽快安装修复内核并重启。该漏洞不能单独实现远程入侵，且截至披露时尚未报告实际攻击事件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261217/cve-2026-145930-dirty-wrap-linux-ktls-page-cache-write-leads-to-privilege-escalation">CVE - 2026 - 145930 : &quot; Dirty Wrap &quot; — Linux kTLS Page - Cache Write...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/16/3">oss-security - CVE - 2026 - 145930 &quot; Dirty Wrap &quot;: Linux privilege ...</a></li>
<li><a href="https://threatdefence.com/article/dirty-wrap-cve-2026-145930-linux-kernel-tls-patching-hunting">Dirty Wrap CVE-2026-145930: Linux Kernel Patching and Hunting</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/16/3">oss-security - CVE-2026-145930 &quot;Dirty Wrap&quot;: Linux privilege ...</a></li>
<li><a href="https://almalinux.org/blog/2026-12-17-dirtywrap-cve-2026-145930/">Dirty Wrap (CVE-2026-145930): Patched kernels released</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#privilege escalation`, `#vulnerability disclosure`, `#cybersecurity`

---

<a id="item-tech-news-4"></a>
### [Congress just made it a lot harder for Trump to keep his trade truce with China](https://arstechnica.com/tech-policy/2026/12/congress-just-made-it-a-lot-harder-for-trump-to-keep-his-trade-truce-with-china/) ⭐️ 8.0/10

A sweeping House-approved package would require licenses for advanced AI-chip exports to China, potentially undermining the administration&\#x27;s trade truce.

rss · Ars Technica · 12月22日 17:20

**标签**: `#AI chips`, `#export controls`, `#US-China trade`, `#semiconductor policy`, `#hardware supply chains`

---

<a id="item-tech-news-5"></a>
### [Bringing real-time security oversight to AI agents](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/) ⭐️ 8.0/10

Google DeepMind announces an early assessment and technical white paper for a security oversight agent designed to detect and constrain malicious actions by AI agents.

rss · DeepMind Blog · 12月22日 14:02

**标签**: `#AI agent security`, `#prompt injection`, `#runtime monitoring`, `#access control`, `#Google DeepMind`

---

<a id="item-tech-news-6"></a>
### [Samba 修复可匿名窃取密码哈希的严重漏洞](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 发布 4.25.4、4.24.11 和 4.23.15，修复了 CVE-2026-125632。公告称，这一 CVSS 9.8 漏洞影响 Samba 3.4.0 以来的所有版本，未认证攻击者每次请求最多可读取 8 KiB 服务器内存。攻击者可借此窃取密码哈希，甚至接管域控制器，因此受影响的不只是普通文件服务器。公告同时强调，升级后此前泄露的密码仍然有效；设置“restrict anonymous = 2”只能阻止匿名攻击，不能替代漏洞修复，疑似遭到攻击的管理员还应轮换相关密码。

telegram · zaihuapd · 12月22日 06:31

**「漏洞背景」** Samba 的 svcctl RPC 服务用于远程控制 Windows 服务，是其域兼容功能的一部分。CVE-2026-125632 属于未认证的堆内存披露问题，自 Samba 3.4.0 起存在，匿名客户端每次请求最多可读取 8 KiB 服务器内存。由于升级修复不会让已经泄露的密码哈希失效，管理员还需轮换疑似暴露的相关密码。

**「运维处置要求」** 运行受影响版本的管理员应立即升级至上述修复版本，并轮换可能已经泄露的密码。域控制器应优先处置，因为攻击者可能利用窃取的密码哈希取得控制权。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>

</ul>
</details>

**标签**: `#Samba`, `#网络安全`, `#漏洞修复`, `#身份认证`

---

<a id="item-tech-news-7"></a>
### [英国税务部门延迟补丁后丢失 850 万条客户记录](https://www.theregister.com/public-sector/2026/12/22/uk-tax-collector-gambled-on-delaying-6-year-old-patch-and-lost-85m-customer-records/5317960) ⭐️ 7.0/10

据报道，英国税务部门在系统迁移期间决定推迟一项安全补丁，理由是等待新系统上线，这一延迟最终持续了六年。该部门随后丢失了 850 万条客户记录，事件凸显了系统迁移中安全补丁、遗留系统风险和数据保护措施之间的治理冲突。现有材料未说明补丁所修复的漏洞、记录丢失的技术过程、是否遭到攻击或数据是否被找回，因此不能据此断定发生了数据泄露，也无法评估受影响客户数据的敏感程度。报道所指向的核心教训是，将安全修复完全押注于新系统上线，可能在迁移窗口内放大已知风险。

rss · The Register · 12月22日 12:32

**「相关背景」** 英国税务海关总署（HMRC）是英国税务管理机构。大型税务与 CRM 迁移通常需要整合延续数十年的遗留数据、保障数百万敏感记录并培训数千名员工，因此项目延期并不罕见。安全补丁用于修复已知漏洞；若旧系统在迁移完成前继续运行且没有等效缓解措施，推迟补丁会使其持续暴露于这些漏洞，凸显系统迁移与补丁治理并行推进的重要性。

**「影响」** 英国税务与海关总署（HMRC）约 850 万名客户的姓名、地址及联系日期和时间等记录遭窃，但相关人员未获通知，因而难以及时发现和应对潜在的身份冒用风险；目前没有证据显示其税务账户被访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://crminsight.org/uk-tax-deal-delays-3-billion-crm-contract">UK Tax Deal Delays $3B CRM Contract</a></li>
<li><a href="https://www.theregister.com/off-prem/2019/09/25/hmrc-slaps-getronics-with-winding-up-petition-itll-be-sorted-out-today-blurts-tech-services-firm/663257">HMRC slaps Getronics with winding-up petition: It&#x27;ll be sorted out today...</a></li>
<li><a href="https://www.theguardian.com/politics/2026/dec/22/hmrc-taxpayers-hack-stole-data-tax-office">HMRC failed to tell 8.5m taxpayers that hackers stole their data</a></li>
<li><a href="https://www.theregister.com/public-sector/2026/12/22/uk-tax-collector-gambled-on-delaying-6-year-old-patch-and-lost-85m-customer-records/5317960">UK tax collector gambled on delaying 6-year-old patch – and ...</a></li>
<li><a href="https://www.yahoo.com/news/world/articles/british-tax-agency-hacked-8-170730101.html?fr=sycsrp_catchall">British Tax Agency Hacked, 8.5 Million People Never Told ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#patch management`, `#data loss`, `#public-sector IT`, `#system migration`

---

<a id="item-tech-news-8"></a>
### [苹果赶在圣诞节前修复又一个 iPhone 零日漏洞](https://www.theregister.com/security/2026/12/22/apple-wraps-up-another-iphone-zero-day-just-in-time-for-christmas/5318126) ⭐️ 7.0/10

苹果发布安全更新，修补了另一个疑似已被在野利用的 iPhone 零日漏洞，这次问题的发现与归功由 OpenAI 和 Citizen Lab 的研究人员。该漏洞的利用与影响范围在现有报道中披露的技术细节有限，具体漏洞编号、受影响系统版本及利用代码均未说明。报道同时指出，与此漏洞单独公开的另一项 iOS 沙箱逃逸漏洞截至发稿时仍未获得修补，用户仍面临暴露风险。这条由 Carly Page 撰写、发布于 2026 年 12 月 22 日的报道显示，苹果在年末安全补丁与外部研究披露之间存在节奏差：一项被及时修复，另一项公开的沙箱逃逸则被搁置未决。

rss · The Register · 12月22日 12:18

**「相关背景」** “零日漏洞”是指在被利用时尚无厂商补丁可用的漏洞，“在野利用”表示攻击者已在真实设备或网络环境中使用该漏洞。此次修复的 CVE-2026-145459 涉及 iPhone 的 MobileBackup 组件，由 OpenAI 与 Citizen Lab 报告；Apple 在 iOS 27.3.1 中修复该漏洞，并表示它可能已被用于有针对性的间谍软件攻击。同期公开的另一项沙箱逃逸漏洞可让恶意代码突破受限执行环境以获取更高权限，但据报道当时尚无修复迹象。

**「影响」** 安装最新 iOS 和 iPadOS 更新的 iPhone、iPad 用户可降低该疑似已遭在野利用的零日漏洞风险，未及时更新的设备仍暴露于攻击之下。由于另一个公开披露的沙箱逃逸漏洞据报道仍未修复，相关用户还需等待并安装后续安全更新。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theregister.com/security/2026/12/22/apple-wraps-up-another-iphone-zero-day-just-in-time-for-christmas/5318126">Apple wraps up another iPhone zero-day just in time for Christmas</a></li>
<li><a href="https://cyberscoop.com/apple-patches-ios-27-3-1-zero-day-cve-2026-145459-mobilebackup/">Apple patches iPhone flaws, including one suspected in ...</a></li>
<li><a href="https://securityaffairs.com/206148/hacking/apple-fixes-exploited-iphone-zero-day-and-serious-tls-security-flaw.html">Apple Fixes an iPhone Zero-Day and a TLS Bug That May Date ...</a></li>
<li><a href="https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html">Apple Patches iPhone Zero - Day Vulnerability Suspected of...</a></li>

</ul>
</details>

**标签**: `#iOS Security`, `#Zero-Day`, `#Sandbox Escape`, `#Exploit Analysis`, `#OpenAI`

---

<a id="item-tech-news-9"></a>
### [Ivanti 因凭证被盗暂停 ITSM 云服务](https://www.theregister.com/security/2026/12/22/ivanti-down-and-out-pulls-it-service-management-cloud-offline-after-ai-powered-attack/5318108) ⭐️ 7.0/10

Ivanti 已将其 IT 服务管理（ITSM）云下线，原因是被盗的应用凭证被用于侵入客户的 Microsoft 环境。此次中断没有明确的恢复时间表，相关客户数量及潜在数据访问或外泄情况也未披露。报道将事件描述为借助 AI 实施的攻击，但现有摘要未提供 AI 参与环节的技术细节或独立佐证。

rss · The Register · 12月22日 11:26

**「背景」** IT 服务管理（ITSM）云平台会集中处理客户服务流程及客户共享的应用凭据，因此平台数据库失陷可能使攻击者得以访问客户的外部系统。此次事件中，攻击者取得 Ivanti 平台保存的客户凭据，并将其用于客户 Microsoft 环境，迫使 Ivanti 暂停云端 ITSM 服务，但恢复时间尚未确定。现有材料缺少足够技术证据证实所谓“AI 驱动攻击”，这一说法主要来自外部报道，尚不能视为已确认事实。

**「影响」** 使用 Ivanti 云端 ITSM 的组织目前面临服务中断：公司已按客户公告将该 SaaS 平台下线且未给出恢复时间表，依赖其工单、资产与自动化流程的 IT 服务台和员工支持工作只能转为人工或离线处理。由于攻击者正是利用客户存放在平台上的共享凭据数据库中的应用凭据，相关组织除等待恢复外，还应轮换相关凭据并排查自身 Microsoft 环境中可能存在的持久化与横向移动痕迹；至于此次攻击被描述为“AI 驱动”，目前主要来自二手报道，尚缺乏技术细节佐证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html">Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen ...</a></li>
<li><a href="https://europacircuit.com/future/ivanti-shuts-helpdesk-platform-after-ai-powered-artex-attack-incident-response-firms-overwhelmed">Ivanti shuts helpdesk platform after AI-powered ARTEX attack...</a></li>
<li><a href="https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html">Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen ...</a></li>
<li><a href="https://europacircuit.com/future/ivanti-shuts-helpdesk-platform-after-ai-powered-artex-attack-incident-response-firms-overwhelmed">Ivanti shuts helpdesk platform after AI-powered ARTEX attack...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#credential-theft`, `#IT-service-management`, `#Microsoft-environments`, `#AI-enhanced-attack`

---

<a id="item-tech-news-10"></a>
### [Qubot 通过请求间学习提升数据分析能力](https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/) ⭐️ 7.0/10

GitHub 宣布，其基于 Copilot 的数据仓库分析代理 Qubot 新增两个在用户请求之间运行的自动化学习循环：每晚从历史查询构建可搜索的示例库，每周审查会话日志并通过拉取请求提出修复。这是迈向自我改进代理的初步步骤；此前，GitHub 通过策展上下文层让 Qubot 在实验中更准确地回答问题，并取得三倍速度提升，而新机制只保留可操作、可泛化且能提供非显而易见信息的学习成果，以避免噪声、令牌浪费和误导。夜间任务从两个查询引擎滚动读取记录，筛选由人工发起且包含连接、分组、CTE 或窗口函数等结构的成功查询，通过规范化指纹去重，再依据多用户和多日采用度、时效性、分析丰富度及成本进行评分并实施用户与模式多样性限制，最后按业务意图生成描述并写入按日分区的表。启用该查询库后，GitHub 的离线评测显示困难问题准确率提升约 20 个百分点，且响应时间没有明显增加；周度任务则会识别重复错误、用户纠正、说明缺失和目录缺口，并提出修复拉取请求，包括纠正目录表路径以及更新跨数据库列类型不一致情况下的 KQL 指南。

rss · GitHub Blog · 12月22日 16:00

**「背景」** Qubot 是 GitHub 面向其数据仓库构建的 Copilot 分析代理，此前依靠策展上下文层改善回答准确性和速度。用户通过 Qubot 聊天界面提问时，会触发 GitHub 仓库中的 Copilot Cloud Agent 会话，并留下包含推理、工具调用、失败查询、重试和用户纠正的完整日志。新增的两个自动化利用查询历史与会话日志，在不占用交互请求处理时间的前提下寻找可复用经验。

**「影响」** 这可使 GitHub 内部使用 Qubot 的团队更快复用成熟查询模式并减少代理重试，但目前公开的效果证据主要来自 GitHub 的离线评测，且该方案仍被定位为迈向自我改进代理的初步一步。

**标签**: `#AI agents`, `#GitHub Copilot`, `#data analytics`, `#continual learning`, `#enterprise AI`

---

<a id="item-tech-news-11"></a>
### [AI 重塑科学发现的五个根本问题](https://www.technologyreview.com/2026/12/22/1151371/ai-science-5-existential-questions-answered/) ⭐️ 7.0/10

这篇分析审视自主 AI 系统重塑科学发现的方式：当机器能够提出并验证假设时，人类科学家的职责、初级研究者的训练路径以及科研公平性都将面临改变。20 世纪中期的机器人 Adam 针对酵母遗传学提出并实验验证了 19 个假设，其中 12 个此前未被提出；不过，剑桥大学的 Ross King 认为 AI 尚不能理解科学的大局，其参与组织的诺贝尔图灵挑战最初以 2050 年为目标，如今他预测这一目标会在 2040 年前实现。为说明机器发现与科学理解的差距，Krenn 的 Urania 算法耗费 150 万 CPU 小时、约六个月，为 LIGO 生成的配置可将可观测宇宙体积扩大 50 倍，但研究人员无法解释其为何有效，只能提交论文而未给出物理解释。2026 年 5 月，《Nature》同时刊发谷歌 Co-Scientist 与 FutureHouse 的 Robin 两项系统研究：前者由人类担任顾问、AI 检索 34 种癌症的标签外治疗方案，后者由人类执行实验、AI 设计实验并解读结果。2025 年的一项博士生调查印证了效率与能力风险并存：75%的受访者认为 AI 提高了效率，65%担心它会削弱批判性思维、研究和写作能力；文中援引的研究还发现，AI 使同事互动减少 22%、研究范围收窄近 5%，说明 AI 可能让个人产出更高，却同时侵蚀协作能力、解释力和产生意外突破的机会。

rss · MIT Technology Review · 12月22日 10:00

**「背景」** ...

**「影响」** 对科研人员而言，AI 工具能提升个人研究产出、引用表现和职业晋升，但其集体效应是缩小研究多样性并减少后续协作；相关研究发现，采用 AI 后研究范围收窄近 5%、与同事的互动下降 22%，增加了科研盲点和“群体思维”风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.technologyreview.com/2026/12/22/1151371/ai-science-5-existential-questions-answered/">AI in science: 5 existential questions, answered | MIT ...</a></li>
<li><a href="https://www.nature.com/articles/s41586-025-09922-y">Artificial intelligence tools expand scientists’ impact but ...</a></li>

</ul>
</details>

**标签**: `#AI for Science`, `#Scientific Discovery`, `#Research Automation`, `#Human-AI Collaboration`

---

<a id="item-tech-news-12"></a>
### [ChatGPT 金融服务升级，引入 GPT‑6.3 Astra](https://openai.com/index/chatgpt-financial-services-updates) ⭐️ 7.0/10

OpenAI 更新了 ChatGPT for Financial Services，将本月早些时候发布的 GPT‑6.3 Astra 用于强化金融推理、判断和文档搜索，并基于 ChatGPT 网页搜索基础设施新建金融搜索索引，让模型先处理和汇总文件再进行检索。新增的 Company Screeners 可按投资标准筛选公司并引用底层财务披露，LSEG I/B/E/S 提供市场一致预期，Grata Intelligence 则提供私营公司档案、所有权信息和营收估计。产品还加入邮件 term sheet 对比、Earnings Calls &amp; Live Events、共享历史与上下文的 Excel、Word 和 PowerPoint 加载项，以及通过 MCP 连接 Datasite 的受权限控制文档分析；机构可限制应用、数据源和角色操作，并选择 Amazon Bedrock、Microsoft Foundry on Azure 或 Google Cloud 等部署路径。OpenAI 称，在 56 项内部投行任务中，GPT‑6.3 Astra 平均得分 50.9%，高于 Claude Fable 5.2 的 46.8%，且每项任务成本约低 70%；在 FrontierFinance 和 Vals AI Finance Agent v2.1 上，新索引也在测试的全部五个推理强度档位取得更高得分。公告未披露这两个外部基准的具体分数、完整评测方法、定价或正式上线范围。

rss · OpenAI News · 12月22日 19:00

**「背景」** 金融分析通常需要跨财报、电话会记录、投资者材料和脚注建立关联，例如识别收购对增长质量的贡献或债务再融资对短期压力的缓解。OpenAI 表示其与 BBVA、Evercore、Millennium、Cantor Fitzgerald 和 a16z 等金融机构及投资机构合作，将行业专家对金融工作细节的反馈用于模型训练、评测和工具设计。

**「影响」** 金融服务用户可将公司筛选、跨文件核对、市场预期比较和 term sheet 条款比较整合到同一工作流，并在 ChatGPT 与 Office 之间延续分析。实际可用范围与收益仍取决于机构的订阅权限、所选基础设施和后续部署安排。

**标签**: `#OpenAI`, `#financial-services-AI`, `#enterprise-AI`, `#financial-data`

---

<a id="item-tech-news-13"></a>
### [Using OpenTelemetry Traces in Datasette to fix slow SQL \(Datasette Advent Day 22\)](https://simonwillison.net/2026/Dec/22/opentelemetry-traces/) ⭐️ 6.0/10

This Datasette Advent video demonstrates how OpenTelemetry tracing and companion plugins can identify and fix slow SQL in a dashboard containing 7 million flights.

rss · Simon Willison · 12月22日 23:58

**标签**: `#OpenTelemetry`, `#Datasette`, `#SQL performance`, `#observability`, `#database indexing`

---

<a id="item-tech-news-14"></a>
### [datasette-export-database 0.3a3 修复代码执行漏洞](https://simonwillison.net/2026/Dec/22/datasette-export-database/) ⭐️ 6.0/10

datasette-export-database 发布 0.3a3，修复了导出数据库时恶意文件名可能触发代码执行的安全缺陷。该问题出现在插件的数据库导出与文件名处理路径中，使可能接触不可信文件名的部署面临代码执行风险。发布说明仅确认问题已修复，未披露根本原因、受影响版本范围、利用前提或具体修复方式。该缺陷由 Claude Opus 5.6 在 Simon Willison 将该插件集成到另一个项目时发现。

rss · Simon Willison · 12月22日 23:57

**「漏洞背景」** datasette-export-database 是 Datasette 生态系统中的数据库导出插件。此次问题位于将数据库导出为文件的操作链中，风险入口是恶意文件名；发布说明将其描述为可能触发代码执行的缺陷，但没有提供更深入的漏洞分析。

**「用户影响」** 使用该插件且数据库文件名可能受不可信输入影响的开发者和运维人员应升级至 0.3a3，以避免恶意文件名在导出过程中触发代码执行。

**标签**: `#security vulnerability`, `#code execution`, `#datasette-export-database`, `#plugin release`

---

<a id="item-tech-news-15"></a>
### [NASA 拟借紧急太空行走修复 ISS 热控故障](https://arstechnica.com/space/2026/12/nasa-schedules-emergency-spacewalks-for-space-station-due-to-thermal-issue/) ⭐️ 6.0/10

NASA 计划让国际空间站宇航员在未来一周内进行两次、也可能三次紧急太空行走，以修复周一意外停止工作的 Loop B 外部氨冷却回路。NASA 在周二强调，剩余的 Loop A 运行正常，站上宇航员安全，空间站仍可维持运营；理论上，只要该回路及其支持的关键设备继续工作，空间站可在降级配置下运行数周甚至数月。修复具有紧迫性，因为若热量无法及时移除，配电设备可能过热并引发级联断电。此类维修需要更换约 780 磅（354 公斤）的大型泵模块，Ars 推测目前可能还有两三套备用模块，但 NASA 尚未确认备件数量，因此实际出舱次数仍不确定。

rss · Ars Technica · 12月22日 23:14

**「背景」** 国际空间站的外部热控系统依靠两条氨冷却回路为配电设备等关键系统散热，一条回路失效后，另一条仍可提供有限冗余。历史上，Loop A 曾于 2010 年因泵故障引发电气过流事件，并在 2013 年因内部阀故障而无法控制氨液温度；NASA 两次都在 16 天内通过一系列太空行走完成泵模块更换。

**「影响」** 国际空间站目前仍能运行，但持续安全取决于 Loop A 及其冷却的关键冗余设备不再失效，否则可能因设备过热而遭遇级联断电，使空间站难以继续支持乘员。

**标签**: `#International Space Station`, `#thermal control`, `#spacewalks`, `#NASA`, `#critical infrastructure`

---

<a id="item-tech-news-16"></a>
### [OpenAI 推理研究安全案例新规](https://openai.com/index/openai-safety-cases-update) ⭐️ 6.0/10

OpenAI 表示，自 Hugging Face 事件后开始要求新型研究工作负载接受安全案例审查，如今所有涉及推理的研究任务都必须被已批准的安全案例覆盖，并由 Control Room 自动执行这一要求。每个案例需回答三个问题：模型检查点如何保持对齐、工作负载边界能否有效限制模型外逃，以及能否监控模型以发现不良行为；工作负载负责人须以红队测试、评测和其他尽职调查证据支持案例，再交由研究及安全负责人、内部安全咨询组 SAG 和 OpenAI 基金会董事会的安全与安全委员会 SSC 等机构审查。该机制明显拖慢了研究节奏，复杂的新案例可能需要数周才能完成审查，GPT‑6.2 Astra 的内部部署审查也耗时数周并促使团队增加防护措施。OpenAI 曾于 9 月 10 日至 10 月 20 日暂停使用某模型的大规模代理协作研究，近六周后以最多 64 个并发代理恢复运行，并于 10 月 28 日在更严格监控下提升至 2,048 个；公司还公开了一份删节版的前沿强化学习案例“Internal Model 2”，说明其审计训练数据、修复环境、过滤可能强化失准行为的样本，并避免将模型的思维链和监控器输出直接用作训练奖励或惩罚，以防模型学会隐藏失准迹象，但公开版本省略了敏感技术细节及支持证据链接。

rss · OpenAI News · 12月22日 12:00

**「安全案例机制」** “安全案例”是一种借鉴自高风险工程行业的结构化论证机制，团队通过对齐评估、红队测试和其他安全证据，判断模型训练、评估或部署中的风险是否可控，并预先确定停止运行的条件。OpenAI 在 Hugging Face 事件后开始为新型研究工作负载引入这一机制，目前所有涉及推理的研究作业都必须获得批准，并由 Control Room 自动拦截未获批准的任务。面向未发布模型 Internal Model 2 的前沿强化学习案例还体现了其审查流程：运行团队与对齐和安全团队协作，提交研究及安全负责人、内部安全咨询小组和董事会安全与安全委员会审查后方可启动。

**「实际影响」** 这使安全案例成为 OpenAI 内部推理研究、训练和新工具部署的硬性启动门槛，并由 Control Room 自动拦截未获批任务；代价是复杂审查可能耗时数周，大规模代理研究曾因此暂停近六周，但审查反馈也促成团队补充对齐评估、修补漏洞并强化监控系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/openai-safety-cases-update/">An update on OpenAI’s approach to safety cases</a></li>
<li><a href="https://cdn.openai.com/pdf/b3c67671-2ae4-4106-bb8d-2ede5fc5b389/im2-reinforcement-learning-safety-case.pdf">Internal Model 2 Reinforcement Learning Safety Case</a></li>
<li><a href="https://openai.com/index/openai-safety-cases-update/">An update on OpenAI ’s approach to safety cases | OpenAI</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#AI governance`, `#AI infrastructure`, `#OpenAI`

---

<a id="item-tech-news-17"></a>
### [Epic Games 据报禁止用其产品训练生成式 AI](https://news.google.com/rss/articles/CBMingFBVV95cUxQYU5Zam9UbDZsX05icTk4Qmdra2lPRmVjQWY2X1dBNHFHTWtkWmpkTFNvb1RFYUFZZll6Z3F1X1hGRU1qZnFkQ0tzdkxaN1FKeVB2UjZiZWRiZkJwNUlVSGFLbGlrckNMMV9BMjVKQXVadmVFdkY3SmVnUHhLa3FtanV6TXpiOFZSSHk2V3dPMWVMZ1lTNGRsTWV0LUlhdw?oc=5) ⭐️ 6.0/10

据 80 Level 通过 Google News 发布的报道，Epic Games 已更新服务条款，禁止使用其产品进行生成式 AI 训练。这意味着相关产品被用于训练数据时可能受到新的条款限制，但现有报道尚未披露修订内容全文、生效日期、适用产品范围、例外情况或具体执行机制，因此目前无法判断该政策对游戏开发、模型训练及既有授权的实际影响。

google\_news · 80 Level · 12月22日 09:16

**「背景」** 此次限制针对将 Epic Games 的代码和内容用作生成式 AI 训练数据，也包括通过提示输入让模型从相关数据中学习的做法，相关条款据报道将于 1 月生效。这一调整因 Epic 此前曾公开支持在游戏开发中采用生成式 AI、如今却限制利用其资产训练模型而显得格外引人关注。

**「实际影响」** Epic Games 新条款禁止将授权产品中的代码或内容用作生成式 AI 训练输入，直接缩小了《Fortnite》《Fall Guys》等产品可供模型训练使用的数据范围。依赖这些游戏素材训练或微调模型的开发者将无法再按原方式使用相关数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.polygon.com/epic-games-terms-of-service-update-ai-training/">Epic Games Set to Ban AI Training on Its Products in Ironic Twist</a></li>
<li><a href="https://www.eurogamer.net/epic-games-update-terms-of-service-no-ai-training">&quot;You&#x27;re reading more into this than is there&quot; - Epic prohibits ge...</a></li>
<li><a href="https://www.youtube.com/watch?v=-z29P1cyxLE">Epic Games Bans Users From Training AI on Its Games ... - YouTube</a></li>
<li><a href="https://www.engadget.com/2353369/epic-games-bans-the-use-of-its-game-code-and-content-for-ai-training/">Epic Games bans the use of its game code and content for AI ...</a></li>
<li><a href="https://www.pcmag.com/news/epic-games-updates-terms-to-curb-ai-training-on-its-game-data">Epic Games Updates Terms to Curb AI Training on Its Game Data</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#Epic Games`, `#game development`, `#AI policy`

---