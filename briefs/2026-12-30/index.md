# AI 早报 2026-12-30（EP042）

## 今日概览

本期为常规 24 小时窗口，无补跑。检索窗口：**2026-12-29 07:00 — 2026-12-30 07:00（Asia/Shanghai）**。

**要闻**

1. Google 披露 Gemini 模型代码被盗：攻击者利用员工凭据相关漏洞取走 Gemini 4 Hydrogen 与 Carbon 的代码副本

**开发生态**

2. OpenAI Codex Cloud 支持在浏览器预览 iPhone／iPad 应用，无需先配 Xcode
3. Marlin 开源：参数无关的循环 KV 记忆模型族，Apache-2.0 协议
4. Amazon Bedrock AgentCore 推出 gateway inference targets，用 OAuth 2.0 客户端凭据为无人值守 Agent 发放机器身份

**模型发布**

5. Sand.ai 开源 MAGI-2 视频生成模型：4820 亿参数、MoE 激活约 270 亿，预训练数据 4 万亿 Token

**产品应用**

6. Google 发布 12 月 AI 更新汇总：Gemini Helium、Gemini Titanium、Nano Banana 3 等

**技术与洞察**

7. GitHub 专访 bcrypt 共同作者 Niels Provos：潜伏 27 年的老代码与 AI 找漏洞

**行业动态**

8. 美国国会科技政策进入立法窗口：民主党取得两院多数后，AI 与数据中心议题排上议程

**前瞻与传闻 · 线索雷达**

- Anthropic 新数据政策（Opus 模型）引发反弹
- Anthropic、OpenAI 等 AI 公司 CEO 将出席 2 月听证会
- 蚂蚁集团机器人业务融资 8.4 亿美元
- 360 发布 AI 全自动防御体系（厂商供稿）
- AlphaFold2 作者质疑 Claude 会泄密，并指 Anthropic 开源工具作者被封号
- OpenAI 初代机器人负责人转向：端到端学习十年不如让大模型替人写代码
- RoboScience 发布 Dodopod 咚咚包
- DeepSeek 作者谈「今年华为卡很多」
- Show HN：Trapman，面向 AI 攻击代理的蜜罐迷宫
- AWS《Reuse Layer：当 AI 工程师离开房间后，什么在复利》

## 要闻

### 1. Google 披露 Gemini 模型代码被盗：攻击者利用员工凭据相关漏洞取走 Gemini 4 Hydrogen 与 Carbon 的代码副本

**导语**

Google 于 2026-12-29 在官方博客披露：2026 年 12 月 24 日与 25 日，其托管 Gemini 模型的独立云测试环境遭到网络入侵。攻击者利用一个涉及员工凭据的漏洞，获取了两个已广泛发布的 AI 模型版本的代码副本——Gemini 4 Hydrogen 与 Gemini 4 Carbon。Google 称已阻断访问，未发现模型被篡改、内部人员参与或客户／用户／训练数据被未授权访问的迹象。

**详细内容**

这篇公告由 Google 安全工程副总裁 Heather Adkins 与 Google Cloud CISO Chris Betz 署名发布。官方披露的要点包括：攻击目标是「独立的云测试环境」，而不是生产环境；官方称未发现攻击者访问其他模型的迹象，包括未发布的下一代产品；「我们的产品与运营继续正常运转」；Google 正与执法机构合作调查并识别攻击者。

值得注意的是，公告的落点不只是一次事件披露。官方写明，更广泛地看，他们观察到「多起试图访问、蒸馏或外泄 Google 及其他 AI 公司模型代码的尝试」，为此组合使用自动化检测、反蒸馏采样（anti-distillation sampling）、快速账号处置，以及 Google Secure AI Framework（SAIF）的分层控制；并以「集体防御」为由表示会共享威胁情报、与伙伴协调、加强防护。官方同时呼吁行业整体提高门槛。

这条公告与本期另一条线索指向同一事件：The Information 在 2026-12-29 23:39 发布的《Hackers Steal Code from Google's Gemini Models》简报，与 Google 官方公告在时间线上吻合。该链接本次访问返回 403（付费墙），需人工打开核对细节。

对开发者的实际含义是：如果你的工作流里包含对闭源模型 API 的调用或对模型权重／代码的蒸馏尝试，这类行为正在成为被主动检测和处置的对象；把蒸馏与反蒸馏采样当作合规问题对待，比当作技术问题更实际。以上为编辑观察，不是官方结论。

**相关链接**

- Google 官方博客（2026-12-29）：https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
- The Information（2026-12-29，403 需人工打开）：https://www.theinformation.com/briefings/hackers-steal-code-googles-gemini-models

## 开发生态

### 2. OpenAI Codex Cloud 支持在浏览器预览 iPhone／iPad 应用，无需先配 Xcode

**导语**

OpenAI 已为 Codex Cloud 增加 iPhone 与 iPad 应用预览能力。官方帮助文档写明：拥有 Codex Cloud 访问权限的 ChatGPT Plus、Pro 与 Business 用户，可以在浏览器里直接试用 iPhone 或 iPad 应用，无需先配置 Xcode。Android 与 Apple Watch 预览暂不支持。

**详细内容**

官方文档给出的流程是：在云端任务里描述想要的应用，让 Codex 展示预览；在预览里操作控件，再告诉 Codex 需要改什么；要放到自己手机上时，用拥有该云环境的账号登录并打开聊天里的私有链接。文档同时写明两条限制：打开链接并不会安装应用；真正构建、签名并安装原生应用仍然需要一台装有 Xcode 的 Mac。

其余约束也写在官方文档里：环境（environment）需要在桌面端或网页端创建并发布，之后才能在移动端任务中选用；每个任务在独立隔离的工作区里运行，工作文件与改动彼此分开；默认情况下，保存的虚拟机（VM）状态在最后一次启动或恢复任务之后最多可恢复 7 天。量子位援引官方文档与开发者公告补充称，若账号已有默认云环境，连代码仓库都无需选择。

这条变化对独立开发者和小团队的实际意义是：验证「这个 App 想法值不值得做」这一步的设备门槛从一台 Mac 降到了任何一台带浏览器的机器；把想法变成可安装包的那一步没有变。以下为编辑观察。

**相关链接**

- OpenAI 帮助文档《Using Codex Cloud》（页面标注「Updated: yesterday」）：https://help.openai.com/en/articles/20001545-using-codex-cloud
- OpenAI 开发者文档（403 需人工打开）：https://developers.openai.com/codex/environments/cloud-environments

### 3. Marlin 开源：参数无关的循环 KV 记忆模型族，Apache-2.0 协议

**导语**

Simeron Technologies 在 GitHub 开源 Marin——一套面向「循环语言模型」的参数无关循环 KV 记忆方案，含官方 PyTorch 库、评测套件与开放权重模型族，采用 Apache-2.0 协议。项目方称 Marlin-4B 体积 2.6GB，在 Apple M4 Max 上达到 114.9 tok/s，六科平均 66.0%。

**详细内容**

按项目 README 的自述数据：Marlin-4B 基于 Qwen3.5-4B 训练，支持 256K 上下文，权重 2.6GB，六科平均 66.0%、114.9 tok/s；项目方称其在 ≤4GB 模型中领先，并超过 Devstral Small 2 24B、Ministral 3（3B／8B／14B）、Gemma 4 E2B（5B 总参数）、Phi-4 14B、Qwen3-8B 与基础 Qwen3.5-4B。

另外两组数字：Marlin-4B-Dory 基于 NVIDIA Dory 2.0-4B 训练、不使用外部教师模型，通过纯自蒸馏把快速 K=2 设置下的 MATH-500 从 21.4% 提升到 70.0%（+48.6 个百分点），六科平均从 51.8% 提升到 61.1%；Marlin-9B（5.3GB，基于 Qwen3.5-9B）以 k=1 权重达到 62.1% GPQA Diamond（较基础 9B +12.6 个百分点）、90.8% HumanEval 与 93.2% GSM8K，解码速度为基线的 2.6 倍。

论文为 arXiv:2612.39723，作者为 Konstantinos Sarantinos 与 Gregory Sarantinos。仓库同时提供 eval_results/ 下的原始 JSON 作为每张表与图的溯源依据，Apache-2.0 协议。以上性能与对比均为项目方自述数据，官方称，本期未做独立复现；仓库当前为 190 star、4 fork、3 次提交，属于早期项目。

**相关链接**

- GitHub 仓库（Apache-2.0）：https://github.com/simeronAI/marlin
- arXiv:2612.39723：https://arxiv.org/abs/2612.39723

### 4. Amazon Bedrock AgentCore 推出 gateway inference targets，用 OAuth 2.0 客户端凭据为无人值守 Agent 发放机器身份

**导语**

Amazon Web Services 在机器学习博客介绍如何在 Bedrock AgentCore 上通过 gateway inference targets 让编码 Agent 获得受管控的模型访问权：核心做法是用 OAuth 2.0 客户端凭据模式（client credentials grant，M2M）给每个 Agent 或 Agent 类别发放独立机器身份，取代交互式浏览器登录。

**详细内容**

官方设定的场景是「编码 Agent 已经离开开发者笔记本」：在自主 Agent 软件工厂里、在 CI 流水线上、在工单或失败测试触发时无人值守地运行。这类场景下 Agent 需要自己的机器身份，且整条链路与 LLM 网关之间的连接不能依赖任何交互式、基于浏览器的登录——因为没有人在场完成登录。

官方给出的做法分四步：用 client ID 与 secret 换取短期 JWT；把每个 Agent 或 Agent 类别在企业 IdP（如 Okta、Ping Identity、Amazon Cognito）里注册为 OAuth 客户端；由此获得四项属性——无人参与（换取 token 只是一次 HTTPS 调用，会话开始即可完成认证）、统一身份平面（审计、scope 与撤销都在同一 IdP 内）、Agent 侧不持有任何用于模型访问的 AWS 凭据（只给网关的 IAM 角色授予 Bedrock 访问权限），以及后续提到的配额与观测能力。

官方把这一篇定位为前一篇《Hosting coding agents on Amazon Bedrock AgentCore》的「另一半」——前者讲 Agent 在哪里跑，这一篇讲 Agent 如何被授权访问模型。这属于云厂商的产品与最佳实践文章，不是独立评测；本期未核验其中的具体参数名与配额数值。

**相关链接**

- AWS 机器学习博客（2026-12-29）：https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/

## 模型发布

### 5. Sand.ai 开源 MAGI-2 视频生成模型：4820 亿参数、MoE 激活约 270 亿，预训练数据 4 万亿 Token

**导语**

据量子位 2026-12-29 报道，Sand.ai 已开源其旗舰视频生成模型 MAGI-2，向全球开发者开放基础模型权重与推理代码。官方称该模型拥有 4820 亿参数，采用单流 Transformer 架构混合 MoE，每个 Token 实际激活约 270 亿参数，预训练数据达 4 万亿 Token。

**详细内容**

MAGI-2 于 2026-11-25 正式发布，本次开放的是完整底座权重与推理代码。按报道给出的参数，模型支持文生视频、首帧图生视频，以及以图片、视频、音频为素材的参考生成；可输出 540P 或 720P 的有声视频，两种分辨率均支持 25FPS 与 12.5FPS。推理代码以纯 PyTorch 与 FlashAttention 实现，部署时还需加载 Qwen3.5-27B 文本编码器、Wan2.2 VAE 视频编解码器与 εar-VAE 音频编解码器。

部署门槛是这条消息里最需要留意的数字：按 Sand.ai 给出的参考配置，生成 540P、25FPS 的有声视频需要 8 张配备约 288GB 显存的 GPU，单卡推理峰值显存占用就有 210GB。也就是说，开源的是模型与代码，不是算力门槛——它是给研究机构做推理加速验证用的，不是消费级显卡能跑的。

报道还给出两个对比数据：MAGI-2 发布时在独立评测机构 Artificial Analysis 的图生视频带音频盲测榜上以 1165 Elo 登顶，AA Video Arena v2.1 四项任务平均 Elo 为 1150.3，较 8 月发布的 Preview 版提高 151.8 分；今年 8 月开源的 MAGI-2 Preview 为 114B 参数，正式版在三个月内参数规模翻了两番多。这些均为发布方与评测机构口径，官方称，本期未做独立复现。

架构上，Sand.ai 从 Preview 版起采用单流 Transformer，把文本、视频和音频 Token 放进同一条序列处理——人物嘴唇开合、面部肌肉变化与说话声音在同一网络里联合建模；在此基础上引入混合专家架构（MoE）。开源首日，官方称已获得多个开源社区及十余家产业合作伙伴在芯片、算力基础设施、推理框架与上层视频创作应用环节的适配支持。

**相关链接**

- 量子位（2026-12-29）：https://www.qbitai.com/2026/12/520025.html
- Hugging Face 官方模型页：https://huggingface.co/Sand-AI/MAGI-2
- Hugging Face 官方组织页：https://huggingface.co/Sand-AI

## 产品应用

### 6. Google 发布 12 月 AI 更新汇总：Gemini Helium、Gemini Titanium、Nano Banana 3 等

**导语**

Google 于 2026-12-29 在官方博客发布《The latest AI news we announced in December 2026》，汇总 12 月发布的 AI 公告。官方称 Gemini Helium 在达到 Hydrogen 顶级智能分的同时把输出 token 减少 40% 以上，Gemini Titanium 被定位为前沿网络安全模型。

**详细内容**

需要先说明的是：这是一篇月度回顾稿，所汇总的各款模型与功能本身多在 12 月上中旬已公开，不是今日新发布；本期收录它的原因是今日这份汇总把可操作的版本信息、成本口径与可用范围集中到了一处。

按官方口径：Gemini Helium 的定位是「同级别智能 + 更低延迟与成本」，官方称其与 Hydrogen 持平的顶级智能分下输出 token 减少 40% 以上，并在内部测试中把实时编码成本降低 20%–30%；正在 Gemini API、Google AI Studio、Google Antigravity、Gemini for business、Gemini 应用（全部用户经 Auto 通道）以及 Search 的 AI Mode 铺开，面向 Google AI Pro 与 Ultra 订阅者。

Gemini Titanium 是前沿网络安全模型。官方称在与 Chrome 团队 CodeMender Agent 的测试中，发现的已验证漏洞数量是同级竞品的 5 倍；在 Wiz 的 Red Agent 真实环境测试中，它在 15 分钟内找到了一个关键的未认证访问绕过，而此前 370 个 Agent 小时未发现。该模型通过新的 Fairwind Beacon 层向获批合作伙伴铺开。

同批汇总里还包括：Nano Banana 3（官方称最精确的图像生成与编辑模型，可把画面拆成可编辑图层、生成透明背景、保持多轮编辑中的主体一致性，放大最高至 8K）、Lyria 4（共创带时间戳的多轨录音室音乐）、Gemini Live Duplex 1（自然的同时音视频对话）。

所有性能与成本数字均为 Google 官方口径，官方称，本期未做独立验证；「60 项最大公告」的另一篇年度回顾（google-announcements-recap-2026）本次访问超时（HTTP 000），未收录。

**相关链接**

- Google 官方博客（2026-12-29）：https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-december-2026/

## 技术与洞察

### 7. GitHub 专访 bcrypt 共同作者 Niels Provos：潜伏 27 年的老代码与 AI 找漏洞

**导语**

GitHub 博客 2026-12-29 发布对 bcrypt 共同作者、Google Safe Browsing 早期建设者、前 Stripe 安全负责人 Niels Provos 的专访。其中一段具体经历值得单独记下：2026 年 4 月 Anthropic 宣布其 Mythos 模型在 OpenBSD 中发现严重漏洞，Provos 翻查仓库旧提交记录，发现其中一处正是他 1998 年 11 月提交的 TCP 选择性与前向确认代码。

**详细内容**

Provos 在采访中说，那个 bug 沉寂了 27 年，「这并不让它变得无害」——原话是「只要有人知道这些事，一个数据包就能让任何一台这样的机器倒下」。他还提到自己是在加拿大写密码学代码的背景下成长的：当年美国限制密码学软件出口，而在加拿大写的代码可以与全世界共享，他选择密歇根大学博士的原因之一就是「离加拿大近」。

这条采访的实际信息密度主要在两个方向：一是从业者视角下的软件安全史；二是「AI 模型发现真实漏洞」这条新主线在老一代安全人心中的位置——Provos 的反应不是惊讶而是「去翻提交记录确认自己的责任」，这也是一次范式转换：过去漏洞总被归给「不知道它存在的人」，现在会被归给「写下它的人」。以上为编辑观察。

**相关链接**

- GitHub 博客（2026-12-29，作者 Pamela Fox）：https://blog.github.com/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/

## 行业动态

### 8. 美国国会科技政策进入立法窗口：民主党取得两院多数后，AI 与数据中心议题排上议程

**导语**

The Verge 2026-12-29 发布《A guide to Congress' big plans for Big Tech》（作者 Lauren Feiner），梳理 2026 年中期选举后美国国会的科技立法议程。报道指出，民主党在中期选举后取得两院多数席位，将于 1 月 3 日起获得把竞选期间的科技承诺落地的机会。

**详细内容**

报道给出的背景是：2026 年中期选举被「问责」与「可负担性」两大议题主导，其中一部分直接与 AI 数据中心推高电价、以及科技富豪对政策制定的不当影响相联系；这些叙事推动民主党在两院均以较宽优势取得多数，使其在能否让法案送到总统案头这件事上，有较大机会不再受制于签署环节。报道引述一位议员的话：「我认为选民给了民主党清晰的技术问责授权，我认为这是一次千载难逢的机会。」

对行业读者而言，这条的实际意义是监管变量将在 1 月之后从「选举期间的表态」转为具体法案文本：涉及 AI 数据中心的能耗与电价问题、科技平台的数据使用与内容责任，是报道点名的两条主线。报道本身是政策梳理而非法律文本，条款细节需以国会法案原文为准。以上为编辑观察。

**相关链接**

- The Verge（2026-12-29，Dec 29, 2026, 1:00 PM UTC）：https://www.theverge.com/policy/1062287/democrats-congress-tech-policy-ai-data-centers

## 前瞻与传闻

**线索雷达**：以下条目仅有单一来源或尚未取得官方原文，按 13.4 只保留标题、来源链接与日期，不展开细节、不写推断。

- **Anthropic 新数据政策（Opus 模型）引发反弹** — The Information，2026-12-30 — https://www.theinformation.com/articles/anthropics-new-data-policy-opus-model-sparks-backlash （403 需人工打开）
- **Anthropic、OpenAI 等 AI 公司 CEO 将出席 2 月听证会** — The Information，2026-12-30 — https://www.theinformation.com/briefings/anthropic-openai-ai-ceos-appear-february-hearing （403 需人工打开）
- **蚂蚁集团机器人业务融资 8.4 亿美元** — The Information，2026-12-29 — https://www.theinformation.com/briefings/ant-groups-robotics-arm-raises-840-million （403 需人工打开）
- **360 发布 AI 全自动防御体系，周鸿祎称智能体将成为网络攻防主体** — 量子位，2026-12-29 — https://www.qbitai.com/2026/12/520070.html （原文标注「由 360 提供，量子位获授权转载」，属厂商供稿）
- **AlphaFold2 作者质疑 Claude 会泄密，并指 Anthropic 开源工具作者被封号** — 量子位，2026-12-29 — https://www.qbitai.com/2026/12/520049.html
- **OpenAI 初代机器人负责人转向：端到端学习十年，不如让大模型替人写代码** — 量子位，2026-12-29 — https://www.qbitai.com/2026/12/520043.html
- **RoboScience 机器科学发布 Dodopod 咚咚包** — 量子位，2026-12-29 — https://www.qbitai.com/2026/12/519999.html
- **DeepSeek 作者谈「今年华为卡很多，感觉在人类黄金时代」** — 量子位，2026-12-29 — https://www.qbitai.com/2026/12/519988.html
- **Show HN：Trapman，面向 AI 攻击代理的蜜罐迷宫** — GitHub，2026-12-29 — https://github.com/colombo-77/trapman
- **AWS《Reuse Layer：当 AI 工程师离开房间后，什么在复利》** — AWS 机器学习博客，2026-12-29 — https://aws.amazon.com/blogs/machine-learning/reuse-layer-what-compounds-when-ai-engineers-leave-the-room/

## 后续追踪


- **模型代码外泄主线**：2026-12-24／25 Google 独立云测试环境被入侵，Gemini 4 Hydrogen 与 Carbon 代码副本被取走（12-29 官方披露） → 本期新增：官方披露攻击手法涉及员工凭据相关漏洞、已阻断、无模型篡改与数据访问迹象，并提出以反蒸馏采样应对更广泛的模型代码窃取campaign → 下一步关注：是否公布受影响凭据类型与处置范围、执法机构调查结果、Anthropic／OpenAI 等是否出现同类事件通报。
- **Claude 客户端事件（承接 EP041）**：2026-12-29 Anthropic 移除欺诈防护测试并删除已收集信息 → 本期新增：The Verge 同日发布跟进评论，标题改述为「静默扫描设备」的客户端功能 → 下一步关注：是否有第三方独立核验、Linux 用户升级后的残留检查项。EP041 雷达条目中的链接地址此前被截断，本期已更正为完整地址。
- **Claude 办公套件（承接 EP041 雷达）**：2026-12-29 The Verge 首报 Anthropic 发布面向文档／幻灯片的办公套件 → 本期新增：同一媒体发布评论文章《Claude's office suite is a logical step toward workplace slopification》，属编辑观点而非新事实 → 下一步关注：官方功能公告、定价与是否进入 Team／Enterprise 套餐。
- **PlayStation AI 训练条款（承接 EP041 雷达）**：2026-12-29 The Verge 首报 Sony 更新隐私政策，加入用户无法退出的 AI 训练条款 → 本期无实质新增 → 后续关注官方政策原文与适用地区。
- **密码学防护主线（承接 EP041）**：2026-12-05 Anthropic 与 OpenAI 联合声明 → 2026-12-27 DeepMind 为 Gemini 增加密码分析防护 → 本期新增：Google 发布 Gemini Titanium 前沿网络安全模型（官方称已验证漏洞数达同级竞品 5 倍），与 DeepMind 防护动作同属「能力扩张与防护同步」这条线 → 下一步关注两家是否公布具体防护机制、适用版本与评估口径。

## 编辑备注


1. **检索窗口**：本期覆盖 2026-12-29 07:00 至 2026-12-30 07:00（Asia/Shanghai），共 24 小时，无补跑。上一期（EP041，2026-12-29）为漏跑后的补跑期，已覆盖 2026-12-26 07:00 起的 72 小时窗口；2026-12-05 至 2026-12-25 之间仍未回补历史期次，按 13.2 `skip_missed` 只补最近一期，是否专项补发请罗辑决定。
2. **采集限制**：工具网关（NotebookLM）会话已建立（session `f781061e-6141-46d0-8e2c-51c58a603028`），本次心跳预算内未完成 Deep Research，按 13.5 降级为直接检索 + 人工草拟，未阻断出稿。直接抓取成功的源站 22 个；不可达或受限源站：techcrunch.com（000）、venturebeat.com（429）、meta.ai/blog 的 RSS（返回 HTML 而非 feed）、mistral.ai/news、langchain.dev/blog 的 RSS（均返回 HTML 而非 feed）、机器之心 RSS（404）、llamaindex.ai/rss（404）。
3. **来源强度**：第 1 条已逐段核验 Google 官方原文；第 2 条已核验 OpenAI 官方帮助文档正文（含 iPhone／iPad 预览、Android 与 Apple Watch 不支持、仍需 Xcode 构建签名安装、VM 状态 7 天恢复窗口等表述）；第 3 条已核验 GitHub 仓库 README 与协议；第 4 条已核验 AWS 博客正文；第 5 条以量子位报道为主、官方模型页与组织页链接已验证可达，参数与基准数字均为发布方口径；第 6 条已核验 Google 官方博客正文；第 7 条已核验 GitHub 博客正文；第 8 条已核验 The Verge 正文。
4. **付费墙与人工打开**：The Information 的 4 个链接（1 条作为第 1 条的多源交叉依据、3 条在线索雷达）与 developers.openai.com 的 Codex Cloud 环境文档页本次访问返回 403，均标注「需人工打开」，未据此展开细节。
5. **厂商供稿标注**：360 的 AI 全自动防御体系条目原文标注「由 360 提供，量子位获授权转载，观点归原作者所有」，因此不进入完整条目，仅在线索雷达保留标题与链接。
6. **arXiv 覆盖说明**：cs.AI／cs.CL／cs.LG／cs.RO 四类在检索窗口内无新提交公告，最新一批发布时间为 2026-12-29 02:59（CST），早于窗口起点 07:00，故本期不列论文条目。
7. **链接核验**：本期正文与来源清单中的全部外链于发布前逐一访问：20 个返回 HTTP 200，5 个返回 403（已标注需人工打开），1 个超时 000（已剔除，不出现在正文）。

