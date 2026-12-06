# Release gate and finding format

## Definitions
Use one status per test case:
- PASS: executed with observable evidence matching defined expectations; for critical writes verify side effects, not just UI.
- FAIL: executed, observed a discrepancy from a relevant expected behavior. Describe consequences and reproducibility.
- BLOCKED: attempted but unavailable fixture, credentials, device, tooling, environment or upstream service prevent a verdict.
- NOT RUN: applicable but not executed. Source suspicion or screenshot-based hypothesis is not a runtime pass/fail.
- N/A: genuinely outside product promise or supported capabilities; explain. Do not use it to disguise missing tools.

For source checks, clearly identify a static invariant test (e.g., source directly contains a hardcoded clipping constraint) separately from runtime test status. Strong static evidence may support a confirmed code defect but cannot prove end-to-end behavior.

## Critical gates

Select all relevant gates before execution, and identify tests that satisfy them.

1. **Core journey:** first-time and returning user can complete critical task, including error/recovery path.
2. **Accessibility/reachability:** meaningful supported device configurations, large text and appearance; essential task does not require inaccessible controls.
3. **Integrity:** correct validation/localization, correct durable values, no unintended duplication or destructive side effects.
4. **Resilience:** critical tasks gracefully handle timeouts, interruptions and denied optional permissions, with defined recoverability.
5. **Identity and privacy:** where applicable account separation and server-enforced authorization checked with safe fixtures; no unauthorized data exposure.
6. **Scale/lifecycle:** data growth and promised durability/recovery verified on representative fixtures, upgrades if release affects schema/cache.
7. **Delivery:** relevant build and regression suite verified, no known ship-stopping regression, environment differences and rollout/rollback plan considered when applicable.

State each as verified, failed, partial, unverified or N/A and cite associated test IDs. Do not assume platform parity from a single browser/device. Gate applicability is product-specific; e.g., offline-first editing requires stronger offline behavior than a site that clearly requires connectivity.

## Verdict logic (in order)

- NO-GO: any confirmed P0/P1 on relevant supported flow, or documented unacceptable release harm, even with many passes.
- INSUFFICIENT EVIDENCE: no confirmed release blocker but a relevant critical gate not verified; static-only/screenshot-only gets this for a runtime release decision.
- CONDITIONAL GO: all relevant critical gates verified, nonblocking residual risks remain with explicit acceptance criteria/mitigation and owners if known.
- GO (tested scope only): all relevant critical gates verified; no open blocking issue and no material condition. Clearly communicate scope, limitations and date/version. Never claim guaranteed safety.

When asked only for a code review/feature review, qualify verdict to that feature and tested scope; avoid unnecessary full-app conclusions.

## Optional metrics

Count explicit test cases, not rubric sections. Freeze the planned applicable set before execution, revise transparently if scope changes.
- Applicable = PASS + FAIL + BLOCKED + NOT RUN; exclude N/A.
- Execution coverage = (PASS + FAIL) / Applicable × 100%.
- Observed pass rate = PASS / (PASS + FAIL) × 100%.
- If denominator zero, report unavailable.
- Report actual counts and both percentages together; no single synthetic quality score. Do not use high pass rate to override a failed gate or missing critical coverage.
- If testing baseline item composed of multiple tests, FAIL if any relevant executed case fails; PASS only if all prescribed applicable cases assigned to that item passed; otherwise BLOCKED if a required case blocked, else NOT RUN. Include child statuses.

## Output contract

### Executive summary
App/version/environment, mode, verdict, scope, critical journey, coverage counts, open findings by P0–P3, most consequential three actions.

### Reality Ten
| ID | Status | Evidence / user impact | Next action |
|---|---|---|---|
Include all ten rows and extended case results relevant to scope. Mark mock vs actual as needed.

### Confirmed finding
- ID / severity / confidence / short consequence-oriented title.
- Affected users/platform/conditions.
- Preconditions and precise ordered reproduction.
- Expected vs observed actual result.
- Evidence pointer and method; suspected root cause separately labeled with file/line if available.
- Minimal actionable remediation.
- Regression test (input, action, assertion) and verification status.

### Hypotheses and coverage gaps
List suspected problem, why plausible, what evidence is missing and the next cheapest decisive test. Include blocked/untested devices/conditions; distinguish tool limitations from app defects.

### Release gates and next steps
Gate status and test references; actionable ordered backlog by severity and dependence. When authorized fixes were made, show the exact commands/results before and after, changed files, remaining risks. Never state a fix is verified if only code inspection or a nominal build completed.

## Example of calibrated reporting

A checkout demo returns a success toast when Save is double tapped, but a test account now has two intended-single-order records. Report confirmed failure of R07, severity tied to real downstream consequences (P0 if it creates unintended payment, otherwise often P1). Repro from clean fixture; inspect record IDs and transaction state. Recommend atomic deduplication per logical checkout intent and retain ability to place a second intended order. A button disabled after the first click is not sufficient evidence of server-side correctness. If only a screenshot of the toast exists, report R07 NOT RUN and the duplicate risk as a hypothesis.
