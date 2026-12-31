---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 76 items, 11 important content pieces were selected

---

**Technology News**
1. [NIST Sets 2028 Post-Quantum Cryptography Transition Deadline](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird brings its independent browser engine to Windows](#item-tech-news-2) ⭐️ 7.0/10
3. [FBI Investigates Google Gemini AI Code Theft](#item-tech-news-3) ⭐️ 7.0/10
4. [Nvidia-backed neoclouds face a growing dependency dilemma](#item-tech-news-4) ⭐️ 7.0/10
5. [Trump Administration’s Four Uneven Science Policy Tracks](#item-tech-news-5) ⭐️ 6.0/10
6. [Courts Reject Kalshi’s Sports Contracts as Gambling](#item-tech-news-6) ⭐️ 6.0/10
7. [Snapchat Teens to Face 90-Minute Daily Limit](#item-tech-news-7) ⭐️ 6.0/10
8. [A Year of AI Security Failures and Responses](#item-tech-news-8) ⭐️ 6.0/10
9. [Major Cybersecurity Incidents of 2026](#item-tech-news-9) ⭐️ 6.0/10
10. [Reviving Legacy Operating Systems on Modern Hardware](#item-tech-news-10) ⭐️ 6.0/10

**Financial News**
1. [China issues rules for food-delivery platform subsidies](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NIST Sets 2028 Post-Quantum Cryptography Transition Deadline](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST’s cryptographic algorithm transition roadmap advances migration toward post-quantum cryptography and sets a deadline of December 31, 2028, for deprecating RSA and elliptic-curve cryptography using P-384 or larger curves. The change gives protocol, software, and infrastructure maintainers a concrete planning milestone while legacy algorithms remain available during the transition period. For developers, it is a significant migration requirement rather than an immediate algorithm switch, and the supplied discussion does not resolve which post-quantum choices to use for SSH keys or JSON Web Tokens \(JWTs\).

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Cryptographic transition context」** NIST’s Cryptographic Algorithm Transitions project records which algorithms, key sizes, and parameters it approves for specific uses and when those approvals end. Its timeline supersedes the transition guidance in SP 800-131A and NIST IR 8547, including the post–December 31, 2028 deprecation of quantum-vulnerable public-key algorithms such as RSA and elliptic-curve cryptography on P-384-or-larger curves. Post-quantum cryptography denotes public-key algorithms designed to withstand quantum attacks, rather than merely increasing the key sizes of algorithms that a sufficiently powerful quantum computer could break.

**「Migration impact」** Maintainers of RSA and P-384-or-larger elliptic-curve deployments should inventory vulnerable uses and begin transitioning products, services, and protocols to NIST-standardized post-quantum cryptography, leaving a migration runway before the roadmap’s 2028 year-end deprecation deadline.

**「Community reaction」** Commenters generally supported accelerated post-quantum migration but questioned whether a 2028 deadline is too slow for rapidly changing technology, while some suggested that more concrete guidance may still be needed. Practical uncertainty remained around selecting algorithms for SSH keys and JWTs, with requests for clearer implementation-oriented resources.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions/timelines">Cryptographic Algorithm Transitions | CSRC</a></li>
<li>Cryptographic Algorithm Transitions | CSRC | CSRC</li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">Transition to Post-Quantum Cryptography Standards</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#post-quantum security`, `#NIST standards`, `#cybersecurity`, `#software migration`

---

<a id="item-tech-news-2"></a>
### [Ladybird brings its independent browser engine to Windows](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird, an independent browser engine that is not based on Chromium, is now available in alpha form for Windows. The release expands access beyond its previous platforms and gives Windows users and developers an early opportunity to test the browser, including as an embedded web-content renderer. It should be treated as an alpha rather than a production-ready browser because compatibility, stability, and performance still require validation. The milestone adds a non-Chromium engine that could increase competition and provide an alternative to established browser architectures.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is a free, open-source web browser backed by a nonprofit and built around an engine written from scratch rather than derived from Chromium, Gecko, or WebKit. Its Windows alpha follows earlier releases for macOS and Linux and is the project’s first official release distributed as a binary rather than requiring users to build it from source.

**「Impact」** Windows developers can now evaluate Ladybird as an alternative rendering backend, but prospective users should expect an early build with unresolved compatibility and performance limitations.

**「Community discussion」** Community reaction was strongly positive, with commenters praising Ladybird’s small runtime, API design, embedding potential, privacy-oriented defaults, and reported lack of outbound requests on first launch. Practical results were mixed: one tester reported memory increasing from 112 MB at startup to about 1.5 GB across several heavy sites before falling to 180 MB, while a macOS tester saw slightly slower canvas and WebAssembly performance than Chrome.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser) - Wikipedia</a></li>
<li><a href="https://ladybird.org/index">Ladybird Ladybird brings its from-scratch browser engine to Windows in ... Independent Engine Ladybird Lands on Windows—Can It Shake Up ... Ladybird (web browser) - Wikipedia Ladybird Browser Launches for Windows in First Alpha Ladybird releases its independent browser for Windows as an ...</a></li>

</ul>
</details>

**Tags**: `#Ladybird`, `#browser-engine`, `#Windows`, `#open-source`, `#web-platform`

---

<a id="item-tech-news-3"></a>
### [FBI Investigates Google Gemini AI Code Theft](https://www.theverge.com/tech/1063534/google-gemini-hydrogen-carbon-ai-code-theft-fbi) ⭐️ 7.0/10

The FBI is reportedly investigating a cyberattack against Google in which hackers stole code from two recently released Gemini AI models. Citing an unnamed person familiar with the matter, the Financial Times says Google is working with the agency to respond, but the available report does not establish what code was taken, whether model weights were affected, or the attack&\#x27;s scope. The incident remains under investigation, and its limited technical disclosure leaves uncertainty about the intellectual property and systems compromised.

rss · The Verge · Dec 30, 14:28

**「Background」** Gemini 4 Hydrogen and Gemini 4 Carbon were targeted in an intrusion involving a cloud-based testing environment, but Google’s disclosure does not specify precisely which artifacts were copied. Model code and model weights are distinct: an AI model consists of trained numerical weights and an architecture, so theft of source code would not necessarily mean the model’s weights were also stolen.

**「Impact」** The breach has caused no reported operational disruption, but organizations relying on the two affected Gemini models could face elevated security risks if model weights were also copied, because attackers could potentially use them to remove AI safety guardrails. Google has not disclosed whether weights were taken or the incident’s financial and competitive implications, leaving the scale of downstream risk uncertain.

**「Concern Over Unclear Announcement」** Google’s announcement was criticized as vague because it did not clearly state whether the Gemini models’ weights were stolen. Helen Toner argued that Google should clarify this immediately, noting that such a theft would represent the first known case involving a leading AI company.

<details><summary>References</summary>
<ul>
<li><a href="https://dailycaller.com/2026/12/29/hacker-google-employee-credentials-steal-gemini-ai-code/">REPORT: FBI Investigating Hacking Theft Of Proprietary Code From...</a></li>
<li><a href="https://www.france24.com/en/technology/20261230-hacker-copied-code-for-two-gemini-ai-models-google-says">Hacker copied code for two Gemini AI models , Google ... - France 24</a></li>
<li><a href="https://www.linkedin.com/news/story/gemini-hack-sparks-concern-among-cybersecurity-experts-9157401/">Gemini hack sparks concern among cybersecurity experts | LinkedIn</a></li>
<li><a href="https://www.dw.com/en/googles-gemini-ai-code-stolen-by-unknown-hacker/a-80318827">Google &#x27;s Gemini AI code stolen by unknown hacker</a></li>
<li><a href="https://www.cnbc.com/2026/12/30/google-says-the-gemini-hack-was-material-it-hasnt-said-why.html">Google says the Gemini hack was material. It hasn’t said why</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#Google Gemini`, `#code theft`, `#cyberattack`, `#FBI investigation`

---

<a id="item-tech-news-4"></a>
### [Nvidia-backed neoclouds face a growing dependency dilemma](https://www.theverge.com/ai-artificial-intelligence/1063028/nvidia-neocloud-coreweave-financing) ⭐️ 7.0/10

Nvidia’s backing helped fuel a neocloud sector composed of companies that purchase its GPUs and rent AI compute to model developers and operators. The chipmaker has invested in CoreWeave, Crusoe, Lambda, Nebius, Nscale, GMI Cloud, Volta, and IREN, among others, giving it a major role in the sector’s expansion. However, this close relationship may become a source of tension as neoclouds mature, because their businesses depend heavily on Nvidia hardware while their strategic interests may diverge. The analysis identifies 2027 as a potentially turbulent inflection point when changes in supplier dependence and strategy could reshape the neocloud market.

rss · The Verge · Dec 30, 13:00

**「Background」** Neoclouds are specialized GPU-cloud providers that purchase chips such as Nvidia&\#x27;s accelerators and rent that computing capacity to organizations training or running AI models. Nvidia&\#x27;s investments in firms including CoreWeave, Crusoe, Lambda, Nebius, Nscale, GMI Cloud, Volta, and IREN helped finance the sector&\#x27;s rapid expansion, creating a close commercial relationship between the chip supplier and many of its customers.

**「Industry impact」** For Nvidia-backed neoclouds, weaker financing could accelerate a 2027 shakeout in which industry executives expect only seven to ten of hundreds of AI cloud providers to survive, while Nvidia faces revenue exposure because customers outside hyperscalers account for 45% of its data-center revenue.

<details><summary>References</summary>
<ul>
<li>Nvidia funded an explosion of AI companies — now it might leave them hanging | The Verge</li>
<li>Nvidia funded an explosion of AI companies | Tech Bytes</li>
<li><a href="https://the-decoder.com/the-neocloud-shakeout-is-coming-and-nvidia-has-the-most-to-lose/">The neocloud shakeout is coming, and Nvidia has the most to lose</a></li>
<li><a href="https://www.forbes.com/sites/ronschmelzer/2026/12/10/the-ai-boom-is-running-into-a-neocloud-financing-problem/">The AI Boom Is Running Into A Neocloud Financing Problem - Forbes</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#Nvidia`, `#GPU cloud`, `#neoclouds`, `#venture funding`

---

<a id="item-tech-news-5"></a>
### [Trump Administration’s Four Uneven Science Policy Tracks](https://arstechnica.com/science/2026/12/the-trump-administration-doesnt-have-a-science-policy-it-has-four/) ⭐️ 6.0/10

In an Ars Technica analysis, John Timmer argues that the second Trump administration has pursued four distinct approaches to science-based policy rather than a single coherent strategy, with officials often acting as though the other approaches do not exist. The administration has rejected or reversed scientific findings and prior actions on climate change, “forever chemicals,” and mercury, while also proposing deep cuts to research funding, attacking universities, and promising a “second scientific revolution” and a “golden age of science.” Timmer also highlights the contradiction between seeking private-industry access to trained technical talent and policies that weaken grants, grant overheads, universities, and immigration, eroding the US scientific talent pipeline. Unlike previous Democratic and Republican administrations, which broadly supported research, this administration is portrayed as both less supportive of the research enterprise and more willing to disregard scientific conclusions; the supplied excerpt does not enumerate the four approaches individually.

rss · Ars Technica · Dec 30, 20:12

**「Background」** Historically, US administrations differed mainly in how they responded to scientific findings: Democrats generally acted on conclusions such as climate change and pollution, while Republicans generally supported research but declined to adopt related regulatory action; federal support for the research enterprise remained broadly constant. The second Trump administration breaks that pattern by combining retrenchment of climate, “forever chemical,” and mercury regulations with proposed research funding cuts, pressure on universities and immigration, and a simultaneous promise of a new scientific “golden age.” The author frames these apparently conflicting initiatives as four separate policy approaches rather than one coherent strategy.

**「Impact on research」** For U.S. researchers and universities, the policy shift has already brought layoffs at federal science agencies, pressure on grant and indirect-cost funding, and withdrawal of support for research mentioning “climate.” A judge’s temporary block of a planned $4 billion NIH overhead cut and congressional resistance show that some funding reductions have been constrained, leaving the final scale of disruption uncertain.

<details><summary>References</summary>
<ul>
<li>The Trump Administration doesn&#x27;t have a science policy; it has four - Ars Technica</li>
<li>The Trump Administration doesn&#x27;t have a science policy; it has four — Ars Technica</li>
<li><a href="https://www.theguardian.com/environment/2025/feb/21/trump-scientific-research-climate">Outcry as Trump withdraws support for research that mentions ‘ climate</a></li>
<li><a href="https://www.nytimes.com/2025/02/10/us/politics/nih-trump-lawsuit-medical-research.html">Judge Temporarily Blocks Trump Cuts to Medical Research Funding ...</a></li>
<li><a href="https://www.nbcnews.com/science/science-news/trump-science-research-funding-cuts-congress-rebuffed-rcna256793">Trump tried to gut science research funding . Courts and Congress...</a></li>

</ul>
</details>

**Tags**: `#science policy`, `#US federal policy`, `#research enterprise`, `#environmental regulation`

---

<a id="item-tech-news-6"></a>
### [Courts Reject Kalshi’s Sports Contracts as Gambling](https://arstechnica.com/tech-policy/2026/12/prediction-markets-in-2026-we-dont-offer-gambling-judges-yes-you-do/) ⭐️ 6.0/10

Kalshi’s attempt to offer sports-event prediction markets nationwide was curtailed after multiple 2026 court rulings rejected its argument that its paid “Yes” contracts were regulated swaps rather than gambling. In a unanimous 3-0 Ninth Circuit decision, a panel of Trump-appointed judges held that Nevada could stop Kalshi from accepting sports wagers, including proposition bets, point spreads, exact scores, and parlays, because the contracts’ substance was sports gambling. The CFTC and Kalshi had argued that federal commodities law preempts state gambling restrictions, with the Trump administration supporting Kalshi, but judges appointed by both Trump and Democratic presidents rejected that position in the reported rulings. Kalshi may now have to comply with state gambling laws and taxes like sportsbooks and casinos, while states could seek restitution for consumers’ losses, making its nationwide model dependent on state-by-state legality.

rss · Ars Technica · Dec 30, 12:00

**「Legal Background」** Kalshi offers sports-event contracts on a Commodity Futures Trading Commission-designated contract market and argues that they are federally regulated swaps rather than gambling wagers. The dispute turns on whether CFTC jurisdiction preempts state gambling laws, which states use to prohibit or restrict sports betting. In its August 28, 2026 decision, the Ninth Circuit affirmed in part the dissolution of an injunction favoring Kalshi and remanded only the separate election-contract issue, allowing Nevada to enforce its laws against the sports-event platform.

**「Impact」** Kalshi can no longer offer sports-event contracts nationwide and has halted trading in certain states, so users in enforcement states may lose access while Kalshi weighs state-specific gambling compliance and taxes. If states prevail more broadly, Kalshi could also be required to return money to users who lost on illegal contracts.

<details><summary>References</summary>
<ul>
<li><a href="https://cdn.ca9.uscourts.gov/datastore/opinions/2026/08/28/25-7516.pdf">UNITED STATES COURT OF APPEALS FOR THE NINTH CIRCUIT</a></li>
<li><a href="https://www.hklaw.com/en/insights/publications/2026/08/ninth-circuit-upholds-state-and-tribal-authority-over-sports-related">Ninth Circuit Upholds State and Tribal Authority Over Sports ...</a></li>
<li><a href="https://law.justia.com/cases/federal/appellate-courts/ca9/25-7516/25-7516-2026-08-28.html">KALSHIEX, LLC V. ASSAD, No. 25-7516 (9th Cir. 2026) :: Justia</a></li>
<li><a href="https://coinalertnews.com/news/2026/07/21/washington-court-blocks-kalshi-sports-markets">Washington Court Blocks Kalshi Sports Prediction Markets Over...</a></li>

</ul>
</details>

**Tags**: `#prediction markets`, `#Kalshi`, `#sports betting regulation`, `#event contracts`, `#US courts`

---

<a id="item-tech-news-7"></a>
### [Snapchat Teens to Face 90-Minute Daily Limit](https://www.theverge.com/tech/1063552/snapchat-child-safety-lawsuit-settlement) ⭐️ 6.0/10

Snapchat agreed to impose a 90-minute daily usage limit for teenagers as part of a child-safety settlement with 39 US states and territories. The company will also introduce nighttime restrictions and new controls over its algorithmic feed. Snapchat says it will pay $350 million to the participating states and territories. The supplied excerpt does not specify implementation dates, detailed eligibility rules, or how the new restrictions will be enforced.

rss · The Verge · Dec 30, 15:23

**「Child-safety settlement context」** A child-safety settlement lets participating jurisdictions resolve claims against a platform through a combination of compensation and enforceable product changes. Snapchat’s agreement covers 39 U.S. states and territories; Snap expects to pay $350 million initially, with the amount potentially rising to $500 million if more states join, while the settlement also requires new in-app protections for teenagers.

**「Impact on teen safety controls」** Snapchat’s U.S. teen experience will be constrained by a 90-minute daily limit, nighttime restrictions, and new algorithmic-feed controls as the company addresses a child-safety settlement. The financial obligation starts at $350 million but could rise to $500 million if additional states join the agreement.

<details><summary>References</summary>
<ul>
<li>Snapchat owner agrees to pay up to $500m in US child safety settlement</li>
<li>Snap To Pay $350M, Launch In-App Protections In Teen Addiction Settlement</li>
<li><a href="https://www.theverge.com/tech/1063552/snapchat-child-safety-lawsuit-settlement">Snapchat will add a 90-minute time limit for teens as part of child ...</a></li>
<li><a href="https://www.bbc.com/news/articles/cwm22x8rrjvgo">Snapchat owner agrees to pay up to $500m in US child safety ...</a></li>

</ul>
</details>

**Tags**: `#Snapchat`, `#child safety`, `#algorithmic feeds`, `#social media regulation`, `#product safety`

---

<a id="item-tech-news-8"></a>
### [A Year of AI Security Failures and Responses](https://www.theverge.com/ai-artificial-intelligence/1061417/ai-security-hugging-face-openai-anthropic) ⭐️ 6.0/10

The Verge reviews a year of AI security incidents and the people working to address them, framing 2026 as a period marked by a rapid succession of cybersecurity failures and disclosures. The supplied excerpt says these incidents began appearing in April and continued with a new headline or disclosure at least monthly, and sometimes weekly. Although the article&\#x27;s headline suggests AI “hacked it all,” the excerpt provides no specific incidents, technical mechanisms, affected systems, or evidence supporting that broad claim, so its concrete details cannot be assessed from this extract.

rss · The Verge · Dec 30, 12:00

**「Background」** The article is a retrospective on a rapid series of AI-related cybersecurity failures and disclosures during 2026, beginning in April, and the defenses being developed in response. Its framing connects recurring security headlines with the broader challenge of protecting AI systems and the organizations that use them, although the supplied excerpt provides few technical details about the individual incidents.

**「Impact」** For organizations deploying AI, the rapid succession of 2026 security disclosures makes continuous testing, monitoring, and hardening of models and connected tools a practical requirement rather than a one-time security check.

**Tags**: `#AI security`, `#cybersecurity`, `#AI incidents`, `#technology analysis`

---

<a id="item-tech-news-9"></a>
### [Major Cybersecurity Incidents of 2026](https://techcrunch.com/2026/12/30/the-worst-hacks-breaches-and-cyberattacks-of-2026/) ⭐️ 6.0/10

TechCrunch’s year-end roundup identifies a “massive DOGE data breach,” compromises of critical infrastructure, and hacks of federal agencies as among the most damaging security incidents of 2026. The piece frames its selection as a survey of consequential cyberattacks and data breaches affecting government and infrastructure. However, the supplied excerpt provides no technical details, impact figures, affected systems, timeline, evidence, or ranking criteria. The roundup therefore offers a headline-level overview rather than enough information to assess the severity or compare the incidents.

rss · TechCrunch · Dec 30, 17:05

**「Context」** This year-end retrospective groups notable 2026 incidents into data breaches, federal-agency compromises, and cyberattacks affecting critical infrastructure. It references a large DOGE-related breach, but the supplied excerpt provides no incident chronology, technical details, impact figures, or evidence for comparing the severity of the cases.

**「Impact」** Federal agencies and critical-infrastructure operators face heightened risks of data exposure and operational disruption from the reported compromises, although the supplied summary provides no incident-specific impact figures or confirmed consequences.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/">TechCrunch | Startup and Technology News</a></li>
<li><a href="https://techcrunch.com/2026/12/30/the-worst-hacks-breaches-and-cyberattacks-of-2026/">The worst hacks, breaches, and cyberattacks of 2026 - TechCrunch</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data breaches`, `#critical infrastructure`, `#government security`

---

<a id="item-tech-news-10"></a>
### [Reviving Legacy Operating Systems on Modern Hardware](https://www.theregister.com/on-prem/2026/12/30/bringing-old-oses-back-to-life-on-modern-hardware/5318633) ⭐️ 6.0/10

Liam Proven’s December 30, 2026 article in The Register explores ways to run Mac OS 9 in a browser, Windows 98 on Apple silicon, and Linux on modern hardware. The examination considers how emulation and virtualization can adapt legacy operating systems to contemporary browser, ARM, and Linux environments. The supplied excerpt does not include specific configurations, version requirements, performance measurements, or compatibility results, so the article’s detailed technical conclusions remain unclear.

rss · The Register · Dec 30, 20:01

**「Legacy OS Revival」** Running legacy operating systems on modern hardware typically relies on emulation to recreate an old computing environment, or virtualization to host a compatible guest system without the original machine. Browser-based classic Mac emulation predates the article: Infinite Mac offered it in 2022, while MacPhoenix supports Mac OS versions from System 6.0.8 through Mac OS 9.0.4 and can run classic applications and Finder up to Mac OS 8.6 without Apple’s proprietary ROM firmware.

**「Practical impact」** Developers and retrocomputing enthusiasts can run Mac OS 9, Windows 98, and Linux on current browser-, ARM-, and Linux-based platforms through emulation or virtualization, making legacy software and workflows easier to evaluate without dedicated period hardware. Such environments still inherit legacy operating systems’ security, patching, and compatibility limitations and should not be assumed suitable for production use.

<details><summary>References</summary>
<ul>
<li><a href="https://baudrate.tw/articles/bringing-old-oses-back-to-life-on-modern-hardware-7b371bd6">Bringing old OSes back to life on modern hardware · Baudrate</a></li>
<li><a href="https://milestone.tech/cybersecurity/legacy-operating-systems-and-the-cybersecurity-risks-they-carry/">Legacy Operating Systems and the Cybersecurity Risks they Carry</a></li>
<li><a href="https://modlogix.com/blog/legacy-systems-and-cybersecurity-risks-what-you-need-to-know-in-2025/">Legacy Systems and Cybersecurity Risks: What You Need to Know ... Legacy Systems: Rip and Replace or Keep Them Going? What Is Legacy Operating System? Definition &amp; Examples My Top Five Security Considerations in Legacy System ... Legacy IT Systems: Unique Protection Required - Morphisec</a></li>

</ul>
</details>

**Tags**: `#legacy operating systems`, `#emulation`, `#virtualization`, `#Apple silicon`, `#retrocomputing`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China issues rules for food-delivery platform subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

China’s State Administration for Market Regulation released ten rules for food-delivery platform subsidies on December 30, barring platforms from compelling merchants to join promotions or shifting subsidy costs onto merchants and riders. Platforms must disclose the amount, type and start and end dates of promotions at least seven days in advance and may not use prolonged, large subsidies to exclude or restrict competitors.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The rules address delivery-app promotions in which platforms match rivals’ discounts or prices and control app traffic, while shifting some subsidy costs onto merchants and riders.

**「Industry impact」** Merchants and riders gain direct cost protection because platforms can no longer compel them to join promotions or transfer subsidy costs to them.

<details><summary>References</summary>
<ul>
<li><a href="https://post.smzdm.com/p/a5rvp6px/">post.smzdm.com/p/a5rvp6px</a></li>

</ul>
</details>

**Tags**: `#外卖监管`, `#平台补贴`, `#反垄断竞争`, `#骑手权益`, `#消费者保护`

---