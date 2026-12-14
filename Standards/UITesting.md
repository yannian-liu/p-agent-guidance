# Planist UI Testing Standard

This standard applies to all Planist products and shared UI components. It extends the functional, navigation, accessibility, platform, test ownership and review requirements in the shared `AGENTS.md`. All six sections are mandatory for applicable behavior. A successful flow and a responsive flow require separate evidence.

Each project owns its scenario registry, fixture generators, platform-specific inputs, test names, commands, calibrated budgets, approved baselines and automated jobs. For each distinct user action and scrollable region in scope, record the owning entry point, observable result, applicable profiles and platforms, and named tests. Explain equivalent cases or specific exclusions. A missing runner or missing test is a gap, never an exclusion.

## 1. Make data scale reproducible

- Measure the amount of content in the affected view independently from the size of the underlying store. Include empty or first use, normal, busy, large history with unchanged active content, dense and extreme cases where applicable.
- For record-based collections, run Medium, Large and Extreme for every affected scale-sensitive scenario on each supported platform. Keep the active records identical between Medium and Large. Use Empty, Small and SparseHistory when first use or sparse content matters. The two 30,000-record cases cover different risks. A history-heavy store does not exercise a collection with 30,000 active records. For bounded or different workloads, document meaningful equivalents and the supported limits.
- Keep record counts in one project configuration shared by data generation, assertions and reporting. Changing a workload size should only require changing that configuration. Match references to the resolved distribution, including the count in each relevant collection.
- When a user can switch between adjacent collections such as dates, test switching between populated collections and verify distinct source and destination content. Include a fixed total spread across the relevant window and adjacent collections each at the extreme size when supported. Verify the count in each collection after filtering. Completed history alone cannot establish this coverage.
- Fix the seed, content complexity, reference date, ordering, presentation settings and starting state. Verify actual counts after filtering and the expected visible anchors. Keep data generation outside interaction measurements. Measure first load separately from first and repeated interactions.

| Profile | Active collection | Total store |
| --- | ---: | ---: |
| Empty | 0 | 0 |
| Small | 30 | 30 |
| Medium | 150 | 150 |
| Large | 150 | 30,000 |
| Extreme | 30,000 | 30,000 |
| SparseHistory | 30 | 30,000 |

## 2. Exercise real interactions and assert outcomes

- Before adding a case, check the scenario registry and both UI test targets for existing coverage. Record the owning target, test name and distinct assertion for each behavior. Full-app tests own entry, routing and integration outcomes. Fixture-host tests own controlled workloads, state variations and isolated timing. Reuse a full-app check across data profiles when its inputs and assertions are unchanged. If both layers exercise the same gesture, explain the different evidence each provides. Keep test data and probes in test support.
- Use the real user entry point and input. A functional timeout or existence check alone cannot establish response time. Assert the intended destination, mutation or recovery and exercise the next meaningful action. Measure both first use and reopening when their work differs.
- For scrolling, cover slow drag, fast flick and deceleration, repeated motion, reversal, first and repeat passes, updates during motion, immediate interaction after scrolling and horizontal paging where supported. Include deep positions in long collections.
- Specify the target container, starting anchor, input and expected displacement or destination. Verify that the correct content moved and remained usable. Pair full-app tests of routing, interaction and integration with isolated measurements at controlled scale. Record the actual app or host, configuration, data store, substituted dependencies and timing boundaries for each. Fixture timings alone cannot establish end-to-end app performance. If shell, routing, persistence or background work affects timing, measure that path in the full app too. Preserve production behavior.

## 3. Measure what the user experiences

- For discrete input, report time to first visible feedback and time to a usable result separately. Verify readiness with an actual follow-up action. Separate remote completion, automation waits and internal processing from user-visible timing. Label proxies and their limitations.
- For motion, measure hitch time per second of valid motion, hitch count and the worst stall where supported. Record the source, units and measurement window. Use frame-interval distributions, CPU and peak memory for diagnosis where available. Average FPS and gesture duration alone cannot establish smoothness.
- Retain worst samples. Use a monotonic clock and consistent input and rendering conditions. Document a validated alternative when a platform lacks a metric. Keep simulated, instrumented and physical-device results separate.

## 4. Prove the checks can detect failures

Before enforcing a check and after changing its measurement or selection logic, verify the following controls in isolated test support or with recorded samples. Keep these results separate from product baselines. Do not add test-only paths to production.

1. A delayed but ultimately successful interaction still triggers the latency check.
2. A deliberate stall during verified motion triggers the smoothness check. Healthy motion passes.
3. Wrong data volume, wrong container and unexpected lack of movement invalidate the sample.
4. Missing metrics, skipped required tests, incompatible environments and corrupt output cannot pass.
5. Comparison logic handles threshold boundaries, zero baselines, insufficient samples, outliers, confirmation runs and known slow paths that get worse.
6. Change selection covers direct and shared dependencies, new and moved paths, unmapped changes and justified exclusions.

## 5. Compare against approved references and report automatically

- Track both an absolute experience budget and change from an approved comparable baseline. Show known slow paths even when unchanged. Match scenario, dataset, input, cold or warm state, metric, device, OS, toolchain and build configuration.
- Enforce explicit absolute budgets on the first and every subsequent valid sample, even during calibration. Calibrate normal variation for relative comparisons with repeated unchanged runs. Define sample counts, noise margins, tail statistics and confirmation rules before approving a reference. Retain original runs and review baseline or budget changes independently. Never replace a baseline automatically with the candidate result.
- Produce a human-readable summary and machine-readable results per revision. Include expected and executed coverage, data counts, environment, sample count, reference, current value, delta, budget, verdict, reproduction command and evidence. Use synthetic data and privacy-safe artifacts.
- Fail an exceeded budget or regression beyond the approved tolerance. Make absolute breaches visible as test failures in the test framework and return nonzero from the runner for any failed check. Retain failed samples and report functional and performance failures separately. No warning-only mode, silent retries or automatic baseline promotion.
- Missing, skipped, incompatible or invalid required evidence, including a missing approved comparison, makes verification incomplete and blocks a pass with a nonzero exit status. Report pending calibration separately. An absolute failure remains a failure even if the relative check is unavailable.

## 6. Make performance part of development, review and delivery

- **Scope.** Grow coverage as features are introduced, changed or reviewed. Include existing behavior in the current scope and trace shared data, rendering and component changes to affected consumers. Do not require an app-wide inventory or backfill to begin testing a feature.
- **Implementation and authorized repair.** Map the affected actions, scrollable regions, data profiles and platforms to named tests. Add or update missing or inadequate performance tests alongside the work. Reuse existing UI test targets and add only the test support needed for these cases. A missing project-wide runner or baseline must not prevent collecting initial measurements. Keep a reproducible regression case for every confirmed performance fix.
- **Review.** Follow the shared review order. Verify real outcomes, measurement validity, comparable results and any proposed change to budgets or baselines. Run existing targeted performance tests even in review-only work. Report missing or inadequate coverage as a finding with the affected behavior, risk and specific test needed. In review-only work, leave files unchanged. For authorized repair, report findings first, then close gaps and run the updated tests.
- **Targeted verification.** Run both functional and performance checks for each affected shared flow on iPhone, iPad and Mac (Mac Catalyst or macOS). Use platform-specific entry points and gestures and separate references, even when the view code is shared. Run the applicable workloads in section 1 on all three, plus any known regression case. A device or runner being unavailable is a coverage gap. Only a genuinely unsupported behavior may be excluded with an explicit reason. Use the project's targeted command or the applicable test target directly. Keep routine runs scoped to affected scenarios.
- **Handover.** Report the tests run, data counts, environment, measured values, baseline or calibration status, verdict and evidence. If a required test cannot run, report the reason, unverified scope and risk. Give concrete reasons for exclusions. Never infer a performance pass from functional success.
- **Project automation.** Automate selection and reporting for registered scenarios on each code push or proposed merge. Include a stable smoke set for product changes and flag unmapped changes. Run the broader registered workload nightly and repeat critical paths on reference hardware for release candidates. Report missing automation separately from test results. Propagate failed and incomplete results to the automated check. Scheduling a larger suite does not replace the required targeted checks.
