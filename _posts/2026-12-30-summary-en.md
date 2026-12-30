---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 83 items, 12 important content pieces were selected

---

**Technology News**
1. [26-Year-Old glibc Bug Could Enable Root Without a Password](#item-tech-news-1) ⭐️ 8.0/10
2. [Google Discloses Theft of Gemini Model Code](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP: Remote Linux Kernel Memory Corruption](#item-tech-news-3) ⭐️ 8.0/10
4. [Eggs survive 13-meter drop thanks to sponge soaked in hydrogel](#item-tech-news-4) ⭐️ 6.0/10
5. [Sony may have trained AI on PlayStation data](#item-tech-news-5) ⭐️ 6.0/10
6. [Claude’s Office Suite Could Fuel Workplace Slop](#item-tech-news-6) ⭐️ 6.0/10
7. [Congress Previews Big Tech and AI Priorities](#item-tech-news-7) ⭐️ 6.0/10
8. [How I vibe-coded local replacements to several important work apps to save hundreds of dollars a year](#item-tech-news-8) ⭐️ 6.0/10
9. [Efficiency, Economics, and Physics Drive HPC Cooling Growth](#item-tech-news-9) ⭐️ 6.0/10
10. [Provos on bcrypt, AI agents, and anticipating security failures](#item-tech-news-10) ⭐️ 6.0/10
11. [How will we know when we’ve found life beyond Earth?](#item-tech-news-11) ⭐️ 6.0/10

**Technology Blog**
1. [Cloud TPU Diffusion Backend for vLLM-Omni](#item-tech-blog-1) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [26-Year-Old glibc Bug Could Enable Root Without a Password](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

The research describes a 26-year-old glibc vulnerability that could enable local privilege escalation, allowing a local user to gain root without a password. Community analysis points to weaknesses in character-set conversion and string handling, including an incomplete privileged-environment-variable blacklist, programmable charset substitution rules, ignored unknown options, NUL-delimited lists, and UTF-7-related length confusion. A printf-style %n operation reportedly supplies a write primitive inside su, turning those parsing weaknesses into a path toward elevated privileges. The supplied material does not identify affected glibc versions, exploit prerequisites, distribution status, or remediation availability, so the practical exposure and patch status remain unclear.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Relevant Context」** Local privilege escalation means an existing local user obtains root privileges on the same machine. The relevant mechanism is glibc’s use of GNU gettext for \`su\` error messages, with locale and character-set environment settings influencing text conversion and message formatting. The history spans about 26 years: \`su\` failed to blacklist \`OUTPUT\_CHARSET\`, and gettext was not taught to apply its charset parser to that variable until a separate fix two months later.

**「Practical Impact」** Local attackers on affected Linux systems could use CVE-2026-136270 to escalate to root through setuid programs such as \`su\`, turning a low-privilege foothold into root access; fixes are available for Ubuntu and Debian, although the supplied reports do not enumerate every affected distribution or version.

**「Community Discussion」** Commenters largely blame complex string operations and the primitive nature of C string handling, citing the missed OUTPUT\_CHARSET blacklist entry, ignored charset options, NUL-based lists, and UTF-7 length changes as contributing weaknesses. WalterBright argues that %n should be banned from printf format strings and notes that the D compiler rejects mismatched formats and disallows %n in @safe code, while other participants offer broader but unsupported speculation about replacing major components of the desktop Linux stack.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li>glibc local root bug, CVE-2026-136270 · Wakefield</li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://siliconangle.com/2026/12/29/26-year-old-gnu-c-library-bug-can-give-local-users-root-on-most-major-linux-distributions/">26-year-old GNU C Library bug can give local users root on ...</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#Linux security`, `#privilege escalation`, `#vulnerability research`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Google Discloses Theft of Gemini Model Code](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google disclosed that a stolen employee credential was used to exfiltrate code associated with two widely available Gemini AI models from a testing environment. The loss of proprietary model code makes the incident a significant AI-security and intellectual-property breach. Google reported no indication that the perpetrator accessed other models, and no user-data leakage was indicated. The available account does not fully clarify whether the stolen material included only implementation code or also inference components, model weights, or access to other Google systems, leaving the incident&\#x27;s full scope uncertain.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Model code versus model weights」** Google’s account describes an attacker exploiting a vulnerability involving an employee credential in a testing environment to copy code associated with two model versions, identified in reporting as Gemini 4 Hydrogen and Gemini 4 Carbon. Stolen code does not necessarily mean the trained model weights or customer data were obtained, so Google’s statement that it found no indication of access to other models is narrower than saying nothing sensitive was taken.

**「Impact on Google and AI model security」** The incident resulted in unauthorized copying of proprietary code associated with two Gemini model versions, weakening Google’s control over valuable model artifacts and exposing security gaps in credential protection and standalone testing environments. Google reported no indication that other models were accessed, and no customer-data leakage is indicated.

**「Community Discussion」** Commenters viewed the absence of reported user-data leakage as a mitigating factor but remained concerned about the theft of proprietary model code and Google&\#x27;s ability to contain a credential-based intrusion. They also found Google&\#x27;s description ambiguous, particularly its distinction between copied code from two models and no evidence of access to other models, and questioned why the incident was publicized when users were not affected.

<details><summary>References</summary>
<ul>
<li>Cyber-attackers steal code linked to Google’s Gemini AI models | Google | The Guardian</li>
<li>Unauthorized exfiltration from a testing environment</li>
<li><a href="https://dailycaller.com/2026/12/29/hacker-google-employee-credentials-steal-gemini-ai-code/">REPORT: FBI Investigating Hacking Theft Of Proprietary Code From...</a></li>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#credential compromise`, `#model code theft`, `#Google`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP: Remote Linux Kernel Memory Corruption](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

An oss-security disclosure reports ConfusedTCP, a remotely reachable vulnerability that can corrupt memory in the Linux kernel under its default configuration. The issue is consequential for widely deployed Linux systems, although the supplied material does not identify affected kernel versions, fix status, or whether a working exploit exists. The discussion provides a corrected packet-filtering mitigation: \`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP\`, which drops matching destination-unreachable ICMP traffic outside the loopback interface. The archived command was initially mangled because part of it resembled an email address.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** ConfusedTCP concerns Linux TCP-state confusion between IPv4 and IPv6 handling: attacker-influenced network data can cause the kernel to follow a pointer to a per-CPU statistics counter and increment it, corrupting kernel memory. Such corruption can cause a kernel panic and potentially remote code execution, while the oss-security report traces the affected history back to Linux v3.6 in 2012, making it more than a recent regression.

**「Impact」** Affected Linux systems using the default configuration can be remotely driven into kernel memory corruption, threatening host integrity and availability. The flaw has existed since Linux v3.6 \(September 30, 2012\), although exposure is not universal because Linux 7.4 is reported to be unaffected.

**「Community Context」** Commenters noted that OpenBSD had removed the ability to use IPv4 from IPv6 sockets as a simplification and precaution, offering comparative context for the Linux issue. Others challenged the claim of a universal blast radius by citing version 7.4 as unaffected, questioned whether discoveries came from monitoring kernel releases or post-patch disclosure, and argued that very large codebases make iterative kernel patching structurally difficult.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9?ref=explainx">oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote ...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/11">oss-security - Re: CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux ...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#security`, `#tcp`, `#memory-corruption`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [Eggs survive 13-meter drop thanks to sponge soaked in hydrogel](https://arstechnica.com/science/2026/12/eggs-survive-13-meter-drop-thanks-to-sponge-soaked-in-hydrogel/) ⭐️ 6.0/10

Researchers at Tsinghua University protected an egg from a 13-meter drop by soaking a sponge in a shear-thickening hydrogel.

rss · Ars Technica · Dec 29, 18:10

**Tags**: `#materials science`, `#hydrogel`, `#shear-thickening fluids`, `#impact protection`

---

<a id="item-tech-news-5"></a>
### [Sony may have trained AI on PlayStation data](https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training) ⭐️ 6.0/10

Sony may have used automatically collected PlayStation account data to train artificial-intelligence systems for several months before players were notified of the change. Its revised privacy policy, effective September 29, permits using personal data to develop and train AI and machine-learning models, but the notification reached users only in late December. Sony provides no option to opt out of model training; players can instead limit data collection or disable targeted advertising and voice-transcription collection. The company says the revision makes its policy more consistent and understandable, but it has not identified the data covered, confirmed whether training occurred, or supplied an implementation timeline.

rss · The Verge · Dec 29, 13:57

**「Context」** PlayStation privacy policies define how automatically collected account information may be collected, shared, and used, including for developing artificial-intelligence and machine-learning models. The relevant timeline is that Sony’s revised policy took effect on September 29, while affected users were notified by email around December 26; the supplied account does not specify which data types were involved or whether model training had already occurred.

**「Players lack a training opt-out」** If Sony used the data, affected players had no dedicated opt-out and could only reduce collection through broader privacy controls.

**Tags**: `#AI training`, `#data privacy`, `#PlayStation`, `#Sony`

---

<a id="item-tech-news-6"></a>
### [Claude’s Office Suite Could Fuel Workplace Slop](https://www.theverge.com/ai-artificial-intelligence/1058674/claude-docs-slides-office-suite-ai-slop) ⭐️ 6.0/10

The Verge argues that a Google Docs-style office suite built around Claude is a logical extension of Anthropic’s chatbot for people who already use Claude at work. The workflow would provide a convenient place to create and share documents directly alongside the chatbot. The concern is that this added convenience could accelerate the production and circulation of formulaic, low-quality AI-generated workplace content—what the article calls “workplace slopification.” The supplied excerpt offers commentary rather than detailed technical analysis, benchmarks, or evidence about the office suite’s capabilities.

rss · The Verge · Dec 29, 13:00

**「Background」** Anthropic’s Claude has expanded from a chatbot into an office workspace with Google Docs- and Sheets-like tools built into the chat interface, making it easier to move between prompting and shared document production. In this context, “workplace slopification” refers to the proliferation of formulaic, generic, or low-quality AI-generated business content, a risk the article frames as a consequence of reducing the effort required to create and distribute such material.

**「Workplace quality impact」** Teams adopting Claude-assisted document and report workflows may generate more formulaic, low-signal workplace content, increasing the need for human review and clear quality standards. The supplied evidence illustrates possible office-document automation but provides no benchmarks showing how widespread or significant this effect would be.

<details><summary>References</summary>
<ul>
<li>Claude’s office suite is a logical step toward workplace slopification | The Verge</li>
<li><a href="https://github.com/tfriedel/claude-office-skills">GitHub - tfriedel/ claude - office -skills: Office document creation and...</a></li>

</ul>
</details>

**Tags**: `#generative AI`, `#Claude`, `#workplace software`, `#AI content quality`

---

<a id="item-tech-news-7"></a>
### [Congress Previews Big Tech and AI Priorities](https://www.theverge.com/policy/1062287/democrats-congress-tech-policy-ai-data-centers) ⭐️ 6.0/10

After the 2026 midterm elections, the article previews how Democrats&\#x27; plans for Big Tech and AI regulation could move from campaign messaging to congressional action when the new term begins on January 3. Accountability and affordability were prominent themes, including fears that AI data centers&\#x27; energy demand could raise electricity rates and affect the broader technology industry. The piece frames a broad policy agenda rather than a single legislative package. The supplied excerpt does not identify any bills, oversight mechanisms, funding provisions, implementation dates, or likely industry effects, so the proposals&\#x27; precise scope and feasibility remain unclear.

rss · The Verge · Dec 29, 13:00

**「Policy Context」** Big Tech accountability and AI-related energy affordability became recurring themes in Democrats’ 2026 midterm messaging, leading into legislative action scheduled for January 3. Public awareness of data centers grew during 2026, although communities such as Loudoun County, Virginia, had dealt with them for much longer; the emerging policy debate also includes requirements for these facilities to contribute to community investment funds.

**「Impact」** If advanced, the proposals could delay new AI data-center development while pressuring utilities and regulators to prevent AI-driven electricity costs from being shifted onto residential ratepayers. Actual effects remain uncertain because a federal moratorium faces administration resistance and ratepayer protections still require enforceable mechanisms.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theverge.com/ai-artificial-intelligence">Artificial Intelligence | The Verge</a></li>
<li><a href="https://www.theverge.com/policy">Policy | The Verge</a></li>
<li><a href="https://www.ibtimes.co.uk/sanders-ocasio-cortez-ai-data-center-moratorium-1788809">Bernie Sanders, AOC Push for Pausing Data Centres to Regulate AI ...</a></li>
<li><a href="https://www.brookings.edu/articles/the-pledge-to-protect-ratepayers-from-ai-data-center-costs-needs-enforcement/">The pledge to protect ratepayers from AI data center costs needs...</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#Big Tech policy`, `#data centers`, `#energy costs`

---

<a id="item-tech-news-8"></a>
### [How I vibe-coded local replacements to several important work apps to save hundreds of dollars a year](https://www.theregister.com/ai-and-ml/2026/12/29/how-i-vibe-coded-local-replacements-to-several-important-work-apps-to-save-hundreds-of-dollars-a-year/5316195) ⭐️ 6.0/10

The article describes vibe-coding local replacements for several workplace applications to reduce recurring software costs.

rss · The Register · Dec 29, 12:24

**Tags**: `#AI-assisted coding`, `#self-hosted software`, `#SaaS alternatives`, `#developer productivity`

---

<a id="item-tech-news-9"></a>
### [Efficiency, Economics, and Physics Drive HPC Cooling Growth](https://www.theregister.com/hpc/2026/12/29/efficiency-economics-and-physics-3-reasons-for-the-mini-boom-in-hpc-cooling-systems/5312472) ⭐️ 6.0/10

The Register examines a mini-boom in high-performance computing \(HPC\) cooling systems, framing the trend around three factors: efficiency, economics, and physics. The article focuses on how technical performance and cost considerations are increasing the adoption and availability of cooling technologies for data-center infrastructure. A key supply-chain requirement is plentiful standards and flexible access to multiple technologies. The supplied excerpt names no specific technologies, quantitative results, or detailed evidence, limiting assessment of the article&\#x27;s broader conclusions.

rss · The Register · Dec 29, 09:28

**「Why HPC cooling is changing」** HPC cooling is being shaped by the physical efficiency of liquid-based approaches, including two-phase dielectrics that transfer heat through latent heat during a phase change. Adoption also depends on economic and supply-chain conditions, particularly broad standards and flexible access to technologies after older 3M fluids left the market.

**「HPC Cooling Procurement Impact」** HPC operators and cooling-system vendors could face procurement and deployment bottlenecks if plentiful standards and flexible access to component suppliers do not keep pace with demand for integrated liquid-cooling solutions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theregister.com/hpc/2026/12/29/efficiency-economics-and-physics-3-reasons-for-the-mini-boom-in-hpc-cooling-systems/5312472">Efficiency, economics, and physics: 3 reasons for the mini ...</a></li>
<li><a href="https://londontribune.co.uk/3-reasons-for-the-mini-boom-in-hpc-cooling-systems/">3 reasons for the mini-boom in HPC cooling systems</a></li>
<li><a href="https://www.idtechex.com/en/research-report/thermal-management-for-data-centers/1036">Thermal Management for Data Centers 2025-2035: Technologies ... Efficiency, economics, and physics: 3 reasons for the mini ... AI-driven cooling technologies for high-performance data ... Liquid Cooling Integration and Logistics White Paper Revision 1.0 Revolutionizing Data Center Cooling: Innovations for AI and ... Liquid Cooling Supply Chain 2026: CDU Bottlenecks, Coolant ... (PDF) AI-driven cooling technologies for high-performance ...</a></li>

</ul>
</details>

**Tags**: `#HPC cooling`, `#computer systems`, `#data center infrastructure`, `#supply chains`

---

<a id="item-tech-news-10"></a>
### [Provos on bcrypt, AI agents, and anticipating security failures](https://blog.github.com/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/) ⭐️ 6.0/10

In an April 2026 interview, Niels Provos said Anthropic&\#x27;s Mythos model had found a serious OpenBSD vulnerability in TCP selective- and forward-acknowledgement code he committed in November 1998; the flaw reportedly went undetected for 27 years, and Provos warned that someone who understood it could take affected machines down with a single packet, although the interview disclosed no technical details of the flaw. Provos, who co-designed bcrypt with David Mazières, described its tunable work factor as a way to make password guessing harder as hardware improves, noting that the algorithm remains in use “almost everywhere” after nearly three decades. He also recounted using deception to contain “search worms” at Google, helping build Google Safe Browsing, which Google says protects more than five billion devices, and revisited honeypots through HoneyD and an AI-focused decoy designed to expose prompt injection, intent drift, and credential-harvesting behavior in poorly secured agents. His Iron Curtain project seeks to make agent behavior safer by translating a plain-English “constitution” into a deterministic policy for human review, reflecting his broader security principle: anticipate how systems can fail before attackers exploit those paths.

rss · GitHub Blog · Dec 29, 16:00

**「Background」** bcrypt, designed by Niels Provos and David Mazières, is a deliberately expensive password-hashing algorithm whose tunable cost lets operators slow password guessing as computing hardware improves. Honeypots are decoy systems that attract and observe attackers; Provos’s HoneyD made one computer emulate thousands of fake hosts, while newer work such as Iron Curtain addresses the risks posed by prompt injection and other forms of AI-agent misbehavior. The reported Mythos discovery illustrates a broader security principle: aging code can remain dangerous, as a vulnerability in OpenBSD TCP-acknowledgment code introduced in 1998 went undiscovered for 27 years.

**「Impact」** The reported flaw means operators of affected OpenBSD systems could face remote denial of service from a single packet, while its discovery by Anthropic&\#x27;s Mythos demonstrates that AI-assisted audits can uncover actionable decades-old bugs that routine maintenance may miss. The article does not provide enough technical detail or patch status to determine the flaw&\#x27;s current exposure.

<details><summary>References</summary>
<ul>
<li><a href="https://www.linkedin.com/posts/evabenn_remember-the-27-year-old-openbsd-bug-that-activity-7492595639466348544-FCbF">Niels Provos on AI -driven vulnerability discovery and... | LinkedIn</a></li>
<li><a href="https://intelligibberish.com/articles/2026-02-27-ironcurtain-ai-agent-security-sandbox-niels-provos/">IronCurtain : A Framework That Treats AI Agents as Hostile</a></li>
<li><a href="https://taskcrunch.ai/article/anthropic-mythos-ai-zero-day-zranitelnosti-bila-dum-regulace-2026">Mythos AI Found a 27 - Year -Old Security Flaw. | TaskCrunch. ai</a></li>

</ul>
</details>

**Tags**: `#security engineering`, `#AI agents`, `#vulnerability research`, `#OpenBSD`, `#bcrypt`

---

<a id="item-tech-news-11"></a>
### [How will we know when we’ve found life beyond Earth?](https://www.technologyreview.com/2026/12/29/1152476/biosignatures-how-will-we-know-life-beyond-earth/) ⭐️ 6.0/10

The article explores how scientists can rigorously evaluate possible biosignatures when searching for life beyond Earth.

rss · MIT Technology Review · Dec 29, 10:00

**Tags**: `#Astrobiology`, `#Biosignatures`, `#Mars exploration`, `#Scientific methodology`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Diffusion Backend for vLLM-Omni](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 6.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM to models spanning text, image, video, and audio, but its diffusion-serving stack had not yet been brought to Cloud TPU. Building on the earlier vllm-torchtpu platform, the new backend had to preserve vLLM-Omni’s existing pipelines while adding TPU-specific kernels, compilation, and distributed execution.

**「Solution」** The authors introduce vllm-omni-torchtpu 0.34.0, an out-of-tree platform plugin that lets the vLLM-Omni diffusion engine, schedulers, model runner, workers, and OpenAI-compatible server run without modification while the plugin supplies TPU attention, Pallas kernels, and distributed setup. The first release covers FLUX, Qwen-Image, Wan, and LTX-2 for text-to-image, image-editing, text-to-video, and image-to-video workloads; FLUX.1 schnell, Qwen-Image-Edit, and Wan 2.1 T2V 1.3B are exercised in pull-request CI, while broader checkpoint combinations are validated nightly. Pallas flash attention is the default diffusion attention backend, with PyTorch SDPA as fallback, and Wan also uses a fused QK-normalization and RoPE kernel; compilation remains eager by default, although opt-in torch.compile support exists for FLUX, Qwen-Image, and Wan, with LTX-2 compilation still planned. Serving can split weights, classifier-free-guidance passes, or sequence attention across as many as eight Cloud TPU v7x devices on one host using tensor, CFG, Ulysses, and ring parallelism, but multi-host execution is not yet supported. Pull-request and nightly single- and multichip tests compare outputs with diffusers references, while first-request compilation at each new resolution, frame count, or step count means operators must warm up before measuring latency.

**「Takeaway」** The authors present this release as a foundation for serving major image and video diffusion families on Cloud TPU with minimal disruption to vLLM-Omni’s existing architecture. Its current value is substantial model coverage and tested single-host parallelism, while multi-host scaling, v6e recipes, additional optimizations, speech models, and broader checkpoint support remain future work.

**Tags**: `#vLLM-Omni`, `#Cloud TPU`, `#diffusion inference`, `#Pallas kernels`, `#parallel serving`

---