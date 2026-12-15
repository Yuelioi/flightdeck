# Matt Pocock skills 对 Flightdeck 知识分层的参考

调研时间：2026-10-20。对象是 [mattpocock/skills](https://github.com/mattpocock/skills) 当前 `main`（查询时 HEAD `5beb35b`）的原始 skill 和配套文件。本仓库 `references/mattpocock-skills/` 是 2026-07-16 的 `9603c1c` 旧副本；例如旧版 `diagnosing-bugs` 有 post-mortem，而当前版 Phase 6 只有 cleanup。因此下文以在线当前版为准。

## 实际存在的机制

| 关注点 | Matt 的实际做法 | 对 Flightdeck 的判断 |
| --- | --- | --- |
| 独立的长期经验目录 | [`triage/OUT-OF-SCOPE.md`](https://github.com/mattpocock/skills/blob/main/skills/engineering/triage/OUT-OF-SCOPE.md) 明定项目根目录 `.out-of-scope/`：按**被否决的概念**一事一文，记决定、耐久理由和历次请求；新请求在 triage 时按概念相似度查旧记录。维护者重议时更新或删除旧文件。[`triage/SKILL.md`](https://github.com/mattpocock/skills/blob/main/skills/engineering/triage/SKILL.md) 限定只有被否决的 enhancement 进入此目录；已实现功能和否决的 bug 不进入。 | 这是“为了明确检索意图，给一类经验单独文件夹”的直接例证，但它**不是**错误解法库。Flightdeck 可借鉴“按可复用概念而非按会话建条目”“入口限定写入时机”“下次同类事件先查”“决定改变时修订旧记录”。 |
| 问题诊断与沉淀 | [`diagnosing-bugs/SKILL.md`](https://github.com/mattpocock/skills/blob/main/skills/engineering/diagnosing-bugs/SKILL.md) 要求建立可重现的红灯反馈、缩小问题、提出可证伪假设、修复并运行原场景。当前 Phase 6 要清理调试物，并在 commit/PR 信息中写明正确原因，让下位调试者学习。它**没有**规定将高代价解法写入通用 `mistakes/` 或 `troubleshooting/` 目录。[`retro/SKILL.md`](https://github.com/mattpocock/skills/blob/main/skills/engineering/retro/SKILL.md) 复盘会话，建议改导航、自动检查、编码标准和信息获取方式；机械错误优先变成确定性检查。 | Flightdeck 的故障库是新增设计，不能称为 Matt 已有机制。可借鉴其“先验真因、保留能检测复发的反馈”以及“可机械预防的错误优先修检查，不仅写文章”。复盘建议和故障解法也应分开。 |
| 普通知识与架构决策 | [`domain-modeling/SKILL.md`](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/SKILL.md) 把领域词汇放 `GLOSSARY.md`，把难以逆转、难以直观理解且经过权衡的决定放 `docs/adr/`，并要求陈述与代码交叉核对；Glossary 不放实现细节。它按上下文设置 `GLOSSARY-MAP.md` 与各上下文的 glossary/ADR，文件按需创建。[`domain.md` 模板](https://github.com/mattpocock/skills/blob/main/skills/engineering/setup-matt-pocock-skills/domain.md) 规定探索前读相关词汇和 ADR，发现冲突要显式指出。 | 支持把“稳定概念/决策理由”和“当前实现事实”分开。这里有消费时的人工核对，没有源码锚点漂移检测、版本号绑定或自动重写架构文档；Flightdeck 若要这些能力，需要另行设计。 |
| 参考资料和入口 | [`writing-for-agents/SKILL.md`](https://github.com/mattpocock/skills/blob/main/skills/productivity/writing-for-agents/SKILL.md) 区分内联步骤、内联参考和经指针才读取的独立参考；指针要写明何时读取。它要求同一含义只有一个权威位置，环境可直接查出的事实通常不必复制成文档。[`research/SKILL.md`](https://github.com/mattpocock/skills/blob/main/skills/engineering/research/SKILL.md) 则要求把一手来源调研写成仓库已有惯例位置的一份带引用 Markdown。 | 为 `flightdeck/references/` 的“资料按需读、由简短入口指向、单一正文来源”提供原则；Matt 没有规定每个仓库必设一个通用顶层 `references/`。 |
| 长期工作状态 | [`handoff/SKILL.md`](https://github.com/mattpocock/skills/blob/main/skills/productivity/handoff/SKILL.md) 将对话压缩为另一个 agent 可读的临时交接文档，引用已有 spec/plan/ADR/issue/commit 而不复制；其工作流还用 issue tracker、可选本地 `.scratch/`（见 [`setup-matt-pocock-skills/SKILL.md`](https://github.com/mattpocock/skills/blob/main/skills/engineering/setup-matt-pocock-skills/SKILL.md)）。 | 与 Flightdeck 的本地、持久 `work/` 生命周期不同，不宜直接套用；但“Work 只留状态与链接，长材料留在权威位置”一致。 |

## 对当前目录提案的推论

1. **接受专门目录这个方向。** `.out-of-scope/` 证明一类需要反复检索的经验可以有独立入口。Flightdeck 的 `troubleshooting/` 可以按症状或根因建条目，条目必须给出适用条件、诊断信号、已验证解法、失效条件和来源；未解决过程仍留在 Work。这里借的是组织机制，故障库本身是 Flightdeck 的新设计。
2. **沿用已有 Knowledge。** 可复用的架构指导仍可保存在 `knowledge/`；已有仓库文档保持原位置，由 Flightdeck 按需链接。涉及当前代码的结论应对照源码核验。Matt 的 skill 没有提供自动升级算法，不应把人工交叉核对写成自动同步能力。
3. **`references/` 负责证据和长材料。** 调研、外部规范、用户给的参照物及可复用资料从 Work 中分离，Work 只保留执行指针。经验证而变成“以后怎么做”的内容应移到 Knowledge 或 Troubleshooting，参考材料保留为证据，避免同一结论复制多份。
4. **下次遇到阻塞时形成明确触发。** 先按症状查故障目录，再核对版本/环境及当前源码；查到的条目是候选解法，不是当前正确性的保证。这一检索规则需要 Flightdeck 自己写入 skill/入口，Matt 的通用 `diagnosing-bugs` 没有同等要求。

## 边界

Matt 的 `.out-of-scope/` 是项目范围决定库，不是 `mistakes/`；`retro` 是环境改进建议，不是故障百科；`writing-for-agents` 管的是指针和文档负担，不提供目录 taxonomy；`domain-modeling` 要求查代码矛盾，不提供版本绑定自动化。以上对 Flightdeck 的四点是综合推论，不是对 Matt skill 原文的复述。
