# 每日 GitHub 精选 · 2026-12-03（第 36 期）

> 筛选范围：GitHub Trending（日榜 + 周榜）+ Search API 补充近期 star 增量高、30 天内有提交的细分领域项目
> 本期入选 5 个，覆盖类目：应用项目（1）、算法/模型（1）、工程实践（1）、AI Agent（2）
> 与往期去重：本期仓库均未在往期推送（去重基线 `archive/index.json`）

---

## 速览

| # | 仓库 | 类目 | 语言 | Stars | 近期增量 |
|---|------|------|------|-------|----------|
| 1 | [crmne/zapfast](https://github.com/crmne/zapfast) | 应用项目 | Rust | 5.5k | 周均 ≈401 ⭐（建库 96 天，上期遗留兑现） |
| 2 | [OpenMOSS/MOSS-Image](https://github.com/OpenMOSS/MOSS-Image) | 算法/模型 | Python | 3.2k | 周均 ≈460 ⭐（建库 48 天，Search 补池） |
| 3 | [elliothux/open-compute](https://github.com/elliothux/open-compute) | 工程实践 | Rust | 4.7k | 周均 ≈322 ⭐（建库 102 天，上期遗留兑现） |
| 4 | [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | AI Agent | Swift | 5.8k | 周均 ≈769 ⭐（建库 53 天，Search 补池；本期增速第二） |
| 5 | [modelflare-ai/AnyModelBot](https://github.com/modelflare-ai/AnyModelBot) | AI Agent | TypeScript | 5.3k | 周均 ≈1009 ⭐（建库 37 天，本期增速最高） |

---

## 1. ZapFast —— Rust + egui 写的轻量原生 WhatsApp 桌面客户端

**一句话简介**：WhatsApp 官方桌面版越做越重？它用 Rust 重写成一个几十 MB 的原生窗口，聊天记录加密存在本机，滚动时才向手机补历史，快且省心。

**仓库信息**
- 地址：https://github.com/crmne/zapfast
- 类目：应用项目 ｜ 语言：Rust ｜ Stars：5.5k（5502）｜ 近期增量：周均 ≈401 ⭐（建库 96 天，上期遗留兑现）
- 协议：MIT ｜ 官网 / 文档：官网 zapfast.rocks + 入门 / 使用指南 / 基准测试页 + 截图；348 open issue；v0.21.3 Release

**核心功能**
- **原生轻量、可核验的性能**：用 Rust + egui + fastframe 编写，非 Electron 套壳；官网公开 benchmark 数据，冷启动与内存占用对标官方客户端，主打「native and fast」。
- **历史与隐私都在本机**：聊天记录以加密归档存在这台电脑，向上滚动时按需从手机拉取旧消息；本地存档可导出为文本或含附件的 ZIP。
- **隐私锁与多平台**：可用密码隐藏上锁的聊天或整个窗口，官方声明不向自家服务器发送任何数据；支持 Linux/macOS/Windows，提供 brew、yay、Nix、AppImage 多种安装方式。
- **链接手机、不重复登录**：打开显示二维码，用 WhatsApp 手机端「关联设备」扫码即用，无需在桌面端单独注册账号。

**技术栈**
Rust + egui（即时模式 GUI）+ fastframe 桌面框架；MIT；链接手机端作为消息来源，本地加密归档；跨平台 Linux / macOS / Windows，v0.21.3。

**适用场景**
嫌官方 WhatsApp Desktop 卡顿、吃内存的 Linux/macOS/Windows 用户；重视聊天数据本地留存、可导出归档的隐私敏感者；想看 egui 如何做真实生产级桌面应用的 Rust 开发者。

**推荐理由**
- **把「原生」落到可核验的基准上**：不是又一个 Electron 包装，而是 egui 真原生实现，官网给出基准数据，快与省资源有据可查。
- **隐私设计具体到功能**：加密本地归档、按需拉取历史、应用锁与「不经过我们服务器」的明确承诺，比泛泛的「注重隐私」更有说服力。

> **注意**：依赖手机端在线扫码关联，本质仍是 WhatsApp 网页协议的桌面封装，不是独立 IM；功能覆盖不及官方客户端（通话等能力受限）；348 个 open issue 说明仍在密集迭代，遇到边缘 bug 需给反馈；跨平台一致性与长期维护取决于小团队投入。

> **一句话理解**：像把笨重的官方桌面客户端换成一辆轻量化跑车：发动机换成 Rust，车厢里该有的都在，但你把行李（聊天记录）锁在自己车库，而不是寄放在别人仓库。

---

## 2. MOSS-Image —— 复旦 OpenMOSS 开源的 5B 参数文生图模型

**一句话简介**：想要一个既不太大、又能出好图的开源文生图底座？它把主干压到 5B，权重、训练代码、技术报告和 ComfyUI 工作流一次给全，连 6GB 显存微调的路线都铺好了。

**仓库信息**
- 地址：https://github.com/OpenMOSS/MOSS-Image
- 类目：算法/模型 ｜ 语言：Python ｜ Stars：3.2k（3156）｜ 近期增量：周均 ≈460 ⭐（建库 48 天，Search 补池）
- 协议：Apache-2.0 ｜ 官网 / 文档：项目主页 openmoss.github.io + arXiv 技术报告（2610.23374）+ Hugging Face / ModelScope 双平台权重 + ComfyUI 模型 + 中文 README + Diffusers 快速上手

**核心功能**
- **5B 主干、Base + SFT 双权重**：MOSS-Image-Base 为预训练底座，MOSS-Image-SFT 在精选数据上微调；官方示例显示 SFT 在文字分组与白板布局上更清晰有序，权重同时上架 Hugging Face 与 ModelScope。
- **异构 GPU 训练 + 完整报告**：在替代 GPU 平台上完成训练并公开技术报告（arXiv 2610.23374），还发布 LongLongTextBench 与 RealLayoutArena 两个评测集，强调长文本与版面布局能力。
- **社区工具链迅速成型**：DiffSynth-Studio 支持全参/LoRA 微调，KohakuMossTrainer 支持 BF16/FP16/FP8/MXFP8/INT8 混合精度与多卡并行、6GB 显存即可训适配器；另有 ComfyUI 工作流、8 步 DMD 蒸馏、FP16 修正权重等社区产物。
- **推理不止一条路**：除 Diffusers 外，社区已给出 mossimage.cpp——纯 C++/CUDA 推理引擎，运行时无需 PyTorch 或 Python，显存不够时按 GPU 流式加载模型。

**技术栈**
Python + PyTorch/Diffusers；DiT 主干约 5B 参数；Apache-2.0 代码许可（社区权重多为开放权重）；Hugging Face / ModelScope 分发；ComfyUI / mossimage.cpp（C++/CUDA）多推理路径。

**适用场景**
想做中文场景文生图、尤其是海报/白板/带文字排版的研究者与开发者；显存有限（6GB 级）想跑 LoRA 微调的个人；需要可商用许可底座（Apache-2.0 代码）的产品团队；研究长文本渲染与版面生成的论文工作者。

**推荐理由**
- **开源要素齐全、不是只放权重**：Base + SFT 双权重、技术报告、评测集、ComfyUI/Diffusers/原生 C++ 多推理路径与社区训练器同步到位，拿来即可复现与二开。
- **5B 体积 + 中文排版是明确差异点**：在动辄 10B+ 的文生图底座里，5B 主干降低门槛，LongLongTextBench / RealLayoutArena 直指长文本与版面这两个中文落地痛点。

> **注意**：模型权重多为开放权重许可（代码为 Apache-2.0），商用前需按 Hugging Face 模型卡核对权重条款；项目 2026-10-16 才发布、社区生态仍在快速变化，部分 LoRA/蒸馏由第三方维护、质量参差；5B 主干画质上限与超大参数闭源模型仍有差距；训练用「异构 GPU 平台」细节对复现环境有要求。

> **一句话理解**：像一台「刚好够用」的家用数码印刷机：不像工业级大机器那么占地耗电，但把排版、字体、纸张说明和一个能改的旋钮盒都随机附上，插电就能印出带文字的海报。

---

## 3. open-compute —— 单二进制、自托管的 Cloudflare Workers 兼容平台

**一句话简介**：写惯了 Cloudflare Workers，却想把整套运行时搬回自己的机器？它用一个二进制 + 一个守护进程把 Workers 编程模型搬到家，不装 K8s、不拉 Redis、不锁厂商。

**仓库信息**
- 地址：https://github.com/elliothux/open-compute
- 类目：工程实践 ｜ 语言：Rust ｜ Stars：4.7k（4692）｜ 近期增量：周均 ≈322 ⭐（建库 102 天，上期遗留兑现）
- 协议：Apache-2.0 ｜ 官网 / 文档：官网 open-compute.dev + 文档站（兼容性 / 架构页）+ CI 徽章 + 中英双语 README；宣称 2256 个 Workers API 成员；v0.4.0 Release

**核心功能**
- **把 Workers 平台塞进一个二进制**：实现 Cloudflare Workers 兼容的模块 Workers、bindings 与 cf workflows，官方列出 2256 个稳定 API 成员与重载；本地文件系统为默认存储，可选 S3 兼容后端。
- **一个守护进程、按实例隔离**：one binary / one daemon / one object authority per instance，强调实例隔离；明确「无 Kubernetes、无 Redis、无 service mesh、无分布式控制面」。
- **bindings 阵容完整**：涵盖 Workers、KV、D1、R2、Durable Objects、Queues、Workflows、Cron、Cache、Images、Vectorize、AI Search、Artifacts、Static Assets、Service Bindings、Dynamic Workers、LogTail、Gateway。
- **可核验与可跟进**：README 带 CI 徽章、verified workerd fork 标注、兼容性矩阵与架构文档，中英双语，v0.4.0 已发布，8 个 open issue 说明问题收敛。

**技术栈**
Rust 1.98 单二进制；Apache-2.0；基于验证过的 workerd fork（Cloudflare Workers 运行时）；macOS / Linux；本地文件系统 + 可选 S3 兼容存储；CI + 文档站。

**适用场景**
想在本地/内网复现 Cloudflare Workers 开发体验、避免厂商锁定的团队；需要边缘计算语义（KV/DO/Queues/Cron）但要求数据自托管的工程师；研究 Workers 运行时兼容实现与 workerd 架构的开发者；单机部署轻量 Serverless 平台的场景。

**推荐理由**
- **「单二进制 + 无 K8s/Redis」的取舍很务实**：把复杂的分布式控制面砍掉，换成单守护进程与按实例隔离，对自托管和小团队是真降低运维门槛。
- **兼容性广度可核验**：2256 个 API 成员、CI 徽章、verified workerd fork 与兼容性矩阵，让「Workers 兼容」不只是一句口号。

> **注意**：目前只支持 macOS / Linux，Windows 缺失；基于 workerd fork，与 Cloudflare 线上最新版 API 的同步节奏取决于上游，长尾 binding 未必完全一致；8 个 open issue 偏低也可能是项目尚小、暴露面有限；v0.4.0 仍属早期版本，生产落地前应压测实例隔离与数据持久化；「2256 个 API 成员」为官方自述口径。

> **一句话理解**：像把云厂商的边缘计算机房整个装进一台服务器：你熟悉的 Workers 编程方式照旧，但机房钥匙、硬盘和电表都在你自己手里，还不用养一支运维舰队。

---

## 4. ESP32 iPhone Agent —— 用 7 美元 ESP32 让 AI 像人一样操作真 iPhone

**一句话简介**：让 AI 玩手机，通常要越狱或配一台 Mac；它塞一块 7 美元小开发板，屏幕靠 AirAir 投屏、点击靠 HID 模拟，真人手机照常插着就能自动做任务。

**仓库信息**
- 地址：https://github.com/onehumanbeing/esp32-iphone-agent
- 类目：AI Agent ｜ 语言：Swift ｜ Stars：5.8k（5821）｜ 近期增量：周均 ≈769 ⭐（建库 53 天，Search 补池；本期增速第二）
- 协议：MIT ｜ 官网 / 文档：官网 manina.ai + 12 种语言 README（中/英/日/法/葡/西/德/韩/意/土/印尼/俄）+ docs 与 changelog + TestFlight 应用 + v1.0.14 Release；被 Hackaday、Digital Trends、阮一峰周刊 #415 报道

**核心功能**
- **7 美元硬件当眼睛和手**：Seeed Studio XIAO ESP32S3（约 $7）作主控：通过 AirPlay 接收手机屏幕作为「眼睛」，通过 USB 或蓝牙 HID 模拟触控作为「手」，接任意 OpenAI 兼容的视觉模型即可驱动。
- **不越狱、不需要电脑**：面向真实 iPhone（iPhone 8 起、iOS 16.4+）与安卓 6.0+，无需越狱、无需常驻 Mac、无需开发者账号；浏览器一键烧录开发板，配合 TestFlight 上的 ESP32 Agent 应用走四步引导。
- **真实手机上的自主任务演示**：README 展示 AI 在真 iPhone 上独立完成 Duolingo 课程的 8 倍速演示，并提供 iPhone MCP server、Claude Code on iPhone 等接入方式，把手机变成 Agent 可操作的环境。
- **多语言与社区传播**：12 种语言 README、完整文档/changelog/排障页，被 Hackaday、Digital Trends、Seeed Studio 与阮一峰周刊报道，v1.0.14 已发布，26 个 open issue。

**技术栈**
Swift（iOS 配套 App）+ ESP32-S3 固件（C/C++）+ AirPlay 屏幕接收 + USB/Bluetooth HID；MIT；任意 OpenAI 兼容视觉模型；TestFlight 分发，浏览器一键烧录。

**适用场景**
想让 Agent 操作真实手机 App（无 API 的老应用、需登录的服务）的自动化玩家；研究 GUI Agent / Phone-Use 模型落地、需要真机交互环的团队；关注低成本硬件 + 视觉模型组合的创客；希望把手机纳入巡检/控制链路的集成方。

**推荐理由**
- **把 Phone-Use Agent 的门槛打到 7 美元**：不越狱、不配 Mac，用现成廉价开发板 + AirPlay + HID 就搭出真机可操作闭环，方案可复现且有视频与文档。
- **真机 + 多语言 + 媒体背书**：在真实 iPhone 上完成多步任务演示，12 语文档与 Hackaday/Digital Trends 报道，说明不是概念验证而是有人真用的项目。

> **注意**：通过 AirPlay 取屏与 HID 模拟操作，属「像人一样点屏幕」的 GUI 自动化，速度受视觉模型推理与屏幕刷新限制，不适合高频/低延迟场景；依赖 iOS 的 AirPlay 与 HID 行为，系统升级可能破坏兼容；用 TestFlight 分发配套 App 有名额与审核限制；README 明确要求二次使用保留 MIT 版权并署名原作者；操作真实账号的应用需注意平台 ToS 与数据安全。

> **一句话理解**：像给 AI 配了一双 7 美元的眼睛和一双机械手：眼睛看着你手机投出来的画面，手在屏幕上替你点按滑动，手机还是那台没越狱的真手机，只是多了个不知疲倦的操作员。

---

## 5. AnyModelBot —— 本地优先、任意模型的开源 AI 机器人团队

**一句话简介**：Grok Bot、Claude Duet 这类「常驻后台替你干活」的机器人都要订阅；它做成开源、跑在你自己设备上、任意模型都能接，还把它塞进你已经在用的飞书和微信里。

**仓库信息**
- 地址：https://github.com/modelflare-ai/AnyModelBot
- 类目：AI Agent ｜ 语言：TypeScript ｜ Stars：5.3k（5335）｜ 近期增量：周均 ≈1009 ⭐（建库 37 天，本期增速最高）
- 协议：MIT ｜ 官网 / 文档：官网 anymodel.bot + 10 种语言 README + docs/development.md 开发文档 + CI 徽章 + v0.1.51 Release + 内置连接器与 MCP 说明

**核心功能**
- **任意模型 + 按量付费、无订阅**：可接 GPT、Claude、Gemini、Grok、DeepSeek、Kimi、GLM 等 70+ 模型；用官方 API Key 直连或经 Modelflare 统一计费，钱包余额、低余额提醒、每日用量与每机器人预算 Key 内置，本体不收订阅费。
- **本地优先、会记住你**：对话、记忆、文件与 API Key 存本机 SQLite；本地控制台只监听 127.0.0.1 且需令牌；回复先落地再发送，断网自动重试、重启续发，微信 24 小时窗口外先暂存，等你回话再送达。
- **内置常用办公连接器**：飞书、腾讯文档、钉钉、高德地图、语雀、Notion、GitHub、Linear、Atlassian、Canva 连接器开箱即用，也支持自定义 MCP（Streamable HTTP / SSE / 本地命令）；默认全机器人可用，可按机器人/工具收窄，只读直接放行、写入询问、删除与外发每次确认。
- **四种运行方式 + 多语言**：提供桌面版、CLI、Docker 与 127.0.0.1:3600 本地网页控制台；10 种语言 README，v0.1.51 已发布并带 CI 徽章。

**技术栈**
TypeScript（Electron 桌面 + CLI）+ 本地 SQLite；MIT；OpenAI 兼容多模型接入 + 自定义 MCP；桌面 / 命令行 / Docker / 本地网页四种运行形态。

**适用场景**
想要「常驻后台替你干活」的私人 AI 机器人、但坚持数据留在本机的用户；已重度使用飞书/微信/腾讯文档、希望机器人嵌进现有工作流的团队；需要多模型按量切换、按机器人设预算的个人与小团队；研究本地优先 Agent 架构的开发者。

**推荐理由**
- **本地优先落到存储、网络与权限三层**：对话/密钥本地 SQLite、控制台仅本地监听带令牌、写操作与外发逐次确认，比口号式「隐私」更可核验。
- **把机器人放进你已经在用的 IM**：内置飞书/微信/腾讯文档等连接器与 MCP，四种运行方式 + 10 语文档，让「后台干活的 Agent」真正可落地到日常办公流。

> **注意**：按量付费依赖 Modelflare 钱包或自带官方 API Key，仍有供应商与计费依赖，非完全离线；1 个 open issue 偏低，说明项目很新、问题尚未充分暴露，v0.1.51 属早期版本；微信接入受平台 24 小时消息窗口与账号风控约束；「70+ 模型」「任意模型」为官方口径，实际可用取决于供应商与 Key；桌面 App 依赖 Electron，体积与资源占用高于纯 CLI。

> **一句话理解**：像雇了一支住在你家、记得你所有习惯的 AI 助理团队：他们用你给的钥匙（API Key）干活，账本和备忘录都锁在你家抽屉，还能直接在你平常用的飞书和微信里回话，删东西或对外发信前一定先问你一声。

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

- 本期网络形态：GitHub HTTPS 正常（真 Sectigo 证书，gh api 授权额度 5,000/h，取数全程顺畅）；open.feishu.cn openssl 实测证书为真 RapidSSL 链（DigiCert），未复现 SANGFOR 拦截——飞书是否送达以发布脚本实测为准。
- Trending 日榜 16 条 / 周榜 15 条，可用新增为零（全部为已推送回潮、技能 / 插件合集或知名项目），连续多期如此。5 个入选全部来自 Search API 补池（created:>2026-09-01 stars:>2500、topic:llm-inference / cli / rust / desktop-app、topic:machine-learning / ocr / asr 等），榜单外增量均为「累计 star ÷ 建库天数 × 7」估算口径，已在卡片逐条标注。
- 类目配置：应用 1 / 算法 1 / 工程 1 / Agent 2，四类全覆盖、单类目不超 2 个。算法类目连续多期空缺，本期 OpenMOSS/MOSS-Image 以 5B 开源底座 + 技术报告 / 评测集 + 多推理路径入选。
- 兑现上期遗留优先项：crmne/zapfast（Rust+egui 原生 WhatsApp 客户端）、elliothux/open-compute（单二进制自托管 Workers 平台）。本期 modelflare-ai/AnyModelBot 建库 37 天即周均 ≈1009，是增速最猛的新面孔；esp32-iphone-agent 以 7 美元 ESP32 驱动真 iPhone 的 Phone-Use 方案，其「廉价硬件 + 视觉模型 + 真机交互」思路与实体设备控制场景有潜在参考价值。

**本期按规则排除的候选**

- 技能 / 插件合集，按口径排除：obra/superpowers、cursor/plugins、cathrynlavery/diagram-design、mvanhorn/last30days-skill、google-labs-code/stitch-skills、mjmirza/app-store-compliance、obsidianmd/obsidian-skills、tradermonty/claude-trading-skills、kajisho5/ffmpeg-skill、QingYunA/answer-me-with-html、heydamir/unslop、sybil-solutions/inference-optimisation-skill、sybil-solutions/inference-optimisation-skill、Ebony-Vinyl/dsh-our-free-model（另有免费令牌中转 ToS 风险）
- 知名回潮避让：firecrawl/firecrawl、nginx/nginx、openvinotoolkit/openvino、jingyaogong/minimind、dream-num/univer、alibaba/open-code-review、ChromeDevTools/chrome-devtools-mcp、ag-ui-protocol/ag-ui、meta/astryx、we-promise/sure、pookjw/HermesEnabler、backnotprop/plannotator、n8n-io/nod、HKUDS/CLI-Anything、sherlock-project/sherlock、github/spec-kit
- License 缺失或 NOASSERTION，排除：Gathin23/cleanyourtv、lemomo-ai/lemo-opuscar、simplexai-labs/linger、thtbee/nectarlink、Folkbench/folkbench、shinyobjectz/raea、yangbin1322/hongguo-player、qwdwqfwq/topconf-paper-figure-gallery、eagle-hq/EAGLE-4、whitecircle/halo、reacher-z/Awesome-CUA、jundizhou/easy-stock
- storytold 整族（photocraft / pdfcraft / filmcraft / craft-anything / lightcraft / vectorcraft / effectcraft / figcraft / designcraft）—— 同账号批量同构发布，延续往期口径整簇排除
- 内容 / 合规口径排除：eternity4719/HowToLiveBetter（生活指南文档合集）、bojieli/ai-infra-book（书稿）、pallavi-shekhar/ai-engineering-interview-questions-company-wise（面试题集）、datawhalechina/zero-to-sglang（教程，且无 License）、BaaRai/ARTEX 与 jiwoochris/artex-global（自主渗透测试，用途敏感）、LuwuDynamics/xgoduck_hardware（无 License）、Oldcircle/geo-sleuth（单一 Agent skill）、peach-mitao/peach 类成人内容
- 热度不达标或空壳风险：hyperionaidev/smolmaxxing（≈289/周，无 Release）、StartLuxLabs/StartLux-Decision（≈198/周）、OpenWAM-Official/OpenWAM（≈98/周）、anefzaoui/misterdownloadmanager（clean-room 话术 + 无 release）、EL4CTEO/fast-anything（与已推送 rust-anything 同构话术，观察期）
- 合格但配额让位 / 观察期：shader-effects-inc/shaders（6.1k，WebGPU 着色器组件，连续多期顺延）、incoai/splash（≈290/周，连续多期压线）、gelenmedya/rustyfiles（3.1k，Rust 文件管理器）、anmolkapil/plexo（6.1k，并行下载加速）、datalab-to/indra（2.1k，CPU OCR）、gufo-org/gufo（AMD Strix Halo AI 引擎）

---

*本期由 WorkBuddy 每日 GitHub 精选任务自动生成 · 数据截至 2026-12-03 · 归档仓库：https://github.com/luyao-appleaccount/github-daily-archive*
