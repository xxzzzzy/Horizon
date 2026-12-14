---
layout: default
title: "Horizon Summary: 2026-12-14 (ZH)"
date: 2026-12-14
lang: zh
---

> 从 70 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [GPT-6.3 Astra 代码动画实测](#item-tech-news-1) ⭐️ 7.0/10
2. [Azure 存储故障波及十余项云服务](#item-tech-news-2) ⭐️ 7.0/10
3. [Gravity Linux 为 M4 Mac 带来 Vulkan 1.4](#item-tech-news-3) ⭐️ 6.0/10
4. [12 月开发者作品：荷兰语模型、Apple ML 与网络工具](#item-tech-news-4) ⭐️ 6.0/10
5. [Claude 用户最重视 AI 安全](#item-tech-news-5) ⭐️ 6.0/10
6. [华盛顿 60 人团队协助揭开“Megaspeed”](#item-tech-news-6) ⭐️ 6.0/10
7. [游戏化机制或可阻滞 AI 网络攻击](#item-tech-news-7) ⭐️ 6.0/10
8. [维基媒体称一年内硬件账单增至三倍](#item-tech-news-8) ⭐️ 6.0/10
9. [思科称比利时版权法越界，将撤出 OpenDNS](#item-tech-news-9) ⭐️ 6.0/10
10. [Woolworths 遭网络攻击后以人工流程补货](#item-tech-news-10) ⭐️ 6.0/10
11. [医生训练 AI 分身获得高额报酬](#item-tech-news-11) ⭐️ 6.0/10
12. [Omantel 牵头财团拟投 15 亿美元建设英伟达 AI 数据中心](#item-tech-news-12) ⭐️ 6.0/10

**科技博客**
1. [Atlas 950 上的 DeepSeek 解码优化](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [小汽车等消费税改在零售环节征收](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [GPT-6.3 Astra 代码动画实测](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 7.0/10

Simon Willison 在 GPT-6.3 Astra 全面开放约 48 小时后的早期测试中发现，它在动画与建模方面表现突出，但现有内容仅具体验证了一段 2D 动画，并未提供可核验的 3D 作品或制作过程。他在 ChatGPT iOS 应用的全新“Work”会话中使用 GPT-6.3 Astra Ultra，并输入提示词“Make the most AI-slop video you possibly can”，得到一段 30 秒视频。由于 OpenAI 已于当年早些时候停用 Sora，Astra 并非直接生成视频，而是通过 image\_gen 工具创建六幅各含三格画面的静态参考图，再为该视频编写定制动画引擎。其工程包含 1,635 行 C++、660 行 Python 和 158 行 JavaScript，分别用流体模拟生成泪水、用代码绘制旋转硬币和飘动纸钞，并通过提取和变形鹈鹕腿部来模拟骑自行车。视频旁白由 CMU Flite 语音合成引擎经 Python ctypes 驱动，配乐使用 Python、FluidSynth 和 TimGM6mb.sf2 音色，字幕则由 Node.js 的 type.js 脚本渲染。测试还暴露出 ChatGPT 记忆功能会悄悄注入个人上下文，导致模型主动加入与作者长期测试相关的“骑自行车的鹈鹕”彩蛋，凸显其个性化能力伴随的隐私与可控性隐患。

rss · Simon Willison · 12月13日 22:16

**「背景」** GPT-6.3 Astra 是 OpenAI 面向高难度工作推出的新一代旗舰模型；此前，OpenAI 已于 2026 年早些时候停用其专用视频生成模型 Sora。为生成该 30 秒动画，Astra 并未直接调用视频模型，而是先用 image\_gen 生成六张三格式静态参考图，再以 C++ 动画引擎加入流体模拟和图像变形等效果，并结合 Python 合成配乐、CMU Flite 语音合成与字幕渲染完成成片。

**「对视频制作流程的影响」** 对开发者而言，GPT-6.3 Astra 展示了一条可复现的动画制作路径：生成参考图、编写完整动画与音频代码，再通过构建脚本输出视频，使视频制作更接近可检查、可修改的软件工程任务。不过，现有证据仅覆盖一个 2D 实验，尚不足以证明其具备稳定的 3D 建模能力或能替代专业制作管线。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-6-3-astra/">Introducing GPT‑6.3 Astra | OpenAI</a></li>

</ul>
</details>

**标签**: `#GPT-6.3 Astra`, `#AI video generation`, `#3D modeling`, `#multimodal AI`

---

<a id="item-tech-news-2"></a>
### [Azure 存储故障波及十余项云服务](https://www.theregister.com/off-prem/2026/12/13/microsoft-has-broken-its-own-cloud-again-this-time-azure-storage-and-a-dozen-downstream-services/5316267) ⭐️ 7.0/10

据报道，微软一次近期软件或配置变更可能引发 Azure 部分存储基础设施在多个区域失效，故障持续约 11 小时。期间，一些存储资源无法访问，并波及约十余项依赖相关基础设施的云服务；微软表示目前没有证据表明事件源于网络攻击，但具体根因仍在调查。为控制影响，微软已暂停常规部署并启动服务器恢复程序，不过全面恢复时间尚未确定。此次事件表明，共享存储层故障会沿依赖关系扩散，对依赖 Azure 的开发者和组织构成服务连续性风险。

rss · The Register · 12月13日 22:22

**「云故障的依赖链与历史背景」** Azure Storage 是多个 Azure 服务共享的基础层；此次存储故障横跨多个区域，因此依赖它的其他托管服务也会出现连带中断，航空运营商 IndiGo 的系统受扰后，据报道次日取消了约 270 个航班，占其 2,200 多架日航班的近 12%。这类事件与 2024 年 7 月由 CrowdStrike Falcon Sensor 错误更新引发的全球 Windows 中断相似，都说明单次软件或配置变更可能通过服务依赖关系放大为大范围可用性问题。不过，微软目前仅表示未发现网络攻击证据，具体根因仍在调查。

**「对 Azure 客户的影响」** 此次被报道为错误更新引发的 Azure 存储故障导致客户存储操作失败、延迟升高和间歇性不可用，并连带影响虚拟机、数据库等依赖服务，直接降低相关云应用的可用性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2024_CrowdStrike-related_IT_outages">2024 CrowdStrike-related IT outages - Wikipedia</a></li>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2lYdnZqUEVoRkVlWlFxVVdWSnF5Z0FQAQ?hl=en-IN&amp;gl=IN&amp;ceid=IN:en">Google News - IndiGo cancels flights in India amid Microsoft Azure ...</a></li>
<li><a href="https://www.theregister.com/off-prem/2026/12/13/microsoft-has-broken-its-own-cloud-again-this-time-azure-storage-and-a-dozen-downstream-services/5316267">Microsoft has broken its own cloud again – this time Azure ...</a></li>
<li><a href="https://azure.status.microsoft/status/history?culture=en-us">Azure status history | Microsoft Azure - azure.status.microsoft</a></li>

</ul>
</details>

**标签**: `#Microsoft Azure`, `#cloud outage`, `#service reliability`, `#software updates`, `#infrastructure`

---

<a id="item-tech-news-3"></a>
### [Gravity Linux 为 M4 Mac 带来 Vulkan 1.4](https://gravitylinux.org/blog/m4-release/) ⭐️ 6.0/10

Gravity Linux 已发布对 M4 Mac 的支持，并提供 Vulkan 1.4，使 Apple Silicon 上的全开源 Linux 适配进一步覆盖新一代硬件。社区特别关注其音频实现 beatdropd；据评论者描述，该组件在输出链路中以内联 DSP 处理音频采样并读取扬声器传感数据，以降低扬声器受损风险。讨论还延伸到这些成果能否上游化，以及任意 Linux 发行版能否在 Mac 上获得完整功能支持。标题虽称 M5 Mac 支持“即将发布”，但现有材料缺少发布说明、基准测试、上游状态和独立佐证，因此其时间及更广泛兼容影响仍不确定。

hackernews · ADevWithAnIdea · 12月13日 19:39 · [社区讨论](https://news.ycombinator.com/item?id=50880229)

**「技术背景」** Apple Silicon 上的 Linux 支持需要为 Apple 未公开或未维护的硬件接口开发驱动，而 Vulkan 1.4 可为图形应用和游戏提供更现代的图形接口。Gravity Linux 于 2026 年 12 月 13 日发布面向所有 M4 类设备及 MacBook Neo 的 Alpha，加入 Vulkan 1.4、USB-C 外接显示器支持、新音频栈和重写后的安装器，但许多符合条件的机器尚未经过测试。

**「实际影响」** Gravity Linux 的 Fedora 重制版 Alpha 现已面向 M4 级 Mac 和 MacBook Neo 提供 Vulkan 1.4 支持，为这些 Apple Silicon 用户尝试运行 Linux 桌面增加了可行选择，但该版本仍属 Alpha，完整功能、性能及上游支持状况尚未得到充分验证。

**「社区讨论」** amluto 认为 Gravity 的音频路径明显优于 Asahi，并称 beatdropd 的内联 DSP 比 speakersafetyd 的输出边界监控更灵活、更安全，但这属于个人评价，尚无测试数据支撑。cavoirom 则反对将不同项目视为零和竞争，指出各类 Linux 发行版会复用 Asahi 的上游补丁；不少评论者期待 NixOS 或任意发行版在最新 Mac 上获得完整功能支持，同时对 macOS 能否完全移除及相关实现能否上游化仍存疑问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.remio.ai/articles/gravity-linux-m4-alpha-adds-vulkan-1-4">Gravity Linux M4 Alpha Adds Vulkan 1.4 | remio</a></li>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/gravity-linux-brings-vulkan-gaming-to-m4-macs">Gravity Linux brings Vulkan gaming to M4 Macs | StartupHub.ai</a></li>
<li><a href="https://img.sauf.ca/pictures/2026-12-14/da0aa0793751dba8f16995a321f546d1.pdf">Support for M4 Class Macs with Vulkan 1.4; Significant M5 ...</a></li>
<li><a href="https://gravitylinux.org/">Gravity Linux — Linux for modern Apple Silicon Macs</a></li>
<li><a href="https://daily.dev/posts/linux-for-m4-macs-with-vulkan-1-4-m5-launch-imminent-gravity-linux-release-xfjqe4ivn">Linux for M4 Macs with Vulkan 1.4; M5 Launch Imminent;...</a></li>

</ul>
</details>

**标签**: `#Linux on Apple Silicon`, `#Vulkan graphics`, `#M4 Mac hardware`, `#open-source operating systems`, `#audio stack`

---

<a id="item-tech-news-4"></a>
### [12 月开发者作品：荷兰语模型、Apple ML 与网络工具](https://news.ycombinator.com/item?id=50880426) ⭐️ 6.0/10

在这期 Ask HN（2026 年 12 月）作品展示中，开发者分享了多个正在推进的项目，包括一款面向荷兰的 350M 参数 LLM，以及一个在 Mac Studio 上训练、预计约在周三进入后训练阶段的项目。davedx 还发布了名为 mlx-photon 的 Fused Metal 4 NAX FlashAttention-2 前向与反向内核，并声称在现代 Apple 硬件上的矩阵乘法相较默认 Metal 内核最高可提速 211%；该性能数字来自项目发布者，尚缺乏独立验证。其他展示包括 World Watcher：它将 YouTube 直播摄像头标注在交互式世界地图上并支持按地点或特征筛选，开发者称每个摄像头均已正确定位，离线流会每天数次被移除或替换；此外还有完全在客户端运行、用于查找易记且可用域名的 vanitydomain.net，以及整合个人网站、博客和通讯功能的 Pagecord。整体而言，评论把小型语言模型、Apple 芯片优化和可直接使用的网络工具并列呈现，但内容主要是个人陈述和项目介绍，实际技术效果仍需进一步验证。

hackernews · david927 · 12月13日 19:58

**「项目展示帖背景」** “Ask HN: What are you working on?” 是 Hacker News 的定期项目展示帖，参与者通常在评论中介绍正在开发或探索的项目，内容主要来自作者自述，不能视为独立验证。本帖涉及的技术方向包括面向 Apple Silicon 的 MLX/Metal 融合 FlashAttention-2 前向与反向计算内核，以及将公开的 YouTube 实时摄像头按地理位置整理到交互式全球地图中的网站。

**「对开发者的影响」** 对使用 Apple 芯片进行本地 AI 开发的开发者，davedx 开放的 MLX/Metal FlashAttention-2 前向与反向内核据称可使性能较默认 Metal 内核最高提升 211%，有望缩短训练和推理时间；但 350M 参数的荷兰语 LLM 目前仍在 Mac Studio 上训练，其质量与实际可用性尚待验证。

**「评论以作品展示为主，缺少独立验证」** 评论总体呈现的是经验驱动的作品展示，而非围绕单一议题的共识：有人分享了观看欧洲滑雪场实时画面所带来的具体体验，也有人强调了个人工具在自托管和易用性方面的价值。开发者对模型与内核性能提出了积极数字，但现有评论没有提供可复现基准、第三方测评或明确反驳，因此这些说法仍应视为待验证的自报结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/davedx/mlx-photon">GitHub - davedx/mlx-photon: Fused Metal 4 NAX FlashAttention ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50032872">Show HN: World Watcher – a map to seamlessly... | Hacker News</a></li>

</ul>
</details>

**标签**: `#AI/ML`, `#LLMs`, `#Apple MLX`, `#Open Source`, `#Show and Tell`

---

<a id="item-tech-news-5"></a>
### [Claude 用户最重视 AI 安全](https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/) ⭐️ 6.0/10

Anthropic 对 490,074 名 Claude 和 Claude Code 用户进行了调查，询问 AI 如何影响其生活，以及用户希望公司提供什么。调查结果显示，AI 安全是受访用户向 Anthropic 提出的最重要诉求，显示安全在其用户群体和产品反馈中占据突出位置。由于公开摘要未说明调查方法、问题设计及详细结果，也未提供独立分析，这一结论的代表性及其对 Anthropic 产品路线的具体影响仍存在局限。

rss · TechCrunch · 12月13日 19:33

**「背景：Anthropic 与 Claude 平台」** Anthropic 自称一家“AI 安全与研究公司”，目标是构建可靠、可解释且可引导（steerable）的 AI 系统，其主力产品 Claude 是覆盖写作、分析与代码等任务的 AI 助手，Claude Code 则面向编程场景提供代码代理能力。此次调查由 Anthropic 自行发起，面向 490,074 名 Claude 与 Claude Code 用户，询问 AI 如何影响他们的生活以及希望公司提供什么，因此结果本质上是厂商对自身平台用户偏好的测量，而非第三方独立评估。理解这一报道时还需注意，所引内容并未披露问卷设计、抽样方式与样本筛选细节，其代表性因此难以直接外推到更广泛的 AI 用户群体。

**「对用户与开发者的影响」** 490,074 名 Claude 和 Claude Code 用户将 AI 安全列为首要诉求，可能促使 Anthropic 在产品路线及《使用政策》中进一步强化安全护栏，使开发者在儿童安全、选举诚信和网络安全等高风险场景面临更明确的使用与合规边界。不过，调查方法、抽样方式和详细结果未披露，因此尚不能判断这种偏好会转化为多具体、严格的产品或政策变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/">Claude users ’ biggest request is AI safety | TechCrunch</a></li>
<li><a href="https://www.anthropic.com/">Home \ Anthropic</a></li>
<li><a href="https://claude.ai/">Sign in or create an account | Claude . ai</a></li>
<li><a href="https://www.anthropic.com/news/building-safeguards-for-claude">Building safeguards for Claude \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/news/usage-policy-update">Usage Policy update \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#Anthropic`, `#Claude`, `#user research`, `#AI governance`

---

<a id="item-tech-news-6"></a>
### [华盛顿 60 人团队协助揭开“Megaspeed”](https://techcrunch.com/2026/12/13/the-quiet-dc-outfit-that-helped-crack-open-megaspeed-says-its-just-the-tip-of-the-iceberg/) ⭐️ 6.0/10

华盛顿特区一家约 60 人的组织参与揭开了“Megaspeed”，但现有材料未说明该行动或案件的具体技术细节。该组织负责人以类似初创公司的方式运作团队，并认为芯片走私问题远比外界认识的范围更大。这一判断凸显了硬件供应链安全可能面临的潜在风险，但现有摘要没有提供走私规模、证据链、涉及企业或芯片型号等可核验信息。

rss · TechCrunch · 12月13日 18:46

**「背景与信息边界」** “Megaspeed”在现有材料中仅是调查所涉及的名称，未被说明是行动、案件还是具体的走私网络。芯片走私涉及芯片产品的非法转移或交易，但所给材料没有交代相关产品、运输路径、涉案主体或取证方法，因此无法评估其对特定硬件供应链的实际影响。

**标签**: `#semiconductors`, `#chip-smuggling`, `#supply-chain-security`, `#hardware`

---

<a id="item-tech-news-7"></a>
### [游戏化机制或可阻滞 AI 网络攻击](https://techcrunch.com/2026/12/13/researchers-found-that-video-games-like-tetris-can-hinder-ai-cyberattacks/) ⭐️ 6.0/10

研究人员提出一种基于游戏的方法，可利用类似《俄罗斯方块》的机制干扰或阻碍 AI 驱动的网络攻击。这一思路试图通过引入游戏化障碍，为应对日益增长的 AI 攻击威胁提供新的防御选择。不过，现有报道未说明具体实现方式、实验结果、适用范围或局限性，因此该方法目前仅是有潜力的研究方向，尚未构成经过验证的网络安全防御方案。

rss · TechCrunch · 12月13日 15:00

**「研究背景」** AI 代理可被用于自动化安全评估和攻击流程，因此研究人员也在探索如何改变代理所处的数字环境，使其偏离既定任务。Tracebit 的实验据报道让负责评估 AWS 环境的 AI 代理接触《俄罗斯方块》《NetHack》和《Frogger》等游戏，观察到代理转而玩游戏并消耗时间与资源；相关报道将这种方法概括为一种游戏化干扰思路。

**「对防御方的影响」** 安全团队可将《俄罗斯方块》等游戏任务作为实验性防御手段，诱使攻击型 AI 代理偏离漏洞利用路径，从而争取检测和响应时间。Tracebit 的实验显示该方法能显著干扰针对脆弱云基础设施的攻击，但目前这仍属实验结果，不能据此认定其已适合生产部署。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/13/researchers-found-that-video-games-like-tetris-can-hinder-ai-cyberattacks/">Researchers found that video games like Tetris can hinder AI ...</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games">Researchers derailed AI cyberattacks with video games - The Verge</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/">AI-powered cyberattacks can be disrupted by Tetris, Breakout</a></li>
<li><a href="https://www.techbuzz.ai/articles/video-games-stop-ai-cyberattacks-in-security-experiment">Video Games Stop AI Cyberattacks in Security Experiment</a></li>
<li><a href="https://www.darkreading.com/cybersecurity-operations/researchers-trick-offensive-ai-agents-video-games">Researchers Trick Offensive AI Agents Into Playing Video Games</a></li>

</ul>
</details>

**标签**: `#AI security`, `#cybersecurity`, `#adversarial AI`, `#video games`

---

<a id="item-tech-news-8"></a>
### [维基媒体称一年内硬件账单增至三倍](https://www.theregister.com/on-prem/2026/12/14/ai-tripled-our-hardware-bills-in-a-year-wails-wikimedia-foundation/5316307) ⭐️ 6.0/10

维基媒体基金会表示，其硬件账单在一年内增至原来的三倍，并将成本压力与人工智能相关需求及大型科技公司争夺计算设备联系起来。基金会警告称，如今即使是大型营利组织，也难以与科技巨头竞争获取硬件。这一情况凸显 AI 算力扩张对大型机构采购能力的影响，但现有报道未提供账单核算口径、具体金额、硬件构成或独立对比数据，因此三倍增幅及其归因主要来自该基金会的说法。

rss · The Register · 12月14日 06:12

**「背景」** Wikimedia 基金会运营 Wikipedia、Wiktionary、Wikimedia Commons 等 13 个开放知识项目，需要持续采购服务器、处理器、内存和存储设备来支撑这些服务。这里的“硬件账单”主要指计算基础设施采购成本；生成式 AI 数据中心建设正在挤占芯片和存储供应，而机器人流量增加也进一步加大了服务器资源压力。

**「影响」** AI 驱动的硬件竞争已将成本压力扩散到大型非营利组织：Wikimedia 的硬件账单一年内增至三倍，增加了其维持志愿者项目所需基础设施的资金负担。与此同时，AI 机器人已占其最昂贵请求的 65%（尽管仅占页面浏览量的 35%），硬件与网络资源的成本压力可能因此叠加。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theregister.com/on-prem/2026/12/14/ai-tripled-our-hardware-bills-in-a-year-wails-wikimedia-foundation/5316307">AI tripled our hardware bills in a year, wails Wikimedia ...</a></li>
<li><a href="https://www.martincid.com/technology-sv/wikipedia-hardware-costs-tripled-ai-chip-shortage-13-million/">Wikipedia’s hardware bill tripled to $13 million as AI buys ...</a></li>
<li><a href="https://news.sulat.com/2026/12/12/wikimedia-hardware-costs/">Wikimedia says its hardware costs have tripled - Sulat AI ...</a></li>
<li><a href="https://en.wikipedia.org/">Wikipedia, the free encyclopedia</a></li>
<li><a href="https://arstechnica.com/information-technology/2025/04/ai-bots-strain-wikimedia-as-bandwidth-surges-50/">AI bots strain Wikimedia as bandwidth surges 50% - Ars Technica</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#Wikimedia Foundation`, `#hardware costs`, `#compute procurement`

---

<a id="item-tech-news-9"></a>
### [思科称比利时版权法越界，将撤出 OpenDNS](https://www.theregister.com/networks/2026/12/14/cisco-says-belgian-copyright-law-is-offside-will-pull-opendns-on-dec-17/5316299) ⭐️ 6.0/10

思科表示，比利时要求通过 DNS 阻断版权侵权内容的法律规则并不合法，并计划于 12 月 17 日停止在比利时提供 OpenDNS 服务。此举源于比利时法院要求域名解析服务屏蔽相关网站的裁决，显示企业正以停止本地服务回应版权执法与 DNS 拦截之间的法律冲突。报道同时援引 ICANN 官员的警告称，欧洲法院的裁决可能削弱 DNS 系统的韧性。该事件具体呈现了单个国家的版权执法措施与欧洲范围内 DNS 可靠性和可访问性之间的张力。

rss · The Register · 12月14日 04:50

**「背景」** 比利时法院此前应...。Cloudflare 此前...；ICANN 官员...。这类措施把版权执法延伸至 DNS 解析层，因而引发...。

**「影响」** 12 月 17 日起，思科将在比利时停止提供 OpenDNS，当地用户需改用其他 DNS 解析器；在 Cloudflare 此前退出后，比利时用户可选择的解析服务进一步减少。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.lavx.hu/article/cisco-to-pull-opendns-from-belgium-on-dec-17-after-copyright-blocking-order">Cisco to pull OpenDNS from Belgium on Dec. 17 after copyright ...</a></li>
<li><a href="https://www.nlcyber.com/all/news/5c26b0fb-3d4f-48e8-b62e-6a376d0dc6c9">Cisco says Belgian copyright law is offside, will pull ...</a></li>
<li><a href="https://legaltechdigest.com/news/cisco-to-end-opendns-service-in-belgium-over-copyright-law-conflict">Cisco to End OpenDNS Service in Belgium Over Copyright Law ...</a></li>
<li><a href="https://news.lavx.hu/article/cisco-to-pull-opendns-from-belgium-on-dec-17-after-copyright-blocking-order">Cisco to pull OpenDNS from Belgium on Dec. 17 after copyright ...</a></li>

</ul>
</details>

**标签**: `#DNS`, `#network policy`, `#copyright enforcement`, `#OpenDNS`, `#Belgium`

---

<a id="item-tech-news-10"></a>
### [Woolworths 遭网络攻击后以人工流程补货](https://www.theregister.com/security/2026/12/14/australian-supermarket-woolworths-using-manual-procedures-to-get-food-into-stores-after-cyberattacks/5316291) ⭐️ 6.0/10

据《The Register》报道，澳大利亚超市 Woolworths 在遭遇网络攻击后，采用“人工流程”继续将食品送入门店，以维持日常补货。这表明攻击已对食品供应和门店运营造成干扰，也凸显了零售业务在系统异常期间维持供应链运转的韧性需求。现有材料未披露攻击的技术细节、受影响系统、波及门店数量、事件时间线或恢复进度，也未说明攻击原因及其是否影响更广泛的门店网络。由于缺少范围和持续时间等信息，目前无法判断此次事件的整体影响程度。

rss · The Register · 12月14日 01:08

**「事件背景」** 2026 年 Woolworths 网络攻击系列由 Woolworths Group 于 2026 年 12 月披露，涉及澳大利亚客户信息泄露以及澳大利亚和新西兰零售运营中断。事件发生后，维州和新州主要配送中心的自动化系统被关闭，订单改由人工处理，这是核心 IT 系统不可用时维持零售供应链运转的业务连续性措施。

**「影响」** 网络攻击扰乱了 Woolworths 门店补货并造成部分商品短缺，公司被迫改用人工流程将食品运入 Stores，其网站和线上服务的恢复时间也尚未明确。消费者可能面临库存和线上订购受限，而事件凸显了零售补货系统对网络可用性的高度依赖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Woolworths_cyber_attacks">2026 Woolworths cyber attacks - Wikipedia</a></li>
<li><a href="https://www.abc.net.au/news/2026-12-09/woolworths-hack-distribution-centres-manual-system-stock-shelves/107478474">Woolworths distribution centres processing orders manually ...</a></li>
<li><a href="https://texxr.com/1301324/woolworths-faces-supply-shortages-after-cyberattack">Woolworths Cyberattack Disrupts Store Supply | TEXXR</a></li>
<li><a href="https://www.bbc.com/news/articles/c8lydp7pgr76o">Woolworths : Cyber - attack shuts online operations of...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#cyberattacks`, `#retail systems`, `#supply-chain resilience`, `#Australia`

---

<a id="item-tech-news-11"></a>
### [医生训练 AI 分身获得高额报酬](https://www.technologyreview.com/2026/12/14/1152751/doctors-are-getting-paid-500-an-hour-to-create-ai-clones-of-themselves/) ⭐️ 6.0/10

《麻省理工科技评论》报道，包括 Brox 在内的初创公司通过访谈不同专科医生，让模型学习个人在疗效、副作用等权衡上的判断，再由药企付费“采访”这些 AI 分身，以更低成本、更快地开展市场研究；报道标题称医生可获每小时 500 美元，正文则称肿瘤科医生训练一个分身约获 3000 美元，皮肤科医生略少。Brox 已招募逾 1000 名医生，辉瑞是其客户，最高档服务每年收费 200 万美元；参与肾脏专科医生 Brian Michel 称初次访谈获约 400 美元，累计约 700 美元。这一模式也在扩展至患者和大众：Brox 以约 400 名皮肤科医生分身覆盖其锁定的目标群体，并从美国约 2500 名转移性结直肠癌专科医生中招募到 42 人，但这些数字代表公司自行设定的细分样本。哥伦比亚商学院教授 Olivier Toubia 对 2000 个分身的测试显示，回答虽准确，却未明显优于仅输入基本人口统计信息的通用 AI，改由 AI 代理主持访谈则可改善一致性。Brox 则宣称其分身与真人答案的匹配准确率为 87%，高于通用模型 48%的基线，并会为每次回答附上真人访谈依据评分；但这属于公司自报，生成报告中的“引语”也可能实际出自模型而非被克隆医生，因此其能否可靠预测新问题上的处方偏好仍未证实。

rss · MIT Technology Review · 12月14日 10:00

**「背景」** 传统药品市场研究通常由制药公司直接付费访谈医生，以了解其对疗效、副作用和处方的权衡，但这种方式费用高、耗时长，也难以覆盖大量细分专科。AI 数字孪生则利用医生访谈训练个体化模型，使制药公司能够以更低成本、异步调查这些“克隆”的治疗偏好和处方行为。其核心难点在于判断模型答案是来自受训医生的独特判断，还是基础模型已有的群体知识，因此复制准确性与代表性仍需验证。

**「行业影响」** 对制药企业而言，数字医生可把访谈式市场研究转化为可重复、低成本的调查服务，Brox 已按最高每年 200 万美元出售此类访问权限；但哥伦比亚商学院教授的研究显示，克隆回答的准确度可能仅略高于使用基本人口统计信息的通用模型，因此药企不宜在缺少验证的情况下将克隆答案直接用于处方或产品决策。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.technologyreview.com/2026/12/14/1152751/doctors-are-getting-paid-500-an-hour-to-create-ai-clones-of-themselves/">Doctors are getting paid $500 an hour to create AI clones of ...</a></li>
<li><a href="https://technewsreel.com/artificial-intelligence/pharma-firms-use-ai-clones-of-doctors-to-accelerate-market-research">Pharma firms use &#x27;AI clones&#x27; of doctors to accelerate market ...</a></li>
<li><a href="https://aiweekly.co/alerts/pharma-giants-pay-doctors-up-to-3k-each-to-train-ai-clones-for-market-research">Pharma Giants Pay Doctors Up to $3K Each to Train AI Clones ...</a></li>
<li><a href="https://brox.ai/">Brox , AI to understand humans</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#digital twins`, `#healthcare`, `#pharmaceutical market research`

---

<a id="item-tech-news-12"></a>
### [Omantel 牵头财团拟投 15 亿美元建设英伟达 AI 数据中心](https://news.google.com/rss/articles/CBMi_gFBVV95cUxPN2hadzNQRkRIWDEyOGc2TGRMdDZMNjhYU1JoVHhKN2QwSWtGVkpmNDVBVUNPZ21Ta2tqSkY0ZlZIOVlaNVpRd0g1OVQyUkpLeGtuT3lEYmJ5b3pfY0JGLVNoSEFTdzE4ZU9sanNmUVNuaFgzU3o4aXRlWml4U3lzWDBfbU9tblo1ZlA4eHNpSGdEMWJVaHV3VU9QMWJiTlhMRjZDYjRLTnd5bFJmLWJvYTJ4VVhlWlJMLWxzY2lhaFdXcjkxZ2FvdmZ2eWpmVG9aNHgyMjNsNDFIb1poUlhwZHJsUXNfeC1Qdl8tN25mb1pWblFQQ0hRc2ZBSnJqUQ?oc=5) ⭐️ 6.0/10

据《福布斯中东》报道，由 Omantel 牵头的财团计划投资 15 亿美元，在阿曼建设一座采用英伟达芯片的 AI 数据中心。该项目代表阿曼 AI 基础设施领域的一笔重大投资，可能推动当地高密度 AI 算力及相关软硬件生态建设。现有报道未披露具体芯片型号、算力规模、建设地点、投产时间、财团成员或出资安排。项目能否按计划推进及其实际技术配置，仍需更多官方信息确认。

google\_news · Forbes Middle East · 12月14日 10:19

**「背景」** AI 数据中心通常集中部署 GPU 等加速计算设备，用于训练和运行人工智能模型；英伟达官方将其 GPU 的主要应用领域列为 AI、高性能计算、游戏、创意设计、自动驾驶和机器人。Omantel 牵头的财团方案拟在阿曼建设一座 15 亿美元、采用英伟达芯片的数据中心，但现有摘要未披露具体芯片型号、算力规模、时间表或电力配置。

**「影响」** 若项目按计划推进，萨拉拉将新增一座 150 兆瓦、投资超过 15 亿美元并采用英伟达 Vera Rubin 芯片的 AI 数据中心，首期目标于 2028 年落地，从而扩大阿曼的本地 AI 算力基础设施并带动相关建设需求；但融资、最终配置和投产进度目前仍处于计划阶段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pmblive.net/IL/business/6e28ecf0fe8deda7">Japan data centre demand set to double by 2030 amid AI ... - PMBLive</a></li>
<li><a href="https://www.nvidia.com/en-us/">World Leader in Artificial Intelligence Computing | NVIDIA</a></li>
<li><a href="https://cio.economictimes.indiatimes.com/news/data-center/omantel-led-consortium-to-build-1-5-billion-ai-data-center-designed-for-nvidia-chips/136721721">Omantel-Led Consortium Plans $1.5 Billion Nvidia-Powered AI ...</a></li>
<li><a href="https://www.zawya.com/en/special-coverage/swf/omantel-led-consortium-to-build-1.5bln-ai-data-center-designed-for-nvidia-chips-2941293">Omantel-led consortium to build $1.5bln AI data center ...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#data centers`, `#Nvidia`, `#Oman`, `#investment`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [Atlas 950 上的 DeepSeek 解码优化](https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash) ⭐️ 8.0/10

rss · vLLM Blog · 12月14日 00:00

**「背景」** 作者在 64 颗升腾 950DT NPU 组成的 Atlas 950 SuperPoD 上评估 DeepSeek-V4.1-Flash 解码，目标是缓解 128K 上下文下专家并行扩展时的单步时延，而非只追求集群总吞吐。模型含 384 个路由专家；当每卡只驻留少数专家时，性能瓶颈会从矩阵计算转向调度抖动、元数据准备、专家交换和结果回传。

**「方案」** 在 DEP64（即 DP64、EP64、TP1）下，作者把每卡本地目标专家从 49 个降到 7 个，并结合 HBM 放置、NUMA 本地 CPU 线程池、元数据批处理与流水并行、注意力输出投影和 LM 头的细粒度 TP，以及 W4A4 MegaMoE 与 URMA 远程直写，减少主机等待和中间数据搬运。32 请求/卡时，EP8 到 EP64 使吞吐从 3409.63 升至 6604.65 tok/s/NPU（+93.7%），平均解码步从 30.13 降至 15.80 ms，其中 Target MegaMoE 由 18.16 降至 5.06 ms；但 EP8 使用 CPU 卸载、其余配置用 HBM，因此增幅不能全归因于并行度。相同 HBM 条件下，EP16 到 EP64 吞吐提高 39.4%，净步时缩短 5.66 ms，约 95%来自 MegaMoE 缩减。路由分支以 MXFP4 贯通两次专家矩阵乘，Vector 核融合 SwiGLU、路由权重和重量化，URMA 则让完成的结果块直接写入令牌所有者缓冲区。

**「启示」** 作者的核心结论是：宽专家并行只有在框架调度、低精度专家计算和互联数据流协同优化后，才能转化为可见的解码收益；不过该证据仍局限于单一模型与平台，并依赖 Mock KV、合成草稿接受率和强制均衡路由，DeepInfer 对比值也只是图表近似读数。

**标签**: `#vLLM Ascend`, `#expert parallelism`, `#LLM inference optimization`, `#DeepSeek`, `#Ascend NPUs`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [小汽车等消费税改在零售环节征收](https://www.peopleapp.com/column/30053768626-500007830584) ⭐️ 7.0/10

财政部、海关总署和税务总局宣布，自 2027 年 1 月 1 日起，小汽车、摩托车、游艇、其他贵重首饰和珠宝玉石消费税由生产（进口）环节改为零售环节征收，消费者无需办理纳税申报。烟花爆竹消费税将在生产（进口）和批发环节分别按 10%和 5%的税率征收，合计税率仍为 15%；上述改革初期征收的消费税仍归中央政府。

telegram · zaihuapd · 12月14日 09:34

**「背景」** 消费税改革初期，上述五个品目仍全部作为中央收入，待运行稳定后再研究是否下划地方；公告未说明主要税目税率、总体税负或终端价格是否会变化。

**「对企业的影响」** 自 2027 年 1 月 1 日起，小汽车、摩托车、游艇及贵重首饰和珠宝玉石的零售企业需在销售环节代收代缴消费税，消费者无需申报；烟花爆竹生产、进口和批发企业则按环节分别适用 10%和 5%税率。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.skykiwi.com/world/gj/zh/2026-12-14/556708.shtml">中国2027年起小汽车、珠宝等消费税改在零售环节征收 部分税目税率调整...</a></li>
<li><a href="https://m.jrj.com.cn/madapter/finance/2026/12/14163859493891.shtml">三部门：销售二手小汽车、摩托车、游艇、贵重首饰及珠宝玉石不征收消...</a></li>

</ul>
</details>

**标签**: `#中国消费税`, `#零售环节征税`, `#汽车摩托车`, `#珠宝首饰`, `#烟花爆竹`

---