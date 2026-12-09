---
layout: default
title: "Horizon Summary: 2026-12-09 (EN)"
date: 2026-12-09
lang: en
---

> From 130 items, 16 important content pieces were selected

---

**Technology News**
1. [vLLM v0.35.0 Expands Models, Hardware, and Inference Performance](#item-tech-news-1) ⭐️ 8.0/10
2. [Google’s Anneal Connects Rust Verification to Lean 4](#item-tech-news-2) ⭐️ 8.0/10
3. [Security Update Regarding HashiCorp CI Systems](#item-tech-news-3) ⭐️ 8.0/10
4. [Samsung Reportedly Buys Modexus for $14.5 Billion](#item-tech-news-4) ⭐️ 8.0/10
5. [Earshot brings quantized on-device speech recognition to browsers](#item-tech-news-5) ⭐️ 7.0/10
6. [DOJ alleges Megaspeed executive diverted Nvidia AI chips to China](#item-tech-news-6) ⭐️ 7.0/10
7. [TeamViewer urges update after device-control vulnerability](#item-tech-news-7) ⭐️ 7.0/10
8. [Microsoft’s Record 1,329-CVE Patch Tuesday](#item-tech-news-8) ⭐️ 7.0/10
9. [SQLite 3.55.0 ends its all-human development run](#item-tech-news-9) ⭐️ 7.0/10
10. [EU Names AWS and Azure Gatekeepers](#item-tech-news-10) ⭐️ 7.0/10
11. [UK gives social media giants until May 26 to boot out under-16s](#item-tech-news-11) ⭐️ 7.0/10
12. [gh secure automates five GitHub repository protections](#item-tech-news-12) ⭐️ 7.0/10
13. [SPECTER3 embeddings target scientific paper and patent retrieval](#item-tech-news-13) ⭐️ 7.0/10
14. [dbshare.town Publishes SQLite Databases Through AT Protocol](#item-tech-news-14) ⭐️ 6.0/10
15. [Datasette 1.0 Alpha JSON API Walkthrough](#item-tech-news-15) ⭐️ 6.0/10
16. [Coordinating AI-assisted response to critical software vulnerabilities](#item-tech-news-16) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.35.0 Expands Models, Hardware, and Inference Performance](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 8.0/10

vLLM v0.35.0, comprising 1,709 commits from 571 contributors, expands model support across NVIDIA and AMD hardware, including Kimi K3.1 Pro, Tencent HY4 and HY4 Flash, Thinking Machines Inkling 2, Nemotron models, Liquid AI LFM3-Omni, MiniCPM5-15B-A2.5B, and DeepSeek-V4.1 on A100 and H100. It adds specialized decoding, prefill, speculative decoding, and prefill/decode disaggregation, with reported gains including 32–33% faster decode steps for MiniMax-M3.1-Flash on GB300 and 2.16× faster decoding for DeepSeek-V4.1-Flash TP8 on eight MI300X GPUs. Release images move to Python 3.14 by default, the default CUDA build advances to CUDA 13.2.1 with FlashInfer 0.7.6.post1, and ROCm artifacts upgrade to ROCm 10.1, AITER 0.1.30.post2, and MORI 1.2.4. The release also expands the Rust frontend and API, large-scale serving capabilities, and security hardening through 24 security pull requests. Upgrades require migration work because Mamba1 and the lm-format-enforcer backend were removed, several models and command-line options were dropped, embedding and lm\_head LoRA became opt-in, and the legacy servers and TorchAO quantization backend are deprecated for removal in v0.37.0.

github · khluu · Dec 8, 11:07

**「Background」** vLLM is an open-source inference engine and serving platform for large language models; this release spans model support, accelerator-specific optimizations, APIs, security hardening, and deployment artifacts for CUDA, ROCm, XPU, and CPU. Two optimization themes are especially relevant to large-scale serving: speculative decoding uses a draft model to propose tokens that the main model verifies, while prefill/decode \(P/D\) disaggregation separates context processing from token generation into distinct stages.

**「Deployment Impact」** Teams operating vLLM can gain materially better serving efficiency from v0.35.0—for example, 32–33% faster decode steps for MiniMax-M3.1-Flash on GB300 and 3.76 times more KV-cache tokens per GiB with \`mxfp4\_mla\` than BF16—alongside broader model and hardware support. Upgrades require compatibility and migration work because Docker images default to Python 3.14, the default CUDA build uses CUDA 13.2.1, ROCm artifacts use ROCm 10.1, some models and backends are removed, legacy entry points are deprecated, and embedding/\`lm\_head\` LoRA is now opt-in.

<details><summary>References</summary>
<ul>
<li><a href="https://vllm.ai/">vLLM</a></li>

</ul>
</details>

**Tags**: `#vLLM`, `#LLM inference`, `#model serving`, `#speculative decoding`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Google’s Anneal Connects Rust Verification to Lean 4](https://github.com/google/anneal) ⭐️ 8.0/10

Anneal is a Google project for formally verifying Rust programs with the Lean 4 proof assistant, connecting Rust software with formal proofs intended to strengthen correctness guarantees. A developer said its Hacker News appearance was earlier than the team’s planned public reveal. The available material provides little detail about whether Anneal builds on an existing program logic, which Rust features or dependencies it supports, or how mature and widely adopted it is. Its significance therefore lies in the Rust–Lean integration rather than any established evidence of production use.

hackernews · droidjj · Dec 9, 03:30 · [Discussion](https://news.ycombinator.com/item?id=50818064)

**「Formal Verification Context」** Rust’s compiler verifies ordinary safe Rust for memory safety, while formal verification extends checking to explicit program contracts and properties such as freedom from undefined behavior. Anneal is an experimental verifier that connects Rust programs with Lean 4, a proof assistant where developers construct and check mathematical proofs; its stated focus is verifying unsafe Rust against explicit contracts.

**「Practical impact」** Rust developers can use Anneal’s open-source alpha to formally verify Rust programs in Lean 4, combining Rust implementation work with Lean-based proofs. It remains best suited to experimental evaluation because the available evidence does not establish production maturity or adoption.

**「Community Discussion」** Discussion was enthusiastic but exploratory: participants asked whether Anneal relies on an existing program logic or was built from the ground up, and a commenter working on Lean 4 verification for SQLite suggested combining the projects could support fully verified stateful Rust applications. Another commenter, already evaluating Aeneas, requested a direct comparison, but no substantive comparison or evidence of Anneal’s maturity appeared in the supplied comments.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google/anneal">GitHub - google/anneal: Formal verification for Rust programs ...</a></li>
<li>Google’s Anneal verifies Rust code in Lean 4 - Sulat AI &amp; Tech News</li>

</ul>
</details>

**Tags**: `#Rust`, `#Lean 4`, `#formal verification`, `#proof assistants`, `#software correctness`

---

<a id="item-tech-news-3"></a>
### [Security Update Regarding HashiCorp CI Systems](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 8.0/10

HashiCorp issued a security update concerning compromised CI systems and release keys, prompting downstream organizations to share incident-response indicators and assess their exposure.

hackernews · Arqu · Dec 8, 12:57 · [Discussion](https://news.ycombinator.com/item?id=50807594)

**Tags**: `#supply-chain security`, `#CI/CD`, `#release signing keys`, `#incident response`, `#HashiCorp`

---

<a id="item-tech-news-4"></a>
### [Samsung Reportedly Buys Modexus for $14.5 Billion](https://www.theregister.com/off-prem/2026/12/09/samsung-takes-a-chill-bill-145-billion-for-datacenter-cooling-outfit-modexus/5315465) ⭐️ 8.0/10

Samsung reportedly acquired data-center cooling specialist Modexus for $14.5 billion. The deal highlights Samsung&\#x27;s strategic investment in thermal infrastructure as demand for AI compute and datacenters accelerates. The source frames the acquisition as part of a broader expectation that the datacenter boom will continue for years. No technical details, financing terms, integration plans, or independent confirmation of the reported price were provided.

rss · The Register · Dec 9, 04:40

**「Background」** Samsung is a South Korean family-controlled manufacturing conglomerate and the largest chaebol, a term highlighted by the report’s reference to Samsung’s acquisition strategy. Modexus is described as a data-center cooling specialist; cooling systems remove heat from servers and are increasingly important as AI deployments raise rack power density and constrain data-center capacity.

**「Infrastructure impact」** If completed, Samsung’s reported $14.5 billion acquisition of Modexus would give it direct ownership of a supplier of air- and water-cooled systems for large data centers, strengthening its position in the AI-infrastructure supply chain. The transaction remained subject to reporting and negotiation uncertainty, although Modexus shares rose on the acquisition report.

<details><summary>References</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/SAMSUNG">Samsung - Wikipedia</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/article/modexus-stock-soars-on-report-that-samsung-is-nearing-a-15b-purchase-of-the-hvac-company-164418279.html">Modexus stock soars on report that Samsung is nearing...</a></li>
<li><a href="https://www.digitaltoday.co.kr/en/view/135497/samsung-electronics-nears-15-billion-dollar-acquisition-of-us-data-center-cooling-firm-modexus">Samsung Electronics nears $15 billion acquisition of U. S . data ...</a></li>

</ul>
</details>

**Tags**: `#Samsung`, `#data-center cooling`, `#acquisitions`, `#AI infrastructure`

---

<a id="item-tech-news-5"></a>
### [Earshot brings quantized on-device speech recognition to browsers](https://simonwillison.net/2026/Dec/8/earshot/) ⭐️ 7.0/10

Robert Wittams’s Earshot project ported Cohere Transcribe 2 Nano to ONNX and quantized it to 4 bits, reducing the model from 933 MB to roughly 290 MB. The smaller model runs through WebAssembly in a browser, and Simon Willison reports that its Hugging Face Spaces demo successfully performed real-time transcription on his iPhone in Mobile Safari. Because inference runs entirely on-device, speech can be transcribed without sending audio to a server, combining privacy with browser-based responsiveness. Wittams also used Opus 5.5 to help with the ONNX conversion.

rss · Simon Willison · Dec 8, 22:38

**「Technical background」** Local speech-to-text executes a recognition model on the user’s device instead of uploading audio to a server. ONNX provides a portable model format, WebAssembly enables execution in browsers, and quantization reduces numerical precision to shrink the model: after helping port Cohere Transcript 2 Nano to ONNX and quantize it to 4 bits, Robert Wittams reduced it from 933 MB to roughly 290 MB and demonstrated real-time transcription in Mobile Safari.

**「Private in-browser transcription」** Earshot enables real-time speech-to-text directly in Mobile Safari without sending audio to a server, using a 4-bit ONNX model reduced from 933 MB to roughly 290 MB, though users must download that sizable model.

**Tags**: `#on-device speech-to-text`, `#ONNX`, `#model quantization`, `#WebAssembly`, `#privacy`

---

<a id="item-tech-news-6"></a>
### [DOJ alleges Megaspeed executive diverted Nvidia AI chips to China](https://www.theverge.com/tech/1052234/megaspeed-chip-diversion-indictment-us-doj) ⭐️ 7.0/10

The US Department of Justice alleges that Chinese tech executive Shuwei “Sam” Shao worked on behalf of Megaspeed to procure Nvidia GPU-equipped servers and arrange shipments to China. The updated indictment expands an existing federal case that also involves Super Micro co-founder Yih-Shyan “Wally” Liaw; the allegations have not been adjudicated.

rss · The Verge · Dec 8, 19:40

**Tags**: `#AI chips`, `#export controls`, `#Nvidia`, `#semiconductors`, `#DOJ enforcement`

---

<a id="item-tech-news-7"></a>
### [TeamViewer urges update after device-control vulnerability](https://techcrunch.com/2026/12/08/teamviewer-urges-immediate-software-update-after-new-bug-allows-hackers-to-take-control-of-users-devices/) ⭐️ 7.0/10

TeamViewer disclosed a newly identified bug that could allow attackers to take control of users’ devices through its remote-access software. The company has implemented server-side mitigations but is still urging customers to update their installations immediately to prevent intrusions. The report did not identify affected versions, exploitation activity, or a severity rating, leaving the bug’s precise scope unclear.

rss · TechCrunch · Dec 8, 14:56

**「Background」** TeamViewer is remote-access and remote-control software, first released in 2005, that lets users connect to computers and other devices for maintenance, technical support, and collaboration. Server-side mitigations are changes made to TeamViewer’s hosted services to reduce exposure, while an installed client update can correct the vulnerable software on each user’s device.

**「Patch affected TeamViewer clients immediately」** Organizations running TeamViewer Remote, Tensor, or ONE clients should install the emergency updates immediately because the critical CVE-2026-125690 chain \(CVSS 10.0\) can enable unauthenticated remote code execution, despite TeamViewer’s server-side mitigations. As of December 7, 2026, TeamViewer reported no sign of exploitation in the wild, but that does not eliminate the need to patch exposed systems.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/TeamViewer">TeamViewer - Wikipedia</a></li>
<li><a href="https://www.teamviewer.com/en/">TeamViewer —The Digital Workplace Platform</a></li>
<li>TeamViewer vulnerability lets hackers remotely take over computers | Cybernews</li>
<li>Critical Vulnerability Chain in TeamViewer Clients (CVE-2026-125690)</li>
<li>TeamViewer Vulnerability CVE-2026-125690 | CyPro</li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#remote access`, `#software updates`, `#vulnerability management`

---

<a id="item-tech-news-8"></a>
### [Microsoft’s Record 1,329-CVE Patch Tuesday](https://www.theregister.com/patches/2026/12/08/final-patch-tuesday-of-2026-puts-microsoft-on-the-naughty-list-with-1329-cves-2-zero-days/5315419) ⭐️ 7.0/10

Microsoft’s final Patch Tuesday of 2026 reportedly addressed a record 1,329 vulnerabilities, including two zero-days. The scale makes this release operationally significant for organizations running Microsoft software and warrants prompt review of affected products and update priorities. The supplied excerpt does not provide a severity breakdown, affected-product list, exploitation details, or remediation guidance, so conclusions beyond the reported totals remain uncertain.

rss · The Register · Dec 8, 21:46

**「Patch Tuesday Context」** Microsoft Patch Tuesday is the company’s monthly cycle for releasing security fixes across products such as Windows, Microsoft 365, and Azure. A CVE is a publicly tracked vulnerability identifier, while a zero-day is generally a flaw exploited before a fix is available. The reported 1,329 CVEs include two zero-days and do not imply that every vulnerability was exploited; the supplied excerpt does not identify the affected products, severity levels, or exploitation details.

**「Operational impact」** Organizations running affected Microsoft products face an exceptionally large patch deployment and validation workload, making the two zero-days and the reported critical Exchange Server spoofing vulnerability immediate remediation priorities.

<details><summary>References</summary>
<ul>
<li>Microsoft Ends 2026 With 1,300+ Patch Tuesday Fixes</li>
<li>Final Patch Tuesday of 2026 puts Microsoft on the naughty list with 1,329 CVEs, 2 zero-days</li>

</ul>
</details>

**Tags**: `#Microsoft`, `#Cybersecurity`, `#Vulnerability patching`, `#Zero-days`

---

<a id="item-tech-news-9"></a>
### [SQLite 3.55.0 ends its all-human development run](https://www.theregister.com/databases/2026/12/08/sqlite-3550-ends-the-databases-entirely-human-written-run/5315367) ⭐️ 7.0/10

SQLite 3.55.0 is the first release of the database to include AI-assisted contributions, ending SQLite&\#x27;s entirely human-written run. The project&\#x27;s small maintainer team has turned to coding assistants after a surge of AI-generated bug reports overwhelmed its normal workload. The supplied account does not identify the coding tools used, the specific contributions they produced, or the technical changes, performance effects, and compatibility requirements associated with 3.55.0. The milestone is therefore significant primarily as a shift in how a widely used open-source database is maintained, rather than as evidence of a particular feature or measurable technical improvement.

rss · The Register · Dec 8, 18:15

**「Background」** SQLite is a lightweight relational database maintained by a small team led by its creator, D. Richard Hipp. Before version 3.55.0, all of its code had been written entirely by humans; the team’s adoption of AI coding assistants came partly in response to a surge of AI-generated bug reports.

**「Impact on SQLite maintenance」** For SQLite’s small maintainer team, the practical consequence is that coding assistants are now part of the project’s development and contribution workflow as AI-generated bug reports increase the maintenance burden. The supplied material provides no measured gains in productivity or software quality, so the effect on release reliability remains unquantified.

<details><summary>References</summary>
<ul>
<li>SQLite 3.55.0 ends the database&#x27;s entirely human-written run</li>
<li>SQLite Releases First Not Entirely Human-Written Version | Wisevoter</li>

</ul>
</details>

**Tags**: `#SQLite`, `#AI-assisted coding`, `#open source`, `#software maintenance`

---

<a id="item-tech-news-10"></a>
### [EU Names AWS and Azure Gatekeepers](https://www.theregister.com/paas-and-iaas/2026/12/08/brussels-slaps-aws-and-azure-with-cloud-gatekeeper-status/5315268) ⭐️ 7.0/10

On December 8, the European Commission designated Amazon Web Services and Microsoft Azure as gatekeepers under the Digital Markets Act, following preliminary findings that the cloud services should be subject to the law. The hyperscalers have six months to comply, although the supplied report does not detail any service-specific remedies. Amazon says the designation is factually and legally wrong and plans to appeal to the EU court, while Microsoft says the Commission overlooked the growing strength of Google Cloud and Gemini. The Commission said AWS and Azure are Europe’s largest cloud providers and that customers’ high dependence on them and difficulty switching suppliers create concerns about vendor lock-in.

rss · The Register · Dec 8, 14:00

**「DMA gatekeeper context」** Under the EU Digital Markets Act, a “gatekeeper” designation imposes additional, service-specific obligations on large digital providers whose scale or user and business dependence can entrench market power; it is not itself a finding of infringement. The action against AWS and Azure concerns their cloud services, even though Amazon and Microsoft had already faced DMA obligations over other offerings; June 2026 preliminary findings were followed by formal designations on December 8 and a six-month compliance period.

**「Customer impact」** For European organizations using AWS or Azure, final DMA remedies could require stronger interoperability and easier switching to competing cloud providers, reducing lock-in. The practical effect is not yet certain because the specific obligations remain unsettled, Microsoft disputes the designation, and Amazon has said it will appeal.

<details><summary>References</summary>
<ul>
<li>Commission designates Amazon&#x27;s and Microsoft&#x27;s cloud services ...</li>
<li>AWS and Azure Face Scrutiny as EU Extends DMA Oversight to Cloud ...</li>
<li>Clouded Judgment: AWS, Azure, and the DMA’s Gatekeeper Test - International Center for Law &amp; Economics</li>
<li>AWS, Azure Face EU Gatekeeper Tag, Risk 10% Fines [2026]</li>

</ul>
</details>

**Tags**: `#cloud computing`, `#EU regulation`, `#Digital Markets Act`, `#AWS`, `#Azure`

---

<a id="item-tech-news-11"></a>
### [UK gives social media giants until May 26 to boot out under-16s](https://www.theregister.com/public-sector/2026/12/08/uk-gives-social-media-giants-until-may-26-to-boot-out-under-16s/5315248) ⭐️ 7.0/10

The UK has reportedly given social media platforms, including Discord and Pinterest, until May 26 to remove under-16s, with age checks also expected for many adult users.

rss · The Register · Dec 8, 11:03

**Tags**: `#online safety regulation`, `#age verification`, `#social media`, `#privacy`

---

<a id="item-tech-news-12"></a>
### [gh secure automates five GitHub repository protections](https://blog.github.com/security/secure-your-repository-in-two-minutes-gh-secure/) ⭐️ 7.0/10

GitHub Security Lab&\#x27;s free gh secure extension checks a public repository&\#x27;s security configuration and helps enable five core protections in one command-line workflow. With administrator access, maintainers install it with \`gh extension install GitHubSecurityLab/gh-secure\` and run \`gh secure --yes\` to configure branch protection, private vulnerability reporting, secret scanning with push protection, Dependabot alerts and security updates, and code scanning with CodeQL. The extension changes repository settings rather than source code, while \`--dry-run\` previews every proposed change; it also warns and asks before adding legacy branch protection when active rulesets already exist. Secret scanning, Dependabot, and code scanning are free for public repositories; Dependabot security updates can open fix pull requests, while CodeQL findings are reported as alerts and do not block merges unless that is configured separately. gh secure is a starting point rather than a complete security program: it does not add a SECURITY.md file, and exposed credentials still need to be revoked or rotated.

rss · GitHub Blog · Dec 8, 20:06

**「Context」** GitHub CLI extensions add specialized commands to the \`gh\` client, making \`gh secure\` an automation wrapper around existing repository controls rather than a new scanning technology. For public repositories, those controls include branch protection, private vulnerability reporting, secret scanning and push protection, Dependabot alerts and updates, and CodeQL code scanning, covering prevention, confidential disclosure, detection, and remediation. Applying them requires write access to repository settings, while organization repositories may also require the \`admin:org\` OAuth scope.

**「Impact」** Public-repository administrators can use the \`gh secure\` extension to configure branch protection, private vulnerability reporting, secret scanning with push protection, Dependabot alerts and security updates, and CodeQL code scanning without manually navigating repository settings. It changes repository settings rather than source code, and detected issues still require maintainers to review, merge, deploy, or configure merge blocking separately.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/GitHubSecurityLab/gh-secure">GitHub - GitHubSecurityLab/ gh - secure : A GitHub CLI extension to...</a></li>

</ul>
</details>

**Tags**: `#GitHub CLI`, `#repository security`, `#supply-chain security`, `#CodeQL`, `#Dependabot`

---

<a id="item-tech-news-13"></a>
### [SPECTER3 embeddings target scientific paper and patent retrieval](https://huggingface.co/blog/allenai/specter3) ⭐️ 7.0/10

AllenAI introduced SPECTER3, a family of embedding models for scientific papers and patents, together with SPECTER-Bench, training datasets, evaluation code, and experimental resources for scientific-search and patent-retrieval systems. The four models range from 270 million to 4 billion parameters, support documents up to 32,000 tokens compared with SPECTER2’s 512-token limit, and include an instruction-based model, a 4B-parameter model, and a late-interaction model that compares individual token vectors. Unlike SPECTER2’s task-specific adapters, SPECTER3 embeds natural-language queries with task instructions while embedding candidate documents once without prompts; its training also uses InfoNCE contrastive learning, relevance-score distillation, compression-aware objectives, and experimental Matryoshka learning and binary quantization. Training combines opt-in Asta query logs, citations, clicks, quoted passages, and patent data, while SPECTER-Bench doubles the retrieval-task coverage and adds patent and long-context evaluation. To reduce false negatives, the team mined challenging candidates with BM25, released a ModernBERT filter, and used GPT-6.1 to retain evaluation negatives only when a known positive was judged clearly more relevant.

rss · Hugging Face Blog · Dec 8, 20:06

**「From SPECTER to SPECTER3」** Embedding models convert text into numerical vectors that search systems compare to determine document relevance. SPECTER, released in 2020 on SciBERT and trained with Semantic Scholar citation relationships, evolved into SPECTER2 in 2023 with task-specific adapters; SPECTER2 has been downloaded more than 12 million times and is used in Semantic Scholar applications and as an OpenReview option for matching submissions with reviewers.

**「Practical effect on retrieval systems」** Researchers and developers can use the release to build scientific-paper and patent search systems with long-context support, multiple model-cost tiers, late-interaction retrieval, and compression techniques that can reduce large-index storage requirements, with SPECTER-Bench providing a more rigorous basis for comparing them.

**Tags**: `#embedding models`, `#scientific search`, `#patent retrieval`, `#information retrieval`, `#AI agents`

---

<a id="item-tech-news-14"></a>
### [dbshare.town Publishes SQLite Databases Through AT Protocol](https://simonwillison.net/2026/Dec/9/dbshare-town/) ⭐️ 6.0/10

Alex Garcia’s dbshare.town is a new web platform for publishing and privately sharing SQLite database files through Bluesky’s AT Protocol. Public databases are stored in scoped repository collections on the user’s own Personal Data Server under their AT Protocol handle, while private databases use the new AT Protocol Spaces mechanism, which entered public beta on December 1, 2026. The app requests the town.dbshare.database, town.dbshare.like, and town.dbshare.profile repositories plus SQLite and image blob upload scopes, and the space:town.dbshare.vault scope for private data; PDS blob URLs remain stable because they combine the user’s DID and content CID. Open CORS headers let browser tools such as Datasette Lite fetch these files directly, and dbshare.town remains an interface and aggregator rather than the file host, leaving hosting, moderation, and takedown responsibility with each user’s chosen provider. The supplied account offers little implementation or adoption evidence, and Simon Willison notes that the getBlob URL’s name parameter is undocumented and may only ensure the URL ends in .db.

rss · Simon Willison · Dec 9, 04:01

**「AT Protocol storage basics」** AT Protocol’s Personal Data Server \(PDS\), the storage infrastructure used by Bluesky, keeps repository records in a content-addressed Merkle tree and can serve other file types as blobs identified by content hashes. dbshare.town uses these primitives to store SQLite files in each user’s own PDS: public databases use repository collections, while private databases use the newer Spaces mechanism, which entered public beta on December 1. The resulting files remain standard SQLite databases that can be downloaded directly or opened through browser-based tools such as Datasette Lite.

**「Ecosystem impact」** Bluesky and AT Protocol users can now publish public or private SQLite databases on their own PDSs and access them directly from browser tools such as Datasette Lite, while hosting, moderation, and takedown responsibility remains with their chosen provider rather than dbshare.town. The service’s broader ecosystem impact remains uncertain because no adoption or production-scale evidence is provided.

**Tags**: `#SQLite`, `#AT Protocol`, `#Bluesky`, `#decentralized storage`

---

<a id="item-tech-news-15"></a>
### [Datasette 1.0 Alpha JSON API Walkthrough](https://simonwillison.net/2026/Dec/8/the-datasette-json-api/) ⭐️ 6.0/10

Simon Willison published a video introduction to the Datasette 1.0 alpha JSON API, demonstrating how to use it to read and modify data. Data modifications require API keys, and the demonstration shows how to create a key that acts on a user’s behalf with either all or a selected subset of that account’s permissions. The item is an introductory walkthrough of an alpha API rather than a major release or breakthrough.

rss · Simon Willison · Dec 8, 23:58

**「Background」** Datasette exposes SQLite databases through a JSON API, allowing data that is available in its web interface to be retrieved programmatically. The Datasette 1.0 alpha API adds write operations through POST-only endpoints that require an authenticated API token with the appropriate permissions.

**「Impact」** Developers can read data through the Datasette 1.0 alpha JSON API and automate authorized modifications with API keys that act on their behalf using all or a selected subset of their permissions, while basic \`ALTER TABLE\` support and a fix for a permissions bug at \`/upsert\` expand the write API, though its alpha status means production users should expect continued change.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.datasette.io/en/1.0a7/json_api.html">JSON API - Datasette documentation</a></li>
<li><a href="https://docs.datasette.io/en/1.0a4/json_api.html">JSON API - Datasette documentation</a></li>
<li><a href="https://docs.datasette.io/en/latest/changelog.html">Changelog - Datasette documentation</a></li>
<li><a href="https://datasette.io/?featured_on=talkpython">Datasette : An open source multi-tool for exploring and publishing data</a></li>

</ul>
</details>

**Tags**: `#Datasette`, `#JSON API`, `#API keys`, `#access control`

---

<a id="item-tech-news-16"></a>
### [Coordinating AI-assisted response to critical software vulnerabilities](https://openai.com/index/vulnerability-response-with-ai) ⭐️ 6.0/10

OpenAI says Codex and its frontier models are being used with security researchers, developers, providers, and software maintainers to trace vulnerabilities across products, assess exposure, test mitigations, and coordinate fixes before public disclosure. In one case, Searchlight Cyber researcher Adam Kues used Codex and OpenAI’s Daybreak models to find NemesIIS, a chain of logic flaws in software shared by Microsoft Exchange Server and SharePoint Server; testing found unauthenticated remote code execution on the Exchange server tested, while exploiting SharePoint required an account able to add or edit site content. OpenAI and Searchlight Cyber analyzed both products’ binaries, independently verified affected configurations in controlled environments, jointly reported the issue to Microsoft and notified CISA, and tested temporary lab protections while Microsoft prepared a patch. The article also cites an earlier PHP vulnerability effort involving maintainers, Wiz, Cloudflare, and a tool for identifying potentially vulnerable versions, and says OpenAI recently expanded Daybreak access to trusted security researchers, security companies, open-source maintainers, and organizations protecting essential services through initiatives such as Patch the Planet. It provides no CVE identifiers, affected-version ranges, patch dates, exploitation figures, or measured reduction in remediation time, so the reported impact remains illustrative rather than quantified.

rss · OpenAI News · Dec 8, 18:00

**「Coordinated Vulnerability Disclosure」** Coordinated vulnerability disclosure brings researchers, software vendors, and security providers together to assess a flaw, exchange findings, and prepare fixes or mitigations before public disclosure. Because widely deployed products may use the same underlying software differently, investigators must test each product and configuration to determine actual exposure rather than assume that one product’s vulnerability status applies to another. In this case, NemesIIS involved shared Microsoft server software; Searchlight Cyber’s advisory describes it as a pre-authentication remote-code-execution issue affecting IIS and ASP.NET Framework, while OpenAI reports distinct exploit conditions in its Exchange Server and SharePoint Server tests.

**「Impact」** Organizations operating potentially affected IIS and ASP.NET Framework deployments should prioritize patching and interim mitigations for NemesIIS: it enabled unauthenticated remote code execution in OpenAI’s tested Exchange Server environment, while the tested SharePoint Server path required permission to add or edit site content. Codex-assisted cross-product analysis and pre-patch mitigation testing can help security teams distinguish exposed configurations from unaffected ones, although no remediation-time or deployment metrics are reported.

<details><summary>References</summary>
<ul>
<li><a href="https://www.slcyber.io/research/nemesiis">NemesIIS : Pre-Authentication Remote Code Execution in Microsoft...</a></li>
<li><a href="https://www.slcyber.io/research/nemesiis">NemesIIS : Pre-Authentication Remote Code Execution in Microsoft...</a></li>
<li><a href="https://openai.com/index/vulnerability-response-with-ai/">Scaling a coordinated response to critical vulnerabilities | OpenAI</a></li>

</ul>
</details>

**Tags**: `#AI-assisted security`, `#vulnerability response`, `#Codex`, `#coordinated disclosure`, `#cybersecurity`

---