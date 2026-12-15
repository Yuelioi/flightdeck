# Flightdeck

[English](README.md)

Flightdeck 把项目目标、进度和下一步保存在本地 Markdown 文件里。换个会话，直接说出要继续的任务，
AI 就能对照原目标核对文件，从上次停下的地方接手。Codex 和 Claude Code 共用同一份技能。

## 在 GPT-6.3 Astra 中使用 Flightdeck 3.1

Flightdeck 3.1 已适配 **GPT-6.3 Astra**，并在 Codex CLI 0.178.0 上实测。
按[本地使用](#本地使用)安装并配置仓库入口后，在项目目录运行 `codex --model gpt-6.3-astra`。
可以在三个不同的会话里这样试。

1. **记下目标**。“用 Flightdeck 记下 CSV 导出任务。只导出筛选后可见的订单。今天先保存，不改代码。”
2. **查看进度**。“CSV 导出做到哪了？只读查看。” Codex 会核对已有记录和实际文件，不运行待验收的测试，也不改文件或 Focus。
3. **继续交付**。“继续 CSV 导出。” Codex 会找回原来的筛选要求，在授权范围内完成任务并验证结果。

**Next** 指明从哪里接手。想让它提前停下，可以说“只检查 CSV 表头，查完就停”。
如果有一项缺少你提供的材料，Codex 会先做完不受影响的部分，记下还缺什么，下次继续时再检查材料是否已补齐。

## 从一份记录开始

短任务直接做。需要跨会话接续时，再让 Flightdeck 记下目标。首次交接会在 Git 忽略的本地工作台创建三个文件。

```text
flightdeck/
  deck.md                   # Focus 快捷入口和项目链接
  work/
    index.md                # 按用途查找全部 Work
    release-notes/work.md   # 这个目标的恢复记录
```

以后每个简单目标只需新增一份 `work.md`。在 **Goal** 写目标和验收条件，在 **Status** 标明状态，
在 **Current** 留下证据或阻塞原因，在 **Next** 写一个可执行的动作。
[同一工作台](examples/deck/README.md)里有[单文件交接](examples/deck/flightdeck/work/release-notes/work.md)
和[分阶段的 CSV 导出](examples/deck/flightdeck/work/add-csv-export/work.md)两种示例。

## 可以这样说

| 请求 | 会发生什么 |
| --- | --- |
| “用 Flightdeck 开始做 CSV 导出，下载结果要符合当前筛选条件。” | 复用匹配的 Work，或记录新目标并加入 Focus 和总目录，然后开始执行。 |
| “还有哪些工作没做完？” | 从总目录和工作记录列出未完成的任务，包括已移出 Focus 的工作。 |
| “今天就到这里，保存一下。” | 写下实际进度和下一步，保留 Focus，停止执行。 |
| “先放下导出，继续写发布说明。” | 只移除导出的快捷入口，把发布说明放回 Focus 继续执行。导出仍为 Open。 |
| “最终文案要等我审核后才能结束。” | 即使其他检查通过，也会保留待审核状态。 |
| “导出接口即将下线，取消这项工作。” | 记下取消原因，保留已有文件供日后查阅。 |

新会话优先匹配指定目标，只有一个 Focus 时可以直接说“继续”。仍有多个候选时才询问一次。
Focus 可同时保留多项工作。实际并行时，向每个会话说明职责，核对交叉范围，保留对方的改动。

整个目标和必要检查通过后，直接标记为 `Finished`。检查失败、缺少证据或仍需指定审核时保持 `Open`。
明确取消或替代未达成的目标才标记为 `Stopped`。两种终态都在原记录中保留结果，Next 写 `None`，
只移除这一项 Focus。变更交付目标前会征求你的同意。保存和结束工作都不会自动提交或发布。

## 任务变复杂时

- Codex 的 [Persistent 模式](https://learn.chatgpt.com/docs/long-running-work)可让当前会话连续执行多个阶段或等待输入。
  Flightdeck 负责保留下一次会话需要的交接记录。保存 Work 不会开启该模式或启动后台任务。
- 需要说明顺序、依赖与验收时，链接 `plan.md`。较长的稳定背景放在 `context.md`。
  需单独交接的阶段可以写成 Slice。路线不明时先写清待解决的问题和判断依据。
- `knowledge/` 保存已验证的实践，`troubleshooting/` 保存排障经验，`references/` 保存共享证据。
  复用旧解法前核对当前环境。可以直链相关正文，有多个方向需要选择时再建目录概述。
- 项目文档、代码与外部记录保留在权威位置，由 Work 引用。公开示例使用虚构内容，放在本地工作台之外。

## 本地使用

**从旧版更新本仓库时**，如果在根目录 `flightdeck/` 里保存过个人记录，请先备份，再拉取 3.1。
这次更新会移除原先由 Git 跟踪的工作台文件。安装插件不会改动其他项目的工作台。

将本仓库注册为 Codex 的 `flightdeck-local` 市场后，运行以下命令安装。

```text
codex plugin add flightdeck@flightdeck-local
```

本地开发时，Claude Code 可在仓库根目录直接加载同一份插件。

```text
claude --plugin-dir plugins/flightdeck
```

安装后新开会话。已有工作台按需单独升级。Deck 标题下的版本记录创建或最近一次通过验证的升级，
日常恢复和保存都保留原值。

想直接说“今天收工”时，检查仓库指令是否已有 [Flightdeck 入口](plugins/flightdeck/skills/flightdeck/references/navigation.md#repository-entry)，
缺少时再补。没有入口也可以在请求里点名 Flightdeck，或在 Codex CLI 中用 `$flightdeck` 选择技能。

## 进一步阅读

- [格式与写作指南](docs/format.zh.md)
- [检查或升级工作台](docs/upgrade.zh.md)
- [架构决策](docs/adr/)
- [贡献说明](.github/CONTRIBUTING.md)与[安全策略](.github/SECURITY.md)
- [MIT 许可证](LICENSE)
