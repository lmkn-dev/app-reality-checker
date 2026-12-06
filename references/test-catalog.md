# Real-world test catalog

## Contents
- Baseline R01–R10
- Extended scenarios X01–X18
- Compound stress matrix
- Domain-specific branches

Use synthetic data, supported environments and safe sandboxes. These are test designs, not claims of conformance. Adapt expected outcomes to documented product promises; explicitly mark unsupported features N/A.

## Baseline: the Reality Ten

### R01 — Appearance and visual contrast
- Test light, dark, system setting, live toggle while modal/keyboard is open; refresh and restart with preference.
- Inspect text, placeholders, focus rings, icons, charts, badges, SVGs, borders, images, shadows, toast, selected/disabled states, native status bar and browser/PWA chrome.
- Expected: meaningful content and controls remain legible; no invisible icons, flash of wrong theme or unreadable error. Do not force a theme against an explicit setting.
- Evidence: matched screenshots across themes; measured contrast if tooling is available; record method, not guessed ratios.

### R02 — Text scale and accessibility
- Test OS default and largest supported accessibility text, web zoom at 200% and narrow reflow (e.g. 320 CSS px where applicable); long labels, long translations.
- Navigate using keyboard and, when available, screen reader. Check focus order/visibility, modal focus, accessible names, roles, announcements, headings, error linkage, and non-color cues.
- Expected: text does not clip; essential buttons remain reachable; labels wrap, layouts reflow, UI does not depend on color or hover alone. Exceptions for inherently two-dimensional content need an accessible alternative.
- Evidence: actual render plus accessibility tree/assistive-tech observations; automated audit alone is incomplete.

### R03 — Device, viewport, input surfaces
- Test a 320×568 or comparable compact logical viewport, common mobile viewport, tablet and wide desktop where supported; portrait/landscape; real small device if available.
- Open soft keyboard on first/last input, numeric/email keyboard, autofill; open dialogs, fixed bottom bars, menus, scroll areas; test notch/safe-area and dynamic browser chrome.
- Test touch target reachability, long press, swipe, orientation while editing, focus restoration; mouse, keyboard and touch interactions.
- Expected: no horizontal overflow for ordinary content, obscured primary CTA, trapped scrolling or unintended navigation; input stays visible, form can submit without losing draft. Simulated viewport does not prove real OS/keyboard behavior.

### R04 — Network and service degradation
- Load cold offline and from warm cache; throttle to slow/high latency; disconnect before request, while sending, after server commit before response, during upload/download, and reconnect.
- Simulate timeout, DNS/network failure, 401/403, 429, 5xx, malformed/partial response, stale/reordered responses where local mocks permit.
- Expected: bounded loading states, honest online/offline/unknown status, explicit error and actionable retry; no silent success, duplicate write or lost draft. Only promise offline actions that are actually durable and supported.
- Verify pending/synced/failed transitions, reconciliation and actual server state. Retry only safe/idempotent work; respect backoff; do not overwhelm live services.

### R05 — Human language and identity
- Enter Jürgen, Zoë, Łukasz, José, O’Connor, Anne-Marie, 李娜, محمد, names with multiple spaces, leading/trailing spaces, single-character names, accents in decomposed form, long names, emoji when permitted.
- Exercise create/edit/read/search/export/import, capitalization, Unicode round-trip and validation. Test long strings and legitimate punctuation without applying ASCII-only restrictions to human names.
- Include pasted input, line breaks/control characters where relevant, IME composition, right-to-left content and bidirectional text. Preserve user-intended display; normalize for lookup only where justified.
- Expected: valid input is accepted and faithfully persisted; invalid input is handled safely and explained; never silently corrupt names or execute markup.

### R06 — Locale, units and arithmetic
- For a supported locale test 3,50 vs 3.50; 1.234,56 vs 1,234.56; currency symbols, spaces/nonbreaking spaces, zero, negative (if valid), boundary max, too many decimals, blank, ambiguous separators, NaN-like text, exponent notation if unsupported.
- Test amounts, percentages, date order (03/04), units and currency rounding. Check locale parsing, normalized storage, display, sorting, export, arithmetic and server validation.
- Expected: explicit locale-aware parsing, reject ambiguous/invalid values rather than guessing, preserve correct numeric value, no truncation; use suitable exact decimal/minor-unit representation for monetary amounts when applicable.
- Example: German locale input 3,50 EUR results in amount 3.50 EUR, not 350 or 3; use business-specific rounding and scale.

### R07 — Repetition, ordering and concurrency
- Double/triple tap Save/Buy/Send, refresh, back/forward, resubmit, use two tabs/devices and retry after timeout. Try rapid changes with out-of-order replies.
- Assert server side effects, item IDs, balances, notifications and histories; test same operation repeated vs intentionally separate operations.
- Expected: only one side effect per logical intent, independent intentional actions still work; in-flight indication, safe retry, server-side idempotency/constraints or appropriate concurrency controls; never rely solely on debounce.
- Verify transaction boundaries and concurrent edit conflict behavior; avoid silently overwriting newer changes.

### R08 — Permissions, consent and integrations
- Deny, dismiss, grant limited, grant then revoke camera, location, microphone, contacts, notification, photos, tracking and other relevant permissions; test expired integration tokens.
- Test restricted device/browser, permission dialog dismissed and external service refusal. Distinguish optional from genuinely essential feature capabilities.
- Expected: no forced optional consent, no denial loops; feature-specific explanation and fallback or settings path. A denied camera permission can block scanning, not unrelated navigation. No data capture before necessary permission.
- Record real OS dialogs separately from UI mocks.

### R09 — Scale and longevity
- Seed 0, 1, 20, 100, 3,000 and domain-appropriate upper expected count in a disposable database/account; use realistic lengths, attachments, duplicates and timestamps. Avoid loading production with synthetic data.
- Test load, pagination/infinite scroll, CRUD, filtering/sorting/search, export, sync, repeated navigation, cache retention, memory use/storage limit, and slow device.
- Expected: correct complete results, stable ordering/no duplicates across pages, responsive controls, bounded memory/network use, no silent truncation. Define app-specific budgets before testing; measure locally with actual data and report device/network.
- Measure cold/warm launch, first useful content and representative interaction latency where possible. Do not invent benchmarks.

### R10 — Durability, lifecycle and identity
- Create/edit/delete synthetic data; verify reload, process kill/background, reopening, sign out/in, session expiry, upgrade/migration from prior supported version, browser storage eviction, uninstall/reinstall or new device only in disposable environment.
- Test account-bound data recovery, guest/local-only data transparency, backup/restore if promised, cache vs source of truth, account switching, and operational recovery. Distinguish intentional deletion from reinstall.
- Expected: promised durable data returns intact to the correct user, no cross-account cache leak, safe migration; if intentionally local-only, explain loss before destructive action and offer export/backup if supported.
- Never assume uninstall must preserve local-only data or test deletion on live personal data.

## Extended scenario catalog

| ID | Stressor and method | Expected outcome |
|---|---|---|
| X01 | First launch, skip onboarding, return after weeks, deep-link directly into protected screen | Clear starting point, useful next action, valid auth redirect and return path. |
| X02 | Empty, loading, partial, populated, stale and failed states on each primary surface | Distinct state semantics, recovery and no flicker/false success. |
| X03 | Back, cancel, escape, swipe-back, refresh and close while draft or modal is active | Predictable navigation, correct history, preserve or explicitly discard draft. |
| X04 | Wrong password, expired session during edit, reset, logout/back, sign in as another user | Recover task safely without exposing data; invalidate session as designed. |
| X05 | Two accounts/roles in test environment; direct access to own vs other's synthetic item; changed privileges | Enforce authorization on server, no hidden-only controls or cross-account data; stop on unexpected exposure. |
| X06 | Boundary lengths, missing/null fields, invalid enum, HTML-like text, paste and malformed response | Safe validation at trust boundary; render untrusted text safely, no crashes or data loss. |
| X07 | Time zone change, daylight saving, midnight, leap day, month/year boundary, locale switch | Correct stored temporal semantics (instant vs calendar date), no skipped/duplicate events; clear display. |
| X08 | Two versions of same record, out-of-order responses, multi-tab edit/delete | Explicit conflict policy, no silent lost update or stale response overwriting recent state. |
| X09 | Upload zero/large files, unsupported type, misleading extension, interrupted upload, duplicate file names | Enforced size/type boundaries, safe storage and cancellation, no ghost records. |
| X10 | API quota exhausted, dependency unavailable, partial failures, degraded CDN | Scoped degradation, bounded retries, honest status, no destructive fallback. |
| X11 | Browser refresh, deep link, private mode, disabled storage, stale PWA service worker, offline-to-online update | No blank shell; consistent assets and migrations; recover without data loss. |
| X12 | Screen reader, keyboard-only, reduced motion, high contrast, one-handed touch | Core task accessible; focus and motion settings respected; no gesture-only essential control. |
| X13 | Notification or external link opens after session expiry, item deletion or update | Safe route/auth, clear item-not-found, no confidential content leakage. |
| X14 | Slow CPU, long session, many navigations, low storage, repeated image/list loading | Bounded work; no obvious leaks, runaway timers, stale subscriptions or irreversible corruption. |
| X15 | Error copy, cancel/retry, unsupported browser/device and account recovery | Plain-language explanation, concrete next action, no internal secrets in UI. |
| X16 | Export/import round-trip, schema migration, duplicate import, interrupted migration | Fidelity, validation, conflict/duplicate policy, recoverability and no silent overwrite. |
| X17 | Consent/accessibility preference persists, contact support, inspect safe telemetry in test environment | Respect opt-out; useful feedback routes, redact secrets and personal data. |
| X18 | Install/release build vs dev, feature flags, production-like config, unsupported/missing config | Correct build and graceful configuration failure; no dev secrets or mock success in shipped app. |

## Compound stress matrix

Choose high-risk combinations based on the app; do not exhaustively multiply every variable.

| Combination | Assertion |
|---|---|
| Compact screen + maximum text + keyboard + validation error | Error and submit remain reachable. |
| Dark theme + modal + long translated content | Controls are readable and scroll/focus correctly. |
| Offline write + repeated tap + reconnect | Durable state is honest; one intended operation. |
| Server commit + lost response + retry | Return same logical outcome; no duplicate charge/record. |
| Expired session + unsaved draft + refresh | Recover or explicitly preserve/discard draft; no leak. |
| 3,000 records + slow network + scroll then search | Responsive and correct results; stale requests do not win. |
| Locale switch + existing monetary records + export | Values unchanged; only intended formatting changes. |
| Account switch + stale cache + deep link | Correct identity scope before rendering any private content. |
| Upgrade + pending offline writes + process kill | No corrupt migration or lost work; recover safely. |
| Denied notifications + onboarding + reinstall | Core flow remains available and consent is respected. |

## Domain-specific branches

- Commerce/payments: sandbox only; payment authorization/capture, duplicate callbacks, pending/failure/chargeback/refund and entitlement reconciliation, rounding/quantity/stock, no real charges.
- AI apps: timeouts, streaming disconnect, cancellation, duplicate billing, malformed/empty output, model/provider failure, input/output size limits, untrusted content/prompt injection, private data isolation; never mark hallucination checks passed from a single happy response.
- Calendar/productivity: time zones, recurring events, overlapping edits, notification opt-out, history and unsynced drafts.
- Games: pause/resume, loss of connection, state recovery, input modalities, repeated reward claim, leaderboard identity, integrity of progress; no manipulation of live rankings.
- Auth/multi-tenant SaaS: role transitions, user/tenant boundaries, invite expiry, session invalidation, correct ownership checks and deletion/export promises.
- Media: interrupted playback/upload, seek, background/foreground, file limits, accessibility captions where applicable.
- Desktop/native: keyboard shortcuts, focus, file paths/permissions, window resize, background/resume and platform settings. Use real OS/simulator where possible; do not equate browser tests with native tests.
