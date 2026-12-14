# 每日 GitHub 精选 · 2026-12-14（第 43 期）

> 筛选范围：GitHub Trending（日榜 + 周榜）+ Search API 补充近期 star 增量高、30 天内有提交的细分领域项目
> 本期入选 5 个，覆盖类目：应用项目（2）、算法/模型（1）、工程实践（1）、AI Agent（1）
> 与往期去重：本期仓库均未在往期推送（去重基线 `archive/index.json`）

---

## 速览

| # | 仓库 | 类目 | 语言 | Stars | 近期增量 |
|---|------|------|------|-------|----------|
| 1 | [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | 算法/模型 | Python | 2.0k | 建库 3 天 ≈4,770 周估 |
| 2 | [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 工程实践 | Rust | 40.3k | 日榜 +202 ⭐ |
| 3 | [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk) | 应用项目 | Go | 4.3k | 日榜 +134 ⭐ |
| 4 | [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) | 应用项目 | Rust | 9.2k | 建库 37 天 ≈1,740 周估 |
| 5 | [sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) | AI Agent | TypeScript | 1.0k | 建库 18 天 ≈396 周估 |

---

## 1. ACE Music V1 Flash —— 在本地流式生成一整首带人声的歌

**一句话简介**：输入一句「写一首雨夜开车听的歌」，它边写边播：人声、伴奏、歌词一起生成，还能先出乐谱再照着你改的旋律续写。

**仓库信息**
- 地址：https://github.com/ACE-Music/ACE-Music-V1-Flash
- 类目：算法/模型 ｜ 语言：Python ｜ Stars：2.0k（2043）｜ 近期增量：建库 3 天 ≈4,770 周估
- 协议：代码 Apache-2.0；权重自定义 Community License ｜ 官网 / 文档：官网 acemusic.ai 与项目页提供演示；README 链接 Hugging Face 权重、ModelScope 镜像、安装/CLI/API/架构/复现实验等官方文档；GitHub Releases 已连续发布 v0.1.0–v0.1.2，并有桌面与 C++ 后端打包工作流。

**核心功能**
- **一句话生成完整歌曲**：从描述与可选歌词生成最长 10 分钟、48kHz 立体声歌曲，支持 30 种语言人声或纯音乐，并提供 200 个内置示例。
- **边生成边播放的流式管线**：循环语言模型先写计划与可选 ABC 乐谱，再由 2B DiT 和音频解码器分窗口输出；官方称 RTX 5090 上 4.4 秒首音、3 分 40 秒歌曲约 55 秒完成。
- **可编辑乐谱与翻唱**：支持 ABC 记谱、保留前 30 秒重写后续、导入歌曲进行 cover，并提供桌面端、Web、CLI、后台 HTTP 服务与 Agent skill。
- **多硬件本地推理**：提供 MLX、PyTorch/vLLM 与 C++ 后端，覆盖 Apple Silicon、NVIDIA、AMD、Vulkan 和 CPU，官方最低标注 8GB GPU 显存。

**技术栈**
Qwen3.5 2B 改造的循环 Transformer；DSpark 草稿模型；2B DiT + 卷积音频解码器；MLX / PyTorch / vLLM / C++；FLAC/MP3/WAV；代码 Apache-2.0，模型权重为自定义社区许可。

**适用场景**
独立音乐人快速做 Demo 或寻找旋律灵感；需要本地隐私与离线生成的创作者；研究流式音乐生成、循环 Transformer 与消费级 GPU 推理的团队。

**推荐理由**
- **把「整首可听歌曲」做到消费级硬件**：不是只生成几秒音频或伴奏，而是把人声、歌词、乐谱与流式播放串成完整工作流，8GB 显存门槛对开源音乐模型很有吸引力。
- **基准与复现材料相对透明**：官方公开 WildSongBench、ACE Song Bench 的完整表格、提示词、种子与复现脚本，并明确区分自测、论文数据与托管服务数据，便于交叉核验。

> **注意**：项目仅建库 3 天，2k 星与 ≈4,770 周估属于极早期高速信号，不能等同于长期成熟度；代码为 Apache-2.0，但模型权重使用自定义 Community License，商用前需单独审阅；macOS 安装包尚未签名，官方建议用 xattr 绕过 Gatekeeper；性能与榜单结果主要为作者自测，跨硬件外推需谨慎。

> **一句话理解**：普通文生音乐像点一首歌等后厨做完；ACE Music 是开放式厨房直播——锅一热就先让你听见人声，同时伴奏一段段接上，你还能随时改菜谱。

---

## 2. llmfit —— 一条命令算出你的硬件能跑哪些大模型

**一句话简介**：不知道 24GB 显存到底能塞下哪个模型？llmfit 先读你的 CPU、内存、GPU 和量化格式，再按质量、速度、显存余量给出排名，而不是让你挨个下载试错。

**仓库信息**
- 地址：https://github.com/AlexsJones/llmfit
- 类目：工程实践 ｜ 语言：Rust ｜ Stars：40.3k（40272）｜ 近期增量：日榜 +202 ⭐
- 协议：MIT ｜ 官网 / 文档：README 内含 TUI、CLI、基准、集群、运行时提供商、平台支持、JSON 输出契约等文档目录；llmfit.axjns.dev 提供安装脚本；Crates.io、Homebrew、Scoop、WinGet 与 Docker 均有分发，GitHub Releases 持续发版。

**核心功能**
- **硬件与运行时自动识别**：检测 NVIDIA、AMD、Intel、Apple Silicon、Ascend 等设备，识别 CUDA、Metal、ROCm、SYCL、Vulkan 与 CPU 后端，并汇总多 GPU 显存。
- **模型适配与动态量化**：内置数百个 Hugging Face 模型，结合参数量、MoE 激活参数、上下文长度和 GGUF/AWQ/GPTQ/EXL2 量化，寻找质量最高且放得下的配置。
- **集群规划与并发估算**：可连接 Kubernetes、Ray 或 cluster.toml，针对多节点 GPU 资源排名模型变体，展示张量/流水并行布局与可并发会话数。
- **真实基准反哺估算**：提供 llmfit bench 测量 tok/s 与 TTFT，区分本地实测、社区实测、校准估算和纯公式估算，避免把猜测当真实性能。

**技术栈**
Rust 核心与 TUI；sysinfo、nvidia-smi、rocm-smi 等硬件探测；Hugging Face 模型数据库；JSON REST API；Docker；TUI/CLI/Web 多端；MIT；活跃 CI 与正式 Release。

**适用场景**
准备本地部署 LLM 的个人与团队；需要给客户做硬件选型的解决方案商；管理多 GPU / Kubernetes 推理资源的平台工程师；希望把模型适配查询接入自动化管线的开发者。

**推荐理由**
- **把模型选型从经验猜测变成可解释计算**：不仅回答「能不能跑」，还解释显存利用率、量化降级、MoE 卸载与估算置信度，并允许用真实基准覆盖公式结果。
- **工程完成度高且入口丰富**：TUI、CLI、Web/API、Docker、包管理器与集群模式齐备，正式发版和 CI 活跃，40k 星也说明它击中了真实痛点。

> **注意**：速度本质仍是基于显存带宽、参数量与后端系数的估算，遇到新模型、新量化或特殊内核时可能偏差；集群规划需要正确配置 Kubernetes/Ray 权限与资源信息；推荐排名依赖内置模型库与任务权重，模型库需随版本更新；日榜 +202 是成熟项目回潮，不代表新建项目爆发。

> **一句话理解**：它像买电脑前的「跑分顾问」：先量房间、预算和插座，再告诉你哪张沙发能搬进来、会不会把门堵住，而不是让你把所有家具先买回家试。

---

## 3. LibreDesk —— 单二进制自托管的邮件、在线聊天与 WhatsApp 客服台

**一句话简介**：小团队不想把客户邮件、网站聊天和 WhatsApp 散落在五个地方？LibreDesk 用一个可自托管的共享收件箱统一处理，还自带知识库、AI 草稿和 SLA。

**仓库信息**
- 地址：https://github.com/abhinavxd/libredesk
- 类目：应用项目 ｜ 语言：Go ｜ Stars：4.3k（4285）｜ 近期增量：日榜 +134 ⭐
- 协议：AGPL-3.0 ｜ 官网 / 文档：官网 libredesk.io 提供产品介绍与在线演示；docs.libredesk.io 覆盖 Docker/二进制/源码安装、加密密钥、反向代理、限流与开发 setup；README 明确技术栈，GitHub Releases 已发布 v2.10.0。

**核心功能**
- **统一共享收件箱**：在同一界面处理邮件、网站实时聊天与 WhatsApp，支持团队、标签、自定义状态、属性、snoozing 与搜索。
- **帮助中心与 AI 助手**：发布多语言知识库；AI 基于知识库回答在线聊天，必要时转人工；Agent copilot 可起草回复、总结对话和检索答案。
- **自动化与 SLA**：用规则自动打标、分配和路由；宏一次执行多个动作；按客服容量自动分单；设置响应目标并提醒即将超时的会话。
- **权限、审计与集成**：提供角色级动作权限、Google/Microsoft/OIDC SSO、活动日志、API 与 webhooks，便于接入既有业务系统。

**技术栈**
Go 后端；Vue.js 3 + Shadcn UI 前端；PostgreSQL ≥13；Redis；单二进制 + Docker Compose；Meta Cloud API；OIDC SSO；AGPL-3.0；活跃 CI 与正式 Release。

**适用场景**
希望客户数据留在自己服务器的中小企业；需要统一处理邮件/聊天/WhatsApp 的客服团队；想替代 Intercom、Zendesk 或 Chatwoot 的自托管用户；需要二次开发客服流程的工程团队。

**推荐理由**
- **部署形态克制，适合中小团队自托管**：核心是单个 Go 二进制，依赖只有 PostgreSQL 与 Redis，Docker Compose 即可起步，比重型微服务客服系统更容易掌控。
- **功能覆盖客服主流程**：共享收件箱、知识库、AI、自动化、SLA、CSAT、SSO 与审计都有，不是只做一个聊天挂件，具备替代 SaaS 的基本盘面。

> **注意**：「单二进制」不等于零依赖：仍需 PostgreSQL、Redis，正式部署建议配置反向代理、备份与上传目录权限；AGPL-3.0 对网络服务与二次分发有较强义务，商用集成需评估合规；WhatsApp 依赖 Meta Cloud API，可能产生第三方费用与政策限制；AI 能力效果取决于所接模型与知识库质量。

> **一句话理解**：它像给客服团队一间合租办公室：邮件、网站聊天和 WhatsApp 都进同一个前台，工单有抽屉、规则有分拣员，AI 是随时能起草但不会越权拍板的助理。

---

## 4. rustyfiles —— Rust 编写的跨平台高速文件管理器

**一句话简介**：文件夹越大越容易卡？rustyfiles 把列目录、缩略图、复制和解压都扔到后台线程，官方自测十万文件约 0.1 秒列出，还支持双栏、标签页和空格预览。

**仓库信息**
- 地址：https://github.com/gelenmedya/rustyfiles
- 类目：应用项目 ｜ 语言：Rust ｜ Stars：9.2k（9202）｜ 近期增量：建库 37 天 ≈1,740 周估
- 协议：MIT ｜ 官网 / 文档：官网 rustyfiles.com 提供功能、性能复现、平台要求与下载安全说明；README 含完整基准方法、版本差异、下载渠道与杀软误报说明；GitHub Releases 持续发布，v1.2.2 已上线，并有 CI、签名测试与 VirusTotal 工作流。

**核心功能**
- **不阻塞 UI 的文件操作**：列表、图标、缩略图、上下文菜单与复制均在独立线程执行；慢速网络盘或超大目录不应拖死窗口。
- **现代双栏工作流**：支持标签页拖出新窗口、双栏、保存会话、批量重命名、撤销、颜色标签、磁盘占用树与 Git 状态列。
- **压缩包即文件夹**：ZIP、7z、RAR、tar、tar.zst、ISO 可直接浏览，部分格式支持在压缩包内编辑；自研 rarchive 引擎负责解压。
- **跨平台与局域网传输**：Windows 正式可用，macOS 26 为 beta；Ferry 通过 QUIC + TLS 1.3 在同一网络设备间直连传输文件，无需账号或服务器。

**技术栈**
Rust；GPUI（Zed 同源 UI 框架）；Windows API / macOS AppKit；自研 rarchive；NTFS Change Journal；QUIC + TLS 1.3；MIT；GitHub Actions 与正式 Release。

**适用场景**
经常处理十万级文件、大型项目目录或慢速 NAS 的重度用户；希望替代 Windows 资源管理器的开发者与创作者；需要在 macOS/Windows 间做局域网传输的小团队。

**推荐理由**
- **性能优化有可复现的方法论**：README 不只放一个夸张数字，而是列出硬件、版本、缓存状态、运行次数、内存占用和测试脚本，并鼓励用户内置复测。
- **细节完成度高于普通「换皮」工具**：双栏、撤销、压缩包内编辑、Quick Look 式预览、Ferry 局域网传输与下载安全提示组成完整日常体验，MIT 也降低二次集成门槛。

> **注意**：建库仅 37 天，≈1,740 周估为总星除以天数口径，并非榜单实测；Windows 安装包尚未代码签名，可能触发 SmartScreen 或杀软误报，只能从官方 Releases、官网、Scoop/winget 或 SourceForge 下载；macOS 仍为 beta 且部分功能仅 Windows；项目长期由单人维护，功能承诺与 issue 响应需观察。

> **一句话理解**：普通文件管理器像超市只有一个收银台，遇到十万件商品就排长队；rustyfiles 把开箱、扫码、搬运都分给并行工位，你只面对一个始终能点的界面。

---

## 5. Clara —— 用仓库里的 Markdown 看板管理人类与编码 Agent 的协作

**一句话简介**：Agent 可以自己领工单、开分支、写代码，但不能自己点「完成」——Clara 把任务、检查、评审和项目记忆都放进仓库的 Markdown 文件，让人类保留最终审批权。

**仓库信息**
- 地址：https://github.com/sherwinvishesh/clara
- 类目：AI Agent ｜ 语言：TypeScript ｜ Stars：1.0k（1018）｜ 近期增量：建库 18 天 ≈396 周估
- 协议：Apache-2.0 ｜ 官网 / 文档：官网 sherwinvishesh.github.io/clara 提供交互演示；文档站覆盖 GETTING-STARTED、CLI、MCP、CONCEPTS、安全模型、架构与基准；npm 包名为 clara-ipm，GitHub Releases 已发布 v1.1.0，并有 CI、CodeQL、Pages 与 Release 工作流。

**核心功能**
- **仓库即看板**：整个 .clara/ 目录就是项目板：每张工单一个 Markdown 文件，配置、依赖、优先级、验收标准与追加式活动日志都随 Git 版本化，无数据库、无账号、无遥测。
- **Agent 安全领任务**：提供 19 个 MCP 工具，Agent 可领取 Ready 工单、读取上下文、阻塞提问和提交；但状态机禁止 Agent 把自己工单移到 done、改评审人或信任任意命令。
- **独立工作树与人工审批**：每个 Agent 在自己的 git worktree 开发，提交时必须通过看板配置的检查；默认由人评审并合并，也可配置另一 Agent 或自动门禁。
- **项目第二大脑**：自动把会话摘要、计划、站会、复盘与代码文件连接成知识图；后续 Agent 先读相关笔记，避免重复解释，所有内容仍是可审查的本地 Markdown。

**技术栈**
TypeScript / Node.js 22+；Markdown + JSONL + Git；MCP（19 工具）；CLI / REST / TypeScript SDK；本地 Web 看板；git worktree；npm clara-ipm；Apache-2.0；CI、CodeQL 与 Pages。

**适用场景**
已经使用 Claude Code、Codex、Cursor 等编码 Agent 的小团队；希望任务与代码同仓版本化、数据留在本地的开发者；需要人类审批、检查门禁与项目记忆的 Agent 工作流。

**推荐理由**
- **把 Agent 权限边界做进状态机**：不是只写一句「请人工 review」，而是用稳定错误码限制状态流转、领取、审批与命令信任，人类保留最终 done 权限，工程上更可执行。
- **本地优先且开放接入**：看板、日志、知识库都是普通文件，Git 即备份与协作；CLI、Web、MCP、REST、SDK 共用一套规则，便于嵌入既有开发流程。

> **注意**：建库仅 18 天，≈396 周估为总星除以天数口径，尚未经过长期项目验证；npm 包名是 clara-ipm，未安装时需用 npx clara-ipm，因为 npx clara 会指向同名占用包；网页看板默认只监听 127.0.0.1，远程团队需自行解决 Git 同步或托管；检查命令需要人工 trust，门禁配置错误仍可能漏检。

> **一句话理解**：Clara 像工厂里的取号与质检系统：Agent 能刷卡领活、进独立工位、提交零件，但「合格入库」必须由质检员或明确门禁点头，所有交接单还都锁在同一个版本化档案柜里。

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

- 取数说明：Trending 日榜 12 条、周榜 19 条；llmfit（日榜 +202）与 LibreDesk（日榜 +134）来自榜单实测增量，ACE Music、rustyfiles、Clara 来自 Search API 补池，按「总 star ÷ 建库日历天数 × 7」估算并明确标注「周估」。
- 类目配置：应用 2 / 算法模型 1 / 工程 1 / Agent 1，覆盖四个类目且单类目不超过 2 个。本期主线是「本地 AI 的最后一公里」——先选模型、再生成音乐、改善桌面工作流，最后让人类与多个编码 Agent 在同一条看板流水线上安全协作。
- 全部入选均核验：总 stars ≥1000、最近 30 天内有提交、非 fork、License 明确、README 正文完整，并与 archive/index.json 历史 209 个仓库零重复；五个项目均有正式 Release 或持续发版，CI 活跃。
- 数据质量提醒：ACE Music 建库仅 3 天、rustyfiles 37 天，热度信号强但长期维护与兼容性仍需观察；Reef 官方已披露架构重构期部分示例可能失败，均在卡片注意事项中明确提示。

**本期按规则排除的候选**

- License 缺失 / NOASSERTION 排除：mksglu/context-mode（日榜 +1,059、周榜 +3,596）、NousResearch/hermes-agent（日榜 +576）、Infisical/infisical（周榜 +1,735）等继续按既有口径排除，不为高星破例。
- 技能 / 插件 / 资源聚合 / 教程合集排除：DietrichGebert/ponytail（日榜 +1,316）、cloudflare/security-audit-skill（日榜 +820）、RinDig/icm-architect（周榜 +5,251）、VoltAgent/awesome-design-md（周榜 +4,664）、tt-a1i/archify（周榜 +5,253）等。
- 用途敏感 / 合规灰区排除：KeygraphHQ/shannon（日榜 +83，自主渗透测试）、BitterSecurity/Decepticon（周榜 +3,924，自主红队）、twobirdsfly/Hentai-Park（成人内容聚合）、PurpleDoubleD/locally-uncensored（去审查本地生成）。
- 已推送回潮 / 同仓库去重：koala73/worldmonitor、langbot-app/LangBot、thesysdev/openui、jesdga95/basalt、andrewyng/openworker、jundot/omlx、jackwener/OpenCLI、ruvnet/ruflo、mvanhorn/last30days-skill、kunkundi/crossdesk、Human-Agent-Society/reef（第 37 期）等；hindsightai/hindsight 为第 1 期 vectorize-io/hindsight 的组织迁移同仓库，继续排除。
- 合格但让位 / 观察期：Koimsurai/Arke（12.7k，Rust+GPUI 文件管理器，与 rustyfiles 同类且应用配额已满）、google/anneal（4.6k，Rust 形式化验证，alpha 阶段）、HKUDS/Game-Anything（7.1k，建库 8 天，方向与 Agent 类目重叠）、garrytan/gstack（143.9k，主体为 slash-command 技能与 hook 工具包，按技能分发口径排除）、storytold 整族新仓（同质化重写家族，延续排除）。

---

*本期由 WorkBuddy 每日 GitHub 精选任务自动生成 · 数据截至 2026-12-14 · 归档仓库：https://github.com/luyao-appleaccount/github-daily-archive*
