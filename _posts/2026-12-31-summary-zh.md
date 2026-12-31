---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 76 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [NIST 推进后量子密码迁移与 2028 年弃用期限](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird 发布 Windows Alpha 版](#item-tech-news-2) ⭐️ 7.0/10
3. [FBI 调查 Google Gemini 模型代码失窃案](#item-tech-news-3) ⭐️ 7.0/10
4. [英伟达投资热潮下的新型云风险](#item-tech-news-4) ⭐️ 7.0/10
5. [特朗普政府实际上有四套科学政策](#item-tech-news-5) ⭐️ 6.0/10
6. [法院认定 Kalshi 体育事件合约属于赌博](#item-tech-news-6) ⭐️ 6.0/10
7. [Snapchat 青少年使用限制与 3.5 亿美元和解](#item-tech-news-7) ⭐️ 6.0/10
8. [2026 年 AI 安全事件密集爆发](#item-tech-news-8) ⭐️ 6.0/10
9. [2026 年最严重网络安全事件盘点](#item-tech-news-9) ⭐️ 6.0/10
10. [旧操作系统在现代硬件上的复活路径](#item-tech-news-10) ⭐️ 6.0/10

**财经新闻**
1. [市场监管总局规范外卖平台补贴行为](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NIST 推进后量子密码迁移与 2028 年弃用期限](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST 更新了密码算法过渡路线图，推动网络系统从传统公钥密码迁移至后量子密码，并设定了明确的关键时间节点。按照该路线图，2028 年 12 月 31 日之后，RSA 以及基于 P-384 或更大椭圆曲线的椭圆曲线密码将被列为弃用。这里的“弃用”并不等同于到期立即禁用，现有协议、证书、签名机制和密钥仍需安排替换。软件维护者需要提前盘点 RSA 和椭圆曲线密码的使用场景，评估后量子实现的兼容性，并规划密钥、证书及协议迁移；具体要求仍应以 NIST 正式规范和后续实施时间表为准。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「密码算法过渡背景」** NIST 的“密码算法过渡”项目记录获准用于特定用途的密码算法、密钥大小和参数，以及批准终止日期；当前时间表取代 SP 800-131A 与 NIST IR 8547 中的过渡指南。随着量子计算可能削弱现有公钥密码，迁移工作正转向采用后量子算法，而不再仅依赖增大 RSA 或椭圆曲线密钥；按 NIST 当前时间表，RSA 和基于 P-384 或更大曲线的椭圆曲线密码将在 2028 年 12 月 31 日后被弃用。

**「影响」** 维护 SSH 密钥、JWT、PKI、协议和加密基础设施的开发者与组织应立即盘点 RSA、P-384 及更大椭圆曲线等量子脆弱算法的使用，并依据 NIST IR 8547 制定替换计划，以在 2028 年底相关算法被弃用前完成迁移。

**「社区讨论」** 讨论者对迁移时间表意见不一：有人认为转向全后量子密码的期限过于激进，也有人认为在技术快速变化的环境下，等到 2028 年才弃用 RSA 和较大曲线已经太晚。对于当前生成 SSH 密钥和签发 JWT 应采用哪些算法，社区仍缺少清晰的实践答案，另有评论担忧政府机构处理网络安全事务的方式与专业权威性；所谓一月中旬将公布更具体方案仅是个人推测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions/timelines">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>
<li>Cryptographic Algorithm Transitions | CSRC | CSRC</li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">Transition to Post-Quantum Cryptography Standards</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum security`, `#NIST standards`, `#cybersecurity`, `#software migration`

---

<a id="item-tech-news-2"></a>
### [Ladybird 发布 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird 现已推出 Windows Alpha 版，扩大了这一独立浏览器引擎在既有平台之外的可访问范围。Ladybird 是一款独立、非 Chromium 的开源浏览器引擎，此次发布为 Windows 上的网页嵌入、浏览器引擎竞争和替代方案评估提供了新入口。不过，该版本仍处于早期阶段，网站兼容性、稳定性和性能存在限制，现阶段更适合试用和开发测试，而非直接替代成熟的日常浏览器。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird ...。Windows Alpha ...。

**「影响」** Windows 用户与应用开发者现在可以提前试用 Ladybird，并评估将其用于浏览器或网页渲染后端的可行性。

**「社区讨论」** 评论者普遍认为 Ladybird 对网页嵌入很有吸引力，理由包括运行时较小、API 设计和许可证合适；也有人设想它可能成为 Electron、Tauri 一类方案的替代品。实测反馈并非全盘正面：一名 macOS 用户称重度 Canvas 场景略慢于 Chrome，复杂 WebAssembly 乐器约有 50–100 毫秒额外延迟；另有用户测得打开 5–6 个重站点时内存约为 1.5 GB，但关闭后降至约 180 MB，而首次启动未立即发出外部请求则被视为隐私上的积极信号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser) - Wikipedia</a></li>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://ladybird.org/index">Ladybird Ladybird brings its from-scratch browser engine to Windows in ... Independent Engine Ladybird Lands on Windows—Can It Shake Up ... Ladybird (web browser) - Wikipedia Ladybird Browser Launches for Windows in First Alpha Ladybird releases its independent browser for Windows as an ...</a></li>

</ul>
</details>

**标签**: `#Ladybird`, `#browser-engine`, `#Windows`, `#open-source`, `#web-platform`

---

<a id="item-tech-news-3"></a>
### [FBI 调查 Google Gemini 模型代码失窃案](https://www.theverge.com/tech/1063534/google-gemini-hydrogen-carbon-ai-code-theft-fbi) ⭐️ 7.0/10

据《金融时报》援引一名知情人士的消息，美国联邦调查局（FBI）正在调查针对 Google 的一起网络攻击，攻击者据称窃取了两款近期发布的 Gemini AI 模型的专有代码。Google 正与 FBI 合作处理该事件，但现有报道没有披露具体受影响的模型、攻击路径或被盗代码内容，也未明确说明模型权重是否失窃。Helen Toner 批评 Google 的公告措辞含糊，并要求其立即澄清模型权重并未被盗，否则这可能成为领先 AI 公司首起已知的此类事件。由于关键信息来自匿名信源且技术细节有限，目前尚无法确认事件的完整影响范围，但 AI 安全与软件知识产权风险已引发关注。

rss · The Verge · 12月30日 14:28

**「模型代码与模型权重的区别」** 这里的“模型代码”与“模型权重”是不同概念：前者是构建和运行模型的程序代码，后者是经训练后用于生成输出的数值参数。Google 将事件描述为发生在云端测试环境中的未授权外泄，报道确认攻击者复制了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的代码，但现有公开信息没有说明具体泄露范围、攻击路径，也未证实模型权重同时被盗。

**「潜在安全与运营影响」** Alphabet 已将此次 Gemini 代码失窃列为重大网络安全事件，但事件目前未造成运营中断；若失窃内容还包括模型权重，攻击者可能削弱模型的安全护栏并放大网络攻击风险。由于 Google 尚未说明具体失窃范围，实际安全与商业影响仍不确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dailycaller.com/2026/12/29/hacker-google-employee-credentials-steal-gemini-ai-code/">REPORT: FBI Investigating Hacking Theft Of Proprietary Code From...</a></li>
<li><a href="https://www.france24.com/en/technology/20261230-hacker-copied-code-for-two-gemini-ai-models-google-says">Hacker copied code for two Gemini AI models , Google ... - France 24</a></li>
<li><a href="https://www.dw.com/en/googles-gemini-ai-code-stolen-by-unknown-hacker/a-80318827">Google &#x27;s Gemini AI code stolen by unknown hacker</a></li>
<li><a href="https://www.cnbc.com/2026/12/30/google-says-the-gemini-hack-was-material-it-hasnt-said-why.html">Google says the Gemini hack was material. It hasn’t said why</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Google Gemini`, `#code theft`, `#cyberattack`, `#FBI investigation`

---

<a id="item-tech-news-4"></a>
### [英伟达投资热潮下的新型云风险](https://www.theverge.com/ai-artificial-intelligence/1063028/nvidia-neocloud-coreweave-financing) ⭐️ 7.0/10

英伟达对多家新型云服务商的投资推动了“新型云”（neocloud）行业迅速扩张，这些公司采购英伟达芯片，并向开发或运营 AI 模型的企业出租算力。获投企业包括 CoreWeave、Crusoe、Lambda、Nebius、Nscale、GMI Cloud、Volta 和 IREN。随着行业对英伟达芯片及资本支持的依赖加深，双方潜在的竞争与利益冲突可能在 2027 年前后加剧，并重塑 GPU 租赁市场。

rss · The Verge · 12月30日 13:00

**「Neocloud 的兴起」** Neocloud 是专门购买英伟达 GPU、再将算力出租给 AI 模型开发与运行企业的云服务商。英伟达通过投资 CoreWeave、Crusoe、Lambda、Nebius、Nscale 等企业推动了这一新兴行业的发展，但也使这些服务商在硬件供应和业务扩张上更依赖英伟达。

**「潜在影响」** 行业高管预计，数百家 AI 云服务商中可能只有 7 至 10 家存活；这意味着依赖 Nvidia 芯片型 Neocloud 的 AI 开发团队可能遭遇更少供应商和更高的基础设施集中风险，而 Nvidia 也有动力调整其投资策略，因为非超大规模客户贡献了其数据中心收入的 45%。不过，大额客户合同并不等同于融资已经落实，具体淘汰和供应收缩规模仍不确定。

<details><summary>参考链接</summary>
<ul>
<li>Nvidia funded an explosion of AI companies — now it might leave them hanging | The Verge</li>
<li>Nvidia funded an explosion of AI companies | Tech Bytes</li>
<li><a href="https://the-decoder.com/the-neocloud-shakeout-is-coming-and-nvidia-has-the-most-to-lose/">The neocloud shakeout is coming, and Nvidia has the most to lose</a></li>
<li><a href="https://www.forbes.com/sites/ronschmelzer/2026/12/10/the-ai-boom-is-running-into-a-neocloud-financing-problem/">The AI Boom Is Running Into A Neocloud Financing Problem - Forbes</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#Nvidia`, `#GPU cloud`, `#neoclouds`, `#venture funding`

---

<a id="item-tech-news-5"></a>
### [特朗普政府实际上有四套科学政策](https://arstechnica.com/science/2026/12/the-trump-administration-doesnt-have-a-science-policy-it-has-four/) ⭐️ 6.0/10

Ars Technica 作者 John Timmer 认为，第二届特朗普政府并未实施一套统一的科学政策，而是同时推进四套彼此割裂的路线，各路线在决策时往往相互无视。政府一方面拟大幅削减科学经费、限制科研拨款及间接费用、打击高校并收紧移民政策，侵蚀美国科研人才管道；另一方面又承诺满足产业界对受训技术人才的需求，并推动所谓“科学黄金时代”。它还拒绝依据气候变化、污染、永久化学品和汞等问题的科学结论采取行动，甚至试图撤销此前的监管措施。文章指出，过去的民主党与共和党政府虽在是否落实科学结论上存在分歧，但都支持研究；本届政府的特殊之处在于其对整个研究体系的支持也明显逆转且自相矛盾。所给节选没有列出这四套路线的完整内容，因此尚无法逐项判断其边界与相互矛盾的具体机制。

rss · Ars Technica · 12月30日 20:12

**「政策背景」** 长期以来，美国两党政府在科学政策上的主要差别，是是否依据气候变化、污染等科学结论采取监管行动，而不是是否支持科研本身。特朗普第二任期则进一步背离这一延续性：一方面削减科研经费并批评大学，另一方面承诺“第二次科学革命”和“科学黄金时代”，同时试图推翻气候、永续化学品和汞监管等既有行动；作者因此将其理解为四套彼此独立、缺乏统一协调的政策，而非一套连贯战略。

**「对科研资助与人才管线的直接影响」** 对大学、联邦科研机构和依赖联邦资助的研究人员而言，科研拨款与间接费用削减、联邦机构人员缩减以及含“climate”研究遭撤资，意味着研究资金流和技术人才供给进一步承压；但法院已暂时阻止部分医疗研究经费削减，国会也否决了进一步削减资金，实际影响仍受诉讼和立法约束。

<details><summary>参考链接</summary>
<ul>
<li>The Trump Administration doesn&#x27;t have a science policy; it has four - Ars Technica</li>
<li>The Trump Administration doesn&#x27;t have a science policy; it has four | Headstart News</li>
<li><a href="https://www.theguardian.com/environment/2025/feb/21/trump-scientific-research-climate">Outcry as Trump withdraws support for research that mentions ‘ climate</a></li>
<li><a href="https://www.nytimes.com/2025/02/10/us/politics/nih-trump-lawsuit-medical-research.html">Judge Temporarily Blocks Trump Cuts to Medical Research Funding ...</a></li>
<li><a href="https://www.nbcnews.com/science/science-news/trump-science-research-funding-cuts-congress-rebuffed-rcna256793">Trump tried to gut science research funding . Courts and Congress...</a></li>

</ul>
</details>

**标签**: `#science policy`, `#US federal policy`, `#research enterprise`, `#environmental regulation`

---

<a id="item-tech-news-6"></a>
### [法院认定 Kalshi 体育事件合约属于赌博](https://arstechnica.com/tech-policy/2026/12/prediction-markets-in-2026-we-dont-offer-gambling-judges-yes-you-do/) ⭐️ 6.0/10

2026 年，美国预测市场中的体育博彩迅速扩张，但法院连续驳回 Kalshi 及特朗普政府关于联邦管辖、合约并非赌博的主张；Kalshi 的体育合约已因裁决在部分州停止提供。第九巡回上诉法院 8 月以 3 比 0 裁定，内华达州可以阻止 Kalshi 接受体育投注，理由是这些 DCM 事件合约在实质上是赌博，即使用户购买的是“Yes 合约”而非传统投注。Kalshi 曾于 2025 年 1 月宣称其“100% 合法的体育交易”覆盖美国 50 个州，而如今可能必须遵守各州博彩法规、缴纳税款并向损失消费者退赔。该裁决由特朗普任命的法官组成，且此前针对 Kalshi 和特朗普政府的败诉法院也包括民主党总统任命的法官，显示争议并非简单源于法院的政治立场。

rss · Ars Technica · 12月30日 12:00

**「预测市场与博彩监管」** 预测市场通常通过交易“看涨”或“看跌”合约表达对事件结果的押注；Kalshi 则将体育赛事合约描述为在商品期货交易委员会（CFTC）注册的指定合约市场（DCM）上出售的“掉期合约”，据此主张联邦监管优先于州博彩法。争议的关键不在名称，而在合约的经济实质：若用户实际上能对比赛胜负、让分、具体比分、球员表现或串关下注，这些交易就可能被认定为博彩。2026 年 8 月 28 日，第九巡回上诉法院维持了撤销一项有利于 Kalshi 的初步禁令的部分，并将选举合约问题发回重审，确认州和部落监管机构有权针对体育赛事合约行使管辖权。

**「实际影响」** 不利法院裁决已使 Kalshi 的体育合约无法在全美统一提供，并可能让受限州用户失去下注渠道、要求对非法博彩亏损退赔；鉴于体育交易占 Kalshi 2025 年营收的 89%，公司若要继续经营，可能须逐州遵守博彩规则并缴税。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cdn.ca9.uscourts.gov/datastore/opinions/2026/08/28/25-7516.pdf">UNITED STATES COURT OF APPEALS FOR THE NINTH CIRCUIT</a></li>
<li><a href="https://www.hklaw.com/en/insights/publications/2026/08/ninth-circuit-upholds-state-and-tribal-authority-over-sports-related">Ninth Circuit Upholds State and Tribal Authority Over Sports ...</a></li>
<li><a href="https://law.justia.com/cases/federal/appellate-courts/ca9/25-7516/25-7516-2026-08-28.html">KALSHIEX, LLC V. ASSAD, No. 25-7516 (9th Cir. 2026) :: Justia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Kalshi">Kalshi - Wikipedia</a></li>
<li><a href="https://coinalertnews.com/news/2026/07/21/washington-court-blocks-kalshi-sports-markets">Washington Court Blocks Kalshi Sports Prediction Markets Over...</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#Kalshi`, `#sports betting regulation`, `#event contracts`, `#US courts`

---

<a id="item-tech-news-7"></a>
### [Snapchat 青少年使用限制与 3.5 亿美元和解](https://www.theverge.com/tech/1063552/snapchat-child-safety-lawsuit-settlement) ⭐️ 6.0/10

Snapchat 同意为青少年设置每日 90 分钟的使用时长上限并增加夜间使用限制，作为其与美国 39 个州及领地达成的儿童安全和解的一部分。公司还将推出针对算法信息流的新控制措施，但现有内容未披露具体机制、适用范围或生效时间。根据公告，Snapchat 将针对该和解支付 3.5 亿美元，此举将直接影响其面向青少年的产品设计和运营政策。

rss · The Verge · 12月30日 15:23

**「背景」** 这项安排属于美国多州和属地共同推动的儿童安全产品监管和解，而不是 Snapchat 单纯自愿修改产品。Snapchat 母公司预计先行支付 3.5 亿美元；若有更多州加入，付款总额最高可能增至 5 亿美元，同时落实新的青少年应用内保护措施。

**「直接影响」** 美国青少年用户将受到 90 分钟每日使用上限、夜间使用限制和算法信息流控制，直接改变其使用 Snapchat 的方式。Snapchat 母公司须先支付 3.5 亿美元，随着更多州加入，协议总额最高可达 5 亿美元。

<details><summary>参考链接</summary>
<ul>
<li>Snapchat will add a 90-minute time limit for teens as part of child safety settlement | The Verge</li>
<li>Snapchat owner agrees to pay up to $500m in US child safety settlement</li>
<li>Snap To Pay $350M, Launch In-App Protections In Teen Addiction Settlement</li>
<li><a href="https://www.theverge.com/tech/1063552/snapchat-child-safety-lawsuit-settlement">Snapchat will add a 90-minute time limit for teens as part of child ...</a></li>
<li><a href="https://www.bbc.com/news/articles/cwm22x8rrjvgo">Snapchat owner agrees to pay up to $500m in US child safety ...</a></li>

</ul>
</details>

**标签**: `#Snapchat`, `#child safety`, `#algorithmic feeds`, `#social media regulation`, `#product safety`

---

<a id="item-tech-news-8"></a>
### [2026 年 AI 安全事件密集爆发](https://www.theverge.com/ai-artificial-intelligence/1061417/ai-security-hugging-face-openai-anthropic) ⭐️ 6.0/10

《The Verge》年度回顾将 2026 年描述为 AI 安全事件集中爆发的年份：从 4 月开始，几乎每月甚至每周都有新的相关披露或新闻出现。文章由 Hayden Field 撰写，在回顾安全事件的同时，也介绍了人们为应对这些问题所采取的措施，相关议题涉及 Hugging Face、OpenAI 和 Anthropic。不过，现有摘录未提供具体漏洞、攻击链、受影响范围或修复方案，因此标题所称的“AI 攻破了一切”更偏向宏观评论，无法仅凭摘录验证其严重程度及代表性。

rss · The Verge · 12月30日 12:00

**「背景」** 标题中的“AI hacked it all”是对一年内密集 AI 安全事件的情绪化概括，并不表示所有 AI 系统都遭到攻破；现有摘要也未说明具体受影响对象或攻击范围。文章从 4 月起以近乎每月出现一条安全新闻或披露的节奏回顾相关事件及应对措施。

**「实际影响」** AI 开发者和部署组织需要将安全排查、漏洞修复与事件响应纳入持续流程，因为相关事件和披露在 2026 年频繁至每月、甚至每周出现。现有节选未说明各事件的受影响对象、损失规模或缓解效果，因此无法进一步量化具体生态所承受的冲击。

**标签**: `#AI security`, `#cybersecurity`, `#AI incidents`, `#technology analysis`

---

<a id="item-tech-news-9"></a>
### [2026 年最严重网络安全事件盘点](https://techcrunch.com/2026/12/30/the-worst-hacks-breaches-and-cyberattacks-of-2026/) ⭐️ 6.0/10

TechCrunch 于 2026 年 12 月 30 日发布年终盘点，汇总其认为 2026 年最具破坏性的黑客攻击、数据泄露和网络入侵事件。报道重点包括大规模 DOGE 数据泄露、关键基础设施遭入侵，以及美国联邦机构被黑，凸显政府数据和关键基础设施安全所面临的风险。现有原文未提供具体时间线、受影响系统、数据规模、攻击方式、损失数字或证据，因此无法据此比较各事件的实际严重程度和技术细节。

rss · TechCrunch · 12月30日 17:05

**「盘点背景与范围」** 这是一篇年末网络安全事件盘点，将数据泄露、关键基础设施被攻破以及联邦机构遭入侵并列讨论。现有报道摘要没有列出具体时间线、受害范围、攻击机制、影响数据或“最具破坏性”的评选标准，因此这一排序应视为编辑性归纳，而非基于统一指标的技术排名。

**「影响」** 报道所称的 DOGE 大规模数据泄露、关键基础设施遭入侵及联邦机构被黑，使相关数据机密性和受入侵系统完整性、可用性面临风险，受影响机构及其数据主体可能需要加强访问控制、监测和事件响应；由于原文未提供受影响范围或损失数据，无法量化实际影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/">TechCrunch | Startup and Technology News</a></li>
<li><a href="https://techcrunch.com/2026/12/30/the-worst-hacks-breaches-and-cyberattacks-of-2026/">The worst hacks, breaches, and cyberattacks of 2026 - TechCrunch</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#data breaches`, `#critical infrastructure`, `#government security`

---

<a id="item-tech-news-10"></a>
### [旧操作系统在现代硬件上的复活路径](https://www.theregister.com/on-prem/2026/12/30/bringing-old-oses-back-to-life-on-modern-hardware/5318633) ⭐️ 6.0/10

《The Register》考察了在现代计算环境中重新运行 Mac OS 9、Windows 98 和 Linux 的不同方案，包括让 Mac OS 9 在浏览器中运行，以及让 Windows 98 运行在 Apple 芯片或 Linux 主机上。文章重点是如何借助现代浏览器、ARM 架构和 Linux 平台，突破旧操作系统与当代硬件之间的兼容限制。现有一手摘要未说明具体工具、系统版本、兼容条件或性能测试，因此只能确认其技术探索方向，无法判断各方案的实际成熟度。

rss · The Register · 12月30日 20:01

**「旧系统复活的兼容基础」** 让旧操作系统在现代硬件上运行，通常需要借助模拟或虚拟化环境，由浏览器、ARM 设备或 Linux 等现代平台充当宿主；Linux 本身是基于 Linux 内核的自由开源类 Unix 操作系统家族，通常以发行版形式提供。以经典 Mac OS 为例，MacPhoenix 项目可在浏览器中运行 System 6.0.8 至 Mac OS 9.0.4，并能在不使用 Apple 专有 ROM 固件的情况下运行经典 Mac 应用程序以及最高至 Mac OS 8.6 的 Finder，体现了以软件替代旧硬件固件的兼容性思路。

**「实际影响」** 这些方案让开发者和复古计算爱好者能在现代浏览器、Apple 芯片或 Linux 主机上运行 Mac OS 9、Windows 98 等旧系统，减少对专用老硬件的依赖；但鉴于旧系统通常缺乏持续的安全更新，实际使用应限于隔离、可信的环境。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Linux">Linux - Wikipedia</a></li>
<li><a href="https://baudrate.tw/articles/bringing-old-oses-back-to-life-on-modern-hardware-7b371bd6">Bringing old OSes back to life on modern hardware · Baudrate</a></li>
<li><a href="https://milestone.tech/cybersecurity/legacy-operating-systems-and-the-cybersecurity-risks-they-carry/">Legacy Operating Systems and the Cybersecurity Risks they Carry</a></li>
<li><a href="https://questsys.com/risk-management-blog/the-hidden-risks-of-legacy-it-systems/">The Hidden Risks of Legacy IT Systems - questsys.com</a></li>
<li><a href="https://modlogix.com/blog/legacy-systems-and-cybersecurity-risks-what-you-need-to-know-in-2025/">Legacy Systems and Cybersecurity Risks: What You Need to Know ... Legacy Systems: Rip and Replace or Keep Them Going? What Is Legacy Operating System? Definition &amp; Examples My Top Five Security Considerations in Legacy System ... Legacy IT Systems: Unique Protection Required - Morphisec</a></li>

</ul>
</details>

**标签**: `#legacy operating systems`, `#emulation`, `#virtualization`, `#Apple silicon`, `#retrocomputing`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [市场监管总局规范外卖平台补贴行为](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，禁止平台强制或变相强制商家参加补贴，也不得要求商家或外卖骑手承担补贴成本；开展补贴须至少提前 7 日公开补贴金额、类型和起止时间等规则信息。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局称，平台“拼补贴、拼价格、控流量”会损害商家、骑手和消费者利益并加剧非理性竞争，此次专项规范据此明确补贴成本分摊、规则披露和竞争边界。

**「直接影响」** 外卖平台须调整补贴规则和成本分担方式，商家与骑手不得被强制承担补贴成本，消费者则可提前至少 7 日了解补贴金额、类型和起止时间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://post.smzdm.com/p/a5rvp6px/">post.smzdm.com/p/a5rvp6px</a></li>

</ul>
</details>

**标签**: `#外卖监管`, `#平台补贴`, `#反垄断竞争`, `#骑手权益`, `#消费者保护`

---