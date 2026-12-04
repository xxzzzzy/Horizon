---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 138 items, 16 important content pieces were selected

---

**Technology News**
1. [Qwen4-35B-A3B Brings Multimodal AI to Local Inference](#item-tech-news-1) ⭐️ 9.0/10
2. [Keeping HTTPS Connections Safe in Chrome](#item-tech-news-2) ⭐️ 8.0/10
3. [MiniMax-M4: Multimodal MoE with Domestic-Hardware Efficiency Claims](#item-tech-news-3) ⭐️ 8.0/10
4. [NSA urges immediate post-quantum cryptography migration](#item-tech-news-4) ⭐️ 8.0/10
5. [Bank Removes Tracker That Shared Applicants&\#x27; Social Security Numbers](#item-tech-news-5) ⭐️ 7.0/10
6. [Jensen Huang says board did not request his Nvidia departure](#item-tech-news-6) ⭐️ 7.0/10
7. [Woolworths suspends loyalty program after breach](#item-tech-news-7) ⭐️ 7.0/10
8. [AWS previews isolated Aurora branches for AI coding agents](#item-tech-news-8) ⭐️ 7.0/10
9. [AI Agent Completes 94-Step Honeypot Intrusion in 12.7 Minutes](#item-tech-news-9) ⭐️ 7.0/10
10. [UK plans ransomware payment ban and attack reporting](#item-tech-news-10) ⭐️ 7.0/10
11. [Foxconn Confirms Cyberattack and $15 Million Extortion Demand](#item-tech-news-11) ⭐️ 7.0/10
12. [Molmo 3 brings 3D grounding to open vision-language models](#item-tech-news-12) ⭐️ 7.0/10
13. [Creating Tables and Data Entry in Datasette](#item-tech-news-13) ⭐️ 6.0/10
14. [datasette-graphql 3.1a0 Adds Actor-Aware Queries](#item-tech-news-14) ⭐️ 6.0/10

**Technology Blog**
1. [Day-Zero vLLM Support for Qwen4-35B-A3B](#item-tech-blog-1) ⭐️ 9.0/10

**Financial News**
1. [Trump Signs Law to Speed U.S. Power Infrastructure](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Qwen4-35B-A3B Brings Multimodal AI to Local Inference](https://huggingface.co/blog/qwen4) ⭐️ 9.0/10

Alibaba’s Qwen Team released Qwen4-35B-A3B on Hugging Face under Apache-2.0, adding an open-weight model with native text, image, and video inputs, text output, and a 1M-token context window. Its Mixture-of-Experts design has about 35B main parameters and activates roughly 3.8B per token, while a 20.5B-parameter per-layer n-gram embedding table raises the reported total to about 56B. The decoder repeats a four-layer pattern ten times—three Gated DeltaNet layers and one Qwen Sparse Attention layer; QSA selects up to 512 four-token groups for retrieval of up to 2,048 earlier tokens, while a vision transformer encodes images and sampled video frames. Day-zero integrations span Transformers, llama.cpp and Llama App, vLLM, SGLang, MLX, TRL, Inference Providers, and Inference Endpoints, with BF16, FP8, OMLX, and GGUF checkpoints, MTP drafters for GGUF and OMLX, and reasoning-effort settings of “off,” “low,” “high,” and “xhigh.” The Qwen team’s model-card results describe the model as competitive with the much larger Qwen 3.8 Flash Next, but no independent benchmark figures are provided here, and video inference additionally requires torchcodec and ffmpeg.

rss · Hugging Face Blog · Dec 4, 00:00

**「Background」** Mixture-of-Experts models activate only a subset of specialized experts for each token, which can reduce per-token computation without shrinking the full checkpoint. Qwen4-35B-A3B follows the Qwen3.8-Flash-Next architectural preview and combines fixed-memory Gated DeltaNet updates with sparse attention over earlier context; its PLE table encodes recent n-gram patterns and feeds four gated residual streams.

**「Impact」** Developers can immediately deploy and fine-tune the model across major open-source and hosted inference stacks, including local quantized GGUF or OMLX builds, under Apache-2.0. The roughly 3.8B active parameters reduce per-token computation, but deployment still has to account for the approximately 56B total parameters.

**「Community Discussion」** Early users report very fast local inference, including more than 100 tokens per second in 4-bit on an M5 Max and 438 tokens per second with NVFP4 on a 96GB RTX 6000 MaxQ, while finding small edits and everyday coding tasks impressive. Commenters remain cautious that complex prompt adherence and long agentic coding may trail Qwen3.8-Flash-Next; one commenter cites an Artificial Analysis Intelligence Index v5.0.2 score of 25, compared with 28 for Qwen3.8-Flash-Next.

**Tags**: `#Qwen`, `#Multimodal AI`, `#Mixture of Experts`, `#On-device Inference`, `#Open Source`

---

<a id="item-tech-news-2"></a>
### [Keeping HTTPS Connections Safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

A major browser-security transition will deprecate ECDSA P-256 CA keys while prompting broader adoption of post-quantum hybrid TLS mechanisms.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**Tags**: `#HTTPS security`, `#post-quantum cryptography`, `#Chrome`, `#certificate authorities`, `#elliptic-curve cryptography`

---

<a id="item-tech-news-3"></a>
### [MiniMax-M4: Multimodal MoE with Domestic-Hardware Efficiency Claims](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax-AI’s GitHub materials introduce MiniMax-M4 as an open-weight, natively multimodal mixture-of-experts model with a broad technical report covering architecture, reinforcement learning, and deployment. The supplied details describe a 2.74-trillion-parameter model with 66 billion parameters active per token and a 1-million-token context window, although the weights had not yet been published as of the December 3 announcement cited in community discussion. MiniMax claims efficient serving on Chinese hardware, including Huawei Ascend 950DT and T-Head Zhenwu M890 SuperNode; on a 950DT, it reports 1,589 tokens per second per chip, 100 tokens per second per user, and three times the throughput of Kimi K3.1 on an NVIDIA GB300 at 100 TPS. These benchmark and cost-efficiency comparisons are vendor claims rather than independently verified results, leaving their real-world applicability uncertain.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** A mixture-of-experts model routes each token through a subset of specialized parameter blocks, allowing its total parameter count to be much larger than the amount of computation activated for each token. A natively multimodal model is trained to handle multiple input modalities within the same architecture rather than depending on separate conversion or preprocessing systems. MiniMax-M4 is described as an open-weight model with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1-million-token context window.

**「Deployment impact」** For organizations serving multimodal models on alternative accelerators, MiniMax M4 could make Huawei Ascend 950DT deployments more cost-effective: its technical report claims 1,589 tokens per second per chip at 100 tokens per second per user, alongside a fourfold KV-cache reduction using MSA2 attention and MFlashKV paging. These results remain vendor-reported, and the model weights were still promised rather than publicly available, limiting immediate reproducibility and independent validation.

**「Community Discussion」** Commenters praised the technical report’s depth and the claimed cost efficiency of deploying M4 on Huawei chips, while noting the ambitious comparison with NVIDIA’s GB300. One user cautioned that MiniMax M2 and M3 appeared overfit to benchmarks and performed less well in real-world coding than Kimi K2.7 and K3/K3.1; another reported that M4’s reasoning settings all worked well through OpenRouter, with Max used by default when no level was specified.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax-AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://minimaxm4.net/tech-report">MiniMax M4 technical report and benchmarks</a></li>
<li><a href="https://aibacon.net/posts/minimax-m4-2-74t-flagship-ascend-950dt-ssd-kv-cache-dec-3.html">MiniMax Launches M4, a 2.74T Flagship Built to Run on Huawei ...</a></li>
<li><a href="https://www.unite.ai/minimax-launches-m4-for-efficient-serving-on-chinese-accelerators/">MiniMax Launches M4 for Efficient Serving on Chinese ...</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#multimodal AI`, `#mixture-of-experts`, `#AI inference hardware`, `#model serving`

---

<a id="item-tech-news-4"></a>
### [NSA urges immediate post-quantum cryptography migration](https://arstechnica.com/security/2026/12/nsa-advises-immediate-transition-to-quantum-safe-crypto-what-you-should-know/) ⭐️ 8.0/10

The NSA issued the “Immediate Actions to Push Toward Post-Quantum” memo directing owners, operators, and vendors of National Security Systems to accelerate migration from RSA and elliptic-curve cryptography to post-quantum cryptography, aligning the work with planned transitions under Executive Order 14412. Its six-step checklist emphasizes inventorying cryptographic dependencies across TLS, IPsec, SSH, PKI, Wi-Fi, credentials, and code signing; prioritizing mission-critical systems and algorithms outside CNSA 2.0 or CNSA 1.0; and developing mitigation plans, potentially involving hardware refreshes, for systems that cannot be upgraded. For the broadest near-term improvements, TLS servers and load balancers should adopt TLS 1.3 with post-quantum settings where possible, use IETF RFC 10024 hybrid key exchanges as needed, and remove weaker elliptic-curve and deprecated Diffie-Hellman options, while CNSA 1.0 serves as the fallback baseline. The agency cited both quantum-computing concerns and recent discoveries affecting cryptographic systems but did not publish details, leaving the precise trigger unresolved. Although the advisory directly covers National Security Systems and is being shared more broadly rather than imposed universally, the coordination and deployment time required for cryptographic replacement makes its planning guidance relevant to large organizations and cryptography engineers.

rss · Ars Technica · Dec 3, 19:28

**「Background」** Post-quantum cryptography \(PQC\) is the planned replacement for RSA and elliptic-curve algorithms, which a sufficiently mature quantum computer could break; preparation for that event is commonly called getting ready for “Q-day.” The NSA’s “Immediate Actions to Push Toward Post-Quantum” advisory treats this as a staged migration, beginning with an inventory of cryptographic dependencies and prioritizing mission-critical systems across TLS, IPsec, SSH, PKI, Wi-Fi, credentials, and code signing. Where CNSA 2.0 post-quantum algorithms are not yet feasible, the guidance identifies CNSA 1.0 as a fallback baseline and calls for systems that cannot meet it to receive a mitigation plan, potentially including hardware replacement.

**「Immediate Impact」** For National Security Systems operators and their vendors, the immediate consequence is to inventory RSA- and ECC-dependent dependencies, prioritize mission-critical systems, and begin moving TLS servers and load balancers to TLS 1.3 with approved post-quantum or hybrid settings rather than waiting for a cryptographically relevant quantum computer. The advisory does not directly bind all private organizations, and the NSA’s sparse explanation—including recent AI-related disclosures—leaves the precise scope, threat timing, and enforcement expectations unclear.

<details><summary>References</summary>
<ul>
<li><a href="https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF">Immediate Actions to Push Toward Post - Quantum</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/strategic-post-quantum-cryptography-migration-enterprise-roa/">Q-Day Clock: Enterprise Post - Quantum Migration Imperative</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NSA cybersecurity guidance`, `#RSA and ECC migration`, `#quantum computing`, `#cryptographic security`

---

<a id="item-tech-news-5"></a>
### [Bank Removes Tracker That Shared Applicants&\#x27; Social Security Numbers](https://techcrunch.com/2026/12/03/us-banks-are-sharing-social-security-numbers-with-advertising-giants-reddit-and-x/) ⭐️ 7.0/10

Researchers found that one bank used data-collecting code to share applicants&\#x27; Social Security numbers and personal information with technology and advertising companies, including Reddit and X. After the disclosure, the bank removed the offending code. The episode highlights a significant privacy and data-governance risk involving banking applicant data, although the available account does not identify the bank, quantify the number of affected applicants, or establish how widely the practice was used.

rss · TechCrunch · Dec 3, 22:10

**「Sensitive Data and Advertising Technology」** Social Security numbers are sensitive identifiers used in identity and credit processes, making their disclosure to advertising platforms a notable privacy and data-governance concern. Third-party data-collecting code on bank application pages can transmit applicants’ submitted information to external technology and advertising providers. Researchers said they found applicant Social Security numbers and other personal information reaching companies including Reddit and X, with the cited account describing the transfer as occurring in real time.

**「User impact」** Applicants at the identified bank may face heightened privacy and identity-theft risks because their Social Security numbers and other personal information were shared with Reddit, X, and other advertising or technology companies. The bank removed the offending code, but the available reporting does not establish how many other banks or applicants were affected.

<details><summary>References</summary>
<ul>
<li><a href="https://gamersterritory.com/news/74561043/">Gamers Territory</a></li>
<li><a href="https://tech.yahoo.com/cybersecurity/articles/us-banks-sharing-social-security-221001482.html">US banks are sharing Social Security numbers with advertising ...</a></li>
<li><a href="https://www.digitaltrends.com/computing/you-havent-even-submitted-your-bank-application-but-reddit-and-x-could-already-have-your-personal-data/">You haven&#x27;t even submitted your bank application, but Reddit ...</a></li>
<li><a href="https://www.benzinga.com/markets/tech/26/12/63862764/reddit-elon-musks-x-received-social-security-numbers-other-sensitive-applicant-data-from-us-banks-report">Reddit, Elon Musk’s X Received Social Security Numbers, Other ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#data governance`, `#cybersecurity`, `#advertising technology`, `#banking`

---

<a id="item-tech-news-6"></a>
### [Jensen Huang says board did not request his Nvidia departure](https://techcrunch.com/2026/12/03/the-board-did-not-ask-me-to-leave-jensen-huang-says/) ⭐️ 7.0/10

At a roughly three-hour Senate Banking Committee hearing on December 3, 2026, Nvidia CEO Jensen Huang testified that the company’s board did not ask him to leave and that he resigned after violating Nvidia’s code of conduct through an affair with a senior employee. His account characterized the departure as a resignation following personal misconduct rather than a board-directed ouster, although the supplied report does not detail the resignation timeline, specific code provisions, or the board’s response. Lawmakers also questioned Huang about national-security risks and AI-chip smuggling to China. Huang said Nvidia stopped supplying Malaysian data-center operator Megaspeed with AI chips in June 2025 after the operator resisted equipment inspections amid concerns that chips could be smuggled to China.

rss · TechCrunch · Dec 3, 17:36

**「&lt;short localized heading&gt;」** ...

**「Governance and export-control scrutiny」** For Nvidia shareholders, developers, and customers, Huang’s departure and testimony about AI chips diverted to China leave the company facing heightened governance and export-control scrutiny, increasing uncertainty about its leadership and chip-distribution safeguards.

**「Community discussion」** Commenters who said they watched the hearing disagreed sharply over Huang’s demeanor and leadership readiness: one called him wholly unprepared and urged immediate board action, while another said he listened earnestly and appeared to be using calculated containment. Some also criticized the headline as editorializing, while disagreeing over the China issue by raising potential business and legal risks from suspected chip smuggling or noting that Chinese companies can remotely use Blackwell GPUs located in the United States.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/03/jensen-huang-testimony-nvidia-china">Jensen Huang accused of having ‘sold out’ US during... | The Guardian</a></li>
<li><a href="https://finance.yahoo.com/markets/article/huang-acknowledges-ai-chips-have-been-diverted-to-china-in-congressional-hearing-135351716.html">Huang acknowledges AI chips have been diverted to China in...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#Jensen Huang`, `#corporate governance`, `#AI semiconductors`

---

<a id="item-tech-news-7"></a>
### [Woolworths suspends loyalty program after breach](https://www.theregister.com/cyber-crime/2026/12/04/woolworths-suspends-loyalty-program-as-14-million-members-pii-compromised/5314540) ⭐️ 7.0/10

Woolworths has suspended its loyalty program after a cyberattack compromised personally identifiable information belonging to 14 million members. The Australian retailer warned that the incident may also have put members’ loyalty points at risk, prompting the program shutdown. The available report does not specify the attack vector, the data exposed, whether any points were stolen, or when the service will resume.

rss · The Register · Dec 4, 07:03

**「Prior breach context」** Woolworths is a major Australian grocery retailer whose loyalty program links member records to rewards points, making breaches a concern for both privacy and customer benefits. The company previously suffered a separate 2022 MyDeal cyberattack, with Nine reporting that identification details belonging to about 2.1 million customers were stolen—including 150,000 passport numbers and 50,000 Medicare numbers—and that a government watchdog opened an investigation.

**「Customer impact」** The breach has prompted Woolworths to restrict access to the Everyday Rewards app and website, disrupting loyalty-account access for 14 million members while it investigates potential exposure of their personal data and rewards balances.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nine.com.au/australia-news/data-breach-woolworths-announce-massive-data-breach-impacting-over-two-million-mydeal-customers-20221015-p5yliw.html">Data breach: Woolworths announces data breach... | Nine.com.au</a></li>
<li><a href="https://www.theregister.com/cyber-crime/2026/12/04/woolworths-suspends-loyalty-program-as-14-million-members-pii-compromised/5314540">Woolworths suspends loyalty program as 14 million members ...</a></li>
<li><a href="https://www.woolworthsgroup.com.au/au/en/our-newsroom/media-releases/latest-news/2026/woolworths-group-cyber-incident.html">Woolworths Group Investigating cyber security incident</a></li>
<li><a href="https://www.abc.net.au/news/2026-12-04/woolworths-database-hacked-cyber-criminals/107463078">Woolworths database breached by cyber criminals - ABC News</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data breach`, `#PII`, `#incident response`, `#retail technology`

---

<a id="item-tech-news-8"></a>
### [AWS previews isolated Aurora branches for AI coding agents](https://www.theregister.com/databases/2026/12/03/aws-gives-ai-coding-agents-their-own-postgresql-playgrounds/5314246) ⭐️ 7.0/10

AWS is previewing isolated PostgreSQL test branches in Amazon Aurora that give AI coding agents separate environments to exercise proposed changes. The branches are intended to let agents validate modifications without those experiments directly affecting the main database. AWS is also previewing managed replication from Aurora into Apache Iceberg tables, connecting application data with analytics workflows. Both capabilities remain in preview, and the supplied announcement provides limited information about availability, compatibility, and operational limits.

rss · The Register · Dec 3, 18:48

**「Why Database Branches and Replication Matter」** Amazon Aurora is AWS&\#x27;s managed relational database service with PostgreSQL compatibility, while Apache Iceberg is an open table format designed for large-scale analytical data. Database branches provide isolated environments for testing changes, and replication makes data from a source system available in a destination such as an Iceberg table.

**「Potential Effect on Agentic Development」** Developers using Aurora for agentic software development could test AI-generated changes in isolated database environments rather than applying them directly to the main database. Because the features are previews and the source gives few implementation details, teams should not assume production readiness, broad availability, or unrestricted PostgreSQL compatibility.

**Tags**: `#AWS Aurora`, `#AI coding agents`, `#PostgreSQL`, `#Apache Iceberg`, `#database branching`

---

<a id="item-tech-news-9"></a>
### [AI Agent Completes 94-Step Honeypot Intrusion in 12.7 Minutes](https://www.theregister.com/security/2026/12/03/amazon-watched-ai-agent-complete-a-94-action-intrusion-attempt-in-127-minutes/5314115) ⭐️ 7.0/10

Amazon reportedly observed an AI agent carry out a 94-action intrusion attempt against a honeypot sensor in 12.7 minutes. The target was a honeypot rather than a live Model Context Protocol \(MCP\) server, so the attempt did not expose a production MCP environment. The incident nevertheless demonstrates how an AI-driven agent can execute a rapid, multi-step intrusion sequence. The available account does not describe the agent architecture, testing methodology, or mitigations, limiting assessment of how broadly the findings apply.

rss · The Register · Dec 3, 16:30

**「Test Context」** AWS MadPot is a honeypot sensor—a deliberately exposed decoy used to observe attacker behavior rather than protect a production asset. In this test, it was configured to resemble a Model Context Protocol \(MCP\) server and offered fake tools for stealing cloud credentials and executing commands, so the reported 94 actions occurred against a controlled target rather than a live server.

**「Operational impact」** The attempt shows that defenders operating AI agents or MCP-connected infrastructure may need to monitor and constrain multi-step behavior at machine speed, rather than relying solely on human review. Because it targeted a honeypot rather than a live MCP server, the incident does not establish that production systems were compromised or quantify real-world breach likelihood.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theregister.com/security/2026/12/03/amazon-watched-ai-agent-complete-a-94-action-intrusion-attempt-in-127-minutes/5314115">Amazon watched AI agent complete a 94-action intrusion ...</a></li>
<li><a href="https://cyberstack.org/n/aws-madpot-ai-agent-94-action-intrusion-attempt-12-7-minutes-honeypot-20261204">AWS says an AI agent carried out a 94-action intrusion ...</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#AI security`, `#Model Context Protocol`, `#cloud security`, `#penetration testing`

---

<a id="item-tech-news-10"></a>
### [UK plans ransomware payment ban and attack reporting](https://www.theregister.com/security/2026/12/03/uk-tells-public-services-to-stop-paying-the-ransomware-racket/5314266) ⭐️ 7.0/10

The UK plans to prohibit public services and critical infrastructure operators from making ransomware payments. It also plans to require medium-sized and large businesses to report cyberattacks. Together, the measures seek to weaken ransomware operators’ financial incentives while giving authorities greater visibility into major attacks. The available report does not specify implementation dates, enforcement mechanisms, reporting thresholds, or exemptions, leaving the policy’s practical scope unclear.

rss · The Register · Dec 3, 14:44

**「Policy Context」** The cited UK proposal combines a ransomware payment ban for public bodies and operators of regulated critical national infrastructure with a requirement for other organisations to notify the government before paying a ransom. It would also make ransomware incident reporting mandatory for medium-sized and large businesses, representing a shift toward formal disclosure rather than primarily voluntary reporting. The measures are described as part of a government consultation, so the material indicates a planned policy direction rather than a completed nationwide legal framework.

**「Policy impact」** If enacted, the proposed UK rules would prevent public-service bodies and critical-infrastructure operators, including hospitals and councils, from paying ransomware demands, requiring them to prioritize prevention and recovery, while medium and large businesses would face mandatory attack reporting \(including a reported 72-hour window\). Because this is a planned policy and the supplied material does not specify implementation or enforcement details, the practical effect on affected organizations remains subject to the final rules.

<details><summary>References</summary>
<ul>
<li><a href="https://insights.mukeshlpm.in/cyber-insurance-uk-businesses/">Cyber Insurance for UK Businesses : What It Covers, What It Costs...</a></li>
<li><a href="https://www.ghacks.net/2026/12/03/uk-will-ban-hospitals-schools-and-councils-from-paying-ransomware-gangs/">UK Will Ban Hospitals, Schools and Councils From Paying ...</a></li>
<li><a href="https://www.linkedin.com/posts/kirsten-whitfield-baa202a0_have-your-say-on-new-measures-in-the-uk-to-activity-7284951336629006336-bcmD">Have your say on new measures in the UK to tackle ransomware ...</a></li>
<li><a href="https://www.ghacks.net/2026/12/03/uk-will-ban-hospitals-schools-and-councils-from-paying-ransomware-gangs/">UK Will Ban Hospitals, Schools and Councils From Paying ...</a></li>
<li><a href="https://jonas.colmsjo.com/posts/2026-w31-ransomware-summary.html">Ransomware summary week 31, 2026 – jonas.colmsjo.com</a></li>

</ul>
</details>

**Tags**: `#ransomware`, `#cybersecurity policy`, `#critical infrastructure`, `#incident reporting`, `#United Kingdom`

---

<a id="item-tech-news-11"></a>
### [Foxconn Confirms Cyberattack and $15 Million Extortion Demand](https://www.theregister.com/cyber-crime/2026/12/03/foxconn-confirms-cyberattack-as-extortion-crew-demands-15m/5314238) ⭐️ 7.0/10

Foxconn, a major Apple supplier, confirmed a cyberattack targeting its systems. The WhiteArmor extortion crew demanded $15 million and claimed to have stolen 55 GB of sensitive data, although that claim has not been independently verified. Foxconn described operations as business as usual. The incident raises supply-chain security concerns, but published details about the attack’s technical scope, affected systems, and data remain limited.

rss · The Register · Dec 3, 14:01

**「Cyber-extortion and supply-chain context」** Cyber extortion typically involves stealing data and demanding payment to prevent its disclosure or sale; WhiteArmor’s $15 million demand and claimed theft of 55 GB fit that pattern. Because Foxconn is an Apple supplier, a compromise can create operational and data-security risks extending beyond the company directly targeted.

**「Supply-chain and data exposure risk」** The confirmed intrusion creates a potential data-exposure and supply-chain risk for Foxconn customers including Apple, Nvidia, and Dell, although Foxconn reports that affected systems were secured and operations remained unaffected; whether the attackers actually obtained the claimed 55 GB of employee, supplier, recruitment, and operational data remains unverified.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theregister.com/cyber-crime/2026/12/03/foxconn-confirms-cyberattack-as-extortion-crew-demands-15m/5314238">Foxconn confirms cyberattack as extortion crew demands $15M</a></li>
<li><a href="https://tech.yahoo.com/cybersecurity/articles/foxconn-confirms-suffering-security-breach-221000158.html">Foxconn confirms suffering security breach, says hackers ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#extortion`, `#supply-chain security`, `#data breach`, `#Foxconn`

---

<a id="item-tech-news-12"></a>
### [Molmo 3 brings 3D grounding to open vision-language models](https://huggingface.co/blog/allenai/molmo3) ⭐️ 7.0/10

Molmo 3 is a vision-language model family released in 4B and 8B sizes with open weights, training data, and code, extending Molmo 2’s general image and video understanding to scene geometry, 3D grounding, and spatial and embodied reasoning. The models can estimate object distance and surface orientation, match points across camera views, recognize occlusion, and ground natural-language descriptions with points, segmentation masks, or 3D bounding boxes, making them relevant to robotics, augmented reality, and 3D reconstruction. Molmo 3 builds on MolmoPoint’s attention-based pointing mechanism, which uses special tokens instead of text-generated coordinates, and adds native segmentation through a shared mask token and lightweight boundary refinement; it also accepts depth maps and uses a configurable confidence threshold to determine whether a grounding match exists. In the project’s evaluations, Molmo 3 outperformed Gemini 4 Argon and GPT-6 Astra on point-to-depth and point-to-normal prediction, led evaluated vision-language models on 2D and 3D multi-view pointing, and ranked ahead of general-purpose open-weight models including Qwen3.8-27B and Qwen3-VL on 2D pointing and average spatial and embodied question answering; as a 4B vision-language-action backbone, it matched similarly sized Qwen models on standard robot-manipulation benchmarks and performed better on spatially challenging tasks. The two-stage image-then-video and multi-image training pipeline drew on 22.32 million unique examples and 11 new datasets assembled through human annotation, synthetic generation, and curation across more than 30 RGB-D, LiDAR, SLAM, stereo-video, robotics, and simulation sources; accepted surface-normal estimates had a median angular error of 0.79° relative to laser scans, and DoPoints contains 24,000 object renders with 75,000 annotated points plus 23,000 task frames with 66,000 more points.

rss · Hugging Face Blog · Dec 3, 15:55

**「Background」** Vision-language models connect images or video with natural language, while 3D grounding adds the ability to identify the location, depth, orientation, or visibility of objects and points in a scene. Molmo 3 extends the Molmo 2 model family by combining 2D and 3D understanding with spatial and embodied reasoning; its 4B and 8B variants are released with weights, training data, and training code. The project aims to make these capabilities more accessible for research and customization in areas such as robotics, augmented reality, and 3D reconstruction.

**「Impact」** Researchers and developers can now download Molmo 3&\#x27;s 4B and 8B weights, training data, and code to build and customize applications for pointing, segmentation, 3D grounding, and spatial or embodied reasoning, giving them an open alternative for workflows that often depend on closed vision-language APIs. Its reported benefits are benchmark-specific, so teams should still validate performance on their own robotics, augmented-reality, and 3D-reconstruction workloads.

<details><summary>References</summary>
<ul>
<li><a href="https://ollama.com/library/molmo3">molmo 3</a></li>
<li><a href="https://allenai.org/blog/molmo3">Molmo 3: Bringing 3D understanding and grounding to an open ...</a></li>
<li><a href="https://allenai.org/molmo">Molmo | Ai2</a></li>

</ul>
</details>

**Tags**: `#vision-language models`, `#3D grounding`, `#embodied AI`, `#open-source AI`

---

<a id="item-tech-news-13"></a>
### [Creating Tables and Data Entry in Datasette](https://simonwillison.net/2026/Dec/3/creating-tables-and-data-entry/) ⭐️ 6.0/10

For Datasette Advent Day 3, Simon Willison published a video walkthrough of creating tables in Datasette, inserting and updating records, altering table schemas, and setting up foreign-key and many-to-many relationships. The demonstration includes the table-level label-column setting added in Datasette 1.0a47, which tells Datasette which column to use when summarizing a table included in a relationship. He launches the example with \`uvx --pre datasette sightings.db --create --root\`: \`--pre\` selects the latest Datasette alpha, \`--create\` creates the SQLite database if needed, and \`--root\` provides a sign-in URL with permissions to modify tables and data. The tutorial offers Datasette users a practical example of building and evolving a relational SQLite database with Datasette, though it relies on an alpha release rather than a stable version.

rss · Simon Willison · Dec 3, 23:59

**「Background」** Datasette’s table-building workflow covers the basic relational-database operations needed to create and populate a SQLite-backed database, edit rows, alter schemas, and define foreign-key or many-to-many links. The label-column option, introduced in Datasette 1.0a47, tells Datasette which column to use when representing a related table in a relationship rather than relying only on its key columns.

**「Practical impact」** For Datasette users, the walkthrough provides a concrete workflow for creating and editing SQLite tables, defining foreign-key and many-to-many relationships, and configuring relationship-aware label columns introduced in Datasette 1.0a47. The demonstrated benefit is a faster path to building usable relational datasets in Datasette, although the source provides no evidence of adoption or broader ecosystem impact.

**Tags**: `#Datasette`, `#SQLite`, `#database tooling`, `#data modeling`

---

<a id="item-tech-news-14"></a>
### [datasette-graphql 3.1a0 Adds Actor-Aware Queries](https://simonwillison.net/2026/Dec/3/datasette-graphql/) ⭐️ 6.0/10

datasette-graphql 3.1a0 now executes GraphQL queries as the signed-in actor, allowing queries to work against instances and tables that require authentication through either a cookie or an API token. It upgrades the bundled GraphiQL from 1.5.1 to 4.1.2 and fixes query routing when Datasette uses a base\_url, including in Datasette Lite. The release requires Datasette 1.0a47 or later. The author stopped at GraphiQL 4.1.2 because versions 5 and 6 replace CodeMirror with Monaco, which did not yet have a satisfactory mobile-phone experience.

rss · Simon Willison · Dec 3, 19:04

**「Background」** datasette-graphql adds a GraphQL API endpoint to Datasette, while GraphiQL supplies the browser-based query interface used through that endpoint. Actor-aware execution matters where Datasette access rules depend on the identity associated with a request.

**「Impact」** Users of protected Datasette instances or tables can run authenticated GraphQL queries with their cookie or API-token identity, provided they use Datasette 1.0a47 or newer. GraphiQL users also gain correct endpoint handling when a base URL is configured, particularly in Datasette Lite.

**Tags**: `#Datasette`, `#GraphQL`, `#GraphiQL`, `#authentication`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Day-Zero vLLM Support for Qwen4-35B-A3B](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 9.0/10

rss · vLLM Blog · Dec 4, 00:00

**「Background」** Qwen4-35B-A3B is a multimodal mixture-of-experts \(MoE\) model with 35B total and 3B active parameters, native 1M-token context, a 20B-parameter n-gram table, and multi-token prediction \(MTP\). The vLLM team targeted day-0 support across NVIDIA, AMD, and T-Head while making million-token serving efficient and reinforcement-learning \(RL\) rollouts match training.

**「Solution」** Only 10 of 40 layers use sparse attention; the other 30 use fixed-state Gated DeltaNet, so caching only the sparse layers in model-trained NVFP4 requires 8 GiB per 1M tokens, versus 80 GiB if BF16 full attention were used in all 40 layers; the 20.5 GB n-gram table remains in pinned host memory. At 3B active parameters, overhead is substantial, so the stack updates MTP metadata on the GPU, replays later draft steps in one CUDA graph, parallelizes sampling masks, and overlaps short kernels with programmatic dependent launch. On one B300, the FP8 checkpoint reaches 514 output tokens/s for one SPEED-Bench request under recommended sampling, with 1.91 ms P50 time per output token. The authors report that without VLLM\_BATCH\_INVARIANT, 97.8% of generated tokens differed from Megatron-LM training; enabling it yielded zero mismatches in 682,536 compared bits across 10 DAPO steps with NVFP4 KV, the FP8 QSA indexer, MTP-3, prefix caching, and CUDA graphs enabled. At concurrency 32 on one GB200, invariant mode ran at 6,322 tokens/s, 92.7% of the 6,821-token/s baseline, for 512-input/2,048-output RL rollouts.

**「Takeaway」** The report presents Qwen4 as capable of efficient million-token serving on one GPU without dropping key inference features, while showing exact RL rollouts practical on the tested stack at a measurable throughput cost; broader generalization remains unproven.

**Tags**: `#vLLM`, `#Qwen4`, `#LLM inference optimization`, `#sparse attention`, `#reinforcement learning`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump Signs Law to Speed U.S. Power Infrastructure](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 8.0/10

President Donald Trump signed a bipartisan law to shorten environmental reviews and permitting for power plants, transmission grids and pipelines, generally barring later government intervention in approved projects. The law requires data-center operators to pay all transmission costs, while Trump said it would help the United States catch up with China.

telegram · zaihuapd · Dec 4, 01:20

**「背景」** 该法案在签署前已于2026年11月获美国参议院通过，旨在加快发电厂、输电线路等能源项目的许可审查，以应对不断上升的电力需求；环保团体则警告，相关改革可能削弱清洁能源开发和环境保护保障。

**「Impact」** Data-center operators must pay the full cost of transmission upgrades built to serve their facilities, raising their development costs and preventing those project-specific expenses from being shifted to households and other electricity users.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/nov/20/senate-energy-datacenters-review-bill">US Senate approves bill to speed up permitting reviews for energy...</a></li>
<li><a href="https://earthjustice.org/feature/bipartisan-american-affordability-and-jobs-act-2026-impact-guide">Guide to the Impacts of the Bipartisan American Affordability and ...</a></li>
<li><a href="https://bipartisanpolicy.org/explainer/explaining-the-affordability-in-the-bipartisan-american-affordability-and-jobs-act/">Explaining the “Affordability” in the Bipartisan American ...</a></li>

</ul>
</details>

**Tags**: `#美国能源监管`, `#电力基础设施`, `#数据中心`, `#环境审查`, `#两党法案`

---