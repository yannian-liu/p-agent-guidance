# Planist UI Testing Standard

This standard applies to all Planist products and shared UI components. It extends the functional, navigation, accessibility, platform, test ownership and review requirements in the shared `AGENTS.md`. All six sections are mandatory for applicable behavior. A successful flow and a responsive flow require separate evidence.

Each project owns its scenario registry, fixture generators, platform-specific inputs, test names, commands, calibrated budgets, approved baselines and automated jobs. For each distinct user action and scrollable region in scope, record the owning entry point, observable result, applicable profiles and platforms, and named tests. Explain equivalent cases or specific exclusions. A missing runner or missing test is a gap, never an exclusion.

## 1. Make data scale reproducible

- Measure the amount of content in the affected view independently from the size of the underlying store. Include empty or first use, normal, busy, large history with unchanged active content, dense and extreme cases where applicable.
- For record-based collections, use the default profiles below. Keep active records identical between Medium and Large and between Small and SparseHistory. For bounded or different workloads, document meaningful equivalents and the supported limits.
- Fix the seed, content complexity, reference date, ordering, presentation settings and starting state. Verify actual counts after filtering and the expected visible anchors. Keep data generation outside interaction measurements. Measure first load separately from first and repeated interactions.

| Profile | Active collection | Total store |
| --- | ---: | ---: |
| Empty | 0 | 0 |
| Small | 30 | 30 |
| Medium | 150 | 150 |
| Large | 150 | 10,000 |
| Heavy | 1,000 | 10,000 |
| Extreme | 10,000 | 10,000 |
| SparseHistory | 30 | 10,000 |

## 2. Exercise real interactions and assert outcomes

- Use the real user entry point and input. A functional timeout or existence check alone cannot establish response time. Assert the intended destination, mutation or recovery and exercise the next meaningful action. Measure both first use and reopening when their work differs.
- For scrolling, cover slow drag, fast flick and deceleration, repeated motion, reversal, first and repeat passes, updates during motion, immediate interaction after scrolling and horizontal paging where supported. Include deep positions in long collections.
- Specify the target container, starting anchor, input and expected displacement or destination. Verify that the correct content moved and remained usable. Use full-app tests for routing and integration. Use isolated hosts for controlled scale and repeatability. Preserve production behavior.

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
- Calibrate normal variation with repeated unchanged runs. Define sample counts, noise margins, tail statistics and confirmation rules before enforcing a limit. Retain original runs and review baseline or budget changes independently. Never replace a baseline automatically with the candidate result.
- Produce a human-readable summary and machine-readable results per revision. Include expected and executed coverage, data counts, environment, sample count, reference, current value, delta, budget, verdict, reproduction command and evidence. Use synthetic data and privacy-safe artifacts.
- Distinguish pass, warning, regression, functional failure, incomplete and justified exclusion. Missing required evidence cannot pass. When a comparable baseline is missing, record the initial measurements and flag the pending calibration. Keep performance limits advisory until repeatability and detection controls are demonstrated. Confirmed regressions on enforced checks block release.

## 6. Make performance part of development, review and delivery

- **Scope.** Grow coverage as features are introduced, changed or reviewed. Include existing behavior in the current scope and trace shared data, rendering and component changes to affected consumers. Do not require an app-wide inventory or backfill to begin testing a feature.
- **Implementation and authorized repair.** Map the affected actions, scrollable regions, data profiles and platforms to named tests. Add or update missing or inadequate performance tests alongside the work. Reuse existing UI test targets and add only the test support needed for these cases. A missing project-wide runner or baseline must not prevent collecting initial measurements. Keep a reproducible regression case for every confirmed performance fix.
- **Review.** Follow the shared review order. Verify real outcomes, measurement validity, comparable results and any proposed change to budgets or baselines. Run existing targeted performance tests even in review-only work. Report missing or inadequate coverage as a finding with the affected behavior, risk and specific test needed. In review-only work, leave files unchanged. For authorized repair, report findings first, then close gaps and run the updated tests.
- **Targeted verification.** Exercise the relevant interactions on a representative profile and a high-volume profile when scale affects the path. Include a specific regression workload when one is known. Use the project's targeted command or the applicable test target directly. Keep routine runs limited to the affected scenarios. Reserve the full stress matrix for scheduled checks.
- **Handover.** Report the tests run, data counts, environment, measured values, baseline or calibration status, verdict and evidence. If a required test cannot run, report the reason, unverified scope and risk. Give concrete reasons for exclusions. Never infer a performance pass from functional success.
- **Project automation.** Automate selection and reporting for registered scenarios on each code push or proposed merge. Include a stable smoke set for product changes and flag unmapped changes. Run the broader registered workload nightly and repeat critical paths on reference hardware for release candidates. Report missing automation separately from test results. Enable blocking performance comparisons per scenario as calibration succeeds.
