# 12 - How to Write a Test Case

## Overview

[11 - Test Cases](11-test-cases.md) gives you a **catalogue** of cases.
This document explains the **craft of writing one**: how to derive cases from a
requirement, which techniques to apply, what makes a step "good", and how to
review your own work before submitting it.

Use this as the day-to-day reference whenever you sit down to author or
update test cases for a Flutter feature.

---

## The Workflow

```
   Read the                Identify                   Apply
   requirement             scenarios                  techniques
        │                      │                          │
        ▼                      ▼                          ▼
   ┌─────────┐         ┌──────────────┐         ┌──────────────────┐
   │ Story / │────────▶│ Happy path,  │────────▶│ Equivalence,     │
   │ design  │         │ alternates,  │         │ boundaries,      │
   │ + UX    │         │ errors, edges│         │ decisions, state │
   └─────────┘         └──────────────┘         └──────────────────┘
                                                          │
                                                          ▼
                                                ┌─────────────────────┐
                                                │ Write each case in  │
                                                │ standard format and │
                                                │ self-review         │
                                                └─────────────────────┘
```

Five phases:

1. **Understand the requirement** (read story + design + acceptance criteria)
2. **Identify scenarios** to cover (happy / alternate / error / edge)
3. **Apply techniques** to expand coverage without duplicating
4. **Write each case** using the standard format
5. **Self-review** with the checklist before sharing

---

## Phase 1: Understand the Requirement

Before writing a single case, gather the inputs:

| Input | Where It Comes From | Why |
|-------|---------------------|-----|
| User story / requirement | Project tracker (Jira / Linear) | Defines what success looks like |
| Acceptance criteria | Same ticket | Are the explicit pass/fail rules |
| Designs (Figma) | Project tracker / Figma link | Show all the UI states |
| Edge cases listed by PM | Ticket comments / design notes | Save you from re-discovering them |
| API contract | Backend docs / Postman | Tells you error responses and shapes |

If any of these are missing, **ask before writing test cases**. Cases written
against assumptions are almost always wrong.

### Questions to Answer Before Writing Cases

- What does the user see when this works?
- What does the user see when this fails?
- What inputs can the user provide?
- What states (loading, empty, error, success, partial) does this screen have?
- What other features interact with this one (auth, permissions, navigation)?
- What devices / OS versions must this work on?

---

## Phase 2: Identify Scenarios

Every requirement maps to **at least four scenario types**:

| Scenario Type | What It Covers | Example for "Login" |
|---------------|---------------|---------------------|
| **Happy path** | The intended successful flow | Valid creds → home screen |
| **Alternate path** | Valid variations of the happy path | Login via biometric instead of password |
| **Error path** | Expected failures | Wrong password, locked account, network error |
| **Edge / boundary** | Limits and unusual inputs | Email with 254 chars, password with leading space |

For every requirement, list scenarios in each row before writing the actual
test cases. This prevents you from writing five happy-path cases and forgetting
the errors.

---

## Phase 3: Apply Techniques

These are the **five techniques** that cover ~90% of useful Flutter test cases.
You do not need formal ISTQB knowledge — the practical version below is enough.

### 1. Equivalence Partitioning

Group inputs into classes that behave the same way. Test **one value from each
class**, not many.

**Example — password length validation (min 8):**

| Class | Sample Input | Expected |
|-------|--------------|----------|
| Empty | `""` | "Password is required" |
| Too short | `"1234567"` | "Min 8 characters" |
| Valid | `"Pass1234"` | Accepted |
| Very long | `"a" * 200` | Accepted (or truncated per spec) |

Four cases — not forty.

### 2. Boundary Value Analysis

Test **at the edge** of each class — that's where bugs live.

For the same min-8 rule, test:
- 7 characters (just under)
- 8 characters (exactly at)
- 9 characters (just over)

For a max-length-20 rule, test 19, 20, 21.

### 3. Decision Tables

When multiple conditions combine, draw a table.

**Example — show "Continue with Apple" button:**

| Platform iOS | iOS 13+ | Apple Sign-In enabled remotely | Show button? |
|--------------|---------|--------------------------------|--------------|
| No | — | — | No |
| Yes | No | — | No |
| Yes | Yes | No | No |
| Yes | Yes | Yes | Yes |

Each row = one test case. Decision tables prevent missed combinations.

### 4. State Transitions

When a feature has a state machine, test each transition.

**Example — payment state:**

```
Idle → Submitting → (Success | Declined | NetworkError)
              ↓
            UserCancelled
```

| From | Event | To | Test Case |
|------|-------|-----|-----------|
| Idle | Tap Pay | Submitting | TC-PAY-START |
| Submitting | Server OK | Success | TC-PAY-OK |
| Submitting | Server 402 | Declined | TC-PAY-DECLINED |
| Submitting | Timeout | NetworkError | TC-PAY-TIMEOUT |
| Submitting | Tap Cancel | UserCancelled | TC-PAY-CANCEL |

### 5. Error Guessing

Lean on experience — Flutter apps fail in predictable ways:

| Common Bug | Test For It |
|-----------|-------------|
| Keyboard covers input | Focus a bottom-of-screen field |
| Lost state on rotation | Rotate mid-flow |
| Lost state on tab switch | Switch tabs and return |
| Double-tap on button submits twice | Rapidly tap the submit button |
| Long text overflows | Use a name with 80+ characters |
| Special characters break input | `O'Brien`, emoji, RTL characters |
| Pull-to-refresh while already loading | Trigger refresh mid-load |
| Deep link before login | Use deep link from killed state, not logged in |
| Back button mid-action | Tap back while a payment is processing |

A short "error-guessing pass" usually surfaces 3–5 cases that the other
techniques miss.

---

## Phase 4: Write Each Case

### Use the Standard Format

From [11 - Test Cases](11-test-cases.md):

| Field | Example |
|-------|---------|
| ID | `TC-AUTH-04` |
| Title | `Login with unverified email` |
| Area | `Authentication` |
| Priority | `High` |
| Type | `Negative` |
| Pre-conditions | `Account exists but email is not verified` |
| Steps | `1. Tap Login  2. Enter valid creds  3. Tap Submit` |
| Expected Result | `Shows "Please verify your email" + "Resend verification" action` |
| Test Data | `email: qa+unverified@unotechno.com / password: TestPass1!` |
| Devices | `Tier 1` |
| Automated? | `No` |
| Linked Requirement | `TICKET-123` |

### Writing Good Titles

Titles answer **"what does this case prove?"** in one line.

| Bad Title | Better Title |
|-----------|--------------|
| `Login` | `Login with valid credentials lands on home` |
| `Test error` | `Login with invalid password shows error` |
| `Edge case` | `Login with email containing apostrophe is accepted` |

Aim for **subject + verb + outcome**: "Login with X does Y".

### Writing Good Pre-conditions

Pre-conditions are everything that must be true **before** step 1.

- Account / user state (`Verified account exists`)
- Data state (`Cart contains one item`)
- Device state (`Device language set to Arabic`)
- Network state (`Online`)
- Permission state (`Camera permission granted`)

Bad pre-condition: "User is on the login screen" (this is the first step).
Good pre-condition: "A verified test account `qa+verified@unotechno.com`
exists".

### Writing Good Steps

Each step is **one observable user action** — what a tester can do, not what
the app does internally.

| Bad Step | Better Step |
|----------|-------------|
| `App fetches user data` | `Tap Home → Profile` |
| `Verify the API response` | `Observe the profile screen` |
| `Enter login info` | `Enter "qa@unotechno.com" in the Email field` |
| `Do payment` | `1. Tap Checkout  2. Enter test card 4242…  3. Tap Pay` |

**Rules:**

- Use verbs the tester actually performs: tap, swipe, enter, scroll, wait
- Include the exact data when it matters (`Enter "qa+verified@..."`, not "Enter an email")
- Don't combine actions in one step ("Enter email and password and tap login" → split it)
- Don't describe the system — describe the user

### Writing Good Expected Results

Expected results are **observable** and **singular**.

| Bad Expected Result | Better Expected Result |
|---------------------|------------------------|
| `Login works` | `Home screen is shown with the user's name in the header` |
| `Error is shown` | `Inline error "Invalid credentials" appears under the password field, in the red error colour` |
| `Backend is called` | `Loading indicator is shown for the duration of the call (~1–2s on Tier 1 devices)` |

If the expected result includes "and" — split the case or list each
observation as a numbered expected outcome.

### One Behaviour Per Case

If you find yourself writing "and verify that…" twice, split the case. Small
cases are easier to:

- Re-run after a fix
- Automate later
- Re-read six months from now

---

## Phase 5: Self-Review

Before sharing a case, run it through this checklist:

| Check | Why |
|-------|-----|
| ID follows `TC-<AREA>-<NN>` | Traceability |
| Title is `subject + verb + outcome` | Readability |
| Priority is set (High / Medium / Low) | QA can plan their run |
| Pre-conditions list every prerequisite | Repeatability |
| Steps are observable user actions | Repeatability |
| Expected result is observable and singular | Pass/fail is unambiguous |
| Test data is real, not "valid creds" | Repeatability |
| Devices field is set | Knows where to run |
| Automated? is set | Tracks coverage gap |
| Linked Requirement is set | Coverage traceability |
| Another tester could run this without asking you anything | Real test for repeatability |

The last check is the most important. If a peer can't follow the case without
pinging you, it's not done.

---

## Worked Example: From Requirement to Test Cases

### The Requirement

> **TICKET-123: Forgot password**
>
> A user can request a password reset by entering their email. The app sends
> a reset link to that email. If the email is not registered, the app must
> still show a generic success message (no enumeration).
>
> **Acceptance criteria:**
> - Email field validates format
> - Submit button is disabled when email is empty
> - On submit, the user sees "If an account exists for this email, a reset
>   link has been sent"
> - Rate limit: max 3 requests per email per hour
> - Works while logged out

### Phase 1: Understand

- One screen with one input and a button
- Acceptance criteria above
- Designs show: empty state, error state, success state, loading state
- Rate-limit response from backend: HTTP 429 with `retry_after` seconds

### Phase 2: Identify Scenarios

| Scenario | Notes |
|----------|-------|
| Happy path | Valid registered email → generic success |
| Alternate | Valid unregistered email → same generic success (no enumeration) |
| Error: empty | Button disabled |
| Error: invalid format | Inline validator |
| Error: rate limited | 429 returned |
| Error: network | Offline / timeout |
| Edge: very long email | 254 chars (RFC 5321) |
| Edge: email with apostrophe | `o'brien@example.com` |
| Edge: trailing whitespace | App trims before submit |

### Phase 3: Apply Techniques

- **Equivalence**: empty / invalid format / valid registered / valid unregistered
- **Boundary**: 254 chars (max) and 255 chars (over)
- **Decision table** for button state:

| Email field | Format | Button enabled? |
|-------------|--------|----------------|
| Empty | — | No |
| Invalid format | No | No |
| Valid format | Yes | Yes |

- **State**: idle → loading → (success / rate-limited / error)
- **Error guessing**: double-tap on submit, back button mid-submit

### Phase 4: Write the Cases

| ID | Title | Priority | Type | Pre-conditions | Steps | Expected Result |
|----|-------|----------|------|----------------|-------|-----------------|
| TC-AUTH-20 | Forgot password — submit with valid registered email | High | Functional | Account `qa+verified@unotechno.com` exists | 1. Open Login  2. Tap "Forgot password"  3. Enter the email  4. Tap Submit | Success message: "If an account exists for this email, a reset link has been sent"; verification link arrives within 2 min |
| TC-AUTH-21 | Forgot password — submit with unregistered email | High | Negative (no-enumeration) | — | 1. Tap "Forgot password"  2. Enter `nobody@example.com`  3. Tap Submit | Same generic success message; no error reveals the email is unregistered |
| TC-AUTH-22 | Forgot password — submit button disabled when empty | High | Boundary | — | 1. Open Forgot password  2. Leave email empty | Submit button is visually disabled and not tappable |
| TC-AUTH-23 | Forgot password — submit button disabled with invalid format | High | Negative | — | 1. Enter `not-an-email`  2. Observe Submit | Inline validator: "Enter a valid email"; Submit disabled |
| TC-AUTH-24 | Forgot password — rate limit after 3 requests | Medium | Negative | Same email submitted 3 times in the last hour | 1. Submit a 4th request for the same email | Backend returns 429; app shows "Too many attempts. Try again in N minutes." |
| TC-AUTH-25 | Forgot password — offline | High | Negative | Airplane mode on | 1. Open Forgot password  2. Enter valid email  3. Submit | Error: "You appear to be offline. Try again when connected." No submit attempted |
| TC-AUTH-26 | Forgot password — long email (254 chars) | Medium | Boundary | — | 1. Enter a 254-char valid email  2. Submit | Submit succeeds; same generic success message |
| TC-AUTH-27 | Forgot password — email with apostrophe | Medium | Boundary | — | 1. Enter `o'brien@example.com`  2. Submit | Accepted; same generic success message |
| TC-AUTH-28 | Forgot password — double-tap submit | Medium | UX | — | 1. Enter valid email  2. Rapidly double-tap Submit | Only one request is sent; UI shows loading state once |

Nine cases from one requirement — appropriate for a feature with clear
acceptance criteria. A simple feature might produce 3–5 cases; a complex one
20+.

### Phase 5: Self-Review

Run each case through the checklist above. Adjust IDs to fit the project's
existing numbering. Promote High-priority cases to the regression checklist
after first pass.

---

## How Many Test Cases Is "Enough"?

There is no fixed number. A good signal is **coverage of scenario types**:

| Scenario Type | Cases Per Feature |
|---------------|-------------------|
| Happy path | 1–2 |
| Alternate paths | 1–3 |
| Error paths | 2–5 |
| Edge / boundary | 1–4 |

A feature with **fewer than 4 cases** is probably under-tested. A feature
with **more than 25 cases** probably needs to be split into sub-features.

---

## Anti-Patterns to Avoid

| Anti-Pattern | Why It Hurts | Fix |
|--------------|--------------|-----|
| **"Verify the feature works"** as a case | Untestable | Split into observable behaviours |
| **Steps that describe internal behaviour** ("API returns X") | Tester can't observe it | Rewrite as user actions and observable results |
| **One huge case with 30 steps** | Hard to re-run after a fix | Split into multiple cases |
| **Cases that depend on the previous case's state** | Cannot be run independently | Make each case self-contained via pre-conditions |
| **Vague test data** ("enter a valid email") | Different testers get different results | Specify exact data |
| **No expected result, just steps** | Pass/fail is undefined | Always write an observable expected result |
| **Mixing UX and logic in one case** | One layer's bug masks the other | Separate "form validates" from "API rejects" |
| **Test cases written after the bug is fixed** | Misses the bug class that caused it | Write the case alongside the fix and add to regression |
| **Treating low-priority cases like high-priority** | Wastes testing time | Triage cases honestly; Low cases can be skipped under time pressure |

---

## When to Update an Existing Case

- The feature changed (steps no longer reproduce) → **update**
- The expected result changed (new design) → **update**
- The case is genuinely obsolete (feature removed) → **archive**, do not delete
- The case is flaky in manual testing (sometimes passes, sometimes fails) → **investigate**: either the steps are unclear or the app is unstable

**Never** silently delete cases. The case history is the project's QA memory.

---

## Tools and Where Cases Live

| Tool | When to Use |
|------|-------------|
| **Google Sheets** | Default — fast to edit, easy to share with client |
| **Notion / Confluence** | When the project's other docs live there |
| **Jira / Linear test plans** | When the tracker has a native test module |
| **Markdown in `docs/test-cases/`** | Only when client requests cases live in the repo |
| **TestRail / Qase / TestLink** | Only for large projects with dedicated QA tooling |

Whatever the tool, **one project = one source of truth**. Don't split cases
across Sheets and Notion.

---

## Rules

1. **Read the requirement before writing a single case** — assumptions create bad cases
2. **Cover all four scenario types** — happy, alternate, error, edge
3. **Apply at least one technique per case set** — equivalence, boundary, decision table, state, or error guessing
4. **One behaviour per case** — split anything with "and"
5. **Steps are user actions; expected results are observable** — no internals
6. **Self-review with the checklist before sharing** — a peer must be able to run the case without asking you
7. **Promote High cases to regression** — testing is cumulative
8. **Archive, do not delete** — keep the QA history
