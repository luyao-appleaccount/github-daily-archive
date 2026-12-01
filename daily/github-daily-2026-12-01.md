# 每日 GitHub 精选 · 2026-12-01（第 34 期）

> 筛选范围：GitHub Trending（日榜 + 周榜）+ Search API 补充近期 star 增量高、30 天内有提交的细分领域项目
> 本期入选 5 个，覆盖类目：应用项目（2）、算法/模型（1）、工程实践（1）、AI Agent（1）
> 与往期去重：本期仓库均未在往期推送（去重基线 `archive/index.json`）

---

## 速览

| # | 仓库 | 类目 | 语言 | Stars | 近期增量 |
|---|------|------|------|-------|----------|
| 1 | [omlahore/RemoveMacAI](https://github.com/omlahore/RemoveMacAI) | 应用项目 | Swift | 6.4k | 周均 ≈711 ⭐（建库 63 天，Search 补池） |
| 2 | [xevrion/hatchzip](https://github.com/xevrion/hatchzip) | 应用项目 | Rust | 3.3k | 周均 ≈560 ⭐（建库 41 天，Search 补池） |
| 3 | [synchopate/llama-modchip](https://github.com/synchopate/llama-modchip) | 算法/模型 | Python | 1.4k | 周均 ≈307 ⭐（建库 33 天，Search 补池，压线达标） |
| 4 | [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | 工程实践 | TypeScript | 2.9k | 周均 ≈1,700 ⭐（建库 12 天，本期增速最高） |
| 5 | [phone-harness/phone-harness](https://github.com/phone-harness/phone-harness) | AI Agent | Python | 6.5k | 周均 ≈394 ⭐（建库 116 天，Search 补池） |

---

## 1. RemoveMacAI —— 一键关停并删除 Mac 上的 Apple Intelligence

**一句话简介**：Apple Intelligence 关不掉、模型删了又自动下回来、还吃掉十几 GB？它把这件事做成一键可撤销的操作：改动前逐项预览，每一个都能单独回滚。

**仓库信息**
- 地址：https://github.com/omlahore/RemoveMacAI
- 类目：应用项目 ｜ 语言：Swift ｜ Stars：6.4k（6398）｜ 近期增量：周均 ≈711 ⭐（建库 63 天，Search 补池）
- 协议：MIT ｜ 官网 / 文档：官网文档站 om lahore.github.io/RemoveMacAI + Homebrew tap + 20 次 Release；The Verge / Ars Technica / The Register / MacRumors 等媒体报道

**核心功能**
- **核心开关：Apple Intelligence**：Siri、Writing Tools、Genmoji、Image Playground、ChatGPT 集成、邮件/信息/Safari/备忘录摘要、内联预测、空间照片、Xcode 预测补全逐项可关；模型删除后阻止再次下载，想保留的功能可单独留下。
- **隐私与烦人设置**：关掉分析、个性化广告、Siri/听写改进、Spotlight 联网结果、Safari 搜索建议、Game Center；还有点壁纸隐藏窗口、桌面小组件、媒体键、iPhone 镜像等一堆「烦人开关」。
- **可回滚的清理**：旧 macOS 安装器、Xcode 缓存、iPhone/iPad 更新文件、Time Machine 本地快照、可选自带应用都能清；默认只动你自己的文件、保留安全余量，每一项改动进撤销历史。
- **App 与 CLI 同一套逻辑**：原生 App 与命令行共享同一份撤销历史；Homebrew tap 一行安装；免费版核心功能全开，Pro（$15/年）负责 macOS 更新后恢复设置与每周清理重建文件。

**技术栈**
Swift 原生 App + CLI（同一程序，共用撤销历史）；MIT；基于 4evy/pared 对 Apple 资产服务与设置键的映射；官网文档站 + Homebrew tap + 20 次 Release。

**适用场景**
想彻底关掉 Apple Intelligence 又怕删不干净的 Mac 用户；对系统弹窗与数据上报敏感的隐私实践者；磁盘吃紧、想回收十几 GB 的 256GB 机型；想学 macOS 系统配置与可逆清理工程实践的 Swift 开发者。

**推荐理由**
- **把「删掉系统 AI」做成可撤销的一键操作**：多数教程要手敲多条 defaults 命令、还容易漏项；它逐项列出将发生的改动、执行前可预览、事后可回滚，且原生 App 与 CLI 共用撤销历史，工程克制感罕见。
- **社区与媒体背书、迭代稳定**：建库 63 天 6.4k star、20 次 Release，The Verge / Ars Technica / The Register / MacRumors 均有报道；核心功能永久免费，Pro 只是自动恢复设置与定期清理的增值项。

> **注意**：macOS 更新可能重置部分设置或重新加入 Apple Intelligence 功能，需重新执行或订阅 Pro 自动恢复；App 未经公证，首次打开要在「系统设置 → 隐私与安全性」点「仍要打开」；删除模型属破坏性操作，务必先确认撤销历史可用；Pro 的定期清理只把文件移到废纸篓、不会自动删除。

> **一句话理解**：像给 Mac 做一次「可逆的减脂手术」：术前把每一项改动列成清单给你过目，切掉的东西都装在标注好的盒子里，后悔了原样装回去。

---

## 2. HatchZip —— 解压大压缩包不再需要两倍磁盘空间

**一句话简介**：180GB 的游戏压缩包解压出 200GB，普通工具得腾出 380GB；HatchZip 从尾部一边解一边把解完的部分删掉，只留刚好够放文件的空间。

**仓库信息**
- 地址：https://github.com/xevrion/hatchzip
- 类目：应用项目 ｜ 语言：Rust ｜ Stars：3.3k（3277）｜ 近期增量：周均 ≈560 ⭐（建库 41 天，Search 补池）
- 协议：MIT OR Apache-2.0 ｜ 官网 / 文档：官网 hatchzip.dev + docs/how-it-works.md + CI + OpenSSF Scorecard + 13 次 Release；README 附满盘场景对照实测

**核心功能**
- **原地解压，省下整份压缩包的 space**：从归档尾部开始解，每完成一段就从归档文件上切掉，腾出的空间立刻给下一段用；180GB→200GB 的场景只需略多于 200GB，而 7-Zip / unzip 需要 380GB。
- **先体检、再动手、断了能续**：动手前先检查空间是否够、全程保留安全余量；在任意时刻被中断或崩溃都能从断点续解，README 记载了在多个格式的多个危险点反复 kill 后仍输出一致的测试。
- **格式与平台覆盖**：支持 ZIP、7z、tar（.gz/.bz2/.xz/.zst）、RAR 分卷与切分归档；Windows / macOS / Linux 桌面 App + CLI，macOS 已签名公证，右键菜单与拖拽导出可用。
- **工程透明度高**：README 附 220MiB tmpfs 模拟满盘的对比表（含 unzip 在第 6/21 个文件耗尽空间的实测）、OpenSSF Scorecard 与 CI 徽章、多语言界面与专页说明设计原理。

**技术栈**
Rust（CLI + GUI）；MIT OR Apache-2.0 双许可；zip/7z/tar/rar 解压后端；官网 hatchzip.dev + docs/how-it-works.md + CI + OpenSSF Scorecard + 13 次 Release。

**适用场景**
笔记本磁盘快满、却要解压大型游戏/镜像/数据集的用户；在 64GB U 盘上处理分卷压缩包的场景；需要无人值守、崩溃可续传的归档处理流水线；想学 Rust 文件系统与断点续传工程实践的人。

**推荐理由**
- **解决了一个真实又少被正视的痛点**：「解压需要两倍空间」几乎所有人都遇到过，但主流工具都没解；HatchZip 用从尾部切开归档的办法把峰值占用压到最小，README 的对照实测让收益可核验。
- **发布与工程配套到位**：建库 41 天 3.3k star、13 次 Release，三平台安装包、CI + OpenSSF Scorecard、中文等多语言界面和专页说明设计原理，不是周末玩具。

> **注意**：默认会在解压过程中消耗掉原归档（可在设置里改成保留）；单个固实压缩块（solid block）无法边解边删，遇到这类 7z 会提前拒绝并提示需要整块空间；Windows 安装包尚未代码签名，首次运行要过 SmartScreen；拖拽导出仅 Windows/macOS 支持、单次上限 1GB。

> **一句话理解**：像边吃边收走餐盘：普通解压是「先把整桌菜端上来再吃」，HatchZip 是吃完一道就撤一道盘子，桌子（磁盘）永远不用同时摆下整桌。

---

## 3. llama-modchip —— 纯 CPU 跑 284B MoE 大模型的推理引擎

**一句话简介**：没有显卡也能跑大模型：它把 284B 参数的 MoE 模型压进 64GB 内存、把 30B 塞进 16GB，靠的是 AVX-512 融合、投机解码和量化 KV。

**仓库信息**
- 地址：https://github.com/synchopate/llama-modchip
- 类目：算法/模型 ｜ 语言：Python ｜ Stars：1.4k（1446）｜ 近期增量：周均 ≈307 ⭐（建库 33 天，Search 补池，压线达标）
- 协议：Apache-2.0 ｜ 官网 / 文档：技术论文 PDF + ARCHITECTURE.md + 逐模型 cgroup 基准 JSON + 质量门（PPL/KLD）表 + HuggingFace MaxQ 模型集合 + 16 次 Release

**核心功能**
- **按内存分档的预量化模型**：16GB / 32GB / 64GB 三档各配好 HuggingFace 上的 GGUF 权重（Nemotron-30B、Qwen3.8-MaxQ、DeepSeek-V4 284B），setup 命令自动检测 CPU ISA 与内存并选好配置，附 SHA-256 校验。
- **RouteCrack 2.0 投机解码**：用 832 字节的 L1 Micro-Arbiter 做草稿器，CPU 上把 decode 提到 15~28 tok/s（Fractal-MXFP4 参考实现可到 42 tok/s），无需 GPU。
- **AVX-512 融合与有界误差**：Inkling-2 的 AVX-512 融合宣称误差 < 1 ULP，Monza-RS 26B 在 Zen5 上 prefill 提升 144.6%、decode 提升 27.8%；Apple 平台可选 LoopCD，另带量化 Split-KV 与 C++ HARP-Cache v2。
- **基准与文档齐全**：技术论文 PDF、ARCHITECTURE.md、逐模型的 cgroup 冷启动 JSON 结果、质量门表和社区 CPU 排行榜都在仓库里，README 甚至给出可直接复制的启动命令。

**技术栈**
C++ 推理内核（基于 llama.cpp b12604 / 46eb1742d）+ Python 脚本；Apache-2.0；GLIBC≤2.30 静态链接二进制；Linux / macOS Metal / CUDA / Vulkan / Windows 11；16 次 Release + HuggingFace 模型集合。

**适用场景**
没有 GPU、但内存 16/32/64GB 的机器想本地跑大模型的开发者；想在纯 CPU 服务器上做批量推理/文档处理的小团队；研究投机解码与量化误差边界的人；关注开源 MoE 模型（DeepSeek-V4、Qwen3.8）本地部署可行性的工程师。

**推荐理由**
- **把「零 GPU 跑大模型」做成可复现的工程**：不少项目只喊口号，它给出分档权重、cgroup 冷启动内存实测、PPL/KLD 质量门与逐项基准 JSON，读者能照着命令验证，而不是只能信 README 数字。
- **直击本地推理的硬件门槛**：16GB 内存跑 30B、64GB 跑 284B MoE，对隐私敏感或预算有限的场景意义很大；建库 33 天 1.4k star、16 次 Release，迭代节奏很稳。

> **注意**：README 徽章与表格极密集，多个数字（如 +144.6%、<1 ULP）需按自己硬件复测，别当成跨机器承诺；284B 档需 ≥61GB 可用内存且仅 13.2B 激活参数，速度不代表 dense 模型；部分权重用自定义 ggml 张量类型（types 44/45），需配 v3.1.1+ 加载器；尚无独立第三方评测，属作者自测口径。

> **一句话理解**：像把一辆 28 座大巴改成每次只载 13 人的通勤车（MoE 只激活部分专家），再配上省油驾驶（投机解码 + 量化）——不吃汽油（GPU），普通公路（CPU）也能跑。

---

## 4. agy-fast —— 给编码 Agent 省三成 token 的 MCP 加速插件

**一句话简介**：给它一个编码 Agent，它会把「搜代码—看结构—改多文件—跑检查」这一串高频动作压成几次本地批量调用，轮次和 token 账单一起降三成。

**仓库信息**
- 地址：https://github.com/INK-Q/agy-fast
- 类目：工程实践 ｜ 语言：TypeScript ｜ Stars：2.9k（2914）｜ 近期增量：周均 ≈1,700 ⭐（建库 12 天，本期增速最高）
- 协议：MIT ｜ 官网 / 文档：npm 包 + 中英繁三语 README + docs/ANALYSIS_REPORT.md + CHANGELOG + 15 次 Release + MCP Server 配置生成器

**核心功能**
- **五个 MCP 工具打包高频动作**：batch_search（批量搜索）、quick_outline（多语言符号大纲）、原子多文件编辑、run_checks（构建/测试）、会话开始注入 <50ms 工作区快照，把原本十几次 LLM 往返合并成几次。
- **实测省 1/3 轮次与 token**：README 给出对照数据：每 10 个动作 LLM 轮次 -33.7%、计费额度 -31.5%、回传流量 -39.7%；≥150k 上下文省得更多，子 Agent 场景省 50% 以上。
- **零依赖、不改原生体验**：Node≥20 即可，dist 自带预构建零依赖 ESM bundle、无需 npm install；ripgrep 可选；不碰 Antigravity 原生 UI、diff 视图、已修改文件列表、checkpoint 与安全检查。
- **安装与生态配套**：一行脚本 / npx 安装到 ~/.gemini/config/plugins，带 agy plugin validate --strict 校验；同时可作为标准 MCP stdio 服务被其他宿主挂载；中英繁三语 README + 分析报告 + npm 包。

**技术栈**
TypeScript（Node ≥20，零运行时依赖 ESM）；MIT；MCP + SessionStart hook；支持 Google Antigravity CLI / Desktop 2.0 / IDE，也可独立作为 MCP Server；npm + 15 次 Release。

**适用场景**
用 Google Antigravity 做日常编码、被 token 额度与上下文费用卡住的个人与团队；在大仓库里频繁搜索与多文件修改的开发者；需要给多个子 Agent 控成本的工程负责人；想学 MCP 插件与会话钩子的工具作者。

**推荐理由**
- **把「省 token」做到工具层而不是提示词层**：与其让模型少说话，它把高频的搜索/改文件/跑检查合并成本地批量调用，从源头减少 LLM 往返；-34% 轮次 / -31% 额度有前后对比动图与分析报告支撑。
- **零依赖 + 非侵入，接入成本低**：无需安装依赖、不改原生 diff 与安全检查、一条命令装好还能一键卸载；建库仅 12 天就 2.9k star、15 次 Release，是本期增速最高的新面孔（周均 ≈1,700）。

> **注意**：只对 Google Antigravity 深度优化，其他 Agent 只能吃到纯 MCP 部分；README 的节省比例来自作者自测场景，不同仓库/工作流差异很大；官方提到的 --dangerously-skip-permissions 会自动批准所有工具权限，务必只在可信仓库用或配合沙箱；建库才 12 天，长期维护与兼容性仍需观察。

> **一句话理解**：像给外卖骑手规划了「一次取五单」的路线：原本每单都要回店里一次（LLM 往返），现在一趟带齐，油钱（token）和时间都省了，但菜还是店里的菜（原生 UI / diff 没动）。

---

## 5. Phone Harness —— 让编码 Agent 操作你真实的手机

**一句话简介**：让编码 Agent 真拿起你的手机：读屏、点按、输入、滚动都走标准 MCP 工具，iPhone 借 Mac 的镜像窗口，Android 走 adb，都不用越狱。

**仓库信息**
- 地址：https://github.com/phone-harness/phone-harness
- 类目：AI Agent ｜ 语言：Python ｜ Stars：6.5k（6523）｜ 近期增量：周均 ≈394 ⭐（建库 116 天，Search 补池）
- 协议：MIT ｜ 官网 / 文档：官网 phone-harness.com/docs + install.md / onboarding.md / setup 目录 + MCP 端点 + Hermes / OpenClaw 插件集成 + 10 次 Release

**核心功能**
- **真机操作闭环**：find_text 定位元素坐标 → tap 点击 → screen 读屏，一个「打开天气 App」的任务只需要几步；滚动、输入、长按等原语齐备，helper 函数预导入，Agent 还能自己攒常用动作。
- **多端接入方式**：iPhone 走 macOS 15+ 的 iPhone Mirroring 窗口（需 iOS 18+ 配对与辅助功能/录屏权限）；Android 走 adb + USB 调试（三平台）；也可用托管云手机（Android 走 adb、iPhone 走 HTTPS）并按会话拿干净设备。
- **对 Agent 生态友好**：提供 setup prompt 让 Agent 自己安装 CLI 与引导；一行注册 skill；MCP 端点可挂任意 MCP 客户端；另有 Hermes / OpenClaw 插件集成与 doctor 自检命令。
- **工程与文档完整**：内置 Python CLI（uv + Python 3.12）、install.md / onboarding.md / setup 目录与文档站；10 次 Release、最近仍在提交，issue 数量可控。

**技术栈**
Python CLI（uv，Python 3.12）+ MCP Server；MIT；iPhone 经 macOS iPhone Mirroring + 辅助功能/录屏，Android 经 adb；官网 phone-harness.com + 文档站 + Cloud 控制台；10 次 Release。

**适用场景**
想让编码 Agent 顺手完成「在真机上验证 App」的移动开发者；需要自动化操作手机 App（下单、查路线、领券）的极客；做手机 GUI Agent 研究的团队（可用免费云手机起手）；没有 Mac 却要驱动 iPhone 的场景（云手机 HTTPS）。

**推荐理由**
- **把「Agent 用手机」的入口做得极低**：不越狱、不用 Xcode、手机端不装任何东西，iPhone 借系统自带镜像窗口、Android 借 adb；setup prompt 让 Agent 自己完成安装，几行 Python 就能驱动真机。
- **从本地真机到托管云机全覆盖**：本地链路之外还有云手机（每会话全新设备/保留登录态/浏览器实时观看），并适配 MCP、Hermes、OpenClaw 等主流 Agent 入口，建库 116 天 6.5k star，生态位很清晰。

> **注意**：iPhone 方案依赖 macOS 15+ 与 iPhone Mirroring 配对，且需授予辅助功能与屏幕录制权限；自动化点按涉及真实账号与支付场景，务必在自有设备/测试账号上操作并留意平台 ToS；云手机是付费服务，本地开源部分与云端功能要分清；README 的演示（叫车等）依赖具体 App 版本，界面改版可能导致定位失败。

> **一句话理解**：像给 Agent 配了一双能看见手机屏幕的眼睛和一根能点屏的手：手机还是那台手机、App 还是原来的 App，只是操作的人从你换成了 Agent。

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

- 本期网络形态：GitHub HTTPS 正常（gh api 授权额度 5,000/h，取数全程顺畅）；open.feishu.cn openssl 实测 issuer=/C=CN/ST=ZheJiang/L=HangZhou/O=SANGFOR/OU=AC/CN=SANGFOR-AC → 中间证书替换，飞书是否送达以发布脚本实测为准。
- Trending 日榜 16 条 / 周榜 15 条，可用新增为零（全部为已推送回潮或技能 / 插件合集，连续多期）。5 个入选全部来自 Search API 补池（created:>2026-09-10 stars:>2500、topic:cli、topic:llm-inference、topic:rust、topic:agent-framework 等），增量均为「累计 star ÷ 建库天数 × 7」估算口径，已在卡片逐条标注。
- 类目配置：应用 2 / 算法 1 / 工程 1 / Agent 1，四类全覆盖、单类目不超 2 个。算法类目连续多期无达标候选，本期 synchopate/llama-modchip 以周均 ≈307 压线入选，理由是其技术论文、质量门基准、分档权重与 16 次 Release 均可核验，且已在卡片注明「作者自测口径、无第三方评测」。
- 本期增速最高的是 INK-Q/agy-fast（建库 12 天 2.9k star，周均 ≈1,700）；phone-harness 的「Agent 通过标准接口操作真实设备」思路，与机器狗巡检项目的 Agent 联动控制（梯控 / 道闸 / 节能系统）有方法论上的呼应，可作为跨项目参考。

**本期按规则排除的候选**

- 技能 / 插件合集，按口径排除：elementalsouls/Claude-BugHunter、obra/superpowers、cursor/plugins、cathrynlavery/diagram-design、mvanhorn/last30days-skill、google-labs-code/stitch-skills、mjmirza/app-store-compliance、obsidianmd/obsidian-skills、tradermonty/claude-trading-skills、kajisho5/ffmpeg-skill、QingYunA/answer-me-with-html、sybil-solutions/inference-optimisation-skill、janestreet/agent_skills
- 知名回潮避让：firecrawl/firecrawl、nginx/nginx、openvinotoolkit/openvino、jingyaogong/minimind、dream-num/univer、alibaba/open-code-review、ChromeDevTools/chrome-devtools-mcp、ag-ui-protocol/ag-ui、meta/astryx、we-promise/sure、pookjw/HermesEnabler、backnotprop/plannotator、n8n-io/nod
- License 缺失或 NOASSERTION，排除：Ebony-Vinyl/dsh-our-free-model（免费令牌中转，另有 ToS 风险）、Gathin23/cleanyourtv、lemomo-ai/lemo-opuscar、Zagitta/gpu-unlock、whitecircle/halo、anhao/ai-pose-gallery-zh、thtbee/nectarlink、Folkbench/folkbench
- storytold 整族（photocraft / pdfcraft / filmcraft / craft-anything / lightcraft / vectorcraft / effectcraft / figcraft / designcraft）—— 同账号批量同构发布，延续往期口径整簇排除
- 周均增量不达标：incoai/splash（≈293/周，压线未达 300）、HarnessRouter/harnessrouter（≈285/周）、Zleap-AI/SAG-Wiki（≈278/周）、datalab-to/indra（≈289/周）、StartLuxLabs/StartLux-Decision（≈203/周）、sheprd-labs/sheprd（≈234/周）、OpenBMB/MiniCPM-OCR（≈226/周）
- 内容 / 合规口径排除：Hut-hzf/ung220z-tool（一键凭据提取，用途敏感）、rehan-remade/universal-modder（游戏 mod + 生成式素材，版权灰区）、trustno1-coder/VIctory-NVIDIA（主机兼容层版权灰区）、GoogleChrome/modern-web-guidance-src（内容库）、bojieli/ai-infra-book（书稿）、pallavi-shekhar/ai-engineering-interview-questions-company-wise（面试题集）
- 合格但配额让位 / 观察期：expo/exact（5.4k，跨端 Agent Native 框架，但 0 Release、建库 29 天）、monid-ai/monid（5.7k，Agent 工具版 OpenRouter，Agent 类目配额让位）、shader-effects-inc/shaders（6.1k，WebGPU 着色器组件，上期遗留继续顺延）、cheaper-inference/OmniRoute 类网关同质化让位

---

*本期由 WorkBuddy 每日 GitHub 精选任务自动生成 · 数据截至 2026-12-01 · 归档仓库：https://github.com/luyao-appleaccount/github-daily-archive*
