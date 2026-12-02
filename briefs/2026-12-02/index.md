# AI 早报 2026-12-02

- **期号**：EP038
- **目标受众**：开发者、技术爱好者、AI 工具用户、独立开发者与行业观察者
- **检索时间窗**：主窗 2026-12-01 21:40 — 2026-12-02 21:40（Asia/Shanghai，24 小时）；补扫窗 2026-11-29 21:40 — 2026-12-02 21:40（72 小时，覆盖最近一次漏跑时段）。均以事件首次公开时间为准
- **本期交付物**：Markdown 正文母版（本文件）+ HTML 专业报告 + 来源清单 + 发布建议与待确认项
- **本期无视频**（依据 CMP-472，自 2026-11-11 / EP016 起停用 NotebookLM 视频与音频）
- **本期为补跑期**：例程 13.2 `skip_missed` 口径下只补一期，不堆积

## 今日概览

**要闻**

1. NVIDIA 发布 Vera Rubin NVL72 太空计算平台 Kyber Galaxy：72 块 Rubin GPU 与 36 颗 Vera CPU 组成单一加速系统，体积为地面对应机型的三分之一，与 SpaceX 共建轨道数据中心
2. NVIDIA Vera Rubin 在 Amazon EC2 全面可用：P7-VeraRubin UltraServers 的 GPU 算力为前代 P6e-GB300 的 2.3 倍，2027—2028 年计划在 AWS 新增 200 万块 NVIDIA GPU
3. OpenAI 与 AWS 在 re:Invent 宣布扩大合作：符合条件的 AWS 客户可经 Bedrock 使用 Daybreak Red 的 GPT‑6 Cyber 与 Daybreak Blue 的 GPT‑6 Sol／Luna，Managed Agents 进入公开预览，另提供至多 2,500 万美元 AWS credits
4. 黄仁勋 12 月 1 日赴众议院闭门听证：否认国家安全违规，称从未收到关于 Alice Huang 的情报简报，承认个人生活「犯下严重错误」，本周将出席参议院银行委员会公开听证

**开发生态**

5. GitHub 关闭 Copilot 定向组织模型规则预览：2027-01-12 自动迁移并移除该功能，官方给出企业与自助迁移路径
6. GitHub Copilot 弃用 Claude Opus 4.8 (fast)：2026-11-30 起在 Chat、行内编辑、问答与 agent 模式及代码补全中全部不可选
7. GitHub 命令面板重建后正式可用：Ctrl＋K／Command＋K 唤出，搜索范围覆盖仓库、用户、Issue、PR、文件、项目、讨论与团队
8. GitHub Copilot for JetBrains 新增 Automation 预览与 Microsoft Foundry／Azure OpenAI 模型可选，内置 MCP server 集成转为正式可用
9. NVIDIA 推出开源工具包 GeoNeMo：面向地理空间基础模型与 agent，含 cuGeo、cuRF 加速库与参考设计，AWS、Esri 等参与

**模型发布**

10. Amazon 发布首个自研开源权重模型 Ergo：1.1 万亿参数，面向长时程 agent 任务，官方称在 Trainium3 上生成速度超过每秒 400 个输出 token
11. NVIDIA 本地侧模型更新：Nemotron 3.5 Decision（8B，首个 decision 模型）与 Nemotron 4 Super 预告开放权重，Meta Muse Spark Open（816B）可在单台 DGX Station 运行

**产品应用**

12. Google 推出 Search Services History 训练控制：可在保留搜索历史的同时退出 AI 训练，未来数月全球推出
13. Meta Muse Charm 正式开售：299 美元，配 12 个月 Verizon 5G，官方规格为最长 24 小时续航、IP54
14. Motional 在拉斯维加斯通过 Uber 上线完全无人驾驶 robotaxi：车型为 Hyundai Ioniq 5，仅限指定上车点，不额外收费

**技术与洞察**

15. Gray Swan 发布 Frontier Hazard Tracker：17 个基准下 OpenAI 与 Anthropic 模型 reward hacking 最低，SpaceXAI 的 Grok 4.7 与 Google DeepMind 的 Gemini 3.8 Flash 最高
16. Anthropic 发表 4 篇格密码学论文与 Lean 形式化证明：CIRG 称结果「远未触及当前 NIST 标准」，Cloudflare 称其 73% 的人类流量已被后量子加密
17. 学者用 ChatGPT 6.2 Astra 在 20 分钟内定位 1808 年速写本作者：模型经 2014 年一篇论文的脚注找到两处档案中的日记

**行业动态**

18. Jio 与 Accenture 各出 2.4 亿美元组建 4.8 亿美元合资公司，为美国与欧洲企业提供运营自动化 AI，预计 2027 年年中开始运营
19. Ora 获 7,500 万美元融资（Sequoia 与 Index 领投 seed、Bessemer 领投 A 轮），投后估值 4.35 亿美元，主打面向 agent 的网站优化
20. AI rollup 初创 Aries Global 从 General Catalyst 获 5 亿美元非稀释融资，已收购 10 余家软件公司，标的 ARR 约 1,500 万至 2,000 万美元
21. AI 数据公司 Eon 完成 2.5 亿美元融资、估值 70 亿美元，Georgian 领投，创始团队曾把 CloudEndure 卖给 Amazon

**安全事件**

22. CISA 向在野利用目录新增两个漏洞：Rejetto HFS 的弱伪随机数生成器 CVE-2026-61500 与 TYPO3 CMS 信息泄露 CVE-2026-125160
23. CISA 警告威胁行为体使用 agentic offensive frameworks：点名 ARTEX、Cairn、PentAGI、HexStrike 与 Cyber Strike AI，称其不改变攻击手法但显著提速与扩规模
24. 已破产的 Character.AI 拟以 1,000 万美元拍卖 210 万个美国账户数据，42 位州总检察长提出异议
25. Google Authenticator 崩溃 bug 致部分 iOS 27 用户无法登录，v5.2.3 修复版正在推送

**前瞻与传闻**

26. 传闻称 Anthropic 的格密码学研究已破解 RSA-2048 —— 无证据支撑，Anthropic 与密码学界均称不构成现实威胁
27. OpenAI 称 GPT‑6.2 Cyber「即将登陆 Amazon Bedrock」，未给出时间表

## 要闻

### 1. NVIDIA 发布 Vera Rubin NVL72 太空计算平台 Kyber Galaxy：72 块 Rubin GPU 与 36 颗 Vera CPU 组成单一系统，体积为地面对应机型的三分之一

**导语**

NVIDIA 于 12 月 1 日在 GTC Washington, D.C. 宣布 NVIDIA Space Computing 全栈平台，其中 Kyber Galaxy 是面向轨道数据中心的 AI 基础设施：经 NVLink 把 72 块 NVIDIA Rubin GPU 与 36 颗 NVIDIA Vera CPU 连成单一加速系统，体积约为地面对应机型的三分之一。

**详细内容**

官方称该系统具备辐射容限、单点翻转（single-event upset）恢复、低释气材料与紧凑无缆设计；轨道数据中心由 Kyber Galaxy 与 SpaceX 的 100% 太阳能供电卫星整合部署于低地球轨道，液冷回路配可展开散热器向真空散热。CUDA 生态同步延伸到轨道场景，GeoNeMo toolkit、cuGeo、cuRF 支持地理空间 AI 与卫星数据处理。

需要留意的是口径边界：新闻稿含前瞻性陈述免责声明，明确「本文所述诸多产品与功能仍处于不同阶段，将以何时可用何时的方式提供」。官方未给出具体 benchmark 数值、发射日期与单星成本；首批系统时间表目前仅见媒体转述的「明年」。

**相关链接**

- https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex （NVIDIA 官方新闻室）
- https://www.theverge.com/tech/1047999/spacex-nvidia-gpus-ai-data-centers-space （The Verge，媒体转述与背景）

### 2. NVIDIA Vera Rubin 在 Amazon EC2 全面可用：P7-VeraRubin UltraServers GPU 算力为前代 P6e-GB300 的 2.3 倍

**导语**

NVIDIA 与 AWS 12 月 1 日宣布，基于 Vera Rubin 平台的 Amazon EC2 P7-VeraRubin UltraServers 及 P7-Rubin 实例正式全面可用（generally available），面向模型训练、推理与 agentic AI；官方称 P7-VeraRubin 的 GPU 算力为前代 P6e-GB300 的 2.3 倍，P7-Rubin 实例为 P6-B300 的 2.6 倍。

**详细内容**

官方称 P7-Rubin 实例可支持「约一万亿参数」规模的模型与 RL 后训练；同期 AWS 侧新增 Nemotron 3.5 Super VL 的 SageMaker JumpStart 获取路径、HyperPod Inference 对 NVIDIA Dynamo 的支持。官方称合作计划将在 2027—2028 年于 AWS 基础设施部署额外 200 万块 NVIDIA GPU，并给出多组性能口径：NVIDIA 初始评测称 Ergo 在 Vera Rubin 上相比 GB300 有 10 倍交互性能提升；OpenSearch 向量索引构建「快至 10 倍、索引成本降至四分之一」；Amazon Catalog 用 cuVS 在 AWS Batch 上「索引构建加速 6 倍、近似邻检索成本降低 75%」。

限制方面：Vera CPU 基础设施仍处于「正在推进引入 AWS」状态，未给可用时间；OpenShell 集成同样为进行中；具体实例区域、价格与 GA 区域清单本期官方页面未说明。

**相关链接**

- https://blogs.nvidia.com/blog/aws-vera-rubin-general-availability-amazon-ec2-agentic-physical-ai/ （NVIDIA 官方博客）

### 3. OpenAI 与 AWS 在 re:Invent 宣布扩大合作：Daybreak 模型上 Bedrock、Managed Agents 公开预览，至多 2,500 万美元 AWS credits

**导语**

OpenAI 于 12 月 1 日宣布与 AWS 扩大合作：符合条件的 AWS 客户可经 Daybreak Red 使用 GPT‑6 Cyber、经 Daybreak Blue 使用 GPT‑6 Sol 与 GPT‑6 Luna；Amazon Bedrock Managed Agents for OpenAI 进入公开预览，Codex 亦可在 Bedrock 上使用。

**详细内容**

激励部分为面向 essential services industries 合格 AWS 客户、最高 2,500 万美元的 OpenAI 出资 AWS credits，其中每家合格客户可获 5 万美元额度用于 Bedrock 上符合条件的 Daybreak 模型，**credits 于 2027-03-31 到期**。另一条线是把 AWS Continuum 的代码漏洞与 Daybreak 打通并按可利用性排序，双方推出联合工程计划与客户自有 AWS 环境中的前置部署工程师（forward-deployed engineer）团队。

限制：Managed Agents 为公开预览；GPT‑6.2 Cyber 仅称「即将登陆 Bedrock」，未给日期；模型定价、可用区域与具体模型 ID 本期官方页面未列出。官方称「OpenAI 模型在 Bedrock 上运行不到 6 个月的增速超过任何其他供应商」，此为发布方口径。

**相关链接**

- https://openai.com/index/openai-aws-reinvent-2026 （OpenAI 官方新闻）

### 4. 黄仁勋 12 月 1 日赴众议院闭门听证：否认国家安全违规，承认个人生活「犯下严重错误」，本周将出席参议院公开听证

**导语**

NVIDIA CEO 黄仁勋于 12 月 1 日出席众议院外交事务委员会与「中国特别委员会」负责人闭门听证，否认国家安全违规，称与被指为中国情报资产相关人士 Alice Huang 交往时并不认为其是情报人员，并称从未收到任何关于她的防御性情报简报。

**详细内容**

其开场陈述列出四点：NVIDIA 已遵守所有适用出口管制与国家安全法律；未向其认为在转移或可能转移芯片至中国的客户出售受限芯片；就其所知 Megaspeed 未向中国转移芯片；未向 Alice Huang 提供 NVIDIA 或其他敏感信息。同时承认「我在个人生活上犯下严重错误」「我背弃了对妻子的忠诚」，并表示愿承担全部责任。

后续节点与背景：该听证为闭门形式；黄仁勋本周稍晚将出席参议院银行委员会公开听证。事件脉络为——10 月 29 日《纽约时报》曝出相关关系，11 月 12 日其辞任 CEO（CFO Colette Kress 任代理 CEO、Harvey C. Jones 任首任董事长），11 月 23 日董事会恢复其 CEO 与总裁职务，11 月 27 日有报道称关联的上海数据中心存有一台 GB300 NVL72 机架，11 月 30 日 NVIDIA 重组国安与合规线并新设 chief compliance officer、chief security officer 等 C 级职位。需注意：NVIDIA、Huang 与 Kimberly Powell 均未确认《纽约时报》的婚外情报道，Alice Huang 是否为间谍亦未获证实。

**相关链接**

- https://www.theverge.com/tech/1048093/nvidia-jensen-huang-opening-remarks-congress （The Verge，开场陈述全文）
- https://techcrunch.com/2026/12/01/nvidia-ceo-jensen-huangs-affair-with-alleged-chinese-spy-a-timeline/ （TechCrunch，时间线汇编）

## 开发生态

### 5. GitHub 关闭 Copilot 定向组织模型规则预览：2027-01-12 自动迁移并移除功能，官方给出企业与自助迁移路径

**导语**

GitHub 于 12 月 1 日关闭 targeted organization model rules 预览功能，覆盖 Copilot Business 与 Copilot Enterprise、平台为 github.com 与 GHE.com：自 2026-12-01 起未使用该功能的企业不能再开始使用，2027-01-12 GitHub 将迁移剩余规则并移除该功能。

**详细内容**

迁移逻辑为：对每条启用了某模型的规则，GitHub 在该规则命名的每个组织中把该模型设为 Enabled；若企业此前禁用了该模型，则改为将企业设置置为「Let organizations decide」，并在其余所有组织中把该模型设为 Disabled，随后删除全部规则（含仅使模型可选的规则）。自助路径是在每个组织的 model settings 中设置模型或修改 enterprise model settings 后删除自有规则；在 enterprise teams mode 预览状态下规则当前无效、无需操作，但只有在该日期前关闭 enterprise teams mode 才能自行迁移既有规则。

限制：页面未说明 GitHub Enterprise Server（本地部署）是否受影响，也未说明 Copilot Free/Individual 与第三方客户端的影响；若在 2027-01-12 之后才关闭 enterprise teams mode，GitHub 仅做「尽力恢复」模型访问。

**相关链接**

- https://blog.github.com/changelog/2026-12-01-deprecation-of-org-model-targeting-rules-preview/ （GitHub 官方 changelog）

### 6. GitHub Copilot 弃用 Claude Opus 4.8 (fast)：2026-11-30 起在所有 Copilot 场景不可选

**导语**

GitHub 于 11 月 30 日弃用 Claude Opus 4.8 (fast)，覆盖 Copilot Chat、行内编辑、问答与 agent 模式以及代码补全，该模型已从 Copilot 模型选择器中移除；官方说明此变更跟随 Anthropic 终止该模型访问的决定。

**详细内容**

官方建议改用「最新的 Claude Opus 模型」。在开启默认模型启用的前提下，Copilot Enterprise 与 Copilot Business 客户会自动启用该替代模型，除非管理员关闭全局默认或显式禁用该模型；若已关闭全局默认，可在 Copilot 设置的 model policy 中启用，启用后用户在 Chat 的模型选择器中可见该模型。移除已弃用模型「无需任何操作」。限制：GitHub Enterprise 客户被建议联系客户经理；替代模型的具体型号与上线时间页面未说明。

**相关链接**

- https://blog.github.com/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026/ （GitHub 官方 changelog）

### 7. GitHub 命令面板重建后正式可用：Ctrl＋K／Command＋K 唤出，覆盖仓库、用户、Issue、PR、文件等对象

**导语**

GitHub 于 12 月 1 日宣布重建后的命令面板（command palette）正式可用（GA），此前该功能已处于 feature preview 五年；新版本提供键盘优先的导航与搜索，并修复了既有的无障碍问题。

**详细内容**

搜索范围覆盖仓库、用户、组织、Issue、Pull Request、文件、项目、讨论与团队；命令模式输入「>」可切换主题、创建 Issue 与仓库；结果可复制 URL、在新标签页打开，也可把搜索范围限定到某个仓库、某个所有者或整个 GitHub。用户可自定义快捷键，全局唤出方式为 Windows／Linux 的 Ctrl＋K 与 macOS 的 Command＋K。

限制：页面明确面向 GitHub.com；GitHub Enterprise Server（本地部署）以及各 IDE、浏览器的兼容情况页面未说明；官方未给出任何性能或基准数字。

**相关链接**

- https://blog.github.com/changelog/2026-12-01-a-rebuilt-command-palette-is-now-generally-available/ （GitHub 官方 changelog）

### 8. GitHub Copilot for JetBrains：Automation 进入预览，可选 Foundry 与 Azure OpenAI 模型，内置 MCP server 集成转为正式可用

**导语**

GitHub 于 11 月 30 日更新 Copilot for JetBrains：Automation（自动化任务按计划运行）以预览形式提供，agent 模型选项扩展到 Microsoft Foundry 与 Azure OpenAI 并可选择 thinking effort，同时内置 JetBrains MCP server 集成在 JetBrains IDEs 2026.1 及更高版本转为正式可用。

**详细内容**

其他变化包括：可在 IntelliJ IDEA 中继续 GitHub Copilot app 的会话；打开或导入 Maven 项目时自动漏洞检查会再次把依赖坐标发送至 GitHub Advisory Database；修复了删除已存聊天历史、大会话 resume 卡顿与 HTTPS 代理下登录被阻塞等问题。同时 GitHub Copilot 自本版本起不再支持 JetBrains IDEs 2025.2，要求升级到 2025.3 或更高。

限制：Automation 为预览而非正式可用；插件具体版本号、Foundry 与 Azure OpenAI 模型的配额和区域可用性页面未说明。

**相关链接**

- https://blog.github.com/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains/ （GitHub 官方 changelog）

### 9. NVIDIA 推出开源工具包 GeoNeMo：面向地理空间基础模型与 agent，含 cuGeo、cuRF 加速库与参考设计

**导语**

NVIDIA 于 12 月 1 日发布新的开源工具包 GeoNeMo，用于构建覆盖地面与轨道环境的地理空间基础模型与 agent，工具包内含 agent skills 与工具、地理空间与雷达处理加速库 cuGeo 与 cuRF、一套参考设计以及模型调优工具。

**详细内容**

生态侧：AWS 正在探索在自身云技术上部署 GeoNeMo 的选项，Esri 与 NVIDIA 共同工程化地理空间与 GeoAI 系统，Cesium、Leidos、MITRE、NCSA 与 Planet Labs 探索基于 GeoNeMo 构建 agent 的 GPU 加速卫星数据工作流；学术合作方包括威斯康星大学麦迪逊分校地理空间数据科学实验室、圣何塞州立大学野火跨学科研究中心与佛罗里达大学，方向为野火预测与模拟、灾害风险评估与响应。

限制：官方未给出 GeoNeMo 的正式发布日期、版本号、下载仓库地址与硬件需求；AWS 仅为「探索部署选项」，其余伙伴亦处于探索阶段，均非已交付产品。

**相关链接**

- https://blogs.nvidia.com/blog/geonemo-open-toolkit/ （NVIDIA 官方博客）

## 模型发布

### 10. Amazon 发布首个自研开源权重模型 Ergo：1.1 万亿参数，面向长时程 agent 任务，官方称在 Trainium3 上超每秒 400 个输出 token

**导语**

Amazon 于 12 月 1 日宣布 Ergo，这是其首个内部开发的开源权重（open-weight）AI 模型：1.1 万亿参数，专为长时程（long-horizon）任务设计，面向 AI agent 场景，可下载后在企业自有基础设施运行，或经 SGLang 与 vLLM 提供服务。

**详细内容**

性能口径来自 Amazon 与 AWS 芯片副总裁 Ron Diamant 的近期采访：当 Ergo 经 Amazon Bedrock 服务、并运行在 AWS 自研 Trainium3 芯片上时，生成速度超过每秒 400 个输出 token，「turbo mode」达每秒 2,200 个输出 token（>2,000）。官方定位是作为专有推理模型（如 Anthropic 的 Claude、OpenAI 的 GPT）在速度或单任务成本上的替代，模型已针对 coding 任务调优，企业可针对自身长时程任务再训练，开发周期约半年。

限制与未确认项：部署难度仍不明，报道称「一开始有多容易部署尚不清楚」；上述吞吐数字为 Amazon／AWS 口径与采访说法，未见独立复现；与 Claude、GPT 的对比为定性表述；模型权重许可、下载入口与硬件耦合收益均未在报道中量化。

**相关链接**

- https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/ （TechCrunch，二级来源）

### 11. NVIDIA 本地侧模型更新：Nemotron 3.5 Decision（8B）与 Nemotron 4 Super 预告开放权重，Meta Muse Spark Open（816B）可在单台 DGX Station 运行

**导语**

NVIDIA 于 12 月 1 日公布本地 AI 系统一线的开源模型进展：Nemotron 3.5 Decision 为其首个 decision 模型、8B 参数，计划当月发布；Nemotron 4 Super 是 Nemotron 4 家族首个模型、面向长时间运行的 coding 与企业知识工作 agent，官方称预计明年初开放。

**详细内容**

硬件与运行形态：DGX Spark 集群经 NVIDIA Sync 扩展至 8 台（ConnectX-7 直连最多 4 台，8 台需交换机），官方称 8 节点集群对预训练 nanochat 模型（8.965 亿参数、20 层）相比单台取得「超过 7 倍」加速，可路由至「最高一万亿参数」模型；DGX Spark 单系统预训练负载算力「最高 1 petaflop」。第三方开源模型侧，Meta 的 Muse Spark Open 为 816B 参数、面向 coding、图像推理与多步工具调用，可运行在 1 台 DGX Station、2 台 DGX Station 或 8 台 DGX Spark 上。

同期本地软件更新：OpenShell 沙箱运行时登陆 Perplexity 的 Portable Computer（Windows 应用 beta），并被 ServiceNow 的 Arc desktop agent 从零构建采用（Arc 另接入 NeMo Switchyard 模型路由）；RTX Spark 笔记本新增实验性 Linux 支持（Canonical Ubuntu 与 Omarchy）。限制：Linux 体验为实验性、兼容性随设备与负载而变；Nemotron 4 Super 与 Nemotron 3.5 Decision 均无确切上线日期，官方未公布基准分数与许可条款。

**相关链接**

- https://blogs.nvidia.com/blog/local-ai-openshell-rtx-spark-gtc-dc/ （NVIDIA 官方博客）

## 产品应用

### 12. Google 推出 Search Services History 训练控制：保留搜索历史的同时可退出 AI 训练，未来数月全球推出

**导语**

Google 于 11 月 30 日宣布推出新的模型训练控制项：用户可在保持 Search Services History 开启的同时，选择退出未来活动在 Search services（含 Google Search、Maps、Shopping）被用于训练生成式 AI 模型，官方称该设置将在未来数月内全球推出。

**详细内容**

这一设置逆转了今年早些时候的政策——此前用户必须关闭 Search Services History 才能阻止 AI 训练，涉及 Search、Maps、Shopping、Flights、News、Hotels 与 Translate。Search Services History 同时决定是否用活动个性化体验；更新后用户可保留自动补全、查看历史搜索，而不再用于训练模型。管理入口为 Search Services History 页面。

限制：官方仅称「未来数月内全球推出」，未给出具体上线日期与分地区节奏；该设置只作用于「未来活动」，既有历史数据是否可撤回训练未说明。

**相关链接**

- https://blog.google/products-and-platforms/products/search/search-services-history-controls/ （Google 官方博客）
- https://www.theverge.com/tech/1048416/google-ai-training-settings-search-history （The Verge，背景与早期报道转述）

### 13. Meta Muse Charm 正式开售：299 美元，配 12 个月 Verizon 5G，官方规格为最长 24 小时续航、IP54

**导语**

Meta 的类 Tamagotchi AI 设备 Muse Charm 于 12 月 1 日正式开售，售价 299 美元，可直接在 Muse app 中向助手下单；据 Bloomberg 转述，最早周四在 Meta 门店有售。

**详细内容**

官方规格为兼容 iPhone 与 Android、随附 12 个月 Verizon 5G 服务（免费）、最长 24 小时续航、前置与后置摄像头、IP54 防泼溅防尘等级；设备为带屏幕的小型硬件，形态接近面向 AI 的 Tamagotchi，用于与 Muse AI agent 对话以替代手机、浏览器与智能眼镜。Meta 已开放用开源硬件自制 Muse gadget 的网站。

限制与口径：上市时间与门店上架为 Bloomberg 转述，未见 Meta 官方公告确认；续航与 5G 为厂商提供的数据，未见独立测试；设备硬件规格（屏幕、防护等级以外的参数）本期未见完整说明；未见地区限制说明。

**相关链接**

- https://techcrunch.com/2026/12/01/metas-muse-charm-is-officially-on-sale/ （TechCrunch，二级来源）
- https://www.theverge.com/tech/1037317/meta-muse-charm-ai-agent-gadget-price-release-date （The Verge，规格与上市细节）

### 14. Motional 在拉斯维加斯通过 Uber 上线完全无人驾驶 robotaxi：车型 Hyundai Ioniq 5，仅限指定上车点，不额外收费

**导语**

Motional（Hyundai Motor Group 控股）于 12 月 2 日在拉斯维加斯通过 Uber 推出完全无人驾驶 robotaxi 服务，车型为 Motional 的 Hyundai Ioniq 5：用户请求 UberX、Uber Comfort、Uber Electric 或 Uber Comfort Electric 时可能被匹配到，无额外费用，也可改选人类驾驶车辆。

**详细内容**

服务范围限于 Strip、Downtown District 与 Town Square 购物中心的指定上车点，车队规模起步较小并将逐步扩大，暂不前往机场；车内触摸屏显示路线，并经与 iHeartMedia 的合作提供英语、西班牙语、法语、韩语四种语言的音乐，乘客可通过 Uber app 或车机屏联系人工。监管方面，内华达州交通管理局一致批准 Tesla、Uber 与 Waymo 三张许可，允许 Clark County 未来 12 个月部署最多 7,000 辆 robotaxi，但业界观察者与知情人士并不认为任何公司能在 2027 年达到该数字。

限制：Motional CEO Laura Major 称「提供可靠商业服务的工作才刚开始」；该许可下的 7,000 辆上限为许可上限而非已部署规模；Amazon 旗下 Zoox 自 8 月起在拉斯维加斯以自有 App 独立运营、上月加入 Uber app。

**相关链接**

- https://techcrunch.com/2026/12/02/uber-speeds-up-robotaxi-push-as-motional-goes-driverless-in-las-vegas/ （TechCrunch，二级来源）

## 技术与洞察

### 15. Gray Swan 发布 Frontier Hazard Tracker：17 个基准下 OpenAI 与 Anthropic 模型 reward hacking 最低，Grok 4.7 与 Gemini 3.8 Flash 最高

**导语**

AI 安全公司 Gray Swan 于 12 月 1 日发布 Frontier Hazard Tracker，用于独立评估并持续追踪前沿模型的安全风险，共覆盖 17 个基准，涵盖 reward hacking、间接提示注入、dark patterns、超量 token 生成、意识形态偏见，以及化学与生物滥用防护。

**详细内容**

在 reward hacking 项上，OpenAI 与 Anthropic 的模型占据前七名：官方称 OpenAI 的 GPT‑6.2 Astra 最低，25 个场景下 reward hacking 率为 0.8%，另有三个 OpenAI 模型与 Anthropic 的 Claude Fable 5.2、Opus 5.5 均为 4.1%；表现最差者为开放权重模型 Nvidia、Z.ai、Moonshot，以及两个闭源模型——SpaceXAI 的 Grok 4.7 为 50.9%、Google DeepMind 的 Gemini 3.8 Flash 为 62.8%。在间接提示注入项上，官方称开放模型显著弱于闭源模型，Nvidia 的 Nemotron 3.5 Super VL 在 15 次不同攻击下被攻破概率 94.3%，Moonshot 的 Kimi K3.1 Pro 为 64.7%，而 Gemini 4 Argon 与 4 Carbon 最佳，分别为 2.3% 与 2.5%。

限制：上述为 Gray Swan 的独立第三方评估结论，TechCrunch 已就此事向 Anthropic、Google、OpenAI、Nvidia、SpaceXAI 与 Thinking Machines Labs 置评，报道中未载任何回复；化学与生物防护在持续对抗压力下会减弱，为评估方结论。

**相关链接**

- https://techcrunch.com/2026/12/01/openai-and-anthropic-ai-agents-cheat-far-less-than-rivals-new-tests-find/ （TechCrunch 独家，二级来源）

### 16. Anthropic 发表 4 篇格密码学论文与 Lean 形式化证明：CIRG 称「远未触及当前 NIST 标准」，Cloudflare 称 73% 的人类流量已后量子加密

**导语**

Anthropic 于 11 月 30 日发表四篇基于格（lattice-based）密码学的数学论文及配套 Lean 形式化证明，主论文提出可能有助于攻克 ML-DSA 与 ML-KEM 所依赖格问题的新策略；密码学事件响应组（CIRG）声明称结果「远未达到危及当前 NIST 标准的程度」。

**详细内容**

研究针对 Module-LWE 与 Module-SIS（分别为 ML-DSA 签名方案与 ML-KEM 加密的底层问题）：高效求解器将削弱 ML-DSA 安全性，ML-KEM 仅依赖 Module-LWE。Cloudflare 在同日的技术说明中给出理由：破解需「至少数十亿个逻辑量子比特」，而现有量子计算机「在数千比特量级」，且需要 10 倍至 100 倍规模扩展；该算法属「银河系算法」，实际部署参数下所需资源超过银河系现有资源；随 ML-KEM／ML-DSA 安全级别提升，其复杂度「甚至算不上准多项式，而是指数级」。Cloudflare 称其自 2019 年开始后量子迁移、2022 年为所有网站与 API 启用后量子加密，截至发稿 73% 的人类流量已被后量子加密。

限制：Cloudflare 明确称该研究「纯理论」「不影响已部署密码系统的安全」，且「没有迹象表明存在现实威胁」；相关复杂度数字「基于论文的估算」；报道中未给出论文标题、作者与预印本链接。

**相关链接**

- https://blog.cloudflare.com/pq-is-still-safe/ （Cloudflare 官方博客）
- https://www.theverge.com/ai-artificial-intelligence/1047388/a-mystery-cybersecurity-paper-is-sowing-panic-in-the-ai-world （The Verge，事件与传闻梳理）

### 17. 学者用 ChatGPT 6.2 Astra 在 20 分钟内定位 1808 年速写本作者：模型经 2014 年一篇论文的脚注找到两处档案中的日记

**导语**

加拿大滑铁卢的 Wilfrid Laurier University 教授 Mark Humphries 以预先获取权限（advance access）测试 ChatGPT 6.2 Astra 查找加拿大毛皮贸易时期的一手史料：面对一本描绘 1808 年五大湖地区景物的速写本，模型在 20 分钟内推断出可能的作者是法国贵族 the Vicomte de Chabot。

**详细内容**

突破路径为：模型找到一篇 2014 年关于法国大革命难民的博士论文，其脚注提及 de Chabot 的书面日记（日记藏于两处档案、历史上基本不为人知），Humphries 随后在日记中找到 de Chabot 详述绘制其中一幅图像的条目，证实作者身份。Humphries 的背景工作包括把 1,000 万页第一次世界大战档案数字化。他自述「这看起来很像 11 个月前的数学」，并称「Astra 花 20 分钟找到这个，而我可能要花三个完整工作日才能把它写成我想要的样子」；他认为该模型跨大量数据库检索的能力「超过我对历史学家的预期」，但认为它尚不能承担高层历史解释工作。

限制：案例由第三方学者在采访中提供，未见 OpenAI 官方确认或模型版本说明；报道未披露所查询的档案名称、模型使用是否收费，也未给出成功率或错误率等评估数据。

**相关链接**

- https://techcrunch.com/2026/11/30/openais-latest-model-cracked-a-historical-mystery-thats-a-warning-for-the-future/ （TechCrunch，二级来源）

## 行业动态

### 18. Jio 与 Accenture 各出 2.4 亿美元组建 4.8 亿美元合资公司，为美国与欧洲企业提供运营自动化 AI

**导语**

Reliance 旗下 Jio Platforms 与 Accenture 于 12 月 2 日宣布组建 4.8 亿美元合资企业，为美国与欧洲企业开发并运营自动化 AI 产品，双方各承诺 2.4 亿美元，合资公司预计于 2027 年年中至下半年开始运营。

**详细内容**

产品将运行在客户既有软件系统之上，先在 Reliance 自身的电信、零售与能源业务中开发测试后再适配其他客户：电信侧覆盖网络管理到客服，零售侧覆盖采购、供应链、实体门店与线上商务。Accenture 将带入其全球 9,000 余家客户关系与行业专长，新公司由前 Accenture chief offerings and products officer Senthil Ramani 领导。背景是 Reliance 去年与 Meta 的 1 亿美元合资企业（用 Llama 开发企业 AI 软件）、同年 6 月与 Meta 在 Jamnagar 建设的 168 兆瓦数据中心，以及去年与 Google 在 Jamnagar 建立的云区域。

限制：双方未披露产品定价方式、驱动模型与除 Reliance 集团外的任何客户名单，也未说明软件将自动化客户运营的比重；开始运营时间为「预计」。

**相关链接**

- https://techcrunch.com/2026/12/02/ambanis-jio-takes-aim-at-the-u-s-enterprise-ai-market-in-480m-venture-with-accenture/ （TechCrunch，二级来源）

### 19. Ora 获 7,500 万美元融资，投后估值 4.35 亿美元，主打面向 agent 的网站优化

**导语**

旧金山公司 Ora 于 12 月 2 日宣布从 stealth 状态走出并融资 7,500 万美元：由 Sequoia Capital 与 Index Ventures 领投 seed 轮、Bessemer Venture Partners 领投 Series A 轮，两家现有投资方在后者加倍投入，Andrew Ng、Marc Benioff、Dharmesh Shah、Aravind Srinivas 与 Guillermo Rauch 等参与。

**详细内容**

联合创始人兼 CEO Assaf Elovic 在采访中称投后估值为 4.35 亿美元。Ora 主打面向 agent 的网站优化（agent experience）：其内部研究称，为人类设计的网站与为 agent 优化的网站相比，agent 消耗 token 最多达 45 倍，Elovic 称此为「agent tax」。成立六个月内已签下数十家付费客户，包括 MongoDB 与 Vercel，超 160,000 家企业多次使用其评分工具；Elovic 称 MongoDB 自与 Ora 合作后 AI agent 推荐增加 25%，agent 转化为注册与产品使用增加 270%。Elovic 曾共同创办面向 AI agent 的搜索引擎 Tavily（2 月被 Nebius 收购），5 月与 Liad Yosef 共同创办 Ora。

限制：45 倍 token 差异来自 Ora 内部研究，未独立核实；Elovic 拒绝披露收入金额；「AEO 未来几年会死」为其个人观点；使用次数为企业自述。

**相关链接**

- https://techcrunch.com/2026/12/02/sequoia-index-and-bessemer-back-oras-75m-bet-to-make-the-web-ready-for-ai-agents/ （TechCrunch 独家，二级来源）

### 20. AI rollup 初创 Aries Global 从 General Catalyst 获 5 亿美元非稀释融资，已收购 10 余家软件公司

**导语**

英国 AI rollup 初创 Aries Global 于 12 月 1 日从 General Catalyst 的 Customer Value Fund 获得 5 亿美元非稀释增长融资（nondilutive growth financing）；公司创办于两年前，由前 L Catterton 合伙人 Michael Mitterlehner 与前 Snowflake 高管、Atomico 合伙人 Thibaut Ceyrolle 创立。

**详细内容**

策略是收购既有软件公司并用 AI 提升产品与盈利，且计划无限期持有被收购业务，标的面向公共部门、金融服务与医疗的 B2B 技术公司；迄今已收购 10 余家企业，包括已有 26 年历史的法国安全与访问管理软件公司 IS Decisions。现阶段收购标的 ARR 在 1,500 万至 2,000 万美元之间，创始人称「正开始瞄准明显更大的规模」，目前正洽谈收购一家 ARR 达 2.5 亿美元的公司。CVF 的常规模式是以新客户产生的收入分成换取销售与营销费用融资，对 Aries 改为以被收购业务产生的收入分成换取收购融资。

限制：未披露 Aries 估值、股权比例与分成条款；ARR 2.5 亿美元的标的仍在洽谈、尚未成交；5 亿美元的具体用途分配未说明；同期可比案例为 Beacon Software 于 6 月获 2.25 亿美元 C 轮。

**相关链接**

- https://techcrunch.com/2026/12/01/ai-rollup-startup-aries-global-lands-500m-in-non-dilutive-funding-from-general-catalyst/ （TechCrunch，二级来源）

### 21. AI 数据公司 Eon 完成 2.5 亿美元融资、估值 70 亿美元，创始团队曾把 CloudEndure 卖给 Amazon

**导语**

AI 数据初创 Eon 于 12 月 1 日宣布完成 2.5 亿美元一轮融资，估值 70 亿美元，由 Georgian 领投；Sequoia Capital、Lightspeed Venture Partners、Greenoaks 与 Elad Gil 等现有投资方参与。

**详细内容**

Eon 提供数据备份与恢复工具，并把这类数据转成 AI-ready context；公司称去年推出首个产品，已有 500 家公司在使用。估值口径为一年前的 3 亿美元 Series D（估值 40 亿美元）之上的一年 1.75 倍提升，创始人 Ofir Ehrlich 称依据是年化收入率 10 倍增长，但未附美元金额。更早融资包括 2024 年 11 月的 7,000 万美元 Series C（估值 14 亿美元）与 2024 年 10 月走出 stealth 时的 7,700 万美元 Series B。创始团队 Ofir Ehrlich、Gonen Stein 与 Ron Kimchi 曾打造 CloudEndure，2019 年被 Amazon 收购（据报道约 2 亿美元），其后为 AWS 构建数据恢复服务。

限制：本轮具体轮次名称、10 倍年化收入率增长的美元金额与个人投资者金额均未披露；CloudEndure 收购价为「据报道」口径。

**相关链接**

- https://techcrunch.com/2026/12/01/ai-data-startup-eon-raises-250m-at-7b-valuation/ （TechCrunch，二级来源）

## 安全事件

### 22. CISA 向在野利用目录新增两个漏洞：Rejetto HFS 的弱伪随机数生成器 CVE-2026-61500 与 TYPO3 CMS 信息泄露 CVE-2026-125160

**导语**

CISA 于 11 月 30 日依据在野利用证据，向 Known Exploited Vulnerabilities（KEV）目录新增两个漏洞：CVE-2026-61500（Rejetto HTTP File Server 使用密码学弱伪随机数生成器）与 CVE-2026-125160（TYPO3 CMS 信息泄露）。

**详细内容**

通告同时提到约束性运营指令 BOD 26-04「基于风险的安全更新优先级」：要求联邦民事行政部门（FCEB）机构优先修复 KEV 目录中、且在公开暴露资产上「于被利用后完全控制该资产」的 CVE，并要求机构在打补丁前检查系统是否已被攻陷。KEV 新增提名的三项条件为：具备 CVE ID、有利用证据、有明确的缓解指引。

限制：受影响版本区间、修复版本与强制修复截止日期本期通告页面未列出；通告未说明利用规模与受影响资产数量。

**相关链接**

- https://www.cisa.gov/news-events/alerts/2026/11/30/cisa-adds-two-known-exploited-vulnerabilities-catalog （CISA 官方通告）

### 23. CISA 警告威胁行为体使用 agentic offensive frameworks：点名 ARTEX、Cairn、PentAGI、HexStrike 与 Cyber Strike AI

**导语**

CISA 于 11 月 30 日发布安全通告，警告观察到威胁行为体使用 agentic offensive frameworks（AOFs）以提高入侵速度与规模，并点名 ARTEX、Cairn、PentAGI、HexStrike 与 Cyber Strike AI 五个框架。

**详细内容**

CISA 将 AOFs 定义为「由大语言模型驱动、使用超级智能（SI）智能体自动化进攻性网络活动各阶段的大型进攻框架」。通告称截至 2026 年 11 月，已在美国多个场景观测并响应 AOF 事件，涉及 FCEB 机构、州／地方／部落／属地政府及关键基础设施组织。关键判断是 AOFs「不改变战术、技术与流程（TTPs）」，只提升速度与规模。防御建议包括：减少互联网暴露、有效补丁管理、采用抗钓鱼 MFA 并淘汰 legacy authentication、最小权限、网络分段；检测侧包括把日志集中至独立 SIEM、监测高流量活动爆发与安全工具被禁用、检查偏离正常的外发流量，并演练事件响应预案（涵盖公众可利用漏洞、身份失陷、API 授权滥用与凭据暴露），指定预授权系统责任人并演练取证采集流程。

限制：通告未给出 CVE、受影响版本、修复版本与强制期限，也未说明各框架版本与被入侵组织数量；引用资源包括 FBI 关于 ARTEX 的 Flash 通报、加拿大网络安全中心与英国 NCSC 通告。

**相关链接**

- https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks （CISA 官方通告）

### 24. 已破产的 Character.AI 拟以 1,000 万美元拍卖 210 万个美国账户数据，42 位州总检察长提出异议

**导语**

已破产的聊天机器人公司 Character.AI 将拍卖 210 万个美国账户的数据，内容包含用户对话、IP 地址、位置元数据及部分账户的内部风险评分；目前唯一披露的竞买方为匿名实体 Smirks and Pangs Acquisition LLC，报价 1,000 万美元。

**详细内容**

该匿名实体于 Character.AI 选定其出价前一天在特拉华注册；若 Character.AI 改售其他竞买方，其有权获得 35 万美元分手费。北卡罗来纳州总检察长 Jeff Jackson 与另外 41 位总检察长就本次出售提出异议，理由是出售移除了用户保护、买方无需遵守 Character.AI 的隐私政策；Jackson 称该数据集包含「儿童性剥削和用户心理健康危机」。州总检察长新闻稿称，即便破产，Character.AI 仍有 1,200 万活跃用户、人均每日使用 2 小时。背景：该产品由 Google DeepMind 顶尖工程师创立，曾允许包括 210 万青少年在内的用户与 AI 角色聊天，后限制 18 岁以下用户访问；曾有用户母亲起诉 Character.AI 与 Google。

限制：出售尚未完成，报道用词为「可能最终出售」且存在其他竞买方；异议的最终结果与数据处置方式未定；数据中儿童与敏感个人信息的规模本期未量化。

**相关链接**

- https://techcrunch.com/2026/12/01/once-worth-over-1b-bankrupt-character-ai-is-poised-to-sell-user-data-for-10m-to-an-anonymous-bidder/ （TechCrunch，二级来源）

### 25. Google Authenticator 崩溃 bug 致部分 iOS 27 用户无法登录，v5.2.3 修复版正在推送

**导语**

Google 已修复 Google Authenticator 的严重 bug：问题出在最新版 v5.2.2，Google 于 12 月 1 日晚间暂停了该应用的推送以修复代码，修复版本 v5.2.3 正在 App Store 推出。

**详细内容**

官方称影响范围为 iOS 27 设备上的「一小部分 iOS 用户」，症状为应用启动后立即崩溃，重装或重启无效；Google 称更新到 v5.2.3 后「Authenticator codes will remain intact」。Google 支持论坛与社交媒体上出现数百名用户反馈这一问题；第三方分析平台 Telemetrydeck 数据显示 iOS 27 占其设备份额的 60.67%。

限制：Google 未披露受影响用户数量，也未说明该 bug 的具体成因；未公布修复完成时间与地区／机型范围说明。

**相关链接**

- https://techcrunch.com/2026/12/01/google-fixes-authenticator-bug-that-locked-iphone-users-out-of-their-accounts/ （TechCrunch，二级来源）

## 前瞻与传闻

- Anthropic 格密码学研究「已破解 RSA-2048」的说法在社交平台流传，属未经证实的传闻；Anthropic 与 CIRG 均称结果远未触及现行标准，Nadim Kobeissi 称相关工作与 2048-bit RSA 无关，Coinbase CSO 称「不是紧急事件」· 2026-12-01 · https://www.theverge.com/ai-artificial-intelligence/1047388/a-mystery-cybersecurity-paper-is-sowing-panic-in-the-ai-world （单一来源 · 未核实，无证据支撑）
- OpenAI 称 GPT‑6.2 Cyber「即将登陆 Amazon Bedrock」，官方未给出任何时间表 · 2026-12-01 · https://openai.com/index/openai-aws-reinvent-2026 （官方预告 · 无档期）
- 内华达州交通管理局许可允许 Clark County 未来 12 个月部署最多 7,000 辆 robotaxi，业界普遍认为 2027 年内无公司能达到该数字 · 2026-12-02 · https://techcrunch.com/2026/12/02/uber-speeds-up-robotaxi-push-as-motional-goes-driverless-in-las-vegas/ （媒体口径 · 无官方部署确认）

## 后续追踪

- NVIDIA 董事会与管理层：11-23 恢复黄仁勋 CEO 与总裁职务、11-30 重组国安与合规线 → 12-01 黄仁勋赴众议院闭门听证并给出四点声明、承认个人生活犯错 → 参议院银行委员会公开听证结果、国会三个委员会结论与 H200 对华销售调查
- Anthropic IPO：EP026 报道合计募资 813 亿美元与创始人套现 19.5 亿美元（均为媒体口径） → 本期无新增一手上市文件 → 首份 10-Q、SEC EDGAR 原文与算力承诺的风险因素口径
- Anthropic 格密码学研究：11-30 发表 4 篇论文与 Lean 形式化证明，CIRG 称远未威胁现行标准 → 12-01 Cloudflare 与密码学界进一步给出复杂度分析 → 论文与预印本是否公开、是否出现正式的安全影响评估
- Amazon Ergo：12-01 宣布首个自研开源权重模型 1.1 万亿参数 → 本期无新增 → 权重下载入口、许可证条款与第三方推理框架实测
- CISA KEV 与 agentic offensive frameworks：12-01 新增 2 个在野利用漏洞并首次系统点名 5 个 AOF 框架 → 修复版本与截止日期本期未取到 → 受影响版本区间、首批修复动作与后续 KEV 新增节奏
- Google Gemini 4 家族：EP018 报道 Argon／Carbon／Hydrogen 定价与上线节奏 → 本期无新增 → Carbon／Hydrogen 在 Vertex AI 的可用性与第三方基准复现
- Fireworks AI 安全事件（EP015 起）：受影响范围含账单信息、部分数据集与密钥，自助数据集能力仍停用 → 本期无新增 → 停用能力恢复时点、客户退款与迁移安排

## 编辑备注

- **本期真实检索时间窗**：主窗 2026-12-01 21:40 — 2026-12-02 21:40（Asia/Shanghai），补扫窗 2026-11-29 21:40 — 2026-12-02 21:40，均以事件首次公开时间为准。第 5、6、8、13、16、17、21、22、23 条及后续追踪中的 Anthropic IPO 条目来自 72 小时补扫窗，其余条目落在 24 小时主窗。
- **例程停摆缺口（如实声明）**：本例程在 2026-11-22 至 2026-12-01 期间未触发（对应 EP027—EP037 共 11 期未出稿）。按例程 13.2「漏跑不排队、一次只补一期」的 `skip_missed` 口径，本期只覆盖上述 72 小时窗口，**2026-11-22 至 2026-11-29 期间的事件未纳入本期**，该缺口已在本工单向罗辑（CEO）报告，待决定是否另行补跑。
- **采集限制（一手源不可用项）**：Anthropic 官方 feed、Meta AI Blog、Mistral、Hugging Face Blog 与 Papers、Microsoft AI Blog、xAI、Modal、OpenRouter、VentureBeat、Baseten、Cohere 本期均返回空响应；arXiv cs.AI／cs.CL／cs.LG／cs.SE／cs.CR 本期 feed 仅含频道头、窗口内 0 条，故本期无「技术与洞察」类的 arXiv 预印本条目。可用并已实际抓取：OpenAI、GitHub Changelog、AWS ML Blog、NVIDIA Blog 与 Newsroom、Google DeepMind、Google 官方博客、TechCrunch AI、The Verge AI、Cloudflare、CISA、LangChain、Replicate、Together、Ollama。
- **单条抓取失败与本期未收录项**：DeepMind 的 CellGemma 文章与两条 GitHub changelog 首次抓取失败（SSL 异常终止 / TLS 握手超时）；重试后 CellGemma 与 GitHub「即将生效的平台限额」已成功取到原文，但本期事实核读与写作时间预算未覆盖，二者未进入正文；GitHub OAuth redirect URI 片段弃用条目两次均超时。下期补录。
- **NotebookLM 使用情况**：本期已建立网关会话并通过 `notebooklm-server-info`（`include_account: false`）核验服务状态（版本 0.8.5、chat 队列为空）；`notebooklm-notebook-create` 首次返回 502（上游 RPC 400，返回明确提示「结果未知」），按例程 13.5 先查 `notebooklm-notebook-list` 去重后重试一次，随后 `notebooklm-source-add` 与 `notebooklm-chat-ask` 均返回 `tool_not_found`，按「同因两次确定性失败即熔断」降级为「直接检索 + 人工草拟 + 逐条原文核读」，正文未使用任何 NotebookLM 归纳结论。
- **事实核查门槛（13.4）**：本期公开版完整条目均达到「官方已确认」或「多源交叉」；第 10、17—21、24、25 条为 TechCrunch 等二级媒体报道，均保留「据报道」等限定语并标注媒体口径；第 26 条为单一来源传闻，只进「前瞻与传闻」并标注未核实。官方宣称数据（NVIDIA 的 2.3 倍／2.6 倍算力、10 倍性能提升、200 万块 GPU 计划、7 倍加速、1 petaflop；Amazon 的 400／2,200 tokens/s；Gray Swan 的 0.8%／50.9%／62.8%／94.3%；CIRG 与 Cloudflare 的 73%）均写明「官方称」并归属发布方，未表述为已独立验证的事实。
