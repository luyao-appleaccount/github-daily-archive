# 每日 GitHub 精选 · 2026-12-21（第 50 期）

> 筛选范围：GitHub Trending（日榜 + 周榜）+ Search API 补充近期 star 增量高、30 天内有提交的细分领域项目
> 本期入选 5 个，覆盖类目：应用项目（1）、算法/模型（1）、工程实践（2）、AI Agent（1）
> 与往期去重：本期仓库均未在往期推送（去重基线 `archive/index.json`）

---

## 速览

| # | 仓库 | 类目 | 语言 | Stars | 近期增量 |
|---|------|------|------|-------|----------|
| 1 | [1jehuang/jcode](https://github.com/1jehuang/jcode) | AI Agent | Rust | 23.1k | 日榜 +180 |
| 2 | [rokartur/rscode](https://github.com/rokartur/rscode) | 工程实践 | Rust | 14.2k | 周估 ≈3,821 |
| 3 | [opendataloader-project/opendataloader-pdf](https://github.com/opendataloader-project/opendataloader-pdf) | 工程实践 | Java | 30.7k | 周估 ≈366 |
| 4 | [margbug01/MyDouyin](https://github.com/margbug01/MyDouyin) | 应用项目 | Go | 5.6k | 周估 ≈1,086 |
| 5 | [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) | 算法/模型 | Rust | 1.6k | 周估 ≈739 |

---

## 1. jcode —— Rust 编写的高性能并行编码 Agent 运行框架

**一句话简介**：它像多位厨师共用一口中央灶台：每个 Agent 会话不再各备一套锅碗，多开一个只多占一小块案板，十个会话加起来也就 62MB。

**仓库信息**
- 地址：https://github.com/1jehuang/jcode
- 类目：AI Agent ｜ 语言：Rust ｜ Stars：23.1k（23092）｜ 近期增量：日榜 +180
- 协议：MIT ｜ 官网 / 文档：官方安装脚本 jcode.sh、docs/ 目录下的 Windows / 更新通道 / 视频输入文档，README 附可复现的 Benches 与 OpenCode 对比；30 个正式 release，MIT 许可。

**核心功能**
- **单一共享后台进程并行跑多个 Agent**：jcode 让多个编码智能体会话共用一个后台进程。实测十个 headless 会话总计仅 62.02MB 内存，每增加一个会话的边际成本从 1.41MB 降到 0.67MB。
- **内存与启动速度对标主流工具**：官方 bench 显示首个会话 71.3MB、每个新增会话约 3.3MB；相较 OpenCode 首个会话 637.1MB 优势明显，并公开五个脚本回合的首次输入时延。
- **多模态与多平台支持**：支持把视频片段拖进终端或用 jcode run --video 提问，GPT-6.3 Astra 可按需取帧与音频；macOS / Linux 用 curl 安装、Windows 用 PowerShell，自动识别 x64 与 ARM64。
- **自开发与双更新通道**：提供 stable 与 prerelease 两条更新通道，可在会话内 /update 切换，支持 Self-Dev 让用户基于源码定制；30 个正式 release，非实验性仓库。

**技术栈**
Rust；共享守护进程架构、并行会话调度、递归自开发；MIT；macOS / Linux / Windows 原生安装包，视频输入与 OAuth 多 Provider。

**适用场景**
需要同时跑多个编码 Agent 的重度开发者与团队；关注内存与启动开销、在资源受限机器上跑 Agent 的用户；希望用一套 harness 灵活切换模型 Provider 的工程师；想研究 Agent 运行时优化架构的人。

**推荐理由**
- **把「并行 Agent」的内存账算到极致**：多数编码 Agent 每开一个会话就复制整套运行时，jcode 用共享后台进程把边际内存压到 0.67MB，并用可复现脚本 bench 公开数据，工程可信度高。
- **日榜真实增量 + 完整工程信号**：Trending 日榜 +180 是实测热度，MIT 许可、30 个正式 release、三端安装与文档站齐全，非个人同构玩具项目，为 AI Agent 类目本期唯一日榜实测候选。

> **注意**：MIT 许可；bench 数据为作者 2026-12-20 脚本测试（五个脚本回合、Linux 五轮中位数），与真实模型负载可能有差异；视频 / 多模态能力依赖 OpenAI 或 ChatGPT/Codex 登录；开源仓库近期活跃、非 fork。

> **一句话理解**：它像一个共享厨房的中央备料台：多位厨师（Agent 会话）不再各自备一套锅碗，而是共用同一套灶具，多来一位厨师只多占一小块案板位置。

---

## 2. RSCode —— 用 Rust 从头重写的 Visual Studio Code

**一句话简介**：它像把一座用木头搭的城市（VS Code）按原图纸改用钢结构重盖：街道门牌和店铺招牌都照旧，你能照着老地图找路，但整座城的骨架换成了更硬的材料。

**仓库信息**
- 地址：https://github.com/rokartur/rscode
- 类目：工程实践 ｜ 语言：Rust ｜ Stars：14.2k（14192）｜ 近期增量：周估 ≈3,821
- 协议：Apache-2.0 ｜ 官网 / 文档：README 公开 coverage 徽章与 compatibility ledger（逐部件 gap 与 issue）、release notes；12 个正式 release、GitHub Sponsors 招募测试，Apache-2.0。

**核心功能**
- **真正重写的编辑器内核**：不是套壳或主题，而是用 Rust 重写 VS Code 的编辑器内核，目标是在 macOS / Linux / Windows 上沿用原有 VS Code 设置、快捷键与扩展。
- **可核对的兼容性账本**：README 公开 coverage：442 个部件中 419 个与上游 1:1 匹配、659/683 项工作完成；ledger 逐项追踪 gap 与对应 issue，用户能查到每个未覆盖点。
- **真实用户与持续发布**：首个版本 1.151.0.4 的 GitHub 下载超 2.7 万次（含更新），已有 12 个 release，作者开放 GitHub Sponsors 招募测试与扩展兼容验证。
- **透明的差距清单**：列出 webview、editor/browser 等具体 gap 与 issue 编号，Windows 仍有 1 个工作项未完成，坦承 156 个部件按设计不纳入，口径诚实。

**技术栈**
Rust；VS Code 架构移植、跨平台 GUI、扩展兼容层；Apache-2.0；配套 compatibility ledger、coverage 徽章与 release notes。

**适用场景**
想用 Rust 原生编辑器替代 Electron 版 VS Code 的开发者；需要沿用 VS Code 配置与扩展生态的重度用户；关注大型项目工程化移植的团队；研究编辑器内核与扩展兼容机制的人。

**推荐理由**
- **把「重写 VS Code」做成可核验工程**：同类项目常止步于 demo，RSCode 用公开账本和逐部件 issue 把进度透明化，1:1 匹配 419/442 部件，工程化程度罕见。
- **建库 26 天冲到 1.4 万星**：周均增量约 3,821 为本期最高，反映社区对「非 Electron 高性能 IDE」的真实期待，Apache-2.0 与 12 个 release 提供正式维护信号。

> **注意**：Apache-2.0；截至 12-21 覆盖 419/442 部件、仍有个别 gap 与 1 个 Windows 工作项未完成，156 个部件按设计不纳入；扩展兼容性依赖持续测试，生产环境替换前建议先试跑常用扩展；周均为建库 26 天的累计均摊估算，非近期实测增量。

> **一句话理解**：它像把一座木造城市按原图纸改用钢结构重盖：你能照着老地图找路，但骨架已换成更硬的材料，而且哪条街还没盖好都公开在账本上。

---

## 3. OpenDataLoader PDF —— 为 AI 管道设计的开源 PDF 结构化解析器

**一句话简介**：它像一位耐心的图书管理员：不只把书里文字抄下来，还记下每段话在第几页第几行、属于标题还是表格，让后续引用能精确指回原文出处。

**仓库信息**
- 地址：https://github.com/opendataloader-project/opendataloader-pdf
- 类目：工程实践 ｜ 语言：Java ｜ Stars：30.7k（30710）｜ 近期增量：周估 ≈366
- 协议：Apache-2.0 ｜ 官网 / 文档：官方 opendataloader.org 文档站（Python / Node.js / Java 快速上手）、README 内 extraction benchmarks 与 capability matrix；30 个 release，Apache-2.0。

**核心功能**
- **抽取准确率榜首**：在 200 份真实 PDF（含多栏与学术论文）上综合抽取准确率 0.907、表格准确率 0.928，官方 benchmark 标称第一；输出 Markdown、带坐标框的 JSON 与 HTML。
- **确定性本地模式 + AI 混合模式**：本地模式确定性、0.015 秒/页，无需模型即可输出阅读顺序与版面元素；复杂页面走混合模式，内置 80+ 语言 OCR，可处理 300 DPI+ 的劣质扫描件。
- **为 RAG 与引用溯源设计**：pip 安装三行代码转换，结构化 Markdown 便于分块，JSON 带每个元素的 bounding box 可做来源引用；提供 LangChain 集成。
- **多语言 SDK 与完整文档**：Python、Node.js、Java 三语 SDK，Apache-2.0，官方 opendataloader.org 文档站，30 个 release；支持 Tagged PDF 结构抽取与 AI 安全过滤。

**技术栈**
Java 11+ 内核；Python / Node.js / Java SDK、XY-Cut++ 阅读顺序、版面分析、OCR（80+ 语言）、LangChain 集成；Apache-2.0；文档站 + 30 个 release。

**适用场景**
为 RAG / 知识库做 PDF 摄入的工程师；需要表格、公式、阅读顺序高保真抽取的研究者；处理大量扫描件与多栏论文的数据团队；需要元素级坐标做来源引用的合规场景。

**推荐理由**
- **把 PDF 解析做成可复现的评测**：PDF 抽取长期靠主观感觉比高低，该项目用 200 份真实文档给出可复核分数与命令，且本地模式确定性输出，便于工程落地与回归测试。
- **RAG 时代的刚需底座**：带坐标框的 JSON 与结构化 Markdown 直接对接分块与引用溯源，三语 SDK 与 LangChain 集成齐全，30.7k 星与 30 个 release 说明经过大规模验证。

> **注意**：Apache-2.0；本地模式需 Java 11+，每次 convert() 会启动一个 JVM 进程，批量文件应一次调用以免反复开销；AI 混合模式的准确率与 OCR 依赖外部模型；周均约 366 为建库 587 天的累计均摊估算，非近期实测增量。

> **一句话理解**：它像一位图书管理员：不只抄下书中文字，还记下每段话在第几页第几行、是标题还是表格，让你引用时能精确指回原文出处。

---

## 4. MyDouyin —— Go 打造的十合一原生视频多端客户端

**一句话简介**：它像一个把十几个视频 App 装进同一个超薄机顶盒的整合器：每个频道都还在，但盒子本身不塞浏览器内核那一大坨，直接走电视自带的解码芯片。

**仓库信息**
- 地址：https://github.com/margbug01/MyDouyin
- 类目：应用项目 ｜ 语言：Go ｜ Stars：5.6k（5583）｜ 近期增量：周估 ≈1,086
- 协议：Apache-2.0 ｜ 官网 / 文档：README 含端侧兼容矩阵、内置模式与各端指南（guides/）、Docker 部署文档（deploy/）与官网 mydouyin.pages.dev；30 个 release，Apache-2.0。

**核心功能**
- **十大模式合一的原生窗口**：基于 Go 与 MyGo 构建，一个轻量原生窗口集成抖音、红果短剧、TikTok、哔哩哔哩、YouTube、人人视频、TVBox、番茄小说、聚合直播与喜马拉雅十种模式，按需懒加载。
- **无 Electron、走系统硬解**：不用 Electron、安卓模拟器、FFmpeg 或 Node、yt-dlp，视频直走系统硬件解码管线：Windows 用 Media Foundation 与 D3D11、macOS 用 AVFoundation 零写盘硬解（1080p 约 65MB）。
- **覆盖桌面到客厅全端**：提供 macOS / Windows / Linux 桌面端、Android 手机与 TV（含 5.1 老电视版）、iOS 侧载、Docker Web 与无头伴侣服务；国内平台直连与海外代理自动隔离。
- **插件市场与本地隐私**：内置插件市场按需扩展，所有数据仅存本地、零遥测；README 明确与各平台无官方关联，TV 模式不内置片源、番茄模式只读免费章节。

**技术栈**
Go + MyGo；系统原生硬解（Media Foundation / AVFoundation / GStreamer + VA-API）、WebKitGTK、内置 JRE 21 伴侣服务；Apache-2.0；30 个 release + 官网加速下载。

**适用场景**
想在桌面或电视上看短视频、短剧、直播且嫌网页版卡顿的用户；需要在多设备间共用登录与历史的家庭用户；研究原生 GUI 与系统硬解管线的 Go 开发者；关注 NAS / Docker 部署的玩家。

**推荐理由**
- **用原生硬解换掉 Electron 的臃肿**：坚持不用 Electron 与 FFmpeg，直接接系统解码管线，把 1080p 播放内存压到约 65MB，在同类聚合客户端里工程取向清晰。
- **建库 36 天破 5 千星、全端覆盖**：周均增量约 1,086，Apache-2.0、30 个 release、六端安装包与详尽指南齐备，是本期应用类目里完成度最高的一项。

> **注意**：Apache-2.0；作者明确与抖音 / TikTok / B站 / YouTube 等平台无官方关联，要求仅用个人账号并遵守平台条款，TV 模式不提供片源、番茄模式只读免费章节，自定义书源与插件合法性由用户自负，合规边界需自行评估；周均为建库 36 天累计均摊估算。

> **一句话理解**：它像一个把十几个视频 App 装进同一个超薄机顶盒的整合器：频道都还在，但盒子不塞浏览器内核那一大坨，直接走电视自带的解码芯片。

---

## 5. Ontology Anything —— 把任意数据转成可溯源知识本体的 Rust 微服务

**一句话简介**：它像一位细致的档案摘录员：把信件、表格、录音整理成「谁—做了什么—和谁有关」的关系网，并在每条关系后标注「出自第几份材料的第几行」，让你随时回去核对。

**仓库信息**
- 地址：https://github.com/gogoymh/ontology-anything
- 类目：算法/模型 ｜ 语言：Rust ｜ Stars：1.6k（1583）｜ 近期增量：周估 ≈739
- 协议：Apache-2.0 ｜ 官网 / 文档：README 含可复现 Benchmarks（200 份七语言人工标注文档、评测命令）、Ontology Trilogy 说明与 Quick start；配 Dockerfile、CI、CHANGELOG、CITATION.cff，Apache-2.0。

**核心功能**
- **输入 / 算法 / 输出三段可插拔**：文本、PDF、Office、表格、代码、聊天记录、图片、音频、视频都能输入；内置 17 种抽取策略或换自己的脚本；输出 JSON、JSON-LD、Turtle、Neo4j、GraphML、Mermaid 与 MCP 记录。
- **优先零模型调用、逐事实溯源**：能解析的部分（如日历、vCard、代码）用确定性方式读取、零模型调用，其余才交给 LLM；只保留原文支持的事实，每个事实都带来源行号。
- **七语言人工标注评测**：在 200 份七语言人工标注文档上，英文实体 F1 0.889（基线 0.711）、关系 F1 0.620（基线 0.256），2,757 个事实中 0 个无源；评测命令与缓存关闭设置公开可复核。
- **三部曲首篇与 Agent 记忆定位**：是 Ontology Trilogy 的第一部，输出的属性图交给第二部做 Lean 校验、第三部做 MCP 存储；抽取出的知识图谱可作 Agent memory 与 RAG 的接地上下文。

**技术栈**
Rust 无状态微服务；17 种内置抽取策略、schema-grounded 实体与关系、provenance 溯源、JSON-LD / Turtle / Neo4j 输出；Apache-2.0；Dockerfile + CI + CHANGELOG + CITATION。

**适用场景**
为 Agent 构建可查询、可引用的长期记忆的知识工程团队；需要把多格式企业文档统一成知识图谱的团队；做 RAG 接地上下文与事实溯源的研究者；重视「每个结论都能指回原文」的合规场景。

**推荐理由**
- **把「幻觉」问题用溯源硬约束住**：只保留原文支持的事实、逐条给出行号，并在 2,757 个事实里做到 0 无源，用可复核评测替代口号，直击 RAG 与 Agent 记忆的可信度痛点。
- **三段解耦的工程设计**：输入、算法、输出彼此独立可换，一条命令或端点就能跑完整个抽取链，Apache-2.0 与文档、CI、每日提交齐备，15 天冲到 1.6k 星，周均约 739。

> **注意**：Apache-2.0；建库仅 15 天、目前 1 个 release，API 与策略可能快速演进；关系抽取 F1 0.620 仍明显低于实体抽取，复杂关系需人工校验；零模型调用依赖输入格式可确定性解析，非结构化内容仍需 LLM；周均为建库 15 天累计均摊估算。

> **一句话理解**：它像一位细致的档案摘录员：把信件、表格、录音整理成「谁做了什么」的关系网，并在每条关系后标注「出自第几份材料的第几行」，让你随时能核对。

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

- 取数说明：Trending 日榜 14 条、周榜 15 条，但可用新增有限——多为已推送回潮（GNM / anarlog / ds4 / Argus / LangBot / libredesk / magnitude / orca / immich）、技能合集（cinetic / agentic-awesome-skills / gemini-skills / mattpocock/skills）、用途敏感（Decepticon / Hentai-Park / OpenHack）、NOASSERTION（context-mode / openai/plugins）与不达标（knolo-core 856 星、harness2 与 Kronos 超 30 天）。本期仅 1 个来自 Trending 实测增量（jcode 日 +180），4 个来自 Search API 补池（rscode、opendataloader-pdf、MyDouyin、ontology-anything），增量按『总 star ÷ 建库日历天数 × 7』估算并标注『周估』。
- 类目配置：应用 1 / 算法模型 1 / 工程 2 / Agent 1，覆盖 4 个类目且单类目不超过 2 个。本期主线『把根基做扎实』——并行 Agent 的运行时效率、编辑器的 Rust 重写、PDF 的 AI 结构化、短视频的原生客户端、知识本体的可溯源抽取。
- 5 个入选均核验：总 stars ≥1000、最近 30 天内有提交、非 fork、License 明确、README 正文完整，与 archive/index.json 历史 242 个仓库零重复（本期第 50 期）。均有文档站 / CI / 正式 release 等多项质量信号。

**本期按规则排除的候选**

- 技能 / 插件 / 资源聚合 / 教程合集排除：Leonxlnx/cinetic（日榜 +1,369，自述 motion design skill）、sickn33/agentic-awesome-skills（日榜 +613）、google-gemini/gemini-skills（周榜 +2,090）、mattpocock/skills（周榜 +7,773）、shanraisshan/claude-code-best-practice（周榜 +4,495）、storytold 整族（craft-anything / pdfcraft / filmcraft / lightcraft / photocraft）。
- License 缺失 / NOASSERTION 排除：openai/plugins（NULL，周榜 +3,746）、mksglu/context-mode（周榜 +4,725）、Gathin23/cleanyourtv（★65.7k）、Minireel/HGhub（★15.1k）、Tencent/WePocketModel（★1.3k）、simplexai-labs/linger、Zagitta/gpu-unlock（NULL）。
- 用途敏感 / 版权灰区排除：BitterSecurity/Decepticon（周榜 +9,491，自主渗透）、twobirdsfly/Hentai-Park（周榜 +10,070，成人内容）、openhackai/OpenHack（日榜 +511，渗透测试框架）、skuza-oss/vodka（Xbox 兼容层 GTA 移植版权灰区）、51bodila/all-uncensored-ai、gary23w/f-ck_data_brokers、vAPI-Network/vapi-network。
- 已推送回潮 / 活性不足排除：google/GNM、fastrepl/anarlog、antirez/ds4、immich-app/immich、debpalash/VoiceStudio、Ray-lea/Argus（均往期已推）；google-research/harness2（★31k 但最近提交 11-02 超 30 天、README 无描述）、shiyu-coder/Kronos（最近提交 04-13 超 30 天）、HiveForensics-AI/knolo-core（★856 不达 1000 门槛）。
- 合格但让位：anmolkapil/plexo（6.3k，≈456/周，多网络聚合下载）、grapedjuice/ytm-rs（5.5k，≈509/周，YouTube Music 原生客户端）、nano-muse/nanoMuse（4.7k，≈374/周，个人 Agent）、syv-ai/HyperQwen（2.9k，Qwen 本地推理），工程与 Agent 类目名额已满。

---

*本期由 WorkBuddy 每日 GitHub 精选任务自动生成 · 数据截至 2026-12-21 · 归档仓库：https://github.com/luyao-appleaccount/github-daily-archive*
