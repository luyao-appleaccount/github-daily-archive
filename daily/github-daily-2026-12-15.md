# 每日 GitHub 精选 · 2026-12-15（第 44 期）

> 筛选范围：GitHub Trending（日榜 + 周榜）+ Search API 补充近期 star 增量高、30 天内有提交的细分领域项目
> 本期入选 5 个，覆盖类目：应用项目（2）、算法/模型（1）、工程实践（1）、AI Agent（1）
> 与往期去重：本期仓库均未在往期推送（去重基线 `archive/index.json`）

---

## 速览

| # | 仓库 | 类目 | 语言 | Stars | 近期增量 |
|---|------|------|------|-------|----------|
| 1 | [anefzaoui/misterdownloadmanager](https://github.com/anefzaoui/misterdownloadmanager) | 应用项目 | Rust | 24.5k | 建库 47 天 ≈3,648 周估 |
| 2 | [Koimsurai/Arke](https://github.com/Koimsurai/Arke) | 应用项目 | Rust | 13.9k | 建库 37 天 ≈2,634 周估 |
| 3 | [iamajmeena/neonclipping](https://github.com/iamajmeena/neonclipping) | 算法/模型 | Python | 3.6k | 建库 26 天 ≈970 周估 |
| 4 | [vercel-labs/ui](https://github.com/vercel-labs/ui) | 工程实践 | TypeScript | 9.0k | 建库 50 天 ≈1,265 周估 |
| 5 | [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird) | AI Agent | Python | 11.3k | 周榜 +2,250 ⭐ |

---

## 1. Mister Download Manager —— 纯 Rust 写的跨平台高速下载管理器

**一句话简介**：嫌 IDM 是闭源广告软件？MDM 用纯 Rust 从零重写了一个下载管理器：多线程分段加速、种子、浏览器一键接管，还自带带广告拦截的内置浏览器。

**仓库信息**
- 地址：https://github.com/anefzaoui/misterdownloadmanager
- 类目：应用项目 ｜ 语言：Rust ｜ Stars：24.5k（24499）｜ 近期增量：建库 47 天 ≈3,648 周估
- 协议：GPL-3.0 ｜ 官网 / 文档：官网 misterdownloadmanager.com 提供下载、帮助与新闻；README 含与 IDM 的功能对照、完整基准方法、代码签名策略及各平台安装说明；docs/ 下有浏览器集成、视频抓取、aria2 RPC、命令行与 Android 浏览器等专题文档；Chrome/Firefox 扩展已上架商店，GitHub Releases 持续发版。

**核心功能**
- **多线程分段与断点续传**：把文件切成多段并发下载，掉线后从断点恢复；可为每个站点设定 User-Agent、请求头与连接数，甚至「像浏览器一样连接」绕过限制。
- **种子与浏览器深度集成**：支持 BitTorrent 下载；Firefox/Chrome 扩展把网页下载与视频一键交给 MDM，需要登录的视频复用浏览器 Cookie，并提供视频画质选择器。
- **覆盖桌面与手机的全平台**：Windows 10/11（含 ARM64 与 Win7 SP1）、macOS、主流 Linux 桌面、Android 均可运行；Android 版自带带广告追踪拦截的浏览器。
- **给自动化与 Agent 的入口**：提供命令行、aria2 RPC（供 AriaNg 等工具调用）以及供 Claude、Cursor、VS Code 使用的 MCP server，可把下载纳入工作流。

**技术栈**
Rust stable 1.98+；自研下载引擎；BoringSSL 实现浏览器式连接；Dioxus/自研 GUI；Firefox/Chrome 扩展；内置浏览器复用 Brave 的 adblock-rust；GPL-3.0；活跃 CI 与正式 Release。

**适用场景**
想摆脱 IDM 等闭源下载工具的用户；需要种子、多连接与浏览器接管的重度下载者；希望自托管/脚本化下载任务的开发者；想在 Claude Code 等 Agent 里触发下载的自动化场景。

**推荐理由**
- **真正清白的开源替代品**：作者强调这是 clean-room 实现、非逆向工程，对照商业软件逐项公开差异，GPL-3.0 授权、无广告无遥测，击中了长期被闭源工具占据的痛点。
- **完成度与平台覆盖罕见**：多线程、种子、站点规则、浏览器扩展、跨桌面与 Android、命令行/RPC/MCP 一应俱全，并配齐代码签名、VirusTotal 扫描与多语言文档。

> **注意**：建库仅 47 天，2.4 万星与 ≈3,648 周估属高速早期信号，长期维护待观察；Linux 上浏览器集成受 Flatpak 沙箱限制、Wayland 托盘支持不完整；macOS 与 Windows 安装包策略不同，构建需 Rust 1.98+、CMake 与 libclang；官方基准为其自测，跨网络环境结果可能差异明显；GPL-3.0 对再分发有较强义务。

> **一句话理解**：它像把收费下载软件的生产线整个搬进开源车间：不是拆开旧机器照抄，而是自己重新造了一条——多车道同时装货、断了能接着装，还能让浏览器和 AI 助手直接递单。

---

## 2. Arke —— GPU 渲染、永不卡顿的 Windows 文件管理器

**一句话简介**：文件夹一大资源管理器就转圈？Arke 把列目录、搜索、缩略图全扔到后台线程，边打字边切标签都不卡，还能像 Everything 一样秒搜整个硬盘。

**仓库信息**
- 地址：https://github.com/Koimsurai/Arke
- 类目：应用项目 ｜ 语言：Rust ｜ Stars：13.9k（13932）｜ 近期增量：建库 37 天 ≈2,634 周估
- 协议：AGPL-3.0 ｜ 官网 / 文档：README 覆盖下载、安装、Why Arke、Features、Performance、FAQ、从源码构建与隐私说明；docs/features.md 与 docs/search.md 给出全部功能与类 Everything 的搜索语法；CHANGELOG.md 持续更新，GitHub Releases 提供安装包、便携版、SHA-256 校验与 VirusTotal 扫描，并有 gh attestation 签名验证。

**核心功能**
- **全异步渲染，界面不冻结**：列目录、排序、缩略图、搜索与文件操作都在 UI 线程之外执行；慢速网络盘或超大目录不会拖死窗口。
- **为多文件夹而生的布局**：垂直侧栏标签页、工作区与可同步浏览/对比的双栏视图；Quick Look 按空格预览图片、Raw、PDF、Office、Markdown、代码、压缩包、音视频。
- **毫秒级搜索与远程挂载**：边输入边搜当前文件夹或整机，支持类型/大小/日期过滤与文件内容搜索；可挂 SFTP、WebDAV（实验）以及 zip/7z/tar/RAR 压缩包当目录浏览。
- **键盘优先与无障碍**：所有功能均可键盘触达、快捷键可自定义并适配屏幕阅读器；Linux X11/Wayland 已有预览版，macOS 在规划中。

**技术栈**
Rust + Zed 编辑器的 GPUI UI 框架；GPU 渲染；搜索语法借鉴 Everything，外观借鉴 Files，标签侧栏借鉴 Arc；AGPL-3.0；正式 Release 与代码签名、VirusTotal、gh attestation。

**适用场景**
受够大文件夹卡顿的 Windows 重度用户；依赖双栏对比与批量管理的效率玩家；需要秒级全盘搜索与内容检索的开发者；关注隐私与可验证签名、拒绝遥测的桌面用户。

**推荐理由**
- **把「不卡」当成第一性目标**：从渲染到文件操作全面异步，并用 GPU 绘制，针对超大目录与慢速网络盘等资源管理器常见痛点，性能对比直观。
- **工程细节与可信度到位**：单 exe 便携版、代码签名、SHA-256、VirusTotal 与可验证供应链证明齐备，多语言 README 与清晰 FAQ，完成度远超一般新项目。

> **注意**：主战场仍是 Windows 10/11，Linux 仅为随候选版发布的预览、macOS 尚未支持；AGPL-3.0 仅在分发修改版或通过网络提供服务时触发义务，个人使用无碍；明确不做进程内插件，扩展性依赖外部程序；性能对比多为作者自测；建库 37 天、≈2,634 周估为早期高速信号。

> **一句话理解**：它像给资源管理器换了台发动机和透明地板：所有搬箱子的活都在地下通道完成，你在客厅里翻页、切标签、按空格看内容，界面始终跟手。

---

## 3. NeonClipping —— 本地跑的 9:16 字幕切片引擎

**一句话简介**：把一整场两小时直播丢进去，它先听音频找出最嗨的片段，再用本地小模型打分、写标题和钩子，97 秒后给你能直接发的竖屏字幕短视频。

**仓库信息**
- 地址：https://github.com/iamajmeena/neonclipping
- 类目：算法/模型 ｜ 语言：Python ｜ Stars：3.6k（3605）｜ 近期增量：建库 26 天 ≈970 周估
- 协议：AGPL-3.0 ｜ 官网 / 文档：官网 iamajmeena.github.io/neonclipping 提供 Windows 一键安装；README 详述「如何找到精彩片段」的音频优先流程、11 种布局、字幕样式与实时切片，并附英文/印地语 PDF 指南；提供供 Claude Code、Codex、Cursor 使用的安装提示词；GitHub Actions 在 Windows/macOS/Ubuntu 跑安装脚本与单元测试。

**核心功能**
- **音频优先找精彩片段**：先用音轨/动作能量筛候选，免费读取 YouTube 自带逐词字幕，其他来源回退到本地 Whisper；再由本地 LLM（Ollama）读片段打分、写标题与钩子，并对齐到句子边界。
- **只下载选中的片段**：不下载整段视频，仅按声音匹配下载高光区间并精确裁剪，85 分钟直播官方实测约 97 秒出片、24 小时长视频也能只挑一段。
- **11 种竖屏布局与字幕**：自动识别主播人脸位置，支持画中画、模糊填充、圆形人像等 11 种布局；5 种字幕样式、52 种语言与 Hinglish，支持 SRT/ASS/WebVTT 导入与逐词调整。
- **直播切片与创作者模式**：监听 Twitch/YouTube Live，按弹幕突增（超过 2.5σ 且为基线 2.5 倍）自动切片， clips 从高潮前约 24 秒开始；还能订阅主播、开播即自动产出。

**技术栈**
Python 3.10–3.13；FFmpeg（NVENC/VideoToolbox/x264）；Ollama 本地 LLM 与 faster-whisper；Streamlink 录直播；smart.py 片段打分 + 本地偏好排序器；GitHub Actions 跨三平台测试；AGPL-3.0。

**适用场景**
做短视频/切片的自媒体与主播运营；需要多语言、Hinglish 字幕的创作者；看重隐私与零 API 成本、拒绝云端上传的用户；研究音频优先高光检测与本地偏好排序的开发者。

**推荐理由**
- **算法思路清晰且可解释**：音频优先 + 逐词字幕 + 本地 LLM 打分 + 句子对齐 + 局部片段下载的组合，把「找高光」拆成可核查步骤，还用 8 个以上不同评分样本自适应排序权重，全程不上云。
- **把成本与门槛压到极低**：复用平台免费字幕、本地小模型与可选 GPU 编码，零订阅零 API 费用；一键安装脚本与三平台 CI 让非开发者也能上手。

> **注意**：AGPL-3.0 对网络服务与分发义务较强；最佳效果依赖已安装的 Ollama 本地模型与 NVIDIA GPU，纯 CPU/无 CUDA 时语音识别与编码较慢；官方性能为单机自测、非通用基准；视觉审阅默认关闭、图像描述可能不确定；依赖 YouTube/Twitch 字幕与接口，平台策略变动会影响流程；建库 26 天，热度为早期信号。

> **一句话理解**：它像请了个不睡觉的剪辑师：先用耳朵在两小时录音里圈出笑声和爆点，再让本地小评委给每段打分、起标题，最后只把那几段视频调出来、配好字幕，直接给你能发的竖屏成片。

---

## 4. UI SDK —— 让 Agent 构建和驱动界面的行为库

**一句话简介**：让 AI 写界面最难的是无障碍与交互细节？UI SDK 把键盘导航、焦点恢复、选择、弹层、拖拽和 ARIA 都做成可组合的「行为」，Agent 只需拼装。

**仓库信息**
- 地址：https://github.com/vercel-labs/ui
- 类目：工程实践 ｜ 语言：TypeScript ｜ Stars：9.0k（9039）｜ 近期增量：建库 50 天 ≈1,265 周估
- 协议：Apache-2.0 ｜ 官网 / 文档：独立文档站 ui-sdk.dev/docs 提供完整指南；README 含安装、示例与 agent skill（`npx skills@latest add vercel-labs/ui --skill ui-sdk`）；@ui-sdk/core 与 React/Vue/Svelte/Solid/Web Components/Angular 适配器在 npm 分发，明确列出键盘导航、焦点、选择、弹出层、拖拽与 ARIA 等行为能力。

**核心功能**
- **行为驱动的组件模型**：组件由可组合的 behavior 构成，核心行为（键盘导航、焦点管理、选择、关闭、弹层、拖放及配套 ARIA）都放在 @ui-sdk/core。
- **一套原语，六大框架**：同样的 primitive 与 createParts 可用于 React、Vue、Svelte、Solid、Web Components 与 Angular，切换框架不必重写交互逻辑。
- **面向 Agent 的 skill**：提供 ui-sdk skill，官方直言「你不必学会写这些，你的 Agent 会」，让编码 Agent 直接生成符合无障碍规范的界面。
- **显式状态与插槽契约**：definePrimitive 用 state/api/slots 描述组件，槽位可声明属性、事件、显示条件与焦点恢复，把交互规则收敛成可审查的结构。

**技术栈**
TypeScript；@ui-sdk/core 行为核心；React/Vue/Svelte/Solid/Web/Angular 适配器；npm 分发；配套 agent skill；文档站 ui-sdk.dev；Apache-2.0；目前处于 beta。

**适用场景**
让编码 Agent 批量生成界面的产品团队；需要在多框架间复用无障碍交互逻辑的组件库作者；重视键盘/屏幕阅读器可访问性的前端工程师；探索「Agent 原生 UI」范式的开发者。

**推荐理由**
- **切中 Agent 生成 UI 的真痛点**：把最容易出错的无障碍与交互细节抽象成行为积木，让 Agent 产出可用而非「看着像」的界面，方向新颖且来自 Vercel Labs。
- **框架中立、契约清晰**：一套原语跨六大框架复用，state/api/slots 的显式契约便于审查与生成，Apache-2.0 授权对商用友好。

> **注意**：项目处于 beta，API 可能变动，不宜作为生产稳定依赖；agent skill 的效果取决于所用模型的理解能力；行为库只覆盖交互/无障碍层，视觉样式与业务仍需自行补齐；多框架适配器意味着维护面较大，长期活跃度需观察；建库 50 天、≈1,265 周估为早期信号。

> **一句话理解**：它像给 AI 装修工准备了一套精装五金件：门怎么开、抽屉怎么拉、灯开关在哪、盲文标识贴哪里都做成了标准件，Agent 不用懂电工也能拼出一间好用又合规的房子。

---

## 5. Sellbird —— 住在 Claude/Codex 里的开源获客 Agent

**一句话简介**：不想再为获客 SaaS 按月付费？Sellbird 直接装进你已订阅的 Claude/Codex：找客户、验邮箱、写个性化冷邮件、发信跟回复，发之前还得你点头。

**仓库信息**
- 地址：https://github.com/ethanplusai/sellbird
- 类目：AI Agent ｜ 语言：Python ｜ Stars：11.3k（11299）｜ 近期增量：周榜 +2,250 ⭐
- 协议：AGPL-3.0 ｜ 官网 / 文档：官网 sellbird.ai 与项目页；README 详述 find/verify/write/send/connect 全流程、与 Claude Code/Desktop/Codex 的连接方式、人工审批与自动领航、数据存放位置、从 Harvey 迁移说明；docs/ 下有审批与发送、可送达性与合规、连接等专题；tests.yml 的 CI 状态徽章常驻 README，GitHub Releases 持续发版。

**核心功能**
- **全流程获客自动化**：从产品资料学习定位，找到需要你产品的公司与决策人，验证邮箱，按人写个性化冷邮件序列，在对方工作时间与你的日限额内发送并处理回复。
- **复用订阅、不烧 API**：通过 Claude Code、Codex 等 CLI 在你已有的 Claude Pro/Max 或 ChatGPT 订阅额度上运行，无需 API key、不按 token 计费，并自我限速给你留出额度。
- **住在你的 Agent 里**：一条 sellbird connect 把它接入 Claude Code、Claude Desktop 与 Codex，之后在对话里问「今天有什么要我处理」，它就用卡片回答进展与待批事项。
- **发出前一律人工把关**：所有邮件先进 Outbox 等待批准；发送前由无模型的规则检查拦截未填占位符、禁用词、过长、多余链接与无效地址，自动领航也会扣住可疑邮件，一条命令可立即全停。

**技术栈**
Python 3.11+/3.13；基于 Claude Code CLI 与 Codex CLI 运行；Gmail/Microsoft 365/SMTP 发信；本地 YAML 配置与数据目录；GitHub Actions tests.yml；AGPL-3.0；正式 Release。

**适用场景**
做 B2B 外呼的独立开发者与小团队；已有 Claude/ChatGPT 订阅、想省去额外 API 与 SaaS 费用的用户；需要邮件全程留在本地、发送前人工审核的合规场景；希望 Agent 在聊天里直接汇报与代劳的销售。

**推荐理由**
- **把获客 SaaS 搬回自己的订阅**：用你已有的模型订阅跑完整销售外联闭环，不新增 API 账单，数据留在本地，切入传统外呼工具的高成本痛点。
- **把「人」留在环路里**：默认每封邮件都要人工批准，配合无模型的发送前规则与一键暂停，既享受自动化又控制合规与送达风险，设计克制。

> **注意**：AGPL-3.0 义务较强；冷邮件送达率受发信域名、SPF/DKIM 与目标策略影响，官方专门有 deliverability 文档；依赖 Claude Pro/Max 或带 Codex 的 ChatGPT 订阅及 CLI 登录，浏览器版 Claude/ChatGPT 无法直连本机；自动群发冷邮件需遵守当地反垃圾与隐私法规；周榜 +2,250 为高速增长信号，长期留存与产品成熟度仍待观察。

> **一句话理解**：它像一个自带刹车的销售助理：自己上网找客户、查邮箱、写邮件排好队，但每封信都先放进待签抽屉等你签字才寄出——而且它用的是你早已付费的那辆车，不再单独买票。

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

- 取数说明：Trending 日榜 13 条、周榜 18 条；Sellbird（周榜 +2,250）来自榜单实测增量，Mister Download Manager、Arke、NeonClipping、UI SDK 来自 Search API 补池，按「总 star ÷ 建库日历天数 × 7」估算并明确标注「周估」。
- 类目配置：应用 2 / 算法模型 1 / 工程 1 / Agent 1，覆盖四个类目且单类目不超过 2 个。本期主线是「桌面效率与 Agent 工具链」——从下载、文件管理、视频切片三件日常小事，到 Agent 可拼装的 UI 行为库与住在聊天里的获客 Agent。
- 全部入选均核验：总 stars ≥1000、最近 30 天内有提交、非 fork、License 明确、README 正文完整，并与 archive/index.json 历史 214 个仓库零重复；五个项目均有正式 Release 或持续发版，CI 活跃。
- 数据质量提醒：MDM 建库 47 天、Arke 37 天、NeonClipping 26 天、UI SDK 50 天，热度信号强但长期维护与兼容性仍需观察，均已在卡片注意事项中明确早期项目风险与使用门槛。

**本期按规则排除的候选**

- License 缺失 / NOASSERTION 排除：mksglu/context-mode（日榜 +1,527、周榜 +4,998）、Alishahryar1/free-claude-code（日榜 +496）、horizon-rust/horizon（日榜 +85）、simplexai-labs/linger、Ebony-Vinyl/dsh-our-free-model（★98k）等继续按既有口径排除，不为高星破例。
- 技能 / 插件 / 资源聚合 / 教程合集排除：openai/skills（日榜 +95）、RinDig/icm-architect（周榜 +4,326）、forcedotcom/sf-skills、tt-a1i/archify（周榜 +5,274）、alchaincyf/huashu 系列等；storytold 整族新仓（photocraft/pdfcraft/filmcraft/lightcraft）延续同质化排除。
- 用途敏感 / 合规灰区排除：KeygraphHQ/shannon（日榜 +673，自主渗透测试）、BitterSecurity/Decepticon（周榜 +4,770，自主红队）、twobirdsfly/Hentai-Park（日榜 +3,377，成人内容聚合）、PurpleDoubleD/locally-uncensored（周榜 +3,737，去审查生成）、rehan-remade/universal-modder（游戏修改器）。
- 已推送回潮 / 同仓库去重：heygen-com/hyperframes（第 10 期）、stablyai/orca（第 1 期）、Niko1221/Strata（第 14 期）、xtool-org/xtool（第 14 期）、abhinavxd/libredesk（第 43 期）、AlexsJones/llmfit（第 43 期）、magnitudedev/magnitude、unslothai/unsloth 等；hindsightai/hindsight 为第 1 期 vectorize-io/hindsight 的组织迁移同仓库，继续排除。
- 合格但让位 / 观察期：HKUDS/Game-Anything（7.4k，建库 9 天，AI 教育游戏平台，与 Agent 类目重叠且极早期）、LewisOrton/tailremote（5.2k，C 远程桌面，建库 13 天）、HolyArrs/HolyArrs（3.7k，Go 自托管影音）、qybaihe/bla（8.9k，MIT 蓝队防御 MCP）、AienTech/dossier（6.0k，自托管求职）等因类目配额顺延；Koimsurai/Arke 与第 43 期已推的 rustyfiles 同为 Rust 文件管理器但并非同一仓库，本期按独立项目纳入。

---

*本期由 WorkBuddy 每日 GitHub 精选任务自动生成 · 数据截至 2026-12-15 · 归档仓库：https://github.com/luyao-appleaccount/github-daily-archive*
