# AI 早报 2026-12-31（EP043）

## 今日概览

本期为常规 24 小时窗口，无补跑。检索窗口：**2026-12-30 07:00 — 2026-12-31 07:00（Asia/Shanghai）**。

**要闻**

1. Google 披露的 Gemini 代码失窃案进入执法阶段：FBI 介入调查，被盗是否包含权重仍未说明

**开发生态**

2. Google Cloud 开源 SpannerCG：面向编码 Agent 的共享代码图，官方称可省最多 50% token
3. 高德发布具身仿真平台 ABot-Sim 0，开放 3500+ 物体与场景资产，仿真数据微调后真机成功率超 90%

**模型发布**

4. 阿里发布 Qwen-Image-3.5：主打 100+ 轮连续图像编辑，Arena 单图编辑 1481 分，权重未开放
5. 小米发布 Xiaomi-Robotics-2：RoboCasa365 非智能体组平均成功率 69.2%，工厂连续作业 20 小时

**产品应用**

6. 阿里发布 Qwen-Audio-4 三件套：Live／TTS／ASR，ASR 语种扩至 153 种，部分后训练在真武 810 芯片完成
7. Google 将从 Pixel 相机 App 移除 Camera Coach 功能，2027 年 1 月 31 日起下线

**技术与洞察**

8. Simon Willison 用 OpenAI Skydive 语音控制 Bambu Studio 完成 3D 打印：一次自然语言描述直接出模型并打印

**行业动态**

9. AWS 两个 Agent 落地案例：Senpex 用 Bedrock AgentCore 建物流 MCP 服务器，Dropbox 用 AWS Quick 替代 40 小时人工发布流程

**前瞻与传闻 · 线索雷达**

- SpaceX 切断员工对 Claude 的访问权：蒸馏争议后续
- Oracle 拟借款最多 160 亿美元购买 OpenAI 的「Jalapeño」芯片
- SEC 就 Anthropic 的算力承诺向其 IPO 文件发出密集问询
- Coinbase 存款处理漏洞导致 8750 万美元公司资金损失
- 元点机器人 M1 完成 5000 台量产下线交付（事件日 12 月 29 日）
- Telegram TinyASR 许可证由 GPL-3.0 改为 Apache-2.0（事件日 12 月 29 日，窗口外）
- GitHub Blog 发布 2026 年年度热门文章回顾
- 蚂蚁集团机器人业务融资 8.4 亿美元（承接上期雷达）
- Anthropic、OpenAI 等五家 AI 公司 CEO 将出席 2 月众议院听证会（承接上期雷达）
- 量子位：国产 GPU 晶圆「纯国产」生产线

## 要闻

### 1. Google 披露的 Gemini 代码失窃案进入执法阶段：FBI 介入调查，被盗是否包含权重仍未说明

**导语**

Google 此前披露的攻击已进入执法程序：据《金融时报》报道，FBI 正在调查这起针对 Google 测试环境的网络入侵，Google 正配合处理。攻击发生于 12 月 24 日至 25 日，攻击者从 Gemini 4 Hydrogen 与 Gemini 4 Carbon 的测试环境中获取了「代码副本」。Google 称未发现模型被篡改、无内部人员参与、也无客户与训练数据被访问，但对被取走的确切内容仍未给出明确清单。

**详细内容**

Google 在 12 月 29 日的官方博客中披露：攻击者利用漏洞入侵了托管 Gemini 模型的独立云测试环境，拿走了 Gemini 4 Hydrogen 与 Gemini 4 Carbon 两个模型的代码副本。官方给出的边界是「安全团队已阻断攻击者访问」「没有模型被篡改、内部人员参与或未经授权访问客户、用户与训练数据的迹象」「没有迹象表明攻击者访问了我们的其他模型，包括尚未发布的下一代型号」。两款模型均在 2026 年 11 月发布，其中 Carbon 被 Google 定位为「迄今最强的网络安全能力」模型。

本期的新进展来自外部：The Verge 援引《金融时报》报道称 FBI 正在介入，Google 正与该机构合作处理事件，被盗范围「仍不清楚」。同时社区讨论把事件推向更严重的假设——X 与 Reddit 上已出现「本次攻击是否等同于模型权重被盗」的推测。Helen Toner 在回应 Google 公告时指出：如果权重没有被盗，Google 应当立刻讲清楚；当前的表述反而像是权重可能确实被取走了。这属于第三方观点，不是已确认事实。

官方披露同时提到，Google 近来发现多起试图访问、蒸馏或窃取 AI 模型代码的尝试，并称将与其他 AI 公司协调防御、共享威胁情报。这与 SpaceX 切断员工 Claude 访问权的蒸馏争议指向同一类攻击面。

**相关链接**

- Google 官方披露：https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
- The Verge（转述 FT 报道）：https://www.theverge.com/tech/1063534/google-gemini-hydrogen-carbon-ai-code-theft-fbi
- 《金融时报》原文：https://www.ft.com/content/85a8f4da-e83f-4b60-8903-e438df930d54

## 开发生态

### 2. Google Cloud 开源 SpannerCG：面向编码 Agent 的共享代码图，官方称可省最多 50% token

**导语**

Google Cloud 开源了 SpannerCG，一个存放符号、调用与引用关系的代码图索引器，以 MCP 工具形式供编码 Agent 查询，替代在仓库里翻文件找代码的做法。项目为 MIT 协议，当前版本 0.1.19，列出 34 种语言，CLI 需要 Node.js 22.16 以上。Google 称 Agent 常把 40% 至 60% 的轮次与 token 花在找代码上，内部测试中 token 最多减少 50%、工具调用最多减少 65%，但未公布所测仓库、模型与运行次数。

**详细内容**

SpannerCG 把 CodeGraph（Colby Mchenhy 的 MIT 协议本地工具，索引存在单机 SQLite）的思路搬到共享数据库：一个平台团队负责给各仓库建索引，工程师的 Agent 读取同一张图。工具链分为 census（挑选文件）、index（构建并发布图谱）、sync（通常由 CI 推送变更文件）三步。Spanner schema 中符号是节点、引用是边，调用方检索变成图遍历。

默认的引用解析采用按名称匹配（best-effort），团队可以从构建产物导入 SCIP 文件换取编译器级精度——在一个外部 Django 测试中，解析出的引用比例从 59% 升到 97%。Agent 主要使用单一工具 `spannercg_explore`，它返回相关源码、调用路径与依赖方，也可以回答工程师从未 clone 过的仓库的问题。

第三方实测结果并不一致。Max Nardit 用 Claude Code 跑 72 次会话、6 个任务（Sonnet 5.5）：5 个任务的中位工具调用下降，总 token 只在 1 个任务上下降（-52%），而一个 Django 任务反而多用 79% token。Rumen Dimov 在 Antigravity 中于 78 文件的 Python 仓库测得 token 少 11.2%，但在 140 文件应用上用 Claude Code 反而多 11.9%。TadakCode 的调用链任务中工具调用从 17 次降到 8 次，token 却从 232K 升到 250K。

成本上，共享版需要 Spanner Enterprise 实例，默认在 1 至 3 节点间自动伸缩，Enterprise 计算在 Iowa 区域列为每节点小时 1.23 美元，单节点按 730 小时计约 898 美元（未含存储）。个人可用 Spanner Omni（Docker，4 vCPU／16 GB 内存）本地试。代码 MIT 协议，已提供 Antigravity、Claude Code 与 Codex 插件。

**相关链接**

- Google Cloud 官方博客：https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner
- GitHub 仓库：https://github.com/cloudspannerecosystem/spannercg
- 第三方评测（dev.to）：https://dev.to/rumendimov/i-benchmarked-googles-spannercg-on-real-codebases-antigravity-claude-code-then-uninstalled-3ng6

### 3. 高德发布具身仿真平台 ABot-Sim 0，开放 3500+ 物体与场景资产，仿真数据微调后真机成功率超 90%

**导语**

阿里巴巴旗下高德发布具身仿真平台 ABot-Sim 0，覆盖物体建模、场景仿真与轨迹自动生成三段流程，并同步在 Hugging Face 与魔搭开放超 3500 个 3D 物体及场景资产。官方测试显示：仅用约 1000 条纯仿真数据微调世界动作模型 OpenWAM-α，商超补货与拣货两项任务的真机成功率均达 91.67%。

**详细内容**

平台三部分能力分别是：从照片或视频还原物体几何与材质纹理（可对可活动部件独立建模，例如分别设定微波炉炉门开合角度与旋钮行程）；从单张图片、多视角图片或 3D 高斯泼溅数据还原室内空间（可调整货架布局、商品陈列与光照）；轨迹自动生成既支持 VR 遥控虚拟机器人示范，也允许 Agent 编写并验证任务程序，平台可随机改变货架商品排列与待补商品起始位置以批量生成轨迹。

真机验证数据给出了清晰的仿真边际效益：补货与拣货测试中，仿真示范从 600 条增至 1000 条时，补货成功率由 71.67% 升至 91.67%；顺序插笔任务在约 200 条真机示范基础上再加入约 1000 条仿真示范，真机成功率由 28.33% 升至 73.33%（+45 个百分点）；做早餐任务仅用 354 条仿真数据微调即达 72.7%，略高于 261 条真机示范取得的 68.8%。本次开放的 3500 多个物体资产涵盖食品饮料、厨房用品、办公电子等 14 个大类，场景覆盖住宅、商超与办公空间。

**相关链接**

- 高德官方数据集（Hugging Face）：https://huggingface.co/datasets/acvlab/ABot-Sim-0-Assets
- 高德官方数据集（魔搭）：https://www.modelscope.cn/datasets/amap_cvlab/ABot-Sim-0-Assets
- 报道（量子位）：https://www.qbitai.com/2026/12/520106.html

## 模型发布

### 4. 阿里发布 Qwen-Image-3.5：主打 100+ 轮连续图像编辑，Arena 单图编辑 1481 分，权重未开放

**导语**

阿里 Qwen 团队发布专有图像模型 Qwen-Image-3.5，只通过 QwenCloud 与阿里云 Model Studio 提供服务，不放权重也不提供本地或量化版本。该模型主打多轮连续编辑，官方演示链从 42 轮跑到 500 轮；在 Arena 单图编辑榜以 1481 分并列第 3，落后榜首 36 分（前代 Qwen-Image-2.1 为 1363 分）。定价为 1K 输出 0.012 美元、2K 输出 0.024 美元，输入图另计 0.008 美元。

**详细内容**

模型提供文生图、图生图与多轮编辑四项能力：一致性编辑（官方演示在单张《蒙娜丽莎》上跑了 42 至 500 轮）、原生透明输出（直接产出 4 通道 RGBA，省去抠图步骤）、多语言文字渲染（覆盖阿拉伯语、印地语、日语、韩语等数十种语言），以及默认开启的 Agent 模式，可联网检索场景细节。1M 上下文已列出，但官方建议提示词控制在 4500 token 以内。

API 新增两个仅对该模型生效的参数：`consistent_edit`（需提供参考图，默认关闭）与原生透明输出开关，二者互斥，不能在同一次调用里同时要求像素稳定与透明背景。接口不保存编辑历史，上一轮输出需由调用方作为下一轮参考图回传，结果 URL 24 小时过期，因此每一轮都要落盘。官方也承认「100+ 轮」是厂商自述，未给出每轮的漂移量测。

价格上，一次编辑的真实成本高于标价，因为输入图同样计费（含你自己回传的结果图），1K 档实际约 0.0336 美元、2K 档约 0.0504 美元，另加输入 token 与每百万输出图像 token 30 美元。Arena 三张榜单均于 2026 年 12 月 29 日更新，单图编辑分基于 4537 票、误差 ±12，接近的名次可能变动。

**相关链接**

- 官方发布说明：https://qwen.ai/blog?id=qwen-image-3.5
- API 参考：https://docs.modelstudio.console.alibabacloud.com/en/model-studio/qwen-image-generation-and-editing-api-reference
- Arena 单图编辑榜：https://arena.ai/leaderboard/image/image-edit/multi-image

### 5. 小米发布 Xiaomi-Robotics-2：RoboCasa365 非智能体组平均成功率 69.2%，工厂连续作业 20 小时

**导语**

小米发布通用机器人基座模型 Xiaomi-Robotics-2，官方称其在未见环境中仅凭自然语言指令完成 200 多个开放任务，在 RoboCasa365 基准上以 69.2% 的平均任务成功率位列非智能体（Non-agentic）组第一，明显高于上一代 Xiaomi-Robotics-1。工程侧数据为：在小米汽车超级工厂两台机器人连续作业 20 小时、累计折叠 3294 个料箱；家庭场景自主完成 25 分钟以上的衣物送洗与收纳全流程。

**详细内容**

模型同时学习「该做什么」与「怎么连续地动」：视觉语言模型负责理解指令与画面，动作解码头负责生成连续动作，并保留近期观察与动作的短期记忆（抓空一次后下一次多伸一点）。训练数据来自 20 多种机器人硬件配置，并引入人类第一视角（Ego）与 UMI 等无本体数据，团队统一了不同本体的动作表达并用 Agent 分段标注。

数据效率是本次发布的重点之一：六项任务（纸盒关闭、衣服翻面、手机装盒、电饭锅盛米、垃圾清理、工具箱装箱）在全量数据与 20% 数据微调下，平均每项任务示范时长分别不足 10 小时与 2 小时；数据量降到 20% 时，平均成功率仍超同等数据量的最优基线 2 倍，达到用全量数据的 Xiaomi-Robotics-1 与 π0.5 的表现。训练基础设施被重构，并用产线数字孪生构建「仿真数据飞轮」。

报道同时把速度差距摆到台面上：GPT-Ada 的 3D 花瓶公开演示由 4 段素材合成、合计约 73 分钟，同样从 3D 打印机取料，Xiaomi-Robotics-2 用时 49 秒——这背后是仿真看平均成功率、真实产线还要求人机交互顺畅与节拍满足的差异。同期 GPT-6.3 Astra、GPT-Ada 等通用模型相继发布，「具身模型已被通用大模型覆盖」的讨论随之出现。

**相关链接**

- 报道（量子位）：https://www.qbitai.com/2026/12/520099.html

## 产品应用

### 6. 阿里发布 Qwen-Audio-4 三件套：Live／TTS／ASR，ASR 语种扩至 153 种，部分后训练在真武 810 芯片完成

**导语**

12 月 30 日，阿里发布新一代语音模型 Qwen-Audio-4 系列，分为实时交互（Live）、语音合成（TTS）与语音识别（ASR）三款专项模型。官方称 TTS 新模型在 Artificial Analysis 语音模型榜的语音合成与声音复刻两项均列全球第一，ASR 新模型可识别语种扩至 153 种、16 个重点语种平均错误率较上代下降 42.2%。三款模型均通过千问 AI 平台提供 API，Qwen-Audio-4-Live 定价低至每分钟 0.18 元。

**详细内容**

Live 模型为原生全双工实时语音模型，会结合上下文、语气与停顿自主判断何时倾听、接话或主动介入，并可在保持实时交流的同时执行复杂任务，支持用语音补充、修改或取消任务（官方称其为「言出码随」，指向语音编程）。在 FDB 全双工评测中，官方称其超越 GPT-Live-1.2 与 SeedDuplex，六项指标中五项第一。

TTS 模型可生成 138 种语言、24 种方言，新增 7 种中英文口音。在影视级多角色评测 DRAMA-Eval 中，中文 CER 为 2.16%、英文 WER 为 3.69%，均为参评模型最低；模型提供韵律美化与相似度增强两种复刻模式，可独立控制声音特征与说话风格。ASR 模型支持分角色实时转写，并引入视觉上下文，可结合共享屏幕中的 PPT、文档辅助识别术语与型号。

工程侧信息较具体：Qwen-Audio-4 的部分后训练在阿里自研平头哥真武 AI 芯片上完成，基于真武 810 芯片完成了语言模型与声学模型的联合训练，单卡每小时可处理 465 万 token 与 60 小时语音，官方称初步实现向国产算力平台的迁移。

**相关链接**

- 报道（量子位）：https://www.qbitai.com/2026/12/520085.html

### 7. Google 将从 Pixel 相机 App 移除 Camera Coach 功能，2027 年 1 月 31 日起下线

**导语**

Google 通过邮件通知 Pixel 用户，Camera Coach 将于 2027 年 1 月 31 日从 Pixel 10 与 Pixel 11 系列的相机 App 中移除，移除前保留 30 天过渡期，用户无需操作、已有照片与视频不受影响。这是 Pixel 10 发布时重点宣传的 AI 功能中，第二个被撤下的功能。

**详细内容**

Camera Coach 在 Pixel 相机 App 界面右上角，以带 AI 星芒的相机图标呈现，点开后分析取景器内容并给出屏幕内拍摄建议，例如建议切换角度、移除干扰物等，主要面向不熟悉构图的拍摄者。Google 在邮件中给出的说明是「为确保变更生效提前通知」，并表示用户可在相机 App 或 My Pixel App 的帮助与提示中继续获取拍摄技巧。邮件没有说明撤下原因。

这是 Google 第二个被撤下的 Pixel 10 发布期 AI 功能：上一个是去年 9 月撤下的 Daily Hub——该功能推荐在线内容并汇总每日天气与日历信息，Google 当时给出的理由是「提升其性能」。Camera Coach 被撤下时，官方邮件未提及类似原因。

**相关链接**

- The Verge 报道（含邮件原文）：https://www.theverge.com/tech/1063485/google-pixel-ai-removes-camera-coach-feature
- Android Authority 报道：https://www.androidauthority.com/google-killing-camera-coach-pixel-phones-3750531/

## 技术与洞察

### 8. Simon Willison 用 OpenAI Skydive 语音控制 Bambu Studio 完成 3D 打印：一次自然语言描述直接出模型并打印

**导语**

独立开发者 Simon Willison 在其博客记录了一次端到端尝试：用 OpenAI 的 Skydive 语音控制 Bambu Studio，在 Mac 上用口语描述一个简单 3D 物体，模型随即被生成并发送到 3D 打印机完成打印。他的评价是「这是我经历过最接近托尼·斯塔克贾维斯式的体验」。该记录发布于 12 月 30 日。

**详细内容**

这条记录的实用价值在于把链路串了起来：语音输入 → 3D CAD 建模 → 切片与打印，全程没有打开建模软件。对开发者而言，它把「用自然语言做实体造物」的可行性从演示视频推进到了可复现的个人工作流，也说明语音 Agent 的输出不只停留在文本与图像，可以直接落到可制造的中间产物上。

需要说明的是，这是一条个人实践记录而非产品发布，OpenAI 与 Bambu Lab 均未就此发布公告，模型与固件版本、耗时与失败率等参数均未披露，因此不构成可比较的基准。

**相关链接**

- Simon Willison 博客：https://simonwillison.net/2026/Dec/30/jarvis/

## 行业动态

### 9. AWS 两个 Agent 落地案例：Senpex 用 Bedrock AgentCore 建物流 MCP 服务器，Dropbox 用 AWS Quick 替代 40 小时人工发布流程

**导语**

AWS 机器学习博客 12 月 30 日连发两篇 Agent 落地案例。其一，美国与加拿大最后一公里配送平台 Senpex 基于 Amazon Bedrock AgentCore 自建物流 MCP 服务器，调度员以自然语言查询实时运营数据，官方称多数查询在 60 秒内返回；其二，Dropbox 用 AWS Quick 自动化产品发布准备流程，其「发布就绪内容编排平台」（LRCOP）替代了原本 40 小时人工汇总发布说明、FAQ 与支持文档的过程。

**详细内容**

两篇案例的共同点是「把内部系统开放成 Agent 可查询的接口」：Senpex 的做法落在 AgentCore 的治理化模型访问与 MCP 服务端，Dropbox 的做法落在文档编排自动化。Senpex 官方案例中调度员以自然语言取运营数据，官方给出的响应速度指标是「通常在 60 秒以内」。

两篇均为厂商官方博客的单方叙述，未包含可复现的评测数据（无基线对照、无成功率或准确率统计），因此按「官方称」处理，不宜作为效果结论引用。

**相关链接**

- Senpex 案例：https://aws.amazon.com/blogs/machine-learning/how-senpex-built-a-logistics-mcp-server-on-amazon-bedrock-agentcore/
- Dropbox 案例：https://aws.amazon.com/blogs/machine-learning/dropbox-transforms-product-launch-process-with-aws-quick/

## 前瞻与传闻

以下条目为单一来源或未经官方确认的线索，按例程只保留标题、来源链接与日期，不展开细节、不写推断。

- **SpaceX 切断员工对 Claude 的访问权**（2026-12-30）—— 报道称 SpaceX 与 Tesla 在上月因 Anthropic 投诉其工程师隐蔽蒸馏 Claude 训练 Grok 后，切断了员工访问权限。https://www.theinformation.com/briefings/spacex-cut-employee-access-anthropic-claude-following-distillation ｜ 单一来源 · 403 需人工打开
- **Oracle 拟借款最多 160 亿美元购买 OpenAI 的「Jalapeño」芯片**（2026-12-30）—— https://www.theinformation.com/articles/oracle-borrowing-16-billion-buy-openais-jalapeno-chips ｜ 单一来源 · 403 需人工打开
- **SEC 就 Anthropic 的算力承诺向其 IPO 文件发出密集问询**（2026-12-30）—— 要求扩充算力承诺与云厂商关系的披露。https://www.theinformation.com/briefings/sec-asked-extensive-questions-around-anthropics-compute-deals-ipo ｜ 单一来源 · 403 需人工打开
- **Coinbase 存款处理漏洞导致 8750 万美元公司资金损失**（2026-12-30）—— 官方称攻击者在圣诞节利用其 Solana 交易处理方式的缺陷提走了并未真正存入的资金。https://www.theinformation.com/briefings/coinbase-says-deposit-bug-led-87-5-million-corporate-fund-loss ｜ 单一来源 · 403 需人工打开
- **元点机器人 M1 完成 5000 台量产下线交付**（事件日 2026-12-29，报道 12-30）—— 乐享科技称 M1 为全球首款达到该量产规模的消费级人形机器人，并首次向媒体全链路开放自建量产工厂；M1 已于 10 月开启批量交付。https://www.qbitai.com/2026/12/520116.html ｜ 单一来源 · 事件日在本期窗口外
- **Telegram TinyASR 许可证由 GPL-3.0 改为 Apache-2.0**（事件日 2026-12-29）—— GitHub 仓库 LICENSE 提交时间为 2026-12-29 20:33（Asia/Shanghai），落在本期窗口外；仓库当前标注 Apache-2.0，star 11649。https://github.com/dkaraush/tinyasr ｜ 一级来源已核验 · 事件日在本期窗口外
- **GitHub Blog 发布 2026 年年度热门文章回顾**（2026-12-30）—— 汇总编码 Agent、自动化与 Git 相关的年度热门内容。https://blog.github.com/ai-and-ml/generative-ai/coding-agents-automation-and-git-under-the-hood-top-blog-posts-of-2026/ ｜ 单一来源 · 年度回顾
- **蚂蚁集团机器人业务融资 8.4 亿美元**（2026-12-30）—— 蚂蚁旗下机器人业务 Robbyant 获 20 余家投资者投资 60 亿元人民币。https://www.theinformation.com/briefings/ant-groups-robotics-arm-raises-840-million ｜ 单一来源 · 403 需人工打开（承接上期雷达）
- **Anthropic、OpenAI 等五家 AI 公司 CEO 将出席 2 月众议院听证会**（2026-12-30）—— 众议院能源与商业委员会主席 Frank Pallone 宣布。https://www.theinformation.com/briefings/anthropic-openai-ai-ceos-appear-february-hearing ｜ 单一来源 · 403 需人工打开（承接上期雷达）
- **量子位：国产 GPU 晶圆「纯国产」生产线**（2026-12-30）—— https://www.qbitai.com/2026/12/520127.html ｜ 单一来源 · 未核实

## 后续追踪

- **Gemini 代码失窃案**：Google 已披露攻击者取走 Gemini 4 Hydrogen 与 Carbon 的代码副本、无模型篡改与数据访问迹象 → 本期新增 FBI 介入调查（FT 报道）与 Helen Toner 关于「是否被取走权重」的公开质疑 → 下一步关注 Google 是否就权重是否被取给出明确说明，以及执法进展与其他厂商是否出现同类事件。
- **Telegram TinyASR 许可变更**：此前为 GPL-3.0 → 2026-12-29 仓库 LICENSE 提交改为 Apache-2.0（一级来源已核验，事件日在本期窗口外）→ 下一步关注第三方框架与设备厂商的采用情况，以及 38 个语言包在非英语场景下的实测表现。
- **Claude 办公套件（文档／幻灯片）**：此前仅为传闻 → 本期无官方功能公告、无定价信息 → 下一步关注 Anthropic 是否正式发布该功能及其套餐归属。
- **PlayStation 隐私政策 AI 训练条款**：此前仅为传闻 → 本期仍无政策原文全文 → 下一步关注 Sony 是否公布条款原文、适用地区与退出机制。
- **蚂蚁集团机器人业务融资**：上期列为雷达线索 → 本期 The Information 报道口径不变，仍为单一来源 → 下一步关注公司或投资方是否发出正式声明。

## 编辑备注

1. **检索窗口与覆盖说明**：本期目标窗口为 2026-12-30 07:00 — 2026-12-31 07:00（Asia/Shanghai），24 小时，非补跑期。实际覆盖以各源站页面自身标注的发布日期为准（Verge、MarkTechPost、量子位、The Information、AWS 博客、GitHub Blog、Simon Willison 等页面日期均落在 12 月 30 日）；其中 The Verge 的 Pixel Camera Coach 条目与量子位的 Qwen-Audio-4 条目按页面日期收录，两者发布时刻接近窗口起点，读者可按「12 月 30 日」理解。元点机器人量产交付（事件日 12 月 29 日）与 TinyASR 许可变更（提交时间 12 月 29 日 20:33）两条已明确标注为窗口外，未按新发布处理。
2. **NotebookLM 网关熔断，已降级出稿**：工具网关会话建立成功（session `b3c598ed-921f-43bd-8fd2-33151be848e8`），但 `notebooklm-server-info`、`notebooklm-notebook-create` 与 `firecrawl-firecrawl-scrape` 三个上游工具均返回 `Tool not available`（同一确定性失败）。按 13.5 条「退避重试 1 次后立即熔断」，第二次调用仍为同一错误，已停止调用，降级为直接检索 + 人工草拟，未阻断出稿。本期正文的事实基础为直接抓取的原文与一手 API（GitHub API、arXiv API、RSS），不含 NotebookLM 生成的结论。恢复网关能力需要工具侧处理人介入。
3. **付费墙与不可达源站**：The Information 的全部正文链接返回 403，涉及本期 4 条雷达条目（含第 1 条的交叉来源之一），已按 13.4 条标注「需人工打开」；本期的完整条目均未依赖这些来源。techcrunch.com 与 venturebeat.com 不可达（000／429），langchain.dev/blog、meta.ai/blog 的 RSS 返回 HTML 而非 feed，机器之心与 llamaindex.ai 的 RSS 返回 404，Mistral 与 Anthropic 官方 news RSS 返回 404，Artificial Analysis 的 RSS 不可达，均未覆盖。
4. **口径声明**：本期所有厂商性能与榜单数字（SpannerCG 的 token 降幅、Qwen-Image-3.5 的 Arena 分数与定价、Xiaomi-Robotics-2 的成功率、Qwen-Audio-4 的 CER／WER 与榜单名次、AWS 案例的响应速度）均按官方口径表述，其中第三方实测结果单独注明为外部测试且样本量小；未把官方宣称写成已独立验证的事实。
