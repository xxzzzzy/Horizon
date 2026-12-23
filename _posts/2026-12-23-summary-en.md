---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

> From 103 items, 17 important content pieces were selected

---

**Technology News**
1. [SGLang v1.0.1 Expands Model and Hardware Support](#item-tech-news-1) ⭐️ 8.0/10
2. [SpaceX Catches Starship on Flight 16](#item-tech-news-2) ⭐️ 8.0/10
3. [Dirty Wrap flaw lets local users gain Linux root](#item-tech-news-3) ⭐️ 8.0/10
4. [Congress just made it a lot harder for Trump to keep his trade truce with China](#item-tech-news-4) ⭐️ 8.0/10
5. [Bringing real-time security oversight to AI agents](#item-tech-news-5) ⭐️ 8.0/10
6. [Samba patches critical anonymous memory-disclosure vulnerability](#item-tech-news-6) ⭐️ 8.0/10
7. [UK Tax Authority Reportedly Lost 8.5 Million Records After Patch Delay](#item-tech-news-7) ⭐️ 7.0/10
8. [Apple Patches Suspected In-the-Wild iPhone Zero-Day](#item-tech-news-8) ⭐️ 7.0/10
9. [Ivanti Takes ITSM Cloud Offline After Credential Attack](#item-tech-news-9) ⭐️ 7.0/10
10. [Qubot Adds Between-Request Learning Loops](#item-tech-news-10) ⭐️ 7.0/10
11. [AI in Science: Progress, Limits, and Existential Questions](#item-tech-news-11) ⭐️ 7.0/10
12. [ChatGPT for Financial Services Adds GPT-6.3 Astra Tools](#item-tech-news-12) ⭐️ 7.0/10
13. [Using OpenTelemetry Traces in Datasette to fix slow SQL \(Datasette Advent Day 22\)](#item-tech-news-13) ⭐️ 6.0/10
14. [datasette-export-database 0.3a3 fixes filename code-execution flaw](#item-tech-news-14) ⭐️ 6.0/10
15. [NASA Plans Emergency Spacewalks to Repair ISS Cooling](#item-tech-news-15) ⭐️ 6.0/10
16. [OpenAI Requires Safety Cases for Inference Research](#item-tech-news-16) ⭐️ 6.0/10
17. [Epic Games Restricts Generative AI Training](#item-tech-news-17) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SGLang v1.0.1 Expands Model and Hardware Support](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

SGLang v1.0.1, comprising 2,256 pull requests from 485 contributors, adds cookbook-backed support for Qwen4-35B-A3B, Mistral-Large-4, Inkling-2, Tencent Hy4, Amazon Ergo, Step-5-Preview, GigaChat4, Ling-3.2, and NVIDIA Nemotron 3.5 models, as well as diffusion and VLA workloads such as Vidu S3, MAGI-2-preview, Ideogram 4.6, and Motubrain 2.0. The new \`--training-free-loop\` option repeats a model&\#x27;s middle layers during inference without retraining; on gpt-oss-20b at low reasoning effort, it raised the AIME 2025 score by 7.6 points while using about 40% more reasoning tokens. Other reported gains include roughly 12% faster Kimi-K3.1 prefill on GB300 with \`--shared-experts-dwdp-size\`, about twice as fast DeepSeek-V4.1-Flash prefill on AMD MI355X for 128K-token prompts, and 11% to 19% higher GLM-5.3 throughput on 8x B200 for 8K-token prompts. NVFP4 online quantization can now serve dense BF16 or FP8 checkpoints without conversion, with Qwen3.6-27B decoding 1.8 times faster on one B300 while using 19 GB instead of 51 GB; the release also adds direct loading of community GGUF and ComfyUI FP8 image and video files. Upgrades require PyTorch 2.15 with CUDA 13.4 and the specified extra index, while Docker images are now separated by platform and release or nightly channel, requiring existing deployment commands to be updated.

github · Fridge003 · Dec 22, 05:08

**「Background」** SGLang is an open-source serving framework for large language and multimodal models; version 1.0.1 expands coverage across autoregressive models, reranking, diffusion, and vision-language-action workloads. Its optimizations address core inference mechanics such as speculative decoding, prefill and decode, mixture-of-experts execution, and KV-cache capacity, with this release requiring PyTorch 2.15 for CUDA 13.4.

**「Impact」** SGLang v1.0.1 expands model coverage and can reduce inference cost for users on supported hardware, including 1.8× faster Qwen3.6-27B decoding and 19 GB rather than 51 GB of memory on one B300 through online NVFP4 quantization. Upgrading requires PyTorch 2.15 with CUDA 13.4, and Docker users must adopt the new platform-specific repositories and tags.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/sgl-project/sglang">GitHub - sgl - project / sglang : SGLang is a high-performance serving...</a></li>

</ul>
</details>

**Tags**: `#SGLang`, `#LLM inference`, `#Multimodal models`, `#Model support`, `#Open source`

---

<a id="item-tech-news-2"></a>
### [SpaceX Catches Starship on Flight 16](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 8.0/10

SpaceX’s Starship Flight 16, covered on Dec. 21–22, 2026, culminated in a reported successful catch of Starship by the launch tower, apparently completing recovery of the full orbital launcher after launch. The achievement matters because routinely recovering and reusing the booster and upper stage could eliminate much of the hardware replacement required for orbital missions, a key requirement for fully reusable launch. However, the supplied material does not establish vehicle health, refurbishment requirements, turnaround time, reliability, or a subsequent reflight, so it does not yet demonstrate airline-like reuse. Claims about sharply lower launch costs therefore remain potential rather than proven.

hackernews · iamronaldo · Dec 22, 19:46 · [Discussion](https://news.ycombinator.com/item?id=51012156)

**「Background」** Starship is SpaceX’s two-stage orbital launch system, pairing a Super Heavy booster with a Ship upper stage; full reusability requires recovering both stages rather than discarding them after launch. Before Flight 16, SpaceX had demonstrated individual stage recovery, but the December 21, 2026 flight was the first to recover an entire orbital launch vehicle through its double catch.

**「Celebration and Cost Analysis」** Commenters celebrated the catch as a historic aerospace milestone, drawing comparisons with the Wright brothers and recalling that Apollo-era navigation director Brooks Moore had considered the first Falcon 9 landing remarkable. One estimate put methane-and-oxygen propellant alone at about $1 million for roughly 60,000 kg to low Earth orbit, or $17 per kilogram, while stressing that hardware, refurbishment, reliability, and propellant production still determine the real launch price; others recalled early skepticism about Starship’s unconventional design and the cautionary history of the Soviet N1.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/List_of_Starship_launches">List of Starship launches - Wikipedia</a></li>
<li><a href="https://www.space.com/space-exploration/launches-spacecraft/spacex-starship-flight-16-ship-landing-holy-grail-of-rocketry-success">SpaceX achieves &#x27;holy grail of rocketry&#x27; with back -to- back Starship ...</a></li>

</ul>
</details>

**Tags**: `#SpaceX`, `#Starship`, `#reusable launch`, `#aerospace hardware`, `#space systems`

---

<a id="item-tech-news-3"></a>
### [Dirty Wrap flaw lets local users gain Linux root](https://arstechnica.com/gadgets/2026/12/dirty-wrap-is-the-latest-in-a-string-of-linux-kernel-vulnerabilities/) ⭐️ 8.0/10

Security researchers disclosed Dirty Wrap \(CVE-2026-145930\) on December 16, 2026, describing a high-severity Linux kernel vulnerability that has existed since 2018 and can let unprivileged local users gain root access within seconds. The flaw stems from an error in kTLS interaction with the page cache, allowing applications to modify cached file data without write permission while the original file on disk remains unchanged and may evade on-disk integrity checks. Exploitation requires an existing foothold with local code execution and is not a standalone remote exploit, although researchers confirmed that it worked across Debian, Fedora, RHEL, SUSE, and Amazon Linux. Patches are available for many affected systems, but some kernel versions remain vulnerable, including many Ubuntu installations, and mitigations for the related Copy Fail and Dirty Frag vulnerabilities do not protect against Dirty Wrap.

rss · Ars Technica · Dec 22, 20:30

**「Background」** Linux kernel Transport Layer Security \(kTLS\) lets applications offload TLS encryption work to the kernel, while the page cache keeps file contents in memory so they need not be reread from storage. Dirty Wrap arises because kTLS can reference cached file data in a way that permits an unprivileged process to modify a file&\#x27;s cached contents despite lacking write permission, so other programs may consume altered data while the on-disk file and routine integrity checks still look unchanged. The flaw has existed since Linux kernel 4.20, released in 2018, and belongs to a series of page-cache-related kernel vulnerabilities—including Copy Fail and Dirty Frag—whose existing mitigations do not prevent this exploit.

**「Operational impact」** Linux administrators should treat unpatched systems as vulnerable to rapid privilege escalation because any user with local code execution could use Dirty Wrap to obtain root; fixes shipped for all supported stable kernel branches on December 14, 2026, so affected deployments should update and reboot promptly. Public exploit code increases the urgency, although no attacks were reported and the flaw cannot be exploited remotely on its own.

<details><summary>References</summary>
<ul>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261217/cve-2026-145930-dirty-wrap-linux-ktls-page-cache-write-leads-to-privilege-escalation">CVE - 2026 - 145930 : &quot; Dirty Wrap &quot; — Linux kTLS Page - Cache Write...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/16/3">oss-security - CVE - 2026 - 145930 &quot; Dirty Wrap &quot;: Linux privilege ...</a></li>
<li><a href="https://threatdefence.com/article/dirty-wrap-cve-2026-145930-linux-kernel-tls-patching-hunting">Dirty Wrap CVE-2026-145930: Linux Kernel Patching and Hunting</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/16/3">oss-security - CVE-2026-145930 &quot;Dirty Wrap&quot;: Linux privilege ...</a></li>
<li><a href="https://almalinux.org/blog/2026-12-17-dirtywrap-cve-2026-145930/">Dirty Wrap (CVE-2026-145930): Patched kernels released</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#privilege escalation`, `#vulnerability disclosure`, `#cybersecurity`

---

<a id="item-tech-news-4"></a>
### [Congress just made it a lot harder for Trump to keep his trade truce with China](https://arstechnica.com/tech-policy/2026/12/congress-just-made-it-a-lot-harder-for-trump-to-keep-his-trade-truce-with-china/) ⭐️ 8.0/10

A sweeping House-approved package would require licenses for advanced AI-chip exports to China, potentially undermining the administration&\#x27;s trade truce.

rss · Ars Technica · Dec 22, 17:20

**Tags**: `#AI chips`, `#export controls`, `#US-China trade`, `#semiconductor policy`, `#hardware supply chains`

---

<a id="item-tech-news-5"></a>
### [Bringing real-time security oversight to AI agents](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/) ⭐️ 8.0/10

Google DeepMind announces an early assessment and technical white paper for a security oversight agent designed to detect and constrain malicious actions by AI agents.

rss · DeepMind Blog · Dec 22, 14:02

**Tags**: `#AI agent security`, `#prompt injection`, `#runtime monitoring`, `#access control`, `#Google DeepMind`

---

<a id="item-tech-news-6"></a>
### [Samba patches critical anonymous memory-disclosure vulnerability](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba releases 4.25.4, 4.24.11, and 4.23.15 to fix CVE-2026-125632, a critical CVSS 9.8 vulnerability affecting Samba 3.4.0 and later. According to the advisory, an unauthenticated attacker can read up to 8 KiB of server memory per request, exposing password hashes and potentially enabling a domain-controller takeover. Updating Samba fixes the vulnerability but does not invalidate credentials that may already have been exposed, so administrators who suspect an attack must change affected passwords. Setting &quot;restrict anonymous = 2&quot; blocks the anonymous attack path only and does not replace applying the update.

telegram · zaihuapd · Dec 22, 06:31

**「Background」** The svcctl interface is an RPC service used to perform Windows-style service-control operations on a Samba server. Here, a heap-memory disclosure means that an unauthenticated request can make the service return up to 8 KiB of server process memory, potentially exposing sensitive material through a path separate from normal account authentication.

**「Required administrator response」** Samba administrators, particularly those operating domain controllers, must upgrade to one of the three fixed releases and rotate potentially exposed passwords because stolen credentials may remain valid after patching.

<details><summary>References</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>

</ul>
</details>

**Tags**: `#Samba`, `#网络安全`, `#漏洞修复`, `#身份认证`

---

<a id="item-tech-news-7"></a>
### [UK Tax Authority Reportedly Lost 8.5 Million Records After Patch Delay](https://www.theregister.com/public-sector/2026/12/22/uk-tax-collector-gambled-on-delaying-6-year-old-patch-and-lost-85m-customer-records/5317960) ⭐️ 7.0/10

A UK tax authority reportedly deferred a security patch for six years during a system migration, reasoning that it could wait for the replacement system. The authority subsequently lost 8.5 million customer records, making the decision a significant public-sector security and IT-governance failure. The supplied report excerpt does not identify the affected records, technical root cause, or whether the patch delay directly caused the loss or the vulnerability was exploited, leaving important details unresolved.

rss · The Register · Dec 22, 12:32

**「Background」** Her Majesty’s Revenue and Customs \(HMRC\) is the UK tax collector. Large system migrations can require integrating decades of legacy data while protecting millions of sensitive records, creating pressure to postpone maintenance on the outgoing system until its replacement is ready.

**「Impact」** The breach exposed names, addresses, and HMRC call-centre contact histories for 8.5 million taxpayers, with one record also containing a date of birth, sex, telephone numbers, and National Insurance number, creating identity-theft and targeted-phishing risks. Although no tax accounts were accessed, affected taxpayers were not notified, leaving them without an official warning that their personal data had been stolen.

<details><summary>References</summary>
<ul>
<li><a href="https://crminsight.org/uk-tax-deal-delays-3-billion-crm-contract">UK Tax Deal Delays $3B CRM Contract</a></li>
<li><a href="https://www.theregister.com/off-prem/2019/09/25/hmrc-slaps-getronics-with-winding-up-petition-itll-be-sorted-out-today-blurts-tech-services-firm/663257">HMRC slaps Getronics with winding-up petition: It&#x27;ll be sorted out today...</a></li>
<li><a href="https://www.theguardian.com/politics/2026/dec/22/hmrc-taxpayers-hack-stole-data-tax-office">HMRC failed to tell 8.5m taxpayers that hackers stole their data</a></li>
<li><a href="https://www.theregister.com/public-sector/2026/12/22/uk-tax-collector-gambled-on-delaying-6-year-old-patch-and-lost-85m-customer-records/5317960">UK tax collector gambled on delaying 6-year-old patch – and ...</a></li>
<li><a href="https://www.yahoo.com/news/world/articles/british-tax-agency-hacked-8-170730101.html?fr=sycsrp_catchall">British Tax Agency Hacked, 8.5 Million People Never Told ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#patch management`, `#data loss`, `#public-sector IT`, `#system migration`

---

<a id="item-tech-news-8"></a>
### [Apple Patches Suspected In-the-Wild iPhone Zero-Day](https://www.theregister.com/security/2026/12/22/apple-wraps-up-another-iphone-zero-day-just-in-time-for-christmas/5318126) ⭐️ 7.0/10

Apple has patched another suspected in-the-wild iPhone zero-day, with the discovery credited to researchers at OpenAI and Citizen Lab. The fix landed just ahead of Christmas, according to The Register&\#x27;s report published on December 22, 2026. Separately, a publicly disclosed iOS sandbox escape reportedly still has no sign of a fix, leaving that second issue unresolved. The available reporting does not specify which iOS versions are affected, the technical root cause of either issue, or whether the unpatched sandbox escape is related to the patched zero-day, and the zero-day&\#x27;s exploitation status is described as suspected rather than confirmed.

rss · The Register · Dec 22, 12:18

**「Background」** A zero-day is a vulnerability exploited before the vendor provides a patch, and “in the wild” indicates real-world targeting rather than exploitation only in a research environment. Here, OpenAI and Citizen Lab reported the MobileBackup flaw CVE-2026-145459, which Apple patched in iOS 27.3.1. A separate sandbox escape—meaning code breaking out of iOS&\#x27;s restricted process environment—had been publicly disclosed but apparently remained unpatched at publication.

**「User exposure」** iPhone and iPad users should install Apple&\#x27;s newly released iOS and iPadOS updates promptly to address the vulnerability Apple says may have been exploited in sophisticated attacks. Devices exposed to the separately disclosed sandbox escape remain at risk until Apple issues a patch.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theregister.com/security/2026/12/22/apple-wraps-up-another-iphone-zero-day-just-in-time-for-christmas/5318126">Apple wraps up another iPhone zero-day just in time for Christmas</a></li>
<li><a href="https://cyberscoop.com/apple-patches-ios-27-3-1-zero-day-cve-2026-145459-mobilebackup/">Apple patches iPhone flaws, including one suspected in ...</a></li>
<li><a href="https://securityaffairs.com/206148/hacking/apple-fixes-exploited-iphone-zero-day-and-serious-tls-security-flaw.html">Apple Fixes an iPhone Zero-Day and a TLS Bug That May Date ...</a></li>
<li><a href="https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html">Apple Patches iPhone Zero - Day Vulnerability Suspected of...</a></li>

</ul>
</details>

**Tags**: `#iOS Security`, `#Zero-Day`, `#Sandbox Escape`, `#Exploit Analysis`, `#OpenAI`

---

<a id="item-tech-news-9"></a>
### [Ivanti Takes ITSM Cloud Offline After Credential Attack](https://www.theregister.com/security/2026/12/22/ivanti-down-and-out-pulls-it-service-management-cloud-offline-after-ai-powered-attack/5318108) ⭐️ 7.0/10

The Register reported on December 22, 2026, that Ivanti took its IT service management \(ITSM\) cloud offline after stolen application credentials were used to penetrate customers’ Microsoft environments. Ivanti provided no timeline for restoring the service, leaving affected organizations without a stated schedule for regaining access to the hosted ITSM platform. The headline characterizes the attack as AI-powered, but the supplied excerpt provides no technical details or corroboration explaining how AI was involved. The available account also does not identify the compromised applications, scope the customer impact, or describe Ivanti’s remediation steps.

rss · The Register · Dec 22, 11:26

**「Background」** Ivanti’s cloud-hosted IT Service Management \(ITSM\) service supports workflows such as service-desk requests and IT resource management. In this incident, attackers reportedly accessed a database of credentials that customers had shared with the platform, then used stolen application credentials to penetrate customers’ Microsoft environments. Although some reporting characterizes the intrusion as AI-powered, the cited customer-advisory details do not explain how AI was used, leaving credential theft and abuse—not a demonstrated exploit of Ivanti software—as the established mechanism.

**「Operational impact」** Organizations using Ivanti’s cloud ITSM platform face disrupted service and potential follow-on compromise through exposed shared credentials in their Microsoft environments, with no announced restoration timeline.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html">Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen ...</a></li>
<li><a href="https://europacircuit.com/future/ivanti-shuts-helpdesk-platform-after-ai-powered-artex-attack-incident-response-firms-overwhelmed">Ivanti shuts helpdesk platform after AI-powered ARTEX attack...</a></li>
<li><a href="https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html">Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#credential-theft`, `#IT-service-management`, `#Microsoft-environments`, `#AI-enhanced-attack`

---

<a id="item-tech-news-10"></a>
### [Qubot Adds Between-Request Learning Loops](https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/) ⭐️ 7.0/10

GitHub says its Copilot-powered data-warehouse analytics agent, Qubot, now uses two automated learning loops that run between user requests. A nightly job filters and fingerprints successful human-authored queries, ranks them by adoption, recency, analytical richness, and cost, applies diversity limits, and adds intent descriptions to a searchable, daily partitioned library; with this library enabled, accuracy on hard questions in offline testing rose by about 20 percentage points without a meaningful response-time increase. A weekly Copilot automation reviews repository-specific session logs for recurring errors, corrections, missing instructions, and catalog gaps, then opens a pull request proposing changes to Qubot&\#x27;s skills, agent instructions, or data catalog. GitHub has merged a steady stream of these fixes, including corrections for a stale table path and KQL guidance that assumed column types were consistent across databases. The company presents the system as an initial step toward a self-improving agent, but the first-party account does not provide enough implementation or evaluation detail to assess its robustness beyond the reported offline tests.

rss · GitHub Blog · Dec 22, 16:00

**「Background」** Qubot answers questions about GitHub&\#x27;s internal data warehouse through Copilot Cloud Agent sessions triggered in a GitHub repository. Its earlier curated context layer helped it answer questions more accurately and three times faster in experiments, but additional knowledge was embedded in employees&\#x27; query histories and Qubot&\#x27;s own session logs, which were too large and noisy to search fully during every request.

**「Impact」** For GitHub employees using Qubot, the nightly library makes recurring analytical patterns available at request time, while reviewed and merged weekly fixes can prevent recurring catalog and guidance failures. The clearest measured result is the roughly 20-percentage-point accuracy gain on hard offline test questions; GitHub did not quantify the production impact.

**Tags**: `#AI agents`, `#GitHub Copilot`, `#data analytics`, `#continual learning`, `#enterprise AI`

---

<a id="item-tech-news-11"></a>
### [AI in Science: Progress, Limits, and Existential Questions](https://www.technologyreview.com/2026/12/22/1151371/ai-science-5-existential-questions-answered/) ⭐️ 7.0/10

AI systems are already moving from research tools into autonomous or semi-autonomous scientific roles, but evidence suggests they do not yet understand science broadly enough to replace researchers. Ross King’s Adam generated and physically tested 19 yeast-genetics hypotheses, 12 of them previously unposed; two decades later, King says AI still lacks “the big picture,” although he predicts his Nobel Turing Challenge will produce Nobel-level science before 2040. AI can also generate results humans cannot readily interpret: Krenn’s Urania used 1.5 million CPU hours to find LIGO configurations that could expand the observable volume by 50-fold, yet the team could not explain why they worked. The article frames the near future as collaboration rather than full replacement—FutureHouse’s Robin and Google’s Co-Scientist let AI propose hypotheses or experiments while humans execute or guide them—but warns that 75% of surveyed doctoral students reported greater efficiency and 65% feared weakened critical-thinking, research, and writing skills, raising concerns about training junior scientists and narrowing collective research.

rss · MIT Technology Review · Dec 22, 10:00

**「From Adam to AI Scientists」** Automated science has a long precedent: in the mid-2000s, Ross King’s robot Adam used AI to generate and physically test yeast-genetics hypotheses, including 12 that had not previously been proposed. Two decades later, systems such as FutureHouse’s Robin and Google’s Co-Scientist can formulate hypotheses and design experiments, while the Nobel Turing Challenge seeks an AI capable of producing Nobel-level science; King says current systems still lack a human-like grasp of the “big picture.” This transition has prompted James Evans and Eamon Duede to describe a possible “Science After Science,” in which machines may advance faster than human scientists can keep up with.

**「Impact」** AI adoption can increase individual scientists’ output, citations, and career progression while reducing collaboration and narrowing the collective range of research topics; one study reported 22% lower engagement with colleagues and nearly 5% less research scope. For laboratories and early-career researchers, the practical consequence is that efficiency gains should not replace mentorship, hands-on training, and independent inquiry, or the field risks weaker scientific judgment and fewer intellectual cross-currents.

<details><summary>References</summary>
<ul>
<li><a href="https://www.technologyreview.com/2026/12/22/1151371/ai-science-5-existential-questions-answered/">AI in science: 5 existential questions, answered | MIT ...</a></li>
<li><a href="https://www.incisornews.tech/article/ai-in-science-5-existential-questions-answered-as-international-observers-react">AI in Science: 5 Existential Questions, Answered as ...</a></li>
<li><a href="https://www.nature.com/articles/s41586-025-09922-y">Artificial intelligence tools expand scientists’ impact but ...</a></li>
<li><a href="https://www.nature.com/articles/s41586-025-09922-y.pdf">Artificial intelligence tools expand scientists impact but ...</a></li>

</ul>
</details>

**Tags**: `#AI for Science`, `#Scientific Discovery`, `#Research Automation`, `#Human-AI Collaboration`

---

<a id="item-tech-news-12"></a>
### [ChatGPT for Financial Services Adds GPT-6.3 Astra Tools](https://openai.com/index/chatgpt-financial-services-updates) ⭐️ 7.0/10

OpenAI updated ChatGPT for Financial Services with GPT‑6.3 Astra, a new financial-search index, Company Screeners, email-based term-sheet comparisons, cross-application Office workflows, Earnings Calls &amp; Live Events, LSEG I/B/E/S consensus estimates, and Grata Intelligence private-company data. On 56 internal investment-banking tasks, GPT‑6.3 Astra averaged 50.9%, compared with 46.8% for Claude Fable 5.2, at approximately 70% lower cost per task; it also performed better with the updated index at all five tested reasoning-effort levels on the external FrontierFinance and Vals AI Finance Agent v2.1 benchmarks. The release expands integrations through a directory of more than 10,000 plugins, Datasite&\#x27;s MCP connection, planned access to S&amp;P Global, MSCI, and Moody’s data, and supported model hosting through Amazon Bedrock, Microsoft Foundry on Azure, and Google Cloud. OpenAI says business data is encrypted in transit and at rest and is not used to train its models by default, but the supplied announcement does not provide broad pricing, availability, or rollout details.

rss · OpenAI News · Dec 22, 19:00

**「Financial Analysis Context」** Financial research often requires reconciling information across filings, footnotes, earnings transcripts, market estimates, and private-company records rather than relying on one document. This update follows OpenAI&\#x27;s earlier-this-month release of GPT‑6.3 Astra and extends ChatGPT for Financial Services&\#x27; existing integrations with Daloopa, PitchBook Data Essential Feed, LSEG News, Quartr, Crunchbase, Nasdaq, FMP, and Fiscal.ai.

**「Practical Effect」** Financial institutions and investment teams gain a more integrated workflow for screening companies, analyzing documents, comparing market expectations, and continuing research across email, Excel, Word, and PowerPoint, while administrators retain controls over apps, roles, workspaces, retention, and supported inference locations. Institutions will still need to confirm pricing, eligibility, regional availability, and access requirements before deployment.

**Tags**: `#OpenAI`, `#financial-services-AI`, `#enterprise-AI`, `#financial-data`

---

<a id="item-tech-news-13"></a>
### [Using OpenTelemetry Traces in Datasette to fix slow SQL \(Datasette Advent Day 22\)](https://simonwillison.net/2026/Dec/22/opentelemetry-traces/) ⭐️ 6.0/10

This Datasette Advent video demonstrates how OpenTelemetry tracing and companion plugins can identify and fix slow SQL in a dashboard containing 7 million flights.

rss · Simon Willison · Dec 22, 23:58

**Tags**: `#OpenTelemetry`, `#Datasette`, `#SQL performance`, `#observability`, `#database indexing`

---

<a id="item-tech-news-14"></a>
### [datasette-export-database 0.3a3 fixes filename code-execution flaw](https://simonwillison.net/2026/Dec/22/datasette-export-database/) ⭐️ 6.0/10

datasette-export-database 0.3a3 fixes a security vulnerability in which exporting a database with a malicious filename could trigger code execution. The issue was spotted by Claude Opus 5.6 while Simon Willison was integrating the plugin into another project. The release note does not provide a CVE, affected-version range, exploit prerequisites, or details about the underlying flaw.

rss · Simon Willison · Dec 22, 23:57

**「Background」** datasette-export-database is a plugin that adds database-export functionality to Datasette. Version 0.3a3 is an alpha release that addresses unsafe handling of database filenames during export, but the note does not explain how the code-execution path worked.

**「Impact」** Users of the plugin should upgrade to 0.3a3 before exporting databases with filenames that may be attacker-controlled, because the vulnerable behavior could turn malicious filename handling into code execution. The release note does not identify affected versions or the conditions required for exploitation.

**Tags**: `#security vulnerability`, `#code execution`, `#datasette-export-database`, `#plugin release`

---

<a id="item-tech-news-15"></a>
### [NASA Plans Emergency Spacewalks to Repair ISS Cooling](https://arstechnica.com/space/2026/12/nasa-schedules-emergency-spacewalks-for-space-station-due-to-thermal-issue/) ⭐️ 6.0/10

NASA plans two, and possibly three, emergency spacewalks over the next week to restore the International Space Station’s failed Loop B thermal-control system. Loop B stopped unexpectedly on Monday, but Loop A remains operational, keeping the station and its crew safe in a diminished configuration that could potentially last for weeks or months if the supported systems continue functioning. NASA documents that loss of heat removal could overheat electrical-distribution equipment and trigger cascading power failures if the remaining loop or redundant equipment it cools fails. Repairs are not quick: comparable pump-module failures in 2010 and 2013 each required a series of spacewalks completed within 16 days, and the refrigerator-sized modules weigh 780 pounds \(354 kg\); NASA has not confirmed how many spare modules are available.

rss · Ars Technica · Dec 22, 23:14

**「Background」** The ISS relies on two external ammonia cooling loops to remove heat and regulate the station’s temperature. Each pump module contains a pump, flow-control valve, accumulator, and other equipment, and spare modules were pre-positioned outside the station before the Space Shuttle was retired.

**「Impact」** The ISS is operating with reduced cooling redundancy, so its continued viability depends on Loop A and the systems it supports remaining functional while spacewalk crews restore Loop B.

**Tags**: `#International Space Station`, `#thermal control`, `#spacewalks`, `#NASA`, `#critical infrastructure`

---

<a id="item-tech-news-16"></a>
### [OpenAI Requires Safety Cases for Inference Research](https://openai.com/index/openai-safety-cases-update) ⭐️ 6.0/10

OpenAI says every research job involving inference must now be covered by an approved safety case before it can run, with its Control Room system automatically enforcing the requirement across the research infrastructure. Each case assesses model-checkpoint alignment, containment against model egress, and monitoring for undesired behavior, supported by red-teaming, evaluations, and other due diligence and reviewed by research, safety, and security leaders, including the Safety Advisory Group and Safety and Security Committee for frontier runs. The process has slowed research because new-case reviews can take weeks; OpenAI’s internal deployment review for GPT-6.2 Astra took several weeks and resulted in additional safeguards. After a Navier–Stokes result involving on the order of 10,000 agents, OpenAI paused further work with fleets of that model from September 10 to October 20, then resumed with 64 concurrent agents and raised the limit to 2,048 on October 28 under stricter monitoring. OpenAI also published a redacted safety case for its unreleased Internal Model 2 frontier reinforcement-learning run, covering dataset audits, exclusion of chain-of-thought and monitor outputs from direct reward or penalty training, 24-hour review of flagged training environments, and a separate safety case for employee access through Codex, while noting that the underlying safeguard science remains under development.

rss · OpenAI News · Dec 22, 12:00

**「Background」** A safety case is a structured, evidence-backed argument that a proposed model workload’s alignment, containment, and monitoring safeguards are adequate, reviewed before work begins; OpenAI says the approach borrows from safety-critical engineering. OpenAI’s September rollout made safety cases part of training, evaluation, and deployment decisions, while Control Room serves as the central registry and enforcement point for research workloads. A published redacted case for Internal Model 2 illustrates how research, alignment, security, and governance teams document risks, safeguards, stop criteria, and review conditions.

**「Impact on AI research execution」** OpenAI researchers must now obtain an approved safety case—automatically enforced through Control Room—before any inference-related research job can run, so new workloads can face review delays or pauses while alignment, containment, and monitoring safeguards are assessed.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/openai-safety-cases-update/">An update on OpenAI’s approach to safety cases</a></li>
<li><a href="https://openai.com/index/control-room/">Control Room: A central system to track and stop model ...</a></li>
<li><a href="https://cdn.openai.com/pdf/b3c67671-2ae4-4106-bb8d-2ede5fc5b389/im2-reinforcement-learning-safety-case.pdf">Internal Model 2 Reinforcement Learning Safety Case</a></li>
<li><a href="https://openai.com/index/openai-safety-cases-update/">An update on OpenAI ’s approach to safety cases | OpenAI</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI governance`, `#AI infrastructure`, `#OpenAI`

---

<a id="item-tech-news-17"></a>
### [Epic Games Restricts Generative AI Training](https://news.google.com/rss/articles/CBMingFBVV95cUxQYU5Zam9UbDZsX05icTk4Qmdra2lPRmVjQWY2X1dBNHFHTWtkWmpkTFNvb1RFYUFZZll6Z3F1X1hGRU1qZnFkQ0tzdkxaN1FKeVB2UjZiZWRiZkJwNUlVSGFLbGlrckNMMV9BMjVKQXVadmVFdkY3SmVnUHhLa3FtanV6TXpiOFZSSHk2V3dPMWVMZ1lTNGRsTWV0LUlhdw?oc=5) ⭐️ 6.0/10

Epic Games has reportedly updated its terms to prohibit using its products as training data for generative AI systems. The change places an explicit policy restriction on developers and AI companies seeking to train models with material from Epic’s products. The available report does not identify the affected products, provide the exact wording, explain Epic’s rationale, or describe how the restriction will be enforced. Its practical scope and compliance implications therefore remain unclear.

google\_news · 80 Level · Dec 22, 09:16

**「Background」** Epic Games’ revised terms reportedly prohibit using its games’ code and content as training input for generative-AI programs, including prompt-based use when the model trains on submitted input. The restriction is notable because Epic has publicly supported generative AI in game development, drawing a distinction between employing AI tools and using Epic-owned assets to train models.

**「Impact on AI training」** Epic&\#x27;s revised terms mean developers and players cannot use code or content extracted from licensed Epic games—such as Fortnite and Fall Guys—as training input for generative-AI programs, reducing the legal availability of those assets for model development.

<details><summary>References</summary>
<ul>
<li><a href="https://www.polygon.com/epic-games-terms-of-service-update-ai-training/">Epic Games Set to Ban AI Training on Its Products in Ironic Twist</a></li>
<li><a href="https://www.eurogamer.net/epic-games-update-terms-of-service-no-ai-training">&quot;You&#x27;re reading more into this than is there&quot; - Epic prohibits ge...</a></li>
<li><a href="https://www.youtube.com/watch?v=-z29P1cyxLE">Epic Games Bans Users From Training AI on Its Games ... - YouTube</a></li>
<li><a href="https://www.engadget.com/2353369/epic-games-bans-the-use-of-its-game-code-and-content-for-ai-training/">Epic Games bans the use of its game code and content for AI ...</a></li>
<li><a href="https://www.pcmag.com/news/epic-games-updates-terms-to-curb-ai-training-on-its-game-data">Epic Games Updates Terms to Curb AI Training on Its Game Data</a></li>

</ul>
</details>

**Tags**: `#generative AI`, `#Epic Games`, `#game development`, `#AI policy`

---