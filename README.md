# p-agent-guidance

Shared Planist coding-agent guidance.

Projects use a thin root `AGENTS.md` bootstrap that instructs agents to fetch and follow:

```text
https://raw.githubusercontent.com/yannian-liu/p-agent-guidance/main/AGENTS.md
```

This keeps the shared rules in one remote source of truth. If the shared guidance cannot be fetched, project bootstraps should stop the agent before code changes.

## 公司级 UI 性能测试速查

> **本节仅为中文摘要，所有规定均以[英文正式规范](Standards/UITesting.md)为准。**

Planist UI 测试规范适用于所有产品。先选用户动作，再确定要测的指标、测试条件和判定方法。一个动作可以产生多项测量，每项测量都可以独立检查版本回归。

### 先说明测什么

| 用户动作 | 需要观察什么 | 还要验证什么 |
| --- | --- | --- |
| 点击、长按、键盘或辅助功能激活 | 从真正触发动作到首次可见反馈。离散操作默认 100 ms 以内 | 反馈对应正确操作，目标控件确实能用 |
| 点击后播放动画并切换内容 | 首次运动、播放是否流畅、实际播放比设计多用多久、目标内容何时出现 | 内容提前出现时保留重叠证据。动画本身按设计播放 |
| 拖动、滚动、翻页 | 从有效移动开始检查跟手和连续运动，松手后单独检查惯性或吸附 | 停下后立即操作正确的项目，核对结果和返回位置 |

例如，松手选中筛选项后，选中条和列表可以同时更新。量起动时，从松手算到选中条首次移动。量衔接时，从选中条到位算到正确列表出现。若确认列表已经出现，额外等待记为零。列表一出现就开始量它多久能点开，哪怕选中条还在动。各段可能重叠，总耗时单独记录。[计时边界和动效规则](Standards/UITesting.md#3-measure-what-the-user-experiences)

### 再对同一个指标做三种判定

| 问题 | 比较对象 | 例子 |
| --- | --- | --- |
| 这次够快吗？ | 每个有效样本与该项硬上限 | 首次反馈 90 ms，满足默认 100 ms 上限 |
| 数据变多后慢了多少？ | 同一版本、同一设备，改变[数据规模](Standards/UITesting.md#1-make-data-scale-reproducible) | 保持筛选结果 150 条不变，把全库增加到 30,000 条，单独检查历史数据的影响 |
| 新版本退步了吗？ | 固定负载和环境，与[已批准的基线及容差](Standards/UITesting.md#identify-a-stable-improvement)比较 | 若该负载允许的回归上限为 80 ms，重复测量的中位数达到 90 ms 就发生了性能回退 |

**压力测试看额外多等了多久。** 例如，某项目允许耗时增加 25%，给这份余量设定 16.67 ms 的下限和 40 ms 的上限。对照耗时 120 ms 时，余量是 30 ms。重负载下用时 145 ms，多等了 25 ms，符合增长限制。若该项还有 140 ms 的硬上限，这次仍然失败。具体数字由项目登记。[不同耗时的计算示例](Standards/UITesting.md#bound-the-cost-of-scale)

### 最后分开读三种结果

- [验收结果](Standards/UITesting.md#decide-each-run)看通过、失败或证据不足。任何一次超出硬上限都会失败。
- [处理优先级](Standards/UITesting.md#describe-urgency-separately)用黄色提示关注、红色提示优先处理。缺测标灰，不能填零。
- 测试进度看哪些用例已跑、哪些平台仍缺测、基线积累了几批。

### 到哪里看项目现状

在各项目的[测试索引](Standards/UITesting.md#coverage-and-results-index)里按用户动作查平台、负载、门槛、测试函数和最新报告。测试函数定位实现，报告提供当前成绩。公司规范只保存通用方法和默认值。
