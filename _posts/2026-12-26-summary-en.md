---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 55 items, 8 important content pieces were selected

---

**Technology News**
1. [vLLM v0.36.0 broadens models, hardware support, and inference optimizations](#item-tech-news-1) ⭐️ 8.0/10
2. [NixOS User Reports Backdoor Disguised as Update Service](#item-tech-news-2) ⭐️ 7.0/10
3. [Japan Digital Agency Warns of Possible Data Leak](#item-tech-news-3) ⭐️ 7.0/10
4. [How I Build and Release Datasette Plugins](#item-tech-news-4) ⭐️ 6.0/10
5. [A $120 Smoke Alarm With a $10 Sensor](#item-tech-news-5) ⭐️ 6.0/10
6. [Jensen Huang and Nvidia’s Founder-Myth Risks](#item-tech-news-6) ⭐️ 6.0/10
7. [BluMorpho trackers reveal insect movements](#item-tech-news-7) ⭐️ 6.0/10
8. [Trump Reportedly Will Sign AI Chip Control Bill Despite Reservations—As Congress Plans Much More Action - Forbes Middle East](#item-tech-news-8) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 broadens models, hardware support, and inference optimizations](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 includes 1,055 commits from 427 contributors, including 107 newcomers, and broadens both supported models and accelerator-specific inference paths. Model additions include Qwen4 MoE across NVIDIA, AMD ROCm, and Intel XPU, Amazon-FMR Ergo on NVIDIA and MI350X/MI355X, Molmo3 multimodal support, Cohere Transcribe 2.0 and Sirocco-ASR-v1, and SigLIP2 NaFlex embeddings, alongside several reasoning, decision, and omni models. The engine adds native FP8-KV attention on Hopper SM90 through FlashAttention 4, an NVFP4 KV cache for full attention paired with FP8 for sliding-window layers, the CAKE FlashInfer backend, Intel XPU&\#x27;s \`XPU\_ATTN\` and Extensible KV Cache, and several speculative-decoding paths. For NVIDIA, the release notes report 11.8–12.0% end-to-end throughput gains for specialized GLM-5.3-Flash decoding, 4.2% for grouped CuTeDSL MoE, 1.1–3.4x for Humming WNA16 linear, and about 3x for an exact Triton top-k/top-p sampler; ROCm work includes FP8/NVFP4 decode paths and fused-kernel improvements, but these figures are workload-specific rather than universal speedups. The Rust frontend gains Anthropic \`/v1/messages\` and rendering routes, beam search, compressed request decoding, gRPC KV-cache event streaming, and a dry-run mode, while release artifacts target CUDA 13.2 with Python 3.14 by default, plus ROCm 10.1, XPU, and CPU; CUDA wheels use \`cp311-abi3\` for x86\_64 and arm64.

github · khluu · Dec 25, 10:21

**「Technical context」** vLLM is an open-source engine for serving large language models, with performance and memory use heavily dependent on its attention backends, KV-cache representation, speculative decoding, and hardware-specific kernels. The KV cache stores attention key and value states between generated tokens, so formats such as FP8 and NVFP4 can reduce memory pressure while different attention kernels and speculative drafts can affect latency and throughput.

**「Deployment impact」** Serving teams can evaluate the release through versioned PyPI wheels or Docker images with more model, precision, and backend choices, but adoption must match the CUDA 13.2, ROCm 10.1, Python, XPU, and CPU packaging matrix and should validate the reported gains on their own workloads.

**Tags**: `#vLLM`, `#LLM inference`, `#model serving`, `#KV cache`, `#GPU acceleration`

---

<a id="item-tech-news-2"></a>
### [NixOS User Reports Backdoor Disguised as Update Service](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

A NixOS user reports finding what they described as a Linux backdoor disguised as a Nix update service on their laptop. The available account does not establish how it was installed, whether it targeted official Nix channels, or whether NixOS or the Nix project was compromised. Commenters noted that a statically linked Go binary could run on other Linux distributions and suggested that malicious installation scripts or untrusted packages could have been the entry point. The supplied material does not confirm the malware’s scope, attribution, victim count, or any compromise of Nix infrastructure.

hackernews · aendruk · Dec 25, 14:59 · [Discussion](https://news.ycombinator.com/item?id=51050196)

**「Background」** NixOS is a Linux distribution centered on the Nix package manager, which conventionally installs packages into content-addressed paths under \`/nix/store\`. NixOS documents automatic upgrades through \`nixos-upgrade.timer\` and \`home-manager-auto-upgrade.timer\`; persistent timers can trigger their update service after a scheduled run was missed, including when the computer was powered off. This context matters because an unofficial program disguised as a Nix update service is not, by itself, evidence that NixOS or its official package channels were compromised.

**「Impact」** For affected NixOS machines, an unexpected user-level \`fwupd.service\` should be treated as a possible indicator of compromise: the reporter says the unit was the malicious program itself, was not in their Nix configuration, and should not normally run at user level \[tool-2-1\]. There is no evidence here that NixOS or its official channels were compromised, so the incident should not be attributed to the Nix ecosystem without further forensic evidence.

**「Community Discussion」** Participants questioned whether the incident was NixOS-specific and emphasized that a statically linked Go payload could affect any Linux system if introduced through a malicious script or package. Broader concern centered on unsafe curl-piped installation practices, the security of package ecosystems and agent proxies, and uncertainty about what ordinary users can trust, with QubesOS and GrapheneOS mentioned as possible but unverified alternatives.

<details><summary>References</summary>
<ul>
<li><a href="https://wiki.nixos.org/wiki/Automatic_system_upgrades">Automatic system upgrades - Official NixOS Wiki</a></li>
<li><a href="https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793">Found a backdoor on my NixOS laptop disguised as a &quot; nix - update ...&quot;</a></li>

</ul>
</details>

**Tags**: `#NixOS security`, `#Linux malware`, `#backdoor analysis`, `#software supply chain`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [Japan Digital Agency Warns of Possible Data Leak](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

Japan’s Digital Agency reported on December 25 that external unauthorized access affected the Mynaportal online application system and the one-stop service for establishing corporations. Personal information belonging to approximately 300,000 people, including names and addresses, may have been exposed; the potentially affected data also includes about 9,000 personal numbers and 11,000 account numbers. The agency detected the incident on December 19 and immediately suspended the affected services while investigating. No secondary damage has yet been confirmed, and the figures may change as the investigation continues, while the services are targeted for restoration as early as January.

telegram · zaihuapd · Dec 25, 09:10

**「Background」** Mynaportal is the Digital Agency’s online gateway for services associated with Japan’s My Number system, while its corporate-establishment one-stop service consolidates procedures for registering new legal entities. The incident involves systems that process sensitive government and financial identifiers, so the exposed data’s scope and any subsequent misuse remain important distinctions as the investigation continues.

**「Service disruption and exposure risk」** For roughly 300,000 people, the incident potentially exposed names and addresses, including about 9,000 personal numbers and 11,000 account numbers; the Digital Agency suspended Mynaportal-based electronic applications, corporate-establishment one-stop services, and related Social Insurance Tax and residence-procedure APIs while investigating. The scope remains preliminary, with affected services targeted to resume as early as January 2027 and no secondary harm confirmed.

<details><summary>References</summary>
<ul>
<li><a href="https://www.digital.go.jp/press/20261225_01">マイナポータルを利用した電子申請システム及び法人設立等ワンストッ...</a></li>
<li><a href="https://abe-legal.jp/ja/news/digital-agency-corporate-setup-one-stop-unauthorized-access-suspension-2026-12">マイナポータルの電子申請・法人設立ワンストップサービスが不正アク...</a></li>

</ul>
</details>

**Tags**: `#数据泄露`, `#网络安全`, `#数字政府`, `#日本`, `#Mynaportal`

---

<a id="item-tech-news-4"></a>
### [How I Build and Release Datasette Plugins](https://simonwillison.net/2026/Dec/25/building-datasette-plugins/) ⭐️ 6.0/10

Simon Willison shares his end-to-end workflow for building and shipping a Datasette plugin using the datasette-plugin cookiecutter template, GitHub Actions, and Claude Code. The tutorial builds datasette-sparklines, which transforms JSON arrays of numbers into small inline charts. The plugin is available on PyPI and can also be tried in Datasette Lite.

rss · Simon Willison · Dec 25, 11:31

**Tags**: `#Datasette`, `#Python packaging`, `#GitHub Actions`, `#Claude Code`, `#software release workflows`

---

<a id="item-tech-news-5"></a>
### [A $120 Smoke Alarm With a $10 Sensor](https://arstechnica.com/gadgets/2026/12/my-smoke-alarm-expired-like-a-carton-of-milk-your-holiday-gadgets-dont-have-to/) ⭐️ 6.0/10

A teardown of a Google Nest Protect found that only its carbon-monoxide sensor had reached the end of its life, while the processor, wireless radio, speaker, smoke chamber, battery tray, and plastic shell remained functional. Google says the sensor wears out and certification requirements force replacement of the entire device 10 years after manufacture, recommending a US$120 unit; although a potential replacement sensor cost less than $10, it was soldered directly to the main board and the author rightly avoided attempting a safety-critical repair. The case illustrates how component longevity and repairability can be limited even when most of a device is still usable, though it remains an anecdotal consumer-electronics story rather than an industry-wide finding. PIRG estimates that repairing devices when parts wear out could reduce household spending on electronics and appliances by 21.6%, or about $382 annually, while the author also repaired a microwave for $11.89 but found an electric toothbrush battery practically impossible to replace.

rss · Ars Technica · Dec 25, 11:00

**「Why Nest Protect expires」** Nest Protect’s carbon monoxide sensor has a limited lifespan, so the second-generation alarm is designed to chirp when that sensor expires or fails. To maintain certification, Google requires the entire unit to be replaced 10 years after manufacture, even if its processor, radio, speaker, and other electronics remain operational.

**「What the Nest Protect teardown means for owners」** For owners of a Google Nest Protect, the end of life of its carbon monoxide sensor forces a full-unit replacement at the recommended US$120 even though the processor, wireless radio, speaker, smoke chamber, battery tray and plastic shell all still work, discarding functional electronics over a component the author found for under $10. The author chose not to solder in the replacement sensor because modifying a life-safety device undermines its certification, so the cost barrier here is regulatory rather than purely technical, and PIRG&\#x27;s estimate that repairing instead of replacing worn-out devices would cut household spending on electronics and appliances by 21.6%, about $382 a year, indicates the broader economic stakes for consumers and for right-to-repair advocates.

<details><summary>References</summary>
<ul>
<li><a href="https://support.google.com/googlehome/answer/15731767?hl=en">Replace your Nest Protect after expiration - Google Help</a></li>
<li><a href="https://support.google.com/googlehome/answer/9249296?hl=en&amp;co=GENIE.Platform=Android">Learn when to replace your Nest Protect</a></li>

</ul>
</details>

**Tags**: `#right-to-repair`, `#consumer electronics`, `#hardware teardown`, `#sensor longevity`, `#Google Nest Protect`

---

<a id="item-tech-news-6"></a>
### [Jensen Huang and Nvidia’s Founder-Myth Risks](https://www.theverge.com/ai-artificial-intelligence/1057707/jensen-huang-founder-myth) ⭐️ 6.0/10

Elizabeth Lopatto argues that Nvidia’s decision to place co-founder Jensen Huang back in charge was a “transparently bad idea,” reflecting concern that a dominant founder can become a liability rather than an unqualified asset. The supplied excerpt says Huang wanted to return, signaled regret about resigning, and prevailed after people advocated for his comeback; it does not specify the timing, formal title, or mechanism of the leadership change. The article frames the episode as a critique of founder mythology and board governance, warning that concentrating strategic control around Huang may magnify the risks created by dependence on one leader. Because the item is commentary and the excerpt provides no technical benchmarks, product changes, financial data, or other concrete evidence, its conclusions should be read as an argument rather than a substantiated assessment of Nvidia’s AI strategy or performance.

rss · The Verge · Dec 25, 12:00

**「Why Huang returned to Nvidia」** Nvidia co-founder Jensen Huang’s return as chief executive in November 2026 revived the “founder myth,” the belief that a company’s original leader remains uniquely indispensable even after the business matures. Nvidia’s board unanimously reinstated Huang as CEO, president, and director after he signaled his willingness to return following his resignation. The episode raises the question of whether founder authority should remain concentrated in Huang or be delegated to a professional executive team.

**「Leadership and governance risk」** Nvidia’s return to founder-led control under Jensen Huang concentrates strategic authority in a leader whose management style has been linked to staff humiliation and past settlements, creating workplace-culture and governance risks for employees and partners. The available evidence does not establish measurable operational or product-level consequences, so these remain potential rather than demonstrated effects.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1057707/jensen-huang-founder-myth">Jensen Huang and the dark side of the founder myth - The Verge</a></li>
<li><a href="https://www.theverge.com/tech/1039937/nvidia-ceo-jensen-huang-reinstated">Jensen Huang is back as Nvidia’s CEO - The Verge</a></li>
<li><a href="https://www.nytimes.com/2026/11/20/technology/jensen-huang-nvidia-culture.html">How Jensen Huang Made Humiliation Routine at Nvidia - The New...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#Jensen Huang`, `#AI industry`, `#corporate leadership`, `#founder culture`

---

<a id="item-tech-news-7"></a>
### [BluMorpho trackers reveal insect movements](https://www.technologyreview.com/2026/12/25/1151688/tiny-trackers-unlocking-lives-insects/) ⭐️ 6.0/10

Researchers are building an “internet of insects” by attaching miniature BluMorpho transmitters to butterflies and bumblebees, allowing their movements to be reconstructed from phone-detected Bluetooth locations. The transmitter weighs less than a grain of rice and includes a small solar panel and two-inch antenna; the University of Florida is testing it on monarch migration while the US Fish and Wildlife Service tracks bumblebees near a restored Illinois prairie. Early observations include one bumblebee crossing the Mississippi River 30 times in four days and another traveling 14 miles in a day, while researchers say the tags generate thousands of animal locations where previously there were none. Deployment remains constrained by a $200 price per tag, reliance on nearby Bluetooth-enabled smartphones, and small fleets of 20 tags at UF and 18 at USFWS, but the resulting migration and foraging data could guide pollinator conservation.

rss · MIT Technology Review · Dec 25, 10:00

**「Background」** Researchers have long tracked large animals with radio collars and GPS tags, but those devices were too heavy and bulky for insects. Miniature Bluetooth-based trackers such as BluMorpho extend this approach by using nearby phones to record location data, creating a distributed network for monitoring butterfly and bumblebee movements.

**「Conservation impact」** For conservation teams at the University of Florida and the US Fish and Wildlife Service, BluMorpho tags provide thousands of location records that reveal previously undocumented movements—such as a bumblebee crossing the Mississippi River 30 times in four days—giving researchers concrete evidence to inform pollinator conservation. The benefit remains constrained by the $200 price per tag and dependence on nearby Bluetooth-enabled phones, which leave remote landscapes sparsely covered.

<details><summary>References</summary>
<ul>
<li><a href="https://www.technologyreview.com/2026/12/25/1151688/tiny-trackers-unlocking-lives-insects/">Tiny trackers are unlocking the lives of insects | MIT ...</a></li>
<li><a href="https://www.technologyreview.com/2026/12/25/1151688/tiny-trackers-unlocking-lives-insects/">Tiny trackers are unlocking the lives of insects | MIT ...</a></li>
<li><a href="https://karlobag.eu/en/technology/tiny-trackers-reveal-monarch-butterfly-migration-routes-and-show-how-far-bumbleb-10bcy/">Tiny trackers reveal butterfly and bumblebee migrations</a></li>
<li><a href="https://www.archyde.com/tiny-rice-grain-trackers-reveal-monarch-butterfly-migration-bumblebee/">Tiny Rice‑Grain Trackers Reveal Monarch Butterfly Migration ...</a></li>

</ul>
</details>

**Tags**: `#insect tracking`, `#Internet of Things`, `#conservation technology`, `#miniature hardware`

---

<a id="item-tech-news-8"></a>
### [Trump Reportedly Will Sign AI Chip Control Bill Despite Reservations—As Congress Plans Much More Action - Forbes Middle East](https://news.google.com/rss/articles/CBMikAJBVV95cUxOVUdfN1VxeVMxRWtqckRrU0VzZUpMMk5YVWhlRmo3dWhJbEpvRkwtcTNkaHZwMEVmVU1vSUtFLXBwRDFvZWpFVThVNGlSOVZlVlp0Z0hTQnluaEF2N2FTZ2Q2MDZqc3U1aE9hSE1sbTZ6THVsdDZjNlNBajdHd1l1OWw2NktPdEdYVWNmc3dnVEt1NkZYTlZvWHp4VmVVWDV5d1JQaWZ5b21ReU00bmw2TFg4VzJMOTF5STdfVHg5Ql9mcHlab0wweFl1cExtWGZOSUVvSHR5LUJVbEI0MW9xRXJ1Wk12aWdZNUpDRWJFTW1mVXJlMnJaSU85aHNkZmdPQUZyOEdveWhyMmUtZ2VOWA?oc=5) ⭐️ 6.0/10

Trump is reportedly set to sign an AI-chip control bill amid plans for further congressional action on semiconductor policy.

google\_news · Forbes Middle East · Dec 25, 11:11

**Tags**: `#AI chips`, `#export controls`, `#semiconductor policy`, `#US Congress`

---