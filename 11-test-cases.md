# 11 - Test Cases

## Overview

A **test case** is a single, repeatable check that verifies one behaviour of
the app. This document explains how Unotech writes test cases for Flutter
projects, the format we use, and a **library of standard test cases** that
every Flutter project should adapt and run.

Use this document as:

- A **reference** when writing new test cases
- A **starter pack** of test cases that apply to most Flutter apps
- A **review artefact** to share with the client so they can confirm coverage

---

## What Makes a Good Test Case

| Quality | Definition |
|---------|-----------|
| **Atomic** | Verifies one behaviour, not many |
| **Repeatable** | Anyone following the steps gets the same result |
| **Self-contained** | All pre-conditions are stated; no hidden setup |
| **Observable** | The expected result is something a tester can see or measure |
| **Prioritised** | Marked High / Medium / Low so testers know what to run first |
| **Traceable** | Links back to a requirement, ticket, or user story |

A poor test case is vague ("Login works"); a good one is precise
("Given a verified account, when the user submits valid credentials, the app
navigates to the home screen within 3 seconds").

---

## Standard Test Case Fields

Every test case — whether in a Feature Test Plan, the regression checklist,
or this catalogue — uses the same fields:

| Field | Description | Example |
|-------|-------------|---------|
| **ID** | Unique identifier within the project | `TC-AUTH-01` |
| **Title** | One-line description | `Login with valid credentials` |
| **Area** | Functional area | `Authentication` |
| **Priority** | High / Medium / Low | `High` |
| **Type** | Functional / Negative / Boundary / UX / Performance / Security / Accessibility | `Functional` |
| **Pre-conditions** | App state, user state, network state, test data | `User exists and is verified` |
| **Steps** | Numbered actions a tester performs | `1. Open app  2. Tap Login  3. Enter creds` |
| **Expected Result** | What should happen | `Lands on home screen within 3s` |
| **Test Data** | Specific inputs to use | `email: qa+verified@unotechno.com` |
| **Devices** | Which device tier this applies to | `Tier 1` |
| **Automated?** | Yes / No / Partial | `No` |
| **Owner** | Who runs the case | `QA` / `Dev` |
| **Effort** | Time to run + log the case once | `0.5h` |
| **Linked Requirement** | Ticket / user story | `TICKET-123` |

### Effort Sizing Guide

| Case Complexity | Effort |
|-----------------|--------|
| Trivial validator / empty-field check | `0.25h` |
| Standard functional case (single screen, single action) | `0.5h` |
| Multi-step flow (form fill + submit + verify) | `1h` |
| Cross-screen integration (deep link, payment, push) | `1.5h` |
| Full end-to-end with external dependency | `2h+` |

Sum the Effort column for a feature's test plan to forecast manual QA time
and check it against the 20% allocation. If the sum exceeds the allocation,
either cut Low-priority cases or escalate to the PM — do not silently skip
cases.

> The catalogue tables in the rest of this document **omit Effort and Owner
> for readability** — they are reference content, not run plans. When copying
> cases into a project's test plan, fill in Effort (from the table above) and
> Owner (`QA` / `Dev`).

---

## Test Case ID Convention

`TC-<AREA>-<NN>`

| Area Code | Meaning |
|-----------|---------|
| `AUTH` | Authentication / session |
| `REG` | Registration / signup |
| `NAV` | Navigation / routing / deep links |
| `FORM` | Form validation |
| `NET` | Network / offline / errors |
| `STORE` | Local storage / caching |
| `PUSH` | Push notifications |
| `PAY` | Payment / subscription |
| `PERM` | Permissions |
| `THEME` | Theming / dark mode / typography |
| `A11Y` | Accessibility |
| `LIFE` | App lifecycle (background, kill, restore) |
| `UPDATE` | App update / migration |
| `PERF` | Performance |
| `DEV` | Device-specific behaviour |

Examples: `TC-AUTH-01`, `TC-PAY-04`, `TC-A11Y-02`.

---

## Test Case Categories

Each category in the library below contains sample test cases that apply to
most Flutter apps. Copy them into your project's Feature Test Plan, adapt
the inputs and expected results, and remove the cases that do not apply.

| Category | When to Include |
|----------|----------------|
| [Authentication](#authentication-tc-auth) | Always |
| [Registration](#registration-tc-reg) | If signup is in scope |
| [Form Validation](#form-validation-tc-form) | Always |
| [Navigation & Deep Links](#navigation--deep-links-tc-nav) | Always |
| [Networking & Offline](#networking--offline-tc-net) | Always |
| [Local Storage & Cache](#local-storage--cache-tc-store) | Always |
| [Push Notifications](#push-notifications-tc-push) | If push is in scope |
| [Payments](#payments-tc-pay) | If payment is in scope |
| [Permissions](#permissions-tc-perm) | If app requests permissions |
| [Theming & Typography](#theming--typography-tc-theme) | Always |
| [Accessibility](#accessibility-tc-a11y) | Always |
| [App Lifecycle](#app-lifecycle-tc-life) | Always |
| [App Update & Migration](#app-update--migration-tc-update) | Always |
| [Performance](#performance-tc-perf) | Always — at least cold-start |
| [Device-Specific](#device-specific-tc-dev) | Always — at least one Android + one iOS |

---

## Authentication (`TC-AUTH`)

| ID | Title | Priority | Type | Pre-conditions | Steps | Expected Result |
|----|-------|----------|------|----------------|-------|-----------------|
| TC-AUTH-01 | Login with valid credentials | High | Functional | Verified account exists | 1. Open app  2. Tap Login  3. Enter valid email + password  4. Tap Submit | Lands on home screen within 3s; auth token stored |
| TC-AUTH-02 | Login with invalid password | High | Negative | Verified account exists | 1. Tap Login  2. Enter valid email + wrong password  3. Tap Submit | Shows "Invalid credentials" error; remains on login screen |
| TC-AUTH-03 | Login with unregistered email | High | Negative | — | 1. Tap Login  2. Enter unknown email + any password  3. Tap Submit | Shows "Account not found" or generic error per security policy |
| TC-AUTH-04 | Login with unverified email | High | Negative | Account exists but email is not verified | 1. Tap Login  2. Enter valid creds  3. Tap Submit | Shows "Please verify your email" + "Resend verification" action |
| TC-AUTH-05 | Empty email field | High | Negative | — | 1. Tap Login  2. Leave email blank  3. Tap Submit | Inline validator: "Email is required" |
| TC-AUTH-06 | Empty password field | High | Negative | — | 1. Tap Login  2. Enter valid email, blank password  3. Tap Submit | Inline validator: "Password is required" |
| TC-AUTH-07 | Login → background → foreground keeps user logged in | High | Functional | User logged in | 1. Background the app for 30s  2. Resume | Same screen restored; user still logged in |
| TC-AUTH-08 | Logout clears session | High | Functional | User logged in | 1. Open settings  2. Tap Logout  3. Confirm | Returns to login screen; cached auth token cleared from storage |
| TC-AUTH-09 | Expired token triggers refresh | High | Functional | User logged in; access token expired | 1. Trigger an authenticated API call (e.g., refresh home) | Token refreshes silently; API call succeeds; no logout |
| TC-AUTH-10 | Refresh token expired forces re-login | High | Functional | User logged in; refresh token expired | 1. Trigger an authenticated API call | User is logged out gracefully with a "Session expired" message |
| TC-AUTH-11 | Biometric login (if enabled) | Medium | Functional | Biometric set up on device + enabled in app | 1. Tap "Login with Face ID / fingerprint" | Biometric prompt shown; on success, lands on home |
| TC-AUTH-12 | Biometric login when device biometric is removed | Medium | Negative | Biometric was enabled in-app, then removed from device settings | 1. Tap "Login with biometric" | Falls back to email/password; in-app biometric toggle disabled |

---

## Registration (`TC-REG`)

| ID | Title | Priority | Type | Pre-conditions | Steps | Expected Result |
|----|-------|----------|------|----------------|-------|-----------------|
| TC-REG-01 | Signup with valid details | High | Functional | Email not already registered | 1. Tap Signup  2. Fill name, email, password  3. Submit | Account created; verification email sent; user routed per policy |
| TC-REG-02 | Signup with existing email | High | Negative | Email already registered | 1. Submit signup form with existing email | Shows "An account with this email already exists" |
| TC-REG-03 | Password too short | High | Boundary | — | 1. Enter password under minimum length | Inline error: "Password must be at least N characters" |
| TC-REG-04 | Password missing required character class | High | Negative | Password policy requires upper/lower/digit/symbol | 1. Enter password missing a required class | Inline error listing the missing requirement |
| TC-REG-05 | Verification link opens deep link | High | Functional | Just signed up | 1. Open verification email  2. Tap link on the device | App opens to verified state; user routed to home |
| TC-REG-06 | Resend verification email | Medium | Functional | Unverified account | 1. Tap "Resend verification" | New email sent; cooldown timer shown to prevent spam |
| TC-REG-07 | Signup with disposable email (if blocked) | Medium | Negative | Project blocks disposable domains | 1. Submit with `@mailinator.com` etc. | Inline error: domain not allowed |

---

## Form Validation (`TC-FORM`)

| ID | Title | Priority | Type | Steps | Expected Result |
|----|-------|----------|------|-------|-----------------|
| TC-FORM-01 | Required field shows error when blurred empty | High | Negative | 1. Focus a required field  2. Leave it blank  3. Move focus | Field shows required-error state immediately |
| TC-FORM-02 | Email format validation | High | Functional | 1. Enter `not-an-email`  2. Submit | "Enter a valid email" |
| TC-FORM-03 | Phone number format validation | High | Functional | 1. Enter `abc123`  2. Submit | "Enter a valid phone number" |
| TC-FORM-04 | Max length enforced | Medium | Boundary | 1. Type past the field's maxLength | Input stops accepting characters at the limit |
| TC-FORM-05 | Special-character input is accepted in name | Medium | Boundary | 1. Enter `O'Brien` as name  2. Submit | Accepted without error |
| TC-FORM-06 | Pasting valid input populates the field | Low | UX | 1. Paste a valid email into the email field | Field populates correctly; validator clears |
| TC-FORM-07 | Submitting with form invalid shows errors on all fields | High | Functional | 1. Tap Submit with multiple invalid fields | All invalid fields show errors at once |
| TC-FORM-08 | Form persists across screen rotation | Medium | UX | 1. Fill form  2. Rotate device | Field values retained |

---

## Navigation & Deep Links (`TC-NAV`)

| ID | Title | Priority | Type | Pre-conditions | Steps | Expected Result |
|----|-------|----------|------|----------------|-------|-----------------|
| TC-NAV-01 | Bottom-tab navigation switches screens | High | Functional | User logged in | 1. Tap each bottom tab | Each tab loads its screen; selected tab indicator updates |
| TC-NAV-02 | Back button returns to previous screen | High | Functional | On a nested screen | 1. Tap system back / in-app back | Returns to previous screen with prior state |
| TC-NAV-03 | Hardware back exits app from root (Android) | Medium | Functional | Android; at root screen | 1. Press hardware back | App backgrounds (does not crash) |
| TC-NAV-04 | Deep link opens correct screen when app is closed | High | Functional | App not running | 1. Tap a deep link (e.g., `myapp://order/123`) | App launches and navigates directly to order 123 |
| TC-NAV-05 | Deep link opens correct screen when app is backgrounded | High | Functional | App backgrounded | 1. Tap a deep link | App resumes and navigates to the deep-linked screen |
| TC-NAV-06 | Deep link requires login when applicable | High | Security | Not logged in | 1. Tap an authenticated deep link | Routed to login first; after login, routed to the intended screen |
| TC-NAV-07 | Universal / App Links open in app, not browser | Medium | Functional | iOS / Android associated domains configured | 1. Tap an HTTPS link to your domain | Opens in app, not the browser |
| TC-NAV-08 | Back navigation does not duplicate screens | Medium | Functional | Push the same screen via two paths | Stack depth remains correct; no duplicates |

---

## Networking & Offline (`TC-NET`)

| ID | Title | Priority | Type | Steps | Expected Result |
|----|-------|----------|------|-------|-----------------|
| TC-NET-01 | API success — happy path | High | Functional | 1. Trigger an API-backed screen with normal connectivity | Data loads; loading indicator hides |
| TC-NET-02 | Offline at app launch | High | Negative | 1. Enable airplane mode  2. Open app | Offline banner / state shown; cached data displayed if available |
| TC-NET-03 | Offline mid-action | High | Negative | 1. Begin action  2. Toggle airplane mode  3. Complete action | Error shown with retry option; no app crash |
| TC-NET-04 | Slow network (3G simulation) | Medium | UX | 1. Throttle to 3G  2. Load a screen | Loading state visible; UI doesn't appear frozen |
| TC-NET-05 | API timeout | High | Negative | 1. Block API or set very short timeout | Times out cleanly with user-facing error; no spinner forever |
| TC-NET-06 | API returns 4xx | High | Negative | 1. Server returns 400/401/403/404 | Mapped to a user-friendly message; logged for diagnostics |
| TC-NET-07 | API returns 5xx | High | Negative | 1. Server returns 500/502/503 | Generic error + retry; logged with request context |
| TC-NET-08 | Pull-to-refresh fetches fresh data | Medium | Functional | 1. On a list  2. Pull down | Refresh indicator shown; list updates with latest data |
| TC-NET-09 | Pagination loads next page | Medium | Functional | 1. Scroll to bottom of paginated list | Next page loads; loader at bottom; no duplicates |
| TC-NET-10 | Recovering from offline → online | High | Functional | 1. Open app offline  2. Re-enable network | App auto-fetches or shows "Tap to retry"; no stale offline banner |

---

## Local Storage & Cache (`TC-STORE`)

| ID | Title | Priority | Type | Steps | Expected Result |
|----|-------|----------|------|-------|-----------------|
| TC-STORE-01 | User preferences persist across launches | High | Functional | 1. Set a preference  2. Kill app  3. Reopen | Preference is preserved |
| TC-STORE-02 | Auth token stored in secure storage, not plain prefs | High | Security | 1. Inspect storage after login (debug build) | Token is in secure / encrypted storage |
| TC-STORE-03 | Cached list shown offline | Medium | Functional | 1. Load list online  2. Go offline  3. Reopen screen | Cached list shown with "Last updated" indicator |
| TC-STORE-04 | Cache invalidated on logout | High | Security | 1. Logout  2. Inspect storage | User-specific cache cleared |
| TC-STORE-05 | Cache invalidated on TTL expiry | Medium | Functional | 1. Load data  2. Wait past TTL  3. Reopen screen | Re-fetches from network |
| TC-STORE-06 | Schema migration on app update | High | Functional | 1. Install older version with data  2. Upgrade to new version | Data migrated correctly; no crash on launch |

---

## Push Notifications (`TC-PUSH`)

| ID | Title | Priority | Type | Pre-conditions | Steps | Expected Result |
|----|-------|----------|------|----------------|-------|-----------------|
| TC-PUSH-01 | Permission prompt on first launch | High | Functional | iOS / Android 13+ | 1. Open app for the first time | OS permission prompt shown at the correct moment |
| TC-PUSH-02 | Notification received in foreground | High | Functional | App in foreground; permission granted | 1. Send a push to the device | In-app banner / toast shown; no system notification duplicate |
| TC-PUSH-03 | Notification received in background | High | Functional | App backgrounded | 1. Send a push | System notification appears in tray |
| TC-PUSH-04 | Notification received when app killed | High | Functional | App killed | 1. Send a push | System notification appears |
| TC-PUSH-05 | Tapping notification deep-links to correct screen | High | Functional | Background or killed | 1. Tap the notification | App opens to the target screen with context |
| TC-PUSH-06 | Notification with payload renders payload | Medium | Functional | Send rich payload | 1. Receive notification | Payload data shown / processed correctly |
| TC-PUSH-07 | User denies permission, app degrades gracefully | High | Negative | Deny notifications | 1. Trigger flow that would have shown a notification | App functions; settings show "Notifications disabled" with link to OS settings |
| TC-PUSH-08 | Notification token refresh on reinstall | Medium | Functional | Uninstall + reinstall | 1. Reinstall and log in | New FCM/APNS token registered with backend |

---

## Payments (`TC-PAY`)

| ID | Title | Priority | Type | Pre-conditions | Steps | Expected Result |
|----|-------|----------|------|----------------|-------|-----------------|
| TC-PAY-01 | Successful card payment | High | Functional | Test mode; valid test card | 1. Add to cart  2. Checkout  3. Enter test card `4242 4242 4242 4242`  4. Pay | Payment succeeds; receipt screen shown; order created in backend |
| TC-PAY-02 | Card declined | High | Negative | Test card `4000 0000 0000 0002` | 1. Checkout with declined card | Decline message shown; order not created; cart preserved |
| TC-PAY-03 | 3D Secure authentication | High | Functional | Test card requiring 3DS | 1. Pay  2. Complete 3DS prompt | Returns to app on success; payment completes |
| TC-PAY-04 | Network drop mid-payment | High | Negative | — | 1. Tap Pay  2. Toggle airplane mode  3. Restore network | No double-charge; user sees clear pending / failed state |
| TC-PAY-05 | Invalid CVV / expiry / number | High | Negative | — | 1. Enter clearly invalid card data | Inline validation prevents submit |
| TC-PAY-06 | Payment with insufficient funds | High | Negative | Use Stripe test card for insufficient funds | 1. Pay | Specific decline message; user can retry with different card |
| TC-PAY-07 | Refund (if in scope) | Medium | Functional | A completed order | 1. Trigger refund from admin or in-app | Refund processed; order state updated; user notified |
| TC-PAY-08 | Apple Pay / Google Pay | Medium | Functional | Device configured | 1. Tap platform-pay button  2. Confirm | Payment completes via platform sheet |

---

## Permissions (`TC-PERM`)

| ID | Title | Priority | Type | Steps | Expected Result |
|----|-------|----------|------|-------|-----------------|
| TC-PERM-01 | Camera permission requested at first use | High | Functional | 1. Trigger camera flow first time | OS prompt shown; on grant, camera opens |
| TC-PERM-02 | Camera permission denied | High | Negative | 1. Deny camera permission  2. Trigger camera flow | App shows rationale + button to open OS settings |
| TC-PERM-03 | Photo / library permission denied | High | Negative | 1. Deny photo library  2. Tap "Choose photo" | App shows rationale + link to OS settings |
| TC-PERM-04 | Location permission "While Using" works | Medium | Functional | 1. Grant while-in-use  2. Trigger location flow | Location obtained while app is foreground |
| TC-PERM-05 | Location permission "Never" handled | Medium | Negative | 1. Set Never  2. Trigger flow | Feature degrades gracefully; informative message |
| TC-PERM-06 | Notification permission denied on iOS | High | Negative | 1. Deny notifications on first prompt | App continues; settings show how to enable later |

---

## Theming & Typography (`TC-THEME`)

| ID | Title | Priority | Type | Steps | Expected Result |
|----|-------|----------|------|-------|-----------------|
| TC-THEME-01 | Dark mode renders all screens | Medium | UX | 1. Enable system dark mode  2. Navigate all screens | No unreadable text; no white flashes; contrast acceptable |
| TC-THEME-02 | Light mode renders all screens | Medium | UX | 1. Enable system light mode  2. Navigate all screens | Consistent with design |
| TC-THEME-03 | Theme switches without app restart | Medium | UX | 1. While app open, toggle OS theme | App updates immediately |
| TC-THEME-04 | Large font (OS accessibility) | Medium | A11y | 1. Set OS font scale to largest  2. Open key screens | No clipped text; layouts adapt |
| TC-THEME-05 | RTL layout (if supported) | Medium | Functional | 1. Set Arabic / Hebrew locale | Layout mirrors; icons flip where appropriate |

---

## Accessibility (`TC-A11Y`)

| ID | Title | Priority | Type | Steps | Expected Result |
|----|-------|----------|------|-------|-----------------|
| TC-A11Y-01 | All interactive elements have semantic labels | High | A11y | 1. Enable TalkBack / VoiceOver  2. Navigate key screens | Every button / image / input has a meaningful label |
| TC-A11Y-02 | Touch targets meet minimum size | High | A11y | 1. Inspect buttons in design and built app | All ≥ 44×44 pt (iOS) / 48×48 dp (Android) |
| TC-A11Y-03 | Colour contrast meets WCAG AA | Medium | A11y | 1. Check text/background contrast on key screens | ≥ 4.5:1 for body text |
| TC-A11Y-04 | Focus order is logical with screen reader | Medium | A11y | 1. Swipe through screen with TalkBack/VoiceOver | Order matches visual reading order |
| TC-A11Y-05 | Form errors announced to screen reader | Medium | A11y | 1. Submit invalid form with screen reader on | Error text is announced |

---

## App Lifecycle (`TC-LIFE`)

| ID | Title | Priority | Type | Steps | Expected Result |
|----|-------|----------|------|-------|-----------------|
| TC-LIFE-01 | App resumes to same screen | High | Functional | 1. Background for 30s  2. Resume | Same screen and state |
| TC-LIFE-02 | App resumes after long background (>10 min) | Medium | Functional | 1. Background 10+ min  2. Resume | Auth still valid (within token TTL); content refreshes if stale |
| TC-LIFE-03 | App handles being killed and restarted | High | Functional | 1. Force-kill app  2. Reopen | App restores authenticated session; lands at appropriate screen |
| TC-LIFE-04 | App handles low memory warning | Medium | Functional | 1. Simulate memory pressure | No crash; non-essential caches released |
| TC-LIFE-05 | Incoming phone call during use | Low | UX | 1. Receive call during checkout  2. End call | App returns to same screen and state |

---

## App Update & Migration (`TC-UPDATE`)

| ID | Title | Priority | Type | Steps | Expected Result |
|----|-------|----------|------|-------|-----------------|
| TC-UPDATE-01 | Upgrade from previous version preserves data | High | Functional | 1. Install last-released version  2. Login + use  3. Install new build | Data preserved; no crash on first launch |
| TC-UPDATE-02 | Force-update screen appears for unsupported version | High | Functional | Set minimum supported version above current | 1. Open app | Blocking "Please update" screen with store link |
| TC-UPDATE-03 | Soft-update prompt is dismissible | Medium | Functional | Version is below recommended but above minimum | 1. Open app | Non-blocking prompt; can be dismissed |
| TC-UPDATE-04 | Token / session still valid after update | High | Functional | 1. Login on old build  2. Upgrade | Still logged in after upgrade |

---

## Performance (`TC-PERF`)

| ID | Title | Priority | Type | Steps | Expected Result |
|----|-------|----------|------|-------|-----------------|
| TC-PERF-01 | Cold start time | High | Performance | 1. Force-kill app  2. Open and time to first interactive screen | Under target (commonly < 3s on Tier 1 devices) |
| TC-PERF-02 | Warm start time | Medium | Performance | 1. Background + resume | Under target (< 1s) |
| TC-PERF-03 | Smooth scrolling on large lists | Medium | Performance | 1. Load list of 500+ items  2. Scroll quickly | No janky frames; 60fps target on Tier 1 devices |
| TC-PERF-04 | Image-heavy screen loads progressively | Medium | UX | 1. Open feed with many images | Placeholders shown; images decode without blocking scroll |
| TC-PERF-05 | Memory does not grow unbounded | Medium | Performance | 1. Use the app for 10 minutes across key flows | Memory stable; no obvious leak |

---

## Device-Specific (`TC-DEV`)

| ID | Title | Priority | Type | Steps | Expected Result |
|----|-------|----------|------|-------|-----------------|
| TC-DEV-01 | Renders correctly on small phone (e.g., iPhone SE) | High | UX | 1. Open all key screens | No clipped UI; everything reachable |
| TC-DEV-02 | Renders correctly on large phone (e.g., Pixel 8 Pro) | High | UX | 1. Open all key screens | Layout uses available space; no oversized fonts |
| TC-DEV-03 | Notch / dynamic island safe areas respected | High | UX | iPhone with notch/island | Status / safe areas not overlapped by content |
| TC-DEV-04 | Keyboard does not cover input | High | UX | 1. Focus a field near the bottom of the screen | Field scrolls into view |
| TC-DEV-05 | Tablet (if supported) | Medium | UX | 1. Open on iPad / large Android tablet | Layout uses tablet breakpoints, not stretched phone UI |
| TC-DEV-06 | Foldable (if in scope) | Low | UX | 1. Fold / unfold device while app is open | App adapts to new dimensions |

---

## Linking Test Cases to the Project

Test cases above are **the catalogue**. For each project:

1. **Copy** the categories relevant to the project into the project's test
   plan workspace.
2. **Adapt** inputs and expected results to the project's exact requirements
   (e.g., password rules, deep-link schemes, supported devices).
3. **Drop** cases that do not apply (e.g., remove `TC-PAY-*` if the app has
   no payments).
4. **Add** project-specific cases for features unique to the project.
5. **Tag each case** with its `Linked Requirement` so client and PM can trace
   coverage to scope.

---

## Promoting Cases to Regression

After a case passes QA for a feature, the **High-priority cases** for that
feature are promoted into the [Regression Checklist](05-regression-testing.md)
so they are re-run before every release.

The general rule:

| Priority | Promote to Regression? |
|----------|------------------------|
| High | Yes |
| Medium | Yes if the area is core to the app |
| Low | Only on client request |

---

## Automating Test Cases

A test case is **automatable** when:

- The steps are deterministic
- The expected result is observable without human judgement
- The setup is cheap (no manual data wrangling)

| Automation Level | Examples |
|------------------|----------|
| **Unit test** | Pure logic — validators, model parsers, utilities |
| **Widget test** | Form validation, simple screen state |
| **Integration test** | Full flow — login, payment, checkout |
| **Manual only** | Visual / UX checks, accessibility audits, exploratory |

Mark each case in the catalogue as `Automated? = Yes / No / Partial` so the
team knows what is covered without a human.

---

## Sharing Test Cases with the Client

Test cases are a **client-visible artefact**. Share them when:

- **At kickoff** — to align on what "tested" means in this project
- **At feature-ready** — so the client can review coverage before UAT
- **At release** — as part of the [Release Test Report](08-client-deliverables.md)

Use a tabular format (Google Sheet, Notion table) that the client can filter
by area, priority, or status. Avoid burying test cases inside long-form
documents — they get skimmed and missed.

---

## Rules

1. **Every test case has all standard fields filled in** — no half-written cases in the system
2. **Use the ID convention** — `TC-<AREA>-<NN>` keeps cases traceable
3. **One behaviour per case** — split compound cases
4. **High-priority cases are mandatory for every release** — Medium and Low are best-effort
5. **A case that no longer reflects the app is updated, not deleted** — the case is the contract
6. **Promote High-priority cases to regression after first pass** — testing is cumulative
7. **Share the test case list with the client at kickoff** — alignment now beats explanation later
