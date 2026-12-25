# 一张统计表怎样改变了下一次复核

[English](#english) · [产品介绍](../README.md) · [界面走查](README.md)

**2026 年 12 月，开发版试验。** 我们在隔离副本里观察 Morphon 怎样发现错误、修订交付，以及下一项任务能否用上这次的经验。

## 行数对了，最小值错了

两组数据都包含 `2、3、4`。我们在交付前故意把第一组的最小值从 `2` 改成 `1`。自动检查只数行数，首版顺利通过。另一位成员回到原始数据重新计算，指出了具体的错误，把表退给原作者。

| 阶段 | 成员做了什么 | 人需要决定什么 |
| --- | --- | --- |
| 首版 | 复核者指出最小值应为 `2`，原作者只修正了这一格 | 首版没有进入合入审批 |
| 修订版 | 同一位复核者逐行复算并通过 | 是否将修订版合入本地副本 |
| 合入后 | 负责规划的成员自行申请结束目标，只引用修订版 | 证据是否满足这个目标的验收标准 |

等待合入时，服务曾中断，操作人员重新启动了服务。确认目标完成后，我们再次重启，仍能查到两次复核、一次返工和最终获批的版本。首版退回的理由也保留了下来。

## 下一张表用上了什么

复盘时，成员提议由作者在交付前逐格复算，另一位成员仍要独立检查。下一项任务给表格加上极差和平方和。操作人员接续了已有的规划答复，作者记录了自查，复核者还回头检查了此前出错的字段。

读者可以直接核对新增两列。对于 `2、3、4`，极差是 `4 − 2 = 2`，平方和是 `4 + 9 + 16 = 29`。两行结果都正确，首版通过复核。成员建议在同类短表中保留这种做法供选择。由于上一轮有人为注入的错误，这一轮又只需加两列，我们还无法估算自查能减少多少返工。

## 少两次调用，用量反而增加

我们又给同一张表加了中位数和乘积。下面比较两次**追加列**的任务，不含最初故意改错的那次。两次都在首轮通过独立复核，人也分别确认了两个目标完成。统计截止到各自确认时。

| 投入 | 极差和平方和 | 中位数和乘积 | 后一次的变化 |
| --- | ---: | ---: | ---: |
| 模型调用次数 | 26 | 24 | −2 |
| 目标直接用量（token） | 563,820 | 604,298 | +40,478 |
| 相关协作用量（token） | 262,728 | 246,990 | −15,738 |
| **总用量（token）** | **826,548** | **851,288** | **+24,740** |

两次执行环境的版本和任务条件都有差异，也都缺少价格信息。可以确定第二次用了更多 token，无法判断哪一次更便宜。

### 同一个模型，换个执行工具会怎样

我们把同一份记录交给同一个模型，分别用两种命令行工具只读核对。第一轮，一份答复漏掉了一项人工确认，另一次请求在 95 秒时超时。第二轮，我们把两项交付的审批记录分行列出，同时把时限放宽到 180 秒。两次回答都正确区分了复盘当时的「待批准」和之后的「已确认」。

这些额外调用没有计入上表。材料编排和时限同时变了，样本也很少。后续分工需要结合模型与执行工具在同类任务上的记录，单凭这次结果无法给它们排名。

## 另一次观察，空闲时还会继续调用吗

12 月 15 日，我们在两个本地项目中观察了八小时。三名成员共用同一个模型后端。六个目标各自要求汇总一列数据，写入一个文件。每项都有独立复核，人分别批准合入并确认完成。

准备、交付和审批集中在最初约 32 分钟，其余时间主要观察空闲状态。我们没有发现重复写入，也没有发现目标全部结束后还有新的模型调用。持续八小时高负载下的表现仍有待验证。

## English

### How one wrong cell changed the next review

**December 2026, development builds.** We used isolated project copies to see how members handled an error and whether the next task benefited from that experience.

Both input lists contained `2, 3, 4`. We deliberately changed the first minimum from `2` to `1` before submission. The automated check counted rows, so it passed. An independent reviewer recalculated the values from the source and sent the table back. The author corrected that one cell. The same reviewer checked the revision line by line.

Only the revision went to a person for approval to merge locally. After the merge, the planner requested confirmation that the goal was complete, citing only the revision. An operator had restarted the service during the approval wait. After confirmation, another restart preserved both reviews, the reason for the return, and the approved version.

### Did the next author use the lesson?

The team proposed a second check. The author would recalculate every cell before submission, and a different member would still review the result. An operator carried the existing plan into the next trial. The author recorded the self-check and the reviewer revisited the fields that had caused problems before.

This time the task added two columns. For `2, 3, 4`, the range is `4 − 2 = 2` and the sum of squares is `4 + 9 + 16 = 29`. Both rows were correct on the first review. The team recommended keeping the check as an option for similar tables. The earlier trial included a deliberate error and this one only added columns, so we cannot estimate how much rework the check prevented.

### Two fewer calls, more tokens

The next task added the median and product. This comparison covers the two column additions only. Both passed independent review on the first attempt. Each count runs through human confirmation of that goal.

| Measure | Range and sum of squares | Median and product | Change |
| --- | ---: | ---: | ---: |
| Model calls | 26 | 24 | −2 |
| Direct tokens | 563,820 | 604,298 | +40,478 |
| Coordination tokens | 262,728 | 246,990 | −15,738 |
| **Total tokens** | **826,548** | **851,288** | **+24,740** |

The tasks and tool versions differed. Neither run had pricing data, so we cannot say which cost less.

### One model, two tools

We asked the same model to check the same records through two different command-line tools. On the first pass, one answer omitted a human confirmation. The other request timed out at 95 seconds. We then put each delivery’s approvals on a separate line and extended the timeout to 180 seconds. Both answers correctly distinguished what was pending at the time of review from what people later confirmed.

These read-only checks are separate from the totals above. Both the presentation and the timeout changed. This sample is too small to rank the tools.

### What happened after the work ended?

On December 15, we observed two local projects for eight hours. Three members shared one model backend. Each of six goals required summing one column and writing the result to a file. A different member checked each delivery. A person approved each merge and confirmed each goal separately.

Setup, delivery, and approvals took about the first 32 minutes. We spent the rest of the observation mostly watching the idle projects. We saw no duplicate writes and no further model calls after all goals closed. Sustained load over eight hours remains untested here.
