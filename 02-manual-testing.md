# 02 - Manual Testing

## Overview

Manual testing is the most important testing activity at Unotech. Automated
tests catch logic regressions; manual testing catches everything else — visual
defects, device-specific issues, UX problems, and the edge cases nobody thought
to automate.

Every feature must go through manual QA before it is considered done.

---

## Types of Manual Testing

| Type | When | Owner | Recorded In |
|------|------|-------|-------------|
| **Smoke test** | After every staging build | Developer + QA | Smoke checklist |
| **Feature QA** | When a feature is marked ready for QA | QA | Feature test plan |
| **Exploratory testing** | Continuous, alongside feature QA | QA | Bug tracker + session notes |
| **Regression testing** | Before every release | QA | Regression checklist |
| **User Acceptance Testing (UAT)** | Before final release | Client + QA | UAT sign-off document |

---

## Smoke Testing

A 10-minute pass to verify the build is not fundamentally broken.

### Smoke Checklist (Default)

- [ ] App launches without crash on staging build
- [ ] Splash → login → home navigation works
- [ ] Login with valid credentials succeeds
- [ ] Login with invalid credentials shows an error
- [ ] Logout works
- [ ] Push notifications register without error
- [ ] Critical API endpoints return data (home feed, profile, etc.)

If smoke fails, the build is rejected. No further QA happens until the build
is fixed.

---

## Feature QA

The detailed pass on a newly built feature. Each feature has its own **Feature
Test Plan** — see [10 - Templates](10-templates.md).

### Feature Test Plan Structure

| Section | Content |
|---------|---------|
| Feature name | The feature under test |
| Linked ticket(s) | Project tracker reference |
| Pre-conditions | Test data, user state, environment |
| Test cases | One row per scenario (happy path + edges) |
| Devices tested | At least one Android + one iOS device |
| Result | Pass / fail per case, with screenshots for failures |
| QA sign-off | Tester name, date |

### Test Case Format

Each test case follows the pattern:

`Given [pre-condition], when [action], then [expected result]`

Example:
- **Given** an unverified email account, **when** the user submits the login form, **then** the app shows a "Please verify your email" message.

---

## Exploratory Testing

Time-boxed sessions where QA actively tries to break the feature.

### Exploratory Session Charter

| Field | Description |
|-------|-------------|
| Mission | What is being explored (e.g., "find ways to corrupt the cart state") |
| Duration | 30–60 minutes |
| Tester | Who is testing |
| Notes | Free-form observations |
| Bugs found | Logged to bug tracker with severity |

Exploratory testing complements scripted test cases — it is the most efficient
way to find UX issues and unexpected edge cases.

---

## Device Matrix

Each project must have an agreed device matrix with the client at the start
of the engagement. Default matrix:

| Tier | Devices | When Tested |
|------|---------|-------------|
| **Tier 1 (must pass)** | Latest iPhone (iOS current), latest Pixel (Android current) | Every release |
| **Tier 2 (regression only)** | One older iPhone (iOS-1), one mid-range Android (Android-1) | Pre-production release |
| **Tier 3 (best effort)** | Tablets, foldables, low-end Android | Only if client-requested |

The matrix is documented in the project README and the client's UAT sign-off
covers Tier 1 + 2.

---

## User Acceptance Testing (UAT)

Final manual pass performed by the client before production release.

### UAT Process

1. **Staging build delivered via Fastlane** → Firebase App Distribution (see [20 - CI/CD](../flutter_sop/20-cicd-and-release.md))
2. **UAT test plan shared with client** — derived from the feature test plans
3. **Client tests against the plan** — typically a 2–5 day window
4. **Bugs logged** in the shared tracker, triaged daily
5. **Sign-off document signed** when all blocking bugs are resolved
6. **Production release scheduled** after sign-off

---

## Bug Reporting

Every bug found during manual testing is logged with:

| Field | Required |
|-------|----------|
| Title | Yes |
| Description (steps to reproduce) | Yes |
| Expected vs. actual behaviour | Yes |
| Device + OS + app version + build number | Yes |
| Screenshot or screen recording | Yes for visual issues |
| Severity (Blocker / Critical / Major / Minor / Cosmetic) | Yes |
| Linked feature | Yes |

See the bug report template in [10 - Templates](10-templates.md).

### Severity Definitions

| Severity | Definition | Release Impact |
|----------|------------|----------------|
| **Blocker** | App crash, data loss, payment failure, login broken | Release blocked |
| **Critical** | Core feature unusable, no workaround | Release blocked |
| **Major** | Feature impaired, workaround exists | Fixed before release if time allows |
| **Minor** | Annoying but does not impair the feature | Fixed in next release |
| **Cosmetic** | Visual polish, copy typo | Fixed when convenient |

---

## QA Workflow per Feature

```
   Developer marks                  QA executes              QA logs bugs
   feature "Ready for QA"           feature test plan        and re-tests fixes
         │                                │                          │
         ▼                                ▼                          ▼
   ┌──────────┐    ┌──────────┐    ┌──────────┐         ┌──────────────┐
   │  Build   │──▶│   Smoke   │──▶│  Feature  │──┬──▶ │   Pass: add   │
   │ deployed │    │   test    │    │    QA     │  │    │ to regression │
   └──────────┘    └──────────┘    └──────────┘  │    │   checklist    │
                                                  │    └──────────────┘
                                                  │
                                                  └──▶ ┌──────────────┐
                                                       │  Fail: log    │
                                                       │     bug       │
                                                       └──────────────┘
```

---

## Rules

1. **No feature ships without a recorded manual QA pass** — pass / fail must be tracked, not assumed
2. **Smoke test every staging build** — never start feature QA on a broken build
3. **Test on real devices** for at least one Android and one iOS device per release
4. **Log every bug** — even minor ones; cosmetic bugs accumulate if not tracked
5. **Re-test fixed bugs on the device they were found on** — not just the developer's emulator
6. **Exploratory testing is not optional** — schedule at least one session per major feature
7. **UAT sign-off is the gate to production** — no production release without it
