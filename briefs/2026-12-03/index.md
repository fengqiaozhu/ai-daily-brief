# AI 早报 2026-12-03

- **期号**：EP039
- **目标受众**：开发者、技术爱好者、AI 工具用户、独立开发者与行业观察者
- **检索时间窗**：主窗 2026-12-02 07:00 — 2026-12-03 07:00（Asia/Shanghai，24 小时）；补扫窗 2026-11-30 07:00 — 2026-12-03 07:00（72 小时，覆盖 2026-12-01 与 2026-12-02 早期遗漏事件）。均以事件首次公开时间为准
- **本期交付物**：Markdown 正文母版（本文件）+ HTML 专业报告 + 来源清单 + 发布建议与待确认项
- **本期无视频**（依据 CMP-472，自 2026-11-11 / EP016 起停用 NotebookLM 视频与音频）
- **与上一期去重**：EP038（2026-12-02）已收录 NVIDIA Vera Rubin 与 Kyber Galaxy、OpenAI 与 AWS re:Invent 合作、黄仁勋众议院听证、GitHub Copilot 组织模型规则关闭、Amazon Ergo、Motional 拉斯维加斯、Jio 与 Accenture 合资、Ora 与 Aries Global 融资、CISA KEV 与 agentic offensive frameworks 通告等；本期不重复收录，仅在「后续追踪」中承接

## 今日概览

**要闻**

1. AWS 与 Anthropic 首次支持 Claude 本地部署：AI Factories 与 Bedrock 双通道上线，Claude Managed Agents for Amazon Bedrock 同步发布，Nitro v7 硬件隔离使供应商无法接触企业数据
2. Google 发布 Gemini 4 Live 与 Gemini 4 Live Translate：官方称响应速度为上一代三倍，新��「proactive video」可分析实时摄像头画面并主动告警
3. OpenAI 将 Dots agent 开放至 ChatGPT Plus 全球用户：官方称 Plus、Pro、Business Standard、Business Premium 全部可用，EEA／英国／瑞士同步开放；据 The Verge，Dots 每月价格下降 80 美元
4. Bernie Sanders 在参议院宣布 AI 为「国家紧急状态」，要求国会采取行动；同期黄仁勋已连续作证近 12 小时

**开发生态**

5. GitHub 自 12 月 2 日起默认拦截 pull_request_target 工作流：受影响公共仓库若无显式事件策略许可即被阻断，私有与内部仓库不受影响
6. GitHub AI 用量 REST API 新增按模型 token 明细：企业、组织与用户三个端点各返回六项原始 token 计数
7. GitHub 用量报告新增 user_id 列：适用于详细用量、AI 用量与 premium request 用量报告，username 之后的列位置整体右移一位
8. GitHub 计费用量报告 API 自 2027 年 1 月 1 日起只返回过去 24 个月数据
9. GitHub 2027 年 1 月 5 日起实施平台限额：组织与企业的用户数、团队数与组织数均设软上限与硬上限
10. GitHub 将于 2027 年 2 月 1 日起拒绝含 URL fragment 的 OAuth 与 GitHub App 回调地址，理由为不符合 RFC 6749 且存在令牌劫持风险
11. Vercel MCP 新增四个工具，可直接在 agent 内调用 AI Gateway 的文本、图像、决策与抽取模型

**模型发布**

12. Ai2 发布 MolmoWeb 2 视觉网页 agent：开放 4B 至 27B 三档模型权重与训练数据，以强化学习与安全训练提升长程浏览能力
13. SubQ Savant 1.4 上线 Vercel AI Gateway：官方称 400 万 token 上下文为平台上线时最长，约为次长模型的两倍
14. Google DeepMind 开放 CellGemma 基础模型：可预测细胞对候选疗法的响应，实验室验证其能识别使耐药肿瘤对 CAR-T 敏感的候选药物

**产品应用**

15. Instagram 打击未披露的写实 AI 生成内容：未加 AI 标注的内容将不再进入新受众推荐，反复未披露的账号整体失去推荐资格
16. Waymo 将 13 至 17 岁青少年的 robotaxi 服务扩展到六座美国城市：达拉斯、休斯敦、迈阿密、奥兰多、圣安东尼奥与坦帕
17. OpenAI 与 Salesforce 扩大合作：Salesforce 插件进入 beta，接入 Marketing Cloud 与 Revenue Cloud 工作流，Salesforce 侧向全部开发者与知识工作者开放 ChatGPT Enterprise 与 Codex
18. Cloudflare 收购 Varlock：开源的环境变量与密钥管理工具链加入 Cloudflare，官方称将继续保持 MIT 协议与厂商中立
19. Google 将 Search 的 Preferred Sources 与 Discover 的 Follows 合并为统一的 Favorites 功能

**技术与洞察**

20. OpenAI 经济研究报告：商业用户对大型推理模型的请求量比七个月前增长三倍，官方称技术岗位与部门的模型使用更为密集
21. EVA-Bench 推出多语扩展 EVA-Multilingual：覆盖 9 种语言的 213 个企业场景，评估六套语音 agent 系统
22. Voice Code Bench 进入 Hugging Face Open ASR Leaderboard：官方称两个词错误率相近的模型，关键实体匹配率相差 8.5 个百分点
23. NVIDIA 与美国能源部回顾 Genesis Mission 一年：官方称已从 5,000 余份提案中启动数百个项目

**行业动态**

24. Jeff Dean 的新公司 Discovery Loop 获 12 亿美元种子轮：由 Radical Ventures 与 Khosla Ventures 领投，Alphabet 等参投
25. Google 宣布在佐治亚州 Columbia County 投资 170 亿美元建设数据中心园区，并配套能源与学徒培训计划
26. NVIDIA 官方博客记录 Genesis Mission 与 GTC 华盛顿现场披露的 agent 安全与算力议题

**安全事件**

27. Perplexity 披露遭自主 AI 黑客攻击：攻击者使用开源框架 Cairn 批量尝试提权以劫持其 Amazon Bedrock 账户
28. 黑客组织 Redwave 声称窃取 LifeStance Health 平台 210 万条用户数据；LifeStance 确认系第三方营销供应商被入侵，暂无迹象显示病历被访问
29. CISA 发布国防关键基础设施社区协调指南：由美国陆军、CISA 与联邦伙伴共同制定

**前瞻与传闻**

- 传闻称 Claude 已可通过 Apple Watch 语音调用 —— 单一来源 · 未核实，仅见 TechCrunch 标题，未取到正文
- 传闻称 Fish Audio S3 Pro 与 Transcribe 2 Pro 在 Vercel AI Gateway 上限时免费 —— 单一来源 · 未核实，正文抓取两次超时

## 要闻

### 1. AWS 与 Anthropic 首次支持 Claude 本地部署：AI Factories 与 Bedrock 双通道上线，Nitro v7 提供硬件级隔离

**导语**

AWS 与 Anthropic 于 12 月 2 日在 AWS re:Invent 大会宣布，企业客户首次可在自有数据中心内运行 Claude。据 TechCrunch 报道，新通道通过 AWS 的 AI Factories 服务（原私有云）与 AI 管理服务 Bedrock 提供，并同步发布面向 Amazon Bedrock 的 Claude Managed Agents。

**详细内容**

AI Factories 是一套完全托管的 AWS AI 系统，可在客户自有数据中心内运行，包含 AWS 自研 Trainium 芯片和／或 Nvidia GPU，以及客户原本上云会用的网络、存储与数据库等 AWS 服务；客户提供电力与机房空间，其余由 Amazon 管理。

据 TechCrunch 报道，该方案依赖新版 Nitro v7 硬件隔离，使提示词、输出与文件上传等内容不被模型提供方或 AWS 访问，Amazon 称这也是 Anthropic 首次同意 Claude 本地部署的原因之一。报道同时称，企业正更多采用开源权重模型自行部署，Anthropic 借此把模型送入此前无法触及的场景。

**相关链接**

- https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/ （TechCrunch）

### 2. Google 发布 Gemini 4 Live 与 Gemini 4 Live Translate：官方称响应速度为上一代三倍

**导语**

Google 于 12 月 2 日上线语音模型 Gemini 4 Live 及对应的 Gemini 4 Live Translate。据 The Verge 报道，Google 称新模型响应速度为上一代的三倍，并向开发者推出「proactive video」选项，可分析实时摄像头或屏幕画面并在发生变化时主动提醒用户。

**详细内容**

该功能目前可在 Google 的 AI Studio 与 Gemini Live API 中使用，Google 称其目标是帮助开发者构建「无需等待提问即可在恰当时机介入」的实时助手。Google 称无障碍服务 Aira 已在测试该功能，用于描述用户周围环境并识别进入画面的物体。

需要留意口径边界：速度提升为发布方口径，未见第三方复现数据；官方公告与媒体报道均未给出具体延迟数值与各语言版本的对比结果。

**相关链接**

- https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/ （Google 官方博客）
- https://www.theverge.com/tech/1048977/google-gemini-4-live-launch （The Verge）

### 3. OpenAI 将 Dots agent 开放至 ChatGPT Plus 全球用户：据 The Verge，Dots 每月价格下降 80 美元

**导语**

OpenAI 于 12 月 2 日宣布将 Dots 开放给 ChatGPT Plus 订阅者，并扩展至欧洲经济区、英国与瑞士。官方称 Dots 现已在 Plus、Pro、Business Standard 与 Business Premium 全部套餐全球可用，并在 ChatGPT Enterprise 默认启用。

**详细内容**

据 The Verge 报道，Dots 于 9 月首发时仅面向 Pro 层与 Business Premium、Enterprise 用户，Pro 层起价每月 100 美元，Plus 层为每月 20 美元；报道标题称此次调整使 Dots 每月价格下降 80 美元，ChatGPT 移动应用同步改版以便访问 Dots。

OpenAI 官方列举的 dot 能力包括：察觉账单异常上涨并寻找更划算方案、发现商品降价后核对价格保护政策并在用户批准后退款、跨站筛选符合预算与偏好的房源、发现志愿者活动的排期冲突并协助换班，以及在工作中寻找潜客、标记可能影响上线的缺陷并跟进销售承诺。

**相关链接**

- https://openai.com/index/bringing-dots-to-more-people-in-chatgpt （OpenAI 官方）
- https://www.theverge.com/ai-artificial-intelligence/1048500/openai-chatgpt-dots-plus-mobile-redesign （The Verge）
- https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus/ （TechCrunch）

### 4. Bernie Sanders 在参议院宣布 AI 为「国家紧急状态」，同期黄仁勋已作证近 12 小时

**导语**

美国参议员 Bernie Sanders 于 12 月 2 日在参议院全院发言，宣布 AI 为「国家紧急状态」，称国会在缺乏最基本防护的情况下允许该产品开发与部署，并呼吁国会采取行动以「避免人类层面的灾难」。

**详细内容**

据 TechCrunch 报道，Sanders 在发言中大量引用 Yoshua Bengio 与 Geoffrey Hinton 等 AI 先驱的观点，并称「我可能被视为激进派，但我认为人类必须保留对这个星球的控制权」。报道还提到，他指出今年美国各地地方选票中共有 47 项与 AI 数据中心相关的提案，其中仅一项支持数据中心建设的提案获得通过。

报道同时称，Nvidia 首席执行官黄仁勋于 12 月 1 日在众议院委员会领衔人面前作证近 12 小时，议题包括其与被指认为中国间谍的 Alice Huang 的关系以及 AI 芯片对华转运；黄仁勋将于 12 月 3 日出席参议院银行委员会公开听证。Sanders 发言本身属个人立场主张，不构成已生效的政策动作。

**相关链接**

- https://techcrunch.com/2026/12/02/bernie-sanders-declares-ai-a-national-emergency-and-calls-upon-congress-to-prevent-a-catastrophe-for-humanity/ （TechCrunch）

## 开发生态

### 5. GitHub 自 12 月 2 日起默认拦截 pull_request_target 工作流

**导语**

自 2026 年 12 月 2 日起，GitHub Actions 将在受影响的公共仓库中默认阻断 pull_request_target 工作流，除非存在明确允许该事件的 GitHub Actions 事件策略。官方称私有与内部仓库不受影响，已配置的事件策略继续生效。

**详细内容**

pull_request_target 触发的工作流在基础仓库上下文中运行，可访问仓库密钥；在该上下文中执行来自 fork 的不可信代码，可能导致密钥泄露或构建流水线被攻陷。官方建议维护者通过 Policy insights 查看被阻断的工作流运行情况，并将受影响工作流改用更安全的事件；确有需要时应创建或更新适用的事件策略显式放行，并可限定到特定工作流文件。

该变更适用于 GitHub Free、GitHub Team 与 GitHub Enterprise Cloud 上受影响的公共仓库。

**相关链接**

- https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/ （GitHub Changelog 官方）

### 6. GitHub AI 用量 REST API 新增按模型 token 明细

**导语**

GitHub 于 12 月 2 日在 REST API 的 AI credit 用量端点中加入按模型拆分的 token 计数。官方称每个用量条目包含六项原始 token 计数，不含定价与折扣调整，且权限范围不变。

**详细内容**

新增返回计数的端点为：企业级 GET /enterprises/{enterprise}/settings/billing/ai_credit/usage、组织级 GET /organizations/{org}/settings/billing/ai_credit/usage、用户级 GET /users/{username}/settings/billing/ai_credit/usage。六项计数分别为：发送给模型的输入 token、模型生成的输出 token、发送给模型的图像输入 token、模型生成的图像输出 token、模型读取的缓存 token，以及写入缓存的 token（不含扩展缓存创建）。

官方称这些计数沿用 AI 用量报告的同一套定义，可直接拉入自有看板与工具，并继承端点已有的时间范围、用户与模型等过滤条件；token 计数通常从 2026 年 12 月 1 日起的用量开始统计，早期接入客户可能含该日期之前的部分数据。计数对 Copilot Business 与 Copilot Enterprise 的管理员开放，Copilot 个人版对所有人开放。

**相关链接**

- https://blog.github.com/changelog/2026-12-02-per-model-token-breakdown-in-the-ai-usage-rest-api/ （GitHub Changelog 官方）

### 7. GitHub 用量报告新增 user_id 列，username 之后的列位置整体右移

**导语**

GitHub 于 12 月 2 日发布公告，用量报告的 username 列旁新增 user_id 列。官方称该列记录产生用量的账户 ID（含机器人账户），无法归属到账户的用量则为空。

**详细内容**

官方给出的两个用途是：在用户修改用户名后继续跟踪其用量，以及把报告行与审计日志中的事件对应起来。该变更适用于详细用量报告、AI 用量报告与 premium request 用量报告，包括通过 REST API 导出的版本；汇总用量报告不变。

影响范围为 GitHub Enterprise Cloud 的全部账户类型与 GitHub Team 上的独立组织。官方明确提示：username 之后的每一列都右移一位，按列位置读取报告的脚本需要改为按表头名读取。此外，来自不同已删除账户的用量现在分行显示而非合并为 username 为空的一行，因逐行取整方式变化，自行汇总的合计值在末位小数上可能存在细微差异。

**相关链接**

- https://blog.github.com/changelog/2026-12-02-usage-reports-now-include-a-user-id-column/ （GitHub Changelog 官方）

### 8. GitHub 计费用量报告 API 自 2027 年 1 月 1 日起只返回过去 24 个月数据

**导语**

GitHub 公告称，自 2027 年 1 月 1 日起，Get billing usage report 相关 REST API 端点只返回过去 24 个月的数据，与 AI credit 与 premium request 用量报告端点的保留期限保持一致。

**详细内容**

官方称该变更影响所有套餐下的用户与组织，以及 GitHub Enterprise Cloud 上的企业（含使用数据驻留的企业）。需要超过 24 个月历史的用量数据，应在 2027 年 1 月 1 日之前从这些端点导出。

该公告属提前预告性质，本期不构成对现有调用方的即时中断。

**相关链接**

- https://blog.github.com/changelog/2026-12-02-billing-usage-report-api-limited-to-the-past-24-months/ （GitHub Changelog 官方）

### 9. GitHub 2027 年 1 月 5 日起实施平台限额：组织、企业用户数与团队数均设软硬上限

**导语**

GitHub 公告称自 2027 年 1 月 5 日起，将对关键企业与组织能力引入平台限额，以维持平台稳定性、可用性与性能。官方给出的限额表对组织用户数、组织团队数、企业组织数与企业用户数分别设定软上限与硬上限。

**详细内容**

官方公布的限额为：每个组织的用户数软上限 25,000、硬上限 50,000；每个组织的团队数软上限 25,000、硬上限 50,000；每家企业（GitHub Enterprise Cloud）的组织数软上限 500、硬上限 1,000；每家企业（GitHub Enterprise Cloud）的用户数软上限 50,000、硬上限 100,000。

接近软上限时，管理员会看到站内横幅并收到邮件通知；达到硬上限时不会删除既有组织、用户、团队与资源，但增加成员、创建组织等会推高用量的操作会被阻断，直至用量回落到限额以下。官方称审计日志会记录达到软硬上限的条目；对生效时已超过标准限额的组织与企业，GitHub 可能按现有用量分配定制限额。

**相关链接**

- https://blog.github.com/changelog/2026-12-01-upcoming-github-platform-updates-to-protect-the-customer-experience/ （GitHub Changelog 官方）

### 10. GitHub 将于 2027 年 2 月 1 日起拒绝含 URL fragment 的 OAuth 与 GitHub App 回调地址

**导语**

GitHub 公告称，自 2027 年 2 月 1 日起，GitHub 将拒绝使用含 URL fragment 的重定向 URI 的 OAuth 授权请求，并停止允许注册与使用此类回调地址。官方给出的理由是这不符合 OAuth 2.0 规范（RFC 6749 第 3.1.2.3 节），且 fragment 可被用于在重定向过程中截获授权码或令牌。

**详细内容**

过渡期内，官方称开发者会在应用设置中看到警告，通过该应用登录的用户也会看到提示信息。该变更适用于 github.com 上的 Free、Team 与 Enterprise Cloud 套餐，不适用于 GitHub Enterprise Server。

**相关链接**

- https://blog.github.com/changelog/2026-12-02-deprecating-redirect-uri-fragments-for-oauth-and-github-apps/ （GitHub Changelog 官方）

### 11. Vercel MCP 新增四个工具，可直接在 agent 内调用 AI Gateway 模型

**导语**

Vercel 于 12 月 2 日在 changelog 中宣布，Vercel MCP 现可直接运行 AI Gateway 模型。官方称新增四个工具，覆盖文本生成、图像生成、决策型提问与抽取四类任务。

**详细内容**

四个工具分别为：generate_ai_gateway_text，把一段对话发送到任意 AI Gateway 文本模型并返回回复；generate_ai_gateway_image，从文本提示生成最多 4 张图像，可指定尺寸、质量与输出格式；generate_ai_gateway_decision，向决策模型就单一输入提出类型化问题，返回选项、分数与布尔概率，用于分类、路由、校验与打分；以及面向抽取任务的 generate_ai_gateway_extraction。

对开发者的意义在于：agent 可在不切换到外部 HTTP 调用的前提下直接复用 AI Gateway 上托管的多家模型。

**相关链接**

- https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models （Vercel changelog 官方）

## 模型发布

### 12. Ai2 发布 MolmoWeb 2 视觉网页 agent：开放 4B 至 27B 三档权重与训练数据

**导语**

Ai2 于 12 月 2 日发布 MolmoWeb 2，一组可直接处理长程浏览任务的视觉网页 agent。官方称本次同时释出三个尺寸的模型权重与训练数据，从紧凑的 4B 到能力最强的 27B。

**详细内容**

官方给出的示例任务包括：在 Resy 上找出西雅图国会山附近两家可周六晚七点容纳四人用餐的餐厅并比较菜系、价格区间与评分；或定位某个开源 LLM 的能力说明、找到其代码库并判断其在 GitHub 上的热度。

官方称仅会点击、输入与滚动并不足够，agent 需要学习何时应用这些技能、在陌生网站上导航，并识别何时不应动作；MolmoWeb 2 通过强化学习、更具挑战性的训练样本与安全训练来提升表现。官方称在评测中 27B 版本优于此前具备开放训练配方的主流网页 agent，但未在本期取到具体基准表与对照设置。

**相关链接**

- https://huggingface.co/blog/allenai/molmoweb2 （Hugging Face 官方博客）

### 13. SubQ Savant 1.4 上线 Vercel AI Gateway：官方称 400 万 token 上下文为上线时最长

**导语**

Subquadratic 的长上下文推理模型 SubQ Savant 1.4 于 12 月 2 日上线 Vercel AI Gateway。官方称其 400 万 token 上下文窗口为 AI Gateway 上线时最长，约为次长模型的两倍。

**详细内容**

官方称该窗口长度足以把整个代码库、一批大型合同或长篇研究档案放进一次请求，而无需切分或自建检索流水线；模型同时接受文本、图像与 PDF，文档可直接以文件形式提交。官方还称提示缓存为隐式启用，因此重复请求无需显式管理缓存。

具体推理框架支持、单价与区域可用性本期未取到官方定价页原文。

**相关链接**

- https://vercel.com/changelog/subq-savant-1-4-now-available-on-ai-gateway （Vercel changelog 官方）

### 14. Google DeepMind 开放 CellGemma 基础模型：预测细胞对候选疗法的响应

**导语**

Google DeepMind 于 12 月 1 日发布开放模型 CellGemma，用于预测人体细胞对候选疗法的响应。官方称该模型可让研究者以虚拟方式批量筛查数千种药物与基因靶点，并优先排序最有希望的治疗策略。

**详细内容**

官方称该模型已在与学术伙伴的合作中接受实验室检验：相关工作识别出使此前耐药的肿瘤细胞对 CAR-T 免疫治疗敏感的候选药物，该发现已在实验室得到验证。

本期补录说明：EP038 的待确认项已列出「DeepMind CellGemma」并注明已取到原文但受时间预算限制未收录，本期按承诺补入，位于 72 小时补扫窗。

**相关链接**

- https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/ （Google 官方博客）

## 产品应用

### 15. Instagram 打击未披露的写实 AI 生成内容：未标注内容不再进入新受众推荐

**导语**

Instagram 于 12 月 2 日宣布更新规则，帮助标识「看起来真实但由 AI 生成」的内容。官方称可能被误认为真实照片的 AI 生成内容必须带 AI 披露声明，且未正确披露的写实 AI 内容将被限制触达。

**详细内容**

官方明确豁免明显风格化的内容，例如卡通与数字艺术，或仅经过轻微 AI 修改的内容。未加披露的写实 AI 内容将不再具备进入新受众推荐的资格；反复发布未披露 AI 内容的账号，其整体也将不再具备推荐资格。创作者在帖子可能被排除出推荐时会收到通知，补充披露或申请复核即可恢复资格。

在发布前，Instagram 会检查文件是否包含行业标准的 AI 信号并先行告知创作者。官方还称近期引入「Captured with a camera」标签，用于标记经确认由相机拍摄、仅做裁剪、剪辑或亮度调整等轻微编辑的照片与视频；Facebook 侧则将「AI creator」标签替换为面向含 AI 生成人物的页面的「AI-generated Page」。

**相关链接**

- https://techcrunch.com/2026/12/02/instagram-cracks-down-on-undisclosed-realistic-ai-generated-content/ （TechCrunch）
- https://www.theverge.com/tech/1048699/instagram-unlabeled-ai-content-recommendations-blocked （The Verge）

### 16. Waymo 将 13 至 17 岁青少年的 robotaxi 服务扩展到六座美国城市

**导语**

Waymo 于 12 月 2 日宣布，把允许青少年叫车的项目扩展到六座新的美国城市。官方称 13 至 17 岁、绑定家长或监护人账户的青少年，可在达拉斯、休斯敦、迈阿密、奥兰多、圣安东尼奥与坦帕呼叫无人驾驶 robotaxi。

**详细内容**

据 TechCrunch 报道，Waymo 于 2025 年夏季在凤凰城首次推出青少年账户，同年 9 月扩展到纳什维尔。按其指引，青少年账户必须连接到家长或监护人账户，激活后方可叫车。

报道把该扩展描述为这家 Alphabet 旗下公司寻求新客户的一个例子。开放城市数量、车队规模与安全员配置等细节本期未取到官方公告原文。

**相关链接**

- https://techcrunch.com/2026/12/02/waymo-is-opening-its-robotaxi-services-to-teens-in-six-more-cities/ （TechCrunch）

### 17. OpenAI 与 Salesforce 扩大合作：Salesforce 插件进入 beta，Salesforce 侧开放 ChatGPT Enterprise 与 Codex

**导语**

OpenAI 与 Salesforce 于 12 月 2 日宣布扩大合作，把新的销售、营销与营收运营工作流带入 ChatGPT，并以 OpenAI 模型驱动更多 Salesforce 产品。官方称增强版 Salesforce 插件已进入 beta。

**详细内容**

官方称增强后的 Salesforce 插件在既有 Sales Cloud 技能之外，加入 Marketing Cloud 与 Revenue Cloud 的工作流，面向市场团队、销售团队与营收运营团队；进入 ChatGPT 后可用语音讨论客户信息，也可把持续性工作委派给 OpenAI 的主动型 agent dots。

合作的对向部分为：Salesforce 将向其全部开发者与知识工作者提供 ChatGPT Enterprise 与 Codex，Salesforce 自身也将在更多产品中使用 OpenAI 模型，并扩大 ChatGPT 与 Codex 的内部使用。官方公告未披露本次合作的金额或商业条款。

**相关链接**

- https://openai.com/index/expanding-our-salesforce-partnership （OpenAI 官方）

### 18. Cloudflare 收购 Varlock：官方称将继续保持 MIT 协议与厂商中立

**导语**

开源的环境变量与密钥管理工具 Varlock 于 12 月 2 日宣布加入 Cloudflare。官方称 Varlock 将继续积极开发、保持开源（MIT 协议）并对所有人保持厂商中立。

**详细内容**

官方称该工具提供 .env.schema 文件并纳入版本控制，用 JSDoc 风格的装饰器注释（例如 @required）声明类型与规则，并提供新的函数语法以从外部保险库或加密的本地文件安全加载密钥。

官方给出的背景是：多数项目缺乏单一事实来源，需要拼接过期的 .env.example 文件、README、自定义校验代码与散落在仓库各处的注释；敏感 API 密钥以明文存放在开发者的 .env 文件里，经聊天工具传递，并被复制到多个看板中。官方称把这类环境配置纳入编码 agent 的工作范围后，原本脆弱的整理工作立即成为安全风险。

**相关链接**

- https://blog.cloudflare.com/varlock-joins-cloudflare/ （Cloudflare 官方博客）

### 19. Google 将 Search 的 Preferred Sources 与 Discover 的 Follows 合并为统一的 Favorites 功能

**导语**

Google 于 12 月 2 日上线 Favorites 功能，把 Search 中的 Preferred Sources 与 Discover 中的 Follows 合并为同一套机制。据 The Verge 报道，该改动同时覆盖 Search、Discover 与 AI Mode，用户可在此管理偏好的网站来源。

**详细内容**

官方口径显示 Favorites 面向的是「找自己常用网站」这一高频场景，与搜索结果排序本身解耦。报道同时提到另一条相关线索：The Verge 引述 Business Insider 称 Google 内部路线图显示，搜索负责人 Liz Reid 希望把 Search 转变为「个人知识 agent」，结合搜索引擎与聊天机器人及 agent 能力，并纳入用户的常用站点、订阅、第三方应用、兴趣与项目；该路线图覆盖 2027 年及以后，属未确认信息，本期仅列入线索。

**相关链接**

- https://www.theverge.com/tech/1048580/google-favorites-search-news-discover-ai-summaries （The Verge）

## 技术与洞察

### 20. OpenAI 经济研究报告：商业用户对大型推理模型的请求量比七个月前增长三倍

**导语**

OpenAI 经济研究团队于 12 月 2 日发布报告《The demand for frontier intelligence》。官方称商业用户对大型推理模型的请求量已是七个月前的三倍，研究覆盖今年先后发布的三个模型家族。

**详细内容**

官方称研究以 GPT-5.5（4 月）、GPT-5.6（7 月）与 GPT-6（9 月初）三个模型家族发布前后商业用户的行为变化为观察对象，主要结论包括：商业用户对前沿模型的请求量上升；技术岗位与部门使用前沿模型的频率更高；基准表现提升幅度更大的部门，前沿模式使用增长更快。

报告数据来自 OpenAI 自有平台的用户行为，属发布方口径，且以 OpenAI 用户结构为样本，外推到全部企业 AI 需求时需谨慎。

**相关链接**

- https://openai.com/index/the-demand-for-frontier-intelligence （OpenAI 官方）

### 21. EVA-Bench 推出多语扩展 EVA-Multilingual：覆盖 9 种语言的 213 个企业场景

**导语**

ServiceNow AI 于 12 月 2 日发布 EVA-Bench 的多语扩展 EVA-Multilingual，覆盖 9 种语言（含英语）的全部 213 个企业场景。官方称该扩展面向企业语音 agent 实际面对的多语言场景，并给出了六套语音 agent 系统的评测结果。

**详细内容**

官方称现有语音 agent 基准（含 EVA-Bench 初版）均以英语评估，而企业语音 agent 经常服务多语言来电者，会遇到英语中不存在的挑战：把某个字母与同音数字混淆、使用与所配置性别不一致的动词形式、或改写用户用印地语拼读出来的英文产品名。

官方说明其对 EVA 数据与指标的调整，以及这些错误的具体表现，并称已对六套语音 agent 系统给出结果。逐系统的分数与语言维度对照本期未逐项抄录。

**相关链接**

- https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual （Hugging Face 官方博客）

### 22. Voice Code Bench 进入 Open ASR Leaderboard：官方称两个词错误率相近的模型实体匹配率相差 8.5 个百分点

**导语**

BeSimple 构建的 Voice Code Bench 已并入 Hugging Face Open ASR Leaderboard 的英文短音频结果。官方称该基准含 300 段人工录制的英文职场音频与 1,482 个标注值，排行榜在词错误率之外同时报告关键令牌实体匹配率。

**详细内容**

官方给出的动机是：词错误率把所有词等同看待，但邮箱地址、命令行参数、账户标识、URL、日期、文件路径、金额、产品编码与度量值等关键实体一旦出错，下游系统就无法正确执行。

官方称 Whisper large-v3 与 Parakeet TDT 0.6B v3 在同一批录音上的词错误率都接近 10%，但实体匹配率分别为 87.31% 与 78.81%，相差 8.5 个百分点。评分使用固定版本的开放权重 Qwen3.8-27B 作为评审模型，只要能从转写中还原出该值即计分。

**相关链接**

- https://huggingface.co/blog/voice-code-bench （Hugging Face 官方博客）

### 23. NVIDIA 与美国能源部回顾 Genesis Mission 一年：官方称已从 5,000 余份提案中启动数百个项目

**导语**

美国能源部（DOE）副部长 Darío Gil 与 NVIDIA 超大规模与高性能计算副总裁 Ian Buck 于 12 月 2 日在 GTC 华盛顿「新兴技术驱动科学突破」炉边对话中回顾 Genesis Mission 的第一年。官方称该项目一年间已从行政命令推进到覆盖聚变能源、关键材料等方向的数百个在研项目。

**详细内容**

官方称该项目从 5,000 余份提案中遴选，已启动数百个项目，并被 DOE 称为该部门历史上规模最大的响应；Gil 的核心表述是，这一场计算革命将改变美国科学与工程的实践方式。

同期 NVIDIA 官方博客还记录了黄仁勋在 GTC 华盛顿加入「agent 时代的安全与保障」专题讨论，参与方包括 NVIDIA、Hugging Face、CrowdStrike、Palantir 与美国战争部；黄仁勋的表述是安全与能力并非取舍关系，agent 需要最小权限与持续监控构成的「力场」，并应在数字孪生中完成训练与测试再部署。

**相关链接**

- https://blogs.nvidia.com/blog/doe-genesis-mission-gtc-dc-26/ （NVIDIA 官方博客）
- https://blogs.nvidia.com/blog/jensen-huang-agent-safety-panel-gtc-dc/ （NVIDIA 官方博客）

## 行业动态

### 24. Jeff Dean 的新公司 Discovery Loop 获 12 亿美元种子轮

**导语**

Google 前首席科学家 Jeff Dean 于 12 月 2 日宣布，其新公司 Discovery Loop 完成 12 亿美元种子轮融资。据 TechCrunch 报道，该轮由 Radical Ventures 与 Khosla Ventures 领投。

**详细内容**

报道称参投方还包括 Lightspeed、Kleiner Perkins、Doerr Capital 以及 Google 母公司 Alphabet，并含 200 余位天使投资人，包括 Geoffrey Hinton、Yann LeCun、John Hennessy、Jennifer Doudna、Fei-Fei Li、Raquel Urtasun 与 Vint Cerf。

报道称 Dean 于 8 月离职创办该公司，联合创始团队包括 Sanjay Ghemawat、Quoc Le 与 Oriol Vinyals；经 400 场面试后团队现有 43 人。官方口径称 Discovery Loop 为公益公司，目标是以更快的速度把科学技术的益处带给世界；Dean 未透露具体产品方向，但提到团队已自建可扩展的版本控制系统与分布式文件系统等基础设施。融资金额为媒体报道口径，未取到公司公告原文。

**相关链接**

- https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed/ （TechCrunch）

### 25. Google 宣布在佐治亚州 Columbia County 投资 170 亿美元建设数据中心园区

**导语**

Google 于 12 月 2 日宣布在美国佐治亚州 Columbia County 投资 170 亿美元建设新的数据中心园区。官方称该投资将带来直接的的经济效益，包括数千个建设岗位与 450 个长期运营岗位。

**详细内容**

官方称其在佐治亚州已有近 20 年的办公与数据中心布局，本次同时把该州的能源影响基金扩大到 1,500 万美元，用于支持房屋防风雨改造、能效升级等降低居民电费的项目，并向佐治亚州全州每一个 IBEW／NECA 学徒培训中心提供 100 万美元支持。

官方给出的培训目标是到 2030 年培训超过 2,700 名新学徒，并使佐治亚州预计的电工人才管线提升 120% 以上。投资额、岗位数与管线比例均为发布方口径，未取到第三方核验。

**相关链接**

- https://blog.google/innovation-and-ai/infrastructure-and-cloud/global-network/columbia-county-georgia/ （Google 官方博客）

### 26. NVIDIA 官方博客记录 GTC 华盛顿现场披露的 agent 安全与算力议题

**导语**

NVIDIA 官方博客于 12 月 2 日记录了 GTC 华盛顿场次的三项披露：DOE 与 NVIDIA 对 Genesis Mission 一年的复盘、黄仁勋加入 agent 安全专题讨论，以及 GTC 期间发布的 Kyber Galaxy 轨道计算平台与 DSX POD 容器化基础设施。

**详细内容**

黄仁勋在专题讨论中的表述包括：安全与能力不是取舍关系；运行、监控与装备 agent 的系统需要最小权限与持续监控构成的「力场」；agent 应像机器人一样先在数字孪生中完成红蓝对抗训练与测试再部署；以及 Kyber Galaxy 是一台「将要进入太空」的太阳能供电、辐射冷却的超级计算机。

该条目为现场披露的官方记录性内容，与第 23 条同源、侧重产品与工程口径，两条并存以便分别呈现项目进展与 agent 安全论述。Kyber Galaxy 的详细参数已在 EP038 收录，本期不重复。

**相关链接**

- https://blogs.nvidia.com/blog/jensen-huang-agent-safety-panel-gtc-dc/ （NVIDIA 官方博客）
- https://blogs.nvidia.com/blog/doe-genesis-mission-gtc-dc-26/ （NVIDIA 官方博客）

## 安全事件

### 27. Perplexity 披露遭自主 AI 黑客攻击：攻击者使用开源框架 Cairn 批量尝试提权

**导语**

Perplexity 于 12 月 2 日发布详细的事后复盘，称其在 11 月第一周击退了一场持续数天的 AI 驱动的网络攻击。据 TechCrunch 报道，攻击者先花费数天悄悄收集凭据，随后向 Perplexity 服务器大量发送提权尝试，目标是获得足够权限以劫持公司的 Amazon Bedrock 账户。

**详细内容**

报道称关键的转折是 Perplexity 定位到其中一个指挥控制服务器，该服务器被公开暴露在互联网上，因此公司得以获得异常完整的攻击视图。攻击使用了名为 Cairn 的开源框架，与近期造成大量麻烦的 Artex 框架类似。

报道还称至少有另外两家公司遭遇了类似攻击，报告中仅以「Company A」与「Company B」指代，目标同样是攻陷可访问前沿模型的账户。Perplexity 称已成功化解攻击。攻击方身份、得手数据范围与是否已发生数据外泄，官方复盘原文本期未取到。

**相关链接**

- https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens/ （TechCrunch）

### 28. 黑客组织 Redwave 声称窃取 LifeStance Health 平台 210 万条用户数据

**导语**

一个自称 Redwire 的黑客组织于 12 月 2 日声称对心理健康在线远程医疗平台 LifeStance Health 造成数据泄露，影响 210 万名用户。据 TechCrunch 报道，患者在 12 月 2 日夜间收到该组织的邮件，邮件由被入侵的邮箱发出而非 LifeStance 官方发出。

**详细内容**

LifeStance 发言人向 TechCrunch 确认，公司确实发生了一起涉及某未具名第三方营销供应商的数据泄露，表示「近期我们获悉某第三方通过第三方站点未经授权访问了部分 LifeStance 数据，目前没有迹象表明患者的电子健康记录被访问」，并称调查仍在进行。

报道称已被 TechCrunch 核对的泄露数据包含患者姓名、邮箱地址、电话号码及患者转诊来源，部分记录含心理健康提供者的姓名；黑客邮件中称窃取了患者保险承保方与预约日期。LifeStance 官网称其软件被全美 8,000 多家心理健康服务方使用。数据是否已实际售出、是否含未健康记录但仍属敏感的健康相关数据，官方尚未定论。

**相关链接**

- https://techcrunch.com/2026/12/02/hacking-group-claims-data-breach-at-therapy-platform-lifestance-by-mass-emailing-patients/ （TechCrunch）

### 29. CISA 发布国防关键基础设施社区协调指南：由美国陆军、CISA 与联邦伙伴共同制定

**导语**

美国网络安全和基础设施安全局（CISA）于 12 月 2 日发布《Defense Critical Infrastructure Community Coordination Guide》。官方称该指南由美国陆军、CISA 与联邦伙伴共同制定，目标是改善军事设施与关键基础设施所有方、运营方及地方部门之间的协调。

**详细内容**

指南的适用范围覆盖电力、水务、交通、通信、燃料等由私营公用事业、商业伙伴与地方政府拥有运营的基础设施，官方将这些设施列为军事设施的依赖项。

指南的协调对象还包括地方执法部门、应急响应人员、州级官员及其他相关方。指南全文为外部公开发布物，本期未逐条抄录其协调机制与检查清单。

**相关链接**

- https://www.cisa.gov/resources-tools/resources/defense-critical-infrastructure-community-coordination-guide （CISA 官方）

## 前瞻与传闻

- 传闻称 Claude 已可通过 Apple Watch 语音调用 —— 单一来源 · 未核实。仅见 TechCrunch 标题与链接，正文未取到，能力范围、地区与支持机型均不明
  https://techcrunch.com/2026/12/01/you-can-now-use-claude-by-talking-to-your-apple-watch/
- 传闻称 Fish Audio S3 Pro 与 Transcribe 2 Pro 在 Vercel AI Gateway 上限时免费 —— 单一来源 · 未核实。官方 changelog 正文两次抓取超时，限免的起止日期与适用范围未取到
  https://vercel.com/changelog/fish-audio-s3-pro-and-transcribe-2-pro-now-available-on-ai-gateway-for-free
- 传闻称 Google 计划把 Search 改造为「个人知识 agent」 —— 单一来源 · 未核实。据 The Verge 引述 Business Insider 看到的内部路线图，覆盖 2027 年及以后
  https://www.theverge.com/tech/1048395/google-ai-search-roadmap-report

## 后续追踪

- 黄仁勋涉华与听证系列：12-01 赴众议院委员会领衔人闭门作证近 12 小时、12-02 参议员 Sanders 在参议院宣布 AI 为国家紧急状态 → 12-03 将出席参议院银行委员会公开听证 → 国会三个委员会结论与 H200 对华销售调查
- Claude 本地部署：本期 AWS AI Factories 与 Bedrock 双通道上线，Nitro v7 提供硬件级隔离 → 本期无新增 → on-premises 形态的定价、可用区域、企业版功能边界与 Anthropic 侧官方公告原文
- Gemini 4 Live 与 Live Translate：本期随 Gemini 4 家族上线，官方称速度为上一代三倍并新增 proactive video → 本期无新增 → 具体延迟数值、翻译语种覆盖与 Gemini Live API 的定价
- OpenAI Dots：9 月首发仅限 Pro 层与 Business Premium／Enterprise，本期开放至 Plus 全球并扩展至 EEA／英国／瑞士 → 据 The Verge 每月价格下降 80 美元 → Plus 层并发与额度限制、企业版默认启用后的可配置范围
- GitHub 平台限额与合规变更：本期公布 2027-01-05 平台限额、2027-01-01 计费用量报告 24 个月上限、2027-02-01 拒绝 OAuth fragment 回调 → 本期无新增 → 三项变更的迁移窗口与大型企业的定制限额分配情况
- CellGemma：本期补入 EP038 已取到但未收录的原文，官方称已识别使耐药肿瘤对 CAR-T 敏感的候选药物并在实验室验证 → 本期无新增 → 权重下载入口、许可条款与第三方复现
- Anthropic IPO：EP026 报道合计募资 813 亿美元与创始人套现 19.5 亿美元（均为媒体口径） → 本期无新增一手上市文件 → 首份 10-Q、SEC EDGAR 原文与算力承诺的风险因素口径
- CISA 通告与 agentic 攻击：12-01 新增 2 个在野利用漏洞并首次系统点名 5 个 AOF 框架，12-02 Perplexity 披露使用开源框架 Cairn 的自主 AI 攻击 → 本期无新增官方受保护建议 → Cairn 与 Artex 的版本、受影响产品与被利用的默认配置
- LifeStance 数据泄露：12-02 黑客组织 Redwire 声称影响 210 万用户，LifeStance 确认第三方营销供应商被入侵 → 本期无新增 → 涉事供应商身份、是否进入州总检察长通报流程与受影响用户通知范围

## 编辑备注

- **本期真实检索时间窗**：主窗 2026-12-02 07:00 — 2026-12-03 07:00（Asia/Shanghai），补扫窗 2026-11-30 07:00 — 2026-12-03 07:00，均以事件首次公开时间为准。第 14、25、26 条及「前瞻与传闻」中的 Claude on Apple Watch 一条来自 72 小时补扫窗，其余条目落在 24 小时主窗。
- **与 EP038 的去重**：EP038（2026-12-02）已收录 NVIDIA Kyber Galaxy 与 Vera Rubin、OpenAI 与 AWS re:Invent 合作、黄仁勋众议院听证、GitHub Copilot 定向组织模型规则关闭、Claude Opus 4.8 弃用、GitHub 命令面板、Copilot for JetBrains、NVIDIA GeoNeMo、Amazon Ergo、Nemotron、Google 搜索历史训练控制、Meta Muse Charm、Motional 拉斯维加斯、Gray Swan、Anthropic 格密码学、ChatGPT 定位速写本作者、Jio 与 Accenture、Ora、Aries Global、Eon、CISA KEV 新增、CISA agentic offensive frameworks、Character.AI 数据拍卖、Google Authenticator 等 27 条；本期不重复收录。Motional 拉斯维加斯、Jio 与 Accenture 合资、Ora 融资等在 12-02 晚间的原始发布晚于 EP038 截止时点，本期按去重原则不再收录，仅保留相关追踪。
- **事实核查门槛（13.4）**：公开版完整条目均达到「官方已确认」或「多源交叉」；第 1、3、4、16、17、20、24、27、28 条以 TechCrunch 媒体报道为主，其中第 3 条有 OpenAI 官方公告交叉、第 2、15 条有官方与媒体双源、第 23、26 条为 NVIDIA 官方博客原始记录；「前瞻与传闻」三条均为单一来源未核实，只保留标题与链接，不展开细节。所有官方宣称数据（Gemini 4 Live 三倍速度、NVIDIA 10 倍性能口径、Perplexity 实体匹配 87.31%／78.81%、Google 170 亿美元投资与 450 个岗位、Discovery Loop 12 亿美元融资、AWS Nitro v7 隔离能力）均标注发布方口径，未表述为已独立验证的事实。
- **采集限制（一手源不可用项）**：Anthropic 官方 feed、Meta AI Blog、Mistral、Hugging Face Papers、Microsoft AI Blog、xAI、Modal、OpenRouter、VentureBeat、Baseten、Cohere、arXiv cs.AI／cs.CL／cs.LG／cs.SE／cs.CR、LangChain RSS、Ollama、Replicate、Together 本期均返回空响应、解析失败或窗口内 0 条，故本期无「技术与洞察」类的 arXiv 预印本条目。实际抓取成功并逐条核读的一手源为：OpenAI 官方博客、GitHub Changelog、NVIDIA 官方博客、Google 官方博客与 DeepMind 博客、Hugging Face 官方博客、Cloudflare 官方博客、CISA 官方资源页、Vercel changelog；二级源为 TechCrunch 与 The Verge。
- **单条抓取失败与未收录项**：Vercel changelog 的「Fish Audio S3 Pro 与 Transcribe 2 Pro 限时免费」两次抓取超时，仅进线索雷达；GitHub OAuth redirect URI 片段弃用条目在首轮抓取阶段曾两次超时，重试后已取到原文并收录为第 10 条。GitHub 平台限额条目的 changelog 实际发布日期为 2026-12-01，落在 72 小时补扫窗，但因官方公告本身针对 2027-01-05 生效，本期仍按主窗条目处理。
- **NotebookLM 使用情况**：本期已建立网关会话（连接 057b3827-77b7-4f3e-9d20-a13f973b4065），`notebooklm-notebook-create` 返回 504「Remote MCP tool call timed out」（tool_timeout），按例程 13.5 先退避重试一次，仍为同类失败后熔断，降级为「直接检索 + 人工草拟 + 逐条原文核读」。正文未使用任何 NotebookLM 归纳结论，全部条目基于抓取到的原始页面文本撰写。建议由工程侧（丁仪）核查该连接的远程工具调用超时与限流策略。
- **本期为 EP039 正刊**：按例程 13.2「漏跑不排队、一次只补一期」口径，EP038（2026-12-02）为上一期补跑期，本期为 2026-12-03 正刊；2026-11-22 至 2026-12-01 的例程停摆缺口仍在 EP038 的待确认项中，待罗辑决定，本期未做处理。
