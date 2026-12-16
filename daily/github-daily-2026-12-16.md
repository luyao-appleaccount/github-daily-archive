# 每日 GitHub 精选 · 2026-12-16（第 45 期）

> 筛选范围：GitHub Trending（日榜 + 周榜）+ Search API 补充近期 star 增量高、30 天内有提交的细分领域项目
> 本期入选 5 个，覆盖类目：应用项目（1）、算法/模型（1）、工程实践（1）、AI Agent（2）
> 与往期去重：本期仓库均未在往期推送（去重基线 `archive/index.json`）

---

## 速览

| # | 仓库 | 类目 | 语言 | Stars | 近期增量 |
|---|------|------|------|-------|----------|
| 1 | [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) | 应用项目 | Rust | 1.9k | 日榜 +621 |
| 2 | [libracoder/kiri](https://github.com/libracoder/kiri) | 工程实践 | Rust | 18.0k | 建库 44 天 ≈2,871 周估 |
| 3 | [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | 算法/模型 | Assembly | 8.5k | 建库 21 天 ≈2,854 周估 |
| 4 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | AI Agent | Dart | 57.0k | 建库 52 天 ≈7,667 周估 |
| 5 | [elie222/rakazo](https://github.com/elie222/rakazo) | AI Agent | TypeScript | 11.9k | 建库 125 天 ≈668 周估 |

---

## 1. Rusty Teams —— 用 Rust 从零写的原生 Teams 客户端

**一句话简介**：受够 Teams 网页版又慢又占内存？作者用 Rust 和 GPUI 重写了一个原生客户端：聊天、通话、频道全都有，本地缓存秒开，还塞进一个 MCP server 让 AI 帮你读消息、拟回复。

**仓库信息**
- 地址：https://github.com/danieldaeschle/rusty-teams
- 类目：应用项目 ｜ 语言：Rust ｜ Stars：1.9k（1915）｜ 近期增量：日榜 +621
- 协议：MIT ｜ 官网 / 文档：README 覆盖 Install、Features、How it works、Platforms 与 Roadmap；官网有 8 分钟产品演示视频；GitHub Releases 提供三端正式安装包与带日期的 nightly 预发布；ROADMAP.md 列出后续计划，另有 Discord 社区。

**核心功能**
- **从本地缓存秒开，实时同步**：启动先读本地缓存，再通过 Teams 实时 socket 增量同步；无需注册，直接用工号账号登录企业租户。
- **聊天、通话、日历一条龙**：频道帖子、已读回执、正在输入、@提及、GIF 与自适应卡片；1:1 与群_call、入会大厅、屏幕共享、实时字幕与组织者控制；Outlook 日历并可选合并 Google 日历。
- **内置 MCP，Agent 只建议不代发**：本地 MCP server 默认关闭（设置里开启），Agent 读取你授权的聊天并拟好回复或表情，但发送动作永远由你确认；一键适配 Claude Code、Codex CLI、Copilot CLI、VS Code 与 Cursor。
- **密码不落地，桌面体验完整**：微软会话留在登录用的浏览器配置里，Google 刷新令牌进系统钥匙串，客户端从不接触密码；单实例、托盘图标、自动更新与访客租户切换齐备。

**技术栈**
Rust 2024 edition；GPUI（Zed 编辑器同款 UI 框架）；复用 Teams 网页版同一套 Web API；内置本地 MCP server；Windows/macOS/Linux 三端；MIT；GitHub Releases 正式版与 nightly。

**适用场景**
嫌官方 Teams 客户端笨重、追求秒开与低占用的职场用户；想要离线全文检索与 Ctrl+K 快速切换的效率玩家；希望在 Claude Code 等 Agent 里安全接入聊天上下文的开发者；需要访客多租户切换的人。

**推荐理由**
- **把「快」和「不卡」写进架构**：本地缓存起步 + 实时 socket 增量同步 + GPUI 渲染，针对官方客户端最被诟病的启动慢、占用高痛点，体验提升直观。
- **MCP 的克制设计值得称道**：Agent 只读授权内容、只拟草稿、由人按下发送，既接住了 Agent 浪潮又守住隐私边界；加上密码不落地与三端覆盖，完成度远超一般新项目。

> **注意**：非官方项目、与微软无关联，依赖 Teams 网页版私有 Web API，接口变动随时可能失效；建库约 70 天、日榜 +621 属高速早期信号；Windows 自动更新、Linux 需手动选择，macOS 支持仍在推进；MIT 授权宽松。

> **一句话理解**：它像给笨重的官方 Teams 换了一台轻量化发动机：从本地草稿箱瞬间起步、边用边同步，还配了个只读不发送的 AI 实习助理——帮你把回复写好，但按下发送键的永远是你。

---

## 2. Kiri —— 比 Docker Desktop 快 80 倍的轻量容器运行时

**一句话简介**：Docker Desktop 启动慢、闲着还占一大坨内存？Kiri 用 Rust 重写了一个轻量替代品：容器 2.5 毫秒启动、比你熟悉的快 80 倍，闲置 60 秒自动休眠，你原来的 docker 命令照样能用。

**仓库信息**
- 地址：https://github.com/libracoder/kiri
- 类目：工程实践 ｜ 语言：Rust ｜ Stars：18.0k（18048）｜ 近期增量：建库 44 天 ≈2,871 周估
- 协议：Apache-2.0 ｜ 官网 / 文档：官网 runkiri.com 提供下载、文档与 releases；README 详列三端安装（Homebrew / .dmg / .msi / .deb / .rpm / Nix flake）、Docker 命令兼容、FAQ 与从源码构建；docs.runkiri.com 为完整文档站，features.md 与 zh-CN README 齐备；UI 测试 CI 徽章、正式 Release 与签名校验均在。

**核心功能**
- **快与轻是第一性目标**：容器经 Docker API 启动退出约 2.5 毫秒，约为 Docker Desktop 的 80 倍；VM 闲置 60 秒休眠、守护进程常驻约 15MB、唤醒约 0.15 秒。
- **无缝兼容既有工作流**：实现一个小型 Linux VM（Linux 上直接跑内核）并说 Docker Engine API；docker、Compose、buildx、docker login 与 amd64 镜像（经 Rosetta）都能用，自动建一个 kiri Docker context。
- **三端一致与 42 种语言**：macOS 12.3+（Apple 与 Intel）、Windows 10/11（经 WSL 2）、主流 Linux 全覆盖；桌面窗口内置 42 种语言；首次启动校验每个新版本的签名并自更新。
- **按 Compose 项目组织的图形界面**：窗口把容器按 Compose 项目分组，直观显示状态、端口、本地域名与占用体积；同时提供 headless CLI + 守护服务（Homebrew + brew services）两种形态。

**技术栈**
Rust；单一轻量 Linux VM（Linux 上直连内核）；Docker Engine API 兼容层；桌面 GUI + headless CLI；支持 Rosetta 跑 amd64 镜像；Apache-2.0；UI 测试 CI 与签名校验的正式 Release。

**适用场景**
受够 Docker Desktop 慢启动与高占用的 macOS/Windows 开发者；需要秒级启停容器的 CI/本地开发场景；想要 42 种语言图形界面与 Compose 项目视图的团队；偏好 headless CLI + 服务的自动化用户。

**推荐理由**
- **用数据把「轻量」讲清楚**：2.5 毫秒启动、80 倍更快、15MB 常驻、60 秒休眠、0.15 秒唤醒——每一项都可验证，精准击中 Docker Desktop 最痛的 resource-hog 吐槽。
- **迁移成本几乎为零**：不改命令、不换配置，只切一个 Docker context 即可复用 docker/Compose/buildx；再加签名校验、自更新与 42 语言，完成度不像一个 44 天的新项目。

> **注意**：Windows 端依赖 WSL 2，macOS 需 12.3+；Linux 之外用一个小型 VM 承载容器、并非完全裸跑；建库约 44 天、≈2,871 周估为早期高速信号，长期稳定性与生态兼容仍待观察；Apache-2.0 授权宽松。

> **一句话理解**：它像把笨重的 Docker Desktop 换成了轻量电动车：同样加你熟悉的油（docker 命令）、同样的车库（Compose 项目），但起步只要 2.5 毫秒、停车就自动熄火热身，30 秒后再上车瞬间唤醒。

---

## 3. llm.asm —— 不要操作系统、纯汇编跑大模型的裸机 AI 系统

**一句话简介**：有人把整条 AI 技术栈删到只剩机器码：不要 Linux、不要 CUDA、不要显卡驱动，UEFI 开机直接在 RTX 3090 上跑 35B 大模型，速度每秒 150 token，模型还能现场写 C 程序给自己热更新。

**仓库信息**
- 地址：https://github.com/alesha-pro/llm.asm
- 类目：算法/模型 ｜ 语言：Assembly ｜ Stars：8.5k（8561）｜ 近期增量：建库 21 天 ≈2,854 周估
- 协议：MIT ｜ 官网 / 文档：README 极详尽，分 Beyond the OS、Verified Performance、Boot-to-GPU-to-App 架构、Quick Start、Ecosystem 等章节；00-engine/ 下分裸机 loader、SM86 SASS 内核、sass-toolchain 等模块并附大量基准表与实测截图；CONTRIBUTING.md 说明零依赖约束；MIT。

**核心功能**
- **从冷硅片到 token，零依赖**：纯 x86-64 NASM 写的 UEFI Ring-0 引导程序，自己初始化页表、PCIe、GSP 固件与计算/DMA 通道；手写 26,641 条 Ampere SASS 指令槽、0 调度冲突，覆盖量化 GEMV、Tensor Core prefill、split-K 注意力与 MoE 内核。
- **单卡 22GB 装下 35B + 64K 上下文**：在单张 RTX 3090 上以 22,398/24,576 MiB 跑 Qwen4-35B-A3B（MoE），配 65,536 token 的 FP16 KV 缓存；短上下文解码约 145–150 tok/s、峰值 153.5，长上下文仍达 134.8 tok/s。
- **会自我进化的 Ring-0 操作系统**：内置微型 C 编译器与 RAM 文件系统，模型能在 <1ms 内编译标准 C 子集并热加载到分屏界面；编译出错不会崩溃或覆盖运行中的程序，还带实时主题、推理开关与纯汇编 TCP/IP 栈提供的 :8080 OpenAI 兼容 API。
- **拿来即跑的极致对标**：README 给出完整基准表，与 llama.cpp 的 CUDA 实现对比：静态 ELF 模式解码快 46.3%、prefill 快 9.8%；小模型 Qwen3-0.6B 更达 711 tok/s。

**技术栈**
纯 x86-64 NASM 汇编 + 手写 NVIDIA Ampere（SM86）SASS；UEFI Ring-0 裸机；零 Linux / 零 CUDA / 零 nvidia.ko / 零 libc；自研微型 C 编译器、RAM-FS 与 TCP/IPv4 栈；MIT。

**适用场景**
想彻底理解大模型推理从硅片到 token 全链路的系统程序员；OSDev 与 GPU 底层爱好者；研究裸机/无 OS 推理极限与量化 kernels 的研究者；想看汇编能压榨出多少性能的硬件极客。

**推荐理由**
- **把抽象层一路削到机器码**：在一个动辄堆几个 GB 运行时的领域，它反向把 Linux、CUDA、驱动、libc 全部拿掉，直接 UEFI 起 Ring-0 跑 MoE 大模型，工程胆识与底层功力罕见。
- **硬核但有真实数据支撑**：不是概念 Demo：26,641 条 SASS 指令零调度冲突、单卡 64K 上下文 150 tok/s、与 llama.cpp 的量化对比表俱全，README 可复核，MIT 授权。

> **注意**：极度实验性且强硬件绑定：旗舰路径需 RTX 3090（24GB）、Ampere SM86 SASS，换架构需重写内核；UEFI 裸机启动对固件与机器配置敏感，普通开发者难以复现；建库约 21 天、≈2,854 周估为极早期信号；性能数字均为作者自测，跨硬件不可直接类比。

> **一句话理解**：它像把一台出厂即满配的 AI 服务器，连同操作系统、驱动、运行时全部拆掉，只留下最贴近金属的那层机器码——开机即用汇编在显卡上跑大模型，模型甚至能现场写段 C 程序给自己换皮肤。

---

## 4. DSH Go —— 把 DeepSeek Harness 装进口袋的移动端 Agent

**一句话简介**：想把会写代码的 AI 助手随身带着？DSH Go 把 DeepSeek Harness 塞进手机：安卓、iPhone、鸿蒙三端都能跑，既能本机干活也能遥控你的电脑，桌面上还有只宠物实时告诉你它在干嘛。

**仓库信息**
- 地址：https://github.com/ccch1mneyyy/dsh-Go
- 类目：AI Agent ｜ 语言：Dart ｜ Stars：57.0k（56954）｜ 近期增量：建库 52 天 ≈7,667 周估
- 协议：AGPL-3.0 ｜ 官网 / 文档：README 含简体中文/英文，配 Android/iOS/鸿蒙三端下载、Deepy 与鲸娘桌面宠物演示、Trendshift 全语言日榜第一徽章；docs/guide/README.md 为使用指南、docs/architecture.md 讲架构，另有论坛与 QQ 群。

**核心功能**
- **三端齐全，装进口袋**：Android 8+、iOS 15+、HarmonyOS 7+ 全部就绪，GitHub Releases 提供各平台安装包，Android 还可走官网加速下载；曾登 Trendshift 全语言日榜第一（2026-10-30）。
- **本机跑或遥控电脑两种模式**：既能在手机上本地运行编码任务，也能连接并遥控你的电脑干活；干活时桌面宠物 Deepy/鲸娘实时反馈——敲代码、完成空翻、等你确认会举手，开启「App 外显示」还能跟你到桌面。
- **围绕 Harness 的完整生态**：定位为 DeepSeek Harness 移动客户端，配套的 dsh、dsh-tui、dsh-plugin 等标签显示其插件与终端生态；有独立论坛 forum.chimneys.ai 与活跃 QQ 社区支撑。
- **隐私与可控的姿态**：AGPL-3.0 开源、中文优先文档、社区驱动迭代；以自有账号与密钥接入，强调把 Agent 能力交到用户自己设备上。

**技术栈**
Dart + Flutter 跨端（Android/iOS/HarmonyOS）；对接 DeepSeek Harness 生态；桌面宠物动效；AGPL-3.0；GitHub Releases 三端正式包。

**适用场景**
想随时随地派活给 coding agent 的开发者；需要在手机上遥控家里/办公室电脑的人；中文社区的重度 DeepSeek 用户；喜欢桌面宠物式可视化反馈的移动端 Agent 爱好者。

**推荐理由**
- **把 coding agent 真正做成随身形态**：多数 Agent 困在桌面 CLI 或网页，DSH Go 直接覆盖手机三端并支持遥控电脑，配合会动的桌面宠物把「AI 正在干嘛」变得可视可感，产品形态新鲜。
- **社区热度与完成度都在**：Trendshift 全语言日榜第一、5.7 万星、三端安装包齐全、论坛与 QQ 群活跃，AGPL-3.0 保证开源可审计，是移动端 Agent 里少见的高完成度项目。

> **注意**：AGPL-3.0 义务较强，二次分发或网络服务触发开源要求；深度绑定 DeepSeek Harness 生态，能力边界受其制约；建库约 52 天、≈7,667 周估为极早期高速信号，长期维护与三端体验一致性待观察；手机端受性能与电量限制，复杂任务仍需回到电脑。

> **一句话理解**：它像一个能装进口袋的程序员小帮手：路上用手机给它派活，它要么自己在本机敲，要么遥控你办公室的电脑敲，桌面上还蹲着只宠物——敲代码时冒头、干完翻个跟头、拿不准就举手等你点头。

---

## 5. Rakazo —— 每个 AI 机器人都有一台电脑的自托管平台

**一句话简介**：想要真正属于自己的 AI 队友？Rakazo 让每个机器人都有自己的记忆、例程和一台带浏览器与终端的电脑，能组队分工、定时干活、对接上千应用，模型密钥你自带，还能自托管。

**仓库信息**
- 地址：https://github.com/elie222/rakazo
- 类目：AI Agent ｜ 语言：TypeScript ｜ Stars：11.9k（11933）｜ 近期增量：建库 125 天 ≈668 周估
- 协议：Apache-2.0 ｜ 官网 / 文档：README 提供英/简中/日三语，含 web/desktop/iPhone/Android 下载入口与功能全景；rakazo.com 为官网，docs/ 下有界面截图（机器人电脑、群聊、例程）；App 已上架 App Store 与 Google Play，Apache-2.0。

**核心功能**
- **每个 bot 一台专属电脑**：浏览器、终端、文件与完整桌面共享一个窗口，你能看着它干活、随时接管登录再交还；支持私有或团队共享的电脑与 Docker/云/本机沙箱。
- **多机器人组队协作**：把多个 bot 拉进群、@提及它们，任务自动分工、互相检查并汇总回报；支持委派与子 Agent、群聊、语音通话与分享链接的仪表盘和文档。
- **例程与自动化**：可按定时、邮件或 webhook 触发 bot 并把每次运行记录下来；对接数千种应用集成 plus MCP，模型任意选、用你自己的密钥。
- **全平台与自托管**：网页、桌面、iPhone、Android 全覆盖，Apache-2.0 开源可自托管；定位为 Grok Bot 的开源替代，也对标 Muse、Dots、OpenClaw、Hermes Agent 等。

**技术栈**
TypeScript；Electron 桌面端 + Expo 移动端 + Web；Docker 沙箱；MCP 与上千应用集成；自带任意模型密钥；Apache-2.0；App Store / Google Play 正式上架。

**适用场景**
想要自托管、数据自控的个人 AI 助理用户；需要多个 Agent 组队分工完成复杂任务的团队；希望给 Agent 一台真实电脑（浏览器/终端）来干活的自动化玩家；拒绝锁定单一模型、自带密钥的开发者。

**推荐理由**
- **把「AI 队友」做成可拥有的资产**：每个 bot 有独立记忆、例程与真实电脑，能组队协作、定时运行；自托管 + 自带密钥 + 任意模型，避免被单一闭源服务绑定。
- **多端落地且开源可审计**：网页/桌面/iPhone/Android 全平台、App 双商店上架、Apache-2.0 授权，完整功能与截图文档齐备，完成度远超一般 Agent 框架。

> **注意**：建库约 125 天、≈668 周估属稳健增长而非爆发；自托管需要自行运维沙箱与密钥，个人上手有成本；对标产品众多、赛道竞争激烈，差异化需时间验证；Agent 自主操作电脑仍有误操作风险，敏感操作建议人工把关；Apache-2.0 授权宽松。

> **一句话理解**：它像给你雇了一支住在电脑里的 AI 小队：每个队员有自己的笔记本、待办表和一台能开浏览器敲命令的工作站，@一下就协同开工，还能定时自动上班——而整支队伍和钥匙都归你自己管。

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

- 取数说明：Trending 日榜 11 条、周榜 17 条；rusty-teams 来自日榜实测增量（+621），kiri、llm.asm、dsh-Go、rakazo 来自 Search API 补池，按「总 star ÷ 建库日历天数 × 7」估算并明确标注「周估」。
- 类目配置：应用 1 / 算法模型 1 / 工程 1 / Agent 2，覆盖四个类目且单类目不超过 2 个。本期主线是「Agent 的形态边界」——从装进口袋的移动端 Agent、每人一台电脑的自托管队友，到给 Agent 读消息入口的原生客户端，再到把推理削到机器码的底座与快 80 倍的容器运行时。
- 全部入选均核验：总 stars ≥1000、最近 30 天内有提交、非 fork、License 明确、README 正文完整，并与 archive/index.json 历史 219 个仓库零重复；五个项目均有正式 Release/安装包或持续发版，CI 活跃。
- 数据质量提醒：llm.asm 建库仅 21 天、kiri 44 天、dsh-Go 52 天，热度信号强但属早期高速增长，长期维护与硬件/生态依赖风险已在各卡片注意事项中明确；rakazo 建库 125 天、增速稳健。

**本期按规则排除的候选**

- License 缺失 / NOASSERTION 排除：horizon-rust/horizon（日榜 +1,216，Rust 重写 Minecraft）、NousResearch/hermes-agent（日榜 +672）、Minireel/HGhub、simplexai-labs/linger、Ebony-Vinyl/dsh-our-free-model（★98k）、PurpleDoubleD/locally-uncensored（周榜 +3,996）等继续按既有口径排除，不为高星破例；openai/plugins 为 NULL License 同样排除。
- 技能 / 插件 / 资源聚合 / 教程合集排除：mattpocock/skills（日榜 +953）、obra/superpowers（日榜 +588）、RinDig/icm-architect（周榜 +3,050）、forcedotcom/sf-skills、tt-a1i/archify（周榜 +4,680）、QingYunA/answer-me-with-html、kajisho5/ffmpeg-skill 等；storytold 整族（photocraft/pdfcraft/filmcraft/lightcraft）延续同质化排除。
- 用途敏感 / 合规灰区排除：BitterSecurity/Decepticon（日榜 +1,685 / 周榜 +5,745，自主红队）、twobirdsfly/Hentai-Park（日榜 +2,654，成人内容聚合）、jiwoochris/artex-global（自主渗透）、51bodila/all-uncensored-ai、vAPI-Network/vapi-network（加密支付）、gary23w/f-ck_data_brokers 等。
- 已推送回潮 / 同仓库去重：heygen-com/hyperframes（第 10 期）、magnitudedev/magnitude、langbot-app/LangBot（第 41 期）、koala73/worldmonitor（第 42 期）、jesdga95/basalt（第 39 期）、flectar/mail（第 39 期）、stablyai/orca、Niko1221/Strata、unslothai/unsloth、vercel-labs/ui（第 44 期）等；hindsightai/hindsight 为第 1 期 vectorize-io/hindsight 的组织迁移同仓库，继续排除。
- 合格但让位 / 观察期：t8y2/motty（4.3k，Go 桌面 SSH 客户端，工程类目已有 kiri）、tiann/iDroid（14k，C++ 在安卓上跑 iOS，GPL-3.0 且极早期）、HKUDS/Game-Anything（7.8k，AI 教育游戏，与 Agent 类目重叠）、walidboulanouar/freefall（7.4k，建库 1 天，观察期）、wangzan101/Mika（11.4k，已推送）等因类目配额或去重顺延；rusty-teams 与已推的 terminal-mac、Arke、rustyfiles 分属不同应用，按独立项目纳入。

---

*本期由 WorkBuddy 每日 GitHub 精选任务自动生成 · 数据截至 2026-12-16 · 归档仓库：https://github.com/luyao-appleaccount/github-daily-archive*
