# 10 - Templates

## Overview

Copy-paste-ready templates for the artefacts referenced throughout this
playbook. Keep these short and concrete — the goal is for a developer or QA
to fill them in within minutes.

Each template is provided in **Markdown** form so it can be pasted into a
Google Doc, Notion page, project tracker, or repo `docs/` folder.

---

## Index

| Template | Used For | Where It Lives |
|----------|----------|----------------|
| [Feature Test Plan](#feature-test-plan) | Per-feature QA spec | Project tracker / Google Sheet |
| [Test Case](#test-case) | Single scenario inside a plan or checklist | Inside the plan |
| [Bug Report](#bug-report) | A defect to fix | Bug tracker |
| [Regression Checklist Entry](#regression-checklist-entry) | Living regression list | Shared sheet / `docs/regression-checklist.md` |
| [Release Test Report](#release-test-report) | Per-release sign-off | Project workspace + `docs/release-reports/` |
| [UAT Sign-Off](#uat-sign-off) | Client approval before production | PDF / DocuSign |
| [Sprint QA Report](#sprint-qa-report) | End-of-sprint summary for client | Project workspace |
| [Release Notes (Internal)](#release-notes-internal) | Notes for QA + client testers | Firebase / TestFlight notes |
| [Release Notes (Public)](#release-notes-public) | App store listing | App Store / Play Store |
| [Project Handoff](#project-handoff) | End-of-engagement | `HANDOFF.md` in repo |

---

## Feature Test Plan

```markdown
# Feature Test Plan: <Feature Name>

| Field | Value |
|-------|-------|
| Linked ticket(s) | TICKET-123, TICKET-124 |
| Feature owner (dev) | <name> |
| QA owner | <name> |
| Build under test | 2.1.3+145 |
| Environment | Staging |
| Pre-conditions | <test account, test data, etc.> |

## Test Cases

| ID | Scenario | Steps | Expected Result | Priority | Owner | Effort |
|----|----------|-------|-----------------|----------|-------|--------|
| TC01 | Happy path | 1. ... 2. ... 3. ... | <result> | High | QA | 0.5h |
| TC02 | Empty input | 1. ... 2. ... | <validation error> | High | QA | 0.25h |
| TC03 | Network failure mid-action | 1. ... 2. Toggle airplane mode 3. ... | <retry / error message> | Medium | QA | 0.5h |
| TC04 | Long input (boundary) | 1. ... | <accepted up to N chars> | Medium | QA | 0.25h |

**Effort** is QA execution time per case (run + log result). Sum the column to
forecast the total manual QA effort for the feature; use it against the 20%
time allocation. Typical values: `0.25h` for trivial validators, `0.5h` for
standard functional cases, `1h` for multi-step flows, `1–2h` for end-to-end
integration cases.

## Devices Tested

- Android: Pixel 8 (Android 14)
- iOS: iPhone 15 (iOS 17)

## Result

| Date | Tester | Cases run | Passed | Failed | Build |
|------|--------|-----------|--------|--------|-------|
| YYYY-MM-DD | <name> | 4 | 3 | 1 (TC03) | 2.1.3+145 |

## Notes

<Free-form notes — UX observations, suggestions, etc.>
```

---

## Test Case

A single test case is a row in a plan or checklist. The condensed form is:

```markdown
**Given** <pre-condition>,
**when** <action>,
**then** <expected result>.
```

Example:

> **Given** an unverified email account, **when** the user submits the
> login form, **then** the app shows a "Please verify your email" message
> and offers a "Resend verification" action.

---

## Bug Report

```markdown
# Bug: <Short description>

| Field | Value |
|-------|-------|
| Severity | Blocker / Critical / Major / Minor / Cosmetic |
| Found in build | 2.1.3+145 |
| Environment | Staging |
| Device | Pixel 8, Android 14 |
| Reporter | <name> |
| Date | YYYY-MM-DD |
| Linked feature | TICKET-123 |

## Steps to Reproduce
1. ...
2. ...
3. ...

## Expected Behaviour
<What should happen>

## Actual Behaviour
<What does happen>

## Screenshot / Recording
<Attach>

## Logs
<Paste relevant logs or Crashlytics link>

## Workaround
<If known; otherwise "None">

## Linked Regression Case
<Once fixed, add a row to the regression checklist and link it here>
```

---

## Regression Checklist Entry

```markdown
| ID | Area | Test Case | Steps | Expected Result | Severity if Fails | Last Pass (build) | Status |
|----|------|-----------|-------|-----------------|-------------------|-------------------|--------|
| R01 | Auth | Login with valid credentials | 1. Open app 2. Enter creds 3. Tap Login | Lands on home screen | Blocker | 2.1.3+145 | ✅ |
| R02 | Payment | Card payment success | 1. Add item 2. Checkout 3. Use Stripe test card | Receipt screen with success | Blocker | 2.1.3+145 | ✅ |
| R03 | Profile | Photo upload | 1. Profile → Edit → Choose photo → Save | Photo persists after logout | Major | 2.1.3+145 | ✅ |
```

Each row is filed by **area** (Auth, Payment, Profile, ...). New cases are
added every time a feature ships or a bug is fixed.

---

## Release Test Report

```markdown
# Release Test Report — v2.1.3 (build 145)

| Field | Value |
|-------|-------|
| Release | 2.1.3+145 |
| Build date | YYYY-MM-DD |
| Tested by | <names> |
| Environment | Staging |
| Devices | Pixel 8 (A14), iPhone 15 (iOS 17), Pixel 6 (A13), iPhone 13 (iOS 16) |
| QA window | YYYY-MM-DD → YYYY-MM-DD |

## Automated Test Summary

| Suite | Total | Passed | Failed |
|-------|-------|--------|--------|
| Unit + widget | 142 | 142 | 0 |
| Integration | 6 | 6 | 0 |

## Manual Test Summary

| Suite | Total | Passed | Failed |
|-------|-------|--------|--------|
| Regression checklist | 47 | 46 | 1 |
| Feature test plans (this release) | 12 | 12 | 0 |

## Bugs Found

| ID | Title | Severity | Status |
|----|-------|----------|--------|
| BUG-501 | Photo upload >5MB silently fails | Major | Open — fix in 2.1.4 |
| BUG-502 | iOS keyboard hides input on small screens | Minor | Fixed in 2.1.3+146 |

## Outstanding Known Issues (Accepted for Release)

- BUG-501: Workaround documented. Fix scheduled for v2.1.4.

## Recommendation

✅ **Approved for production release.**

## Sign-Off

| Role | Name | Date |
|------|------|------|
| QA Lead | | |
| Project Manager | | |
| Client Representative | | |
```

---

## UAT Sign-Off

```markdown
# User Acceptance Testing — Sign-Off

| Field | Value |
|-------|-------|
| Project | <Project name> |
| Release | 2.1.3+145 |
| UAT window | YYYY-MM-DD → YYYY-MM-DD |
| Builds tested | <list> |
| Test plan reference | <link to feature test plans + regression checklist> |

## Scope

The following features were verified during UAT:

- <Feature 1>
- <Feature 2>
- <Feature 3>

## Issues Raised by Client

| ID | Description | Severity | Resolution |
|----|-------------|----------|------------|
| ... | ... | ... | Fixed / Accepted / Deferred |

## Accepted Known Issues

| ID | Description | Reason for Acceptance |
|----|-------------|----------------------|
| BUG-501 | Photo upload >5MB silently fails | Workaround documented; fix in v2.1.4 |

## Sign-Off

By signing below, the client confirms that v2.1.3+145 has been tested and is
approved for production release.

| Client Representative | Title | Signature | Date |
|-----------------------|-------|-----------|------|
| | | | |

| Unotech Project Manager | Signature | Date |
|--------------------------|-----------|------|
| | | |
```

---

## Sprint QA Report

```markdown
# Sprint QA Report — Sprint <N>

| Field | Value |
|-------|-------|
| Sprint | <N> |
| Sprint window | YYYY-MM-DD → YYYY-MM-DD |
| Build under test | 2.1.2+140 → 2.1.3+144 |

## Features Tested

- <Feature 1> — passed
- <Feature 2> — passed with minor bugs (logged)
- <Feature 3> — failed initial QA, re-tested after fix, passed

## Test Activity

| Metric | Value |
|--------|-------|
| Test cases run | 38 |
| Test cases passed | 36 |
| Test cases failed | 2 |
| Bugs found | 12 |
| Bugs fixed and verified | 9 |
| Bugs open at sprint end | 3 (1 Major, 2 Minor) |

## Devices Used

- Pixel 8 (Android 14)
- iPhone 15 (iOS 17)

## Notes for Client

- Dark mode coverage expanded based on client request.
- Two bugs deferred to next sprint with client approval.

## Next Sprint Focus

- <Feature> entering QA
- Continued bug triage on open items
```

---

## Release Notes (Internal)

For Firebase App Distribution / TestFlight (visible to QA and client
testers):

```markdown
v2.1.3 (build 145) — YYYY-MM-DD

New
- <Feature 1>
- <Feature 2>

Improvements
- <Improvement 1>
- <Improvement 2>

Bug fixes
- <Bug 1> (TICKET-481)
- <Bug 2> (TICKET-492)

Known issues
- <Known issue> — workaround: <...>; fix in next build
```

---

## Release Notes (Public)

For App Store / Play Store (visible to end users):

```markdown
What's new in v2.1.3

- Faster login
- New profile photo upload
- Several bug fixes and stability improvements

Thanks for using <App Name>!
```

Keep public release notes **short, plain, and benefits-focused**. No ticket
numbers, no jargon.

---

## Project Handoff

```markdown
# Project Handoff — <Project Name>

| Field | Value |
|-------|-------|
| Project | <Name> |
| Handoff date | YYYY-MM-DD |
| Outgoing team | Unotech Flutter |
| Receiving team | <Name> |
| Current live version | 2.1.3+145 |

## Overview

<One paragraph describing what the app does and who uses it.>

## Repository

- Repo URL: <git URL>
- Default branch: `develop`
- Release branch: `main`

## Architecture

Follows the [Unotech Flutter SOP](../flutter_sop/README.md). Project-specific
deviations are documented in `CLAUDE.md` and `docs/architecture-notes.md`.

## Build & Run

| Command | Purpose |
|---------|---------|
| `fvm flutter pub get` | Install dependencies |
| `dart run build_runner build --delete-conflicting-outputs` | Generate code |
| `fvm flutter run --flavor staging -t lib/main_staging.dart` | Run staging |
| `fvm flutter run --flavor production -t lib/main_production.dart` | Run production |

## Deploy

| Command | Target |
|---------|--------|
| `./build_app.sh ios beta` | TestFlight |
| `./build_app.sh android release` | Google Play |

See [20 - CI/CD](../flutter_sop/20-cicd-and-release.md).

## Environment Variables

| Variable | Where to Get It |
|----------|----------------|
| `API_BASE_URL` | `.env.staging` / `.env.production` from client's PM |
| `FIREBASE_*` | `google-services.json` / `GoogleService-Info.plist` from client's Firebase account |
| `STRIPE_PUBLISHABLE_KEY` | Client Stripe dashboard |

## Tests

- Unit + widget: `flutter test`
- Integration: `flutter test integration_test`
- See [Test Documentation Playbook](README.md)

## Regression Checklist

Living document at: <link>

## CI / CD

- CI provider: GitHub Actions
- Workflows: `.github/workflows/test.yml`, `release-ios.yml`, `release-android.yml`
- Secrets: stored in repo Actions secrets — list provided separately

## Known Issues

| ID | Description | Workaround | Target Fix |
|----|-------------|-----------|------------|
| BUG-501 | Photo upload >5MB silently fails | Keep under 5MB | v2.1.4 |

## Contacts

| Role | Name | Contact |
|------|------|---------|
| Outgoing Tech Lead | <name> | <email> |
| Outgoing QA Lead | <name> | <email> |
| Client PM | <name> | <email> |
```

---

## Using These Templates

| Tool | How to Use |
|------|-----------|
| Google Docs / Notion | Paste the Markdown; render it as a doc |
| Jira / Linear | Use the table sections; convert to issues |
| GitHub repo | Commit templates to `docs/` for reuse |
| Email reports (sprint QA) | Paste and send |

---

## Rules

1. **Use the templates as-is on day one** — customise only after the first run
2. **One template = one artefact** — do not blend Release Test Report and Sprint QA Report
3. **Keep templates short** — anything that becomes a chore stops being filled in
4. **Update the playbook if a template needs to change** — central source of truth
5. **Templates are project-agnostic** — project-specific data belongs in the filled-in copy, not in the template
