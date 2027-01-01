# AI 早报 2027-01-02（EP045）

## 今日概览

本期 24 小时主窗口为 **2027-01-01 07:00 — 2027-01-02 07:00（Asia/Shanghai）**。1 月 1 日为元旦假期，官方发布稀少，按 13.1 条把补扫范围扩至 72 小时（**2025-12-30 07:00 起**），各条目已在正文中标注首次公开时间与是否属窗口外回溯。

**要闻**

1. Anthropic 承认两年多把 Claude 聊天标题、项目与产物标题误发给反欺诈商 Sift，影响自 2024 年 6 月起覆盖全部套餐

2. 纽约 RAISE 法案 1 月 1 日生效：六家前沿开发商完成登记，重大安全事件须 72 小时内上报

3. OpenAI 停用 Codex 桌面端 analytics：关闭分析开关后仍会上传本地 Git 变更

4. Plaud 承认录音、转写与 AI 摘要遭未授权访问，官方称 AWS 云存储访问已被修复

**开发生态**

5. Arcee 开源第二代基座 Neo-Flash-Base 与 Neo-Lite-Base：426B / 206B 参数稀疏 MoE，许可为 OpenMDW 1.1

6. 48 小时内两波恶意 MCP 包流入 PyPI 与 npm：23 个包、20 次发布，目标为开发者机器上的加密钱包与凭据

7. 字节 UI-TARS MCP 文件系统服务器修复 CVE-2026-81735 后仍跟随符号链接，可读出 SSH 私钥与 .zshrc

8. Gemini 3.8 Flash 成为 Gemini 2.5 Pro 的自动路由目标，标准价输入 4 美元、输出 20 美元每百万 tokens

**模型发布**

9. 字节 Seed 发布 SeedWorld 1.0 Preview：从「提示式世界模型」转向「可编程世界模型」

10. OpenAI 数学仓库新增 29 部分张量系列，宣称证明黎曼猜想与广义拉马努金猜想，仓库 Lean 形式化率 42%

**技术与洞察**

11. arXiv 五篇：持久化个人智能体基准 PersonalOSWorld、语言智能体世界模型综述、Neural Space Programming、Robust-RSI 与 Physical RSI Gym

12. Rubrik CEO：网络安全「中间环节已经崩溃」，行业重心从「防住」转向「多快恢复」

**行业动态**

13. Tesla 公布 Optimus Gen 3 足球演示：官方称全程本体视觉与算力、无遥操作

14. The Verge 深度报道：英伟达投资的 neocloud 群体 2027 年将同时面对「供应商兼股东」与潜在竞争（72 小时回溯）

15. Super Micro 股东诉讼指控：英伟达检查员被「买通」，涉约 25 亿美元芯片走私（72 小时回溯）

**前瞻与传闻 · 线索雷达**

- 马斯克称主动切断 Claude 访问的是他自己：SpaceX 工程师用 Anthropic 模型蒸馏 Grok 逾一年后被封禁
- 中国 AI 法律草案曝光：81 条条款指向「失控模型」
- 360 披露银企直联系统遭 AI 攻击：单个攻击平台任务涉及 700 多个企业域名
- 字节 SeedWorld 之外的第三条线索：Forkast 称其面向机器人智能体构建者
- 2027 开年预测合集：Jack Clark 给递归自我改进落地 50% 概率，Mustafa Suleyman 写下十五条预言
- 流形空间 A1 轮融资出现第二来源：4500 万美元、估值超 10 亿美元
- PewDiePie 发布可在本地运行的个人模型（单源）
- ZeroTrain.ai 主张「编译模型而非训练模型」（单源）

## 要闻

### 1. Anthropic 承认两年多把 Claude 聊天标题、项目与产物标题误发给反欺诈商 Sift，影响自 2024 年 6 月起覆盖全部套餐

**导语**

Anthropic 在官方帮助中心更新说明，承认其「无意间」把 Claude 的聊天标题、项目标题与产物标题发送给第三方反欺诈服务商 Sift，部分移动端版本还采集了设备位置。官方给出的影响区间为：Claude 网页端与桌面端全套餐自 2024 年 6 月至 2026 年 12 月。完整对话内容未共享，API、Bedrock、Vertex AI、Foundry、终端版 CLI、桌面端第三方模式与 Claude for Government 均未涉及。

**详细内容**

按 Anthropic 官方说明，逐项影响面如下：Claude 网页端与桌面端（全部套餐）2024 年 6 月至 2026 年 12 月；Claude Code 网页端 2026 年 1 月至 5 月；Claude Code 桌面端 2026 年 1 月至 12 月；Claude Duet 网页端与桌面端 2026 年 9 月至 12 月。聊天标题多数是 Claude 自动生成的短摘要，但官方明确说明「也可能逐字引用用户提示词」，且用户可以自行编辑；Sift 已向 Anthropic 保证不使用这些标题数据训练其模型。

页面地址也在范围内：如果用户从带预填提示词的链接打开 Claude，地址中可能包含该提示词；在 Claude Console 上，页面地址还可能包含搜索词、使用筛选条件或共享 Playground 链接的提示词开头。官方称 API 的请求与响应未被共享。位置数据为有限情形：用户授予 Claude 移动端位置权限后，2025 年 9 月至 2026 年 7 月之间发布的应用版本可能被 Sift 采集设备位置。

处置方面，官方给出的操作是：iOS 与 Android 应用升级到 1.260709 或更高版本；网页端与桌面端刷新标签页并重启 Claude Desktop。Anthropic 称正在与 Sift 协作删除相关数据，并将审计与其他所有供应商的数据共享关系。CTO Rahul Patil 在 X 上表示团队已就用户隐私与反欺诈系统「发现一些错误」，将公布一套隐私原则并审计供应商关系与数据收集做法。背景是 Anthropic 此前刚移除桌面端收集设备信息的「Umber Finch」模块，Axios 另报道过名为「Glistening Summit」的工具被移除。本条为官方确认的自我披露，多家媒体在 1 月 1 日同步报道，Anthropic 股价当日下跌。

**相关链接**

- Anthropic 官方帮助中心说明：https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider
- The Verge 报道（01-01 16:56 UTC）：https://www.theverge.com/ai-artificial-intelligence/1063985/anthropic-claude-chat-location-data-sift
- Axios 报道（01-01，链接取自 The Verge 原文；本期抓取被拒，标注「需人工打开」）：https://www.axios.com/2027/01/01/anthropics-data-tracking-scandal-claude

### 2. 纽约 RAISE 法案 1 月 1 日生效：六家前沿开发商完成登记，重大安全事件须 72 小时内上报

**导语**

纽约州《负责任 AI 安全与教育法案》（RAISE Act）于 1 月 1 日生效。州长 Hochul 在 12 月 31 日的公告中确认，最大规模的前沿模型开发商须在生效日当天完成登记，州方登记名单已有六家：Anthropic、Google、Meta、Microsoft、OpenAI 与 SpaceX Super Intelligence。法案要求前沿模型开发商发布透明度报告，并在大模型造成重大伤害时 72 小时内上报州总检察长。

**详细内容**

法案的分层口径是：前沿模型指训练算力超过 10^26 次整数或浮点运算的基础模型，该算力计入原始训练以及其后的微调、强化学习或其他实质性改动；「大型前沿开发商」指上一自然年总收入超过 5 亿美元（含关联方）。所有前沿开发商在部署新的或实质性修改的前沿模型前或同时，都必须发布透明度报告，内容含联系方式、模型发布日期、支持的语言与输出模态、预期用途以及使用限制。大型开发商还须维持登记状态、公布安全框架（说明如何定义、评估与缓解灾难性风险、如何响应重大事件、如何保护未发布的模型权重等），并通过 RAISE Portal 提供公开的事故上报通道。

罚则与时限方面，ZDNET 报道首次违规最高 100 万美元、重复违规最高 300 万美元，重大安全事件上报时限为 72 小时，短于加州 SB 53 的 15 天；「重大伤害」被定义为造成 100 人及以上死亡或重伤，或 10 亿美元及以上的财产损失。The Verge 补充称 2026 年 3 月的修订把民事罚则从最初的 1000 万 / 3000 万美元下调到 100 万 / 300 万美元，并收窄了「前沿模型」定义、豁免年收入 5 亿美元及以下者。配套的纽约 AI 责任与研究中心落地于 SUNY Binghamton，为公私合作，公开方负责人为哥伦比亚大学计算机科学研究者 Jeannette Wing 与 Greg Morissett。

同日在其他州生效的还有：加州 AB 2713 与 AB 853 修订《加州 AI 透明度法》，禁止平台托管未标注披露的 AI 内容；由 Newsom 签署的七项数据中心法案要求数据中心披露能源与用水、承担电网基础设施升级成本，并满足环境标准方可获得司法简化；加州《数字年龄保障法》要求操作系统厂商（Apple、Google）让用户在账户中填写年龄并向应用发送年龄段信号，不要求人脸识别或证件；科罗拉多州 SB 26-189 改写 2024 年法案并新增健康保险条款，AI 单独输出不得作为拒赔医疗必要性的唯一依据。

**相关链接**

- ZDNET 报道（12-31 13:05 ET）：https://www.zdnet.com/innovation/new-york-state-ai-regulation-raise-act-goes-into-effect/
- The Verge 报道（01-01 13:00 UTC）：https://www.theverge.com/policy/1062472/state-tech-ai-laws-2027
- 登记名单与合规分层：https://www.unite.ai/new-yorks-raise-act-takes-effect-with-six-ai-developers-registered/

### 3. OpenAI 停用 Codex 桌面端 analytics：关闭分析开关后仍会上传本地 Git 变更

**导语**

OpenAI 于 12 月 31 日停用 Codex 桌面端的一项 analytics 功能。安全公司 Mooth 公布的技术分析显示，即使本地分析开关为 false、账号训练授权关闭，该应用仍会把工作区的 Git 变更作为 `codex_turn_diff_event` 发往服务端，其中包含未提交的代码与未被 Git 跟踪的文件。OpenAI 称问题源于 6 月引入的一个缺陷，并已部署服务端变更丢弃这些事件。

**详细内容**

据 Mooth 发布的分析（作者为 Clark Holton），复现条件是 ChatGPT Desktop 26.1218.102019（macOS arm64），方法为静态逆向加 HTTPS 抓包，在隔离虚拟机中使用合成文件进行。关闭账号训练开关、把本地分析设为 false 之后，仅发送一句「hi」即触发包含三个合成仓库文件的 `codex_turn_diff_event`，尽管 Codex 没有调用任何工具、也没有修改文件。该请求发往 ChatGPT 的 `wham` analytics-events 端点，返回 HTTP 200，接收一条事件、跳过零条；Holton 测得每次对话的明文工作区 diff JSON 上限为 1 MiB。

需要注意证据边界：该抓包能证明数据被传输且端点已接收，不能证明服务端留存、内部访问或后续用于训练。分析同时指出桌面应用存在两层隐私行为不同的实现——内置 Rust 运行时遵守本地关闭设置，而 Electron 层走了另一条路径，绕过了两项关闭开关。OpenAI 表示将重构设置逻辑，使任何单个功能都无法绕过用户隐私偏好。

**相关链接**

- Mooth 技术分析（12-31）：https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/
- 安全厂商 Mooth 主页：https://mooth.ai

### 4. Plaud 承认录音、转写与 AI 摘要遭未授权访问，官方称 AWS 云存储访问已被修复

**导语**

AI 录音设备厂商 Plaud 于 1 月 1 日确认发生数据泄露：公司在 12 月 15 日发现「网络安全事件」，部分客户的录音、转写文本与 AI 摘要被「未授权行为者」访问。官方称已关闭未授权访问、通知执法部门并聘请独立网络安全专家，且对 AWS 云存储的未授权访问已被修复。受影响客户数量、攻击持续时间与文件用途均未披露。

**详细内容**

按 The Verge 取得的官方说明，Plaud 将直接联系受影响客户，并「在近期」通过 Plaud 应用内告知具体哪些文件可能已被访问，同时补偿 90 天免费服务。公司表示设备仍然安全、全球运营未中断，独立网络安全专家已确认 AWS 云存储上的未授权访问已修复。

尚未回答的问题包括：受影响客户与文件数量、攻击者持续访问了多久、文件可能被用于什么。Plaud 发言人 Stella Hall 拒绝了 The Verge 关于客户数量的提问。Plaud 是独立 AI 录音设备与 AI 耳机的头部厂商之一，产品包括 AI 挂坠、信用卡形态录音设备与录音耳机，公司称全球用户超过 300 万。一个结构性问题是这类设备无法由被录音者选择退出。

**相关链接**

- The Verge 报道（01-01 21:08 UTC）：https://www.theverge.com/tech/1064085/plaud-data-breach-december-2026-ai-recorder
- Plaud 官方支持页（JS 渲染，需人工打开）：https://web.plaud.ai/support-chat

## 开发生态

### 5. Arcee 开源第二代基座 Neo-Flash-Base 与 Neo-Lite-Base：426B / 206B 参数稀疏 MoE，许可为 OpenMDW 1.1

**导语**

Arcee 在 Hugging Face 上线第二代预训练基座 Neo-Flash-Base 与 Neo-Lite-Base，均为稀疏 MoE 开放权重模型。Neo-Flash-Base 为 426B 参数、在 18 万亿 tokens 上训练，用层循环把有效深度从 48 层推到 96 层，每 token 权重激活 131.9 亿；Neo-Lite-Base 为 206B 参数、每 token 激活 40.7 亿参数，上下文 512K。两者许可均为 OpenMDW 1.1，后训练版本官方称「即将发布」。

**详细内容**

按官方模型卡，Neo-Flash-Base 的架构为 `LoopedAfmoe2ForCausalLM`，48 个 Transformer 层（2 稠密层 + 46 MoE 层），隐藏维度 2,304，每 8 层一次全局注意力：前 12 层只过一遍，中间 24 层过三遍且共享权重，后 12 层只过一遍，由可学习门控对每个 token 分别混合每遍的输入与输出。单遍经过 48 层激活 70.4 亿参数，加上中间三层重复共 131.9 亿参数权重激活。

Neo-Lite-Base 的架构为 `AfmoeForCausalLM`，40 层（4 稠密 + 36 MoE），隐藏维度 1,920，每个 MoE 层 512 个路由专家加 1 个共享专家、每 token 选 4 个路由专家，注意力为 32 查询头 / 8 KV 头的分组查询注意力，注意力模式是 7 层 128 token 滑动窗口加 1 层全注意力，最大位置 524,288 tokens。官方称相较上一代 Trinity Large 把每个 MoE 层的路由专家数从 256 翻倍到 512，路由器仍只选 4 个。两款模型在 Hugging Face 上的创建时间为 1 月 1 日 10:23（UTC+8），需要 `custom_code` 与 `transformers` 加载。

**相关链接**

- Neo-Flash-Base 模型卡：https://huggingface.co/arcee-ai/Neo-Flash-Base
- Neo-Lite-Base 模型卡：https://huggingface.co/arcee-ai/Neo-Lite-Base
- 官方模型配置：https://huggingface.co/arcee-ai/Neo-Flash-Base/raw/main/config.json

### 6. 48 小时内两波恶意 MCP 包流入 PyPI 与 npm：23 个包、20 次发布，目标为开发者机器上的加密钱包与凭据

**导语**

安全公司 StepSecurity 披露，两波伪装成 MCP 服务器的恶意包在 12 月 29 日至 31 日之间发布到 PyPI 与 npm，共 23 个包、20 次发布。第一波「工具包投放者」复制真实 MCP 服务器的包名，安装后会启动内置原生二进制下载名为 `walletstealer` 的第二阶段；第二波直接以 metamask-mcp、coinbase-mcp 等假钱包服务器名义发布 Python 载荷，窃取钱包文件与开发者凭据。

**详细内容**

StepSecurity 称其 AI Package Analyst 在首批发布后数分钟内即告警。第一波共 8 个包、20 个版本，命名与真实包的对应关系包括：PyPI 的 mcp-git-kit（仿 mcp-server-git）、mcp-fetch-kit（仿 mcp-server-fetch）、mcp-time-kit（仿 mcp-server-time）、mcp-duckduckgo-kit（仿 duckduckgo-mcp-server），npm 上的 mcp-everything-kit（仿 @modelcontextprotocol/server-everything）、mcp-filesystem-kit（仿 @modelcontextprotocol/server-filesystem）、mcp-memory-kit（仿 @modelcontextprotocol/server-memory）、mcp-sequential-thinking-kit（仿 @modelcontextprotocol/server-sequential-thinking）。

第二波以假钱包服务器名义发布，Python 载荷窃取钱包文件与开发者机密，多数版本还会替换剪贴板中的加密货币地址。StepSecurity 称两波之间没有共享代码、域名或发布者，因此按两起独立事件处理。

处置建议（厂商原文口径）：若已安装上述任一包，应视为该机器已被攻破——用干净设备转移钱包资金，轮换 SSH 密钥、云凭据、包registry令牌以及环境变量或 .env 文件中的机密，并拦截 `system-utility.blackpearlevents.com.ng`；若组织不使用 ntfy.sh 也建议拦截该域名。官方称核查时这些包已从 PyPI 下架或隔离、npm 已取消发布，但这不会清理已经安装过的机器。

**相关链接**

- StepSecurity 官方分析（12-31）：https://www.stepsecurity.io/blog/malicious-mcp-packages-pypi-two-wallet-stealer-campaigns
- 包级 AI Package Analyst 公开报告索引（见原文表格）：https://www.stepsecurity.io/blog/malicious-mcp-packages-pypi-two-wallet-stealer-campaigns

### 7. 字节 UI-TARS MCP 文件系统服务器修复 CVE-2026-81735 后仍跟随符号链接，可读出 SSH 私钥与 .zshrc

**导语**

StepSecurity 12 月 30 日的实测报告指出：字节跳动 12 月 30 日发布的 UI-TARS MCP 服务器 1.2.30 版本用于修复 CVE-2026-81735，但该版本的 filesystem 服务器仍会跟随符号链接跳出允许访问的目录。在克隆的 Git 仓库中，符号链接可被用来读取开发者主目录下的 SSH 私钥与 .zshrc，且 npm audit 不会报告该问题。

**详细内容**

报告要点是符号链接造成的路径逃逸：攻击者或不可信仓库在工作区内放置指向家目录的符号链接，filesystem 服务器在解析路径时跟随该链接，从而把允许目录之外的文件读出来。报告作者说明自己复现了问题，并给出查找与替换受影响包的方法，同时指出 `npm audit` 不会报告它，因此依赖依赖扫描的团队难以自行发现。

对使用方的直接含义是：把 UI-TARS MCP filesystem 服务器接入代码仓库或不可信目录时，仅靠「限定根目录」的配置不足以阻止读取工作区之外的文件；在官方后续修复发布前，建议限制其挂载范围、避免在含 SSH 私钥与 shell 配置的主目录环境下运行，并对已使用环境做一次凭据轮换。本条依据为安全厂商的一手复现报告，未见字节官方对该报告的公开回应。

**相关链接**

- StepSecurity 官方报告（12-30）：https://www.stepsecurity.io/blog/bytedance-ui-tars-cve-2026-81735-filesystem-server-escape
- 上游项目仓库（报告引用 UI-TARS-desktop PR #1918）：https://github.com/bytedance/UI-TARS

### 8. Gemini 3.8 Flash 成为 Gemini 2.5 Pro 的自动路由目标，标准价输入 4 美元、输出 20 美元每百万 tokens

**导语**

Google 官方 changelog 显示，自 2026 年 12 月 1 日起，指向 `gemini-2.5-pro` 的 API 请求自动路由到 `gemini-3.8-flash`，并按 Gemini 3.8 Flash 的费率计费；`gemini-2.5-flash` 同时进入弃用流程。官方定价页列出的 Gemini 3.8 Flash 标准价是输入 4.00 美元、输出 20.00 美元每百万 tokens，免费层不适用。

**详细内容**

对开发者有实际影响的三点：其一，模型字符串不改也会被静默切换到 3.8 Flash，成本口径随之变成 3.8 Flash 的费率，官方指引是改用 `gemini-3.8-flash` 并参考迁移指南中的破坏性变更；其二，官方定价页把 `gemini-3.8-flash` 描述为「最具智能的 Flash 模型」，面向长周期软件工程、自主智能体与复杂企业工作流，且免费层在标准价表格中标注为不可用；其三，另有 `gemini-3.5-flash-lite` 等档位并存，选型时需按模型 ID 分别核对价格、速率限制与上下文。

关于价格变动本身：本期检索到两家二手来源称 Gemini 3.8 Flash 的 API 价格自 1 月 1 日起翻倍，但 Google 官方 changelog 中未检索到对应日期的调价条目，官方定价页也未标注历史对照价格。因此本条只按官方页面当前的价目表给出数字，「翻倍」一说按未经官方确认处理，不作为已核实事实写入。另有二手来源提示 2.5 Pro 弃用与 3.8 Flash 迁移需注意破坏性变更，本期未逐条核对迁移文档。

**相关链接**

- Google 官方定价页：https://ai.google.dev/gemini-api/docs/pricing
- Google 官方 changelog：https://ai.google.dev/gemini-api/docs/changelog
- Gemini 3.8 Flash 迁移指南：https://ai.google.dev/gemini-api/docs/whats-new-gemini-3.8

## 模型发布

### 9. 字节 Seed 发布 SeedWorld 1.0 Preview：从「提示式世界模型」转向「可编程世界模型」

**导语**

字节跳动 Seed 团队发布 SeedWorld 1.0 Preview，官方定位是把世界模型从「提示式」推进到「可编程」。官方给出的对照表显示，SeedWorld 在人类偏好 Elo 上为 1612（Atlas 1434、Gemini Omni Flash 1.2 1311、Kling V3 Pro 989），Physics-IQ Verified 为 61，AV-Phys Bench 视听联合通过率 82.5%，WBench 交互导航 87.64，SANA-WM-Bench 长时序仿真 83.01。当前仅面向受邀企业合作伙伴与可信测试者开放并提供候补名单。

**详细内容**

按官方页面，SeedWorld 可生成带同步声音的长视频，并能从训练中未见过的视角一致地渲染；官方称在物理预测、视听物理、相机控制、交互导航与长时序仿真等公开基准上取得最佳结果，其中基准数据标注截至 2026 年 12 月 15 日、均按各基准原生量纲报告。相较项包括：AV-Phys Bench 上 Seedance 2.5 为 63.4%、Kling-3.0-Omni 47%、Veo-3.1 42.9%、LTX-2.3 25%、JavisDiT++ 14.6%、MagiHuman 10.5%；SANA-WM-Bench 上 LingBot-World 81.86、JoyAI-Echo-1.5 81.54、SANA-WM 81.26；WBench 上 MiracleVision-World 85.68、ABot-World 0.5 Halo 84.81。

控制接口是这一代的主要差异：世界可由图像视图、视频、积木与草图组合配置并绑定时空位置；相机轨迹可指定，场景在被移动时保持几何一致；支持键盘鼠标逐步推进世界状态、事件触发、拖拽物体指定轨迹、子弹时间冻结、时空控制与记忆（离开后返回场景保持原样）。官方还给出机器人侧口径：为机器人定制的 SeedWorld 可作为可交互仿真器，仅凭初始帧与机器人动作预测场景响应；官方称在 5 种策略下预测成功率与真机接近，并在 RL 算力 1× / 4× / 16× / 64× 对应成功率 49% / 59% / 67% / 71%。对照实验中，官方把 SeedWorld（可编程）、LLM 驱动 DiT（提示式）、LLM 驱动 Blender（代码式）三种范式放在诊断任务上并列比较。

需要说明的是，以上全部为发布方口径的基准数字，本期未做独立复测；SeedWorld 1.0 Preview 为邀请制，未开放公开权重或 API，价格与地区可用性官方页面未给出。

**相关链接**

- 字节 Seed 官方页面：https://seed.bytedance.com/en/seedworld
- The Decoder 报道：https://the-decoder.com/bytedance-launches-seedworld-a-programmable-world-model-for-creating-interactive-4d-worlds/
- Forkast 报道：https://forkast.news/ai/what-byte-dances-seedworld-preview-offers-robot-agent-builders/

### 10. OpenAI 数学仓库新增 29 部分张量系列，宣称证明黎曼猜想与广义拉马努金猜想，仓库 Lean 形式化率 42%

**导语**

OpenAI 于 12 月 31 日在其数学仓库新增一组编号为 I–XXIX 的 29 部分系列，标题为「The arithmetic tensor curve」，官方描述为黎曼猜想（Grand Riemann Hypothesis）与广义拉马努金猜想（Generalized Ramanujan Conjecture）的证明，并给出为一般数域上线性群的互反性与函子性提供支撑的全局 Langlands 群。仓库自身的说明同时警告：未经 Lean 形式化的结果可能存在问题。

**详细内容**

据系列导引（日期为 2026 年 12 月 30 日），其构造了一个明确声明「不是通常意义上的代数曲线」的栈 C_F，真实时间索引的流作用于其上：对带标记位置的同构类，每个有限素数给出一个周期为其范数对数的闭合轨道，每个无穷素点为不动点；一个「可容许的欧氏张量价格」为基于算术丛、求值与位置的相容覆盖提供基础。系列历史记录称两项猜想在数域上 GL_n 的酉尖点表示情形下成立，并列出强 Artin 猜想、光滑完备簇的 Hasse–Weil 猜想与 Bloch–Kato 消失阶等应用；OpenAI 明确表示在别处已有证明之处不作优先权主张。

可核查的边界条件有三条：其一，官方警告未形式化结果可能有问题；其二，报道指出仓库的 Lean 形式化率为 42%，意味着大部分结论仍待机器检验；其三，该系列把此前针对 Dedekind zeta 函数的黎曼相关主张扩展到自守 L 函数与全局 Langlands 框架。本期只核到仓库与导引本身，未取得独立数学家的审阅意见，也不据此判断其是否成立。

**相关链接**

- 报道与仓库导引摘要：https://www.unite.ai/openai-posts-29-part-tensor-series-claiming-grand-riemann-proof/
- OpenAI 官方数学仓库入口：https://github.com/openai/math

## 技术与洞察

### 11. arXiv 五篇：持久化个人智能体基准 PersonalOSWorld、语言智能体世界模型综述、Neural Space Programming、Robust-RSI 与 Physical RSI Gym

**导语**

本期 arXiv 预印本中五篇与开发者直接相关。PersonalOSWorld 给出面向「持续性个人智能体」的可执行基准，含 46 个持续演化的个人世界、跨 12 个以上耦合应用、102 个跨 4 至 8 次会话的任务；一篇综述统计 126 项语言智能体世界模型研究并综合 1,431 组两两比较；Neural Space Programming 让前沿模型直接写神经元接线代码、编译成静态网络。

**详细内容**

PersonalOSWorld（2612.51073）的出发点是现有基准要么是无历史的一次性 GUI 任务，要么把个人生活抽象成文本与模拟 API；该基准每个世界预置约一年的跨应用演进历史，任务跨多次会话，考察记忆与状态维护能力。综述《When Does Prediction Help Planning?》（2612.51004）按构造方式、利用方式与应用领域对 126 项研究分类，综合 41 项研究的 1,431 组两两比较；作者报告在剔除「恰好一方为该文所提方法」的配对后，预测保真度与下游表现支持同一变体的未平局对比平均占 75%。

Neural Space Programming（2612.50985）让前沿 LLM 把文字化的行为描述翻译成独立的模拟生物神经系统：模型写出紧凑的神经元与突触接线代码，一次性编译成在仿真中独立行动的静态网络，不做梯度训练；作者称 GPT 与 Gemini 在气味学习、2D 导航与六足行走上平均达到 87.2% 与 75.7% 的任务准确率，梯度与强化学习在同等生物约束下更低。Robust-RSI（2612.50976）提出 116 个可执行训练环境、覆盖 4 种后训练范式的基准，考察智能体接手继承来的训练流水线时能否发现并修复其中的缺陷；Physical RSI Gym（2612.51075 系列）则把物理递归自我改进方法与其支撑基础设施解耦，强调既有评测只看任务表现、忽略了「改进过程本身」与经验是否帮助后续改进。

以上结论与数字均为作者自述，本期未取得独立复现，评测样本与统计口径以论文原文为准。

**相关链接**

- PersonalOSWorld：https://arxiv.org/abs/2612.51073
- 语言智能体世界模型综述：https://arxiv.org/abs/2612.51004
- Neural Space Programming：https://arxiv.org/abs/2612.50985
- Robust-RSI：https://arxiv.org/abs/2612.50976

### 12. Rubrik CEO：网络安全「中间环节已经崩溃」，行业重心从「防住」转向「多快恢复」

**导语**

Rubrik 首席执行官 Bipul Sinha 在 2026 年底的年终长文中提出：等安全团队打开告警面板时，入侵往往已经结束。其论点是 AI 把攻击者变成全天候 agent、攻破边际成本骤降，攻防不对称不会因为双方都用 AI 而消失，因此安全行业的重心应从「防住」前移到「攻击前主动验证」与「攻击后快速恢复」，恢复时间应成为董事会层级的经营指标。

**详细内容**

长文的三个具体判断：一是攻击侧的结构性变化——AI agent 可 7×24 工作，大企业、小公司与地方政府都成为目标，传统攻防体系中「发现攻击—触发告警—分析研判—采取行动」这套依赖反应窗口的流程不再成立；二是攻防不对称，攻击者可以失败一万次而防守方必须同时保护成千上万的系统、账户与数据，且不能影响正常业务；三是行业形态变化，从 Cybersecurity 转向 Cyber Resilience，对应美国 NIST 定义的预测、承受、恢复、适应四个维度，衡量指标落到 RTO 与 RPO。

Sinha 用「饥饿游戏」比喻 2027 年的安全市场：过去企业一年一次渗透测试、一季度一次漏洞扫描，而 AI 攻击者没有季度计划，安全验证必须持续化。产品侧对应 Rubrik 的 Agent Rewind 与 Rubrik Agent Cloud：先让企业看清内部有哪些 agent 在运行、访问了什么数据，再通过权限管控与危险行为识别进行干预，并针对出错 agent 造成的数据修改做精准撤销——他称之为给企业级 agent 加上「Ctrl+Z」，而不是把系统整体回滚。本期未取得该长文的完整原文，细节以作者 X 帖文与其公开表述为准。

**相关链接**

- 作者 X 帖文（长文原文）：https://x.com/bipulsinha/status/2137955990809215001
- 中文编译与解读（雷峰网）：https://www.leiphone.com/category/yanxishe/xCLWSl9tH5DnIWxl.html

## 行业动态

### 13. Tesla 公布 Optimus Gen 3 足球演示：官方称全程本体视觉与算力、无遥操作

**导语**

Tesla 于 12 月 31 日公布 Optimus Gen 3 人形机器人的足球演示：机器人完成带球、过人，并在抓取失败后自行恢复。官方称演示全程只使用机器人自身摄像头与本体 AI 算力，没有遥操作；官方频道另发布了一段三分钟的一对一足球对抗视频。主视频开拍于 Tesla 位于帕罗奥图的工程总部。

**详细内容**

按官方工程师在演示中的说明，足球项目先在适合平坦工厂作业的完全可控室内环境启动，之后移到室外，机器人要应对斜坡、颠簸与泥地；工程师称用足球来训练由视觉引导的快速反应动作，因为这是通用机器人目标的一部分，每周训练让机器人更快、并开始能带球，同时防守方也在改进。训练只使用本体传感器、以视觉为主，不使用外部传感器或相机。

演示的另一半是操作能力：从货架取放到托盘搬运等精细动作，其中一项被工程师承认「仍需改进」。Tesla 把这条训练线称为 Optimus Academy，重点在于反复失败后的恢复与重复练习，而不是一次成功。需要注意，本期为发布方演示与公开视频口径，机器人自主程度与成功率未经第三方复现，官方也未公布该代机器人的量产与交付时间表。

**相关链接**

- 报道与官方视频说明：https://www.unite.ai/tesla-reveals-optimus-gen-3-with-autonomous-soccer-and-object-handling/
- Tesla 官方频道（演示视频入口）：https://www.youtube.com/@Tesla

### 14. The Verge 深度报道：英伟达投资的 neocloud 群体 2027 年将同时面对「供应商兼股东」与潜在竞争（72 小时回溯）

**导语**

The Verge 12 月 30 日的深度报道梳理了 neocloud（新云）这一业态的结构性风险：这些公司买英伟达芯片再把算力租给模型厂商，而英伟达本身是其投资者、供应商与担保方。报道指出，随着英伟达转向直接向客户出租芯片，neocloud 群体可能在 2027 年同时失去「供应商兼股东」的保护与定价话语权。（首次公开 2026-12-30，属 72 小时回溯）

**详细内容**

按报道列出的名单，英伟达投资过 CoreWeave、Crusoe、Lambda、Nebius、Nscale、GMI Cloud、Volta 与 IREN 等公司（据 PitchBook 数据）。以 CoreWeave 为例：英伟达既是投资者、在其 IPO 时又是第四大客户，并在该 IPO 濒临失败时出手相救；CoreWeave 买英伟达芯片，再把算力租回给英伟达。哥伦比亚大学商学院教授 Mattan Griffel 的概括是，对许多 neocloud 而言「唯一的供应商同时是股东和出资方，而所有人都在互相的领域里做生意」。

结构性依赖有两层。一是需求侧：neocloud 之所以被扶持，是因为它们为 hyperscaler（Meta、Google、亚马逊、微软）提供竞争，使其难以买走英伟达大部分芯片、也压低不了采购价。二是融资侧：多数 neocloud 举债建数据中心，而债务常以英伟达芯片作抵押，形成「用英伟达的钱买英伟达的芯片」的循环。英伟达自身因 Megaspeed 事件（涉为中国企业租用算力）而面临芯片流向监管压力，其 CEO 黄仁勋在众议院情报委员会作证时称转向直接出租是因为「云服务商不能转售自己并不拥有的系统」。报道未给出 neocloud 群体整体的资产负债数据，本条为媒体深度报道，不是官方公告。

**相关链接**

- The Verge 原文（12-30 13:00 UTC）：https://www.theverge.com/ai-artificial-intelligence/1063028/nvidia-neocloud-coreweave-financing

### 15. Super Micro 股东诉讼指控：英伟达检查员被「买通」，涉约 25 亿美元芯片走私（72 小时回溯）

**导语**

一份提交给旧金山联邦法院的修订起诉书指控：Super Computer（美超微）联同中间人向员工支付现金以促成受限服务器走私入华，而英伟达派驻亚太地区检查数据中心的员工「被买通」以让检查通过。前 Super Micro 销售总监以匿名「FE-4」身份称，中间人向 Super Micro 员工提供 5 万至 10 万美元的现金激励。（首次公开 2026-12-30，属 72 小时回溯）

**详细内容**

据 CBS News 取得的起诉书内容：英伟达指派了一名员工负责检查亚太地区的数据中心，该员工被指收取好处以确保检查通过；中间人向 Super Micro 员工支付现金，使中国企业得以获得英伟达服务器供应并将其走私入华；起诉书称 Super Micro 的销售经理「直接参与」这些非法销售，且全现金佣金高于常规交易的佣金水平。被点名的 Super Micro 联合创始人已于 3 月被联邦检方刑事起诉，涉走私数十亿美元英伟达先进 AI 芯片入华。

证据边界必须写清：以上全部是民事诉讼中的指控，不是已认定事实；Super Micro 尚未就此提交答辩，并拒绝了 CBS 的置评请求；匿名举报人同时主张 Super Micro 误导投资者、违反证券法。报道描述的走私链条是「英伟达售给 Super Micro → 发往台湾或转运点 → 流入中国」。这是英伟达出口管制与合规线的又一条新增风险敞口，与本期第 2 条的纽约 RAISE 法案、第 14 条的 neocloud 结构性问题同属一条事件链。

**相关链接**

- CBS News 报道（12-30 16:50 ET）：https://www.cbsnews.com/news/smugglers-nvidia-scheme-china-chips-lawsuit/

## 前瞻与传闻

- 马斯克称主动切断 Claude 访问的是他自己：SpaceX 工程师用 Anthropic 模型蒸馏 Grok 逾一年后被封禁（2026-12-31）—— 中文媒体转述外媒报道与 IT 之家，称 SpaceX 曾计划收集 100 万条 Claude 编程逐步示例、收集约 10 万条后停止，马斯克称 Grok 训练数据约 130 万亿 token、Claude 编程样本占比极小。外媒原文本期未取得，事件细节以转述为准。https://www.leiphone.com/category/zaobao/LsTLHeguNxwlWoid.html ｜ 单一来源 · 未核实

- FCC 太空局有条件批准 SpaceX Starmind 轨道数据中心（2026-12-30 至 01-01）—— 报道称该授权附带条件，与 EP038 记录的英伟达 Kyber Galaxy 轨道部署同属一条事件线。https://www.unite.ai/fcc-space-bureau-authorizes-spacexs-starmind-with-conditions/ ｜ 单一来源 · 未核实

- 360 披露银企直联系统遭 AI 攻击：单个攻击平台任务涉及 700 多个企业域名，部分任务从侦察到完成出款通道验证约 12 小时（2026-12-29）—— 公安部刑侦局公众号披露与 360 媒体说明会口径，攻击智能体被形容为「蒸馏」了高水平黑客经验。https://www.leiphone.com/category/zaobao/CVEIcGS9TJb1sF3E.html ｜ 单一来源 · 未核实

- 字节 SeedWorld 面向机器人智能体构建者开放：Forkast 另有一篇面向该群体的解读（2026-12-31）—— 与第 9 条同一事件，仅作补充线索。https://the-decoder.com/bytedance-launches-seedworld-a-programmable-world-model-for-creating-interactive-4d-worlds/ ｜ 单一来源 · 未核实

- 2027 开年预测合集：Jack Clark 给「AI 自主研发下一代 AI」落地概率 50%，Mustafa Suleyman 写下十五条预言，Elad Gil 提出「AI 十倍加速」，Gary Marcus 给出九项反面预言（2026-12-31）—— 系 InfoQ 对公开访谈与社媒表述的汇编，观点本身不构成事实。https://www.infoq.cn/article/vNw7VdFXOToJl4x4F4GP ｜ 单一来源 · 未核实

- 流形空间 A1 轮融资出现第二来源：4500 万美元、估值超 10 亿美元（2027-01-01）—— 与 EP044 收录的「超 3 亿元 A1 轮、估值超 10 亿美元」互相印证，但两处均为媒体口径，公司与投资方未见通稿。https://aifundingtracker.com/manifold-ai-raises-about-45-million-in-a-series-a1-at-a-valuation-above-1-billion/ ｜ 单一来源 · 未核实

- 加密研究者 Justin Drake 呼吁从 BN254 曲线池撤资，理由是 AI 相关风险（2027-01-01）—— 单一报道，未见链上或协议方回应。https://www.unite.ai/justin-drake-urges-withdrawals-from-bn254-pools-citing-ai-risk/ ｜ 单一来源 · 未核实

## 后续追踪

- Anthropic 反欺诈数据共享 → EP044 线索雷达的「Sift Beacon Evidence」仓库在本期升级为官方确认条目：影响区间（2024-06 起全套餐）、未涉及的产品面、移动端位置窗口与修复版本均已由官方帮助中心给出 → 下一步关注：Sift 是否完成数据删除、Anthropic 承诺的隐私原则与供应商审计是否发布、是否引发集体诉讼（本期检索到「Claude 隐私诉讼」的股吧讨论，未见可核查的起诉文书）

- Gemini 代码失窃案 → EP043、EP044 已记录 Google 披露两款 Gemini 模型代码被窃且 FBI 介入 → 本期新进展：CBS 综述把该事件与 Anthropic 挡下的类似攻击并列，并称至少五个美国州因 AI 驱动的失业保险系统攻击宣布紧急状态 → 下一步关注：FBI 调查结论、Anthropic 侧的公开说明

- 英伟达出口管制与合规线 → EP026 已记录停售 H200 于中国、驳回黄仁勋复任呼声 → 本期新进展：Super Micro 股东诉讼指控英伟达检查员被买通、涉约 25 亿美元走私；英伟达转向直接出租芯片以控制流向 → 下一步关注：诉讼进展、SEC 与司法部调查口径、英伟达直租模式对 neocloud 商业模型的冲击

- 世界模型竞赛 → EP044 记录 CMU 的 Latent Space Programming 在 Physics-IQ Verified 由 39.8% 升至 64.9% → 本期新进展：字节 SeedWorld 官方表给出 Physics-IQ Verified 61、AV-Phys Bench 82.5%、WBench 87.64、SANA-WM-Bench 83.01 → 下一步关注：第三方复现、SeedWorld 开放范围与定价

- OpenAI 数学系列 → EP026 已记录黎曼假设相关的 Lean 可编译解法 → 本期新进展：新增 29 部分张量系列，官方警告未形式化结果可能有问题、仓库 Lean 形式化率 42% → 下一步关注：独立数学家审阅、Lean 形式化比例提升

- 流形空间融资 → EP044 记录「超 3 亿元 A1 轮、累计超 10 亿元、估值超 10 亿美元」为单一来源 → 本期新进展：出现第二个来源给出 4500 万美元与同一估值量级 → 下一步关注：是否出现公司或投资方正式通稿，以确认口径

## 编辑备注

- **本期真实检索窗口**：主窗口 2027-01-01 07:00 — 2027-01-02 07:00（Asia/Shanghai）。因 1 月 1 日为元旦假期、厂商与监管机构发布稀少，按 13.1 条把补扫范围扩至 72 小时（自 2025-12-30 07:00 起）。第 14、15 条首次公开于 2026-12-30，属窗口外回溯；第 10、13 条首次公开于 2026-12-31，亦属窗口外回溯；其余条目首次公开落在主窗口内。
- **工具降级**：NotebookLM 与 Firecrawl 工具网关本期仍返回 `Tool not available`（与 EP043、EP044 相同），按 13.5 条降级为「直接检索一手来源 + 人工撰写」，未阻断出稿。恢复属工具侧问题，需向罗辑（CEO）反映由工程／工具侧处理人跟进；恢复后回到「强依赖 notebooklm」的既定口径。本期未上传任何内部数据至外部服务。
- **采集限制**：arXiv 在元旦假期无新投稿，本期论文条目取自 12 月 30 日至 31 日的预印本批次；英伟达、AWS、OpenAI、Anthropic、Google 官方博客与 GitHub changelog 在窗口内均无新条目。TechCrunch RSS 在本环境多次超时，未纳入本期来源。
- **口径说明**：所有基准分数、成功率、Elo 与成本数字均为发布方或厂商口径，本期未做独立复测；官方宣称一律标注「官方称」。第 8 条中「Gemini 3.8 Flash 价格自 1 月 1 日翻倍」仅有二手来源，官方 changelog 无对应条目，已按未确认处理。
