# 阻塞经验的记录与复用：公开 agent skill 调研

调研时间：2026-10-20。范围是公开产品文档与 skill 作者自己的源文件；以下描述的是它们的设计，不代表效果已经过独立测试。

后续设计决定见 [ADR-0032](../adr/0032-optional-libraries-separate-evidence-and-guidance.md)：
采用按需创建的顶层 `troubleshooting/`，而不是本笔记初步建议的 Knowledge 子目录。

## 结论

类似机制确实存在，但常见实现分成两层：**事件记录**保存失败、纠正和处理过程；**可复用指导**提炼下次遇到同类情境时该检查和采取的动作。Flightdeck 已分别有 Work 和 Knowledge，因此更适合在现有两层之间增加“遇到阻塞时检索、解决后筛选提炼”的规则，而非另建一套与 Work 并列的事件日志系统。

## 六个直接参考

| 来源 | 记录触发及形态 | 下次如何取用、控制质量 | 对 Flightdeck 的启示 |
| --- | --- | --- | --- |
| [pskoett 的 self-improvement skill](https://github.com/pskoett/pskoett-ai-skills/blob/main/skills/self-improvement/SKILL.md) | 用户纠正、知识过时、发现更好办法等进入 `.learnings/LEARNINGS.md`；错误进入 `ERRORS.md`。条目含情境、问题、建议动作和来源；活跃故障由另一个 self-healing skill 处理。 | 大任务前或进入有旧经验的区域时复查；先搜类似条目并链接/更新。经过解决、跨任务复现的经验可浓缩为项目规则；其当前版本还定义了重复次数等提升门槛。 | “现场过程”与“长期规则”分开很有用；日期编号、状态、固定重复次数和多份日志则会给 Flightdeck 已有 Work/Knowledge 增加维护负担。 |
| [4444J99 的 continuous-learning-agent skill](https://github.com/4444J99/a-i--skills/blob/main/skills/development/continuous-learning-agent/SKILL.md) | 明确区分 journal（发生了什么、试了什么、证据）和 policy delta（遇到可识别事件时未来行为如何改变）。示例包含错误、根因、修复、适用触发与验证。 | 要把经验称为“学习”，须形成行为变化；对既有记忆系统优先复用，避免另开 journal。 | 适合定义收录标准：记录不能止于“这次很难”，必须给出下次可识别的症状和行动。其“所有经验都提炼政策”的力度不宜照搬到普通仓库 Knowledge。 |
| [CivicActions 的 lessons-learned skill](https://github.com/CivicActions/ai-runbook-jh/blob/main/skills/lessons-learned/SKILL.md) | 完成有分量的 ticket、阶段或项目时反思成功、阻塞、根因、下次做法。明确“一主题一文件”，而非“一会话一文件”；相同主题更新旧文件。 | 主题文件便于以后精准找到；有流程影响的结论再传播到项目已有的知识或规则位置。 | 应按问题主题聚合、更新旧条目，不保留会话流水账。它是阶段复盘，不提供“阻塞当下先查”的完整机制。 |
| [SomeStay07 的 memory skill](https://github.com/SomeStay07/claude-memory-skill/blob/main/SKILL.md) | 从对话更新/反思记忆；写入前问：忘记它会否造成 bug 或浪费、是否项目特有、是否已存在。每条只讲一个问题；一个主题只有一个权威位置。 | 支持去重、矛盾检查、过时检查；跨层以短引用而非复制详情。明确排除一次性任务说明和能从代码直接看出的内容。 | 为 Knowledge 入库设置轻量质量门槛，并在检索时核对当前代码/依赖。它的多层记忆架构和固定字数阈值不必复制。 |
| [Claude Code 官方 auto memory 文档](https://code.claude.com/docs/en/memory) | 保存用户纠正、偏好及代码/Git 无法直接推导的信息；不会每会话都保存，明确跳过可直接从代码推导的调试修复。`MEMORY.md` 是简短索引，细节在主题文件。 | 每会话加载索引，主题文件按需打开；索引过大时合并或移除过时条目。 | 索引与主题文件的惰性加载可参考；但其 auto memory **不**把一般 debugging fix 当作自动保存对象，所以不能当成“所有阻塞解法都应写入”的依据。 |
| [GitHub Copilot Memory 官方文档](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory) | 记住仓库事实和个人偏好，仓库事实有代码引用。 | 发现相关事实后对当前分支核验引用，只有验证成功才使用；未用的记忆会自动过期。 | 对版本敏感的排障条目，应先核对当前环境/实现，再沿用旧法。28 天自动删除是 Copilot 产品策略，不适合照搬为本地 Knowledge 保存期。 |

## 与事故复盘的边界

[GitHub awesome-copilot 的 incident-postmortem skill](https://github.com/github/awesome-copilot/blob/main/skills/incident-postmortem/SKILL.md)限定生产事故、严重退化或重大未遂事件，收集时间线、影响、根因和行动项，并明确排除没有学习价值的小 bug。它展示了“先确认事件已解决、证据可核对、具有学习价值”的收录门槛；其完整事故模板太重，不适合作为每个开发阻塞的排障条目模板。

## 对当前 Flightdeck 的具体建议

1. **名称与位置**：若单独成类，用 `flightdeck/knowledge/troubleshooting/`；`mistakes` 会把环境故障和用户提供的解决方案都归为个人失误。也可先不建空目录，等首个有价值的条目出现再创建。
2. **阻塞时检索**：出现可描述的症状、重复失败或调查成本开始升高时，查 Knowledge 索引及相关主题条目；不要为了每个小错误扫遍全库。命中旧条目后核对其适用条件与当前源码、版本、环境，再采用解法。
3. **处理时记录**：当前 Work 保留失败尝试、用户建议、未证实猜测和验证证据。用户给出的解决方案也应先验证；若无法验证，应明确标为未验证，暂不升级为通用指导。
4. **解决后提炼**：只有能够帮助未来识别并解决同类问题、且在本次情境已验证的结论进入 Knowledge。条目简要写明症状/触发、适用边界、根因或关键诊断、有效做法、验证方式和原始 Work/源码链接；按主题更新现有条目。
5. **保持单一权威**：若结论是所有工作都必须遵守的规则，放入仓库指令、测试或验证器；Knowledge 可解释原因并链接权威位置。若是一个仍未解决的异常，留在 Work，不写成已知解法。

这里的“按阻塞检索”和字段建议是对以上来源及 Flightdeck 当前 Work/Knowledge 结构的综合推论，不是任何外部 skill 的原文规则。
