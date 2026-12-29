---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 81 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [Major breach of Ansible&\#x27;s official registry](#item-tech-news-1) ⭐️ 8.0/10
2. [中国人工智能法草案首次提请审议](#item-tech-news-2) ⭐️ 8.0/10
3. [Cacti 严重漏洞可在特定配置下绕过登录创建管理员](#item-tech-news-3) ⭐️ 8.0/10
4. [2026 年 AI 安全风险与攻防变革](#item-tech-news-4) ⭐️ 7.0/10
5. [特朗普放行对华先进 AI 芯片出口管制法案](#item-tech-news-5) ⭐️ 7.0/10
6. [Starlink 快速修补 Dishy 终端远程代码执行漏洞](#item-tech-news-6) ⭐️ 7.0/10
7. [霓虹灯鱼细胞产生激光发射](#item-tech-news-7) ⭐️ 6.0/10
8. [Springer Nature 网络攻击导致出版平台中断五日](#item-tech-news-8) ⭐️ 6.0/10
9. [我准备把收件箱交给 AI](#item-tech-news-9) ⭐️ 6.0/10
10. [AI 写作蔓延冲击出版信任](#item-tech-news-10) ⭐️ 6.0/10
11. [The AI race to where?](#item-tech-news-11) ⭐️ 6.0/10
12. [PlayStation 隐私政策更新，开放 AI 训练用途](#item-tech-news-12) ⭐️ 6.0/10

**科技博客**
1. [MAGI-2 的 vLLM-Omni Day-0 部署](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0 的高性能异步强化学习训练](#item-tech-blog-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Major breach of Ansible&\#x27;s official registry](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy was reportedly compromised, prompting users and organizations to verify downloaded collections and roles for malicious content.

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**标签**: `#supply-chain security`, `#Ansible`, `#malicious packages`, `#DevSecOps`

---

<a id="item-tech-news-2"></a>
### [中国人工智能法草案首次提请审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》于 12 月 28 日首次提请十四届全国人大常委会第二十六次会议审议。草案共 6 章 81 条，从人工智能发展、治理、安全责任和国际合作等方面建立监管框架，并为各行业应用预留制度空间。草案要求统筹发展与安全，建立人工智能协调机制、覆盖全生命周期的安全风险防治体系，以及分级分类、动态适应的监管机制，同时明确不履行安全义务或造成严重后果等行为的法律责任。这意味着中国人工智能治理将迈向更系统的国家级立法框架，但目前仍处于草案审议阶段，具体约束与实施影响有待条文进一步明确。

telegram · zaihuapd · 12月28日 08:18

**「立法背景」** 《中华人民共和国人工智能法（草案）》定位为我国人工智能领域的基础性、综合性立法，旨在统筹技术发展与安全治理，并为不同行业的人工智能应用预留制度空间。此次程序属于全国人大常委会初次审议，草案仍待后续审议和表决，尚未成为生效法律。

**「潜在合规影响」** 若草案最终通过并实施，人工智能开发者、供应商及相关组织将面临更统一的全生命周期安全风险管理、分级分类治理和责任要求，需提前梳理风险防控与合规流程。目前该草案仍处于全国人大常委会初次审议阶段，具体条文、适用范围和实施时间尚可能调整，暂不构成已经生效的强制义务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cn.chinadaily.com.cn/a/202612/28/WS6b31f9c5e4b0e14252fd38fc.html">人 工 智 能 法 草 案 提请 全 国 人 大 常 委 会 会 议 初 次 审 议 - 中 国 日 报网</a></li>
<li><a href="https://news.cctv.com/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>
<li><a href="https://news.qq.com/rain/a/20261228A0906M00">人工智能法草案提请全国人大常委会初次审议 共6章81条构建分级分类治...</a></li>

</ul>
</details>

**标签**: `#人工智能监管`, `#中国立法`, `#AI安全治理`, `#科技政策`

---

<a id="item-tech-news-3"></a>
### [Cacti 严重漏洞可在特定配置下绕过登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 网络监控工具被曝存在严重未认证漏洞：在 nginx 未先检查请求文件是否存在便将其转交 PHP-FPM 的配置下，攻击者无需登录即可创建永久管理员账户。公告称 1.2.0 至 1.2.31 均受影响，CVSS 评分为 9.8，目前尚无修复版本且概念验证代码已经公开；该漏洞由 GHSA-qpc4-4j9q-wc9g 跟踪，尚未分配 CVE 编号。研究人员已在实验室中复现该问题，并确认三种配置可阻止攻击，目前没有已确认的真实攻击事件。临时缓解措施包括限制相关访问、在 PHP 位置添加文件存在性检查或设置 cgi.fix\_pathinfo=0，同时应审查管理员账户和 SNMP 字符串。

telegram · zaihuapd · 12月28日 13:57

**「漏洞背景」** Cacti 是一套网络监控工具；在 nginx 与 PHP-FPM 组合中，如果 nginx 未先确认请求对应的 PHP 文件是否存在便将请求转交 PHP-FPM，就可能触发本应被拦截的未认证管理操作，包括创建永久管理员账户。该问题影响 Cacti 1.2.0 至 1.2.31，CVSS v3.1 评分为 9.8；公告发布时尚无修复版本和 CVE 编号，因此以 GHSA-qpc4-4j9q-wc9g 跟踪。

**「部署风险与后果」** 运行 Cacti 1.2.0 至 1.2.31 且 nginx 会将不存在文件的请求直接转交 PHP-FPM 的组织，面临未认证攻击者创建永久管理员账户并访问监控面板的风险，其中可能包含 SNMP 社区字符串、路由器与交换机拓扑、服务器清单及运维凭据。该问题依赖特定 nginx/PHP-FPM 配置，并非所有部署均受影响；在补丁发布前，应优先核查管理员账户并限制相关访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>
<li><a href="https://threatseye.io/blog/cacti-auth-bypass-on-misconfigured-nginx-lets-anyone-create-an-admin-account-wit">Critical Cacti Flaw Enables Unauthenticated Admin Creation</a></li>
<li><a href="https://privatebyte.com/blog/cacti-ghsa-qpc4-4j9q-wc9g-nginx-php-fpm-auth-bypass-fix">Cacti GHSA-qpc4-4j9q-wc9g (CVSS 9.8): Nginx Bypass Fix</a></li>
<li><a href="https://infrafort.tech/articles/cacti-auth-bypass-permanent-admin-account-nginx-phpfpm/">Cacti Critical Flaw: Unauthenticated Attackers Create ...</a></li>

</ul>
</details>

**标签**: `#Cacti`, `#安全漏洞`, `#nginx`, `#PHP-FPM`, `#网络监控`

---

<a id="item-tech-news-4"></a>
### [2026 年 AI 安全风险与攻防变革](https://arstechnica.com/security/2026/12/2026-was-the-year-that-ai-changed-security-forever/) ⭐️ 7.0/10

文章盘点 2026 年的重大安全事件，指出人工智能既成为被攻击对象，也被用于发现过去难以找到的漏洞，并以极高速度发动攻击。与此同时，行业对 AI 安全能力的炒作也达到空前水平。Meta 高权限代理助手 Muse 构成典型案例：扎克伯格宣称其“从底层起即为隐私与安全而建”后数日，研究人员 Patrick Wardle 发现一处零日漏洞，可让已安装应用或终端命令取得对代理的完全控制。Muse 能预订、填表、处理客服请求、购物、生成内容并连接外部服务，必要时还能即时创建工具，因此该漏洞可能危及用户授权的邮件、WhatsApp、日历、社交账号及 macOS 摄像头、麦克风、磁盘和定位等敏感资源。

rss · Ars Technica · 12月28日 13:00

**「背景」** AI 助手正从只生成答案的工具演变为能够规划任务、调用联网服务并代替用户执行操作的智能体，因此其身份凭证、终端权限和应用权限一旦失守，影响可能扩展至用户数据与设备控制。Meta 的 Muse 运行于 macOS，并接入 WhatsApp、邮件和日历等敏感服务；研究人员披露的零日漏洞可绕过部分默认 macOS 防护并取得用户的 Meta 账户认证令牌，凸显了代理式 AI 的新型安全风险。

**「实际影响」** ...

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arstechnica.com/security/2026/12/2026-was-the-year-that-ai-changed-security-forever/">2026 was the year that AI changed security forever - Ars Technica</a></li>
<li><a href="https://www.malwarebytes.com/blog/bugs/2026/09/metas-muse-ai-assistant-has-a-zero-day-that-can-turn-it-into-a-mac-backdoor">Meta’s Muse AI assistant has a zero-day that can turn it into ...</a></li>
<li><a href="https://www.globai.org/blog/metas-muse-ai-assistant-exposed-by-critical-zero-day-vulnerability">Meta&#x27;s Muse AI Assistant Exposed by Critical Zero-Day ...</a></li>
<li><a href="https://arstechnica.com/security/2026/12/2026-was-the-year-that-ai-changed-security-forever/">2026 was the year that AI changed security forever - Ars Technica</a></li>
<li><a href="https://www.mocchis.com/en/blog/amazon-blocks-meta-muse-agentic-commerce">Amazon slams the door on Meta &#x27;s Muse : agentic ... — Mocchi&#x27;s</a></li>
<li><a href="https://theoutpost.ai/news-story/meta-muse-ai-assistant-hit-by-critical-zero-day-vulnerability-exposing-user-authentication-31140/">Meta Muse AI Agent Security Vulnerability Exposed</a></li>

</ul>
</details>

**标签**: `#AI security`, `#agentic AI`, `#zero-day vulnerabilities`, `#vulnerability research`, `#cybersecurity`

---

<a id="item-tech-news-5"></a>
### [特朗普放行对华先进 AI 芯片出口管制法案](https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act) ⭐️ 7.0/10

美国总统唐纳德·特朗普表示，他不会签署一项限制中国获取先进 AI 芯片的出口管制法案，但将允许该法案不经总统签署而成为法律。特朗普在周日的 Truth Social 帖文中称这项新立法“误入歧途”，并称它将“对我们的对华关系造成严重损害”。这意味着特朗普虽然公开反对该法案，但不会阻止其通过立法程序生效；现有内容尚未说明具体条款、生效时间或执行机制。

rss · The Verge · 12月28日 15:13

**「政策背景」** 美国出口管制是限制先进计算芯片、半导体制造设备及相关技术流向特定国家的政策工具。此次《2026 年出口管制现代化法》针对中国获取先进 AI 芯片，并回应 AI 芯片走私担忧；国会已于上周一致通过该法案。特朗普称法案“不必要”且会严重损害美中关系，但表示不会签署，将让其依法生效。

**「出口管制影响」** ...

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.sky.com/story/trump-wont-sign-ai-chip-export-bill-over-china-concerns-but-it-will-become-law-anyway-13627980">Trump refuses to sign AI chip export bill - as he calls... | Sky News</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act">Trump refuses to sign tougher AI export control bill ... | The Verge</a></li>
<li><a href="https://www.congress.gov/crs_external_products/R/PDF/R48642/R48642.2.pdf">U.S. Export Controls and China: Advanced Semiconductors</a></li>
<li><a href="https://www.cnbc.com/2026/12/22/chip-export-controls-china.html">AI chip export bill: Why, when, and how China may choose to ...</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#export controls`, `#AI chips`, `#U.S.-China technology relations`

---

<a id="item-tech-news-6"></a>
### [Starlink 快速修补 Dishy 终端远程代码执行漏洞](https://www.theregister.com/security/2026/12/28/starlink-praised-for-quick-patch-of-rce-vuln-in-dishy-terminal/5318495) ⭐️ 7.0/10

研究人员称，他们在无需物理接触的情况下成功获得了 Starlink Dishy 卫星终端的完全控制权，暴露了可导致远程代码执行的漏洞。Starlink 随后快速完成修补，其响应速度因这类终端的广泛部署而受到肯定。这一事件凸显卫星终端的网络安全风险，但现有信息未披露漏洞细节、受影响版本或严重程度，也没有证据表明该漏洞已被实际利用。

rss · The Register · 12月28日 20:40

**「背景」** “Dishy”是 Starlink 卫星互联网用户终端的俗称，通常部署在用户现场并承担接入卫星网络的角色。远程代码执行（RCE）意味着攻击者可在设备上运行任意代码，此次研究人员利用完整漏洞链获得了终端控制权，相关漏洞编号为 CVE-2026-90478。

**「实际影响」** 能够通过以太网直连 Starlink Dishy 或让配套路由器进入绕过模式的网络攻击者，可利用 CVE-2026-90478 在 sxtftpd 进程触发栈溢出并远程执行代码，进而完全控制终端。该攻击需要可直接访问终端的网络条件，现有证据并未表明攻击者能从任意互联网位置直接利用，因此及时安装补丁仍是降低风险的关键。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theregister.com/security/2026/12/28/starlink-praised-for-quick-patch-of-rce-vuln-in-dishy-terminal/5318495">Starlink praised for quick patch of RCE vuln in Dishy terminal</a></li>
<li><a href="https://windowsforum.com/news/starlink-terminal-takeover-cve-2026-90478-fixed-in-firmware-2026-02-25-local-access-required.458891/">Starlink Terminal Takeover: CVE-2026-90478 Fixed in Firmware ...</a></li>
<li><a href="https://gerfalk.com/briefs/hacking-the-starlink-user-terminal/">Hacking the Starlink User Terminal · Gerfalk</a></li>

</ul>
</details>

**标签**: `#Starlink`, `#Dishy terminal`, `#remote code execution`, `#cybersecurity`, `#vulnerability patching`

---

<a id="item-tech-news-7"></a>
### [霓虹灯鱼细胞产生激光发射](https://arstechnica.com/science/2026/12/scientists-turned-fish-cells-into-lasers/) ⭐️ 6.0/10

研究团队在《APL Photonics》发表的新论文中报告，已从霓虹灯鱼（neon tetra）的细胞中产生激光发射；这是此前在孔雀羽毛中发现动物界生物激光腔之后，同一团队将相关天然纳米结构研究扩展到鱼类细胞的结果。该工作说明某些动物细胞可与光子晶体式的周期纳米结构形成光学谐振，从而实现受激辐射和激光发射，但现有材料尚未给出新研究的功率、波长、效率或应用验证。作为背景，此前团队曾将常见染料滴在孔雀羽毛上并干燥，部分样本反复染色，随后以光脉冲泵浦；羽毛眼斑所有颜色区域均在两个不同波长产生激光发射，其中绿色区域最亮。报道未提供鱼类细胞实验的具体性能数据，也未证明其具有广泛的近期用途，因此目前更明确的意义在于扩展了生物光子学与天然纳米结构的研究对象。

rss · Ars Technica · 12月28日 19:35

**「背景」** 许多动物的结构色并不来自色素，而是由鳞片、羽枝等周期性纳米结构对光产生反射、衍射和干涉；这类结构可视为光子晶体，其排列尺度决定哪些光波长能够传播、阻挡或增强。此前，内森·道森（Nathan Dawson）团队曾将孔雀羽毛多次浸染染料并干燥，再用脉冲光泵浦，在各颜色区域观察到两种波长的激光发射，其中绿色区域最强。此次同一团队在《APL Photonics》发表的论文中，将这种利用有序纳米结构产生激光辐射的思路扩展到了霓虹灯鱼细胞。

**「潜在影响」** 这项结果为生物相容光学器件和生物医学研究提供了一条新路径：研究人员只需加入荧光染料，就能将霓虹脂鲤的虹彩细胞制成可发光的微观激光器。不过，相关医学用途目前仍是潜在方向，现有报道尚未提供性能数据、临床验证或明确的近期应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://publishing.aip.org/publications/latest-content/scientists-turned-fish-cells-into-lasers/">Scientists Turned Fish Cells Into Lasers - AIP Publishing LLC</a></li>
<li><a href="https://arstechnica.com/science/2026/12/scientists-turned-fish-cells-into-lasers/">Scientists turned fish cells into lasers - Ars Technica</a></li>
<li><a href="https://publishing.aip.org/publications/latest-content/scientists-turned-fish-cells-into-lasers/">Scientists Turned Fish Cells Into Lasers - AIP Publishing LLC</a></li>
<li><a href="https://newatlas.com/technology/fish-cell-lasers-medical-breakthrough/">Fish cells turned into lasers – and it could be a medical breakthrough</a></li>

</ul>
</details>

**标签**: `#bio-photonics`, `#lasers`, `#nanostructures`, `#animal cells`, `#research`

---

<a id="item-tech-news-8"></a>
### [Springer Nature 网络攻击导致出版平台中断五日](https://arstechnica.com/science/2026/12/big-scientific-publisher-down-for-five-days-due-to-cybersecurity-incident/) ⭐️ 6.0/10

Springer Nature 旗下包括《自然》、Springer 和开放获取的 BioMed Central 在内的多个出版平台，自 12 月 24 日检测到网络安全事件后已中断约五天。相关网站经 Fastly 内容分发网络返回“503 Service Unavailable”并提示“Backend is unhealthy”，表明其对 Springer Nature 源站的健康检查失败。《自然》与 BioMed Central 合计出版约 500 种期刊，Springer 还运营更多期刊，因此此次事件广泛影响了研究人员访问论文和出版内容。Springer Nature 表示已主动暂停部分系统以调查事件，但原文未披露攻击方式、受影响范围、数据是否被访问或恢复服务的确切时间。

rss · Ars Technica · 12月28日 15:13

**「背景」** Springer Nature 是大型学术出版集团，旗下平台涵盖《自然》、Springer Nature 期刊和开放获取的 BioMed Central，因此服务中断会同时影响论文阅读、期刊访问和稿件提交等研究流程。各站点显示的 Fastly“503 Service Unavailable / Backend is unhealthy”表示内容分发网络无法通过源站健康检查，通常意味着后端服务离线或不可用，并不代表网站内容已被删除。出版社在 12 月 24 日发现网络安全事件后主动暂停了部分系统，并与外部网络安全团队合作以安全方式恢复服务，但公开信息尚未说明完整影响范围或恢复时间表。

**「科研文献访问受阻」** 此次长达五天的中断使研究人员无法访问 Springer Nature 旗下 Nature、Springer 和 BioMed Central 等平台的论文，直接阻碍科研检索与阅读。到 12 月 28 日，Springer Nature 预计服务将分阶段恢复，但完整的恢复时间仍不明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.science.org/content/article/springer-nature-websites-offline-days-after-cyberattack">Springer Nature websites offline for days after cyberattack</a></li>
<li><a href="https://arstechnica.com/science/2026/12/big-scientific-publisher-down-for-five-days-due-to-cybersecurity-incident/">Big scientific publisher down for five days due to ...</a></li>
<li><a href="https://www.theverge.com/tech/1062898/springer-nature-outage-cyberattack">Springer Nature ’s websites have been offline for days... | The Verge</a></li>
<li><a href="https://thenextweb.com/news/springer-nature-cybersecurity-incident-nature-offline">Nature ’s publisher expects its sites to start returning this week</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#service outage`, `#publishing infrastructure`, `#research access`

---

<a id="item-tech-news-9"></a>
### [我准备把收件箱交给 AI](https://www.theverge.com/ai-artificial-intelligence/1062169/gmail-ai-inbox-meta-muse-chatgpt-dots-agents) ⭐️ 6.0/10

《The Verge》作者 Allison Johnson 在第一人称评论中表示，希望由 AI 代理接管 Gmail 收件箱管理，从而摆脱删除邮件、退订后又被重新订阅等日常杂务。文章将这一设想置于 AI 助手和代理工作流的讨论中，核心是让 AI 不只回答问题或辅助写作，还能执行收件箱操作。就所提供的节选而言，文章主要表达个人兴趣与期待，并未披露具体产品发布、功能实现、隐私权限、兼容条件或实际测试结果。因此，它更像是消费者对邮箱自动化兴趣升温的评论，而不是一项具有明确技术进展的重大发布。

rss · The Verge · 12月28日 13:00

**「AI 代理与收件箱自动化」** AI 收件箱代理旨在代替用户处理删除邮件、退订列表等重复工作，通常需要模拟人在 Gmail 等网页界面中的操作。文章指出，依赖为人工设计的界面进行点击和识别可能较为脆弱，而且 AI 接触私人通信会带来明显的隐私风险。

**「自动化收件箱的代价」** 将 Gmail 收件箱交给 AI 助手可自动处理筛选、清理和退订等杂务，但开放邮箱访问也会扩大隐私与安全暴露；Meta Muse 已因数据收集和潜在安全问题受到评测与报道质疑，用户应先核查并收紧授权范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1062169/gmail-ai-inbox-meta-muse-chatgpt-dots-agents">I ’ m ready to hand my inbox over to AI | The Verge</a></li>
<li><a href="https://www.pcworld.com/article/3256352/worried-about-letting-ai-loose-in-your-gmail-you-should-be.html">ChatGPT, Claude, and Gemini Gmail access: Privacy settings to ...</a></li>
<li><a href="https://www.nytimes.com/wirecutter/reviews/meta-muse-ai-agent-review/">The Muse AI Agent Wowed Us at First. After Two Months, We’re ...</a></li>
<li><a href="https://www.cnet.com/tech/services-and-software/metas-muse-agentic-ai-privacy-violations-security-data/">What to Know About Meta’s Muse AI Before It Learns ... - CNET</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#email automation`, `#Gmail`, `#generative AI`

---

<a id="item-tech-news-10"></a>
### [AI 写作蔓延冲击出版信任](https://www.theverge.com/tech/1062023/pangram-ai-writing-2026) ⭐️ 6.0/10

生成式 AI 写作正广泛出现在同人小说网站、主要报纸的评论版、小型文学期刊和杂志中。出版社已开始撤下被可信指控使用 AI 撰写的作者作品，文学奖也出现了可能由大语言模型生成或辅助创作的故事。这些案例使作者身份、创作归属、检测方法及出版物的可信度面临更复杂的争议。AI 介入写作已从边缘现象进入大众出版与文学评价，但部分作品究竟由 AI 完全生成还是仅获辅助仍无法确定。

rss · The Verge · 12月28日 12:30

**「背景」** 随着生成式 AI 进入同人、报纸评论、文学期刊和杂志，出版机构开始面对如何判断作品由人创作、AI 生成还是经 AI 辅助的追溯难题，撤书和文学奖项也因此受到波及。Pangram 是一款用于检测疑似 AI 生成文本的工具，但其检测结论在出版界引发了关于指控对象和判定依据的激烈争议。

**「出版与科研诚信压力」** AI 生成或辅助写作的扩散已促使出版商撤书，并使文学奖项、出版物评审及作者归属面临更大信任压力；在一项分析的 87 篇撤稿论文中，34%来自 AI 生成论文、21%来自 AI 辅助论文，作者、编辑、出版机构和期刊因而需要加强来源核验、署名披露与内容验证。该撤稿比例受研究样本和分析窗口限制，不能直接外推至全部科研或出版领域。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theverge.com/tech/1062023/pangram-ai-writing-2026">The year AI broke our faith in the written world | The Verge</a></li>
<li><a href="https://www.cnn.com/2026/10/21/tech/ai-detectors-pangram-literary-prizes-cec">Pangram wants to save literature from AI slop. Literature has ...</a></li>
<li><a href="https://www.cbc.ca/news/canada/ai-scandals-pangram-publishing-9.7441826">AI detection tools like Pangram are blowing up the publishing ...</a></li>
<li><a href="https://hub.stabilarity.com/human-ai-co-authorship-impact-on-research-quality-citation-rates-and-retraction-analysis/">Human- AI Co- Authorship Impact on Research... - Stabilarity Hub</a></li>

</ul>
</details>

**标签**: `#generative-ai`, `#ai-assisted-writing`, `#publishing`, `#content-authentication`, `#media-trust`

---

<a id="item-tech-news-11"></a>
### [The AI race to where?](https://www.theverge.com/ai-artificial-intelligence/1061012/ai-race-rush-openai-anthropic-win) ⭐️ 6.0/10

An examination of where the AI race is heading and the costs of pursuing AI development at maximum speed.

rss · The Verge · 12月28日 12:00

**标签**: `#AI industry`, `#AI safety`, `#compute economics`, `#AI development`

---

<a id="item-tech-news-12"></a>
### [PlayStation 隐私政策更新，开放 AI 训练用途](https://news.google.com/rss/articles/CBMi9gFBVV95cUxPYm9xTDVhYTg0Mm9VZEVva3ExWU5yLUt3RVRNd3hKV3h4djUyRnFMZXM3MlBEd0tHV01iZVE0OTFuOFhmcmZ4Nm10WGZ0Zm5TdlVlS2owVW5BQXM4emVKRVA2d3E5WFhDQ0FDeDFlN3JuMTN0eVpfYmFJc05IVFZ6a3FFSm9IWkNRNHJkVmV3eGxaWDlhMnNOOGROOGh0UzNJZFkxRk9rTmlZV0FxWDV4aEdTWG1sT21hZkVHYzhEU2VGZnp1enpDaF9jUXZuYzJZaXEzUlktZ0Y5ZEJyRW10RkRQbEZBYUc4a2xiQ3NwZEUzeXdzZmc?oc=5) ⭐️ 6.0/10

Kotaku 报道称，索尼更新了 PlayStation 隐私政策，允许将相关用户数据用于 AI 的“开发和训练”。报道标题强调这项许可具有追溯性，并称用户似乎无法选择退出；Google News 收录的 Polygon 标题也将此次调整描述为用户数据现在可以用于训练 AI。现有材料仅包含标题，未提供政策原文、适用数据范围、处理主体、退出机制或法律依据，因此无法确认授权边界及实际执行方式。

google\_news · Kotaku · 12月28日 15:00

**「背景」** PlayStation 隐私政策用于说明平台如何收集、使用和保护用户数据，而涉及 AI 训练时，用户通常会关注哪些数据会被利用、是否用于模型开发，以及能否拒绝或撤回授权。现有报道将此次变化描述为“悄悄”修改和追溯性许可，但没有提供政策版本、生效日期或新旧条款对照。

**「潜在影响」** 如果报道内容准确，PlayStation 用户的数据可能在其无法退出的情况下被用于 AI 开发与训练，从而削弱用户对平台数据用途的控制和预期。不过，由于缺少具体条款与实施信息，目前无法确认涉及哪些账户和数据类型，也无法判断是否已经开展相关训练。

**标签**: `#AI training`, `#data privacy`, `#PlayStation`, `#user consent`, `#platform governance`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 的 vLLM-Omni Day-0 部署](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482.26B 参数联合视频—立体声音频扩散模型；咖啡馆样例每轮去噪含 226,800 个视频 token 和 431 个音频 token，跨模态稠密注意力与超大专家权重共同构成多 GPU 瓶颈。

**「方案」** 作者把 36 层 MHL MoE 的 16 个路由头按卡分片，每头从 256 个专家选 top-8；8 路 Ulysses 下每卡持有 2 头及其 512 个专家，两次 all-to-all 完成本地路由、归约和回传，通信量不随每 token 激活的 128 个专家膨胀。FlashInfer 按专家批处理；在 8×B300 测试中，路由专家由 BF16 换成 NVFP4 后，峰值显存从 173.42 降至 89.41 GiB，耗时仅 113.36→111.58 秒，但 RGB 误差升至 7.23，音频与口型同步未评估。Sol-Attn 以块摘要近似远距视频交互，同时保持音频、文本和参考块稠密；93,795-token 算子测试比 FlashAttention-2 快 3.55×/3.31×，但真实 H100 流程仍会等待未完成的权重预取，说明算子收益不能脱离卸载流水线判断。常驻层数也有权衡：B200 从 8 层增至 22 层后，每步权重流量下降 43.6%，计算仅快 0.9%，每卡初始复制却多 608.7 ms；作者因此组合常驻、预取与通信重叠，而非依赖单项优化。优化后的 8×B300 三个 10 秒任务均值从 131.12 降至 120.57 秒（8.0%），4×B300 从 306.87 降至 246.03 秒（19.8%）；但不同卡数也改变布局，且部分测试仅运行一次，音频质量和结果可重复性仍未知。

**「启示」** 核心结论是，MAGI-2 的 Day-0 支持提供了一条以 MoE 分片、低比特权重、稀疏注意力和分层卸载协作为中心的服务路径，证明其工程可行，却尚不足以支撑普遍性能优势。

**标签**: `#MoE inference`, `#multimodal diffusion`, `#expert parallelism`, `#quantization`, `#vLLM-Omni`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0 的高性能异步强化学习训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** vime v0.4.0 聚焦大规模强化学习训练中的 rollout 调度、权重同步、生成延迟与故障恢复，并尝试以统一流程覆盖 NVIDIA CUDA、Ascend NPU 和 AMD ROCm。

**「方案」** 作者将 rollout 请求调度、评分和过滤分散到 Ray 多节点，由全局调度器拼接已完成样本组；配合 PipelineRL 在权重更新时保留请求状态与 KV cache，在 2×16 NPU、全局批大小 256 和 16K 响应上限的 Qwen3.5-35B-A3B GRPO 测试中，单步 rollout 从 451.65 秒降至 383.24 秒，吞吐提升 19.22%。针对全量权重传输的浪费，vime 逐位比较各分片，仅发送变化值及索引；作者报告 Qwen3-30B-A3B 的 Sparse NCCL 平均载荷从 56.87 GiB 降至 0.38 GiB，同步时间从 31.63 秒降至 12.58 秒，但当前稀疏更新尚未打包。生成侧则让 EAGLE3 和 DSpark 草稿模型复用 Actor 算力在线训练，并热更新至运行中的 vLLM；在 8×GPU、30 轮 GRPO 测试中，DSpark 将平均 rollout 时间从 93.1 秒降至 46.0 秒，使完整训练步加速 1.21 倍，EAGLE3 分别达到 51.0 秒和 1.13 倍。可靠性方面，Weight Checker 用校验和定位初始同步错误，Trace Replay 固定前缀以寻找首个概率分歧，并支持请求级中止续跑、引擎重启及检查点回滚。该版本还加入原生 Ascend 支持，并修复 ROCm 共置部署问题。

**「启示」** 作者的核心论点是，异步 rollout、稀疏增量同步与在线投机解码需要协同，才能同时改善强化学习训练的吞吐和容错；不过现有收益主要由发布方给出的有限基准支撑。

**标签**: `#reinforcement learning systems`, `#asynchronous rollout`, `#speculative decoding`, `#weight synchronization`, `#vLLM`

---