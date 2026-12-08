# Proposal 的职责与接口

日常执行以 [SKILL.md](../SKILL.md) 为准；本文件仅记录模块间职责与接口边界。

| 所属方 | 职责与接口 |
|---|---|
| `planners-proposal` | 理解项目、推动高摩擦研讨、撰写 `.planners/storyline.md`（每页一句主张 + 支撑 + 轻量出处）、维护 `.planners/project-memory.md` 与轻量 `source-index.json`（`2.1.0`） |
| `sparkling` / `storytelling` / `slide-copy` | 分别承接业务卡点研讨、叙事推进节奏、单句主张与标题链打磨 |
| `planners-methods` | 可选增强的开源工作方法 Wiki 引擎（优先运行 `planners-methods/scripts/methods.mjs list --applies-to proposal --optional --text` 通览目录挑出 3–5 篇活页直读，按需辅以 `planners-methods/scripts/methods.mjs query --applies-to proposal --optional` 定向查词），从实践者独立知识包获取策略方法、叙事配方、平台/品类认知与误用红线；未安装或未绑定知识包时优雅跳过，无硬门禁 |
| `planners-note` | 独立、协议无关的通用 Markdown 协作编辑器（`planners-note/1`：`open` / `surface` / `wait` / `tasks` / `suggest` / `command`），包含 CodeMirror 6 实时预览前端、旁路模糊锚定、三路合并、50 份版本历史、会话租约唤醒与行内 `replace`/`flag` 建议；经 `review-backend.json` 接入 `planners-review-core` |
| `planners-fact-check` | 统一拥有单一深模块 CLI `planners-fact-check/scripts/fact-check.mjs`（`ledger` 写/校台账与 `import-analysis` 导入分析箱 `verified_analysis`、`surface`、`audit`、`gate`）；Proposal 阶段维护 `source-index/2.1.0`（含 `provenance`、`read_scope`/`gap_scope` 盲区与分析箱 `verified_analysis` 继承），核心数值改写时按需局部复核；全面独立事实审计由 `planners-bypage` 负责 |
| `planners-bypage` | 接收 `<Project>/.planners/` 下的 `storyline.md`、`project-memory.md` 与 `source-index.json`，扩写为可编程 PPT 逐页稿并完成全面核查 |

## 架构约束

- 新项目主线只有一个文件：`.planners/storyline.md`，结构与提案语义规则归属 [Storyline 格式](../contracts/storyline.md) 与 `scripts/validate-storyline-doc.mjs`。
