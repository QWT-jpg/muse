# Muse记忆系统调研证据索引

> **核查日期**：2026-12-10  
> **用途**：将关键技术判断映射到官方文档、源码、论文、评测数据和用户提交报告。  
> **版本说明**：项目页面会持续更新；本索引记录核查日期与页面链接，不冻结未来版本。正式采用前应固定 Git commit、release/tag、package version 和许可证文件。

## 1. 证据等级与使用规则

- `[O]` 官方文档、官方帮助中心、官方仓库说明。
- `[C]` 直接阅读公开源码；不等于实机运行。
- `[P]` 原始论文/会议论文；实验结果是论文作者结果。
- `[G]` GitHub 元数据、Issue、Release；Issue 仅社区反馈。
- `[S]` 作者/厂商自报 Benchmark。
- `[X]` 未核实、未复现、二手转述或版本冲突。
- `[R01–R04]` 用户提供报告中的观点/来源，不自动等于独立确认。
- `[I]` 本报告的工程判断。

**优先级**：源码/官方文档用于确认接口与功能边界；论文用于理解方法和作者实验；Issue/社区反馈只用于发现风险；Benchmark 只有在相同数据、模型、Prompt、预算和 Judge 下才可比较。

## 2. Muse 产品与用户提交材料

| ID | 来源 | 类型/等级 | 支持的结论 | 核查状态 |
|---|---|---|---|---|
| M-01 | [Muse 产品介绍](https://introducing.muse.ai/) | 官方 `[O]` | Muse 产品能力、主聊天/Side Chats/Goals 等产品层背景 | R04 台账列为已核查；与本项目“喵喵”不是同一实体，避免混淆 |
| M-02 | [Muse 安全架构](https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse) | 官方 `[O]` | Muse/Hatch 产品运行和安全边界 | R04 台账引用 |
| M-03 | [Muse 隐私政策](https://muse.ai/privacy) | 官方 `[O]` | 持久化数据与 `MEMORY.md` 的产品侧描述 | R04 台账引用 |
| M-04 | [Muse file-based memory 帮助页](https://www.meta.com/help/superintelligence/995796179982326/) | 官方 `[O]` | 产品帮助页称文件式记忆，可查看/编辑 | R04 台账引用 |
| M-05 | [Muse forget 帮助页](https://www.meta.com/help/superintelligence/1047255454427887/) | 官方 `[O]` | 删除聊天/文件与学习记忆的 best-effort 遗忘边界 | R04 台账引用 |
| M-06 | R01 `muse_long_term_memory_research_report.md` | 用户材料 `[R01]` | A/B/C 分类、Cloud Brain + Independent Muse Core、项目比较 | 已读取；其本地审查附件未上传 |
| M-07 | R02 `Muse 长期记忆系统：现有技术与开源方案调研报告.md` | 用户材料 `[R02]` | 六条硬约束、反面证据、评测批判、五层模型 | 已读取 |
| M-08 | R03 `Muse长期记忆系统-独立技术调研报告-2026-12-10.md` | 用户材料 `[R03]` | Memory Index 源码审查主张、双时态/来源/实体/身份缺口 | 已读取；源码本体未上传 |
| M-09 | R04 `muse-memory-research-report.md` | 用户材料 `[R04]` | 综合架构、v1.0 基线、差异和建议 | 已从 ZIP 读取 |
| M-10 | R04 `evidence-ledger.md` | 用户材料 `[R04]` | 各项目逐项证据声明、Muse 文件哈希记录 | 已读取；其中列出的四份底层审计文件不在 ZIP |
| M-11 | R04 `comparison-matrix.md` | 用户材料 `[R04]` | 项目横向比较、Benchmark 口径 | 已读取 |
| M-12 | R04 `validation-plan.md` | 用户材料 `[R04]` | M1–M14 验证假设、实验、通过条件 | 已读取 |

## 3. 主要开源项目：官方仓库、文档与源码

### 3.1 Mem0

| ID | 来源 | 等级 | 支持的结论 | 限制/注意 |
|---|---|---|---|---|
| E-01 | [Mem0 GitHub](https://github.com/mem0ai/mem0) | `[O][G]` | 仓库、代码、许可证、当前 README 和 release | 按实际 tag/commit 再核 |
| E-02 | [Mem0 OSS overview](https://docs.mem0.ai/open-source/overview) | `[O]` | OSS 可作为 SDK/library 或自托管服务；默认组件与自托管方式 | 默认依赖含 LLM/embedder/vector store |
| E-03 | [Mem0 OSS configuration](https://github.com/mem0ai/mem0/blob/main/docs/open-source/configuration.mdx) | `[O]` | LLM/embedder/vector store 可配置；当前文档明确 graph memory 属于 Platform | 不把 Platform 功能归给 OSS |
| E-04 | [Mem0 OSS migration v2→v3](https://github.com/mem0ai/mem0/blob/main/docs/migration/oss-v2-to-v3.mdx) | `[O]` | ADD-only 写入路径、版本迁移和图功能边界 | 需固定文档对应版本 |
| E-05 | [Mem0 memory implementation](https://github.com/mem0ai/mem0/blob/main/mem0/memory/main.py) | `[C]` | 显式 update/delete/history 实现细节 | 本次只基于报告台账和源码链接，不代表部署运行 |
| E-06 | [Mem0 paper, arXiv:2504.19413](https://arxiv.org/abs/2504.19413) | `[P][S]` | 作者提出的 scalable long-term memory 方法与论文评测 | 作者实验，不是 Muse 复现 |
| E-07 | [Mem0 README benchmark claims](https://github.com/mem0ai/mem0) | `[S]` | README 当前展示 LoCoMo/LongMemEval 分数 | README 明示分数为 managed platform，OSS 不应视为相同成绩 |
| E-08 | [Mem0 issue 2800](https://github.com/mem0ai/mem0/issues/2800) | `[G][X]` | 社区对 benchmark 可复现性的讨论 | Issue 不是官方裁决 |

### 3.2 Graphiti / Zep

| ID | 来源 | 等级 | 支持的结论 | 限制/注意 |
|---|---|---|---|---|
| E-09 | [Graphiti GitHub](https://github.com/getzep/graphiti) | `[O][G]` | 开源 temporal graph 项目与后端依赖 | 版本变化快 |
| E-10 | [Graphiti v4 official docs](https://help.getzep.com/graphiti/getting-started/welcome) | `[O]` | Graphiti v4 为开源 temporal context graph，episode 增量更新和混合检索 | 文档首页明确默认 v4；旧版行为不能混用 |
| E-11 | [Graphiti EntityEdge source](https://github.com/getzep/graphiti/blob/main/graphiti_core/edges.py) | `[C]` | `valid_at`、`invalid_at`、`expired_at`、episode refs | 源码字段不等于端到端正确性 |
| E-12 | [Graphiti edge contradiction operations](https://github.com/getzep/graphiti/blob/main/graphiti_core/utils/maintenance/edge_operations.py) | `[C]` | 冲突事实失效处理和模型调用路径 | 需运行探针验证失败行为 |
| E-13 | [Zep temporal KG paper, arXiv:2501.13956](https://arxiv.org/abs/2501.13956) | `[P][S]` | episode/semantic memory 分层和作者 benchmark | 论文结果未在 Muse 环境复现 |
| E-14 | [Zep legacy Community Edition compose](https://github.com/getzep/zep/blob/main/legacy/docker-compose.ce.yaml) | `[O][C][X]` | 某历史社区部署拓扑 | CE 当前状态不能只靠旧 compose 推断 |
| E-15 | [Graphiti issue 290](https://github.com/getzep/graphiti/issues/290) | `[G]` | 大规模导入 token/call 成本反馈 | 社区反馈，不是普遍成本基准 |

### 3.3 Letta / MemGPT / MemFS

| ID | 来源 | 等级 | 支持的结论 | 限制/注意 |
|---|---|---|---|---|
| E-16 | [Letta GitHub](https://github.com/letta-ai/letta) | `[O][G]` | Letta 项目仓库和版本状态 | 旧 Python 服务与新代码路径需区分 |
| E-17 | [Letta current repo AGENTS.md](https://github.com/letta-ai/letta/blob/main/AGENTS.md) | `[O]` | 官方关于当前代码/legacy 的说明 | 以核查时版本为准 |
| E-18 | [Letta MemFS docs](https://docs.letta.com/concepts/memfs) | `[O]` | Git-backed memory filesystem、MEMORY.md 索引、按需加载、版本同步 | MemFS 不是完整双时态事实库 |
| E-19 | [Letta agent memory docs](https://docs.letta.com/agent-sdk/memory/) | `[O]` | Memory Blocks / archival memory 概念 | SDK/Cloud 具体功能分层需核 |
| E-20 | [MemGPT paper, arXiv:2310.08560](https://arxiv.org/abs/2310.08560) | `[P]` | OS-style memory/context paging 思路 | 不证明长期来源审计能力 |
| E-21 | [Letta local memory repo storage](https://github.com/letta-ai/letta/blob/main/letta/services/memory_repo/storage/local.py) | `[C]` | Git/local memory backend 实现线索 | 版本/路径可能迁移 |

### 3.4 LangMem

| ID | 来源 | 等级 | 支持的结论 | 限制/注意 |
|---|---|---|---|---|
| E-22 | [LangMem GitHub](https://github.com/langchain-ai/langmem) | `[O][G]` | 项目代码和许可证 | 按 tag 核 |
| E-23 | [LangMem docs](https://langchain-ai.github.io/langmem/) | `[O]` | memory manager/tools 与分类 | 需结合 store 使用 |
| E-24 | [LangMem background quickstart](https://github.com/langchain-ai/langmem/blob/main/docs/docs/background_quickstart.md) | `[O]` | 后台抽取/整合流程、LangGraph store 示例和持久化提示 | 示例 InMemoryStore 不持久化 |
| E-25 | [LangMem extraction source](https://github.com/langchain-ai/langmem/blob/main/src/langmem/knowledge/extraction.py) | `[C]` | 抽取实现和 schema 细节 | 需固定 commit |

### 3.5 Cognee

| ID | 来源 | 等级 | 支持的结论 | 限制/注意 |
|---|---|---|---|---|
| E-26 | [Cognee GitHub](https://github.com/topoteretes/cognee) | `[O][G]` | 开源项目、README、许可证 | 组件与商业能力须按版本区分 |
| E-27 | [Cognee docs](https://docs.cognee.ai/) | `[O]` | remember/recall/improve/forget、图/向量/存储配置 | 文档版本可能更新 |
| E-28 | [Cognee conflict methods source](https://github.com/topoteretes/cognee/blob/main/cognee/modules/conflicts/methods.py) | `[C]` | 冲突接受/拒绝机制 | 源码读取不等于实机测试 |
| E-29 | [Cognee provenance docs](https://docs.cognee.ai/guides/memory-provenance) | `[O]` | source refs、edge evidence、audit 选项 | 完整 hash-chain audit 默认状态需核 |
| E-30 | [Cognee BEAM report](https://github.com/topoteretes/cognee/blob/main/cognee/eval_framework/beam/REPORT.md) | `[S]` | 作者报告的 BEAM 成绩 | 10M 结果被报告标为探索性，不能与其他 benchmark 横比 |
| E-31 | [Cognee paper, arXiv:2505.24478](https://arxiv.org/abs/2505.24478) | `[P]` | Cognee 研究方法和作者实验 | 不是 Muse 生产实测 |

### 3.6 Hindsight

| ID | 来源 | 等级 | 支持的结论 | 限制/注意 |
|---|---|---|---|---|
| E-32 | [Hindsight GitHub](https://github.com/hindsightai/hindsight) | `[O][G]` | 当前项目仓库、MIT license、部署方式 | 当前仓库迁移到 hindsightai 名称；旧 vectorize-io 链接可能过时 |
| E-33 | [Hindsight README](https://github.com/hindsightai/hindsight/blob/main/README.md) | `[O][S]` | 记忆模型、部署/MCP 入口、项目自报表现 | Benchmark 为作者/项目声明，按其说明核验独立复现 |
| E-34 | [Hindsight retain docs](https://hindsight.ai/oss/developer/retain) | `[O]` | retain 抽取路径 | 依赖模型的细节需按配置验证 |
| E-35 | [Hindsight retrieval docs](https://hindsight.ai/oss/developer/retrieval) | `[O]` | semantic/BM25/graph/temporal recall 与 reflect | 不是 0 LLM/低成本的无条件保证 |
| E-36 | [Hindsight observations docs](https://hindsight.ai/oss/developer/observations) | `[O]` | observation supporting evidence 与 source deletion 语义 | 需测试备份/WAL/附件残留 |
| E-37 | [Hindsight storage docs](https://hindsight.ai/oss/developer/storage) | `[O]` | PostgreSQL/pgvector 等存储路径 | 部署资源和版本需核 |
| E-38 | [Hindsight export-bank docs](https://github.com/hindsightai/hindsight/blob/main/skills/hindsight-docs/references/developer/admin-cli.md) | `[O]` | 导出 documents/facts/observations/config；不含 embeddings；导入重建索引；PostgreSQL only | 官方文档页面注明只读、安全和具体参数；恢复仍需演练 |
| E-39 | [Hindsight paper, arXiv:2512.12818](https://arxiv.org/abs/2512.12818) | `[P][S]` | 论文作者的模型和评测结果 | 与文档站数字差异待查，不跨项目排名 |

### 3.7 其他组件

| ID | 来源 | 等级 | 支持的结论 | 限制/注意 |
|---|---|---|---|---|
| E-40 | [Memori GitHub](https://github.com/MemoriLabs/Memori) | `[O][G]` | SQL-native / SQLite 方向的项目入口 | R03 提及论文编号未核实 |
| E-41 | [qmd GitHub](https://github.com/tobi/qmd) | `[O][G]` | Markdown 本地检索、MCP、BM25/向量/rerank 的项目入口 | 中文混合检索需 Muse 数据实测 |
| E-42 | [Basic Memory GitHub](https://github.com/basicmachines-co/basic-memory) | `[O][G]` | Markdown 本地优先知识管理 | 许可证与事实级时间语义需按当前版本核 |
| E-43 | [EverOS GitHub](https://github.com/EverMind-AI/EverOS) | `[O][G][X]` | R03 提及的 Markdown-native 候选项目 | 本次未做完整源码审查 |
| E-44 | [sqlite-vec GitHub](https://github.com/asg017/sqlite-vec) | `[O][G]` | SQLite 向量检索扩展候选 | 版本兼容、并发、性能和 embedding 迁移需实测 |
| E-45 | [SQLite FTS5 official docs](https://www.sqlite.org/fts5.html) | `[O]` | SQLite 全文索引、查询与 ranking 能力 | FTS5 不是语义检索；中文 tokenizer 需单独验证 |
| E-46 | [SQLite WAL official docs](https://www.sqlite.org/wal.html) | `[O]` | WAL 并发和文件部署约束 | 具体并发/备份操作需按官方文档和实测执行 |
| E-47 | [Fowler Bitemporal History](https://martinfowler.com/articles/bitemporal-history.html) | 技术文章 `[O?]` | valid time / transaction time 概念解释 | 非规范标准或项目实测 |
| E-48 | [Fowler Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) | 技术文章 | append-only event log 思路 | 作为架构解释，不是 Muse 实现证明 |

## 4. 论文与学术研究

| ID | 论文/资源 | 链接 | 支持的研究问题 | 状态 |
|---|---|---|---|---|
| P-01 | MemGPT: Towards LLMs as Operating Systems | https://arxiv.org/abs/2310.08560 | 上下文分页、Core/Recall/Archival 思路 | 原始论文链接；作者结果非 Muse 复现 |
| P-02 | Generative Agents: Interactive Simulacra of Human Behavior | https://arxiv.org/abs/2304.03442 | Memory Stream、检索评分、Reflection | 原始论文 |
| P-03 | MemoryBank | https://arxiv.org/abs/2305.10250 | 记忆强度/遗忘曲线 | 不应把衰减当事实真值或物理删除 |
| P-04 | CoALA | https://arxiv.org/abs/2309.02427 | Agent memory 的概念框架和分层 | 原始论文 |
| P-05 | LongMemEval | https://arxiv.org/abs/2410.10813 | 长期对话记忆五类能力 | 论文基准；需固定 dataset revision |
| P-06 | LoCoMo | https://arxiv.org/abs/2402.17753 | 长对话、多跳/时间/摘要评测 | 论文与数据规模描述应固定版本 |
| P-07 | Zep: Temporal Knowledge Graph Architecture for Agent Memory | https://arxiv.org/abs/2501.13956 | 双时态知识图谱、episode provenance | 作者论文结果，未在 Muse 复现 |
| P-08 | A-MEM | https://arxiv.org/abs/2502.12110 | Zettelkasten 式动态 note links | 注意 note 演化可能改写旧内容 |
| P-09 | Mem0 | https://arxiv.org/abs/2504.19413 | 生产级长时记忆提取与检索 | 论文自报成绩，不等于当前 OSS/Platform 同一配置 |
| P-10 | Cognee paper | https://arxiv.org/abs/2505.24478 | 图与 LLM 接口/记忆研究 | 作者论文 |
| P-11 | MemoryAgentBench | https://arxiv.org/abs/2507.05257 | Accurate Retrieval、Test-Time Learning、Long-Range Understanding、Conflict Resolution | 原始论文 |
| P-12 | Hindsight | https://arxiv.org/abs/2512.12818 | facts/experiences/observations/mental models | 作者论文；成绩差异待核 |
| P-13 | Memory in the Age of AI Agents | https://arxiv.org/abs/2512.13564 | 记忆系统综述 | R03/R04 参考 |
| P-14 | Engram | https://arxiv.org/abs/2606.09900 | R02 所述双时态追加式记忆引擎 | `[X]` 本次未逐篇打开/复核 |
| P-15 | Delivered, Not Used | https://arxiv.org/abs/2611.01718 | R02 所述检索到但未被模型使用的问题 | `[X]` 本次未逐篇打开/复核 |
| P-16 | MemoryTax | https://arxiv.org/abs/2610.29823 | R02 所述记忆成本/收益测算 | `[X]` 本次未逐篇打开/复核 |
| P-17 | 极简检索复现研究 | https://arxiv.org/abs/2611.22179 | R02 所述极简检索路线 | `[X]` 本次未逐篇打开/复核 |
| P-18 | TierMem | https://arxiv.org/abs/2602.17913 | R03 提及分层记忆 | `[X]` 需原文核对 |
| P-19 | Diagnosing Retrieval vs Utilization | https://arxiv.org/abs/2603.02473 | 检索与使用区分 | `[X]` 需原文核对 |
| P-20 | PlugMem | https://arxiv.org/abs/2603.03296 | 插件式记忆 | `[X]` 需原文核对 |
| P-21 | True Memory | https://arxiv.org/abs/2605.04897 | R03 提及 | `[X]` 需原文核对 |
| P-22 | STALE | https://arxiv.org/abs/2605.06527 | R03 提及 | `[X]` 需原文核对 |
| P-23 | LatticeMind | https://arxiv.org/abs/2608.08236 | R03 提及写入冲突仲裁 | `[X]` 需原文核对 |
| P-24 | MemoryOS | https://arxiv.org/abs/2506.06326 | R01 提及分层记忆 | 需确认论文与项目对应关系 |
| P-25 | MemOS | https://arxiv.org/abs/2507.03724 | R01/R02 提及记忆系统框架 | 与具体项目仓库版本对应需核 |

## 5. 评测数据集与代码

| ID | 数据集/仓库 | 链接 | 能测什么 | 不能替代什么 |
|---|---|---|---|---|
| B-01 | LongMemEval GitHub | https://github.com/xiaowu0162/LongMemEval | 信息抽取、多会话、时间、知识更新、弃答 | 原始来源完整性、身份权限、导出恢复 |
| B-02 | LoCoMo GitHub | https://github.com/snap-research/LoCoMo | 长对话 QA、事件摘要 | 双时态状态机、遗忘残留 |
| B-03 | MemoryAgentBench GitHub | https://github.com/HUST-AI-HYZ/MemoryAgentBench | 增量交互、冲突、长期检索 | Muse 全部实际工作流 |
| B-04 | ConflictBank | https://github.com/zhaochen0110/conflictbank | 冲突记忆评测 | 用户身份/原始证据治理 |
| B-05 | LoCoMo-Refined | https://github.com/mem-eval-suite/LoCoMo_refined | 修订数据集/标签质量对照 | 不应在未复核时直接引用错误率 |
| B-06 | HF LongMemEval cleaned | https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned | 清理版数据集 | 固定 revision 和清理规则 |

## 6. 双时态、事件溯源与相关工程资料

- [Fowler: Bitemporal History](https://martinfowler.com/articles/bitemporal-history.html) — valid time 与 transaction time 概念。
- [Fowler: Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) — 事件追加、投影和重建思想。
- [SQLite FTS5](https://www.sqlite.org/fts5.html) — 全文检索原语。
- [SQLite WAL](https://www.sqlite.org/wal.html) — WAL 的并发、checkpoint 和文件部署限制。
- [sqlite-vec](https://github.com/asg017/sqlite-vec) — SQLite 向量扩展候选。
- [qmd](https://github.com/tobi/qmd) — 本地 Markdown 检索候选。

## 7. 报告中提出但本次未独立核实的主张

1. R02 的 Engram、Delivered, Not Used、MemoryTax、arXiv:2611.22179：未逐篇复核原文、代码和实验。
2. R03 的 HALO、MemStrata、Portable Agent Memory、MAP-Graph、SLICE-Mem、FGSE、SAGE、STALE、Memora/FAMA 等：部分仅摘要或 PDF 片段。
3. R03 的 LoCoMo 答案键错误率约 6.4%、Judge prompt 使分数 0.9013→0.4803：报告标记为二手/厂商自测，未独立复核。
4. MemGPT 原文 DMR 93.4 表格：R03 未直接核对原文。
5. ROME/MEMIT arXiv 编号：R03 记为凭记忆，未打开原文。
6. Zep Community Edition 已废弃：报告称二手来源，需官方仓库/Release 核实。
7. PostgreSQL 18 `WITHOUT OVERLAPS` / `PERIOD` 外键：报告称二手来源，未核实。
8. Memori arXiv:2603.19935：未核实。
9. Hindsight 文档站 LongMemEval 94.6/LoCoMo 92.0 与论文 91.4/89.61 的差异原因未确认。
10. Muse 旧库 `miaomiao_memory/`：本次未读取。
11. R03 所述原型源码行数统计 3,628 与列出的 2,992 不一致，需原作者澄清。
12. R04 evidence ledger 所列 Muse 原始审计/验收文件未在 ZIP 中，无法复算其 SHA-256。

## 8. 资料核查记录

- **核查日期**：2026-12-10。
- **本次额外查看的当前官方页面**：Mem0 OSS overview/configuration/README；Graphiti v4 welcome 与 edge source；Hindsight README 与 export-bank 文档；Cognee GitHub；Letta MemFS；LangMem background quickstart；SQLite FTS5 文档。
- **未做**：全项目安装部署、benchmark 重跑、许可证法律意见、生产安全审计。
- **版本冻结建议**：后续 PoC 必须记录 `repo_url`、`commit_sha`、`release_tag`、package version、license file hash、backend versions、model/provider/version、prompt hash 和数据集 revision。

---

## 9. R01–R03 原始参考文献清单补充

以下条目来自各报告自己的参考文献列表；它们是报告曾引用的入口，不代表本次逐条重新核验。

### R01 引用

- [Mem0 GitHub](https://github.com/mem0ai/mem0) · [Mem0 docs](https://docs.mem0.ai) · [Mem0 paper](https://arxiv.org/abs/2504.19413)
- [Hindsight GitHub](https://github.com/hindsightai/hindsight) · [Hindsight docs](https://hindsight.ai) · [Hindsight paper](https://arxiv.org/abs/2512.12818)
- [Cognee GitHub](https://github.com/topoteretes/cognee) · [Cognee docs](https://docs.cognee.ai)
- [LangMem GitHub](https://github.com/langchain-ai/langmem) · [LangMem docs](https://langchain-ai.github.io/langmem/)
- [Memori GitHub](https://github.com/MemoriLabs/Memori)
- [Letta GitHub](https://github.com/letta-ai/letta) · [Letta docs](https://docs.letta.com) · [MemGPT paper](https://arxiv.org/abs/2310.08560)
- [Graphiti GitHub](https://github.com/getzep/graphiti) · [Zep docs](https://help.getzep.com) · [Zep paper](https://arxiv.org/abs/2501.13956)
- [qmd GitHub](https://github.com/tobi/qmd) · [sqlite-vec GitHub](https://github.com/asg017/sqlite-vec)
- [CoALA](https://arxiv.org/abs/2309.02427) · [A-MEM](https://arxiv.org/abs/2502.12110) · [HippoRAG 2](https://arxiv.org/abs/2502.14802) · [LoCoMo](https://arxiv.org/abs/2402.17753) · [LongMemEval](https://arxiv.org/abs/2410.10813)

### R02 引用

R02 的完整论文/项目链接已原样保留在《综合报告》附录 B。重点包括 Mem0、Graphiti/Zep、Letta/MemGPT、LangMem、Cognee、Hindsight、Basic Memory、Engram，以及 LongMemEval、LoCoMo 和 R02 提到的 2026 论文。对未打开原文的条目已在本索引第 7 节标记 `[X]`。

### R03 引用

R03 的完整链接清单已原样保留在《综合报告》附录 C。重点包括 MemGPT、Generative Agents、MemoryBank、CoALA、LongMemEval、LoCoMo、Zep、A-MEM、SeCom、Mem0、MemoryAgentBench、Hindsight、EverOS、Memori、Basic Memory、sqlite-vec、Fowler Bitemporal/Event Sourcing，以及 R03 提及的 2026 新论文/项目。未核实项已在第 7 节列明。
