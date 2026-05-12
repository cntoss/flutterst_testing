# 05 - Regression Testing

## Overview

Regression testing is the practice of **re-verifying previously working
features** every time the codebase changes. Its purpose is simple: a fix or
new feature should not break something that was already working.

At Unotech, regression testing is the **release gate**. No production release
happens without a clean regression pass.

---

## Two Layers of Regression Protection

| Layer | Run How | Run When |
|-------|---------|----------|
| **Automated regression** | `flutter test` + integration tests in CI | Every commit + nightly |
| **Manual regression** | QA executes the regression checklist | Before every release |

Both layers are required. Automated tests catch logic regressions; manual
regression catches visual, device-specific, and UX regressions.

---

## The Regression Checklist

The regression checklist is a **living document** maintained per project. It
grows over the life of the project: every feature, once completed, adds rows
to the checklist.

### Structure

| ID | Area | Test Case | Steps | Expected Result | Last Pass (build) | Status |
|----|------|-----------|-------|----------------|-------------------|--------|
| R01 | Auth | Login with valid credentials | 1. Open app  2. Enter creds  3. Tap login | Lands on home screen | 2.1.3+145 | ✅ |
| R02 | Auth | Login with invalid password | 1. Open app  2. Enter wrong pw  3. Tap login | "Invalid credentials" error | 2.1.3+145 | ✅ |
| R03 | Payment | Successful card payment | 1. Add item  2. Checkout  3. Use test card | Receipt screen with success | 2.1.3+145 | ✅ |
| ... | ... | ... | ... | ... | ... | ... |

A copy of the template lives in [10 - Templates](10-templates.md).

### Where the Checklist Lives

| Option | When to Use |
|--------|-------------|
| Google Sheet / Notion in project workspace | Default — shared with client |
| In-repo Markdown in `docs/regression-checklist.md` | When client requests it lives with code |
| Project tracker (Jira, Linear) test cases | When the tracker has a test plan module |

---

## Building the Checklist

The checklist is updated continuously:

1. **Feature goes through QA** → QA produces a Feature Test Plan
2. **Feature passes QA** → top 3–5 test cases from that feature are promoted to the regression checklist
3. **Bug is fixed** → a regression test case for the bug is added to the checklist
4. **Feature is removed** → its test cases are archived (not deleted, in case the feature returns)

### How Many Test Cases per Feature?

| Feature Type | Regression Cases |
|--------------|------------------|
| Auth / payment / core trust feature | 5–10 |
| Standard CRUD feature | 2–4 |
| Cosmetic / static feature | 0–1 |

---

## Regression Run Process

```
   Release candidate                Run automated                 Run manual
   build deployed                   regression                    regression
         │                                │                              │
         ▼                                ▼                              ▼
   ┌──────────┐    ┌─────────┐     ┌─────────────┐         ┌──────────────────┐
   │ Build    │──▶│ flutter │──┬─▶│ Integration │──┬────▶│   Manual checklist │
   │ uploaded │    │  test   │  │  │    tests    │  │      │     by QA on       │
   │ to FB    │    └─────────┘  │  └─────────────┘  │      │  Tier 1+2 devices  │
   └──────────┘                  │                  │      └──────────────────┘
                                  │                  │                │
                                  └─Fail: block ─────┘                ▼
                                                              ┌──────────────┐
                                                              │ All pass:    │
                                                              │ release      │
                                                              │ approved     │
                                                              └──────────────┘
```

### Pre-Release Regression Steps

1. **Build the release candidate** (staging flavor) via Fastlane
2. **Run automated tests** — `flutter test` and integration tests
3. **Smoke test the build** (see [02 - Manual Testing](02-manual-testing.md))
4. **Run the manual regression checklist** on Tier 1 + Tier 2 devices
5. **Log any failures** as Blocker/Critical bugs — these block the release
6. **Fix → rebuild → re-run failed sections** (not the whole checklist) until all pass
7. **Generate the Release Test Report** (see [08 - Client Deliverables](08-client-deliverables.md))
8. **Client sign-off** → production release scheduled

---

## When a Regression Test Fails

| Severity | Action |
|----------|--------|
| **Blocker** | Release blocked. Fix and re-test the failed section. |
| **Critical** | Release blocked. Fix and re-test the failed section. |
| **Major** | Release proceeds only with client approval; fix scheduled in next release. |
| **Minor** | Release proceeds; fix scheduled. |
| **Cosmetic** | Release proceeds; fix when convenient. |

A failed regression test that turns out to be the test itself being wrong
(e.g., steps outdated) must be **updated**, not deleted.

---

## Hotfix Regression

When a hotfix branch is built (see [20 - CI/CD](../flutter_sop/20-cicd-and-release.md)):

1. **Run the fix's targeted test case** to confirm the bug is gone
2. **Run a smaller "hotfix regression"** — the auth + payment + smoke subset, not the full checklist
3. **Document what was tested** in the hotfix release notes

Hotfix regression is intentionally smaller because hotfix risk is localised.
Full regression is not required for a hotfix that touches a single, isolated
area — but auth and payment are always re-checked regardless of the fix
location.

---

## Maintenance of the Checklist

| Task | Frequency |
|------|-----------|
| Add new feature test cases | Each sprint |
| Remove archived feature cases | Each release |
| Update steps for redesigned screens | When UI changes |
| Re-baseline "Last Pass" build number | After each successful regression run |
| Review checklist for relevance | Once per quarter |

A stale checklist becomes unreliable. If a tester encounters steps that no
longer match the app, they update the checklist on the spot.

---

## Regression Test Report

After every regression run, a short report is produced (template in
[10 - Templates](10-templates.md)):

| Field | Content |
|-------|---------|
| Build | `2.1.3+145` |
| Date | `2026-05-12` |
| Tester(s) | Name(s) |
| Devices used | Pixel 8 (Android 14), iPhone 15 (iOS 17), Pixel 6 (Android 13) |
| Cases run | 47 / 47 |
| Cases passed | 46 |
| Cases failed | 1 (R23 — fixed in `2.1.3+146`) |
| Sign-off | QA lead + client representative |

The report is shared with the client as part of the release deliverable.

---

## Rules

1. **No production release without a passing regression run** — full stop
2. **Regression checklist is owned by QA but maintained by everyone** — devs add cases when they fix bugs
3. **Run regression on Tier 1 + Tier 2 devices** — emulators alone are insufficient
4. **A failed case blocks at its severity** — see severity table; do not downgrade severity to ship
5. **Stale steps must be updated, not deleted** — outdated cases are worse than no cases
6. **Every fixed bug adds at least one regression case** — to prevent the bug from returning
7. **The regression report is a client deliverable** — generate it for every release
