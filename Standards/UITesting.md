# Planist UI Testing Standard

Test the affected action with typical data. Verify the outcome and measure how long the user waits. Expand coverage for risky changes and before release.

[When to run](#development-and-handover) · [What to measure](#3-measure-what-the-user-experiences) · [How to decide](#decide-each-run)

These are Planist defaults informed by platform guidance. Before testing, specify the required cases, devices, data, sample counts, metrics, targets and any hard limits. Existing project requirements remain in force until explicitly changed.

## 1. Make data scale reproducible

Record both **matching items** and **total stored items**. Choose realistic product sizes. Fix the seed, ordering, starting position and display settings. Seed both views for switching. Include empty and small collections if behavior differs.

| Workload | Change | Compare with |
| --- | --- | --- |
| Typical | Use representative data | The agreed target |
| Long history | Keep the exact matches and add unrelated records | Typical |
| Dense collection | Keep the large total and increase matches | Long history |

### Bound the cost of scale

Use the same build and device. Set an allowance for extra wait in each comparison. Also check the absolute target under load. If performance drops sharply, try intermediate sizes, trace the work, prioritize visible content and verify deeper scrolling.

## 2. Exercise real interactions and assert outcomes

- Check existing coverage first. Use the full app for entry, routing and integration. Use a fixture host for controlled data, state variations and isolated timing. Keep test data, clocks and probes in test support.
- Use real input, verify the destination or recovery and perform the next action on the intended item.
- For scrolling and paging, verify what moved, where it settled and whether the next action works. Cover flicks, reversals, deep positions and updates during motion where relevant.
- Record the host and scope. Component measurements cover only that component. Measure in the full app when integration affects timing. Reuse routing checks when only data changes.

## 3. Measure what the user experiences

Name the feedback, correct result and next action before testing. A spinner can acknowledge input. Only the requested content or outcome counts as the result.

| Measure | Start → end | How to judge |
| --- | --- | --- |
| First response | Trigger → first meaningful visible feedback | Default **≤ 100 ms** for discrete actions. See [Apple on responsiveness](https://developer.apple.com/documentation/xcode/understanding-hangs-in-your-app). |
| Continuous motion | First eligible movement or animation onset → settling | Check input lag and hitches at the actual refresh rate. |
| Animation duration | First motion → visual completion | Compare with design and check unintended overrun. |
| Handoff | Agreed visual cue → correct content appears | Count extra wait. Record zero only if content was already visible at the cue. |
| Usability | Correct content appears → next action accepted | Try immediately and verify the effect. |

Set separate targets for applicable steps. If feedback comes early, also limit the wait for a usable result. Allow for designed animation time. Measure the total directly from trigger to usability because intervals can overlap.

### Pick the right trigger

Use release for release-activated taps and clicks, press for press actions, recognition for long presses, activation for keyboard or assistive input and eligible movement for drags. Never subtract an estimated hold time. For a discrete transition, the same first-response target applies to animation onset even if a highlight appears earlier.

### Observe motion and transitions

A filter starts moving 70 ms after release, animates for 300 ms and shows the list 20 ms after settling. First response is **70 ms** and handoff is **20 ms**. Review the intended 300 ms and Reduce Motion under [UI/UX](../AGENTS.md#presentation-layer-files).

Check frames throughout motion. Follow the observed cadence (about 16.7 ms at 60 Hz, 8.3 ms at 120 Hz). A late callback alone cannot prove a hitch. Use [platform hitch guidance](https://developer.apple.com/documentation/xcode/understanding-hitches-in-your-app) only for the matching metric.

### Keep evidence comparable

Use a common monotonic clock. A state change alone cannot prove visible feedback. Label proxies. If sampling or automation obscures a required boundary, report missing evidence. Never substitute zero.

For performance acceptance, use [physical devices](https://developer.android.com/topic/performance/benchmarking/benchmarking-in-ci) and [optimized builds](https://developer.apple.com/documentation/xcode/writing-and-running-performance-tests) with the debugger, coverage and sanitizers off. Use simulators for functional checks, diagnosis and trends under matching conditions.

## 4. Prove the checks can detect failures

When adding or changing a check, verify success, failure and missing evidence. For example, delay content after a smooth animation. Distinguish a verified app timeout (failure) from lost observations, the wrong workload or a skipped required test (incomplete).

## 5. Compare against approved references and report automatically

### Decide each run

- **First use.** Restore the defined initial state before each first-use sample. Keep these samples separate from warm repeats.
- **Latency.** Use the observed time for one trial and the median for a planned group. Keep raw values, counts, misses and worst case. Set a hard ceiling if one slow event can break the task.
- **Motion.** Use the specified [frame or hitch metric](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-metrics) over the motion interval. Median frame time can hide stalls.

Match the unit, statistic and starting state. Equality meets an upper limit. Check each applicable question independently.

- **Fast enough?** Compare the result with its target. Check every valid observation against any hard ceiling.
- **Slower with more data?** Compare loaded time minus control time with the [allowed increase](#bound-the-cost-of-scale).
- **Worse than before?** Check whether performance worsened beyond the approved baseline tolerance.

### What needs fixing?

<a name="describe-urgency-separately"></a>

Judge each check, then take the first applicable row for the stage. Report all failures and gaps. If samples are missing, leave the group median unassessed. Valid hard-limit breaches still count.

| Result | Evidence | Action |
| --- | --- | --- |
| Fail · red | Wrong outcome, confirmed freeze that blocks use, hard-limit breach, missed group target or confirmed miss on a single trial | Block and fix. |
| Incomplete · gray | Missing or invalid required evidence, samples or confirmation | Block until verified. |
| Watch · yellow | A single miss does not recur, or individual repeats exceed the time target while the group meets it | Retain the warning and proceed. |
| Pass · green | All required checks complete and within limits | Proceed. |

If an ordinary target is based on **one trial** and that trial misses, confirm once under the same conditions. Repeat the control too for load comparisons. A second miss confirms failure. Keep both trials. Never retry individual samples from a group. Automation returns nonzero for Fail or Incomplete.

With a 100 ms target, first use at 105 ms followed by a fresh 90 ms is yellow. Repeats of 85, 90 and 105 ms are yellow with a 90 ms median. A 105 ms median is red. A hard ceiling of 100 ms makes any 105 ms observation red.

### Collect comparable evidence

Match scenario, data, device, OS, build configuration, host, input and measurement method. Vary only the factor under study. Keep valid results when another device is unavailable.

### Identify a stable improvement

Set each baseline and tolerance from comparable device runs and observed variation. Tighten only after sustained improvement beyond noise. Without a comparable baseline, report regression as unassessed. If the stage requires it, mark that check incomplete. Still check speed and scale.

### Review and apply

CI may propose changes. Independently review evidence before updating versioned baselines. Record the revision and runs. Relaxation requires explicit owner approval.

## 6. Make performance part of development, review and delivery

### Coverage and results index

Link each action to its expected result, tests, workloads, devices, limits and latest report in the project guide. Generate from existing configuration and results where possible.

### Development and handover

Use [staged testing](https://developer.android.com/training/testing/fundamentals/strategies). Only checks required for this stage count toward completeness. Never defer a known failure to clear the stage.

| Stage | Checks |
| --- | --- |
| Development | Affected flow and timing with typical data on a representative device. Rerun the original failing or slow case for fixes. |
| Review and handover | Affected paths plus platforms, inputs and stress cases at risk. |
| After merge | Smoke test of core flows. |
| Nightly | Registered platform and workload matrix, including stress cases. |
| Release candidate | Critical journeys on representative hardware for each supported platform, including a slower supported device. |

Publish a brief summary and machine-readable results with revision, conditions, measurements, limits, decisions, evidence links and missing checks.
