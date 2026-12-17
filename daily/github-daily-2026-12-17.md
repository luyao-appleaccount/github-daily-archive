# 每日 GitHub 精选 · 2026-12-17（第 46 期）

> 筛选范围：GitHub Trending（日榜 + 周榜）+ Search API 补充近期 star 增量高、30 天内有提交的细分领域项目
> 本期入选 5 个，覆盖类目：应用项目（1）、算法/模型（1）、工程实践（1）、AI Agent（2）
> 与往期去重：本期仓库均未在往期推送（去重基线 `archive/index.json`）

---

## 速览

| # | 仓库 | 类目 | 语言 | Stars | 近期增量 |
|---|------|------|------|-------|----------|
| 1 | [tiann/iDroid](https://github.com/tiann/iDroid) | 应用项目 | C++ | 14.8k | 建库 8 天 ≈1.3万 周估 |
| 2 | [Gradiated/grad](https://github.com/Gradiated/grad) | 算法/模型 | Python | 1.3k | 建库 21 天 ≈445 周估 |
| 3 | [Zaneris/passenger](https://github.com/Zaneris/passenger) | 工程实践 | C# | 1.9k | 日榜 +523 |
| 4 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | AI Agent | Python | 19.0k | 建库 2 天即 1.9 万星 |
| 5 | [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness) | AI Agent | TypeScript | 18.2k | 建库 62 天 ≈2,058 周估 |

---

## 1. iDroid —— 在安卓 App 里原生跑未修改的 iOS

**一句话简介**：把一台完整的 iOS 塞进安卓手机的一个普通 App 里：不用刷机、不用 root、不靠 CPU 模拟，点开就能进 iOS 主屏，还能跑到 120 帧——听起来像魔法，靠的是替换内核那一层。

**仓库信息**
- 地址：https://github.com/tiann/iDroid
- 类目：应用项目 ｜ 语言：C++ ｜ Stars：14.8k（14789）｜ 近期增量：建库 8 天 ≈1.3万 周估
- 协议：GPL-3.0 ｜ 官网 / 文档：官网 idroid.run 提供交互预览与演示视频；README 详列功能、工作原理、设备要求表与分步上手指南；docs/architecture.md 与 gpu/README.md 给出架构与 GPU 细节；KNOWN-ISSUES.md 列出设备/GPU 兼容性；GitHub Releases 提供 APK 安装包与 beta 预发布，另有 Discussions 社区。

**核心功能**
- **一个普通 App 就是一台 iOS**：不刷机、不 root、不动安卓系统和数据；切走后 iOS 在后台继续跑，强制停止或卸载即干净退出；arm64 原生执行，二次开机一分钟内进主屏。
- **只换内核，不做 CPU 模拟**：ikernel 通过 seccomp 拦截 iOS 的全部系统调用并答复（BSD 调用、Mach IPC、IOKit 等）；每个 iOS 进程是一个 Linux 进程，共享内存交换内核状态；Metal 经 Vulkan 落到手机 GPU，最高 120 FPS，无兼容 GPU 时可退回 CPU 渲染但很慢。
- **触摸、声音、网络与侧载都齐了**：全屏触控与边缘手势、音量键、扬声器音频、上网共享安卓网络而内部服务仅限 loopback；可分享 .ipa/.tipa 安装未加密构建，安卓文件夹也能在 iOS 文件 App 里浏览（实验性）。

**技术栈**
C++ 为核心；ikernel 替代 XNU 内核（seccomp 拦截系统调用）；reims-vgpu 与 metal2vulkan 把 Metal 转到 Vulkan；需 arm64 + LSE、Linux 4.19+（启用 PAC 时 5.13+）、6GB 内存（推荐 8GB）、50GB 存储、Android 11+ 与受支持 GPU；固件运行时从 Apple 服务器下载；GPL-3.0。

**适用场景**
想在安卓机上体验 iOS 原生速度又不愿刷机的开发者与极客；研究内核兼容层、系统调用翻译与 GPU 转译的操作系统爱好者；需要在同一台设备上对比两套移动生态的 App 开发者；关注掌上虚拟化与异构执行的爱好者。

**推荐理由**
- **系统级工程，思路干净利落**：安卓与 iPhone 同为 arm64，作者只替换内核那一层：用 ikernel 顶替 XNU、Metal 转 Vulkan，避免指令翻译带来的性能损耗，思路比全模拟优雅得多，架构文档详实可查。
- **话题性与完成度兼具**：从设备自检、固件断点下载到 120 帧渲染、后台运行、IPA 侧载，链条完整；官网、Releases、beta 通道与 KNOWN-ISSUES 齐备，14.8k 星是榜单级热度。

> **注意**：GPL-3.0；建库仅 8 天、属极早期项目，README 明确标注 Work in progress、功能残缺；不含任何 Apple 软件，固件从 Apple 服务器下载，其许可证合规性由使用者自行判断；要求 6GB 内存、50GB 存储与受支持 GPU，无兼容 GPU 只能退回很慢的 CPU 渲染；App Store 下载的正版应用为加密 IPA，无法在此运行。

> **一句话理解**：它像给安卓手机装了一个『iOS 转接器』：手机还是那台手机、硬件还是那些硬件，只是把 iOS 要与硬件对话的那层『翻译官』换成了自制的 ikernel，于是原本只属于 iPhone 的系统就能在这台安卓机里开机运行。

---

## 2. grad —— 把生产 trace 变成任务专用小模型的后训练栈

**一句话简介**：大模型太贵太慢？grad 让你把线上真实 trace 喂进去，花几美分训一个只干一件事的小模型——路由、安全分类、决策、嵌入都行，成本能低上百倍。

**仓库信息**
- 地址：https://github.com/Gradiated/grad
- 类目：算法/模型 ｜ 语言：Python ｜ Stars：1.3k（1334）｜ 近期增量：建库 21 天 ≈445 周估
- 协议：MIT ｜ 官网 / 文档：官网 gradiated.com/docs/training 为完整文档站；README 覆盖安装、登录、导入数据集、成本预估、训练、部署与下载四语言 SDK 示例；提供 Recipes、交互式训练器与 RL、自托管 Postgres+S3 章节；GitHub Actions CI 与 Codecov 覆盖率徽章、Discord 社区齐备。

**核心功能**
- **用生产 trace 训练任务专用小模型**：100M–27B 参数的小模型在合适上下文上训练，效果可超前沿模型，而成本与延迟常低 100–1000 倍；面向模型路由、安全分类器、决策模型与嵌入等高频场景。
- **从 CLI 到部署一条命令串起来**：grad login / datasets import / train --plan / deploy 串起全流程；--plan 先给出学习率、数据量与预估费用，--max-cost-usd 设定预算上限，支持 SFT 等 recipe 与实时 loss 曲线。
- **数据自持、模型自有**：可从 Langfuse、Braintrust、PostHog 等导入数据；既可在本地 grad local、也可在 Kubernetes 自托管（Postgres + S3），或用其托管服务；训练产物 LoRA 权重可下载，用 vLLM/SGLang 自行部署。
- **四语言 SDK 与 CI 集成**：提供 Python、TypeScript、Go、Rust SDK，可在 CI 中自动化训练或后台跑任务；CLI 与 API 均可用于程序化流程。

**技术栈**
Python 为核心 CLI；支持 0.8B–27B 开源模型（示例 Qwen3.5-0.8B）与 LoRA 微调；SFT 等后训练 recipe；本地 / Kubernetes 自托管（Postgres + S3）；四语言 SDK（Python/TS/Go/Rust）；产物可用 vLLM、SGLang 部署；GitHub Actions + Codecov；MIT。

**适用场景**
被前沿模型 API 成本或延迟卡住的团队；想用线上 trace 沉淀专用小模型做路由、安全分类、决策或嵌入的工程师；需要在自有数据与环境内完成后训练、重视数据不出域的团队；希望在 CI 中自动化训练流程的平台工程。

**推荐理由**
- **抓住真实的成本痛点**：把『训练一个小模型替代昂贵大模型』这件大事做成 CLI：先 --plan 报账、再设 --max-cost-usd 上限、训练看实时 loss、一键部署或下载权重，门槛压到几美分一次。
- **工程化与可迁移性都到位**：CI/覆盖率、文档站、四语言 SDK、自托管 Postgres+S3、vLLM/SGLang 权重互通齐备，MIT 授权，数据留在自己手里，避开单一托管平台绑定。

> **注意**：MIT；项目为 Beta，README 明示 API、CLI 参数与 recipe 可能在版本间变动；建库 21 天、热度早期，需评估长期维护；训练示例虽便宜，但真实大规模数据成本需自行 --plan 预估；托管服务为商业选项，自托管需自行运维 Postgres/S3 与 K8s。

> **一句话理解**：它像一家『小模型速成班』：你把线上真实问答记录当教材交进去，它挑一个合适的基础模型、算好学费（几美分）、短训几轮毕业，毕业后这个『专才』只干一件事——比如判断该不该转给大模型，便宜又快。

---

## 3. Passenger —— 把付费级调试做进免费开源 C# IDE

**一句话简介**：给 C#/.NET 开发者一份免费的 IDE：断点处能往回倒带看刚才发生了什么，改代码即时生效，还自带性能剖析和数据库工作台——这些以前只在付费 IDE 里才有。

**仓库信息**
- 地址：https://github.com/Zaneris/passenger
- 类目：工程实践 ｜ 语言：C# ｜ Stars：1.9k（1913）｜ 近期增量：日榜 +523
- 协议：MIT ｜ 官网 / 文档：官网 passenger-ide.net 提供下载与特性介绍；README 覆盖从 back-in-time 调试、热重载、剖析、数据库工作台到 XAML 设计与多服务调试的完整能力；docs/release-notes/ 记录版本更新，CONTRIBUTING.md 与十多种语言说明齐备。

**核心功能**
- **能倒带的调试器**：每个被调试程序边跑边记录，从任意断点（含未捕获异常）往回单步，逐行看到当时的值与调用；支持热重载、Smart Step Into、快照点、反编译库与多程序同时调试。
- **剖析、数据库与设计器一条龙**：CPU 与内存剖析含调用树、火焰图与堆快照对比；DB Deck 支持 SQLite/PostgreSQL/SQL Server/MySQL/MongoDB/Redis 等并基于实时 schema 补全、单事务编辑；WinForms 设计器与 Avalonia/WPF/MAUI 的 XAML 实时预览与热重载。
- **把整套能力开放给 Agent**：Claude Code、Codex、Copilot、Antigravity 等 MCP Agent 可通过它构建、测试、调试与剖析，并试用做出来的 App 或游戏；基于 .NET 11、可读 C# 15，支持 runtime async 单步。
- **无账号、无遥测、三端可用**：MIT 免费开源，工作与个人项目皆可用，无需账号、许可证密钥或遥测；Windows/macOS/Linux 三端，支持十多种语言。

**技术栈**
C# / .NET 11；Avalonia 跨平台 UI；Roslyn 编辑器与代码分析；自研调试器（含 Hot Reload 与 back-in-time 录制回放）；CPU/内存剖析器；DB Deck 多数据库工作台；WinForms 设计器与 Avalonia/WPF/MAUI XAML 预览；MCP server；MIT。

**适用场景**
嫌付费 IDE 昂贵、想要强调试与剖析能力的 C#/.NET 开发者；需要倒带调试、热重载与多服务（compose/Aspire）联调的后端工程师；希望 Agent 真正能构建与调试 .NET 项目的团队；重视隐私、不要账号与遥测的开发者。

**推荐理由**
- **把付费能力做成开源标配**：回退调试、热重载、火焰图与堆快照对比、数据库工作台、XAML 设计器——这些通常散落在付费 IDE 或插件里的能力被整合进一个 MIT 项目，还不要账号和遥测。
- **为 Agent 时代预留接口**：把整套 IDE 能力通过 MCP 暴露给 Claude Code/Codex 等，让 Agent 不只是写代码，还能真调试、真剖析、真试运行，是工具链里少见的『为 Agent 做减法又留后门』的设计。

> **注意**：MIT；基于 .NET 11 与 C# 15，需较新的运行时环境；日榜 +523 属早期高增长信号，项目仍在快速迭代（release-notes 已到 0.5.7）；Avalonia 版 WinForms 设计器仅限 Windows；Agent 集成依赖外部工具支持 MCP；与已推送的 IDE 类工具定位不同（专注 .NET 调试与剖析），按独立项目纳入。

> **一句话理解**：它像给 C# 程序员一台带『行车记录仪』的 IDE：程序跑到崩溃时，你不用重来一遍去猜哪里出错，而是把时间往回倒，一格一格看每个变量当时到底是什么值——而且改完代码还能不重启直接生效。

---

## 4. Freefall —— 边说边点、可试运行的 macOS 语音屏幕 Agent

**一句话简介**：对着 Mac 说出『找到张三并打开』，光标就自己飘过去点开——freefall 边听边看屏幕边执行，快判断交给小模型，大模型只管规划，还支持本地语音不外传。

**仓库信息**
- 地址：https://github.com/walidboulanouar/freefall
- 类目：AI Agent ｜ 语言：Python ｜ Stars：19.0k（19006）｜ 近期增量：建库 2 天即 1.9 万星
- 协议：MIT ｜ 官网 / 文档：项目网站与 GitHub Releases 提供 macOS DMG、Windows MSI（未签名）与 Linux AppImage；README 详述安装、首次打开、三权限引导、dry run、命令语法、架构图与『哪些数据离开本机』；提供 doctor 自检、--ping 连通测试与本地 Whisper 配置说明。

**核心功能**
- **边说边执行，不必等你说完**：屏幕变化才上传帧（ScreenCaptureKit，降采样带时间戳，支持 Retina/多显示器）；语音部分转写边听边校验，需求一完整就开干；planner 每行写一个命令、写完即执行。
- **任意模型 + 无需模型的高速指令**：一个 vendor:model 字符串即可接 OpenAI、Anthropic、Gemini、OpenRouter、Ollama、LM Studio、vLLM 或任意兼容服务，也可用已登录的 Codex CLI；滚动、切标签、点击、打字、cmd+t 等高频指令约 1 毫秒完成，不调用模型。
- **安全门、试运行与本地语音**：每条命令过安全门（规则、风险、确认）；dry run 只在屏幕上标示将点击何处而绝不点击，Esc 两次或碰鼠标键盘即可暂停/停止；--stt whisper-local 在本地 Whisper 转写，拒绝外部主机、重定向与代理。
- **原生 macOS 体验**：菜单栏 App、按键说话（默认 ⌃Space）、显示将操作位置的屏幕伙伴，四种模式（Dry-run/Background/Drive/Guide）；回复默认写屏、可选朗读且全程本机无需联网。

**技术栈**
Python 大脑 + 原生 macOS App；ScreenCaptureKit 屏幕流；Whisper 本地/云端 STT；planner 与 fast decision 双模型架构（任意 OpenAI 兼容 provider）；安全门 + 执行器驱动鼠标键盘；Make 一键构建 .app；CI 徽章；MIT。

**适用场景**
想用自然语言直接操作 Mac 的效率用户；需要可暂停、可试运行、可审计每一步的安全敏感场景；重视语音数据不出本机、不愿上传屏幕的隐私用户；想把任意模型（含本地模型）接入 GUI Agent 的开发者。

**推荐理由**
- **把『敢不敢点』做成一等公民**：每一步都过安全门，默认 dry run 只标示不点击，Esc 两次即停、碰鼠标即暂停，还明说哪些数据离开本机——在 GUI Agent 普遍让人不放心的当下，这种克制设计很稀缺。
- **架构清爽、适配面广**：屏幕只在变化时上传、快判断交给小模型、大模型只做规划、高频指令零模型调用；无厂商 SDK、适配器都是薄 HTTP 客户端，DMG/MSI/AppImage 多端齐发，19k 星说明共鸣强烈。

> **注意**：MIT；建库仅 2 天、2 天冲到 1.9 万星，属爆发式早期项目，长期维护待观察；macOS 14+ 且仅 Apple 芯片，Intel Mac 不支持，Windows/Linux 仍为预览；DMG 尚未签名、首次打开需手动放行；深度系统控制能力意味着误操作风险，务必先用 dry run 熟悉；依赖外部模型服务时按用量计费。

> **一句话理解**：它像一个坐在你旁边、眼睛盯着屏幕的实习生：你说一句『把这个文件夹改名』，它一边说一边已经把鼠标挪过去准备点了——但动手前会先给你看它打算点哪儿，你说停它就停，甚至连你说的话都可以只在你自己电脑里转成文字。

---

## 5. LearnHarness —— 用知识图谱记住你理解过程的学习 Agent

**一句话简介**：它不只是答题工具：先摸清你哪里真懂、哪里只是眼熟，再一步步讲到『显然成立』，还用一张会生长的知识图谱记住你学过的每个推理链。

**仓库信息**
- 地址：https://github.com/amosblomqvist/learnharness
- 类目：AI Agent ｜ 语言：TypeScript ｜ Stars：18.2k（18219）｜ 近期增量：建库 62 天 ≈2,058 周估
- 协议：AGPL-3.0 ｜ 官网 / 文档：官网 learnharness.ai 提供下载；README 详述 Measure/Plan/Teach/Practice 四步、出声思考、带文件、知识图谱等机制；docs/README.md 为完整文档；GitHub Issues 与 Discord 社区齐备。

**核心功能**
- **先测量，再规划**：教学前先探明你对每个前置知识的理解边界（答案、信心与思考过程），据此画出从当前水平到目标的依赖图；计划可见，理解变化时课程随之调整。
- **逐步讲解 + 变式练习**：每一步都建立在已懂内容上：先预测、再解释、再检验；混淆先在原地修补再往上盖；独立的练习会话用变式题逼你把正确知识主动调出来，题目与提示随推理调整。
- **出声思考与带文件**：思考框让你用自己的话写明推理、不确定与反应，Agent 由此建立精细画像而非只对错记录；桌面端可附 PDF、照片等文件，消息只带路径、Agent 就地读取。
- **跨会话的知识图谱**：所学累积为命题与推理链，知识图谱展示结构并链回来源会话；后续教学读图而非从零开始，练习也从图中取材；可导入笔记，存的是想法与联系而非能力评分。

**技术栈**
TypeScript；桌面 App（learnharness.ai 下载）；Agent 驱动的教学流程；持久知识图谱（命题 + 推理链 + 来源链接）；支持后台检索、可视化讲解、图片标注与交互演示；AGPL-3.0。

**适用场景**
想真正吃透难学科（数学、编程、物理等）的自学者；不满足于『看过就懂』、追求可迁移理解的学习者；需要把已有笔记与 PDF 纳入学习流程的人；教育产品研究者关注 Agent 化个性化教学。

**推荐理由**
- **把『理解』做成可累积的数据结构**：用命题与推理链构成的知识图谱跨会话沉淀，教学读图、练习取材于图，避免每次从零开始；比只记录对错的刷题工具更接近真实学习过程。
- **教学闭环设计严谨**：Measure→Plan→Teach→Practice 四步各有校验，混淆先修补再推进，目标是让结论『显然成立』而非 merely familiar；出声思考与带文件输入补足了上下文。

> **注意**：AGPL-3.0，二次分发需遵守传染性条款；建库 62 天、增长稳健但仍属新项目；重度依赖所接 LLM 的质量与可用性，教学效果的严谨性尚无独立评测背书；知识图谱与视觉功能主要在桌面端，需下载安装；内容以英文交互为主，中文支持需自行验证。

> **一句话理解**：它像一个记得你以前每一步怎么想的私人导师：每次上课先翻你的『理解地图』，找到你只是眼熟其实没懂的那一格，从你已经会的旁边讲起，直到你觉得『这不显然嘛』——下节课它还记得这张地图，不从第一页重讲。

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

- 取数说明：Trending 日榜 12 条、周榜 18 条；passenger 来自日榜实测增量（+523），iDroid、grad、freefall、learnharness 来自 Search API 补池，按「总 star ÷ 建库日历天数 × 7」估算并标注「周估」；freefall 因建库仅 2 天，改用「2 天破 1.9 万星」的绝对增长表述，避免夸张外推。
- 类目配置：应用 1 / 算法模型 1 / 工程 1 / Agent 2，覆盖四个类目且单类目不超过 2 个。本期主线是「把能力交到人手里」——在安卓上原生跑 iOS 的兼容层、把小模型训练压到几美分的中台、把付费级调试做成开源 IDE、可试运行的语音屏幕 Agent，以及会记账理解过程的学习 Agent。
- 全部入选均核验：总 stars ≥1000、最近 30 天内有提交、非 fork、License 明确、README 正文完整，并与 archive/index.json 历史 225 个仓库零重复；五个项目均有官网/文档站或正式 Release，CI 活跃。
- 数据质量提醒：iDroid 建库 8 天、freefall 仅 2 天，热度极高但属爆发式早期项目，长期维护、合规与稳定性风险已在卡片注意事项中明确；grad 21 天、learnharness 62 天、passenger 67 天相对稳健。

**本期按规则排除的候选**

- License 缺失 / NOASSERTION 排除：horizon-rust/horizon（日榜 +1,040，Rust 重写 Minecraft）、openai/plugins（NULL，日榜 +620 / 周榜 +907）、Ebony-Vinyl/dsh-our-free-model（★99k）、NousResearch/hermes-agent（周榜 +4,237）、Minireel/HGhub、xiaoyang111222/cn-math-taxonomy、qwdwqfwq/topconf-paper-figure-gallery 等继续按既有口径排除，不为高星破例。
- 技能 / 插件 / 资源聚合 / 教程合集排除：mattpocock/skills（日榜 +1,313）、shanraisshan/claude-code-best-practice（日榜 +753，教程）、jamwithai/production-agentic-rag-course（教程）、KKKKhazix/khazix-skills（周榜 +1,082）、forcedotcom/sf-skills、RinDig/icm-architect（周榜 +2,534）、janestreet/agent_skills、Jakeschincariol/replica-skill 与 day-trader-skill 等；storytold 整族延续同质化排除。
- 用途敏感 / 合规灰区排除：BitterSecurity/Decepticon（日榜 +2,614 / 周榜 +7,756，自主红队）、twobirdsfly/Hentai-Park（周榜 +12,710，成人内容）、PurpleDoubleD/locally-uncensored（周榜 +3,813）、Lee-xeo/Claude-Cage（VM 隔离规避，观察期）、havenicec/google-qr-sms-helper（超 30 天活性线）、wheresryan22/anatomy 等。
- 已推送回潮 / 同仓库去重：heygen-com/hyperframes（第 10 期，日榜 +2,118）、danieldaeschle/rusty-teams（第 45 期，日榜 +825）、langbot-app/LangBot（第 41 期）、MiniMax-AI/minimax-code（第 42 期）、magnitudedev/magnitude、koala73/worldmonitor（第 42 期）、jesdga95/basalt（第 39 期）、stablyai/orca、Niko1221/Strata、alesha-pro/llm.asm（第 45 期）等；hindsightai/hindsight 为第 1 期 vectorize-io/hindsight 的组织迁移同仓库，继续排除。
- 合格但让位 / 观察期：l0ng-ai/openidea（15.1k，Rust 重写 IDEA）、rokartur/rscode（11.9k，Rust 重写 VS Code）与 kingcharleslzy-ai/dsh-purge（19.3k）因工程/Agent 类目配额已满顺延；seedds/nxnative（17.8k，Switch 游戏跑 iPhone，合规灰区）、wangzan101/Mika（11.5k，已推送）、patch-gg/pixelfx（13k，像素特效包，内容分发口径）等未纳入。

---

*本期由 WorkBuddy 每日 GitHub 精选任务自动生成 · 数据截至 2026-12-17 · 归档仓库：https://github.com/luyao-appleaccount/github-daily-archive*
