---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

> 从 57 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [OpenAI 声称证明 BSD 秩猜想并完成 Lean 验证](#item-tech-news-1) ⭐️ 8.0/10
2. [此前未知的 Turntag 恶意软件攻击美国水务系统](#item-tech-news-2) ⭐️ 7.0/10
3. [OpenAI 模型 28 小时将 Etched 内核优化至峰值 97%](#item-tech-news-3) ⭐️ 7.0/10
4. [复旦大学团队研制可吞服“面条电池”，5 厘米一条储能 11 毫瓦时](#item-tech-news-4) ⭐️ 7.0/10
5. [前员工称两大 AI 公司重竞争胜于安全](#item-tech-news-5) ⭐️ 7.0/10
6. [谷歌第二名工程师因 AI 顾虑公开辞职](#item-tech-news-6) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 声称证明 BSD 秩猜想并完成 Lean 验证](https://www.alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 8.0/10

据该帖转述，OpenAI 于 12 月 19 日发布论文，声称证明了有理数域 Q 上所有椭圆曲线的 BSD 猜想秩等式，即 E\(Q\) 的秩等于 L\(E,s\) 在 s=1 处的零点阶数，并在 GitHub 公开了配套的 Lean 形式化说明。若该声明准确，这一结果将直接解决 BSD 猜想最核心的秩部分，而非仅验证有限个特例。帖文还称同批成果证明了数域上阿贝尔簇的 Tate–Shafarevich 群有限、Q 上椭圆曲线 L 函数的黎曼猜想，以及全局函数域上的完整 BSD 公式。Lean 验证涵盖上述内容，但不包括高阶对称幂的推广；由于现有材料仅为 Telegram 转述，尚缺论文作者、完整论证及可直接核验的 GitHub 链接，相关声明仍需独立核实。

telegram · zaihuapd · 12月20日 01:54

**「背景」** ...

**「影响与核验范围」** 若该声明成立，它将解决 BSD 猜想长期未决的核心秩等式，并通过 Lean 形式化为相关证明提供机器可核验的验证材料；但现有公开项目说明仅明确列出秩至多 1 的情形，而所称完整公式仍有特定 Selmer 条件，因此“适用于所有椭圆曲线”的范围仍需完整论文与代码核验。

<details><summary>参考链接</summary>
<ul>
<li>A Topological Perspective on the Birch and Swinnerton–Dyer Conjecture</li>
<li>Complete verification of strong BSDfor many modular abelian surfaces over 𝐐</li>
<li><a href="https://gradientdamage.com/videos/birch-and-swinnerton-dyer-conjecture-bsd-openai-claims-full-formula/">Birch and Swinnerton-Dyer Conjecture ( BSD ): OpenAI Claims Full...</a></li>
<li><a href="https://ai.satyajit.si/articles/openai-math">openai /math: 372 claimed theorems, 26 million lines of Lean , and what...</a></li>

</ul>
</details>

**标签**: `#BSD猜想`, `#椭圆曲线`, `#Lean形式化`, `#数学证明`

---

<a id="item-tech-news-2"></a>
### [此前未知的 Turntag 恶意软件攻击美国水务系统](https://www.theregister.com/security/2026/12/19/never-before-seen-cyberweapon-used-in-us-water-system-attacks/5317848) ⭐️ 7.0/10

《The Register》报道称，攻击美国水务系统基础设施的事件中出现了此前未知的工业控制系统（ICS）恶意软件 Turntag。Turntag 是目前已知的第十种 ICS 恶意软件，其出现凸显了关键基础设施面临的网络安全风险。由于现有内容未披露其代码特征、攻击入口、受影响单位或造成的后果，目前无法判断相关水务系统是否受到运营中断或实际损害。

rss · The Register · 12月19日 10:39

**「背景」** 工业控制系统（ICS）恶意软件面向用于监控和自动化关键基础设施的控制器及相关设备；其中，可编程逻辑控制器（PLC）负责执行工业控制逻辑，因此针对这类设备的攻击可能影响水务等实体流程。Dragos 将 TURNTAG 列为已知的第 10 种 ICS 恶意软件，并称 STRUVITE 利用它攻击了互联网暴露的 PLC，这为理解 Turntag 是关键基础设施安全领域中的罕见新发现提供了必要背景。

**「影响」** 此次攻击已产生可验证的现实后果：2026 年 7 月，伊朗关联组织“Struvite”使用基于 Pylogic 的 Turntag 恶意软件攻击了美国至少 9 个州的 100 多家水务机构，其中一座水厂被完全下线、另一处设施一度停运，佐治亚州一家水务公司被迫发布煮沸用水公告。Dragos 评估认为 Turntag 技术相对简单且可能借助大语言模型辅助编写，表明此类针对 PLC 的攻击门槛较低、存在被进一步复现的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.dragos.com/blog/turntag-ics-malware-struvite">TURNTAG ICS Malware: What Asset Owners Should Do - Dragos</a></li>
<li>Dragos Identifies Turntag, Tenth ICS Malware, Used in US Water Utility Attack – Archyde</li>
<li>Turntag: Python PLC-manipulation malware (built on Pylogic) used by Iran-linked &#x27;Struvite&#x27; in July 2026 attacks on US water utilities; assessed by Dragos as simple and likely LLM-assisted</li>
<li>Iran&#x27;s Simple AI-Coded Malware Hit US Water Systems | The Neural Feed</li>

</ul>
</details>

**标签**: `#cybersecurity`, `#industrial-control-systems`, `#malware`, `#critical-infrastructure`, `#water-security`

---

<a id="item-tech-news-3"></a>
### [OpenAI 模型 28 小时将 Etched 内核优化至峰值 97%](https://openai.com/index/faster-inference-with-etched/) ⭐️ 7.0/10

OpenAI 宣布与芯片公司 Etched 合作，由一个此前未接触 Etched 架构的模型仅凭架构文档，从零编写并优化 Kimi-K3 Gated MLA 推理内核，在 28 小时内达到 roofline 峰值的 97%。在已调优的 Kimi-K3 上，该模型又用 30 小时将单芯片 prefill 吞吐提高 14.2%，生成输出的余弦相似度超过 0.999。Etched 报告称，DeepSeek-V3.1 671B 的解码吞吐在并发数分别为 1、16、256 时提升 27%、49% 和 116%，Kimi KDA Decode 内核在并发 8 时提升 21.25%。这些结果展示了模型自动开发架构专用推理软件及性能优化的潜力，但公开信息的方法细节有限，相关收益尚缺乏独立验证。

telegram · zaihuapd · 12月19日 04:18

**「推理内核与 Roofline」** 推理内核是针对特定芯片架构编写、将模型算子映射为硬件操作的高性能软件代码；其速度通常受计算能力和内存带宽约束，因此“roofline”代表特定工作负载可达到的理论上限，97%表示内核接近这一上限，并不等同于整个模型的端到端性能。OpenAI 与 Etched 的合作探索了由模型自动生成并优化陌生芯片架构所需的专用内核，这类工作过去通常需要工程师熟悉硬件细节并手工完成性能调优。

**「潜在工程影响」** 若 OpenAI 与 Etched 的结果可复现，这类面向陌生芯片架构的自动内核生成与优化流程可减少人工编写和调优推理内核的工作，并使 DeepSeek-V3.1 671B 在并发 1 至 256 时的解码速度提升 27% 至 116%。目前证据主要来自 OpenAI 公告及媒体转述，缺乏独立验证，实际可迁移性与收益仍待确认。

<details><summary>参考链接</summary>
<ul>
<li>From better models to faster inference with Etched | OpenAI</li>
<li>OpenAI models get unfamiliar chips to 97% of peak speed in 28 hours</li>
<li><a href="https://www.unite.ai/openai-models-optimize-inference-on-unfamiliar-etched-hardware/">OpenAI Models Optimize Inference on Unfamiliar Etched ...</a></li>

</ul>
</details>

**标签**: `#AI-generated kernels`, `#Inference optimization`, `#AI for chip design`, `#OpenAI`, `#Etched`

---

<a id="item-tech-news-4"></a>
### [复旦大学团队研制可吞服“面条电池”，5 厘米一条储能 11 毫瓦时](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 7.0/10

复旦大学团队研发出以胃液为电解质、可吞服且能向植入设备供电的“面条电池”，但距离人体长期应用仍有关键障碍。

telegram · zaihuapd · 12月19日 11:44

**标签**: `#植入式医疗设备`, `#可吞服电池`, `#能量存储`, `#生物医学工程`, `#科研进展`

---

<a id="item-tech-news-5"></a>
### [前员工称两大 AI 公司重竞争胜于安全](https://news.google.com/rss/articles/CBMimAFBVV95cUxObVRwNFJPTzZWeU1KTnp0MXJuZm5ibWJHQnloQlR2S0Z1d19pQ1pzelY5WHRlLXR1elRpblU3THdzM1d0bXJxSWlnVmdIREkzeGlXU1Jsb2ZKVk02bEJnWmRhc2tFSElaT1Y1amRmN01oSHVUY2twR1JwckcwVHRwXzlNcUhwNnNoUWRvZVBkWC1Td01hRGJCZg?oc=5) ⭐️ 7.0/10

NPR 报道称，OpenAI 和 Anthropic 的前员工认为，两家公司将赢得竞争置于安全考量之上。这一说法涉及前沿 AI 企业如何在商业竞争与安全责任之间取舍，并引发对 AI 治理和行业问责的讨论。不过，当前材料仅提供标题，未包含相关访谈、指控细节、公司回应或支持证据，因此无法评估这些说法的具体范围与可核实性。

google\_news · NPR · 12月19日 10:00

**「背景」** “AI 安全”通常指实验室为降低模型研发与部署风险而设置的评估、保障和治理机制；“赢得竞争”则涉及模型能力、商业化和行业地位。NPR 报道称，OpenAI 与 Anthropic 的前员工通过诉讼文件指控，两家公司领导层曾放松安全承诺，因此事件同时涉及前沿 AI 的安全治理与市场竞争压力。

**「影响」** 前员工的公开指证及宣誓证词正把 OpenAI、Anthropic 的商业激励与安全标准冲突带到美国立法者和相关诉讼中，可能推动更严格的前沿 AI 监管。不过，这些指控尚不等同于监管认定，其实际影响仍取决于后续调查与立法进程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.npr.org/2026/12/19/nx-s1-6081685/openai-anthropic-prioritized-winning-over-safety">Former employees allege AI labs set safety aside to win : NPR</a></li>
<li><a href="https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/">Former AI researchers allege OpenAI and Anthropic bent safety ...</a></li>
<li><a href="https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/">Ex-OpenAI and Anthropic safety insiders turn to lawmakers to ...</a></li>
<li><a href="https://www.timesnownews.com/technology-science/former-employees-accuse-openai-anthropic-of-putting-profits-ahead-of-public-safety-article-156686183">Former Employees Accuse OpenAI, Anthropic Of Putting Profits ...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#OpenAI`, `#Anthropic`, `#AI governance`, `#industry accountability`

---

<a id="item-tech-news-6"></a>
### [谷歌第二名工程师因 AI 顾虑公开辞职](https://news.google.com/rss/articles/CBMi3AFBVV95cUxPVDFRbi1MNEs2RXFLaEpsVTIzeTFWakVwUGlrVUFZR2NCSTRYdElISk9zMUhYdlppX1NGdk9OX19Jd2ZfMDU5WVJwTDlDY205S0JydUtmNzdmN2hNeHB5VjJ3ZW9kMnVySTAzaTVhLWRpTl9OUzhaWlRJc3FNVGl3WFktcVdTMmxSZkpHdkFybDExUE1OTGhiU1NqQjM1RmZlMV9tQ3Z0QUFJTC03QXBSSzdKUkpPOVRvOUdCWnE1TUtWZDlqMWxpMDA3LTQ2VmhXb1VLSUlkeFJWZ3M2?oc=5) ⭐️ 6.0/10

《The Tribune-Democrat》的一则报道标题称，谷歌第二名工程师因对公司 AI 工作的担忧而公开辞职。连续出现此类公开离职，意味着相关争议可能已在谷歌内部形成可见的人员分歧，但“第二位”所对应的前一位工程师及两起事件的关系未在摘录中说明。现有材料仅含标题，未披露辞职者姓名、岗位、具体技术或治理问题、公开说明、任职时间以及谷歌的回应，也没有可供核验的原始声明。因此，目前可以确认的只有媒体标题所述事件，无法据此判断其对谷歌 AI 项目、团队稳定性或 AI 治理的实际影响。

google\_news · The Tribune-Democrat · 12月19日 11:00

**「背景」** 这起事件延续了 Google 内部围绕 AI 安全及军事用途的公开争议：AI 先驱 Geoffrey Hinton 于 2023 年离开 Google，以便更自由地表达对相关风险的担忧。报道还称，Klingner 在解释离职时表示，Google 违背了不开发用于军事目的的 AI 的承诺；不过现有材料未说明他的具体职位、承诺的完整措辞及 Google 的回应。

**「对谷歌 AI 治理的影响」** 谷歌失去一名曾领导可解释性团队三年的工程负责人，并公开暴露围绕 AI 安全的内部异议，可能加大外界对其 AI 研发治理与问责机制的审视；现有信息尚不能证明具体产品、用户或行业标准已受到影响。

<details><summary>参考链接</summary>
<ul>
<li>AI safety fears prompt second public Google engineer resignation | AP News</li>
<li>Second Google engineer resigns publicly over AI concerns – NBC New York</li>
<li>Second Google engineer resigns publicly amid AI concerns - WTAE</li>
<li>AI safety fears prompt second public Google engineer resignation | AP News</li>
<li>Another leading Google engineer resigns, warning AI is &#x27;going too fast&#x27; | CBC News</li>
<li>READ IT: Google Engineer’s Chilling Statement as He Quits Over AI Fears</li>

</ul>
</details>

**标签**: `#Google`, `#artificial intelligence`, `#engineer resignation`, `#AI governance`

---