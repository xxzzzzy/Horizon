---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 57 items, 9 important content pieces were selected

---

**Technology News**
1. [Nvidia Now Uses 6–9% of Global EUV Capacity](#item-tech-news-1) ⭐️ 8.0/10
2. [Asahi Linux 7.4 Progress Report Details Apple Silicon Work](#item-tech-news-2) ⭐️ 8.0/10
3. [SK Hynix Begins Early HBM4E Production](#item-tech-news-3) ⭐️ 8.0/10
4. [Google Adds Gemini Cryptanalysis Safeguards](#item-tech-news-4) ⭐️ 7.0/10
5. [Serving Public Git Repos with Static Hosting](#item-tech-news-5) ⭐️ 6.0/10
6. [Agentic Engineering’s Impact on Open Source](#item-tech-news-6) ⭐️ 6.0/10
7. [China’s EV Rise Challenges U.S. Automakers](#item-tech-news-7) ⭐️ 6.0/10
8. [Asia-Pacific Ends 2026 on High Cyber Alert](#item-tech-news-8) ⭐️ 6.0/10
9. [Geoffrey Hinton Calls for Government AI Risk Controls](#item-tech-news-9) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Nvidia Now Uses 6–9% of Global EUV Capacity](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 8.0/10

Epoch AI estimates that Nvidia’s AI chips now consume roughly 6–9% of global extreme-ultraviolet lithography \(EUV\) manufacturing capacity, up from about 1% in 2023. The increase shows that advanced AI hardware production is becoming a significant user of a scarce semiconductor-manufacturing input, alongside high-bandwidth memory and other data-center components. Because EUV production is highly concentrated, the estimate highlights a potential supply-chain constraint on the pace of AI hardware expansion. The item does not provide the underlying methodology or enough data to independently verify the allocation.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「EUV lithography and AI chips」** Extreme-ultraviolet \(EUV\) lithography uses specialized machines to print the finest features on advanced semiconductor dies at production scale, and Dutch company ASML is currently the only manufacturer of those systems. Nvidia’s AI accelerators also depend on high-bandwidth memory \(HBM\), whose production requires additional EUV exposures and accounted for about 60% of the estimated increase in Nvidia-related EUV use.

**「Impact on AI chip supply chains」** For the AI hardware supply chain, the binding constraint is now lithography machine time rather than chip demand alone: ASML raised its 2026 sales outlook and its shares rose roughly 5% as memory makers and foundries accelerated EUV and DUV investment, with AI demand, export controls and scarce ASML capacity all converging at a single tollbooth in Veldhoven. Because ASML is the only maker of EUV tools, accelerator supply for Nvidia and for hyperscalers&\#x27; in-house TPU programs depends on one Dutch company&\#x27;s output cadence, making that concentration a standing constraint on AI hardware availability.

**「Community Discussion」** Commenters focused on the concentration risk, noting that EUV production depends on a single Dutch company and that disruption at one supplier could slow AI hardware expansion. One commenter highlighted HBM as roughly half of EUV capacity, while others speculated about China’s eventual ability to produce EUV tools and a future in which energy and heat, rather than silicon, become the main computing constraints; these broader claims were not independently substantiated in the discussion.

<details><summary>References</summary>
<ul>
<li><a href="https://epoch.ai/data-insights/nvidia-euv-capacity-share">Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% ...</a></li>
<li><a href="https://news.lavx.hu/article/nvidia-s-ai-chips-use-6-9-of-world-euv-capacity-up-from-1-in-2023">Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% ...</a></li>
<li><a href="https://www.linkedin.com/posts/arunkumark-cuda_asml-semiconductors-lithography-activity-7479538816349798400-bOc2">ASML Shares Surge 5% Amid EUV Lithography Demand | LinkedIn</a></li>
<li><a href="https://news.crashbytes.com/analysis/meta-google-tpu-asml-euv-ai-chip-supply-chain-2026">Meta&#x27;s Multibillion-Dollar Google TPU Deal, ASML &#x27;s EUV Breakthrough...</a></li>
<li><a href="https://www.implicator.ai/asml-didnt-raise-guidance-because-ai-is-booming-it-raised-it-because-machine-time-is-scarce/">ASML raises 2026 outlook as chip capacity tightens</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#EUV lithography`, `#semiconductor supply chains`, `#Nvidia`

---

<a id="item-tech-news-2"></a>
### [Asahi Linux 7.4 Progress Report Details Apple Silicon Work](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

The Asahi Linux 7.4 progress report details ongoing work to improve Linux compatibility with Apple silicon. A major focus is reverse engineering Apple trackpad behavior, including the role of the Taptic Engine, alongside analysis of audio sample-rate handling. The project presents the work as incremental hardware-support progress rather than a sweeping platform overhaul. Overall, the report gives systems and kernel developers technical insight into Apple-specific hardware behavior under Linux.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** Asahi Linux develops Linux support for Apple silicon, whose hardware behavior is often undocumented and must be reverse-engineered so compatible kernel drivers can be written. Its progress reports follow work proposed for upstream Linux, including reconstruction of trackpad and Taptic Engine behavior and audio sample-rate configuration, with the Linux 7.4 cycle featuring additional patches submitted to kernel mailing lists.

**「Impact」** The reverse-engineering findings can help kernel and systems developers implement more faithful trackpad and audio behavior on Apple silicon, advancing compatibility incrementally rather than signaling complete platform support.

**「Community Discussion」** Commenters broadly praised the project&\#x27;s updates and singled out the trackpad and sample-rate reverse engineering as particularly informative; one NixOS user on an M1 Pro said they prefer Asahi Linux for their use case. Others remain cautious, citing Touch ID support as a prerequisite and historical concerns about battery life and sleep behavior, while asking whether recent versions have improved those areas.

<details><summary>References</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7 . 4 - Asahi Linux</a></li>
<li>Progress Report: Linux 7.4 - Asahi Linux</li>

</ul>
</details>

**Tags**: `#asahi-linux`, `#apple-silicon`, `#reverse-engineering`, `#linux-kernel`, `#hardware-support`

---

<a id="item-tech-news-3"></a>
### [SK Hynix Begins Early HBM4E Production](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

On December 27, SK Hynix announced that it had completed development of HBM4E for next-generation AI workloads and begun mass production ahead of schedule, starting with an eight-layer 32 GB stack built from eight vertically stacked 32 Gb DRAM dies. The product uses sixth-generation 10-nanometer-class DRAM, a 12-nanometer base die, and Advanced MR-MUF packaging, delivering per-pin speeds above 16 Gbps and more than 20% better energy efficiency than HBM4. SK Hynix has also been sampling a 12-layer 48 GB HBM4E configuration since June. The launch intensifies competition with Samsung Electronics, while the source does not provide data on production yields, costs, or actual deployment impact.

telegram · zaihuapd · Dec 27, 06:06

**「HBM4E Background」** HBM \(high-bandwidth memory\) combines vertically stacked DRAM dies with a base logic die, giving AI accelerators access to greater memory capacity in a compact package. HBM4E is SK hynix’s next generation after HBM4: the company began supplying 12-high, 48 GB HBM4E samples to major customers in June 2026 before announcing early mass production of an 8-high, 32 GB design in December. These products use Advanced MR-MUF packaging, while the mass-production version also employs 32 Gb 1c DRAM and a 12 nm base die.

**「Impact」** For AI hardware vendors and data-center operators, SK hynix’s early HBM4E mass production could make 32 GB eight-layer modules with over 16 Gbps per-pin speed and more than 20% better energy efficiency than HBM4 available for qualification sooner, potentially easing AI-system bandwidth and power constraints. Shipment timing, yields, costs, and realized system savings remain unconfirmed.

<details><summary>References</summary>
<ul>
<li><a href="https://component.eetrend.com/content/2026-06/c8146bd7-d4ad-41d0-9a99-cfc09b42953d-100601952.html">SK 海 力 士 开始供应下一代面向AI的存储器“ HBM 4 E ” 12 层 堆叠样品 | 元件网</a></li>
<li><a href="https://news.skhynix.com/en/mass-production-hbm4e/">SK hynix Completes Development and Begins Mass Production of...</a></li>
<li>SK海力士提前量产HBM4E AI内存竞争日趋升温_芯片_向多家_带宽</li>
<li>SK海力士提前量产HBM4E，能效增两成12月27日，韩国存储芯片厂商SK海力士宣布完成第7代高带宽内存HBM4E开发并 - 掘金</li>
<li>SK海力士抢跑HBM4E量产，但HBM市场格局或将生变_新浪科技_新浪网</li>

</ul>
</details>

**Tags**: `#HBM4E`, `#AI内存`, `#DRAM`, `#先进封装`, `#SK海力士`

---

<a id="item-tech-news-4"></a>
### [Google Adds Gemini Cryptanalysis Safeguards](https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/) ⭐️ 7.0/10

Google DeepMind is rolling out cryptanalysis safeguards for the latest Gemini models, Carbon and Neon, and updating its Generative AI Prohibited Use Policy to prohibit using its models to weaken widely used cryptography. The safeguards are intended to block requests that break common cryptographic schemes, undermine hardness assumptions, or reduce gaps between computational complexity classes where that affects cryptography. Google says the restrictions should affect only a limited number of specific requests, while defensive security, post-quantum migration, code review, and other security work remain available. It also acknowledges that dual-use guardrails can cause unnecessary refusals and says it is refining them to reduce false positives.

rss · TechCrunch · Dec 27, 19:32

**「Why It Matters」** Modern cryptography protects private communications, financial systems, software updates, and cloud infrastructure, but advances in AI-assisted cryptanalysis and quantum computing are raising concerns about widely deployed schemes. On December 2, the National Security Agency, Cybersecurity and Infrastructure Security Agency, and Office of the National Cyber Director urged an accelerated migration to post-quantum encryption, and Google joined seven other AI labs and internet companies in pledging support for the transition.

**「Practical Effect」** Gemini users will still be able to port code to post-quantum cryptography, secure software with cryptographic libraries, conduct security reviews, and perform defensive operations, but requests that materially weaken cryptography may be refused. Researchers can also continue educational study and generating or checking mathematical proofs, subject to the acknowledged risk of false-positive refusals.

**Tags**: `#AI safety`, `#cryptography`, `#Google Gemini`, `#AI security`, `#model guardrails`

---

<a id="item-tech-news-5"></a>
### [Serving Public Git Repos with Static Hosting](https://simonwillison.net/2026/Dec/27/git-repos-static/) ⭐️ 6.0/10

Alex Chan migrated their public projects from GitHub to their own static hosting by using Git&\#x27;s dumb HTTP protocol. The approach serves a read-only repository as ordinary static files over HTTP, allowing it to work with static-site infrastructure rather than requiring a dynamically operated Git server. This provides open-source maintainers with a way to retain self-hosted repository access without depending on a platform such as GitHub. The source presents the technique as practical and technically interesting, but provides no evidence of broad adoption or major novelty.

rss · Simon Willison · Dec 27, 12:25

**「How the Dumb Protocol Works」** Git&\#x27;s dumb protocol exposes the files and metadata needed for read-only repository access as static HTTP resources. This allows standard static hosting to serve repository data for cloning and fetching, although it does not support operations such as pushing changes.

**「Practical for Public Project Hosting」** The technique gives maintainers of public projects a practical way to self-host Git repository access on static infrastructure and move projects away from a platform such as GitHub without running a full Git server.

**Tags**: `#git`, `#static-hosting`, `#open-source`, `#developer-tools`

---

<a id="item-tech-news-6"></a>
### [Agentic Engineering’s Impact on Open Source](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 6.0/10

Simon Willison highlights Armin Ronacher’s year-end assessment of agentic engineering, arguing that its effects will be painful across software communities, including Python, Rust, and JavaScript. Ronacher says large language models were trained on freely available information while the leading companies increasingly close access to their models and technology, threatening the communities that fought for openly licensed software. He nevertheless sees some aspects of the transition as aligned with open-source values and emphasizes that the technology’s moral challenges and potential reconfiguration of labor require broader participation. Willison agrees that developers and maintainers who have opted out of agentic engineering are especially important to include because their experience and perspectives can help guide the response.

rss · Simon Willison · Dec 27, 11:54

**「Context for Agentic Engineering」** Agentic engineering refers to software development workflows increasingly performed with AI models and coding agents, a shift Ronacher says continued to surprise him even though he had previously expected model capabilities to peak. He frames its social context in the history of the open-source and free-software movements: models are trained on openly available information, while the companies developing them increasingly restrict access to their systems.

**「Impact」** Python, Rust, and JavaScript development communities are likely to face labor and ecosystem disruption from agentic engineering, while open-source maintainers also confront the risk that model companies restrict access to systems trained on publicly available information.

<details><summary>References</summary>
<ul>
<li><a href="https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/">Endings and Beginnings | Armin Ronacher&#x27;s Thoughts and Writings</a></li>
<li><a href="https://simonwillison.net/2026/Dec/27/endings-and-beginnings/">Endings and Beginnings - simonwillison.net</a></li>
<li><a href="https://protocol.supply/@content/web/web/2026-12-27-armin-ronacher-endings-and-beginnings">Armin Ronacher: agents are leaving the loop, and slow systems ...</a></li>
<li><a href="https://www.aiho.dev/en/i/eaf246a9-7a35-47ef-8ecb-a03e77a70eb0">Endings and Beginnings: The Current State of Agentic ...</a></li>

</ul>
</details>

**Tags**: `#agentic engineering`, `#AI-assisted development`, `#open source`, `#software ecosystem`

---

<a id="item-tech-news-7"></a>
### [China’s EV Rise Challenges U.S. Automakers](https://www.theverge.com/policy/1060125/michael-dunne-car-wars-china-ev-tsunami-detroit) ⭐️ 6.0/10

The Verge, in an analysis by Andrew J. Hawkins, examines how competition from China’s electric-vehicle industry has become a major strategic challenge for U.S. automakers, framing the shift as an “existential threat.” The available excerpt introduces Michael Dunne, whose experience growing up in Detroit, studying Chinese languages, and moving to China positions him to observe the global auto industry’s transformation. It does not provide a publication date, specific Chinese EV models or manufacturers, sales figures, policy developments, or comparisons with U.S. automakers. Consequently, the headline’s severity can be reported, but the scale, mechanisms, and likely effects of the threat cannot be established from the supplied material.

rss · The Verge · Dec 27, 12:00

**「Background」** Michael Dunne is an auto-industry veteran and author of Car Wars who grew up in Detroit, studied Chinese, and later moved to China to observe its vehicle market from close range. His Q&amp;A frames Tesla’s success as an inadvertent catalyst for China’s EV boom and argues that legacy automakers’ software shortcomings leave Detroit poorly prepared to compete.

**「Impact on US automakers」** US automakers face the risk of losing domestic market share and technological leadership to lower-cost Chinese EVs, prompting a reported 15-year US ban intended to protect the industry, although Michael Dunne argues that restricting Chinese vehicles could also limit competition in strategically important batteries, sensors, and defense-related technologies.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theverge.com/policy/1060125/michael-dunne-car-wars-china-ev-tsunami-detroit">How China’s EVs became an existential threat to the US</a></li>
<li><a href="https://mediator.com.tr/en/news/how-chinas-evs-became-an-existential-threat-to-the-us-md11b36ccfbbda3b8d">How China’s EVs became an existential threat to the US</a></li>
<li><a href="https://www.theguardian.com/business/2026/dec/22/us-bans-chinese-electric-cars-impacts">US bans Chinese cars for 15 years despite global shift to electric ...</a></li>
<li><a href="https://www.politico.com/news/magazine/2026/12/07/china-evs-imports-bernstein-biden-01195295">Why Is America Protecting An Industry It Doesn’t Want? - POLITICO</a></li>

</ul>
</details>

**Tags**: `#electric vehicles`, `#automotive industry`, `#China`, `#US technology competition`

---

<a id="item-tech-news-8"></a>
### [Asia-Pacific Ends 2026 on High Cyber Alert](https://techcrunch.com/2026/12/27/asia-pacific-ends-2026-on-high-cyber-alert/) ⭐️ 6.0/10

...

rss · TechCrunch · Dec 27, 17:00

**「Broader Cyberattack Context」** The incidents occurred amid a wider rise in AI-linked cyberattacks targeting financial systems worldwide that began in late September 2026, according to a Caixin report cited by TechCrunch. China’s reported payment-sector attacks were part of a broader holiday-weekend pattern across Asia that also included breaches affecting Japanese government data, prompting increased vigilance by companies and regulators.

**「Operational and Privacy Impact」** The reported breaches put millions of people’s personal information at risk across Asia-Pacific and create an urgent containment and investigation burden for affected organizations, particularly China’s payment sector. The report does not confirm downstream fraud or service disruption, and the attack’s AI involvement remains suspected rather than established.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/27/asia-pacific-ends-2026-on-high-cyber-alert/">Asia - Pacific ends 2026 on high cyber alert | TechCrunch</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-27/china-payment-accounts-hit-in-christmas-eve-cyberattacks-caixin">Asia Nations Face New Cyber Attacks as Hackers... - Bloomberg</a></li>
<li>Asia-Pacific ends 2026 on high cyber alert | TechCrunch</li>
<li>Asia-Pacific ends 2026 on high cyber alert</li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI-assisted attacks`, `#data breaches`, `#payment systems`, `#Asia-Pacific`

---

<a id="item-tech-news-9"></a>
### [Geoffrey Hinton Calls for Government AI Risk Controls](https://news.google.com/rss/articles/CBMiY0FVX3lxTE1yR3J4enRtRzlPVWQxM2p0T0UwWXpMMURWWDlYRXpBR2xJNGtORy1DMy11ZGFCbFNmZWRMODNDeXplMFZpM2lKck9BbWJyOGRVd0pzRGxIUDFTcFplNFF3Y0RDMA?oc=5) ⭐️ 6.0/10

Peradaban.id reports that Geoffrey Hinton is urging governments to impose controls on AI risks. The supplied item contains only a headline and Google News attribution to Peradaban.id, without accompanying article text, a date, quotations, specific policy proposals, or supporting evidence. The available material therefore does not establish what measures Hinton proposed, which governments he addressed, or how the appeal might translate into policy.

google\_news · Peradaban.id · Dec 27, 17:44

**「Background」** Geoffrey Hinton helped pioneer the neural-network techniques underlying modern AI, received a Nobel Prize for that work, and has spent years publicly warning about risks from increasingly capable systems. The reported appeal for government controls continues that debate, although the supplied headline does not identify a particular policy, jurisdiction, date, or primary statement supporting the claim.

**「Potential governance pressure」** For AI developers and deployers, the likely near-term consequence is increased pressure on governments to create enforceable controls for advanced-model risks, potentially affecting how models are developed and released; however, the supplied report identifies no enacted rule or concrete compliance deadline.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ted.com/talks/geoffrey_hinton_the_godfather_of_ai_on_the_risks_that_worry_him_most">Geoffrey Hinton: The &quot;godfather of AI&quot; on the risks that ...</a></li>
<li><a href="https://sdgnews.com/geoffrey-hinton-ai-safety-warning-governments/">Geoffrey Hinton &#x27;s Warning: Capability Is Outrunning Control</a></li>
<li><a href="https://wayintoai.com/ref/geoffrey-hinton">Geoffrey Hinton | Way Into AI</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI governance`, `#AI policy`, `#Geoffrey Hinton`

---