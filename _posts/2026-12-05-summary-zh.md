---
layout: default
title: "Horizon Summary: 2026-12-05 (ZH)"
date: 2026-12-05
lang: zh
---

> 从 117 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [sgl-project/sglang released v1.0.0](#item-tech-news-1) ⭐️ 8.0/10
2. [衡量前沿模型能力并为 AI 发展限速](#item-tech-news-2) ⭐️ 8.0/10
3. [Chrome 将于 2027 年 3 月停止信任 P-256 证书链](#item-tech-news-3) ⭐️ 8.0/10
4. [AI 是否重拾 NSA 据称知晓的椭圆曲线攻击](#item-tech-news-4) ⭐️ 7.0/10
5. [加州 2027 年起保障真人客服请求权](#item-tech-news-5) ⭐️ 7.0/10
6. [Robot dogs and drones win DARPA&\#x27;s disaster triage challenge](#item-tech-news-6) ⭐️ 7.0/10
7. [台积电拟追加千亿美元建设亚利桑那州第五座晶圆厂](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenEMR 漏洞披露一天后遭攻击，应尽快升级](#item-tech-news-8) ⭐️ 7.0/10
9. [微软 365 钓鱼者注册设备实现持久驻留](#item-tech-news-9) ⭐️ 7.0/10
10. [欧洲警方破解犯罪洗钱平台并四人被捕](#item-tech-news-10) ⭐️ 7.0/10
11. [Datasette Lite 在浏览器中运行 Datasette](#item-tech-news-11) ⭐️ 6.0/10
12. [黄仁勋改口承认 GPU 走私风险](#item-tech-news-12) ⭐️ 6.0/10
13. [ESA 拟启动欧洲自主载人航天计划](#item-tech-news-13) ⭐️ 6.0/10
14. [Ash 将 π0.5 视觉语言动作模型压缩至边缘设备](#item-tech-news-14) ⭐️ 6.0/10
15. [Anthropic 报告解析 AI 支持生物武器研发的潜在滥用](#item-tech-news-15) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [sgl-project/sglang released v1.0.0](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) ⭐️ 8.0/10

SGLang 1.0 introduces breaking cleanup, stricter validation, a new router and Rust serving frontend, and reported improvements in GPU throughput and first-token latency.

github · Fridge003 · 12月4日 22:25

**标签**: `#sglang`, `#llm-serving`, `#rust`, `#open-source`, `#major-release`

---

<a id="item-tech-news-2"></a>
### [衡量前沿模型能力并为 AI 发展限速](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) ⭐️ 8.0/10

Anthropic 提出一套衡量前沿模型能力并结合训练计算量评估 AI 发展速度的框架，主张以可比较的数据支持实验室之间共享的“限速”标准。该框架围绕模型能力、预训练损失或困惑度以及训练算力等指标展开，而非仅依赖公开能力榜单。文中举例称，Anthropic 当年发布的多款 Claude 模型——包括一些达到能力前沿的版本——训练计算量低于 1e26 FLOP，部分模型明显低于这一数字。这仍是一项研究与政策提议，尚未证明这些指标能够准确预测模型能力，也未表明统一的节奏管控机制已经实施。

hackernews · georgehill · 12月4日 19:32 · [社区讨论](https://news.ycombinator.com/item?id=50765700)

**「前沿模型能力的量化尺度」** 预训练损失及其派生的困惑度用于衡量模型在给定语料上预测下一个词元的平均难度；数值越低通常表示拟合越好，但这并不等同于通用智能或真实任务能力。训练计算量（通常以 FLOP 估算）则反映训练投入，两者可作为讨论前沿模型能力边界与发展节奏的量化尺度；Anthropic 的文章是在回应 OpenAI 公布模型困惑度并讨论以损失作为发展“限速器”之后，公布 Claude 的预训练损失曲线，同时指出单靠损失衡量能力的局限。

**「影响」** Anthropic 公开预训练损失曲线并探讨其作为前沿模型能力指标后，实验室、开发者与监管者若采用一致的困惑度和训练算力口径，就能更准确地比较能力进展并评估是否需要调整 AI 开发节奏；但目前这只是测量与治理提案，尚不能证明预训练损失等同于通用能力或能形成有效的“限速”。

**「社区讨论」** 评论者将其视为对 OpenAI 早先提出以预训练损失或困惑度衡量通用智能并限制模型能力的完整回应，并称两家主要实验室与 Microsoft AI 已公布相关数据、表达采用共同“限速”标准的意愿，Google、Meta 和 xAI 是否跟进受到关注。支持者赞赏内部数据公开，甚至主张监管机构强制披露以维持竞争；质疑者则指出，AI 生成代码不断混入训练集会机械性压低困惑度，使该指标可能失真，而是否应借此限制 AI 发展速度仍存在分歧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/research/measuring-capabilities-pacing-frontier">Measuring model capabilities for pacing the frontier \ Anthropic</a></li>
<li><a href="https://brutalist.report/">The day&#x27;s headlines delivered to you without bullshit.</a></li>
<li><a href="https://www.anthropic.com/research/measuring-capabilities-pacing-frontier">Measuring model capabilities for pacing the frontier \ Anthropic</a></li>
<li><a href="https://news.ycombinator.com/item?id=50765700">Measuring model capabilities for pacing the frontier | Hacker News</a></li>

</ul>
</details>

**标签**: `#frontier AI measurement`, `#AI pacing`, `#model evaluation`, `#training compute`, `#AI policy`

---

<a id="item-tech-news-3"></a>
### [Chrome 将于 2027 年 3 月停止信任 P-256 证书链](https://arstechnica.com/security/2026/12/chrome-will-stop-trusting-popular-https-certificates-in-march/) ⭐️ 8.0/10

Google 宣布，Chrome 将从 2027 年 3 月 15 日起停止信任由采用 ECDSA P-256 密钥的证书颁发机构（CA）签发或包含此类 CA 的 HTTPS 证书链，此后仍依赖相关链路的网站将显示全页安全警告。Google 建议使用 P-256 的 CA 尽快签发符合美国商业国家安全算法套件（CNSA） 1.0 的新密钥，网站运营者也应迁移服务器密钥，并可采用混合 ML-KEM 密钥交换方案以应对未来的量子攻击，但此次信任调整所针对的实际风险目前仍不清楚。调整范围可能较大：据 Google 估算，2026 年 11 月新签发的 TLS 证书中有 27.5% 由使用 P-256 密钥的颁发 CA 直接签名，Google 已联系所有依赖 P-256 的相关机构。与此同时，Chrome 正继续推进 Merkle Tree Certificates（MTC）信任模型，并于 2 月宣布支持；Mozilla 同日表示，因美国国家安全局建议尽快迁移后量子密码，Firefox 在无法使用混合后量子方案时将优先选择 P-384 而非 P-256。

rss · Ars Technica · 12月4日 20:09

**「HTTPS 信任链与 P-256 背景」** HTTPS 信任链由网站服务器证书及沿途签发证书的证书颁发机构（CA）组成，浏览器通过预装的根 CA 公钥逐级验证这些签名。ECDSA P-256（secp256r1）是一种常见的椭圆曲线签名算法；此次变更针对的是证书链中的 P-256 CA 密钥，而网站自身使用的服务器密钥属于另一个需要单独迁移的层级。传统公钥密码体系因潜在量子计算威胁而推动后量子迁移，但现有证据并未表明 P-256 已被攻破，因此 Chrome 的决定属于认证链兼容性和抗量子迁移安排，而非针对已发生破解的紧急封锁。

**「影响」** 2026 年 11 月新签发的 TLS 证书中，估计有 27.5%由使用 P-256 密钥的 CA 直接签名；自 2027 年 3 月 15 日起，仍依赖此类证书链的 HTTPS 站点将在 Chrome 中触发全页警告，站点运营者需及时换发采用符合 CNSA 1.0 密钥的证书，CA 也需迁移根密钥。具体安全风险目前仍不明确，而将服务器密钥移出 P-256 并采用混合 ML-KEM 密钥交换目前只是 Google 的强烈建议，并非证书链信任截止条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>
<li>Chrome Root Program Policy v1.8: Full 2026-2027 Timeline</li>
<li>What Is a Dual-Use Certificate, and How to Know if Chrome Will Reject ...</li>

</ul>
</details>

**标签**: `#Chrome`, `#TLS`, `#PKI`, `#ECDSA P-256`, `#certificate authorities`

---

<a id="item-tech-news-4"></a>
### [AI 是否重拾 NSA 据称知晓的椭圆曲线攻击](https://an.dywa.ng/ecc.html) ⭐️ 7.0/10

一篇独立博客调查 AI 是否重新发现了一种与椭圆曲线攻击有关的密码分析技术，并据此提出 NSA 是否早在 2015 年便已知晓该方法的疑问。文章把 NSA 的联系明确保留为待证实问题，现有材料既非官方披露，也不足以证明 AI 所得成果与 NSA 能力之间存在联系。讨论中引用 Alfred Menezes 的推测：若某类算法能把攻击成本降至约\(2^N\)^\(1/3\)，256 位椭圆曲线对高算力国家可能不再安全，而 384 位曲线仍可能保持可接受强度。评论还指出，Daniel J. Bernstein 与 Lange 早已发表过相近思路，因此“AI 重新发现”并不等于技术新颖，更不能单独佐证 NSA 长期保密的突破。

hackernews · cbeuw · 12月4日 16:00 · [社区讨论](https://news.ycombinator.com/item?id=50762585)

**「背景」** 椭圆曲线密码学（ECC）的安全性通常建立在椭圆曲线离散对数等计算难题上，但结构性问题可能使特定曲线比通用算法估计的强度更弱。差分密码分析通过研究密文或中间状态差分来寻找规律；它曾被 NSA 等机构掌握而未公开，后来 NSA 要求调整 DES 的 S 盒以提高抵抗能力并缩短密钥长度，这说明突破性密码分析方法在公开文献之外可能早已被掌握。因而，AI 找到相关方法究竟算“重新发现”、是否构成真正的新攻击，以及它对不同参数曲线的影响有多大，必须与攻击复杂度和既有研究分别比较。

**「对椭圆曲线安全性的潜在影响」** 如果针对椭圆曲线的 2^\(N/3\) 攻击确实可行，P-256 等 256 位曲线的有效安全强度将从通常所称的 128 位降至约 85 位，使美国或中国等资源富集机构有可能在可接受成本内实施攻击，而 P-384 等 384 位曲线仍可维持约 128 位安全强度。不过，这目前只是待证假说，不能据此认定 NSA 自 2015 年起便掌握该攻击或现有部署已经失守。

**「社区质疑」** 部分评论者认为，NSA 若只是把公开行业标准（如 AES-128 和 P-256）提升一档作为更高密级要求，并不足以显示其掌握了异常强大的秘密攻击能力。另一组评论则强调，LLM 能否复现甚至超越所有人类数学成果高度依赖公开文献、形式化验证和 Lean 自我对弈，不能仅凭破解一个密码学问题作广泛断言。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://an.dywa.ng/ecc.html">Did AI rediscover a cryptographic attack NSA had known since ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50762585">Did AI rediscover a cryptographic attack NSA had known since ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50762585">Did AI rediscover a cryptographic attack NSA had known since 2015 ?</a></li>
<li><a href="https://an.dywa.ng/ecc.html">Did AI rediscover a cryptographic attack NSA had known since 2015 ?</a></li>

</ul>
</details>

**标签**: `#applied cryptography`, `#elliptic curves`, `#AI-assisted cryptanalysis`, `#cryptographic security`

---

<a id="item-tech-news-5"></a>
### [加州 2027 年起保障真人客服请求权](https://arstechnica.com/tech-policy/2026/12/california-to-chatbot-weary-customers-starting-in-2027-you-can-demand-a-human-agent/) ⭐️ 7.0/10

美国加州一项已签署的法律将于 2027 年 1 月 1 日起生效：适用的大型企业必须允许加州消费者绕过纯 AI 客服系统并要求真人客服，企业年营收门槛为至少 5 亿美元。消费者提出请求后，企业须在 15 分钟内提供真人客服，否则应在一个工作日内安排服务；企业还不得将客服聊天机器人宣称为真人，并须醒目标明其“由人工智能生成”。该法由即将卸任的州长加文·纽森（Gavin Newsom）于 9 月下旬签署，由洛杉矶西区众议员 Rick Chavez Zbur 提出，后者称民众普遍抱怨无法通过客服平台联系真人。其影响限于符合营收门槛并在加州经营的企业，并非所有使用聊天机器人的公司都须遵守。

rss · Ars Technica · 12月4日 22:52

**「监管背景」** 该法案针对客服聊天机器人可能导致消费者无法确认真人身份或难以转接人工客服的问题，将人工客服请求和人工智能身份披露纳入消费者保护要求。相关义务自 2027 年 1 月 1 日起适用于在加州经营、年收入至少 5 亿美元的大型公司。

**「实际影响」** 符合条件的企业需要为客服机器人披露、人工转接流程和真人坐席容量做好准备，以满足 2027 年 1 月 1 日起生效的响应时限要求。

**标签**: `#AI regulation`, `#customer-service chatbots`, `#human-agent access`, `#AI disclosure`, `#California`

---

<a id="item-tech-news-6"></a>
### [Robot dogs and drones win DARPA&\#x27;s disaster triage challenge](https://arstechnica.com/science/2026/12/robot-dogs-and-drones-win-darpas-disaster-triage-challenge/) ⭐️ 7.0/10

A University of Maryland team won DARPA’s $1.5 million Triage Challenge by pairing custom drones with three Boston Dynamics Spot robot dogs to help medics identify and prioritize disaster casualties.

rss · Ars Technica · 12月4日 17:37

**标签**: `#robotics`, `#DARPA`, `#disaster response`, `#drones`, `#medical triage`

---

<a id="item-tech-news-7"></a>
### [台积电拟追加千亿美元建设亚利桑那州第五座晶圆厂](https://techcrunch.com/2026/12/04/tsmc-adds-100b-to-arizona-factory-because-everyone-is-thirsty-for-chips/) ⭐️ 7.0/10

据 CNBC 和美联社报道，台积电计划在亚利桑那州追加 1000 亿美元投资，并于 12 月 4 日在凤凰城为当地第五座芯片制造设施举行破土动工仪式。美国总统唐纳德·特朗普与苹果前 CEO 蒂姆·库克、AMD CEO 苏姿华、博通 CEO 陈福阳和高通 CEO 克里斯蒂亚诺·阿蒙等科技业高管出席仪式。扩建将扩大台积电在美国的芯片制造能力，并推动半导体供应链进一步向区域化布局发展；不过，现有报道摘要尚未披露新增产能、投产时间、制程节点及投资分期等关键执行细节。

rss · TechCrunch · 12月4日 22:07

**「台积电美国扩产背景」** 台积电是全球最大的晶圆代工制造商，2020 年选定亚利桑那州凤凰城建设其首座美国晶圆厂，并最初承诺投资 120 亿美元；此次第五座亚利桑那工厂动工，报道所称的新增 1000 亿美元投资将进一步扩大其美国制造业务。扩产背景之一是人工智能驱动的芯片需求激增，同时美国本土先进半导体制造能力的增加也关系到供应链地域布局。

**「扩产重塑芯片供应链」** 对依赖芯片的 AI 基础设施和科技供应链企业，TSMC 亚利桑那项目总规划投资增至 2650 亿美元并开建第五座晶圆厂，未来可能扩大美国本土制造供给并增强供应链韧性；但现有信息未披露新增产能和投产时间，短期供给改善幅度仍不确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/economy/2026/12/4/trump-joins-tsmc-groundbreaking-for-arizona-chip-campus">Trump joins TSMC groundbreaking for Arizona chip... | Al Jazeera</a></li>
<li><a href="https://finance.yahoo.com/technology/articles/tsmc-global-race-fill-semiconductor-081500653.html">TSMC and the Global Race to Fill Semiconductor Jobs</a></li>
<li><a href="https://www.enr.com/articles/63349-tsmc-arizona-megaproject-grows-to-265-billion">TSMC Arizona Megaproject Grows to $265 Billion</a></li>
<li><a href="https://www.azfamily.com/2026/07/27/tsmc-adds-100b-arizona-plans-leaders-call-it-chipmaking-gold-rush/">TSMC adds $100B to Arizona plans as leaders call it a ...</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#chip fabrication`, `#TSMC`, `#capital investment`, `#Arizona`

---

<a id="item-tech-news-8"></a>
### [OpenEMR 漏洞披露一天后遭攻击，应尽快升级](https://www.theregister.com/security/2026/12/04/attackers-batter-open-source-medical-record-system-a-day-after-bugs-disclosed/5314810) ⭐️ 7.0/10

据《The Register》2026 年 12 月 4 日报道，攻击者在 OpenEMR 安全漏洞披露仅一天后便对这一开源医疗记录系统发起攻击。OpenEMR 用户被敦促尽快安装最新的修复版本，以应对相关漏洞风险。现有材料未披露漏洞编号、严重程度、受影响版本、攻击规模或入侵证据，因此尚难判断具体影响范围。该事件表明，及时更新对于使用 OpenEMR 存储和处理医疗记录的机构尤为重要。

rss · The Register · 12月4日 21:50

**「背景」** OpenEMR 是一套开源电子健康记录系统，并支持使用 FHIR 标准接口交换医疗数据，因此身份认证、OAuth 权限范围和授权隔离缺陷可能造成跨用户或系统级访问。此次披露的问题包括影响 OpenEMR 8.4.0 之前版本的 OAuth 权限范围规范化与隔离缺陷，以及影响 8.3.0 之前版本、CVSS 评分为 8.8 的经典文档控制器缺失授权漏洞。漏洞公开后，攻击者据称在 24 小时内便开始利用其中多个漏洞，留给部署者升级修补的时间很短。

**「用户影响」** 据报道，漏洞披露次日已有针对 OpenEMR 的攻击活动；由于 8.3.0 之前版本包含一个 CVSS 8.8 的缺失授权漏洞，低权限已认证用户可重新归类其他患者的文档，相关医疗机构应立即升级至已修复版本，但现有信息不足以确认攻击者实际利用了哪些漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://threatlab.ir/vulnerabilities/CVE-2026-126473/">CVE- 2026 -126473 | آسیبپذیری | ThreatLab</a></li>
<li><a href="https://www.bleepingcomputer.com/">BleepingComputer | Cybersecurity, Technology News and Support</a></li>
<li><a href="https://www.strix.ai/cve/CVE-2026-124486">CVE- 2026 -124486: Openemr Missing Authorization (CVSS 8.8)</a></li>
<li><a href="https://www.strix.ai/cve/CVE-2026-124486">CVE- 2026 -124486: Openemr Missing Authorization (CVSS 8.8)</a></li>

</ul>
</details>

**标签**: `#OpenEMR`, `#security vulnerabilities`, `#healthcare software`, `#open source`

---

<a id="item-tech-news-9"></a>
### [微软 365 钓鱼者注册设备实现持久驻留](https://www.theregister.com/security/2026/12/04/microsoft-365-phishers-make-themselves-at-home-in-hundreds-of-corporate-networks/5314595) ⭐️ 7.0/10

据《The Register》报道，攻击者可在受害者的 Microsoft 365 环境中注册自己的 Entra ID 设备，从而维持对账号或租户的访问。报道指出，仅重置密码不足以驱逐这些已注册设备，反映出身份安全处置流程中的持久化缺口。标题将影响范围描述为数百个企业网络，但现有摘录未提供具体数量、攻击活动名称、时间线或入侵证据。

rss · The Register · 12月4日 14:01

**「背景」** Microsoft Entra ID 是 Microsoft 365 环境的身份与设备管理目录，允许组织注册受信任设备；攻击者通过设备代码钓鱼取得会话令牌后，可借此注册设备以维持访问。此类设备注册独立于用户密码，因此重置密码通常不会自动移除攻击者添加的设备。Huntress 在 2026 年 11 月观察到 326 个身份涉及此类恶意注册，影响 305 家组织。

**「实际影响」** 对于遭设备代码钓鱼入侵的 Microsoft 365 组织，仅重置密码无法驱逐已注册恶意设备的攻击者，他们可能继续访问 OneDrive、SharePoint 和 Exchange，因此事件响应还需识别并撤销这些 Entra ID 设备注册。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theregister.com/security/2026/12/04/microsoft-365-phishers-make-themselves-at-home-in-hundreds-of-corporate-networks/5314595">Microsoft 365 phishers make themselves at home in hundreds of ...</a></li>
<li><a href="https://www.huntress.com/blog/device-code-phishing-m365-registrations">M365 Device Code Phishing Campaign Leads to Hundreds of Rogue ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/">Device-code phishing campaign plants rogue devices in 305 ...</a></li>
<li><a href="https://www.theregister.com/security/2026/12/04/microsoft-365-phishers-make-themselves-at-home-in-hundreds-of-corporate-networks/5314595">Microsoft 365 phishers make themselves at home in hundreds of ...</a></li>
<li><a href="https://www.csoonline.com/article/4256610/microsoft-365-attackers-are-bypassing-password-resets-by-registering-their-own-rogue-devices.html">Microsoft 365 attackers are bypassing password resets by ...</a></li>
<li><a href="https://www.huntress.com/blog/device-code-phishing-m365-registrations">M365 Device Code Phishing Campaign Leads to Hundreds of Rogue ...</a></li>

</ul>
</details>

**标签**: `#Microsoft 365`, `#Entra ID`, `#phishing`, `#identity security`, `#device persistence`

---

<a id="item-tech-news-10"></a>
### [欧洲警方破解犯罪洗钱平台并四人被捕](https://www.theregister.com/security/2026/12/04/eurocops-crack-cash-cleaning-platform-used-by-conti-trickbot-arrest-4/5314622) ⭐️ 7.0/10

据报道，欧洲执法机构破解了由俄罗斯语使用者运营的 SEVA 洗钱平台，该平台被指与 Conti 和 Trickbot 犯罪团伙有关联。执法部门借此捣毁了这套为犯罪收益提供资金清洗服务的网络，并逮捕四名嫌疑人。SEVA 据称处理了价值数十亿美元的犯罪交易，显示其可能已成为大规模 cybercrime 基础设施的一部分。报道未披露平台破解方式、具体运营规模或调查细节，相关金额仍有待进一步证实。

rss · The Register · 12月4日 12:29

**「背景」** 报道将 SEVA 描述为面向俄语犯罪团伙的“现金清洗”服务，即用于隐匿赃款来源并转移或变现犯罪收益的基础设施；Conti 和 Trickbot 被指使用该平台，而非这两个恶意软件本身就是该平台。此案可置于欧洲执法部门此前针对 Sky ECC、EncroChat 等加密犯罪通信平台采取行动的背景中，相关讨论认为 SEVA 的基础设施在技术上比前述平台更复杂。

**「影响」** SEVA 加密货币洗钱服务被关闭、四人被捕，并查获约 1200 万条消息及冻结逾 2.7 亿欧元，直接削弱了 Conti、Trickbot 等团伙曾依赖的资金清洗通道，也为后续追踪涉案资金提供了更多证据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wilderssecurity.com/threads/eurocops-take-down-secure-criminal-chat-system-known-as-matrix.455617/">Eurocops take down &#x27;secure&#x27; criminal chat... | Wilders Security Forums</a></li>
<li><a href="https://www.theregister.com/security/2026/12/04/eurocops-crack-cash-cleaning-platform-used-by-conti-trickbot-arrest-4/5314622">Eurocops crack cash-cleaning platform used by Conti, Trickbot ...</a></li>
<li><a href="https://cypro.co.uk/insights/cyber-bulletins/seva-takedown-disrupts-crypto-laundering-network/">SEVA Takedown Hits Crypto Laundering | CyPro</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#cybercrime`, `#malware`, `#money laundering`, `#law enforcement`

---

<a id="item-tech-news-11"></a>
### [Datasette Lite 在浏览器中运行 Datasette](https://simonwillison.net/2026/Dec/4/datasette-lite/) ⭐️ 6.0/10

Simon Willison 在 Datasette Advent Day 4 介绍了 Datasette Lite，它通过 WebAssembly 和 Pyodide，让服务端 Python Web 应用 Datasette 完全在浏览器中运行。项目演示加载了 2019 年松鼠普查数据，并提供可按毛色等字段分面筛选的交互式地图。这种方式为无需单独部署后端服务的数据探索提供了更轻量的技术路径；当前发布内容主要是视频介绍，更完整的支持选项记录在项目文档中。

rss · Simon Willison · 12月4日 23:34

**「背景」** Datasette 是一款以 Python 构建的服务器端 Web 应用，用于通过浏览器浏览和探索结构化数据。Datasette Lite 将完整的 Datasette 应用运行于浏览器中：Pyodide 提供编译为 WebAssembly 的 Python 版本，界面与路由运行在主线程，Python 和 Datasette 引擎则运行在 Web Worker 中。该方案可用于快速建立预览环境、演示功能及复现缺陷，其原理也可能适用于其他 Python 应用。

**「实际影响」** 数据探索者无需部署或运行 Python 服务器，即可在浏览器中交互式浏览和筛选数据集，开发者也能更方便地分发基于 Datasette 的纯客户端应用；但其可移植性受 Pyodide 支持范围约束，尤其是依赖 PyPI wheel 的纯 Python 包。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/17/datasette-lite/">Running the full server-side Datasette Python app in the ...</a></li>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/datasette-lite: Datasette running in your ...</a></li>
<li><a href="https://deepwiki.com/simonw/datasette-lite/1.2-architecture-overview">Architecture Overview | simonw/datasette-lite | DeepWiki</a></li>
<li><a href="https://pyodide.org/en/stable/index.html">Pyodide — Version 314.0.8</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#WebAssembly`, `#Pyodide`, `#Python`, `#Data Exploration`

---

<a id="item-tech-news-12"></a>
### [黄仁勋改口承认 GPU 走私风险](https://newsletter.semianalysis.com/p/no-red-flags-jensen-is-back-but-things) ⭐️ 6.0/10

在一次长达三小时的美国参议院银行、住房和城市事务委员会听证会上，NVIDIA 首席执行官黄仁勋为其继续担任 CEO 辩护，称自己的领导不会给美国国家安全带来风险；参议员则指控他在芯片转移问题上自相矛盾，并提醒他可能因作伪证而受罚。最关键的变化是，黄仁勋不再坚持 NVIDIA 没有发现芯片转移的证据，而是表示“遗憾地”相信装有 NVIDIA 芯片的计算机正被走私到中国，并将其归因于跨越计算机制造商、云服务商和数据中心的复杂供应链中的泄漏点。他称，即使 NVIDIA 完全遵守出口管制，也需要与美国政府合作，才能在整个多层供应链上实现国家安全目标。关于 Megaspeed，黄仁勋称 NVIDIA 现场检查时发现可疑的未开封盒，而该公司不愿让调查人员检查；NVIDIA 随后将其列入禁售名单，但现有材料没有显示这等同于司法上的走私认定。Ars 复核 Tech Policy Press 提供的轻度编辑听证文字记录后称，黄仁勋在回答尖锐问题时至少 10 次似乎出现卡顿，但这只是对证词表现的人工观察，而非作伪证认定；摘录也没有提供标题所称 BIS IFR 或后续立法的具体条款及其对 GPU 供应的影响。

rss · Semianalysis · 12月4日 22:19

**「背景：供应链转移与出口管制」** 英伟达通常先向电脑和服务器厂商销售 GPU，产品随后进入数据中心或云平台；这种多层供应链使出口受限芯片可能被第三方转售、走私或经远程算力安排转移至中国。相关争议的核心是英伟达芯片的“转移”，即芯片或搭载芯片的设备规避美国出口管制并最终流入受限市场。美国参议院银行、住房和城市事务委员会的听证主要围绕这种转移路径展开；黄仁勋此前称公司没有发现芯片被转移的证据，但在此次作证时改为表示相信确有搭载其芯片的计算机被走私，并称 Megaspeed 因拒绝接受对其可疑未拆封包装盒的检查而被列入禁售名单。

**「具体影响」** 黄仁勋公开承认确有搭载英伟达芯片的电脑被走私至中国，使英伟达及其下游整机厂、分销商和云服务商面临更严格的出口管制审查与合规压力，Megaspeed 等涉事渠道尤其可能成为监管重点。现有材料尚未涉及新的制裁或具体执法措施，因此尚不能断言中国市场的英伟达 GPU 供应会进一步减少。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/03/nvidia-ceo-jensen-huangs-credibility-takes-a-beating-in-the-senate/">Nvidia CEO Jensen Huang ’s credibility takes a beating in the Senate</a></li>
<li><a href="https://www.ft.com/content/efe15b29-ac21-474b-aa6a-9f64c636a450?syn-25a6b1a6=1">Jensen Huang admits Nvidia chips were smuggled into China</a></li>
<li><a href="https://www.investing.com/news/economy-news/analysisunder-fire-in-washington-nvidias-huang-finds-sympathy-in-china-5066649">Analysis-Under fire in Washington, Nvidia ’s Huang finds sympathy in...</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#GPU export controls`, `#NVIDIA`, `#U.S.-China technology policy`

---

<a id="item-tech-news-13"></a>
### [ESA 拟启动欧洲自主载人航天计划](https://arstechnica.com/space/2026/12/the-european-space-agency-is-seeking-its-own-human-spaceflight-program/) ⭐️ 6.0/10

欧洲空间局（ESA）将在罗马召集来自 23 个成员国的政府部长，并于 12 月 15 日请求批准将预算中的 1 亿欧元（约 1.08 亿美元）转用于未来欧洲载人飞行器的研究与早期技术开发。ESA 还将请求把同额资金转入机器人月球着陆器公私合作项目，并另将 6000 万欧元（约 6500 万美元）划入为 NASA“猎户座”飞船月球任务制造更多服务舱的账户。ESA 称这 1 亿欧元只是预计耗资约 100 亿美元、持续 10 年的欧洲载人计划的首笔资金，目标是到 2036 年前具备从欧洲发射欧洲宇航员的能力。目前该方案仍处于部长审批和前期研究阶段，尚无获批的飞行器设计、完整时间表或完整项目方案。

rss · Ars Technica · 12月4日 18:27

**「背景」** ESA 长期以来依靠 NASA 等国际伙伴将欧洲宇航员送入太空，其中 NASA 通常以欧洲向国际空间站提供资金作为交换。国际空间站计划在 2030 年后退役，并由一个或多个美国所有的商业空间站接替，届时 ESA 必须自行安排宇航员搭乘。SpaceX 还计划在本十年末退役“载人龙”飞船，而 NASA、ESA 及其他国际机构目前依赖该系统运送宇航员。

**「影响」** 部长批准将是 ESA 把自主载人航天目标转化为实际技术开发的门槛，但欧洲能否在 2036 年前实现本土发射仍取决于后续设计、融资和研制。

**标签**: `#European Space Agency`, `#human spaceflight`, `#spacecraft development`, `#lunar exploration`, `#space policy`

---

<a id="item-tech-news-14"></a>
### [Ash 将 π0.5 视觉语言动作模型压缩至边缘设备](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model) ⭐️ 6.0/10

Multiverse Computing 将 CompactifAI 技术公开应用于 Physical Intelligence 的开源 π0.5 视觉—语言—动作模型，推出面向真实机器人数据的 Ash-Droid 和面向仿真桌面任务的 Ash-Libero；两者分别包含 1.51B 和 1.46B 参数，较原版 3.62B 减少 58.3% 和 59.7%。在团队自测中，Ash-Droid 的 MolmoSpaces 九项任务成功率为 30.8%，高于原版的 20.5%；其 NVIDIA RoboLab 120 项任务成功率为 41.8%，高于原版的 30.6%；Ash-Libero 的 LIBERO-PRO 成功率为 58.1%，高于原版的 53.7%，但文章指出 MolmoSpaces 的大部分提升来自训练数据而非压缩本身。通过 TensorRT，Ash 在 NVIDIA H200 上的延迟为 15.6–17.1 毫秒、峰值内存为 3.6–3.7 GB，在 RTX 5080 上分别为 24.2–25.7 毫秒和 3.3–3.4 GB；原版 π0.5 在采用全精度 PyTorch 与 TensorRT、JetPack 6.2.1 的 Jetson Orin Nano Super 8GB 上无法装入内存，而 Ash 可运行但延迟约为 221–230 毫秒。其处理流程包括张量网络分析、CompactifAI 压缩、以原模型为教师的“治愈”重训，以及针对模型弱项进行数据微调；不过基准结果来自团队自行运行，目前缺少独立验证。

rss · Hugging Face Blog · 12月4日 15:30

**「背景」** 视觉-语言-动作（VLA）模型以摄像头图像和文字指令为输入，并输出机器人动作序列。Physical Intelligence 发布的开源 π0.5 包含两种角色：DROID 版本使用多个实验室的真实机器人数据训练，LIBERO 版本则针对模拟桌面上的 40 项任务微调；Ash 分别从这两个检查点压缩而来。在机器人本地部署此类模型时，其计算与内存需求必须与控制器、感知和能源管理栈共存，而依赖云端推理还会引入网络延迟和断连风险。

**「影响」** 机器人开发者因而可在 Jetson Orin Nano Super 8GB 等边缘计算机上本地运行视觉—语言—动作模型，降低对云端连接的延迟和断线依赖。不过其 Jetson 推理延迟仍约为 221–230 毫秒，而 Raspberry Pi 5 8GB 的 INT8 测试约为 7.1 秒。

**标签**: `#physical-ai`, `#vision-language-action-models`, `#model-compression`, `#edge-inference`, `#robotics`

---

<a id="item-tech-news-15"></a>
### [Anthropic 报告解析 AI 支持生物武器研发的潜在滥用](https://news.google.com/rss/articles/CBMiuAFBVV95cUxQQUE0S2hIMU5aeXBiWWdkREVocEIydkNQZEtiVUtrMkpFbFRaV25kYXpfRWVodlllYVFSZlpCa1llRm5YOTlIQmJNMXU2bzVfQzE1eXV2dXFMVl9GUVowRTlLVWlRdzB4dWpENEMyLW5IR2tRVjhOX0htUjY0cy1xNDdxcEszdElGZURvdXdRRGtGZkVHMklaeUd3QXh5WFJBMWdoN0pnYkhLa0x6Sm9lVERCSUZ6c0lX?oc=5) ⭐️ 6.0/10

《Communications of the ACM》刊文介绍了一份 Anthropic 报告，该报告考察 AI 在可能被用于支持生物武器研发的滥用情形。当前公开材料仅提供文章标题与来源，未说明具体案例、技术发现、证据强度或涉及模型，也未提供评测方法与缓解措施。因此，这项报道凸显了 AI 安全与生物安保领域的重要风险议题，但尚不足以判断相关风险的实际规模、可行性或报告相对既有研究的创新性。

google\_news · Communications of the ACM · 12月4日 19:09

**「AI 生物安全风险背景」** 这里的“AI 生物误用”主要指利用人工智能辅助与生物武器研发相关的工作，从而降低技术门槛或放大安全风险；报道关注的是潜在滥用案例，而非声称 AI 已能独立完成武器开发。Anthropic 在 2026 年 9 月发布的威胁情报报告汇总了 2025 年 12 月至 2026 年 8 月间被阻断的案例，其中包括生物领域滥用，以及转售平台将遭拒绝的生物请求导向防护较弱模型的情况。

**「实际影响」** Anthropic 称已拦截多个疑似利用其模型支持生物武器开发的账户，说明模型提供商正在把这类高风险滥用转化为实际的封禁与安全管控措施。由于合法生物研究与恶意病原体研究存在双重用途，平台和研究机构仍需在阻断高风险行为的同时避免妨碍疫苗等正当研究。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/threat-intelligence-report-september-2026">Countering misuse of AI : September 2026 / Anthropic \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/threat-intelligence-report-september-2026">Countering misuse of AI : September 2026 / Anthropic \ Anthropic</a></li>
<li><a href="https://newscord.org/article/anthropic-says-it-intercepted-potential-biological-weapons-effort-involving-clau--Story_20260910_AnthropicSaysItInter9a618168">Anthropic Disrupted Five Claude Cases Linked to Biological ...</a></li>
<li><a href="https://www.nytimes.com/2026/09/10/us/politics/anthropic-ai-biological-weapons.html">Anthropic Says It Blocked Possible Efforts to Build Biological Weapons</a></li>
<li><a href="https://www.theguardian.com/technology/2026/oct/14/could-ai-change-the-stakes-in-the-development-of-bioweapons">Could AI ‘change the stakes’ in the development of bioweapons ?</a></li>
<li><a href="https://sg.news.yahoo.com/anthropic-says-thwarted-potential-plots-211229228.html">Anthropic Says It Thwarted Potential Plots To Use Its AI For...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#AI misuse`, `#biosecurity`, `#Anthropic`

---