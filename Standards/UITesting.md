# Planist UI Testing Standard

For everyday changes, test the affected user action with typical data. Verify the result and measure how long the user waits. Expand coverage when risk increases or a release approaches.

[When to run](#development-and-handover) · [What to measure](#3-measure-what-the-user-experiences) · [How to decide](#decide-each-run)

These are Planist defaults for all products. Before testing, specify the scenario, device, sample count, targets and any hard limits. Existing project requirements, including stricter limits and required runs, stay in force until explicitly changed.

## 1. Make data scale reproducible

Use a typical workload for everyday checks. For collections, record both **matching items** and **total stored items**. Choose realistic counts for the product. Keep the seed, ordering, starting position and display settings reproducible.

| Workload | What to change | What it reveals |
| --- | --- | --- |
| Typical | Use a representative collection | Everyday response time |
| Long history | Keep the same matches and add unrelated records | Whether work grows with the whole store |
| Dense collection | Keep the large total and increase matches | Whether showing the first screen depends on every match |

Include empty or small collections when behavior differs. When switching between populated views, seed both sides.

### Bound the cost of scale

On the same build and device, compare history with typical use, then dense data with history. Set an acceptable extra delay for each affected step. Check both the added delay and the absolute target. Keep first use separate from repeats.

If performance drops sharply, try intermediate sizes and trace the work. Prioritize visible content, defer offscreen work and verify that scrolling deeper still works.

## 2. Exercise real interactions and assert outcomes

- Check existing coverage first. Use the full app for entry, routing and integration. Use a fixture host for controlled data, state variations and isolated timing. Keep test data, clocks and probes in test support.
- Exercise the real input and check the destination, content or recovery. Perform the next action and verify its effect. A visible control may still be unusable.
- For scrolling and paging, check which content moved, where it settled and whether the next tap works. Include flicks, reversals, deep positions and updates during motion where relevant.
- Label the host. Measure in the full app when integration affects timing. Reuse the same routing check when only fixture data changes.

## 3. Measure what the user experiences

| Measure | Start → end | How to judge |
| --- | --- | --- |
| First response | Trigger → first meaningful visible feedback, including animation onset | Default target for a discrete action is **≤ 100 ms**. See [Apple on responsiveness](https://developer.apple.com/documentation/xcode/understanding-hangs-in-your-app). |
| Continuous motion | First eligible movement → settling after release | Check input lag and hitches at the observed refresh rate. |
| Animation duration | First motion → visual completion | Compare with the intended timing. Investigate unexpected overruns. |
| Handoff | Agreed visual cue → correct content appears | Count only extra waiting. Confirmed overlap means zero wait. |
| Usability | Correct content appears → next action accepted | Try the action immediately and verify its effect on the right item. |

Projects set separate targets for motion, overrun, handoff and usability. Measure the full time from trigger to usable result directly. Adding overlapping intervals can overstate the wait.

### Pick the right trigger

Use the actual release for a release-activated tap or click, the press for a press action, recognition for a long press and activation for keyboard or assistive input. Never subtract an estimated hold time. For a drag, start at the first eligible movement.

### Observe motion and transitions

A filter might start moving after 70 ms, animate for 300 ms and reveal the correct list 20 ms after settling. Judge **70 ms** as first response and **20 ms** as handoff. Review the intended duration and Reduce Motion separately under [UI/UX](../AGENTS.md#presentation-layer-files).

Check actual frames during motion. A frame lasts about 16.7 ms at 60 Hz and 8.3 ms at 120 Hz. Account for changes in cadence. A late sampling callback alone cannot prove a visible stall. Apply [Apple's hitch guidance](https://developer.apple.com/documentation/xcode/understanding-hitches-in-your-app) only to the corresponding system metric. Mark an unobserved interval as unknown.

### Keep evidence comparable

Use a monotonic clock and record how each event was observed. Label estimates and proxies clearly. Use optimized builds on [physical devices](https://developer.android.com/topic/performance/benchmarking/benchmarking-in-ci) for acceptance. Simulators support functional checks, diagnosis and trends under matching conditions.

## 4. Prove the checks can detect failures

When adding or changing a check, test a healthy case and a known failure. For example, delay the handoff without changing the animation. Verify that missing events, an incorrect workload or the wrong test selection cannot produce a pass.

## 5. Compare against approved references and report automatically

### Decide each run

For each metric, ask three independent questions where applicable.

- **Is it fast enough?** Compare with the target. An explicit hard limit applies to every valid sample.
- **Does more data slow it down?** Compare [added delay](#bound-the-cost-of-scale) with its allowance on the same build.
- **Did this version regress?** Compare with the approved baseline and tolerance under matching conditions.

Report the first use, repeat count, median of repeats, worst sample and raw evidence. A slow first use stays visible even if repeats are fast.

<a name="describe-urgency-separately"></a>

### What needs fixing?

| Result | Evidence | Action |
| --- | --- | --- |
| Pass · green | Required checks complete and within limits | Proceed. |
| Watch · yellow | One missed target with no hard-limit breach | Repeat the same case once under matching conditions. Keep both results. |
| Fail · red | Wrong result, confirmed freeze that blocks use, any hard-limit breach, median of multiple repeats over target or a reproduced miss | Block and fix. |
| Incomplete · gray | Required evidence is missing or invalid | Report the gap and obtain evidence before approval. |

For example, a single 105 ms response against a 100 ms target calls for confirmation. Against an explicit 100 ms hard limit it fails immediately. Recreate the initial state to confirm a first-use miss. If the miss does not recur, keep the warning and proceed. If confirmation cannot run, report incomplete. Never discard a failed run.

Automated checks block the stage and return a nonzero status for **Fail** or **Incomplete**. Keep known failures visible even if other evidence is incomplete.

### Collect comparable evidence

Compare each scenario, metric, platform and workload independently. Match device, OS, build configuration, test host, input and measurement method. Compare first use with first use and repeats with repeats. A missing device leaves its own checks incomplete. Keep valid results from other devices.

### Identify a stable improvement

Set a [baseline and tolerance](https://developer.apple.com/documentation/xcode/writing-and-running-performance-tests) from repeated, comparable device runs. Use the median and observed variation. Propose a tighter baseline when improvement persists beyond normal noise. With no approved baseline, label regression **unassessed** and still check absolute targets and growth. If a baseline is required for the stage, its absence makes that check incomplete.

### Review and apply

CI can propose changes. Review the evidence independently before updating a versioned baseline. Record the revision and supporting runs. Relaxing a limit or baseline requires explicit owner approval.

## 6. Make performance part of development, review and delivery

### Coverage and results index

In the project test guide, link each user action to its expected result, named tests, workloads, devices, limits and latest report. Generate this view from existing configuration and run artifacts where possible.

### Development and handover

Use [staged testing](https://developer.android.com/training/testing/fundamentals/strategies). Define the required checks for the current stage before running them.

| Stage | Checks |
| --- | --- |
| Development | Test the affected flow and its timing on a representative device with typical data. For a fix, rerun the original failing or slow case. |
| Review and handover | Verify affected paths. Include other platforms, inputs and stress cases where the change creates risk. |
| After merge | Run a short smoke test of core flows. |
| Nightly | Run the registered platform and workload matrix, including stress cases. |
| Release candidate | Verify critical journeys on representative physical hardware for each supported platform, including a slower supported device. |

Publish a short summary and machine-readable results with the revision, test conditions, measurements, limits, decisions and evidence links. List any missing required checks and their impact. Checks scheduled for a later stage do not block the current one.
