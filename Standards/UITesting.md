# Planist UI Testing Standard

This standard applies to all Planist products and shared UI components. It extends the functional, navigation, accessibility, platform, test ownership and review requirements in the shared `AGENTS.md`. All six sections are mandatory for applicable behavior. A successful flow and a responsive flow require separate evidence.

Start with one user action and its expected outcome. A single action can involve several measurements. Check each metric for regression against its own approved reference. This applies to both first response and scrolling smoothness.

| Question | What to specify | Example |
| --- | --- | --- |
| [What does the user do?](#2-exercise-real-interactions-and-assert-outcomes) | Entry point, input, intended result and follow-up action | Tap a filter, then open an item in the filtered list |
| [What do we measure?](#3-measure-what-the-user-experiences) | Observable start, end, unit and source for each metric | First movement of the filter indicator, motion quality, wait for the list, time until the item can open |
| [Under which conditions?](#1-make-data-scale-reproducible) | Active and total records, platform, environment, first or repeated use | Keep the same 150 matching records and add history to reach 30,000 total |
| [How do we judge it?](#decide-each-run) | Check each applicable limit independently | Is feedback timely, does adding history slow it down, and has this build regressed at the same load? |
| [Where is the evidence?](#coverage-and-results-index) | Named tests, measured results, missing coverage and baseline status | The action works, the response exceeds its limit, and a second platform could not run |

Projects own their scenario registries, data generators, platform inputs, tests, budgets, baselines, commands and automation. Keep product-specific thresholds and current results in the project. Use the [validation controls](#4-prove-the-checks-can-detect-failures) to prove the checks work. Report [urgency](#describe-urgency-separately) independently of acceptance.

## 1. Make data scale reproducible

Record the total store size and the size of the active collection after filtering. Count all matching records, even when only a few rows fit on screen. Define each workload size once in project configuration and use it for generation, assertions and reporting. Match references to the actual distribution.

| Profile | Active collection | Total store | When to run and what it tests |
| --- | ---: | ---: | --- |
| Medium | 150 | 150 | Required for scale-sensitive collections. Ordinary use |
| Large | 150 | 30,000 | Required. Keep the exact same active records as Medium and add history |
| Extreme | 30,000 | 30,000 | Required. Keep the store size of Large and increase active density |
| Empty | 0 | 0 | First use, empty results and creating the first item |
| Small | 30 | 30 | Light use, especially when a sparse collection behaves differently |
| SparseHistory | 30 | 30,000 | Compare with Small to isolate history for sparse collections |

- Run Medium, Large and Extreme for each affected scale-sensitive record collection on every supported platform. Include Empty, Small and SparseHistory as their conditions apply. For bounded or different workloads document equivalent normal, busy and extreme cases and supported limits.
- For switches between populated collections, include a fixed total spread across the relevant window and two adjacent collections each at the extreme size when supported. Verify distinct source and destination content and each filtered count. Completed history alone cannot establish this coverage.
- Fix the seed, content complexity, reference date, calendar, time zone, ordering, presentation settings and starting state where relevant. For multi-period views populate consecutive periods and verify the actual counts. Check visible anchors before and after each action. Keep setup, pre-positioning and reset outside the interaction interval. Measure initial load, first interaction and repeat use separately.

### Bound the cost of scale

For each scale-sensitive interaction, define the first usable result, its hard time limit and a small allowed increase before measuring. Keep the same feedback, frame pacing and data-independent action budgets at every size. Any allowance for necessary data work belongs only to the affected phase. Document its reason and ceiling. Never multiply a time budget by the record count.

Compare the same interaction on the same build, device and settings. Change one factor at a time where possible. Compare history, active density and populated transitions separately. Identify any coupled changes, such as an increase in total records when filling the previous page. Compare first use with first use and the median of repeats with the median of repeats. Save both times, the difference and the ratio. Mark missing pairs incomplete.

For latency, define a noise floor, relative growth limit and maximum added delay. Keep the floor within the cap. The floor protects very short measurements from an exaggerated percentage. The cap limits the extra wait even when the starting value is large.

```text
added delay    = loaded time − control time
allowed delay  = min(cap, max(noise floor, control time × relative limit))
growth passes  = added delay ≤ allowed delay
```

**Worked example only.** A project chooses a 16.67 ms noise floor, a 25% limit and a 40 ms cap. These values apply only where registered.

| Control time | 25% of control | Extra time allowed | Largest loaded time that passes growth alone |
| ---: | ---: | ---: | ---: |
| 40 ms | 10 ms | 16.67 ms | 56.67 ms |
| 120 ms | 30 ms | 30 ms | 150 ms |
| 300 ms | 75 ms | 40 ms | 340 ms |

At 120 ms, a loaded time of 145 ms adds 25 ms and passes the growth check. A separate hard limit of 140 ms would still fail that sample. With a zero control, report the absolute increase, use the floor and leave the ratio undefined.

If cost rises sharply or a growth check fails, add intermediate sizes along the affected dimension. Check work per visible item, main-thread queries, sorting, layout and memory. Two sizes cannot establish computational complexity. Prefer bounded first-screen work, indexed queries or incremental presentation where appropriate. Verify real first-screen content and an immediate action, then scroll to distant items and check ordering, counts and updates. Measure deferred work and later stalls. A placeholder or an inaccessible remainder cannot satisfy readiness.

## 2. Exercise real interactions and assert outcomes

- Before adding a case, check the registry and search both test targets by entry point, action and expected result. Mirror the production owner's path. Full-app tests own entry, routing and integration outcomes. Fixture-host tests own controlled workloads, state variations and isolated timing. Keep deterministic data, clocks and probes in test support.
- Give each layer a distinct assertion when both exercise the same action. Reuse a full-app check once per platform across profiles when only fixture data changes. Extend full-app coverage when the entry point, integration outcome or timing boundary changes.
- Use the real user entry point and input. A functional timeout or existence check alone cannot establish response time. Assert the intended destination, mutation or recovery and exercise the next meaningful action. Measure both first use and reopening when their work differs.
- For scrolling, cover slow drag, fast flick and deceleration, repeated motion, reversal, first and repeat passes, updates during motion, immediate interaction after scrolling and horizontal paging where supported. Include deep positions in long collections.
- Specify the target container, starting anchor, input and expected displacement or destination. Verify that the correct content moved and remained usable. Pair full-app tests of routing, interaction and integration with isolated measurements at controlled scale. Record the actual app or host, configuration, data store, substituted dependencies and timing boundaries for each. Fixture timings alone cannot establish end-to-end app performance. If shell, routing, persistence or background work affects timing, measure that path in the full app too. Preserve production behavior.

## 3. Measure what the user experiences

Choose the rows that describe the interaction. A tap that starts an animated transition can exercise all five. The list may appear while the indicator is still moving. Record the event order and the end-to-end time directly because intervals can overlap.

| Measurement | Start and end | How to evaluate it |
| --- | --- | --- |
| First response | Trigger to the first visible change that communicates the action, including the first movement of an animation | **100 ms by default for discrete actions.** Register any case-specific budget and its rationale before measuring. Keep stricter project limits. |
| Continuous motion | First eligible drag or other movement through tracking, scrolling, deceleration, reversal and settling as applicable | Check response to motion and pacing against the display cadence. Register limits for the actual metrics and their source. |
| Playback duration | Animation onset to completion or settling | Compare actual playback with the intended timing. Check unexpected overrun separately. Design duration has no universal limit. |
| Handoff | From the visible event that should trigger the next response until the correct result first appears | Use a project limit for the additional wait. Confirmed overlap counts as zero extra wait. |
| Usability | First visible correct result to the moment the intended control accepts the next action | Use a separate project limit. Execute that action and verify the correct object and outcome. |

### Pick the right trigger

- A release-activated tap or click starts at the qualifying release event. For press activation use the press, for long press use recognition, and for keyboard or accessibility use the corresponding activation event. Cancelled input must not commit.
- Preserve press, release, hold duration, trigger and end-to-end times where applicable. Measure press feedback from press. Never subtract a fixed hold time or start at a delayed handler. Missing or misordered required events invalidate the sample.
- For dragging and paging, measure the first visual response to eligible movement even when selection commits on release. Track feedback throughout the gesture and measure settling after release separately. With Reduce Motion, verify the actual alternative feedback.

### Observe motion and transitions

- Cover the full visible motion of controls, selection indicators, expanding content, presentations, navigation and scrolling. Record hitch time per second of valid motion, hitch count and worst stall where supported. Record the source, units and measurement window. Frame-interval distributions, CPU and peak memory help diagnosis. Average FPS or gesture duration alone cannot establish smoothness.
- Record observed display cadence where available, including changes during motion. At 60 Hz a frame lasts about 16.67 ms. At 120 Hz it lasts about 8.33 ms. A device's maximum refresh rate does not establish the cadence of a measured window. Identify fixed reference periods explicitly. Keep display callback intervals, observed visual progress and system-reported hitches separate.
- Record observation times independently of progress, including spring settling. A late callback can hide motion or a stall. Preserve gaps and affected intervals and use independent frame evidence where available. If a gap could hide a required violation, mark that check incomplete. Keep independently proven failures. Do not infer a freeze, a dropped-frame count or smooth playback from a gap.
- Compare playback under equivalent conditions. Account for spring settling, user pauses and interruptions. Investigate runtime overruns and main-thread stalls. Exclude intended duration from automatic tightening. Preserve the effect, duration and easing during performance fixes. Report design concerns separately in the [UI/UX review](../AGENTS.md#presentation-layer-files).
- Define the visible handoff point before testing. For example, a selection indicator may reach its target before its spring settles. Start the wait at the observed target arrival. For a direct switch with no designed transition, use the committing input when the result is due immediately. A late completion callback can hide a stall. Require evidence that the correct content was already visible before assigning zero wait. Always start usability timing when that content first appears.

### Keep evidence comparable

- Report trigger to first visible feedback and trigger to usable result separately. Separate remote completion, internal processing and automation waits from user-visible times. Label proxies and their limitations. A state update, animation request or callback alone cannot prove visible onset.
- Retain worst samples. Use a monotonic clock and consistent input and rendering conditions. Take each duration within one clock domain. Version the measurement protocol when the gesture, data generator, metric or timing boundary changes. Keep simulated, instrumented and physical-device results separate. Document a validated alternative when a platform lacks a metric.
- Use optimized builds for performance measurements. Disable coverage, debuggers and extra diagnostics during timing. Serialize measurements that share a device or foreground input. Keep integration-only checks in other build configurations separate from timing evidence.

## 4. Prove the checks can detect failures

Before enforcing a check and after changing its measurement or selection logic, verify the following controls in isolated test support or with recorded samples. Keep these results separate from product baselines. Do not add test-only paths to production.

1. A delayed but ultimately successful interaction still triggers the latency check. For animated feedback, verify that a timely start passes the response check even when playback exceeds the response budget.
2. A deliberate stall during verified motion triggers the smoothness check. Healthy motion passes. For example, a 200 ms freeze during a 400 ms animation must be detected even if it finishes on time. If a runtime stall stretches the same animation to 800 ms, report the overrun separately. These example durations set no budgets.
3. Wrong data volume, wrong container and unexpected lack of movement invalidate the sample.
4. Missing metrics, skipped required tests, incompatible environments and corrupt output cannot pass.
5. Comparison logic handles threshold boundaries, zero baselines, insufficient samples, outliers, confirmation runs and known slow paths that get worse. Verify initial calibration, stable improvement, mixed metric changes, increased noise, broken run history and stale evidence. Verify that measurement alone cannot change an approved baseline.
6. Change selection covers direct and shared dependencies, new and moved paths, unmapped changes and justified exclusions.
7. For linked actions, test each delay independently. For example, with a 100 ms handoff budget, a smooth 400 ms animation followed by a 1,200 ms wait for the page to appear must fail the handoff check. A page that appears promptly but remains unusable beyond its budget must fail the readiness check. Verify a timely transition and any intended overlap as controls.
8. Vary hold duration with the same release-to-feedback delay. Verify that only the press-to-result measurement grows. Check late feedback, cancellation and missing release. Exercise a true stall with timely samples and a delayed observer with unknown intermediate movement. Verify they produce distinct evidence and neither can silently pass.
9. Check a fast normal case with disproportionate growth that still fits the absolute budget, a slow case with little growth, valid bounded growth, near-zero measurements and missing comparisons. Verify that a fast first screen cannot mask unusable later content.
10. Verify the same measurement can pass its absolute limit and fail regression, or fail its absolute limit without a regression. Check these combinations for a discrete response and a continuous motion metric. A change in risk label must leave the verdict and exit status unchanged.

## 5. Compare against approved references and report automatically

### Decide each run

First check that the action worked and the evidence is valid. Then evaluate each applicable comparison for each metric. Keep the three results separate.

| Check | What changes | What must match | When it fails |
| --- | --- | --- | --- |
| Absolute limit | Individual sample | Its registered limit and unit | Any valid sample exceeds the hard limit. Check first use and the worst sample from the first run, including during calibration. |
| [Growth under load](#bound-the-cost-of-scale) | Data distribution within the same build | Interaction, metric, environment and first or repeated use | Added delay exceeds the registered allowance |
| [Version regression](#identify-a-stable-improvement) | Current build compared with an approved reference | Same interaction, metric, workload, environment and measurement protocol | Performance worsens beyond the approved tolerance |

For example, a 90 ms median of repeated samples can fit a 100 ms response budget and still regress against an approved upper limit of 80 ms. An unchanged 115 ms response still breaches the absolute budget. Apply the same comparisons to a scrolling metric using its own units and limits. A slower result after adding history alone cannot establish a version regression.

- Give the wait for the next visible response and the wait for usability separate project budgets and baselines. Apply regression checks and stable tightening to each delay. Exclude only intentional timing documented before measurement, such as a designed pause or a required transition in the second interval. Report each exclusion alongside the raw interval. Preserve runtime overruns and stalls. A concern about the designed wait itself belongs in UI/UX review.
- Report functional and performance results separately. **Fail** for a functional error, absolute breach, excessive growth or confirmed regression. Make absolute breaches fail in the test framework. **Incomplete** applies when required evidence is missing, skipped, invalid or incompatible, including a missing approved reference. Both require a nonzero exit. Keep both findings when they coexist, with failure taking precedence. **Pass** requires complete evidence and all applicable checks to succeed.
- Report known slow paths even when unchanged. Keep diagnostic observations separate from approved references. They can detect further slowdowns but cannot authorize a pass. Prefer an approved reference when available. Never hide breaches, retry silently or replace a failing baseline to clear a result.
- Produce a human-readable summary and machine-readable results per run. Include revision and working tree identity, expected and executed tests, platforms, hosts, actual data counts, environment, sample count, reference, current value, delta, budget, verdict, reproduction command and evidence. Retain raw samples and failed runs. Use synthetic data and privacy-safe artifacts.

### Describe urgency separately

Use these suggested labels to prioritize investigation. Always show the metric, limit, evidence and formal verdict alongside the label. Use text as well as color. A yellow result above a hard limit still fails. A missing measurement stays unknown even if other checks pass.

| Evidence | Within target | Watch (yellow) | Prioritize (red) |
| --- | --- | --- | --- |
| First response, handoff, usability or unexpected overrun with a positive registered limit L | At or below L | Above L through 2 × L | Above 2 × L |
| Comparable [Apple native scrolling hitch rate](https://developer.apple.com/videos/play/wwdc2020/10076/) in ms per second of motion | Below 5 | 5 through 10 | Above 10 |
| Correctness, a zero-tolerance rule, workload growth or version regression | All relevant checks met | A repeatable worsening trend within tolerance | Wrong result, a forbidden event or a confirmed breach |

The twofold threshold affects priority only. The native scrolling bands describe the system metric only. Never apply them to callback gaps or a custom stall formula. Use registered project rules for those measures. Keep missing evidence visible as **unknown (gray)**. Escalate a known failure even when other observations are incomplete.

### Collect comparable evidence

- After each run, automatically report calibration progress, any reason collection stopped and eligible changes separately from the verdict. Use the latest **five consecutive independent runs** of the scenario. Repeated interactions in one run count as one batch.
- Require unchanged source revision and working tree, scenario and protocol version, workloads, inputs, sampling and timing boundaries across the five runs. Match each reference by platform, device and host, OS, toolchain, build configuration, viewport, refresh rate, accessibility settings, dataset distribution, metric and cold or warm state as applicable. Keep different environments separate. A new environment or protocol needs its own calibration.
- Each run must cover all required platforms, test hosts, profiles and metrics. Only a missing approved reference may remain outstanding during calibration. That run still counts as incomplete. A failure, partial run, duplicate batch, missing evidence, broken history or mismatch interrupts the sequence. Never skip intervening runs to select favorable results.
- In authorized implementation or repair that includes initial calibration or targeted optimization, complete the remaining batches on unchanged sources when testing is in scope. Stop on failure, loss of comparability or any other evidence gap. Ordinary reviews use the results collected so far.

### Identify a stable improvement

- Evaluate each platform, workload and metric separately. Define sample counts, noise margins, tail statistics and confirmation rules before collecting evidence. For repeated latency and stall measurements where lower is better, use the following default. Projects specify the minimum meaningful change in the metric's units and the absolute experience budget.
- Compute the median of repeated samples in each batch. The reference `B` is the median of the five batch medians. `MAD` is their median absolute deviation from `B`. Set `margin = max(20% × B, minimum change)` and `tolerance = max(margin, 3 × MAD)`. A batch median above the approved `B + tolerance` fails.
- For a stable candidate, every batch median must be within `margin` of the proposed `B`, and the proposed `3 × MAD` must be at most that margin. Initial approval requires all required metrics for that environment and profile to qualify. Preserve any stricter diagnostic limits.
- For tightening, all five batch medians must improve on the approved reference and the improvement in `B` must exceed three times the larger of the old and new MAD. The tolerance must not widen and the relative upper limit must fall. Update only qualifying metrics. Preserve all other references. For other metric directions or distributions, document an equivalent stability rule and show that the effective limit becomes stricter.

### Review and apply

- Measurement tools and CI may propose changes only. In review-only work, report progress, proposals and gaps without editing. In write-authorized work, the agent handles initial approval and stable tightening without asking the owner. Independently review the raw evidence, actual coverage, old and proposed values, variation, tolerance and effective limits in a separate step. Reject apparent gains from reduced work, missing coverage or changed measurement conditions.
- Apply a supported proposal through the project's separate review command. Recompute it against the latest evidence, current source and approved references before writing. Reject stale, incomplete or altered evidence and concurrent writes. Never chain approval to measurement or copy a draft directly into approved references.
- Keep approved references under version control with per-metric provenance, source revision, batch count and evidence identifiers. Report the changes, retained gaps and original verdict. New references take effect on subsequent runs only.
- Any relaxation requires separate explicit owner approval, including a slower reference, wider tolerance, higher budget or reduced required coverage. Never use a baseline, protocol or coverage change to turn a recorded failure into a pass.

## 6. Make performance part of development, review and delivery

### Coverage and results index

Make **coverage and latest results** easy to find from the project test guide. Use a short table or a generated view of the scenario registry and reports. A test function name locates the implementation. It cannot establish the workloads, timing boundaries or current result.

- **Coverage.** For each affected action or scrollable region, link its entry point, expected result and next action to named tests, platforms, hosts, workload profiles, measurement boundaries, units and registered limits. Include reproduction commands. Explain equivalent cases and specific exclusions. A missing test or runner is a gap.
- **Latest evidence.** Link each affected scenario and platform to its latest run, revision, workload and report. Show functionality, performance, missing checks and baseline status separately. Distinguish never run, a blocked attempt and an older completed run. Keep earlier evidence dated. Never substitute it for a missing current result.
- **Ownership.** Keep definitions in project configuration and observations in run artifacts. Link or generate the index from these sources. Avoid duplicating thresholds or hand-copying measurements. Update the affected entries as coverage changes. Keep implementation progress and calibration counts separate from performance results.

### Development and handover

- **Scope.** Grow coverage as features are introduced, changed or reviewed. Include existing behavior in scope and trace shared data, rendering and component changes to affected consumers. A passing result for an unrelated scenario cannot substitute for missing coverage. Do not require an app-wide inventory or backfill to begin testing a feature.
- **Implementation and authorized repair.** Map affected actions, scrollable regions, profiles and platforms to named tests. Add or update missing or inadequate performance tests alongside the work. Reuse existing UI test targets and add only the test support needed for these cases. If a runner or baseline workflow is missing, report the gap and collect initial measurements where possible. Add the missing support within the authorized scope. Keep a reproducible regression case for every confirmed performance fix.
- **Review.** Follow the shared review order. Verify real outcomes, measurement validity, comparable results and any proposed change to budgets or baselines. Run existing targeted performance tests even in review-only work. Report missing or inadequate coverage as a finding with the affected behavior, risk and specific test needed. In review-only work, leave files unchanged. For authorized repair, report findings first, then close gaps and run the updated tests.
- **Targeted verification.** Run both functional and performance checks for each affected shared flow on iPhone, iPad and Mac (Mac Catalyst or macOS). Use platform-specific entry points and gestures and separate references, even when the view code is shared. Run the applicable workloads in section 1 on all three, plus any known regression case. A device or runner being unavailable is a coverage gap. Only a genuinely unsupported behavior may be excluded with an explicit reason. Use the project's targeted command or the applicable test target directly. Keep routine runs scoped to affected scenarios.
- **Handover.** Report the tests run, data counts, environment, measured values, baseline or calibration status, verdict and evidence. If a required test cannot run, report the reason, unverified scope and risk. Give concrete reasons for exclusions. Never infer a performance pass from functional success.
- **Project automation.** Automate selection and reporting for registered scenarios on each code push or proposed merge. Include a stable smoke set for product changes and flag unmapped changes. Run the broader registered workload nightly and repeat critical paths on reference hardware for release candidates. Report missing automation separately from test results. Propagate failed and incomplete results to the automated check. Scheduling a larger suite does not replace the required targeted checks.
