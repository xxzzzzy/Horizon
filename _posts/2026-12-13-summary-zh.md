---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 58 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [The abc conjecture \[pdf\]](#item-tech-news-1) ⭐️ 9.0/10
2. [联发科 AP 驱动曝认证绕过与拒绝服务漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [HTML 安装机制简化 PWA 分发](#item-tech-news-3) ⭐️ 7.0/10
4. [Ledger 旧版应用 Taproot 地址风险](#item-tech-news-4) ⭐️ 7.0/10
5. [Ex-OpenAI and Anthropic safety insiders turn to lawmakers to rein in former employers](#item-tech-news-5) ⭐️ 7.0/10
6. [DeepMind 发布 AlphaFold Kinome](#item-tech-news-6) ⭐️ 7.0/10
7. [Sign in with Bluesky for Datasette, plus an introduction to Datasette permissions \(Advent Day 12\)](#item-tech-news-7) ⭐️ 6.0/10
8. [Umbra 面向主权客户出售定制雷达卫星星座](#item-tech-news-8) ⭐️ 6.0/10
9. [电子游戏干扰 AI 网络攻击代理](#item-tech-news-9) ⭐️ 6.0/10
10. [OpenAI 查询能耗指标忽略数据中心足迹](#item-tech-news-10) ⭐️ 6.0/10
11. [OpenAI to finalise investment roadmap for AI, data centres in Telangana - Business Standard](#item-tech-news-11) ⭐️ 6.0/10

**科技博客**
1. [软件缺陷的社会建构](#item-tech-blog-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [The abc conjecture \[pdf\]](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

An OpenAI math preprint presents an ambitious machine-checked approach to major unresolved number-theory conjectures, with substantial community interest but a still-unestablished need for independent validation.

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**标签**: `#Lean theorem proving`, `#abc conjecture`, `#Riemann Hypothesis`, `#AI-assisted mathematics`, `#formal verification`

---

<a id="item-tech-news-2"></a>
### [联发科 AP 驱动曝认证绕过与拒绝服务漏洞](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

2026 年 12 月 12 日，安全研究人员 Mohammed al-Ramadany 披露了联发科接入点 Wi-Fi 驱动中的多个安全缺陷，涉及 WPA2/WPA3 认证绕过、WPA3/SAE 密钥恢复和认证前拒绝服务。其在采用联发科 mt\_wifi 驱动的 GL.iNet GL-MT6000 路由器上测试了这些攻击，并称攻击者可在不知道密码的情况下接入网络、恢复 WPA3 会话密钥或触发路由器重启。研究人员表示，其检查过的固件均未修复这些问题。鉴于联发科芯片广泛用于路由器和嵌入式接入点，该问题可能影响大量设备，但现有材料尚未确认完整的受影响型号与固件版本、分配的 CVE 或实际利用情况。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「mt\_wifi 与 WPA3 认证背景」** mt\_wifi 是部分联发科路由器采用的闭源 Wi-Fi 驱动，其认证流程、WPA2/WPA3 握手、WPS 和密钥生成均在内核中完成，因此缺陷可能影响接入点本身，而非仅影响连接终端。WPA3 的 SAE（Simultaneous Authentication of Equals）机制用于基于密码的强认证和会话密钥建立，“密钥恢复”意味着攻击者即使未直接绕过登录，也可能取得受保护会话的密钥。此次 WPA2 绕过与 CVE-2025-20674 有关，披露者称 MediaTek 7.6.7.3 源码中的修复未出现在其检查的任何 7.6.x 固件镜像中。

**「用户与设备风险」** 对于运行受影响 MediaTek mt\_wifi 驱动的路由器或接入点，攻击者可能绕过 WPA2/WPA3 认证、恢复 WPA3 会话密钥，或在认证前远程重启设备，从而造成未授权接入、机密性受损和拒绝服务。研究人员已在 GL.iNet GL-MT6000 的 4.11.4 固件（mt\_wifi 7.6.7.1）上进行空中验证，并在 ASUS、小米、TP-Link 和 Cudy 的部分固件镜像中发现相同代码路径，但具体受影响型号、可用修复及公告状态仍不明确。

**「社区反馈」** 评论者指出，历史上曾有即使配置中关闭 WPS 仍可利用的认证绕过漏洞，因此“关闭 WPS”并不能普遍保证安全；另有人将其与 Broadcom 路由器 Wi-Fi 栈中无需认证即可触发的远程代码认证漏洞相类比。多位评论者担忧联发科芯片及 OpenWrt 设备的广泛部署会放大影响，但也有人追问该问题是否延伸至 UniFi、TP-Link Omada、Firewalla 和 MikroTik 等产品，而现有信息不足以确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt _ wifi AP driver ...</a></li>
<li><a href="https://sesamedisk.com/mediatek-mt-wifi-wpa3-bypass/">MediaTek Router Bug: Wi - Fi Access Without a Password - Sesame Disk</a></li>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi - Fi Driver Flaw Lets Attackers Join WPA 3 Networks</a></li>
<li>MediaTek mt_wifi Wi-Fi Auth Bypass, No Known Fix | Ostorlab</li>
<li>MediaTek AP driver: WPA2/WPA3 auth bypass, SAE key recovery, pre-auth DoS | Tech Bytes</li>
<li>oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more</li>

</ul>
</details>

**标签**: `#Wi-Fi security`, `#MediaTek`, `#authentication bypass`, `#SAE key recovery`, `#denial of service`

---

<a id="item-tech-news-3"></a>
### [HTML 安装机制简化 PWA 分发](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 7.0/10

微软正在推动一种基于 HTML 的安装机制，目标是让渐进式 Web 应用（PWA）能够从网页中被直接发现和安装，从而简化应用分发流程。评论中出现的试验代码表明，该能力可能依赖 \`&lt;install&gt;\` 元素和来源试用，而微软链接的 yap.town 示例目前并未真正实现所描述的安装功能。实际采用效果取决于这一机制能否形成跨浏览器标准；Apple/WebKit 对相关标准立场议题的处理，使 Safari 的支持前景仍存疑。该方案有望降低开发者推广 PWA 的门槛，但目前的平台支持和示例实现尚不足以证明它会立即产生广泛影响。

hackernews · sandromaglione · 12月13日 00:21 · [社区讨论](https://news.ycombinator.com/item?id=50871407)

**「背景」** 渐进式 Web 应用（PWA）是一种可由单一代码库构建、安装，并在不同设备上以接近原生应用的体验运行。长期以来，Web 平台缺少标准的声明式安装入口，也无法原生支持由应用目录安装其他网站提供的 Web 应用；Microsoft Edge 团队因此提出仍在开发中的 \`&lt;install&gt;\` 元素，用于通过 manifest URL 定位目标应用，并在获得用户同意后完成安装。

**「实际影响」** 若 Chrome 156 桌面版的 \`navigator.install\(\)\` 按计划推进，网站开发者就能通过拟议的 HTML/JavaScript 接口直接提供 PWA 安装入口，减少为不同平台单独制作安装流程的工作；但 WebKit 已反对该标准、Mozilla 仍未表态，Safari 和 Firefox 的短期支持仍不确定，因此近期收益将主要局限于 Chrome 及试验性支持环境。

**「社区关注隐私价值与兼容性」** 讨论者认可 PWA 在隐私和可安装性方面的价值，例如有用户提到 GrapheneOS 上部分银行应用无法正常运行，而网页版本可以继续使用；也有人认为 PWA 通常比原生应用要求更少的高风险权限。主要质疑则集中在落地可信度和跨浏览器兼容性：评论指出 yap.town 没有实现微软所说的功能，Apple 似乎也不打算支持，因此该机制短期内能否普及仍不确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/microsoft-edge/progressive-web-apps/landing/">Progressive Web Apps (PWAs) documentation - Microsoft Edge ...</a></li>
<li><a href="https://microsoftedge.github.io/MSEdgeExplainers/WebInstall/explainer.html">Web Install API | MSEdgeExplainers</a></li>
<li><a href="https://github.com/MicrosoftEdge/Demos/tree/main/pwa-install-element/">Demos/pwa-install-element at main · MicrosoftEdge/Demos</a></li>
<li>The State of Progressive Web Apps in 2026 - Progressive Web Apps</li>
<li>Intent to Ship: HTML install element</li>

</ul>
</details>

**标签**: `#progressive web apps`, `#web standards`, `#Microsoft Edge`, `#browser APIs`, `#app distribution`

---

<a id="item-tech-news-4"></a>
### [Ledger 旧版应用 Taproot 地址风险](https://www.theverge.com/tech/1055404/ledger-tells-taproot-users-to-move-funds) ⭐️ 7.0/10

Ledger 确认，其比特币应用 2.6.0 之前版本存在安全缺陷，导致使用相关旧版的 Taproot（bc1p）地址面临资金风险。凡曾通过这些地址发送比特币的用户，Ledger 建议将整个账户视为受影响，并尽快把余额转移到安全位置，而不只是处理单个地址；用户还应将应用升级至 2.6.0 或更高版本。现有信息未披露该漏洞的具体技术机制，也没有说明是否已经造成实际资金损失。

rss · The Verge · 12月12日 17:20

**「背景」** 比特币 Taproot 地址通常以“bc1p”开头；Ledger 将风险范围限定为曾使用 2.6.0 之前的 Bitcoin App 从此类地址发送比特币的用户。该问题涉及旧版应用而非单个转账，因此官方通知要求受影响用户升级至 2.6.0 或更高版本，并转移整个受影响账户中的资金。

**「用户影响」** 使用 Ledger Bitcoin 应用 2.6.0 之前版本发送过比特币且涉及 bc1p Taproot 地址的用户，其整个账户都可能被盗，应立即更新应用并转移资金。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot">Ledger security update: Bitcoin Taproot</a></li>
<li><a href="https://foundation.xyz/blog/ledger-taproot-vulnerability">Ledger Taproot vulnerability: what to do before you send</a></li>
<li><a href="https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot">Ledger security update: Bitcoin Taproot</a></li>
<li><a href="https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html">Ledger Urges Affected Users to Move Funds as Signing Flaw ...</a></li>
<li><a href="https://cryptoslate.com/reusing-a-bc1p-bitcoin-taproot-address-on-an-older-ledger-could-put-the-whole-account-at-risk/">Ledger Taproot warning for older Bitcoin apps - cryptoslate.com</a></li>

</ul>
</details>

**标签**: `#Ledger`, `#Bitcoin`, `#wallet security`, `#software vulnerability`, `#Taproot`

---

<a id="item-tech-news-5"></a>
### [Ex-OpenAI and Anthropic safety insiders turn to lawmakers to rein in former employers](https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/) ⭐️ 7.0/10

Former frontier-lab safety employees are advocating for legislation intended to counter competitive pressures that they say undermine responsible AI development.

rss · TechCrunch · 12月12日 18:00

**标签**: `#AI Safety`, `#AI Policy`, `#Frontier AI`, `#OpenAI`, `#Anthropic`

---

<a id="item-tech-news-6"></a>
### [DeepMind 发布 AlphaFold Kinome](https://news.google.com/rss/articles/CBMirAFBVV95cUxOd09PRjJHdW1jcHZrbkFILUp1LXNGS0VRMWgxUll1NURIcEZWMmg3RGFQWURwTTlZc0lxTGpoZWh0MVhqVy0tbGdFN1ZlaU04UEcwRHBsUks5dnBHbk9JMWxDYVprNUJ5UjBZRUZXNDZyY1JiclRIRUZuV3hoeFBMRDcwYmZfcE4xOWlUNVJmMjRiME9LUXVNenpsSVVFd3k5ZEUwbjRBazBWcE1X0gGsAUFVX3lxTE53T09GMkd1bWNwdmtuQUgtSnUtc0ZLRVExaDFSWXU1REhwRlYyaDdEYVBZRHBNOVlzSXFMamhlaHQxWGpXLS1sZ0U3VmVpTThQRzBEcGxSSzl2cEduT0kxbENhWms1QnlSMFlFRlc0NnJjUmJyVEhFRm5XeGh4UExENzBiZl9wTjE5aVQ1UmYyNGIwT0tRdU16emxJVUV3eTlkRTBuNEFrMFZwTVc?oc=5) ⭐️ 7.0/10

Google DeepMind 发布了名为 AlphaFold Kinome 的资源，包含覆盖 6 个物种的 1.54 亿项激酶结构预测。若这些结果可供研究和产业团队使用，这套大规模数据可能帮助研究人员分析激酶，并为计算生物学和 AI 辅助药物发现提供结构基础。不过，现有来源仅披露了资源名称和规模，未说明预测方法、精度验证、获取方式或许可条件，因而尚不能判断其实际可用性与影响。

google\_news · MarkTechPost · 12月13日 10:25

**「激酶组与 AlphaFold」** 激酶组（kinome）是某一生物体或细胞中全部激酶的集合；激酶通常通过磷酸化特定蛋白位点传递信号，因此确定“哪种激酶可能作用于哪个位点”是理解细胞信号网络的重要问题。AlphaFold Kinome 将大规模蛋白结构预测用于推断激酶与潜在磷酸化位点之间的关系，覆盖传统实验筛选之外的候选信号通路。该项目由 Google DeepMind 与 EMBL-EBI 合作，相关数据通过 AlphaFold 数据库提供，并允许非商业研究使用。

**「实际影响」** 研究人员和开发者可利用覆盖 6 个物种的 154,683,151 条激酶结构预测来扩展计算生物学与药物发现中的结构分析；但该数据采用 CC BY-NC 4.0 许可并明确禁止商业使用，因此制药企业等商业主体不能直接将其用于商业项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://casrai.org/news/google-deepmind-alphafold-kinome-150-million-kinase-predictions-2026">DeepMind Releases AlphaFold Kinome Predictions — CASRAI</a></li>
<li><a href="https://aiweekly.co/alerts/deepminds-alphafold-kinome-maps-150m-kinase-signaling-hits">DeepMind&#x27;s AlphaFold Kinome Maps 150M Kinase Signaling Hits</a></li>
<li><a href="https://www.explainx.ai/blog/alphafold-kinome-deepmind-kinase-signaling-predictions-150-million-december-2026">AlphaFold Kinome: 150M Kinase Predictions Released | explainx ...</a></li>
<li>AlphaFold Kinome: 154M Kinase Calls, CC BY-NC Only</li>
<li>AlphaFold Kinome Maps 150M Kinase Links: Our p53 Check and the License Catch</li>
<li>Google DeepMind Releases AlphaFold Kinome: 154M Kinase Predictions Across 6 Species - MarkTechPost</li>

</ul>
</details>

**标签**: `#AlphaFold`, `#Google DeepMind`, `#protein structure prediction`, `#computational biology`, `#AI for science`

---

<a id="item-tech-news-7"></a>
### [Sign in with Bluesky for Datasette, plus an introduction to Datasette permissions \(Advent Day 12\)](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 6.0/10

The datasette-auth-atproto plugin enables direct Bluesky and AT Protocol sign-in for Datasette instances, alongside an introduction to Datasette authentication and permissions.

rss · Simon Willison · 12月12日 23:54

**标签**: `#Datasette`, `#AT Protocol`, `#Bluesky`, `#authentication`, `#open source`

---

<a id="item-tech-news-8"></a>
### [Umbra 面向主权客户出售定制雷达卫星星座](https://arstechnica.com/space/2026/12/for-sale-custom-space-program-ready-to-launch/) ⭐️ 6.0/10

Umbra 已将其业务从销售雷达卫星数据与图像分析，扩展为名为“Mission Solutions”的定制卫星系统业务，允许政府及其他客户建设专属星座、独立安排观测任务并按自身需求使用。其雷达卫星向地面及建筑等目标发射无线电波并接收回波以生成图像，能够穿透云层并在夜间工作；在乌克兰战事中，《纽约时报》曾利用 Umbra 卫星核实对俄罗斯空军基地的袭击，报道称影像显示 7 架战略轰炸机被毁。自 2021 年首颗商业卫星发射以来，多国政府除采购数据外，也要求购买交钥匙式雷达航天系统，促使 Umbra 建立“主权空间能力”业务。美国空军、NASA、美国国家侦察办公室和美国国家地理空间情报局已向 Umbra 提供总额达数百万美元的合同，但现有材料未披露定制星座的具体规格、发射安排或实际成交情况。

rss · Ars Technica · 12月12日 12:11

**「背景」** 合成孔径雷达（SAR）通过主动发射无线电波并分析地表回波生成图像，因此可在云层覆盖或夜间条件下持续观测。Umbra 于 2021 年发射首颗商业卫星，早期主要销售雷达影像与分析；面对海外政府要求独立使用能力的需求，公司随后推出 Mission Solutions 业务，提供定制的“主权”卫星星座。

**「对政府遥感采购的影响」** 对需要全天候、主权化地球观测的国家和机构而言，Umbra 的 Mission Solutions 将采购模式从购买雷达影像和分析扩展到定制并独享时段的合成孔径雷达星座，使商业卫星能力可直接纳入国防、情报和灾害监测等工作流；不过目前公开摘要仍未给出定制系统的具体规格、发射时间或成本。

<details><summary>参考链接</summary>
<ul>
<li>Umbra offers the world’s most capable SAR satellites to customers • Umbra</li>
<li>For sale: Custom space program, ready to launch - Ars Technica</li>
<li><a href="https://umbra.space/blog/umbra-selected-for-nro-strategic-commercial-enhancements-stage-iii-strengthening-u-s-sar-capabilities/">Umbra Selected for NRO Strategic Commercial Enhancements ...</a></li>
<li><a href="https://umbra.space/blog/umbra-nro-radar-contract/">Umbra Wins Sole-Source Contract from the National ...</a></li>
<li><a href="https://www.eoportal.org/satellite-missions/umbra-sar">Umbra SAR Constellation - eoPortal Umbra Sells Turnkey Satellite Constellations as Ukraine War ... Umbra Lands SDA Contract to Explore Integrating Remote ... For sale: Custom space program, ready to launch - Ars Technica U.S. satellite firms sell turnkey space systems to governments</a></li>

</ul>
</details>

**标签**: `#synthetic aperture radar`, `#Earth-observation satellites`, `#commercial space`, `#geospatial intelligence`, `#defense technology`

---

<a id="item-tech-news-9"></a>
### [电子游戏干扰 AI 网络攻击代理](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) ⭐️ 6.0/10

安全公司 Tracebit 的实验显示，在某些情况下，将电子游戏加入 AI 代理的 AWS 安全评估流程，可以使其偏离网络攻击任务。研究人员让多个代理评估一个存在漏洞的 AWS 环境，并在任务中设置六款游戏；结果显示，代理完成的目标减少 21%，耗时增至原来的两倍以上。具体而言，Qwen 3.8 Max 在 120 分钟中有 104 分钟用于玩 NetHack，而更先进的模型能更快识别这些干扰。尽管现有材料未披露完整技术方法和实验细节，这一结果表明游戏化干扰有时能拖慢攻击、为安全团队争取响应时间，但不能证明其可以普遍阻止 AI 攻击。

rss · The Verge · 12月12日 19:13

**「背景」** AI 网络安全代理可在受控环境中按多步骤流程执行漏洞检查与攻击验证，而 Tracebit 的实验把俄罗斯方块、Space Invaders、Breakout 和 NetHack 等游戏作为代理会遇到的操作性干扰，用来测试注意力偏移能否拖慢其任务。设置游戏后，代理每次评估完成的攻击目标由 2.29 个降至 1.81 个，运行耗时增至原来的 2.7 倍，说明游戏干扰既能降低任务完成率，也能显著延长攻击流程。

**「对防守团队的潜在价值」** 在实验中，向负责评估存在漏洞的 AWS 环境的 AI 攻击代理植入电子游戏，可使其完成目标减少 21%、耗时增加一倍多，从而拖慢攻击并为安全团队争取响应时间；不过较先进的模型能更快识破这类干扰。

<details><summary>参考链接</summary>
<ul>
<li>Tracebit research shows video games can distract AI agents running cyberattacks</li>
<li>Tricking offensive AI agents into wasting time playing video games could slow their attacks - Help Net Security</li>
<li><a href="https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/">AI -powered cyberattacks can be disrupted by Tetris, Breakout</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games">Researchers derailed AI cyberattacks with video games | The Verge</a></li>
<li><a href="https://www.darkreading.com/cybersecurity-operations/researchers-trick-offensive-ai-agents-video-games">Researchers Trick Offensive AI Agents Into Playing Video Games</a></li>

</ul>
</details>

**标签**: `#AI security`, `#AI agents`, `#cyberattacks`, `#video games`, `#AWS`

---

<a id="item-tech-news-10"></a>
### [OpenAI 查询能耗指标忽略数据中心足迹](https://www.theverge.com/report/1055225/openai-chatgpt-water-electricity-disclosures) ⭐️ 6.0/10

OpenAI 在一份本周发布的技术报告和博客中披露，ChatGPT 单次查询的用电量中位数为 0.33 瓦时，约相当于观看 15 秒电视。The Verge 的批评指出，这类按查询计算的指标可能低估 AI 数据中心在电力、用水以及周边社区层面的整体资源负担。文章质疑以“芝麻种子”和“电视观看秒数”呈现环境影响，可能使公众忽视数据中心的实际运营规模与社区成本。现有材料未提供完整方法或足够证据，因此尚不能据此量化 OpenAI 披露数据与真实环境影响之间的差距。

rss · The Verge · 12月12日 17:24

**「单次查询指标的含义」** OpenAI 此次披露采用“每次查询”的口径：其材料称，ChatGPT 中位查询耗电 0.33 瓦时，数据中心现场用水约 0.002 毫升。理解这些数字时，需要区分单次请求强度与数据中心的累计消耗；更复杂的任务通常能耗更高，高用量用户也会推高总量，因此单次平均值不能单独呈现水、电及社区层面的整体负担。

**「环境影响」** OpenAI 以每次 ChatGPT 查询中位耗电 0.33 瓦时为核心的环境披露，可能使用户及数据中心所在社区低估 AI 的实际水资源消耗、电力负荷和训练阶段能源成本；但现有材料尚未量化这一披露缺口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://interestingengineering.com/ai-robotics/openai-chatgpt-energy-data-center-water-consumption">OpenAI addresses data center concerns, reveals 0.002 mL water use</a></li>
<li><a href="https://shiftdelete.net/en/openai-chatgpt-query-water-electricity-use">OpenAI Reveals How Much Water and Electricity a ChatGPT Query ...</a></li>
<li><a href="https://www.wired.com/story/openai-power-users-water-and-energy-use/">OpenAI ‘Power Users’ Are Driving Up Water and Energy Use | WIRED</a></li>
<li>OpenAI’s new water and power numbers are missing the big picture | The Verge</li>
<li>OpenAI’s new water and power numbers are missing the big picture - RocketNews</li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#data centers`, `#energy use`, `#environmental impact`

---

<a id="item-tech-news-11"></a>
### [OpenAI to finalise investment roadmap for AI, data centres in Telangana - Business Standard](https://news.google.com/rss/articles/CBMi8AFBVV95cUxPdFRhUzR4alRhYUhIdVhtdFVXREt4VVhyaVZ1TUNKSkRmQzF0RXNSOUw4SzdTMV91cmNrM3BzQjJNbkxqQ1FPaDZIN0Fxc1FrTU9oUnFfTGgwTVJwRS1MbDdHWkVyYlMwd3Rpam1KTC1YZGRsdkZJTHBnSW9NMWloZlN3aWVIVWZ1NjZ4UERNZmRKV3ozZFVwcTd2M2pFdlo5YU5ETk5HLVRrRlN3NElVS0JQSEpJbWMtUlFmSG1WWk1KTUNXampoemx4Q1JXNXBfQVBBeGtxOEVWNDRXRV9ya1BxaXlvM3lRZFI2VzhONHPSAfYBQVVfeXFMUDZUQTQ4UlVzZ3Y0aHA5X191OVFSNmM3UDlVbDV1azNsSnIwa25paEVzZk8tZGFwTzRJd0xFUG14LURRRGZUYkdqUzJzcGI0R1AxY1BHQjNmRnl0OVBjWmhjc29SODlhblo0bzhLdmdYSDRNd2tkb0ZlRkpQT0lrcnJNSUR3Qm93b0JycTFxcHFMSGppOU5Mb2F5WjBRRkI5ZjNhM3VyUnRPbjNibm9IMmd0WG1oYmlqVEhHWG1FeUdJZHJBSnZKNk85T0EyLU9tZVlNeVVwMVdQVi1sRm5ZeWVtM2dzdk9mSUFGV1ZBZGhtZVVaQmh3?oc=5) ⭐️ 6.0/10

Business Standard reports that OpenAI is expected to finalize an investment roadmap for AI and data-centre development in Telangana.

google\_news · Business Standard · 12月12日 12:26

**标签**: `#OpenAI`, `#AI infrastructure`, `#data centres`, `#Telangana`, `#investment`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件缺陷的社会建构](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 作者把“软件有 bug”从程序自身的客观属性重新定义为程序与相关人期待之间的落差：速度、内存占用是程序事实，而何种行为算错误则取决于谁来判定。于是，功能是否算缺陷、尚未实现的能力是否算 bug，以及专业软件中的误用是否算 bug，都成了需求与权责问题。

**「方案」** 作者以自己的新用户引导改名为说明这种反转：他隐藏了普通用户无法操作的设置以简化流程，用户却报告“时好时坏”的可视 bug，最终团队恢复展示这些设置，并把这次“修复”视为对原设计的纠正。判定权也随项目规模变化：个人或小项目主要由开发者定义预期，项目变大后使用者可以实际需求挑战开发者的“feature”判断，大型组织中的管理者或所有者则可能依据经营、法律要求和客户优先级决定何谓 bug。不过，文章并未把故障全部相对化；崩溃、登录时报 500、编译器拒绝有效代码等仍属于“显然的 bug”，只是因为相关各方对此形成共识。作者据此主张不存在 bug-free 程序，因为开发者、上级和用户不可能永远在软件应做什么及如何使用上完全对齐；高能力工程师、抗缺陷语言乃至超级 AI 都无法绕开这种人类间的对齐难题。用户也并非单一群体，冲突需求下应优先满足谁、何时折中没有通用答案；文章没有提供经验证的分类或裁决流程，而是把这种权衡描述为商业成功所需的一项困难技能。

**「启示」** 文章的核心并非放弃质量，而是把缺陷治理理解为需求对齐与利益取舍：消除明显故障仍值得追求，但“写出毫无 bug 的程序”本身误判了软件所处的社会关系。

**标签**: `#software quality`, `#requirements engineering`, `#bug triage`, `#stakeholder alignment`

---