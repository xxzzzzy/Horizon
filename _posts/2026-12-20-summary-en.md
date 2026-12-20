---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20
lang: en
---

> From 57 items, 6 important content pieces were selected

---

**Technology News**
1. [OpenAI&\#x27;s Claimed BSD Rank Proof and Lean Verification](#item-tech-news-1) ⭐️ 8.0/10
2. [Turntag Identified in US Water-System Attacks](#item-tech-news-2) ⭐️ 7.0/10
3. [OpenAI Reports 97% Roofline AI-Generated Inference Kernel](#item-tech-news-3) ⭐️ 7.0/10
4. [复旦大学团队研制可吞服“面条电池”，5 厘米一条储能 11 毫瓦时](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI and Anthropic accused of prioritizing competition over safety](#item-tech-news-5) ⭐️ 7.0/10
6. [Second Google Engineer Resigns Over AI Concerns](#item-tech-news-6) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI&\#x27;s Claimed BSD Rank Proof and Lean Verification](https://www.alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 8.0/10

A Telegram post claims that OpenAI released a paper on December 19 proving the rank-equality form of the Birch and Swinnerton-Dyer conjecture for every elliptic curve over the rational numbers: the rank of E\(Q\) equals the order of vanishing of L\(E,s\) at s=1. It says the same work proves that Tate–Shafarevich groups of abelian varieties over number fields are finite, establishes the Riemann hypothesis for L-functions of elliptic curves over Q, and derives the full BSD formula for global function fields. The accompanying Lean documentation reportedly formalizes these results, while extensions involving higher symmetric powers are excluded. However, the supplied material is only a secondary Telegram summary linking to alphaXiv and GitHub, without paper authors, the full argument, or repository details, so the claims cannot be independently verified from the available evidence.

telegram · zaihuapd · Dec 20, 01:54

**「Context」** The Birch–Swinnerton-Dyer \(BSD\) conjecture predicts that, for an elliptic curve E over the rationals, the rank of its rational-point group E\(Q\) equals the order of vanishing of its L-function L\(E,s\) at s = 1; this equality is known as the BSD rank conjecture and is a central part of the broader BSD conjecture. Earlier work established the conjecture for a majority of elliptic curves over Q and developed a topological formulation linking the rank to the L-function, while related computational and formal-verification efforts have addressed strong BSD for some higher-dimensional cases. The item’s claimed OpenAI result is significant in this context because it purports to cover all elliptic curves over Q and to include Lean proofs, although the supplied Telegram post itself does not provide independently verifiable paper and repository details.

**「Practical impact」** For mathematicians and Lean developers, the release could provide a reusable, machine-checked corpus for BSD-related arguments, with one technical overview reporting 372 claimed theorems across 26 million lines of Lean. Its practical value must be qualified because available technical summaries describe the BSD formalization as covering rank at most one—not the source’s claimed rank equality for every elliptic curve over ℚ—so researchers should verify the exported theorem statements and proofs before relying on the broader claim.

<details><summary>References</summary>
<ul>
<li>A Topological Perspective on the Birch and Swinnerton–Dyer Conjecture</li>
<li>Complete verification of strong BSDfor many modular abelian surfaces over 𝐐</li>
<li>A Topological Perspective on the Birch and Swinnerton–Dyer Conjecture</li>
<li><a href="https://ai.satyajit.si/articles/openai-math">openai /math: 372 claimed theorems, 26 million lines of Lean , and what...</a></li>

</ul>
</details>

**Tags**: `#BSD猜想`, `#椭圆曲线`, `#Lean形式化`, `#数学证明`

---

<a id="item-tech-news-2"></a>
### [Turntag Identified in US Water-System Attacks](https://www.theregister.com/security/2026/12/19/never-before-seen-cyberweapon-used-in-us-water-system-attacks/5317848) ⭐️ 7.0/10

Turntag is a previously unknown strain of industrial-control-system \(ICS\) malware associated with attacks on US water-system infrastructure. Its identification brings the total number of known ICS malware strains to 10, making it a notable addition to the limited catalog of malware targeting operational technology. The supplied report excerpt provides no details about Turntag&\#x27;s capabilities, affected systems, attack methods, operators, or operational consequences, so its significance is primarily its novelty and the critical-infrastructure sector involved.

rss · The Register · Dec 19, 10:39

**「Background」** Industrial-control-system \(ICS\) malware targets the programmable logic controllers and related operational technology used to run physical infrastructure. Dragos identified TURNTAG as the tenth known ICS malware strain and linked it to the STRUVITE group’s use against internet-exposed PLCs, with reporting indicating that the attacks affected more than 300 CompactLogix controllers at U.S. water and energy sites.

**「Operational Impact」** The reported consequences included one facility being temporarily taken offline, a Georgia utility issuing a boil-water advisory, and more than 100 water utilities across at least nine US states being affected.

<details><summary>References</summary>
<ul>
<li><a href="https://www.dragos.com/blog/turntag-ics-malware-struvite">TURNTAG ICS Malware: What Asset Owners Should Do - Dragos</a></li>
<li><a href="https://thetechnews.com/story/dragos-turntag-ics-malware-us-water-systems">Dragos Exposes &#x27;Turntag,&#x27; 10th Known Industrial Cyberweapon ...</a></li>
<li>Dragos Identifies Turntag, Tenth ICS Malware, Used in US Water Utility Attack – Archyde</li>
<li>Turntag: Python PLC-manipulation malware (built on Pylogic) used by Iran-linked &#x27;Struvite&#x27; in July 2026 attacks on US water utilities; assessed by Dragos as simple and likely LLM-assisted</li>
<li>Iran&#x27;s Simple AI-Coded Malware Hit US Water Systems | The Neural Feed</li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#industrial-control-systems`, `#malware`, `#critical-infrastructure`, `#water-security`

---

<a id="item-tech-news-3"></a>
### [OpenAI Reports 97% Roofline AI-Generated Inference Kernel](https://openai.com/index/faster-inference-with-etched/) ⭐️ 7.0/10

OpenAI reports that a model previously unfamiliar with Etched’s architecture used the company’s documentation to create and optimize a Kimi-K3 Gated MLA inference kernel from scratch, reaching 97% of the theoretical roofline in 28 hours. On an already tuned Kimi-K3 system, the model spent 30 hours increasing single-chip prefill throughput by 14.2% while maintaining an output cosine similarity above 0.999. Reported DeepSeek-V3.1 671B decoding gains were 27%, 49%, and 116% at concurrency levels of 1, 16, and 256, respectively, while a Kimi KDA decode kernel improved by 21.25% at concurrency 8. The announcement provides concrete benchmark results, but the brief source includes limited methodological detail and no independent validation, so the reported gains remain provisional.

telegram · zaihuapd · Dec 19, 04:18

**「Background」** An inference kernel is low-level, chip-specific software that implements a model operation, so optimizing it requires matching the workload to the processor’s compute and memory characteristics. In this context, achieving 97% of roofline means the generated Kimi-K3 Gated MLA kernel reached 97% of the theoretical performance ceiling imposed by those hardware limits.

**「Practical Impact」** For organizations running the supported models on Etched hardware, the results suggest substantially higher decoding throughput without a fully manual kernel-optimization cycle: OpenAI reports gains of 27%, 49%, and 116% for DeepSeek-V3.1 671B at concurrency 1, 16, and 256, respectively, plus 21.25% for Kimi KDA at concurrency 8. The figures remain vendor-reported rather than independently validated, so their production impact is provisional.

<details><summary>References</summary>
<ul>
<li>From better models to faster inference with Etched | OpenAI</li>
<li><a href="https://www.unite.ai/openai-models-optimize-inference-on-unfamiliar-etched-hardware/">OpenAI Models Optimize Inference on Unfamiliar Etched ...</a></li>
<li><a href="https://explainx.ai/blog/openai-etched-kimi-k3-kernel-97-percent-roofline-28-hours-inference-december-2026">OpenAI Etched Kernel: 97% of Roofline in 28 Hours | explainx ...</a></li>

</ul>
</details>

**Tags**: `#AI-generated kernels`, `#Inference optimization`, `#AI for chip design`, `#OpenAI`, `#Etched`

---

<a id="item-tech-news-4"></a>
### [复旦大学团队研制可吞服“面条电池”，5 厘米一条储能 11 毫瓦时](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 7.0/10

复旦大学团队研发出以胃液为电解质、可吞服且能向植入设备供电的“面条电池”，但距离人体长期应用仍有关键障碍。

telegram · zaihuapd · Dec 19, 11:44

**Tags**: `#植入式医疗设备`, `#可吞服电池`, `#能量存储`, `#生物医学工程`, `#科研进展`

---

<a id="item-tech-news-5"></a>
### [OpenAI and Anthropic accused of prioritizing competition over safety](https://news.google.com/rss/articles/CBMimAFBVV95cUxObVRwNFJPTzZWeU1KTnp0MXJuZm5ibWJHQnloQlR2S0Z1d19pQ1pzelY5WHRlLXR1elRpblU3THdzM1d0bXJxSWlnVmdIREkzeGlXU1Jsb2ZKVk02bEJnWmRhc2tFSElaT1Y1amRmN01oSHVUY2twR1JwckcwVHRwXzlNcUhwNnNoUWRvZVBkWC1Td01hRGJCZg?oc=5) ⭐️ 7.0/10

NPR reports that former employees accused OpenAI and Anthropic of prioritizing winning in the AI industry over safety. The supplied account does not identify the specific incidents, evidence, company responses, or scope of the employees’ claims, so their substance cannot be independently assessed from the headline alone. The allegations nevertheless raise consequential questions about internal accountability, AI governance, and industry oversight.

google\_news · NPR · Dec 19, 10:00

**「Context for the Safety Claims」** OpenAI and Anthropic are leading AI laboratories whose internal safety processes have been central to industry governance debates. The report centers on allegations made by former employees in lawsuit filings that leadership relaxed safety commitments under competitive pressure; because the supplied excerpt identifies neither the underlying filings nor any court findings, the allegations should not be treated as established facts.

**「Impact」** Former researchers’ sworn allegations are intensifying scrutiny of OpenAI and Anthropic’s safety practices and supporting calls for legislation to slow frontier AI development. The claims remain allegations, so their implications for the companies depend on further evidence and scrutiny.

<details><summary>References</summary>
<ul>
<li><a href="https://www.npr.org/2026/12/19/nx-s1-6081685/openai-anthropic-prioritized-winning-over-safety">Former employees allege AI labs set safety aside to win : NPR</a></li>
<li><a href="https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/">Former AI researchers allege OpenAI and Anthropic bent safety ...</a></li>
<li><a href="https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/">Ex-OpenAI and Anthropic safety insiders turn to lawmakers to ...</a></li>
<li><a href="https://www.timesnownews.com/technology-science/former-employees-accuse-openai-anthropic-of-putting-profits-ahead-of-public-safety-article-156686183">Former Employees Accuse OpenAI, Anthropic Of Putting Profits ...</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#OpenAI`, `#Anthropic`, `#AI governance`, `#industry accountability`

---

<a id="item-tech-news-6"></a>
### [Second Google Engineer Resigns Over AI Concerns](https://news.google.com/rss/articles/CBMi3AFBVV95cUxPVDFRbi1MNEs2RXFLaEpsVTIzeTFWakVwUGlrVUFZR2NCSTRYdElISk9zMUhYdlppX1NGdk9OX19Jd2ZfMDU5WVJwTDlDY205S0JydUtmNzdmN2hNeHB5VjJ3ZW9kMnVySTAzaTVhLWRpTl9OUzhaWlRJc3FNVGl3WFktcVdTMmxSZkpHdkFybDExUE1OTGhiU1NqQjM1RmZlMV9tQ3Z0QUFJTC03QXBSSzdKUkpPOVRvOUdCWnE1TUtWZDlqMWxpMDA3LTQ2VmhXb1VLSUlkeFJWZ3M2?oc=5) ⭐️ 6.0/10

A second Google engineer has publicly resigned over concerns about the company’s artificial-intelligence work, according to The Tribune-Democrat. The report indicates continuing internal dissent, but the supplied excerpt provides no details about the engineer’s role, the specific concerns raised, the technical or organizational implications, or Google’s response.

google\_news · The Tribune-Democrat · Dec 19, 11:00

**「Background」** Google has a history of prominent AI researchers leaving publicly over safety concerns: Geoffrey Hinton, the widely known &quot;Godfather of AI,&quot; quit his role at the company in 2023, a departure framed as giving him more freedom to speak about AI risks. The resignation reported here is characterized as the second such public exit, and reporting identifies the engineer as Klingner, who set up a website to explain the decision and said the company had broken a promise about the intended uses of its AI development.

**「Google Loses AI-Safety Leader」** Google has lost Neel Nanda, who led its interpretability team for three years, after he publicly resigned over AI-safety concerns and warned that AI development is moving too fast. The departure highlights internal dissent, but the available reports establish no immediate change to Google’s products, policies, or AI-development schedule.

<details><summary>References</summary>
<ul>
<li>AI safety fears prompt second public Google engineer resignation | AP News</li>
<li>Second Google engineer resigns publicly over AI concerns – NBC New York</li>
<li>Second Google engineer resigns publicly amid AI concerns - WTAE</li>
<li>AI safety fears prompt second public Google engineer resignation | AP News</li>
<li>Another leading Google engineer resigns, warning AI is &#x27;going too fast&#x27; | CBC News</li>
<li>READ IT: Google Engineer’s Chilling Statement as He Quits Over AI Fears</li>

</ul>
</details>

**Tags**: `#Google`, `#artificial intelligence`, `#engineer resignation`, `#AI governance`

---