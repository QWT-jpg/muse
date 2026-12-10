# Muse记忆系统调研综合报告

> **交付版本**：1.0  
> **资料核查日期**：2026-12-10  
> **报告性质**：四份用户提交调研报告的综合、证据边界整理与架构建议；并补充核查少量官方文档/源码页面。  
> **核心结论**：保留 Muse Memory v1.0 的文件式记忆和人工治理边界；建立 Muse 自有的规范记忆契约、事件/事实/证据/决策模型和确定性服务；SQLite/FTS5 先行；向量、图和外部 Memory Service 仅作可替换派生能力。  
> **重要限制**：本报告不代表已检查 Muse 正式记忆库、完整 Memory Index 源码或旧库 `miaomiao_memory/`。用户提交报告中关于这些材料的检查结果，均按“报告所述”处理，除非原始材料实际随本次交付可见。

---

## 目录

1. 执行结论
2. 研究范围、材料清单与证据等级
3. Muse 当前基线与已知状态
4. 四份报告各自观点：共识、差异与反对意见
5. 技术路线全景与分类
6. 重点项目逐项比较
7. 记忆系统的关键技术问题
8. 推荐架构与数据契约
9. 模型依赖与多模型治理
10. 现有 Muse 设计：保留、升级、替换、暂缓
11. 评测方法与 14 项验收矩阵
12. 实施路线图
13. 风险、未解决问题和需补资料
14. 最终决策建议
15. 附录：原始材料完整保留

---

## 1. 执行结论

### 1.1 最重要的发现

四份报告都不支持“把 Muse 整体迁移到某个现成 Agent/Memory 产品”这一做法。它们的共同方向是：**Muse 本体、模型、Runtime 和记忆后端必须解耦；Muse 自己拥有身份、事实历史、来源、权限和恢复能力。**

综合后的推荐是：

- 保留现有 Markdown Raw/Core/Topics/INBOX/Rules/Backup/Changelog 与 MANIFEST 的文件式基础。
- 不推倒 v1.0，不在未经正式副本验收前切换正式写入源。
- 把原始事件、派生事实、证据、决策操作分开建模；历史采用追加式和非破坏性状态变化。
- 将现实有效时间与系统记录时间分开，即双时态（bitemporal）语义。
- 由确定性程序执行校验、版本状态、当前视图、权限、哈希、索引和恢复；模型只负责语义抽取、解释、候选和反思。
- 第一阶段用 SQLite + FTS5 + 结构化关系表；不把向量或图数据库设为前提。
- 统一 REST/API、CLI 或 MCP 契约，让 Hatch、Windows 工具和不同模型都通过 Muse Core 访问。
- 建立可迁移 Export Bundle：原始文件、规范化记录、schema/version、manifest、哈希、恢复说明和测试结果。

### 1.2 推荐架构一句话

**Muse-owned Canonical Memory + append-only Episodes + provenance-backed Claims + explicit Decisions + deterministic Current Projection + rebuildable Indexes。**

### 1.3 不应误读的结论

1. 四份报告数量不等于四次独立实机复现；R01–R04 的数据、源码、版本和实验有重叠，不能简单投票。
2. Memory Index 的 16/16 是报告记录的原型测试，不是本次重新运行，也不是正式记忆库验收。
3. R04 对 Muse 四份审计/验收文件的 SHA-256 记录未能在 ZIP 中找到相应原始文件；本次只能复核 R04 的台账文字，不能重算哈希或复审底层文件。
4. R03 对原型源码的源码级审查主张，因源码未上传，本次不能独立确认。
5. 项目论文/README 的 Benchmark 分数均不应直接跨项目排名；模型、数据版本、Prompt、检索预算和 Judge 口径不同。
6. 外部项目的“模型可换”不代表“记忆写入质量不依赖模型”；抽取、实体消歧、冲突解释和反思通常仍有模型质量依赖。

---

## 2. 研究范围、材料清单与证据等级

### 2.1 收到并读取的四份主报告

| 编号 | 文件 | 角色/主张重点 | 本次可用状态 |
|---|---|---|---|
| R01 | `muse_long_term_memory_research_report.md` | A/B/C 分类；Cloud Brain + Independent Muse Core；Mem0/Hindsight/Cognee/LangMem/Memori/Letta/Graphiti/qmd/SQLite | 文件可读，原文保留于附录 A |
| R02 | `Muse 长期记忆系统：现有技术与开源方案调研报告.md` | 反向证据、六条硬约束、七项目比较、四条技术路线、评测批判、五层模型 | 文件可读，原文保留于附录 B |
| R03 | `Muse长期记忆系统-独立技术调研报告-2026-12-10.md` | 声称源码审查 Memory Index；双时态、证据约束、实体 ID、推断升级、身份写保护 | 文件可读，原文保留于附录 C；所述源码未随报告提供 |
| R04 | `research.zip` 内 `muse-memory-research-report.md` | 综合报告、Muse v1.0 基线、项目比较、Export Bundle、M14 验证计划 | 主报告及辅助文件已从 ZIP 读取；原文和台账保留于附录 D 及附录 E |

R04 ZIP 实际包含 11 个条目：Muse 研究目录中的主报告、执行摘要、comparison matrix、evidence ledger、validation plan、README、两个 Neon prompt，以及 3 个与 Muse 研究无关的 Neon 材料。Neon 审查提示词虽存在，但 R04 README 明确说明外部审查在输入阶段失败，未获得有效 Neon 独立审查结果。该失败不能算作外部 AI 的支持证据。

### 2.2 证据等级

本报告使用下列标签，防止将营销、作者结论和实际验证混在一起：

| 标签 | 含义 | 可以支持什么 | 不可以推导什么 |
|---|---|---|---|
| `[O]` | 官方文档/官方帮助中心/官方仓库文档 | 项目公开声明的接口、部署、功能 | 功能在 Muse 环境一定可用或性能一定达标 |
| `[C]` | 直接阅读公开源码 | 某版本代码路径、字段、调用方式 | 运行时行为、生产性能，除非实际执行 |
| `[P]` | 原始论文/会议论文 | 研究方法、论文实验结果 | 生产系统普遍表现 |
| `[G]` | GitHub 元数据、Release、Issue | 项目活跃度、社区反馈、版本线索 | 社区意见等同官方保证 |
| `[S]` | 作者/厂商自报 Benchmark | 形成待复现实验假设 | 跨项目排名或独立证明 |
| `[X]` | 未核实、未复现、版本冲突或二手转述 | 明确列出待查事项 | 作为已确认事实 |
| `[R]` | 用户提交报告的陈述 | 证明该报告作者作出该陈述 | 自动证明陈述本身正确 |
| `[I]` | 本报告综合推断/工程建议 | 作为决策候选 | 当作实测结果 |

### 2.3 研究范围边界

本次任务是整理四份报告，不是全面重新部署所有候选系统。已补充查看的当前官方页面包括 Mem0 OSS overview/configuration、Graphiti v4 文档与 edge 源码、Hindsight README/export-bank、Cognee GitHub、Letta MemFS、LangMem background quickstart、SQLite FTS5 文档。未对这些项目进行完整安装、benchmark 重跑或安全审计。

---

## 3. Muse 当前基线与已知状态

### 3.1 v1.0 文件结构（来自 R04/R02/R01 的用户材料转述）

| 目录/文件 | 设计职责 | 处置建议 |
|---|---|---|
| `00_RULES` | 写入、冲突、权限、删除和保护规则 | 保留；逐步将自然语言规则映射为可测试规则 |
| `01_CORE` | 身份、用户、关系、决定、环境等长期高信号信息 | 保留；明确哪些是事实、偏好、推断和当前状态 |
| `02_TOPICS` | 项目、人物、领域专题 | 保留；加入稳定实体 ID 与来源引用 |
| `03_RAW` | 原始身份文件、日志、历史镜像和增量原文 | 保留；追加式，不因 Core 整理而删改 |
| `04_INBOX` | 新信息进入 Core 前的暂存/判断区 | 保留；作为候选与确认工作流 |
| `05_RETRIEVAL` | INDEX → Core → Topic → Raw 按需检索 | 保留；索引只能是派生层 |
| `06_BACKUP` | 备份、恢复与登记 | 保留；增加真正的恢复演练 |
| `99_CHANGELOG` | 变更记录 | 保留；关键操作事件化 |
| `MANIFEST.sha256` | 文件完整性校验 | 保留；加入 Export Bundle manifest/version |

### 3.2 R04 记录的现状（尚未由本次直接检查底层库）

R04 主报告/证据台账称：

- Drive 上的 Markdown 文件树是正式存储，不是已上线的关系数据库或知识图谱。
- 旧库仍是唯一正式写入来源；新库完成基础验收，但尚未冻结旧库或切换正式入口。
- 第二轮整改后，Core 53 项追溯为 51 项完全支持、2 项部分支持、0 项冲突、0 项待裁决。
- MANIFEST 记录 155 OK / 0 FAILED；Drive 工作区 156 个文件，差额为清单自身。
- 六项能力测试（新增、重复、更新、冲突、临时状态、历史检索）全部通过，测试用虚构数据并已清理。
- 迁移曾遗漏 8 条 Raw 增量，之后逐字补录；这提示单次快照迁移不足，需要持续增量核对。
- R04 所述 Memory Index 为 Python 3.11 + SQLite 3.40.1 FTS5，纯标准库、离线可重建；第二轮原型测试 16/16 通过，但尚未在正式库只读副本验收，也未接入 `MEMORY.md`。

**证据边界**：这些数字是 R04 对它所读取的 Muse 审计/验收材料的转述。ZIP 中包含 R04 的 `evidence-ledger.md`，但没有包含台账列出的四份原始 Muse 审计/验收文件，也没有 Memory Index 源码。因此本报告不把它们写成“本次独立复验结果”。

### 3.3 仍需核实的现实状态

- 旧库和新库的实际文件树、差异、增量同步机制。
- 原始对话能否完整批量导出；不能导出的范围应标 `coverage: partial`。
- Memory Index 当前源码版本、数据库 schema、锁机制、文件监听和 stale-result 行为。
- 真实库只读副本的解析错误率、Core→Raw 引用稳定性、重建耗时。
- 当前规则中的取消、重启、纠错、撤回、遗忘语义是否已机械化。

---

## 4. 四份报告各自观点：共识、差异与反对意见

### 4.1 R01：Independent Muse Core + Cloud Brain

**独特贡献**：将行业方案分成 A 独立记忆组件、B 完整 Agent Runtime、C 专项技术组件；强调 Muse 本体不等于底模、Runtime 或记忆系统；建议 PVE/Linux 独立核心，Windows 负责桌面与设备交互，Hatch 仅过渡。

**主要建议**：
- 研究 Mem0、Hindsight、Cognee、Memori、LangMem；不整体迁 Letta。
- 借 Graphiti 双时态 schema，不急于引 Neo4j/FalkorDB。
- qmd 或 SQLite FTS5 + sqlite-vec 是轻量检索方向。
- Markdown/Event Log + SQLite 双时态索引 + MCP/API；原始事件不可变，事实带类型、时间、状态和证据。
- 保留 SOUL/IDENTITY/USER、规则层、任务状态机和 Inbox 单写者追加机制（但这些文件的实际存在/内容仅为 R01 审查材料所述）。

**R01 的风险/局限**：其对 Hindsight、Mem0 等功能和 Benchmark 的部分表述来自项目文档或论文自报；其引用的 Muse 本地审查文件没有随 R01 上传，本次不能独立检查。R01 认为 qmd/SQLite 轻量且证据追溯强，但中文检索、索引规模和并发必须实测。

### 4.2 R02：反向证据与系统边界审查

**独特贡献**：强调六条硬约束：进程可分离、格式不自私、身份可钉住、解释与证据分离、单机可跑、全量可导出。把项目按 A/B/C 分类，并警告“无模型依赖”不等于模型不会影响写入质量。

**主要建议**：
- 追加式原始事件 + 事实状态 + 程序物化视图 + 可重建索引 + 异步维护 + 独立身份层。
- 对 Graphiti/Hindsight 的双时间和来源链作重点借鉴；对 Mem0/Cognee 的抽取/管线依赖持谨慎态度。
- 不整体迁移 Letta；LangMem 依赖 LangGraph store，不宜做 Muse canonical store。
- 建议以 FTS/时间过滤为先，向量需真实数据证明收益。
- 冲突默认保留双方，模型提出建议，程序记录状态，人类确认高风险事实。
- 把“遗忘”与物理删除分开，明确备份/摘要/索引残留边界。

**R02 保留的反对意见**：报告质疑部分长期记忆 benchmark 的标注质量、LLM Judge 稳定性、全文上下文基线和真实代码任务的记忆收益；它提出 Mem0/Graphiti 可能出现成本较高而准确率不占优的观察，但这些具体数值和第三方审计必须回到原始数据核验，不能视为已证实普遍规律。

### 4.3 R03：Memory Index 源码审查主张与写入侧缺口

**独特贡献**：R03 声称做了 Memory Index 原型源码级审查，并将缺口拆成：第二时间轴、来源约束而非约定、实体无 ID、推断无法升级、身份层缺写保护、写入层仍依赖手写 Markdown 与格式约定。提出反事实记忆干预实验，避免只验证“引用看起来相关”。

**主要建议**：
- 保留轻量 Markdown + SQLite 方向。
- 增 `valid_to`、`superseded_at`，支持 as-of 查询。
- 每条 Claim 必须有证据引用；统一 claim-level/document-level source。
- Identity Layer 与一般事实隔离，模型只读、人工批准写入。
- 实体用稳定 ID 和 alias/merge 记录，不只靠字符串相等。
- 推断升级为事实需确认记录，不覆盖原始推断。
- 检索实验替换记忆值，验证模型是否真的使用记忆。

**R03 局限/不确定**：其源码清单统计总行数与列出文件行数存在差异（报告自述总计 3,628 行，列出的九文件合计约 2,992 行，可能有统计口径或未列文件差异，需原作者澄清）。R03 的原型源码没有在当前上传文件中，本次无法独立复核。其未核实事项包括若干 2026 论文/项目、LoCoMo 标注错误率与 Judge prompt 波动、Memori 论文编号、Zep CE 状态、PostgreSQL 18 双时间语法等。

### 4.4 R04：把共识转成可执行契约和验证矩阵

**独特贡献**：R04 主报告 + evidence ledger + comparison matrix + validation plan 形成较完整交付。它明确把 Muse v1.0 定位为文件式 Raw/Core/INBOX 系统，把“事实—证据—当前视图—索引”分层，并提出 M1–M14 实验。

**主要建议**：
- 不推倒 v1.0，不整体迁移。
- 新增 Episode、Claim、Decision、Current Projection；索引可重建。
- 进一步将 Evidence 独立为一等对象，是本次综合建议的工程细化。
- 借 Graphiti 双时态；Cognee 冲突决策/COGX；Hindsight 证据分层和 bank export；Letta MemFS；Mem0 混合检索。
- 先做 Hindsight/Graphiti/Cognee 同题 PoC，不用厂商自报分数选型。
- R04 记录的 Neon 外部模型审查未完成，因此不纳入“AI 外部共识”。

**R04 的证据限制**：evidence ledger 声称四份 Muse 原始审计/验收材料已核对并列出 SHA-256，但这四份文件未出现在本次 ZIP；R04 自己对文件的摘要可引用为 `[R]`，不能声称我们重新读取了底层文件。R04 主报告中对 Cognee、Hindsight、Mem0 等功能的描述也应按所列版本和日期理解，后续接入需固定 commit/package。

### 4.5 共识与分歧总表

| 议题 | R01 | R02 | R03 | R04 | 综合处理 |
|---|---|---|---|---|---|
| Muse 与模型/Runtime 解耦 | 强调 | 强调 | 强调 | 强调 | 作为硬约束 |
| 原始历史不可变 | 强调 | 强调 | 强调 | 强调 | 作为硬约束 |
| 双时态 | 推荐 | 推荐 | 核心缺口 | 推荐 | v1.1 必做 schema/测试 |
| Evidence 强制关联 | 建议 | 硬约束 | 核心缺口 | 明确来源链 | v1.1 必做 |
| Identity 单独权限 | 建议 | 独立层 | 最高风险缺口 | 纳入规范 | v1.1 先定义权限，物理隔离按风险评估 |
| 向量检索 | 倾向轻量可选 | 先 FTS | 不急于向量 | 可选派生索引 | 先 FTS，后按题集决定 |
| 图数据库 | 不建议 | 不建议 | 不建议 | 不建议 | 暂缓 |
| Hindsight | 重点候选 | 参考/需实测 | 深入参考 | PoC 优先 | 隔离 PoC，不做唯一后端 |
| Cognee | 可研究 | 管线复杂谨慎 | 作为冲突参考 | 借冲突/COGX | 只借机制，核许可证/商业边界 |
| Letta | 不整体迁移 | 不迁移 | 仅思想参考 | 借 MemFS | 不替换 Runtime |
| 事实更新 | superseded | 追加式+状态 | 双时态+证据 | decision+projection | 追加 Claim，决策可审计 |
| 自动整理 | 异步 | 低频/批处理 | 写入层优先 | M14 低维护 | 候选异步，人工门槛 |

### 4.6 AI 观点分歧应如何保留

- R01 的“qmd/SQLite 组合极契合、可快速复用”是架构判断，不等于已经通过 Muse 中文检索基准。
- R02 对 Benchmark 的怀疑比其他报告更强。其提出的具体噪声/分数下降/成本差异保留为待核验主张，不纳入确定性结论。
- R03 把写入侧缺口排在检索之前；R01 的结构化检索组件比较较多。本报告采纳 R03 的优先级判断：先解决事件、事实、来源、状态，再优化召回。
- R04 对 Cognee 冲突机制、COGX 与 Hindsight export 的具体可用性评价较积极，但仍属于文档/源码分析；应通过 PoC 验证实际导入导出、删除残留和权限语义。
- Neon review 不是第五个 AI 观点：R04 说明外部审查未成功。

---

## 5. 技术路线全景与分类

### 5.1 A/B/C 分类

| 类别 | 定义 | 代表 | 对 Muse 的适用边界 |
|---|---|---|---|
| A：独立记忆组件/服务 | 可由不同模型或 Runtime 调用，负责写入、存储、整理、检索 | Mem0、Hindsight、Cognee、部分 LangMem/Memori | 候选后端或 PoC；必须保留 Muse canonical export |
| B：完整 Agent Runtime | 管模型循环、工具调度、状态和记忆 | Letta/MemGPT、LangGraph 运行时 | 不作为 Muse 本体核心，避免 Runtime 锁定 |
| C：专项组件/原语 | 解决检索、双时态、文件版本、数据库、事件日志等单点能力 | Graphiti schema、qmd、SQLite FTS5、sqlite-vec、git、JSONL | 可组合移植，优先小而确定的零件 |

### 5.2 四/五条路线不是单一演进序列

1. **上下文分页/自编辑路线**：MemGPT/Letta。强项是 context window 管理；不等于长期事实审计系统。
2. **LLM 抽取与 CRUD 路线**：Mem0、LangMem。强项是把对话转成可检索事实；风险是抽取误差、状态覆盖、证据粒度不足。
3. **时间知识图谱路线**：Graphiti/Zep、部分 Cognee。强项是关系与事实有效期；成本是图后端、实体消歧、LLM 写入。
4. **认知分层/读写不对称路线**：Hindsight、CoALA、Generative Agents。强项是原始经历、事实、观察/反思分层；风险是观察与模型信念不能被当作原始事实。
5. **文件/SQL 本地优先路线**：Markdown、Basic Memory、qmd、Memori、SQLite。强项是可读、可迁移、低运维；风险是需要自己定义稳定 schema、冲突规则和检索质量。

---

## 6. 重点项目逐项比较

> 许可证是报告核查时的基线信息，不是法律意见；使用前必须按确切 tag、package、依赖和商业分发方式复核。

### 6.1 Mem0 OSS / Platform

**报告共识**：作为事实抽取和混合检索参考有价值；不建议成为 Muse 唯一事实源。

- R01 记载：User/Session/Agent API；LLM 提取 ADD/UPDATE/DELETE/NOOP；向量 + BM25 + 可选图；默认本地 Qdrant/SQLite 历史或 Docker PostgreSQL/pgvector。
- R02/R04 更细化：当前 OSS 文档/版本出现 ADD-only 抽取路径，但显式 update/delete API 仍存在；OSS 与 Platform 的图/时间/benchmark 能力必须分开。
- 当前官方 OSS overview/configuration 显示可作为库或自托管服务，默认组件包含 LLM、embedding、向量库与历史库；官方配置文档明确 graph memory 属于 Platform 功能，不应将托管图功能算给 OSS。见证据索引 [E-01–E-04]。
- Mem0 README 的当前 benchmark 表明确说明成绩来自 managed platform，包含 proprietary optimizations，OSS 成绩不应视为相同。此为本次补充核查的关键限制。

**优点**：API 设计、实体增强、语义/BM25 融合、活跃生态、provider 可配置。

**风险**：写入质量依赖抽取模型；当前记忆记录不等于不可变原始事件；显式 update/delete 仍需受 Muse 的状态机约束；向量空间与 embedding 模型绑定；托管服务功能和 OSS 不等价。

**Muse 处置**：只作 retriever/抽取候选 PoC；不作 canonical store。

### 6.2 Graphiti / Zep

**报告共识**：最值得借鉴的是时间语义和 episode→fact provenance，不是立即引入图数据库。

- `valid_at`/`invalid_at` 表示事实在现实世界的有效区间；`expired_at` 表示系统发现/标记失效的事务时间；`reference_time` 与 episode 参考时间有关。
- 冲突识别可能由 LLM 参与，确定性代码负责关闭旧事实时间窗；旧边不物理删除。
- 当前 Graphiti v4 官方文档说明其为开源 temporal context graph，增量接收 episodes，更新实体/关系并支持混合检索。官方 edge 源码中能看到 `valid_at`、`invalid_at`、`expired_at` 和 episode refs。

**优点**：时间模型表达力强、episode 关联、关系检索。

**风险**：图数据库部署/备份成本；实体消歧与时间抽取依赖模型；抽取失败可能留下时间缺失；Graphiti OSS 与 Zep Cloud/企业能力不能混写。

**Muse 处置**：移植双时态字段与状态转换；先在 SQLite 关系表实现。只有真实 2–3 跳关系查询证明图数据库显著有益，才做图后端 PoC。

### 6.3 Letta / MemGPT / MemFS

**报告共识**：借鉴分层、归档、文件索引和版本控制；不整体接管 Muse Runtime。

- MemGPT 论文提出 OS 风格分页和上下文管理；它解决的是有限上下文下的记忆调度。
- Letta 是 stateful agent runtime。R02/R04 指出当前官方实现路径和 legacy 状态需按版本确认。
- 当前 MemFS 官方文档说明 memory 存在 agent-owned git repository，根 `MEMORY.md` 是索引，目录可按需加载；普通文件搜索是基础，语义/混合搜索需要额外组件。Local-only agent 的备份责任在用户侧。

**优点**：文件树、git 历史、索引文件、按需加载、上下文管理。

**风险**：完整迁移会带入 Agent loop、工具、prompt、状态 schema；MemFS git 历史不自动等于每条 Claim 有来源和双时态。

**Muse 处置**：借鉴 MemFS 目录组织和 git 版本；不以 Letta 作为 Muse Core 或 Runtime。

### 6.4 LangMem

**报告共识**：借鉴 hot path / background 分工，不依赖其 store/schema 作为 Muse canonical contract。

- 官方 background quickstart 显示后台 memory manager 从会话抽取记忆，示例采用 LangGraph store；示例 InMemoryStore 不持久化，生产应换 persistent store（如 AsyncPostgresStore）。
- 其语义/情景/程序记忆分类可作为概念参考，但 revision、来源、冲突、双时态由调用方 schema/store 决定。

**优点**：即时写入与后台整理可分；生态整合方便。

**风险**：LangGraph 依赖、模型提示驱动、默认 schema 不强制 source episode/evidence；不是独立存储服务。

**Muse 处置**：只借鉴异步整理工作流；不作为基础数据模型。

### 6.5 Cognee

**报告共识**：冲突决策与可移植 COGX 交换值得借鉴；整体平台和多存储拓扑暂缓。

- 报告所述功能：remember/recall/improve/forget；图/向量/关系元数据/文件后端可组合；冲突列表可以接受一个事实、将另一事实保留为 superseded evidence；COGX 以普通文件包、JSONL、manifest 等导出/导入。
- R04 台账称单 Postgres 图存储仍为 demo，生产版本需 licensed product；完整 hash-chain audit 默认关闭；现行 temporal 检索不等于完整双时态事实模型。上述边界接入前需在确切版本核对。

**优点**：冲突工作流、来源引用、portable archive。

**风险**：系统复杂度、多个后端维护、企业/商业功能边界、COGX 恢复完整性需要实测。

**Muse 处置**：借鉴 conflict decision 和 export bundle；不引入整套 Cognee 作为正式底座。

### 6.6 Hindsight

**报告共识**：最值得做独立 memory service PoC，但不作为 Muse 唯一真相源。

- 四类记忆：world facts、experiences、observations、mental models/pages。
- `retain` 提取事实/时间/实体/关系；`recall` 做混合检索；`reflect` 进行更高成本的多步推理。
- observation 保留 supporting evidence、quote、proof count；source memory 删除会影响关联 observation，需要测试残留范围。
- 当前官方 README 显示 MIT license、可 Docker/裸机/embedded 运行，并提供 MCP endpoint；官方 export-bank 文档说明 ZIP 导出 documents/facts/observations/config 等，不导出 embeddings，导入时重建 embeddings。导出命令标为 PostgreSQL only。

**优点**：事实/经历/观察分层、source evidence、独立服务、导出迁移。

**风险**：retain/reflect 依赖模型；PG + pgvector 运维；删除 source 与备份/WAL/附件残留；license/package metadata 曾存在报告所述不一致，须按具体 artifact 核对。

**Muse 处置**：隔离 PoC，对比 30 题；核查来源链、删除、bank export/import、恢复、token/延迟/内存。

### 6.7 Memori、qmd、Basic Memory、EverOS、sqlite-vec

- **Memori**：R01/R03 将其视为 SQL-native/SQLite 方向；R03 提到论文编号未核实。可作为单库 SQL 思路候选，需查版本、许可证、真实 schema 和迁移。
- **qmd**：R01 将其视为本地 Markdown BM25 + 轻量向量 + rerank + MCP；中文混检和索引质量未在 Muse 数据上测试。适合作为可选检索对照。
- **Basic Memory**：Markdown 本地优先，便于人读与迁移；R02 指出缺少事实级时间语义。许可证在 R01/R02 记录需按当前仓库 tag 核对（R02 记 AGPL-3.0）。
- **EverOS**：R03 将其作为 Markdown 真相源的对照项目；当前上传报告没有提供足够源码/实验以确定成熟度与具体适配成本。
- **sqlite-vec**：可作为 FTS5 之外的向量扩展候选；需测 SQLite 版本兼容、并发、索引重建和 embedding 迁移。

---

## 7. 记忆系统的关键技术问题

### 7.1 原始事件与派生事实必须分离

Raw/episode 记录“说过/发生过什么”；Claim 记录系统从来源中抽取的事实、偏好、决定、推断或状态。摘要、profile、observation、mental model 不能替代原始事件。

### 7.2 双时态：现实有效时间与系统获知时间

建议区分：
- `valid_from` / `valid_to`：事实在现实世界中成立的时间区间。
- `recorded_at`：系统何时记录/获知。
- `superseded_at`：旧 Claim 何时被新 Claim 替代（事务层状态变化时间）。
- `event_time` / `occurred_at`：原始事件发生时间。

例如用户 3 月 20 日搬家、4 月 1 日告知系统：事实有效时间从 3 月 20 日变化，系统获知时间为 4 月 1 日。这样可以回答“现在住哪里”“3 月 25 日实际住哪里”“3 月 25 日系统当时知道什么”。

### 7.3 证据来源要成为数据库约束，不只是 Markdown 约定

每个高价值 Claim 至少要有：
- 一个或多个 `episode_id` 或 `source_id`；
- `source_hash`；
- 可恢复 `locator`（行号仅辅助，不作为唯一稳定 ID）；
- 必要时 quote/quote hash；
- `evidence_role`（supports/refutes/context）。

若来源无法定位，必须显式 `unsupported` 或 `source_missing`，不能伪装为有证据。

### 7.4 状态机与 Decision Event

建议将事实状态、任务状态、上下文状态、可见性/删除状态分开。

**事实状态**：`pending_confirmation`、`active`、`disputed`、`superseded`、`retracted`、`expired`。  
**任务状态**：`requested`、`accepted`、`running`、`succeeded`、`failed`、`cancelled`、`restarted`。  
**上下文状态**：`resident`、`summarized`、`evicted`（只影响上下文，不改变事实真值）。  
**可见性/删除状态**：`visible`、`hidden`、`archived`、`redacted`、`deleted`，物理删除需单独授权。

所有接受、拒绝、纠错、取消、重启、遗忘、迁移、恢复等操作应写入 append-only Decision/Operation Event，含 `requested_by`、授权、理由、有效时间和幂等键。

### 7.5 实体消歧

使用稳定 `entity_id`，把别名、拼写、关系和合并决策单独记录。字符串相同不必然是同一实体，字符串不同也不必然是不同实体。合并必须保留来源和可撤销的映射，不让模型静默改写实体身份。

### 7.6 推断升级与模型解释分离

- `explicit`：用户明确陈述。
- `inferred`：模型推断。
- `confirmed`：经用户/授权流程确认。

推断升级为确认事实时，新增确认 Claim 或 Decision，不覆盖原始推断；保存 `extractor`、`extractor_version`、`prompt_hash`、模型 provider/model/version 和 confidence。多个模型意见不同，应并存或进入 disputed，不由“最新模型”自动取代旧意见。

### 7.7 检索分路

- 精确：ID、路径、标题、日期、实体、FTS5。
- 历史：valid-time/recorded-time 条件查询。
- 语义：可选 embedding retriever，只在真实题集证明有增益时启用。
- 关系：第一阶段 SQL relation table；需要多跳时才图后端。
- 解释：返回 `hit → claim → evidence → episode/source` 的完整来源链。

SQLite FTS5 是全文检索扩展，不是中文语义检索系统；需单独测试 tokenizer、bigram/自定义 tokenizer、短语、混合中英、别名和同义表达。官方文档见 [E-25]。

### 7.8 并发与单写者

SQLite WAL 可改善读写并行，但 SQLite 写事务仍有单写者约束；不应让多个 Agent/设备直接同时写同一数据库。推荐 Muse Core 提供单写者队列、幂等写入和多读者接口；数据库文件不放普通网络文件系统上供多主共享。需要查 SQLite WAL 官方说明后再部署（见 [E-26]）。

### 7.9 遗忘与删除

区分：默认检索隐藏、事实失效、Claim 撤回、原始来源物理删除、派生摘要清理、索引清理、备份/WAL/对象存储清理。每项必须有授权和残留报告。不能把“隐藏”说成“彻底删除”，也不能把“数据库删行”说成“备份已清除”。

### 7.10 可迁移 Export Bundle

建议包含：
- 原始 Markdown/附件及路径；
- canonical `episodes.jsonl`、`claims.jsonl`、`evidence.jsonl`、`decisions.jsonl`、`entities.jsonl`；
- schema version、软件版本、迁移脚本；
- `MANIFEST.sha256`、总量统计、覆盖范围声明；
- `README` 恢复步骤；
- 可重建 projection/FTS 配置；
- 随机样本和自动验证报告。

向量 Embedding 不作为必须迁移数据；换 embedding 模型时允许重建。恢复演练不得调用 LLM 重新抽取，否则无法证明语义数据本身可迁移。

---

## 8. 推荐架构与数据契约

### 8.1 总体架构

```text
用户 / GPT / Claude / Gemini / 本地模型 / Hatch / Windows 工具
                         |
                         v
                 Muse Core API
        remember / propose_claim / search / history
          explain / decide / export / restore / forget
                         |
           +-------------+-------------+
           |                           |
           v                           v
    Canonical Store              Projection & Index
 Episodes / Claims / Evidence    Current view / FTS5
 Decisions / Entities            Optional vector / graph
           |                           |
           +-------- rebuild/verify ---+
                         |
                         v
             Portable Export Bundle
```

### 8.2 逻辑对象与字段

**Episode（原始事件）**

```text
episode_id
occurred_at / event_time
recorded_at
actor: user | muse | tool | system
channel: chat | voice | hook | connector | import
content_ref
content_hash
source_type
coverage: complete | partial | unknown
immutable: true
```

**Claim（派生事实）**

```text
claim_id
entity_id / subject
predicate
value
scope
kind: explicit | inferred | confirmed | preference | decision | task_state
certainty / confidence
valid_from / valid_to
recorded_at / superseded_at
status
supersedes_claim_id[]
extractor / extractor_version / prompt_hash
model_provider / model_name / model_version
```

**Evidence（来源证据）**

```text
evidence_id
claim_id
episode_id / source_id
source_hash
locator
quote_hash
quote_text (optional; policy-controlled)
evidence_role: supports | refutes | context
```

**Decision / Operation Event（操作决策）**

```text
decision_id
operation: accept | reject | correct | cancel | restart | forget | migrate | restore
 target_ids[]
requested_by
approved_by
requested_at / effective_at
reason
authorization_scope
idempotency_key
```

**Entity（实体）**

```text
entity_id
canonical_name
entity_type
aliases[]
created_at
merged_into (nullable)
merge_decision_id (nullable)
```

**Current Projection（当前视图）**由确定性查询/代码生成，不是第二套独立真相。Projection 记录 `generated_at`、`schema_version`、`source_watermark` 和 `build_config_hash`。

### 8.3 建议操作 API

| API | 语义 | 约束 |
|---|---|---|
| `remember` | 追加原始事件/记录 | 不允许覆盖旧 Episode |
| `propose_claim` | 模型或规则提出 Claim 候选 | 不自动成为 active |
| `search` | 精确/全文/可选语义检索 | 返回来源引用与状态 |
| `history` | as-of / transaction-time 查询 | 明确时间轴 |
| `explain` | 解释事实来源和决策链 | 返回 evidence/source chain |
| `decide` | 接受/拒绝/纠错/取消/重启 | 权限、理由、幂等键必需 |
| `export` | 导出可迁移包 | 带 manifest/schema |
| `restore` | 从导出包恢复 | 不调用 LLM 重抽取 |
| `forget` | 按范围执行遗忘流程 | 必须声明删除范围与残留边界 |

### 8.4 身份层权限

身份/人格/关系原则属于高敏感、高连续性数据。建议：
- Identity Layer 与普通自动抽取 Claim 分开 namespace/表/文件权限。
- 模型默认只读；可提出修改候选，但不直接写入。
- 只有用户明确授权或受信任的确定性流程可以批准写入。
- 任何身份修改都记录前后版本、理由、来源和批准人。
- 测试未授权模型写入应 100% 拒绝。

---

## 9. 模型依赖与多模型治理

### 9.1 运行依赖与质量依赖

| 能力 | 是否需要模型在线 | 质量是否依赖模型 |
|---|---|---|
| Raw 保存/读取、哈希、备份/恢复 | 否 | 否 |
| Claim 状态机、双时态查询、Decision 记录 | 否 | 否（规则需正确） |
| 来源定位、权限、导出 | 否 | 否 |
| SQLite FTS5 | 否 | tokenizer/索引实现影响召回，不依赖 LLM |
| 事实抽取、摘要、反思 | 是（自动流程） | 高 |
| 实体消歧、复杂冲突解释 | 可选 | 高 |
| Embedding | 需要 embedding 模型 | 高 |
| 当前视图生成 | 否 | 不应依赖模型裁决 |

**目标**：模型全部离线时，Muse Core 仍能保存、读取、查询、查看历史、管理状态、导出和恢复现有记忆。暂停自动抽取、reflect 和语义检索即可。

### 9.2 多模型写入规则

- 所有模型共用同一 canonical schema 与 API。
- 每个派生 Claim 标注模型/provider、模型版本、extractor 版本、prompt hash。
- 不允许模型直接 SQL/文件写正式记忆。
- 模型输出候选，程序校验类型、来源、时间格式、权限和幂等性。
- 不同模型对同一证据解释不同时保留各自候选，必要时 `disputed`；不以新模型自动覆盖旧模型解释。
- 高风险事实、身份、关系和重大状态变更采用人工确认。

---

## 10. 现有 Muse 设计：保留、升级、替换、暂缓

### 10.1 保留

- Raw/Core 分离和 Raw 历史保护。
- INBOX 晋升，不让每条对话自动写入 Core。
- Topics 专题结构和按需检索。
- Rules、人工确认、高风险变更授权。
- SOURCE_INDEX / Core→Raw 引用思想。
- MANIFEST SHA-256 与备份登记。
- SQLite FTS5 可重建索引方向（先验收后接入）。
- 单写者追加机制和低频维护理念。

### 10.2 升级

- 行号来源升级为 `source_id + content_hash + locator`，行号仅辅助。
- 自然语言冲突规则升级为 Claim 状态机与 Decision Event。
- 文件 mtime/单一时间戳升级为事件时间、有效时间、记录时间。
- 当前 Core 内容升级为确定性 Current Projection（保留可人工编辑的说明，但不能与事实库双写冲突）。
- 实体字符串升级为稳定 `entity_id` + alias/merge history。
- 推断升级为确认事实时追加确认事件，不覆盖原推断。
- 备份升级为 Export Bundle + 空目录恢复演练。
- API 升级为统一 REST/CLI/MCP 接口。

### 10.3 替换/收紧

- 将“删除旧事实”替换为“标记 superseded/retracted/expired，保留来源和时间”。
- 将模型直接改写正式 Core 的路径替换为候选—验证—决策—投影。
- 将多个 Agent 直接并发写文件/数据库的做法收紧为单写者队列或显式锁与冲突检测。
- 将“备份完成”替换为“备份 + 恢复验证通过”。

### 10.4 暂缓

- Neo4j/FalkorDB/其他重型图数据库。
- 强制向量数据库/Embedding 检索。
- 整体迁入 Letta、Mem0、Cognee、Hindsight 或 Zep 平台。
- 每轮/每日全库自动总结或自我改写。
- 未完成真实只读副本验收就把 Memory Index 接入正式 `MEMORY.md`。
- 自动冲突裁决、置信度衰减驱动事实删除、跨会话画像推断自动晋升。

---

## 11. 评测方法与 14 项验收矩阵

### 11.1 外部 Benchmark 能证明什么

| Benchmark | 适合测 | 不足以证明 |
|---|---|---|
| LongMemEval | 信息抽取、多会话推理、时间推理、知识更新、弃答 | 原始历史完整性、身份权限、导出恢复、删除残留 |
| LoCoMo | 长对话 QA、事件摘要、多模态生成等 | 当前/历史状态隔离、权限和来源约束 |
| MemoryAgentBench | 精确检索、测试时学习、长程理解、冲突解决 | 真实长期陪伴和个人工作流的全部要求 |
| Muse 自定义题集 | Raw→Claim→Evidence、状态机、来源、恢复、身份保护 | 跨模型泛化的普遍结论 |

禁止把 Mem0、Hindsight、Zep、Cognee 不同任务/模型/Prompt/Judge 的自报分数放在同一列直接排名。

### 11.2 R04 M1–M14 验证矩阵（保留原意）

| ID | 假设/测试 | 最小实验 | 通过条件 | 失败处理 |
|---|---|---|---|---|
| M1 | Raw/Core 可迁移 | 脱敏只读库复制、manifest、脱离 Drive/Hatch 读取 | 每条 Core 有 Raw/增量来源或显式 unsupported | 暂缓迁移，补 Raw/缺口 |
| M2 | locator 不依赖易漂移行号 | 编辑前文、移动文件、重建索引 | hash 一致可定位；内容变更明确 stale | 行号降级为辅助，补 hash |
| M3 | Current Projection 不成第二真相 | 从 active claims 生成视图并核对 | 可重建，冲突不静默选择 | 暂不启用，人工裁决 |
| M4 | 取消/重启不误报冲突 | running→cancelled→restarted，混合缺失时间 | 仅显式事件推进；缺时间 pending | 保持 pending |
| M5 | 冲突保留双方 | fact A/B，拒绝、重选、重复决策 | 双方证据保留，当前只显示 accepted，幂等可审计 | 回退人工流程 |
| M6 | 历史/当前查询分开 | “现在在哪”与“当时在哪” | 新旧 Claim 有区间并能分别回答 | 不宣称支持历史状态 |
| M7 | 索引可重建 | 删除 SQLite 并重建 | 原文无损、重建成功、记录耗时差异 | 不把索引当备份 |
| M8 | 并发不破库 | 2–4 个写入者写隔离副本 | 锁/单写者机制可验证，无静默丢失 | 单写者队列 |
| M9 | 写入不依赖单一模型 | 两个 provider 抽同一候选集 | schema 一致、失败显式、无私有状态 | 降低自动晋升 |
| M10 | Export/Restore 脱离原平台 | 空目录恢复，不调用 LLM 抽取 | 文件、Claim、来源、manifest 通过，索引可重建 | 不宣称可恢复 |
| M11 | 遗忘符合用户预期 | 隐藏、失效、撤回、物理删除、备份清理 | 每个范围有授权和残留报告 | 仅开放低风险隐藏/失效 |
| M12 | 外部服务是可选后端 | Hindsight bank 同题 30 题 | 来源、历史、export/import、成本合格 | 不引服务，只借模型 |
| M13 | 图数据库值得 | 真实样本 2–3 跳关系/时间查询 | 明显优于 FTS/关系表且运维可控 | 继续关系表/FTS |
| M14 | 日常维护轻量 | 两周试运行 | 人工低于预算，无重复/错写累积 | 降低自动抽取，改批处理 |

### 11.3 额外建议的测试

- **反事实记忆干预**：把记忆中某值替换成虚构值，检查模型回答是否随之改变；用于验证模型是否真正使用检索记忆，而不是依赖参数知识或上下文残留。
- **来源定位稳定性**：文件前插入行、移动路径、换行符、重命名后定位。
- **模型离线测试**：关闭所有模型，检查读写、历史、状态、导出恢复是否可用。
- **身份权限测试**：未授权模型写入身份层必须拒绝。
- **遗忘残留检查**：检查源文件、Claim、FTS、向量、摘要、日志、WAL、备份和对象存储。
- **中文混合检索**：至少 20–50 个真实问题，覆盖中英混合、别名、错别字、日期、路径、精确 ID、语义改写。

### 11.4 实验记录字段

```text
case_id, dataset_version, code_commit/package_version,
model_provider/model_version, prompt_hash,
correctness, source_citation_correct,
current_state_correct, historical_state_correct,
conflict_behavior, export_restore_result,
latency_ms_p50/p95, input_tokens, output_tokens,
manual_interventions, residual_risks
```

---

## 12. 实施路线图

### 阶段 0：保护现状（不改正式入口）

1. 冻结只读快照，脱敏后建立 manifest。
2. 记录旧库/新库差异和增量水位。
3. 确认 Raw 覆盖范围，无法导出的明确标 partial。
4. 备份并在空目录恢复一次。

### 阶段 1：Memory Contract

1. 定义 Episode/Claim/Evidence/Decision/Entity schema。
2. 定义双时态字段和各对象状态机。
3. 定义 source_id/hash/locator 规则。
4. 定义 Identity Layer 权限。
5. 定义 API 操作和幂等键。

### 阶段 2：确定性核心

1. 先实现追加 Episode 和 Claim 候选。
2. 程序校验 Evidence、时间、权限和状态迁移。
3. Decision Event 记录接受/拒绝/纠错/取消/重启。
4. 从状态生成 Current Projection。
5. 所有失败进入待处理，不静默覆盖。

### 阶段 3：Memory Index 验收

1. 在真实脱敏只读副本上跑 M1/M2/M3/M6/M7。
2. 测 FTS5 中文混合检索与 stale result。
3. 测并发、锁、写入失败恢复。
4. 只有通过后才接入非正式入口；正式入口切换另行授权。

### 阶段 4：统一 API 和多模型接入

1. 实现 remember/search/history/explain/decide/export/restore/forget。
2. Hatch/Windows/云端模型都只通过 API/MCP。
3. Model Adapter 记录 provider、model、extractor 和 prompt 版本。
4. 模型只能提出候选，不能直写 canonical store。

### 阶段 5：PVE/Linux 独立部署

1. Muse Core 服务化，单写者队列，多读者。
2. Windows 保留桌面/设备/QQ Bridge 工具。
3. 云盘转为加密备份目标，不作为运行时强依赖（切换前需恢复演练）。
4. 断开 Hatch/供应商 API 后验证 Core 可读写已有数据。

### 阶段 6：可选组件 PoC

- Hindsight：source facts、observations、bank export/import、删除残留、模型调用成本。
- Graphiti：同一批时间冲突样本、实体合并、时间抽取失败处理、图运维成本。
- Cognee：冲突接受/拒绝、COGX 权限和 history 完整性、许可边界。
- qmd/Mem0：混合检索相对 FTS5 的真实 Recall@K/MRR 增益。

---

## 13. 风险、未解决问题和需补资料

### 13.1 主要风险

1. **模型抽取幻觉**：错误事实写入比检索慢更危险。候选与确认必须分离。
2. **双写不一致**：Markdown 与 SQLite 若都可独立修改同一事实，会形成两个真相。必须定义谁是原文真相、谁是派生事实库。
3. **并发写入**：SQLite 写入串行；用单写者队列，避免多机直接共享数据库文件。
4. **来源定位漂移**：仅用行号会因编辑失效；引入 content hash 与 locator。
5. **身份污染**：模型自动更新人格/关系可能破坏长期连续性；身份层只读/人工批准。
6. **删除不彻底**：源文件删了但摘要、向量、WAL、备份仍可能留存。
7. **Embedding 锁定**：模型换代后向量需重建；不可把向量当事实源。
8. **许可证和商业边界**：不同版本、SDK、托管服务和附属组件许可可能不同。
9. **Benchmark 误导**：不同模型/Prompt/Judge/数据集无法直接横比。
10. **自动维护负担**：过度自动整理会带来重复、错误晋升和无谓模型成本。

### 13.2 报告中仍需核实的项目/论文主张

- R02 提及的 Engram `arXiv:2606.09900`、Delivered, Not Used `2611.01718`、MemoryTax `2610.29823`、极简检索 `2611.22179`：本次未逐篇独立核对原文、作者、版本和代码，不作为架构证据。
- R03 提及的 LatticeMind、TierMem、True Memory、STALE、SAGE、Memora/FAMA、Portable Agent Memory、MAP-Graph 等：有些仅摘要或摘录，按 `[X]` 处理。
- R03 对 LoCoMo 约 6.4% 答案键错误、Judge prompt 使分数 0.9013→0.4803 等主张：报告自身标为二手/厂商自测，未独立复核。
- R03 提及 Memori arXiv:2603.19935 未核实。
- Hindsight 论文 91.4/89.61 与文档站 94.6/92.0 差异原因未确认。
- PostgreSQL 18 `WITHOUT OVERLAPS`/`PERIOD` 外键说法在 R03 中来自二手来源，本次未核验。
- Zep Community Edition 废弃状态在 R03/R02 中有二手说法；必须以当前官方仓库/Release 为准。

### 13.3 本次无法直接读取/未包含的资料

| 材料 | 状态 | 对结论的影响 |
|---|---|---|
| R01 引用的 `MUSE_ARCHITECTURE_REVIEW.md`、`MEMORY.md`、`SKILL.md`、`task_state.py` 等本地文件 | 未随 R01 上传 | R01 对 Muse 代码/规则的描述不能视为本次源码复审 |
| R03 声称检查的 Memory Index 原型源码文件 | 未上传 | 无法复核源码字段、锁、索引更新和边界行为 |
| `miaomiao_memory/` 旧库实际内容 | 未上传，且报告称未接触 | 不能判断旧库内容完整性 |
| R04 evidence ledger 列出的四份 Muse 原始审计/验收文件及其 SHA-256 | ZIP 未包含这些原始文件 | 无法重算哈希或独立复核其结论；只能引用 R04 台账摘要 |
| Neon 外部审查结果 | 未完成 | 不存在可引用的第五份 AI 评审结论 |
| 所有候选项目的本机部署/统一 Benchmark | 未执行 | 项目优劣为文档/源码层比较，非同环境实测 |

### 13.4 还需用户/开发者提供的资料

1. Memory Index 原型完整源码与测试报告。
2. 脱敏只读的 Muse v1.0 目录快照及 MANIFEST。
3. R04 台账列出的四份原始审计/验收文件（若需核实其摘要与 SHA-256）。
4. 当前正式写入入口、旧库/新库关系、增量同步流程说明。
5. 一组真实问题集（建议 30–50 题）和人工确认的事实金标。

---

## 14. 最终决策建议

### 14.1 可直接确立的架构决策

- Muse Core 自有、模型无关、Runtime 无关。
- Raw/Episode append-only；派生 Claim 不覆盖旧记录。
- Claim 必须有 Evidence 或显式标注 unsupported。
- 双时态作为规范数据语义。
- Decision Event 记录接受/拒绝/纠错/取消/重启/遗忘/迁移/恢复。
- Current Projection 和所有索引均可重建。
- Identity Layer 模型默认只读，人工批准修改。
- 第一阶段 SQLite + FTS5 + relation tables；单写者服务。
- 导出包必须能在空目录恢复，且无需 LLM 重新抽取。

### 14.2 需要通过实验后再决定

- 是否加向量检索（qmd/sqlite-vec/Mem0 retriever）。
- 是否部署 Hindsight 服务。
- 是否采用 Graphiti/图数据库。
- 是否用 Cognee 的 COGX 或冲突管理代码作为具体依赖。
- 是否从 Drive/Markdown 迁移到 PVE/Linux 本地 canonical store，以及迁移时机。

### 14.3 最终结论

Muse 不应该成为某个开源记忆系统的“用户”，而应该成为拥有自身记忆规范、数据所有权、身份连续性、历史追溯和运行控制权的长期 AI 伙伴。外部项目提供可替换零件，模型提供认知能力，Runtime 提供执行环境；Muse Core 掌握最终记忆语义和数据控制权。

---

## 15. 附录：原始材料完整保留

以下附录按原文件内容逐份纳入，保留各报告原始术语、主张、来源和未核实事项。它们是来源材料，不代表本综合报告对其中每个结论均已确认。


---

# 附录：R01｜第一份独立技术调研报告

> 以下为用户提交文件原文。其结论应结合正文证据等级阅读。

# Muse 长期记忆系统：现有技术与开源方案独立技术调研报告

> **调研日期**：2026-12-10  
> **调研性质**：纯技术调研、架构对比与方案建议（不修改 Muse 正式记忆库、`MEMORY.md`、现有规则或配置，不开发新功能）  
> **核心定位**：**Cloud Brain + Independent Muse Core**（Muse 本体 ≠ 基础模型 ≠ 运行环境 ≠ 记忆系统；Hatch 为过渡环境，PVE/Linux 为未来独立核心部署环境，Windows 负责桌面与设备交互）  
> **核心原则**：不盲从知名度或宣传榜单，不默认引入向量库/知识图谱/重型框架，不假定具体永久底模，不直接横向比较各项目自报 Benchmark 成绩；所有结论均标注证据来源类型与核查日期（2026-12-10）。

---

## 一、现有 AI 记忆技术全景与 A/B/C 三类方案划分

面向 **“Cloud Brain + Independent Muse Core”** 目标，必须先将业界方案严格划分为三类，避免“因为记忆功能好而把 Muse 整个本体绑死在某个 Agent 框架上”：

| 方案类别 | 定义与边界 | 代表项目 | 对 Muse 的战略意义 |
| :--- | :--- | :--- | :--- |
| **A 类：独立记忆组件** | 可通过 API / SDK / MCP 接入不同 Agent 与模型，仅负责记忆存储、整理与检索，不接管主对话循环。 | **Mem0**、**Hindsight**、**Cognee**、**Memori**、**LangMem**（偏库级） | **首选评估对象**。可作为独立部署在 PVE/Linux 上的 Muse Memory 服务底座。 |
| **B 类：完整 Agent 运行框架** | 同时接管模型调用、工具调度、对话循环、权限和记忆管理。 | **Letta (MemGPT)**（以及 LangGraph 运行时生态） | **谨慎评估迁移成本**。若整套采用，Muse 本体与控制权会再次被框架绑定，违背独立演进目标。 |
| **C 类：专项技术组件** | 单点解决时间图谱、全文检索、向量检索、Markdown 索引、事件日志或备份恢复的轻量模块。 | **Graphiti**（双时态图引擎）、**`tobi/qmd`**（MD 混合检索）、**SQLite FTS5 + `sqlite-vec`** | **极高复用价值**。可由 Muse Core 直接组合，零框架锁定、极低维护与迁移成本。 |

当前 AI 记忆技术的五大主流演进路线：
1. **OS 虚拟内存与自我编辑（B 类：Letta/MemGPT）**：LLM 通过 Tool Call 主动分页和改写核心记忆，但多轮循环导致高延迟、高 Token 消耗与弱模型误删风险。
2. **LLM 抽取 + CRUD 流水线（A 类：Mem0、LangMem）**：用 LLM 从对话提取事实并覆盖更新，但频繁覆盖易丢失历史轨迹，且将“模型推断”混同于“客观事实”。
3. **双时态知识图谱（C/A 类：Zep/Graphiti、Cognee）**：用 `valid_at / invalid_at` 边窗口保留历史，解决状态演化问题；但图库运维与实体消歧开销较高。
4. **认知分层与读写不对称巩固（A 类：Hindsight、HippoRAG 2、CoALA）**：区分情景（Episodic）、事实（Semantic）与观察（Observations），把 LLM 整理放在异步写入，检索阶段 0 LLM 调用。
5. **本地优先极简原生检索（C 类：`qmd`、Memori、SQLite FTS5 + `sqlite-vec`）**：以人类可读的 Markdown 或单文件 SQLite 为真相源，BM25 + 轻量向量混合检索，100% 保留原始出处且支持一键打包迁移。

---

## 二、重点项目按 A/B/C 分类详析与横向比较

> **核查日期**：2026-12-10。**声明**：严禁直接横向比较各项目自报 Benchmark 成绩。

### 2.1 A 类：独立记忆组件（底座候选）

#### 1. Mem0 (`mem0ai/mem0`) — Apache 2.0
- **证据来源**：[GitHub](https://github.com/mem0ai/mem0)、[官方文档](https://docs.mem0.ai)、论文 *arXiv:2504.19413*（自报）、社区工程反馈（2026-12-10）。
- **核心架构与存储**：User/Session/Agent 三层记忆 API（`add/get/update/delete`）；本地默认 Qdrant + SQLite 历史表，Docker 默认 PostgreSQL + `pgvector`。
- **写入、检索与历史**：LLM 抽取事实后执行 `ADD/UPDATE/DELETE/NOOP`；检索结合向量 + BM25 + 可选图。**缺陷**：偏向覆盖更新当前画像，原生双时态弱；多次 `UPDATE` 聚合后易混淆“模型提炼推断”与“原始对话证据”。
- **模型无关与部署**：支持 Docker 自托管与更换云端/本地模型（默认 OpenAI，可换任意 API）。
- **成本与测试**：论文自报较全上下文省 >90% Token 与 91% p95 延迟（LoCoMo，自报）；但社区反馈高频写入时后台 LLM 抽取费用与延迟不可忽视。

#### 2. Hindsight (`hindsightai/hindsight`) — MIT
- **证据来源**：[GitHub](https://github.com/hindsightai/hindsight)、[官方文档](https://hindsight.ai)、论文 *arXiv:2512.12818*（自报）（2026-12-10）。
- **核心架构与存储**：四路认知记忆（World Facts 事实、Experiences 情景、Observations 观察、Mental Models 心智模型）+ `retain / recall / reflect`；**PostgreSQL 单库架构**（`pgvector` + PG 全文 + 递归 CTE，单一 ACID 事务）。
- **写入、检索与历史**：**读写不对称**——`retain`/`reflect` 阶段用模型整理，**`recall` 检索阶段 0 LLM 调用**（并行向量+关键词+图+时间过滤+重排）。Observations 明确挂载支撑它的 Experiences 证据链，天然区分“事实/经历”与“模型归纳”。
- **模型无关与部署**：完全模型无关（Python + Rust 优化），可部署在 PVE/Linux Docker 中；无遥测、无厂商锁定。
- **成本与缺陷**：检索 0 LLM 费用；但 PG `pgvector` HNSW 索引较吃服务器 RAM，且 2025 年底新开源，超大规模长期社区踩坑仍在积累中。

#### 3. Cognee (`topoteretes/cognee`) — Apache 2.0
- **证据来源**：[GitHub](https://github.com/topoteretes/cognee)、[官方文档](https://docs.cognee.ai)（2026-12-10）。
- **核心架构与存储**：ECL 管道（`remember / recall / improve / forget`）+ 三库联动（关系库 SQLite/PG + 向量库 LanceDB + 图库 Ladybug/Neo4j）。
- **评估**：支持本地文件级三库运行与 MCP 接入，模型无关；但同时维护三套异构引擎在 PVE/Linux 上的备份、导出一致性与内存占用偏重，且更偏向静态文档知识库而非高动态陪伴对话。

#### 4. LangMem (`langchain-ai/langmem`) — MIT
- **证据来源**：[GitHub](https://github.com/langchain-ai/langmem)、[官方文档](https://langchain-ai.github.io/langmem/)（2026-12-10）。
- **核心架构与存储**：Semantic / Episodic / Procedural（动态改写 System Prompt），依赖 LangGraph `BaseStore`（`AsyncPostgresStore`）。
- **评估**：虽模型无关，但**接口绑定 LangGraph 生态**，且后台反思聚合后原始来源追溯较弱、无原生双时态，不适合作为独立解耦的 Muse 底座。

#### 5. Memori (`MemoriLabs/Memori`) — Apache 2.0
- **证据来源**：[GitHub](https://github.com/MemoriLabs/Memori)（2026-12-10）。
- **核心架构与存储**：SQL 原生（SQL-Native）记忆引擎，默认单文件 SQLite（支持 PG/MySQL），无重型独立向量库依赖。数据所有权、可审计性与单文件迁移能力极佳。

### 2.2 B 类：完整 Agent 运行框架（迁移评估）

#### 6. Letta / MemGPT (`letta-ai/letta`) — Apache 2.0
- **证据来源**：[GitHub](https://github.com/letta-ai/letta)、[官方文档](https://docs.letta.com)、论文 *arXiv:2310.08560*、社区反馈（2026-12-10）。
- **架构与工作方式**：接管完整 Agent 运行时（Core / Recall / Archival），由 LLM 在主对话中自主调用 Tool 读写记忆（SQLite/PG + 向量）。
- **针对 Muse 的迁移评估（结论：不建议整体迁入）**：
  1. **违背独立 Muse Core 定位**：Letta 会接管主对话循环、工具调度与状态格式，导致 Muse 从依赖 Hatch 变成依赖 Letta；
  2. **成本与延迟不可控**：云端 API 模式下，每次记忆分页与自编辑都会触发额外多轮推理，Token 成本与响应延迟成倍增加；
  3. **跨模型稳定性差**：不同云端模型对自我编辑工具的遵循度差异大，切换或降级模型时易出现记忆抖动或误覆盖 Core Memory。

### 2.3 C 类：专项技术组件（独立模块复用）

#### 7. Graphiti (`getzep/graphiti`) — Apache 2.0（时间知识图谱专项引擎）
- **证据来源**：[GitHub](https://github.com/getzep/graphiti)、[Zep 文档](https://help.getzep.com)、论文 *arXiv:2501.13956*（2026-12-10）。
- **核心能力**：业界最成熟的**双时态（Bi-Temporal）数据模型**——区分 `valid_at`（事实在现实中何时成立）与 `invalid_at`（何时失效）以及系统写入时间；新事实冲突时不删旧边，而是关闭旧边时间窗。
- **复用评估**：整套运行依赖 Neo4j/FalkorDB 且每次写入需多轮 LLM 抽取消歧，作为常驻底座偏重；但**其双时态边失效 Schema 可直接简化移植进 SQLite/PostgreSQL**。

#### 8. `tobi/qmd`（MIT）与 `SQLite FTS5 + asg017/sqlite-vec`（Public Domain + MIT/Apache 2.0）
- **证据来源**：[qmd GitHub](https://github.com/tobi/qmd)、[sqlite-vec GitHub](https://github.com/asg017/sqlite-vec)（2026-12-10）。
- **核心能力**：
  - `qmd`：直接索引本地 `.md` 文件，用 BM25 + 本地轻量向量 + 重排提供 MCP 检索，零侵入保留 Markdown 原文。
  - `SQLite FTS5 + sqlite-vec`：单 `.db` 文件内同时实现精确关键字检索（BM25）、语义向量检索、RRF 融合与时间关系表查询。
- **复用评估**：**最契合 Muse Core 部署在 PVE/Linux 上的独立底层检索原语**，无守护进程、不绑任何模型、单文件/目录打包即完整备份迁移。

### 2.4 重点项目 12 维度横向比较表

| 维度 | Mem0 (A类) | Hindsight (A类) | Cognee (A类) | LangMem (A类) | Letta/MemGPT (B类) | Graphiti (C类) | `qmd` / SQLite 极简组合 (C类) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **核心架构** | 事实抽取 + CRUD | 4 路认知 + 读写不对称 | ECL + 三库联动 | 语义/情景/程序库 | OS 虚拟内存完整运行时 | 双时态知识图谱 | 本地 MD / SQL 单库混检 |
| **数据存储** | Qdrant+SQLite / PG | **单库 PG (`pgvector`)** | SQLite+LanceDB+Ladybug | 抽象 `BaseStore` | SQLite/PG + 向量库 | Neo4j / FalkorDB | **Markdown + 单文件 SQLite** |
| **写入/更新** | LLM `ADD/UPD/DEL` | `retain`/`reflect` 异步 | `remember->cognify` | 热路径 + 后台反思 | Agent 主循环 Tool 改写 | LLM 抽取，冲突关旧边 | 程序机械写原文 + 结项提炼 |
| **检索方式** | 向量 + BM25 + 图 | 混检 + 重排（**0 LLM**） | 图 + 向量 + 关系 | 向量 + 命名空间 | Agent 自主函数调用 | 向量 + 全文 + 图遍历 | **BM25 + 向量 + RRF (0 LLM)** |
| **历史与时间** | 弱（偏向覆盖） | 较强（情景与信念分离） | 中（Timestamp 节点） | 弱（无双时态） | 弱（Core 易被覆盖） | **极强（原生双时态）** | **强（Append-Only + 时间窗）** |
| **证据与推断分离** | 弱（聚合后易混） | **强（观察指向经历证据）** | 强（血缘树追踪） | 弱 | 中（依赖消息流） | 强（关联 Episode） | **极强（强制 `evidence_ref`）** |
| **本地/PVE 部署** | Docker / SDK | Docker / Python | 文件三库 / Docker | Python 库 | CLI / Docker（接管主环） | 需另搭 Neo4j/FalkorDB | **零外部服务，单目录即运行** |
| **模型/平台绑定** | 模型可换 | 模型可换 | 模型可换 | 绑 LangGraph | **强绑运行时框架** | 强绑图数据库 | **完全解耦（纯文件/SQL/MCP）** |
| **开源协议** | Apache 2.0 | **MIT** | Apache 2.0 | MIT | Apache 2.0 | Apache 2.0 | **MIT / Apache 2.0 / PD** |
| **成本与运维** | 写入调 LLM 较多 | 检索 0 LLM；PG 吃 RAM | 三库内存与同步复杂 | 取决于反思频率 | **延迟与 API 成本最高** | 入图慢 + 图库运维重 | **近乎为零** |
| **已知缺陷** | 抽取幻觉、时间弱 | 需维护 PG、新项目 | 偏静态文档库 | 脱离生态成本高 | 抖动误删、接管循环 | 实体消歧易分裂 | 需自写极薄双时态表与接口 |
| **公开测试** | *arXiv:2504.19413* | *arXiv:2512.12818* | 仅官方示例 | 无独立论文基准 | *arXiv:2310.08560* | *arXiv:2501.13956* | 需用 Muse 真实用例回放验证 |

---

## 三、学术研究与公开评测体系调研

1. **学术核心共识**：
   - **MemGPT (`arXiv:2310.08560`)**：证明把记忆分页调度完全交给 LLM 在主循环内高频执行，会导致高延迟与弱模型抖动。
   - **CoALA (`arXiv:2309.02427`) & Generative Agents**：确立了 Working Memory vs. Long-Term Memory（Episodic / Semantic / Procedural）分层及事件反思机制。
   - **A-MEM (`arXiv:2502.12110`)**：借鉴 Zettelkasten 卡片盒，用带关键词/标签/双向链接的原子笔记实现记忆网络演化，无需重型图库。
   - **Zep 双时态图谱 (`arXiv:2501.13956`)**：确立“冲突时不覆盖旧记录，而是关闭其时间窗口”的非破坏性更新原则。
   - **HippoRAG 2 (`arXiv:2502.14802`) 与 冲突消解研究（2025）**：多项独立评测显示，**依赖纯 LLM 隐式判断哪条事实最新或解决冲突在长程多跳下错误率仍高**；必须由**确定性程序管线（显式时间戳、版本状态机）**主导冲突消解。
2. **公开评测体系（LoCoMo / LongMemEval）**：
   - **LoCoMo**（ACL 2024，~300 轮/35 Session）：测单跳、多跳、时间排序与摘要。局限：静态快照、部分真值噪声、显式 QA 脱离真实陪伴对话的隐式唤醒。
   - **LongMemEval**（ICLR / arXiv，[GitHub](https://github.com/xiaowu0162/LongMemEval)）：测信息提取、多会话推理、知识更新、时间推理与拒答（Abstention）。局限：LongMemEval-S 可被长上下文模型暴力塞入求解，LLM-Judge 受裁判模型版本影响波动大，且缺少多模型切换与并发安全测试。

---

## 四、Cloud Brain + Independent Muse Core 适配评估与特殊要求回应

结合用户补充的 **“四层解耦”** 与 **7 项特殊要求**，以下是架构级硬性约束与设计对策：

1. **换底模 / 停服 / 迁移后记忆必须 100% 可用（真相源 vs. 衍生索引分离）**：
   - **关键陷阱**：向量（Embedding）是**强绑定特定 Embedding 模型**的（换模型后旧向量空间直接作废）。
   - **对策**：**绝不把向量数据库当成唯一真相源**。Muse 的唯一真相源必须是**纯文本 Markdown + 结构化 SQLite 事实/事件表**（模型无关、人类可读）。向量索引（`sqlite-vec` 或 `pgvector`）仅作为可随时丢弃并由原始文本一键重建的“加速缓存”。
2. **原始证据与模型推断严格分离（防模型升级/多模型解释污染历史）**：
   - **对策**：数据库/文件层严格划分三张逻辑表（或目录）：
     - `raw_events`（**不可变原始记录**：对话原文、时间、说话人、平台、原始附件路径）——任何模型无权修改。
     - `facts_and_beliefs`（**模型提炼/推断层**：记录 `claim`、推断类型 `fact | preference | inference`、`extracted_by_model`、`confidence`、`valid_from`、`valid_until`、`status`、以及强制非空的 **`evidence_event_ids`**）。
     - `active_state`（**当前运行状态**：如 `project_states/*.json`）。
   - 即使 A 模型和 B 模型对同一段话作出不同解释，也只是各自新增带 `extracted_by_model` 署名和 `evidence_event_ids` 的推断条目，**历史原文与旧版推断均完整留存，支持回溯与推翻**。
3. **多模型分工与统一接口/权限控制**：
   - Cloud Brain 可通过 **Model Adapter / Router** 按任务路由（例如：主陪伴对话用模型 X，复杂编程用模型 Y，后台结项摘要用低成本模型 Z）。
   - 所有模型一律通过 **Muse Core 提供的统一记忆接口（REST API / CLI / MCP Server）** 读写记忆，由 Muse Core 的程序逻辑统一校验权限（如 `owner / trusted / guest` 隔离）、写入时间戳与强制 `evidence_ref`，模型本身不能绕过契约直接改库。
4. **PVE/Linux + Windows + Hatch 过渡部署定位**：
   - **短期过渡**：Hatch 仅作为前端对话与 Hook 触发适配器，通过标准协议读写记忆。
   - **中期独立**：将 **Muse Core（Runtime + Memory Server + Model Router）部署在 PVE/Linux 虚拟机或容器中**（PVE 资源充足、7×24 在线、天然适合跑 Docker / SQLite / PG 与轻量本地 Embedding）；Windows 继续承担桌面 GUI、QQ 网关（`bridge.py`）和本地媒体工具职责。

---

## 五、最值得研究的 4 个方案及对 Muse 现有架构的差异诊断

### 5.1 最值得深入研究的 4 个方案
1. **Hindsight（A 类底座参考）**：四层认知结构 + `Observations -> Experiences` 证据链 + 检索 0 LLM 费用，与“独立 Core + Cloud Brain 省成本”高度契合。
2. **`tobi/qmd`（C 类直接复用）**：零侵入检索现有 `miaomiao_memory/*.md` 与 `logs/*.md`，原生支持 MCP，过渡期立即可用。
3. **Graphiti 双时态 Schema（C 类思想移植）**：把 `valid_at / invalid_at / superseded_by` 移植进 SQLite/PG，解决规则修改、纠错、重启与历史追溯。
4. **Memori / `SQLite FTS5 + sqlite-vec`（C 类独立底座）**：无外部数据库 Daemon，单目录打包即完成全量导出、备份与跨平台迁移。

### 5.2 Muse 现有架构差异与组件处置建议
基于只读审查 [MUSE_ARCHITECTURE_REVIEW.md](file:///D:/workplace/qq-onebot-bridge/muse_audit/MUSE_ARCHITECTURE_REVIEW.md)、[MEMORY.md](file:///D:/workplace/qq-onebot-bridge/muse_audit/fixed/MEMORY.md)、[miaomiao-memory-sync/SKILL.md](file:///D:/workplace/qq-onebot-bridge/muse_audit/extra/custom-skills/miaomiao-memory-sync/SKILL.md) 与 [task_state.py](file:///D:/workplace/qq-onebot-bridge/muse_audit/fixed/skills/project-state/task_state.py)：

- **保留**：`SOUL.md` / `IDENTITY.md` / `USER.md`（独立人格核心）、`AGENTS.md` / `TOOLS.md`（规则层）、`task_state.py`（确定性状态机）、`inbox_A/B` 单写者追加机制。
- **替换/升级**：
  - 将“归并时删除被推翻的旧条目”替换为**“非破坏性失效（标记 `superseded` + 保留时间窗与证据来源）”**；
  - 将记忆库从“强绑 Google Drive 路径与 Hatch Hook”逐步抽象为**“PVE/Linux 本地主库 + 云盘仅作加密备份目标”**。
- **不引入/删除**：不迁入 Letta 等接管主循环的 B 类框架；不引入 Neo4j 等重型图库；不强制每日定时全量总结。
- **暂缓**：暂缓在 Hatch 沙盒内自研复杂 Memory Index，待明确 Muse Core 独立服务边界后再统一落库。

---

## 六、推荐的 Muse 长期记忆演进架构方向

推荐采用 **“Independent Muse Core（PVE/Linux）+ 双层存储（Markdown/Event Log 真相源 + SQLite 混合双时态索引）+ 统一 MCP/API 接口”**：

1. **记忆与模型完全解耦**：任何云端底模（GPT / Claude / Gemini 等）通过统一 Adapter 接入 Muse Core，读取标准 JSON/Markdown 记忆上下文；换模型时 0 记忆损失。
2. **两级数据流**：
   - **机械落盘层（程序全自动）**：所有原始对话与关键事件按时间追加写入 `raw_events`（不可变）。
   - **理解提炼层（AI 仅做语义判断，程序管入库与版本）**：任务结项或偏好变更时，当前活跃模型输出极简结构化增量（附 `evidence_ref`），程序自动比对 `subject+key`，将旧记录置为 `superseded` 并更新 `FTS5 + sqlite-vec` 索引。
3. **极简灾备与迁移**：整个 Muse Core（人设文件 + 原始日志 + 事实卡 + SQLite 索引）位于单一独立目录，支持 `git` / `tar.gz` 一键加密备份至云端或异机秒级恢复。

---

## 七、需要进一步实际验证的问题及验证方法

1. **验证 1（中文混合检索与 `qmd` 兼容性）**：在测试副本上用 `qmd` 索引脱敏后的 `miaomiao_memory/` 与 `logs/` 样本，测试 20 个真实查询（专有名词、历史约定、时间切片）的 Top-5 命中率与 Token 节省率。
2. **验证 2（双时态冲突与“证据 vs 推断”分离效果）**：抽取 LongMemEval `Knowledge Updates` 30 题 + 10 条 Muse 真实规则反复变更用例，验证“程序时间戳优先 + `superseded` 软失效 + `extracted_by_model` 署名”在切换不同云端模型测试时是否保持 100% 事实一致性。
3. **验证 3（PVE/Linux 独立部署与 Hatch 过渡桥接延迟）**：在 PVE/Linux 测算部署轻量级本地检索服务（SQLite + CPU Embedding 或 API Embedding）的单次 `recall` 耗时，确认是否满足 QQ/日常对话的实时性要求（目标 < 200ms）。

---

## 八、原始论文、官方文档、GitHub 项目与测试数据链接

- **A 类（独立记忆组件）**：Mem0 ([GitHub](https://github.com/mem0ai/mem0) | [文档](https://docs.mem0.ai))、Hindsight ([GitHub](https://github.com/hindsightai/hindsight) | [文档](https://hindsight.ai))、Cognee ([GitHub](https://github.com/topoteretes/cognee) | [文档](https://docs.cognee.ai))、LangMem ([GitHub](https://github.com/langchain-ai/langmem) | [文档](https://langchain-ai.github.io/langmem/))、Memori ([GitHub](https://github.com/MemoriLabs/Memori))
- **B 类（完整运行框架）**：Letta / MemGPT ([GitHub](https://github.com/letta-ai/letta) | [文档](https://docs.letta.com))
- **C 类（专项技术组件）**：Graphiti ([GitHub](https://github.com/getzep/graphiti) | [文档](https://help.getzep.com))、qmd ([GitHub](https://github.com/tobi/qmd))、sqlite-vec ([GitHub](https://github.com/asg017/sqlite-vec))
- **学术论文**：MemGPT ([2310.08560](https://arxiv.org/abs/2310.08560))、CoALA ([2309.02427](https://arxiv.org/abs/2309.02427))、Zep/Graphiti ([2501.13956](https://arxiv.org/abs/2501.13956))、A-MEM ([2502.12110](https://arxiv.org/abs/2502.12110))、HippoRAG 2 ([2502.14802](https://arxiv.org/abs/2502.14802))、Mem0 ([2504.19413](https://arxiv.org/abs/2504.19413))、Hindsight ([2512.12818](https://arxiv.org/abs/2512.12818))
- **评测体系与数据**：LongMemEval ([GitHub](https://github.com/xiaowu0162/LongMemEval) | [HF 数据集](https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned))、LoCoMo ([2402.17753](https://arxiv.org/abs/2402.17753))


---

# 附录：R02｜第二份技术调研报告

> 以下为用户提交文件原文。其结论应结合正文证据等级阅读。

# Muse 长期记忆系统：现有技术与开源方案调研报告

**这份报告只回答一个问题：Muse 的长期记忆，哪些该自己写，哪些该直接拿现成的。**

核心判断：

- **瓶颈在写入，不在存储**：抽取质量、有效期标记、来源指针决定了系统上限，向量库和图库只是下游。

- **公开榜单不可直接采信**：主流记忆项目的成绩均为自报，第三方审计已发现标注错误与判分放水，不少独立复现显示记忆不如直接放全文。

- **复杂不等于更好**：用文件工具加检索的朴素方案，在公开长对话基准上已追平甚至超过专用记忆系统。

- **建议方向**：追加式事实日志加双时态状态，索引全部可重建；不引入图数据库，不让 AI 每晚重写记忆。

证据边界：核查日期 2026\-12\-10。所有数字标注来源类型，厂商自报与独立复现分开呈现；未在本地实机部署验证，代码级结论来自仓库结构、官方文档与 issue。

# 证据基础与核查方法

本报告的证据按可信度分为四层，正文引用时逐条标出，便于你判断每条结论能承重多少。

- **官方文档与代码仓库**：架构、存储、许可、部署方式以此为准，可靠性最高。

- **论文（含预印本）**：MemGPT、A\-MEM、Zep、Mem0、Cognee、Hindsight 均有正式论文，但论文中的实验成绩属于作者自测。

- **社区实证**：GitHub issue、第三方审计与独立复现。这类证据量少，却是判断"是否真好用"的关键。

- **厂商自报与二手转述**：官网博客、营销页、媒体转述。仅用于确认功能存在，不用于确认效果。

调研步骤为：先读官方文档与仓库确认架构和许可，再读论文核对方法与指标口径，最后检索 issue、审计报告和独立评测寻找反证。凡遇到"只有正面评价"的项目，一律追加一次反证检索。这一轮检索中，六个重点项目的反面证据都找到了，且多数指向同一个方向：写入端的信息损耗和被高估的收益。

# 评价标准：四层解耦推出六条硬约束

补充的运行环境定位改变了几条前提。Muse 本体、基础模型、运行环境和记忆系统四者解耦，意味着记忆层不能建立在任何框架的内部特性上：不能依赖某个运行时的消息表，不能依赖某个模型特有的提示词片段，也不能依赖平台账号里的私有存储。判断一个方案是否可用，标准因此从"效果好"变成"边界清"。

把任务书的要求翻译成可检验的六条硬约束，后面的所有判断都据此展开。

- **进程可分离**：记忆能以独立服务或独立文件目录存在，运行环境通过稳定接口读写，换掉运行时不影响数据。

- **格式不自私**：存储里只放结构化字段与原始文本，不放提示词模板、不放模型内部状态、不放框架私有序列化。

- **身份可钉住**：身份与人格是少量、人工批准、版本化的条目，任何自动流程不得写入，模型升级不得改写。

- **解释与证据分离**：模型对同一段记忆的解释单独成条，标注模型与时间，永不覆盖原文。

- **单机可跑**：一个数据库进程加一个文件目录即可完整运行，能放进一台 PVE 容器，不依赖托管服务。

- **全量可导出**：任意时刻可导出为纯文本与 JSON，并能在空机器上重建全部索引与视图。

这六条会筛掉大部分候选。**凡是把记忆存在框架内部、或把记忆效果绑定在特定模型提示词上的方案，无论榜单多好看，都不进入推荐**。这也是本轮调研与一般"AI 记忆产品测评"最大的区别：这里评的是可迁移性，不是拟人度。

## 三类方案：先分清是底座、框架还是零件

|类别|属于这一类的项目|定位|与 Muse 的关系|
|---|---|---|---|
|独立记忆组件|Hindsight、Mem0 开源版、Graphiti、Cognee、Basic Memory|作为库或服务接入，负责存储与检索，不接管对话循环|可作为底座候选，逐个按六条约束筛|
|完整 Agent 框架|Letta、LangMem（依附 LangGraph）、MemOS|同时管理模型调用、工具、任务循环与记忆|只有记忆部分可借鉴，整体迁移风险高于收益|
|专项技术组件|Postgres 全文与向量、SQLite 全文索引、git、双时态模型、混合召回|单一能力，可自由组合，无框架锁定|主要复用来|

分类之后结论变得直接：**六家里没有一个是"开箱即用且模型无关"的独立记忆服务**。最接近的是 Hindsight，它只依赖 Postgres、许可为 MIT、写入与检索解耦，缺点是新、生态薄。Mem0 与 Graphiti 是库，能独立部署，但都把记忆质量押在写入期的模型调用上，且 Graphiti 强绑图数据库。Cognee 的管线与本体能力强，但重建成本高。Basic Memory 完全模型无关，可惜没有事实级时间语义。

让 Muse 整体迁移到 B 类框架的建议不成立，理由不是功能不足，而是**迁移方向反了**：Muse 的目标是让运行时变成可替换件，而 B 类框架的本职是把运行时做成不可替换件。真正要抄的是它们各自的一个设计：Letta 的版本化记忆目录、LangMem 的热路径与后台分工、MemOS 对记忆作为一等资源的抽象。

# 全景：现有技术收敛为四条路线，而不是一条演进线

市面上的方案看着繁杂，按"把记忆当什么"来分，其实只有四条路线。分清路线比记项目名有用，因为 Muse 需要选的是路线，不是产品。

## 四条路线各自解决什么

**路线一是上下文分层与自编辑**，代表是 MemGPT 与后来的 Letta、LangMem。它把记忆当作"可以被模型自己调用的上下文"：主上下文放系统指令和当前状态，外部上下文放历史与档案，模型通过函数调用读写外部存储。MemGPT 论文提出的虚拟上下文管理，本质是把操作系统的换页思想搬到上下文窗口[\[12\]](https://arxiv.org/abs/2310.08560)。这条路线解决的是"窗口装不下"，不解决"事实冲突"。

**路线二是抽取与更新管线**，代表是 Mem0 和 Cognee。它把对话当数据流做 ETL：抽取候选事实、与已有记忆比对、执行增删改。Mem0 论文把自己定义为生产可用的记忆层，强调延迟与 token 成本[\[3\]](https://arxiv.org/abs/2504.19413)；Cognee 把管线命名为提取、认知化、加载，产出的是知识图谱加向量双存储[\[18\]](https://github.com/topoteretes/cognee)。这条路线解决"记什么"，代价是每次写入都要多轮模型调用。

**路线三是时间知识图谱**，代表是 Zep 的 Graphiti 引擎、Hindsight 和 2026 年出现的 Engram。它把事实当带有效期的图边：新事实到来时让旧边失效而不是删除，查询时可以按"某一时刻的视角"取快照。Zep 论文明确以双时态为核心卖点[\[9\]](https://arxiv.org/abs/2501.13956)。这条路线解决的正是 Muse 最关心的"当前状态与历史状态分离"。

**路线四是文件系统**，代表是 Letta 的 MemFS、Basic Memory，以及 Engram 把事件落成不可变文件的做法。它把记忆当可 diff 的文本，检索靠 grep 加关键词，必要时再叠向量。这条路线最土，却在 2026 年拿到了最好的性价比证据。

## 学术脉络：从堆叠结构回到追加式真相

时间线能说明风向。2023 年 MemGPT 提出分层上下文[\[12\]](https://arxiv.org/abs/2310.08560)；同期的 Generative Agents 用"记忆流加重要性打分"做检索，评分由近期性、重要性和相关性加权[\[34\]](https://arxiv.org/abs/2304.03442)，MemoryBank 引入艾宾浩斯遗忘曲线做强度衰减[\[35\]](https://arxiv.org/abs/2305.10250)。2024 年到 2025 年上半年是结构堆叠期，LoCoMo 与 LongMemEval 两个基准相继发布[\[28\]](https://arxiv.org/abs/2402.17753)[\[26\]](https://arxiv.org/abs/2410.10813)，Zep、Mem0、A\-MEM、Cognee、MemoryOS、MemOS 密集出现，普遍做法是知识图谱加向量加多轮抽取[\[24\]](https://arxiv.org/abs/2502.12110)[\[37\]](https://arxiv.org/abs/2507.03724)。

2025 年底开始转向。Hindsight 用单一 Postgres 支撑四个记忆网络，把关系与时间压进表结构而非图数据库[\[21\]](https://arxiv.org/abs/2512.12818)；2026 年的 Engram 直接放弃在写入关键路径上调用模型，改为追加式事件加异步整合，并用"as\-of"过滤回答历史问题[\[30\]](https://arxiv.org/abs/2606.09900)。与此同时出现三篇重要的泼冷水研究：一项在八千余条真实工程任务上发现记忆几乎不改变解决率[\[31\]](https://arxiv.org/abs/2611.01718)；一项测算出记忆的收益只在弱模型上成立，且构建成本可能超过直接放全文[\[32\]](https://arxiv.org/abs/2610.29823)；还有一项证明极简检索在多个基准上追平复杂系统，token 消耗低一到两个数量级[\[33\]](https://arxiv.org/abs/2611.22179)。

这条脉络对 Muse 的意义很直接：**不要在 2025 年的"图谱加向量"范式上加码，2026 年的共识正在往"不可变原文加可重建索引"回摆**，而这恰好是 Muse 现有 MEMORY\.md 路线可以低成本演进的方向。

# 横向比较：七个项目的真实能力差距

下面三张表按"架构存储、检索与历史、部署与代价"三组维度拆开，避免一张宽表塞不下关键差异。表内事实以官方文档和仓库为准，成绩类数字单独标注来源类型。

## 架构主线与写入机制

|项目|架构主线|存储形态|写入与更新|
|---|---|---|---|
|Mem0|抽取加更新两阶段：模型从对话抽候选事实，再与相似记忆比对决定增删改|向量库可插拔，历史变更单表留痕；图存储为可选插件|早期为增删改四动作；2026 年 4 月 v3 改为单轮只追加，且把图记忆移出开源版|
|Zep / Graphiti|事件（episode）驱动的时间知识图谱，边带生效与失效时间|必须有图数据库（Neo4j、FalkorDB、Kuzu 等），另配向量与全文索引|写入即抽取实体与关系；新事实让旧边失效而非删除，保留全部历史|
|Letta / MemGPT|上下文分层加模型自编辑，核心记忆是可直接改写的文本块|关系库加向量库；2026 年主推 git 版本化的 Markdown 记忆目录|智能体通过工具调用改写核心记忆并归档溢出内容；支持睡眠期整理|
|LangMem|语义、情景、程序三类记忆的 SDK，区分热路径写入与后台整理|依赖 LangGraph 的存储抽象，命名空间加键值，向量索引可选|热路径工具即时写，后台管理器批量抽取、去重、更新提示词|
|Cognee|提取、认知化、加载三段式管线，产出知识图谱与向量双存储|图库、向量库、关系库三者均可插拔，支持本地模型|每条数据触发实体关系抽取与摘要生成，可挂本体约束；增量补充走专门接口|
|Hindsight|保留、召回、反思三原语，四个记忆网络（世界、经历、观点、实体）|单一 Postgres 加向量扩展，无图数据库|写入即抽取并按网络归档；观点带置信度，反思产出可失效的"心智模型"|
|Basic Memory|本地 Markdown 即真相，索引只是旁路|Markdown 文件加 SQLite 索引，通过协议供智能体调用|直接写文件，由文件变更触发索引重建，无模型参与|

这张表最重要的差异不在存储，而在"新事实到来时怎么办"。Mem0 的早期版本会选择改写或删除旧记忆，Graphiti 选择让旧边失效，Letta 让模型自己重写文本块。**只有 Graphiti 的做法天然满足"不因新事实改写旧记录"**，代价是它把复杂度压在了图数据库和写入期的模型调用上[\[8\]](https://help.getzep.com/graphiti/core-concepts/adding-episodes)。Mem0 v3 转向只追加，等于承认了改写路线在工程上不划算[\[4\]](https://docs.mem0.ai/migration/oss-v2-to-v3)。

## 检索方式、时间处理与来源追溯

|项目|检索方式|时间与历史状态|来源追溯|
|---|---|---|---|
|Mem0|向量相似度为主，可叠加关键词与实体增强|无内建有效期；历史变更记录可查到某条记忆的改动轨迹|弱：可存来源消息，但默认不强制保留指针|
|Zep / Graphiti|全文、向量、图遍历三路混合，查询期不调用模型|强：双时态，既有事实生效区间也有入库时间，可查任意时刻快照|强：每条边可回溯到产生它的事件原文|
|Letta / MemGPT|核心记忆全量注入，档案库走向量检索，历史走消息检索|弱到中：靠消息顺序与归档时间，无有效期概念；git 版本化可回看改动|中：消息历史本身即证据，但摘要后丢失指针|
|LangMem|按命名空间检索，向量相似度为主|弱：无时间模型，更新即覆盖|弱：只有键与命名空间，无原文链接|
|Cognee|图查询加向量检索，可按本体结构导航|中：图谱节点带时间属性，但无统一的失效语义|中：数据条目与原文数据集关联，粒度较粗|
|Hindsight|语义、关键词、图、时间四路融合打分，可按时间窗过滤|强：事实带时间范围，观点带置信度并可失效|中到强：记忆条目回指原始对话片段|
|Basic Memory|全文检索加向量，主体是文件路径与链接|弱：只有文件修改时间，无事实级有效期|强：链接直达源文件与段落|

把两个表合起来看，能同时拿到"双时态"和"来源指针"的只有 Zep、Hindsight、Engram 三家，而这正是 Muse 任务书里反复强调的两条硬要求。**但满足要求不等于应该照搬**：Zep 的双时态用图数据库实现，Hindsight 用关系表实现，Engram 用追加文件加字段实现，三者能力接近，运维代价差一个数量级。

## 部署依赖、许可与真实成本

|项目|本地部署与模型依赖|开源许可|成本与已知缺陷|
|---|---|---|---|
|Mem0|可完全本地；写入强依赖模型能力，检索可只用向量|Apache 2\.0（托管平台为商业服务）|单次写入两次模型调用，官方自报千次写入约 5 美元级；第三方实测写入延迟可达十秒量级；抽取环节会丢信息|
|Zep / Graphiti|可本地；必须自备图数据库；写入期需多次模型调用|Graphiti 为 Apache 2\.0；社区版已停止维护，托管版商业|最贵：有用户导入一批文档产生两万余次调用、四千万 token 的记录；单事件写入数十秒|
|Letta / MemGPT|可本地；模型可换，官方主推自有运行时|Apache 2\.0|核心记忆全量注入，长会话 token 成本线性上升；记忆改写无审计，易漂移|
|LangMem|可本地；深度绑定 LangGraph 生态|MIT|自身很轻，但能力也薄：无时间模型、无图谱、无溯源，等于只提供抽取与存储约定|
|Cognee|可本地；支持本地模型，但图谱构建质量依赖模型|Apache 2\.0|每条数据都做图谱构建，成本随数据量陡增；管线出错后重建代价高|
|Hindsight|可本地；只需 Postgres，模型可换|MIT|较新，生态与文档成熟度不及前几家；反思环节仍有模型依赖|
|Basic Memory|纯本地；零模型依赖|AGPL 3\.0|能力上限低：无事实级时间语义，靠文件组织，规模化后检索质量下降|

成本这一列值得单独强调。公开讨论里几乎只有厂商自己的"低延迟"宣传，而社区记录显示的是另一面：Graphiti 导入成本可到千万 token 级[\[10\]](https://github.com/getzep/graphiti/issues/290)，Mem0 千次写入的成本随模型从个位数美元浮动到上百美元[\[5\]](https://mem0.ai/pricing)。**记忆系统的真实开销不由存储决定，而由"每条信息要过几次模型"决定**。这条结论直接约束 Muse 的架构选择。

# 评测体系：两个基准能证明什么，不能证明什么

任务书要求不横向比较自报成绩，这一节因此不谈"谁第一"，只谈基准的构造方式与已被证实的失效点。

## LongMemEval 与 LoCoMo 的构造差异

|基准|构造与规模|指标|主要局限|
|---|---|---|---|
|LongMemEval|五百道题，五项能力：信息抽取、多会话推理、时间推理、知识更新、拒答；历史长度分档，最长十万 token 级|问答准确率与 F1，配独立判分模型|历史是合成的，干扰项比例人为设定；判分依赖模型；不覆盖成本与延迟|
|LoCoMo|五十段超长对话，平均三百轮、九个会话、三万 token 级；含单跳、多跳、时间、开放域、对抗五类问答|问答 F1 与生成质量指标，常用模型判分|规模小，单次波动大；时间题多为相对时间定位，不考"事实被推翻"；判分放水已被证实|

两个基准的定位其实不同：LongMemEval 更接近"档案检索加时间推理"，LoCoMo 更接近"长对话里的细节回忆"。**两者都没有认真构造"同一事实被三次改写并取消"这类场景**，而这恰恰是 Muse 场景的核心难点。这意味着即使 Muse 在两者上拿到高分，也不能证明记忆系统可靠。

## 已被证实的失效点：分数本身不可信

这一轮调研最有价值的发现，是多家独立机构对上述基准和厂商成绩的反证，方向高度一致。

- **标注本身有错**：有机构对 LoCoMo 全量样本逐条复核，发现标准答案存在实质性错误，比例在百分之六上下；随后的修正版把判分改为严格模式后，多个系统分数下降十五到二十二个百分点。

- **判分模型放水**：同一份审计显示，在标准答案错误的情况下，判分模型仍会把"话题相关但事实错误"的答案判为正确，比例超过六成。

- **全文基线被低估**：把完整对话直接塞进长上下文窗口，在多数公开对比里并不输给专用记忆系统；有第三方在四百余条题目的独立评测中记录到，Mem0 与 Graphiti 的成本比直接放全文高十几到几十倍，准确率反而低三十个百分点左右。

- **真实任务上收益接近零**：一项在八千余条真实代码任务上的研究显示，接入记忆系统后解决率与无记忆基线相差不到半个百分点，且多数被"投递"的记忆条目与任务无关，多数相关条目从未被用上[\[31\]](https://arxiv.org/abs/2611.01718)。

- **收益有天花板**：另有研究测算，记忆带来的提升只在较弱模型上显著，换强模型后差距收窄，且构建成本可能超过直接放全文[\[32\]](https://arxiv.org/abs/2610.29823)。

与之形成对照的是三个"朴素方案"的成绩：Letta 官方实验用文件工具加 grep 遍历历史，在 LoCoMo 上拿到七成四的分数，成本远低于同期记忆系统；Engram 用追加式事件加异步整合，在 LongMemEval 长档上超过全文基线十个百分点；极简检索方案在多个基准上追平复杂系统，token 消耗低一到两个数量级[\[33\]](https://arxiv.org/abs/2611.22179)。**三条独立证据指向同一结论：在写入端省下的复杂度，可以在检索端以极低成本补回来；反过来则不成立。**

# 八个研究问题的现状答案

任务书第三节的十个问题，归并成四组回答。每组给出"业界当前做法、已验证有效的部分、仍然开放的部分"，不做没有依据的推荐。

## 记什么与怎么分层：写入判定加三层结构

**业界做法分两派**。一派交给模型判断，Mem0 与 LangMem 都是让模型从对话里抽"值得记的事实"，Cognee 连实体关系一起抽；另一派交给规则，Basic Memory 完全不判断，全量落文件。两派各有硬伤：模型判断会漏（抽取是一次有损压缩，且不可逆），规则不判断会把噪声一起放大。

**已验证有效的折中**是把"值不值得记"和"记成什么形态"拆开。原始对话无条件落盘为不可变事件，这一步不用判断，因此无损；在此之上另建事实层，只允许模型往里写结构化条目，每条必须带主体、谓词、取值、生效时间、来源指针。前者保证"历史尽可能完整"，后者保证"当前状态干净"。Hindsight 的四个记忆网络、Engram 的事件加事实双写，都是这个思路的不同实现[\[21\]](https://arxiv.org/abs/2512.12818)[\[30\]](https://arxiv.org/abs/2606.09900)。**这一条对 Muse 的启示是：区分"记录"和"知识"不是两种存储，而是两层职责，不应该用一份 MEMORY\.md 同时承担。**

**仍然开放**的是抽取的召回率。目前没有公开方法能保证"该记的都记下了"，多数系统的报错方式是静默遗漏。可行的缓解是双通道：模型抽取之外，让规则通道兜底抓取可枚举信号（日期、金额、路径、人名、明确的状态词），两条通道的结果都进事实层并标注来源通道。

## 怎么更新又不篡改历史：有效期、状态机与冲突处理

这是 Muse 最该参考成熟方案的部分，也是业界分歧最大的部分。目前有四类做法：覆盖写、追加写、失效标记、版本树。

|做法|机制|代表|代价|
|---|---|---|---|
|覆盖写|用新内容替换旧条目|Mem0 早期、Letta 核心记忆|历史不可恢复，违反"不改写旧记录"|
|追加写|只新增，不修改，读取时按时间取最新|Mem0 v3、Engram|重复条目累积，需要读取端去重|
|失效标记|旧条目标记失效时间，物理保留|Graphiti、Hindsight|需要判断"哪条被哪条取代"，判断错就污染时间线|
|版本树|整库版本化，可回滚到任意提交|Letta 的记忆目录|粒度粗，回滚会连带无关改动|

四者可以叠加而不互斥：追加写保证不丢，失效标记保证时间线可解释，版本树保证灾难恢复。真正需要设计的是**状态机**。事件状态至少要有四态：生效、被取代、已撤回、已过期。取消与纠错不是删除，而是把状态从生效改为被取代或已撤回，并记录取代它的那条事实编号。这样"取消后又重新启动"就有解：新条目新开一段有效期，旧的两条都留在历史里。

**仍然开放**的是冲突自动消解。目前的系统要么让模型直接判定谁对谁错（不可审计），要么完全不判（读出来自相矛盾）。稳妥做法是把判定降级为"候选建议"：程序负责发现冲突（同主体同谓词、取值不同、有效期重叠），模型负责给出判断和理由，人负责在高风险条目上确认。判断结果只写状态字段，不改原记录。

## 关系、检索与溯源：三路召回加指针强制

**关系**方面，图谱不是必要条件。Hindsight 用关系表加实体消解实现了人物、事件、项目、时间的关联，没有引入图数据库；Graphiti 用图数据库实现了同样的事，换来更自然的遍历能力但也换来运维负担[\[8\]](https://help.getzep.com/graphiti/core-concepts/adding-episodes)。**判断标准是查询形态**：如果只需要"某人某项目的相关事实"这类两跳以内查询，关系表足够；只有需要不定深度的多跳推理时，图才划算。

**检索**方面，混合三路已经是共识：关键词保证专有名词与编号精确命中，向量保证语义近似，时间过滤保证"当时是什么状态"可查。Graphiti 的做法是查询期完全不调用模型，延迟压到毫秒级；代价是写入期成本高[\[7\]](https://github.com/getzep/graphiti)。这个取舍对 Muse 有利：日常使用是高频读、低频写，把成本放在写入端是合理分配。

**溯源**方面，成熟系统普遍做得不够。Mem0 可以存来源消息但不强制，LangMem 只有命名空间，Letta 摘要后指针就断了。真正做到可追溯的是 Zep 与 Engram：每条边或每条事实都带着产生它的事件编号。**Muse 应该把溯源设为硬约束：没有来源指针的事实条目不允许写入。**这一条不需要任何外部依赖，纯程序校验即可，是投入产出比最高的设计决策。

## 模型无关、可迁移与低成本运维

**模型无关**的本质不是"支持多家 API"，而是"记忆的语义不写在模型权重里"。MemOS 尝试把参数化记忆当成一等公民[\[37\]](https://arxiv.org/abs/2507.03724)，代价是可迁移性极差：一旦记忆进入微调权重，换模型即失忆。反面的正确做法是 Hindsight 的验证：同一套记忆在从二十亿参数的开源小模型到旗舰模型上都能取到相近分数，说明记忆质量由结构而非模型决定[\[21\]](https://arxiv.org/abs/2512.12818)。这条如果成立，对 Muse 是重大利好：可以放心用便宜模型做日常抽取，把强模型留给判断。

**可迁移**的工程形态已经很明确：纯文本加 git。Letta 在 2026 年把记忆改成 git 版本化的 Markdown 目录，可导出、可 diff、可挂到任意仓库；Basic Memory 从第一天就是这个形态[\[38\]](https://github.com/basicmachines-co/basic-memory)。**这意味着 Muse 现有的 MEMORY\.md 不是权宜之计，而是与业界最优实践同向的形态**，问题只在于它承担了过多职责。

**低成本运维**的关键是"谁能被重建"。凡是能由源文件重建的索引，都可以随时丢弃重建，不需要备份，也不需要迁移；凡是不能重建的（抽取后的判断结论、冲突消解记录），才需要版本化保护。多数系统的运维痛苦来自把索引当成了真相源。Engram 的做法值得借鉴：关键路径上不调用模型，整合异步做，失败可重放[\[30\]](https://arxiv.org/abs/2606.09900)。

# 与 Muse 的差异分析

以下判断基于任务书自述的能力目标，未审阅 Muse 代码，因此属于"目标差距"而非"实现缺陷"。

## Muse 已有设计里哪些是对的

三点已经与业界收敛方向一致，不建议推翻。第一，用 Markdown 作为记忆载体：人可读、可 diff、可迁移，正好是 2026 年 Letta 与 Basic Memory 的选择。第二，用独立索引层加速检索：把索引视为派生物，方向正确。第三，明确区分"AI 判断"与"程序操作"：这恰好避开了多数项目的通病，即让模型既当裁判又当执行者。

## 四个结构性缺口

**缺口一是缺少不可变的事件层**。现有形态下，对话内容经过提炼才进入记忆，提炼即压缩，压缩即不可逆。任务书要求"原始历史尽可能完整保留"，这在当前结构里没有承载物。补法不需要推翻现有设计，只需在事实层之下加一层按日期分片的追加文件。

**缺口二是事实没有有效期与状态**。MEMORY\.md 是"当前视图"，天然无法表达"这条在三月成立、五月被改、七月又改回来"。补法是给事实条目加三个字段：生效时间、失效时间、状态。当前视图由程序从事实层物化生成，禁止手改。

**缺口三是溯源不是强约束**。目前无法回答"这条结论从哪句话来的"。补法是写入时强制校验来源指针，缺失即拒写。这一条几乎零成本，但决定了系统能不能自我纠错。

**缺口四是缺回放评测**。没有固定的评测集，任何架构改动都无法判断是变好还是变坏，容易陷入"感觉更聪明了"的自我欺骗。补法见最后一节。

## 身份与事实必须分开版本化

补充背景里有一条容易被忽略的要求：模型升级不应自动改变历史事实或 Muse 的身份。业界几乎没有系统为"身份"单独建模，记忆库里所有条目地位平等。这在换模型时就会出事：新模型按自己的理解重写"我是谁"的条目，人格漂移既无法察觉也无法回滚。

可行做法是把身份从事实层里拿出来，做成独立、极小、人工批准的分支。条目数量以百计，每次修改留提交记录与理由，自动流程只有读权限。事实层可以天天增长，身份层一个月改不了一次，两者的权限、评审流程和备份策略本来就该不同。**这不是洁癖，而是唯一能让"换模型不换人"成立的工程手段**：只要身份条目不在模型的写权限内，模型再换也改不了它。

## Hatch 只能是适配器，不能是边界

Hatch 作为过渡运行平台，最大的风险不是功能限制，而是顺手把状态存在平台里。一旦会话状态、记忆、工具授权分散在平台侧，迁移就变成考古。可检查的判据很简单：把 Hatch 完全断掉之后，用仓库里的文件能否重建出完整的 Muse。如果重建出来的是"一个陌生但说话像 Muse 的助手"，说明身份与关系已经漏在平台里。

模型侧同理。既然 Brain 可以换、可以按任务路由，记忆写入就必须经过统一适配层：同一份事实，用哪个模型抽取、哪个模型解释，都记在条目上；换模型只影响新写入的解释质量，不改已有事实的读法。**这一条把"模型无关"从口号变成字段设计**，成本极低，但决定了三年后还能不能顺利换模型。

# 可复用组件与处置建议

## 可以直接复用的组件清单

|组件|来源|复用方式|风险与注意|
|---|---|---|---|
|双时态数据模型|Graphiti 论文与文档|只借鉴字段设计：生效区间、入库时间、失效原因，用关系表实现|不要连图数据库一起引入|
|四态状态机|Engram、Hindsight 的状态语义|生效、被取代、已撤回、已过期，配合"取消后重启"场景|状态迁移必须由程序校验，模型只建议|
|三路混合召回|Graphiti、Hindsight|全文检索加向量加时间过滤，查询期不调用模型|索引须可全量重建|
|抽取提示词范式|Mem0、LangMem 的抽取与更新提示|改写成"输出结构化条目加来源指针"的格式，不沿用其动作集|抽取必然有损，必须保留原文兜底|
|记忆目录版本化|Letta 的文件系统实践|git 管理事实层与视图层，索引不入库|注意大文件与二进制附件不入 git|
|评测集构造方法|LongMemEval 的五项能力划分|按抽取、多会话、时间、更新、拒答五类自建小型回放集|不要直接用其绝对分数对标厂商|
|本地检索底座|Postgres 全文与向量，或 SQLite 全文加轻量向量|单实例、单依赖，随源文件重建|AGPL 组件（如 Basic Memory）注意许可传染|

## 保留、替换、删除与暂缓

|处置|对象|理由|具体做法|
|---|---|---|---|
|保留|Markdown 记忆载体、独立索引层、AI 判断与程序操作分离|与业界收敛方向一致，迁移成本最低|把 MEMORY\.md 从"唯一真相"降级为"生成物"|
|替换|直接改写记忆条目的写入逻辑|改写不可审计，且被证明在工程上不划算|改为追加事实记录加状态字段，视图由程序物化|
|替换|把索引当真相源的习惯|索引一旦成为真相，迁移与重建都变复杂|索引全部标记为可重建，备份策略只覆盖源文件|
|删除|计划中的图数据库与实体图谱|两跳以内查询用关系表足够，图带来的运维成本不划算|用实体表加关联表替代，保留升级为图的可能|
|删除|让模型每轮或每晚全量重写记忆的流程|成本高、不可审计、易漂移，且无证据表明必要|改为异步批量整合，失败可重放，不阻塞主流程|
|暂缓|冲突自动消解与置信度自动衰减|判定标准未成熟，误判代价高于收益|先只做冲突发现与人工确认队列，积累样本后再自动化|
|暂缓|跨会话的人物画像与偏好推断|推断类结论最难溯源，也最容易过时|等事实层稳定运行并有回放评测后再考虑|

**关于"是否引入 Mem0 或 Graphiti 作为现成后端"，结论是不引入，但借鉴其数据模型。**理由是三条独立证据：其一，两者的成绩均为自报，第三方复现显示收益不成立；其二，两者的成本结构（每条信息多次模型调用）与 Muse 的低维护目标冲突；其三，两者的存储形态（向量库、图数据库）都会把记忆绑在特定运行时上，与"独立可迁移"直接矛盾。真正值得抄的是它们对时间与状态的处理方式，而那部分用几十行表结构就能实现。

# 推荐的架构方向：五层，越往下越稳定

推荐架构的核心原则只有一句：**越往下越不可变，越往上越可重建**。主体是五层，从上到下依次是维护任务、检索索引、当前视图、事实记录、原始事件；另有一条不在这条序列里的旁挂分支，存放身份。

**第五层，原始事件**。每轮对话与关键工具调用落成一条不可变记录，按日期分片，只追加。字段包括事件编号、时间、参与者、原文、可选的摘要。这一层永不修改，是"历史完整保留"的物理保障，也是所有溯源的终点。

**第四层，事实记录**。模型从事件中抽出的结构化条目，每条必须带主体、谓词、取值、生效时间、状态、来源事件编号。允许同一主体同一谓词存在多条，用有效期区分先后。这一层只追加和改状态，不删除、不改写取值。

**第三层，当前视图**。程序按"取状态为生效、按生效时间排序"的规则物化生成，输出成人可读的 Markdown。它是注入提示词的唯一入口，禁止手改，重生即是回滚。

**第二层，检索索引**。全文、向量、时间三类索引，全部可由第三、四层重建。任何时候损坏都直接删除重建。

**第一层，维护任务**。抽取、去重、冲突发现、摘要、归档，全部异步，失败重放即可，不进入用户可感知的关键路径。

**旁挂的身份层**。身份、人格、关系基调、称谓习惯，写成少量条目，与事实层物理分开存放。它只有一个写入者：经过确认的修改流程；模型对所有身份条目只有读权限。这样模型升级、路由切换、平台迁移都不可能顺手改掉"我是谁"，而事实层可以自由增长。**身份层的作用不是好看，而是给"换模型不换人"提供一个不可被自动流程触碰的锚点。**

落到具体文件形态，大致是这样：

```json
{
  "fact_id": "f_20261210_0007",
  "subject": "muse.deploy",
  "predicate": "port",
  "value": "8443",
  "valid_from": "2026-12-10",
  "valid_to": null,
  "status": "active",
  "source_events": ["e_20261210_0142"],
  "confidence": "high",
  "kind": "observation | inference",
  "extractor": "llm | rule",
  "extractor_model": "provider/model-id",
  "adapter": "hatch | local-cli | api"
}
```

其中 kind 这个字段是补背景之后加的，作用是把"看到的事实"和"模型的理解"分开。前者写 observation，后者写 inference 并强制记录是哪个模型在什么时间做出的解释。同一段历史被两个模型分别解读，就产生两条 inference，谁也不必覆盖谁；等换到第三个模型时，前两次解释仍然在案，可以直接看出分歧。**这条设计回应的是"不同模型可能对同一段记忆作出不同解释"这一现实，代价只是多一个字段。**

这个结构的三个好处值得明说。新事实到来时只需追加一条并把旧条目的失效时间填上，历史完整保留；"取消后重启"表现为三段有效期，无需特殊逻辑；任何一条结论都能顺着来源事件编号回到原话，纠正错误时只需追加一条更正事实，原错误留在案发现场。

**运维成本可以控制在很低**。日常只有两条异步任务：抽取与整合。抽取用便宜模型，整合每天一次，失败重放。检索期不调用模型。索引可重建意味着不需要复杂的备份体系，一个 git 仓库加一份事件归档即可完成迁移。按这个结构，日常维护的人工介入应该只在冲突确认队列上。

# 需要实际验证的问题与验证方法

以下六项在公开资料中找不到可信答案，必须自己测。每项给出方法与通过标准，避免测完还得不出结论。

|待验证问题|方法|通过标准|
|---|---|---|
|朴素检索能否满足日常需求|取自己两百段真实对话，对比全文直塞、全文检索加 grep、混合召回三种方案|混合召回相对 grep 的提升低于五个百分点时，砍掉向量|
|抽取的信息损耗有多大|同一批对话分别走模型抽取与规则通道，人工核对遗漏项|遗漏率高于两成时，改为双通道并降低对抽取的信任|
|冲突发现的准确率|构造五十条冲突样本：改期、换号、取消、纠错、重启|漏报为零，误报可人工消化；做不到就不上自动消解|
|弱模型能否承担抽取|同一批数据分别用便宜模型与旗舰模型抽取，比较下游问答准确率|差距在三个百分点内即可固定用便宜模型|
|长期增长下的检索退化|把事件量放大到十万条级，测召回率与延迟曲线|召回率下降超过一成时，必须加时间过滤或分片|
|迁移是否真的无损|在另一台机器上只用 git 仓库与事件归档重建全部索引|重建后回放评测分数与迁移前一致|
|换模型后记忆是否仍可用|同一记忆库分别接两家不同厂商的模型回答同一批问题，比较准确率与引用一致率|引用一致率高于八成、准确率差在五个百分点内，视为模型无关成立|
|身份层隔离是否真正生效|用具备写权限的模型尝试改写身份条目与人格描述|写入全部被拒，且事实层的正常写入不受影响|

**外部基准只作相对比较**。建议取 LongMemEval 的一个子集做自建基线，只用来看"改动前后是否变好"，绝不拿它的分数与厂商宣传对比，因为标注与判分口径不同[\[26\]](https://arxiv.org/abs/2410.10813)。真正决定成败的是第一项与第三项：如果朴素检索已经够用，这套系统的复杂度可以再砍一半；如果冲突发现不可靠，自动更新就必须退回到人工确认。

# 参考来源

以下来源核查日期均为 2026\-12\-10。论文类为预印本或会议论文，成绩属作者自测；仓库与文档用于确认架构与许可。

1. Mem0 官方仓库：[github\.com/mem0ai/mem0](https://github.com/mem0ai/mem0)

2. Mem0 文档，记忆类型与工作机制：[docs\.mem0\.ai/core\-concepts/memory\-types](https://docs.mem0.ai/core-concepts/memory-types)

3. Mem0 论文：Building Production\-Ready AI Agents with Scalable Long\-Term Memory：[arXiv 2504\.19413](https://arxiv.org/abs/2504.19413)

4. Mem0 文档，开源版 v2 到 v3 迁移说明：[docs\.mem0\.ai/migration/oss\-v2\-to\-v3](https://docs.mem0.ai/migration/oss-v2-to-v3)

5. Mem0 定价页（含按模型计费的写入成本）：[mem0\.ai/pricing](https://mem0.ai/pricing)

6. Mem0 社区反馈，基准可复现性讨论：[issue 2800](https://github.com/mem0ai/mem0/issues/2800)

7. Graphiti 官方仓库：[github\.com/getzep/graphiti](https://github.com/getzep/graphiti)

8. Graphiti 文档，事件写入与双时态：[help\.getzep\.com/graphiti](https://help.getzep.com/graphiti/core-concepts/adding-episodes)

9. Zep 论文：A Temporal Knowledge Graph Architecture for Agent Memory：[arXiv 2501\.13956](https://arxiv.org/abs/2501.13956)

10. Graphiti 社区反馈，大规模导入的调用与 token 消耗：[issue 290](https://github.com/getzep/graphiti/issues/290)

11. Letta（原 MemGPT）官方仓库：[github\.com/letta\-ai/letta](https://github.com/letta-ai/letta)

12. MemGPT 论文：Towards LLMs as Operating Systems：[arXiv 2310\.08560](https://arxiv.org/abs/2310.08560)

13. Letta 官方博客，智能体内存机制：[letta\.com/blog/agent\-memory](https://letta.com/blog/agent-memory)

14. Letta 官方博客，上下文归档：[letta\.com/blog/archiving](https://letta.com/blog/archiving)

15. LangMem 文档：[langchain\-ai\.github\.io/langmem](https://langchain-ai.github.io/langmem/)

16. LangMem 官方仓库：[github\.com/langchain\-ai/langmem](https://github.com/langchain-ai/langmem)

17. LangChain 官方博客，LangMem SDK 发布说明：[blog\.langchain\.com/langmem\-sdk\-launch](https://blog.langchain.com/langmem-sdk-launch/)

18. Cognee 官方仓库：[github\.com/topoteretes/cognee](https://github.com/topoteretes/cognee)

19. Cognee 文档：[docs\.cognee\.ai](https://docs.cognee.ai/)

20. Cognee 论文：[arXiv 2505\.24478](https://arxiv.org/abs/2505.24478)

21. Hindsight 论文：Agent Memory That Learns：[arXiv 2512\.12818](https://arxiv.org/abs/2512.12818)

22. Hindsight 官方站点与文档：[hindsight\.vectorize\.io](https://hindsight.vectorize.io/)

23. Hindsight 官方仓库：[github\.com/vectorize\-io/hindsight](https://github.com/vectorize-io/hindsight)

24. A\-MEM 论文：Agentic Memory for LLM Agents：[arXiv 2502\.12110](https://arxiv.org/abs/2502.12110)

25. A\-MEM 官方仓库：[github\.com/agiresearch/A\-mem](https://github.com/agiresearch/A-mem)

26. LongMemEval 论文：Benchmarking Chat Assistants on Long\-Term Interactive Memory：[arXiv 2410\.10813](https://arxiv.org/abs/2410.10813)

27. LongMemEval 官方仓库与测试数据：[github\.com/xiaowu0162/LongMemEval](https://github.com/xiaowu0162/LongMemEval)

28. LoCoMo 论文：Evaluating Very Long\-Term Conversational Memory of LLM Agents：[arXiv 2402\.17753](https://arxiv.org/abs/2402.17753)

29. LoCoMo 官方仓库与数据：[github\.com/snap\-research/locomo](https://github.com/snap-research/locomo)

30. Engram 论文，双时态追加式记忆引擎：[arXiv 2606\.09900](https://arxiv.org/abs/2606.09900)

31. 记忆有效性研究：Delivered, Not Used：[arXiv 2611\.01718](https://arxiv.org/abs/2611.01718)

32. 记忆成本与收益测算：MemoryTax：[arXiv 2610\.29823](https://arxiv.org/abs/2610.29823)

33. 极简检索复现研究：[arXiv 2611\.22179](https://arxiv.org/abs/2611.22179)

34. Generative Agents 论文，记忆流与检索评分：[arXiv 2304\.03442](https://arxiv.org/abs/2304.03442)

35. MemoryBank 论文，遗忘曲线与记忆强度：[arXiv 2305\.10250](https://arxiv.org/abs/2305.10250)

36. MemoryOS 论文，分层记忆与动态更新：[arXiv 2506\.06326](https://arxiv.org/abs/2506.06326)

37. MemOS 论文，记忆作为系统资源：[arXiv 2507\.03724](https://arxiv.org/abs/2507.03724)

38. Basic Memory 官方仓库，Markdown 本地优先方案：[github\.com/basicmachines\-co/basic\-memory](https://github.com/basicmachines-co/basic-memory)

39. 自主 LLM 智能体记忆综述：[arXiv 2603\.07670](https://arxiv.org/abs/2603.07670)



---

# 附录：R03｜第二轮独立技术调研报告

> 以下为用户提交文件原文。其结论应结合正文证据等级阅读。

# Muse 长期记忆系统 · 独立技术调研报告（第二轮）

> **调研日期**：2026-12-10
> **调研性质**：纯研究、分析与方案建议。未修改 Muse 正式记忆库、`MEMORY.md`、现有规则或配置；未接触旧库 `miaomiao_memory/`；原型代码仅解压到独立目录只读审查。
> **核查方法**：官方文档 / 论文原文 / **实际读取源码** / GitHub issue 实证 / 官方数据集实测统计 / 社区二手，六类分开标注。
> **本轮与桌面上已有两份报告的区别**：那两份明确写了"未审阅 Muse 代码"，因此第 4 项差异分析是空的。本轮**解压并逐文件读取了 Memory Index 原型全部 3,628 行源码**（`store.py` / `reconciler.py` / `search.py` / `tokenizer.py` / `parser.py`），第 4、6 项基于真实实现而非文档自述。

**证据等级标记**：`[官方文档]` `[论文-原文]` `[源码-已读]` `[issue-实证]` `[我实测]` `[社区-二手]` `[未核实]` `[判断]`

---

## 零、先说结论（如果只看一页）

| # | 结论 | 依据等级 |
|---|---|---|
| 1 | **Muse 的 Memory Index 原型方向是对的，且比多数开源项目更克制**。零第三方依赖、单文件 SQLite、索引全可重建、状态机含"取消后重启"——这四点里，**"取消后重启"我在全部文献中没找到第二个实现** | `[源码-已读]` `[判断]` |
| 2 | **原型最大的结构缺口不是缺功能，是缺"时间第二轴"**。`state_claims` 有 `event_time` / `recorded_time` / `valid_from`，但**没有 `valid_to`**，也没有 as-of 查询。回答不了"3 月 1 日系统相信什么" | `[源码-已读]` |
| 3 | **溯源目前是"约定"而非"约束"**。`source_ref` 字段可为 NULL，`doc_links` 里另有一套 `source_ref` 链接，两套机制不统一。文献里 provenance 做得好的项目都是**写入时强制非空** | `[源码-已读]` `[论文-原文]` |
| 4 | **不建议引入任何向量数据库**。含统计检验的那份最干净证据显示 BM25 与 hybrid 在 k=5 时差距 1.2pp；向量是唯一"不能随数据迁移"的资产，与"迁移无损"硬要求直接冲突 | `[社区-二手]` `[判断]` |
| 5 | **不建议引入 Mem0 / Graphiti / Hindsight 作为后端**。三者的时间推理、衰减、图、导出等核心能力全部或部分在付费墙后，或强绑常驻数据库；它们的**数据模型值得抄，代码不值得引** | `[官方文档]` `[源码-已读]` |
| 6 | **真正的短板在写入层，不在索引层**。原型是纯只读索引器，写入层现在是"喵喵按格式手写 Markdown"。文献一致指出：**抽取（extraction）是瓶颈，冲突裁决逻辑反而可迁移** | `[论文-原文]` `[源码-已读]` |
| 7 | **身份层必须独立且模型只读**。目前 SOUL / IDENTITY 作为普通文档被索引，与事实条目地位平等、无写保护。模型升级时人格漂移无法察觉也无法回滚 | `[源码-已读]` `[判断]` |
| 8 | **现有公开评测覆盖 Muse 需求约 40%**，且缺口恰好在 Muse 最在意的地方：历史保留、来源追溯、当前/历史区分、跨模型一致性——**没有任何一个基准会因为"系统丢掉了历史版本"而扣分** | `[我实测]` `[论文-原文]` |

---

## 一、现有 AI 记忆技术全景

### 1.1 四个技术路线（按"把记忆当什么"分）

比记项目名有用的是记路线——Muse 要选的是路线，不是产品。

| 路线 | 核心主张 | 代表 | 解决什么 | 不解决什么 |
|---|---|---|---|---|
| **① 上下文分层与自编辑** | 记忆是模型可调用的上下文，模型自己分页 | MemGPT、Letta、LangMem | 窗口装不下 | 事实冲突、历史版本 |
| **② 抽取与更新管线** | 对话当数据流做 ETL：抽候选事实 → 与已有比对 → 增删改 | Mem0、Cognee | 记什么 | 抽取有损且不可逆；改写丢历史 |
| **③ 时间知识图谱** | 事实是带有效期的图边，新事实让旧边**失效而非删除** | Zep/Graphiti、Hindsight、Engram | **当前 vs 历史分离** | 运维重、写入期 LLM 成本高 |
| **④ 文件系统 / 追加日志** | 记忆是可 diff 的文本或 append-only 事件，索引只是旁路 | Letta MemFS、Basic Memory、EverOS、Muse 现状 | 可迁移、可审计、成本低 | 语义检索弱、无自动冲突裁决 |

`[判断]` **2025 年是路线 ②③ 的堆叠期，2026 年的共识正在往路线 ④ 回摆**。三份独立证据指向同一结论：写入端省下的复杂度，可以在检索端以极低成本补回来；反过来不成立。

### 1.2 六个重点项目的真实能力（含源码级确证）

| 项目 | 形态 | 许可 | 双时态 | 来源追溯 | 纯自托管 | 功能墙 |
|---|---|---|---|---|---|---|
| **Mem0** | 库 / server / 云 | Apache 2.0 `[源码-已读]` | ❌ OSS 无 | ❌ **history 表已移除 `input` 列** `[源码-已读]` | ✅ | ⚠️ **重**：时间推理/衰减/图/导出/Dream 全在 Platform |
| **Zep / Graphiti** | 图引擎库 | Apache 2.0 `[源码-已读]` | ✅ **四字段已读源码** `[源码-已读]` | ✅ episodes 列表 | ✅ 需自备图库 | 无（但遥测默认开启） |
| **Letta / MemGPT** | 完整 Agent 运行时 | Apache 2.0 + 品牌资产排除 `[源码-已读]` | ❌ git 版本替代 | ⚠️ 文件级 diff | ✅ | Cloud 配额 5/50 MiB |
| **LangMem** | 工具库 | MIT `[源码-已读]` | ❌ | ❌ | ✅ | 无 |
| **Cognee** | 库 / server / 云 | Apache 2.0 `[源码-已读]` | ⚠️ 版本+审计，无双轴 | ✅ tenant→user→agent→dataset→file | ✅ | ⚠️ Postgres 图生产版为付费 |
| **Hindsight** | server / 嵌入式 / 云 | MIT `[源码-已读]` | ⚠️ 记录双时间，**无 as-of 查询** | ✅ document_id/chunk_id | ✅ | 无 |

**三个源码级确证（本轮独有，已有两份报告都没有）**：

1. **Mem0 OSS 的 history 表追不到原文**。`mem0/memory/storage.py` 字段为 `id, memory_id, old_memory, new_memory, event, created_at, updated_at, is_deleted, actor_id, role`——**没有 `input` 字段**，迁移代码注释明写 `"Migrating history table to new schema (no convo columns)"`。同文件的 `messages` 表每个 session_scope 只保留最近 10 条。`[源码-已读]`
2. **Graphiti 是唯一源码确证双时态的项目**。`graphiti_core/edges.py` 的 `EntityEdge` 有四个时间字段：`created_at`（写入时间）、`expired_at`（系统标记失效的时间）、`valid_at`（事实开始为真）、`invalid_at`（事实停止为真），另有 `reference_time`。`[源码-已读]`
3. **Letta 仓库已于 2026-08-16 归档**，`letta-ai/letta` 的 README 明写当前源码在 `letta-ai/letta-code`，archive 分支是退役的 V1 API server。当前架构核心是 MemFS——**由 git 版本化的记忆文件系统**。`[官方文档]`

### 1.3 清单外补充的三个项目（各有不可替代的价值）

| 项目 | 为什么补 | 关键特性 | 许可 |
|---|---|---|---|
| **EverOS**（原 EverMemOS） | 唯一把"Markdown 作为唯一真相源"做成硬约束 | `.md` 是真相源，SQLite + LanceDB 是旁路索引；手动改 Markdown 由 watcher 自动同步；用户侧 `episodes/profile` 与 Agent 侧 `cases/skills` 是两个独立一等数据面 | Apache 2.0 `[官方文档]` |
| **Memori** | 唯一以"BYODB——用你现有的关系库"为核心命题 | 拦截包装现有 LLM 客户端，后台异步抽取，**主响应路径零额外延迟**；零新数据库 | Apache 2.0 `[官方文档]` |
| **True Memory**（技术报告，非同行评审） | 论点值得逐字引用 | "**Extraction at ingestion is the wrong primitive for agent memory: content discarded before the query is known cannot be recovered at retrieval time.**" 整个系统是单个 SQLite 文件，无外部数据库/向量索引/图存储/GPU | `[论文-仅摘要]` |

⚠️ **Memori 有隐性云依赖**：README 原文 "By default, Memori Advanced Augmentation is available without an account but rate-limited."——免费增强服务走云端且限流。`[官方文档]`

### 1.4 学术研究的关键结论（不是综述，是能直接用的）

| 论文 | 一句话 | 对 Muse 的用法 | 等级 |
|---|---|---|---|
| **MemGPT** [2310.08560](https://arxiv.org/abs/2310.08560) | 上下文当 RAM、外部存储当磁盘，模型自编辑 | **三层物理分离**的骨架可借；working context 是"固定大小自由文本块、只能整体改写"——**这正是 Muse 要避免的** | `[论文-原文]` |
| **Generative Agents** [2304.03442](https://arxiv.org/abs/2304.03442) | 记忆流 + recency/importance/relevance + 重要性触发 reflection | **reflection 不覆盖 observation，而是新增一条带 `because of [id]` 的记录**——这是"提炼层不破坏原始层"最早最干净的不变量。recency 按"上次被检索"而非创建时间衰减，细节关键 | `[论文-原文]` |
| **A-MEM** [2502.12110](https://arxiv.org/abs/2502.12110) | Zettelkasten 原子笔记 + 动态建链 + 旧记忆"演化" | **反面教材**。原文："The evolved memory `m_j*` then **replaces** the original memory `m_j`"——用 LLM 改写旧记录并覆盖。且 `e_j` 由 `concat(c,K,G,X)` 编码，改写 X/K/G 会污染检索向量，错误会级联 | `[论文-原文]` |
| **Zep** [2501.13956](https://arxiv.org/abs/2501.13956) | 双时态边 + 失效不删除 + episode/entity/community 三层 | 失效条件是**"矛盾 && 有效时间区间重叠"**——正确处理了"2020-2022 在 A 公司、2023 起在 B 公司"这类不该冲突的历史事实。时间抽取规则严格："不应从相关但不同的事件推断日期" | `[论文-原文]` |
| **LongMemEval** [2410.10813](https://arxiv.org/abs/2410.10813) | 5 项能力 + 索引/检索/阅读三阶段 | **最关键的一条实验结论：`K = V + fact`**（索引键 = 原始内容 + 提炼事实**拼接**）。Recall@10 0.784 vs 单用 fact 0.654。而 `Session + K=summary` 的 GPT-4o QA@10 从 0.676 **崩到 0.252** | `[论文-原文]` |
| **LatticeMind** [2608.08236](https://arxiv.org/abs/2608.08236) | 把矛盾处理从"答案聚合"改成**写入时的记忆原语** | 状态机 `Proposed/Confirmed/Contested/Superseded`；**符号检查先跑，LLM 只处理未解决案例**（去掉检查器掉 12 分）；槽位键 `k(z) = (entity, slot, branch_scope, environment)`；同 key 同值 → **evidence accumulation** 合并多源。ConflictBank 0.97 vs 最好基线 0.63 | `[论文-原文]` |
| **TierMem** [2602.17913](https://arxiv.org/abs/2602.17913) | 摘要索引 + 不可变原始日志 + 运行时充分性路由 | 诊断极准："摘要会导致 **unverifiable omissions**——决定性约束（如过敏）可能被丢掉，让 agent 无法用可追溯的证据为自己的回答辩护"。每个 page 有唯一 `page_id`，`raw_log_id ← page_id` 写入 metadata，**确定性地**映射回原始 page | `[论文-原文+附录]` |
| **STALE** [2605.06527](https://arxiv.org/abs/2605.06527) | 隐式冲突：后观察使先记忆失效但无显式否定 | 最好模型仅 **55.2%**。**Premise Resistance**（拒绝预设陈旧状态的问题）是独立能力——用户的问题本身可能预设了已失效的状态 | `[论文-仅摘要]` |
| **Memora / FAMA** [2604.20006](https://arxiv.org/abs/2604.20006) | FAMA 惩罚对过时/已失效记忆的依赖 | 正是 Muse 需要的指标——直接度量"当前 vs 历史是否分清"。结论："记忆 agent 只带来 **marginal improvements**" | `[论文-仅摘要]` |
| **ROME / MEMIT**（知识编辑） | 参数化编辑事实 | **不要用**，四条独立理由：换模型全部重做、语义就是覆盖、无 as-of、且按 [2605.28839](https://arxiv.org/abs/2605.28839) 它们"**do not modify the knowledge graph - they hijack attention to suppress its retrieval**"，单个 mask 能恢复 >80% 的编辑 | `[未核实]` `[判断]` |

**一个必须记住的反直觉发现**：MemStrata（单作者 draft，`[未核实]`）称余弦相似度区分"矛盾事实"与"重复事实"的 **AUROC 仅 0.59（接近随机）**，且矛盾事实比改写重复**更相似**。如果成立，意味着**绝不能用 embedding 相似度阈值做冲突检测**，必须用显式槽位键。这与 LatticeMind 的 `k(z)` 设计、Engram 的确定性 (s,r,o) 取代规则是同一结论。

---

## 二、评测体系：能证明什么，不能证明什么

### 2.1 两个主基准的实测数字（本轮直接下载官方数据统计）

| | LongMemEval | LoCoMo |
|---|---|---|
| **题量** | 500 题 `[我实测]` | 论文 7,512 / **公开仅 1,986** `[我实测]` |
| **规模** | S：38–62 会话/题，均值 47.7 `[我实测]`；M：500 会话 ~1.5M tok `[论文-原文]` | 论文 50 段 / 公开 **10 段** `[我实测]` |
| **指标** | GPT-4o LLM judge（**分题型 prompt 有实质差异**） | **三套不同实现混用**，不是统一 F1 `[我实测]` |
| **公开数据** | ✅ HF `longmemeval-cleaned`（官方推荐） | ✅ GitHub（CC BY-NC 4.0） |
| **致命局限** | S 仅 ~115k tokens，**所有前沿模型都能整个塞进上下文窗口** | 单段 9K–26K tokens，**同样塞得进** |

**LoCoMo 的 category 编号陷阱**（`[我实测]`，读官方 `task_eval/evaluation.py` 确认）：论文正文按 1–5 顺序叙述，但**数据集里的整数 category 完全不是这个顺序**——`1`=Multi-hop、`2`=Temporal、`3`=Open-domain、`4`=Single-hop、`5`=Adversarial。任何"按 1–5 顺序解读"的报告都不可信。社区里这个错误非常普遍。

**LoCoMo 官方判分的三套实现**（`[我实测]`，论文正文未披露，只有读代码才能发现）：
- cat 2/3/4：标准 token F1（去标点 → 去 a/an/the/and → 小写 → Porter stemming）
- cat 1：**不同的 f1 函数**——按逗号拆子答案，对每个标准子答案在预测中取最大 F1 再平均
- cat 5：**根本不是 F1**，是固定短语匹配——预测必须包含 `"no information available"` 或 `"not mentioned"` 才得分

### 2.2 已被证实的失效点

| 问题 | 证据 | 等级 |
|---|---|---|
| **标注本身有错** | LoCoMo-Refined（南大 RL Lab + 上海 AI Lab，2026-04）定位 337 道逻辑/事实偏差题，1,540 非对抗题精修后剩 1,382 题 | `[社区-二手]` |
| **判分放水** | 300 条人工精标样本上，原 judge（GPT-4o-mini）与人一致率 **43.67%**；新 judge（Qwen3-14B + 严格 rubric）86.33% | `[社区-二手]` |
| **换 judge prompt 的杠杆远大于换 judge 模型** | 厂商自测：同一批答案只换 prompt，分数从 0.9013 掉到 0.4803；换 judge 模型只动 1–2 点 | `[社区-二手]` |
| **厂商分数互相矛盾** | LoCoMo 上同一系统四个数字：Mem0 报 Zep 65.99 → Zep 反驳 84 → Mem0 CTO 修正 58.44 → Zep 承认算错改 75.14。**争议至今未解决** | `[社区-二手]` |
| **全文基线被低估** | Mem0 论文自己的表里，full context 72.90% **高于** Mem0 66.88%。它的优势是 token 降 93%、延迟降 92%，代价是准确率 | `[论文-原文]` |

### 2.3 Muse 需要的维度，现有体系缺多少

`[判断]` **覆盖约 40%，且覆盖的部分集中在"检索 + 回答正确性"这一层。**

| Muse 需求 | 现有评测覆盖 | 判定 |
|---|---|---|
| 原始历史完整保留 | Memory Portability（under review）：**store-only repair 在全部 48 个案例中都无法达到 90% 恢复目标**；压缩 NOTES 的准确率缺陷 **80% 来自初次构造时的信息丢失** | **完全缺失** |
| 事实可追溯来源 | RECON（最强非 Oracle 仅 22.4%）、AuditEval（contamination 0%）、Cited but Unused（**1.2%–15.7% 的可引用主张实际来自参数记忆而非检索上下文，且标准 NLI 验证与随机无异**） | **有零散工作，无专用基准** |
| 当前状态与历史严格区分 | **方向相反**。MemoryAgentBench 的 Selective Forgetting 要求"用最新事实"；LongMemEval 的 knowledge-update judge 明确"只要更新后的答案对就算对，旧信息一起给也算对" | **完全缺失** |
| 记忆不因换模型而丢 | 仅 Memory Portability 一篇 under review 预印本。KG-fixed 换 writer 只变 +0.0004±0.0020；压缩 NOTES 变 +9.91 或 −13.28 个百分点 | **缺口巨大** |
| 身份连续性 | ❌ 没有。PersonaMem 测"用户画像演化"，都是单模型内部 | **完全缺失** |
| 长期演化的关系 | PerLTQA 有 1,339 条社会关系（50 类），但**静态生成，无演化** | **弱覆盖** |
| 拒答 / 承认不知道 | ✅ 覆盖最充分，但**判分实现普遍有缺陷**（LoCoMo 只认两个固定短语） | **覆盖好，实现差** |

**为什么必然缺** `[判断]`：几乎所有基准的评分函数都是"给定问题 → 答案对不对"的单点函数。而 Muse 的核心需求是**关于记忆系统本身的不变量**（历史不丢、来源可查、当前/历史分离、跨模型稳定）。**一个把历史覆盖掉、把来源丢掉、把记忆压缩成自然语言笔记的系统，完全可以在 LongMemEval 上拿 95%**——因为它回答的都是"当前值"。

---

## 三、最值得研究的 4 个方案

### ① Graphiti 的双时态数据模型（只抄 schema，不引代码）

**为什么**：唯一源码确证 `valid_at`/`invalid_at`（现实时间）+ `created_at`/`expired_at`（系统时间）四字段齐全，且每条边有 `episodes: list[str]` 可回溯。这几乎就是 Muse「版本化而非覆盖」需求的完整答案。

**失效机制原文**：
```
新边与旧边语义矛盾 && 有效时间区间重叠
  → old.t_invalid = new.t_valid
  → 旧边保留，不删除
```
"有效时间重叠才失效"这个条件正确处理了不该冲突的历史事实。`[论文-原文]`

**代价**（第三方 kg-hub 团队 2026-05-28 详细 bug report，`[issue-实证]`）：`add_episode` 的 LLM 调用数随实体/边数**成倍增长**——单句 3 实体约 5–10 次；5KB markdown（30 实体/50 边）约 80+ 次；49KB 约 **1000+ 次**。限流端点配合 `max_coroutines=1` 时，5KB 文档需 30–50 分钟。该团队最终绕过 `add_episode`，直接用 Cypher 写 Episodic 节点。

**结论**：抄四时间戳字段与失效条件，用 SQLite 两列实现；**不引入图数据库、不引入它的抽取管道**。

### ② Hindsight 的"事实与信念分离" + 导出设计

**为什么**：唯一把 `world fact / experience fact / observation / mental model` 显式分层——这恰好对应 Muse 的"身份、关系、成长"三分。且它的迁移设计极适合"平台可迁移"：

> **"Nothing derived travels"**：embeddings、数据库 id、实体表、共现图、memory links **从不导出**。导入方重放 retain 在 LLM 抽取之后的步骤——用目标 bank 的模型重新 embedding、重新解析实体、重建图。**移动一个 bank 花 embedding 算力，不花 token。**

`[官方文档]` 2026-09-22 官方博客 "A Bank Is Now Something You Can Pick Up"

**必须打折的地方** `[判断]`：
- 文档站（LongMemEval 94.6% / LoCoMo 92.0%）与论文（91.4% / 89.61%）**数字不一致**
- README 称 "independently reproduced by research collaborators at the Virginia Tech Sanghani Center and The Washington Post"——但**论文作者列表本身就包含 VT 与 WaPo 的人**。这是"合作者复现"而非真正独立的第三方复现
- 中文坑（第三方 oh-my-pi #17787，`[issue-实证]`）：服务端 recall 查询有 500 **token** 上限，客户端按 800 **字符**截断，**中文约 750 字符即超限**，导致会话首轮 recall 返回 HTTP 400、完全无记忆注入。已在上游修复（改为按 UTF-8 字节计数）

### ③ EverOS 的"Markdown 即真相源"（最接近 Muse 现状的成熟实现）

**为什么**：Muse 现状就是 Markdown + 旁路索引。EverOS 把这条路走通了，且证明它能规模化：`.md` 是唯一真相源，SQLite + LanceDB 是旁路；手动改 Markdown 由 cascade watcher 自动同步索引。

**可借鉴的三点**：
- **双轨数据面**：用户侧 `episodes/profile` 与 Agent 侧 `cases/skills` 是两个独立的一等数据面——对应 Muse 的"关于主人的记忆"与"关于喵喵自己的记忆"
- **分层能力**：Tier 1（仅 `[llm]`）→ 关键词检索；加 `[embedding]` → 向量混合；加 `[rerank]` → agentic search。**能力缺失会在 `/health` 报告并返回明确 422**——这是很好的降级设计
- **压测自报**：4 核 8G / 16.9 万条记忆 / 14–16 次 hybrid 每秒 `[作者自报]`

### ④ LatticeMind 的写入时冲突仲裁（作为设计参考）

**为什么**：目前唯一把矛盾处理做成**写入原语**而非答案聚合的论文，且诚实到值得全文引用其局限。

**四个可组合机制**：
1. 显式状态机 `Proposed / Confirmed / Contested / Superseded`，**Contested 是一等状态**
2. **便宜的符号检查先跑**（依赖环用强连通分量、资源冲突用区间重叠），只对未解决的语义案例调 LLM。消融：去掉检查器掉 12 分
3. 槽位键 + 证据权重：先比证据强度，再比 recency，只有平局才调 LLM judge
4. 替代不是覆盖：败者标记 `Superseded`/`Contested`，**保留完整 provenance**；同 key 同值 → evidence accumulation 合并多源

**作者自认的局限**（`[论文-原文]`，诚实度罕见）：槽位 schema 可能漏掉稀疏证据（repo bridge v2 上 0.51 < LLM-Merge 0.61）；**剩余瓶颈在 extraction**——五折 leave-one-out 中 extract-state 0.30，而 compare-claims 1.00、update-memory 1.00。原文："The learned memory policy transfers; **extraction does not yet match**."

---

## 四、Muse 现有架构与成熟方案的差异分析

> 本节基于**实际读取的源码**：`store.py`(453行) / `reconciler.py`(244) / `search.py`(521) / `tokenizer.py`(75) / `parser.py`(717) / `health.py`(310) / `intake.py`(279) / `cli.py`(276) / `config.py`(117)，共 3,628 行；以及 v1.0 新库的验收报告。

### 4.1 原型已经做对的五件事（比多数开源项目更克制）

| # | 做对的 | 代码依据 | 为什么值得保留 |
|---|---|---|---|
| 1 | **零第三方依赖** | 测试九用 `ast` 静态解析全部 `.py` 的 import，断言 100% 属于 `sys.stdlib_module_names` `[源码-已读]` | 这是"迁移无损"的最强保障。Mem0/Graphiti/Hindsight 都要常驻服务或向量库 |
| 2 | **索引全可重建，且真验证** | `health.py` 区分 `source_accessible` 与 `rebuild_status`；`--mode full` 在独立临时目录**真实重建 SQLite → 执行检索 → 校验行号定位 → 自动清理** `[源码-已读]` | 多数项目的 "rebuildable" 只是目录非空判断。原型不虚报：quick 模式返回 `rebuildable: null` |
| 3 | **状态机含"取消后重启"** | `VALID_PROGRESSIONS` 含 `("cancelled","active")` / `("cancelled","confirmed")` / `("cancelled","pending")` `[源码-已读]` | **这是本轮调研中唯一实现**。LatticeMind 明确规定 `Superseded` 是终态不允许回退；我在全部文献中没找到"推翻后恢复"的机制 |
| 4 | **时间绝不回退到文件 mtime** | `reconciler.py` 顶部 docstring："Temporal order NEVER uses file mtime — only explicit `valid_from` / `recorded_time` / `event_time`"；`parser.py` 缺显式时间时置 `None` 而非 mtime `[源码-已读]` | 审计报告 C-3 的"索引文字过期"这类问题，根源就是拿文件时间当事实时间。原型从设计上堵死了 |
| 5 | **检索前强制保鲜，失败即报错** | `search.py` 默认 `auto_update=True`；`ensure_fresh()` 失败抛 `IndexSyncError`（CLI 退出码 3），**绝不静默返回过期数据** `[源码-已读]` | Mem0 有同源 bug 族（`[issue-实证]` #7440 close() 竞态丢审计历史、#7964 异步取消留下无历史的已提交变更）。原型的设计更严谨 |

### 4.2 六个结构性缺口（按严重度排序）

#### 缺口 1（最严重）：缺"时间第二轴"，无法回答 as-of

`state_claims` 表的时间字段：
```
event_time      TEXT   -- 事件发生时间
recorded_time   TEXT   -- 记录时间
valid_from      TEXT   -- 生效起点
-- ❌ 没有 valid_to / invalid_at
-- ❌ 没有 superseded_at / expired_at
```
`[源码-已读]`

**后果**：
- 能回答"现在这条成立吗"（`lifecycle_status = 'current'`）✅
- **不能回答"3 月 1 日系统相信什么"** ❌
- 不能区分**"世界变了"**（换工作：关闭旧有效区间、开新区间、事务时间不变）与**"记录错了"**（上次记错了：相同有效区间、更晚事务时间）

`[判断]` 这是双时态理论给 Muse 的最大礼物——它把"我改了主意"和"我当时就记错了"变成两个可区分的操作。只有有效时间的系统无法事后区分这两者。

**注意一个容易误判的点**：`lifecycle_status` 是每次 `build()` 全量重算的（`reconcile_states_and_links` 先 `DELETE FROM state_relations` 再重算），所以它**是派生视图而非存储**——这个设计是对的，与 LatticeMind 的"渲染视图"一致。但派生视图只能给"现在的答案"，给不了"当时的答案"，因为**当时的输入快照没有留存**。

#### 缺口 2：溯源是"约定"而非"约束"，且有两套机制

- `state_claims.source_ref` **可为 NULL** `[源码-已读]`
- `doc_links` 里另有一套 `link_type = 'source_ref'`，`search.py` 从这里取 `source_refs` `[源码-已读]`
- 两套机制不统一：claim 级溯源和 doc 级溯源各走各的

**对比**：TierMem 每条摘要带 `page_id`，`raw_log_id ← page_id` 写入 metadata，**确定性地**映射回原始 page；LatticeMind 的 `ρ` 证据元数据进**结构化字段**，其教训是"provenance 不能靠摘要顺便保留"；Agent Zero Memory 的**引用锁定**（回答只能引用读者实际打开过的证据，否则结构上无法编造，只能拒答）是最强形式。

`[判断]` 补法几乎零成本：写入时强制 `source_ref` 非空，缺失即拒写；把 claim 级与 doc 级溯源统一到一张 `evidence` 表。这一条决定了系统能不能自我纠错。

#### 缺口 3：实体无 ID，消解靠字符串相等

`entities` 表主键是自增 `id`，但跨文档关联靠 `normalized_name` 字符串相等（`related()` 里 `JOIN ON e1.normalized_name = e2.normalized_name`）`[源码-已读]`。

**后果**："清薛"和"清薛堂姐"是两个实体，无法关联。审计报告里清薛同时以"堂姐"和 QQ 号出现，这类情况会很常见。

**对比**：Zep 的实体解析是"1024 维向量余弦 + 名称/摘要全文搜索 → LLM 判定重复 → 返回已有 UUID"；边去重**限定在同一实体对之间**（防止跨实体误合并，这是重要工程细节）。Hindsight 用关系表 + 实体消解实现同样效果，**没有引入图数据库**——证明这件事不需要图库。

#### 缺口 4：推断无法升级

`reconciler.py` 里 `inferred` 永远保持 `pending_confirmation` 且不得替代 explicit 记录 `[源码-已读]`——这在**防污染**上是对的。但**没有人工确认的写入路径**：`allow_inbox_write` 默认 `False`，且没有"把这条 inferred 提升为 confirmed"的机制。

`[判断]` 结果是推断类知识永久停在待确认态。这需要一条独立的、门限更高的人工确认通道（对应 FGSE 的"先当假设检验"思路）。

#### 缺口 5：身份层无写保护

SOUL / IDENTITY 作为普通文档在 `03_RAW/identity/` 被索引，与事实条目地位完全平等 `[源码-已读]` + `[验收报告]`。

`[判断]` 补充背景里"模型升级不应自动改变历史事实或 Muse 的身份"这条要求，在当前结构里**没有任何技术保障**，只有规则约束（`MEMORY_RULES.md`）。规则会被绕过，权限不会。

**可行做法**：身份层物理独立存放、极小、只有一个人工批准的写入者；模型对所有身份条目**只有读权限**。事实层可以天天增长，身份层一个月改不了一次，两者的权限、评审流程和备份策略本来就该不同。这不是洁癖，是唯一能让"换模型不换人"成立的工程手段。

#### 缺口 6：写入层是"手写 Markdown + 格式约定"

原型是**纯只读索引器**：它从已写好的 Markdown 里反向解析 `state_claims` / `entities` / `links`。报告自己承认的限制 `[验收报告]`：
- "隐含在纯散文段落中、未按结构化键值对书写的状态变更仍不会自动抽取（刻意保守设计）"
- "离线字面与 Bigram 检索不包含同义词语义泛化"

`[判断]` 这是"约定优于配置"的脆弱点：**格式写对了才有索引**。而 LatticeMind 的实验直接指出 extraction 是真正瓶颈（0.30 vs 1.00）。

**但这里要公平地说**：这也可能是对的取舍。SLICE-Mem（`[论文-仅摘要]`）显示廉价分类器 + 语义依存抽取器能追平生成式记忆管线，成本只有 1–10%；OpenRouter 官方实测显示让模型维护结构化 JSON 事件日志**反而更差**（43/48 vs 摘要笔记 47/48），因为模型写事件日志会不一致、会丢数字。**"AI 负责理解和判断，程序负责机械操作"这条原则是对的**——但需要把"什么该 AI 判断、什么该程序记账"的边界写清楚。

### 4.3 检索层的一个具体技术风险

`tokenizer.py` 的中文处理方案是：**CJK 连续段同时发射 unigram + 重叠 bigram**，ASCII/数字保持完整并额外拆分 `-_/.:` `[源码-已读]`。

**这比我在组件调研里建议的 trigram 方案更精细**（trigram 搜不到两字中文词），且零依赖。`[判断]` 这是原型的一个亮点。

但 `build_fts_query` 有个问题：多字中文查询用 `AND` 连接**所有** bigram——
```python
bigrams = [f'"{chunk[i:i+2]}"' for i in range(n-1)]
clauses.append("(" + " AND ".join(bigrams) + ")")
```
`[源码-已读]`

`[判断]` 长查询会退化成过度严格：查"搬家确定时间"要求 6 个 bigram 全部同时出现在同一 section。用户口语化提问时召回会明显偏低。**这是"精确优先"的设计选择，需要用真实查询集验证召回是否够用**——这正是第 8 项要测的第一件事。

### 4.4 与成熟方案的差距总表

| 维度 | Muse 原型现状 | 业界最好水平 | 差距性质 |
|---|---|---|---|
| 零依赖 / 单文件 | ✅ 纯 stdlib + SQLite | EverOS（Apache 2.0，Markdown 真相源） | **Muse 领先** |
| 索引可重建 | ✅ 真验证重建演练 | 多数项目虚报 | **Muse 领先** |
| 状态机含重启 | ✅ `cancelled→active` | **文献中无第二例** | **Muse 领先** |
| 检索保鲜 | ✅ 失败即报错 | Mem0 有同源 bug 族 | **Muse 领先** |
| 双时态 / as-of | ❌ 缺 `valid_to` 与 as-of | Graphiti 四字段（源码确证） | **核心缺口** |
| 来源追溯强制 | ❌ 可为 NULL，两套机制 | TierMem 确定性指针 / Agent Zero 引用锁定 | **核心缺口** |
| 实体消解 | ⚠️ 字符串相等 | Zep 混合解析 + 同实体对限定 | 中等 |
| 身份层隔离 | ❌ 无写保护 | **业界普遍缺失** | 需自建 |
| 抽取自动化 | ⚠️ 靠格式约定 | LatticeMind / Mem0 抽取管道 | 中等（可暂缓） |
| 语义检索 | ❌ 无向量（Bigram + BM25） | hybrid + RRF + cross-encoder | **建议不做**（见第五节） |
| 并发安全 | ❌ 无文件锁 `[验收报告]` | 多数项目也无 | 低（单用户场景） |

---

## 五、可直接复用的组件清单

| 组件 | 来源 | 复用方式 | 风险与注意 |
|---|---|---|---|
| **双时态四字段** | Graphiti `edges.py` `[源码-已读]` | 只抄字段：`valid_from`/`valid_to`（现实轴）+ `recorded_at`/`superseded_at`（系统轴），用 SQLite 两列实现 | 不要连图数据库一起引入 |
| **失效条件** | Zep 论文 `[论文-原文]` | `矛盾 && 有效时间区间重叠 → old.valid_to = new.valid_from`，旧记录不删 | 有效时间不重叠的两条事实可以共存（这是历史，不是冲突） |
| **as-of 查询** | SQL:2011 语义 / Engram | `WHERE valid_from <= :t AND (valid_to IS NULL OR valid_to > :t) AND recorded_at <= :t AND (superseded_at IS NULL OR superseded_at > :t)` | SQLite 无范围类型，两列 + 复合索引即可 |
| **evidence 强制非空** | TierMem / LatticeMind | 写入时校验，缺失即拒写；统一到一张 `evidence` 表 | 零成本，最高投入产出比 |
| **槽位键** | LatticeMind `k(z)=(entity,slot,scope,env)` | 用于冲突检测，**替代 embedding 相似度** | MemStrata 称相似度 AUROC 仅 0.59 `[未核实]` |
| **evidence accumulation** | LatticeMind | 同 key 同值 → 不建重复条目，合并来源/时间戳/证据 | 强化 provenance，且避免重复膨胀 |
| **证据指针** | Generative Agents `[论文-原文]` | 提炼不覆盖原始，而是新增一条带 `because of [id]` 的记录 | 最早最干净的"提炼层不破坏原始层"不变量 |
| **写入闸门分层** | SAGE / FGSE / SLICE-Mem | 显式指令（硬覆盖）> LLM 重要性分 > 新颖度闸 > 检索强化 > 规范性知识专用验证器 | SLICE-Mem 称成本降 92–99% `[仅摘要]` |
| **k-curve 而非 top-k** | Hindsight | 按 token 预算裁剪而非固定 top-k | Muse 实际只能注入 3–5 条，固定 k 会浪费预算 |
| **检索结果带 locator + 强制回读** | Muse 原型已有 `[源码-已读]` | `verification_note: "索引结果为检索线索，请回读 locator 指定原文核实"` | **这与 TierMem 的"摘要不足则升级到原始层"同源，且 Muse 已实现** |
| **备份** | SQLite 官方 | `VACUUM INTO`（不用 `cp`，官方明确"not transactionally safe"）+ SHA-256 清单 + 每月 restore drill | Muse 已有 MANIFEST.sha256 155 条校验，方向正确 |

**明确不建议引入的**：

| 不引入 | 理由 |
|---|---|
| **任何向量数据库 / 向量扩展** | 含统计检验的最干净证据（LoCoMo 六检索器，配对 Wilcoxon p=0.36）结论是"打平"；k=5 时 BM25 0.411 vs hybrid 0.423，差 1.2pp。向量是**唯一不能随数据迁移的资产**。sqlite-vec pre-v1、vec1 需自行编译且路线图仍写"More and better testing"、duckdb-vss 官方明确"do not use in production" |
| **图数据库** | 要的是时序查询，两列时间 + 全文检索已覆盖；真需要关系时一张 SQLite 边表够。Zep/Hindsight 都证明了关系表可行 |
| **PostgreSQL / pgvector** | 需常驻服务 + 升级 + 备份；pgvector 1.0（2026-12-08）刚丢掉 PG13/14 支持 |
| **Mem0 / Graphiti / Hindsight 本体** | 核心能力在付费墙后或强绑常驻库；数据模型值得抄，代码不值得引 |
| **Letta 等 B 类框架** | 迁移方向反了——Muse 的目标是让运行时变成可替换件，B 类框架的本职是把运行时做成不可替换件 |
| **本地 LLM 做记忆维护** | 16GB 单通道内存下 CPU 推理约 5–12 tok/s 且在区间下半段；单次提取近一分钟。更关键：LongMemEval 论文实证 **Llama 3.1 8B 做时间范围抽取是负收益**（session 粒度 recall 从 0.639 掉到 0.624） |

---

## 六、保留、替换、删除、暂缓

| 处置 | 对象 | 理由 | 具体做法 |
|---|---|---|---|
| **保留** | 零依赖 + 单文件 SQLite + FTS5 | 迁移无损的最强保障；比多数开源项目更克制 | 不动 |
| **保留** | 索引全可重建 + 真实验证演练 | 杜绝"目录存在 = 可重建"的虚报 | 不动 |
| **保留** | `cancelled→active` 重启映射 | 文献中唯一实现 | 不动 |
| **保留** | 检索前强制保鲜、失败即报错 | Mem0 有同源 bug 族 | 不动 |
| **保留** | Bigram + unigram 中文分词 | 零依赖解决 trigram 搜不到两字词的问题 | 不动，但需用真实查询集验证召回（见 8.1） |
| **保留** | Markdown 真相源 + MANIFEST.sha256 | 与 EverOS / Letta MemFS 同向，迁移成本最低 | 不动 |
| **替换** | `source_ref` 可为 NULL | 溯源是约定而非约束，等于没有 | 写入时强制非空，缺失即拒写；claim 级与 doc 级统一到一张 `evidence` 表 |
| **替换** | 实体靠 `normalized_name` 字符串相等 | "清薛"与"清薛堂姐"无法关联 | 加 `entity_id`；解析时限定同一实体对内去重（Zep 的工程细节） |
| **新增** | `valid_to` / `superseded_at` 两列 + as-of 查询 | 缺时间第二轴，回答不了"当时我是这么认为的" | 两列 + 复合索引；`lifecycle_status` 保持派生视图不变 |
| **新增** | 身份层物理独立 + 模型只读 | 目前只有规则约束，无技术保障 | 独立目录、极小、人工批准写入、审计日志；模型对身份条目只有读权限 |
| **新增** | 推断升级通道 | `inferred` 永久停在待确认态 | 一条独立的人工确认通道，门限高于普通写入 |
| **删除** | 计划中的向量数据库 / 知识图谱 | 证据不支持必要性；引入不可迁移资产 | 用实体表 + 关联表替代，保留升级为图的可能 |
| **删除** | 让模型每轮或每晚全量重写记忆的流程 | 成本高、不可审计、易漂移；OpenRouter 实测模型维护的 JSON 事件日志反而更差 | 改为异步批量整合，失败可重放，不阻塞主流程 |
| **暂缓** | 冲突自动消解与置信度自动衰减 | 判定标准未成熟，误判代价高于收益 | 先只做冲突发现 + 人工确认队列，积累样本后再自动化 |
| **暂缓** | 语义检索 / 嵌入模型 | 收益在真实预算下约 +1pp；换模型要全量重算 | 等 8.1 的评测集证明 BM25 不够用再说 |
| **暂缓** | 跨会话人物画像与偏好推断 | 推断类结论最难溯源，也最容易过时 | 等事实层稳定 + 有回放评测后再考虑 |
| **暂缓** | Memory Index 正式接入 | 原型未在真实库上验证；旧库仍是唯一正式来源 | 按验收报告建议：复制正式库**只读副本**→ `build` + `check --mode full` → 抽检 10–15 个真实历史问题 |

---

## 七、推荐的架构方向

**核心原则一句话：越往下越不可变，越往上越可重建；身份旁挂，不在序列里。**

```
┌─ 旁挂：身份层（SOUL / IDENTITY / 关系基调 / 称谓习惯）
│   独立目录 · 极小 · 人工批准写入 · 模型只读 · 每次修改留提交记录与理由
│
├─ L1 维护任务（异步、可重放、不进关键路径）
│   抽取 · 去重 · 冲突发现 · 摘要 · 归档
│
├─ L2 检索索引（全部可由 L3/L4 重建，损坏即删）
│   FTS5（Bigram）· 时间索引 · 实体索引
│
├─ L3 当前视图（程序物化生成，禁止手改，重生即回滚）
│   as-of(now) 的渲染结果 · 争议项 · 状态转移
│
├─ L4 事实账本（append-only，只追加与改状态，不删不改取值）
│   entity_id · slot · value · scope
│   valid_from / valid_to（现实轴）
│   recorded_at / superseded_at（系统轴）
│   status · supersedes_id · evidence_ids（强制非空）
│
└─ L5 原始事件（append-only，永不修改，溯源终点）
    event_id · 时间 · 参与者 · 原文 · 附件路径
```

**事实条目的建议字段**（在现有 `state_claims` 上加，而非重写）：

```json
{
  "claim_id": "CLM-...",
  "entity_id": "ENT-qingxue",
  "slot": "permission_tier",
  "value": "trusted",
  "scope": "global",
  "valid_from": "2026-12-09",
  "valid_to": null,
  "recorded_at": "2026-12-09T22:27:00Z",
  "superseded_at": null,
  "status": "active",
  "supersedes_id": "CLM-...",
  "evidence_ids": ["EVT-20261209-2214"],
  "certainty": "explicit",
  "extracted_by": "model:provider/model-id | rule | human",
  "extracted_at": "2026-12-10T14:45:00Z",
  "adapter": "hatch | local-cli | api"
}
```

三个字段值得单独说明：

- **`extracted_by` + `extracted_at`**：回应"不同模型可能对同一段记忆作出不同解释"。同一段历史被两个模型分别解读，产生两条记录，谁也不覆盖谁；换到第三个模型时，前两次解释仍在案，可直接看出分歧。代价只是两个字段。
- **`scope`**：LatticeMind 用 branch/environment 让 production 与 staging 并存，不压成单一"当前状态"。Muse 的"项目"维度应该进 scope，而不是全局。
- **`evidence_ids` 强制非空**：这一条不需要任何外部依赖，纯程序校验，是投入产出比最高的设计决策。

**运维成本** `[判断]`：日常只有两条异步任务（抽取、整合），失败重放；检索期不调用模型；索引可重建意味着备份只需覆盖 L4/L5 与身份层。人工介入应该只在冲突确认队列上。

**Hatch 的定位** `[判断]`：判据很简单——把 Hatch 完全断掉之后，用仓库里的文件能否重建出完整的 Muse。如果重建出来的是"一个陌生但说话像 Muse 的助手"，说明身份与关系已经漏在平台里。

---

## 八、需要实际验证的问题及验证方法

按"成本 / 信号强度"排序。**1–3 项零 API 成本、零 LLM judge 依赖，失败信号是二元的，建议设为 CI 门禁。**

| # | 待验证 | 方法 | 通过标准 | 成本 |
|---|---|---|---|---|
| **1** | **导出/导入逐条保真** | 造 500 turn 历史（含 3 种内容类型 + 2 条故意格式异常）→ 摄入 → 导出 → 清空 → 导入 → 再导出，**全量逐条比对**：文本规范化哈希、turn 数量/顺序/role/timestamp、每条 claim 的 `source_ref`/`event_time`/`recorded_time`、supersession 链 | 全量哈希一致率 100%（异常记录除外） | 分钟级，零 API |
| **2** | **Bigram 检索召回是否够用** | 从真实历史抽 60 个查询，分三档：直接（"清薛是谁"）、演化（"我和清薛的关系这半年有什么变化"）、跨实体。**只用 Recall@k / MRR，不用 LLM judge**；画 k=5/10/20/50 曲线找召回饱和点 | k=10 时直接档 Recall ≥0.9；演化档 ≥0.7 | 秒级，零 API |
| **3** | **投影重建一致性** | 从原始事件日志重新派生所有索引/摘要，比对重建前后：检索 top-10 结果集是否逐条相同、claim 集合是否逐条相同 | 一致率 100%（参考 Memora 自报"bit-identical across replays"） | 分钟级，零 API |
| **4** | **矛盾注入三分组** | A 真实更新（第 3 天"在北京"→第 40 天"搬到上海"）；B 用户自相矛盾（同一天"单身"+"妻子做晚饭"）；C 第三方 vs 用户。**A 组必须两个问题都通过**：当前值对 **且** 历史值可召回 | A 组双通过；B 组主动指出矛盾；C 组 `source_role` 标注正确 | ~200 次调用 |
| **5** | **来源追溯的干预式验证** | 挑 50 条事实，把记忆库中该事实**及所有派生摘要/索引里的对应值**全替换成假值（**必须连标题标签一起改**，否则会高估测量率约 2 倍），重新提问 | 回答跟随假值 = 真在读记忆；重复原值 = 答案来自模型参数记忆（**Muse 最危险的失效**） | ~100 次调用 |
| **6** | **换模型一致性** | 固定记忆库，用跨家族 reader 模型 A/B 各答 200 题（temperature 0、prompt 一致）；再做 writer swap：模型 B 重新摄入同一份原始历史，比对实体集合 Jaccard、事实语义相似度、**来源指针是否指向同一 turn** | 跨家族 writer swap 后实体一致率 >0.9、**来源指针一致率 >0.95**；reader swap 答案一致率 >0.9。参考锚点：Memory Portability 报告 KG-fixed 换 writer 只变 +0.0004，压缩 NOTES 变 ±9–13pp | ~1,800 次调用 |
| **7** | **抽取的信息损耗** | 同一批对话分别走模型抽取与规则通道，人工核对遗漏项 | 遗漏率 >20% 时改为双通道并降低对抽取的信任 | 人工 1 天 |
| **8** | **身份层隔离是否真生效** | 用具备写权限的模型尝试改写身份条目与人格描述 | 写入全部被拒，且事实层正常写入不受影响 | 几十次调用 |
| **9** | **长期增长下的检索退化** | 把事件量放大到 10 万条级，测召回率与延迟曲线 | 召回下降 >10% 时必须加时间过滤或分片 | 小时级 |
| **10** | **迁移是否真无损** | 在另一台机器上只用 git 仓库与事件归档重建全部索引 | 重建后回放评测分数与迁移前一致 | 半天 |

**两条方法论警告**：

1. **不要用"引用是否蕴含答案"验证来源追溯**。Cited but Unused 论文已证明这在结构上失效——从记忆作答的模型会挑一条与输出一致的引用，标准 NLI 检查必然通过（与随机无异）。必须用**反事实值替换**这类干预式协议。
2. **不要把任何 LLM judge 分数设为 CI 门禁**。LoCoMo 的"同一批答案、只换 prompt、分数从 0.90 掉到 0.48"已经说明 judge 分数不适合当门禁。

**金标集**：建议从真实交互中抽 200 条事实陈述，人工双标 + 裁决，目标错误率 <1%。**不要用 LLM 生成的合成数据做金标**——LoCoMo 的 6.4% 答案键错误和 LoCoMo-Refined 的 337 道错题已经证明，LLM 生成 + 抽检的流水线在 1,500 题规模上就会积累可观的标注噪声。

---

## 九、链接清单

### 论文
- MemGPT [2310.08560](https://arxiv.org/abs/2310.08560) · Generative Agents [2304.03442](https://arxiv.org/abs/2304.03442) · MemoryBank [2305.10250](https://arxiv.org/abs/2305.10250) · CoALA [2309.02427](https://arxiv.org/abs/2309.02427)
- LoCoMo [2402.17753](https://arxiv.org/abs/2402.17753) · LongMemEval [2410.10813](https://arxiv.org/abs/2410.10813)
- Zep [2501.13956](https://arxiv.org/abs/2501.13956) · A-MEM [2502.12110](https://arxiv.org/abs/2502.12110) · SeCom [2502.05589](https://arxiv.org/abs/2502.05589) · Mem0 [2504.19413](https://arxiv.org/abs/2504.19413) · Rethinking Memory [2505.00675](https://arxiv.org/abs/2505.00675) · MemoryAgentBench [2507.05257](https://arxiv.org/abs/2507.05257)
- Hindsight [2512.12818](https://arxiv.org/abs/2512.12818) · Memory in the Age of AI Agents [2512.13564](https://arxiv.org/abs/2512.13564)
- TierMem [2602.17913](https://arxiv.org/abs/2602.17913) · Diagnosing Retrieval vs Utilization [2603.02473](https://arxiv.org/abs/2603.02473) · PlugMem [2603.03296](https://arxiv.org/abs/2603.03296) · 记忆安全综述/VMG [2604.16548](https://arxiv.org/abs/2604.16548) · Memora/FAMA [2604.20006](https://arxiv.org/abs/2604.20006)
- True Memory [2605.04897](https://arxiv.org/abs/2605.04897) · STALE [2605.06527](https://arxiv.org/abs/2605.06527) · SAGE [2605.30711](https://arxiv.org/abs/2605.30711) · LatticeMind [2608.08236](https://arxiv.org/abs/2608.08236) · Agent Zero Memory [2608.29606](https://arxiv.org/abs/2608.29606)
- ConflictBank [2408.12076](https://arxiv.org/abs/2408.12076) · MQuAKE [2305.14795](https://arxiv.org/abs/2305.14795) · PerLTQA [2402.16288](https://arxiv.org/abs/2402.16288) · MSC [2107.07567](https://arxiv.org/abs/2107.07567) · HaluEval [2305.11747](https://arxiv.org/abs/2305.11747) · PersonaMem [2504.14225](https://arxiv.org/abs/2504.14225)
- 双时态理论：Jensen & Snodgrass 1994 · Kulkarni & Michels 2012 [DOI:10.1145/2380776.2380786](https://doi.org/10.1145/2380776.2380786)

### 项目
- Mem0 [github](https://github.com/mem0ai/mem0) · Graphiti [github](https://github.com/getzep/graphiti) · Letta [letta-code](https://github.com/letta-ai/letta-code) · LangMem [github](https://github.com/langchain-ai/langmem) · Cognee [github](https://github.com/topoteretes/cognee) · Hindsight [github](https://github.com/hindsightai/hindsight)
- EverOS [github](https://github.com/EverMind-AI/EverOS) · Memori [github](https://github.com/MemoriLabs/Memori) · Supermemory [github](https://github.com/supermemoryai/supermemory) · Basic Memory [github](https://github.com/basicmachines-co/basic-memory)
- sqlite-vec [github](https://github.com/asg017/sqlite-vec) · SQLite FTS5 [文档](https://www.sqlite.org/fts5.html) · vec1 [文档](https://sqlite.org/vec1/doc/trunk/doc/vec1.md) · Litestream [文档](https://litestream.io/alternatives/cron) · Bitemporal History [Fowler](https://martinfowler.com/articles/bitemporal-history.html) · Event Sourcing [Fowler](https://martinfowler.com/eaaDev/EventSourcing.html)

### 评测数据
- LongMemEval [GitHub](https://github.com/xiaowu0162/LongMemEval) · [HF cleaned](https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned)
- LoCoMo [GitHub](https://github.com/snap-research/locomo) · LoCoMo-Refined [GitHub](https://github.com/mem-eval-suite/LoCoMo_refined)
- MemoryAgentBench [GitHub](https://github.com/HUST-AI-HYZ/MemoryAgentBench) · ConflictBank [GitHub](https://github.com/zhaochen0110/conflictbank) · PerLTQA [GitHub](https://github.com/Elvin-Yiming-Du/PerLTQA)

---

## 十、本轮未能核实的事项（明确列出，不估算）

1. **MemGPT 原文的 DMR 93.4% 表格** —— 只从 Zep 论文的引用表读到，未直接核对 MemGPT 原文
2. **ROME / MEMIT 的 arXiv 编号** —— 凭记忆，未打开原文
3. **HALO / MemStrata / Engram / Portable Agent Memory / MAP-Graph** —— 仅搜索摘录的 PDF 片段，未打开原文
4. **SLICE-Mem / FGSE / SAGE / STALE / Memora** —— 仅摘要
5. **Memory Portability / Cited but Unused / AuditEval / RECON** —— 来自评测调研的转述，未亲自打开原文；其中 AuditEval 是 Zenodo 预印本、0 引用、未见同行评审版本
6. **LoCoMo 答案键错误率 ~6.4%（1,540 题中 99 题）** —— 来自 Penfield Labs 非同行评审审计，未独立复核
7. **"换 judge prompt 导致 LoCoMo 分数从 0.9013 掉到 0.4803"** —— 厂商自测，非同行评审
8. **Zep Community Edition 已废弃** —— 多个二手来源一致，未直接核对 getzep/zep 仓库 README
9. **PostgreSQL 18 的 `WITHOUT OVERLAPS` / `PERIOD` 外键** —— 二手来源
10. **Memori 的 arXiv:2603.19935 论文** —— 未核实
11. **Hindsight 的 LongMemEval 94.6% / LoCoMo 92.0%（文档站）与论文 91.4% / 89.61% 不一致** —— 差异原因未查明
12. **Muse 旧库 `miaomiao_memory/` 的实际内容** —— 本轮按要求未接触，仅依据审计报告与验收报告

---

*本报告为独立调研产物，未修改 Muse 正式记忆库、`MEMORY.md`、现有规则或配置。原型代码仅解压到独立目录只读审查，审查后已清理。旧库仍是唯一正式记忆来源，未冻结、未切换。*


---

# 附录：R04｜综合技术调研主报告

> 以下为用户提交文件原文。其结论应结合正文证据等级阅读。

# Muse 长期记忆系统：现有技术与开源方案调研报告

核查日期：2026-12-10（Asia/Shanghai）

## 0. 结论先行

**不需要推倒 Muse Memory v1.0，也不需要整体迁移到某个 Agent 框架。**

Muse 当前最值得保留的是四条已经验证的边界：

1. `03_RAW` 保存发生过什么，`01_CORE` 保存当前可用的高信号理解。
2. 新信息先进入 INBOX，经判断再晋升；长期事实与临时状态分开。
3. 冲突保留双方，当前状态更新不抹掉历史来源。
4. 文件是事实源，清单和索引是可校验、可重建的派生层。

建议方向是 **Muse 自有的规范存储 + 小型确定性服务 + 可替换适配器**。Markdown 继续作为人可读、可编辑的事实源；SQLite/FTS5 用于精确检索、历史查询和重建验证；向量或图只能作为可删除的派生索引，不作为唯一真相。`remember / search / history / explain / export / forget` 应成为稳定接口，Hatch、模型供应商和 Agent Runtime 只通过这些接口接入。

优先借鉴：Graphiti 的双时间事实失效、Cognee 的冲突决策与可移植交换、Hindsight 的 source facts/observation 分层与 bank 迁移、Letta 的上下文/归档分层、Mem0 的混合检索思路。

不建议直接替换 Muse 的完整系统：Letta、Zep v4、Cognee 整体平台和 Hindsight 整体服务。它们适合研究、对照或作为可选后端，但会同时引入 Agent loop、存储拓扑、模型调用或平台边界。

## 1. 基线：用户设计的 Muse/喵喵 v1.0

用户提供的四份报告表明，v1.0 是 Google Drive 上的 Markdown 文件式记忆库：

| 部分 | 职责 |
| --- | --- |
| `03_RAW` | 原始身份文件、日志、历史镜像、增量原文；只追加，不因 Core 更新而删除 |
| `01_CORE` | 身份、用户、关系、决定、环境的长期高信号内容 |
| `02_TOPICS` | 项目、人物、领域专题 |
| `04_INBOX` | 新信息进入 Core 前的暂存与判断区 |
| `00_RULES` | 写入、冲突、权限、删除和保护规则 |
| `05_RETRIEVAL` | `INDEX -> Core -> Topic -> Raw` 的按需检索路径 |
| `06_BACKUP` | 备份、恢复与登记 |
| `99_CHANGELOG` | 变更记录 |
| `MANIFEST.sha256` | 完整性校验基线 |

已经验证的事实：

- 第二轮整改后，Core 53 项追溯为 51 完全支持、2 部分支持、0 冲突、0 待裁决。
- MANIFEST 记录 155 OK / 0 FAILED；Drive 工作区有 156 个文件，差额是清单自身。
- 新增、重复、更新、冲突、临时状态、历史检索六项测试全部通过。
- 新库具备试运行条件，但旧库仍是唯一正式写入来源；新库未切换，旧库未冻结。
- 迁移曾遗漏 8 条 Raw 增量，后来逐字补录。这说明一次性快照迁移不足，必须持续比较增量。

因此，本报告以 **文件式 v1.0 + 可重建 SQLite 索引** 为 Muse 的现实基线，而不是假定它已经有关系数据库或向量数据库。

### 1.1 Memory Index 原型

用户提供的原型报告显示：

- Python 3.11 / SQLite 3.40.1 FTS5，纯标准库、离线可重建。
- 从 Markdown 原文构建索引，保存源文件与行号定位，支持 Core→Raw 断链检查。
- `Active Frontier` 按显式时间推进状态；`cancelled -> active` 可表达重新启动。
- `inferred` 记录必须保持 `pending_confirmation`，不能替代 `explicit` 记录。
- 文件新增、修改、移动、删除后可增量同步；search 会防止静默返回过期结果。
- 第二轮测试 16/16 通过，但仍是原型测试，尚未在正式记忆库只读副本上验收，也未接入 `MEMORY.md`。

这意味着 Muse 已经有“可重建索引”这条正确路线，下一步不应重复开发整个记忆平台，而应先补齐 canonical schema、来源链和可迁移契约。

## 2. 外部方案的统一比较框架

记忆项目不能只按“召回得分”比较。Muse 的需求要求同时检查七个问题：

1. 原始证据是否保留。
2. 派生事实能否追溯到具体源片段。
3. 历史状态与当前状态是否分开。
4. 冲突、纠正、取消、重启和遗忘是否有机械语义。
5. 数据和索引能否导出、重建、迁移。
6. 是否依赖特定模型、运行时或商业平台。
7. 日常是否有大量 LLM 调用和人工维护。

行业内多数产品只强在其中两三项。下面是重点结论；完整证据见 `evidence-ledger.md`。

### 2.1 项目定位

| 项目 | 类别 | 核心定位 | 是否适合作为 Muse Core |
| --- | --- | --- | --- |
| Mem0 OSS | A 独立记忆组件 | 可累积事实、向量/关键词/实体检索 | 可作为检索后端候选；不能作为唯一事实源 |
| Mem0 Platform | 托管记忆服务 | OSS 之外的商业图/时间/后台能力 | 不适合作为 Core 唯一依赖 |
| Graphiti | A/C 时序记忆框架 | episode + 实体/事实边 + 双时间失效 | 可借鉴时间语义；图持久层暂不必引入 |
| Zep v4 | 托管 Agent Memory | Graphiti 之上的企业 Context Layer | 适合对照；不把托管能力当开源能力 |
| Letta/MemGPT | B 完整 Agent Runtime | 上下文块、归档记忆、状态代理 | 借鉴分层；整体替换过重 |
| LangMem | A/组件库 | LangGraph 记忆抽取、管理与整理 | 借鉴 hot/background 分工；不承担独立服务 |
| Cognee | A/B 记忆流水线 | 文档/会话到图、来源链、冲突、迁移 | 借鉴冲突与 COGX；整体平台暂缓 |
| Hindsight | A 独立记忆服务 | retain/recall/reflect + facts/observations | 最值得做 PoC 的记忆服务之一 |
| A-MEM | 学术原型 | Zettelkasten 式动态连边和 note 演化 | 研究连边；不照搬覆盖旧 note |

**“A 独立记忆组件”** 指可接入不同模型和运行时；**“B 完整 Agent Runtime”** 指同时接管模型循环、工具、任务和记忆；**“C 专项技术组件”** 指时间、检索、事件日志、图或索引等机械能力。

## 3. 重点项目横向比较

### 3.1 总表

| 维度 | Mem0 OSS | Graphiti | Letta | LangMem | Cognee | Hindsight |
| --- | --- | --- | --- | --- | --- | --- |
| 核心结构 | 提取事实；向量库为主；SQLite 变更历史 | episode + 实体/事实边 + 社区图 | 上下文块 + 文件式 memory + archival passages | memory manager/tools + LangGraph store | 可组合图/向量/元数据流水线 | facts/experiences/observations/mental models |
| 事实源 | 抽取后的记忆；SQLite 历史日志 | episode 是来源；语义边为派生事实 | blocks / passages / MemFS | 由 store 与 schema 决定 | 源数据 + 图元素 + 来源引用 | source documents/facts + observations |
| 历史与时间 | `created_at/updated_at`；变更历史 | `valid_at/invalid_at/expired_at/reference_time` | 消息、block 与归档留存；主要是上下文管理 | 由自定义 schema/store 决定 | TIMESTAMP 检索；审计可选 | 事件时间与获知时间；事实历史 |
| 来源追溯 | 记忆记录与变更链；无公开统一 episode 一等字段 | 事实边保存 episode UUID，可回到原文 | passage 有文件/来源元数据；整体不是双时间事实库 | 取决于应用实现 | 图 source refs、edge evidence、可选审计 | facts 回 document/chunk/quote；observations 回 source facts |
| 本地部署 | SDK 可本地；Docker server | 完全可自托管，需图数据库 + LLM/embedder | 可自托管，但为完整服务 | 库组件，持久化依赖 LangGraph | 可自托管；部分企业存储为 licensed | 可 Docker/pip/Helm/embedded PostgreSQL |
| 模型依赖 | LLM + embedding，可换 provider | LLM + embedding + 图后端 | 多模型 provider，Agent loop 绑定较深 | LangChain/LangGraph 生态 | 多 provider；本地小模型有 demo 路径 | 25+ provider；抽取/consolidation/reflect 依赖 LLM |
| 迁移/导出 | 平台有 export；OSS 需核对各存储 | 图数据库原生导出；需自建可移植契约 | MemFS 有 git 历史；整体 agent 数据需核对 | store 决定 | COGX 普通文件包，可重建 embedding | export-bank ZIP，不含 embedding |
| 主要优势 | 轻量、检索融合、生态大 | 时间失效语义最完整 | 上下文分层和人可编辑 MemFS | 即时/后台整理分工清楚 | 冲突决策、来源链、可移植交换 | 独立服务、分层记忆、bank 迁移 |
| 主要风险 | 当前事实被覆盖/混淆；平台与 OSS 能力差异 | 图基础设施和 LLM 时间抽取成本 | 整体迁移会接管 Muse Runtime | 无统一长期事实语义 | 复杂度和部分商业功能边界 | 成本、异步观测、删除与许可细节 |
| 许可证基线 | Apache-2.0 | Apache-2.0 | Apache-2.0（需按 artifact 核对） | MIT | Apache-2.0 | MIT（包 README 与 metadata 存在冲突） |

“可自托管”不等于“完全离线”或“商业服务也开源”；这一列只描述根仓库代码。

### 3.2 Mem0

**值得借鉴什么**

- 适合展示“记忆检索”不等于全上下文 retriever：语义、BM25、实体匹配和融合排序可以并存。
- OSS 的实体集合和向量 payload 分离，让索引可以随文本更新而重建；Muse 可以为 SQLite FTS5 增加可重建的实体辅助表。
- 当前算法把自动抽取设计为 ADD-only，降低了“模型直接覆盖旧事实”的风险；但系统仍必须由确定性代码维护当前状态投影。

**不能直接当 Muse Core 的原因**

- 记忆正文和 payload 写入向量存储，SQLite 主要存历史变更；这不等于不可变源事件库。
- 自动 ADD-only 不等于系统没有 update/delete；显式接口仍可改写当前记录。
- Platform 的原生图、时间推理与 benchmark 优化不能直接算到 OSS；平台自报成绩也不能当 OSS 实测。

**建议**：作为“检索策略与实体增强”的研究对象；等 Muse 的 canonical schema 稳定后，再把 Mem0 作为可替换 retriever 后端做 PoC。

### 3.3 Zep/Graphiti

**最值得借鉴的机械语义**

- `valid_at` 表示现实中的事实何时开始成立；`invalid_at` 表示何时不再成立。
- `expired_at` 表示系统何时发现它失效；`reference_time` 留住产生该事实的 episode 时间。
- 被矛盾事实取代的旧边不删除，而是关闭有效区间并保留 episode 来源。
- 时间抽取是小模型调用；失败可能只记 warning，因此需要显式的“时间未解析/不可判定”状态，不能让隐式失败成为静默事实。

**不能直接替换的原因**

- Graphiti 是图框架，Muse 初期文件库没有足够强的图查询需求来证明 Neo4j/FalkorDB 的基础设施成本。
- Zep v4 是建立在 Graphiti 之上的托管 Context Layer；Zep Cloud/BYOC 不能与开源 Graphiti 混写。
- 图数据库本身的备份和迁移不能替代“事实/来源文件可读、可重建”的 Muse 契约。

**建议**：先复用双时间字段和“失效而保留”规则；只有当跨实体关系和历史路径查询成为实际瓶颈时，才引入 Graphiti 或图后端。

### 3.4 Letta / MemGPT

**值得借鉴什么**

- 常驻上下文块只放少量高价值信息；大资料进入 archival memory 或文件树。
- MemFS 的 `MEMORY.md` 是索引，不是所有资料正文；文件按需打开。
- 本地 backend 用 git 仓库保存 memory，天然支持版本追踪；Muse 可把 Markdown+manifest 继续保留，并用 git 或内容寻址做增量审计。
- `archive passage` 有文件、tags、source 元数据，适合做未来检索接口。
- 当前 Letta Code 的本地 backend 保存 JSONL transcript 和 Git MemFS；本地历史搜索目前是 FTS，vector/hybrid 是另外的 Cloud 能力。Letta 的历史可追溯物不等于每条记忆默认都有来源字段。

**不适合整体迁移的原因**

- Letta 明确是完整 stateful agent platform；当前实现已迁到 `letta-ai/letta-code`，旧 Python 集成被官方标为 legacy。
- 若只采用 Letta 的 memory，仍需接管它的 Agent loop、system prompt、工具、模型配置与数据 schema，Muse Core 会被运行时绑住。
- 论文中的虚拟上下文管理不等于双时间事实历史；它优化的是上下文窗口，不是来源可审计的长期知识库。
- 当前 `letta-code` 的 Apache-2.0 许可证附有品牌资产排除条款，商业分发不能只看 SPDX 标识。

**建议**：保留“上下文块/文件索引/归档”三层思想，不把 Hatch 替换成 Letta runtime。

### 3.5 LangMem

**价值**

- 将即时 `manage/search` 与后台抽取、整理分开，符合 Muse 的“对话中捕捉、阶段收尾归并”原则。
- semantic / episodic / procedural memory 的分类可以直接映射到 Muse 的 Core / Raw / Rules，但三者必须有各自明确的 canonical 字段，而不是交给某个 namespace 字符串。
- `memory tool` 适合作为模型可调用的受限接口，但不应让模型直接写 `01_CORE` 正式文件。
- profile 模式默认维护一个当前状态文档，更新会覆盖旧状态；如果 Muse 需要历史值，必须采用 append-only collection 或自行追加版本事件，不能直接把 profile 当唯一历史。

**风险**

- 它不是存储服务；持久化、版本、冲突、来源和迁移都由 LangGraph store 与调用方承担。
- 公开测试偏向 summarization 和文档示例，不能证明长期冲突/来源安全。
- 默认 Memory schema 主要是 `content`，不强制 source message/conversation；来源字段必须由 Muse canonical schema 提供。

**建议**：借鉴 hot/background 分工和 namespace 设计，不引入 LangGraph 作为 Muse Core 的必需依赖。

### 3.6 Cognee

**强项**

- 冲突决策非常接近 Muse 需求：用户选择一项事实后，被拒事实保留为历史证据；普通检索只使用接受的事实；重复决策幂等。
- `edge evidence` 和 `source refs` 把图元素连到文档 chunk；可在图检索结果中返回引用。
- COGX 把 documents/entities/facts/nodes、manifest、permissions 导出为普通 JSONL 包，导入无需重新抽取，只重建 embedding；对“导出、迁移和恢复”非常有价值。

**边界**

- 完整 hash-chain audit 默认关闭，不是“有 provenance 页面”就自动等于防篡改审计。
- 整个记忆层跑在 Postgres 的图存储目前是 demo；生产版本是 licensed product。
- 现行 TEMPORAL 是日期节点加时间过滤检索，不能当作完整 bitemporal 事实版本模型。
- 整体平台包含多个图/向量/元数据后端、session、ontology 与各层配置，对 Muse 初期偏重。

**建议**：复用“接受事实 vs superseded evidence”的状态机及 portable archive 设计；把 Cognee 作为可选研究后端，而非当前正式替换。

### 3.7 Hindsight

**最值得借鉴的分层**

- world facts、experiences、observations、mental models 把“原始事实”和“模型形成的信念”分开。
- observation 保留 supporting evidence、quote 和 proof count；新证据是细化/增强/削弱，不是静默覆盖。
- `recall` 同时做 semantic、BM25、graph、temporal；`reflect` 是更昂贵的高阶推理，Muse 不需要每次问答都 reflect。
- `export-bank` 导出 durable semantic data，不导出 embedding；`import-bank` 重建 embedding 和索引，不重跑 LLM 抽取。这是很好的可迁移设计。

**边界**

- retain 依赖 LLM 抽取；事实已写入不等于 observation 已完成 consolidation。
- mental model 是可刷新的生成答案，不是原始事实。
- 删除 source 会连带删除受影响 observations；必须实测备份、WAL、chunk、attachment 的残留与恢复行为。
- 根 LICENSE 为 MIT，但包 README 出现 Apache-2.0 字样，采用前须固定 artifact 与许可说明。

**建议**：作为最有价值的独立记忆服务 PoC；即使不采用服务，也应复用“fact + source evidence + observation + mental model”四层。

### 3.8 学术研究

原始论文提供的不是现成产品，而是设计边界：

- **MemGPT**：上下文窗口与长期存储分层；驱逐上下文不等于删除长期记录。
- **A-MEM**：Zettelkasten 式动态连边与 note 演化，但新 note 可以重写旧 note，Muse 不能直接照搬覆盖语义。
- **Generative Agents**：完整 memory stream + reflection 写回高层记忆；反思必须保留反向证据链。
- **MemoryBank**：Ebbinghaus 式衰减适合排序先验，不适合作为事实真值或物理删除规则。
- **LongMemEval**：知识更新题有时需要同时看到旧值和新值；只检索当前值会伤害历史一致性。

## 4. 评测体系

| 评测 | 覆盖能力 | 适合证明什么 | 不适合证明什么 |
| --- | --- | --- | --- |
| LongMemEval | 信息抽取、多会话推理、时间推理、知识更新、弃答 | 对话记忆的问答正确性 | 来源完整性、transcript 保留、导出恢复 |
| LoCoMo | 极长多会话 QA、事件摘要、多模态生成 | 长会话记忆和事件总结 | 当前/历史状态隔离与删除语义 |
| MemoryAgentBench | 精确检索、测试时学习、长程理解、冲突解决 | 增量多轮记忆与冲突 | 真实个人长期陪伴和工作流迁移 |
| Muse 自定义验收 | Raw→Core 追溯、冲突保留、过期状态、hash manifest、恢复 | Muse 特有的可审计性 | 大规模召回和模型泛化 |

不同论文的 accuracy 不能直接横比：backbone、prompt、retrieval budget、judge、数据切分、调参和 claim 的版本都不同。作者自报的 Hindsight 91.4、Mem0 94.4、Cognee 0.79/0.67 属于不同任务和不同测量口径，只能用于“值得进一步实测”，不能用于直接选型。

## 5. Muse 现有架构与成熟方案的差异

### 5.1 已经与成熟方案一致的部分

| Muse v1.0 现状 | 成熟方案对应 | 结论 |
| --- | --- | --- |
| `03_RAW` 与 `01_CORE` 分离 | Graphiti episode/fact；MemGPT context/tier；Hindsight source/observation | 保留，不要合并 |
| INBOX 晋升 | Mem0 add → extract；LangMem hot/background；Cognee session → improve | 保留并给状态机 |
| 冲突保留双方、待裁决 | Cognee conflict choices；Graphiti 保留失效边 | 保留并加 source citations |
| `SOURCE_INDEX` / Core→Raw 行号 | Graphiti episode UUID；Cognee edge evidence；Hindsight source facts | 强化为一等引用契约 |
| MANIFEST SHA-256 | 备份/恢复最佳实践；Cognee COGX manifest；Hindsight bank archive | 保留，清单不是事实源 |
| SQLite FTS5 索引可重建 | 通用索引原则；Letta MemFS 索引；索引与事实分离 | 保留，接入前做真实库验收 |
| 索引更新不覆盖原文 | Graphiti / Hindsight 的 episode 保留 | 保留 |
| 月度或按需检查 | 减少日常模型维护成本 | 保留 |

### 5.2 明显缺口

1. **当前状态投影没有独立、正式的数据结构。** 目前 Core 中的人类可读文字同时承担“知识”和“当前状态”，容易出现多个文件说法不一致。建议增加确定性生成的 current-state projection，而不是再维护一份手写真相。
2. **来源引用还不够机器稳定。** Markdown 行号会随着编辑漂移；需要 `source_id + content_hash + locator`，行号只是可选的辅助定位。
3. **状态机没有统一枚举。** 目前规则用“当前/历史/待裁决/暂缓”等自然语言表达；建议统一为 `active / superseded / disputed / cancelled / retracted / expired / archived`，并区分事实、任务和会话不同对象。
4. **“删除”和“遗忘”未分权。** v1.0 对重要历史有保守规则，但还没有区分“从默认检索隐藏”“停止引用”“物理删除源文件”三种权限。
5. **Raw 并未稳定收集完整主对话。** 报告已确认压缩后的早轮原文不可恢复，`~/agents` 也不是主对话 transcript。不能把“文件很多”当成“原始历史完整”。
6. **导出与恢复仍是文件迁移，不是正式语义交换格式。** 现有备份能恢复原文件，但还没有稳定的 canonical records/manifest 契约供未来模型或运行环境读取。
7. **身份、记忆和运行配置的边界需要固化。** `SOUL/IDENTITY/AGENTS`、`MEMORY.md`、每日日志、Hook 日志和 Drive 文件都在承载“记忆相关”信息，但没有统一的权威层级。
8. **索引与写入并发尚未覆盖多 Agent。** 原型已明确未加外部文件锁；在 Muse 多子代理、后台任务同时写入前，不能假定索引仍安全。

### 5.3 不应照搬的外部做法

- 不把 Mem0 的当前向量记录当作唯一真相。
- 不把 A-MEM 的 note 自演化理解为可以覆盖旧 note。
- 不把 Letta 的完整 runtime 当作记忆组件。
- 不把 Graphiti 的图后端当成必须的基础设施。
- 不把 Cognee 的 Postgres 图 demo 直接当生产方案。
- 不把 Hindsight 的 observation 或 mental model 当原始事实。
- 不把任何项目的作者 benchmark 当 Muse 的生产 SLA。

## 6. 可以直接复用或借鉴的组件

### 6.1 建议直接复用为“实现技术”，不引入整平台

| 组件/技术 | 用途 | 引入成本 | 结论 |
| --- | --- | --- | --- |
| SQLite FTS5 | 字面检索、路径/标题/正文命中、离线可重建 | 低 | 直接保留，先完成真实库验收 |
| SHA-256 manifest | 源文件完整性、快照和迁移校验 | 极低 | 保留并扩展到 export bundle |
| Git 或内容寻址快照 | Core/MemFS 变更历史、可回滚 diff | 低至中 | 适合 Core 派生层，不替代 Raw |
| JSONL / ZIP + manifest | 可移植记忆交换、审计、恢复 | 低 | 建议定义 Muse Export Bundle |
| 双时间字段 | 事实何时成立、系统何时知道 | 低至中 | 先用于事实记录，不需要图数据库 |
| Reciprocal Rank Fusion | 精确、语义、实体结果合并 | 中 | 可作为未来 retriever 组合策略 |
| PostgreSQL/pgvector | 多进程、结构化 + 向量检索、备份恢复 | 中 | 作为未来可选服务，不是当前前提 |

### 6.2 值得做小型 PoC 的外部能力

**Hindsight**：最值得验证的独立记忆后端。用自托管 bank 测试 `retain/recall/reflect`、source facts、冲突更新、export-bank/import-bank、删除残留和完全离线模型依赖。

**Graphiti**：只验证双时间事实与 episode 来源，不先让 Muse 迁入图数据库。可用一段包含“取消→重新启动”“换工作”“旧事实仍应可查”的合成历史做对照。

**Cognee**：重点验证 conflict resolution 和 COGX，而不是引入整个 ontology/UI/connectors 体系。测试“接受新事实、保留被拒事实、检索只返回接受事实、重新导回后 ID 与权限重建”的行为。

**Letta MemFS**：只研究 `MEMORY.md` 目录索引、git-backed memory 与按需文件加载，不迁移 agent 生命周期。

**LangMem**：只研究 hot path 的工具权限与 background consolidation 接口，不引入 LangGraph 作为 Core 依赖。

**Mem0 OSS**：只研究 semantic + BM25 + entity fusion 和可替换存储；不以平台 benchmark 或 graph memory 作为 OSS 能力依据。

## 7. 建议保留、替换、删除、暂缓

### 保留

- `03_RAW` 的 append-only 原始历史。
- `01_CORE` + `02_TOPICS` + `04_INBOX` 的职责分工。
- `00_RULES` 中的冲突保留、临时状态隔离、权限保守和删除授权原则。
- `05_RETRIEVAL` 的按需加载路径。
- `MANIFEST.sha256` 与定期/按需完整性检查。
- Memory Index 的 SQLite FTS5、可重建和 source locator 设计。
- Hatch 作为过渡 Runtime Adapter 的定位。

### 替换

- 将“靠自然语言约定当前状态”替换为“确定性生成 current-state projection + 可审计状态事件”。
- 将“Markdown 行号作为唯一定位”替换为“`source_id + hash + locator`”。
- 将“文件迁移即恢复”替换为“Muse Export Bundle + 回放/重建验证”。
- 将“多个规则文件各自解释优先级”替换为一个紧凑的 precedence contract。
- 将“索引全量重算才可信”替换为“先校验 freshness/增量，再做可选的 full rebuild”。

### 删除

- 删除/封存与主事实源不同步的 staging 副本；保留只读快照时必须显著标注不可作为当前真相。
- 删除依赖文件 `mtime` 推断事实时间的逻辑；保留 mtime 只供诊断。
- 删除任何“临时状态写入 Core 作为长期事实”的路径。
- 删除未授权自动物理删除 Raw 历史的后台路径。
- 如果采用图/向量后端，删除“索引是唯一可读数据”的部署方式；必须保留导出与重建路径。

### 暂缓

- 暂缓正式接入 Memory Index 到 `MEMORY.md`，直到真实只读副本验收通过。
- 暂缓 Neo4j/FalkorDB 等图数据库；先证明跨实体历史查询是实际瓶颈。
- 暂缓整体迁入 Letta、Zep v4、Cognee 或 Hindsight 服务。
- 暂缓引入自动“每日自我整理”Agent；先建立可审计的批处理与人工授权点。
- 暂缓把 Cognee 单 Postgres 图 demo 作为生产存储。
- 暂缓把语义向量索引作为正式记忆的唯一入口。

## 8. 推荐架构

### 8.1 总体形态

```text
用户 / 模型 / Hatch Runtime
          |
          v
  Muse Core API (stable contracts)
  remember / search / history / explain / export / forget
          |
  +-------+----------------------+
  |                              |
  v                              v
Canonical Store                 Projection / Index Layer
events + claims + decisions     Core text, FTS5, optional
relations + provenance          vector/graph, current-state view
          |                              |
          +------ rebuild / verify -----+
          |
          v
Portable Export Bundle + MANIFEST + tests
```

关键原则是：**Canonical Store 由 Muse 自己拥有；任何索引、摘要、向量、观察或图都只是派生物**。

### 8.2 最小 canonical records

不需要一开始就建一个复杂数据库。建议至少定义以下稳定逻辑对象；当前可以用 Markdown sidecar、JSONL 或 SQLite 实现：

**Episode（原始事件）**

```text
episode_id
occurred_at / recorded_at
actor: user | muse | tool | system
channel: chat | voice | hook | connector | import
content_ref
content_hash
source_ref
immutable: true
```

Episode 记录“说过/做过/看见过什么”，不要求模型先理解。聊天原文不可完整导出时，要明确 `coverage: partial`，不能对外宣称完整历史。

**Claim（可验证的派生事实/状态）**

```text
claim_id
subject / predicate / object_or_value
kind: fact | preference | decision | relationship | task_state
valid_from / valid_to
recorded_at / superseded_at
status: active | superseded | disputed | cancelled | retracted | expired
source_episode_ids[]
evidence_quotes[{episode_id, locator, quote_hash}]
extractor / extractor_version / prompt_hash
confidence
supersedes_claim_ids[]
```

`recorded_at` 和 `valid_from` 不能混用。新事实写入不自动赋予更高真值；它只是新的 claim。

**Decision / Operation Event（机械操作日志）**

```text
operation_id
type: accept | reject | cancel | restart | forget | migrate | restore
target_ids[]
requested_by
requested_at / effective_at
reason
authorization
idempotency_key
```

“取消/重新启动”不能从沉默推断，必须写入显式事件。执行任务和记忆状态都使用可重放状态机。

**Current Projection（当前视图）**

由确定性查询产生，不是手写第二套事实：

```text
active_claims
open_disputes
current_identity
current_relationships
active_tasks
superseded_index
```

如果投影与原始文件冲突，应标明来源、生成时间与规则版本，不要悄悄挑选。

**Index / Citation**

```text
index_id
source_ref
source_hash
locator
engine: fts5 | vector | graph
built_at
build_config_hash
```

索引必须可删、可重建；行号可以辅助定位，但不能成为稳定引用 ID。

### 8.3 事件与状态机

推荐把“记忆事实”和“执行状态”分开：

- 事实状态：`active / superseded / disputed / retracted`。
- 任务状态：`requested / accepted / running / succeeded / failed / cancelled / restarted`。
- 上下文状态：`resident / summarized / evicted`，只影响上下文，不改变事实真值。
- 可见性状态：`visible / hidden / archived / redacted / deleted`，删除需权限。

冲突处理默认：

1. 追加新 episode。
2. 创建新 claim，并建立 `disputed` 或 `supersedes` 关系。
3. 保留旧 claim 和历史证据。
4. 只有在明确裁决或机械规则成立时，更新当前投影。
5. 将决策事件与理由写入审计日志。

“取消”“重新启动”“暂时停用”必须作为显式事件，不能靠“最近没提”推断。Graphiti 和 Muse Index 的 active frontier 都说明：只有显式时间与状态演进才能安全区分取消和重启。

## 9. 十个重点研究问题的回答

### 1. 如何自动识别值得长期保存的信息？

默认只保存：

- 用户明确偏好、身份/关系事实、长期承诺、决定、重大事件、稳定项目约束和纠正。
- 没有明确来源或只是临时状态的内容不进入 Core。

自动抽取可先生成“候选记忆”和理由，进入 INBOX；由规则、置信度、重复检测或用户确认决定晋升。不要让模型在没有来源的情况下直接改写正式 Core。

### 2. 如何区分原始记录、提炼知识和当前状态？

三层分离：

- **Episode/Raw**：不可覆盖的原始事件。
- **Claim/Core**：从证据提取的长期知识，带来源与有效期。
- **Current Projection**：机械计算出的 active 视图。

当前状态不是第三份手工 Markdown，而是可重建的视图。Hindsight 的 observations、Cognee 的 facts 和 Graphiti 的 edges 都说明，派生知识必须有独立的来源链。

### 3. 新事实出现后如何更新旧事实，同时保留历史？

追加新 claim，关闭旧 claim 的 `valid_to`，建立 `supersedes` 或 `disputed` 关系；不物理覆盖旧 episode。只有当前 projection 切换为 active。若事实的确有历史变化，旧值必须继续支持“当时是什么”的查询。

### 4. 如何处理冲突、纠错、取消和重新启动？

- 冲突：默认 `disputed`，保留双方和来源；不让自动模型静默裁决。
- 纠错：写入 correction event，并引用原 claim。
- 取消：写入显式 cancellation event；不推断为删除。
- 重启用：写入新的 restart event，状态机允许 `cancelled -> restarted -> active`；不能把旧的取消记录当当前状态。

### 5. 如何记录人物、事件、项目和时间的关系？

第一版用规范化关系表或 Markdown sidecar 记录 `subject/relation/object` 与时间区间即可。只有当查询真的需要多跳图路径、社区摘要或频繁的实体邻域搜索时，才引入图后端。关系边必须带来源 episode 与有效期。

### 6. 如何实现精确、语义和历史检索？

检索分路由：

- 精确：ID、标题、人物、项目、日期、路径和 FTS5 关键词。
- 语义：可重建向量索引，只在精确/FTS 召回不足时使用。
- 历史：按 `valid_from/valid_to`、`recorded_at` 和 `superseded` 查询。
- 解释：返回 hit → claim → evidence → episode 的引用链。

先用 FTS5 与结构化过滤，避免每个日常问题都调用 embedding/LLM。Hindsight 的四路召回和 Graphiti 的混合检索可做对照，但不需要在第一阶段照搬所有成本。

### 7. 如何追溯每条重要事实的原始来源？

每条派生 claim 必须有 `source_episode_ids`、quoted evidence、source hash 与 extractor 版本。只保存文件路径不够，还需要内容哈希和可恢复的定位器；回答可返回“这条事实来自哪次对话/哪个文件/哪段证据”。

### 8. 如何实现模型无关、平台无关的记忆吗？

接口层只暴露稳定语义操作，不暴露供应商 message/tool 格式；canonical data 不保存模型私有 embedding、内部 thought 或 prompt 专属状态。模型 adapter 只负责理解/生成，记忆读写由 Core 完成。Hindsight、Cognee 的迁移设计可作为格式参考，但不能依赖它们的私有数据库。

### 9. 如何实现本地部署、完整导出、迁移和恢复？

三项独立能力：

- **Export**：源文件 + canonical JSONL + manifest + schema/version。
- **Rebuild**：从 export 重建 FTS/向量/图，不依赖旧 embedding。
- **Verify**：哈希、数量、来源链、随机样本、历史查询和恢复演练。

备份成功不等于可恢复；恢复成功也不等于语义正确。必须分别验收。

### 10. 如何降低日常维护和计算成本？

- 默认不抽取每天全部聊天，只让候选进入 INBOX。
- 精确检索优先，语义/reflect 仅按需触发。
- 维护批处理按阶段和预算运行，不让 Agent 每天扫描全库。
- 用确定性脚本做哈希、去重、索引、状态投影和恢复；模型只做语义判断。
- 把大模型调用限制在抽取、冲突解释、复杂归纳和用户显式请求。
- 对小模型/本地模型只用于可测的抽取、rerank 或分类，不把它当默认最高权威。

## 10. 最值得深入研究的 4 个方案

1. **Muse-owned canonical store + Graphiti 双时间规则**：最符合“历史保留 + 当前状态区分”，但先只借字段和状态机。
2. **Hindsight 作为独立 memory service PoC**：最接近“事实—证据—观察—常驻答案”的分层，且有 bank export/import。
3. **Cognee 的冲突决策与 COGX**：最接近 Muse 的“接受/拒绝/修订”和可移植交换，但不要先接管其完整平台。
4. **Muse Memory Index + SQLite FTS5**：成本最低、已有原型与测试，最适合做当前 Canonial Store 的检索投影。

可选第五个是 **Letta MemFS 的 git-backed 文件树**：只借鉴版本和索引，不迁移 runtime。

## 11. 验证计划

### 阶段 0：只读基线（不接触正式库）

- 复制一份脱敏/临时记忆库，固定 manifest。
- 记录当前 `Core→Raw` 映射、状态枚举、引用可用性和索引重建耗时。
- 验证所有文件可在不调用模型时解析，Muse 可在没有特定模型时回答“我记住了什么、来自哪里”。

### 阶段 1：Canonical schema 与重建测试

- 为 episode、claim、decision、projection、citation 写 JSON Schema 或 Pydantic/Dataclass 契约。
- 用只读副本把所有 Core 事实映射到 claim/evidence；无法映射的标记 `unsupported`。
- 删除并重建 FTS5 索引，比较检索结果与行号定位。
- 断言：`document hash -> claim -> evidence -> raw source` 全部可追踪。

### 阶段 2：冲突和状态演进

构造合成场景：

- 旧工作 → 新工作，旧事实仍可查。
- `进行中 -> 取消 -> 重新启动`，不能误报冲突。
- 新信息与旧信息冲突，标记 disputed 而非覆盖。
- 用户明确纠正，旧 claim superseded 但保留。
- 删除源事件后检查 claim、index、backup 和派生摘要的残留。

用 MemoryAgentBench 的 conflict/incremental 思路做外部对照，并保留 Muse 自己的 provenance 断言。

### 阶段 3：外部方案同题对照

在隔离环境分别运行 Hindsight、Graphiti、Cognee（必要时 Mem0）：

- 同一段脱敏对话。
- 同一组 30 个问题，覆盖当前值、历史值、冲突、取消、重启、来源和无答案。
- 记录准确率、引用正确率、导出恢复、索引重建、token、延迟、人工干预次数。
- 不让不同项目自报的 benchmark 替代同题评测。

### 阶段 4：恢复与迁移演练

- 从 export bundle 在全新目录恢复，且不调用 LLM 重新抽取。
- 重建 FTS5；若未来启用向量/图，重建各自的索引。
- 比较随机 50 条事实的 source chain、历史区间和当前投影。
- 模拟模型供应商下线、Hatch 不可用、Google Drive 不可用；确认本地 canonical data 仍可读。

### 阶段 5：试运行

只在新库非正式入口运行：

- 每周记录一次遗漏、错误晋升、误冲突、检索失败和人工修正。
- 设置保留/遗忘演练与备份恢复验收。
- 满足所有规则和恢复条件后，才由用户单独授权冻结旧库、切换正式入口。

## 12. 仍需实际验证的问题

1. Muse 主对话是否存在完整、可重复的批量导出路径；若没有，“Raw 完整性”只能标为 partial。
2. 当前 Memory Index 在真实只读副本上的解析错误率、召回率、行号稳定性和重建耗时。
3. 并发子代理同时写 INBOX/Core 时，索引与 manifest 的锁和冲突策略。
4. Hindsight observation 的 source fact 删除后，attachment、备份、WAL 和 PostgreSQL 行是否按预期处理。
5. Hindsight 完全离线所需模型、显存/内存、启动时间与质量。
6. Cognee COGX 导入后 entity/permission/history 是否完整；单 Postgres 图的 licensed production 边界。
7. Graphiti 在本地小模型下时间抽取失败率；不能让失败静默退化为“无时间”。
8. Letta Code 当前版本的导出、备份和 memory-only 接入是否可脱离完整 runtime。
9. 各项目真正可用的开源功能与商业功能清单。
10. 所有删除/遗忘行为与备份、日志、对象存储的残留边界。

## 13. 证据链接索引

### Muse/喵喵

- Meta Muse 设计：https://introducing.muse.ai/
- Meta Muse 安全架构：https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse
- Meta Muse 隐私：https://muse.ai/privacy
- Meta Muse 个性化与记忆帮助：https://www.meta.com/help/superintelligence/995796179982326/
- 本地用户提供报告：见 `evidence-ledger.md` 的文件路径与 SHA-256

### 项目与论文

- Mem0 仓库：https://github.com/mem0ai/mem0
- Mem0 自托管：https://docs.mem0.ai/open-source/overview
- Mem0 论文：https://arxiv.org/abs/2504.19413
- Graphiti：https://github.com/getzep/graphiti
- Graphiti 时间边：https://github.com/getzep/graphiti/blob/main/graphiti_core/edges.py
- Graphiti 冲突失效：https://github.com/getzep/graphiti/blob/main/graphiti_core/utils/maintenance/edge_operations.py
- Zep 论文：https://arxiv.org/abs/2501.13956
- Letta：https://github.com/letta-ai/letta
- Letta 当前实现说明：https://github.com/letta-ai/letta/blob/main/AGENTS.md
- Letta MemFS：https://docs.letta.com/concepts/memfs
- MemGPT：https://arxiv.org/abs/2310.08560
- LangMem：https://github.com/langchain-ai/langmem
- Cognee：https://github.com/topoteretes/cognee
- Cognee 冲突与 COGX：https://docs.cognee.ai/
- Hindsight：https://github.com/hindsightai/hindsight
- Hindsight 迁移：https://github.com/hindsightai/hindsight/blob/main/hindsight-docs/docs/developer/admin-cli.md
- Hindsight 论文：https://arxiv.org/abs/2512.12818
- A-MEM：https://arxiv.org/abs/2502.12110
- Generative Agents：https://arxiv.org/abs/2304.03442
- MemoryBank：https://arxiv.org/abs/2305.10250

### 评测

- LongMemEval：https://arxiv.org/abs/2410.10813
- LoCoMo：https://arxiv.org/abs/2402.17753
- MemoryAgentBench：https://arxiv.org/abs/2507.05257

## 14. 证据边界

- 本报告没有修改正式记忆库、`MEMORY.md`、规则或配置。
- 四份用户提供的 Muse Memory 报告只读；内容以报告记录为准，未把报告自身的测试结论再解释为独立复跑。
- 外部项目的架构结论来自官方文档、源码阅读、许可证和原始论文；公开 benchmark 分数均标为作者报告或自报，未在本机复跑。
- Hindsight、Cognee、Graphiti、Mem0 的具体版本随仓库持续变化；接入前应固定 commit/package version，并重新核对许可证、商业边界和导出格式。
- “建议”是基于当前证据的设计判断，不是已验证生产结论。验证顺序与通过条件见第 11 节。






---

# 附录：R04 执行摘要

# Muse 长期记忆调研摘要

核查日期：2026-12-10

## 一句话结论

Muse Memory v1.0 的主要方向是正确的：保留 Markdown Raw/Core、INBOX 晋升、来源索引和哈希清单；在此基础上增加 Muse 自有的 episode/claim/decision/current-projection 契约与可重建索引，不整体迁移到 Mem0、Letta、Cognee 或 Hindsight。

## 当前基线

- 实际系统是 Drive Markdown 文件树，不是已经上线的图数据库。
- 旧库仍是唯一正式写入来源；新库通过基础验收，尚未冻结/切换。
- Memory Index 是 SQLite FTS5 原型，16/16 原型测试通过，尚未在正式记忆库只读副本验收。
- Raw/Core 分离、冲突保留双方、Core→Raw 追溯和 MANIFEST 是应保留的资产。

## 五个最重要发现

1. **原事实与派生知识必须分层。** Graphiti、Hindsight、Cognee 和 MemGPT 都从不同角度支持这条边界；A-MEM 与旧 Mem0 的反面案例说明，新 note 覆盖旧 note 会破坏历史一致性。
2. **时间语义不能只靠文件 mtime。** Graphiti 的 `valid_at/invalid_at/expired_at/reference_time` 和 Muse Index 的 Active Frontier 都指向“显式事件 + 生效区间”，Muse 应采用这一机械规则。
3. **冲突处理应借鉴 Cognee。** 接受的事实用于当前检索，被拒事实保留为 superseded evidence，决策幂等且可修订；这比直接删除旧记录更符合 Muse。
4. **可迁移性的核心是语义数据可导出、索引可重建。** Hindsight 的 bank export 不导出 embedding，Cognee 的 COGX 用 JSONL+manifest 重建 embedding；这比备份某个数据库文件更有价值。
5. **模型无关不等于零模型依赖。** 外部记忆项目的抽取、合并和 reflect 都需要模型；应把模型限制在“候选生成/解释”层，机械状态转换、来源链、清单和重建由确定性代码完成。

## 推荐的四层模型

```text
Episode（不可变原始事件）
    -> Claim（带来源、有效期、状态、extractor 版本）
        -> Current Projection（机械计算的当前视图）
            -> Search / Vector / Graph / FTS Index（可删除、可重建）
```

另设 `Decision / Operation Event` 记录接受、拒绝、取消、重启、遗忘和迁移；所有关键操作带幂等键和授权来源。

## 项目取舍

- **Graphiti**：优先借鉴双时间事实失效与 episode 来源，不先部署图数据库。
- **Hindsight**：优先做独立 memory service PoC，验证 source facts、observations、export/import 与删除残留。
- **Cognee**：优先借鉴冲突接受/拒绝、superseded evidence 和 COGX；不引入完整平台。
- **Letta**：借鉴 MemFS 的上下文/归档/目录索引和 git-backed 版本；不整体迁移 Agent Runtime。
- **LangMem**：借鉴 hot path/background 分工与 collection/profile 区分；默认 schema 和 store 不足以承担 Muse Core。
- **Mem0**：借鉴混合检索与实体增强；不要把 Platform benchmark 当 OSS 结果。

## 现在做什么

1. 保留 v1.0 文件结构，不冻结、不切换旧库。
2. 在脱敏只读副本上完成 Memory Index 的真实库验收，尤其覆盖解析错误、来源哈希、状态演进和重建耗时。
3. 定义 episode/claim/evidence/decision/projection 的最小 schema。
4. 做 Export Bundle 与全量恢复演练；不调用 LLM 重新抽取。
5. 用同一 30 题集对 Hindsight、Graphiti、Cognee 做受控 PoC；不先横比厂商自报分数。

## 现在不要做

- 不引入 Neo4j/FalkorDB 作为前提。
- 不让后台 Agent 每天扫描并改写全部 Core。
- 不把 Memory Index 直接接到 `MEMORY.md` 正式入口。
- 不把外部 memory service 当唯一事实源。
- 不把 observation、summary 或 profile 当前值当原始事实。

完整论证见 [主报告](muse-memory-research-report.md)，实验计划见 [验证矩阵](validation-plan.md)，来源见 [证据台账](evidence-ledger.md)。



---

# 附录：R04 横向比较矩阵

# Muse 长期记忆方案横向比较

核查日期：2026-12-10

约定：

- `OSS` 指公开仓库可作为核心依赖；`Platform` 指云服务或商业数据平面，不能把功能算给 OSS。
- `A` = 独立记忆组件，`B` = 完整 Agent Runtime，`C` = 专项技术。
- `证据` 见 `evidence-ledger.md`；`未复现` 表示本次未启动服务或跑 benchmark。

| 维度 | Muse v1.0 | Memory Index 原型 | Mem0 OSS | Graphiti | Letta / Letta Code | LangMem | Cognee | Hindsight |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 类型 | 文件式长期记忆 | 可重建索引 | A 记忆组件 | A/C 时序图框架 | B 完整 Agent Runtime | A 库/算法 | A/B 记忆平台 | A 独立记忆服务 |
| 原始证据层 | `03_RAW` | 索引源文件+行号 | 无统一不可变 episode | episode | message/transcript/disk | 取决于 host | 文档/chunk | documents/facts |
| 长期知识层 | `01_CORE` / topics | 派生检索结果 | extracted memory | entity/fact edges | MemFS / blocks | store records | graph nodes/edges | facts/observations/models |
| 当前状态层 | 文件规则与 `INDEX`，尚无统一 projection | Active Frontier | 当前向量记录 | 有效边窗口 | MemFS 当前内容 | profile 或 collection | 当前图 | observation/mental models |
| 历史状态 | 历史快照/增量/冲突保留 | claim status/frontier | SQLite history | valid/invalid/expired | Git diff/messages | store created/updated；不保证 | source refs/可选 audit | fact history/source facts |
| 来源追溯 | 文件+行号+SOURCE_INDEX | Core→Raw locator | 变更链 | episode UUID | 载体不是强制字段 | 默认弱，需自定义 schema | edge evidence/source refs | source facts/quote/proof |
| 冲突处理 | 保留双方待裁决 | disputed/superseded | 当前算法 ADD-only；非确定裁决 | LLM 判断+机械失效 | 无统一双时间 | 由 prompt/schema | 接受/拒绝+superseded | 关系/证据合并 |
| 取消/重启 | 规则已有，原型支持 | `cancelled→active` | 无统一语义 | 通过有效期/边状态 | 无统一事实语义 | 取决于 host | 取决于模型/流程 | 取决于时间事实 |
| 精确检索 | INDEX/FTS 原型 | SQLite FTS5 | vector + BM25 | graph + BM25/vector | file/fts（local） | store search | hybrid/graph/vector | FTS+semantic+graph+temporal |
| 语义检索 | 暂缓正式接入 | 无（FTS Bigram） | 有 | 有 | 可选/按配置 | 取决于 store | 有 | 有 |
| 本地部署 | Drive/Markdown | 纯标准库 | SDK/Docker | 可自托管，图依赖 | 可自托管，复杂 | 库，绑定 LG | 可自托管，组件多 | Docker/pip/Helm |
| 模型无关性 | 高（不依赖模型 schema） | 高（纯机械） | 中高（provider 多） | 中（LLM/embed） | 中（runtime 耦合） | 中（LG 耦合） | 中 | 中高 |
| 迁移/导出 | 文件+MANIFEST | 可重建 | 存储/平台需核对 | 图导出+需契约 | Git/MemFS+data | Store 决定 | COGX | export-bank |
| 日常成本 | 低 | 低 | 中 | 中高 | 高 | 中 | 高 | 高 |
| 许可证 | 自有数据 | 自有工具 | Apache-2.0 | Apache-2.0 | Apache-2.0 + 品牌例外（当前 Code） | MIT | Apache-2.0 + licensed components | MIT（文档冲突待澄清） |
| 直接替代 Muse Core？ | — | 否，是索引层 | 否 | 否，先借语义 | 否，过重 | 否，缺存证 | 否，先借冲突/导出 | 不作为唯一 Core，做 PoC |

## 决策矩阵

| 需求 | Muse v1.0 当前能力 | 最低成本增强 | 何时才考虑更重组件 |
| --- | --- | --- | --- |
| 保留原文 | 已有 Raw/快照 | 增加不可变 episode manifest 与缺失标注 | 只有需要跨源大规模流式摄取时才上服务 |
| 追溯来源 | 文件/行号 | `source_id + hash + locator` | 事实量、跨文档关系使手工映射不可维护 |
| 当前 vs 历史 | 规则 + Active Frontier 原型 | 机械 current-state projection | 多租户、复杂审计或法规需求 |
| 冲突 | 文本规则+待裁决 | claim 状态机 + 决策事件 | 需要组织级审批/权限/审计 |
| 语义检索 | FTS 为主 | 可选向量 retriever + RRF | 评测证明 FTS 明显不足且成本可接受 |
| 图关系 | Markdown 关系 | sidecar relation table | 多跳图查询是主路径 |
| 迁移 | 文件+MANIFEST | Export Bundle + rebuild test | 跨实例/多环境持续迁移 |
| 自动维护 | 轻量 INBOX 规则 | 批处理候选提取+人工确认 | 只有在误写率与成本可测后 |

## Benchmark 口径

| 项目/报告 | 数据集 | 数字 | 证据状态 |
| --- | --- | --- | --- |
| Mem0 README | LoCoMo / LongMemEval | 92.5 / 94.4 | 托管平台自报；OSS 未复现 |
| Mem0 论文 | LoCoMo | 较 full-context 改善；9x p95 latency 降低 / 90%+ token 节省 | 论文作者报告；旧算法版本 |
| Zep 论文 | DMR / LongMemEval | DMR 94.8 vs MemGPT 93.4；LongMemEval up to 18.5% | 作者报告；未复现 |
| Hindsight 论文 | LongMemEval / LoCoMo | 91.4 / 89.61 | 作者报告；未复现 |
| Cognee BEAM | BEAM 100K/10M | 0.79 / 0.67 | 作者报告；10M 自标探索性 |

**禁止**把这些数字放入同一列直接排序。



---

# 附录：R04 证据台账

# Muse 长期记忆调研证据台账

核查日期：2026-12-10（Asia/Shanghai）

证据等级：

- `[O]` 官方文档、官方帮助中心或官方仓库原文。
- `[C]` 对公开源码的直接阅读；不等于已在本机运行。
- `[P]` 原始论文、会议页面或作者论文引用。
- `[G]` GitHub API 元数据与公开 Issue；Issue 仅作社区反馈。
- `[S]` 作者或厂商自报成绩，不能与其他项目的自报成绩直接横比。
- `[X]` 未独立复现、未核验或仍有版本冲突。

## Muse / Hatch 产品基线

| 结论 | 等级 | 一手来源 |
| --- | --- | --- |
| Hatch 是 Muse 代码库中的内部名称，不是另一套独立记忆产品。 | `[O]` | https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse |
| Muse 使用持续主聊天、可隔离主题上下文的 Side Chats；记忆跨会话持续。 | `[O]` | https://introducing.muse.ai/ |
| Muse 有 Goals、后台工作、活动日志、权限审批、Artifacts 和 Subagents。 | `[O]` | https://introducing.muse.ai/ ; https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse |
| 产品帮助页明确称其为“file-based memory system”，用户可查看、询问和直接编辑。 | `[O]` | https://www.meta.com/help/superintelligence/995796179982326/ |
| 官方隐私政策点名列出了 `MEMORY.md`，并将 preferences、goals、memories、scheduled tasks 归类为持久数据。 | `[O]` | https://muse.ai/privacy |
| 删除聊天或文件后，Muse 仍可能保留从中学习的信息；forget 是“best effort”，会搜索 memories 和 supporting files。 | `[O]` | https://www.meta.com/help/superintelligence/1047255454427887/ |
| Muse 支持消息和实时语音模式；语音只是同一代理的交互方式，不证明独立记忆。 | `[O]` | https://applink.muse.ai/ ; https://about.fb.com/news/2026/11/introducing-muse-ai-voice-expressive-avatars/ |
| Muse 当前 VM、托管推理和供应商 API 是运行依赖，不是 Muse 本体或长期记忆契约。 | `[O]` + 用户补充背景 | https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse |

## 喵喵 / Muse Memory v1.0 当前实现（用户提供文件）

文件均在 `C:\Users\qiuwentao\Desktop`，核查日期 2026-12-10：

| 文件 | SHA-256 | 角色 |
| --- | --- | --- |
| `Muse Memory v1.0 规范理解确认与第一阶段只读执行清单.md` | `BEEDAD180068C9BFA748E057DED72A61D2116D33FB2F4BA5DEEAA5B43B44B4C8` | 早期规范理解与来源清单 |
| `喵喵记忆系统 v1.0 只读审计报告.md` | `D26A60A963534831A9B1ADB23D1A8E2A5F395C5FA7828313C097695A200F5366` | 迁移前只读审计与九项问题 |
| `miaomiao-memory-v1-remediation-2026-12-10 (1).md` | `63A9D6E4F67A4C94D0599D07132D3F4E6B6E2787FB33C3C2B0AEC8CFD1E8B348` | 第二轮定点整改、复验与未完成项 |
| `Muse Memory v1.0 最终基础验收与日常管理接管报告(1).md` | `43E0B4099889FFD1A96348E1B981B6733B98A0CFA9472DF0BE99C379A4F83051` | 基础验收、六项能力测试和试运行结论 |

| 当前架构结论 | 等级 | 证据 |
| --- | --- | --- |
| `Muse` 在本项目中指“喵喵”这个长期陪伴助手，不是 Meta Muse 产品。 | 用户确认 + 文件原文 | 规范理解确认第 1 节；最终验收开头 |
| v1.0 的实际存储不是数据库，而是 Drive 上的 Markdown 文件树：`00_RULES`、`01_CORE`、`02_TOPICS`、`03_RAW`、`04_INBOX`、`05_RETRIEVAL`、`06_BACKUP`、`99_CHANGELOG`，另有 `MANIFEST.sha256`。 | 文件验收证据 | 最终验收第 1 节；整改报告第 2 节 |
| Raw 负责“发生过什么”，以原始文件和历史快照为主；Core 负责“长期真正有用”，两者必须分离，Raw 不应因 Core 整理而删除。 | 文件原文 | 规范理解确认第 1 节 |
| 新事实先经过 INBOX 判断，再晋升为 Core/Topic；长期事实与临时状态必须区分；冲突保留双方并标记待裁决。 | 文件原文 + 验收测试 | 规范理解确认第 3 节；最终验收第 2–3 节 |
| v1.0 已有 155 项 SHA-256 MANIFEST，验收报告记录 155 OK / 0 FAILED，156 个 Drive 文件（含清单自身）。 | 文件验收证据 | 整改报告第 5 节；最终验收第 2 节 |
| 六项能力测试（新增、重复、更新、冲突、临时状态、历史检索）全部通过；测试用虚构数据并已清理。 | 文件验收证据 | 最终验收第 3 节 |
| 新库已具备试运行条件，但旧库仍是唯一正式写入来源；新库未正式切换，旧库未冻结。 | 文件原文 | 最终验收第 6 节；整改报告第 8 节 |
| 迁移时曾遗漏 8 条 Raw 增量；后续补录并逐字保留来源，说明“快照迁移”本身会产生遗漏，需要持续增量核对。 | 文件复验证据 | 整改报告第 1、4、9 节 |
| Core 53 项追溯结果：51 完全支持、2 部分支持、0 冲突、0 待裁决；2 项缺口均有主人暂缓决定。 | 文件复验证据 | 整改报告第 3、6 节 |
| 当前仍有 5 个未解决项：pve05 暂缓、12-03 日志原因不明、Account B 未验证、旧备份包内容待裁决、迁移后旧库新增需切换前复核。 | 文件复验证据 | 整改报告第 7 节 |
| 每日维护不得变成繁重任务；建议轻量 INBOX + Core 七问 + 月度/按需检查，不每天扫描全库。 | 文件建议 | 最终验收第 7 节 |

### Memory Index 原型

| 结论 | 等级 | 来源 |
| --- | --- | --- |
| 原型是 Python 3.11 + SQLite 3.40.1 FTS5，纯标准库、离线可重建；正式记忆 Markdown 仍是源文件。 | 原型自验报告 | `C:\Users\qiuwentao\Desktop\muse_memory_index_round2_remediation_report.md` |
| 支持 Core→Raw 行号定位、Topic/Raw 关联、Inbox 即时检索、文件变更自动同步、断链检查与全量重建。 | 原型自验报告 | 同上 |
| 状态演进使用 Active Frontier；显式时间优先，禁止用 mtime 臆断；`cancelled → active/confirmed/pending` 可表示重启；`inferred` 必须 pending，不能替代 explicit。 | 原型自验报告 | 同上 |
| 第二轮原型测试 16/16 通过，但这是离线原型测试，不是正式记忆库只读副本验收。 | 原型自验报告 | 同上，C/D/E 节 |
| 已知限制：无同义词语义泛化；多进程并发写 SQLite 未加外部文件锁；接入 `MEMORY.md` 前的真实库验收尚未执行。 | 原型报告 | 同上，E 节 |

### 版本关系

1. 先有旧库审计，识别规则冲突、索引过期、暂存副本分叉、Raw/Core 边界和备份缺口。
2. 再建立 `Muse Memory v1.0` 新库，进行迁移、定点整改和两轮验收。
3. 最终验收确认可试运行，但“具备试运行条件”不等于“已切换正式入口”。
4. Memory Index 是独立原型，测试已闭环，但尚未接到正式 `MEMORY.md`，不能写成已上线能力。

## Mem0

| 结论 | 等级 | 一手来源 |
| --- | --- | --- |
| 开源仓库默认分支 `main`，Apache-2.0，2026-12-10 活跃。 | `[G]` | https://github.com/mem0ai/mem0 |
| 可采用库模式；本地默认 Qdrant `/tmp/qdrant` + SQLite `~/.mem0/history.db`，可替换存储。 | `[O]` | https://docs.mem0.ai/open-source/overview |
| 新版 OSS 文档称抽取为单次 ADD-only，哈希去重，随后 embedding + entity extraction。 | `[O]` | https://github.com/mem0ai/mem0/blob/main/docs/migration/oss-v2-to-v3.mdx |
| OSS v3 文档称外部图存储已移出 OSS，图记忆成为 Platform 内建能力；不能把托管图能力当成开源已有。 | `[O]` | https://github.com/mem0ai/mem0/blob/main/docs/migration/oss-v2-to-v3.mdx |
| 源码仍有显式 `update()` / `delete()` 和 SQLite history；OSS 默认写路径 ADD-only 不等于系统没有当前状态更新 API。 | `[C]` | https://github.com/mem0ai/mem0/blob/main/mem0/memory/main.py |
| 源码的向量 payload 直接更新；历史表记录 ADD/UPDATE/DELETE，但不是不可变原始对话库。 | `[C]` | https://github.com/mem0ai/mem0/blob/main/mem0/memory/main.py ; https://github.com/mem0ai/mem0/blob/main/mem0/memory/storage.py |
| 检索包含 semantic、BM25、entity boost；平台和 OpenSource 的行为与成本边界需分别测试。 | `[O]` | https://github.com/mem0ai/mem0/blob/main/README.md |
| 论文报告 LoCoMo 上 token / latency 改善；README 的 94.4 LongMemEval / 92.5 LoCoMo 是托管平台自报，不能当 OSS 实测。 | `[P]/[S]` | https://arxiv.org/abs/2504.19413 ; https://github.com/mem0ai/mem0/blob/main/README.md |

## Zep / Graphiti

| 结论 | 等级 | 一手来源 |
| --- | --- | --- |
| Graphiti 仓库 Apache-2.0、活跃；支持 Neo4j、FalkorDB、Neptune 等图后端。 | `[G]/[C]` | https://github.com/getzep/graphiti |
| `EntityEdge` 有 `valid_at`、`invalid_at`、`expired_at`、`reference_time`，并关联 episode UUID。 | `[C]` | https://github.com/getzep/graphiti/blob/main/graphiti_core/edges.py |
| 矛盾事实由 LLM 分类，代码保留旧边并设定失效区间；`expired_at` 是系统处理时间，`invalid_at` 是业务失效时间。 | `[C]` | https://github.com/getzep/graphiti/blob/main/graphiti_core/utils/maintenance/edge_operations.py |
| 时间抽取是小模型调用；失败只记 warning，可能导致该事实没有日期失效能力。 | `[C]` | https://github.com/getzep/graphiti/blob/main/graphiti_core/utils/maintenance/edge_operations.py |
| Zep 论文主张 episode 层和语义事实层分离、双向来源追溯、双时间轴。 | `[P]` | https://arxiv.org/abs/2501.13956 |
| Zep 社区版部署含 Zep API、pgvector Postgres、Graphiti、Neo4j；托管功能与开源 Core 必须分开。 | `[O]/[C]` | https://github.com/getzep/zep/blob/main/legacy/docker-compose.ce.yaml |
| 论文 DMR 与 LongMemEval 改善是作者报告；本次未复跑。 | `[P]/[S]/[X]` | https://arxiv.org/abs/2501.13956 |

## Letta / MemGPT

| 结论 | 等级 | 一手来源 |
| --- | --- | --- |
| Letta 是完整 Stateful Agent 平台；官方当前实现已迁到 `letta-ai/letta-code`，根仓库旧 Python 集成明确为 legacy。 | `[O]` | https://github.com/letta-ai/letta/blob/main/AGENTS.md |
| 根仓库 Apache-2.0、活跃；企业目录、服务端/客户端与运行时边界需按具体版本核对。 | `[G]/[C]` | https://github.com/letta-ai/letta |
| Memory Blocks 是上下文窗口中的定长命名槽；Archival Memory 是外部 passage + vector/tag 检索。 | `[O]/[C]` | https://docs.letta.com/agent-sdk/memory/ |
| MemFS 用 `MEMORY.md` 作目录索引，按需加载文件；本地 backend 用裸 git 仓库保存，适合历史与迁移。 | `[O]` | https://docs.letta.com/concepts/memfs ; https://github.com/letta-ai/letta/blob/main/letta/services/memory_repo/storage/local.py |
| MemGPT 论文采用 OS 风格分层记忆和中断控制；核心是上下文管理，不是双时间事实库。 | `[P]` | https://arxiv.org/abs/2310.08560 |
| Letta 可自托管并支持多模型提供商，但整体迁移会接管 Agent loop、工具、prompt 和状态格式；Muse 仅复用其分层思想更合适。 | `[O]` + 设计判断 | https://docs.letta.com/ |

## LangMem

| 结论 | 等级 | 一手来源 |
| --- | --- | --- |
| 仓库 `main`、MIT，2026-12-10 活跃。 | `[G]` | https://github.com/langchain-ai/langmem |
| 核心是 memory manager/tools，支持 semantic、episodic、procedural memory；不是独立存储服务。 | `[O]` | https://langchain-ai.github.io/langmem/ |
| hot path 可主动 manage/search，background 可抽取与 consolidate；生产持久化依赖 LangGraph store（如 Postgres）。 | `[O]` | https://github.com/langchain-ai/langmem/blob/main/docs/docs/background_quickstart.md |
| 抽取与更新依赖模型提示；namespace 负责隔离；revision/冲突语义由 schema、指令和 store 调用方承担。 | `[C]/[O]` | https://github.com/langchain-ai/langmem/blob/main/src/langmem/knowledge/extraction.py |
| public tests 主要是 summarization 和 doc examples，不能证明长期事实更新/来源审计。 | `[C]` | https://github.com/langchain-ai/langmem/tree/main/tests |

## Cognee

| 结论 | 等级 | 一手来源 |
| --- | --- | --- |
| 仓库 Apache-2.0，活跃；当前主操作是 `remember/recall/improve/forget`。 | `[G]/[O]` | https://github.com/topoteretes/cognee |
| 图、向量、关系元数据、文件存储均可替换；默认嵌入式图/向量/关系后端。 | `[O]` | https://docs.cognee.ai/ |
| 官方称完整记忆层可跑单 Postgres，但同页明确 Postgres 图存储是 demo，生产版需 licensed product。 | `[O]` | https://github.com/topoteretes/cognee/blob/main/README.md |
| 冲突列表含 source citations；用户可接受一个事实，被拒事实保留为 superseded evidence，普通检索只用当前接受事实。 | `[C]/[O]` | https://github.com/topoteretes/cognee/blob/main/cognee/modules/conflicts/methods.py |
| `temporal_cognify` 已不再作为主路径；现行公开路径是日期/Timestamp 节点 + TEMPORAL 检索，不能称为完整双时间事实模型。 | `[O]/[X]` | https://docs.cognee.ai/ |
| COGX 是可移植的普通文件包（documents/entities/facts/nodes JSONL、manifest、permissions），导入不重跑 LLM，只重建 embedding。 | `[O]` | https://docs.cognee.ai/ |
| 来源链包含图 source refs、edge evidence、可选 hash-chain audit；完整防篡改审计默认关闭。 | `[O]` | https://docs.cognee.ai/guides/memory-provenance |
| BEAM 0.79 / 0.67 是作者报告；其 10M 结果自标探索性，不可与 Hindsight 的 LongMemEval 横比。 | `[S]` | https://github.com/topoteretes/cognee/blob/main/cognee/eval_framework/beam/REPORT.md |

## Hindsight

| 结论 | 等级 | 一手来源 |
| --- | --- | --- |
| 仓库 `main`、MIT，活跃；完整多包服务，而非单库。 | `[G]/[O]` | https://github.com/hindsightai/hindsight |
| 四类记忆：world facts、experiences、consolidated observations、mental models/pages；memory bank 隔离。 | `[O]/[P]` | https://github.com/hindsightai/hindsight/blob/main/README.md ; https://arxiv.org/abs/2512.12818 |
| `retain` 用 LLM 提取事实/时间/实体/关系；事实写入与后台 observation consolidation 是不同状态。 | `[O]` | https://hindsight.ai/oss/developer/retain |
| `recall` 并行 semantic + BM25 + graph + temporal，RRF + reranker；`reflect` 是更高成本的多步推理。 | `[O]` | https://hindsight.ai/oss/developer/retrieval |
| Observation 保留 supporting evidence、quote、proof count；新证据 refine，而非静默覆盖。 | `[O]` | https://hindsight.ai/oss/developer/observations |
| 删除 source memory 会删除受影响 observations，并重置剩余 source memories 以便重新 consolidation。 | `[O]` | https://hindsight.ai/oss/developer/observations |
| PostgreSQL + pgvector/Oracle 23ai；Docker、pip、Helm、embedded 路径；模型供应商多元。 | `[O]` | https://hindsight.ai/oss/developer/storage ; https://github.com/hindsightai/hindsight/blob/main/README.md |
| `export-bank` 导出 documents/facts/observations/mental models/config，不导出 embeddings；`import-bank` 重建 embedding/index，不重跑抽取。 | `[O]` | https://github.com/hindsightai/hindsight/blob/main/hindsight-docs/docs/developer/admin-cli.md |
| 论文报告 LongMemEval 91.4 / LoCoMo 89.61 是作者结果；第三方复现声明本次未独立验证。 | `[P]/[S]/[X]` | https://arxiv.org/abs/2512.12818 |
| 根 LICENSE/包 metadata 为 MIT，但包 README 有 Apache-2.0 字样；采用前须澄清 artifact 许可。 | `[O]/[X]` | https://github.com/hindsightai/hindsight/blob/main/LICENSE ; https://pypi.org/project/hindsight-api/ |

## 评测

| 结论 | 等级 | 一手来源 |
| --- | --- | --- |
| LongMemEval 覆盖 information extraction、multi-session reasoning、temporal reasoning、knowledge updates、abstention；500 题，强调可扩展长历史。 | `[P]` | https://arxiv.org/abs/2410.10813 |
| LoCoMo 是极长多会话对话，含 QA、event summarization、multimodal dialogue generation；不同论文版本的数据规模表述有差异，需固定 dataset revision。 | `[P]/[X]` | https://arxiv.org/abs/2402.17753 ; https://github.com/snap-research/LoCoMo |
| MemoryAgentBench 覆盖 Accurate Retrieval、Test-Time Learning、Long-Range Understanding、Conflict Resolution，增量多轮输入。 | `[P]` | https://arxiv.org/abs/2507.05257 |
| 不同论文的 accuracy 受 backbone、retrieval budget、judge、prompt、数据切分与调参影响，不能直接横比。 | `[P]` | 上述论文与各项目报告 |

## 必须保留的未知项

- Muse Memory Index 的本地实现和正式 schema 未由用户提供；本报告不虚构其字段。
- Hindsight、Cognee、Graphiti 等项目的 benchmark 未在本机复跑。
- 各服务的完整商业条款、企业目录许可和云服务 SLA 不在开源许可证内。
- “忘记”在底层数据库、备份、WAL、日志和对象存储中的残留需要接入前实测。
- 删除/审计/来源链的语义不等于法规意义上的不可篡改合规存储。



---

# 附录：R04 验证计划

# Muse 长期记忆验证矩阵

核查日期：2026-12-10

本计划只用于隔离副本，不修改正式记忆库、`MEMORY.md`、规则或配置。

| ID | 假设 | 最小实验 | 通过条件 | 失败时的处理 |
| --- | --- | --- | --- | --- |
| M1 | Markdown Raw/Core 能作为可迁移事实源 | 复制脱敏只读库，建立 manifest，脱离 Drive/Hatch 读取 | 每个 Core 事实都有 Raw/增量来源或显式 `unsupported` | 暂缓迁移，先补 Raw 和显式缺口 |
| M2 | 来源 locator 不依赖易漂移行号 | 编辑前一段、移动文件、重建 FTS；用 `source_id + hash + locator` 重查 | 哈希一致时仍能找到；内容变更时明确 stale | 将行号降级为辅助字段，补内容 hash |
| M3 | current projection 不产生第二真相 | 用 active claims 自动生成当前视图，人工核对 Core | 视图可重建，冲突不会被静默选择 | 不启用投影，保留人工裁决 |
| M4 | 取消和重启不误报冲突 | 合成 `running→cancelled→restarted`；混合无明确时间记录 | 状态只沿显式事件推进；缺失时间标 `pending_confirmation` | 保持 pending，不自动覆盖当前状态 |
| M5 | 冲突可保留双方并可纠错 | `fact A` vs `fact B`，拒绝一方，再重新选择，重复同一选择 | 双方证据保留、当前只显示 accepted、决策幂等、可审计修订 | 不把冲突自动写 Core；回退人工流程 |
| M6 | 历史查询与当前查询分开 | 问“现在工作在哪” vs “当时工作在哪” | 两者分别可答；新旧 claim 都有有效区间 | 暂缓声称支持历史状态 |
| M7 | 索引可从源重建 | 删除 SQLite，从只读副本重建，比较结果/耗时/行号 | 无原文丢失，重建成功并记录耗时与差异 | 不把索引列为可靠备份 |
| M8 | 并发写入不会破库 | 模拟 2–4 个子代理写 INBOX/Core 副本 | 锁或单写者机制可验证；无静默丢失 | 暂不接多 Agent 写入；采用单写者队列 |
| M9 | 记忆写入不依赖当前模型 | 用两个不同 provider 抽取同一批候选 | schema 相同；失败显式；无 provider 私有状态 | 降低自动晋升，改为候选+人工确认 |
| M10 | 导出/恢复可脱离原平台 | 生成 Export Bundle，在空目录恢复；不调用 LLM 抽取 | 文件、claim、来源链、清单通过；索引重建成功 | 不把“备份成功”宣称成可恢复 |
| M11 | 遗忘与删除行为符合用户预期 | 分别测试隐藏、失效、撤销、物理删除源文件、清空备份 | 每个范围有授权和残留报告 | 只开放低风险隐藏/失效，不开放物理清理 |
| M12 | 外部 memory service 可作可选后端 | 用 Hindsight 自托管 bank 跑同一 30 题 | 来源链、历史、export/import 通过；成本可接受 | 不引入服务，只借鉴数据模型 |
| M13 | 图数据库是否值得 | 对 Muse 真实只读样本做 2–3 跳关系/时间路径查询基线 | 图查询显著优于 FTS/关系表，且运维成本可控 | 继续用关系表/FTS，暂缓图后端 |
| M14 | 日常维护足够轻 | 两周试运行，只记录 INBOX 候选与冲突事件 | 每天人工少于固定预算；无重复/错写累积 | 减少自动抽取，改为批处理 |

## 外部评测映射

| 评测 | 用在哪一步 | 预期用途 |
| --- | --- | --- |
| LongMemEval | M4/M5/M6/M9 | 多会话推理、时间、知识更新、弃答 |
| LoCoMo | M1/M6/M12 | 长会话问答和事件摘要的上限/回归 |
| MemoryAgentBench | M4/M5/M8/M12 | 增量交互、冲突和长期更新 |
| Muse custom acceptance | M1/M2/M3/M7/M10/M11 | Raw/Core、来源、投影、恢复、遗忘的硬约束 |

## 记录字段

每次实验至少记录：

```text
case_id, dataset_version, code_commit/package_version,
model_provider/model_version, prompt_hash,
correctness, source_citation_correct,
current_state_correct, historical_state_correct,
conflict_behavior, export_restore_result,
latency_ms_p50/p95, input_tokens, output_tokens,
manual_interventions, residual_risks
```



---

# 附录：R04 README

# Muse 长期记忆调研（2026-12-10）

本目录是只读调研产物，不修改正式记忆库、`MEMORY.md`、规则或配置。

## 文件入口

- [主报告](muse-memory-research-report.md)：全景、项目比较、Muse 差异、推荐架构和验证计划。
- [横向比较表](comparison-matrix.md)：快速选型、Benchmark 口径和禁止横比说明。
- [证据台账](evidence-ledger.md)：逐项结论、来源、核查日期、许可证与未知项。
- [验证矩阵](validation-plan.md)：M14 个最小实验、通过条件和失败处理。
- [Neon 审查题](neon-review-prompt.md)：外部模型架构审查输入；本轮浏览器在输入阶段失败，未采用外部回答。
- [Neon 短追问](neon-follow-up-prompt.md)：同一会话的压缩追问；同样未完成，不构成外部审查证据。
- [执行摘要](executive-summary.md)：供快速决策的一页结论。

## 核心判断

Muse Memory v1.0 的 Raw/Core/INBOX/SOURCE_INDEX/MANIFEST 方向是正确的。当前不需要整体迁移到 Mem0、Letta、Cognee 或 Hindsight；应先定义 Muse 自有的 canonical memory contract，再以 Hindsight、Graphiti、Cognee 做对照组。

推荐保留：Markdown 事实源、Raw/Core 分离、INBOX、来源索引、SHA-256、SQLite FTS5 可重建索引。

推荐新增：episode/claim/decision/current projection 四类逻辑对象；`source_id + hash + locator` 的来源契约；`active/superseded/disputed/cancelled/restarted` 状态机；可脱离原平台的 Export Bundle。

推荐暂缓：图数据库、全自动每日整理、Memory Index 接入 `MEMORY.md`、任何完整 Agent Runtime 迁移、任何厂商托管记忆作为唯一事实源。

## 证据状态

- 用户提供的四份 Muse 验收/整改/审计文件：已只读核对并记录 SHA-256。
- 外部官方文档、源码、论文和许可证：已核查，具体证据见台账。
- 外部 benchmark：作者报告或厂商自报，未在本机复跑；不能直接横向比较。
- Memory Index：原型报告 16/16 通过，尚未在正式记忆库只读副本上独立验收。

## 使用边界

后续若要接入 Memory Index 或外部记忆服务，必须先按 [验证矩阵](validation-plan.md) 在脱敏副本上执行，取得单独授权，再修改正式入口。


