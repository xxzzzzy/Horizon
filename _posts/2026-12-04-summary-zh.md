---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 138 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [Qwen4-35B-A3B：原生多模态稀疏模型发布](#item-tech-news-1) ⭐️ 9.0/10
2. [Keeping HTTPS Connections Safe in Chrome](#item-tech-news-2) ⭐️ 8.0/10
3. [MiniMax-M4 原生多模态 MoE 模型发布](#item-tech-news-3) ⭐️ 8.0/10
4. [NSA 要求立即加速后量子密码迁移](#item-tech-news-4) ⭐️ 8.0/10
5. [银行通过代码向广告平台共享社安号](#item-tech-news-5) ⭐️ 7.0/10
6. [黄仁勋称辞职因违反英伟达行为准则](#item-tech-news-6) ⭐️ 7.0/10
7. [Woolworths 因数据泄露暂停会员忠诚度计划](#item-tech-news-7) ⭐️ 7.0/10
8. [AWS 预览 Aurora 隔离测试与 Iceberg 复制](#item-tech-news-8) ⭐️ 7.0/10
9. [亚马逊观测到 AI 代理快速发起多步入侵](#item-tech-news-9) ⭐️ 7.0/10
10. [英国拟禁止公共部门支付勒索赎金](#item-tech-news-10) ⭐️ 7.0/10
11. [富士康确认遭勒索攻击，团伙索要 1500 万美元](#item-tech-news-11) ⭐️ 7.0/10
12. [Molmo 3 将三维理解与定位引入开放视觉语言模型](#item-tech-news-12) ⭐️ 7.0/10
13. [Datasette 表格创建与数据录入教程](#item-tech-news-13) ⭐️ 6.0/10
14. [datasette-graphql 3.1a0 改进认证与 GraphiQL](#item-tech-news-14) ⭐️ 6.0/10

**科技博客**
1. [Qwen4 百万上下文与零失配 RL 的 vLLM 实践](#item-tech-blog-1) ⭐️ 9.0/10

**财经新闻**
1. [美国放宽电力设施建设监管](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Qwen4-35B-A3B：原生多模态稀疏模型发布](https://huggingface.co/blog/qwen4) ⭐️ 9.0/10

阿里巴巴通义千问团队发布开放权重模型 Qwen4-35B-A3B：这是一款原生多模态 MoE 模型，包含约 35B 主参数、每 token 激活约 3.8B，以及约 20.5B 的逐层 n-gram 嵌入参数，总参数量约 56B。模型可原生接收文本、图像和视频并生成文本，提供 100 万 token 的原生上下文窗口，其解码器结合 Gated DeltaNet、Qwen Sparse Attention、四路残差流、稀疏专家和每次读取 16 行 PLE 表的机制。模型以 Apache-2.0 许可发布，提供 BF16、FP8、OMLX 和 GGUF 检查点；GGUF 与 OMLX 版本支持 Multi-Token Prediction 草稿器加速，并提供“xhigh”“high”“low”“off”四档 reasoning\_effort。Hugging Face 称该模型已获得 transformers、llama.cpp、Llama App、vLLM、SGLang、MLX、TRL、Inference Providers 和 Inference Endpoints 的首日支持；通义千问公布的基准显示，它在部分任务上可与更大的 Qwen 3.8 Flash Next 相当甚至更好。

rss · Hugging Face Blog · 12月4日 00:00

**「技术背景」** MoE 模型在处理每个 token 时只激活部分专家，从而减少实际计算量；不过 Qwen4 的 PLE 表仍计入模型权重，因此其总参数量明显高于每 token 激活参数量。其混合注意力架构以 Gated DeltaNet 用固定大小的记忆顺序读取上下文，再由 Qwen Sparse Attention 针对每个查询选取最多 512 组、即最多 2,048 个已选 token，并读取末尾未完成组中的最多 3 个 token。

**「实际影响」** 开发者现在可通过 Transformers 等主流框架统一进行本地文本、图像和视频推理，并获得多种量化格式及微调工具支持；但评估部署资源时不能只按“每 token 激活约 3.8B 参数”估算，因为完整模型及约 20.5B 的 PLE 表仍会占用大量存储和内存。

**「社区反馈」** 社区早期实测称，Qwen4-35B-A3B 的 4 bit 版本在 M5 Max 上可达到 100+ token/s，适合小型编辑；另一名用户则在 RTX 6000 MaxQ 96GB 上使用 NVFP4+DFlash2 报告 438 token/s、FP8+DFlash2 为 359 token/s，并称视觉、视频和 1M 上下文均可用，NVFP4 的精度损失在测量误差内。反馈也存在分歧：有人担忧复杂提示遵循和长程智能体编程仍不及 Qwen 3.8 Flash Next，而 Artificial Analysis v5.0.2 给该模型 25 分，低于 Mistral Large 4 的 26 分和 Qwen 3.8 Flash Next 的 28 分；社区同时期待更小或稠密版本，并希望减少思考轨迹。

**标签**: `#Qwen`, `#Multimodal AI`, `#Mixture of Experts`, `#On-device Inference`, `#Open Source`

---

<a id="item-tech-news-2"></a>
### [Keeping HTTPS Connections Safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

A major browser-security transition will deprecate ECDSA P-256 CA keys while prompting broader adoption of post-quantum hybrid TLS mechanisms.

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**标签**: `#HTTPS security`, `#post-quantum cryptography`, `#Chrome`, `#certificate authorities`, `#elliptic-curve cryptography`

---

<a id="item-tech-news-3"></a>
### [MiniMax-M4 原生多模态 MoE 模型发布](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax-M4 被定位为开放权重、原生多模态的混合专家（MoE）模型，并公布了涵盖强化学习与推理部署的技术报告。模型总参数量为 2.74 万亿，每个 token 激活 660 亿参数，支持 100 万 token 上下文；官方称其在长周期编程和智能体任务中位居开放模型前列。部署方面，官方称 M4 可利用华为升腾 950DT 和 T-Head Zhenwu M890 SuperNode 等国产硬件，在升腾 950DT 上实现单芯片 1589 TPS 解码吞吐和每用户 100 TPS。其官方博客进一步宣称，在 100 TPS 输出速度下，M4 的总吞吐是 NVIDIA GB300 上 Kimi K3.1 的 3 倍，即使前者 HBM 容量和算力分别仅为后者的 50% 和 13%；不过这些性能对比尚缺乏独立验证，且社区转载信息称模型权重尚未发布，实际权重可下载性仍待确认。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「相关概念」** 开放权重模型会公开参数文件，使用者可在许可证允许范围内自行部署、量化或微调；“原生多模态”表示统一模型可直接处理多种输入形式，而不是由多个单模态模型拼接。混合专家（MoE）架构在处理每个 token 时只激活部分专家参数，因此总参数量、每 token 激活参数量与实际推理吞吐需要分别衡量；MiniMax-M4 的技术报告称其拥有 2.74 万亿总参数、每 token 激活 660 亿参数，并支持 100 万 token 上下文。

**「部署影响」** 对于需要在华为升腾等非英伟达硬件上部署多模态模型的团队，M4 技术报告所称每颗升腾 950DT 达 1,589 tokens/s、单用户 100 tokens/s，配合 MSA2/MFlashKV 将 KV cache 缩减 4 倍，显示出提高服务吞吐并降低对英伟达 GPU 依赖的潜力。不过，这些性能数字主要来自厂商报告，尚缺乏充分独立复现，而且权重尚未发布，当前用户仍难以直接验证实际部署收益。

**「社区评价」** 评论者对技术报告的广度、尤其是强化学习细节评价很高，并对 M4 在华为芯片上的部署效率表示震撼。也有人以 M2、M3 曾明显过拟合基准、真实编码体验落后于 Kimi K2.7 和 K3/K3.1 为由，提醒读者对 M4 的官方排名和吞吐对比保持谨慎，等待独立复测与实际使用反馈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax-AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://minimaxm4.net/tech-report">MiniMax M4 technical report and benchmarks</a></li>
<li><a href="https://aibacon.net/posts/minimax-m4-2-74t-flagship-ascend-950dt-ssd-kv-cache-dec-3.html">MiniMax Launches M4, a 2.74T Flagship Built to Run on Huawei ...</a></li>
<li><a href="https://www.unite.ai/minimax-launches-m4-for-efficient-serving-on-chinese-accelerators/">MiniMax Launches M4 for Efficient Serving on Chinese ...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#multimodal AI`, `#mixture-of-experts`, `#AI inference hardware`, `#model serving`

---

<a id="item-tech-news-4"></a>
### [NSA 要求立即加速后量子密码迁移](https://arstechnica.com/security/2026/12/nsa-advises-immediate-transition-to-quantum-safe-crypto-what-you-should-know/) ⭐️ 8.0/10

美国国家安全局（NSA）要求国家安全系统的所有者、运营方和供应商“立即加速”向后量子密码（PQC）迁移，并发布题为“Immediate Actions to Push Toward Post-Quantum”的六步清单，与行政命令 14412 规划的计划保持一致。NSA 称，前沿 AI 公司已向美国政府披露影响部分现行密码系统的新发现，加上量子计算风险，可能威胁敏感信息，但公告没有说明具体发现，因此仍无法确定所谓“Q-day”的确切时间。该要求主要针对承担情报、军事指挥、武器系统和涉密信息处理任务的国家安全系统，并非直接要求普通用户立即更换密码，但为大型组织和相关工程师提供了明确的迁移路线。首要工作是盘点使用 RSA、椭圆曲线等算法的系统及依赖，优先处理不符合 CNSA 2.0 或 CNSA 1.0 要求的关键系统；无法支持 PQC 的系统至少应采用 CNSA 1.0 基线，继续不兼容者则需制定缓解计划并最终进行硬件更新。NSA 认为 TLS 升级是最快且干扰较小的突破口，建议尽可能启用 TLS 1.3 和 PQC，必要时按 IETF RFC 10024 采用混合密钥交换，移除较弱的椭圆曲线及已弃用的 Diffie-Hellman 选项，并将仅支持 TLS 1.2 或更低版本的系统纳入缓解计划。

rss · Ars Technica · 12月3日 19:28

**「后量子密码与迁移背景」** 后量子密码（PQC）是用于抵抗量子计算攻击的公钥密码算法，并不需要量子计算机运行；目前广泛用于 TLS、SSH、PKI 和代码签名的 RSA 与椭圆曲线密码，可能在量子计算达到足够成熟时被破解，这一节点通常称为“Q 日”。NSA 的 CNSA 1.0 是无法支持后量子算法的系统可采用的经典算法基线，CNSA 2.0 则提供更新的政府批准算法框架，官方备忘录以附录列出了两者的算法、功能、标准和参数。由于这些算法嵌入证书、密钥交换、软硬件及第三方依赖，迁移通常需要先建立完整资产清单，再分阶段替换，并为无法及时升级的系统制定缓解计划。

**「实际影响」** 对维护国家安全系统或大规模 RSA、ECC 部署的团队，NSA 的“立即加速”要求意味着应马上盘点密码资产，优先将 TLS 服务器和负载均衡器升级至 TLS 1.3（可行时启用 PQC 并按 RFC 10024 使用混合密钥交换），同时淘汰较弱的 ECC 和已弃用的 DH 选项。使用非 CNSA 2.0/1.0 批准算法的系统应优先整改，不能支持 PQC 的系统至少采用 CNSA 1.0 基线，其余系统则需制定缓解及硬件更新计划；该建议主要针对国家安全系统相关责任方，并非对普通用户的直接强制要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF">Immediate Actions to Push Toward Post - Quantum</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/strategic-post-quantum-cryptography-migration-enterprise-roa/">Q-Day Clock: Enterprise Post - Quantum Migration Imperative</a></li>
<li><a href="https://www.qcecuring.com/blog/post-quantum-cryptography-inventory-before-migration">Post - Quantum Cryptography : Why Inventory Comes Before Migration</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NSA cybersecurity guidance`, `#RSA and ECC migration`, `#quantum computing`, `#cryptographic security`

---

<a id="item-tech-news-5"></a>
### [银行通过代码向广告平台共享社安号](https://techcrunch.com/2026/12/03/us-banks-are-sharing-social-security-numbers-with-advertising-giants-reddit-and-x/) ⭐️ 7.0/10

研究人员发现，一家银行使用的数据收集代码将银行账户申请人的社会安全号码及个人信息共享给科技和广告公司；报道标题称，涉及对象包括 Reddit 和 X。问题曝光后，该银行移除了相关代码。这意味着一名申请人在提交开户资料时提供的敏感身份数据可能进入广告技术生态，引发隐私和数据治理方面的担忧。现有信息未说明涉及多少家银行、代码的具体工作方式、影响规模、数据保存期限或相关共享是否获得法律授权。

rss · TechCrunch · 12月3日 22:10

**「事件背景」** 此类数据采集代码会在用户申请银行账户时运行，并可能把社会安全号码等敏感身份信息传给外部科技或广告平台，使银行即使未主动出售资料，也面临数据治理与合规责任。报道提及 Reddit 和 X，但现有材料仅确认一家银行在研究人员发现后移除了相关代码，尚不足以判断涉及哪些银行、数据流向、持续时间或影响规模。

**「影响」** 这意味着申请相关银行账户的消费者，其社会保障号码及个人信息曾被提供给 Reddit、X 等第三方，扩大了隐私泄露、身份欺诈和诈骗风险；涉事银行已在研究人员发现后移除相关数据收集代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/">TechCrunch | Startup and Technology News</a></li>
<li><a href="https://tech.yahoo.com/cybersecurity/articles/us-banks-sharing-social-security-221001482.html">US banks are sharing Social Security numbers with advertising ...</a></li>
<li><a href="https://www.digitaltrends.com/computing/you-havent-even-submitted-your-bank-application-but-reddit-and-x-could-already-have-your-personal-data/">You haven&#x27;t even submitted your bank application, but Reddit ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#data governance`, `#cybersecurity`, `#advertising technology`, `#banking`

---

<a id="item-tech-news-6"></a>
### [黄仁勋称辞职因违反英伟达行为准则](https://techcrunch.com/2026/12/03/the-board-did-not-ask-me-to-leave-jensen-huang-says/) ⭐️ 7.0/10

黄仁勋（Jensen Huang）在 2026 年 12 月 3 日作证时称，英伟达董事会没有要求他离职；他表示，自己因与一名高级员工发生婚外关系、违反公司行为准则而辞职。他在约三小时的美国参议院银行委员会听证中还说明，英伟达自 2025 年 6 月起停止向马来西亚数据中心运营商 Megaspeed 供应 AI 芯片，原因是该公司反对检查其设备，并引发对芯片走私至中国的担忧。相关证词将这一最高领导层人事变动归因于个人行为失范而非董事会免职决定，使英伟达的治理、领导层适格性及 AI 芯片流向同时受到审视。现有材料未说明董事会认定和处理违规的细节、黄仁勋辞职的具体时间或继任安排，因此无法据此确认公司治理程序的后续结果。

rss · TechCrunch · 12月3日 17:36

**「公司治理背景」** 在公司治理语境下，“董事会要求高管离职”与“高管因违反行为准则而辞职”代表不同的决策过程；黄仁勋称后者才是其离开英伟达的原因。他表示，董事会并未要求他离开，而是在他与一名高级员工发生婚外情、违反公司行为准则后辞职；这番说明出现在他赴美国参议院银行委员会就英伟达的对华芯片出口管制、芯片走私及国家安全问题作证期间。

**「对英伟达及其客户的影响」** 黄仁勋因违反英伟达行为准则而辞任，使这家 AI 芯片供应商面临最高层领导交接；结合其刚就芯片出口管制及对华芯片转运问题接受国会审查，董事会后续如何处理合规问题将直接影响开发者、云服务商和客户的 GPU 供应预期。现有报道尚未显示已发生供应中断或产品兼容性变化。

**「社区讨论」** 完整观看听证的评论者对黄仁勋的表现评价不一，有人认为他准备不足、不适合继续领导英伟达，也有人认为他是在认真听取质询并谨慎控制局面，而非外界所称的“挑衅”；还有用户批评报道标题存在倾向性。讨论同时聚焦英伟达芯片流向及对华走私风险，一名评论者声称中国公司可以远程使用物理位于美国的 Blackwell GPU，但这一说法属于社区观点，所附材料没有提供独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/03/the-board-did-not-ask-me-to-leave-jensen-huang-says/">&#x27;The board did not ask me to leave,’ Jensen Huang says ...</a></li>
<li><a href="https://www.businesstoday.in/technology/news/story/jensen-huang-reveals-why-he-resigned-from-nvidia-says-board-never-asked-him-to-step-down-571212-2026-12-04">Jensen Huang reveals why he resigned from Nvidia, says board ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/03/nvidia-ceo-jensen-huang-testimony-live-updates.html">Nvidia CEO Jensen Huang Senate testimony recap</a></li>
<li><a href="https://www.cnbc.com/2026/12/03/nvidia-ceo-jensen-huang-testimony-live-updates.html">Nvidia CEO Jensen Huang Senate testimony recap</a></li>
<li><a href="https://finance.yahoo.com/markets/article/huang-acknowledges-ai-chips-have-been-diverted-to-china-in-congressional-hearing-135351716.html">Huang acknowledges AI chips have been diverted to China in...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#Jensen Huang`, `#corporate governance`, `#AI semiconductors`

---

<a id="item-tech-news-7"></a>
### [Woolworths 因数据泄露暂停会员忠诚度计划](https://www.theregister.com/cyber-crime/2026/12/04/woolworths-suspends-loyalty-program-as-14-million-members-pii-compromised/5314540) ⭐️ 7.0/10

澳大利亚大型零售商 Woolworths 因网络攻击暂停了忠诚度计划。攻击导致约 1,400 万名会员的个人身份信息（PII）泄露，公司警告忠诚积分也可能面临风险。现有信息未披露攻击方式、受影响数据类别或事件时间线，因此尚不清楚积分损失范围及补救措施。

rss · The Register · 12月4日 07:03

**「会员积分与数据泄露背景」** 零售会员积分计划通常会与顾客的身份及账户资料绑定，因此大规模个人信息泄露不仅构成隐私风险，也可能波及积分账户和相关交易，暂停计划则是常见的风险控制措施。此前，Woolworths 曾在 2022 年披露 MyDeal 数据泄露，估计约 210 万名客户的身份信息被盗，其中包括 15 万份护照号码和 5 万份 Medicare 号码，并引发监管调查；本次报道所述事件应与该历史事件区分。

**「用户影响」** Woolworths 已限制 Everyday Rewards 应用和网站的访问，以保护约 1400 万名会员的个人信息及奖励积分余额，相关积分仍可能因此次未授权访问而面临风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nine.com.au/australia-news/data-breach-woolworths-announce-massive-data-breach-impacting-over-two-million-mydeal-customers-20221015-p5yliw.html">Data breach: Woolworths announces data breach... | Nine.com.au</a></li>
<li><a href="https://www.theregister.com/cyber-crime/2026/12/04/woolworths-suspends-loyalty-program-as-14-million-members-pii-compromised/5314540">Woolworths suspends loyalty program as 14 million members ...</a></li>
<li><a href="https://www.woolworthsgroup.com.au/au/en/our-newsroom/media-releases/latest-news/2026/woolworths-group-cyber-incident.html">Woolworths Group Investigating cyber security incident</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#data breach`, `#PII`, `#incident response`, `#retail technology`

---

<a id="item-tech-news-8"></a>
### [AWS 预览 Aurora 隔离测试与 Iceberg 复制](https://www.theregister.com/databases/2026/12/03/aws-gives-ai-coding-agents-their-own-postgresql-playgrounds/5314246) ⭐️ 7.0/10

AWS 正在预览 Aurora PostgreSQL 的隔离测试分支，为 AI 编程代理提供独立数据库环境，用于试验数据库变更。数据库分支与现有工作负载隔离，旨在让代理先验证修改，再决定是否应用到实际环境。AWS 同时预览了从 Aurora 托管复制到 Apache Iceberg 表的能力，以衔接应用数据与分析工作流。相关功能仍处于预览阶段，现有资料尚未说明具体兼容性、可用区域或性能表现。

rss · The Register · 12月3日 18:48

**「背景」** Aurora 是 AWS 的托管 PostgreSQL 兼容数据库服务，数据库分支则用于从既有数据库派生隔离环境，支持并行测试和实验。Apache Iceberg 是一种面向大规模分析场景的开放表格式，将 Aurora 数据复制为 Iceberg 表可连接数据库工作负载与数据湖或数据仓库分析流程。

**「影响」** 对在 Aurora 上构建 AI 编程代理的团队，隔离测试分支提供了一条在独立环境中验证数据库变更的路径，但采用前仍需核实预览限制及其与现有 PostgreSQL 工作流的兼容性。

**标签**: `#AWS Aurora`, `#AI coding agents`, `#PostgreSQL`, `#Apache Iceberg`, `#database branching`

---

<a id="item-tech-news-9"></a>
### [亚马逊观测到 AI 代理快速发起多步入侵](https://www.theregister.com/security/2026/12/03/amazon-watched-ai-agent-complete-a-94-action-intrusion-attempt-in-127-minutes/5314115) ⭐️ 7.0/10

据报道，亚马逊的安全团队观测到一个 AI 代理在 12.7 分钟内对蜜罐传感器执行了包含 94 个动作的多步骤入侵尝试。此次测试的目标并非真实的模型上下文协议（MCP）服务器，因此未构成对实际生产服务的入侵。事件表明，AI 代理可能快速自主执行复杂的攻击链，对 MCP 及云环境安全构成现实威胁。不过，现有披露内容较为有限，尚未说明该代理的架构、测试方法、具体入侵技术或相关缓解措施。

rss · The Register · 12月3日 16:30

**「背景」** 模型上下文协议（MCP）用于让 AI 代理通过标准化工具与外部服务交互，因此工具权限、云凭证保护和执行边界构成重要的安全面。AWS MadPot 是 AWS 的一种蜜罐传感器，此次被配置成类似 MCP 服务器的诱饵，并提供用于窃取云凭证和运行命令的虚假工具。报道强调，目标并非生产环境中的真实 MCP 服务器，测试旨在观察 AI 代理在极少人工参与下执行多步入侵的能力。

**「实际影响」** 对于会让 AI 代理调用 MCP 工具的开发者和运维团队，12.7 分钟内完成 94 步攻击链的测试表明，代理行为可能迅速转化为入侵风险，因此应强化权限边界、动作监控及真实服务器前的隔离式蜜罐验证。由于测试仅针对蜜罐而非生产 MCP 服务器，且代理架构和测试方法未披露，目前无法据此判断真实环境中的攻击成功率或损失规模。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theregister.com/security/2026/12/03/amazon-watched-ai-agent-complete-a-94-action-intrusion-attempt-in-127-minutes/5314115">Amazon watched AI agent complete a 94-action intrusion ...</a></li>
<li><a href="https://cryptobriefing.com/aws-ai-agent-94-action-intrusion/">AWS says an AI agent ran a 94-action intrusion in 12.7 minutes</a></li>
<li><a href="https://medium.com/@longroad.l/the-mcp-honeypot-keeping-your-ai-agents-from-doing-real-damage-54e941f65c2e">The MCP Honeypot : Keeping Your AI Agents from Doing... | Medium</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#AI security`, `#Model Context Protocol`, `#cloud security`, `#penetration testing`

---

<a id="item-tech-news-10"></a>
### [英国拟禁止公共部门支付勒索赎金](https://www.theregister.com/security/2026/12/03/uk-tells-public-services-to-stop-paying-the-ransomware-racket/5314266) ⭐️ 7.0/10

英国计划在全国范围内禁止公共服务机构向勒索软件攻击者付款，并将禁令扩展至关键基础设施运营方。此举可能旨在削弱网络犯罪团伙依靠公共部门赎金牟利的商业模式，但现有信息尚未说明生效时间、适用范围和违规处罚。政策还将要求中型及大型企业报告网络攻击，以便政府掌握安全事件的规模和频率。由于缺少实施细节，目前尚难评估其对公共服务连续性、企业事件响应成本及网络安全的实际影响。

rss · The Register · 12月3日 14:44

**「背景」** 勒索软件攻击通常通过加密、锁定或窃取数据，迫使受害者支付赎金；禁止公共机构支付赎金旨在削弱攻击者的收益来源，而强制报告则有助于政府掌握攻击情况。英国政府已就相关措施发起咨询，方案包括禁止公共机构和受监管的关键国家基础设施运营者支付赎金、要求其他组织在付款前通知政府，以及强制中型和大型企业报告勒索软件事件；目前这些仍属于拟议措施，具体实施取决于后续咨询和政策决定。

**「实际影响」** 禁令若按计划实施，英国公立机构和关键国家基础设施运营商（包括 NHS、医院、学校及地方议会）将不能再通过支付赎金应对勒索软件，中大型企业还须在 72 小时内报告相关安全事件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://insights.mukeshlpm.in/cyber-insurance-uk-businesses/">Cyber Insurance for UK Businesses : What It Covers, What It Costs...</a></li>
<li><a href="https://www.ghacks.net/2026/12/03/uk-will-ban-hospitals-schools-and-councils-from-paying-ransomware-gangs/">UK Will Ban Hospitals, Schools and Councils From Paying ...</a></li>
<li><a href="https://www.linkedin.com/posts/kirsten-whitfield-baa202a0_have-your-say-on-new-measures-in-the-uk-to-activity-7284951336629006336-bcmD">Have your say on new measures in the UK to tackle ransomware ...</a></li>
<li><a href="https://www.ghacks.net/2026/12/03/uk-will-ban-hospitals-schools-and-councils-from-paying-ransomware-gangs/">UK Will Ban Hospitals, Schools and Councils From Paying ...</a></li>
<li><a href="https://jonas.colmsjo.com/posts/2026-w31-ransomware-summary.html">Ransomware summary week 31, 2026 – jonas.colmsjo.com</a></li>

</ul>
</details>

**标签**: `#ransomware`, `#cybersecurity policy`, `#critical infrastructure`, `#incident reporting`, `#United Kingdom`

---

<a id="item-tech-news-11"></a>
### [富士康确认遭勒索攻击，团伙索要 1500 万美元](https://www.theregister.com/cyber-crime/2026/12/03/foxconn-confirms-cyberattack-as-extortion-crew-demands-15m/5314238) ⭐️ 7.0/10

富士康确认遭到网络攻击，并称业务运营照常；这家苹果重要供应商尚未披露攻击入口、受影响系统或数据验证结果。名为 WhiteArmor 的勒索团伙索要 1500 万美元，并声称已窃取 55GB 敏感数据，但该说法目前未获独立验证。由于公开技术细节有限，目前无法判断苹果或终端客户的数据是否受到影响。

rss · The Register · 12月3日 14:01

**「背景」** 数据窃取型网络勒索通常指攻击者声称已取得敏感资料，并以此向受害方索要赎金。此次 WhiteArmor 声称窃取了 55 GB 数据，但这一说法尚未得到独立验证；由于富士康是苹果供应商，事件也引发了对其供应链安全风险的关注。

**「影响」** 此次事件可能使富士康的员工、供应商、招聘及运营数据面临泄露风险，凸显其作为苹果、英伟达和戴尔供应商的供应链安全风险；但富士康称受影响系统已受控、运营未受影响，而“窃取 55GB 数据”目前仍只是 WhiteArmor 尚未获独立证实的说法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theregister.com/cyber-crime/2026/12/03/foxconn-confirms-cyberattack-as-extortion-crew-demands-15m/5314238">Foxconn confirms cyberattack as extortion crew demands $15M</a></li>
<li><a href="https://tech.yahoo.com/cybersecurity/articles/foxconn-confirms-suffering-security-breach-221000158.html">Foxconn confirms suffering security breach, says hackers ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#extortion`, `#supply-chain security`, `#data breach`, `#Foxconn`

---

<a id="item-tech-news-12"></a>
### [Molmo 3 将三维理解与定位引入开放视觉语言模型](https://huggingface.co/blog/allenai/molmo3) ⭐️ 7.0/10

AllenAI 在 Hugging Face 发布 Molmo 3 视觉语言模型家族，以开放权重、训练数据和代码的形式将场景几何理解、3D 定位以及空间与具身推理整合进单一模型，同时保留 Molmo 2 的通用图像和视频理解能力。模型沿用 MolmoPoint 基于注意力的点指架构，以特殊标记而非文本坐标输出位置，并扩展出原生分割、深度图输入和查询目标置信度阈值机制，未达到阈值时可返回“无匹配”。团队采用图像基础能力与视频及多图输入两阶段训练，共使用 2232 万个独立样本，并构建 11 个新数据集，从 RGB-D、激光雷达、SLAM、立体视频、机器人和仿真等 30 多个来源提取经几何校验的标注，已接受法线估计相对激光扫描的中位角误差为 0.79°。按发布方评测，Molmo 3 在点转深度和点转法线预测上超过 Gemini 4 Argon 与 GPT-6 Astra，并在所测 2D 和 3D 多视角指向基准上领先评测模型；相较 Qwen3.8-27B、Qwen3-VL 等开放权重模型，其在 2D 指向及空间与具身问答平均表现上也处于领先。团队同时开放 4B、8B 模型、训练数据和代码，其中作为视觉—语言—动作策略骨干的 4B 版本在标准机器人操作基准上与同规模 Qwen 模型相当，并在更具空间挑战的任务上表现更好。

rss · Hugging Face Blog · 12月3日 15:55

**「背景」** 视觉—语言模型把图像或视频内容与自然语言联系起来；“3D 定位（grounding）”则要求模型把描述对应到具体像素点、物体区域及空间几何，例如距离、表面法向、跨视角对应和遮挡可见性。Molmo 3 在 Molmo 2 的通用图像与视频理解能力上扩展了这些空间能力，并沿用 MolmoPoint 的注意力式指向设计，以专用令牌直接标记位置，而非生成文本坐标。

**「实际影响」** 机器人和空间计算开发者现在可利用 Molmo 3 4B/8B 的开放权重、训练数据和代码，研究、定制并构建具备点指、分割、3D 定位与空间及具身推理能力的模型；其中 4B 作为视觉—语言—动作策略骨干时，在标准机器人操作基准上追平同规模 Qwen 模型，并在更具空间挑战的任务上表现更好。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/allenai/Molmo3-8B">allenai / Molmo 3 -8B · Hugging Face</a></li>
<li><a href="https://ollama.com/library/molmo3">molmo 3</a></li>
<li><a href="https://allenai.org/blog/molmo3">Molmo 3: Bringing 3D understanding and grounding to an open ...</a></li>
<li><a href="https://allenai.org/molmo">Molmo | Ai2</a></li>

</ul>
</details>

**标签**: `#vision-language models`, `#3D grounding`, `#embodied AI`, `#open-source AI`

---

<a id="item-tech-news-13"></a>
### [Datasette 表格创建与数据录入教程](https://simonwillison.net/2026/Dec/3/creating-tables-and-data-entry/) ⭐️ 6.0/10

Simon Willison 在 Datasette Advent Day 3 视频中演示...。教程覆盖...。视频重点介绍 Datasette 1.0a47 新增的“标签列”设置...。示例通过 \`uvx --pre datasette sightings.db --create --root\` 启动...。

rss · Simon Willison · 12月3日 23:59

**「相关背景」** Datasette 以 SQLite 数据库为基础，通过网页界面提供数据浏览、建表和数据编辑能力；关系功能可让表通过外键关联，并在多对多关系中显示关联记录。标签列（label column）是用于概括关联表的显示字段：例如在关系链接或列表中，Datasette 可据此呈现更易读的记录名称，而不是仅显示数值主键。该能力于 Datasette 1.0a47 中加入，因此本教程使用的是启用此功能的最新 alpha 版本。

**「实际影响」** Datasette 1.0a47 新增的“标签列”配置允许用户指定用于概括关联记录的列，从而改善外键和多对多关系中的数据展示与理解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.datasette.io/_/downloads/en/latest/pdf/">Datasette Documentation</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#SQLite`, `#database tooling`, `#data modeling`

---

<a id="item-tech-news-14"></a>
### [datasette-graphql 3.1a0 改进认证与 GraphiQL](https://simonwillison.net/2026/Dec/3/datasette-graphql/) ⭐️ 6.0/10

datasette-graphql 3.1a0 已发布，GraphQL 查询现在以当前登录的 actor 身份执行，因此无论使用 cookie 还是 API token 认证，都可以访问要求身份验证的 Datasette 实例和表。该版本将内置 GraphiQL 从 1.5.1 升级至 4.1.2，并修复配置 base\_url 时（包括在 Datasette Lite 中）GraphiQL 将查询发送至错误端点的问题。插件现在要求 Datasette 1.0a47 或更高版本；作者没有继续升级至 GraphiQL 5 或 6，因为这些版本改用 Monaco，而 Monaco 在移动端的运行支持仍不理想。

rss · Simon Willison · 12月3日 19:04

**「背景」** datasette-graphql 是为 Datasette 提供 GraphQL API 端点的插件，GraphiQL 则是其中内置的交互式查询界面。此前，插件的 GraphQL 查询没有使用登录 actor 的身份，且 GraphiQL 在 Datasette 设置 base\_url 后可能无法把查询发送到正确端点。

**「影响」** 受认证保护的 Datasette 实例和表现在允许对应登录用户直接执行 GraphQL 查询，Datasette Lite 用户也能通过修复后的 GraphiQL 分享可运行的实时查询演示，但采用该插件需要将 Datasette 升级至 1.0a47 或更高版本。

**标签**: `#Datasette`, `#GraphQL`, `#GraphiQL`, `#authentication`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [Qwen4 百万上下文与零失配 RL 的 vLLM 实践](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 9.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen4-35B-A3B 是总参数 350 亿、激活 30 亿的多模态 MoE，原生支持 100 万 token 上下文，另含 200 亿 N-gram 表和 20 亿 MTP 模块。vLLM 团队与 Inferact 在 NVIDIA Blackwell/Hopper、AMD MI350X/355X 及阿里真武实现首日支持，同时要处理单卡长上下文、小模型解码开销和 RL 逐位一致性。

**「方案」** 40 层中，30 层 Gated DeltaNet 以固定状态压缩历史，仅 10 层 QSA 保留 KV；vLLM 将 FP8 检查点的 20.5GB N-gram 表放在锁页主机内存（每 token 只读少数行），并以 FlashInfer NVFP4 稀疏注意力把每百万 token 的 KV 降至 8GiB，而全 40 层 BF16 注意力需 80GiB。针对采样、CPU 调度和核启动开销，MTP 第 2、3 步所需元数据改为 GPU 原位更新并合并为一次 CUDA Graph 重放，精确 top-k/top-p 掩码按词表跨程序并行，PDL 再提前预取依赖链后续核；B300 单请求达 514 token/s、P50 TPOT 1.91ms。在 GB200 保留 NVFP4 KV、FP8 索引器、MTP-3、前缀缓存和 CUDA 图时，batch-invariant 模式在 10 个 DAPO 步骤的 682,536 个 logprob 比特比较中零失配；关闭时 4096 个生成 token 中 97.8%偏离训练器（max\_abs 2.84）。代价是单 GB200 的 RL rollout 吞吐保留标准的 92.7%（6322 token/s），其他所列负载约为 79.4%–89.2%。

**「启示」** 作者表明百万上下文推理与零失配 RL 可以兼得，但结论仍限于所测模型和硬件，批不变性也带来明确吞吐成本。

**标签**: `#vLLM`, `#Qwen4`, `#LLM inference optimization`, `#sparse attention`, `#reinforcement learning`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国放宽电力设施建设监管](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 8.0/10

特朗普签署《两党减负与就业法案》，缩短发电站、输电网和管道建设的环境审查及许可时间，并原则上禁止政府干预已获批项目，同时要求数据中心运营商承担全部输电费用。

telegram · zaihuapd · 12月4日 01:20

**「背景」** 此前，美国参议院已通过同一项两党法案，拟加快发电站、输电线路等能源基础设施的许可审查，以应对激增的电力需求并寻求降低电价。

**「主要影响」** 加快发电、输电和管道项目审批可缩短新增电力并网时间，而数据中心须承担为其建设的输电基础设施全部增量成本，从而减轻普通电力用户分摊新增电网支出的压力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/nov/20/senate-energy-datacenters-review-bill">US Senate approves bill to speed up permitting reviews for energy...</a></li>
<li><a href="https://bipartisanpolicy.org/explainer/explaining-the-affordability-in-the-bipartisan-american-affordability-and-jobs-act/">Explaining the “Affordability” in the Bipartisan American ...</a></li>
<li><a href="https://www.wri.org/insights/bipartisan-american-affordability-jobs-act-energy-permitting-bill-explained">Bipartisan American Affordability and Jobs Act Explained ...</a></li>

</ul>
</details>

**标签**: `#美国能源监管`, `#电力基础设施`, `#数据中心`, `#环境审查`, `#两党法案`

---