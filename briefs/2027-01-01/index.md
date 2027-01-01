# AI 早报 2027-01-01（EP044）

## 今日概览

本期为常规 24 小时窗口，非补跑。检索窗口：**2026-12-31 07:00 — 2027-01-01 07:00（Asia/Shanghai）**。

**要闻**

1. SpaceX Super Intelligence 发布 Grok 5 beta：1.8T 参数环状 Transformer，官方对比表中 AA 智力指数 60，beta 期 API 半价

2. The Verge 年度调查：AI 数据中心已成美国电力系统新主导者，Meta 路易斯安那项目扩容至 500 亿美元

**模型发布**

3. River 发布 River-1-Base：2.66T 参数开放权重模型，每 token 激活 52.8B、原生 1M 上下文，官方称 4 人 60 天完成预训练

**开发生态**

4. 自变量机器人 WALL-B 进入电力运维场景：与云深处科技战略合作，四足移动操作机器人 Quanxta Q1 已在现场测试

5. 流形空间披露具身智能 System 0–3 端云协同架构：PhyCoder 2.0 计划超 100B，Day0 适配国产芯片

**技术与洞察**

6. CMU 提出 Latent Space Programming：不训练模型、在生成过程中改写内部状态，MiniMax-H3 在 Physics-IQ Verified 由 39.8% 升至 64.9%（研究团队自评）

7. arXiv 三篇：Web Agent 进度感知方法 MAPLE、应用科学基准 Newtonometry、生成式环境「集体漂移」Shared Drift

**行业动态**

8. Manifold AI 流形空间完成超 3 亿元 A1 轮融资，累计融资超 10 亿元，估值超 10 亿美元

9. Meta AI 负责人 Alexandr Wang 录制言论引争议：称人类「太弱智」，并预测后 AI 社会中人类不再工作（事件日 12-30，72 小时回溯）

**前瞻与传闻 · 线索雷达**

- ChatGPT Desktop 在「关闭训练与统计」开关下仍上传本地代码
- 社区观察：Opus 5.5 被指「激进地检查许可证」
- 百曜科技发布生命科学研发智能体 Halo，称国际双榜 SOTA
- 威云创达 Day 0 支持 Sand.ai 新一代模型 MAGI-2 本地部署
- 具身模型研究称 200+ 任务零样本泛化、效率为 GPT-Ada 的 89 倍
- Nimony 6.0.0 发布
- Claude 相关开源仓库「Sift Beacon Evidence」出现

## 要闻

### 1. SpaceX Super Intelligence 发布 Grok 5 beta：1.8T 参数环状 Transformer，官方对比表中 AA 智力指数 60，beta 期 API 半价

**导语**

SpaceX Super Intelligence（SpaceXSI）12 月 31 日发布 Grok 5 beta，面向编码、工程与知识工作。官方公布的对比表中，Grok 5 Beta 在 Artificial Analysis Intelligence Index v5.1.1 上为 60 分，与 Gemini 4 Neon（59）、GPT-6.3 Astra（61）接近，低于 Claude Opus 5.6（65），高于自家上一代 Grok 4.7（34）。beta 期间 API 定价五折并提高用量上限，加入需申请。

**详细内容**

与通常的闭源前沿实验室不同，SpaceXSI 这次给出了较多训练侧细节。据 Simon Willison 转引公告原文：Grok 5 是一个 1.8 万亿参数的环状（looped）Transformer，在 100 万亿 tokens 上训练，使用其自研 C++ 训练栈，在 22 万张 NVIDIA GPU 上训练 11 天完成；公告还提到硬件利用率——每台 GB300 NVL72 机架额定功率 136 千瓦，Grok 5 训练期间机架中位功率达到额定的 86%，下一代模型的训练已跑到 91%。

官方给出的编码类成绩包括：CodeBench 4.1 得分 67.5%（同表 GPT-6.3 Astra 为 67.7%、Gemini 4 Neon 65.4%、Claude Opus 5.6 63.9%、Claude Opus 5.5 58.1%）；Terminal-Bench 4.1 为 67.7%（Claude Opus 5.6 为 73.7%，高于 Grok 5）；SWE-Marathon v1.2 为 85.0%；FrontierSWE V2 为 71.9%；RSI FrontierRSI v1.2 为 83.44。公告同时展示了 3D 游戏演示（含 350+ 智能体的旧金山赛车游戏），并说明模型用于芯片设计、飞行软件与车辆仿真等方向。

需要明确的是，以上全部为厂商公布或第三方榜单口径，本期未做独立复测；SWE-Marathon、FrontierSWE V2、RSI FrontierRSI 等基准均为较新的评测集，公开样本与可复现性有限，不宜据此外推通用能力排名。beta 的具体开放范围（API 型号 ID、速率限制、地区可用性）尚未在公告中列明。

**相关链接**

- SpaceX Super Intelligence 官方公告：https://spacexsi.com/news/grok-5
- Simon Willison 博客（含公告原文引用）：https://simonwillison.net/2026/Dec/31/grok-5-river-1/

### 2. The Verge 年度调查：AI 数据中心已成美国电力系统新主导者，Meta 路易斯安那项目扩容至 500 亿美元

**导语**

The Verge 记者 Justine Calma 12 月 31 日发布的年度报道梳理了 AI 数据中心与电力系统之间关系的反转：科技公司正在成为「电力掮客」。以 Meta 位于路易斯安那州农村的数据中心为例，项目年初预计年用电量将达新奥尔良全市的三倍，Entergy 原计划新建 3 座燃气电厂；如今项目规模从 270 亿美元膨胀至 500 亿美元，峰值用电需求达新奥尔良的四倍，Entergy 规划中的燃气电厂增至 10 座。

**详细内容**

报道的核心不是单个项目的数字，而是角色变化：过去公用事业公司按本地负荷增长规划发电与输电，如今生成式 AI 推动的超大规模数据中心直接改变了电力基建的路线图。Entergy 为该项目的配套燃气电厂规划从 3 座扩到 10 座，意味着为单一客户新建的燃机在区域电网中占据可观份额，而这类设施的服务周期可能长于数据中心本身。

报道同时写到，科技公司自身的气候承诺与 AI 扩张之间存在张力——既承诺减排，又在推动新增化石燃料发电以满足自身负荷。文章也引述了受影响社区居民的表述（「我们无法想象将要发生的变化」），把电力成本与电网建设的影响落到具体人群。

需要说明的是，文中的项目规模、用电倍数与电厂规划数字来自记者采访与文件信息，部分处于规划阶段而非已建成状态，不宜当作已兑现的用电量。本条为媒体深度报道，不是官方公告。

**相关链接**

- The Verge 原文：https://www.theverge.com/report/1057753/ai-tech-data-center-influence-energy-electricity-grids

## 模型发布

### 3. River 发布 River-1-Base：2.66T 参数开放权重模型，每 token 激活 52.8B、原生 1M 上下文，官方称 4 人 60 天完成预训练

**导语**

River 团队 12 月 31 日发布 River-1-Base，一个 2.66 万亿总参数、每 token 激活 528 亿参数的高稀疏开放权重基础模型，原生上下文 100 万 token。官方称该模型由 4 人团队在约 60 天内完成预训练，训练效率达 57.3% MFU（2,304 张 GB300），权重已在 Hugging Face 开放，许可仅要求下游模型名称保留「River」。

**详细内容**

按 River 公布的技术规格：总参数 2.66T、激活 52.8B，对应 50.4 倍稀疏度，每层 1,536 个路由专家（top-16）、0 个稠密层、总计 62 层；预训练 15.42 万亿 tokens，估算算力 4.88×10²⁴ FLOPs；2,304 张 GB300 上达成 57.3% MFU（峰值 57.7%），24 小时稳态中位 goodput 97.7%，快照重载约 500 毫秒。官方称在自有私有评测集（2026 年 12 月）上，River-1-Base 优于使用 2 至 10 倍预训练算力的 base 与后训练模型——该对比使用的是其私有评测集与估算的 tokens 预算，无法外部复现。

成本口径方面，据 Simon Willison 转引，该次训练消耗约 138 万 GB300 GPU 小时，按 5.45 美元/小时的市场价约合 750 万美元（按稳态速度约 600 万美元）。River 的公开权重体积约 5.32 TB，团队称开放许可仅要求下游模型在名称中保留「River」字样，并提供 River API 用于后训练协作。River 的 CEO 兼联合创始人 Igor Babuschkin 为 xAI 联合创始人出身。

值得注意的是 River 公布的稀疏度横向表：DeepSeek-V4.1 Flash 为 749B/16B（46.8×）、Kimi K3.1 Pro 为 2.78T/104B（26.9×）、Qwen3.8-Max 为 2.40T/95B（25.3×）、DeepSeek-V4 Pro 为 1.60T/49B（32.7×）。该表为 River 自行整理，来源标注为各模型公开的 config.json 与技术报告。

**相关链接**

- River 官方发布页：https://river.ai/river-1-base
- Simon Willison 博客：https://simonwillison.net/2026/Dec/31/grok-5-river-1/

## 开发生态

### 4. 自变量机器人 WALL-B 进入电力运维场景：与云深处科技战略合作，四足移动操作机器人 Quanxta Q1 已在现场测试

**导语**

据量子位 12 月 31 日报道，自变量机器人 12 月 30 日宣布与云深处科技达成战略合作，其通用具身大模型 WALL-B 新增电力运维场景。首款联合研发的四足智能移动操作机器人 Quanxta Q1 已在电力行业相关场景开展现场测试，任务包括理解现场环境、接受人类指令、生成动作并执行开柜门、按按钮、拧旋钮等精细化操作。

**详细内容**

WALL-B 此前已在家庭服务、物流分拣等场景验证过通用泛化能力，此次扩展到电力运维属于专业工种场景。报道提到 WALL-B 的适配范围同时覆盖不同形态的机器人，且不挑厂商——这正是自变量此前两天（12 月 28 日）更新「衍进」平台、以 MaaS（模型即服务）方式向行业开放具身大模型能力的一部分。

可用的实用信息是：合作方与产品名明确（自变量 × 云深处科技，Quanxta Q1），以及能力已进入真实工业现场测试而非仅实验室演示。但报道未披露现场测试的任务数量、成功率、单次操作时长与人工接管率，也没有给出 Quanxta Q1 的量产与交付时间表，因此不能据此判断工程可用性。

**相关链接**

- 量子位报道：https://www.qbitai.com/2026/12/520408.html

### 5. 流形空间披露具身智能 System 0–3 端云协同架构：PhyCoder 2.0 计划超 100B，Day0 适配国产芯片

**导语**

量子位 12 月 31 日报道，具身智能公司 Manifold AI 流形空间披露其 System 0–3 端云协同架构：System 1 为 WorldScape Policy、System 2 为 PhyCoder、System 3 为自研世界模型 WorldScape。公司计划 2027 年第一季度发布两款更大参数量的物理智能基础模型，其中 PhyCoder 2.0 参数量将超过 100B、PhyCoder 2.0 flash 超过 30B，并实现对国产芯片的 Day0 适配。

**详细内容**

架构分层的逻辑是「让每一次真实经历都成为大规模实验的起点」：System 3 作为可学习的模拟环境（世界模型），用算力并行验证大量决策，补足真实世界时间无法压缩的瓶颈；System 1 负责把策略落到真实机器人，System 2 的 PhyCoder 则承担代码与控制层面的能力。官方称已将数十万段真实数据用于该体系训练。

对开发者与采购方有实际意义的两点是参数规模与硬件口径：PhyCoder 2.0 超 100B、flash 版超 30B 的分层，意味着可以按算力预算选择档位；「Day0 适配国产芯片」指芯片发布后即可支持部署，而非事后移植。官方称模型已在训练、loss 稳定下降，但未公布训练数据规模、基准成绩与开源计划。

**相关链接**

- 量子位报道：https://www.qbitai.com/2026/12/520317.html

## 技术与洞察

### 6. CMU 提出 Latent Space Programming：不训练模型、在生成过程中改写内部状态，MiniMax-H3 在 Physics-IQ Verified 由 39.8% 升至 64.9%（研究团队自评）

**导语**

卡内基梅隆大学团队提出 Latent Space Programming（LSP）：一种无需训练的方法，由一个前沿 LLM 写代码，在生成模型运行过程中改写其内部状态，权重保持冻结。MarkTechPost 报道，团队称开源权重的 MiniMax-H3 在 Physics-IQ Verified 上的成绩由 39.8% 提升到 64.9%，其中视频到视频最好成绩 72.2%（对比 Odyssey-3 Pro 的 66.1%）。

**详细内容**

LSP 的运作是一个闭环：LLM 写出潜在空间程序、执行、检查输出、再修改代码。在视频模型中，可被改写的状态包括编码器特征（在空间或时间上平移，以移动镜头或物体）、含噪潜变量（在采样中对选定区域重新加噪或精修）。方法前提是模型内部状态可读可写，因此不适用于只返回成品的闭源 API。

研究团队自评结果还包括：MiniMax-H3 稠密参数量 33B，生成片段 4 至 15 秒，token 上下文未披露；仿真 GR00T N1.6 取杯任务成功率由 5.5% 提升到 14.25%，同时该任务也是其表现最差的一项。

阅读时需要留意三点：其一，数字为研究团队自行评测，MarkTechPost 已注明「自评结果、成本未披露、代码尚未公开」，本期未取得论文原文与代码，无法独立验证；其二，MiniMax-H3 是 MiniMax 自身的开源权重模型，与该研究存在同源利益关系，引用时更应视为厂商关联方的单方结论；其三，「Physics-IQ Verified」为该团队使用的评测口径，样本与评分规则未在报道中展开。

**相关链接**

- MarkTechPost 报道：https://www.marktechpost.com/2026/12/31/cmu-latent-space-programming-minimax-h3/

### 7. arXiv 三篇：Web Agent 进度感知方法 MAPLE、应用科学基准 Newtonometry、生成式环境「集体漂移」Shared Drift

**导语**

arXiv 在 12 月 31 日集中出现三篇与「Agent 如何被评测」相关的论文。MAPLE 针对 Web Agent 缺乏任务进度意识导致的失败，给出无需训练模型的加性方法；Newtonometry 提出 41 项由在职科学家与工程师撰写的应用科学任务基准，36 个模型配置中最高通过率仅 40.7%；Shared Drift 则给出量化证据——由 8 个模型构建的 14 个环境在判定上「一起漂移」。

**详细内容**

MAPLE（arXiv:2612.49652）指出当前 SOTA Web Agent 失败率高、落后于人类，原因是贪心推理没有对「哪些关键步骤已完成、哪些仍待完成」的显式感知，常导致跳步与轨迹震荡；其做法由 MetA-PLan 引导的动作生成与 sElection 组成，代码已开源。

Newtonometry（arXiv:2612.49532）的每个任务配一个文件夹（数据、图纸、代码、邮件），且多数文件夹里「有问题或误导」；Agent 产出由 agentic judge 按作者评分卡检查，达到至少 95% 准则才算通过一次尝试。结果是：36 个模型配置中最高的 GPT 6.3 Astra 通过率 40.7%，中位数仅 5.3%，10 项任务无人通过；公开的两个完整任务上，领先模型通常能发现数据有问题，但仍有部分模型「照样用了」。

Shared Drift（arXiv:2612.49496）把基准维护版与生成版的判定差异定义为「漂移」，无需人工标注即可度量保真度：6 家厂商的 8 个模型构建了 6 类共 14 个环境，对 13,409 个留出答案做出判定，结论是 8 个构建者约等于 1.5 个独立构建者，多数投票不优于最佳单一构建者。三篇对「用 Agent 生成评测环境」这条做法的可靠性给出了直接约束。

**相关链接**

- MAPLE：https://arxiv.org/abs/2612.49652
- Newtonometry：https://arxiv.org/abs/2612.49532
- Shared Drift：https://arxiv.org/abs/2612.49496

## 行业动态

### 8. Manifold AI 流形空间完成超 3 亿元 A1 轮融资，累计融资超 10 亿元，估值超 10 亿美元

**导语**

据量子位 12 月 31 日报道，具身智能公司 Manifold AI 流形空间宣布完成超 3 亿元 A1 轮融资。新股东包括中关村科学城基金、北京市信息产业基金、北京市人工智能基金与某上市公司，英诺基金、锦秋基金、同创伟业、达泰资本等老股东超额追加。公司称累计融资超 10 亿元，估值超 10 亿美元。

**详细内容**

资金用途被明确指向两条线：物理智能模型的 Scaling，以及构建国产「具身 Astra」模型。公司称目前自研体系已覆盖 System 1（WorldScape Policy）、System 2（PhyCoder）、System 3（WorldScape）三层，并计划在 2027 年第一季度发布 PhyCoder 2.0（超 100B）与 PhyCoder 2.0 flash（超 30B），实现国产芯片 Day0 适配。

需要标注的口径问题：本条为单一媒体报道，未见公司官方通稿、投资方公告或工商变更信息的独立确认，融资金额、估值与投资方名单均应视为「据报道」口径；「超 10 亿美元估值」属未上市融资的各方说法，缺少定价依据，本期不做估值推测。A1 轮的具体交割时间与交割条件未披露。

**相关链接**

- 量子位报道：https://www.qbitai.com/2026/12/520317.html

### 9. Meta AI 负责人 Alexandr Wang 录制言论引争议：称人类「太弱智」，并预测后 AI 社会中人类不再工作（事件日 12-30，72 小时回溯）

**导语**

据 The Verge 12 月 30 日报道（量子位 12 月 31 日中文转述），Meta 的 AI 负责人在一段录制内容中称人类「太弱智」，并预测在后 AI 社会中人类将不再工作。该条按事件首次公开时间落在本期 24 小时窗口之外，按 72 小时回溯收录。

**详细内容**

这条报道在 12 月 30 日进入公共视野（Verge 页面时间 12 月 30 日 06:44 UTC+8，早于本期窗口起点不足 2 小时，故上期未及收录），12 月 31 日由量子位转述后在中文圈再次扩散。对读者有意义的信息是：一位头部实验室的 AI 负责人对「人类在 AI 时代的角色」给出了公开且强硬的表述，这类言论通常会影响公司对外沟通口径与开发者社区情绪。

同时需要说明三点局限：其一，本期只取到第三方报道与转述，未取得该段录制的完整上下文，也未见当事人或 Meta 的正式说明；其二，该表述属个人观点，不能等同于公司立场或产品路线；其三，事件本身未附带可核查的技术参数或产品变更，因此本期不把它写成模型或组织架构变动。

**相关链接**

- The Verge 报道：https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording
- 量子位转述：https://www.qbitai.com/2026/12/520409.html

## 前瞻与传闻

以下条目为单一来源或未经官方确认的线索，按例程只保留标题、来源链接与日期，不展开细节、不写推断。

- **ChatGPT Desktop 在「关闭训练与统计」开关下仍上传本地代码**（2026-12-31）—— 独立博客实测结论，未见 OpenAI 官方说明。https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass ｜ 单一来源 · 未核实
- **社区观察：Opus 5.5 被指「激进地检查许可证」**（2026-01-01 06:33 CST）—— 社区讨论帖，指向 Claude 生态内的许可证合规行为。https://news.ycombinator.com/item?id=51139671 ｜ 单一来源 · 社区线索
- **百曜科技发布生命科学研发智能体 Halo，称国际双榜 SOTA**（2026-12-31 13:21 CST）—— 量子位报道的厂商宣称，未见评测方法说明。https://www.qbitai.com/2026/12/520306.html ｜ 单一来源 · 厂商宣称
- **威云创达 Day 0 支持 Sand.ai 新一代模型 MAGI-2 本地部署**（2026-12-31 11:16 CST）—— 集成商侧公告。https://www.qbitai.com/2026/12/520260.html ｜ 单一来源 · 未核实
- **具身模型研究称 200+ 任务零样本泛化、效率为 GPT-Ada 的 89 倍**（2026-12-31 11:41 CST）—— 报道未给出任务集与对照口径。https://www.qbitai.com/2026/12/520277.html ｜ 单一来源 · 未核实
- **Nimony 6.0.0 发布**（2027-01-01 00:22 CST）—— Haskell 工具链版本更新。https://nimony.org/version_6_0_0.html ｜ 单一来源 · 未核实
- **Claude 相关开源仓库「Sift Beacon Evidence」出现**（2027-01-01 00:22 CST）—— 社区个人仓库，内容与用途未核实。https://github.com/DavidBellamy/claude-sift-beacon-evidence ｜ 单一来源 · 社区线索

## 后续追踪

- **Grok 5 beta**：官方已公布模型规格、AA 对比表与 beta 政策（API 五折、提高用量上限、需申请） → 本期新增 1.8T 环状 Transformer、100T tokens、22 万 GPU 训练 11 天等训练细节 → 下一步关注 beta 开放范围、API 型号 ID 与速率限制、是否开放权重，以及第三方在 Terminal-Bench、SWE-Marathon 等新基准上的复现结果。
- **River-1-Base**：官方已发布 2.66T 开放权重模型与私有评测对比 → 本期新增训练成本口径（约 138 万 GB300 GPU 小时、约 750 万美元市场价折算）与开放许可要求（名称保留「River」） → 下一步关注 Hugging Face 权重实际下载可用性、后续 instruct 版本是否进入 OpenRouter 等推理平台，以及社区复现其 57.3% MFU 说法。
- **流形空间（Manifold AI）**：此前为新融资传闻 → 本期据报道确认 A1 轮超 3 亿元、累计超 10 亿元、估值超 10 亿美元，并给出 PhyCoder 2.0（>100B）与 flash（>30B）的 2027 年 Q1 计划 → 下一步关注公司或投资方是否发出正式通稿，以及 Q1 是否如期发布与国产芯片 Day0 适配的实测。
- **Gemini 代码失窃案**：Google 已披露攻击者取走代码副本、无模型篡改与数据访问迹象，FT 报道 FBI 介入 → 本期无实质新增 → 下一步关注 Google 是否就「权重是否被取走」给出明确说明。
- **CMU Latent Space Programming**：本期首次出现 → 团队自评 MiniMax-H3 在 Physics-IQ Verified 由 39.8% 升至 64.9% → 下一步关注论文原文与代码是否公开、成本披露，以及是否有独立第三方复现。

## 编辑备注

1. **检索窗口与覆盖说明**：本期目标窗口为 2026-12-31 07:00 — 2027-01-01 07:00（Asia/Shanghai），24 小时，非补跑期。收录以各源站页面自身标注的发布时间为准：SpaceXSI 公告与 river.ai 发布页均为 12 月 31 日；The Verge 报道页面标注 12 月 31 日 12:00 UTC（20:00 CST）；MarkTechPost 的 LSP 报道标注 12 月 31 日 17:58 UTC（01-01 01:58 CST）；arXiv 三篇的提交时间分别为 12-31 03:03 UTC、01:08 UTC、12-30 23:48 UTC（分别落在 11:03、09:08、07:48 CST）。第 9 条（Alexandr Wang 言论）事件日为 12 月 30 日，明确按 72 小时回溯收录并已标注；12 月 31 日的中文转述本身在窗口内。
2. **元旦假期覆盖偏差**：2027 年 1 月 1 日为元旦，多数英文媒体在窗口内发布量明显偏低，本期完整条目数量少于常规期（9 条）。GitHub Blog 的 12 月 31 日年度盘点（Top blog posts of 2026）在上期（EP043）已作为雷达收录，本期不重复。Hugging Face Blog 的 12 月 30 日「Agentic Resource Discovery 1.0 and Banyan」落在上期窗口内，本期按历史去重规则不重复展开。
3. **NotebookLM 网关熔断，已降级出稿**：工具网关会话建立成功（session `02f973b0-253f-4f1d-89c8-b1dde82ed388`），但 `notebooklm-server-info`、`notebooklm-notebook-list`、`firecrawl-firecrawl-search` 三个上游工具均返回 `Tool not available`（同一确定性失败，上游 `http://100.64.0.18:3000/mcp/superpower`）。按 13.5 条「退避重试 1 次后立即熔断」，更换工具重试仍为同一错误，已停止调用，降级为直接检索 + 人工草拟，未阻断出稿。本期正文的事实基础为直接抓取的原始页面与一手 RSS／arXiv API，不含 NotebookLM 生成的结论。恢复网关能力需工具侧处理人介入（本项为本期唯一未达「强依赖 notebooklm」口径的环节，已在此如实标注）。
4. **不可达与未覆盖源站**：techcrunch.com 的 AI 分类 RSS 与 reddit.com/r/LocalLLaMA 的 RSS 本次抓取失败；Mistral、Meta AI、机器之心、DeepSeek、Qwen 官方博客的 RSS 在窗口内无新增条目；qbitai、arxiv、simonwillison、githubblog、verge、mtpost、huggingface、googleai_blog 等源正常读取。本期条目全部来自可达源，未使用付费墙来源（The Information 等 403 站点本期未作为来源）。
5. **口径声明**：本期所有厂商数字（Grok 5 的 AA 指数与各基准分数、River-1-Base 的参数／MFU／goodput／成本、CMU 团队自评的 Physics-IQ 成绩、Manifold 融资与估值、Verge 报道中的用电与电厂规划）均按发布方或报道方口径表述，未写成已独立验证的事实；官方宣称数据一律标注「官方称」或「研究团队自评」；财务与估值数字保留原文口径，不做推算或补充解读。
