# Planist UI Testing Standard

This standard applies to all Planist products and shared UI components. It extends the functional, navigation, accessibility, platform, test ownership and review requirements in the shared `AGENTS.md`. All six sections are mandatory for applicable behavior. A successful flow and a responsive flow require separate evidence.

Each project owns its scenario registry, fixture generators, platform-specific inputs, named tests, commands, calibrated limits, approved baselines and automated jobs. Keep a short project guide mapping the shared rules to local test targets, configuration, commands and artifacts. For each affected action and scrollable region, register the owning entry point, observable result, applicable profiles and platforms, and named tests. A data profile alone provides no test coverage. Explain equivalent cases and specific exclusions. A missing runner or test is a gap, never an exclusion.

## 1. Make data scale reproducible

- Measure the amount of content in the affected view independently from the size of the underlying store. Include empty or first use, normal, busy, large history with unchanged active content, dense and extreme cases where applicable.
- For record-based collections, run Medium, Large and Extreme for every affected scale-sensitive scenario on each supported platform. Keep the active records identical between Medium and Large. Use Empty, Small and SparseHistory when first use or sparse content matters. The two 30,000-record cases cover different risks. A history-heavy store does not exercise a collection with 30,000 active records. For bounded or different workloads, document meaningful equivalents and the supported limits.
- Keep record counts in one project configuration shared by data generation, assertions and reporting. Changing a workload size should only require changing that configuration. Match references to the resolved distribution, including the count in each relevant collection.
- When a user can switch between adjacent collections such as dates, test switching between populated collections and verify distinct source and destination content. Include a fixed total spread across the relevant window and adjacent collections each at the extreme size when supported. Verify the count in each collection after filtering. Completed history alone cannot establish this coverage.
- Fix the seed, content complexity, reference date, calendar, time zone, ordering, presentation settings and starting state where relevant. For multi-period views, populate consecutive periods and verify their actual counts after filtering. Check visible anchors before and after each action. Keep setup, pre-positioning and reset outside the interaction interval. Measure first load separately from first and repeated interactions.

| Profile | Active collection | Total store |
| --- | ---: | ---: |
| Empty | 0 | 0 |
| Small | 30 | 30 |
| Medium | 150 | 150 |
| Large | 150 | 30,000 |
| Extreme | 30,000 | 30,000 |
| SparseHistory | 30 | 30,000 |

## 2. Exercise real interactions and assert outcomes

- Before adding a case, check the registry and search both test targets by entry point, action and expected result. Mirror the production owner's path. Full-app tests own entry, routing and integration outcomes. Fixture-host tests own controlled workloads, state variations and isolated timing. Keep deterministic data, clocks and probes in test support.
- Give each layer a distinct assertion when both exercise the same action. Reuse a full-app check once per platform across profiles when only fixture data changes. Extend full-app coverage when the entry point, integration outcome or timing boundary changes.
- Use the real user entry point and input. A functional timeout or existence check alone cannot establish response time. Assert the intended destination, mutation or recovery and exercise the next meaningful action. Measure both first use and reopening when their work differs.
- For scrolling, cover slow drag, fast flick and deceleration, repeated motion, reversal, first and repeat passes, updates during motion, immediate interaction after scrolling and horizontal paging where supported. Include deep positions in long collections.
- Specify the target container, starting anchor, input and expected displacement or destination. Verify that the correct content moved and remained usable. Pair full-app tests of routing, interaction and integration with isolated measurements at controlled scale. Record the actual app or host, configuration, data store, substituted dependencies and timing boundaries for each. Fixture timings alone cannot establish end-to-end app performance. If shell, routing, persistence or background work affects timing, measure that path in the full app too. Preserve production behavior.

## 3. Measure what the user experiences

- For discrete input, report time to first visible feedback and time to a usable result separately. Verify readiness with an actual follow-up action. Separate remote completion, automation waits and internal processing from user-visible timing. Label proxies and their limitations.
- **Animation onset.** When an animation provides feedback, measure from the triggering input to the animation's first visible change that communicates the action. Apply the response budget to that onset. Record any earlier press feedback separately. A state update, animation request or completion callback alone cannot establish visible onset. For interactive transitions, measure the first visible response to the gesture even if selection commits on completion. With Reduce Motion, measure the actual alternative feedback.
- **Smoothness.** Cover the full visible motion of controls, selection indicators, expanding content, presentations, navigation and scrolling where applicable. Measure hitch time per second of valid motion, hitch count and the worst stall where supported. Record the source, units and measurement window. Use frame-interval distributions, CPU and peak memory for diagnosis where available. Average FPS and gesture duration alone cannot establish smoothness.
- **Playback duration.** Record onset to completion or settling separately from response latency and result readiness. Compare actual playback with intended timing under equivalent conditions. Track unexpected overruns for regression checks. Exclude the intended duration from automatic baseline tightening. Account for spring settling, user-controlled pauses and interruptions. Investigate unexpected delays and main-thread stalls. Never remove an animation or alter its duration, easing or visual effect to pass a performance check. Route concerns about intended timing to [UI/UX review](../AGENTS.md#presentation-layer-files).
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

## 5. Compare against approved references and report automatically

### Decide each run

- Check absolute budgets on every valid sample, including first use and the worst sample, even during calibration. Also compare against the approved reference for each metric. A regression beyond tolerance fails even within the absolute budget.
- Fail functional errors, budget breaches and regressions. Warnings alone are insufficient. Make absolute breaches test failures in the test framework. Report functional and performance failures separately. Missing, skipped, invalid or incompatible required evidence, including a missing approved reference, makes verification incomplete. Both failure and incomplete verification require a nonzero exit. Preserve both findings when they coexist and give failure precedence.
- Report known slow paths even when unchanged. Keep diagnostic observations separate from approved references. They can detect further slowdowns but cannot authorize a pass. Prefer an approved reference when available. Never hide breaches, retry silently or replace a failing baseline to clear a result.
- Produce a human-readable summary and machine-readable results per run. Include revision and working tree identity, expected and executed tests, platforms, hosts, actual data counts, environment, sample count, reference, current value, delta, budget, verdict, reproduction command and evidence. Retain raw samples and failed runs. Use synthetic data and privacy-safe artifacts.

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

- **Scope.** Grow coverage as features are introduced, changed or reviewed. Include existing behavior in scope and trace shared data, rendering and component changes to affected consumers. A passing result for an unrelated scenario cannot substitute for missing coverage. Do not require an app-wide inventory or backfill to begin testing a feature.
- **Implementation and authorized repair.** Map affected actions, scrollable regions, profiles and platforms to named tests. Add or update missing or inadequate performance tests alongside the work. Reuse existing UI test targets and add only the test support needed for these cases. If a runner or baseline workflow is missing, report the gap and collect initial measurements where possible. Add the missing support within the authorized scope. Keep a reproducible regression case for every confirmed performance fix.
- **Review.** Follow the shared review order. Verify real outcomes, measurement validity, comparable results and any proposed change to budgets or baselines. Run existing targeted performance tests even in review-only work. Report missing or inadequate coverage as a finding with the affected behavior, risk and specific test needed. In review-only work, leave files unchanged. For authorized repair, report findings first, then close gaps and run the updated tests.
- **Targeted verification.** Run both functional and performance checks for each affected shared flow on iPhone, iPad and Mac (Mac Catalyst or macOS). Use platform-specific entry points and gestures and separate references, even when the view code is shared. Run the applicable workloads in section 1 on all three, plus any known regression case. A device or runner being unavailable is a coverage gap. Only a genuinely unsupported behavior may be excluded with an explicit reason. Use the project's targeted command or the applicable test target directly. Keep routine runs scoped to affected scenarios.
- **Handover.** Report the tests run, data counts, environment, measured values, baseline or calibration status, verdict and evidence. If a required test cannot run, report the reason, unverified scope and risk. Give concrete reasons for exclusions. Never infer a performance pass from functional success.
- **Project automation.** Automate selection and reporting for registered scenarios on each code push or proposed merge. Include a stable smoke set for product changes and flag unmapped changes. Run the broader registered workload nightly and repeat critical paths on reference hardware for release candidates. Report missing automation separately from test results. Propagate failed and incomplete results to the automated check. Scheduling a larger suite does not replace the required targeted checks.
