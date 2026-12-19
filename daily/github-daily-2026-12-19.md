# 每日 GitHub 精选 · 2026-12-19（第 48 期）

> 筛选范围：GitHub Trending（日榜 + 周榜）+ Search API 补充近期 star 增量高、30 天内有提交的细分领域项目
> 本期入选 5 个，覆盖类目：应用项目（2）、工程实践（2）、AI Agent（1）
> 与往期去重：本期仓库均未在往期推送（去重基线 `archive/index.json`）

---

## 速览

| # | 仓库 | 类目 | 语言 | Stars | 近期增量 |
|---|------|------|------|-------|----------|
| 1 | [LewisOrton/tailremote](https://github.com/LewisOrton/tailremote) | 应用项目 | C | 11.2k | 建库 17 天 ≈4,725 周估 |
| 2 | [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | 应用项目 | JavaScript | 8.4k | 建库 13 天 ≈4,596 周估 |
| 3 | [nvdriver/nvdriver](https://github.com/nvdriver/nvdriver) | 工程实践 | Rust | 9.5k | 建库 22 天 ≈3,138 周估 |
| 4 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) | 工程实践 | Rust | 3.0k | 建库 23 天 ≈951 周估 |
| 5 | [future-agi/omega](https://github.com/future-agi/omega) | AI Agent | TypeScript | 2.1k | 建库 9 天 ≈1,658 周估 |

---

## 1. TailRemote —— 0.5MB 纯原生内核的极速远程桌面

**一句话简介**：把动辄上百 MB 的远程桌面软件压成 0.5MB 的原生小主机：装在被控电脑上，浏览器扫个码就能 120fps 看屏，走自己的加密隧道、不经任何第三方服务器。

**仓库信息**
- 地址：https://github.com/LewisOrton/tailremote
- 类目：应用项目 ｜ 语言：C ｜ Stars：11.2k（11151）｜ 近期增量：建库 17 天 ≈4,725 周估
- 协议：AGPL-3.0 ｜ 官网 / 文档：tailremote.com 官网与 /docs 文档站，含 #1 基准测试博客与 Mac 基准、多语言 README（中/繁/日/韩/德/法/西/葡）；GitHub Releases 提供 macOS / Windows / Omarchy 三平台签名安装包，另有 SKILL.md 供编码 Agent 调用。

**核心功能**
- **自研 TailRTC 替换 libwebrtc**：用约 1 万行纯 C11 实现精简 WebRTC 引擎 TailRTC，替代动辄数 MB 的 Google libwebrtc；支持硬件 HEVC/H.264 编码（VideoToolbox、NVENC、AMF、QuickSync、VA-API）与 Opus 音频，签名 macOS 安装包仅 0.52MB。
- **零框架原生、无 Electron**：三端均直接调用系统 API：macOS 用 AppKit + Network.framework，Windows 用 Win32/Direct2D + Winsock2（0.49MB），Omarchy（Arch+Hyprland）用纯 C11 Wayland + PipeWire（262KB）；无 WebView、无 FFmpeg、无内置运行时 DLL。
- **点对点加密、零中转**：通过 Tailscale WireGuard 或 LAN/VPN 直连，WebRTC DTLS/SRTP 端到端加密，不依赖厂商云账号与中继；Web UI 走 tcp:7443、媒体走临时 UDP 端口，iPad / Android / Steam 均有客户端。
- **面向桌面与触控的细节**：支持本地光标、悬浮触控键、⌘⌃⌥⇧ 修饰键映射、Maxxing / Data Saver 两种码率模式、拖拽传文件；还能在 Headless Mac 上创建 HiDPI 虚拟显示器、远程解锁锁屏与响应 UAC 弹窗。

**技术栈**
纯 C11 自研 TailRTC（WebRTC/DTLS/SRTP/Opus）；macOS AppKit + ScreenCaptureKit + VideoToolbox，Windows Win32/Direct2D + DXGI + NVENC/AMF/QSV，Linux Wayland + PipeWire + VA-API；ScreenCaptureKit/DXGI/Hyprland 采集；AGPL-3.0。

**适用场景**
需要自建远程桌面又受够了商业软件体积与云账号的开发者；用 Tailscale / Headscale / NetBird 组网、想要零中转低延迟看屏的团队；需在 iPad、安卓、Steam Deck 上触控远程操控的用户；给无显示器主机做虚拟屏与远程维护的运维。

**推荐理由**
- **把体积做到极致且可审计**：0.5MB 主机、纯 C 无框架、代码全开放，是对「远程桌面必须装大客户端」的正面反击；README 公开与 libwebrtc 及主流商业方案的体积/延迟对比，工程取舍透明。
- **直连架构契合隐私与自托管**：走既有 WireGuard 隧道、不经第三方中继，AGPL-3.0 授权、多平台签名发布与 10 个正式 release；建库仅 17 天破 1.1 万星、日榜 +677，反映对轻量自托管工具的强烈需求。

> **注意**：AGPL-3.0（二次分发需注意开源义务）；需先在 Tailscale 控制台开启 HTTPS 证书，或切到 LAN/VPN 模式；防火墙须同时放行 tcp:7443 与临时 UDP，否则 ICE 卡在 checking；目前主机仅支持 macOS 13+ Apple Silicon、Windows 10/11 x64 与 Omarchy（Arch+Hyprland），普通 Linux 发行版暂无主机端；建库仅 17 天，属早期项目。

> **一句话理解**：它像把一整套远程桌面软件塞进一颗花生米：别的方案要你先装个上百 MB 的『大盒子』，它只往被控电脑放一个 0.5MB 的『小探头』，你用浏览器扫个码，画面就顺着你自己家的加密管道直送到眼前。

---

## 2. Game-Anything —— 把任何知识变成可玩的浏览器游戏

**一句话简介**：『寓教于乐』的代码版：把大 O 复杂度、电路、宏观经济这些枯燥概念，直接嵌进游戏规则里让你边玩边懂，还能让 AI Agent 照着你的主题现做一款新游戏。

**仓库信息**
- 地址：https://github.com/HKUDS/Game-Anything
- 类目：应用项目 ｜ 语言：JavaScript ｜ Stars：8.4k（8392）｜ 近期增量：建库 13 天 ≈4,596 周估
- 协议：MIT ｜ 官网 / 文档：agx.cool 为 AGX Agent 原生游戏平台主页，内置 GameHub 游戏目录与素材库；README 提供 npx 一键初始化、22 款游戏清单、Native/Guided 两种生成模式与 AI 实践指南，配有 CI（test.yml）、npm 包与中/英/土/葡/韩多语言文档。

**核心功能**
- **在决策中学习，而非答题**：核心理念是 Learn by Playing：知识被嵌入游戏规则本身（如《Twelve Months at the Bank》里你设定利率、观察降息后该不该买股票），玩家靠做决策运用概念，而不是做被动选择题。
- **22 款游戏 + GameHub 素材库**：围绕算法（Big-O 仓库分拣）、电路（点亮小镇）、生态、经济等主题提供 22 款浏览器游戏；AGX 平台的 GameHub 支持中英双语搜索、试玩时长与玩家模式标注，素材库提供雨声、3D 模型与可改源码。
- **让 Agent 生成游戏**：提供 Native 与 Guided 两种模式，你对 Agent 说要学什么，它写脚本、做动画、配乐并校验导出；第一轮可玩即分享本地链接，完整验证后再正式交付；还可对接 Vibe-Trading 等智能体做策略回测。
- **面向开发者的可扩展设计**：提供 PettingZoo 并行游戏接口用于策略对比、GameHub 提交流程（做游戏→提 PR→全员共享）、`ga shots` 截图命令；CI、npm 包与多语言 README 齐备，社区日更十余条 PR。

**技术栈**
JavaScript / TypeScript 前端游戏；Node.js 20.10+ 与 Python 3.10+ 运行时；npx game-anything init 脚手架；PettingZoo 多智能体环境接口；npm 分发；GitHub Actions CI（test.yml）；MIT。

**适用场景**
想把抽象概念做成可玩课件的教师与科普作者；研究游戏化学习、LLM 自动生成游戏的研究者；想让 Agent 快速产出互动原型的产品团队；需要可交互多智能体环境（PettingZoo）做强化学习实验的人。

**推荐理由**
- **把『做中学』做成可运行的产品**：不是口号而是 22 款能直接玩的游戏 + 素材库 + Agent 生成闭环，知识嵌在规则里；南京大学 HKUDS 团队出品（同团队有 CLI-Anything、DeepTutor），MIT 授权、多语言、CI 与活跃社区都是质量信号。
- **生成与分享的完整闭环**：从『说一句话生成游戏』到 GameHub 提交 PR 全员共享，再到 PettingZoo 策略评测，形成学习—创造—验证—分享闭环；建库 13 天破 8.4k 星、更新极勤，热度与迭代速度兼具。

> **注意**：MIT；建库仅 13 天，属早期项目，游戏数量与生成质量仍在快速迭代；Agent 生成模式依赖外部大模型与 Node/Python 环境，实际效果受模型能力影响；部分主题（如金融交易）游戏仅用于教学演示、不构成投资建议；Python 侧依赖 PettingZoo 生态。

> **一句话理解**：它像一座『可以进去玩的博物馆』：想搞懂电路，不是读课本讲串联并联，而是直接进《点亮小镇》摆电线、看保险丝为什么会烧；想学大 O，就去仓库里分拣包裹，玩几局自然就懂了复杂度。

---

## 3. nvdriver —— 纯 Rust 写的 NVIDIA 开源内核驱动

**一句话简介**：给 NVIDIA 显卡换一颗开源『心脏』：纯 Rust 从零写的内核驱动，不改一行业务代码就能跑 PyTorch、nvidia-smi 和 Vulkan，还顺手解开厂商锁着的算力与超频限制。

**仓库信息**
- 地址：https://github.com/nvdriver/nvdriver
- 类目：工程实践 ｜ 语言：Rust ｜ Stars：9.5k（9474）｜ 近期增量：建库 22 天 ≈3,138 周估
- 协议：MIT ｜ 官网 / 文档：README 详述支持矩阵（Maxwell→Rubin）、CUDA/Vulkan/显示栈兼容与大量实测基准；docs/ 下有 V100 笔记、PARITY_AND_UNLOCKS、AUTO_TUNE 自动调频与多份现场测试报告；6 个正式 release，另有 Windows 版独立仓库。

**核心功能**
- **#![no_std] Rust 内核驱动**：nvidia_rs.ko 从零实现 PCI/MMU、Pre-GSP 与 GSP-RM 引导、NVML 遥测、时钟/功耗/温控、NVENC/NVDEC、多卡 P2P/NVLink/RDMA、S3/RTD3 挂起，x86_64 与 arm64 双架构，覆盖 Maxwell、Pascal、Volta 到 Turing/Ampere/Hopper/Blackwell/Rubin。
- **不改用户态即可平替**：直接兼容原版 libcuda.so、nvidia-smi、PyTorch、cuDNN、NCCL、llama.cpp 与 Vulkan/OpenGL 栈；77/77 CUDA Parity 检查通过，8×V100 上 PyTorch/NCCL AllReduce 达 59.71GB/s、NVLink 双向 96.43GB/s，实测与闭源驱动持平或更快。
- **解开厂商软件锁**：默认开启 Resizable BAR1 与 P2P、NVENC 会话解锁（实测 12/12 并发 vs 闭源 8/12）、矿卡全算力、无 GRID 许可的 vGPU/SR-IOV、非 root 硬件性能剖析、免重启 ECC 切换；V100 空闲功耗从 42W 降到 25.83W（-38.5%）。
- **自动调频与完整遥测**：配套纯 Rust 零依赖的 nvdriver-tune 做逐卡自动校准（硬件 ID 绑定配置 + /dev/kmsg 故障棘轮）；暴露 lm-sensors/nvtop/Prometheus 可采的 hwmon 传感器，并提供 HBM2/GDDR5X 时序调参与实时功耗曲线。

**技术栈**
纯 Rust #![no_std] Linux 内核模块（nvidia_rs.ko + modeset/drm/peermem 伴随模块）；CONFIG_MODVERSIONS 桥接原版 nvidia-uvm/modeset/drm；x86_64 + arm64；Vulkan/OpenGL/Wayland/X11/KMS；CUDA/NVML/NVENC/NVDEC 兼容层；MIT。

**适用场景**
想在 Linux 上摆脱闭源驱动束缚、追求可审计内核栈的开发者与运维；数据中心用 Tesla V100/A100 跑推理、想解锁 HBM 频率与 P2P 带宽的团队；手里有矿卡（CMP 系列）想恢复全算力的玩家；研究 Rust 系统编程与 GPU 驱动的高手。

**推荐理由**
- **罕见的全栈重写且可平替**：用纯 Rust 从零重写 NVIDIA 内核驱动并真正做到 CUDA/图形/显示全栈可用，是有的重要开源尝试；README 给出与闭源 580.178.04 的逐项对比表和 8×V100 裸机实测，工程严谨度远超一般玩票项目。
- **把『开放』落到算力与功耗**：不仅开源，还解开厂商的软件限制（P2P、NVENC 会话、矿卡算力、vGPU 授权），并给出空闲功耗降 38.5%、HBM 带宽 +26.2% 等可复现数据；建库 22 天破 9.5k 星、日更活跃，社区关注度高。

> **注意**：MIT；这是 Linux 驱动仓库（Windows 版在 nvdriver/nvdriver-windows）；覆盖多代 GPU 但成熟度不一，Pre-GSP（Maxwell~Volta）与 GSP-RM 支持程度不同，生产环境使用需自行充分验证；超频/解锁属 opt-in、有硬件风险，工具自带故障防护但非零风险；仍有 392 个 open issue，属快速迭代中的项目。

> **一句话理解**：它像给显卡装了一颗自己写的『发动机 ECU』：你不换车（PyTorch、nvidia-smi、游戏照常用），但换了控制核心后，原本被厂家用软件锁住的马力（NVENC 并发、矿卡算力、超频）都能放开，空闲时油耗还更低。

---

## 4. tdl-next —— Rust 重写的 Telegram 媒体传输 CLI

**一句话简介**：经典下载工具 tdl 的 Rust 新生版：在终端里用一条命令把 Telegram 频道里的视频、音乐批量拉下来，快、能续传、还能边下边播，配一个好看的 TUI。

**仓库信息**
- 地址：https://github.com/beautifulrem/tdl-next
- 类目：工程实践 ｜ 语言：Rust ｜ Stars：3.0k（3027）｜ 近期增量：建库 23 天 ≈951 周估
- 协议：AGPL-3.0 ｜ 官网 / 文档：README 给出 CLI 安装与 download/upload/forward/export/stream 全套用法、TUI 演示与配置说明；docs/ 有专题文档、CHANGELOG、README_zh 中文版，配 GitHub Actions CI、npm 包 tdl-next、11 个 release 与 linux.do 社区支持。

**核心功能**
- **Rust 重写、快且省资源**：作为 iyear/tdl 的 Rust 重写版，保留原有命令手感的同时追求更高吞吐与更低内存占用；单二进制分发，无需 Python 等运行时依赖。
- **传输能力全覆盖**：支持 download / upload / forward / export / stream 五种操作，可批量处理 Telegram 对话与频道媒体，具备断点续传与并发传输能力，适合大批量媒体归档。
- **TUI 与流式播放**：提供终端图形界面（TUI）实时显示进度，支持直接流式播放远端媒体，不必先完整下载；同时保留脚本化所需的命令行接口。
- **工程质量信号齐全**：GitHub Actions CI 常绿、npm 包 tdl-next 发布、11 个正式 release、CHANGELOG 与中英双语文档齐备；issues 仅个位数，维护节奏紧凑。

**技术栈**
Rust 单二进制；Telegram MTProto 客户端实现；TUI 终端界面 + CLI；断点续传与并发下载；stream 流式播放；GitHub Actions CI + npm 分发；AGPL-3.0。

**适用场景**
需要批量归档 Telegram 频道/群组媒体（视频、音频、文档）的用户；偏好终端工作流、想要可脚本化下载工具的效率玩家；嫌原版 tdl 资源占用高、想试 Rust 实现的开发者；需要边下边播而不占满磁盘的场景。

**推荐理由**
- **站在成熟工具肩上重写**：基于广受好评的 iyear/tdl 做 Rust 重写，既继承了经过验证的功能与命令体系，又换来更快更省的执行效率；CI、npm、release、双语文档一应俱全，工程完成度高。
- **功能与体验兼顾**：下载/上传/转发/导出/流式播放全覆盖 + 断点续传 + TUI，既满足批量归档的硬需求，也照顾交互式体验；建库 23 天破 3.0k 星，显示对高性能 Telegram 工具的持续需求。

> **注意**：AGPL-3.0；依赖用户自己的 Telegram API 凭据（api_id/api_hash），使用前需在 Telegram 官网申请；批量下载大量媒体受 Telegram 服务端速率限制与账号风控影响；作为重写版，命令语义与原版 tdl 存在细微差异，迁移时需查 CHANGELOG；建库仅 23 天，仍在快速迭代。

> **一句话理解**：它像一个跑得更快、胃口更小的『搬运工』：你把 Telegram 频道里成百上千条视频的地址给它，它就在终端里排队搬回家，中途断了还能接着搬，甚至不用搬完就能先打开看。

---

## 5. Omega —— 面向长跑型 Agent 团队的框架

**一句话简介**：给 Agent 团队一个『长期上班的地方』：不是跑一次就结束，而是让多个 Agent 围绕目标持续运转、分工协作、从经验里自我改进，还自带文档站和 Docker 一键部署。

**仓库信息**
- 地址：https://github.com/future-agi/omega
- 类目：AI Agent ｜ 语言：TypeScript ｜ Stars：2.1k（2059）｜ 近期增量：建库 9 天 ≈1,658 周估
- 协议：Apache-2.0 ｜ 官网 / 文档：docs.futureagi.com/docs/omega/ 为完整文档站（安装、快速上手、Docker 部署）；README 提供 60 秒 Quickstart、npm 安装与 Python 客户端说明，标徽显示 Node ≥22.18、TypeScript 框架 + Python 客户端、Docker Compose ready，8 个 release。

**核心功能**
- **为长运行、主动式 Agent 而生**：定位是 Next-generation framework for long-running, proactive, ever-running agent teams——Agent 团队围绕目标持续运行、主动推进，而非一次性任务调用后即终止。
- **面向目标的自我改进**：框架设计围绕 goal achievement 与 self-improve：多个 Agent 分工协作、积累经验并迭代策略，适合需要跨会话、长时间推进的复杂任务。
- **TypeScript 内核 + Python 客户端**：框架本体用 TypeScript（Node ≥22.18），同时提供 Python 客户端，兼顾生态广度与扩展便利；npx / npm 安装，60 秒即可跑通 Quickstart。
- **部署与工程化就绪**：Docker Compose ready，附带完整文档站、安装/部署/快速上手指南与 8 个正式 release，便于从本地试验平滑过渡到服务化部署。

**技术栈**
TypeScript 框架（Node ≥22.18）；Python 客户端；npm 安装与分发；Docker Compose 部署；多 Agent 编排与目标驱动自我改进机制；Apache-2.0。

**适用场景**
需要多个 Agent 长期协作完成复杂目标的团队；构建主动式、持续性自动化（如长期研究、持续运维）的开发者；想要带文档站与容器部署的 Agent 编排框架的人；同时用 TS 与 Python 技术栈、需要跨语言客户端的项目。

**推荐理由**
- **切中『长运行 Agent』这一前沿方向**：区别于一次性调用，Omega 聚焦让 Agent 团队持续运转、主动推进与自我改进，契合当前 Agent 基础设施从『单次任务』走向『长期自治』的趋势；文档站、Python 客户端与 Docker 部署齐备。
- **开箱即用的工程化基线**：60 秒 Quickstart、npm 安装、8 个 release 与 Docker Compose 让上手和部署成本低；建库仅 9 天破 2k 星、周均约 1,658，是本期增速最高的新面孔之一。

> **注意**：Apache-2.0；建库仅 9 天，属非常早期项目，API 与架构可能快速变动，生产使用需谨慎评估；长运行/自我改进能力依赖底层模型与工具链，实际效果受配置影响；Node ≥22.18 版本要求较高；『自我改进』为框架设计目标，需自行验证在具体任务上的收益。

> **一句话理解**：它像给一群 Agent 建了一座『长期运转的办公室』：普通框架是叫它们来干一票就下班，Omega 让它们围着同一个目标一直上班、彼此接力、还能把干过的经验记下来越做越好。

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

- 取数说明：Trending 日榜 13 条、周榜 16 条，但可用新增极少——日/周榜几乎全是技能合集（mattpocock/skills、google-gemini/gemini-skills、obra/superpowers）、教程（shanraisshan/claude-code-best-practice）、用途敏感（Decepticon、Hentai-Park）、NOASSERTION 与已推回潮（openpilot、trivy、LangBot、worldmonitor、basalt、magnitude）；5 个入选全部来自 Search API 补池（10 组 created:> / topic:llm-inference / cli / rust / agent-framework / desktop-app / self-hosted / ocr 等查询），增量按『总 star ÷ 建库日历天数 × 7』估算并标注『周估』。
- 类目配置：应用 2 / 算法模型 0 / 工程 2 / Agent 1，覆盖 3 个类目且单类目不超过 2 个。本期主线是『把能力做小、做深、做开放』——0.5MB 的原生远程桌面、让 Agent 现做游戏的寓教于乐平台、纯 Rust 的 NVIDIA 开源驱动、Rust 重写的 Telegram 传输 CLI，以及面向长跑型团队的 Agent 框架。
- 算法/模型类目本期空缺：补池中仅 HKUDS/Game-Anything（已归入应用）、BaaRai/ARTEX（自主渗透、用途敏感）、bojieli/ai-infra-book（书稿）等，无满足『总 star ≥1000 + 周增 ≥300 + 30 天内活跃 + License 明确 + 非技能/教程』的独立算法项目，按『宁缺毋滥』原则不硬凑。
- 全部入选均核验：总 stars ≥1000、最近 30 天内有提交、非 fork、License 明确、README 正文完整，并与 archive/index.json 历史 232 个仓库零重复（本期为第 48 期）。五个项目均有官网 / 文档站 / CI / 正式 release 等多项质量信号。

**本期按规则排除的候选**

- 技能 / 插件 / 资源聚合 / 教程合集排除：mattpocock/skills（日榜 +1,243）、google-gemini/gemini-skills（日榜 +718）、obra/superpowers（日榜 +712）、shanraisshan/claude-code-best-practice（日榜 +1,184 / 周榜 +3,360，教程）、Leonxlnx/cinetic（日榜 +677 / 周榜 +1,599，自述『motion design skill for coding agents』，技能类）、heydamir/unslop（CC-BY-4.0 内容许可，技能分发）等。
- License 缺失 / NOASSERTION 排除：openai/plugins（NULL，日榜 +1,136 / 周榜 +3,250）、mksglu/context-mode（周榜 +6,346）、zed-industries/gpui（周榜 +2,593）、NousResearch/hermes-agent（周榜 +3,924）、Gathin23/cleanyourtv、Ebony-Vinyl/dsh-our-free-model（免费令牌中转）等，口径一致不破例。
- 用途敏感 / 合规灰区排除：BitterSecurity/Decepticon（周榜 +8,898，自主红队黑客）、twobirdsfly/Hentai-Park（周榜 +12,361，成人内容）、BaaRai/ARTEX（自主渗透）、gary23w/f-ck_data_brokers（数据抓取用途存疑）、vAPI-Network/vapi-network（加密支付灰区）、peach-mitao/peach（成人内容）等。
- 书稿 / 空壳 / 同构话术排除：bojieli/ai-infra-book（AI 基础设施书稿）、eternity4719/HowToLiveBetter（文档合集）、QingYunA/answer-me-with-html（skill 分发）；storytold 整族（photocraft/pdfcraft/filmcraft 等）与 hindsightai/hindsight（第 1 期 vectorize-io/hindsight 的组织迁移同仓库）继续按既有口径排除。
- 已推送回潮 / 合格让位：commaai/openpilot、aquasecurity/trivy（第 47 期，日榜 +719 / +323）、langbot-app/LangBot（第 41 期，周榜 +3,197）、Ray-lea/Argus（第 41 期，周榜 +11,510）、koala73/worldmonitor（第 42 期）、magnitudedev/magnitude（第 2 期）、stablyai/orca（第 1 期）等均为已推回潮；anmolkapil/plexo（6.3k，多网聚合下载）、RMvdesi/obsidian-prism（5.9k，Antigravity UI 套件）、grapedjuice/ytm-rs（5.1k，YouTube 音乐 TUI）合格但类目配额让位。

---

*本期由 WorkBuddy 每日 GitHub 精选任务自动生成 · 数据截至 2026-12-19 · 归档仓库：https://github.com/luyao-appleaccount/github-daily-archive*
