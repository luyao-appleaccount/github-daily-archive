# 每日 GitHub 精选 · 2026-12-04（第 37 期）

> 筛选范围：GitHub Trending（日榜 + 周榜）+ Search API 补充近期 star 增量高、30 天内有提交的细分领域项目
> 本期入选 5 个，覆盖类目：应用项目（1）、工程实践（2）、AI Agent（2）
> 与往期去重：本期仓库均未在往期推送（去重基线 `archive/index.json`）

---

## 速览

| # | 仓库 | 类目 | 语言 | Stars | 近期增量 |
|---|------|------|------|-------|----------|
| 1 | [govijr/terminal-mac](https://github.com/govijr/terminal-mac) | 应用项目 | Swift | 3.0k | 周均 ≈690 ⭐（建库 31 天，上期遗留兑现） |
| 2 | [anomalyco/rune](https://github.com/anomalyco/rune) | 工程实践 | Rust | 9.4k | 周均 ≈1,530 ⭐（建库 43 天，Search 补池） |
| 3 | [shader-effects-inc/shaders](https://github.com/shader-effects-inc/shaders) | 工程实践 | TypeScript | 6.1k | 周均 ≈650 ⭐（建库 66 天，连续多期顺延后入选） |
| 4 | [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork) | AI Agent | JavaScript | 9.8k | 周均 ≈1,910 ⭐（建库 36 天，Trending #1） |
| 5 | [goodnight000/api-anything](https://github.com/goodnight000/api-anything) | AI Agent | TypeScript | 4.2k | 周均 ≈430 ⭐（建库 68 天，Search 补池） |

---

## 1. terminal-mac —— 在终端里给 Agent 开一台独立的 macOS 虚拟机

**一句话简介**：让 computer-use Agent 操作真机，等于把管理员权限交给一段会自我迭代的代码。terminal-mac 用 Apple Virtualization 起一台真 macOS 客户机，把「能点」和「你的电脑」彻底分开。

**仓库信息**
- 地址：https://github.com/govijr/terminal-mac
- 类目：应用项目 ｜ 语言：Swift ｜ Stars：3.0k（3043）｜ 近期增量：周均 ≈690 ⭐（建库 31 天，上期遗留兑现）
- 协议：MIT ｜ 官网 / 文档：README 含安装 / Agent 接入 / 客机一次性配置全流程；v0.2.0-6 Release（自签名，无公证）；MCP 工具 + Claude Code 插件市场一键安装

**核心功能**
- **真 macOS 客户机，不是截图模拟**：Apple Virtualization 运行完整 macOS 系统，客机有自己的 App、文件、账号与权限；内置 helper 装在客机内部捕获屏幕、注入输入，宿主机不需要任何隐私授权。
- **终端即屏幕，流式显示**：用 Kitty / iTerm2 的图形协议把客机画面流式渲染进终端，Agent 命令走同一 helper，不移动物理 Mac 的指针、不改剪贴板；不支持的终端自动回落到独立桌面窗口。
- **MCP + Skill 双通道接入**：提供 screenshot / click / drag / scroll / type / key / status 七个 MCP 工具和一份 observe → act → verify 循环的 skill；Claude Code 一条 /plugin install 即装，Cursor、Codex、Windsurf 等粘贴配置即可。
- **多虚拟机与自动化就绪**：terminal-mac up work 可开多台客机，--no-view 等到 Agent 就绪后返回 JSON，--plan 可预演安装步骤；镜像缓存复用，已装好的 VM 不会被重复安装。

**技术栈**
Swift + Apple Virtualization Framework；客机内 helper 负责屏幕捕获与输入注入，终端侧用 Kitty/iTerm2 graphics protocol 流式渲染；MIT；仅支持 Apple Silicon + macOS 14+，v0.2.0-6。

**适用场景**
要让 Agent 批量操作 GUI 又不敢给真机权限的开发者；需要可复现、可随时丢弃的 macOS 测试环境的 QA / 自动化工程师；研究 computer-use Agent 安全隔离方案的团队。

**推荐理由**
- **把「隔离」做成默认架构而不是选项**：工具只能驱动客机 helper，物理宿主天然不可达——权限边界写在架构里，比靠 prompt 约束的方案可靠一个量级。
- **安装与授权全流程有人引导**：从下载 Apple 官方恢复镜像到客机内点两次授权按钮，全部有 guided flow，不是丢一个脚本让你自己猜。

> **注意**：early release candidate：Release 未做 Apple 公证；客机的 macOS 安装与账号创建仍需人工完成（未实现 macOS 27 的自动开通 API）；VM 会持续占用宿主 CPU / 内存 / 磁盘，恢复镜像首次下载较大；仅 Apple Silicon 可用。

> **一句话理解**：像给访客开的独立客房：Agent 在里面怎么折腾都行，你家的主卧（真机指针、剪贴板、已登录会话）它连门都摸不到。

---

## 2. Rune —— 自带 GPU 渲染器的 Rust 原生 UI 框架，为 Agent 而生

**一句话简介**：多数 UI 框架把「让 Agent 写界面」当成外围话题，Rune 反着来：每个应用都能无头渲染成 PNG、导出元素树、接受脚本输入，让写 UI 的 Agent 自己检查自己的作品。

**仓库信息**
- 地址：https://github.com/anomalyco/rune
- 类目：工程实践 ｜ 语言：Rust ｜ Stars：9.4k（9428）｜ 近期增量：周均 ≈1,530 ⭐（建库 43 天，Search 补池）
- 协议：MIT ｜ 官网 / 文档：crates/rune 内嵌文档 + 组件画廊（anoma.ly/rune/components）+ examples 索引 + CHANGELOG；rune-cli 提供 new/dev/check/doctor；无正式 Release（pre-release，需 pin dev rev）

**核心功能**
- **全栈自研，不套系统控件**：自带渲染器（wgpu）、文本引擎（parley）、布局与 spring 动画系统，一套代码跑 macOS / Windows / Linux / iOS / Web；演示应用里有代码编辑器、diff 视图等真实组件。
- **Headless 自查闭环**：应用可无头运行：渲染 PNG、dump 元素树、脚本化输入驱动，Agent 写完 UI 能「看到」渲染结果并自查，不需要人截图反馈。
- **rune-cli 工具链完整**：rune new 脚手架、rune dev 受保护的热重载循环、rune check / doctor 环境体检；crate pin 由脚本自动校验，避免依赖漂移。
- **Agent 优先的开发流程**：官方明确「不收 PR」：让 Agent 开 issue，维护方的 Agent 通常快速响应——整个仓库本身就是 Agent 驱动开发的一次公开实验。

**技术栈**
Rust + wgpu（渲染）+ parley（文本）+ 自研布局 / spring 动画；通过 [patch.crates-io] 锁 dev rev 分发，crates.io 有 rune-ui 快照；MIT；支持 MSVC 与 GNU 工具链（GNU 需额外装 dlltool）。

**适用场景**
想要一套真正跨五平台、渲染性能可控的 Rust 桌面 / 移动 UI 的团队；研究「Agent 写 UI → 自查 → 迭代」闭环的 AI 工具开发者；需要一个能被程序化验证的 GUI 测试底座。

**推荐理由**
- **为 Agent 自查 UI 提供了原生协议**：「渲染 PNG + 元素树 + 脚本输入」三件套把 GUI 测试从盲猜变成可断言，这是其他 Rust UI 框架（egui / iced / slint）都没有的一等能力。
- **增速与工程质量罕见地同时在线**：建库 43 天 9.4k star 且每天仍在密集提交；examples / docs / CLI / 组件画廊齐全，pre-release 但基础设施感已经成型。

> **注意**：pre-release：必须 pin dev rev 并带一整块 [patch.crates-io]，版本管理成本高于常规 crate；无正式 Release 与稳定性承诺；Windows GNU 工具链要额外配 MinGW binutils；不接受 PR 的协作模式对贡献者是明显的门槛。

> **一句话理解**：别的 UI 框架是给人用的画板，Rune 是给机器人用的画板：画完它能自己把画举起来看一眼像不像样，再决定要不要重画。

---

## 3. Shaders —— WebGPU 特效组件库 + 让 Agent 帮你设计特效

**一句话简介**：页面上那种流光渐变、光标拖尾效果，前端通常要啃 WGSL 代码才能做。Shaders 把它们做成 <Shader> 组件层层叠加，还能让 Agent 在可视化画布上帮你调。

**仓库信息**
- 地址：https://github.com/shader-effects-inc/shaders
- 类目：工程实践 ｜ 语言：TypeScript ｜ Stars：6.1k（6123）｜ 近期增量：周均 ≈650 ⭐（建库 66 天，连续多期顺延后入选）
- 协议：MIT ｜ 官网 / 文档：shaders.com 文档站（入门 / MCP 指南 / 组件参考）+ npm 包（月下载可见 badge）+ v5.0.0 Release（2026-11-30）+ 四框架组件示例

**核心功能**
- **四框架同一套组件**：shaders/react、shaders/vue、shaders/svelte、shaders/solid 导出相同的组件与 props，Next.js、Nuxt、Astro 等生态直接可用；无框架场景用 shaders/js 的 createShader。
- **图层式组合模型**：<Shader> 下叠 layer，从上到下 GPU 混合；LinearGradient、CursorTrail 等组件自带可调 props，也能让 Agent 写全新组件并加入场 / 悬停 / 滚动动画。
- **MCP 设计闭环**：npx shaders mcp 自动给本机 Agent 挂上 MCP，Agent 在桌面设计器的无限画布上出多版方案并排对比，满意后直接安装为项目源码组件，可继续像普通代码一样编辑。
- **v5.0.0 活跃迭代**：2026-11-30 刚发大版本，npm 徽章显示月下载量可观；MIT 许可，库本体开源。

**技术栈**
WebGPU + WGSL；TypeScript 组件层；桌面设计器（macOS/Windows/Linux）经 MCP 与 Claude Code / Cursor / Codex 等协作；npm 分发；MIT。

**适用场景**
给落地页 / 产品官网加高级视觉效果的 frontend 工程师；想快速做出 hero 背景、定价卡动效而不想碰着色器代码的独立开发者；设计系统里需要统一特效语言的团队。

**推荐理由**
- **把着色器工程化成普通组件**：四框架同一 props、图层式叠加、可导出为源码——把「特效」从一次性 demo 代码变成可维护的依赖。
- **Agent 协作是产品核心而非噱头**：MCP 接入后 Agent 在画布上出方案、装进代码库，形成设计 → 预览 → 落地的完整闭环，与当前 AI 辅助前端的工作流高度契合。

> **注意**：桌面设计器需注册账号登录，功能分 Free / Pro 两档（部分特效或导出能力可能限 Pro）；WebGPU 在旧浏览器 / 部分移动端尚不普及，生产环境需做降级；设计器闭源，开源的是组件库本体。

> **一句话理解**：以前做页面特效像请 CG 美术手绘胶片，现在它给你一盒现成滤镜，还能让 AI 帮你调参数，调好直接打包成你家项目里的一个普通标签。

---

## 4. SoduWork —— 多 harness 交叉评审的 AI 团队工作引擎

**一句话简介**：聊天机器人聊完就散了，工作得有人验收。SoduWork 把「AI 干活」做成工单流：验收标准先行、异构模型互查、最后必须由提需求的人签字，交付才算数。

**仓库信息**
- 地址：https://github.com/mdiri-ai/SoduWork
- 类目：AI Agent ｜ 语言：JavaScript ｜ Stars：9.8k（9827）｜ 近期增量：周均 ≈1,910 ⭐（建库 36 天，Trending #1）
- 协议：MIT ｜ 官网 / 文档：中英双语 README + 中文文档站（dev.soduwork.ai）+ 官网 + Live demo + Discord；v1.13.21 Release 持续滚动；macOS / Linux / Windows 三平台启动脚本

**核心功能**
- **异构 harness 交叉评审**：让 Pi 干活、OpenCode（不同底层模型）对照验收标准评审，不通过就带着理由打回重做；同一个人既当运动员又当裁判的常见漏洞被结构性堵住。
- **请求制协作，人签收闭环**：提需求 → AI 起草验收标准 → 指派给自己或同事 → 对方的 Agent 完成并评审 → 人最终签收；每个请求可见谁做了什么，聊天记录里「说好做但没做」的糊账无处遁形。
- **经验沉淀为可共享插件**：把跑通的一次协作保存成插件，评审后全团队可用、按需授权、可随时撤销；个人 know-how 变成组织资产而不是散落在聊天记录里。
- **治理与成本内建**：角色、用量、成本与审计日志齐全，全自托管；智能调度按步骤选 harness，例行步骤走便宜或本地模型，关键环节才上强模型。

**技术栈**
Python 3.12 + Node.js 22 双运行时；桌面端 Electron（client/build 目录结构）+ Web；适配 Pi、OpenCode、DeepSeek Harness、Qwen Code、Kimi Code、Codex Harness、Codex 等主流 harness；MIT；v1.13.21。

**适用场景**
想让多个 AI 编码 Agent 在真实团队流程里干活（而不是各用各的）的工程团队；需要审计与权限管控才能上 Agent 的中大型组织；想把「AI 帮我做的事」沉淀成团队标准流程的个人。

**推荐理由**
- **把 Agent 协作从「聊天」升级为「工单 + 验收」**：验收标准先行、交叉评审、人签收三道闸，直指当前 AI 干活「看起来完成了」的核心痛点。
- **harness 无关的中立平台**：不绑定单一 Agent 产品，主流编码 harness 都能接入——在 harness 快速换代的环境里，押注平台比押注单个 harness 更抗风险。

> **注意**：public beta 阶段，接口与流程可能变动；交叉评审意味着 token 成本翻倍（干活 + 评审各一遍）；自托管需要自己维护 Python/Node 环境与数据备份；Trending #1 带来的热度与长期维护质量尚需时间验证。

> **一句话理解**：把 AI 从「随叫随到的外包」变成公司里的正式员工：有工单、有验收标准、有代码评审、有签字盖章，而不是聊完一句「辛苦了」就当交付了。

---

## 5. api-anything —— 把没有 API 的网站变成 Agent 能调的 API

**一句话简介**：浏览器 Agent 每次都要打开网页、截图、点击，又慢又贵。api-anything 让一个 Agent 学一遍站点请求，把「打开网站」降级成一次纯 HTTP 调用，所有 Agent 共享成果。

**仓库信息**
- 地址：https://github.com/goodnight000/api-anything
- 类目：AI Agent ｜ 语言：TypeScript ｜ Stars：4.2k（4219）｜ 近期增量：周均 ≈430 ⭐（建库 68 天，Search 补池）
- 协议：MIT ｜ 官网 / 文档：QUICKSTART / REFERENCE / DESIGN / INSTALL 分册文档 + bench 基准报告 + CI badge + npm 月下载 + glama.ai MCP 评分；v0.6.0 Release（2026-12-03）

**核心功能**
- **三段式降级调用**：tier 1 纯 HTTP（Node fetch）；被网站拦截则 tier 2 在浏览器页面内发请求；读操作最后兜底 tier 3 跑完整页面读响应。每个结果都带 class、retry 与 nextCall 提示。
- **学习不靠 LLM，零 token**：无头浏览器用两个示例输入对比出「什么变了」→ 变的部分成为参数，其余字节级保留，cookie 变引用——参数识别是确定性的，不用模型猜。
- **自修复目录**：响应不符合预期时先试目录里的更新版本，不行就重新学习，修复后的操作只有回放成功才会保存；共享目录让一个 Agent 学会、所有 Agent 免费用。
- **基准结果可复现**：同 Agent 对比：Google Flights 单日期 12.9s → 8.4s、五日期 41.6s → 21.1s、Netflix 三集 22.3s → 9.6s；首次 CLI 读取含启动仅 227ms，限流识别 14ms。

**技术栈**
TypeScript + Node ≥22.13；Playwright 类无头浏览器做学习与降级层；MCP server + CLI + TS host API 三种接入，setup 一条命令适配 Claude Code / Codex / Cursor / Gemini CLI / VS Code；npm 分发；MIT；v0.6.0。

**适用场景**
给 Agent 接入 Goodreads、IKEA、航班查询等「只有网页没有 API」的数据源；需要批量、高频读取网页数据的自动化脚本；想把浏览器 Agent 的耗时和 token 成本压下来的团队。

**推荐理由**
- **确定性学习替代 LLM 猜测**：「对比两次输入找变化」的做法让站点适配零 token、结果可复现，比让模型每次现场理解网页便宜且稳定得多。
- **诚实到罕见的基准文化**：README 明确标注哪次跑数是最佳案例而非中位数、哪些是 localhost fixture，附复现脚本与原始结果——营销与工程边界清晰。

> **注意**：只做读操作，写操作（下单、发帖）不在支持范围；tier 2/3 仍需本地浏览器；网站改版或强反爬（Reddit 实测 blocked）时学习与修复可能失败；共享目录依赖第三方 Worker 服务，企业内网敏感场景建议 --local-only。

> **一句话理解**：浏览器 Agent 像每次都派实习生亲自跑一趟银行柜台，api-anything 是让实习生第一次跑熟后写下一张填单说明书，之后谁要用传真一张表就行。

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

- 本期网络形态：GitHub HTTPS 正常（真 Sectigo 证书，gh api 授权额度 4,976/h，取数与核验全程顺畅）；open.feishu.cn openssl 实测 issuer 为 SANGFOR-AC（中间证书替换）→ 飞书推送按规则跳过，未降级校验。
- Trending 日榜 16 条 / 周榜 16 条，可用新增为零（全部为已推送回潮、技能 / 插件合集或知名项目），连续多期如此。5 个入选全部来自 Search API 补池（created:>2026-09-01 / >2026-10-20 stars:>800、topic:llm-inference / agent-framework / rust / cli / machine-learning / speech-recognition / ocr / quantization / diffusion / fine-tuning / robotics 等 10+ 组查询），榜单外增量均为「累计 star ÷ 建库天数 × 7」估算口径，已在卡片逐条标注。
- 类目配置：应用 1 / 工程 2 / Agent 2，覆盖三类目、单类目不超 2 个。算法/模型类目连续多期空缺：本期扫描 topic:diffusion / fine-tuning / quantization / ocr / speech-recognition 与 created:>2026-09-15 stars:>3000 等 10+ 组查询，唯一接近的候选（Junchao-cs/SolarWM 897 星、huawei-csl/MACaQ 414 星）均低于总 star ≥1000 门槛，宁缺勿滥。
- 兑现遗留优先项：shader-effects-inc/shaders（连续多期顺延的 WebGPU 组件库）、govijr/terminal-mac（上期应用类目配额让位）。mdiri-ai/SoduWork 建库 36 天即 9.8k star 且为 Trending #1，是本期增速最高的新面孔；anomalyco/rune「headless 渲染自查 + 不收 PR 的 Agent 驱动开发」与 SoduWork / api-anything 一起构成本期「Agent 时代基础设施」的完整切面。

**本期按规则排除的候选**

- Trending 回潮 / 技能合集，按口径排除：elementalsouls/Claude-BugHunter、obra/superpowers、cursor/plugins、cathrynlavery/diagram-design、mvanhorn/last30days-skill、google-labs-code/stitch-skills、mjmirza/app-store-compliance、obsidianmd/obsidian-skills、tradermonty/claude-trading-skills、kajisho5/ffmpeg-skill、heydamir/unslop（Claude skill）、wheresryan22/anatomy（agent skill）、janestreet/agent_skills、patch-gg/pixelfx（244 个特效规则包，实质内容分发）
- 知名回潮避让：firecrawl/firecrawl、nginx/nginx、openvinotoolkit/openvino、jingyaogong/minimind、dream-num/univer、alibaba/open-code-review、ChromeDevTools/chrome-devtools-mcp、ag-ui-protocol/ag-ui、meta/astryx、we-promise/sure、pookjw/HermesEnabler、backnotprop/plannotator、n8n-io/nod、HKUDS/CLI-Anything、Tracer-Cloud/opensre、toeverything/AFFiNE（NOASSERTION）
- License / 活性 / 用途口径排除：Gathin23/cleanyourtv、lemomo-ai/lemo-opuscar、Minireel/HGhub、anhao/ai-pose-gallery-zh、thtbee/nectarlink、shinyobjectz/raea（NOASSERTION）；Zagitta/gpu-unlock（无 License）；wheresryan22/anatomy（最后提交 2026-10-18 超 30 天）；havenicec/google-qr-sms-helper（最后提交 10-28 超 30 天）；google-research/harness2（README 无描述且 11-02 后未提交）；Wangdev0/ebti（建库仅 4 天 + 加密行情口径，观察期）；valentderah/totk-pc-recomp / seedds/nxnative / zortos293/Lichii（游戏重编译 / 模拟灰区）；Lee-xeo/Claude-Cage / huami1314/GestaltX / unclebob/ub-mode（沿用既往排除）；JuneYaooo/rea-video（与已推送 morluto/rea 同族）；storytold 整族延续

---

*本期由 WorkBuddy 每日 GitHub 精选任务自动生成 · 数据截至 2026-12-04 · 归档仓库：https://github.com/luyao-appleaccount/github-daily-archive*
