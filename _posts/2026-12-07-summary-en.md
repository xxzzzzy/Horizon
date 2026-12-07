---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 65 items, 9 important content pieces were selected

---

**Technology News**
1. [Anonymous Lean Claim to Resolve Singularities](#item-tech-news-1) ⭐️ 9.0/10
2. [Tencent HyMath reports 65 benchmark math solutions](#item-tech-news-2) ⭐️ 8.0/10
3. [Google DeepMind Opens Formal Papers Repository](#item-tech-news-3) ⭐️ 8.0/10
4. [LLM UI Smells &amp; How to Avoid Them](#item-tech-news-4) ⭐️ 6.0/10
5. [Datasette Apps brings sandboxed database dashboards to Datasette](#item-tech-news-5) ⭐️ 6.0/10
6. [Steam&\#x27;s canceled Next Fest leaves indie developers scrambling to survive](#item-tech-news-6) ⭐️ 6.0/10
7. [YouTube Restricts Monetization of AI-Generated Music](#item-tech-news-7) ⭐️ 6.0/10
8. [Anything shuts AI app builder and directs users to Replit](#item-tech-news-8) ⭐️ 6.0/10
9. [RBI Model-Risk Framework for AI Banking](#item-tech-news-9) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anonymous Lean Claim to Resolve Singularities](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 9.0/10

The IAS-hosted project claims to provide an anonymous, apparently Lean-formalized proof of resolution of singularities, a major problem in algebraic geometry. If the formalization is complete and correct, it would both settle a longstanding mathematical problem and demonstrate that Lean can support an unusually ambitious theorem-proving effort. The supplied material does not include the proof or an independent technical verification, however, so the claim&\#x27;s correctness and exact scope remain uncertain. Community discussion highlighted the result&\#x27;s historical importance while questioning the anonymous submitter&\#x27;s identity, resources, and motivations.

hackernews · fireflysentinel · Dec 7, 01:58 · [Discussion](https://news.ycombinator.com/item?id=50790089)

**「Resolution of Singularities」** Resolution of singularities seeks to replace a singular algebraic variety with a smooth one, together with a birational map, while preserving the original variety’s essential geometric information. Hironaka proved the characteristic-zero case over fields in 1964, while related cases in characteristic p remain open, particularly for varieties of dimension four and above. The associated development uses Lean 4 and Mathlib, allowing the theorem statements and proofs to be checked mechanically by the Lean compiler rather than accepted solely as an informal argument.

**「Potential impact」** If the anonymous Lean development compiles and its formal statement accurately captures the intended theorem, it would provide a kernel-checked proof of resolution of singularities with every step verified against the declared axioms. Acceptance of the code alone would not establish that the statement covers the full classical problem or that no additional assumptions undermine the claimed result.

**「Community Reactions」** Commenters treated the project as potentially groundbreaking, with one noting that Hironaka&\#x27;s Fields Medal-winning proof addressed a restricted version and that the broader problem had remained open for about 60 years. They also raised unresolved questions about who produced the work and at what cost, shared Lean Zulip and resolution.org discussions, and posted a live Azure Lean compilation, but the comments do not independently verify the claimed proof.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Resolution_of_singularities">Resolution of singularities - Wikipedia</a></li>
<li><a href="https://reservoir.lean-lang.org/@resolutionorg/hironaka">hironaka | Reservoir</a></li>
<li><a href="https://lefttosolve.com/p/AlgebraicGeometry.resolution_of_singularities">Resolution of singularities in positive characteristic. · Left to Solve</a></li>
<li><a href="https://aifrontierpost.com/articles/axiom-math-stacks-project-lean-formalization/">Axiom Math formally verifies the Stacks Project... — AI Frontier Post</a></li>

</ul>
</details>

**Tags**: `#Lean`, `#formal verification`, `#theorem proving`, `#algebraic geometry`, `#resolution of singularities`

---

<a id="item-tech-news-2"></a>
### [Tencent HyMath reports 65 benchmark math solutions](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent&\#x27;s HyMath research presents the open-source Hy4 model and the multi-agent HyProver theorem-proving system as assistants for mathematical research. Tencent reports that Hy4 solved 52 of 140 benchmark problems independently and that pairing it with HyProver raised the total to 65, alongside benchmarking performance on Lean. The result suggests progress in automated theorem proving and open-source reasoning models, but it does not mean Tencent newly resolved 65 previously open problems: the figure counts benchmark items, and independent validation is not supplied. The available material also lacks the full benchmark protocol, verification details, compute budget, and comparison conditions, leaving reproducibility and generality uncertain.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**「Background」** HYM140 is a benchmark of 140 previously unsolved mathematical problems used to assess whether AI systems can generate new proofs. The evaluation distinguishes the standalone open-weight Hy4 model from HyProver, Tencent’s multi-agent theorem-proving workflow, making the combined result a measure of a broader model-and-tool pipeline rather than a single model alone.

**「Practical implications」** For math researchers and AI developers, the reported Hy4 and HyProver results—65 of 140 benchmark problems solved, including 52 by Hy4 alone and 13 with HyProver—suggest that open-source models can be useful for Lean-assisted theorem proving. However, the result is vendor-reported, and commenters caution that Lean’s iterative verification loop and substantial compute—not model intelligence alone—may drive the gains, so independent benchmarking is needed before treating the systems as reliable assistants.

**「Community reaction」** Commenters were impressed by the reported performance relative to model size and general intelligence benchmarks; one tester said Hy4-Flash scored 32% on a 74-question AutoFormBench subset, behind Astra 6.2 at 74% and 6.0 at 63% but ahead of several other models. Others argued that Lean&\#x27;s trial-and-error feedback loop and access to substantial token and compute budgets may be more decisive than raw model intelligence, while the meaning of the 65-problem figure was initially confused before being clarified.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gate.com/news/detail/tencent-hy4-solves-52-open-math-problems-hyprover-adds-13-for-65-total-26115834">Tencent Hy4 Solves 52 Open Math Problems, HyProver Adds 13 ...</a></li>
<li><a href="https://aibacon.net/posts/tencent-hy4-solves-65-open-math-problems-hyprover-traces-dec-6.html">Tencent&#x27;s Open-Weight Hy4 Solves 65 Open Math Problems and ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://leandojo.org/">AI-Driven Formal Theorem Proving in the Lean Ecosystem</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#open-source language models`, `#automated theorem proving`, `#Lean`, `#AI benchmarking`

---

<a id="item-tech-news-3"></a>
### [Google DeepMind Opens Formal Papers Repository](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

Google DeepMind has open-sourced Formal Papers on GitHub, a collection of AI-generated mathematical and computer science paper formalizations checked by the Lean 4 kernel. The initial release spans 43 repositories and nearly 28,000 papers, offering researchers and tool developers a large corpus for automated formal verification. It flags 1,109 papers as having key conclusions disproved; DeepMind expects errors in those results and notes that the formalized theorem statements may differ from the originals. The project could advance AI-assisted mathematics and identify questionable claims, but the Telegram summary provides no methodology details, validation results, license terms, or specific case studies, leaving the annotations’ precise reliability and scope unclear.

telegram · zaihuapd · Dec 7, 00:19

**「Background」** Formalization converts a paper’s definitions, assumptions, and results into machine-readable statements in a proof assistant. Lean 4’s kernel checks whether each encoded proof establishes its formal theorem, but that verification does not by itself prove that the translation faithfully represents the original paper or that a flagged theorem was actually false. AI-assisted theorem proving automates much of this translation, a capability central to the Formal Papers corpus.

**「Impact」** Researchers, theorem-proving developers, and publishers gain a public corpus of reusable Lean 4-checked formalizations built on PaperLib, enabling proof reuse and providing an actionable queue for rechecking potentially incorrect claims. The 1,109 flagged papers should be treated as review leads rather than conclusive refutations until the discrepancies are independently confirmed.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gate.com/news/detail/google-deepmind-releases-formal-papers-9190-gemini-4-lean-formalizations-26109510">Google DeepMind Releases Formal Papers: 9,190+ Gemini 4 Lean ...</a></li>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google - deepmind / formal - papers : Open collection of...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#形式化验证`, `#Lean 4`, `#科研工具`, `#开源`

---

<a id="item-tech-news-4"></a>
### [LLM UI Smells &amp; How to Avoid Them](https://simonwillison.net/2026/Dec/7/llm-ui-smells/) ⭐️ 6.0/10

The article highlights recurring UI smells in LLM-generated interfaces and advises developers on avoiding them.

rss · Simon Willison · Dec 7, 05:33

**Tags**: `#LLM`, `#UI design`, `#AI-generated content`, `#software quality`

---

<a id="item-tech-news-5"></a>
### [Datasette Apps brings sandboxed database dashboards to Datasette](https://simonwillison.net/2026/Dec/6/datasette-apps/) ⭐️ 6.0/10

Datasette Apps is a plugin for building custom HTML and JavaScript applications that run inside Datasette. Its sandbox gives apps controlled access to execute queries against databases attached to the Datasette instance. In Simon Willison&\#x27;s Advent Day 6 video demo, he uses the plugin to build a dashboard over iNaturalist pelican-sighting data. The project&\#x27;s GitHub README provides additional documentation, but the supplied coverage remains limited to a feature overview and demo rather than a detailed performance or security evaluation.

rss · Simon Willison · Dec 6, 21:40

**「Background」** Datasette is an open-source Python tool for publishing and exploring SQLite data through a web interface and JSON API. Datasette Apps is a plugin that adds embedded HTML and JavaScript applications to Datasette, with each app running in a sandbox that provides controlled access to queries against attached databases. It also defines granular capabilities for managing apps, including \`create-app\`, \`view-app\`, \`edit-app\`, \`delete-app\`, \`manage-app-access\`, and \`apps-set-csp\`.

**「Impact」** Datasette users can now build task-specific HTML and JavaScript dashboards that run inside Datasette and query attached databases through a controlled sandbox, as illustrated by the iNaturalist pelican-sightings demo.

<details><summary>References</summary>
<ul>
<li><a href="https://tproger.ru/news/sajmon-uillison-pokazal-datasette-apps-dlya-dawbordov-na-html-i-j">Datasette Apps : HTML и JS-приложения внутри Datasette</a></li>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi-tool for exploring and...</a></li>
<li><a href="https://proglib.io/p/datasette-1-0a46-nauchilsya-zagruzhat-csv-lyubogo-razmera-iz-brauzera-2026-12-02">Datasette 1.0a46: импорт CSV любого размера через браузер</a></li>
<li><a href="https://tproger.ru/news/sajmon-uillison-pokazal-datasette-apps-dlya-dawbordov-na-html-i-j">Datasette Apps : HTML и JS-приложения внутри Datasette</a></li>

</ul>
</details>

**Tags**: `#Datasette`, `#Datasette Apps`, `#database querying`, `#HTML/JavaScript`, `#open-source tools`

---

<a id="item-tech-news-6"></a>
### [Steam&\#x27;s canceled Next Fest leaves indie developers scrambling to survive](https://arstechnica.com/gaming/2026/12/steams-canceled-next-fest-leaves-indie-developers-scrambling-to-survive/) ⭐️ 6.0/10

Steam&\#x27;s cancellation of its February Next Fest has left indie developers scrambling to replace lost visibility and disrupt already committed development and marketing plans.

rss · Ars Technica · Dec 6, 12:15

**Tags**: `#Steam`, `#Next Fest`, `#indie games`, `#game development`, `#Valve`

---

<a id="item-tech-news-7"></a>
### [YouTube Restricts Monetization of AI-Generated Music](https://www.theverge.com/ai-artificial-intelligence/1051064/youtube-demonetizing-ai-music) ⭐️ 6.0/10

YouTube is restricting monetization of AI-generated music across its platforms, limiting how creators and rights holders can earn revenue from such content. The policy follows moves by streaming services including Tidal and Deezer to remove most fully AI-generated tracks from their royalty pools. YouTube is also introducing likeness detection to flag AI-generated imitations of artists’ voices, expanding a detection capability it already offers for videos. The source does not specify the policy’s effective date, eligibility criteria, or implementation details.

rss · The Verge · Dec 6, 16:21

**「Policy context」** Streaming platforms have begun limiting the economic benefits of fully AI-generated music: Tidal and Deezer have removed such tracks from royalty pools, while Spotify, Deezer, and Apple Music have taken related steps this year. YouTube already used likeness detection for videos, providing precedent for extending similar protections against synthetic voice imitations to music.

**「Impact」** Fully AI-generated songs will no longer qualify for YouTube subscription royalties, leaving affected creators without that revenue stream; artists can also use the new detector to request removal of AI imitations of their singing voices.

<details><summary>References</summary>
<ul>
<li><a href="https://www.pcmag.com/news/youtube-cuts-subscription-royalties-for-ai-music-rolls-out-detector-for">YouTube Cuts Subscription Royalties for AI Music, Rolls Out ...</a></li>
<li><a href="https://variety.com/2026/music/news/youtube-demonetize-ai-music-1236966009/">YouTube to Demonetize AI-Generated Music Across Platform ...</a></li>
<li><a href="https://www.billboard.com/pro/youtube-demonetizes-ai-music-track-ai-deepfakes/">YouTube Demonetizes AI Music, Launches System to Track AI ...</a></li>
<li><a href="https://www.dexerto.com/youtube/youtube-blocks-ai-generated-songs-from-earning-subscription-revenue-3434102/">YouTube blocks AI - generated songs from earning... - Dexerto</a></li>
<li><a href="https://www.ft.com/content/b28b124c-f509-4c3e-80cf-2ae3af68b0f2?syn-25a6b1a6=1">YouTube to stop paying subscription royalties for AI -made music</a></li>

</ul>
</details>

**Tags**: `#AI-generated music`, `#YouTube`, `#AI monetization policy`, `#likeness detection`, `#artist royalties`

---

<a id="item-tech-news-8"></a>
### [Anything shuts AI app builder and directs users to Replit](https://techcrunch.com/2026/12/06/vibe-coding-startup-anything-shuts-down-its-ai-app-builder-a-year-after-reaching-100m-valuation/) ⭐️ 6.0/10

Anything, a vibe-coding startup, has shut down its AI app builder and is recommending that customers migrate to rival Replit. The closure comes about a year after the company reached a reported $100 million valuation. The supplied report does not explain the reason for the shutdown, migration timeline, affected features, or whether customers can transfer their apps and data.

rss · TechCrunch · Dec 6, 21:42

**「Background」** Vibe coding is an approach in which users describe applications in natural language and AI generates or modifies the code. Anything, a San Francisco startup, reached a $100 million valuation before shutting down its AI app builder and directing customers to migrate to Replit, an AI development platform that also supports agents carrying out work under users’ direction.

**「Impact」** Anything&\#x27;s app-builder customers must migrate their projects and workflows to Replit or select another platform, with Replit serving as the recommended destination. The supplied report gives no migration deadline or compatibility details, so customers may need to plan for manual project and integration changes.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/06/vibe-coding-startup-anything-shuts-down-its-ai-app-builder-a-year-after-reaching-100m-valuation/">Vibe-coding startup Anything shuts down its AI app builder a year...</a></li>
<li><a href="https://replit.com/">Transform your business and become a Self-Driving Company | Replit</a></li>
<li><a href="https://imdcontrols.com/vibe-coding-anything-nabs-a-100m-valuation-after-hitting-2m-arr-in-its-first-two-weeks-techcrunch-20251010231528/">Vibe coding Anything nabs a $ 100 M valuation , after hitting $2M ARR...</a></li>
<li><a href="https://replit.com/">Transform your business and become a Self-Driving Company | Replit</a></li>

</ul>
</details>

**Tags**: `#AI app builders`, `#vibe coding`, `#startup shutdown`, `#Replit`, `#developer tools`

---

<a id="item-tech-news-9"></a>
### [RBI Model-Risk Framework for AI Banking](https://news.google.com/rss/articles/CBMi9AFBVV95cUxQUGx5WmlnVzlSNVU0bWZ5bExBNHZ1ZjVXS2FXNGJZTjJIMUVQSzhxQjRLTDFZODFYY0NPWE9pODA2aHp3bmJuWm1ISUk1RF9OaEotNWpuclpjOXFlZnROUEtkQkZaNnlHM2dtWk5COS1qUGEtZkpwQ1lvZDVic1RxaDNocjYxX2VwLWIyazdka1dFNURDcWQxZ1ladHNGV0REMzVqWmJ5bnZnODFmWjV0MHBaa0lvVUhQdEU5QkEyTHZXR1h0cnJYVVBNcDB0VWJqRTVDQTNEZDJKanJzdTVuenlSZU0yUzBaWDJYcHR5ZEduOEE20gH6AUFVX3lxTE56ZFZIMW5jVlh0QkFSVHVSeExBVzI4aTFhT2gxcXlGYVZrQ3Z6cVUtVWVTY2hWdHdNUHAyWWd5RUVhRVhqd2YtbUJDYkZNMkRQZmNQVUpMaFUxMnM1SDJHTEM4d3ZwQWJyUE92X1dkV0JiUS1fNlY4Y1JDbjY5STNZbUJaaVhQYzBPQWgtRWZ5N2g5VENoenpKZTFwUzk5RGFyZzFOU2ZlS0xoTk5sUTJiWGExX3VIcmxBeXhGeEU0SlVhZnlIcmNXbktORGxrRktjeE1zdDJBMjJfMm1YSUtSRFBQOV9DREVTWXFESHozcWo4Znl6a1ppYkE?oc=5) ⭐️ 6.0/10

ET Government highlighted the Reserve Bank of India’s model-risk framework as part of India’s preparations for AI adoption in banking. The framework signals a regulatory focus on managing risks associated with banking models, but the supplied item does not describe its scope, requirements, implementation timetable, or AI-specific controls. Its practical implications for banks therefore remain unclear from the available source material.

google\_news · ET Government · Dec 7, 03:14

**「Model-Risk Governance」** Model-risk management is the systematic identification, measurement, and control of risks arising from models used to make decisions; in banking, its scope now includes AI and machine-learning systems as well as traditional and third-party models. The RBI’s draft guidance for 2026 places model-governance responsibility on banks, non-banking financial companies, and other regulated entities, including board-approved frameworks, human oversight, and shutdown mechanisms for problematic models, while raising concerns about foreign-model dependence, bias, and supply-chain disruption.

**「Practical impact」** For Indian banks and their AI technology providers, the RBI’s model-risk framework is likely to make documented governance—covering model ownership, risk assessment, validation, and ongoing monitoring—a routine requirement in AI-enabled banking projects. The supplied excerpt does not show which controls are mandatory, when they take effect, or how existing systems are affected, so implementation costs and timelines cannot be determined.

<details><summary>References</summary>
<ul>
<li><a href="https://economictimes.indiatimes.com/ai/ai-insights/can-india-govern-ai-it-does-not-own-rbis-model-risk-framework-and-its-limits/articleshow/132165498.cms">Can India govern AI it does not own? RBI’s model risk ...</a></li>
<li><a href="https://bfsi.economictimes.indiatimes.com/articles/rbi-unveils-ai-governance-framework-mandating-human-oversight-in-banking/131970975">RBI Unveils AI Governance Framework Mandating Human Oversight ...</a></li>
<li><a href="https://economictimes.indiatimes.com/industry/banking/finance/banking/rbi-mandates-kill-switch-for-ai-models-at-banks-introduces-comprehensive-model-risk-framework/articleshow/131969198.cms">RBI mandates kill switch for AI models at banks, introduces ...</a></li>
<li><a href="https://www.nist.gov/itl/ai-risk-management-framework">AI Risk Management Framework | NIST</a></li>
<li><a href="https://www.udemy.com/course/enterprise-ai-governance-risk-and-compliance-with-python/">Enterprise AI Governance , Risk and Compliance with Python</a></li>

</ul>
</details>

**Tags**: `#AI Governance`, `#Model Risk`, `#Banking Regulation`, `#Financial Technology`

---