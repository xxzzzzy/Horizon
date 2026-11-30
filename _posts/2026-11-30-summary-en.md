---
layout: default
title: "Horizon Summary: 2026-11-30 (EN)"
date: 2026-11-30
lang: en
---

> From 55 items, 7 important content pieces were selected

---

**Technology News**
1. [Nearly 2B Credentials Exposed in Public Database](#item-tech-news-1) ⭐️ 8.0/10
2. [Cloudflare Measures Post-Quantum Encryption Adoption](#item-tech-news-2) ⭐️ 7.0/10
3. [TrojanMaxxing Targets Vision-Language Model Weights](#item-tech-news-3) ⭐️ 7.0/10
4. [Coding Agents Reshape Engineering Priorities](#item-tech-news-4) ⭐️ 7.0/10
5. [Jagex Restores RuneScape After Player Data Breach](#item-tech-news-5) ⭐️ 7.0/10
6. [Nvidia’s Jensen Huang Set for Congressional AI Testimony](#item-tech-news-6) ⭐️ 6.0/10
7. [Astrobase Raises $75M for Reusable Orbital Rockets](#item-tech-news-7) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Nearly 2B Credentials Exposed in Public Database](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 8.0/10

Cybersecurity researchers report that a publicly accessible database contains nearly two billion exposed credentials. Such a large collection could facilitate account compromise and credential-stuffing attacks wherever the same credentials are reused. However, the available material does not describe how the records were compiled, how many represent unique credentials, or whether they were verified against active accounts. The database&\#x27;s reach and current accessibility also remain unclear, preventing a precise assessment of the exposure&\#x27;s scope.

hackernews · basilgohar · Nov 29, 17:26 · [Discussion](https://news.ycombinator.com/item?id=50690043)

**「Background」** A credential typically consists of a username or email address paired with a password, and exposed credential collections can fuel credential-stuffing attacks, in which attackers test leaked username-password pairs against other online services. A count of nearly two billion credentials does not necessarily represent two billion unique users or a breach of a single organization; without details about the dataset’s composition and verification, the figure is best understood as the reported size of the exposed collection.

**「Practical impact」** Users whose records appear in the database face an elevated risk of account takeover and credential stuffing because the exposed data reportedly includes passwords, email addresses, cookies, session tokens, device details, and saved app credentials, although duplicates mean the nearly 2 billion records may represent far fewer than 2 billion people.

**「Community Discussion」** Commenters asked whether the dataset has been or could be indexed in Have I Been Pwned \(HIBP\), while another recommended using KeePass with Syncthing as a personal security measure. Participants also linked earlier Wired reporting and a separate UpGuard exposure, but supplied little evidence about this database&\#x27;s contents or validation.

<details><summary>References</summary>
<ul>
<li><a href="https://cybernews.com/security/supersized-dataset-2-billion-records-exposed/">2 Billion Records Exposed in Massive Credential Leak | Cybernews</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#credential exposure`, `#data breach`, `#password security`, `#infosec research`

---

<a id="item-tech-news-2"></a>
### [Cloudflare Measures Post-Quantum Encryption Adoption](https://radar.cloudflare.com/post-quantum) ⭐️ 7.0/10

Cloudflare’s post-quantum radar reports that 28.7% of the origins measured support post-quantum encryption, indicating that adoption across web infrastructure remains well short of universal deployment. The radar tracks geographic readiness and examines origin key exchange as a separate consideration for evaluating post-quantum protection. The available item does not specify the measurement date, methodology, cryptographic suite, or whether support is concentrated among large providers and long-tail sites. The figure is therefore best treated as an adoption snapshot rather than a complete deployment census or a new cryptographic breakthrough.

hackernews · mfiguiere · Nov 29, 23:31 · [Discussion](https://news.ycombinator.com/item?id=50693569)

**「Context」** Post-quantum cryptography is being added to TLS through hybrid key exchange so that encrypted traffic captured today is less vulnerable to future quantum attacks while conventional protections remain in use during the transition. Cloudflare measures adoption by the percentage of HTTPS requests negotiating a post-quantum key agreement, but browser and edge support does not necessarily mean the origin server supports the same cryptography. Separate origin-side support provides post-quantum authentication for customer origins through Authenticated Origin Pulls and Custom Origin Trust Store, making edge readiness distinct from end-to-end origin readiness.

**「Origin readiness remains the bottleneck」** Because only 28.7% of measured origins support post-quantum TLS, most still lack post-quantum protection on the Cloudflare-to-origin hop even when visitors establish a post-quantum connection to Cloudflare. Cloudflare’s Automatic Key Exchange can negotiate post-quantum protection when a TLS 1.3-capable origin supports it, but operators still need compatible key-agreement algorithms to secure that final leg.

**「Community Reactions」** Some commenters cautioned that quantum-resistant algorithms are not guaranteed to withstand future mathematical discoveries, including ones potentially aided by AI. Others found the 28.7% origin-support rate surprisingly low and requested more granular country- and domain-level testing; one New Zealand participant reported 81% readiness, while another wanted origin-KEX information exposed through Cloudflare’s trace endpoint.

<details><summary>References</summary>
<ul>
<li><a href="https://radar.cloudflare.com/post-quantum">Post - Quantum Encryption Worldwide | Cloudflare Radar</a></li>
<li><a href="https://radar.cloudflare.com/post-quantum/us">Post - Quantum Encryption in the United States | Cloudflare Radar</a></li>
<li><a href="https://radar.cloudflare.com/post-quantum/as212238">Post - Quantum Encryption from AS212238 | Cloudflare Radar</a></li>
<li><a href="https://blog.cloudflare.com/automatic-key-exchange-for-origins/">Automatic Key Exchange: faster, post-quantum secure origin ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#TLS`, `#web security`, `#encryption adoption`, `#Cloudflare`

---

<a id="item-tech-news-3"></a>
### [TrojanMaxxing Targets Vision-Language Model Weights](https://arxiv.org/abs/2611.27425) ⭐️ 7.0/10

According to the supplied item, the TrojanMaxxing preprint, arXiv:2611.27425, proposes implanting one-shot backdoors in vision-language models by directly programming their weights. The approach is relevant to model supply-chain security, but the excerpt provides no methodology, trigger design, evaluation setup, benchmark results, or evidence about stealth, robustness, or transferability. Its practical impact depends on attackers being able to modify or substitute released weights and downstream systems both accepting attacker-controlled inputs and trusting the model’s resulting output. The supplied material does not establish how materially the technique differs from ordinary adversarial model behavior.

hackernews · hvp1621 · Nov 29, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50689903)

**「Background」** Weight-space programming \(WSP\) is a recent technique in which a frontier LLM inspects and directly edits another neural network’s weights to achieve a high-level objective without gradient-based optimization. TrojanMaxxing applies WSP to vision-language models, reframing the implantation of a visually triggered backdoor as a training-free, gradient-free weight-editing task.

**「Impact」** If independently validated, TrojanMaxxing would give attackers a model-supply-chain route for embedding targeted trigger behavior directly in VLM weights, making weight screening and provenance controls necessary for providers and downstream deployers.

**「Community Discussion」** Participants questioned whether this constitutes a traditional backdoor or simply adversarial behavior on attacker-controlled input, noting that exploitation requires a downstream system to trust an attacker-manipulable response. Others compared model weights to executable binaries, speculated that intentionally weakened cyber-capable models could be released, and asked whether LLMs could eventually automate reverse engineering and backdoor insertion in serialized model files.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.27425">[2611.27425] TrojanMaxxing: One-shotting VLM Backdoors with ...</a></li>
<li><a href="https://arxiv.org/pdf/2611.27425v1">TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space ...</a></li>
<li><a href="https://www.researchgate.net/publication/356203501_Hidden_Backdoors_in_Human-Centric_Language_Models">Hidden Backdoors in Human-Centric Language Models | Request PDF</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#vision-language models`, `#model backdoors`, `#weight-space programming`, `#model supply chain`

---

<a id="item-tech-news-4"></a>
### [Coding Agents Reshape Engineering Priorities](https://simonwillison.net/2026/Nov/29/lennys-podcast/) ⭐️ 7.0/10

Simon Willison’s second appearance on Lenny Rachitsky’s podcast, recorded November 16 and published November 29, 2026, examines how widespread coding-agent adoption has changed software engineering over the previous 12 months. Willison argues that manually typing code is the principal engineering skill fading, while experienced engineers remain responsible for identifying what is feasible and worthwhile, evaluating trade-offs, and ensuring performance and security. He says his own engineering expertise enables him to operate these agents quickly and doubts that people detached from technical work will readily produce software suitable for broad use. The episode also revisits his claim that 50% of engineers write 95% of their code with AI, which he says now holds among the engineers he observes, while uncertainty remains over whether junior or mid-career engineers face the most disruption. Additional discussions address prompt injection, recursive self-improvement, agent agency, and whether software engineering is becoming primarily a management role.

rss · Simon Willison · Nov 29, 23:58

**「Background」** Coding agents are AI tools that generate and edit code from natural-language instructions, making implementation faster while leaving engineers responsible for selecting what to build, evaluating trade-offs, and ensuring performance and security. The episode is Simon Willison’s second appearance on Lenny Rachitsky’s podcast, following an April conversation after a year of widespread coding-agent adoption. Willison says software engineering changed more during that year than across the rest of his 27-year career, and that agents wrote 98% of the code he produced in the previous six months.

**「Impact」** For software teams adopting coding agents, experienced engineers increasingly need to supervise agents and retain responsibility for product scope, architecture, trade-offs, performance, and security, while routine code entry becomes less central. Anthropic’s 2026 Agentic Coding Trends Report says teams that master agent coordination across the software-development lifecycle can ship features in hours instead of days, although this vendor-published figure does not establish that every team will see the same gain.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/29/lennys-podcast/">Lenny’s Podcast: Coding is solved—now what do we do?—Simon ...</a></li>
<li><a href="https://www.lennysnewsletter.com/p/coding-is-solvednow-what-do-we-do">Coding is solved—now what do we do? | Simon Willison</a></li>
<li><a href="https://scripod.com/episode/2op8nm9w94yh5thafw42gk5a">Coding is solved—now what do we do? | Simon Willison - Scripod</a></li>
<li><a href="https://resources.anthropic.com/hubfs/2026+Agentic+Coding+Trends+Report.pdf">2026 Agentic Coding Trends Report - resources.anthropic.com</a></li>

</ul>
</details>

**Tags**: `#coding agents`, `#software engineering`, `#AI-assisted development`, `#developer skills`

---

<a id="item-tech-news-5"></a>
### [Jagex Restores RuneScape After Player Data Breach](https://www.theverge.com/tech/1045947/runescape-breach) ⭐️ 7.0/10

Jagex took RuneScape and Old School RuneScape offline Saturday after detecting unauthorized access to its systems. The company confirmed that the breach exposed millions of player email addresses and may also have exposed hashed passwords and authenticator information, though the extent of that exposure remains unclear. Services have since been restored, and Jagex is urging all players to change their passwords immediately.

rss · The Verge · Nov 29, 20:02

**「Background」** RuneScape and Old School RuneScape are Jagex-operated online games whose player accounts are associated with email addresses, passwords, and optional authenticator-based two-step verification. Exposure of email-and-password data can enable phishing or automated credential-stuffing attempts, while password reuse can extend the risk to other services; hashing passwords does not prevent weak credentials from being guessed or cracked. The precise exposure of authenticator data remained uncertain.

**「Players face account-compromise risk」** Millions of RuneScape and Old School RuneScape players may face account compromise because email addresses and potentially hashed passwords and authenticator data were exposed, making Jagex’s immediate password-change recommendation critical. The extent of password and authenticator exposure remains uncertain.

<details><summary>References</summary>
<ul>
<li><a href="https://www.polygon.com/runescape-hack-exposes/">RuneScape hack potentially exposes millions of player account ...</a></li>
<li><a href="https://www.destructoid.com/runescape-hacked-jagex-nov-2026/">RuneScape hack exposes player account emails and encrypted ...</a></li>
<li><a href="https://gameriv.com/runescape-data-breach-jagex-password-reset/">RuneScape Suffers Major Data Breach as Jagex Urges Players to ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data breach`, `#credential security`, `#RuneScape`, `#Jagex`

---

<a id="item-tech-news-6"></a>
### [Nvidia’s Jensen Huang Set for Congressional AI Testimony](https://www.theverge.com/ai-artificial-intelligence/1046023/jensen-huang-scheduled-to-testify-before-congress-this-week) ⭐️ 6.0/10

Nvidia CEO Jensen Huang is scheduled to appear before Congress this week, with members of three House committees—including the intelligence and foreign affairs committees—set to question him on Tuesday. Nvidia General Counsel Tim Teter is also slated to answer questions from select House committees during a closed-door session Wednesday, while Huang is expected to testify publicly before the Senate Banking Committee. A related update says Huang may skip the keynote at Nvidia’s first GTC conference in Washington, scheduled for Nov. 30 through Dec. 3, with four other executives, including Ian Buck, covering physical AI, agents and sovereign AI. The schedule signals that AI-chip export controls and national security may feature prominently, but no testimony, policy commitments or hearing outcomes have yet been reported.

rss · The Verge · Nov 29, 21:43

**「Background」** Nvidia’s AI chips have placed the company at the center of U.S. debates over semiconductor export controls, national security, and alleged Chinese corporate espionage, prompting congressional scrutiny of CEO Jensen Huang. His scheduled appearances include public hearings and closed-door briefings, with Nvidia General Counsel Tim Teter also expected to answer questions from House committees.

**「Policy pressure on AI-chip exports」** Nvidia and the wider AI-chip industry are set for direct congressional scrutiny of advanced-chip export controls and national-security risks, potentially affecting China-related chip sales and the policy environment for AI-hardware deployment.

<details><summary>References</summary>
<ul>
<li><a href="https://thehill.com/policy/technology/6243816-jensen-huang-congress-hearings-nvidia-conference/">Jensen Huang set to face Congress over national security ...</a></li>
<li><a href="https://thehill.com/homenews/house/6216614-jensen-huang-congress-testimony/">Jensen Huang to testify before Congress over alleged ...</a></li>
<li><a href="https://www.youtube.com/watch?v=_6H7bLBjOYg">Why Did Trump Push To Bring Nvidia &#x27;s CEO Back? - YouTube</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI chips`, `#U.S. Congress`, `#AI policy`

---

<a id="item-tech-news-7"></a>
### [Astrobase Raises $75M for Reusable Orbital Rockets](https://techcrunch.com/2026/11/29/indias-astrobase-raises-75m-to-build-spacex-style-reusable-rockets/) ⭐️ 6.0/10

Indian space startup Astrobase, based in Bengaluru, has raised $75 million to develop reusable orbital rockets. The company says its rocket will use an engine based on the same combustion cycle as SpaceX’s Raptor, with the first orbital launch targeted for 2029. The financing gives Astrobase significant capital to advance its launch vehicle and engine program, making the effort noteworthy for India’s commercial space sector. However, the launch remains a future target, and the brief report provides limited evidence of technical validation or commercial progress.

rss · TechCrunch · Nov 30, 00:00

**「Reusable Rocket Background」** Reusable launch vehicles are designed to recover and reuse rocket stages, reducing the need to manufacture an entire vehicle for every launch. Astrobase Space Technologies, a two-year-old Bangalore startup, is developing a full-flow staged-combustion liquid-rocket engine, a demanding propulsion architecture, and plans to cluster seven engines on a reusable medium-lift rocket. Its 800-kilonewton engine uses liquid oxygen and methane, is intended to be reusable and modular, and is tied to technical milestones for a maiden orbital launch targeted for 2029.

**「Impact」** With $75 million in Series A funding and a planned Bengaluru facility expansion targeting 40 rocket engines per year, Astrobase gains resources to advance reusable orbital launches and build domestic manufacturing capacity. The payoff remains prospective: the available reports cite an early-2029 launch target but provide no evidence of validated orbital performance, commercial customers, or achieved reusability.

<details><summary>References</summary>
<ul>
<li><a href="https://min.news/en/tech/86dfbf29b844ff56f2488068fd5b597a.html">India is developing a full-flow staged combustion cycle liquid...</a></li>
<li><a href="https://www.indiandefensenews.in/2026/07/can-astrobase-pull-off-indias-first.html">Can Astrobase Pull Off India &#x27;s First Full‑Flow Staged‑ Combustion ...</a></li>
<li><a href="https://yourstory.com/2026/07/astrobase-reusable-rocket-engine-launch-vehicle">Astrobase is building a reusable rocket engine and... | YourStory</a></li>
<li><a href="https://techcrunch.com/2026/11/29/indias-astrobase-raises-75m-to-build-spacex-style-reusable-rockets/">India’s Astrobase raises $75M to build SpaceX-style reusable ...</a></li>
<li><a href="https://www.business-standard.com/companies/start-ups/astrobase-space-technologies-raises-75-million-in-series-a-funding-126112900436_1.html">Astrobase Space Technologies raises $75 million in Series A ...</a></li>

</ul>
</details>

**Tags**: `#space technology`, `#reusable rockets`, `#startup funding`, `#India`

---