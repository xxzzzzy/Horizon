---
layout: default
title: "Horizon Summary: 2026-12-05 (EN)"
date: 2026-12-05
lang: en
---

> From 117 items, 15 important content pieces were selected

---

**Technology News**
1. [sgl-project/sglang released v1.0.0](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic Proposes Shared Metrics for Measuring and Pacing Frontier AI](#item-tech-news-2) ⭐️ 8.0/10
3. [Chrome to reject P-256 HTTPS certificate chains in March 2027](#item-tech-news-3) ⭐️ 8.0/10
4. [Did AI Rediscover a Cryptographic Attack the NSA Has Known Since 2015?](#item-tech-news-4) ⭐️ 7.0/10
5. [California Law Adds Human-Agent Option for Chatbot Users](#item-tech-news-5) ⭐️ 7.0/10
6. [Robot dogs and drones win DARPA&\#x27;s disaster triage challenge](#item-tech-news-6) ⭐️ 7.0/10
7. [TSMC Adds $100 Billion to Arizona Expansion](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenEMR Users Urged to Patch Newly Disclosed Bugs](#item-tech-news-8) ⭐️ 7.0/10
9. [Phishing Devices Can Persist in Microsoft 365 Networks](#item-tech-news-9) ⭐️ 7.0/10
10. [Eurocops Crack Cash-Cleaning Platform, Arrest Four](#item-tech-news-10) ⭐️ 7.0/10
11. [Datasette Runs in the Browser with WebAssembly](#item-tech-news-11) ⭐️ 6.0/10
12. [Jensen Huang Acknowledges NVIDIA Chip Diversion to China](#item-tech-news-12) ⭐️ 6.0/10
13. [ESA Seeks Approval for a European Human Spaceflight Program](#item-tech-news-13) ⭐️ 6.0/10
14. [Multiverse Computing&\#x27;s Ash compresses π0.5 into edge-ready robot models](#item-tech-news-14) ⭐️ 6.0/10
15. [Anthropic Report Examines AI Misuse for Biological Weapons](#item-tech-news-15) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [sgl-project/sglang released v1.0.0](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) ⭐️ 8.0/10

SGLang 1.0 introduces breaking cleanup, stricter validation, a new router and Rust serving frontend, and reported improvements in GPU throughput and first-token latency.

github · Fridge003 · Dec 4, 22:25

**Tags**: `#sglang`, `#llm-serving`, `#rust`, `#open-source`, `#major-release`

---

<a id="item-tech-news-2"></a>
### [Anthropic Proposes Shared Metrics for Measuring and Pacing Frontier AI](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) ⭐️ 8.0/10

Anthropic is advocating clearer capability measurements, including shared perplexity estimates and training-compute data, as a basis for pacing frontier-model development. The company says most Claude models released this year—including capability-leading models—were trained with less than 1e26 FLOPs, often considerably less. Major AI labs are discussing whether such metrics could become a common standard, though the framework remains a proposal rather than a demonstrated breakthrough.

hackernews · georgehill · Dec 4, 19:32 · [Discussion](https://news.ycombinator.com/item?id=50765700)

**Tags**: `#frontier AI measurement`, `#AI pacing`, `#model evaluation`, `#training compute`, `#AI policy`

---

<a id="item-tech-news-3"></a>
### [Chrome to reject P-256 HTTPS certificate chains in March 2027](https://arstechnica.com/security/2026/12/chrome-will-stop-trusting-popular-https-certificates-in-march/) ⭐️ 8.0/10

Google plans to make Chrome reject TLS certificate chains that include CA keys based on ECDSA P-256 on March 15, 2027, displaying a full-page warning for affected HTTPS sites. Google estimates that 27.5% of new TLS certificates issued in November 2026 were directly signed by issuing CAs using P-256 and says it has contacted every dependent issuer. It urges CAs to adopt keys compliant with the Commercial National Security Algorithm Suite \(CNSA\) 1.0 and website operators to replace P-256 server keys, recommending a hybrid ML-KEM key-agreement setup to help protect traffic against future quantum attacks. The underlying risks remain unclear, while Google separately announced support in February for Merkle Tree Certificates as part of its longer-term web PKI work.

rss · Ars Technica · Dec 4, 20:09

**「How TLS certificate trust works」** A TLS certificate is normally validated through a chain linking the site’s leaf certificate to one or more intermediate certificate authorities and ultimately a root certificate in the browser’s trust store. Chrome’s planned restriction targets ECDSA P-256 \(secp256r1\) keys used within that CA chain, so a separate migration of a website’s server key does not by itself remove an affected P-256 CA from the chain. The shift is part of broader post-quantum security planning: CNSA 1.0 provides the U.S. national-security cryptographic profile Google recommends, while CNSA-related guidance uses larger curves such as P-384 when quantum-resistant hybrid key exchange is unavailable.

**「Operational impact」** After March 15, 2027, Chrome will show a full-page warning for sites whose HTTPS certificate chains still rely on ECDSA P-256 certificate authorities—Google estimates those CAs directly signed 27.5% of new TLS certificates issued in November 2026—so affected CAs are advised to issue under CNSA 1.0-compliant keys and site operators to replace affected certificates and retire P-256 server keys, with hybrid ML-KEM suggested for key agreement.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li>[PDF] Immediate Actions to Push Toward Post-Quantum - Department of War</li>
<li>Chrome Root Program Policy v1.8: Full 2026-2027 Timeline</li>
<li>What Is a Dual-Use Certificate, and How to Know if Chrome Will Reject ...</li>

</ul>
</details>

**Tags**: `#Chrome`, `#TLS`, `#PKI`, `#ECDSA P-256`, `#certificate authorities`

---

<a id="item-tech-news-4"></a>
### [Did AI Rediscover a Cryptographic Attack the NSA Has Known Since 2015?](https://an.dywa.ng/ecc.html) ⭐️ 7.0/10

An independent investigation examines evidence that AI may have rediscovered a cryptanalytic technique for attacking elliptic curves that the NSA is alleged to have known since 2015. Commenters cite a plausible attack estimate of roughly \(2^N\)^\(1/3\) and note that related work by Daniel J. Bernstein and Lange had already been published, while questioning the NSA connection, the technique’s novelty, and its implications for recommended security levels. The central claim remains speculative rather than established.

hackernews · cbeuw · Dec 4, 16:00 · [Discussion](https://news.ycombinator.com/item?id=50762585)

**Tags**: `#applied cryptography`, `#elliptic curves`, `#AI-assisted cryptanalysis`, `#cryptographic security`

---

<a id="item-tech-news-5"></a>
### [California Law Adds Human-Agent Option for Chatbot Users](https://arstechnica.com/tech-policy/2026/12/california-to-chatbot-weary-customers-starting-in-2027-you-can-demand-a-human-agent/) ⭐️ 7.0/10

Beginning January 1, 2027, California residents covered by the new law may request a live human customer-service agent instead of dealing only with an AI chatbot. Companies meeting the request within 15 minutes may alternatively schedule the human interaction for the next business day. The law applies to large companies with at least $500 million in annual revenue and prohibits businesses from presenting customer-service chatbots as human, requiring clear and conspicuous disclosure that they are artificially generated. Governor Gavin Newsom signed the legislation in late September, and Assemblymember Rick Chavez Zbur authored it.

rss · Ars Technica · Dec 4, 22:52

**「Regulatory context」** Customer-service chatbots are automated conversational systems that handle support requests without a live person. The California measure, authored by Assemblymember Rick Chavez Zbur and signed by Gov. Gavin Newsom in late September, responds to complaints about inaccessible human support by establishing enforceable requirements for human-agent access and AI-chatbot disclosure.

**「Compliance Changes for Customer Service」** Large companies operating in California will need to provide chatbot disclosures and human-agent escalation paths that can meet the law’s response deadlines.

**Tags**: `#AI regulation`, `#customer-service chatbots`, `#human-agent access`, `#AI disclosure`, `#California`

---

<a id="item-tech-news-6"></a>
### [Robot dogs and drones win DARPA&\#x27;s disaster triage challenge](https://arstechnica.com/science/2026/12/robot-dogs-and-drones-win-darpas-disaster-triage-challenge/) ⭐️ 7.0/10

A University of Maryland team won DARPA’s $1.5 million Triage Challenge by pairing custom drones with three Boston Dynamics Spot robot dogs to help medics identify and prioritize disaster casualties.

rss · Ars Technica · Dec 4, 17:37

**Tags**: `#robotics`, `#DARPA`, `#disaster response`, `#drones`, `#medical triage`

---

<a id="item-tech-news-7"></a>
### [TSMC Adds $100 Billion to Arizona Expansion](https://techcrunch.com/2026/12/04/tsmc-adds-100b-to-arizona-factory-because-everyone-is-thirsty-for-chips/) ⭐️ 7.0/10

TSMC is reportedly investing an additional $100 billion in its Arizona chip-factory buildout in response to strong semiconductor demand. The company broke ground on its fifth Arizona fabrication facility Friday in Phoenix, attended by President Donald Trump and CEOs Tim Cook of Apple, Lisa Su of AMD, Hock Tan of Broadcom, and Cristiano Amon of Qualcomm. If realized, the investment could materially increase U.S. chip production and shift part of TSMC’s manufacturing footprint closer to its customers. The report does not specify the expansion’s timing, production capacity, process nodes, or technology mix.

rss · TechCrunch · Dec 4, 22:07

**「TSMC’s Arizona expansion」** TSMC, the world’s largest contract chipmaker, selected Phoenix for its first U.S. fabrication plant in 2020 with an initial $12 billion commitment. Its fifth Arizona facility, announced amid surging AI-related semiconductor demand, represents a major expansion of the company’s U.S. manufacturing presence.

**「Industry impact」** TSMC’s additional $100 billion brings its planned Arizona spending to $265 billion, expanding the effort to add chip capacity for AI infrastructure and making Arizona a larger node in the semiconductor supply chain. The available reports do not specify production capacity or completion timing, so the near-term effect on chip availability remains uncertain.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aljazeera.com/economy/2026/12/4/trump-joins-tsmc-groundbreaking-for-arizona-chip-campus">Trump joins TSMC groundbreaking for Arizona chip... | Al Jazeera</a></li>
<li><a href="https://finance.yahoo.com/technology/articles/tsmc-global-race-fill-semiconductor-081500653.html">TSMC and the Global Race to Fill Semiconductor Jobs</a></li>
<li><a href="https://www.azcommerce.com/news-events/news/2026/7/tsmc-announcement/">TSMC Announces Additional $100 Billion Investment In Arizona</a></li>
<li><a href="https://www.enr.com/articles/63349-tsmc-arizona-megaproject-grows-to-265-billion">TSMC Arizona Megaproject Grows to $265 Billion</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#chip fabrication`, `#TSMC`, `#capital investment`, `#Arizona`

---

<a id="item-tech-news-8"></a>
### [OpenEMR Users Urged to Patch Newly Disclosed Bugs](https://www.theregister.com/security/2026/12/04/attackers-batter-open-source-medical-record-system-a-day-after-bugs-disclosed/5314810) ⭐️ 7.0/10

Attackers reportedly targeted OpenEMR, an open-source medical record system, shortly after security bugs were disclosed. The supplied report does not identify the individual vulnerabilities, affected versions, attack volume, or whether any compromises succeeded. OpenEMR users were urged to install the latest fixed version as soon as possible to address the disclosed issues.

rss · The Register · Dec 4, 21:50

**「OpenEMR vulnerability context」** OpenEMR is an open-source electronic health record platform that manages patient data and supports clinical data exchange through standards such as FHIR. The relevant authorization flaws include CVE-2026-124486, which affects OpenEMR versions before 8.3.0, and CVE-2026-126473, which affects versions before 8.4.0 and can allow unauthenticated attackers to obtain system-level FHIR access beyond approved OAuth scopes.

**「Deployment risk」** OpenEMR deployments older than 8.3.0 are at risk from CVE-2026-124486, a CVSS 8.8 missing-authorization flaw that allows a low-privilege authenticated user to recategorize other patients’ documents; administrators should install the latest fixed release without waiting for further confirmation.

<details><summary>References</summary>
<ul>
<li><a href="https://threatlab.ir/vulnerabilities/CVE-2026-126473/">CVE- 2026 -126473 | آسیبپذیری | ThreatLab</a></li>
<li><a href="https://www.strix.ai/cve/CVE-2026-124486">CVE- 2026 -124486: Openemr Missing Authorization (CVSS 8.8)</a></li>
<li><a href="https://www.strix.ai/cve/CVE-2026-124486">CVE- 2026 -124486: Openemr Missing Authorization (CVSS 8.8)</a></li>

</ul>
</details>

**Tags**: `#OpenEMR`, `#security vulnerabilities`, `#healthcare software`, `#open source`

---

<a id="item-tech-news-9"></a>
### [Phishing Devices Can Persist in Microsoft 365 Networks](https://www.theregister.com/security/2026/12/04/microsoft-365-phishers-make-themselves-at-home-in-hundreds-of-corporate-networks/5314595) ⭐️ 7.0/10

Phishing crews targeting Microsoft 365 can establish persistence in victims&\#x27; Entra ID environments by registering their own devices. Password resets alone will not evict the attackers because the registered devices can remain in the affected tenant after credentials are changed. The report describes the issue as affecting hundreds of corporate networks, but the supplied excerpt provides no additional campaign details or tenant counts.

rss · The Register · Dec 4, 14:01

**「Entra ID device persistence」** Microsoft Entra ID is the cloud identity directory behind Microsoft 365, and it records devices registered against an organization’s identities. Device-code phishing tricks a user into approving an attacker-supplied code so the attacker can obtain session tokens; in this campaign, the actors then used the public ROADtools toolkit to register rogue Windows devices that could persist beyond a password reset.

**「Attackers can survive password resets」** For affected Microsoft 365 organizations, resetting stolen credentials is insufficient because phishers can retain access through rogue Entra ID device registrations, requiring responders to identify and remove those registrations as well. In November 2026 alone, researchers observed 468 such registrations across 326 identities in 305 organizations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theregister.com/security/2026/12/04/microsoft-365-phishers-make-themselves-at-home-in-hundreds-of-corporate-networks/5314595">Microsoft 365 phishers make themselves at home in hundreds of ...</a></li>
<li><a href="https://www.huntress.com/blog/device-code-phishing-m365-registrations">M365 Device Code Phishing Campaign Leads to Hundreds of Rogue ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/">Device-code phishing campaign plants rogue devices in 305 ...</a></li>
<li><a href="https://www.theregister.com/security/2026/12/04/microsoft-365-phishers-make-themselves-at-home-in-hundreds-of-corporate-networks/5314595">Microsoft 365 phishers make themselves at home in hundreds of ...</a></li>
<li><a href="https://www.csoonline.com/article/4256610/microsoft-365-attackers-are-bypassing-password-resets-by-registering-their-own-rogue-devices.html">Microsoft 365 attackers are bypassing password resets by ...</a></li>
<li><a href="https://www.huntress.com/blog/device-code-phishing-m365-registrations">M365 Device Code Phishing Campaign Leads to Hundreds of Rogue ...</a></li>

</ul>
</details>

**Tags**: `#Microsoft 365`, `#Entra ID`, `#phishing`, `#identity security`, `#device persistence`

---

<a id="item-tech-news-10"></a>
### [Eurocops Crack Cash-Cleaning Platform, Arrest Four](https://www.theregister.com/security/2026/12/04/eurocops-crack-cash-cleaning-platform-used-by-conti-trickbot-arrest-4/5314622) ⭐️ 7.0/10

European law enforcement reportedly cracked a cash-cleaning platform allegedly used by the Conti and Trickbot cybercrime groups and arrested four suspects. The platform was described as a Russia-speaking service known as SEVA that facilitated money laundering by processing criminal transactions. The report claims the service handled transactions worth billions of dollars, although that financial figure and the platform&\#x27;s alleged links to both groups remain allegations. No technical details about the encryption, investigation, or operation were provided.

rss · The Register · Dec 4, 12:29

**「Background」** “Cash-cleaning” refers to disguising the proceeds of crime as legitimate income or transactions, allowing criminal groups to move money while obscuring its origin. SEVA was the alleged Russia-speaking service involved, while Sky ECC and EncroChat were earlier encrypted platforms targeted in European law-enforcement operations; the SEVA infrastructure was reportedly more technically complex than those systems.

**「Impact on cybercrime operations」** German-led authorities say the SEVA shutdown and four arrests removed a money-laundering service allegedly used by Conti and Trickbot, with more than €270 million reportedly frozen and 12 million messages seized. This materially disrupts dependent criminal operations, although the supplied reporting does not independently verify the alleged malware links or financial scale.

<details><summary>References</summary>
<ul>
<li><a href="https://www.wilderssecurity.com/threads/eurocops-take-down-secure-criminal-chat-system-known-as-matrix.455617/">Eurocops take down &#x27;secure&#x27; criminal chat... | Wilders Security Forums</a></li>
<li><a href="https://www.theregister.com/security/2026/12/04/eurocops-crack-cash-cleaning-platform-used-by-conti-trickbot-arrest-4/5314622">Eurocops crack cash-cleaning platform used by Conti, Trickbot ...</a></li>
<li><a href="https://cypro.co.uk/insights/cyber-bulletins/seva-takedown-disrupts-crypto-laundering-network/">SEVA Takedown Hits Crypto Laundering | CyPro</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#cybercrime`, `#malware`, `#money laundering`, `#law enforcement`

---

<a id="item-tech-news-11"></a>
### [Datasette Runs in the Browser with WebAssembly](https://simonwillison.net/2026/Dec/4/datasette-lite/) ⭐️ 6.0/10

Datasette Lite runs the server-side Datasette Python web application entirely in the browser by compiling Python to WebAssembly with Pyodide. Simon Willison’s Datasette Advent Day 4 video introduces the tool and demonstrates an interactive map of the 2019 Squirrel Census, including faceted views of the dataset. The project documentation covers the available options, while the post provides limited implementation detail beyond the browser-based architecture and demonstration.

rss · Simon Willison · Dec 4, 23:34

**「Background」** Datasette is a Python-based web application for exploring and querying structured data, normally run on a server. Datasette Lite brings that server-side application into the browser by using Pyodide, a distribution of Python compiled to WebAssembly, so the application and its data-processing logic can execute client-side without a Python backend.

**「Impact」** For users ...

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/17/datasette-lite/">Running the full server-side Datasette Python app in the ...</a></li>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/datasette-lite: Datasette running in your ...</a></li>
<li><a href="https://pyodide.org/en/stable/index.html">Pyodide — Version 314.0.8</a></li>

</ul>
</details>

**Tags**: `#Datasette`, `#WebAssembly`, `#Pyodide`, `#Python`, `#Data Exploration`

---

<a id="item-tech-news-12"></a>
### [Jensen Huang Acknowledges NVIDIA Chip Diversion to China](https://newsletter.semianalysis.com/p/no-red-flags-jensen-is-back-but-things) ⭐️ 6.0/10

During a three-hour hearing before the Senate Banking, Housing, and Urban Affairs Committee, NVIDIA CEO Jensen Huang defended his continued leadership and denied that it posed a U.S. national-security risk, while senators accused him of contradicting earlier testimony and warned that he could be prosecuted for lying. Most significantly, Huang abandoned his previous insistence that NVIDIA had found no evidence of chip diversion, saying he now believed computers containing NVIDIA chips were being smuggled to China through a complex supply chain of chip vendors, computer manufacturers, assemblers, data centers, and cloud providers. He argued that NVIDIA can comply fully with U.S. export-control laws but needs closer cooperation with the government to identify leaks across that supply chain. Huang also said NVIDIA stopped selling to Megaspeed after investigators found suspicious unopened boxes that the company did not want inspected; the supplied excerpt does not detail the BIS IFR or the anticipated RASA and MATCH legislation.

rss · Semianalysis · Dec 4, 22:19

**「Why Export Controls Matter」** U.S. export controls on advanced NVIDIA chips are administered by the Bureau of Industry and Security \(BIS\), but compliance requires tracing GPUs through a sprawling chain of computer makers, cloud and data-center operators, and overseas intermediaries. The Senate hearing examined whether chips could still reach China through smuggling, third-country intermediaries, or remote-computing arrangements, providing context for additional U.S. legislation intended to address those gaps.

**「Tighter supply-chain scrutiny」** NVIDIA’s distributors, server manufacturers, and cloud or data-center buyers are likely to face tighter U.S. export-control scrutiny after Huang acknowledged chip diversion and pledged cooperation across the supply chain. The specific new enforcement measures and their practical burden on compliant partners remain unspecified.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/03/nvidia-ceo-jensen-huangs-credibility-takes-a-beating-in-the-senate/">Nvidia CEO Jensen Huang ’s credibility takes a beating in the Senate</a></li>
<li><a href="https://www.ft.com/content/efe15b29-ac21-474b-aa6a-9f64c636a450?syn-25a6b1a6=1">Jensen Huang admits Nvidia chips were smuggled into China</a></li>
<li><a href="https://www.youtube.com/watch?v=9Zau0SOgxrU">Watch Nvidia CEO Jensen Huang Testify Before the... - YouTube</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#GPU export controls`, `#NVIDIA`, `#U.S.-China technology policy`

---

<a id="item-tech-news-13"></a>
### [ESA Seeks Approval for a European Human Spaceflight Program](https://arstechnica.com/space/2026/12/the-european-space-agency-is-seeking-its-own-human-spaceflight-program/) ⭐️ 6.0/10

At a December 15 ministerial meeting in Rome, ESA plans to ask its 23 member states for approval to redirect €100 million \($108 million\) already in its budget toward studies and early technology development for a future European crew vehicle. The proposal would also seek the same €100 million for a public-private partnership developing a robotic lunar lander and €60 million \($65 million\) for additional service modules for NASA’s Orion spacecraft. ESA’s exploration department says the long-term aim is to launch European astronauts from Europe by 2036, with the broader program estimated at roughly $10 billion over 10 years. This is an early-stage funding request for studies and technology work, not approval of a vehicle design, schedule, or complete program.

rss · Ars Technica · Dec 4, 18:27

**「Europe’s reliance on partners」** ESA has historically depended on NASA and other international partners to launch European astronauts, generally in exchange for Europe’s funding share in the International Space Station. The ISS is expected to retire after 2030 and be replaced by one or more US-owned commercial stations, leaving ESA to arrange its own astronaut rides; the report also says SpaceX has revealed plans to retire Crew Dragon by the end of the decade, a vehicle used for ISS transport.

**「Potential consequences」** Approval would redirect existing ESA funds into the first tranche of a European crewed-launch effort and provide a clearer route for European astronauts to reach future commercial stations without relying solely on current NASA arrangements. It would authorize preliminary studies and technology development rather than an operational vehicle or confirmed flights, with the full program still estimated at $10 billion over 10 years.

**Tags**: `#European Space Agency`, `#human spaceflight`, `#spacecraft development`, `#lunar exploration`, `#space policy`

---

<a id="item-tech-news-14"></a>
### [Multiverse Computing&\#x27;s Ash compresses π0.5 into edge-ready robot models](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model) ⭐️ 6.0/10

Multiverse Computing has released Ash, a compact vision-language-action \(VLA\) model produced by applying its CompactifAI compression technology to π0.5, the open-source 3.62B-parameter robotic foundation model from Physical Intelligence. The pipeline has four stages — tensor-network analysis of the original network, per-component compression, distillation-style healing against the full-size model as teacher, and targeted fine-tuning on data chosen to address the original&\#x27;s weaknesses — yielding two variants: Ash-Droid \(generalist, 1.51B parameters, 58.3% fewer, 3.02 GB weights\) and Ash-Libero \(specialist fine-tuned on 40 simulated tabletop tasks, 1.46B parameters, 59.7% fewer, 2.92 GB\), both roughly 60% smaller than the 7.47 GB original checkpoint. In the authors&\#x27; own benchmark runs, the smaller models also score higher: Ash-Droid reaches 30.8% mean success on the 9-task MolmoSpaces benchmark versus 20.5% for π0.5 DROID, 41.8% on NVIDIA&\#x27;s 120-task RoboLab Isaac Sim suite versus 30.6% \(ahead on simple, moderate and complex tasks, with a 95% interval of +7.6 to +15.1\), and Ash-Libero reaches 58.1% on LIBERO-PRO versus 53.7%, while matching Physical Intelligence&\#x27;s full-size pi05\_droid\_jointpos\_polaris checkpoint at 42% of the original size. On deployment, Ash runs in 17.1 ms and 15.6 ms on an NVIDIA H200 and 25.7 ms and 24.2 ms on an RTX 5080 versus 30.2/26.1 ms and 53.6/50.7 ms for the original, using 3.3–3.7 GB peak memory instead of 7.0–7.3 GB; critically, the released π0.5 does not fit at all on an 8 GB Jetson Orin Nano Super \(full precision, stock PyTorch and TensorRT on JetPack 6.2.1\) where Ash completes decisions in 230 ms and 221 ms, and on a Raspberry Pi 5 with 8 GB INT8 quantization Ash is 2.4× faster \(7.1 s versus 16.9 s\). The authors state that most of the benchmark gain over the original comes from the additional training data rather than from compression itself, and all reported scores come from their own runs rather than independent evaluation.

rss · Hugging Face Blog · Dec 4, 15:30

**「Background」** A vision-language-action \(VLA\) model turns camera images and written instructions into robot movements, while onboard execution competes for the compute and memory already needed by motion control, perception, and energy management. Ash applies Multiverse Computing’s CompactifAI compression and teacher-guided retraining to Physical Intelligence’s π0.5, producing a generalist DROID variant and a LIBERO specialist variant designed for local inference on constrained edge computers rather than reliance on a cloud link.

**「Impact」** Vision-language-action policies in the ~1.5B-parameter class can now execute on-board on commodity embedded hardware such as the Jetson Orin Nano Super and Raspberry Pi 5, where the stock π0.5 checkpoint exhausts memory, allowing robot control loops to run without a cloud link and its added latency or dropout risk. The performance numbers are self-reported by the developers, so independent benchmark reproduction is still needed to confirm the quality gains.

<details><summary>References</summary>
<ul>
<li><a href="https://multiversecomputing.com/resources/ash-first-optimized-model-physical-ai-robotics">Multiverse Computing launches Ash, its first optimized model ...</a></li>
<li><a href="https://www.pi.website/">Physical Intelligence ( π )</a></li>

</ul>
</details>

**Tags**: `#physical-ai`, `#vision-language-action-models`, `#model-compression`, `#edge-inference`, `#robotics`

---

<a id="item-tech-news-15"></a>
### [Anthropic Report Examines AI Misuse for Biological Weapons](https://news.google.com/rss/articles/CBMiuAFBVV95cUxQQUE0S2hIMU5aeXBiWWdkREVocEIydkNQZEtiVUtrMkpFbFRaV25kYXpfRWVodlllYVFSZlpCa1llRm5YOTlIQmJNMXU2bzVfQzE1eXV2dXFMVl9GUVowRTlLVWlRdzB4dWpENEMyLW5IR2tRVjhOX0htUjY0cy1xNDdxcEszdElGZURvdXdRRGtGZkVHMklaeUd3QXh5WFJBMWdoN0pnYkhLa0x6Sm9lVERCSUZ6c0lX?oc=5) ⭐️ 6.0/10

Communications of the ACM has published an article describing an Anthropic report on potential AI misuse cases that could contribute to biological weapons development. The subject matters because it examines AI misuse as a potential biosecurity risk, not as evidence that AI has enabled weapons development. The supplied material does not identify the models, methods, technical findings, novelty, severity, or mitigations assessed in the report. It therefore establishes the report&\#x27;s topic and the organizations involved without supporting more specific conclusions about its capabilities or recommendations.

google\_news · Communications of the ACM · Dec 4, 19:09

**「Background」** Communications of the ACM’s coverage draws on Anthropic’s September 2026 threat-intelligence report, which documents misuse involving Claude across seven areas of harm, including biological misuse, based on activity disrupted between December 2025 and August 2026. The biological category concerns alleged attempts to use AI for biological-weapons-related assistance and includes cases where activity was blocked or disrupted, not proof that a weapon was successfully produced.

**「Implications for AI and Biosecurity」** Anthropic&\#x27;s enforcement shows that organizations deploying its models may block accounts tied to prohibited bioweapons-related activity, while legitimate biological researchers may need to navigate safeguards designed around behavior that can serve both beneficial and harmful purposes. Anthropic says distinguishing legitimate vaccine research from pathogen engineering is particularly difficult, creating uncertainty for model providers and research users alike.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/threat-intelligence-report-september-2026">Countering misuse of AI : September 2026 / Anthropic \ Anthropic</a></li>
<li><a href="https://www.bbc.com/news/articles/cx2zrrpkx20o">Anthropic blocks possible attempt to use AI to make biological ...</a></li>
<li><a href="https://www.nytimes.com/2026/09/10/us/politics/anthropic-ai-biological-weapons.html">Anthropic Says It Blocked Possible Efforts to Build Biological Weapons</a></li>
<li><a href="https://www.anthropic.com/threat-intelligence-report-september-2026">Countering misuse of AI : September 2026 / Anthropic \ Anthropic</a></li>
<li><a href="https://www.nytimes.com/2026/09/10/us/politics/anthropic-ai-biological-weapons.html">Anthropic Says It Blocked Possible Efforts to Build Biological Weapons</a></li>
<li><a href="https://sg.news.yahoo.com/anthropic-says-thwarted-potential-plots-211229228.html">Anthropic Says It Thwarted Potential Plots To Use Its AI For...</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI misuse`, `#biosecurity`, `#Anthropic`

---