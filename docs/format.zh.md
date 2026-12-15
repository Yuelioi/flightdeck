# 编写 Flightdeck 交接记录

[英文指南](format.md) · [示例工作台](../examples/deck/README.md)

使用普通 Markdown。下一次会话应能看懂要交付什么、哪些已有证据、接下来可以做什么。
一次能完成的短任务直接处理。

## Deck 和 Work 总目录

有第一个需要交接的目标时，创建 `flightdeck/deck.md`、`flightdeck/work/index.md` 和一份工作记录。
在仓库根目录忽略 `/flightdeck/`，核对工作台未受 Git 跟踪。保留项目已有指令。
需要补入口时，可参考[仓库指引](../plugins/flightdeck/skills/flightdeck/references/navigation.md)。

```markdown
# Flightdeck

Flightdeck version: 3.1.0

## Focus

- [发布说明](work/release-notes/work.md)

## Project links

- [工作总目录](work/index.md)
```

创建时使用已加载插件的完整版本，包含构建号。独立安装的技能使用 `metadata.version`。
普通操作保留原值，只有[升级验证通过](upgrade.zh.md)后才刷新。

在 `work/index.md` 中按用途链接每份记录，参见[总目录示例](../examples/deck/flightdeck/work/index.md)。
已结束和未关注的 Work 也从这里查找。已有的目录概述可以继续链接工作记录。
有多条路径需要选择时再加其他索引。摘要只说明稳定用途，状态、证据和日期留在工作记录。
移动文件时核对实际入链和出链。

## 简单记录

[完整示例](../examples/deck/flightdeck/work/release-notes/work.md)只需一份 `work/release-notes/work.md`。
写清以下四个问题即可。

| 标题 | 读者需要知道什么 |
| --- | --- |
| Goal | 要达成什么结果？如何验收？验收条件另有归属时直接链接。 |
| Status | 工作处于 `Open`、`Finished` 还是 `Stopped`？ |
| Current | 哪些事实已经成立？写明相关证据、约束或具体阻塞原因。 |
| Next | 从哪里接手？写一个具体动作，直接链接必要材料。终态填 `None`。 |

背景资料可以放在 References。实际并行时，职责不清才补 Scope。核对对方与本项交叉的职责，
不执行对方的 Next。修改共享文件之前重新读取，保留无关改动。

## 何时拆分记录

| 需要 | 记录位置 |
| --- | --- |
| 较长的稳定约束或决定 | 从工作记录链接 `context.md`，眼下必须遵守的约束仍在记录中点明。 |
| 阶段顺序、依赖或较多验收条件 | 写入 `plan.md`。路线变化时调整，实测结果留在 Work 或 Slice。 |
| 某个阶段要单独交接 | 从 Work 或 Plan 链接 Slice，写明 Outcome、Current 和 Next。Work 的 Next 指向正在做的阶段。 |
| 路线尚不确定 | 记录问题、所需证据和下一项调查。实施目标仍需交付和验证。 |
| 只服务当前目标的资料 | 从 Work 引用规格、评审或研究，按需放入本项的 `references/`。 |

例如，[CSV 导出记录](../examples/deck/flightdeck/work/add-csv-export/work.md)把验收条件放在 Plan，
把下载接口交给单独的 Slice，并从该阶段链接输出约定。按当前实施或验收需要读取即可。

## 恢复与收尾

优先匹配指定目标，其次沿用本会话已经选定的 Work。两者都没有时可直接恢复唯一 Focus。
其他情况按用途查找，仍有多个候选才询问一次。核对所选记录、相关约束与实际改动，
保留上次保存之后已完成的工作。恢复执行已放下的 Open Work 时，把它加回 Focus。
列举、查历史或只读审查都不改工作台。只问进度时，区分文件现状和已经验证的结果，
除非用户要求执行检查，否则不运行待验收的测试。Next 涉及精确文案或数值时，指向 Goal
或链接到原始来源，避免重复抄写。

从 Next 开始，在授权范围内推进到目标达成。用户限定了本轮停止位置时按要求停下。
一条路径失败可换方法，变更交付目标须经用户同意。某项待决时先做完不受影响的部分。
如果能避免下一次重复试错，在 Current 写明失败的方法、证据和重试条件，恢复时再核对条件是否改变。

例如，某项导出测试需要客户提供样本，仍可先完成独立的表头检查。
记下哪项测试缺少样本、收到后怎样重跑。必要检查通过前保留 Open。

到达里程碑或切换会话前，保存有变化的交接内容。只保存或今天收工时保留 Focus 并停止执行。
明确要求放下某项工作时，只移除这一项快捷入口，状态仍为 Open。

交付时对照整个目标检查结果。缺少证据、检查失败、决策未定或明确要求的审核仍未完成时，
保持 `Open` 并写明可执行的下一步。全部满足后记录证据，直接标记 `Finished`，无需例行确认。
只有明确取消或替代尚未达成的目标时才用 `Stopped`。两种终态都保留原文件和总目录入口，
Next 写 `None`，仅移除该项 Focus。保存或改变状态都不授予 Git 写入或发布权限。

## 项目资料

从直链或匹配的摘要进入相关资料。有第一条有用内容时才建库，同一结论只维护一处。

- `knowledge/` 保存已验证的可复用实践。保留仍有价值的版本及各自适用范围。
  可选的核验日期和 Git 基线以实际检查为准，注明未提交的差异。详见[知识维护](../plugins/flightdeck/skills/flightdeck/references/knowledge.md)。
- `troubleshooting/` 记录症状、条件、原因、解法、证据和限制。复用前先核对当前环境。
- 根 `references/` 保存有来源的共享证据。未解决的问题留在所属 Work。
  代码、项目文档和外部记录保持原位并链接，保留存档原文。
