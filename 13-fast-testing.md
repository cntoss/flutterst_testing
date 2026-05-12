# 13 - Quic Testing — Efficient Test Cases Under the 20%

## Overview

Full-fat test cases (12 fields, table format) are great for client deliverables
and audit-grade projects. For most Unotech projects under a 20% time
constraint, **a leaner format gets the same coverage in a fraction of the
time**.

This document is the **shortcut playbook**. Use it when:

- The project is rapid-delivery and the client is not auditing test cases
- You're QA-ing your own feature before handing to a tester
- You have 30 minutes per feature, not 3 hours

> See [11 - Test Cases](11-test-cases.md) for the full format and
> [12 - Writing Test Cases](12-writing-test-cases.md) for the craft. This
> document trades formality for speed.

---

## The 3 Levers That Make Testing Faster

| Lever | What It Means |
|-------|---------------|
| **Format** | Use one-liners and checklists, not 12-field tables |
| **Scope** | Risk-rank scenarios — skip low-risk ones explicitly |
| **Time** | Time-box every session and stop when the box is empty |

Apply all three together and you typically cut testing time **50–70%** without
losing meaningful coverage.

---

## Format 1: One-Line Test Cases

Replace the full table with a single line:

```
[Priority] Given <pre-condition>, when <action>, then <expected>.
```

Examples:

```
[H] Given a verified account, when login with valid creds, then home screen appears in ≤3s.
[H] Given wrong password, when login, then "Invalid credentials" inline error.
[H] Given offline, when login, then offline error + retry option.
[M] Given email with apostrophe, when signup, then accepted.
[L] Given device rotation mid-login, when rotate, then form values preserved.
```

That's a complete test plan for "Login" in 5 lines. A QA tester can run all
five in under 10 minutes.

### When to Use One-Liners

- Internal QA passes before handing to a tester
- Bug verification ("did we actually fix it?")
- Small features (≤10 hours of dev)
- Anywhere the client doesn't read the test cases

### When to Upgrade to the Full Format

- Payments and auth (client wants formal evidence)
- Compliance-driven projects
- Any case that becomes a regression case (regression cases get the full format)

---

## Format 2: Feature Checklist

Even faster than one-liners. One feature, one checklist:

```
□ Login with valid creds → home
□ Login with wrong password → error
□ Login with empty fields → validators
□ Login while offline → offline error
□ Logout → returns to login + token cleared
```

Tester ticks each as they go. No expected-result column — the expected result
is implicit in the line.

This is what most experienced testers use during exploratory passes. Fast,
visual, and easy to share in Slack or paste into a PR comment.

---

## Format 3: Acceptance-Criteria-as-Tests

If the user story has good acceptance criteria, **the AC is the test plan**.

```
TICKET-123 — Forgot password
AC1: Email field validates format
AC2: Submit disabled when empty
AC3: Success message is generic (no enumeration)
AC4: Rate limit after 3/hour
```

Test plan:

```
□ AC1 — invalid format shows inline error
□ AC2 — empty field disables submit
□ AC3 — registered + unregistered both show same message
□ AC4 — submit 4 times in an hour → 4th shows rate-limit error
```

Four checks, one per AC. No extra ceremony. If AC is missing, **fix the AC**
before writing tests.

---

## Scope: Risk-Rank Aggressively

The 20% only buys you so much time. Spend it where bugs hurt most.

### Priority Allocation

| Priority | Description | % of Test Time |
|----------|-------------|----------------|
| **High** | Bugs here hurt revenue, auth, or data integrity | 70% |
| **Medium** | Bugs here annoy users but have workarounds | 25% |
| **Low** | Cosmetic, rare device, theoretical edges | 5% |

If you find yourself spending an hour on a Low case, stop. That hour belongs
to a High case you haven't covered.

### What Counts as High (Always)

- Auth: login, logout, token refresh
- Payment / subscription state transitions
- Data persistence on update (don't lose user data)
- Network failure mid-action
- Deep links from killed state
- Permissions denied

### What Counts as Low (Often)

- Theme toggling for the 5th time
- Locale switching (unless multilingual is core)
- Rotation on every screen (sample 2-3 screens, not all)
- Tablet layouts on a phone-first app
- Animations that "look slightly off"

Skip Low cases explicitly. Don't pretend you'll get to them.

---

## Time: Time-Box Every Session

| Activity | Default Time Box |
|----------|------------------|
| Smoke test on a new build | 10 min |
| Per-feature QA pass (small feature) | 30 min |
| Per-feature QA pass (large feature) | 90 min |
| Exploratory session | 30–60 min |
| Regression pass before release | 2–4 hours |

When the box ends, **stop and document what's left**. Two outcomes:

1. The remaining items are Low → mark as "deferred, low risk"
2. The remaining items are High/Medium → flag to PM; this is a scope/time conversation

Time-boxing surfaces capacity problems early. Open-ended testing hides them
until release day.

---

## Fast Test Plans by Feature Type

Reusable templates — copy, tweak, run.

### Auth Feature (10 min)

```
□ Valid login → home
□ Wrong password → error
□ Empty fields → validators
□ Offline → error + retry
□ Logout → login screen, token cleared
□ Background 30s + resume → still logged in
```

### Form Feature (10 min)

```
□ Valid submit → success state
□ Each required field empty → validator
□ Each format-validated field invalid → validator
□ Max-length boundary on each text field
□ Submit while offline → error + retry
□ Rapid double-tap submit → only one request
```

### List / Feed Feature (15 min)

```
□ Loads on screen open
□ Empty state when no data
□ Pull-to-refresh
□ Pagination loads more
□ Tap item → detail screen
□ Back from detail → list scroll position preserved
□ Offline → cached list shown + offline banner
```

### Payment Feature (30 min — never compress this)

```
□ Successful payment with test card → receipt
□ Declined card → decline message, cart preserved
□ 3DS test card → 3DS prompt, return to app
□ Network drop mid-payment → no double-charge
□ Invalid card data → inline validators
□ Back button during payment → safe state
□ Payment in dark mode (visual check)
□ Receipt screen shows correct amount and items
```

### Permissions Feature (10 min)

```
□ First-use prompt appears
□ Grant → feature works
□ Deny → graceful message + link to OS settings
□ Deny + reopen feature → still graceful
□ Revoke permission in OS settings → feature degrades gracefully
```

### Push Notifications (15 min)

```
□ Foreground notification → in-app banner
□ Background notification → system tray
□ Killed app notification → system tray
□ Tap notification → correct deep link
□ Permission denied → app still functions
```

### CMS / Admin Feature (15 min)

```
□ Search returns correct results
□ Sort by each column
□ Filter applies and clears
□ Pagination works
□ Edit + save → list reflects change
□ Delete + confirm → row removed
□ Bulk action on selection
□ Export (if applicable) → file opens correctly
```

---

## Fast Heuristics — Find Bugs in Minutes

Memorise these. Each takes 30 seconds and catches whole bug categories.

| Heuristic | How |
|-----------|-----|
| **Boundary** | Try min, min-1, max, max+1 on every input |
| **Empty** | Submit every form with all fields empty |
| **Network** | Toggle airplane mode during every async action |
| **Background** | Background mid-action; resume; expect sane state |
| **Double-tap** | Rapid-tap every submit / pay / send button |
| **Back** | Hit back during every multi-step flow |
| **Kill** | Force-kill mid-action; reopen; expect sane state |
| **Deep link cold** | Open every deep link from a fully closed app |
| **Permission denied** | Deny every permission and try the flow anyway |
| **Long text** | Paste 200 chars into every text field |
| **Apostrophe** | Use `O'Brien` and emoji in every name field |
| **Slow** | Throttle to 3G; verify UI doesn't freeze |

A 10-minute "heuristic sweep" on a new feature typically surfaces 60-70% of
the bugs a formal QA pass would find.

---

## Bug-Driven Testing

Every fixed bug earns **one regression case in checklist format** — not full
fields, just one line:

```
□ R-039 — Photo upload >5MB doesn't fail silently (BUG-501, fixed 2.1.4+150)
```

This is the cheapest, highest-ROI form of testing in a rapid-delivery shop:
**only test what actually broke**.

The regression list grows naturally over the life of the project — no need
to invent cases upfront.

---

## Speed vs. Coverage Tradeoffs

| Approach | Coverage | Time per Feature | When |
|----------|----------|------------------|------|
| Full 12-field test cases | ~95% | 2–4 hours | Audit / compliance projects |
| One-liners + heuristics | ~85% | 30–60 min | Default for rapid projects |
| Feature checklist only | ~70% | 15 min | Internal smoke / dev self-QA |
| Heuristic sweep only | ~60% | 10 min | Hotfix verification |

Pick the row that matches the feature's risk and the client's expectations.
**Mixing rows per feature is normal** — payment gets the top row, settings
gets the second, a one-line copy change gets the bottom.

---

## What to Cut When You're Out of Time

In this order:

1. **Tablet / foldable** coverage (unless promised)
2. **Theme variants** beyond the dominant one
3. **Locale variants** beyond the primary language
4. **Rare-device** matrix (Tier 3)
5. **Low-priority test cases**
6. **Medium-priority edge cases**

Never cut:

1. Smoke test on the release build
2. Auth flow
3. Payment flow (if it exists)
4. Regression on previously-failed cases
5. Bug verification on this release's fixes

If you find yourself wanting to cut something in the "never cut" list, the
real conversation is with the PM, not your test plan.

---

## Faster Documentation: 1 Test Case in 90 Seconds

The full format (12 fields) takes ~10 minutes per case. The lean format takes
~90 seconds:

```
[Priority] [Area] Title
Pre: <one-line>
Steps: 1. ... 2. ... 3. ...
Expect: <observable result>
```

Example:

```
[H] [AUTH] Login with unverified email
Pre: account exists, email not verified
Steps: 1. Login screen  2. Enter creds  3. Submit
Expect: "Please verify your email" + Resend button
```

5 lines. Run-ready by any tester. Upgrade to the full format only when this
case moves to the regression list.

---

## When NOT to Use Fast Testing

Use the full formal format when:

- **The client is reviewing test cases** as a contractual artefact
- **The feature is regulated** (healthcare, finance, government)
- **The project is being handed off** to another team
- **The bug being verified caused real harm** (data loss, security)
- **The test case will be automated** — automation needs precise expected
  results

Everywhere else, fast testing is the right call.

---

## Rules

1. **Default to fast testing** — upgrade to full format only when required
2. **Risk-rank every case** before writing it; don't write Low if there's no time
3. **Time-box every session** — open-ended testing hides capacity problems
4. **Use heuristics first** — 10 minutes of heuristics beats 60 minutes of formal cases
5. **Bug → one-line regression case** — that's the whole regression strategy in a rapid project
6. **Never skip smoke + auth + payment** — even under extreme time pressure
7. **Document what you skipped, not just what you ran** — "deferred low-risk" is a valid outcome
8. **Fast tests are still tests** — log results, don't just nod at the screen
