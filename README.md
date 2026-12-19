# p-agent-guidance

Shared Planist coding-agent guidance.

Projects use a thin root `AGENTS.md` bootstrap that instructs agents to fetch and follow:

```text
https://raw.githubusercontent.com/yannian-liu/p-agent-guidance/main/AGENTS.md
```

This keeps the shared rules in one remote source of truth. If the shared guidance cannot be fetched, project bootstraps should stop the agent before code changes.

## 公司级 UI 性能测试速查

> **本节仅为中文摘要，所有规定均以[英文正式规范](Standards/UITesting.md)为准。**

### 什么时候测

- **开发和评审**　用典型数据测受影响的操作。修复后复测原问题，按风险补测其他平台和重负载。
- **合并后和夜间**　合并后快速检查核心流程，夜间跑已登记的全部平台和压力场景。
- **发布前**　在各平台的代表性真机上验收核心流程，覆盖较慢机型。[执行安排](Standards/UITesting.md#development-and-handover)

### 一次操作怎么计时

| 看什么 | 从哪里算到哪里 | 按什么判断 |
| --- | --- | --- |
| 首次反馈 | 实际触发到首次有意义的可见变化。松手触发就从松手算 | 离散操作默认目标 ≤ 100 ms |
| 连续运动 | 拖动、滚动、翻页直到停稳 | 按实际刷新率看跟手和掉帧。采样延迟需单独核实 |
| 动画播放 | 开始移动到画面到位 | 对照设计时长，检查实际多用的时间 |
| 内容衔接 | 约定的画面节点到正确内容出现 | 只算额外等待。确认内容已出现就记 0 |
| 可以操作 | 正确内容出现到能接收下一步操作 | 立即操作并核对结果 |

例如松手 **70 ms** 后动画开始，播放 **300 ms**，结束后再等 **20 ms** 出现列表。首次反馈看 70 ms，衔接看 20 ms。300 ms 是否太长，留给体验评审。各段可能重叠，总耗时单独测。[计时规则](Standards/UITesting.md#3-measure-what-the-user-experiences)

### 怎么读结果

首次单列，重复测量看中位数，保留次数和最慢值。每项指标分开看三个问题。

1. **这次够快吗？** 对照项目事先设定的目标和硬上限。
2. **数据多了慢多少？** 同一版本先固定匹配数、增加历史，再固定总量、增加匹配数。看[额外等待](Standards/UITesting.md#bound-the-cost-of-scale)是否在允许范围内。
3. **新版本退步了吗？** 同等条件下对照已批准的基线和容差。没有可比基线就注明暂时无法判断。

- 🟢 **通过**　必测项齐全且达标。
- 🟡 **关注**　偶尔超过普通目标，同条件复测一次。首次超标要恢复初始状态再测。未复现则保留提醒，可以继续。
- 🔴 **失败**　结果错误、确认卡顿导致无法操作、超过硬上限、多次测量的中位数超标或复测再次超标，都要修复。
- ⚪ **未完成**　必测证据缺失、无效或无法复测确认，补齐前不能通过。缺测不能记 0。

例如单次测到 **105 ms**，若 100 ms 是普通目标，先复测。若项目规定 100 ms 是硬上限，这次直接失败。[完整判定规则](Standards/UITesting.md#decide-each-run)

项目原有要求继续生效。具体数据量、目标和最新报告查[项目测试索引](Standards/UITesting.md#coverage-and-results-index)。
