# 每日 GitHub 精选 · 2026-12-09（第 40 期）

> 筛选范围：GitHub Trending（日榜 + 周榜）+ Search API 补充近期 star 增量高、30 天内有提交的细分领域项目
> 本期入选 5 个，覆盖类目：应用项目（1）、算法/模型（1）、工程实践（1）、AI Agent（2）
> 与往期去重：本期仓库均未在往期推送（去重基线 `archive/index.json`）

---

## 速览

| # | 仓库 | 类目 | 语言 | Stars | 近期增量 |
|---|------|------|------|-------|----------|
| 1 | [kunkundi/crossdesk](https://github.com/kunkundi/crossdesk) | 应用项目 | C++ | 12.8k | 周榜 +2,514 ⭐ |
| 2 | [anthropics/formal-math](https://github.com/anthropics/formal-math) | 算法/模型 | Lean | 2.3k | 周榜 +804 ⭐ |
| 3 | [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 工程实践 | JavaScript | 32.8k | 日榜 +575 ⭐ |
| 4 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | AI Agent | Python | 82.4k | 周榜 +3,692 ⭐ |
| 5 | [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | AI Agent | TypeScript | 83.4k | 日榜 +129 ⭐ / 周榜 +3,172 ⭐ |

---

## 1. CrossDesk —— 全平台轻量远程桌面，能把多台电脑汇成一面「桌面墙」

**一句话简介**：TeamViewer 又重又要注册账号？CrossDesk 输 9 位设备号就能连，还能把十几台电脑的画面铺成一面墙一起操作，甚至开放给 AI Agent 远程操控。

**仓库信息**
- 地址：https://github.com/kunkundi/crossdesk
- 类目：应用项目 ｜ 语言：C++ ｜ Stars：12.8k（12784）｜ 近期增量：周榜 +2,514 ⭐
- 协议：GPL-3.0 ｜ 官网 / 文档：官网 crossdesk.cn、Web 客户端 web.crossdesk.cn、GitHub Releases 提供各平台安装包；README 含中/英/日/俄四语，另有用户指南与 FAQ 文档站。

**核心功能**
- **全平台互联**：从电脑、浏览器或原生 iOS/Android 客户端控制 Windows/macOS/Linux 桌面，鸿蒙 PC 与手机客户端开发中；浏览器打开即用，无需安装。
- **DeskHub 桌面墙**：多设备实时预览、分组、放大操控、组播输入（一次操作投给多台）与批量文件分发，把「一个人管一堆机器」变成可视化工作台。
- **Agent / MCP 接入**：通过本地 MCP 服务授权 Agent 观察并操作远端电脑，带实时监控、人工随时接管、多会话、剪贴板与文件工具。
- **自建与直连**：基于自研 MiniRTC，支持 P2P 直连、TURN 中继、SRTP 媒体加密、局域网直连 IP、自托管部署、Windows 登录前远程与 Linux 无头运行。

**技术栈**
C++ 核心 + 自研 MiniRTC 实时通信；Xmake 构建；客户端覆盖桌面/移动/Web/CLI；GPL-3.0；配 npm 包 @chunkdash/crossdesk-cli，GitHub Actions 持续构建。

**适用场景**
需要远程管理多台异构电脑的个人与小团队；想要自托管、数据不出内网的企业；希望给 AI Agent 一台可真实操作的远程桌面做自动化/运维的场景。

**推荐理由**
- **把「桌面墙」做进远程桌面**：DeskHub 的多设备同屏 + 组播输入 + 批量分发，是同类远程工具少见的「一对多」能力，运维和教学场景尤其实用。
- **自托管 + Agent 双开源组合**：P2P 直连、SRTP 加密、可自建服务器保证可控性，再叠加 MCP 让 Agent 接管，正好踩中当下「给 Agent 一台电脑」的需求。

> **注意**：GPL-3.0 有强传染性，商业闭源集成需谨慎评估；鸿蒙客户端仍在开发中；项目虽 2023 年建库但近期才爆发式增长，快速迭代期建议锁定 Release 版本而非开发分支；MCP 授权 Agent 控机务必限制信任设备与权限。

> **一句话理解**：把 TeamViewer 想成「一次连一台的远程遥控」；CrossDesk 除了遥控，还给你一面监控墙，能同时看管十几台电脑、一键群发操作，还能把遥控器交给 AI Agent。

---

## 2. formal-math —— Anthropic 用 Lean 4 机器校验的前沿数学证明集

**一句话简介**：AI 说自己证明了数学难题，怎么验真假？这个项目把证明写成 Lean 代码交给机器逐行检查——连一个 `sorry`（跳过的证明步骤）都不许藏。

**仓库信息**
- 地址：https://github.com/anthropics/formal-math
- 类目：算法/模型 ｜ 语言：Lean ｜ Stars：2.3k（2323）｜ 近期增量：周榜 +804 ⭐
- 协议：Apache-2.0 ｜ 官网 / 文档：README 以表格列出各子项目命题与 Lean/Mathlib 版本；每个子目录是自带工具链锁定的独立 Lake 项目，含 README 与构建说明；配套 Palomar 提交模板与 CI 校验流程。

**核心功能**
- **前沿命题机器校验**：涵盖黎曼 zeta 函数零点分布、3SUM/APSP 复杂度、反驳指数时间假设、VP≠VNP、格密码量子算法、希尔伯特空间不变子空间问题等重磅结果。
- **逐项独立复核**：CI 用工具链匹配的 lean4export、独立 nanoda 内核与 landrun 沙箱交叉验证；禁止在可信语句文件之外出现 `sorry`，全过才算通过。
- **标准化提交结构**：每个子项目遵循 Palomar 模板（Challenge.lean / Solution.lean / comparator.json / formalization.yaml），锁定 Lean 与 Mathlib 版本，可复现构建。
- **增量 CI 与人工兜底**：PR 只校验改动的子项目并复用上次构建缓存；特殊项目可设 MANUAL_ONLY 由人工触发，全量校验走 workflow_dispatch。

**技术栈**
Lean 4 + Mathlib；Lake 构建与 lean-toolchain 版本锁定；GitHub Actions CI；独立 nanoda 内核 + landrun 沙箱 + Palomar comparator 复核；Apache-2.0。

**适用场景**
关注 AI 能否做严肃数学研究的研究者；想学习形式化验证与 Lean 工程实践的人；需要可复现、可机器检查的数学证明审稿/教学场景。

**推荐理由**
- **给「AI 证明数学」提供了可信标尺**：不是发一篇论文自说自话，而是把证明交给独立内核逐行验、沙箱复核，正好回应了「AI 数学成果怎么验真」的核心质疑。
- **顶级机构背书的高质量范本**：Anthropic 出品、命题均为近年顶会/arXiv 前沿结果，是学习 Lean 形式化与 AI+数学结合的一手资料。

> **注意**：这是形式化手稿/证明合集，不是可直接调用的通用算法库，工程开发者难以直接复用代码；部分子项目（如 lattices/）暂未提交 Palomar、仅手动校验；证明依赖特定 Lean/Mathlib 版本，环境重建门槛较高；2297 星但受众窄，属「信号强、场景专」的精选。

> **一句话理解**：普通论文像一篇作文，老师说「看着挺对」；这个项目像把作文改成程序交给阅卷机器逐行跑——藏一个没证的空步骤（`sorry`）都会被当场抓出来。

---

## 3. OpenCLI —— 把任意网站变命令行，让 Agent 操控你已登录的 Chrome

**一句话简介**：让 Agent 操作网页，要么导出 cookie 走无头浏览器，要么塞进一堆大模型 token。OpenCLI 直接借用你登录好的 Chrome——不动 cookie，也不花钱调模型。

**仓库信息**
- 地址：https://github.com/jackwener/OpenCLI
- 类目：工程实践 ｜ 语言：JavaScript ｜ Stars：32.8k（32797）｜ 近期增量：日榜 +575 ⭐
- 协议：Apache-2.0 ｜ 官网 / 文档：官网 opencli.info 含对比页、用例与 llms.txt；README 有中文版与 agent-browser 迁移指南；npm 包 @jackwener/opencli、Chrome Web Store 扩展、内置 170+ 站点适配器清单。

**核心功能**
- **一座接口通吃三种自动化**：内置适配器直连 B站/知乎/小红书/Reddit/X 等站点；让 Agent 用 opencli browser 原语操作任意页面；或写新适配器并自带校验工具。
- **借壳已登录浏览器**：通过本地扩展复用你真实登录态的 Chrome，零 cookie 导出、零内置 LLM token 开销；命令默认输出 JSON，失败带错误码与修复提示，日志走 stderr。
- **对 Agent 友好的命令契约**：产出统一的 `{ok, data}` / `{ok, error}` 结构，跟随模式用 JSON Lines，天然适配 Claude Code、Cursor 等 Agent 调用与自动化编排。
- **成熟的生态位**：定位 agent-browser 替代品，提供对比页、迁移指南、llms.txt 与适配器作者技能包，npm 一键安装。

**技术栈**
JavaScript/Node.js + Chrome 扩展；npm 分发（@jackwener/opencli）；内置 170+ 站点适配器；JSON/JSON Lines 输出契约；Apache-2.0。

**适用场景**
需要让 AI Agent 稳定操作真实网站（尤其需登录态）的开发者；不想支付大模型视觉/推理 token 的批量自动化；想为某个站点快速写结构化抓取/操作适配器的团队。

**推荐理由**
- **用「借登录态」绕开两大痛点**：零 cookie 导出降低封号与安全风险，零内置大模型调用把成本压到近乎为零，是 browser-use 之外的一条务实路线。
- **从工具到生态的完成度高**：170+ 适配器、JSON 契约、对比页/迁移指南/llms.txt 齐备，对 Agent 集成与二次开发都很友好。

> **注意**：依赖本机安装 Chrome 与配套扩展，运维有前置成本；内置适配器覆盖的站点毕竟有限，长尾站点要自己写；借真实登录态操作需遵守目标网站服务条款，高频自动化仍有账号风控风险；star 增长极快但建库仅 9 个月，注意版本迭代。

> **一句话理解**：别的网页自动化像自己重新开一台没有登录的浏览器、还得请大模型边看边点；OpenCLI 像直接借用你已经登录好的浏览器窗口，脚本地点哪就点哪，不花钱也不折腾 cookie。

---

## 4. last30days —— 按真实点赞/金额打分、而非编辑推荐的 Agent 社交搜索

**一句话简介**：想知道某个话题最近到底火不火？它不看你写了什么，而看几十万人用点赞、观看和真金白银投了什么票——把全网信号汇成一份带热度标签的简报。

**仓库信息**
- 地址：https://github.com/mvanhorn/last30days-skill
- 类目：AI Agent ｜ 语言：Python ｜ Stars：82.4k（82425）｜ 近期增量：周榜 +3,692 ⭐
- 协议：MIT ｜ 官网 / 文档：README 有 12 种语言（含简体中文）；运行时规范在 skills/last30days/SKILL.md；配置与信源要求见 CONFIGURATION.md；提供 validate CI、preflight 预检脚本与多宿主安装指南。

**核心功能**
- **按真实互动打分**：Reddit 赞数、X 点赞、YouTube 字幕、TikTok 互动、Polymarket 真金白银赔率多源并行搜索，按人们真实投入的注意力与金钱评分，而非编辑主观筛选。
- **AI 裁判综合成简报**：各平台是各自为政的围墙花园，技能带上你自己的密钥与浏览器会话，把它们一次性搜齐、交叉打分，再让 Agent 裁判归纳成一份可读简报。
- **覆盖广且可扩展**：默认 Reddit/HN/Polymarket/GitHub 开箱即用，设置向导 30 秒解锁 X/YouTube/TikTok/arXiv/Techmeme，另有掘金、V2EX、dev.to、Trustpilot 等可选信源。
- **发现「爆发前」的话题**：discovery 模式扫各板块热门与 X 动态，过滤垃圾后给出 5–10 个按增长速率排序的话题，每条带跨源数据与可直接跟进的命令。

**技术栈**
Python 运行时 + SKILL.md 技能规范；Agent Skills 生态（Claude Code/Codex/Cursor/Copilot/Gemini CLI 等 50+ 宿主）；多源 API 与浏览器会话；MIT；GitHub Actions validate 校验。

**适用场景**
想捕捉行业热点苗头的产品/投研/内容创作者；需要跨社交平台做舆情与口碑调研的团队；希望给自己的 Agent 装一个「搜真实人群信号」技能的开发者。

**推荐理由**
- **换个搜索坐标系**：从「谁写得漂亮」切到「谁真的在用钱和注意力投票」，Polymarket 赔率这类信号是传统搜索根本拿不到的，视角独树一帜。
- **一份技能打通围墙花园**：把十几个互相隔离的平台用一个 Agent 技能串起来并行搜、交叉评分，零配置起步，工程完成度与实用性都高。

> **注意**：本质是 Agent 技能包而非独立应用，需宿主（Claude Code 等）才能跑；许多信源要自带 API 密钥或浏览器登录态，可用范围取决于凭据与显式 opt-in；star 数极高但属现象级爆红项目，长期维护与数据准确性需观察；搜索结果受平台风控与接口变动影响。

> **一句话理解**：普通搜索像问编辑「最近什么值得看」；last30days 像站在广场上看几十万人用点赞和钱包投票——谁真的在关注、谁在下注，一眼看清，再让助理写成一份简报。

---

## 5. Ruflo —— 给 Claude Code / Codex 套上「100+ Agent 编排」的元框架

**一句话简介**：模型负责写，框架负责给它工具、记忆、循环和队伍。Ruflo 就是那层「harness」——一句话就能拉起一支 Agent 团队去审代码、写测试。

**仓库信息**
- 地址：https://github.com/ruvnet/ruflo
- 类目：AI Agent ｜ 语言：TypeScript ｜ Stars：83.4k（83434）｜ 近期增量：日榜 +129 ⭐ / 周榜 +3,172 ⭐
- 协议：MIT ｜ 官网 / 文档：文档站 cognitum.one 含交互 Demo；README 534 行附大量指南（MetaHarness/Mission Control/Phone connector 等）；npm 包 ruflo，支持一行安装与交互式向导，插件体系各有独立 README。

**核心功能**
- **Agent = 模型 + 框架**：定位是 Claude Code/Codex 外的执行层：加 100+ 专职 Agent（编码/测试/安全/文档/架构）、协调 swarm、自学习记忆与跨机联邦通信，让 Agent 从「能跑」到「会协作」。
- **群体协作与持久记忆**：支持层次/网格/自适应拓扑与共识机制；HNSW 索引 AgentDB 向量记忆（官方实测 N=20k 约快 1.9 倍、recall@10≈0.99），跨会话存取。
- **Mission Control 可视化**：本地控制台看概览、swarm 视图与任务，支持手机连接器、实时监控、人工接管、审计快照与 `ruflo eject` 导出独立工具包。
- **企业级安全护栏**：AIDefence、输入校验、CVE 修复、路径穿越防护与零信任联邦；MetaHarness 能给 Agent 配置打分（1–100）、扫工具配置隐患、追踪改动回归。

**技术栈**
TypeScript + Node.js；npm 分发（ruflo）；MCP Server 接入 Claude Code/Codex；插件体系（swarm/agentdb/rag-memory/intelligence/security-audit 等）；HNSW 向量检索；MIT。

**适用场景**
想让多个编码 Agent 分工协作的团队；需要给 Agent 加持久记忆、任务编排与审计能力的重度用户；关注 Agent 安全配置与企业级护栏的场景。

**推荐理由**
- **把「单兵 Agent」升级成「成建制团队」**：swarm 拓扑 + 持久记忆 + 联邦通信 + Mission Control，覆盖多 Agent 协作的完整链路，视野比单纯提示词工程大一个量级。
- **自带审计与安全护栏**：MetaHarness 打分、配置扫描、回归追踪与零信任联邦，是把 Agent 用在严肃工程场景时少见的「先审计再上线」思路。

> **注意**：框架重、概念多（swarm/harness/插件/联邦），上手曲线陡，官方也强调需按审计与文档逐步配置；一行安装脚本仅 POSIX shell，Windows 需另follow；星数与下载量增长极快且带较强商业化（ruOS 桌面/云），评估时留意社区数据安全与长期开源承诺；性能数字来自自测，务必自行 benchmark。

> **一句话理解**：单个 AI 编码助手像一个程序员；Ruflo 像给这支队伍配了项目经理（swarm 编排）、共享记忆本（向量库）、监控大屏（Mission Control）和安全员（护栏），让一群 Agent 分工把活干完。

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

- 网络形态：GitHub HTTPS 证书链正常，curl 直抓 Trending 日榜 21 条 / 周榜 15 条顺利，gh 令牌（core 5,000/h、search 30/min）取数与 License / 活性 / fork 核验全程顺畅。open.feishu.cn 探测仍返回 000（TLS 拦截形态），飞书推送按规则处理、绝不降级证书校验。
- 取数说明：本期 4 个来自 Trending 榜单实测增量（crossdesk 周榜 +2,514、formal-math 周榜 +804、OpenCLI 日榜 +575、ruflo 日榜 +129 / 周榜 +3,172），1 个来自 Search API 补池（last30days，周榜 +3,692）；所有仓库均核验最近 30 天内有提交、总 star ≥1000。
- 类目配置：应用 1 / 算法 1 / 工程 1 / Agent 2，覆盖四个类目、单类目不超 2 个。本期主线是「远程桌面 + 机器可校验的数学 + Agent 基础设施」——从可视化远程协作到让 AI 证明可逐行验真，再到给 Agent 装搜索技能与编排框架。
- 全部入选均已核验：非 fork、明确 License（GPL-3.0 / Apache-2.0 / MIT）、README 正文完整、最近 30 天内有提交、总 star ≥1000，且与 archive/index.json 历史仓库零重复。上期因口径排除的 crossdesk / formal-math / last30days / Decepticon 中，前三者本期按同一规则重新评估为合格候选纳入；Decepticon 因用途敏感继续排除。

**本期按规则排除的候选**

- 用途敏感 / 安全攻防工具排除：BitterSecurity/Decepticon（自主红队 Agent）、Ebony-Vinyl/dsh-our-free-model（免密钥套用前沿模型，合规灰区）、valentderah/totk-pc-recomp 一类版权灰区项目。
- License 缺失或 NOASSERTION 排除：Infisical/infisical、superdesigndev/treg；awesome / 资源聚合 / 纯教程大纲排除：VoltAgent/awesome-design-md、WenyuChiou/awesome-agentic-ai-zh、rohitg00/ai-engineering-from-scratch。
- 已推送 / 同构家族避让：chrome-devtools-mcp、thesysdev/openui、magnitudedev/magnitude、unslothai/unsloth、jundot/omlx、andrewyng/openworker、jesdga95/basalt、ifixai-ai/iFixAi、erkamyaman/rust-anything、openai/codex-security 等往期已推或高频同构账号批量项目。
- 活性不足 / 已归档 / 热门回潮：RinDig/icm-architect（10-24 后无提交，超 30 天）、p-e-w/heretic（已归档）、bitcoin/bitcoin、stablyai/orca、zhouxiaoka/autoclip；合格但配额让位：trailhq/Trail-Code、lidge-jun/opencodex、herdrdev/herdr、DietrichGebert/ponytail。

---

*本期由 WorkBuddy 每日 GitHub 精选任务自动生成 · 数据截至 2026-12-09 · 归档仓库：https://github.com/luyao-appleaccount/github-daily-archive*
