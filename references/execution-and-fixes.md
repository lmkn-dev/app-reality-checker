# Execution and remediation

## Discover first
Inspect manifest, lockfile, route tree, build/test scripts, environment instructions, data schema, migrations, error handling, persistence, authentication, API handlers and existing tests. Respect repository conventions and tool permissions. Do not open or print secrets; distinguish environment variable names from values. Use the project's package manager and existing scripts; avoid unrelated upgrades and dependency churn.

Check which surfaces can actually be used: local preview, authorized live URL, browser automation, simulator/emulator, physical device, source, logs. Prefer existing test framework (Playwright/Cypress, XCTest, Espresso, unit/integration test runner, etc.) if present. Do not install dependencies or access external services if not authorized or unavailable. If no runtime, perform precise source review and write reproducible test plans.

## Test routing by evidence type

- Unit: parsers, validators, calculations, state transitions, idempotency key generation; table-driven boundary inputs.
- Integration: API error contracts, permissions, identity isolation, transaction semantics, retry after commit, persistence, migrations, provider mocks and database uniqueness/invariants.
- End-to-end: real journey, focus/keyboard, theme, viewport, loading/errors, navigation, durable effects across reload.
- Manual/assistive: real screen reader and platform permission prompts, OS dynamic text, physical keyboard/safe areas, gestures, sign-in flows when automation is inappropriate.
- Visual: compare actual captures under a controlled baseline, focus on functionality/legibility and do not treat every pixel difference as defect.

Start with existing test commands/build checks if code is available. Record exact commands, exit codes, relevant failure assertions; unrelated existing failures remain visible. Avoid claiming "all green" unless the exact suite ran successfully.

## Deterministic test design
Build fixtures with stable IDs and timestamps and an isolated cleanup strategy. Use public UI selectors with accessible labels or stable test IDs; avoid brittle nth-child or arbitrary sleep. Use explicit waits for observable state rather than fake success via mocks. Mock failures at defined boundaries and label mocked vs real evidence.

For a write under bad network:
1. Record count and logical operation identity.
2. Trigger once, suppress response after commit in controlled harness if possible.
3. Retry the same logical operation.
4. Assert response/status and resulting count, identities, money/entitlement/notifications as applicable.
5. Trigger a genuinely new intent and confirm separate outcome.
6. Verify reload/re-login and cleanup in sandbox.

For durability/migrations, snapshot fixture data, run on disposable copy, assert schema and data invariants, restart/reopen; verify recovery if deliberately interrupted. If a real device is unavailable, label browser viewport evidence correctly.

## Fix patterns and invariants

| Area | Robust direction | Avoid |
|---|---|---|
| Theme | semantic colors/tokens, platform setting + explicit override | scattered fixed light colors; destructive blanket invert |
| Layout | fluid constraints, wrapping, resilient scroll, safe-area/keyboard accommodation | fixed heights, hiding errors/CTAs, disabling zoom |
| Input | locale-aware parse/display, server validation, Unicode round-trip, explicit ambiguity handling | replacing all punctuation, ASCII-only names, floating-point money shortcuts |
| Request lifecycle | cancellation, timeout, observable loading/error/retry, ignore stale results | forever spinner, swallowing exceptions, marking success before commit |
| Repeated writes | unique intent/idempotency key, scoped constraint, atomic transition, safe retries | debounce-only, globally rejecting valid separate intents |
| Permissions | just-in-time requests, optional fallback and limited-access handling | blocking unrelated features, repeated permission nagging |
| Data scale | pagination, stable ordering, indexes where justified, virtualization where meaningful, cancellation | all-at-once rendering/queries, unbounded caches |
| Persistence | explicit source of truth, recoverable sync, migration tests, user-scope caches | assuming uninstall preserves local state, silent destructive reset |
| Security/privacy | authenticated and authorized server-side access, safe rendering, least privilege, sanitized logs | UI-only role checks, invasive live probing, revealing secrets |
| Accessibility | semantic controls, focus management, accessible names, reduced motion | div-only button, hover-only, removing focus styling |

Add regression coverage nearest the violated invariant and an end-to-end assertion for critical journeys where feasible. Preserve architecture unless materially justified. Explain why a correction works, not simply what line changed. After a fix, rerun the exact reproduction and neighboring cases. If runtime verification is unavailable, label implementation unverified rather than fixed-and-tested.

## Safety boundaries
- Use synthetic inputs, nonproduction accounts and disposable data; never trigger real payments, outbound notifications, deletions, high-volume traffic or permission changes without authorization.
- Perform authorization/negative testing only for explicitly authorized target and test data; no guessing credentials, accessing real third-party private records, scanning unrelated endpoints or attempting exploit chains. Stop after enough evidence to communicate risk.
- For production read-only checks avoid actions that could change real state. If necessary request test access once and continue independent checks.
- Redact tokens, PII, cookies and private records from screenshots/logs and reports; avoid exposing them in final output.
- This workflow is not a security penetration test or formal accessibility certification.
