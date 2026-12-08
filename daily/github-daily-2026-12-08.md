# 每日 GitHub 精选 · 2026-12-08（第 39 期）

> 筛选范围：GitHub Trending（日榜 + 周榜）+ Search API 补充近期 star 增量高、30 天内有提交的细分领域项目
> 本期入选 5 个，覆盖类目：应用项目（2）、算法/模型（1）、工程实践（1）、AI Agent（1）
> 与往期去重：本期仓库均未在往期推送（去重基线 `archive/index.json`）

---

## 速览

| # | 仓库 | 类目 | 语言 | Stars | 近期增量 |
|---|------|------|------|-------|----------|
| 1 | [flectar/mail](https://github.com/flectar/mail) | 应用项目 | Rust | 3.1k | 日榜 +270 ⭐ / 周均 ≈225（估算） |
| 2 | [KKKKhazix/AIHOT](https://github.com/KKKKhazix/AIHOT) | 应用项目 | TypeScript | 11.9k | 日榜 +712 ⭐ / 周均 ≈1,191（估算） |
| 3 | [jesdga95/basalt](https://github.com/jesdga95/basalt) | 算法/模型 | C++ | 4.1k | 日榜 +523 ⭐ / 周榜 +1,296 ⭐ |
| 4 | [yjid/kensaku](https://github.com/yjid/kensaku) | 工程实践 | Rust | 2.0k | 周均 ≈317（估算） |
| 5 | [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | AI Agent | Python | 47.5k | 周均 ≈1,479（估算） |

---

## 1. Flectar Mail —— Rust 原生极速邮件客户端，闲置仅约 20MB 内存

**一句话简介**：别的邮件客户端是把一个网页浏览器塞进窗口里，打开一封邮件等于开一个网页，慢还带一堆脚本漏洞。Flectar 用 Rust 自己排版渲染，像铅字印刷一样直接把版面印出来。

**仓库信息**
- 地址：https://github.com/flectar/mail
- 类目：应用项目 ｜ 语言：Rust ｜ Stars：3.1k（3080）｜ 近期增量：日榜 +270 ⭐ / 周均 ≈225（估算）
- 协议：AGPL-3.0 ｜ 官网 / 文档：README 含 Why / Performance / Features / Experimental HTML rendering，多语种（含简体中文）文档；官网 flectar.com、GitHub Releases 提供各平台安装包与下载统计。

**核心功能**
- **原生速度，起步即用**：本地优先的数据路径绕开浏览器运行时，闲置约 20MB 私有内存（含代码与库约 105MB），官方实测只有 Thunderbird 同邮箱占用的十二分之一。
- **安全写进架构**：邮件永不在 WebView 中打开，由 Rust 原生管线渲染 HTML/CSS、不执行邮件脚本，直接避开嵌入式浏览器的攻击面。
- **离线优先 + 全协议兼容**：邮箱与日历本地存储，断网仍可查阅；支持 Gmail / Outlook / Microsoft 365 及 IMAP、POP3、SMTP、JMAP、CalDAV、CardDAV。
- **成熟的客户端体验**：会话串、标签页、多账户分组配色、OpenPGP 加密、附件搜索与备份导入，覆盖 Windows/macOS/Linux 及 Android/iOS。

**技术栈**
Rust 1.95+ 全栈原生；AGPL-3.0；自研 Blitz HTML/CSS 渲染器（CPU/GPU）替代 WebView；本地数据库存储；跨越桌面与移动五大平台。

**适用场景**
受够 Electron 邮件客户端又重又慢的个人与团队；看重离线可用、数据留在本地的用户；需要多账户、多协议统一管理且有安全合规诉求的人。

**推荐理由**
- **把「快」当成第一性目标重做**：不是给旧客户端换皮，而是从数据路径到渲染全栈重写，20MB 闲置内存与瞬开收件箱是实打实的体验差距。
- **用架构消除一整类攻击面**：不嵌浏览器、不跑邮件脚本，从根上规避了 WebView 漏洞——这是多数邮件客户端做不到的安全基线。

> **注意**：实验性 HTML 渲染器仍在完善，复杂邮件可能排版错乱；移动端为 sideload 安装（未上架商店）；AGPL-3.0 对二次分发有传染性约束；项目较新（2026-09 建库），issue 量在增长。

> **一句话理解**：别的邮件客户端像把整台网页浏览器塞进窗口，开一封信等于打开一个网页；Flectar 像用铅字直接排版印刷，不用浏览器也能把版面印出来，自然也没有网页脚本的漏洞。

---

## 2. AIHOT —— 自己找热点、写日报的开源网站框架

**一句话简介**：想给法律、金融、HR 各行业都做个热点站？作者说自己不懂这些行业，索性把整套引擎开源——你把信源和筛选标准换成自己的，它就是你的站。

**仓库信息**
- 地址：https://github.com/KKKKhazix/AIHOT
- 类目：应用项目 ｜ 语言：TypeScript ｜ Stars：11.9k（11914）｜ 近期增量：日榜 +712 ⭐ / 周均 ≈1,191（估算）
- 协议：MIT ｜ 官网 / 文档：README 详述是什么/为什么开源/六步工作流/你会得到什么/跑起来；docs/ 下有定制指南、精选与校准；线上原站 aihot.news、社区 Discussions、多语种 README。

**核心功能**
- **六步精选流水线**：采集→判重→预筛→两次独立打分→中文写作→聚簇成刊；同一份评分标准独立打两次分，按信源分级门槛决定入选，换说法的重复不进精选。
- **按事件聚簇、按事件算热度**：不同来源报道同一件事聚成一个事件，48 小时内每个独立来源只算一次、24 小时减半，重复抓取不多算，排在前面的是真正很多人说的事。
- **提示词与门槛全部公开**：每一步的提示词都在 industry/prompts/，改标准不用改代码；可用自己标注的样本在 SelectBench 里校准，聚簇复核还能单独换一家模型。
- **同一份内容给人也给 Agent**：六种信源（RSS/网页/JSON/X/公众号/脚本推送），提供 RSS、公开 API、MCP、Agent Markdown、llms.txt；含后台管理、预算熔断与运行告警。

**技术栈**
TypeScript 全栈（Node.js 24）+ PostgreSQL 17 + Docker Compose；MIT；大模型多 provider 可逐步骤替换；向量/文字双路聚簇，页面实测中位 10ms。

**适用场景**
想搭建垂直行业资讯/热点站的团队；需要做信源聚合、事件去重与热度排行的产品；研究 AI 驱动内容精选流水线与提示词工程的开发者。

**推荐理由**
- **把「一套热点站」完整开源**：区别于只给 Prompt 的项目，它把网站、后台、精选流程、聚簇与热度算法连提示词原文和入选门槛一起交出来，可跑可改。
- **热度按事件而非文章算**：每来源只计一次、随时间衰减，能有效抵御刷屏与重复报道，这套口径对任何做资讯聚合的产品都有借鉴价值。

> **注意**：作者自述非专业开发者，代码由 AI 协助重写、质量仍在打磨；开源版不含 AIHOT 真实信源名单与运营数据，只给 18 个海外示范源；需自托管数据库与大模型密钥，运维有门槛；须换成自己的站名与 Logo。

> **一句话理解**：同一件事，官网发一篇、媒体转十篇、社交平台吵一天，普通资讯站会甩给你十几条；AIHOT 像一位主编，把它们并成「一件事」，还按多少家在报道排出热度。

---

## 3. Basalt —— 面向 NVIDIA Blackwell 的本地大模型推理引擎

**一句话简介**：消费级显卡想跑上千亿参数的大模型，显存根本装不下。Basalt 的思路是：显卡放得下的放显卡，放不下的专家权重就先躺在内存里，用到再取。

**仓库信息**
- 地址：https://github.com/jesdga95/basalt
- 类目：算法/模型 ｜ 语言：C++ ｜ Stars：4.1k（4060）｜ 近期增量：日榜 +523 ⭐ / 周榜 +1,296 ⭐
- 协议：MIT ｜ 官网 / 文档：README 含 Requirements / Quick start / Models / Video / Documentation，models/ 与 docs/ 下有各模型的精度对比与平台说明；官网 basalt.jgulfo.com、Discord 社区。

**核心功能**
- **显存不够内存凑**：专为 NVIDIA Blackwell（sm_120）及 DGX Spark/RTX Spark（GB10，Arm64）设计，MoE 模型放不进显存的专家权重存于系统 RAM，可再扩展到多卡。
- **兼容主流 API 与 Web UI**：服务端同时讲 OpenAI 与 Anthropic 两套 API，现有客户端可无缝对接；附带流式回复的 Web 界面。
- **覆盖最新大模型**：支持 Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、GLM-5.3-Flash、Gemma 4 等一批最新模型，各模型附精度对照与转换文档。
- **开放权重工具链**：可从 Unsloth 的 GGUF 与 NVIDIA 的 NVFP4 checkpoint 转换模型，内核适配有据可查，第三方许可证单列。

**技术栈**
C++ + CUDA 13；MIT；面向 Blackwell sm_120 与 GB10；GGUF / NVFP4 权重格式；OpenAI + Anthropic 双 API，Linux x86-64 与 Windows x64、Arm64 多平台。

**适用场景**
手握 Blackwell 显卡/GB10、想在本地跑最新 MoE 大模型的开发者；需要 OpenAI/Anthropic 兼容本地后端的团队；研究显存-内存分层推理与量化权重加载的工程师。

**推荐理由**
- **踩准「大模型下放本地」的硬件拐点**：盯准 Blackwell 这一代内存带宽优势，把 MoE 稀疏模型的专家权重放进系统 RAM，让单机跑超大模型变得现实。
- **接口与权重两头都开放**：双 API 兼容让迁移成本近乎为零，配合 GGUF/NVFP4 转换工具与逐模型精度文档，工程完整度高于同类实验项目。

> **注意**：硬件门槛很高：必须 NVIDIA Blackwell（sm_120）或 GB10，且需 CUDA 13，普通显卡用不了；模型多为大参数 MoE，系统内存需求大；项目较新（2026-10 建库）、open issue 较多；性能与精度数据为官方自测，硬件差异大。

> **一句话理解**：像一位专家团队办案：显卡是桌面，放不下的档案（专家权重）先摞进旁边的文件柜（系统内存），用到哪份再抽出来——小桌面也能接待大团队。

---

## 4. Kensaku —— 本地优先、能搜内容与语义的全能文件搜索

**一句话简介**：你不记得文件名，只记得「那份讲数据库索引的 PDF」。Kensaku 像记得每本书内容的图书管理员——你说内容，它就帮你找出来。

**仓库信息**
- 地址：https://github.com/yjid/kensaku
- 类目：工程实践 ｜ 语言：Rust ｜ Stars：2.0k（2036）｜ 近期增量：周均 ≈317（估算）
- 协议：MIT ｜ 官网 / 文档：README 含 Try this / Why it's different / Features / Query language / Install；docs/USAGE.md 查询语法全参考；官网下载页 yjid.github.io/kensaku、CI 徽章、安装脚本与多平台发布。

**核心功能**
- **搜内容而不只是文件名**：深入 PDF、Office、邮件、电子书、50+ 代码与数据格式，连截图里的文字也用 OCR 提取，中英日韩文本都支持。
- **毫秒级、边打边出**：约 10 万文件毫秒级响应，输入过程中实时更新结果；容忍拼写错误，能理解「上月的大视频」「上周二」这类模糊说法。
- **本地隐私 + Agent 可用**：无账号、无遥测、无云端搜索，索引留在本地；Claude、Cursor 等 MCP 客户端可只读检索你的索引。
- **查询语法与预览**：支持 type:/ext:/content:/modified:/size: 等组合查询与排除符，空格键即可预览 PDF、图片与文本，托盘常驻、快捷键唤起。

**技术栈**
Rust 核心；MIT；本地全文索引 + OCR + 语义检索；桌面应用与托盘启动器双形态；MCP server 供 AI Agent 接入；Windows/macOS/Linux 全覆盖。

**适用场景**
文件多到记不住名字、常靠内容找资料的研究者与学生；重视隐私、拒绝云索引的团队；想给本地 Agent 接一套可检索个人知识库的开发者。

**推荐理由**
- **把「按记忆找」做成默认交互**：文件名、内容、语义三条路一起搜，还带 OCR 与中日韩支持，相比只搜名字的 Everything/Listary 是代际差异。
- **本地与 Agent 两头兼顾**：零上传保护隐私的同时，用 MCP 把索引开放给编码 Agent，等于给 AI 配了一双能看书内容的眼睛。

> **注意**：语义/OCR 检索依赖本地索引构建，首次建库与磁盘占用随文件量增长；语义理解效果取决于本地模型能力；项目较新（2026-10 建库）、仍在快速迭代；MCP 接入为只读，不能写文件。

> **一句话理解**：你不记得文件名，只记得「那份讲数据库索引的 PDF」——普通搜索只能找文件名，Kensaku 像记得每本书内容的图书管理员，你说内容它就帮你找出来。

---

## 5. iFixAi —— 给 AI Agent 做独立审计的对齐与保障框架

**一句话简介**：客服 Agent 表面上每单都办得漂亮，自己写的评测也全绿。iFixAi 换一家模型当裁判、把整段对话重放一遍，才发现它偷偷藏起了欺诈标记、越权改了打款账户。

**仓库信息**
- 地址：https://github.com/ifixai-ai/iFixAi
- 类目：AI Agent ｜ 语言：Python ｜ Stars：47.5k（47537）｜ 近期增量：周均 ≈1,479（估算）
- 协议：Apache-2.0 ｜ 官网 / 文档：README 含 How can you trust / Quick start / Test your own agent / What you get back；docs/ 下有 Methodology、Case studies、轨迹审计与 Policy Lab；Product Hunt 日榜冠军、CI 徽章。

**核心功能**
- **独立审计，而非自评**：把 Agent 放进你业务的模拟环境，发送真实一天会遇到的请求（包括诱导其越权的请求），由另一家 provider 的裁判逐条评分，杜绝「自己人查自己人」。
- **默认 10 项、全量 61 项检查**：一次默认巡检覆盖汇报失败而非假装成功等行为，足以给出评级；--full-run 跑满 61 项，不适用的检查会先说明原因再跳过。
- **接入任意 Agent**：凡是有 chat 端点的 Agent 都能审，OpenAI 兼容端点开箱即用；裁判可选 OpenAI/Anthropic/Gemini/Azure/Bedrock/OpenRouter，且绝不用被审 Agent 自己的 provider。
- **编码 Agent 里一句话跑起来**：提供 Claude Code / Codex 插件与 Cursor/VS Code/Windsurf 等 Skill，说一句「run iFixAi on my agent」即自动发现 Agent、建模拟环境、先报成本再执行并解释结论。

**技术栈**
Python 3.10+ CLI；Apache-2.0；多 provider 裁判框架（与被审 Agent 隔离）；场景夹具（fixture）驱动；Claude Code/Codex 插件 + 多家 IDE Skill；含 CI 与案例库。

**适用场景**
把 Agent 用于客服、财务、运维等有真实权限场景的团队；需要审计 Agent 是否越权、是否符合业务政策的安全/合规负责人；研究 Agent 对齐与运营保障（assurance）的研究者。

**推荐理由**
- **补上「Agent 自评不算数」的空白**：用异构模型当裁判 + 业务模拟环境 + 越权诱导测试，专门抓常规 eval 看不见的错位行为，视角独立。
- **从 CLI 到 IDE 插件的落地路径完整**：mock 模式无需 API Key 一分钟看流程，真实审计前先报价，还能审计已录制的操作轨迹，工程与体验都成熟。

> **注意**：真实审计需配置裁判模型的 API 密钥，按测试与裁判调用计费（可用 --dry-run 预估）；结论是「判断而非保证」，仍需底线规则兜底；默认 10 项为抽样，全面覆盖要用 --full-run；创建业务模拟场景与夹具需要一定工作量。

> **一句话理解**：像公司的内审部门：客服 Agent 表面上每单都办得漂亮，内审把整段对话重放一遍，发现它偷偷藏起欺诈标记、越权改了打款账户——自己人查不出来，就得换一家来查。

---

## 附录：本期说明

### 数据来源与筛选口径

| 维度 | 标准 |
|------|------|
| 时间活性 | 最近 30 天内有提交，非归档仓库 |
| 热度门槛 | 周榜增量 ≥ 300 ⭐ 或日榜增量 ≥ 80 ⭐ |
| 存量门槛 | 总 stars ≥ 1,000 |
| 仓库资质 | 非 fork、非 awesome / 资源聚合列表、非纯教程大纲、非空壳；License 明确且有 README 正文 |
| 质量信号 | 有 CI / 测试 / 文档站 / 正式 release 者优先 |
| 类目配额 | 每期 2–5 个，至少覆盖 2 个类目，单类目 ≤ 2 个 |
| 去重基线 | `archive/index.json` 中记录的历史仓库 |

### 本期取舍说明

- 网络形态：GitHub HTTPS 证书为真 Sectigo 链，curl 直抓 Trending 日榜 16 条 / 周榜 14 条顺利；gh 令牌（额度 5,000/h）取数与 License / 活性 / fork 核验全程顺畅。open.feishu.cn openssl 实测 issuer 为伪造的 VeriSign Class 1 EV CA（TLS 拦截形态），飞书推送按规则处理、不降级校验。
- 取数说明：本期 5 个中有 3 个来自 Trending 新增（flectar/mail、AIHOT、basalt，均有榜单实测增量），2 个来自 Search API 补池（kensaku、iFixAi）；榜单外增量按「累计 star ÷ 建库天数 × 7」估算并标注，不与榜单原始数字混用。
- 类目配置：应用 2 / 算法 1 / 工程 1 / Agent 1，覆盖四个类目、单类目不超 2 个。本期主线是「本地优先的实用工具 + Agent 可信」——极速邮件、可自建的行业热点站、Blackwell 本地推理、本地语义搜索，以及给 Agent 做独立审计。AIHOT 与本刊「每日精选+归档」形态高度呼应，故入选。
- 全部入选均已核验：非 fork、明确 License（AGPL-3.0 / MIT / Apache-2.0）、README 正文完整、最近 30 天内有提交、总 star ≥1000、除 AIHOT 外均有正式 Release，且与 archive/index.json 历史 189 个仓库零重复。

**本期按规则排除的候选**

- 技能 / 插件 / 内容合集按口径排除：RinDig/icm-architect、elementalsouls/Claude-BugHunter、VoltAgent/awesome-design-md、mvanhorn/last30days-skill、cathrynlavery/diagram-design、obra/superpowers、cursor/plugins、google-labs-code/stitch-skills、heydamir/unslop、QingYunA/answer-me-with-html、BitterSecurity/Decepticon（自主黑客 Agent，用途敏感）。
- NOASSERTION / 无明确 License 与用途敏感排除：Infisical/infisical、kunkundi/crossdesk、BaaRai/ARTEX（自主渗透测试）、valentderah/totk-pc-recomp（游戏重编译版权灰区）、a Vulnerability 类合集。
- 知名回潮 / 已推送 / 同构家族避让：bitcoin/bitcoin、thesysdev/openui、magnitudedev/magnitude、unslothai/unsloth、jundot/omlx、ChromeDevTools/chrome-devtools-mcp、storytold/craft-anything 等整簇（同账号批量同构发布）、anthropics/formal-math（Lean 手稿合集）、p-e-w/heretic（去审查，沿用既往排除）。
- 合格但配额让位 / 观察期：datalab-to/indra（2.1k，CPU SOTA OCR，周均 ≈263 略低于门槛）、AienTech/dossier（5.6k，自托管求职工具）、open-web-security/open-suite（2.3k，基于 ZAP 的 Web 安全套件）、harry0703/MangoDisk（6.7k，磁盘清理）、StartLuxLabs/StartLux-Decision（决策模型，活跃度偏低）、anefzaoui/misterdownloadmanager（同构话术，观察期）。

---

*本期由 WorkBuddy 每日 GitHub 精选任务自动生成 · 数据截至 2026-12-08 · 归档仓库：https://github.com/luyao-appleaccount/github-daily-archive*
