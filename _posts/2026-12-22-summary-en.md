---
layout: default
title: "Horizon Summary: 2026-12-22 (EN)"
date: 2026-12-22
lang: en
---

> From 118 items, 16 important content pieces were selected

---

**Technology News**
1. [Anthropic Releases Opus 5.6 and Sonnet 5.6](#item-tech-news-1) ⭐️ 8.0/10
2. [Malicious skills.sh Campaign Delivered Windows Infostealer](#item-tech-news-2) ⭐️ 8.0/10
3. [Git 2.98 boosts large pushes and previews Git 3.0](#item-tech-news-3) ⭐️ 8.0/10
4. [Congress Reauthorizes Warrantless Section 702 Surveillance](#item-tech-news-4) ⭐️ 8.0/10
5. [Reported Anthropic Safeguards Restrict Claude-Assisted LLM Development](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI launches Voyager for frontier AI partnerships](#item-tech-news-6) ⭐️ 7.0/10
7. [GPT-Ada Progress on M-Theory and Real-Time Particle Simulation](#item-tech-news-7) ⭐️ 7.0/10
8. [Opaque Trump administration technology equity deals draw scrutiny](#item-tech-news-8) ⭐️ 7.0/10
9. [Political Backlash Threatens US AI Data Center Expansion](#item-tech-news-9) ⭐️ 7.0/10
10. [Congress Advances Chip Export Bills After Nvidia Scandal](#item-tech-news-10) ⭐️ 7.0/10
11. [Coinbase Customers’ Identity Data Exposed in Third-Party Breach](#item-tech-news-11) ⭐️ 7.0/10
12. [43 state AGs secure $59M for AT&amp;T breach victims](#item-tech-news-12) ⭐️ 7.0/10
13. [Liquid AI Accelerates 4-Bit LFM3 with DFlash2 Drafters](#item-tech-news-13) ⭐️ 7.0/10
14. [Datasette Files Adds Configurable File Storage](#item-tech-news-14) ⭐️ 6.0/10
15. [Robots build solar farms as US solar power growth faces labor shortage](#item-tech-news-15) ⭐️ 6.0/10
16. [Agentic Microduck Control Across Isaac Sim and Jetson](#item-tech-news-16) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anthropic Releases Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 8.0/10

Anthropic released Claude Opus 5.6 and Sonnet 5.6 alongside a system card, but the captured source contains only a link to that document, leaving benchmark, pricing, and detailed capability results unverified. The Hacker News thread drew 1,082 points and 1,229 comments, with discussion dominated by reports of over-refusal rather than analysis of model quality. Anthropic’s stated approach is to begin with stricter safeguards and narrow false positives over time instead of accepting greater misuse risk. The available material does not establish how widespread the reported refusal or memorization concerns are across either model.

hackernews · \_hmj · Dec 21, 19:36 · [Discussion](https://news.ycombinator.com/item?id=50995718)

**「Model Release Context」** Anthropic’s Claude models use numbered release versions, with Opus and Sonnet forming two lines in the same 5.6 generation. The release is accompanied by a system card documenting prerelease safety and alignment tests; Anthropic says both models matched or improved on recent models across most automated measures of misaligned behavior. The release page also reports an evaluation score of 46 for Opus 5.6 at medium effort, up from 33 for Opus 5.5, at about two-thirds the cost per task, providing context for the developer discussion about capability, safeguards, and false-positive refusals.

**「Practical impact」** Developers using Claude Opus 5.6 or Sonnet 5.6 may encounter unnecessary refusals on legitimate technical work, with Sonnet 5.6 blocked requests automatically redirected to Sonnet 5.5 while no equivalent Opus fallback was stated. One community report of Opus 5.6 rejecting valid mathematics is anecdotal, so the frequency of these false positives remains uncertain.

**「Developer reaction」** Commenters were divided: one tester reported that Opus 5.6 immediately rejected two valid mathematics problems with a “\[cryptanalysis\]” refusal, while another said they switched to Astra 6. Some interpreted Anthropic’s conservative posture as an intentional false-positive tradeoff, others as commercial gatekeeping, and one protein-folding researcher worried that Claude-generated ideas might reflect memorization of prior literature rather than genuinely new work.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6">Introducing Claude Opus 5 . 6 and Claude Sonnet 5 . 6 \ Anthropic</a></li>
<li>Introducing Claude Opus 5.6 and Claude Sonnet 5.6 \ Anthropic</li>
<li><a href="https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6">Introducing Claude Opus 5 . 6 and Claude Sonnet 5 . 6 \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#anthropic`, `#model-release`, `#llm`, `#ai-safety`, `#claude`

---

<a id="item-tech-news-2"></a>
### [Malicious skills.sh Campaign Delivered Windows Infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog researchers reported that roughly 4,000 malicious AI-agent skills associated with skills.sh delivered a Windows information stealer. Following the disclosure, skills.sh removed surge.sh-hosted sources from leaderboard and search results, blocked reindexing, began warning when skill pages had not been scanned, and coordinated GitHub takedowns of malicious repositories. A skills.sh maintainer cautioned that a passing scan does not guarantee safety and said Vercel is working with security partners to improve scanning coverage.

hackernews · acossta · Dec 21, 15:50 · [Discussion](https://news.ycombinator.com/item?id=50992330)

**「Agent-skill supply chain」** skills.sh is a Vercel-associated directory for discovering and installing AI agent “skills,” reusable instructions and code that give coding agents additional capabilities. JFrog linked at least 4,980 fake skills to a Windows infostealer campaign and described the broader operation as involving more than 8,000 malicious, highly ranked listings, demonstrating how search rankings and leaderboards can turn an agent-skill directory into a software supply-chain distribution channel. No known victims had been identified in the early reporting.

**「Impact」** Windows users and developers who installed any of the roughly 4,000 malicious skills may have exposed local information to an infostealer, although JFrog reports no known victims so far.

**「Community Reaction」** Commenters emphasized that AI agents could autonomously install malicious skills when given broad installation requests, making this risk more dangerous than a conventional download; one suggested an always-ask rule for installing third-party skills or bundled scripts. Others were less concerned, arguing that capable models need fewer skills or may recognize obviously malicious instructions, while the skills.sh maintainer reiterated that even a successful scan cannot establish that a skill is safe.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5, 000 Fake AI Agent Skills Flood skills . sh Rankings to Spread...</a></li>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills . sh campaign uses 8, 000 +...</a></li>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5, 000 Fake AI Agent Skills Flood skills . sh Rankings to Spread...</a></li>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills . sh campaign uses 8, 000 +...</a></li>

</ul>
</details>

**Tags**: `#AI agent security`, `#software supply chain`, `#Windows malware`, `#agent skills`, `#infostealer`

---

<a id="item-tech-news-3"></a>
### [Git 2.98 boosts large pushes and previews Git 3.0](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 8.0/10

Git 2.98.0 is a regular feature release with 707 non-merge commits and 161 contributors; the jump from 2.56.1 is intended to signal the approaching Git 3.0 release. It introduces an opt-in incremental \`transfer.connectivityCheck\` mode for fetches and pushes, but that mode can be slower for large commit batches, so \`auto\` uses it for up to 1,000 incoming commits, or a configurable \`auto=&lt;n&gt;\` cutoff, and otherwise falls back to full validation, which remains the default and is always used for clones, empty-repository pushes, and fetches that set a new shallow boundary. In a three-run Git 2.98.0-rc1 synthetic test with 200,000 files across 200 directories, a one-file push took 19–20 ms with incremental validation versus 68–72 ms with full validation; on GitHub, where the patches ran in \`auto\` mode, connectivity-check CPU use across 11 large monorepos fell 68%–98%, median push-handling time for several dropped by 1.5–3.3 seconds, and the 95th-percentile check time across GitHub fell from 147 ms to 58 ms. Three alternate-object fixes improve reading, shallow fetching, and pushing: packs-first lookup made a benchmark that read every git.git commit through an alternate 1.89 times as fast, at 95 ms instead of 179 ms, while a depth-1 fetch against a 7-million-object alternate changed from 227 seconds of connectivity checking to immediate completion and refs from shallow or grafted alternates are now ignored. The planned sequence is one more regular feature release, v2.99.0, followed by v3.0.0 with the default changes and v2.99.1 with the same bug fixes but without them; Git 3.0 is intended to make SHA-256 and reftable the defaults for new repositories and require Rust for source builds, although its timing is not fixed.

rss · GitHub Blog · Dec 21, 17:30 · [Discussion](https://news.ycombinator.com/item?id=50994523)

**「Git 3.0 Compatibility Context」** Git’s object IDs are cryptographic hashes that identify commits, trees, and blobs; Git 3.0 is planned to make SHA-256 the default for new repositories instead of SHA-1, changing IDs from 40 to 64 hexadecimal characters and potentially affecting tools that assume fixed-length hashes. Git 3.0 is also expected to make reftable the default backend for branches, tags, and other references, requiring some migration work for software that reads reference files directly and for repositories converting from SHA-1, which can be replayed with \`git fast-export\` and \`git fast-import\`.

**「Impact」** Server operators can reduce large-repository push overhead with \`git config transfer.connectivityCheck auto\`, but should validate their commit-count and shallow-fetch patterns because incremental validation can be slower for large batches. Tool authors and source-build maintainers should test SHA-256 and reftable compatibility, avoid assumptions about SHA-1 or on-disk refs, and ensure Rust is available before Git 3.0; its SHA-256 and reftable defaults target newly created repositories rather than rewriting existing SHA-1 histories.

**「Community Discussion」** Commenters were chiefly concerned that moving to SHA-256 could require rewriting repository history with tools such as \`git fast-export\` and pose risks for commit messages or workflows that embed commit hashes, while some projects may remain on SHA-1. One reader demonstrated that \`git init --bare --object-format=sha256\` creates a SHA-256 repository and \`git ls-remote --show-object-format\` reports \`object-format: sha256\`; other commenters asked about the 2.98 version jump and praised the new Git tutorial.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sitepoint.com/migrate-to-git-3-0-sha-256-and-reftables/">Git 3 . 0 Migration Guide: Transitioning to SHA - 256 &amp; Reftables</a></li>
<li><a href="https://www.gitflow.dev/blog/git-3-0-what-is-changing">Git 3 . 0 : what is changing (main, SHA - 256 , reftable ) and what to do now</a></li>

</ul>
</details>

**Tags**: `#Git`, `#version control`, `#SHA-256`, `#reftable`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Congress Reauthorizes Warrantless Section 702 Surveillance](https://www.theverge.com/tech/1060653/fisa-section-702-extension-passed) ⭐️ 8.0/10

The Senate voted 73-25 early Sunday morning to reauthorize Section 702 of the Foreign Intelligence Surveillance Act, renewing authority that allows the federal government to intercept foreigners’ communications without a warrant. The vote ended a lengthy legislative battle over the controversial surveillance program and its implications for privacy and technology policy. Congress also pledged that changes to the authority are coming, though the supplied report does not specify their scope or timetable. The reauthorization preserves broad access to foreigners’ communications for federal intelligence purposes.

rss · The Verge · Dec 21, 22:37

**「Background」** The Foreign Intelligence Surveillance Act \(FISA\) of 1978 established the procedures under which the U.S. government conducts surveillance and collects foreign intelligence on domestic soil. Section 702 permits warrantless interception of foreigners’ communications and had been scheduled to expire on April 19, 2026, making congressional reauthorization necessary to preserve the authority.

**「Impact」** For U.S. communications and technology providers subject to FISA Section 702, the renewal preserves government access to foreigners’ communications without individualized warrants and prevents the authority from expiring on April 19, 2024, maintaining potential privacy and compliance burdens for companies handling relevant data.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Foreign_Intelligence_Surveillance_Act">Foreign Intelligence Surveillance Act - Wikipedia</a></li>
<li><a href="https://stateofsurveillance.org/news/fisa-702-reauthorization-domestic-surveillance-debate-2026/">FISA 702 Expires in 73 Days. ICE&#x27;s Surveillance Binge Makes the...</a></li>
<li><a href="https://www.justsecurity.org/94771/unpacking-the-fisa-section-702-reauthorization-bill/">Unpacking the FISA Section 702 Reauthorization Bill</a></li>

</ul>
</details>

**Tags**: `#government surveillance`, `#privacy`, `#FISA Section 702`, `#technology policy`

---

<a id="item-tech-news-5"></a>
### [Reported Anthropic Safeguards Restrict Claude-Assisted LLM Development](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

The item reports that Anthropic plans to block Claude-assisted work on pretraining data, tokenizers, model architectures, optimizers, and scaling; one commenter cites an Anthropic announcement dated December 18, 2026, saying the restriction will begin with the next Opus model, use a fallback block, and cover all model sizes. The policy targets assistance from Claude rather than prohibiting developers from working on these components themselves, but the shared transcript and partial source material leave its exact enforcement scope uncertain. Developers reacting to the report see the safeguard as a reliability and governance problem because a hosted AI provider could refuse requests within ordinary model-development workflows. A tokenization researcher countered the apparent concern by noting that most tokenizer research has advanced little beyond BPE, while Anthropic&\#x27;s Claude tokenizer remains proprietary and nonstandard.

hackernews · ubutler · Dec 21, 23:34 · [Discussion](https://news.ycombinator.com/item?id=50999227)

**「Background」** An LLM tokenizer converts text into the discrete token units used to represent training data and prompts. Tokenizers, pretraining data, model architectures, optimizers, and scaling are core components of developing large language models; Anthropic’s reported safeguard would block assistance involving these areas starting with its next Opus model and route blocked requests to an older Claude model.

**「Impact on LLM development」** Developers relying on Claude for core LLM research will need alternative tools or unassisted workflows for pretraining data, tokenizers, model architectures, optimizers, and scaling once the restrictions begin with the next Opus model.

**「Community Reaction」** The debate reflects a split between critics, who argue that Anthropic&\#x27;s refusals make an otherwise adaptable service unreliable and that a provider should not dictate what customers can build, and researchers who question the policy&\#x27;s technical premise. One developer also reported collateral refusals when a requirements system asked Claude for its own session transcript, suggesting effects beyond work explicitly related to model training.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.linkedin.com/news/story/anthropic-caps-claude-use-for-outside-llm-training-7909164/">Anthropic caps Claude use for outside LLM training | LinkedIn</a></li>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://qz.com/anthropic-block-claude-ai-pretraining-research-122126">Anthropic will block Claude from helping researchers train ...</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#LLM tokenization`, `#AI safety`, `#AI policy`, `#developer tools`

---

<a id="item-tech-news-6"></a>
### [OpenAI launches Voyager for frontier AI partnerships](https://openai.com/index/voyager) ⭐️ 7.0/10

OpenAI introduced Voyager, a partnership program giving companies and research organizations access to emerging AI capabilities, with the possibility of developing capabilities tailored to individual partnerships and using deployment lessons to improve models offered more broadly. The first model is GPT-Ada; OpenAI says its capabilities remain under exploration, but it has already improved heavily optimized software beyond what OpenAI expected from a new hardware generation and enabled one engineer to build in two days an internally used JavaScript engine that is being prepared for production. In OpenAI&\#x27;s chip-design evaluation, GPT-Ada wrote register-transfer-level code for a 64-bit out-of-order RISC-V CPU core; at maximum reasoning effort, 90% of designs met the reported functionality, area, and performance criteria, while passing designs averaged an estimated 5.0× the reference core&\#x27;s throughput, compared with 2.1× for GPT-6.3 Astra and 1.6× for GPT-6.2 Astra. GPT-Ada also scored 37.1 in persistent mode on the chip-design portion of SemiAnalysis&\#x27;s GDPx benchmark, versus 15.6 for Claude Fable 5.2. OpenAI further reports that GPT-Ada agents increased GPT-6.3 Astra throughput in Codex by more than 30% at comparable latency and that SemiAnalysis-validated AgentX 1.0 tests using Kimi K3.1-Pro workloads on NVIDIA GB300 NVL72 and AMD Instinct MI355X suggested a $100 million hardware bill could fall to as little as $28 million for the same traffic, depending on target generation speed; a Voyager candidate also produced an editable Blender rally scene with road physics checked 480 times per second and 12 code-generated audio tracks. These are early OpenAI-reported results, and the announcement does not specify when the capabilities will become generally available.

rss · OpenAI News · Dec 21, 14:00 · [Discussion](https://news.ycombinator.com/item?id=50990681)

**「Background」** Voyager formalizes OpenAI&\#x27;s iterative-deployment approach: deployments with outside organizations generate lessons that are folded back into models OpenAI makes more broadly available. The program extends earlier work such as model-assisted improvements to OpenAI&\#x27;s Jalapeño inference chip and AMD&\#x27;s flagship GPU and CPU designs into a broader partnership for companies and research organizations.

**「Impact」** Organizations participating in Voyager could gain early access to GPT-Ada and possible jointly developed capabilities for chip design, GPU optimization, and 3D production, giving them a head start on projects where OpenAI reports substantial gains. The application-based program and absence of stated pricing or release timing leave developers outside participating organizations without a defined path to these models.

**「Community discussion」** Comments are divided over preferential access: one commenter fears Voyager accelerates a two-tier AI market, while another argues that frontier research tools have always been limited to organizations able to demonstrate need and pay. A commenter who used EDA tooling in college emphasizes the field&\#x27;s secrecy, and another speculates that OpenAI may select projects for profit or take equity stakes.

**Tags**: `#OpenAI`, `#AI model access`, `#industry partnerships`, `#AI deployment`

---

<a id="item-tech-news-7"></a>
### [GPT-Ada Progress on M-Theory and Real-Time Particle Simulation](https://openai.com/index/gpt-ada-physics) ⭐️ 7.0/10

OpenAI reports that two preprints use GPT-Ada—the first model available through its Voyager program—to describe progress on long-standing physics problems. G. Bruno De Luca, Eva Silverstein, and Gonzalo Torroba used GPT-Ada to synthesize a model of stable, accelerating expansion in M-theory that they describe as simpler than previous models and gentle enough in curvature to permit relatively precise calculations, while the physicists performed stability checks and numerical work. Nathaniel Craig used GPT-Ada to produce an in-principle proof that a spatial lattice with continuous time can represent the Standard Model without unwanted opposite-handed particles at low energies, then worked with OpenAI models to implement the method in practice. However, the announcement provides limited methodological detail and no quantitative comparisons showing how much of either result came from GPT-Ada rather than the physicists’ direction and prior work.

rss · OpenAI News · Dec 21, 06:00 · [Discussion](https://news.ycombinator.com/item?id=50990663)

**「Background」** M-theory must explain cosmic acceleration while keeping its additional spatial dimensions compact, and the balance of forces includes a Casimir force arising from quantum fluctuations. Physicists have spent more than 50 years formulating the Standard Model on space-and-time lattices, where chirality creates unwanted opposite-handed partners unless suitable interactions are introduced. Earlier work with GPT-6 Astra addressed a fully discretized four-dimensional lattice; the new proposal instead uses a spatial lattice with continuous time.

**「Impact」** The concrete outcomes are a simpler candidate model for accelerated expansion in M-theory and a proof-of-principle continuum-time lattice formulation intended to preserve Standard Model force laws without unwanted chiral partners. Neither result yet demonstrates a complete real-time Standard Model simulation or independently establishes GPT-Ada’s scientific contribution.

**「Community Discussion」** Commenters were largely skeptical and requested assessment from physicists, particularly about the magnitude of the advances and whether GPT-Ada added much beyond earlier work with Astra given the extensive human involvement. Some criticized OpenAI’s restricted access to the models, while others dismissed the M-theory result as string theory rather than established physics.

**Tags**: `#AI for Science`, `#GPT-Ada`, `#M-theory`, `#Particle Simulation`, `#Scientific Machine Learning`

---

<a id="item-tech-news-8"></a>
### [Opaque Trump administration technology equity deals draw scrutiny](https://arstechnica.com/tech-policy/2026/12/insiders-say-trump-rushed-deals-taking-us-stakes-in-untested-tech-firms/) ⭐️ 7.0/10

A Washington Post investigation, relayed by Ars Technica, found that the Trump administration struck 49 deals involving 42 companies and four funds, committing more than $17 billion to proposed equity investments in sectors including mining, experimental technology, defense, and semiconductors. Most were quietly arranged during the second half of 2026 without public terms, and eight beneficiaries have had business ties to current or former administration officials, advisers, or their family members, including three backed by a fund in which Donald Trump Jr. is a partner. Five insiders said the administration skipped the competitive bidding normally associated with government procurement, while Public Citizen&\#x27;s Lois Parshley said some programs were repurposed despite never being intended to acquire company stakes. Council on Foreign Relations senior fellow Jonathan Hillman estimated the administration&\#x27;s total taxpayer commitment to the portfolio at nearly $31 billion, raising additional questions about oversight, conflicts of interest, and investments in inexperienced startups and mining projects that may not produce returns for years.

rss · Ars Technica · Dec 21, 19:08

**「Background」** Government equity purchases differ from ordinary procurement because the state becomes a shareholder, exposing public funds to a company’s financial gains or losses rather than simply buying its products or services. Such arrangements can raise conflict-of-interest concerns when beneficiaries have business or family ties to officials, making deal terms and public disclosure important. In this case, officials reportedly searched existing laws for a “Plan B” after Congress rejected the administration’s preferred executive-order approach, while using programs critics said were not intended to acquire corporate stakes and often bypassing competitive bidding.

**「Transparency and risk」** Taxpayers and firms connected to the portfolio face substantial uncertainty because nonpublic terms and a reported omission of competitive bidding obscure potential conflicts and selection fairness, with one expert estimating broader taxpayer commitments at nearly $31 billion.

<details><summary>References</summary>
<ul>
<li><a href="https://arstechnica.com/tech-policy/2026/12/insiders-say-trump-rushed-deals-taking-us-stakes-in-untested-tech-firms/">Democrats want to expose terms of shady Trump deals ... - Ars Technica</a></li>
<li>Democrats want to expose terms of shady Trump deals buying stakes in tech firms - Ars Technica</li>

</ul>
</details>

**Tags**: `#technology policy`, `#government investment`, `#semiconductors`, `#conflict of interest`, `#public disclosure`

---

<a id="item-tech-news-9"></a>
### [Political Backlash Threatens US AI Data Center Expansion](https://arstechnica.com/tech-policy/2026/12/the-answer-is-no-what-comes-next-after-americans-voted-against-data-centers/) ⭐️ 7.0/10

After the 2026 US midterm elections, Chamber of Progress CEO Adam Kovacevich said voter priorities did not amount to a mandate to restrict AI or data centers, arguing that cost-of-living pressures and opposition to Trump policies were driving sentiment. That interpretation conflicts with NBC News exit polling indicating that three in four voters opposed construction of data centers in their communities, while Heatmap Pro reported that backlash disrupted more than $260 billion in planned projects during 2026. Local objections centered on industrial-scale land use, tax breaks and non-disclosure agreements, inadequate environmental review, and pollution from power generation, including noisy, smog-emitting natural-gas generators. Although analysts see renewable energy as critical for long-term data-center growth, some operators are emphasizing near-term natural-gas power; Amazon, for example, invested in a plant that could become a leading source of US climate pollution.

rss · Ars Technica · Dec 21, 12:00

**「Why local politics shapes data centers」** Data centers are developed through state and local permitting and utility decisions, making community opposition to specific facilities politically effective even without a broad federal rejection of AI. The 2026 midterms turned those local concerns into policy: a post-election compilation reported that 38 of 44 data-center restriction measures across 10 states passed, amid disputes over land use, tax breaks, secrecy agreements, environmental review, and pollution from natural-gas generators.

**「Infrastructure investment impact」** For data-center developers, sustained local opposition is translating directly into project cancellations: at least $260 billion in planned U.S. investment was called off in 2026, while roughly $1 trillion in investment faced meaningful local opposition and about half of opposed projects were canceled.

<details><summary>References</summary>
<ul>
<li><a href="https://www.globai.org/blog/us-voters-back-ai-restrictions-in-2026-midterms">US Voters Back AI Restrictions in 2026 Midterms | AI News GlobAI</a></li>
<li><a href="https://heatmap.news/daily/260-billion-data-center-opposition">Exclusive: Data Center Cancellations Top $260 Billion in 2026</a></li>
<li><a href="https://magica.com/news/heatmap-data-center-cancellations-local-opposition-2026">Local opposition and $260 billion in data-center ...</a></li>
<li><a href="https://qz.com/data-center-projects-canceled-local-opposition-260-billion-101526">Local fights help cancel $260 billion in U.S. data center ...</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#tech policy`, `#data centers`, `#US elections`, `#AI investment`

---

<a id="item-tech-news-10"></a>
### [Congress Advances Chip Export Bills After Nvidia Scandal](https://www.theverge.com/policy/1060680/congress-chip-export-controls-nvidia) ⭐️ 7.0/10

The House voted 331-0 on Monday to send President Donald Trump a package of three chip-export-control bills, including the AI OVERWATCH Act and the MATCH Act. The action followed a reported security scandal at Nvidia that united lawmakers in the final weeks of the year. The package could reshape exports of AI chips and semiconductor supply chains, although the supplied excerpt does not explain the scandal or the bills’ specific provisions.

rss · The Verge · Dec 21, 23:05

**「AI chip export controls」** U.S. export controls have increasingly targeted China’s access to advanced American AI chips, with the reported Nvidia security scandal prompting congressional action on the AI OVERWATCH Act, the Chip Security Act, and the MATCH Act. The package would give Congress greater oversight of chip sales to China, require safeguards to detect the illegal diversion of advanced chips sold abroad, and tighten restrictions on advanced chipmaking equipment.

**「Potential industry impact」** If enacted, the package would tighten U.S. controls on AI-chip exports, semiconductor manufacturing equipment, and access to sensitive technologies, forcing affected vendors and their China-facing customers to adjust supply chains and compliance practices. The precise burden would depend on the final provisions and implementation rules.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/20/senate-passed-chip-export-control-bills-nvidia-scandal-china.html">Senate approves AI chip export control bills amid Nvidia scandal</a></li>
<li><a href="https://finance.yahoo.com/markets/article/senate-passes-chip-export-control-legislation-sends-package-to-house-162220496.html">Senate passes chip export control legislation, sends package to House</a></li>
<li><a href="https://www.japantimes.co.jp/business/2026/12/22/tech/ai-chip-curbs-congress-nvidia/">AI chip curbs passed by U.S. Congress in wake of Nvidia scandal</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-21/ai-chip-curbs-passed-by-congress-in-backlash-to-nvidia-scandal">AI Chip Export Controls Target China as Congress Responds to ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/10/congress-tries-to-squeeze-chip-export-controls-through-year-end-logjam.html">Chip export control bills in peril after House vote on NDAA</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#semiconductor export controls`, `#Nvidia`, `#US technology policy`

---

<a id="item-tech-news-11"></a>
### [Coinbase Customers’ Identity Data Exposed in Third-Party Breach](https://www.theverge.com/tech/1060239/coinbase-data-breach-au10tix) ⭐️ 7.0/10

Hackers accessed personal information held by a third-party identity verification provider used by Coinbase. The exposed data included customers’ names, birth dates, and government ID numbers. Coinbase warned that the information could be used to impersonate customers or create more convincing phishing messages. The incident highlights the security and impersonation risks created by sensitive identity data being stored outside a company’s direct control.

rss · The Verge · Dec 21, 17:22

**「Background」** Identity-verification vendors support know-your-customer \(KYC\) checks by collecting documents and extracting details such as names, birth dates, and government ID numbers. The breach occurred at Au10tix, Coinbase’s third-party identity-verification provider, and reportedly exposed KYC records including links to images of customers’ IDs and verification documents.

**「Customer Risk」** Affected Coinbase customers face an elevated risk of impersonation and targeted phishing because their names, birth dates, and government ID numbers were exposed through AU 10 TIX. Coinbase says the incident remained within the provider’s systems and that customer funds, login credentials, Social Security numbers, and banking information were not compromised.

<details><summary>References</summary>
<ul>
<li>Coinbase customers’ identity verification data was exposed in a data breach | The Verge</li>
<li>Coinbase discloses vendor data breach exposing KYC verification info</li>
<li>Coinbase customers&#x27; ID details and photo links exposed in Au10tix breach | MLQ.ai</li>
<li><a href="https://beincrypto.com/coinbase-data-breach-customer-id-records/">Coinbase Hit By Another Data Breach</a></li>
<li><a href="https://decrypt.co/385389/coinbase-drops-identity-verification-provider-customer-data-breach">Coinbase Drops Identity Verification Provider After Customer Data...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data breach`, `#digital identity`, `#third-party risk`, `#Coinbase`

---

<a id="item-tech-news-12"></a>
### [43 state AGs secure $59M for AT&amp;T breach victims](https://techcrunch.com/2026/12/21/us-states-secure-59m-from-att-after-dual-breaches-exposed-millions-of-customers-data/) ⭐️ 7.0/10

Forty-three U.S. attorneys general secured $59 million from AT&amp;T for consumers affected by one of the company&\#x27;s two 2024 data breaches, following TechCrunch&\#x27;s reporting on that incident. The recovery represents a notable regulatory and financial consequence for the carrier, whose two 2024 breaches exposed data on millions of customers, extending well beyond the initial breach disclosures. Because the state action stems from the breach TechCrunch reported on, the $59M applies to victims of that incident rather than necessarily covering both 2024 breaches. The available account provides little technical detail, so the specific data exposed, the attack vectors involved, and the per-consumer terms of the recovery are not described.

rss · TechCrunch · Dec 21, 14:56

**「Breach and Settlement Context」** The incidents involved two separate AT&amp;T data breaches in 2024; during the April 2024 breach, attackers used stolen credentials to access an AT&amp;T workspace on a third-party cloud platform. The $59 million agreement with 43 state attorneys general resolved allegations that AT&amp;T failed to protect customer information, but the funds were not distributed directly to affected customers; a separate consumer class-action settlement addressed the same breaches.

**「Impact on Consumers and AT&amp;T」** The $59 million settlement involving 43 state attorneys general provides financial recovery for affected consumers and requires AT&amp;T to change its data-security practices; the announcement does not involve a newly discovered breach.

<details><summary>References</summary>
<ul>
<li><a href="https://theiowagazette.com/article/963260737-attorney-general-james-secures-59-million-from-at-t-for-failing-to-protect-customers-from-two-major-data-breaches">Attorney General James Secures $ 59 Million from... | The Iowa Gazette</a></li>
<li><a href="https://bestmvno.com/att/att-agrees-to-59-million-data-breach-settlement-mvno-customers-among-those-impacted/">AT &amp; T Agrees To $ 59 Million Data Breach Settlement, MVNO...</a></li>
<li><a href="https://thedailyguardian.com/business/att-pays-59-million-to-settle-state-lawsuits-over-data-breaches-784550/">AT &amp; T pays $ 59 million to settle state lawsuits over data breaches</a></li>
<li><a href="https://theiowagazette.com/article/963260737-attorney-general-james-secures-59-million-from-at-t-for-failing-to-protect-customers-from-two-major-data-breaches">Attorney General James Secures $ 59 Million from... | The Iowa Gazette</a></li>
<li><a href="https://bestmvno.com/att/att-agrees-to-59-million-data-breach-settlement-mvno-customers-among-those-impacted/">AT &amp; T Agrees To $ 59 Million Data Breach Settlement , MVNO...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data breach`, `#privacy regulation`, `#AT&amp;T`

---

<a id="item-tech-news-13"></a>
### [Liquid AI Accelerates 4-Bit LFM3 with DFlash2 Drafters](https://huggingface.co/blog/LiquidAI/lfm3-dflash2) ⭐️ 7.0/10

Liquid AI released LFM3-1.7B-DFlash2 and LFM3-VL-2B-DFlash2 speculative-decoding draft models for the corresponding 4-bit LFM3 targets used on edge devices. Each 338.8M-parameter drafter proposes a block of 15 future tokens, while DFlash2 builds an adaptive tree of candidate paths that the target model verifies in one forward pass; greedy decoding preserves the target&\#x27;s choices, and modified rejection sampling preserves its output distribution. The drafters were trained on BF16-target rollouts, but checkpoints were selected using acceptance rates measured with 4-bit targets, allowing one drafter to serve the tested Q4\_0 and Snapdragon NPU formats. In first-party lfm3-metal tests at batch size 1, LFM3-1.7B reached 1,353 tokens per second on an Apple M5 Max, 3.4 times its 400-token baseline, and 178 tokens per second on a Samsung Galaxy S26 Ultra, 4.5 times its 40-token baseline; the vision model reached 1,283 and 195 tokens per second, respectively. These results depend on Liquid AI&\#x27;s engine, recommended sampling settings, and hardware-specific tree sizes of 15 on the M5 Max and 34 on the Galaxy, while the Apple reference build requires Metal 4 Neural Accelerators on M5 or A19 chips and newer, with DSpark drafters offered as an alternative for lower-compute M4 devices.

rss · Hugging Face Blog · Dec 21, 18:12

**「How Speculative Decoding Helps」** Speculative decoding uses a small model to propose upcoming tokens so a larger target model can verify several candidates in one pass rather than generating them sequentially. DFlash2 advances this approach by retaining several candidate tokens at each position, using a selector to rank complete paths and creating a narrow path when the drafter is confident or a branching tree when it is uncertain.

**「Practical Deployment Effect」** Developers running quantized LFM3 on recent high-compute edge hardware can substantially increase generation throughput without changing the target model&\#x27;s intended greedy result or sampling distribution. The measured gains may not transfer to other inference runtimes, chip configurations, or lower-compute devices such as M4-based systems.

**Tags**: `#speculative-decoding`, `#edge-inference`, `#LiquidAI LFM3`, `#quantization`

---

<a id="item-tech-news-14"></a>
### [Datasette Files Adds Configurable File Storage](https://simonwillison.net/2026/Dec/21/datasette-files/) ⭐️ 6.0/10

The Datasette Files plugin extends Datasette with configurable file uploads, storage, and management. File content can be stored in a database BLOB table, on the filesystem, or in object storage through plugins such as datasette-files-s3. Files can be attached to existing database rows, or Datasette can automatically create one table row for every file in an uploaded batch. A browser-accessible preview is available through Datasette Lite, making it possible to try the plugin without first configuring a local Datasette installation.

rss · Simon Willison · Dec 21, 20:27

**「How Datasette Files Fits into Datasette」** Datasette’s plugin architecture lets deployments add capabilities without modifying the core application. Datasette Files uses configurable sources for uploaded files: its built-in SQLite BLOB storage can work without separate storage setup, while other implementations can use a local filesystem or companion object-storage plugins.

**「Impact」** Datasette operators can add row-linked file uploads and management across database BLOBs, filesystems, or object storage without building a custom system, while the plugin hook supports specialized backends such as S3 or GCS.

<details><summary>References</summary>
<ul>
<li>GitHub - datasette/datasette-files: Upload files to Datasette · GitHub</li>
<li>Add folders, default SQLite BLOB storage and bulk row creation from files by simonw · Pull Request #24 · datasette/datasette-files · GitHub</li>
<li><a href="https://github.com/datasette/datasette-files">GitHub - datasette / datasette - files : Upload files to Datasette · GitHub</a></li>

</ul>
</details>

**Tags**: `#Datasette`, `#file storage`, `#object storage`, `#open-source plugins`

---

<a id="item-tech-news-15"></a>
### [Robots build solar farms as US solar power growth faces labor shortage](https://arstechnica.com/ai/2026/12/robots-build-solar-farms-as-us-solar-power-growth-faces-labor-shortage/) ⭐️ 6.0/10

Maximo Robotics is using tracked construction robots with robotic arms to place solar panels, claiming substantially higher installation rates while reducing crew requirements.

rss · Ars Technica · Dec 21, 20:29

**Tags**: `#physical AI`, `#construction robotics`, `#solar energy`, `#automation`, `#labor shortage`

---

<a id="item-tech-news-16"></a>
### [Agentic Microduck Control Across Isaac Sim and Jetson](https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck) ⭐️ 6.0/10

NVIDIA’s tutorial demonstrates Microduck’s native APIs in Isaac Sim 6.2, allowing developers to send motion commands and receive camera images, sensor readings, and robot state through the same interface used with the physical robot. Its hardware-in-the-loop setup runs Pollen’s robot controller and a Hermes agent on Jetson Orin Nano Super while an RTX workstation runs Isaac Sim with the Newton Physics Engine; Nemotron 3.5 Bolt E2B 2GB handles language understanding and tool selection, while Cosmos 3 Edge analyzes camera video locally on Jetson. The simulated duck uses a head-mounted camera and an 8×8 time-of-flight grid, with the controller exchanging joint targets, joint-position data, and IMU readings to find a blue ball and determine when to stop. This setup enables repeatable testing of text- and vision-driven behaviors before physical deployment, although the workflow is tailored to Microduck and NVIDIA’s Isaac, Cosmos, Nemotron, and Jetson ecosystem.

rss · Hugging Face Blog · Dec 21, 17:08

**「Background」** Microduck is Pollen Robotics’ tiny biped duck robot, whose locomotion policies are trained with PPO in MuJoCo and exported to ONNX for runtime use. The tutorial’s hardware-in-the-loop setup separates simulation from inference: Isaac Sim 6.2 with the Newton Physics Engine runs on a Linux GPU workstation, while Jetson Orin Nano Super executes the Hermes agent, Pollen’s robot controller, and local NVIDIA models. A shared application interface sends motion commands and returns camera, sensor, and robot-state data, allowing the same agent workflow to target either Isaac Sim or a physical Microduck.

**「Practical impact」** Microduck developers can now use the same native application interface in Isaac Sim 6.2 and on physical hardware, enabling repeatable hardware-in-the-loop testing on Jetson Orin Nano before deployment.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/pollen-robotics/microduck">GitHub - pollen -robotics/ microduck : A Tiny biped duck robot</a></li>

</ul>
</details>

**Tags**: `#embodied AI`, `#robotics`, `#NVIDIA Isaac Sim`, `#Jetson Orin Nano`, `#sim-to-real`

---