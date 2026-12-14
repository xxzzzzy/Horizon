---
layout: default
title: "Horizon Summary: 2026-12-14 (EN)"
date: 2026-12-14
lang: en
---

> From 70 items, 14 important content pieces were selected

---

**Technology News**
1. [GPT-6.3 Astra Builds Animation from Images and Code](#item-tech-news-1) ⭐️ 7.0/10
2. [Azure storage outage disrupts downstream services](#item-tech-news-2) ⭐️ 7.0/10
3. [Gravity Linux Adds Vulkan 1.4 Support for M4 Macs](#item-tech-news-3) ⭐️ 6.0/10
4. [HN Developers Showcase AI, Apple ML, and Live Webcams](#item-tech-news-4) ⭐️ 6.0/10
5. [Claude users prioritize AI safety](#item-tech-news-5) ⭐️ 6.0/10
6. [D.C. Group Says Chip Smuggling Is Larger Than Known](#item-tech-news-6) ⭐️ 6.0/10
7. [Game-Based Techniques May Hinder AI Cyberattacks](#item-tech-news-7) ⭐️ 6.0/10
8. [Wikimedia Says AI Competition Tripled Hardware Bills](#item-tech-news-8) ⭐️ 6.0/10
9. [Cisco to Withdraw OpenDNS in Belgium Over Copyright Rules](#item-tech-news-9) ⭐️ 6.0/10
10. [Woolworths Uses Manual Procedures After Cyberattacks](#item-tech-news-10) ⭐️ 6.0/10
11. [Doctors Earn $500 an Hour Training AI Clones](#item-tech-news-11) ⭐️ 6.0/10
12. [Omantel Consortium Plans $1.5B Nvidia AI Data Center](#item-tech-news-12) ⭐️ 6.0/10

**Technology Blog**
1. [DeepSeek-V4.1-Flash Decode Scaling on Atlas 950](#item-tech-blog-1) ⭐️ 8.0/10

**Financial News**
1. [China Shifts Some Consumption Taxes to Retail](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [GPT-6.3 Astra Builds Animation from Images and Code](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 7.0/10

Simon Willison’s early test of OpenAI’s GPT-6.3 Astra, conducted about 48 hours after general availability, produced a complete 30-second animated video by combining generated images with custom code rather than using a native video generator, as OpenAI had retired Sora earlier in 2026. In a fresh “Work” session in the ChatGPT iOS app using GPT-6.3 Astra Ultra, Willison prompted the model to “Make the most AI-slop video you possibly can”; Astra created six three-panel reference images and supplied an animation package containing 1,635 lines of C++, 660 lines of Python, and 158 lines of JavaScript. Its C++ engine simulated flowing tears, generated rotating coins and fluttering banknotes, and deformed image parts to animate a cycling pelican, while Python ctypes connected CMU’s Flite speech synthesizer and FluidSynth with the TimGM6mb.sf2 sound font, and a Node.js script rendered captions. The exact model behind Astra’s image\_gen tool was not exposed; Willison merely expected ChatGPT Images 2.6, released November 4, while ChatGPT memory invisibly supplied personal notes that influenced the pelican sequence. The documented experiment demonstrates an inventive 2D animation workflow but does not substantiate the broader 3D-modeling capability claimed in the headline or provide comparative quality or performance benchmarks.

rss · Simon Willison · Dec 13, 22:16

**「Background」** GPT-6.3 Astra is OpenAI’s newly introduced flagship model, positioned for complex work. The video-generation workflow described here is compositional rather than a dedicated text-to-video model: Astra generated reference images with the image\_gen tool, then used custom code—including C++—to animate them; this context is especially relevant because OpenAI had retired Sora earlier in 2026.

**「Impact」** Developers can treat Astra as an end-to-end animation toolchain rather than a standalone video generator: Willison&\#x27;s test combined six image\_gen outputs with a custom 1,635-line C++ engine, Python, and JavaScript to produce a 30-second video, while launch coverage also notes Blender and Three.js workflows, though the underlying image model remained unspecified.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-6-3-astra/">Introducing GPT‑6.3 Astra | OpenAI</a></li>
<li><a href="https://createmotion.io/guides/gpt-6-3-astra-motion-and-3d/">GPT-6.3 Astra for Motion, 3D &amp; Code-to-Video</a></li>

</ul>
</details>

**Tags**: `#GPT-6.3 Astra`, `#AI video generation`, `#3D modeling`, `#multimodal AI`

---

<a id="item-tech-news-2"></a>
### [Azure storage outage disrupts downstream services](https://www.theregister.com/off-prem/2026/12/13/microsoft-has-broken-its-own-cloud-again-this-time-azure-storage-and-a-dozen-downstream-services/5316267) ⭐️ 7.0/10

An 11-hour Azure storage incident left some storage resources inaccessible across multiple regions and reportedly disrupted about a dozen dependent cloud services. Microsoft said there was no evidence of a cyberattack and that a recent software or configuration change was a possible cause, while the exact root cause remained under investigation. The company paused routine deployments and began server-recovery procedures, but a full restoration timeline was initially unknown. The available account provides little technical detail or root-cause evidence, so attributing the outage definitively to a bad update remains provisional.

rss · The Register · Dec 13, 22:22

**「Background」** Azure Storage is shared infrastructure for multiple Azure services, so a failure in portions of the storage layer can cascade into downstream services rather than remain confined to storage itself. Microsoft said the incident affected storage resources across more than 30 regions and found no evidence of a cybersecurity event, instead pointing to a recent software or configuration change as a possible cause. This update-driven failure mode recalls the July 2024 CrowdStrike outage, when a faulty security update disrupted Windows systems across organizations.

**「Impact on Azure workloads」** Azure Storage customers and the Azure services built on that infrastructure, including virtual machines and database services, experienced failed storage operations, increased latency, and intermittent availability during the roughly 11-hour incident, which Microsoft attributed to a bad software or configuration change rather than a cyberattack. Microsoft has paused routine deployments and started server restore procedures without a firm full-recovery time, and a later report attributing the outage to Host Agent \(RDAgent\) memory corruption across 30+ regions — including a claim about more than 250 grounded IndiGo flights — is not yet corroborated by Microsoft&\#x27;s own status history.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2024_CrowdStrike-related_IT_outages">2024 CrowdStrike-related IT outages - Wikipedia</a></li>
<li><a href="https://brutalist.report/">The day&#x27;s headlines delivered to you without bullshit.</a></li>
<li><a href="https://www.theregister.com/off-prem/2026/12/13/microsoft-has-broken-its-own-cloud-again-this-time-azure-storage-and-a-dozen-downstream-services/5316267">Microsoft has broken its own cloud again – this time Azure ...</a></li>
<li><a href="https://azure.status.microsoft/status/history?culture=en-us">Azure status history | Microsoft Azure - azure.status.microsoft</a></li>
<li><a href="https://trendyflash.com/news/microsoft-azure-global-storage-outage-rdagent-memory-corruption-yg6t-sk8">Microsoft Azure Global Outage (Dec 13–14, 2026): RDAgent ...</a></li>

</ul>
</details>

**Tags**: `#Microsoft Azure`, `#cloud outage`, `#service reliability`, `#software updates`, `#infrastructure`

---

<a id="item-tech-news-3"></a>
### [Gravity Linux Adds Vulkan 1.4 Support for M4 Macs](https://gravitylinux.org/blog/m4-release/) ⭐️ 6.0/10

Gravity Linux released support for M4 Macs with Vulkan 1.4, extending Linux graphics support to recent Apple Silicon hardware. Discussion centered on Gravity’s audio architecture: commenter amluto described its beatdropd as an inline DSP that processes output samples while monitoring speaker sense data, contrasting it with Asahi Linux’s speakersafetyd, an out-of-bound monitor that can shut off, attenuate, or otherwise correct audio when a speaker is at risk. Developers expressed interest in upstreaming this work and making it possible to run arbitrary Linux distributions, including NixOS, on Macs. Although the headline says an M5 launch is imminent, the supplied material provides no release notes, benchmarks, upstream status, or evidence for that timing.

hackernews · ADevWithAnIdea · Dec 13, 19:39 · [Discussion](https://news.ycombinator.com/item?id=50880229)

**「Background」** Running Linux on Apple Silicon generally requires developing support for device drivers Apple does not publish, which is why projects such as Gravity Linux and Asahi Linux maintain substantial graphics, audio, and hardware-integration work. In this release, “M4-class Macs” identifies the targeted Apple Silicon generation, while Vulkan 1.4 is the graphics API version exposed for hardware-accelerated rendering; the release material describes the support as alpha and warns that many eligible machines remain untested.

**「Impact on Mac users」** For owners of M4-class Macs and the MacBook Neo, Gravity Linux’s alpha provides a Fedora-based Linux desktop with Vulkan 1.4 GPU support, expanding the hardware options for users who prefer Apple devices but not Apple’s operating system.

**「Community Discussion」** Participants broadly welcomed Linux support for Apple hardware, especially the prospect of running any Linux distribution on a Mac without relying on macOS or an Apple account. One commenter strongly favored Gravity’s inline beatdropd design over Asahi’s speakersafetyd, while another cautioned against a zero-sum view, saying other distributions use upstream patches from Asahi and that the project focuses on upstreaming its work.

<details><summary>References</summary>
<ul>
<li><a href="https://www.remio.ai/articles/gravity-linux-m4-alpha-adds-vulkan-1-4">Gravity Linux M4 Alpha Adds Vulkan 1.4 | remio</a></li>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/gravity-linux-brings-vulkan-gaming-to-m4-macs">Gravity Linux brings Vulkan gaming to M4 Macs | StartupHub.ai</a></li>
<li><a href="https://img.sauf.ca/pictures/2026-12-14/da0aa0793751dba8f16995a321f546d1.pdf">Support for M4 Class Macs with Vulkan 1.4; Significant M5 ...</a></li>
<li><a href="https://gravitylinux.org/">Gravity Linux — Linux for modern Apple Silicon Macs</a></li>
<li><a href="https://daily.dev/posts/linux-for-m4-macs-with-vulkan-1-4-m5-launch-imminent-gravity-linux-release-xfjqe4ivn">Linux for M4 Macs with Vulkan 1.4; M5 Launch Imminent;...</a></li>

</ul>
</details>

**Tags**: `#Linux on Apple Silicon`, `#Vulkan graphics`, `#M4 Mac hardware`, `#open-source operating systems`, `#audio stack`

---

<a id="item-tech-news-4"></a>
### [HN Developers Showcase AI, Apple ML, and Live Webcams](https://news.ycombinator.com/item?id=50880426) ⭐️ 6.0/10

The December 2026 “What are you working on?” Hacker News thread collects developer project showcases rather than a single coordinated release. One contributor reports training a 350M-parameter Dutch LLM on a Mac Studio, targeting post-training around Wednesday, and has open-sourced a “Fused Metal 4 NAX FlashAttention-2 forward + backward kernel” through the mlx-photon project; they claim optimized matrix multiplication can be up to 211% faster than default Metal kernels on modern Apple hardware. Another presents World Watcher, an interactive map that geolocates live YouTube webcam streams, plays them on the map, removes or replaces offline feeds several times daily, and supports filters by place or feature. Additional comments introduce smaller tools such as the fully client-side VanityDomain finder and Pagecord, but the excerpt provides little independent verification of the performance claims or project status.

hackernews · david927 · Dec 13, 19:58

**「Project Context」** This Hacker News “What are you working on?” thread is a show-and-tell space where developers describe current projects, including a 350M-parameter LLM for the Netherlands, optimized Apple-silicon machine-learning kernels, and an interactive map of live webcams. The MLX/Metal work concerns fused FlashAttention-2 forward and backward kernels for Apple Silicon, including packed variable-length attention, while World Watcher places publicly available YouTube live streams on a geolocated map.

**「Impact」** The open-source MLX/Metal FlashAttention-2 kernel gives Apple-silicon ML developers a route to faster attention and matrix multiplication, with its author reporting speedups of up to 211% over the default Metal kernels on modern Apple hardware. If reproduced, those gains could reduce experimentation and training time, but the figures are self-reported and should be benchmarked on the target hardware before adoption.

**「Community Reaction」** Discussion consists mostly of individual show-and-tell posts, with builders emphasizing the usefulness and technical ambition of their projects, including turning a favorite resort-webcam program into a broader live-world map. There is little direct debate or consensus in the excerpt, and the strongest technical comparisons remain the authors’ own claims rather than benchmarks independently demonstrated by other commenters.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/davedx/mlx-photon">GitHub - davedx/mlx-photon: Fused Metal 4 NAX FlashAttention ...</a></li>
<li><a href="https://worldwatcher.live/privacy">World Watcher – livecam map</a></li>
<li><a href="https://news.ycombinator.com/item?id=50032872">Show HN: World Watcher – a map to seamlessly... | Hacker News</a></li>

</ul>
</details>

**Tags**: `#AI/ML`, `#LLMs`, `#Apple MLX`, `#Open Source`, `#Show and Tell`

---

<a id="item-tech-news-5"></a>
### [Claude users prioritize AI safety](https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/) ⭐️ 6.0/10

Anthropic surveyed 490,074 Claude and Claude Code users about how AI has affected their lives and what they want from the company. The survey identifies AI safety as users’ most important request, making safety a central consideration for Anthropic’s product priorities. The large respondent pool provides a notable signal, but the supplied excerpt does not explain the survey methodology or provide detailed findings or independent analysis, limiting confidence in its broader significance.

rss · TechCrunch · Dec 13, 19:33

**「Background」** Anthropic describes itself as an AI safety and research company working to build reliable, interpretable, and steerable AI systems. Claude is its AI assistant for tasks such as writing, analysis, and coding, and the survey covered users of both Claude and Claude Code.

**「Impact」** For Claude and Claude Code users, the survey creates strong product pressure on Anthropic to prioritize safety features and enforcement, consistent with its existing safeguards and Usage Policy work covering child safety, election integrity, cybersecurity, healthcare, and finance.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/">Claude users ’ biggest request is AI safety | TechCrunch</a></li>
<li><a href="https://www.anthropic.com/">Home \ Anthropic</a></li>
<li><a href="https://claude.ai/">Sign in or create an account | Claude . ai</a></li>
<li><a href="https://www.anthropic.com/news/building-safeguards-for-claude">Building safeguards for Claude \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/news/usage-policy-update">Usage Policy update \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#Anthropic`, `#Claude`, `#user research`, `#AI governance`

---

<a id="item-tech-news-6"></a>
### [D.C. Group Says Chip Smuggling Is Larger Than Known](https://techcrunch.com/2026/12/13/the-quiet-dc-outfit-that-helped-crack-open-megaspeed-says-its-just-the-tip-of-the-iceberg/) ⭐️ 6.0/10

TechCrunch reports that a roughly 60-person Washington, D.C.-based organization helped uncover “Megaspeed,” described in the supplied account as a semiconductor-smuggling operation. The group’s leader, who manages the organization in a startup-like fashion, says the smuggling problem is substantially larger than most people appreciate. The case highlights potential hardware supply-chain-security consequences because it suggests unauthorized chip activity may be more extensive than publicly understood. However, the available synopsis does not name the organization, explain its investigative methods, identify the chips involved, or provide evidence quantifying the alleged scale.

rss · TechCrunch · Dec 13, 18:46

**「Why Chip Smuggling Matters」** Semiconductor smuggling can involve chips entering markets through unauthorized or deceptive channels, making their origin and compliance status harder to verify. “Megaspeed” appears to be the name of the case or operation the D.C. group helped expose, but the supplied material does not provide enough detail to distinguish those possibilities.

**「Potential Supply-Chain Consequences」** If the group’s assessment is supported, semiconductor manufacturers, hardware vendors, and regulators could face broader chip-provenance and supply-chain-security risks than currently visible. The supplied material contains no figures or enforcement results, so it does not establish the operation’s scale or immediate impact.

**Tags**: `#semiconductors`, `#chip-smuggling`, `#supply-chain-security`, `#hardware`

---

<a id="item-tech-news-7"></a>
### [Game-Based Techniques May Hinder AI Cyberattacks](https://techcrunch.com/2026/12/13/researchers-found-that-video-games-like-tetris-can-hinder-ai-cyberattacks/) ⭐️ 6.0/10

Researchers have identified a game-based approach that may help defend against AI-powered cyberattacks, with video games such as Tetris cited as examples of techniques that could hinder malicious AI activity. The method is presented as an unusual potential cybersecurity tool for addressing the growing threat of automated attacks. However, the available report provides no methodology, detailed findings, limitations, or deployment requirements, leaving its practical significance uncertain pending further technical evidence and validation.

rss · TechCrunch · Dec 13, 15:00

**「Background」** Tracebit researchers tested whether classic video games could distract autonomous AI agents performing security assessments in an AWS environment. Games such as Tetris, NetHack, Frogger, and Breakout redirected the agents’ time and resources, demonstrating an indirect defense that targets the behavior of an attacking AI rather than the system being attacked.

**「Security impact」** In experimental tests, defenders diverted AI cyberattack agents into games such as Tetris instead of allowing them to exploit vulnerable cloud infrastructure, creating time to respond. The approach remains experimental, so its effectiveness against real-world attacks has not been established.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/13/researchers-found-that-video-games-like-tetris-can-hinder-ai-cyberattacks/">Researchers found that video games like Tetris can hinder AI ...</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games">Researchers derailed AI cyberattacks with video games - The Verge</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/">AI-powered cyberattacks can be disrupted by Tetris, Breakout</a></li>
<li><a href="https://www.techbuzz.ai/articles/video-games-stop-ai-cyberattacks-in-security-experiment">Video Games Stop AI Cyberattacks in Security Experiment</a></li>
<li><a href="https://www.darkreading.com/cybersecurity-operations/researchers-trick-offensive-ai-agents-video-games">Researchers Trick Offensive AI Agents Into Playing Video Games</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cybersecurity`, `#adversarial AI`, `#video games`

---

<a id="item-tech-news-8"></a>
### [Wikimedia Says AI Competition Tripled Hardware Bills](https://www.theregister.com/on-prem/2026/12/14/ai-tripled-our-hardware-bills-in-a-year-wails-wikimedia-foundation/5316307) ⭐️ 6.0/10

The Wikimedia Foundation says its hardware bills tripled over the past year amid AI-related competition for computing equipment from major technology companies. Wikimedia warns that even large, for-profit organizations are now struggling to compete with tech giants for hardware. The account provides no itemized costs, procurement details, or methodology, leaving the scale and specific causes of the increase unclear.

rss · The Register · Dec 14, 06:12

**「The AI hardware boom」** The Wikimedia Foundation operates Wikipedia and other open-knowledge services, requiring large-scale purchases of processors, memory and storage. The AI boom has drawn major technology companies and data-center builders into the same procurement market, tightening supply and raising hardware prices for organizations competing for computing equipment.

**「Infrastructure cost pressure」** Wikimedia’s tripling hardware bill could constrain funding and capacity for its volunteer-run services, even as bots generate 65% of the foundation’s most expensive core-infrastructure requests while accounting for 35% of pageviews. More broadly, AI-driven competition for hardware is making compute less accessible even to large organizations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theregister.com/on-prem/2026/12/14/ai-tripled-our-hardware-bills-in-a-year-wails-wikimedia-foundation/5316307">AI tripled our hardware bills in a year, wails Wikimedia ...</a></li>
<li><a href="https://www.martincid.com/technology-sv/wikipedia-hardware-costs-tripled-ai-chip-shortage-13-million/">Wikipedia’s hardware bill tripled to $13 million as AI buys ...</a></li>
<li><a href="https://en.wikipedia.org/">Wikipedia, the free encyclopedia</a></li>
<li><a href="https://arstechnica.com/information-technology/2025/04/ai-bots-strain-wikimedia-as-bandwidth-surges-50/">AI bots strain Wikimedia as bandwidth surges 50% - Ars Technica</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#Wikimedia Foundation`, `#hardware costs`, `#compute procurement`

---

<a id="item-tech-news-9"></a>
### [Cisco to Withdraw OpenDNS in Belgium Over Copyright Rules](https://www.theregister.com/networks/2026/12/14/cisco-says-belgian-copyright-law-is-offside-will-pull-opendns-on-dec-17/5316299) ⭐️ 6.0/10

Cisco says Belgium’s copyright rules are unlawful and plans to withdraw its OpenDNS service from the country on December 17, 2026. The dispute concerns court-mandated DNS blocking used to enforce copyright policy, although the available report does not identify the specific statute or ruling involved. An ICANN officer separately warned that European court rulings could weaken DNS resilience. The supplied account does not explain how Cisco will implement the withdrawal or what alternatives it will offer affected users.

rss · The Register · Dec 14, 04:50

**「DNS Blocking in Belgium」** DNS resolvers translate domain names into IP addresses, allowing court orders to require them to withhold resolution for specified streaming or piracy sites. Belgium’s order was obtained by DAZN and its Belgian partner, The 12th Player, and follows Cloudflare’s withdrawal from the market; Cisco appealed the ruling, while ICANN officer David Huberman warned that similar European decisions could weaken DNS resilience.

**「OpenDNS withdrawal reduces Belgian resolver options」** Belgian users will lose access to OpenDNS on December 17, 2026, when Cisco withdraws the service under a court order requiring DNS resolvers to block domains requested by copyright rights holders, further reducing resolver choices following Cloudflare&\#x27;s exit.

<details><summary>References</summary>
<ul>
<li><a href="https://news.lavx.hu/article/cisco-to-pull-opendns-from-belgium-on-dec-17-after-copyright-blocking-order">Cisco to pull OpenDNS from Belgium on Dec. 17 after copyright ...</a></li>
<li><a href="https://www.nlcyber.com/all/news/5c26b0fb-3d4f-48e8-b62e-6a376d0dc6c9">Cisco says Belgian copyright law is offside, will pull ...</a></li>
<li><a href="https://legaltechdigest.com/news/cisco-to-end-opendns-service-in-belgium-over-copyright-law-conflict">Cisco to End OpenDNS Service in Belgium Over Copyright Law ...</a></li>
<li><a href="https://news.lavx.hu/article/cisco-to-pull-opendns-from-belgium-on-dec-17-after-copyright-blocking-order">Cisco to pull OpenDNS from Belgium on Dec. 17 after copyright ...</a></li>

</ul>
</details>

**Tags**: `#DNS`, `#network policy`, `#copyright enforcement`, `#OpenDNS`, `#Belgium`

---

<a id="item-tech-news-10"></a>
### [Woolworths Uses Manual Procedures After Cyberattacks](https://www.theregister.com/security/2026/12/14/australian-supermarket-woolworths-using-manual-procedures-to-get-food-into-stores-after-cyberattacks/5316291) ⭐️ 6.0/10

Australian supermarket chain Woolworths is reportedly using manual procedures to continue replenishing food into its stores following cyberattacks. The fallback indicates that the disruption affected physical store-replenishment operations. The supplied account does not identify the attackers, technical cause, number of affected stores, recovery timeline, or extent of any broader impact.

rss · The Register · Dec 14, 01:08

**「Retail Systems Disruption」** Woolworths Group’s retail operations rely on automated ordering and distribution systems that move stock from warehouses to stores. Following the December 2026 cyberattacks, automated systems were shut down or disrupted, forcing distribution centres in Victoria and New South Wales to process orders manually; the wider series of incidents also compromised Australian customer information.

**「Store stock shortages and offline online ordering」** Woolworths is now keeping food flowing into stores through manual procedures, but the fallout is visible on the shop floor, with empty produce shelves and store supply shortages reported after the chain shut down its systems and website following a second cyberattack this month. Online ordering remained offline with &quot;no timeline&quot; for restoration as CEO Amanda Bardwell told reporters, leaving customers dependent on whatever physical inventory stores could still stock.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Woolworths_cyber_attacks">2026 Woolworths cyber attacks - Wikipedia</a></li>
<li><a href="https://www.theregister.com/security/2026/12/14/australian-supermarket-woolworths-using-manual-procedures-to-get-food-into-stores-after-cyberattacks/5316291">Australian supermarket Woolworths using ‘manual procedures ...</a></li>
<li><a href="https://www.abc.net.au/news/2026-12-09/woolworths-hack-distribution-centres-manual-system-stock-shelves/107478474">Woolworths distribution centres processing orders manually ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/2026_Australian_cyberattacks">2026 Australian cyberattacks - Wikipedia</a></li>
<li><a href="https://texxr.com/1301324/woolworths-faces-supply-shortages-after-cyberattack">Woolworths Cyberattack Disrupts Store Supply | TEXXR</a></li>
<li><a href="https://www.bbc.com/news/articles/c8lydp7pgr76o">Woolworths : Cyber - attack shuts online operations of...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#cyberattacks`, `#retail systems`, `#supply-chain resilience`, `#Australia`

---

<a id="item-tech-news-11"></a>
### [Doctors Earn $500 an Hour Training AI Clones](https://www.technologyreview.com/2026/12/14/1152751/doctors-are-getting-paid-500-an-hour-to-create-ai-clones-of-themselves/) ⭐️ 6.0/10

Startups including Brox, Simile, Aaru, and Listen Labs are training AI digital twins from interviews with doctors so pharmaceutical companies can poll simulated physicians about treatment preferences, prescribing behavior, and market-research questions. Brox has onboarded more than 1,000 physicians—typically paying oncologists around $3,000 per clone and dermatologists slightly less—and counts Pfizer among its clients, while its highest-priced access costs $2 million per year. The approach promises faster, cheaper research than paying physicians directly, but its validity is uncertain: Columbia Business School professor Olivier Toubia found that 2,000 twins were not much more accurate than a general model given basic demographics, whereas Brox CEO Hamish Brocklebank reports 87% clone accuracy versus a 48% generic baseline and says AI-agent interviews can improve fidelity. The models may also blur real and synthetic testimony, raising representativeness and research-integrity concerns as investment and adoption accelerate.

rss · MIT Technology Review · Dec 14, 10:00

**「Background」** In this context, a digital twin is an AI model trained from interviews with a specific person to approximate that person’s preferences, reasoning, and likely responses to new questions. Pharmaceutical companies have traditionally used paid consultations with doctors for market research, while a newer startup model trains physician replicas so clients can poll simulated clinicians more quickly and inexpensively.

**「Implications for drug research」** Pharmaceutical companies could use AI physician clones for faster, cheaper, and more scalable treatment-preference research, but Brox’s claimed 87% answer accuracy remains uncertain: Toubia’s 2,000-twin study found personalized clones were not much more accurate than a generic model using basic demographics, so companies would need independent validation before relying on the results for drug-development or marketing decisions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.technologyreview.com/2026/12/14/1152751/doctors-are-getting-paid-500-an-hour-to-create-ai-clones-of-themselves/">Doctors are getting paid $500 an hour to create AI clones of ...</a></li>
<li><a href="https://business.columbia.edu/faculty/people/olivier-toubia">Olivier Toubia | Columbia Business School</a></li>
<li><a href="https://brox.ai/">Brox , AI to understand humans</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#digital twins`, `#healthcare`, `#pharmaceutical market research`

---

<a id="item-tech-news-12"></a>
### [Omantel Consortium Plans $1.5B Nvidia AI Data Center](https://news.google.com/rss/articles/CBMi_gFBVV95cUxPN2hadzNQRkRIWDEyOGc2TGRMdDZMNjhYU1JoVHhKN2QwSWtGVkpmNDVBVUNPZ21Ta2tqSkY0ZlZIOVlaNVpRd0g1OVQyUkpLeGtuT3lEYmJ5b3pfY0JGLVNoSEFTdzE4ZU9sanNmUVNuaFgzU3o4aXRlWml4U3lzWDBfbU9tblo1ZlA4eHNpSGdEMWJVaHV3VU9QMWJiTlhMRjZDYjRLTnd5bFJmLWJvYTJ4VVhlWlJMLWxzY2lhaFdXcjkxZ2FvdmZ2eWpmVG9aNHgyMjNsNDFIb1poUlhwZHJsUXNfeC1Qdl8tN25mb1pWblFQQ0hRc2ZBSnJqUQ?oc=5) ⭐️ 6.0/10

Forbes Middle East reports that an Omantel-led consortium plans to build a $1.5 billion AI data center in Oman designed around Nvidia hardware. The proposed investment represents a substantial regional commitment to AI computing infrastructure and would place Nvidia accelerators at the center of the planned facility. The report does not identify the consortium’s other members, provide a construction timeline, or specify the facility’s chip, server, power, and cooling configurations. Because the account is brief and lacks supporting technical or implementation details, the project remains a reported plan rather than a confirmed deployment.

google\_news · Forbes Middle East · Dec 14, 10:19

**「AI Data Center Context」** An AI data center is a computing facility built around specialized accelerators, particularly GPUs, for the parallel processing required to train and operate AI models. Nvidia is a major GPU and AI-computing platform provider, while a consortium model enables multiple organizations to combine investment and technical capabilities to deliver infrastructure at greater scale.

**「Impact」** If completed, the planned 150 MW Salalah data center would add Nvidia Vera Rubin-based AI compute capacity in Oman, but organizations would not gain access from the first phase until its targeted 2028 launch if the schedule holds.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nvidia.com/en-us/">World Leader in Artificial Intelligence Computing | NVIDIA</a></li>
<li><a href="https://cio.economictimes.indiatimes.com/news/data-center/omantel-led-consortium-to-build-1-5-billion-ai-data-center-designed-for-nvidia-chips/136721721">Omantel-Led Consortium Plans $1.5 Billion Nvidia-Powered AI ...</a></li>
<li><a href="https://www.zawya.com/en/special-coverage/swf/omantel-led-consortium-to-build-1.5bln-ai-data-center-designed-for-nvidia-chips-2941293">Omantel-led consortium to build $1.5bln AI data center ...</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#data centers`, `#Nvidia`, `#Oman`, `#investment`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [DeepSeek-V4.1-Flash Decode Scaling on Atlas 950](https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash) ⭐️ 8.0/10

rss · vLLM Blog · Dec 14, 00:00

**「Background」** The authors evaluate DeepSeek-V4.1-Flash decode on a 64-NPU Atlas 950 SuperPoD, focusing on the expert-placement, communication, scheduling, and replicated-computation costs of serving a large MoE model. The benchmark uses DEP64 \(DP64, EP64, TP1\), six steady-state batches, and a synthetic 128K-input/1K-output workload; DeepInfer comparisons come from approximate chart coordinates rather than reruns.

**「Solution」** From EP8 to EP64 at 32 requests per NPU, local target experts fall from 49 to 7 and target MegaMoE time from 18.16 to 5.06 ms, lifting per-NPU throughput 93.7% to 6,604.65 tok/s and cutting the mean decode step from 30.13 to 15.80 ms, though gains diminish beyond EP32 as other model work remains near 8.2 ms. Framework work shares attention metadata through two batched kernels, overlaps indexer preparation, pins each rank to a NUMA-local CPU pool, and shards attention-output and LM-head weights across DP subgroups with collective communication. The routed MoE path keeps MXFP4 activations and packed W4 weights through both expert matrix multiplications, fuses SwiGLU, routing, and requantization on Vector cores, and uses URMA plus Data-as-Flag to move and validate expert outputs directly at their destination; the W4A4 MegaMoE kernel is reported as 1.065×–1.276× faster than W4A8 from batch 128 to 1,024. These findings cover one model and platform, with forced balanced routing, mock KV, and synthetic draft acceptance of 3.25.

**「Takeaway」** The author’s main claim is that wide expert parallelism yields the largest early latency reduction, but further gains now require coordinated framework, kernel, CPU-scheduling, and interconnect work on the non-MoE path.

**Tags**: `#vLLM Ascend`, `#expert parallelism`, `#LLM inference optimization`, `#DeepSeek`, `#Ascend NPUs`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China Shifts Some Consumption Taxes to Retail](https://www.peopleapp.com/column/30053768626-500007830584) ⭐️ 7.0/10

China’s finance, customs and tax authorities said consumption tax on passenger cars, motorcycles, yachts, and other precious jewelry and gemstones will be collected at the retail stage rather than at production or import from Jan. 1, 2027; consumers will not need to file tax returns. They also said fireworks will be taxed separately at 10% on production or import and 5% on wholesale, keeping the combined rate at 15%.

telegram · zaihuapd · Dec 14, 09:34

**「Background」** Under the previous arrangement, consumption tax on these five product categories was collected at the production or import stage. Retailers will instead collect the tax, consumers will not need to file returns, and the revenue will initially remain with the central government before any transfer to local governments is considered.

**「Business impact」** From Jan. 1, 2027, retailers of cars, motorcycles, yachts, and jewelry must collect consumption tax at the point of sale rather than producers and importers, shifting key tax-compliance duties to retailers; consumers will not need to file consumption-tax returns.

<details><summary>References</summary>
<ul>
<li><a href="https://news.skykiwi.com/world/gj/zh/2026-12-14/556708.shtml">中国2027年起小汽车、珠宝等消费税改在零售环节征收 部分税目税率调整...</a></li>

</ul>
</details>

**Tags**: `#中国消费税`, `#零售环节征税`, `#汽车摩托车`, `#珠宝首饰`, `#烟花爆竹`

---