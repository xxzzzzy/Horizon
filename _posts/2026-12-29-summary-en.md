---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 81 items, 14 important content pieces were selected

---

**Technology News**
1. [Major breach of Ansible&\#x27;s official registry](#item-tech-news-1) ⭐️ 8.0/10
2. [China’s First AI Law Draft Enters Initial Review](#item-tech-news-2) ⭐️ 8.0/10
3. [Cacti flaw enables unauthenticated admin creation under nginx](#item-tech-news-3) ⭐️ 8.0/10
4. [AI Reshaped Security in 2026](#item-tech-news-4) ⭐️ 7.0/10
5. [Trump lets China-focused AI chip export bill become law](#item-tech-news-5) ⭐️ 7.0/10
6. [Starlink Dishy RCE flaw patched rapidly](#item-tech-news-6) ⭐️ 7.0/10
7. [Neon Tetra Cells Emit Laser Light](#item-tech-news-7) ⭐️ 6.0/10
8. [Springer-Nature’s five-day outage blocks journal access](#item-tech-news-8) ⭐️ 6.0/10
9. [Delegating Gmail Inbox Chores to AI](#item-tech-news-9) ⭐️ 6.0/10
10. [AI Writing Challenges Trust in Publishing](#item-tech-news-10) ⭐️ 6.0/10
11. [The AI race to where?](#item-tech-news-11) ⭐️ 6.0/10
12. [Sony PlayStation Privacy Terms Expand AI Training Use](#item-tech-news-12) ⭐️ 6.0/10

**Technology Blog**
1. [Serving MAGI-2 Joint Video-Audio Diffusion on vLLM-Omni](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0 for Distributed, Reliable RL Training](#item-tech-blog-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Major breach of Ansible&\#x27;s official registry](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy was reportedly compromised, prompting users and organizations to verify downloaded collections and roles for malicious content.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**Tags**: `#supply-chain security`, `#Ansible`, `#malicious packages`, `#DevSecOps`

---

<a id="item-tech-news-2"></a>
### [China’s First AI Law Draft Enters Initial Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

On December 28, 2026, the draft Artificial Intelligence Law of the People’s Republic of China was submitted for its first review to the 26th meeting of the Standing Committee of the 14th National People’s Congress. The six-chapter, 81-article draft covers AI development, governance, and international cooperation while leaving room for sector-specific application rules. It requires balancing development and security through a coordination mechanism, a full-lifecycle safety-risk prevention system, and tiered, classified, dynamically adaptable regulation. The draft also specifies legal responsibility for failures to fulfill safety obligations and other conduct causing safety risks or serious consequences, but it remains a proposal without an implementation timetable or detailed article-level analysis.

telegram · zaihuapd · Dec 28, 08:18

**「Legislative Context」** China’s AI law is intended to be foundational, comprehensive legislation governing the country’s AI sector rather than a regulation limited to one application area. A first reading by the 14th National People’s Congress Standing Committee begins the legislative review process, meaning the proposal may still be revised before adoption; its framework balances development with safety while allowing for sector-specific implementation.

**「Potential Compliance Impact」** If enacted, organizations developing or deploying AI in China could face more consistent requirements for lifecycle risk controls, tiered and classified oversight, and safety-related liability, making AI governance and compliance planning more consequential. The proposal remains at initial review, however, so its final scope, implementation details, and effective date are not yet settled.

<details><summary>References</summary>
<ul>
<li><a href="https://cn.chinadaily.com.cn/a/202612/28/WS6b31f9c5e4b0e14252fd38fc.html">人 工 智 能 法 草 案 提请 全 国 人 大 常 委 会 会 议 初 次 审 议 - 中 国 日 报网</a></li>
<li><a href="https://news.cctv.com/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>
<li><a href="https://news.qq.com/rain/a/20261228A0906M00">人工智能法草案提请全国人大常委会初次审议 共6章81条构建分级分类治...</a></li>

</ul>
</details>

**Tags**: `#人工智能监管`, `#中国立法`, `#AI安全治理`, `#科技政策`

---

<a id="item-tech-news-3"></a>
### [Cacti flaw enables unauthenticated admin creation under nginx](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti versions 1.2.0 through 1.2.31 are affected by a reported critical vulnerability that can let an unauthenticated attacker create a permanent administrator account. The flaw occurs when an nginx configuration passes requests to PHP-FPM without first checking whether the requested file exists, and researchers have reproduced it in a laboratory with a CVSS score of 9.8. A proof of concept is public, but no confirmed attacks have been reported, no patch is currently available, and the issue has not received a CVE identifier; it is tracked as GHSA-qpc4-4j9q-wc9g. Operators should restrict access, require file-existence checks for PHP locations or set cgi.fix\_pathinfo=0, and audit administrator accounts and SNMP strings for signs of compromise.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** Cacti is a PHP-based network monitoring application that is often deployed behind nginx and PHP-FPM. The vulnerability concerns nginx path handling: if nginx forwards a request for a nonexistent PHP file to PHP-FPM without first verifying that the file exists, Cacti can process the request in a way that allows an unauthenticated attacker to create a persistent administrator account.

**「Impact」** Cacti 1.2.0–1.2.31 deployments using nginx with PHP-FPM that forwards requests for nonexistent PHP files are exposed to unauthenticated creation of persistent administrator accounts, potentially compromising monitoring data such as SNMP community strings, infrastructure inventories, and operational credentials. The vulnerability is configuration-dependent, and no confirmed attacks or patched release were reported at the time.

<details><summary>References</summary>
<ul>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>
<li><a href="https://threatseye.io/blog/cacti-auth-bypass-on-misconfigured-nginx-lets-anyone-create-an-admin-account-wit">Critical Cacti Flaw Enables Unauthenticated Admin Creation</a></li>
<li><a href="https://privatebyte.com/blog/cacti-ghsa-qpc4-4j9q-wc9g-nginx-php-fpm-auth-bypass-fix">Cacti GHSA-qpc4-4j9q-wc9g (CVSS 9.8): Nginx Bypass Fix</a></li>
<li><a href="https://infrafort.tech/articles/cacti-auth-bypass-permanent-admin-account-nginx-phpfpm/">Cacti Critical Flaw: Unauthenticated Attackers Create ...</a></li>

</ul>
</details>

**Tags**: `#Cacti`, `#安全漏洞`, `#nginx`, `#PHP-FPM`, `#网络监控`

---

<a id="item-tech-news-4"></a>
### [AI Reshaped Security in 2026](https://arstechnica.com/security/2026/12/2026-was-the-year-that-ai-changed-security-forever/) ⭐️ 7.0/10

The article argues that AI dominated cybersecurity in 2026 by enabling faster vulnerability discovery and attacks, while also creating new risks in AI systems and drawing what it calls excessive industry hype. Its central example is a zero-day in Meta’s agentic assistant Muse, discovered by researcher Patrick Wardle within days of Mark Zuckerberg saying Muse was “built from the ground up for privacy and security.” The flaw reportedly gave attackers control over installed apps and terminal commands, making it especially serious because Muse can authenticate to sensitive services, create tools on demand, and request broad macOS access to files, the microphone, camera, location, and calendar. The broader concern is that compromising a highly privileged agent could expose extensive user data and potentially affect people interacting with it.

rss · Ars Technica · Dec 28, 13:00

**「Why agentic AI changes the attack surface」** Agentic AI assistants differ from conventional chatbots because they can plan multi-step tasks, invoke tools, and take actions through connected services rather than only generate text. In Meta’s Muse, that required authentication across messaging, email, calendar, social media, and sensitive macOS resources, so exposing the assistant’s authentication token could give an attacker control over both the agent and the data and actions available to it.

**「Practical impact」** Meta’s Muse zero-day could let attackers control the agent, manipulate connected apps, and execute terminal commands. Because Muse holds authenticated access to email, messaging, calendars, social accounts, and sensitive macOS resources, successful exploitation could affect user data and actions taken through the assistant, with potential consequences extending to other people interacting with it.

<details><summary>References</summary>
<ul>
<li><a href="https://arstechnica.com/security/2026/12/2026-was-the-year-that-ai-changed-security-forever/">2026 was the year that AI changed security forever - Ars Technica</a></li>
<li><a href="https://www.malwarebytes.com/blog/bugs/2026/09/metas-muse-ai-assistant-has-a-zero-day-that-can-turn-it-into-a-mac-backdoor">Meta’s Muse AI assistant has a zero-day that can turn it into ...</a></li>
<li><a href="https://www.globai.org/blog/metas-muse-ai-assistant-exposed-by-critical-zero-day-vulnerability">Meta&#x27;s Muse AI Assistant Exposed by Critical Zero-Day ...</a></li>
<li><a href="https://arstechnica.com/security/2026/12/2026-was-the-year-that-ai-changed-security-forever/">2026 was the year that AI changed security forever - Ars Technica</a></li>
<li><a href="https://www.mocchis.com/en/blog/amazon-blocks-meta-muse-agentic-commerce">Amazon slams the door on Meta &#x27;s Muse : agentic ... — Mocchi&#x27;s</a></li>
<li><a href="https://theoutpost.ai/news-story/meta-muse-ai-assistant-hit-by-critical-zero-day-vulnerability-exposing-user-authentication-31140/">Meta Muse AI Agent Security Vulnerability Exposed</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#agentic AI`, `#zero-day vulnerabilities`, `#vulnerability research`, `#cybersecurity`

---

<a id="item-tech-news-5"></a>
### [Trump lets China-focused AI chip export bill become law](https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act) ⭐️ 7.0/10

President Donald Trump said he would not sign a bill restricting China’s access to advanced AI chips but would allow it to become law without his signature. In a Truth Social post on Sunday, he called the legislation &quot;misguided&quot; and warned that it would &quot;seriously damage&quot; the United States’ relationship with China. The measure could tighten U.S. controls on exports of advanced AI semiconductors, potentially affecting Chinese AI developers and chip suppliers. The supplied excerpt does not detail the bill’s specific provisions, enforcement mechanisms, or immediate effects on existing export licenses.

rss · The Verge · Dec 28, 15:13

**「Background」** The Export Controls Modernization Act of 2026 was passed unanimously by Congress to tighten restrictions on exports of advanced AI chips to China amid concerns about chip smuggling. President Donald Trump said the legislation was unnecessary and would damage U.S.-China relations, but chose not to sign it, allowing it to become law without his signature.

**「Impact」** U.S. advanced-chip exporters and other semiconductor suppliers will have to comply with tighter China-focused export restrictions, while the measures could prompt Chinese retaliation beyond technology in 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://news.sky.com/story/trump-wont-sign-ai-chip-export-bill-over-china-concerns-but-it-will-become-law-anyway-13627980">Trump refuses to sign AI chip export bill - as he calls... | Sky News</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act">Trump refuses to sign tougher AI export control bill ... | The Verge</a></li>
<li><a href="https://www.everycrsreport.com/files/2026-12-02_R48642_1a712e2dd21a92d8ecae9753b681c2861b1ec6a7.pdf">U.S. Export Controls and China: Advanced Semiconductors</a></li>
<li><a href="https://www.cnbc.com/2026/12/22/chip-export-controls-china.html">AI chip export bill: Why, when, and how China may choose to ...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#export controls`, `#AI chips`, `#U.S.-China technology relations`

---

<a id="item-tech-news-6"></a>
### [Starlink Dishy RCE flaw patched rapidly](https://www.theregister.com/security/2026/12/28/starlink-praised-for-quick-patch-of-rce-vuln-in-dishy-terminal/5318495) ⭐️ 7.0/10

Researchers reportedly gained full control of a Starlink Dishy terminal remotely, without physical access, by exploiting a remote-code-execution vulnerability. The flaw prompted a rapid patch, praised for limiting potential exposure on a widely deployed satellite terminal. The available report does not identify the vulnerable components, affected firmware versions, severity rating, patch mechanics, or whether the vulnerability had been exploited in the wild. It therefore supports the reported remediation timeline but does not establish the patch’s completeness or the remaining risk.

rss · The Register · Dec 28, 20:40

**「Background」** “Dishy” is Starlink’s nickname for the user terminal that connects a customer’s premises to its satellite internet service. A remote-code-execution vulnerability can allow an attacker to run arbitrary code on a device over a network, while a full-chain exploit combines multiple weaknesses or steps to reach that outcome. At the 2026 Chaos Communication Congress in Hamburg, Vienna University of Technology researchers Georg Felber and Johannes Berndorfer demonstrated such an exploit against a Dishy terminal without physical access, highlighting the security exposure of consumer-facing satellite hardware.

**「Impact」** For Starlink Dishy terminal users, the rapid patch closes a remote-code-execution path that could let an attacker with direct network access take full control of the device.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theregister.com/security/2026/12/28/starlink-praised-for-quick-patch-of-rce-vuln-in-dishy-terminal/5318495">Starlink praised for quick patch of RCE vuln in Dishy terminal</a></li>
<li><a href="https://gerfalk.com/briefs/hacking-the-starlink-user-terminal/">Hacking the Starlink User Terminal · Gerfalk</a></li>

</ul>
</details>

**Tags**: `#Starlink`, `#Dishy terminal`, `#remote code execution`, `#cybersecurity`, `#vulnerability patching`

---

<a id="item-tech-news-7"></a>
### [Neon Tetra Cells Emit Laser Light](https://arstechnica.com/science/2026/12/scientists-turned-fish-cells-into-lasers/) ⭐️ 6.0/10

Researchers have produced laser emissions from neon tetra cells, according to a new paper published in APL Photonics. The result extends the same team’s earlier work on laser-like cavities in dyed peacock feathers, demonstrating a bio-photonics effect in animal cells. In that earlier work, regularly ordered nanostructures acted as photonic-crystal-like structures, and pulsed optical pumping produced emission at two distinct wavelengths across the feather eyespots, with the green regions yielding the strongest laser light. The supplied report does not specify the tetra-cell emission wavelengths, output power, or practical applications, so the result’s near-term impact remains uncertain.

rss · Ars Technica · Dec 28, 19:35

**「Background」** Many animal colors are structural rather than primarily pigment-based: periodic nanostructures in peacock feathers and similar tissues act as photonic crystals, selectively controlling which wavelengths are reflected or transmitted. The research builds on the team’s earlier demonstration that peacock feathers dyed multiple times could emit laser light, extending that bio-laser concept to preserved neon tetra skin cells.

**「A Route to Biocompatible Lasers」** For bio-photonics and medical-device researchers, dye-treated neon tetra cells provide an experimentally demonstrated, biocompatible microscopic-laser platform that could support future optical devices. No performance benchmarks, in vivo results, or medical demonstrations are reported, so near-term clinical impact remains unestablished.

<details><summary>References</summary>
<ul>
<li><a href="https://publishing.aip.org/publications/latest-content/scientists-turned-fish-cells-into-lasers/">Scientists Turned Fish Cells Into Lasers - AIP Publishing LLC</a></li>
<li><a href="https://arstechnica.com/science/2026/12/scientists-turned-fish-cells-into-lasers/">Scientists turned fish cells into lasers - Ars Technica</a></li>
<li><a href="https://www.techtimes.com/articles/332883/20261222/physicists-report-neon-tetra-skin-cells-emit-laser-light-only-dye-soaked-preserved.htm">Physicists Report Neon Tetra Skin Cells Emit Laser Light, but ...</a></li>
<li><a href="https://arstechnica.com/science/2026/12/scientists-turned-fish-cells-into-lasers/">Scientists turned fish cells into lasers - Ars Technica</a></li>
<li><a href="https://publishing.aip.org/publications/latest-content/scientists-turned-fish-cells-into-lasers/">Scientists Turned Fish Cells Into Lasers - AIP Publishing LLC</a></li>

</ul>
</details>

**Tags**: `#bio-photonics`, `#lasers`, `#nanostructures`, `#animal cells`, `#research`

---

<a id="item-tech-news-8"></a>
### [Springer-Nature’s five-day outage blocks journal access](https://arstechnica.com/science/2026/12/big-scientific-publisher-down-for-five-days-due-to-cybersecurity-incident/) ⭐️ 6.0/10

Springer-Nature’s publishing properties, including Nature, Springer, and BioMed Central, were unavailable for five days after the publisher detected a cyberattack on December 24. Requests returned a Fastly-branded “503 Service Unavailable” page stating “Backend is unhealthy,” indicating that the content delivery network could not complete health checks against the publisher’s origin infrastructure. Springer-Nature said it proactively suspended some systems while investigating the incident, but the available report does not explain the attack, the precise number of affected journals, or the restoration timeline. The interruption broadly restricted researchers’ access to scientific literature across roughly 500 Nature and BioMed Central journals, with Springer also publishing many more titles.

rss · Ars Technica · Dec 28, 15:13

**「Background」** Springer Nature’s publishing estate includes the Nature and SpringerLink journal sites, BioMed Central, and SNAPP, so an outage can affect article access, manuscript submission, and other researcher-facing services. After the company detected a cyberattack on December 24, it proactively suspended some systems and began working with external cybersecurity specialists on a safe restoration. The visible “503 Service Unavailable—Backend is unhealthy” page came from Fastly and indicated that its health checks could not reach a healthy Springer Nature origin, rather than revealing details about the attack itself.

**「Research access impact」** Researchers and institutions lost direct access to journals across Nature, Springer, and BioMed Central for several days, disrupting literature review during the holiday period. Springer Nature subsequently expected access to return in stages beginning the week of December 28, although the supplied evidence does not confirm when service was fully restored.

<details><summary>References</summary>
<ul>
<li><a href="https://www.science.org/content/article/springer-nature-websites-offline-days-after-cyberattack">Springer Nature websites offline for days after cyberattack</a></li>
<li><a href="https://www.secure.com/news/springer-nature-cyberattack">Springer Nature Cyberattack Takes Nature and Research Sites ...</a></li>
<li><a href="https://www.theverge.com/tech/1062898/springer-nature-outage-cyberattack">Springer Nature ’s websites have been offline for days... | The Verge</a></li>
<li><a href="https://thenextweb.com/news/springer-nature-cybersecurity-incident-nature-offline">Nature ’s publisher expects its sites to start returning this week</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#service outage`, `#publishing infrastructure`, `#research access`

---

<a id="item-tech-news-9"></a>
### [Delegating Gmail Inbox Chores to AI](https://www.theverge.com/ai-artificial-intelligence/1062169/gmail-ai-inbox-meta-muse-chatgpt-dots-agents) ⭐️ 6.0/10

A first-person Verge feature explores the prospect of delegating Gmail inbox management to AI assistants. The author describes deleting unwanted emails only for them to reappear, being resubscribed after unsubscribing, and finding routine email upkeep rarely worth the effort. The article presents AI as a possible solution to these repetitive chores, but the supplied excerpt identifies no specific product release, agent capability, privacy safeguard, performance data, or evidence of broad adoption. Its significance is primarily a consumer-tech commentary on the appeal and practical friction of AI-assisted inbox automation.

rss · The Verge · Dec 28, 13:00

**「Background」** AI email agents can handle tasks such as deleting, organizing, and unsubscribing from messages, but some operate graphical interfaces designed for humans rather than using purpose-built integrations. This approach can be brittle and raise privacy concerns because sensitive inbox data is processed by an AI system, which is why native email features may offer a more direct alternative.

**「Practical impact」** For Gmail users considering AI inbox agents, the concrete benefit is offloading repetitive email chores, but the trade-off is exposing sensitive mailbox data to a third-party service, making permission limits and privacy and security controls essential before enabling access.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1062169/gmail-ai-inbox-meta-muse-chatgpt-dots-agents">I ’ m ready to hand my inbox over to AI | The Verge</a></li>
<li><a href="https://www.pcworld.com/article/3256352/worried-about-letting-ai-loose-in-your-gmail-you-should-be.html">ChatGPT, Claude, and Gemini Gmail access: Privacy settings to ...</a></li>
<li><a href="https://www.nytimes.com/wirecutter/reviews/meta-muse-ai-agent-review/">The Muse AI Agent Wowed Us at First. After Two Months, We’re ...</a></li>
<li><a href="https://www.cnet.com/tech/services-and-software/metas-muse-agentic-ai-privacy-violations-security-data/">What to Know About Meta’s Muse AI Before It Learns ... - CNET</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#email automation`, `#Gmail`, `#generative AI`

---

<a id="item-tech-news-10"></a>
### [AI Writing Challenges Trust in Publishing](https://www.theverge.com/tech/1062023/pangram-ai-writing-2026) ⭐️ 6.0/10

AI-generated writing is increasingly appearing on fanfiction websites, newspaper opinion pages, literary journals, and magazines, making it harder for readers to distinguish human-authored work from machine-generated or AI-assisted text. Publishers are pulling books whose authors have been credibly accused of using AI, while literary prizes are being awarded to stories likely generated—or perhaps assisted—by large language models. These developments are raising difficult questions about authorship, detection, attribution, and trust in published writing, although the supplied account provides limited technical detail about identifying AI use or the relevant model capabilities. The spread of AI writing is therefore becoming a significant credibility and publishing-governance issue rather than only an experimental application of generative AI.

rss · The Verge · Dec 28, 12:30

**「AI Detection and Publishing Disputes」** Generative AI can now create or assist large amounts of prose, making authorship and the degree of human involvement harder to determine. AI-detection tools such as Pangram have become central to disputes over suspected AI-written work, including literary-prize cases, but their use has also intensified concerns about how writers are identified and accused.

**「Impact on trust」** For readers and publishers, the spread of AI-generated or AI-assisted writing is already triggering retractions and making authorship harder to verify, weakening trust in books, journalism, and other published work.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theverge.com/tech/1062023/pangram-ai-writing-2026">The year AI broke our faith in the written world | The Verge</a></li>
<li><a href="https://www.cnn.com/2026/10/21/tech/ai-detectors-pangram-literary-prizes-cec">Pangram wants to save literature from AI slop. Literature has ...</a></li>
<li><a href="https://www.cbc.ca/news/canada/ai-scandals-pangram-publishing-9.7441826">AI detection tools like Pangram are blowing up the publishing ...</a></li>

</ul>
</details>

**Tags**: `#generative-ai`, `#ai-assisted-writing`, `#publishing`, `#content-authentication`, `#media-trust`

---

<a id="item-tech-news-11"></a>
### [The AI race to where?](https://www.theverge.com/ai-artificial-intelligence/1061012/ai-race-rush-openai-anthropic-win) ⭐️ 6.0/10

An examination of where the AI race is heading and the costs of pursuing AI development at maximum speed.

rss · The Verge · Dec 28, 12:00

**Tags**: `#AI industry`, `#AI safety`, `#compute economics`, `#AI development`

---

<a id="item-tech-news-12"></a>
### [Sony PlayStation Privacy Terms Expand AI Training Use](https://news.google.com/rss/articles/CBMi9gFBVV95cUxPYm9xTDVhYTg0Mm9VZEVva3ExWU5yLUt3RVRNd3hKV3h4djUyRnFMZXM3MlBEd0tHV01iZVE0OTFuOFhmcmZ4Nm10WGZ0Zm5TdlVlS2owVW5BQXM4emVKRVA2d3E5WFhDQ0FDeDFlN3JuMTN0eVpfYmFJc05IVFZ6a3FFSm9IWkNRNHJkVmV3eGxaWDlhMnNOOGROOGh0UzNJZFkxRk9rTmlZV0FxWDV4aEdTWG1sT21hZkVHYzhEU2VGZnp1enpDaF9jUXZuYzJZaXEzUlktZ0Y5ZEJyRW10RkRQbEZBYUc4a2xiQ3NwZEUzeXdzZmc?oc=5) ⭐️ 6.0/10

Kotaku reports that Sony updated PlayStation’s privacy policy to retroactively permit the use of user data for AI development and training. The report says users seemingly cannot opt out of that use. The supplied material does not include the revised policy text, an effective date, or details about the data, legal basis, retention period, and jurisdictions covered, so the precise scope of the change remains unclear.

google\_news · Kotaku · Dec 28, 15:00

**「Background」** AI development and training often relies on datasets containing examples generated or submitted by users. Privacy policies define the permitted uses of platform data, while opt-out provisions give users a way to prevent certain processing. A retroactive change raises the question of whether data collected under earlier policy language is now included.

**「Impact」** If Kotaku’s account is accurate, PlayStation users covered by the revised terms may have no practical way to prevent their data from being used for AI training. The available reporting does not establish which specific data or users are affected.

**Tags**: `#AI training`, `#data privacy`, `#PlayStation`, `#user consent`, `#platform governance`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Serving MAGI-2 Joint Video-Audio Diffusion on vLLM-Omni](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** vLLM-Omni now supports Sand.ai’s MAGI-2, a 482.26B-parameter diffusion transformer that jointly generates video and stereo audio. Its café test packed 226,800 video tokens and 431 audio tokens into 16 denoising steps, making memory placement and cross-modal attention the serving challenge.

**「Solution」** vLLM-Omni shards MAGI-2’s multi-head latent MoE by routing head: under eight-way Ulysses, each worker owns two of 16 heads and their 512 experts, selects the top eight of 256 locally, reduces outputs, and uses compact all-to-all exchanges. FlashInfer NVFP4 for routed experts cut B300 peak memory from 173.42 GiB to 89.41 GiB versus its BF16 path, with one-run generation time nearly unchanged at 113.36 versus 111.58 seconds; MXFP8 used 114.73 GiB, but NVFP4’s RGB error reached 7.23 versus 1.44 for BF16. Sol-Attn approximates video-only attention but keeps audio, text, references, and modality-boundary blocks dense; on 93,795-token synthetic inputs it reached 3.31–3.55× operator speedup, while at 227,295 tokens its relative L2 error was 0.730–0.762, although B300 video runs stayed dense. Residency and optimized-build tests exposed further tradeoffs: 22 resident B200 layers cut per-step traffic 43.6% but added 608.7 ms of initial copying per GPU, while optimized B300 builds improved offline latency 8.0% on eight GPUs and 19.8% on four, although layouts also changed.

**「Takeaway」** The authors argue that large MoE diffusion serving hinges on coordinated expert ownership, selective quantization, residency, and communication overlap, not one isolated kernel. The evidence is project-scoped: some timings were single-run, audio quality and lip sync were unmeasured, and GPU-count comparisons were confounded by layout changes.

**Tags**: `#MoE inference`, `#multimodal diffusion`, `#expert parallelism`, `#quantization`, `#vLLM-Omni`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0 for Distributed, Reliable RL Training](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** RL training can bottleneck on rollout scheduling, policy-weight synchronization, generation latency, and failures as inference clusters grow. vime v0.4.0 addresses these systems bottlenecks with distributed asynchronous rollouts, sparse weight deltas, online speculative decoders, and stronger diagnostics and recovery.

**「Solution」** Ray workers pull rollout tasks across nodes while a global scheduler assembles completed sample groups, and PipelineRL preserves KV state across weight updates; on 2×16 NPUs, rollout time fell from 451.65 to 383.24 seconds and throughput rose from 5,576 to 6,648 tokens/s versus a single-worker baseline. vLLM-native Weight Transfer separates coordination from tensor movement, while bitwise shard comparison sends only changed values and indices; on Qwen3-30B-A3B, the reported payload fell 99.33% and sync time 60.2%, with checkpoint checks producing identical token sequences and log probabilities, though transfers remain unpacked. DSpark and EAGLE3 drafts train online from actor-computed features and publish snapshots without restarting vLLM; in an 8-GPU, 30-round GRPO test with DAPO-Math-17k, DSpark reduced rollout time from 93.1 to 46.0 seconds and step time from 178.3 to 147.0 seconds, versus EAGLE3’s 51.0 and 157.8 seconds. DSpark’s mean acceptance rate exceeded EAGLE3’s \(66.6% versus 53.1%\), and the authors’ frozen-versus-online EAGLE3 comparison suggests online drafts better track policy evolution. Weight Checker validates initial weight transfer, Trace Replay isolates probability divergence, Score Centering corrects rollout mismatch, and resumption, restart, and rollback mechanisms handle failures; Ascend support and ROCm fixes broaden deployment coverage.

**「Takeaway」** vime argues that scalable RL requires coordinating rollout, transport, decoding, consistency, and recovery as one system; its reported gains are substantial but tied to specific models, layouts, and benchmarks.

**Tags**: `#reinforcement learning systems`, `#asynchronous rollout`, `#speculative decoding`, `#weight synchronization`, `#vLLM`

---