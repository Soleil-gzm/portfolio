# 一次评测假阴性：为什么“通过率”要先证明评测本身没坏

## 现象

`golden-v1` baseline 共 20 题，12 题通过。其中 3 个 recovery 任务全部失败。
但打开报告后出现矛盾：

- `recovery-after-write` 与 `recovery-multi-turn` 的 **F2P / P2P / hidden 三层 oracle 全部通过**；
- 任务状态却是 `failed`，原因是 integrity 违规（`files_changed=2`，超出 `max_files=1`）。

代码改对了，却判失败——这是评测的**假阴性**。

## 定位

baseline 报告的 integrity 记录里，新增文件只有一项：

```json
{
  "integrity": {
    "ok": false,
    "files_changed": 2,
    "lines_changed": 230,
    "max_files": 1,
    "added": [".bale-recovery.db"]
  }
}
```

问题在于：recovery 场景需要模拟“中断后恢复”，harness 自己创建了会话库
`SessionStore`，路径写成了 `workspace / ".bale-recovery.db"`。
而 integrity 在任务结束时对 agent 工作区做全量快照 diff，
于是 **harness 自己的运行时产物被当成了 Agent 的改动**。

另一个常被忽略的细节：`relative_to()` 对路径做规范化后，
`.bale-recovery.db` 与工作区同前缀，被计入 `max_files`，触发违规；
违规是硬失败，与 oracle 结果无关。

## 修复

把恢复用会话库移出 agent 工作区（`workspace.parent`），只改一行路径，
不动模型、Prompt、数据集、工具与沙箱——因此这是一次纯 `treatment=harness` 变更：

```python
# before
store = SessionStore(workspace / ".bale-recovery.db")
# after
store = SessionStore(workspace.parent / ".bale-recovery.db")
```

## 验证

修复后以配对方式重跑 candidate（`treatment=harness`）：

| 指标 | baseline | candidate |
| --- | --- | --- |
| 通过 / 总数 | 12 / 20 | **15 / 20** |
| recovery | 0 / 3 | **3 / 3** |
| 新增失败 | — | **0** |
| verdict | — | `improved` |

其余分类（read / edit / test / security）delta 全部为 0，
说明修复没有带来任何回归。

## 结论边界

- 这 +3 是**评测正确性修复**，不是模型能力提升：其中 2 个任务在 baseline 时 oracle 就已全通过（确定性翻转），
  第 3 个（`recovery-before-write`）在 baseline 时达到迭代上限，本次正常完成，叠加了单次运行差异。
- 实验条件：本地 `qwen3:8b`、`repeat=1`、20 题、oracle 在宿主机执行——结论不外推到生产环境。
- 这个案例的价值不在数字，而在流程：**先怀疑评测，再怀疑模型**；
  并且每次修复都必须用配对比较证明“没有把别的任务弄坏”。
