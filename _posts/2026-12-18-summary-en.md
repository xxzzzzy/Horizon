---
layout: default
title: "Horizon Summary: 2026-12-18 (EN)"
date: 2026-12-18
lang: en
---

> From 130 items, 17 important content pieces were selected

---

**Technology News**
1. [Mistral 5 Nano and Flash target efficient local inference](#item-tech-news-1) ⭐️ 8.0/10
2. [Keycloak authentication bypass CVE-2026-127227 tied to mutable session auth notes](#item-tech-news-2) ⭐️ 8.0/10
3. [PHP Shell-Escaping Bypass May Enable Command Injection](#item-tech-news-3) ⭐️ 8.0/10
4. [TikTok’s Record EU Fine and Required Safety Changes](#item-tech-news-4) ⭐️ 8.0/10
5. [Cisco CVE-2026-131524 Reportedly Exploited for Root Access](#item-tech-news-5) ⭐️ 8.0/10
6. [Oracle patches critical unauthenticated code execution flaw](#item-tech-news-6) ⭐️ 8.0/10
7. [Google’s Proposed $1B Gemini Children’s Privacy Settlement](#item-tech-news-7) ⭐️ 8.0/10
8. [Ingot We Trust: Tesla and SpaceX Solar Strategy](#item-tech-news-8) ⭐️ 7.0/10
9. [Apple and Micron announce $8.5 billion deal for American-made memory](#item-tech-news-9) ⭐️ 7.0/10
10. [Science Corp. develops biohybrid dopamine implant for Parkinson’s](#item-tech-news-10) ⭐️ 7.0/10
11. [Open-Weight AI Models Gain Enterprise Traction in 2026](#item-tech-news-11) ⭐️ 7.0/10
12. [Meta’s Louisiana AI Data Center Tests Expedited Permitting](#item-tech-news-12) ⭐️ 7.0/10
13. [Fine-Tuned Nemotron 3.5 Decision Cuts Coding-Agent Costs](#item-tech-news-13) ⭐️ 7.0/10
14. [Porting Molmo 3 grounding and segmentation to vLLM](#item-tech-news-14) ⭐️ 7.0/10
15. [Datasette Paper Adds Collaborative Markdown Documents](#item-tech-news-15) ⭐️ 6.0/10
16. [Granite Switch 4.1.2 Improves Routing and Adds MCP Tools](#item-tech-news-16) ⭐️ 6.0/10

**Technology Blog**
1. [vLLM Ascend’s Async EPLB for MoE Load Balancing](#item-tech-blog-1) ⭐️ 9.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Mistral 5 Nano and Flash target efficient local inference](https://mistral.ai/news/mistral-5/) ⭐️ 8.0/10

Mistral announced the Mistral 5 family, introducing Nano and Flash variants focused on efficient, lower-cost inference. Commenters report that Nano scored 64 on the AA Cyber Index, matching Kimi K3.1, while Flash answered 41 of 43 questions in one data-analytics exam and narrowly outperformed several models in its price class. They also say quantized Nano models can run comfortably on workstation-class hardware such as DGX Spark and Strix Halo with large contexts, highlighting the release&\#x27;s potential for local deployment and improved parameter efficiency. These are third-party impressions rather than independently verified results; the supplied material does not establish exact specifications, pricing, licensing, or real-world reliability.

hackernews · terramex · Dec 17, 18:33 · [Discussion](https://news.ycombinator.com/item?id=50940325)

**「Mistral 5 deployment tiers」** Mistral’s fifth-generation line spans compact open-weight deployment and API-priced access: the documentation describes Nano as a mixture-of-experts model for high-volume, latency- and cost-sensitive reasoning and agentic tasks, while Flash is positioned alongside it as a priced API model. In a mixture-of-experts architecture, a router activates only selected expert parameters for each token, increasing model capacity without running every parameter on every request. The models launched as open-weight previews on December 17, 2026, while the community’s references to 5-bit and 6-bit quantization describe methods for reducing memory requirements when running Nano locally.

**「Deployment impact」** For developers constrained by inference cost or connectivity, Mistral 5 Nano could make leading open-weight capability practical on local or on-premises workstations: it has 95B total but 7B active parameters, is about one-tenth the average frontier model&\#x27;s size, and supports a 1M-token context, while Mistral 5 Flash targets similarly cost-sensitive analytics and cybersecurity workloads. The concrete savings and real-world advantage still depend on hardware throughput, quantization, pricing, and benchmark-to-production performance that the available evidence does not verify.

**「Community discussion」** Commenters were broadly impressed by Nano&\#x27;s reported cybersecurity results, Flash&\#x27;s data-analytics performance, and the possibility of comfortable 5-bit or 6-bit local inference on modest hardware. Skepticism remained about whether benchmark gains translate to practical use, with one commenter noting that GPT-6.2 Sol reportedly used about 65% fewer output tokens and cost only 22% more overall despite a much higher per-token price, so benchmark scores alone do not establish a Pareto advantage.

<details><summary>References</summary>
<ul>
<li>Mistral 5. Nano and Flash</li>
<li>Models | Mistral documentation</li>
<li>Mistral 5 Is Out: Nano and Flash, Open Weights, Preview - OrcaRouter</li>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5 . Nano and Flash | Mistral</a></li>
<li><a href="https://artificialanalysis.ai/models/mistral-5-0-nano">Mistral 5 Nano - Intelligence, Performance &amp; Price... | Artificial Analysis</a></li>

</ul>
</details>

**Tags**: `#large-language-models`, `#model-release`, `#mistral`, `#local-inference`, `#benchmarking`

---

<a id="item-tech-news-2"></a>
### [Keycloak authentication bypass CVE-2026-127227 tied to mutable session auth notes](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 8.0/10

CVE-2026-127227, catalogued in NVD and accompanied by CERT-EU security advisory 2026-029, describes a reported Keycloak vulnerability that can allow authentication bypass or account takeover, with commenters reading it as a way to switch to another user&\#x27;s account during a federated login. The technical lead offered in the discussion is the mutable authentication session and its free-form string map of auth notes: when an external identity provider returns a successful response, Keycloak stores an auth note of &quot;true&quot; under the key PostBrokerLoginConstants.PBL\_AUTH\_STATE\_PREFIX + identityProviderAlias, so flaws in how that key and value are tracked across sessions can leave stale or attacker-influenceable authentication state. Because Keycloak is a widely deployed identity provider, the practical consequence is impersonation of an already authenticated user rather than only credential theft, which is why the report is being treated as high priority. The available excerpt does not state affected versions, exploitation prerequisites, or remediation details, so the precise scope and fix status remain unconfirmed, and one commenter suggested the flaw may also involve passkey flows, though that observation was cut off.

hackernews · mahmoudimus · Dec 17, 20:44 · [Discussion](https://news.ycombinator.com/item?id=50942394)

**「Identity brokering and reusable login state」** Keycloak identity brokering delegates authentication to an external identity provider, then completes a local login through a post-broker step. CVE-2026-127227 concerns improper enforcement of that workflow: reusable post-broker completion state can let a login be resumed for a different local user, which upstream tracked as a critical issue involving the 26.8.2 release and classified as CWE-841.

**「Impact」** In affected Keycloak identity-brokering flows, reusable post-broker login-completion state may allow an attacker with a valid brokered account to take over another local account, including a realm administrator, without that user’s password or multi-factor authentication. This creates a direct path from identity brokering to privileged-account compromise and broadens the risk for organizations using Keycloak as an identity provider.

**「Community discussion」** Discussion converged on the bug being a design and typing weakness — a mutable session object holding a free-form authNotes string map instead of type-safe state — while one commenter read the impact as user switching and argued it is less severe for purely internal deployments, though still serious. Practical operational pain surfaced alongside it: an upgrade from an old Keycloak version to the latest reportedly triggered an index build on a large EVENT\_ENTITY table that would have taken hours and locked the database, with the advice to truncate that table and set a sensible event expiration before upgrading, and a self-hosting user said repeated Keycloak security advisories plus the product&\#x27;s enormous feature set and attack surface are making it harder to sell Keycloak as the primary IdP for their product; another commenter complained that finding clearly stated affected versions was frustrating and pointed to the CERT-EU advisory as the better reference, without confirming its accuracy.

<details><summary>References</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-127227">CVE - 2026 - 127227 - Red Hat Customer Portal</a></li>
<li><a href="https://github.com/keycloak/keycloak/issues/56244">[ CVE - 2026 - 127227 ] Account takeover in 26.8.2: post-broker login flag...</a></li>
<li><a href="https://blog.ostorlab.co/keycloak-broker-account-takeover-cve-2026-127227.html">Keycloak Identity Brokering Account Takeover ( CVE - 2026 - 127227 )</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-127227">CVE - 2026 - 127227 - Red Hat Customer Portal</a></li>
<li><a href="https://blog.ostorlab.co/keycloak-broker-account-takeover-cve-2026-127227.html">Keycloak Identity Brokering Account Takeover ( CVE - 2026 - 127227 )</a></li>

</ul>
</details>

**Tags**: `#Keycloak`, `#authentication bypass`, `#account takeover`, `#identity security`, `#CVE-2026-127227`

---

<a id="item-tech-news-3"></a>
### [PHP Shell-Escaping Bypass May Enable Command Injection](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) ⭐️ 8.0/10

PHP security advisory GHSA-8w5p-3fr7-83xp, assigned CVE-2026-128988, reports that shell escaping can be bypassed under legacy character-set conditions. This could permit command injection in applications that rely on PHP’s shell-escaping functions. The supplied material does not identify affected PHP releases, exploit prerequisites, or confirmed remediation guidance. A community comment links the PHP 8.2 through 8.6 changelogs, but the excerpt does not establish which versions contain a fix.

hackernews · petecooper · Dec 17, 14:22 · [Discussion](https://news.ycombinator.com/item?id=50936130)

**「Background」** PHP’s shell-escaping APIs, including escapeshellcmd\(\) and escapeshellarg\(\), determine character boundaries using the process locale before checking input for shell metacharacters. In legacy multibyte locales such as GBK, GB18030, Big5, and Shift\_JIS, bytes belonging to a multibyte character may be copied before that syntax check, creating the condition underlying CVE-2026-128988; the advisory also identifies the fifth argument to mail\(\) as affected.

**「Impact」** Applications using \`escapeshellcmd\(\)\`, \`escapeshellarg\(\)\`, or the \`mail\(\)\` fifth argument under legacy multibyte locales such as GBK, GB18030, Big5, or Shift\_JIS could allow shell metacharacters to bypass escaping and enable command injection.

**「Community Discussion」** One commenter argues that non-UTF-8 system locales remain relevant for legacy CJK software and binaries, noting that older applications may mangle or crash on UTF-8 input. Another says there appeared to be seven credited reporters and speculates that improved automated discovery may have helped uncover the bug, though that attribution was explicitly presented as a guess.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp">Shell escaping bypass with legacy charsets can lead to command...</a></li>
<li><a href="https://vulners.com/cve/CVE-2026-128988">CVE-2026-128988 - vulnerability database | Vulners.com</a></li>
<li><a href="https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp">Shell escaping bypass with legacy charsets can lead to command ...</a></li>
<li><a href="https://vulners.com/cve/CVE-2026-128988">CVE - 2026 - 128988 - vulnerability database | Vulners.com</a></li>

</ul>
</details>

**Tags**: `#PHP`, `#Command Injection`, `#Security Vulnerability`, `#Character Encoding`, `#CVE`

---

<a id="item-tech-news-4"></a>
### [TikTok’s Record EU Fine and Required Safety Changes](https://arstechnica.com/tech-policy/2026/12/tiktok-fined-2-billion-largest-yet-under-strict-eu-tech-law/) ⭐️ 8.0/10

The European Commission fined TikTok $2 billion—the largest penalty yet under the Digital Services Act—for failing to assess the harmful effects of the app’s addictive design, which affects 189 million EU users. The EC said infinite scroll, autoplay, and personalized “For You” feeds make TikTok extremely difficult to leave, citing data that users can easily watch more than 500 videos per day and that 15 percent of minors spend more than four hours daily on the platform. The commission also cited studies indicating that 29 percent of users aged 13 to 17 spend more time on TikTok than they intend, often using it at night and experiencing impaired sleep. TikTok must disable features such as infinite scroll, implement effective screen-time breaks, and prevent minors from scrolling at night because existing screen-time controls were deemed insufficient. TikTok plans to appeal, strongly disputing the decision as politically motivated and saying the EC disregarded its proposed safeguards.

rss · Ars Technica · Dec 17, 18:46

**「Background」** The case stems from the EU Digital Services Act, which requires major online platforms to assess and mitigate systemic risks, including risks to minors’ physical and mental well-being. TikTok’s investigation began in 2024 and focused on engagement mechanics such as infinite scroll, autoplay, and personalized feeds; the resulting decision is the largest fine issued under the DSA, and TikTok plans to appeal.

**「Impact」** TikTok faces a record €1.9 billion \($2 billion\) Digital Services Act fine and must redesign its EU experience by disabling infinite scroll, adding effective screen-time breaks, and blocking minors from scrolling at night, directly affecting 189 million users. Because TikTok plans to appeal, the penalty and specific design changes remain subject to dispute.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aa.com.tr/en/europe/eu-fines-tiktok-more-than-2b-over-addictive-design-risks-to-users-well-being/4162759">EU fines TikTok more than $ 2 B over addictive design, risks to users ...</a></li>
<li><a href="https://variety.com/2026/digital/global/tiktok-record-2-2-billion-eu-fine-addictive-features-1236977859/">TikTok Fined $ 2 . 2 Billion by EU Over Addictive Features</a></li>
<li><a href="https://abcnews.com/Business/tiktok-faces-2-billion-fine-eu-addictive-design/story?id=138999546">TikTok faces $2 billion fine from EU over &#x27;addictive... - ABC News</a></li>
<li><a href="https://easternherald.com/2026/12/17/eu-fines-tiktok-addictive-design-digital-services-act/">EU Fines TikTok €1.9 Billion Over Addictive Design</a></li>
<li><a href="https://www.aa.com.tr/en/europe/eu-fines-tiktok-more-than-2b-over-addictive-design-risks-to-users-well-being/4162759">Anadolu Ajansı: EU fines TikTok more than $2B over addictive design...</a></li>

</ul>
</details>

**Tags**: `#TikTok`, `#EU regulation`, `#Digital Services Act`, `#platform design`, `#child safety`

---

<a id="item-tech-news-5"></a>
### [Cisco CVE-2026-131524 Reportedly Exploited for Root Access](https://www.theregister.com/patches/2026/12/17/cisco-inferno-100-rated-firewall-flaw-already-under-attack/5317544) ⭐️ 8.0/10

A December 17, 2026 report says Cisco firewall vulnerability CVE-2026-131524 is already under active attack, with attackers seeking root access. The flaw has a reported severity rating of 10.0, making successful exploitation a maximum-severity compromise of a network security device. The available material does not identify affected Cisco firewall models or software versions, exploitation prerequisites, or the number of targeted systems. Root access could permit unrestricted control of a compromised firewall, but the extent of any resulting network exposure is not established by the supplied information.

rss · The Register · Dec 17, 23:32

**「Background」** CVE-2026-131524 affects the VPN web server in Cisco Secure Firewall and involves improper handling of an internal buffer when processing crafted HTTP requests. Cisco and NIST describe the flaw as potentially allowing an unauthenticated remote attacker to execute arbitrary code as root, which explains its maximum 10.0 severity rating.

**「Operational impact」** Cisco ASA and FTD appliances exposing the vulnerable VPN web server face active exploitation for unauthenticated remote code execution with root privileges, allowing attackers to take full control of affected firewalls.

<details><summary>References</summary>
<ul>
<li>Cisco Security Advisory</li>
<li>NVD-CVE-2026-131524 - NIST</li>
<li>CVE-2026-131524 - CVE Record</li>
<li><a href="https://www.securityweek.com/code-execution-flaw-in-cisco-firewalls-exploited-in-attacks/">Code Execution Flaw in Cisco Firewalls Exploited in... - SecurityWeek</a></li>
<li><a href="https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html">Cisco Discloses Actively Exploited CVSS 10.0 VPN RCE Flaw in...</a></li>

</ul>
</details>

**Tags**: `#Cisco firewalls`, `#CVE-2026-131524`, `#network security`, `#vulnerability exploitation`

---

<a id="item-tech-news-6"></a>
### [Oracle patches critical unauthenticated code execution flaw](https://www.theregister.com/security/2026/12/17/oracle-squashes-critical-database-bug-thats-been-lurking-since-2002/5317373) ⭐️ 8.0/10

Oracle has patched a critical database vulnerability that reportedly allows unauthenticated code execution without credentials. The flaw, known as Oracle24Shell, has existed since 2002, making it a potentially long-standing risk for affected deployments. NHS England warned that exploitation is likely, increasing the urgency for organizations to review Oracle’s advisory and apply the available fix. The supplied report does not identify affected product versions, exploit prerequisites, or technical details of the patch, so its precise scope remains unclear.

rss · The Register · Dec 17, 17:35

**「Background」** Oracle24Shell, tracked as CVE-2026-127507, is a critical pre-authentication vulnerability in Oracle Database’s XML DB component, which handles web requests and parses a caller’s login before authentication. The flaw dates back to 2002 and can enable operating-system command execution without credentials; the Zero Day Initiative handled the report after researcher Taisic Yun found it while preparing for Pwn2Own. Oracle addressed the issue in its December 2026 Critical Security Patch Update.

**「Operational impact」** Organizations running Oracle databases susceptible to Oracle24Shell should apply Oracle’s security update immediately and assess for compromise because the flaw permits unauthenticated code execution and exploitation has been reported. Because the excerpt omits affected versions and deployment conditions, administrators must consult Oracle’s advisory to confirm whether their systems are vulnerable.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html">24-Year-Old Oracle 24 Shell Database Flaw Lets Attackers Run Server...</a></li>
<li><a href="https://tifon.dev/materia/895e7cca-c013-4d86-8b34-1697ed91c441">Oracle 24 Shell : pre-auth RCE in Oracle Database XML DB...</a></li>
<li><a href="https://www.tenable.com/blog/oracle24shell-cve-2026-127507-frequently-asked-questions-about-remote-code-execution">Oracle 24 Shell ( CVE -2026-127507): Oracle DB FAQ | Tenable</a></li>
<li><a href="https://howpremium.com/cl0p-claims-ransomware-hit-on-the-nhs-what-was-actually-breached/">Cl0p NHS Ransomware Claim: What Data Was Breached?</a></li>

</ul>
</details>

**Tags**: `#Oracle`, `#database security`, `#unauthenticated code execution`, `#vulnerability patching`, `#cybersecurity`

---

<a id="item-tech-news-7"></a>
### [Google’s Proposed $1B Gemini Children’s Privacy Settlement](https://www.theregister.com/legal/2026/12/17/google-coughs-up-1b-payout-after-switching-gemini-on-for-kids/5317278) ⭐️ 8.0/10

The Federal Trade Commission says Google’s rollout of Gemini for children under 13 bypassed parental-consent requirements. A proposed settlement would require Google to pay $1 billion and provide a Search option without a Gemini chatbot. The case is a significant enforcement action over age controls and consent in AI product design, although the supplied report describes the settlement as proposed rather than final.

rss · The Register · Dec 17, 13:14

**「Parental Controls and Child Privacy」** The case concerns allegations that Google integrated Gemini-powered chatbot features into Search for children under 13 without giving parents a way to disable them. The proposed settlement would add a chatbot-free Search option through Family Link, Google’s parental-supervision app, with parents of other affected child accounts given up to 90 days after the compliance date to select it.

**「What the settlement changes」** The proposed settlement would require Google to pay $1 billion and provide a chatbot-free Google Search option, directly changing how the company handles Gemini for users under 13 and in schools. It could also raise the standard for age gating and parental consent across AI-enabled search products, making non-disableable chatbots harder to deploy without clear consent and child-specific safeguards.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ftc.gov/news-events/news/press-releases/2026/12/ftc-will-require-google-pay-record-1-billion-settle-charges-it-violated-childrens-privacy-law">FTC Will Require Google to Pay Record $ 1 Billion to Settle Charges it...</a></li>
<li><a href="https://www.medianama.com/2026/12/223-google-schools-parents-ai-search-ftc-settlement/">Google FTC deal adds AI- free Search for children</a></li>
<li><a href="https://variety.com/2026/digital/news/google-to-pay-1-billion-ftc-child-privacy-ai-gemini-1236976882/">Google to Pay $1 Billion to Settle FTC Child - Privacy Case Over...</a></li>
<li><a href="https://www.ftc.gov/news-events/news/press-releases/2026/12/ftc-will-require-google-pay-record-1-billion-settle-charges-it-violated-childrens-privacy-law">FTC Will Require Google to Pay Record $1 Billion to Settle Charges it...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/16/google-ai-settlement-schools">Google to pay $1bn and allow US schools to turn off AI ... | The Guardian</a></li>

</ul>
</details>

**Tags**: `#Google Gemini`, `#AI privacy`, `#FTC regulation`, `#child safety`, `#legal settlement`

---

<a id="item-tech-news-8"></a>
### [Ingot We Trust: Tesla and SpaceX Solar Strategy](https://newsletter.semianalysis.com/p/ingot-we-trust-musks-moves-towards) ⭐️ 7.0/10

SemiAnalysis examines Tesla and SpaceX’s strategy for manufacturing solar cells and related equipment in the United States. Using ChipBook procurement data, the analysis traces the companies’ reported facilities in Tesla’s Fort Bend, Texas, and SpaceX’s Bastrop, Texas, noting that key tools arrived years earlier than expected. It also examines the split between heterojunction \(HJT\) and tunnel oxide passivated contact \(TOPCon\) technology and interprets the deployment of 2,102 crystal pullers in terms of potential gigawatt-scale capacity and land requirements. The supplied excerpt presents these findings as an investigative manufacturing analysis but does not independently establish the scale or significance of the announced developments.

rss · Semianalysis · Dec 17, 15:05

**「Solar Manufacturing Context」** Solar-factory scale can be inferred from equipment and production indicators: fabrication tools indicate planned cell-processing capacity, while crystal pullers signal upstream wafer production that can be translated into potential gigawatt output and required land. HJT and TOPCon are photovoltaic cell architectures commonly discussed as successors to older PERC technology, and differences in their manufacturing processes influence factory design and tool requirements.

**「Industry impact」** If the proposed 100 GW Tesla–SpaceX U.S. solar manufacturing buildout is realized, suppliers of cell-fabrication equipment and crystal pullers could gain a substantial new demand outlet, with the HJT-versus-TOPCon choice determining which process-specific toolchains benefit; however, the supplied material does not establish that the capacity will be built on that scale or when.

<details><summary>References</summary>
<ul>
<li><a href="https://smartess.by/articles/solar-panels-guide.html">Виды солнечных панелей: моно, поли, PERC, TOPCon , HJT — что...</a></li>
<li><a href="https://www.linkedin.com/posts/stan-herasimenka-5932561b_the-question-of-the-weekend-is-what-solar-activity-7426029040412606464-zgby">Tesla SpaceX Solar Cell Technology Choice for 100 GW... | LinkedIn</a></li>

</ul>
</details>

**Tags**: `#solar manufacturing`, `#semiconductor supply chains`, `#photovoltaics`, `#Tesla`, `#SpaceX`

---

<a id="item-tech-news-9"></a>
### [Apple and Micron announce $8.5 billion deal for American-made memory](https://arstechnica.com/gadgets/2026/12/apple-and-micron-announce-8-5-billion-deal-for-american-made-memory/) ⭐️ 7.0/10

Apple and Micron expanded their partnership with a reported $8.5 billion in commitments to supply domestically produced LPDDR5X memory for future Apple cellular modems.

rss · Ars Technica · Dec 17, 19:51

**Tags**: `#semiconductors`, `#memory`, `#Apple`, `#Micron`, `#CHIPS Act`

---

<a id="item-tech-news-10"></a>
### [Science Corp. develops biohybrid dopamine implant for Parkinson’s](https://arstechnica.com/science/2026/12/science-corp-is-making-a-living-brain-implant/) ⭐️ 7.0/10

Science Corp., an Alameda, California-based brain-computer interface startup, is developing a biohybrid neural implant that combines living engineered dopamine-producing neurons with an electronic mesh to treat motor symptoms of Parkinson’s disease. The thin mesh would read brain signals associated with the beginning of movement and use embedded LEDs to stimulate the neurons into releasing dopamine when needed, shifting the interface from simply reading brain activity toward therapeutic stimulation. The goal is to improve on existing treatments that mask motor symptoms but have limitations, while most brain-computer interfaces have focused on restoring communication or cursor control. Founded by former Neuralink cofounder Max Hodak in 2021, the company has raised more than $900 million, but the supplied account describes only the proposed mechanism and provides no clinical results, technical specifications, or evidence of effectiveness.

rss · Ars Technica · Dec 17, 13:00

**「Background」** Biohybrid neural interfaces combine living, engineered neurons with electronics, allowing biological cells to form part of a functional device; until recently, the concept was largely confined to academia. Science Corp.’s program is led by cofounders Alan Mardinly and Yifan Kong, with separate teams developing the cells and devices, and targets Parkinson’s disease by using embedded LEDs to prompt dopamine-producing neurons to release dopamine in response to movement-related brain signals.

**「Potential impact」** If validated, Science’s biohybrid implant could enable dopamine release in response to movement-related brain signals, potentially offering Parkinson’s patients more targeted symptom control than treatments that merely mask motor symptoms. Science is only preparing for its first U.S. human trials, however, and no clinical evidence of safety or effectiveness is yet available.

<details><summary>References</summary>
<ul>
<li><a href="https://www.wired.com/story/science-corp-living-brain-implant/">Science Corp . Is Making a ‘ Living ’ Brain Implant | WIRED</a></li>
<li><a href="https://science.xyz/news/biohybrid-neural-interfaces/">Biohybrid neural interfaces : an old idea... | Science Corporation</a></li>
<li><a href="https://gizmoguide.online/en/gadget-news/1685627-science-corp-develops-biohybrid-brain-implant-for-parkinsons">Science Corp . Develops Biohybrid Brain Implant for Parkinson &#x27; s</a></li>
<li><a href="https://techcrunch.com/2026/04/14/max-hodaks-science-corp-is-preparing-to-place-its-first-sensor-in-a-human-brain/">Max Hodak’ s Science Corp . is preparing to place its first... | TechCrunch</a></li>
<li><a href="https://science.xyz/technologies/biohybrid/">Biohybrid | Science Corporation</a></li>

</ul>
</details>

**Tags**: `#brain-computer interfaces`, `#biohybrid implants`, `#neurotechnology`, `#Parkinson&\#x27;s disease`, `#hardware startups`

---

<a id="item-tech-news-11"></a>
### [Open-Weight AI Models Gain Enterprise Traction in 2026](https://arstechnica.com/ai/2026/12/open-models-had-a-moment-this-year-heres-what-you-need-to-know-about-them/) ⭐️ 7.0/10

Open-weight AI models gained momentum in 2026 as enterprises reassessed the economics of running agentic workflows with costly proprietary systems from companies such as Anthropic and OpenAI. Models from Chinese frontier labs began posting benchmark results only slightly behind leading proprietary models while often costing a fraction as much for inference, prompting companies and developers to pilot them. The shift has intensified debate over whether open-weight releases qualify as open source, including questions about licensing and openness, while cybersecurity and national-security concerns have added geopolitical stakes. The article frames these developments as a significant change in enterprise AI deployment rather than a definitive replacement for proprietary models.

rss · Ars Technica · Dec 17, 12:00

**「Open-Weight AI and Inference Economics」** An open-weight AI model makes its trained parameters available for users to run, modify, or adapt, but that does not necessarily make it fully open source under traditional software definitions. The relevant shift in 2026 was the move from costly proprietary model APIs toward hybrid deployments in which companies pilot open-weight models for agentic workflows, often at lower inference costs. Inference economics—the expense of running a trained model after deployment—became a major adoption criterion, although cost advantages vary by model capability and deployment.

**「Deployment impact」** Enterprises and developers can increasingly pilot open-weight models—particularly those from Chinese labs—as lower-cost, more controllable alternatives to proprietary APIs, with benchmark performance close to leading proprietary models, although their openness and licensing remain contested.

<details><summary>References</summary>
<ul>
<li><a href="https://data.ornn.com/the-economics-of-open-weight-inference.pdf">The Economics of Open - Weight Inference</a></li>
<li><a href="https://www.noncemedia.com/advantage-over-openai-anthropic-projects-a-cost-advantage-ov/">Anthropic Projects a Cost Advantage Over OpenAI as the Inference ...</a></li>
<li><a href="https://www.edgepedia.org/chinas-open-weight-frontier-dominance">China &#x27;s open - weight frontier dominance — Edgepedia</a></li>
<li><a href="https://www.techtarget.com/news/Kimi-K3-Chinese-open-weight-models-challenge-AI-status-quo/834050/">Kimi K3, Chinese open - weight models challenge AI... | TechTarget</a></li>

</ul>
</details>

**Tags**: `#open-weight AI`, `#large language models`, `#AI economics`, `#agentic workflows`, `#model deployment`

---

<a id="item-tech-news-12"></a>
### [Meta’s Louisiana AI Data Center Tests Expedited Permitting](https://www.theverge.com/ai-artificial-intelligence/1058774/meta-ai-data-center-baaja-permitting-law) ⭐️ 7.0/10

Meta’s planned AI data center in rural Louisiana has prompted Entergy to propose seven gas-fired power plants, highlighting the energy infrastructure required for large-scale AI computing. The project is putting Congress’s new permitting law to test by exposing tension between expedited AI infrastructure approvals and state-level utility regulation. The source reports that the Louisiana Public Service Commission approved an Entergy action, but the supplied excerpt is truncated and does not specify what was approved or any conditions attached to it. If Entergy recovers the cost of new generation from ratepayers, nearby residents could shoulder part of the data center’s power costs and face higher electricity bills.

rss · The Verge · Dec 18, 02:01

**「Background」** Large AI data centers require substantial, reliable electricity, often prompting regulated utilities to build new generation and regulators to decide how those costs are recovered from customers. For Meta’s planned 7-gigawatt Hyperion project in Louisiana, Entergy received approval for three gas-fired plants last year and is seeking approval for seven more, intensifying concerns that local residents could face higher electricity bills. The new federal permitting law has also given environmental groups such as the Sierra Club grounds to challenge whether authorizing power for the project is lawful.

**「Impact」** For affected utility customers, approval of cost recovery for the seven proposed plants could turn Meta’s AI buildout into higher local electricity bills, although the scale and allocation of those increases remain unspecified.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-11/meta-s-louisiana-project-faces-challenge-under-new-permitting-law">Meta ’s Louisiana Project Faces Challenge Under New Permitting Law</a></li>
<li><a href="https://www.404media.co/a-black-hole-of-energy-use-metas-massive-ai-data-center-is-stressing-out-a-louisiana-community/">&#x27;A Black Hole of Energy Use&#x27;: Meta &#x27;s Massive AI Data Center Is...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-will-fund-seven-new-gas-plants-to-power-its-7gw-louisiana-data-center">Meta to fund seven new natural gas power plants to fuel AI data ...</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#data centers`, `#energy`, `#regulation`

---

<a id="item-tech-news-13"></a>
### [Fine-Tuned Nemotron 3.5 Decision Cuts Coding-Agent Costs](https://huggingface.co/blog/nvidia/nemotron-decide-handoff) ⭐️ 7.0/10

Researchers fine-tuned Nemotron 3.5 Decision with LoRA to classify each coding-agent turn as READY or NOT\_READY, enabling Switchyard to make a one-way handoff from a capable model to a more efficient model once the main technical uncertainties were resolved. The detector learned from 52,260 balanced, teacher-labeled decisions derived from 1,727 trajectories across 1,338 SWE-rebench tasks; on 13,367 validation decisions, fine-tuning increased agreement with the teacher from 76.00% to 86.95% and macro F1 from 0.748 to 0.859. On Terminal-Bench 2.1, the fine-tuned policy matched the capable model&\#x27;s solve rate—70 versus 69 of 89 tasks across two passes, treated as parity—while reducing actor API spend per pass from $51.58 to $28.79, or 44.2%. On DeepSWE 1.1, a 0.9 READY threshold reduced actor API spending by 39.0%, although the 66.08% solve rate was 2.95 percentage points below the capable model alone; at this setting, the efficient model handled 72.9% of coding requests while accounting for 15.4% of actor API spend. The READY score is a workload-specific threshold rather than a calibrated probability of correctness, and the benchmarks used an internal Nemotron 3.5 Decision base whose weights differ from the public release.

rss · Hugging Face Blog · Dec 17, 22:51

**「Background」** Nemotron 3.5 Decision is an open, customizable 8B model designed to make fast choices among user-defined options, making it suitable for classifying whether an agent is ready to hand off work. In this routing pattern, a stronger model investigates first, then a readiness classifier sends the task and its full conversation history to a more efficient model once the main technical uncertainties are resolved; the resulting READY score is a tunable threshold, not a calibrated probability of correctness. The approach builds on NVIDIA Research’s AgentBaton work, which found that a single, well-timed handoff from a capable model to an efficient one can preserve most accuracy.

**「Practical consequence」** Teams using Switchyard-style routing can materially reduce coding-agent API costs, but should tune the READY threshold and validate solve-rate tradeoffs on their own workloads because the reported evidence is limited to the tested benchmarks and an internal model variant.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/">NVIDIA Nemotron 3 . 5 Decision Brings Fast, Accurate Decisions to AI...</a></li>
<li><a href="https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16">nvidia / NVIDIA - Nemotron - 3 . 5 - Decision -8B-BF16 · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#model routing`, `#fine-tuning`, `#LLM efficiency`, `#coding agents`

---

<a id="item-tech-news-14"></a>
### [Porting Molmo 3 grounding and segmentation to vLLM](https://huggingface.co/blog/allenai/molmo3-vllm) ⭐️ 7.0/10

The Hugging Face post details the work required to port Molmo 3’s attention-based pointing and segmentation capabilities into vLLM’s multimodal inference pipeline. Molmo 3 combines a ViT, connector, and language model, using grounding tokens and dot-product attention over image keys at three granularities: 28×28 pooled patches, 14×14 ViT subpatches, and 3.5×3.5-pixel locations. Pointing proceeds through the sequence &lt;\|PATCH\|&gt;&lt;\|SUBPATCH\|&gt;&lt;\|LOCATION\|&gt;, while segmentation uses a coarse &lt;\|PATCH\|&gt; anchor followed by a &lt;\|MASK\|&gt; token whose combined scores form a mask that is resized to the original image. Supporting these features required changes across vLLM’s preprocessing, multimodal embedding, language-model forward pass, logits, and post-processing stages to carry image mappings, original dimensions, grounding state, and location IDs between components. The implementation uses side channels and temporary fake tokenizer tokens such as &lt;\|PATCH\_591\|&gt; to encode location information, illustrating how vLLM’s standardized pipeline introduces additional engineering constraints for models with tightly coupled multimodal inference behavior.

rss · Hugging Face Blog · Dec 17, 19:24

**「Background」** ...

**「Deployment impact」** The vLLM Omni plugin now lets developers serve allenai/Molmo3-4B with Molmo 3’s pointing and segmentation heads included, making those capabilities available through vLLM’s optimized inference stack rather than requiring a separate serving path.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/allenai/Molmo3-4B">allenai / Molmo 3 -4B · Hugging Face</a></li>
<li><a href="https://allenai.org/blog/molmo3">Molmo 3 : Bringing 3 D understanding and grounding to an open...</a></li>
<li><a href="https://docs.vllm.ai/en/latest/models/supported_models/">Supported Models - vLLM</a></li>
<li><a href="https://huggingface.co/allenai/Molmo3-4B">allenai/ Molmo 3 -4B · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#vLLM`, `#vision-language models`, `#model inference`, `#open source`

---

<a id="item-tech-news-15"></a>
### [Datasette Paper Adds Collaborative Markdown Documents](https://simonwillison.net/2026/Dec/17/datasette-paper/) ⭐️ 6.0/10

In the Datasette Advent Day 17 video, frequent collaborator Alex Garcia demonstrates Datasette Paper, an open-source plugin for collaboratively editing Markdown documents inside Datasette. Multiple authors can edit a document simultaneously, while authors can embed filtered Datasette tables, add custom widgets, and use slash commands to insert custom SQL queries. The demonstration also uses a separate custom embed plugin to render a row from the earthquakes table as a Leaflet-powered map, illustrating how Paper can support richer application-specific views. The plugin’s public repository makes these capabilities available to Datasette users, although the release is presented primarily as a feature demonstration rather than a major standalone update.

rss · Simon Willison · Dec 17, 21:14

**「Background」** Datasette is an open-source platform for exploring and publishing structured data, with a plugin system for adding features such as custom interfaces and charts. Datasette Paper applies that model to collaborative Markdown, using a ProseMirror frontend, SQLite-backed storage in Datasette’s internal database, and real-time synchronization over server-sent events \(SSE\), while supporting embedded data and custom widgets.

**「Practical impact」** Datasette users can now turn a Datasette instance into a collaborative documentation workspace where multiple authors edit Markdown alongside embedded filtered tables, custom widgets, slash-command SQL queries, and, with a custom embed plugin, Leaflet views. The supplied compatibility evidence does not establish Datasette Paper’s readiness for Datasette 1.0, so adopters should verify compatibility before deployment.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/datasette/datasette-paper">GitHub - datasette / datasette - paper · GitHub</a></li>
<li><a href="https://datasette.io/">Datasette : An open source multi-tool for exploring and publishing data</a></li>
<li><a href="https://datasette.github.io/ready-for-datasette/">A continuously updated compatibility scoreboard for Datasette plugins ...</a></li>

</ul>
</details>

**Tags**: `#Datasette`, `#open source`, `#collaborative editing`, `#Markdown`, `#SQL`

---

<a id="item-tech-news-16"></a>
### [Granite Switch 4.1.2 Improves Routing and Adds MCP Tools](https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2) ⭐️ 6.0/10

IBM’s Granite Switch 4.1.2 retrained the Decision adapter for Granite 4.1 8B and 30B with an objective that rewards correct option ranking and confidence calibration, raising overall Jev Decision Index scores from 48.2 to 64.4 for the 8B LoRA and from 53.8 to 67.6 for the 30B LoRA, with similar gains for aLoRA versions. The release supports vLLM’s newly available /v1/systemone endpoint for calibrated routing probabilities and packages query clarification, answerability checks, hallucination detection, and citation generation as functions exposed through an MCP server for any tool-calling model. In an AskIBM lab test, three composed adapters ran on one GPU, added only about 3.5% to the model footprint, and completed a median turn in 3.65 seconds versus 8.5 seconds for the Claude Sonnet 5 routing call; on 1,000 unseen real turns, however, the router matched Claude’s answer-or-route decision 85% of the time. In a separate MT-RAG-UN test, a Claude Opus-based agent using Granite Switch requested clarification in 67 of 78 ambiguous conversations, compared with 31 without it, although the excerpt does not provide the other reported metric values.

rss · Hugging Face Blog · Dec 17, 17:52

**「Background」** Granite Switch is IBM’s modular system for adding specialized capabilities through composable adapters, allowing decision, guardrail, speech, and other task-specific functions to be combined without retraining the underlying Granite model. Versions 4.1.0 and 4.1.1 introduced this adapter-based approach, while 4.1.2 extends it with reusable agent functions exposed through an MCP server, allowing any model or agent with tool-calling support to invoke them as external tools.

**「Impact」** Developers and enterprises can deploy Granite Switch 4.1.2 as a composable Decision router or an MCP server for routing, query clarification, answerability checks, hallucination detection, and citation generation, giving tool-calling agents specialized Granite-backed checks without retraining the frontier model. In IBM’s AskIBM lab, the combined Granite Switch router completed a median turn in 3.65 seconds versus 8.5 seconds for Claude Sonnet 5, but it agreed with Claude on only 85% of 1,000 unseen routing decisions, so its speed gains require task-specific validation.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2">Granite Switch 4 . 1 . 2 : Augmenting Frontier Models with Granite Switch</a></li>
<li><a href="https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2">Granite Switch 4 . 1 . 2 : Augmenting Frontier Models with Granite Switch</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#model routing`, `#MCP`, `#IBM Granite`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vLLM Ascend’s Async EPLB for MoE Load Balancing](https://vllm.ai/blog/2026-12-18-vllm-ascend-eplb) ⭐️ 9.0/10

rss · vLLM Blog · Dec 18, 00:00

**「Background」** In multi-NPU Mixture-of-Experts \(MoE\) serving, skewed token routing can overload a few experts while other NPUs idle; because MoE layers synchronize, one slow NPU raises both time to first token and time per output token. The Expert Parallelism Load Balancer \(EPLB\) replicates hot experts, but production balancing must avoid oscillating placements, move large weights without blocking inference, and remain compatible with static graph replay.

**「Solution」** vLLM Ascend extends upstream EPLB with asynchronous control, movement, and data planes: a worker transfers weights layer by layer, and completed layers are committed only between forward steps, while startup distributes redundant replicas round-robin. Its default STAIR policy models temporal variance, expert covariance, topology, hysteresis, and non-regression, then plans in isolated subprocesses under transfer budgets. HIXL one-sided reads move data directly from remote device memory into aligned receive buffers, while quantization-owned views preserve native FRACTAL\_NZ formats for on-device commits without host staging or format casts. Fixed-shape routing tables are updated in place for ACL Graph safety, and fused gating plus expert mapping produced 37.0%-80.7% lower reported latency on A3; common A2/A3/A5 formats are covered, unsupported ones fail fast, A2 cannot use redundant experts, and mismatched HIXL bindings trigger Gloo. In the author’s single-node 8×A5 DeepSeek-V4.1-Flash test, total throughput rose from 9,784.3 to 10,514.6 tok/s \(+7.5%\) and mean TPOT fell from 105.6 to 97.3 ms \(-7.9%\), with no visible stalls across 11 migrations; the evidence lacks repeated-run uncertainty and policy comparisons.

**「Takeaway」** The author argues that practical MoE balancing on Ascend requires integrating placement, native-format migration, and graph-safe routing rather than optimizing them separately.

**Tags**: `#Mixture-of-Experts serving`, `#expert parallelism`, `#dynamic load balancing`, `#Ascend NPUs`, `#vLLM`

---