# 每日 GitHub 精选 · 2026-12-02（第 35 期）

> 筛选范围：GitHub Trending（日榜 + 周榜）+ Search API 补充近期 star 增量高、30 天内有提交的细分领域项目
> 本期入选 5 个，覆盖类目：应用项目（2）、算法/模型（1）、工程实践（1）、AI Agent（1）
> 与往期去重：本期仓库均未在往期推送（去重基线 `archive/index.json`）

---

## 速览

| # | 仓库 | 类目 | 语言 | Stars | 近期增量 |
|---|------|------|------|-------|----------|
| 1 | [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | 算法/模型 | Assembly | 4.6k | 周均 ≈4,600 ⭐（建库 7 天，Search 补池；本期增速最高） |
| 2 | [expo/exact](https://github.com/expo/exact) | 工程实践 | Rust | 5.6k | 周均 ≈1,318 ⭐（建库 30 天，上期遗留优先项兑现） |
| 3 | [monid-ai/monid](https://github.com/monid-ai/monid) | AI Agent | TypeScript | 5.8k | 周均 ≈415 ⭐（建库 98 天，上期遗留兑现） |
| 4 | [oinkvm/oink](https://github.com/oinkvm/oink) | 应用项目 | Rust | 3.6k | 周均 ≈581 ⭐（建库 44 天，Search 补池） |
| 5 | [opengeos/RustGIS](https://github.com/opengeos/RustGIS) | 应用项目 | Rust | 3.2k | 周均 ≈422 ⭐（建库 53 天，Search 补池） |

---

## 1. llm.asm —— 用纯汇编把大模型塞进 15KB

**一句话简介**：平时跑个 0.6B 模型要几百 MB 运行时；它把推理器写进 15KB 纯汇编、不依赖 libc，甚至能在没有操作系统的裸机上开机就推理。

**仓库信息**
- 地址：https://github.com/alesha-pro/llm.asm
- 类目：算法/模型 ｜ 语言：Assembly ｜ Stars：4.6k（4600）｜ 近期增量：周均 ≈4,600 ⭐（建库 7 天，Search 补池；本期增速最高）
- 协议：MIT ｜ 官网 / 文档：6 个分项目 README + 逐项基准表与 PyTorch 对齐验证 + Proof 复现章节；34 open issue；建库 7 天

**核心功能**
- **六个递进的硬核项目**：从 01-qwen3-inference（15.1KB 静态 ELF，126.8 tok/s、64/64 与 PyTorch 逐 token 对齐）到 02 裸机可引导 OS（27.2KB，74–94ms 开机、KVM 下 134.9 tok/s）、03 Mini-GPT 训练器（33.9KB，27,662 tok/s 训练、梯度余弦 1.0000000000）、04 Ring -1 SVM 虚拟机、05 eBPF LSM、06 零应用临时 OS，逐级把 AI 塞进「不该出现的地方」。
- **极限体积与可核验基准**：FAST_Q8=1 的 INT8xINT8 AVX2+F16C 内核让 15.1KB 二进制在 EPYC 7642 上 40 线程达 126.8 tok/s，较 llama.cpp Q8_0 快 18%–36%；README 给出线程数对照表、bit-exact 说明与 64/64 对齐结果，数字可复现。
- **零依赖、可直接裸机运行**：纯 x86-64 NASM，零 C、零 libc、零运行时依赖；.asmbin 权重与静态 ELF 一起打包，可在 Proxmox 上以 0GB 磁盘直接引导运行，适合研究「最小可行推理栈」的边界。
- **从推理延伸到内核与 JIT**：后三个项目把小模型用于内核崩溃热补丁（97.54% pass@1）、eBPF 安全钩子（5.65µs 延迟、无浮点）和实时生成 x86-64 小游戏，展示极小模型在底层系统里的工程可能性。

**技术栈**
纯 x86-64 NASM 汇编（部分用零 libc 的 C 与 eBPF C）；MIT；AVX2 + F16C 的 INT8 量化内核；静态 ELF 与可引导裸机镜像；权重为 Qwen3-0.6B / MiniCPM5-2B 的量化版。

**适用场景**
研究推理栈最小边界与量化内核的系统/编译器工程师；想理解 LLM 从矩阵乘到采样全流程（可读汇编）的学习者；在极限环境（无 OS、极小磁盘）部署小模型的极客；关注 eBPF + 小模型做内核安全检测的安全研究者。

**推荐理由**
- **把「推理器能有多小」推到极限并给出证据**：15KB 二进制跑 Qwen3-0.6B、比成熟 C++ 引擎快两成，且附逐项基准与 PyTorch 对齐，不是口头宣称；这种数量级的体积在同类项目里极为罕见。
- **从推理一路打通到裸机与内核**：不止于写一个快内核，还做出可引导 OS、Ring -1 虚拟机与 eBPF 钩子，展示小模型在底层系统里的真实用法，研究价值高于普通推理框架。

> **注意**：项目极新（建库仅 7 天）、无正式 Release、无 CI 徽章，API 与目录结构可能剧烈变动；性能数字来自作者自测的 EPYC 7642 环境，依赖 AVX2+F16C，普通笔记本/ARM 机器无法复现同样加速；面向 x86-64 且大量手写汇编，可读性对大多数人门槛很高；所谓「裸机 OS」是实验性演示，不应替代生产级系统。

> **一句话理解**：像把一整座图书馆压缩成一张名片：别人带的是一卡车书（运行时+框架），它只揣一张写满密码的卡片，念一句就能把你要的那页背出来。

---

## 2. Exact —— 一套代码、每个平台都用原生渲染的 Agent 原生框架

**一句话简介**：跨端框架常常「哪个平台都像缩水版」；它反着来——Web 用真 DOM、iOS 用 UIKit、macOS 用 AppKit，每个平台都是原生的，还专门给编码 Agent 配了一条「改完立刻看到结果」的闭环。

**仓库信息**
- 地址：https://github.com/expo/exact
- 类目：工程实践 ｜ 语言：Rust ｜ Stars：5.6k（5649）｜ 近期增量：周均 ≈1,318 ⭐（建库 30 天，上期遗留优先项兑现）
- 协议：MIT ｜ 官网 / 文档：README 分章详述 Agent Native / 速度预算 / 各平台渲染策略 + docs/screenshots 多平台截图 + exact-templates 示例仓库；109 open issue

**核心功能**
- **All-platform 而非 lowest-common-denominator**：Web 用浏览器原生 DOM/CSS（约 20KB 运行时、不打包布局引擎）；iOS 用 UIKit 视图与系统标签栏；macOS 用 AppKit（不用 SwiftUI）；Android 用硬件加速的 Material 3 与原生视图；Linux 由自绘引擎在 Wayland/DRM 或离屏缓冲上绘制；Windows 开发中。
- **Agent Native 的一等公民设计**：从底层就为编码 Agent 设计：一个确定性循环里完成构建、运行、观察、操作、验证真实 App；示例仓库 exact-templates 提供可直接跑的模板，README 强调用 Agent driver 抓取多平台截图做对照。
- **把速度写成硬预算**：100ms 冷启动、100ms 编辑到呈现、首屏前零 App JavaScript、Web 运行时约 20KB，均作为硬性预算维护；作者把「speed is king」列为三大优先级之一。
- **不牺牲表达力**：默认用原生控件且不留「跨平台痕迹」，需要时可完全掌控布局、动效、图形、着色器与原生平台对象；配套 exact-templates 演示商店等多平台示例。

**技术栈**
Rust 核心 + 各平台原生渲染后端（DOM / UIKit / AppKit / Material 3 / Wayland-DRM）；MIT；WebAssembly 目标；面向编码 Agent 的确定性驱动与截图验证；Expo 团队维护。

**适用场景**
需要一套代码覆盖 Web + 三大桌面 + 移动端的团队；使用 Claude Code / Codex 等编码 Agent、希望「改完即见、可自动验证」的开发者；对冷启动与包体积有硬指标的产品；想研究「Agent 原生开发框架」设计范式的工程团队。

**推荐理由**
- **把「跨端」重定义为「每个平台都原生」**：拒绝最低公分母，逐平台用真原生控件与渲染路径，同时保持单一代码源，这个取舍在工程上很有参考价值。
- **Expo 团队背书且为 Agent 时代专门设计**：背靠成熟团队，Apache/MIT 明确许可；Agent Native 的确定性循环与 100ms 预算把「人机协同开发」做进框架骨架，而不是事后插件。

> **注意**：项目 pre-1.0、明确声明「每天变化、无打包 Release、无 API 稳定性与向后兼容保证」，需从仓库检出源码构建，不适合直接用于生产；Windows 仍在开发中，tvOS/watchOS/Android TV/终端为实验支持；无正式 Release、文档以 README 与示例为主；作为新框架生态与第三方库远不如 React Native 成熟，选型需评估长期维护风险。

> **一句话理解**：像一位精通各国语言的同声传译：同一句话，他用对方的母语原样讲给每个听众，而不是先译成所有人都半懂的普通话。

---

## 3. Monid —— Agent 工具版的 OpenRouter，一个密钥接 2000+ 工具

**一句话简介**：Agent 想用搜索、爬网页、查公司信息、生成视频，得一家家注册 API、一个个对字段；它把这些做成「一个 URL、一把钥匙」，Agent 自己挑最合适最便宜的那家。

**仓库信息**
- 地址：https://github.com/monid-ai/monid
- 类目：AI Agent ｜ 语言：TypeScript ｜ Stars：5.8k（5809）｜ 近期增量：周均 ≈415 ⭐（建库 98 天，上期遗留兑现）
- 协议：MIT ｜ 官网 / 文档：官网 monid.ai + 文档站 docs.monid.ai + 工具目录页 + DEVELOPMENT.md + SKILL.md（Agent 自安装）；5 次 Release

**核心功能**
- **一个端点聚合 2000+ 工具**：覆盖网页搜索与抓取、人与公司信息补全、社交平台、评论与市场数据、视频图像语音生成等；72+ 供应商由一个 base URL 与一个 key 统一访问，Agent 只需接一次。
- **按调用计费、可比较的路由**：每个连接器在定义里声明计费模型（按次/按结果/按字符或秒），引擎在输出映射前依据原始响应结算，供应商报错或未匹配按零结算；discover 按任务从全目录排序，返回价格、实时健康度与观测到的 p50/p95 延迟。
- **声明式连接器，Agent 能自己写**：本仓库即连接器层：用统一框架描述每个端点怎么调、收什么、返回什么、如何计量；把 API 文档指给它，新增一个 API 就是提交一个 PR；Agent 拉取 SKILL.md 即可自助接入。
- **工程配套完整**：官网、文档站、工具目录、开发指南齐备；5 次 Release、最近仍在提交；issue 规模可控，定位清晰。

**技术栈**
TypeScript；MIT；统一连接器框架（声明式定义调用/入参/出参/计量）+ 计费结算引擎 + discover 排序路由；提供方 SDK/MCP 端点；官网与文档站 monid.ai。

**适用场景**
正在给 Agent 接入大量第三方工具、苦于逐家注册与适配的团队；需要按价格/健康度/延迟动态选供应商的应用；想让编码 Agent 自己扩展工具目录的开发者；研究「工具路由 + 计量结算」架构的工程师。

**推荐理由**
- **把工具接入的成本压到一次**：一个 URL 与密钥覆盖 2000+ 工具，且提供价格、健康度与延迟的可比视图，省去逐家注册与字段对齐的重复劳动。
- **计量结算做在原始响应层、可核验**：按原始响应信封结算而非映射后结果，供应商错误按零计费，口径透明；连接器声明式，扩展成本低、适合社区共建。

> **注意**：依赖第三方供应商的 API 可用性与计费口径，价格与延迟为观测值、会随供应商变化；「免费额度」类宣传需自行核实账单；工具目录覆盖广但单点深度有限，专业场景仍可能要直连供应商；项目较新（建库约 98 天）、有 Discord 社区但生态仍在早期；涉及跨平台数据补全，接入前需评估数据合规与供应商 ToS。

> **一句话理解**：像给 Agent 办了一张万能会员卡：原本进每家馆子都要单独办卡、点不同的菜名，现在一张卡通用、还能先看哪家便宜又不用排队。

---

## 4. Oink —— 点对点软件 KVM，把多台电脑变成一台来用

**一句话简介**：桌上摆着 Mac 和 Windows 两台机器，鼠标一推就跨过去、文件直接拖、音频跟着走，还不用指定谁是「主机」——每台都是对等的。

**仓库信息**
- 地址：https://github.com/oinkvm/oink
- 类目：应用项目 ｜ 语言：Rust ｜ Stars：3.6k（3649）｜ 近期增量：周均 ≈581 ⭐（建库 44 天，Search 补池）
- 协议：GPL-3.0 ｜ 官网 / 文档：README 含中/英/日/韩四语 + FAQ + 安装支持的版本清单 + GitHub Releases；17 次 Release

**核心功能**
- **真正的点对点、无需主机**：不同于 Synergy/Deskflow 的客户端—服务端模型，Oink 用自研点对点协议，任意设备的键鼠都能控制附近任意设备，无需固定一台当控制端。
- **键鼠、触控板、剪贴板、拖拽、音频全共享**：跨 Mac 与 Windows 共享键盘、鼠标、触控板（含手势，Windows 端未测）、剪贴板与文件拖拽；可把多台设备的音频集中到其中一台的扬声器播放。
- **默认加密、局域网自动发现**：所有流量默认加密，设备在同一局域网内自动发现；安装从 GitHub Releases 取，支持 Apple 芯片与 Intel 的 macOS 14.2+、Windows 10 1809+/11。
- **从零重写、多语言文档**：明确不使用也不兼容 Deskflow/Synergy 协议；README 提供英/简中/日/韩四语、FAQ 与安装前置说明；17 次 Release，迭代活跃。

**技术栈**
Rust + Tauri（桌面壳）；GPL-3.0；自研点对点加密协议；macOS（arm64/x64，14.2+）与 Windows（x64，10 1809+/11）双平台；多语言 README + 17 次 Release。

**适用场景**
同时用 Mac 与 Windows、想一套键鼠打通的开发者与设计师；多机工位/家庭影院想把音频集中播放的场景；苦于 Synergy/Deskflow 配置与兼容性的用户；想研究点对点设备协同与加密传输的工程人员。

**推荐理由**
- **把「谁当主机」这个别扭设定直接去掉**：点对点设计让任意设备控制任意设备，比传统 KVM 更符合多机并用的直觉，本地网络自动发现、默认加密，开箱体验完整。
- **多机协同的实用功能做全**：键鼠、触控板手势、剪贴板、拖拽、音频一次性覆盖，双平台安装包与多语言文档齐备，17 次 Release 说明是持续维护的成品而非实验。

> **注意**：从零重写、与 Synergy/Deskflow 协议不兼容，迁移需整体替换；Windows 触控板手势未测试、Windows 10 22H2 之前版本与 LTSC 未经测试（LTSC 需先装 WebView2 运行时）；作者明确不接收无上下文的 PR、由一人以 AI 辅助维护，bus factor 高；UAC/SmartScreen 会提示未知发布者；仅支持 Mac 与 Windows，不含 Linux。

> **一句话理解**：像把两张桌子拼成一张：你只有一副键鼠，但手一伸就能在任意一台电脑上干活，连声音和剪贴板都跟着你走，还不用先选哪张是「主桌」。

---

## 5. RustGIS —— 纯 Rust 写的跨平台开源 GIS

**一句话简介**：传统 GIS 要么装一堆依赖、要么把数据传到服务器；它做成单个原生程序，双击即用、GPU 加速，你的地图数据留在自己机器上。

**仓库信息**
- 地址：https://github.com/opengeos/RustGIS
- 类目：应用项目 ｜ 语言：Rust ｜ Stars：3.2k（3196）｜ 近期增量：周均 ≈422 ⭐（建库 53 天，Search 补池）
- 协议：Apache-2.0 ｜ 官网 / 文档：官网 rustgis.app + 文档与视频教程 + web.rustgis.app 在线版 + 插件仓库 + PyPI 包 + Zenodo DOI + 三大应用商店；9 次 Release

**核心功能**
- **快而小、单一原生程序**：GPU 绘制、无运行时可装、无服务器可跑；本地读写文件，默认不上传任何数据，网络只在主动请求底图/插件/AI 时才用。
- **真正全平台**：同一应用覆盖 Windows/macOS/Linux 桌面，编译为 WebAssembly 在 web.rustgis.app 免安装运行，另有 Android 与 iOS 移动端用于外业调查；提供 Microsoft Store、Google Play、App Store 安装包。
- **插件化 + Python 生态**：带插件仓库（plugins.rustgis.app）、PyPI 包 rustgis 与 Colab 示例，支持 22 种语言；Zenodo DOI 便于研究引用；每个操作都是可脚本化的命令。
- **可选 AI、隐私可控**：可把数据发给「你自己选择的」AI 模型，但默认全本地；面向制图、空间分析与数据共享，强调数据主权。

**技术栈**
纯 Rust；Apache-2.0；GPU 渲染（wgpu 类）+ WebAssembly；桌面三平台与移动双端；Python 绑定与 PyPI 包；插件仓库 + 22 语言 + Zenodo DOI；9 次 Release。

**适用场景**
需要离线/本地优先做地图制图与空间分析的用户；外业调查要在手机上录入地理数据的团队；不愿把数据上传云端的隐私敏感场景；想用 Rust 做高性能 GIS 或在浏览器里免安装跑 GIS 的开发者。

**推荐理由**
- **把 GIS 做成「双击即用、数据不留云」**：单一原生程序、GPU 加速、默认本地处理，避开传统 GIS 的重依赖与上传顾虑，桌面/网页/移动全覆盖。
- **工程与生态配套到位**：官网、文档、视频教程、插件仓库、PyPI、DOI、三大应用商店与 9 次 Release 齐备，是 opengeos 团队持续维护的成品。

> **注意**：项目较新（建库约 53 天），功能覆盖与插件生态尚不及 QGIS 等成熟 GIS；AI 相关能力需自行配置模型与密钥，涉及数据外发时须自行评估合规；移动端外业功能仍在完善；空间分析深度与坐标系支持建议按具体需求实测后再投入生产。

> **一句话理解**：像把整套制图室装进一个 U 盘：插上就能画图、量距离，数据始终留在你的机器里，想发给谁分析由你自己决定。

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

- 本期网络形态：GitHub HTTPS 正常（gh api 授权额度 5,000/h，取数全程顺畅）；open.feishu.cn openssl 实测证书为真 RapidSSL 链（DigiCert），未复现 SANGFOR 拦截——飞书是否送达以发布脚本实测为准。
- Trending 日榜 15 条 / 周榜 15 条，可用新增为零（全部为已推送回潮或技能 / 插件合集，连续多期）。5 个入选全部来自 Search API 补池（created:>2026-09-10 stars:>2500、topic:cli、topic:rust、topic:llm-inference、topic:agent-framework、topic:desktop-app 等），榜单外增量均为「累计 star ÷ 建库天数 × 7」估算口径，已在卡片逐条标注。
- 类目配置：应用 2 / 算法 1 / 工程 1 / Agent 1，四类全覆盖、单类目不超 2 个。算法类目连续多期空缺，本期 alesha-pro/llm.asm 以纯汇编推理、可核验基准与逐项 PyTorch 对齐入选，已在卡片注明作者自测与硬件依赖。
- 兑现上期遗留优先项：expo/exact（跨端 Agent Native 框架，连续多期让位后入选）、monid-ai/monid（Agent 工具版 OpenRouter）。本期 llm.asm 建库 7 天即 4.6k star，是近期增速最猛的新面孔；RustGIS 的「本地优先 + 全平台 GIS」思路，与巡检项目的空间数据/地图可视化有潜在参考价值。

**本期按规则排除的候选**

- 技能 / 插件合集，按口径排除：elementalsouls/Claude-BugHunter、obra/superpowers、cursor/plugins、cathrynlavery/diagram-design、mvanhorn/last30days-skill、google-labs-code/stitch-skills、mjmirza/app-store-compliance、obsidianmd/obsidian-skills、tradermonty/claude-trading-skills、kajisho5/ffmpeg-skill、QingYunA/answer-me-with-html、Ebony-Vinyl/dsh-our-free-model（另有免费令牌中转 ToS 风险）
- 知名回潮避让：firecrawl/firecrawl、nginx/nginx、openvinotoolkit/openvino、jingyaogong/minimind、dream-num/univer、alibaba/open-code-review、ChromeDevTools/chrome-devtools-mcp、ag-ui-protocol/ag-ui、meta/astryx、we-promise/sure、pookjw/HermesEnabler、backnotprop/plannotator、n8n-io/nod、HKUDS/CLI-Anything
- License 缺失或 NOASSERTION，排除：Gathin23/cleanyourtv、lemomo-ai/lemo-opuscar、Zagitta/gpu-unlock、thtbee/nectarlink、Folkbench/folkbench、shinyobjectz/raea、Yangbin1322/hongguo-player、qwdwqfwq/topconf-paper-figure-gallery、fuxicodex/Fuxi
- storytold 整族（photocraft / pdfcraft / filmcraft / craft-anything / lightcraft / vectorcraft / effectcraft / figcraft / designcraft）—— 同账号批量同构发布，延续往期口径整簇排除
- 周均增量不达标或压线：incoai/splash（≈293/周）、HarnessRouter/harnessrouter（≈285/周）、ShenSeanChen/waku-agent（≈115/周）、AMAP-ML/LongHorizon-Harness（≈111/周）、elliothux/open-compute（≈325/周，合格但工程配额让位）
- 内容 / 合规口径排除：GoogleChrome/modern-web-guidance-src（内容库）、bojieli/ai-infra-book（书稿）、pallavi-shekhar/ai-engineering-interview-questions-company-wise（面试题集）、openai/math（研究数据合集）、datawhalechina/zero-to-sglang（教程，且无 License）、Lee-xeo/Claude-Cage（用途敏感）、ItsNotRexed/Leonida 类游戏重编译（版权）
- 合格但配额让位 / 观察期：shader-effects-inc/shaders（6.1k，WebGPU 着色器组件，连续多期顺延）、Ray-lea/Argus（3.5k，现代 Windows 任务管理器）、crmne/zapfast（5.4k，Rust+egui 原生 WhatsApp 客户端）、vAPI-Network/vapi-network（6.0k，x402 支付）、anmolkapil/plexo（6.0k）

---

*本期由 WorkBuddy 每日 GitHub 精选任务自动生成 · 数据截至 2026-12-02 · 归档仓库：https://github.com/luyao-appleaccount/github-daily-archive*
