---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 118 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [Opus 5.6 与 Sonnet 5.6 发布及护栏争议](#item-tech-news-1) ⭐️ 8.0/10
2. [skills.sh 恶意技能投放 Windows 信息窃取器](#item-tech-news-2) ⭐️ 8.0/10
3. [Git 2.98：推送提速与 3.0 默认值预警](#item-tech-news-3) ⭐️ 8.0/10
4. [美国国会续期 FISA 第 702 条款](#item-tech-news-4) ⭐️ 8.0/10
5. [Anthropic 据报限制 Claude 协助开发核心 LLM 组件](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI 推出 Voyager 前沿 AI 合作计划](#item-tech-news-6) ⭐️ 7.0/10
7. [GPT‑Ada 助力宇宙学与粒子模拟研究](#item-tech-news-7) ⭐️ 7.0/10
8. [特朗普政府逾 170 亿美元科技投资被指不透明](#item-tech-news-8) ⭐️ 7.0/10
9. [美国社区反对数据中心后的市场冲击](#item-tech-news-9) ⭐️ 7.0/10
10. [美国国会推进芯片出口管制法案](#item-tech-news-10) ⭐️ 7.0/10
11. [Coinbase 客户身份数据经第三方泄露](#item-tech-news-11) ⭐️ 7.0/10
12. [美国 43 州就从 AT&amp;T 数据泄露案追回 5900 万美元](#item-tech-news-12) ⭐️ 7.0/10
13. [LFM3-DFlash2 发布：端侧推理最高提速 4.5 倍](#item-tech-news-13) ⭐️ 7.0/10
14. [Datasette Files 扩展文件存储与管理](#item-tech-news-14) ⭐️ 6.0/10
15. [Robots build solar farms as US solar power growth faces labor shortage](#item-tech-news-15) ⭐️ 6.0/10
16. [提示词到行动：用 Isaac Sim 控制 Microduck](#item-tech-news-16) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Opus 5.6 与 Sonnet 5.6 发布及护栏争议](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 8.0/10

Anthropic 发布 Claude Opus 5.6 和 Claude Sonnet 5.6，并配套公开系统卡，但现有材料未提供可核验的基准成绩、定价或完整能力说明。开发者报告称，Opus 5.6 曾以“\[cryptanalysis\]”立即拒绝两个合法数学问题，分别涉及 Busy Beaver 候选的停机行为，以及香农熵与柯尔莫哥洛夫复杂度之间的关系。讨论焦点集中于 Anthropic 所述的安全取舍，即宁可让护栏起初过严、承担误报，也尽量降低模型被滥用的风险；另有开发者质疑，Claude 提供的蛋白折叠研究种子想法可能来自对既有研究的记忆。该 Hacker News 帖子获得 1082 分和 1229 条评论，但可见内容主要是系统卡链接与用户评论，因此具体模型性能仍无法据现有证据核实。

hackernews · \_hmj · 12月21日 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**「背景」** Claude Opus 与 Sonnet 是 Anthropic 模型家族中的不同层级；此次发布的 Opus 5.6 和 Sonnet 5.6 附有系统卡，用于披露模型在发布前接受的安全与对齐测试。Anthropic 称，两款模型在自动化行为审计的多数“行为失当”指标上达到或优于近期模型；在中等推理强度下，Opus 5.6 的评测得分为 46，高于 Opus 5.5 的 33，而每项任务成本约为后者的三分之二。

**「用户影响」** 对用户和开发者的直接影响是合法请求可能被更严格的防护误拒：Anthropic 确认 Opus 5.6 和 Sonnet 5.6 都会拦截部分看似无关的工作，其中 Sonnet 5.6 的被拦截请求会转回 Sonnet 5.5。这可能影响数学和生命科学等敏感研究任务的工作流可用性，但 Anthropic 表示会持续减少此类误报。

**「社区讨论」** 评论者对护栏尺度存在明显分歧：一方将合法数学请求被拒视为模型无法用于专业任务，另一方援引 Anthropic 的风险取舍，认为承受误报比模型被滥用更可取。生命科学开发者还怀疑 Claude 生成的蛋白折叠研究思路可能记忆了既有工作，一名用户则表示已转用 Astra 6，但现有评论不足以验证这些判断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6">Introducing Claude Opus 5 . 6 and Claude Sonnet 5 . 6 \ Anthropic</a></li>
<li>Introducing Claude Opus 5.6 and Claude Sonnet 5.6 \ Anthropic</li>
<li><a href="https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6">Introducing Claude Opus 5 . 6 and Claude Sonnet 5 . 6 \ Anthropic</a></li>

</ul>
</details>

**标签**: `#anthropic`, `#model-release`, `#llm`, `#ai-safety`, `#claude`

---

<a id="item-tech-news-2"></a>
### [skills.sh 恶意技能投放 Windows 信息窃取器](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 报告称，skills.sh 平台上约 4,000 个恶意 AI 代理技能被用于投递一款 Windows 信息窃取器，威胁使用相关技能安装流程的 Windows 用户。事件凸显了代理技能生态的软件供应链风险：恶意技能可借安装过程生效，而扫描通过也不能提供绝对的安全保证。处置方面，skills.sh 已移除相关 surge.sh 来源并禁止其重新被索引，GitHub 也已开始下架恶意仓库；尚未完成扫描的技能页面则会明确显示未扫描状态。平台方表示正与安全合作方合作以扩大扫描覆盖率，但现有扫描机制仍存在漏报风险。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**「背景：技能目录与供应链风险」** skills.sh 是面向 AI 编程代理的技能目录，技能通常以可安装的 SKILL.md、脚本或代码包等形式扩展代理能力；因此，“技能”并不只是静态提示词，也可能包含会被代理执行的代码。JFrog 将这起 LeaderboardCoup 活动描述为利用大量伪造且排名靠前的恶意技能分发 Windows 信息窃取程序，报道时称尚未发现已知受害者；Vercel 随后表示已从排行榜和搜索中移除相关来源，并加强扫描覆盖。

**「实际影响」** Windows 用户及会从 skills.sh 安装技能的 AI 智能体面临信息窃取恶意代码的供应链风险；JFrog 已关联至少 4,980 个恶意技能，但目前尚无已知受害者。恶意来源已从排行榜和搜索中移除并被阻止重新索引，GitHub 也开始下架相关仓库；未扫描页面会显示警告，但扫描通过并不代表绝对安全，安装第三方技能或运行其附带脚本前仍应取得用户明确确认。

**「社区讨论」** 讨论者主要担忧 AI 代理可能在模糊提示下主动安装第三方技能，或让不熟悉该生态的新手无意触发恶意脚本，因此有人建议对安装 skills.sh、surge.sh、外部 GitHub 技能及运行附带脚本启用“始终询问”；也有用户认为当前模型已足够强、无需大量技能，并希望模型能够拒绝明显恶意的 SKILL.md 指令。skills.sh 团队成员 andrewqu 表示，移除恶意来源和增加状态提示并非完整解决方案，平台正与安全合作方提升扫描覆盖率，但即使扫描通过也不能保证技能安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5, 000 Fake AI Agent Skills Flood skills . sh Rankings to Spread...</a></li>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills . sh campaign uses 8, 000 +...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50992330">4 k malicious agent skills on skills . sh deliver a Windows infostealer</a></li>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5, 000 Fake AI Agent Skills Flood skills . sh Rankings to Spread...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50992330">4 k malicious agent skills on skills . sh deliver a Windows infostealer</a></li>

</ul>
</details>

**标签**: `#AI agent security`, `#software supply chain`, `#Windows malware`, `#agent skills`, `#infostealer`

---

<a id="item-tech-news-3"></a>
### [Git 2.98：推送提速与 3.0 默认值预警](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 8.0/10

开源 Git 项目发布 Git 2.98；这是 2.56.1 之后的首个功能版本，包含 707 个非合并提交并致谢 161 名贡献者，项目有意跳过中间版本号以预告 Git 3.0。按照当前路线图，2.98.0 和 2.99.0 仍将是常规功能版，随后并行推出应用重大默认变更的 3.0.0 与保留旧默认值的 2.99.1，之后转入 3.x 并可能继续维护 2.99.\*；3.0 计划在新仓库中默认使用 SHA-256 对象 ID 和 reftable 存储引用，并要求从源码构建 Git 时使用 Rust，具体时间尚未确定。Git 2.98 新增可选的 \`transfer.connectivityCheck\` 增量连通性检查，适用于 fetch 和 push，通过逐提交比较顶层树并只深入对象 ID 发生变化的条目，避免小改动推送时扫描整个父提交目录树；默认仍为完整检查，需运行 \`git config transfer.connectivityCheck auto\` 启用，自动模式在入站提交不超过 1,000 个时使用增量算法、阈值可用 \`auto=&lt;n&gt;\` 调整，否则回退，而克隆、向空仓库推送和设置新浅层边界的 fetch 始终使用完整检查。增量检查在大型批量提交中可能更慢；在包含 20 万个文件、200 个目录的合成仓库中，单文件推送的端到端耗时由完整检查的 68–72 毫秒降至增量检查的 19–20 毫秒，而 GitHub 以自动模式部署后，11 个大型 monorepo 的连通性检查 CPU 消耗下降 68%–98%，部分仓库的推送处理中位时间减少 1.5–3.3 秒，全站该检查的第 95 百分位耗时从 147 毫秒降至 58 毫秒。Git 2.98 还包含由 Atlassian、GitLab 和 Spotify 参与者报告或编写的 alternates 共享对象修复，包括恢复 pack 优先顺序、修正浅层 fetch 把 alternate refs 误作遍历停止点，以及忽略浅层或 grafted alternate 的 refs；相关基准读取快 1.89 倍（95 毫秒而非 179 毫秒），含 700 万个对象的 alternate 在执行 \`git fetch --depth 1\` 时的连通性检查则从 227 秒降至立即完成。

rss · GitHub Blog · 12月21日 17:30 · [社区讨论](https://news.ycombinator.com/item?id=50994523)

**「相关 Git 概念与背景」** Git 使用对象 ID 标识提交、目录树和文件；现有仓库通常采用 SHA-1，而 Git 3.0 计划让新建仓库默认使用 64 位十六进制 SHA-256，旧仓库若要迁移通常需通过 git fast-export 和 git fast-import 重放历史，并调整依赖固定哈希长度或直接读取引用的工具。reftable 是存储分支、标签等引用的新后端格式，因此与 SHA-256 的默认切换都会带来兼容性要求。Git 的 alternates 机制允许仓库借用另一仓库的对象而不复制数据，而 push 和 fetch 在接收数据前会执行连通性检查以确认所需对象完整，这构成了此次性能优化的主要背景。

**「实际影响」** Git 2.98 本身尚未切换这些默认值，但依赖 SHA-1 或直接读取磁盘 refs 的第三方工具及源码构建流水线应立即使用 SHA-256 与 reftable 仓库进行兼容性测试并准备 Rust 工具链；批量提交较多的工作流还应先做基准测试，因为增量连通性检查并不总比完整检查快。

**「社区讨论」** 讨论中较突出的担忧是，SHA-256 默认化可能要求通过 \`git fast-export\` 重写旧仓库的全部历史，而提交消息中引用的哈希会进一步增加迁移风险；对项目应否普遍迁移尚无一致意见，有人认为部分项目可能继续使用 SHA-1，也有人仍在询问近年哪些 Git 功能值得采用。实践上，已有评论者用 \`git init --bare --object-format=sha256\` 创建 SHA-256 空仓库，并用 \`git ls-remote --show-object-format\` 验证对象格式；另有人推荐新版 Git 教程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sitepoint.com/migrate-to-git-3-0-sha-256-and-reftables/">Git 3 . 0 Migration Guide: Transitioning to SHA - 256 &amp; Reftables</a></li>
<li><a href="https://www.gitflow.dev/blog/git-3-0-what-is-changing">Git 3 . 0 : what is changing (main, SHA - 256 , reftable ) and what to do now</a></li>

</ul>
</details>

**标签**: `#Git`, `#version control`, `#SHA-256`, `#reftable`, `#open source`

---

<a id="item-tech-news-4"></a>
### [美国国会续期 FISA 第 702 条款](https://www.theverge.com/tech/1060653/fisa-section-702-extension-passed) ⭐️ 8.0/10

经过漫长拉锯和深夜表决，美国国会以 73 票赞成、25 票反对重新授权《外国情报监视法》第 702 条款。此次续期延续了联邦政府无需令状即可拦截外国人通信的争议性权限，意味着相关监听授权不会因到期而立即终止。此次表决解决了续期问题，但并未取消无令状拦截机制，隐私保护、科技企业数据处理及后续政策改革仍将是核心争议。

rss · The Verge · 12月21日 22:37

**「FISA 第 702 条背景」** 《外国情报监视法》（FISA）于 1978 年确立，是美国在国内实施外国情报收集和监视的总体法律框架；第 702 条则是其中允许联邦政府在特定条件下拦截境外人员通信的专门授权。第 702 条原定于 2026 年 4 月 19 日失效，而 2024 年关于室内监控令状要求的修正以一票之差未获通过，因此此次表决中的授权期限和保障措施一直存在争议。

**「影响」** 对通信平台及其外国用户而言，重新授权意味着美国联邦政府仍可在无需令状的情况下拦截外国人通信，相关企业继续面临政府监控下的用户隐私与数据治理压力，而权利保障仍取决于后续改革。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Foreign_Intelligence_Surveillance_Act">Foreign Intelligence Surveillance Act - Wikipedia</a></li>
<li><a href="https://stateofsurveillance.org/news/fisa-702-reauthorization-domestic-surveillance-debate-2026/">FISA 702 Expires in 73 Days. ICE&#x27;s Surveillance Binge Makes the...</a></li>
<li><a href="https://aclj.org/government-corruption/defending-liberty-and-defeating-terror-the-case-for-fisa-reform">Defending Liberty and Defeating Terror: Principles for FISA Section ...</a></li>

</ul>
</details>

**标签**: `#government surveillance`, `#privacy`, `#FISA Section 702`, `#technology policy`

---

<a id="item-tech-news-5"></a>
### [Anthropic 据报限制 Claude 协助开发核心 LLM 组件](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

据 Hacker News 讨论转述，Anthropic 将从下一代 Opus 模型开始，以带有后备方案的方式阻止 Claude 协助处理 LLM 预训练数据、分词器、模型架构、优化器和规模化工作，覆盖所有模型规模。相关引文称公告发布于 2026 年 12 月 18 日，但目前缺少可核验的原始公告和共享对话内容，因此限制的确切范围、发布时间及“阻止”的技术含义仍不确定。若该措施确如所述，Claude 的使用边界将从通用辅助编程收窄至核心模型研发，直接影响分词与预训练研究人员，以及依赖 Claude 设计或改造相关组件的开发者。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「背景」** LLM 分词是将文本切分为模型处理的基本单元，而预训练数据、分词器、模型架构、优化器和扩展策略都是训练基础模型的核心环节。Anthropic 宣布从下一代 Opus 模型开始限制 Claude 协助开展这些工作，理由是降低不安全或失控 AI 进展的风险；被拦截的请求将回退到较旧的 Claude 模型处理。

**「直接影响」** 从下一代 Opus 模型开始，Anthropic 将阻止 Claude 协助开展涉及预训练数据、分词器、模型架构、优化器和扩展策略的研究，相关开发者与机构因此不能再依赖 Claude 完成这些核心大模型研发环节。

**「社区讨论」** 社区意见并不一致：部分开发者认为 Anthropic 设置使用边界会降低工具可靠性，并称自己在 RAG 应用、普通业务变更及会话记录请求中遇到拒绝；另有分词研究者指出，该领域多年进展有限，Claude 的专有分词器又不同于常见 BPE 路线，因此这项防护的实际必要性值得质疑。讨论中的主要担忧是，原本针对模型研发的限制可能扩散至一般编码和日常使用，但现有证据主要来自个别用户经历和引文摘录。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html">Anthropic to block Claude from being used to pretrain new AI models</a></li>
<li><a href="https://www.linkedin.com/news/story/anthropic-caps-claude-use-for-outside-llm-training-7909164/">Anthropic caps Claude use for outside LLM training | LinkedIn</a></li>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://qz.com/anthropic-block-claude-ai-pretraining-research-122126">Anthropic will block Claude from helping researchers train ...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#LLM tokenization`, `#AI safety`, `#AI policy`, `#developer tools`

---

<a id="item-tech-news-6"></a>
### [OpenAI 推出 Voyager 前沿 AI 合作计划](https://openai.com/index/voyager) ⭐️ 7.0/10

OpenAI 发布 Voyager 合作计划，向企业和研究机构提供尚未全面发布的 AI 能力，并与其共同开发可能为单个合作项目独有的模型；OpenAI 将把部署经验用于更快、更安全地推进面向所有人的模型。首个通过 Voyager 提供的模型是 GPT-Ada，OpenAI 称它能改进高度优化的软件，并曾由一名工程师在两天内构建一款现已在内部使用、正准备投产的 JavaScript 引擎。芯片实验显示，GPT-Ada 可根据书面规格生成 64 位乱序 RISC-V CPU 核心的 RTL；在最高推理强度下，90% 的设计在固定面积限制下通过全部三项标准并在保留测试任务上超过参考核心，模拟吞吐估算平均为参考核心的 5.0 倍，高于 GPT-6.3 Astra 的 2.1 倍和 GPT-6.2 Astra 的 1.6 倍。OpenAI 还称，GPT-Ada 在 GDPx 芯片设计部分以持久模式取得 37.1 分，高于 Claude Fable 5.2 的 15.6 分，并让 Codex 中 GPT-6.3 Astra 在相近延迟下吞吐提升超过 30%；由 SemiAnalysis 验证的测试估算，同等流量所需硬件支出可能从 1 亿美元降至 2800 万美元，具体取决于目标生成速度。Voyager 模型还可使用 Blender 和代码生成完全可编辑的 3D 场景，包括每秒检查路面 480 次的物理模拟和 12 条音频轨道，但公告未披露合作筛选标准、价格、普遍可用范围或上线时间。

rss · OpenAI News · 12月21日 14:00 · [社区讨论](https://news.ycombinator.com/item?id=50990681)

**「背景」** OpenAI 所称的“迭代部署”，是让模型先投入受控的真实项目，在使用中收集经验并据此改进模型，再将成熟能力提供给更广泛的用户。Voyager 延续这一路径，把合作对象面向企业和研究组织，并允许双方共同开发可能仅适用于特定伙伴的能力。

**「影响」** 参与 Voyager 的组织可提前使用 GPT-Ada 等前沿能力并参与定制模型开发，而普通用户可能需要等待相关经验被整合进更广泛发行的模型。由于公告没有说明准入、定价和开放时间表，实际可及性仍不确定。

**「社区讨论」** 评论者主要担心 Voyager 会进一步形成分层获取前沿能力的体系，并指出 EDA 等工具历来具有严格保密要求；也有人反驳称，尖端技术和昂贵设施本就通常只向能够证明需求并承担成本的机构开放。另有评论者猜测 OpenAI 可能通过筛选高回报项目、收费或持股建立新的商业模式，但这尚无公告证据。

**标签**: `#OpenAI`, `#AI model access`, `#industry partnerships`, `#AI deployment`

---

<a id="item-tech-news-7"></a>
### [GPT‑Ada 助力宇宙学与粒子模拟研究](https://openai.com/index/gpt-ada-physics) ⭐️ 7.0/10

OpenAI 称，两篇新预印本分别介绍了首个通过 OpenAI Voyager 计划开放的模型 GPT‑Ada 在 M 理论宇宙加速建模和标准模型粒子时空模拟中的辅助成果。G. Bruno De Luca、Eva Silverstein 与 Gonzalo Torroba 将卡西米尔力及数十年来的相关 M 理论思路组合起来，得到公告所称迄今最简洁的稳定加速膨胀模型，并开展了稳定性与数值检查。Nathaniel Craig 则借助 GPT‑Ada 证明，在空间格点与连续时间构成的方案中，可原则上避免不需要的手性伙伴粒子并保持所需力定律，之后再与 OpenAI 模型将该方法落实；这仍是迈向完整实时标准模型模拟的概念验证，而非已经完成的全模型实时数值模拟。所给公告未披露统一的定量基准、误差范围或足够的实现细节，因此实际增益仍需通过预印本中的完整方法、定量验证和后续独立评议确认。

rss · OpenAI News · 12月21日 06:00 · [社区讨论](https://news.ycombinator.com/item?id=50990663)

**「技术背景」** 1998 年对遥远超新星的观测使学界确认宇宙膨胀正在加速；M 理论通过额外空间维度尝试统一引力与量子力学，其中量子涨落产生的卡西米尔力必须与额外维度和可见维度的膨胀保持微妙平衡。标准模型描述物质基本粒子及四基本力中的三种，将其写入格点时会因左右手对称性产生不需要的伙伴粒子，而弱相互作用对两者的不同处理长期限制了完整模拟。格点方案可将时空全部离散成四维网格，也可只离散空间而保留连续时间，前者类似静态照片，后者更接近实时动力学。

**「潜在影响」** 若预印本结果通过定量验证和独立复现，这两项方法有望让物理学家更精确地检验 M 理论中的稳定宇宙加速模型，并推进完整标准模型的实时格点研究。

**「社区讨论」** 评论中尚未形成明确共识；有参与者要求物理学家说明进展的实际量级，并追问在人类深度参与下是否优于既有 GPT‑6 Astra 成果，同时转述了外部页面的负面反应。另有人称赞模型的科研潜力却批评 OpenAI 仅向少数获准组织开放，也有人以“弦理论不是物理”表达对第一条研究路线相关性的否定。

**标签**: `#AI for Science`, `#GPT-Ada`, `#M-theory`, `#Particle Simulation`, `#Scientific Machine Learning`

---

<a id="item-tech-news-8"></a>
### [特朗普政府逾 170 亿美元科技投资被指不透明](https://arstechnica.com/tech-policy/2026/12/insiders-say-trump-rushed-deals-taking-us-stakes-in-untested-tech-firms/) ⭐️ 7.0/10

《华盛顿邮报》基于 13 名知情人士、联邦公告、公司文件及其他数据的调查称，特朗普政府多数在 2026 年下半年敲定了 49 笔政府持股交易，涉及 42 家公司和 4 只基金，覆盖矿业、实验性技术、国防及半导体等领域。特朗普已为这些股权投资和拟议交易承诺超过 170 亿美元；外交关系委员会高级研究员乔纳森·希尔曼估计，纳税人对该投资组合的总承诺接近 310 亿美元。报道指出，许多交易条款未公开，整体省略了政府采购通常采用的竞争性招标，而且所依赖的部分项目原本并非用于购买企业股份，官员有时还通过非公开接触促成洽谈。受益者中有 8 家公司与现任或前任政府官员、顾问或其家人存在商业关系，另有 3 家公司获得过唐纳德·特朗普二世担任合伙人的基金投资，因此引发潜在利益冲突质疑。除英特尔和 IBM 等大型企业外，交易还涉及技术产品未经检验的初创公司及可能多年无法产生回报的矿业项目，使投资风险、决策程序和政府监督受到关注。

rss · Ars Technica · 12月21日 19:08

**「政策背景」** 政府取得企业股权不同于通常以采购产品或服务为目的的政府采购；报道中的做法是把既有联邦项目用于投资企业所有权，因而处于较少见且可能涉及法律与伦理争议的灰色地带。这些交易多在 2026 年下半年迅速敲定且未采用常见的竞争性招标，条款又不公开，使外界难以评估资金成本、利益冲突及投资失败风险。

**「影响」** 对纳税人和相关科技企业而言，若这些未采用通常竞争性招标程序的政府股权投资继续缺乏条款披露，公众将难以审查利益冲突、评估据估算接近 310 亿美元的纳税人承诺风险，初创企业获得政府支持及其技术商业回报的前景也更难判断。不过现有报道未公开完整交易条款，也未证明这些投资已经造成实际损失。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arstechnica.com/tech-policy/2026/12/insiders-say-trump-rushed-deals-taking-us-stakes-in-untested-tech-firms/">Democrats want to expose terms of shady Trump deals ... - Ars Technica</a></li>
<li>Inside Trump’s rush to invest billions of taxpayer dollars in private companies</li>
<li>Democrats want to expose terms of shady Trump deals buying stakes in tech firms - Ars Technica</li>
<li>Trump’s Rush to Take Stakes in Firms Raises Legal and Ethics Questions - Periskopi</li>

</ul>
</details>

**标签**: `#technology policy`, `#government investment`, `#semiconductors`, `#conflict of interest`, `#public disclosure`

---

<a id="item-tech-news-9"></a>
### [美国社区反对数据中心后的市场冲击](https://arstechnica.com/tech-policy/2026/12/the-answer-is-no-what-comes-next-after-americans-voted-against-data-centers/) ⭐️ 7.0/10

在 2026 年中期选举后，科技行业组织 Chamber of Progress 首席执行官 Adam Kovacevich 表示，选民并未形成限制 AI 或数据中心的明确授权，并称反对数据中心的趋势主要反映了反特朗普情绪，而非普遍的反科技立场。NBC News 的出口民调却显示，四分之三的受访选民反对在本地建设数据中心；据 Heatmap Pro 报道，社区反弹在 2026 年已扰乱超过 2600 亿美元的数据中心项目。阻力主要来自对数据中心占用乡村土地、邻近郊区和自然保护区，以及地方协议中的税收优惠、保密条款和环境审查缺失的担忧。污染问题同样突出，尤其是依赖高噪声、会产生 smog 排放的燃气发电机供电的设施；Amazon 投资一座可能成为美国主要气候污染来源的发电厂就是一例。尽管分析师认为可再生能源对长期供电至关重要，一些企业短期内仍选择继续依赖天然气，以维持 AI 扩张计划。

rss · Ars Technica · 12月21日 12:00

**「背景：美国数据中心的地方阻力与选举政治」** AI 数据中心近年因算力需求激增而快速扩张，选址多集中于电价低、土地便宜的乡村地区，同时带来耗水、噪音、发电与税收优惠等争议,这使地方审批成为其落地的关键环节。2026 年美国中期选举前，选民态度首次通过民调与地方投票清晰体现：NBC News 出口民调显示四分之三受访者反对在本地建设数据中心，而 Chamber of Progress 等行业组织则强调这只是对生活成本与特朗普移民、关税政策的不满，而非“反科技”授权。同期多个州共 44 项限制数据中心的措施中有 38 项通过，在行业承压与地方阻力叠加的背景下，Heatmap Pro 报道称 2026 年逾 2600 亿美元的数据中心项目因此受扰。

**「数据中心投资的直接冲击」** 地方反对已导致开发商在 2026 年取消至少 2600 亿美元的美国数据中心项目，遭遇反弹的项目中约一半最终被取消，使 AI 基础设施扩建面临更高的选址、许可和融资风险。Heatmap Pro 估计，另有约 1 万亿美元投资正面临持续或显著的地方反对，后续延期与取消压力仍然突出。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.globai.org/blog/us-voters-back-ai-restrictions-in-2026-midterms">US Voters Back AI Restrictions in 2026 Midterms | AI News GlobAI</a></li>
<li><a href="https://daysiftly.com/ai-backlash-election-results/">AI Backlash Election Results: Voters Limit Data Centers</a></li>
<li><a href="https://news.aibase.com/news/32103">U . S . Midterm Elections Take a Dramatic Turn: Voters ...</a></li>
<li><a href="https://heatmap.news/daily/260-billion-data-center-opposition">Exclusive: Data Center Cancellations Top $260 Billion in 2026</a></li>
<li><a href="https://magica.com/news/heatmap-data-center-cancellations-local-opposition-2026">Local opposition and $260 billion in data-center ...</a></li>
<li><a href="https://qz.com/data-center-projects-canceled-local-opposition-260-billion-101526">Local fights help cancel $260 billion in U.S. data center ...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#tech policy`, `#data centers`, `#US elections`, `#AI investment`

---

<a id="item-tech-news-10"></a>
### [美国国会推进芯片出口管制法案](https://www.theverge.com/policy/1060680/congress-chip-export-controls-nvidia) ⭐️ 7.0/10

美国众议院以 331 票对 0 票通过一项程序，将包含《AI OVERWATCH Act》《MATCH Act》和一项芯片相关法案的出口管制法案包送交总统唐纳德·特朗普。该行动发生在外界报道的英伟达重大安全丑闻之后，并在年末几周促成了议员的一致支持。由于现有材料未披露安全事件的具体事实，也未说明三项法案的完整条款，因此尚无法判断其对 AI 芯片、半导体供应链或现有出口许可的实际影响。

rss · The Verge · 12月21日 23:05

**「背景」** 美国的高性能 AI 芯片出口管制，旨在限制特定国家获取先进人工智能算力，管制对象包括 AI 芯片和先进芯片制造设备。此次法案包进一步强化这一框架：AI OVERWATCH Act 将扩大国会对芯片出口决定的影响，CHIP Security Act 要求海外销售的先进芯片具备侦测非法转移的保障，配套措施则继续限制对华芯片出口。这标志着相关管制从行政部门主导进一步转向国会立法，可能提高芯片企业的合规要求，并带来中国的反制风险。

**「潜在合规与供应链影响」** 若总统签署，这三项法案将为面向中国的 AI 芯片、芯片制造设备及相关远程访问活动增加出口管制，迫使厂商加强客户筛查、许可申请和供应链合规审查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/20/senate-passed-chip-export-control-bills-nvidia-scandal-china.html">Senate approves AI chip export control bills amid Nvidia scandal</a></li>
<li><a href="https://finance.yahoo.com/markets/article/senate-passes-chip-export-control-legislation-sends-package-to-house-162220496.html">Senate passes chip export control legislation, sends package to House</a></li>
<li><a href="https://www.japantimes.co.jp/business/2026/12/22/tech/ai-chip-curbs-congress-nvidia/">AI chip curbs passed by U.S. Congress in wake of Nvidia scandal</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-21/ai-chip-curbs-passed-by-congress-in-backlash-to-nvidia-scandal">AI Chip Export Controls Target China as Congress Responds to ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/10/congress-tries-to-squeeze-chip-export-controls-through-year-end-logjam.html">Chip export control bills in peril after House vote on NDAA</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#semiconductor export controls`, `#Nvidia`, `#US technology policy`

---

<a id="item-tech-news-11"></a>
### [Coinbase 客户身份数据经第三方泄露](https://www.theverge.com/tech/1060239/coinbase-data-breach-au10tix) ⭐️ 7.0/10

Coinbase 表示，黑客访问了由第三方身份验证提供商保存的客户个人数据，包括姓名、出生日期和政府身份证件号码。该加密货币交易平台通过 X 发帖披露此事，并警告称，泄露数据可能被用于冒充客户或发送更具欺骗性的钓鱼信息。由于涉及可用于身份核验的敏感信息，客户面临身份欺诈和社会工程攻击风险；现有信息未披露第三方系统的入侵方式、泄露数据规模或暴露持续时间。

rss · The Verge · 12月21日 17:22

**「身份核验的外包风险」** Coinbase 作为加密货币交易平台，需要按照了解你的客户（KYC）要求核验用户身份，本次流程涉及第三方身份验证提供商 Au10tix。身份核验会处理姓名、出生日期、政府签发证件号码及证件图像链接等敏感信息，因此供应商遭到入侵时，数据安全风险会沿着第三方服务链传导至 Coinbase 客户。

**「用户影响」** 受影响客户因姓名、出生日期和政府身份证件号码泄露，面临身份冒用及更具欺骗性的定向钓鱼风险；事件局限于第三方供应商 AU 10 TIX 的系统，Coinbase 已通知一小部分受影响客户。Coinbase 表示客户资金仍安全，登录凭据、社会安全号码和银行信息未被窃取，但 AU 10 TIX 其他客户的数据也受到牵连。

<details><summary>参考链接</summary>
<ul>
<li>Coinbase customers’ identity verification data was exposed in a data breach | The Verge</li>
<li>Coinbase discloses vendor data breach exposing KYC verification info</li>
<li>Coinbase customers&#x27; ID details and photo links exposed in Au10tix breach | MLQ.ai</li>
<li><a href="https://beincrypto.com/coinbase-data-breach-customer-id-records/">Coinbase Hit By Another Data Breach</a></li>
<li><a href="https://news.bitcoin.com/security/coinbase-cuts-ties-with-identity-verification-partner-after-customer-data-breach/">Coinbase Cuts Ties With Identity Verification Partner After Customer ...</a></li>
<li><a href="https://decrypt.co/385389/coinbase-drops-identity-verification-provider-customer-data-breach">Coinbase Drops Identity Verification Provider After Customer Data...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#data breach`, `#digital identity`, `#third-party risk`, `#Coinbase`

---

<a id="item-tech-news-12"></a>
### [美国 43 州就从 AT&amp;T 数据泄露案追回 5900 万美元](https://techcrunch.com/2026/12/21/us-states-secure-59m-from-att-after-dual-breaches-exposed-millions-of-customers-data/) ⭐️ 7.0/10

在 TechCrunch 记者 Zack Whittaker 披露 AT&amp;T 2024 年两起数据泄露事件之一后，美国 43 个州检察长通过州级执法与消费者保护行动，为消费者争取到合计 5900 万美元的资金。这意味着此次影响数百万 AT&amp;T 客户数据的泄露事件已经产生实质性的监管与财务后果，不再仅限于信息披露与诉讼威胁。相关报道把资金追回直接与 TechCrunch 的调查报道相联系，显示媒体披露在推动州级监管介入与消费者救济中起到了关键作用。目前公开信息主要集中在消费者补偿金额与执法主体数量上，缺少泄露成因、攻击路径、受影响数据类别与范围等具体技术细节，因此对这两起泄露事件整体技术影响和安全响应的评估仍受限。

rss · TechCrunch · 12月21日 14:56

**「事件背景」** 事件涉及 AT&amp;T 在 2024 年的两起数据泄露，其中 4 月发生的第二起事件中，黑客利用窃取的凭证，通过第三方云平台访问了 AT&amp;T 工作区。AT&amp;T 随后与 43 个州的检察长就其涉嫌未能充分保护客户个人信息的指控达成 5900 万美元和解；该款项并非直接分配给受影响消费者的基金，相关消费者集体诉讼另有和解协议。

**「消费者与合规影响」** 43 州总检察长主导的和解将为两起重大数据泄露的受影响消费者提供合计 5900 万美元补偿，并要求 AT&amp;T 改进数据安全措施；该协议处理的是既有泄露，并非发现了新的安全事件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://theiowagazette.com/article/963260737-attorney-general-james-secures-59-million-from-at-t-for-failing-to-protect-customers-from-two-major-data-breaches">Attorney General James Secures $ 59 Million from... | The Iowa Gazette</a></li>
<li><a href="https://bestmvno.com/att/att-agrees-to-59-million-data-breach-settlement-mvno-customers-among-those-impacted/">AT &amp; T Agrees To $ 59 Million Data Breach Settlement, MVNO...</a></li>
<li><a href="https://thedailyguardian.com/business/att-pays-59-million-to-settle-state-lawsuits-over-data-breaches-784550/">AT &amp; T pays $ 59 million to settle state lawsuits over data breaches</a></li>
<li><a href="https://theiowagazette.com/article/963260737-attorney-general-james-secures-59-million-from-at-t-for-failing-to-protect-customers-from-two-major-data-breaches">Attorney General James Secures $ 59 Million from... | The Iowa Gazette</a></li>
<li><a href="https://bestmvno.com/att/att-agrees-to-59-million-data-breach-settlement-mvno-customers-among-those-impacted/">AT &amp; T Agrees To $ 59 Million Data Breach Settlement , MVNO...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#data breach`, `#privacy regulation`, `#AT&amp;T`

---

<a id="item-tech-news-13"></a>
### [LFM3-DFlash2 发布：端侧推理最高提速 4.5 倍](https://huggingface.co/blog/LiquidAI/lfm3-dflash2) ⭐️ 7.0/10

Liquid AI 于 2026 年 12 月发布 LFM3-1.7B-DFlash2 和 LFM3-VL-2B-DFlash2，面向 4 位量化的 LFM3-1.7B 与 LFM3-VL-2B；两款草稿模型均使用 BF16 目标模型的 rollouts 训练，并依据每轮 4 位推理的接受率选择检查点。每个 drafter 仅有 3.388 亿参数，单次可草拟后续 15 个 token（块大小 16）；DFlash2 会根据候选完整路径的概率构建自适应树，在目标模型不确定时保留分支，并以一次前向传播验证整棵树。贪心解码只保留目标模型同样会选择的 token，采样则采用修改后的拒绝采样机制，保持与单独运行目标模型一致的输出分布，因此 drafter 只改变 token 的到达速度。在其自有推理引擎、批大小 1 及推荐采样参数（temperature 0.1、top-k 50、repetition penalty 1.1）下，采用公开 Q4\_0 QAD 检查点的 M5 Max 上，LFM3-1.7B 达到 1,353 token/s，较无 drafter 的 400 token/s 快 3.4 倍，LFM3-VL-2B 达到 1,283 token/s、快 3.0 倍；采用 Snapdragon NPU 专用 4 位权重格式的 Galaxy S26 Ultra 上，两者分别达到 178 token/s（基线 40，4.5 倍）和 195 token/s（基线 51，3.8 倍）。M5 Max 的验证树大小为 15，Galaxy S26 Ultra 为 34，后者的文本平均每次验证接受 5.4 个 token，M5 Max 为 5.1；测试覆盖 5 个 SpecForge 集合和 MMSpec 视觉测试拆分并等权计算，手机数据为设备预热后的持续速度。

rss · Hugging Face Blog · 12月21日 18:12

**「推测解码原理」** 推测解码使用较小的草稿模型一次提出多个候选 token，再由较大的目标模型批量核验，从而减少目标模型所需的串行前向计算。DFlash2 在此基础上通过小型选择器保留多个候选，并将其组织成可自适应分叉的树形草稿，以利用不同边缘芯片的计算和内存条件。

**「对开发者的影响」** 在具备 Metal 4 神经加速器的 M5 或 A19 及更新 Mac、iPhone 上，开发者可通过 lfm3-metal 使用 4 位 LFM3 与 DFlash2 提高单请求解码吞吐；M4 等计算余量较小的设备则提供 DSpark 版本。实际收益仍取决于量化格式、内存带宽、验证树大小和工作负载，且公布的加速数据来自 Liquid AI 第一方测试，部署者应针对真实场景复测。

**标签**: `#speculative-decoding`, `#edge-inference`, `#LiquidAI LFM3`, `#quantization`

---

<a id="item-tech-news-14"></a>
### [Datasette Files 扩展文件存储与管理](https://simonwillison.net/2026/Dec/21/datasette-files/) ⭐️ 6.0/10

Datasette Files 是 Simon Willison 在 Datasette Advent Day 21 介绍的开源插件，为 Datasette 增加可配置的文件上传、存储与管理能力。文件内容可写入数据库 BLOB 表、文件系统，或通过 datasette-files-s3 等插件接入对象存储。现有数据库行可以附加文件，也可以在批量上传后自动为每个文件创建一条表记录；开发人员还可通过 Datasette Lite 在浏览器中预览该插件，预览安装固定到提交 37b8563。它将多种文件后端及文件与数据行的关联纳入 Datasette 工作流，主要面向使用 Datasette 管理数据的开发者和团队。

rss · Simon Willison · 12月21日 20:27

**「背景」** Datasette Files 是 Datasette 的插件，用于管理上传文件：文件内容可写入 SQLite 的 BLOB 表、文件系统目录，或通过对象存储插件接入外部存储；文件还可以关联现有数据库行，或在批量上传时自动生成对应记录。其后续工作流包括默认 SQLite BLOB 存储、个人文件库和批量创建行，并支持通过 Datasette Lite 在浏览器中预览。

**「对 Datasette 用户的直接影响」** Datasette 用户和插件开发者现在可通过该插件直接增加文件上传、存储、管理及数据库行关联功能，并借助插件钩子接入 S3 等自定义存储后端，从而减少自行实现文件管理工作的工作。其实际影响主要集中于需要在 Datasette 中构建文件型数据工作流的场景。

<details><summary>参考链接</summary>
<ul>
<li>GitHub - datasette/datasette-files: Upload files to Datasette · GitHub</li>
<li>Add folders, default SQLite BLOB storage and bulk row creation from files by simonw · Pull Request #24 · datasette/datasette-files · GitHub</li>
<li>Datasette Files - video transcript</li>
<li><a href="https://github.com/datasette/datasette-files">GitHub - datasette / datasette - files : Upload files to Datasette · GitHub</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#file storage`, `#object storage`, `#open-source plugins`

---

<a id="item-tech-news-15"></a>
### [Robots build solar farms as US solar power growth faces labor shortage](https://arstechnica.com/ai/2026/12/robots-build-solar-farms-as-us-solar-power-growth-faces-labor-shortage/) ⭐️ 6.0/10

Maximo Robotics is using tracked construction robots with robotic arms to place solar panels, claiming substantially higher installation rates while reducing crew requirements.

rss · Ars Technica · 12月21日 20:29

**标签**: `#physical AI`, `#construction robotics`, `#solar energy`, `#automation`, `#labor shortage`

---

<a id="item-tech-news-16"></a>
### [提示词到行动：用 Isaac Sim 控制 Microduck](https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck) ⭐️ 6.0/10

Hugging Face 的教程展示了 NVIDIA 的具身智能工作流：Isaac Sim 6.2 通过 Microduck 原生 API 提供运动控制、摄像头图像、传感器读数和机器人状态，使同一应用既能驱动仿真机器人，也能连接实体 Microduck。硬件在环方案由配备 NVIDIA GPU 的 Linux 工作站运行 Isaac Sim 与 Newton Physics Engine，并在 Jetson Orin Nano Super 上运行 Pollen 控制器及本地模型；其中 Nemotron 3.5 Bolt E2B 2GB 负责语言理解、工具选择和响应，Cosmos 3 Edge 作为视觉语言模型分析头部摄像头视频。Jetson 上的应用结合文字指令与视觉观测调用机器人技能，再通过 WebRTC 和 TCP 控制 Isaac Sim 中的 Microduck，并根据关节位置及 IMU 反馈持续调整行走策略。该流程可在仿真中重置场景、重复测试，并面向目标 Jetson 硬件评估同一控制逻辑，但目前主要面向 Microduck 和 NVIDIA 的专有技术栈，所给教程的完整实现细节仍较有限。

rss · Hugging Face Blog · 12月21日 17:08

**「背景」** Microduck 是 Pollen Robotics 的微型双足鸭形机器人，其运动策略采用强化学习训练，并导出为 ONNX 后部署到机器人端。教程采用“智能体与机器人控制器”分层架构：Nemotron 负责理解指令和选择工具，Cosmos 从摄像头画面提供视觉上下文，控制策略再依据关节与惯性反馈闭环执行动作。硬件在环（HIL）流程让 Jetson Orin Nano 运行实际应用与控制器，同时由 GPU 工作站中的 Isaac Sim 代替实体机器人提供本体、传感器和可重复场景，以便通过同一接口比较仿真与真机行为。

**「影响」** 由于 Isaac Sim 与实体 Microduck 共享同一套原生 API 和同一份应用代码，开发者可以在 Newton 物理仿真中反复复现任务，并让运行在 Jetson Orin Nano 本地的 Nemotron 3.5 Bolt E2B 2GB 与 Cosmos 3 Edge 智能体控制虚拟鸭子，从而减少每次迭代对实体机器人的依赖。但该收益依赖 Jetson Orin Nano Super 开发套件与这些特定的 2GB 级本地小模型（tool-2-1、tool-2-3），因此目前主要惠及以 $399 级开源 Microduck 为目标硬件的开发者（tool-2-2），而非通用的具身智能方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pollen-robotics/microduck">GitHub - pollen -robotics/ microduck : A Tiny biped duck robot</a></li>
<li><a href="https://openelab.io/blogs/learn/raspberry-pi-5-vs-jetson-nano-vs-jetson-orin-nano-vs-orin-nx-hiwonder-ros-robot-kits">Raspberry Pi 5 vs Jetson Nano vs Orin Nano vs Orin NX for...</a></li>
<li><a href="https://explainx.ai/blog/microduck-hugging-face-399-open-source-rl-robot-august-2026">Microduck : Hugging Face&#x27;s $399 Open-Source RL... | explainx.ai Blog</a></li>
<li><a href="https://th.cnx-software.com/2023/03/24/nvidia-jetson-orin-nano-developer-kit-delivers-up-to-80x-jetson-nano-devkit-performance/">ชุดพัฒนา NVIDIA Jetson Orin Nano สามารถให้ประสิทธิภาพที่เพิ่มขึ้น 80...</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#NVIDIA Isaac Sim`, `#Jetson Orin Nano`, `#sim-to-real`

---