# 每日 GitHub 精选 · 2026-12-22（第 51 期）

> 筛选范围：GitHub Trending（日榜 + 周榜）+ Search API 补充近期 star 增量高、30 天内有提交的细分领域项目
> 本期入选 5 个，覆盖类目：应用项目（1）、算法/模型（1）、工程实践（2）、AI Agent（1）
> 与往期去重：本期仓库均未在往期推送（去重基线 `archive/index.json`）

---

## 速览

| # | 仓库 | 类目 | 语言 | Stars | 近期增量 |
|---|------|------|------|-------|----------|
| 1 | [HuskerMinion/techo5](https://github.com/HuskerMinion/techo5) | 应用项目 | Go | 1.8k | 日榜 +159 |
| 2 | [Sandflow-ai/sand3d](https://github.com/Sandflow-ai/sand3d) | 算法/模型 | Python | 2.8k | 周估 ≈404 |
| 3 | [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | 工程实践 | C++ | 11.6k | 日榜 +396 / 周榜 +830 |
| 4 | [NVIDIA/garak](https://github.com/NVIDIA/garak) | 工程实践 | Python | 11.9k | 日榜 +678 |
| 5 | [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | AI Agent | Python | 41.7k | 日榜 +311 |

---

## 1. TECHO5 —— 让 Echo Show 5 摆脱 Alexa 的开源 Linux 固件

**一句话简介**：它像给一台被厂商锁死的旧智能屏做了「换心手术」：把闭源系统整个换成轻巧的 Linux，让它重新变成完全归你管、断网也能听话的家中屏幕。

**仓库信息**
- 地址：https://github.com/HuskerMinion/techo5
- 类目：应用项目 ｜ 语言：Go ｜ Stars：1.8k（1750）｜ 近期增量：日榜 +159
- 协议：MIT ｜ 官网 / 文档：README 附完整设备支持矩阵、安装与回滚步骤、硬件风险清单，另有 docs/overview.md、docs/devices.md、docs/porting-plan.md 与构建/解锁教程；持续发布 v1.6.86 等正式版，MIT 许可。

**核心功能**
- **把 Echo 变成 Home Assistant 原生设备**：用一个约 1.2MB 的 Go 守护进程 echod 统一处理音频、本地唤醒词、回声消除、触屏渲染、摄像头 ISP、蓝牙与 OTA，通过原生 ESPHome API 暴露为语音卫星、媒体播放器、摄像头与更新实体，不再依赖亚马逊云。
- **覆盖多代硬件并保留双槽安全回滚**：系统为双只读 Alpine Linux 根文件系统槽位，配试验启动计数器与救援 initramfs；支持 Echo Show 5/8 两代、Echo Spot、Dot 2–5 代、Echo Pop、Lenovo ThinkSmart View、Skylight Calendar 15，2 代 Show 5 还可一键切到自研 Linux 6.18 内核并一键回退。
- **A/B 差分升级与自训练唤醒词**：新版本按增量文件下载，减少刷机带宽；提供 wakesmith 工具按任意语言训练或手绘自定义唤醒词，还能通过用户数据目录安装社区插件而不影响系统升级。
- **无解锁路径的 Android 伴生形态**：同项目的 TECHO5 Panel 是内置同一守护进程的 Android App，可装在 Meta Portal 与 Android 7.1+ 平板上，免拆机解锁即获得同样的 Home Assistant 语音卫星能力。

**技术栈**
Go（echod 单二进制守护进程）+ Alpine Linux armv7/aarch64 + Linux 6.18 主线内核 + ESPHome API + A/B 双槽 OTA；附 Python 构建抓取脚本 tools/fetch-inputs.py；MIT。

**适用场景**
手里有闲置 Echo Show / Dot 想改做本地 Home Assistant 面板与语音入口的智能家居玩家；重视隐私、希望断网也能用唤醒词与触屏的用户；研究嵌入式 Linux 刷机、A/B 升级与设备移植的工程师。

**推荐理由**
- **真实落地的固件工程，不是概念验证**：维护者逐台设备标注「日常使用 / 单台验证」状态，公开硬件风险矩阵与移植死路记录，双槽回滚与差分 OTA 都是生产级设计；日榜 +159 反映真实关注，而非一次性话题。
- **把「去云化」做成可维护的产品形态**：相比只跑一次 Demo 的刷机脚本，TECHO5 把守护进程、文档站、插件生态与 Android 伴生 App 串成体系，且明确写出哪些机型需要先硬件解锁，边界讲得很清楚。

> **注意**：MIT 许可；部分 MediaTek 机型（如 2016–2021 Echo）需先用 amonet / kamakiri 等工具解锁 bootloader，刷机有变砖风险，务必先完整备份；支持的设备型号与功能差异较大（如 Skylight 无麦克风），安装前请核对 docs/devices.md；主仓库面向 Show 5/8 等屏类设备，Dot 系列在同组织姊妹仓库。

> **一句话理解**：它像把一台预装广告与云端管家的旧电视盒子，重装成一套干净的开源系统：原来的屏幕和喇叭还在，但背后发号施令的换成了你自己家里的服务器。

---

## 2. sand3d —— 专为大模型写的 Python 程序化 3D 建模库

**一句话简介**：它像一套给 AI 用的「积木说明书」：不必报出一堆坐标数字，只要说「门板连在铰链上、能开 143 度」，模型就能用很短的一段代码把整台洗衣机拼出来。

**仓库信息**
- 地址：https://github.com/Sandflow-ai/sand3d
- 类目：算法/模型 ｜ 语言：Python ｜ Stars：2.8k（2827）｜ 近期增量：周估 ≈404
- 协议：Apache-2.0 ｜ 官网 / 文档：独立文档站 sand3d.sandflow.ai（API 一页速查、逐技术指南、Gallery）、项目主页 sandflow.ai/sand3d/、Hugging Face 数据集与 Explorer 空间；GitHub Actions 测试徽章，v1.8.0 等正式 release，Apache-2.0。

**核心功能**
- **为 token 效率设计的声明式建模 API**：用命名部件（group / part）、轮廓与实体、关节（hinge / prismatic / continuous）描述装配体，部件靠名字而非手算坐标引用；官方逐部件实测同一零件比 Blender Python 少 4.0 倍、比 CadQuery 少 2.3 倍、比 FeatureScript 少 6.0 倍 token，且同一程序同环境输出逐位一致的网格。
- **从机械零件到自然形态的统一表达**：除 profile、solid、joint、assembly 外，还内置草、苔藓、树木、水面、岩石等自然形态生成器，一次覆盖工业装配与场景布景；38 行代码即可写出带滚筒、玻璃门、铰链、抽屉与旋钮的完整前开门洗衣机。
- **六种标准格式一键导出**：按扩展名调用 s3d.export 即可输出 GLB（含关节与灯光）、URDF（面向 ROS / MuJoCo / Isaac 的连杆与关节限位）、USDA（OpenUSD + UsdPhysics）、IFC4（BIM）、OBJ 与 STL，长度统一以米为单位。
- **一页 API + 按需加载指南**：所有函数签名压在一页 API 文档里，把水、树、地形等技法拆成短指南，模型仅在需要时读取对应章节，降低上下文占用与幻觉概率。

**技术栈**
Python 3.11 / 3.13，构建在 Blender bpy 4.5 / 5.2 之上；依赖 Blender 几何与 USD / IFC 导出生态；GitHub Actions 测试 CI；Apache-2.0。

**适用场景**
让编码 Agent 或 LLM 自动生成可编辑、可复现的 3D 资产与机械装配体；需要把模型一键送进 ROS/MuJoCo/Isaac Sim 做仿真或送进 BIM 软件的团队；希望用几百 token 描述复杂模型以压低推理成本的 3D 内容管线。

**推荐理由**
- **把「LLM 友好」做成可度量的算法设计**：多数 3D 生成方案只堆提示词，sand3d 从 API 语义层降低token 消耗，并公开逐部件 token 对比与确定性保证，是少见的可验证工程指标。
- **打通建模到仿真/BIM 的最后一公里**：URDF、USD、IFC 等导出直接对接机器人仿真和建筑软件，与用户关注的机器狗仿真与场景部署也有现实衔接；测试 CI、文档站、数据集与 v1.8.0 release 齐备。

> **注意**：Apache-2.0 许可；仓库在 GitHub 上主页语言被识别为 HTML（含静态文档站资源），实际库代码为 Python；必须安装 Blender 提供 bpy 运行时，不是零依赖纯 Python；建库 49 天，★2,827，周均 ≈404 为按建库天数估算而非 Trending 实测；曲线、文字等部分元素在部分导出格式中可能受限，详见官方文档。

> **一句话理解**：它像给 AI 一套带编号的乐高说明书：不说「把这块塑料放在第 37 厘米处」，而是说「把门装到机身正面的铰链上，能开 143 度」，机器照着就能拼出同一台洗衣机。

---

## 3. 3FS —— DeepSeek 开源的 AI 训练与推理分布式文件系统

**一句话简介**：它像给成百上千台 GPU 修了一条共享高速仓储通道：数据不再搬来搬去，谁需要哪一批训练样本或缓存，直接从这条通道按全速取用。

**仓库信息**
- 地址：https://github.com/deepseek-ai/3FS
- 类目：工程实践 ｜ 语言：C++ ｜ Stars：11.6k（11643）｜ 近期增量：日榜 +396 / 周榜 +830
- 协议：MIT ｜ 官网 / 文档：README 附设计说明 docs/design_notes.md、部署指南 deploy/README.md、USRBIO API 参考、规格文档 specs/ 与 fio 压测工具；GitHub Actions Build CI、MIT 许可，近期提交 2026-12-21。

**核心功能**
- **解耦架构与强一致语义**：聚合数千块 NVMe SSD 与数百个存储节点的网络带宽，计算节点以位置无关方式访问共享存储；采用 CRAQ（Chain Replication with Apportioned Queries）实现强一致，配合 FoundationDB 支撑的无状态元数据服务，继续暴露标准文件接口，无需学习新存储 API。
- **覆盖 AI 全链路的四类负载**：支持数据准备与海量中间产物管理、跨节点随机读取训练样本（免预取与洗牌）、大模型高速并行 checkpoint，以及推理阶段用 3FS 替代昂贵 DRAM 做高吞吐、大容量 KVCache。
- **公开可复现的集群级性能数据**：180 存储节点（每节点 16×14TiB NVMe + 2×200Gbps IB）+ 500+ 客户端压测聚合读吞吐约 6.6 TiB/s；25 节点 GraySort 排序 110.5 TiB 耗时 30 分 14 秒（3.66 TiB/min）；KVCache 客户端峰值读 40 GiB/s。
- **配套 USRBIO 与 fio 压测工具**：提供用户态 USRBIO API 与对应 fio engine，方便在自有集群上复现基准与做集成测试。

**技术栈**
C++，依赖 RDMA / InfiniBand、NVMe SSD、FoundationDB 元数据、CRAQ 复制协议、CMake 与子模块构建；支持 Ubuntu 20.04 / 22.04、openEuler 2403sp1；MIT。

**适用场景**
自建大模型训练或推理集群、被数据加载与 checkpoint I/O 卡住的平台团队；需要为大容量 KVCache 找 DRAM 替代方案的推理服务方；研究高性能分布式存储、RDMA 与强一致协议的系统工程师。

**推荐理由**
- **来自真实超大规模生产场景的开源实现**：6.6 TiB/s 与 110.5 TiB GraySort 不是实验室玩具数字，而是 DeepSeek 训练/推理栈里跑出来的公开结果，设计笔记与部署手册一并开源，参考价值极高。
- **日榜 +396、周榜 +830 双榜实测热度**：本期唯一同时进入日榜与周榜的工程基础设施项目，MIT 许可、Build CI 与完整文档齐备，且最近提交仅一天前，维护活跃。

> **注意**：MIT 许可；这是面向 RDMA 高速网络与多节点 NVMe 集群的系统，单机或个人开发者无法直接发挥优势，部署门槛高（需 FoundationDB、InfiniBand/200G 级网络、内核与依赖 patch）；仓库暂未发布正式 GitHub Release，以源码 + 文档方式交付；无内置 KVCache 调度器，需由上层推理框架对接。

> **一句话理解**：它像给一座大型工厂铺了直通每条产线的高速货运轨道：原料（训练数据）和半成品（checkpoint、KV 缓存）随取随到，不必每台机器自己囤一仓库货。

---

## 4. garak —— NVIDIA 开源的 LLM 漏洞扫描器

**一句话简介**：它像给 AI 应用做「自动化体检」的安检仪：不靠临时想几句怪话碰运气，而是把 190 多种已知攻击手法排成队列，逐项看系统会不会漏出不该说的东西。

**仓库信息**
- 地址：https://github.com/NVIDIA/garak
- 类目：工程实践 ｜ 语言：Python ｜ Stars：11.9k（11930）｜ 近期增量：日榜 +678
- 协议：Apache-2.0 ｜ 官网 / 文档：文档站 reference.garak.ai 与项目主页 garak.ai，附 arXiv 论文 2406.11036、DEF CON 演讲幻灯片；Linux / Windows / macOS 三平台测试 CI、PyPI 包、v0.18.0 正式 release，Apache-2.0。

**核心功能**
- **190+ 探针覆盖主流 LLM 失效模式**：覆盖幻觉、数据泄露、提示注入、虚假信息、毒性输出、越狱等；结合静态、动态与自适应探针，像 nmap / Metasploit 一样对「裸模型到带护栏与工具的完整应用」做系统性红队评估。
- **插件化六层架构**：generators 负责连接被测系统，probes 发送诱发失败的提示，detectors 判定响应是否命中缺陷，buffs 在发送前做编码/改写/翻译等变形，harnesses 编排探针与检测器，evaluators 汇总打分，可按需扩展任意一层。
- **广泛的模型与应用适配面**：支持 Hugging Face、Ollama、llama.cpp GGUF 等本地模型，以及 OpenAI 兼容 API、Anthropic、Azure OpenAI、AWS Bedrock、Cohere、Groq、Mistral、NVIDIA NIM、watsonx 等；也支持 LiteLLM、LangChain、NeMo Guardrails、Rasa 及 REST/WebSocket 端点与 Python 函数。
- **跨平台命令行与持续维护**：pip 一行安装，三平台 CI 到位，v0.18.0 等正式 release 持续更新，自带论文与文档便于团队建立可复现的安全基线。

**技术栈**
Python 3.11–3.14，插件式生成器/探针/检测器架构，PyPI 分发；支持 Linux / macOS / Windows；Apache-2.0。

**适用场景**
上线前需要对大模型应用做红队评估的安全与研发团队；为 RAG、Agent 或带护栏系统建立回归测试基线的工程团队；比较不同模型或护栏方案抗提示注入能力的评测人员。

**推荐理由**
- **把 LLM 安全测试变成可复现的工程流程**：相比手工写几条越狱提示词，garak 的探针—检测器—评分体系可纳入 CI 回归，并覆盖从模型到完整应用的多种接入形态，实用性强。
- **日榜 +678 的实打实热度与成熟工程信号**：NVIDIA 维护、Apache-2.0、论文 + 文档站 + 三平台 CI + 正式 release 齐全；726 个 open issue 也侧面说明社区使用面广，但需留意扫描耗时与误报调参。

> **注意**：Apache-2.0 许可；扫描属于主动对抗测试，务必只在自己拥有授权的系统上运行，且产生大量 API 调用可能带来显著费用与限流；检测结果为概率性判定，存在误报/漏报，不能替代人工红队；190+ 探针是 README 所述数量，实际覆盖效果取决于被测系统与检测器配置。

> **一句话理解**：它像一排自动安检门：不是让安检员凭经验抽查，而是把 190 多种「夹带违禁品」的试探手法依次过一遍机器，并逐条记录哪一道门被绕过去了。

---

## 5. Vibe-Trading —— 给 Agent 装上完整量化研究能力的个人交易框架

**一句话简介**：它像给 AI 配了一整套研究员的工具桌：行情、因子库、回测引擎和模拟账本都摆在桌上，Agent 可以自己查资料、写策略、再拿历史数据逐笔验证。

**仓库信息**
- 地址：https://github.com/HKUDS/Vibe-Trading
- 类目：AI Agent ｜ 语言：Python ｜ Stars：41.7k（41748）｜ 近期增量：日榜 +311
- 协议：MIT ｜ 官网 / 文档：文档与 Wiki vibetrading.wiki / vibetrading.wiki/docs/，arXiv 技术报告 2611.24845，多语言 README（中/英/日/韩/阿/西/印尼），PyPI 包 vibe-trading-ai，v0.1.21 正式 release，MIT。

**核心功能**
- **一条命令把交易能力注入 Agent**：pip install vibe-trading-ai 即为编码 Agent 接入多源行情、研究、回测、组合与交易能力，并提供 API Server 与 MCP 接口，便于挂到现有 Agent 工作流；README 提供从研究问题到策略执行的完整示例。
- **从因子筛选到逐笔成交的回测闭环**：Alpha Zoo V2 与 Backtest V2 支持挑选两个因子给美股排序、按周调仓，用收盘信号驱动次日开盘下单，并计入成交量上限（近 20 日均量 5%）、手续费与滑点；Research Lab 提供样本内外划分与权重冻结流程。
- **模拟盘与券商成交核对**：Shadow Account 记录每份研究评审快照，对比不同评审之间的交易时段差异；对接 IBKR 时可用 --include-executions 查询分批成交，并以修订记录与旧 ID 列表追踪成交校正，同一实盘提案的并发确认只会激活一个授权。
- **Web UI 与多语言社区文档**：提供带侧边栏的对话式 Web 界面、回测报告、交互图表与策略对比，支持对话中切换模型、语言与时区；配套技术报告、Wiki 指南与 7 种语言 README。

**技术栈**
Python 3.11+ / FastAPI 后端 / React 19 前端；PyPI 分发、MCP 与 REST API、IBKR 交易连接器；MIT；arXiv 技术报告 2611.24845。

**适用场景**
想用自然语言做因子研究、策略回测与模拟盘验证的量化爱好者；需要把行情/回测工具以 MCP 形式接入自有 Agent 的开发者；研究金融领域多智能体协作与可审计交易流水的高校或团队。

**推荐理由**
- **把「Agent + 金融」做成可审计的闭环**：不是只让模型给买卖点，而是把研究快照、模拟账本、样本外检验、分批成交与修订历史串起来，重点在可回溯与防并发误操作，工程设计比一般概念项目扎实。
- **日榜实测 +311 且工程信号完整**：★41.7k、MIT、PyPI 包、v0.1.21 release、技术报告与多语言文档站齐备；HKUDS 已连续产出多个高质量开源项目，本期作为 AI Agent 类目唯一日榜候选入选。

> **注意**：MIT 许可；项目明确定位为研究与模拟盘辅助，实盘交易存在真实资金风险，券商连接器与成交核对也不能替代风控；回测收益受数据源、滑点假设与过拟合影响，样本外表现可能显著低于回测；72 个 open issue、42.7k 星的高热度项目需留意版本迭代带来的接口变化。

> **一句话理解**：它像给 AI 配了一张完整的交易研究工作台：左边是行情和因子资料柜，中间是历史回测的沙盘，右边是模拟账本，任何一笔「决定」都能倒查到当时的依据和成交记录。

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

- 取数说明：Trending 日榜 16 条、周榜 13 条，合并去重后可用新候选集中于 5 个仓库；4 个来自榜单实测增量（techo5 日 +159、3FS 日 +396/周 +830、garak 日 +678、Vibe-Trading 日 +311），1 个来自 Search API 补池（sand3d，按『总 star ÷ 建库日历天数 × 7』估算周增 ≈404 并标注『周估』）。
- 类目配置：应用 1 / 算法模型 1 / 工程 2 / Agent 1，覆盖 4 个类目且单类目不超过 2 个。本期主线『把旧设备、安全与存储做扎实』——旧智能屏去云化、LLM 友好的程序化建模、AI 集群共享存储、大模型红队扫描、可审计的交易研究 Agent。
- 5 个入选均核验：总 stars ≥1000、最近 30 天内有提交、非 fork、License 明确、README 正文与文档齐备，与 archive/index.json 历史 247 个仓库零重复（本期第 51 期）。其中 4 个带正式 release，全部有 CI 或文档站等工程信号。

**本期按规则排除的候选**

- 技能 / 插件 / 教程 / 资源聚合排除：sickn33/agentic-awesome-skills（日 +753，3,899+ 技能合集）、Leonxlnx/cinetic（日 +1,926 / 周 +6,203，motion design skill）、scenario-labs/skills（日 +115）、MengTo/Skills（日 +505）、google-gemini/gemini-skills（周 +2,247）、mattpocock/skills（周 +7,815）、shanraisshan/claude-code-best-practice（周 +4,857）、storytold 整族（craft-anything 等）。
- License 缺失 / NOASSERTION 排除：openai/plugins（周 +3,891，NULL）、Gathin23/cleanyourtv（★65.9k，NOASSERTION）、NousResearch/hermes-agent（周 +3,412）、horizon-rust/horizon（周 +3,261）、the-shop/mitnc（NOASSERTION）；另 anthropics/rattle（★29.8k）README 无描述且自述不再维护。
- 用途敏感 / 版权灰区排除：BitterSecurity/Decepticon（周 +8,514，自主渗透）、twobirdsfly/Hentai-Park（周 +9,060，成人内容）、openhackai/OpenHack（日 +1,134，渗透测试框架）、BaaRai/ARTEX（自主渗透）、51bodila/all-uncensored-ai、skuza-oss/vodka（Xbox 兼容层版权灰区）。
- 已推送回潮 / 程序化去重拦截：Ray-lea/Argus（周 +11,237）、google/GNM（日 +1,839）、fastrepl/anarlog（日 +793 / 周 +2,079）、1jehuang/jcode（日 +442）、debpalash/VoiceStudio（日 +1,640）、affaan-m/ECC（日 +616）、ZhuLinsen/daily_stock_analysis（日 +137）、magnitudedev/magnitude（周 +4,335）；补池中 wrong-nebula/sculta、incoai/splash、jesdga95/basalt 亦经 index.json 判重剔除。
- 合格但让位 / 增量不达标：HiveForensics-AI/knolo-core（★1,211，日 +471，Apache-2.0，但 1,238 open issue 且带 agent-skills 标签，本期 Agent 配额已被 Vibe-Trading 占据）；syv-ai/HyperQwen（★2,898，周估 ≈157 不达 300 门槛）；ShinMegamiBoson/lookatmyquant（周估 ≈199 不达标）。

---

*本期由 WorkBuddy 每日 GitHub 精选任务自动生成 · 数据截至 2026-12-22 · 归档仓库：https://github.com/luyao-appleaccount/github-daily-archive*
