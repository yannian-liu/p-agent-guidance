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

- **开发和评审**　用典型数据测受影响的操作，复测原问题。按风险补测其他平台和重负载。
- **合并后**　快速检查核心流程。夜间跑已登记的全套场景。
- **发布前**　各平台用代表性真机验收，覆盖较慢机型。[执行安排](Standards/UITesting.md#development-and-handover)

性能验收用真机和优化构建，关闭调试器、覆盖率和 Sanitizer。模拟器只做功能验证、排查和趋势对比。

### 一次操作怎么计时

| 测什么 | 从哪里算到哪里 | 怎么看 |
| --- | --- | --- |
| 首次反馈 | 实际触发到有效反馈。松手触发就从松手算 | 离散操作默认 ≤ 100 ms。动画起动也要达标，不能用高亮代替 |
| 连续运动 | 拖动、滚动、翻页或动画开始到停稳 | 按实际刷新率看跟手和掉帧。采样延迟不能单独证明卡顿 |
| 动画播放 | 开始移动到画面到位 | 对照设计时长，检查意外延长 |
| 内容衔接 | 约定的画面节点到正确内容出现 | 只算额外等待，确认内容已出现才记 0 |
| 可以操作 | 正确内容出现到能接收下一步操作 | 立即操作并核对结果 |

例如松手到动画起动 **70 ms**，播放 **300 ms**，结束到列表出现 **20 ms**。300 ms 是否太长交给体验评审。加载提示只算反馈，结果何时可用也要设目标。各段可能重叠，总耗时单独测。[计时规则](Standards/UITesting.md#3-measure-what-the-user-experiences)

### 怎么读结果

预先确定样本数、目标和硬上限。首次单列，重复耗时看中位数，保留超标次数和最慢值。流畅度看掉帧或卡顿。

1. **这次够快吗？** 对照目标。硬上限逐次检查，等于上限算达标。
2. **数据多了慢多少？** 同版本同设备，先保持匹配项不变、增加历史，再固定总量、增加匹配数。检查[额外等待](Standards/UITesting.md#bound-the-cost-of-scale)和实际耗时。
3. **新版本退步了吗？** 同条件对照基线和容差。无可比基线就注明无法判断。缺少本阶段必需的基线则判未完成。

按单次判断的普通目标超标，同条件复测一次。首次操作先重置，压力测试也重测对照组。组内不单独重测慢样本。多项结果按表中顺序判定。[判定规则](Standards/UITesting.md#decide-each-run)

| 结果 | 怎么处理 |
| --- | --- |
| 🔴 失败 | 结果错误、确认应用超时或卡死、超过硬上限、整组超标或单次超标复现，必须修复 |
| ⚪ 未完成 | 必测证据缺失、无效或无法复测确认。缺测不能记 0，样本不足不能用中位数下结论 |
| 🟡 关注 | 单次超标未复现，或组内有慢样本但整体达标。保留提醒，可以继续 |
| 🟢 通过 | 必测项齐全且达标 |

目标 **100 ms**，首次 **105 ms**，重置后 90 ms，标黄。重复三次 85、90、105 ms，中位数 90 ms，也标黄。如果 100 ms 是硬上限，任一次 105 ms 都标红。

项目原有要求继续生效。数据量、目标和最新报告查[项目测试索引](Standards/UITesting.md#coverage-and-results-index)。
