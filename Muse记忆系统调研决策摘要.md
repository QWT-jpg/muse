# Muse记忆系统调研决策摘要

> **版本**：1.0　|　**核查日期**：2026-12-10　|　**用途**：架构决策与实施排序  
> 完整论证、逐份 AI 观点、项目细节、来源台账和原始报告见《Muse记忆系统调研综合报告.md》。

## 1. 一页结论

**不推倒 Muse Memory v1.0，不整体迁移到 Mem0、Letta、Cognee、Hindsight 或其他 Agent 框架。** 应建立 Muse 自有的规范记忆层和确定性服务，让模型、Runtime、检索引擎都成为可替换组件。

推荐路线：

1. 保留 Markdown Raw/Core/Topics/INBOX/Rules/Backup/Changelog 与 MANIFEST。
2. 增加 Episode、Claim、Evidence、Decision、Entity 五类规范对象。
3. 采用追加式原始事件、双时态事实、非破坏性状态机和可审计决策。
4. 当前视图由程序生成；SQLite FTS5/向量/图只作为可重建索引。
5. 先用 SQLite + FTS5 + 关系表，单写者队列；向量/图后置。
6. 统一 REST/API、CLI 或 MCP 接口；Hatch、Windows、云端/本地模型只通过 Muse Core 访问。
7. 建立可脱离原平台恢复的 Export Bundle，并在空目录做无 LLM 恢复演练。

## 2. 最重要的五项发现

### 2.1 写入正确性比检索花样更重要

错误写入、错误覆盖、推断冒充事实会永久污染长期记忆。第一阶段应优先解决来源、时间、状态、权限和历史保留，而不是先追求向量/图召回。

### 2.2 原始记录、派生事实、当前视图必须分层

- Episode/Raw：发生过什么，不可静默修改。
- Claim：从证据提炼的事实、偏好、推断、决定或状态。
- Evidence：Claim 的来源、哈希、定位和证据角色。
- Decision：接受、拒绝、纠错、取消、重启、遗忘等操作记录。
- Current Projection：从有效 Claim 和 Decision 机械生成。
- Index：FTS、向量、图等可删除、可重建。

### 2.3 双时态是长期历史的基础

必须区分事实在现实中何时成立（`valid_from/valid_to`），与系统何时获知/记录（`recorded_at`），否则不能可靠回答“当时发生了什么”与“系统当时知道什么”。

### 2.4 模型可替换，但语义写入质量仍依赖模型

保存、读取、哈希、状态机、历史查询、来源追溯、备份恢复和 FTS5 可以无模型运行；事实抽取、实体消歧、冲突解释、反思和 Embedding 仍有模型质量依赖。模型只能提候选，不能直接成为记忆所有者。

### 2.5 可迁移性不是数据库备份

Export Bundle 应导出规范数据和原始来源，并在空目录重建视图与索引；不能依赖旧模型重新抽取，也不能把 Embedding 当真相源。

## 3. 最值得考虑的五个方案

| 方案 | 价值 | 推荐动作 | 不应做什么 |
|---|---|---|---|
| **Muse-owned Canonical Store + SQLite FTS5** | 低运维、可控、模型无关、可迁移；符合现有 Markdown 资产 | **主路线**：先做 schema、来源约束、状态机、FTS5 验收 | 不把原型 16/16 当正式验收 |
| **Graphiti 双时态 Schema** | `valid_at/invalid_at/expired_at` 与 episode 来源可借鉴 | **移植字段和状态语义** | 不急着引 Neo4j/FalkorDB |
| **Hindsight PoC** | facts/experiences/observations/mental models、来源证据和 bank export | **隔离环境同题测试** | 不作为唯一事实库；先核删除残留和许可 |
| **Cognee 冲突/COGX 机制** | 接受/拒绝、superseded evidence、可移植交换包 | **借鉴机制并验证导入导出** | 不接管完整多后端平台；核商业边界 |
| **Letta MemFS / qmd / Mem0 检索思路** | Git-backed 文件版本、Markdown 检索、混合召回 | **按需做小型检索对照** | 不整体迁 Agent Runtime，不先承诺向量收益 |

LangMem 可作为后台整理工作流参考；Memori、Basic Memory、EverOS 可列入后续对照，但现阶段证据不足以优先于上述五项。

## 4. Muse 现有设计：保留、升级、替换、暂缓

### 保留

- `03_RAW` 与 `01_CORE` 分离；Raw 不因 Core 整理而删除。
- `04_INBOX` 候选晋升机制；长期事实与临时状态分开。
- `02_TOPICS`、`00_RULES`、`05_RETRIEVAL`、`06_BACKUP`、`99_CHANGELOG`。
- `SOURCE_INDEX` / Core→Raw 追溯思想。
- `MANIFEST.sha256` 和可重建 SQLite FTS5 方向。
- 人工批准高风险变更、低频维护、单写者追加理念。

### 升级

- 行号引用 → `source_id + content_hash + locator`。
- 自然语言状态规则 → Claim 状态机 + Decision Event。
- 单一时间戳 → event time / valid time / recorded time 双时态。
- 当前状态 → 可重建 Current Projection。
- 实体名称 → 稳定 `entity_id` + alias/merge history。
- 备份 → Export Bundle + 空目录恢复测试。
- 各入口 → 统一 Muse Core API / MCP / CLI。

### 替换或收紧

- 删除旧事实 → 标记 `superseded/retracted/expired` 并保留证据。
- 模型直接改 Core → 候选、验证、决策、投影流程。
- 多模型直接并发写库 → Muse Core 单写者队列和幂等操作。
- 仅凭备份完成宣称可恢复 → 必须执行恢复演练。

### 暂缓

- Neo4j/FalkorDB 等重型图数据库。
- 强制向量数据库/Embedding 检索。
- 整体迁入 Letta、Mem0、Cognee、Hindsight 或 Zep 平台。
- 每轮/每日全库自动总结和自我改写。
- Memory Index 未经真实只读副本验收就接正式入口。
- 自动冲突裁决、自动身份更新、基于沉默推断取消/结束。

## 5. 推荐技术路线

```text
模型 / Hatch / Windows 工具
          |
          v
      Muse Core API
 remember / search / history / explain / decide
          |
          v
 Canonical Store（Episodes / Claims / Evidence / Decisions / Entities）
          |
          +--> Current Projection（程序生成）
          |
          +--> SQLite FTS5 / relation tables（第一阶段）
          |
          +--> optional vector / graph（后续评测通过才启用）
          |
          v
 Export Bundle + MANIFEST + restore tests
```

**部署顺序**：先在当前环境保护和验证现有文件库；之后建立 Muse Core 的稳定契约；再在隔离副本实现状态/来源机制和 Memory Index 验收；最后迁移到 PVE/Linux。Hatch 在过渡期只做适配器，Windows 保留桌面和设备工具。

## 6. 主要风险

1. 模型抽取错误导致事实污染；候选与确认必须分开。
2. Markdown 与 SQLite 双写导致双真相；要规定 canonical ownership。
3. SQLite 多写者限制；用单写者队列，避免多机共享 DB 文件。
4. 只用行号导致来源漂移；用哈希和 locator。
5. 身份/人格被自动改写；模型只读、人工批准。
6. 遗忘后摘要、WAL、索引和备份仍残留；要有范围与残留报告。
7. 外部项目 OSS/Platform/商业组件边界和许可证变化。
8. 不同 benchmark 口径不一致；不跨项目直接排名。

## 7. 当前不能声称已经验证的事项

- Memory Index 的真实库解析、并发、重建和召回表现。
- R03 所述源码级审查（源码未随上传材料提供）。
- R04 台账所列四份 Muse 原始审计/验收文件的 SHA-256（原文件未在 ZIP 中）。
- 旧库 `miaomiao_memory/` 的实际内容。
- Hindsight/Graphiti/Cognee/Mem0 的 Muse 同题实测、删除残留、恢复表现。
- R02/R03 提及的若干 2026 新论文、LoCoMo 标注错误率、Judge prompt 分数波动等二手或未核实主张。

R04 记载 Neon 外部 AI 审查未成功，因此没有第五份独立 AI 观点。

## 8. 建议立即批准的工作

1. 只读备份现有 Muse v1.0，生成可核验 manifest；不冻结、不切换正式入口。
2. 编写 Muse Memory Contract：Episode/Claim/Evidence/Decision/Entity、双时态、状态机、权限。
3. 用脱敏只读副本完成 M1–M8、M10–M11 的核心验收。
4. 做 30 题同题 PoC：Muse FTS5 baseline、Hindsight、Graphiti、Cognee（必要时 Mem0）。
5. 验收 Export Bundle：空目录恢复，不调用 LLM 重新抽取。

**决策建议**：先批准规范和隔离验证，不批准现阶段整体迁移或引入重型数据库。完整综合论证与原始材料见主报告；所有可追溯链接见证据索引。
