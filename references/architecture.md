# Proposal 的职责与接口

日常执行以 [SKILL.md](../SKILL.md) 为准；本文件仅记录模块间职责与接口边界。

| 所属方 | 职责与接口 |
|---|---|
| `planners-proposal` | 理解项目、推动高摩擦研讨、撰写 `.planners/storyline.md`（每页一句主张 + 支撑 + 轻量出处）、维护 `.planners/project-memory.md` 与轻量 `source-index.json`（`2.1.0`） |
| `sparkling` / `storytelling` / `slide-copy` | 分别承接业务卡点研讨、叙事推进节奏、单句主张与标题链打磨 |
| `planners-methods` | 可选增强的开源工作方法引擎（按 [SKILL.md](../SKILL.md) 起稿前优先运行 `list` 扫目录挑读 3–5 篇活页，按需辅以 `query` 定向查词），从独立知识包获取策略方法、叙事配方、平台/品类经验与避坑红线；未安装或未绑定时自动跳过，不设门禁 |
| `planners-note` | 独立、协议无关的通用 Markdown 协作编辑器（基于 ProseMirror 所见即所得前端、旁路锚定、三路合并、版本历史、会话租约唤醒与行内 `replace`/`flag` 建议）；经 `review-backend.json` 接入 `planners-review-core`，详细契约见 [Planners Note](https://github.com/thePlannerIvan/planners-note) |
| `planners-fact-check` | 统一通过 `planners-fact-check/scripts/fact-check.mjs` 管理来源台账（Source Index）与独立事实核查；Proposal 阶段经 `ledger` 维护 `source-index/2.1.0`（含来源等级、已读范围/未读缺口与通过 `import-analysis` 继承的可继承的分析结果 `verified_analysis`），核心数值改动时按需局部复核；全面独立事实核查由 `planners-bypage` 负责 |
| `planners-bypage` | 接收 `<Project>/.planners/` 下的 `storyline.md`、`project-memory.md` 与 `source-index.json`，扩写为适合排版的 PPT 逐页正文并完成全面核查 |

## 架构约束

- 新项目主线只有一个文件：`.planners/storyline.md`，结构与提案语义规则归属 [Storyline 格式](../contracts/storyline.md) 与 `scripts/validate-storyline-doc.mjs`。
