# 每日 GitHub 精选 · 2026-11-30（第 33 期）

> 筛选范围：GitHub Trending（日榜 + 周榜）+ Search API 补充近期 star 增量高、30 天内有提交的细分领域项目
> 本期入选 5 个，覆盖类目：应用项目（2）、算法/模型（1）、工程实践（1）、AI Agent（1）
> 与往期去重：本期仓库均未在往期推送（去重基线 `archive/index.json`）

---

## 速览

| # | 仓库 | 类目 | 语言 | Stars | 近期增量 |
|---|------|------|------|-------|----------|
| 1 | [crmne/spotifast](https://github.com/crmne/spotifast) | 应用项目 | Rust | 11.0k | 周均 ≈806 ⭐（建库 95 天，Search 补池） |
| 2 | [Verlintas/NOIR](https://github.com/Verlintas/NOIR) | 应用项目 | Kotlin | 3.8k | 周均 ≈882 ⭐（建库 30 天，Search 补池） |
| 3 | [opensetlabs/openset-llm](https://github.com/opensetlabs/openset-llm) | 算法/模型 | Python | 2.6k | 周均 ≈1,075 ⭐（建库 17 天，Search 补池，本期增速最高） |
| 4 | [dzhng/jevgrep](https://github.com/dzhng/jevgrep) | 工程实践 | TypeScript | 3.3k | 周均 ≈353 ⭐（建库 65 天，Search 补池，11-18 期遗留兑现） |
| 5 | [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | AI Agent | TypeScript | 91.2k | 周均 ≈2,200 ⭐（建库 290 天，Search 补池，11-26 期遗留兑现） |

---

## 1. Spotifast —— 用 Rust 从零写的原生 Spotify 客户端

**一句话简介**：官方客户端本质是一个套壳浏览器，Spotifast 用 Rust + egui 从零写了一遍：没有 Chromium、没有 Electron，老电脑也能秒开；播放走 librespot 或官方 Soloist。

**仓库信息**
- 地址：https://github.com/crmne/spotifast
- 类目：应用项目 ｜ 语言：Rust ｜ Stars：11.0k（10936）｜ 近期增量：周均 ≈806 ⭐（建库 95 天，Search 补池）
- 协议：MIT ｜ 官网 / 文档：官网与文档站 spotifast.rocks（下载 / 上手 / 使用指南）+ Homebrew / AUR / Windows 安装渠道 + 高频正式 Release（v0.17.3，11-29）

**核心功能**
- **完整客户端功能**：曲库、Liked Songs、专辑、艺人页、播客、全目录搜索、队列编辑、歌单编辑一个不少；Spotify Connect 可控制 Google Cast 音箱等外部设备播放。
- **音质与可视化玩法**：内置 EQ、实时歌词（Spotify 歌词 + LRCLIB 兜底）、Winamp 经典皮肤迷你播放器，以及独立窗口的 MilkDrop 音乐可视化（macOS / Linux / Win11）。
- **真正的原生性能**：无浏览器引擎，Rust + egui 直绘 UI；macOS 可 brew install --cask 一行装好，Windows / Arch 也有官方包。
- **本地文件与主题**：支持播放歌单里的本地文件（任意采样率）、亮暗主题跟随系统、托盘常驻、媒体键控制、多语言完整翻译。

**技术栈**
Rust + egui + librespot / Spotify Soloist 播放通道；MIT；官网 spotifast.rocks + 文档站；Release 高频迭代（v0.17.3，2026-11-29）。

**适用场景**
嫌官方客户端臃肿、想要秒开低占用听歌体验的 Spotify Premium 用户；Linux 桌面用户（官方客户端体验长期不佳）；喜欢 Winamp / MilkDrop 复古音乐美学的怀旧玩家；想学习 Rust 桌面应用工程实践的开发者。

**推荐理由**
- **把「套壳浏览器」这条路走穿了**：主流第三方音乐客户端几乎都是 Electron 壳，Spotifast 是少有的从 UI 到音频全栈原生的实现，11k star 与三平台成熟安装包说明它真实可用，不是玩具。
- **细节完成度罕见地高**：歌词回退、Connect 设备发现、托盘、媒体键、多语言、本地文件采样率……这些「小活」往往被第三方客户端省略，它全做了，且 Release 节奏稳定。

> **注意**：播放必须 Spotify Premium（免费账号只能浏览搜索）；部分高级音频特性（EQ / 可视化）各平台支持度不一，Windows 下 Soloist 播放暂不支持可听 EQ；走 librespot 的播放通道属社区逆向实现，理论上有账号风控风险，介意者用官方 Soloist 通道。

> **一句话理解**：官方客户端是「网页版装进了壳」，Spotifast 是自家厨房现炒：同样的菜（曲库），没有中央厨房（Chromium）的配送延迟。

---

## 2. NOIR —— 把 Android 手机的隐私风险变成一份可复现报告

**一句话简介**：「这台手机到底会泄露什么」，NOIR 把它变成一份可复现的报告：经 adb 盘点权限、从 APK 里抽出上报域名、按厂商分类打分，给出的每条处置都配好回滚命令。

**仓库信息**
- 地址：https://github.com/Verlintas/NOIR
- 类目：应用项目 ｜ 语言：Kotlin ｜ Stars：3.8k（3779）｜ 近期增量：周均 ≈882 ⭐（建库 30 天，Search 补池）
- 协议：MIT ｜ 官网 / 文档：官网与中文文档 verlintas.dev/noir/zh/ + CI（GitHub Actions build）+ 高频 Release（v0.4.6，11-28）+ AtomGit 镜像；仅 2 个 open issue

**核心功能**
- **权限 × 端点关联分析**：不只列权限清单：把「能拿到什么数据」和「数据流向哪家服务器」配对，得出「哪类数据可能流向哪里」——遥测、广告、定位、输入法逐类标注。
- **设备端轻量抽取**：在手机端用 unzip + strings 从 APK 的 dex 里提取 URL，只回传几 KB 结果，不把整包 APK 拉回电脑。
- **清单层深度检查**：解析二进制 AndroidManifest.xml：无权限保护的导出组件、明文流量、backup、debuggable、targetSdk 一并暴露；共享 UID 的权限并集也看得见。
- **可回滚的安全处置**：建议分三档（可自动执行 / 需人工确认 / 不建议动），每条动作生成回滚命令；deep 模式配合 jadx 反编译检索高危调用。

**技术栈**
Kotlin（桌面 CLI）+ adb + 可选 jadx；全程离线、不联网上传、无需 root；MIT；官网含中文文档；CI + 高频 Release（v0.4.6，2026-11-28）。

**适用场景**
新手机到手后的第一轮「体检」：看预装应用和常用 App 把哪些数据送去了哪里；安全研究人员对自有设备 / 已授权应用做合规审计；企业 MDM 团队评估批量部署应用的隐私暴露面。

**推荐理由**
- **把隐私审计做成了一条命令**：同类能力通常散在多工具（adb + jadx + 手工分析）里，NOIR 打包成向导式 CLI：插线 → 两三个 y/n → 出仪表盘报告，可复现、可归档。
- **工程克制感好**：默认只读不卸载、处置建议分档且全带回滚、不上传任何数据；建库 30 天 3.8k star、仅 2 个 open issue，迭代与维护状态都很健康。

> **注意**：定位是审计与自我防护，只对自己的设备 / 已授权场景使用；需要电脑 + USB 调试（adb），不能改系统分区；风险评分是启发式的，厂商白名单分类未必完整，处置动作仍应逐条过目后再执行。

> **一句话理解**：像给手机做全身体检并出具报告：每个 App 拿了哪些权限、数据往哪家服务器送，一张表看明白，而且每张「处方」都附带后悔药。

---

## 3. openset-llm —— 8GB 内存的普通 CPU 跑 27B 模型

**一句话简介**：跑 27B 模型通常要 24-32GB 显存或内存，openset-llm 把三值量化的 Qwen3.8-27B 压到 5.95GB，在无 GPU、8GB 内存的旧机器上跑到 17-20 tok/s——自测约为 llama.cpp fork 最快配置的 4 倍。

**仓库信息**
- 地址：https://github.com/opensetlabs/openset-llm
- 类目：算法/模型 ｜ 语言：Python ｜ Stars：2.6k（2611）｜ 近期增量：周均 ≈1,075 ⭐（建库 17 天，Search 补池，本期增速最高）
- 协议：MIT ｜ 官网 / 文档：README 逐表给口径的基准数据（含对比引擎与复现方法）+ 部署指南（WSL2 / systemd）+ 容器镜像 ghcr.io + 烟雾测试脚本 + 周节奏 Release（v0.3.4，11-27）

**核心功能**
- **极致内存压缩**：针对 PrismML 三值模型（每权重约 1.58 bit）优化打包：模型文件 5.95GB，8GB 内存整机可跑，无 GPU、无统一内存、无磁盘换页；mainline llama.cpp 同模型 7.63GB 还会换页。
- **自测 4 倍于社区最快引擎**：同一台 8 vCPU 机器上对比 ik_llama.cpp 与 PrismML llama.cpp fork 各自最快配置：17-20 tok/s，约 4.2-4.3×；无 AVX-512 的老 CPU 也有 256-bit kernel 路径（3.5× 于旧路径）。
- **一条命令装机即用**：curl 安装脚本不 clone 不编译，自动装引擎、下模型、开 OpenAI 兼容聊天页；`openset-llm update` 升级，另有 Docker 镜像与源码构建。
- **质量不降级的声明有数据**：GSM8K 39/40、编码 pass@1 83.1%，有无加速开关统计上无差异；每张基准表都给引擎、配置与测量条件。

**技术栈**
Python / C++ kernel（基于 PrismML 的 llama.cpp fork 打补丁与自研 kernel）+ AVX-512/AVX2；MIT；x86-64 Linux / WSL2；ghcr 容器镜像；Release v0.3.4（2026-11-27）。

**适用场景**
手头只有 8GB 内存旧电脑 / 公司淘汰服务器，想本地跑一个能用的 27B 模型做搜索、抽取、Agent 后端；内网无 GPU、按 token 付费不划算的合规场景；想研究 CPU 推理 kernel 优化的工程师。

**推荐理由**
- **打中「没有 GPU 的绝大多数」**：本地 LLM 生态默认你有显卡；它反着来——把目标硬件锁定在全世界存量最大的普通 CPU 上，让 API 价格下永远跑不通的产品形态变得可行。
- **基准数据诚实且可复现**：对比对象、硬件、口径逐项写明，连「另一个 26B 模型压到 1 bit 我们也测了」这种不利对照都放出来，README 本身就是一篇好的系统实验报告。

> **注意**：目前只正式支持 Qwen3.8-27B 一个三值模型（PrismML Bonsai-2-27B），通用模型支持在路上；17-20 tok/s 是官方自测数字，AVX2 机器速度会明显低于 AVX-512；项目建库仅 17 天，API 稳定性与长期维护待观察；速度数字建议按 README 的复现步骤自行验证。

> **一句话理解**：别人跑大模型先问「你显卡多大」，它问「你抽屉里那台旧服务器还在吗」——把模型压成 6GB 塞进去，慢一点，但一分钱硬件钱不用花。

---

## 4. Jevgrep —— 让编码 Agent 按「语义」找代码

**一句话简介**：grep 只会找「词」，Agent 真正需要的是找「答案」：`jg "认证在哪校验的"` 返回相关文件、该读哪些声明、原文摘录，一次 stdout 喂给 Agent，省掉它自己翻目录的几十轮工具调用。

**仓库信息**
- 地址：https://github.com/dzhng/jevgrep
- 类目：工程实践 ｜ 语言：TypeScript ｜ Stars：3.3k（3282）｜ 近期增量：周均 ≈353 ⭐（建库 65 天，Search 补池，11-18 期遗留兑现）
- 协议：MIT ｜ 官网 / 文档：npm（@dzhng/jevgrep）+ CLI 与 skill 安装文档 + Release CI（publish workflow）+ v0.8.0 Release（10-01）+ 10 任务 SWE-bench 对比数据

**核心功能**
- **问题进、源码出**：问 repository 层面的行为问题（「遥测事件怎么记录上报的」），返回相关文件 + 阅读线索 + 原文摘录的一次性回答；Agent 拿到即可直接动手改。
- **三层相关性判断**：用 Jev 模型在文件夹、文件、声明三个层级判断相关性并沿合格分支深入，不依赖 ripgrep 词法匹配，改了名、换了写法也能找到。
- **自带 skill 安装器**：`jg skill` 自动探测 Claude Code / Codex / OpenCode 等 Agent 并装上配套 skill——CLI 告诉 Agent 这个工具存在，skill 教它什么时候用。
- **实测降本**：十个任务的 SWE-bench 对比：与基线完成同样的 8/10 任务，token 成本更低（约 30%）；npm 一行装，无 Python / ripgrep 依赖。

**技术栈**
TypeScript，Node 22+；经 Vercel AI Gateway / OpenRouter 等 TypeSafe 兼容端点调用 Jev 模型；MIT；npm 分发 + GitHub Actions 发布 CI；v0.8.0（2026-10-01）。

**适用场景**
给 Claude Code / Codex 等 Agent 配一个「找代码」的专用工具，替代低效的全目录 grep；人接手陌生仓库时快速定位「这个行为在哪实现」；token 成本敏感、想让 Agent 少读无关文件的团队。

**推荐理由**
- **补的是 Agent 工具链里真缺的一环**：Agent 的检索层长期停留在 grep/glob：词匹配找不到改写过的代码。jevgrep 把「按行为提问」做成一次调用的 CLI，接口设计对 Agent 友好（一次 stdout 喂完）。
- **工程形态成熟**：npm 包、CI 发布、skill 自动安装、SWE-bench 对比数据公开；3.3k star 中大部分来自近一个月，是 Agent 工具层正在被验证的新品类。

> **注意**：需要模型 API key（Vercel AI Gateway / OpenRouter 等），检索本身有调用成本；v0.8.0 之后 Release 节奏放缓（最近提交 11-12，仍在 30 天线内）；10 任务对比样本量小，30% 降本是官方口径，建议在自己的仓库实测；升级 CLI 后需重跑 `jg skill` 刷新 skill。

> **一句话理解**：grep 像在图书馆按关键词查索引，jevgrep 像直接问咨询台「讲XX主题的书在哪排」——你拿到的是书架号加几页摘录，而不是一串命中行。

---

## 5. OmniRoute —— 一个端点接管 394 家 AI 供应商

**一句话简介**：编码 Agent 跑一半被限流断供是最常见的翻车姿势。OmniRoute 在本地起一个 OpenAI 兼容端点：394 家供应商、1,400+ 模型在后面排队， quota 用完自动切下一家，Claude Code / Codex / Cursor 无感续命。

**仓库信息**
- 地址：https://github.com/cheaper-inference/OmniRoute
- 类目：AI Agent ｜ 语言：TypeScript ｜ Stars：91.2k（91186）｜ 近期增量：周均 ≈2,200 ⭐（建库 290 天，Search 补池，11-26 期遗留兑现）
- 协议：MIT ｜ 官网 / 文档：官网 omniroute.online + 免费额度核算文档 FREE_TIERS.md（逐池给口径）+ npm / Docker Hub 分发 + LTS 发布路线图（v3.8.x → v3.9.0）+ 900+ 贡献者

**核心功能**
- **一个端点接所有供应商**：OpenAI 兼容 API 聚合 394 家供应商、1,539 个模型 ID；Claude Code、Codex、Cursor、Cline、Copilot 把 base URL 指过来即用，不改工作流。
- **配额感知自动降级**：知道每家免费层还剩多少额度，触发限流自动 fallback 到下一家；22 种公开路由策略（成本最低 / 速度最快 / 质量优先），叠加 RTK+Caveman 压缩可省 15-95% token。
- **免费额度诚实核算**：「~11.3B/月」是别家目录的加总口径，自己同时公布「~90M 实际可用」（共享池只算一次、区域限制额度单列），逐池给来源与审计日期，/dashboard/free-tiers 实时看余量。
- **工程配套完整**：npm / Docker 双分发，v3.8.x → v3.9.0 LTS 发布路线与 GO/NO-GO 清单公开，MCP/A2A 支持，900+ 贡献者，pushed 当天仍在提交。

**技术栈**
TypeScript（Node 服务）+ Web Dashboard；MIT；npm（omniroute）+ Docker Hub + 官网 omniroute.online；LTS 路线 v3.9.0 排期中；900+ 贡献者。

**适用场景**
重度使用 Claude Code / Codex 等编码 Agent、被单家限流打断的开发者；想把几十家免费层额度聚合成「一个能用的大池子」的个人与团队；需要按成本 / 速度 / 质量策略自动路由多模型的生产 Agent 服务。

**推荐理由**
- **把「免费层拼接」这件脏活产品化了**：手动管理几十家 SDK、限额、key 是没人爱干的活；它聚合成一个带配额感知的端点，且罕见地把「名义额度 vs 实际额度」两本账都摊开给你看——上期的营销话术顾虑已被项目方自己修正。
- **规模与活跃度第一梯队**：91.2k star、周均约 2,200 增速、当天仍有提交、LTS 发布流程文档化——在「AI 网关」这个竞争激烈的品类里是当前社区声量最大的开源实现。

> **注意**：免费额度来自各家第三方免费层而非 OmniRoute 发放：需自行注册各供应商账号，条款与限额各家说了算，随时可能缩水；README 营销元素极重（大量徽章 / 排名 / 社区链接），1,139 个 open issue，遇到问题先搜 issue；生产使用建议固定自己核过账的 provider 子集，别全信目录。

> **一句话理解**：像给充电宝装了个万能接口：一家插座没电自动换下一家（自动降级），而且墙上贴着每家插座实际还剩多少电的实时表——只不过插座（免费层）是别人家的，说关就关。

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

- 本期网络形态：GitHub HTTPS 正常（gh api 授权额度 5,000/h，取数全程顺畅）；open.feishu.cn HTTP 层可达——飞书是否送达以发布脚本实测为准。
- Trending 日榜 16 条 / 周榜 15 条，可用新增为零（全部为已推送回潮或技能 / 插件合集，连续多期）。5 个入选全部来自 Search API 补池（created:>2026-09-15 stars:>2500、topic:llm-inference、topic:cli、topic:rust 等）与上期遗留兑现，增量均为「累计 star ÷ 建库天数 × 7」估算口径，已在卡片逐条标注。
- 类目配置：应用 2 / 算法 1 / 工程 1 / Agent 1，四类全覆盖、单类目不超 2 个。
- 本期兑现两笔遗留：dzhng/jevgrep（11-18 期遗留）与 cheaper-inference/OmniRoute（11-26 期遗留）。OmniRoute 上期因「免费 token」营销话术暂缓，本期核验发现其 README 已主动分开口径公布「名义 ~11.3B / 实际 ~90M」并附逐池核算文档，转为入选并在卡片注明使用前提。
- openset-llm 建库仅 17 天即 2.6k star，为本期增速最高候选；其 README 含逐项基准、对比引擎与复现步骤，算法类目唯一达标项。

**本期按规则排除的候选**

- 技能 / 插件合集，按口径排除：elementalsouls/Claude-BugHunter、obra/superpowers、cursor/plugins、cathrynlavery/diagram-design、mvanhorn/last30days-skill、google-labs-code/stitch-skills、mjmirza/app-store-compliance、obsidianmd/obsidian-skills、tradermonty/claude-trading-skills、kajisho5/ffmpeg-skill
- 知名回潮避让：firecrawl/firecrawl、nginx/nginx、openvinotoolkit/openvino、jingyaogong/minimind、dream-num/univer、alibaba/open-code-review、ChromeDevTools/chrome-devtools-mcp、ag-ui-protocol/ag-ui、meta/astryx、we-promise/sure、pookjw/HermesEnabler、backnotprop/plannotator、n8n-io/nod、alchaincyf/deepseek-harness-orange-book
- License 缺失或 NOASSERTION，排除：toeverything/AFFiNE、lemomo-ai/lemo-opuscar、Ebony-Vinyl/dsh-our-free-model（免费令牌中转，另有 ToS 风险）、superdesigndev/treg、larashero3-dotcom/lieflat-charts
- storytold 整族（photocraft / pdfcraft / filmcraft / craft-anything / lightcraft / vectorcraft / effectcraft）—— 同账号批量同构发布，延续往期口径整簇排除
- 周均增量不达标：ashhart/TensorFold（≈108/周）、syv-ai/HyperQwen（≈184/周）、reflex-dev/xy（≈93/周）、incoai/splash（≈293/周，压线未达 300）、HarnessRouter/harnessrouter（≈285/周）
- 内容口径排除：trustno1-coder/VIctory-NVIDIA（主机兼容层版权灰区）、GoogleChrome/modern-web-guidance-src（Web 最佳实践内容库，按内容分发排除）、bojieli/ai-infra-book（书稿）、QingYunA/answer-me-with-html（Agent skill 分发）

---

*本期由 WorkBuddy 每日 GitHub 精选任务自动生成 · 数据截至 2026-11-30 · 归档仓库：https://github.com/luyao-appleaccount/github-daily-archive*
