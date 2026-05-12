# 08 - Client Deliverables

## Overview

The 20% testing-and-documentation time produces **client-facing artefacts**.
These deliverables are how the client sees the work that backs the project's
quality.

This document lists exactly what the client receives, when, and what the
client is expected to do with each artefact.

---

## Deliverable Schedule

| Deliverable | Frequency | Audience | Source |
|-------------|-----------|----------|--------|
| **Test Strategy Document** | Once at project kickoff | Client decision-makers | This playbook (tailored) |
| **Feature Test Plan** | Per major feature | Client + QA | Project workspace |
| **Sprint QA Report** | End of each sprint | Client + PM | Test management tool |
| **Release Test Report** | Before each production release | Client + PM | QA team |
| **Regression Checklist** | Living document, shared continuously | Client + QA | Project workspace |
| **UAT Sign-Off Document** | Before each production release | Client (signs) | PM + QA |
| **Release Notes** | Every release (TestFlight, Firebase, Play Store, App Store) | Client + end users | PM |
| **Project Handoff Document** | End of engagement | Client | PM + Tech lead |

---

## 1. Test Strategy Document

**When:** Project kickoff (sometimes called "Test Approach" in client RFPs).

**Purpose:** Tells the client how testing will be done so they can sign off on
the 20% time commitment.

**Contents:**

| Section | What It Says |
|---------|--------------|
| Testing levels covered | Unit, widget, integration, manual, regression, UAT |
| Tools used | `flutter_test`, `mocktail`, `integration_test`, Firebase App Distribution |
| Device matrix | Tier 1 / 2 / 3 — agreed with the client |
| Environments | Staging used for QA; production never tested against |
| Bug severity scale | Blocker → Cosmetic, with release implications |
| 20% time breakdown | How testing time is allocated (see [09 - Effort Allocation](09-effort-allocation.md)) |
| QA team and responsibilities | Who owns what |
| Deliverables list | This table |

This is **derived from the playbook** — typically a 4–6 page summary tailored
to the project. It is **signed** by the client at project start.

---

## 2. Feature Test Plan

**When:** When a feature begins development.

**Purpose:** Documents how the feature will be tested. Aligns dev, QA, and
client on expected behaviour.

**Contents:** See the template in [10 - Templates](10-templates.md). One row
per test case, with steps and expected results.

**Where it lives:** In the project tracker (Jira, Linear) or a shared
spreadsheet visible to the client.

**Client's role:** Review and provide additional edge cases before the feature
enters QA.

---

## 3. Sprint QA Report

**When:** At the end of each sprint (typically 2 weeks).

**Purpose:** Summary of QA activity during the sprint. Gives the client
visibility without overwhelming them.

**Contents:**

| Field | Example |
|-------|---------|
| Sprint | Sprint 7 (2026-04-29 → 2026-05-12) |
| Features tested | Login improvements, Profile photo upload, Notification preferences |
| Test cases run | 38 |
| Test cases passed | 36 |
| Bugs found | 12 (1 Blocker, 3 Critical, 5 Major, 3 Minor) |
| Bugs fixed and verified | 9 |
| Bugs open | 3 (all Major or below, scheduled for next sprint) |
| Devices used | Pixel 8 (Android 14), iPhone 15 (iOS 17) |
| Notes | Client requested additional dark-mode coverage — added to plan |

A one-page document; not a deep dive. Sent by email or posted to the project
workspace.

---

## 4. Release Test Report

**When:** Before every production release.

**Purpose:** Evidence that the release has been verified. This is the
**release gate** from the client's side.

**Contents:**

| Field | Example |
|-------|---------|
| Release version | `2.1.3+145` |
| Build date | 2026-05-12 |
| Tested by | QA team members |
| Environment | Staging |
| Device matrix | Tier 1 + Tier 2 (listed) |
| Automated tests | Unit: 142 passed; Widget: 18 passed; Integration: 6 passed |
| Manual test cases | 47 of 47 passed |
| Bugs found in this cycle | List with severity |
| Bugs fixed before release | List |
| Outstanding known issues | List with workarounds and target fix date |
| Recommendation | "Approved for production release" |
| Sign-off | QA lead, PM, Client representative |

A copy is archived in the project workspace permanently.

---

## 5. Regression Checklist

**When:** Continuously maintained from sprint 1 onwards.

**Purpose:** Living list of the tests that must pass before any release.

**Contents:** See [05 - Regression Testing](05-regression-testing.md).

**Client's role:** Has read access. Can suggest additions when a particular
flow is business-critical.

---

## 6. UAT Sign-Off Document

**When:** After the client completes UAT, before production release.

**Purpose:** Formal client approval of the release.

**Contents:**

| Field | Example |
|-------|---------|
| Release version | `2.1.3+145` |
| UAT window | 2026-05-08 → 2026-05-12 |
| Test plan used | Linked feature test plans + regression checklist |
| Issues raised by client | List with resolution status |
| Outstanding issues accepted | List of known issues the client agrees to ship with |
| Client representative | Name + title |
| Signature + date | Signed |

This is typically a PDF or DocuSign artefact. It is the document that
authorises the production release.

---

## 7. Release Notes

**When:** Every Fastlane upload — TestFlight, Firebase App Distribution, Play
Store, App Store.

**Purpose:** Tells testers and end users what changed.

**Contents (internal release notes — to QA/client testers):**

```
v2.1.3 (build 145) — 2026-05-12

New
- Profile photo upload (with cropping)
- Notification preferences screen

Improvements
- Faster login (token refresh tuned)
- Better error messages for network issues

Bug fixes
- Crash when opening empty chat thread (TICKET-481)
- Date picker wrap-around on iOS 17 (TICKET-492)

Known issues
- Photo upload >5MB fails silently — workaround: keep under 5MB (fix in next build)
```

**Contents (App Store / Play Store — public):**

Shorter, user-friendly version. No ticket numbers, no internal jargon.

---

## 8. Project Handoff Document

**When:** End of engagement (post-launch, when handing the project back to
the client or a different team).

**Purpose:** Everything a new team needs to take over the project.

**Contents:**

| Section | Content |
|---------|---------|
| Project overview | What the app does, supported platforms |
| Build & deploy | How to build, how to ship to TestFlight / Play Store |
| Architecture summary | Link to the [Flutter SOP](../flutter_sop/README.md) + project-specific deviations |
| Environment setup | Required tools, Flutter version, .env files |
| Test suite overview | What is tested, what is not, how to run |
| Regression checklist | Link to the living document |
| Bug tracker access | Where bugs live |
| CI / CD access | How to run pipelines, where secrets are stored |
| Known issues & workarounds | What is shipping with caveats |
| Contacts | Original team, key vendors |

Typically a single Markdown file (`HANDOFF.md`) or a small `docs/` folder
committed to the repo at the end of the project.

---

## Documentation for the Developer vs. Documentation for the Client

| Audience | Document Style | Examples |
|----------|----------------|----------|
| Developer | Dense, technical, code-adjacent | README, CLAUDE.md, this playbook, SOP |
| QA | Tabular, scenario-driven | Feature Test Plans, Regression Checklist |
| Client | Plain-language, outcome-focused | Sprint QA Report, Release Test Report, UAT Sign-Off |
| End user | App store copy, in-app help | Release notes, store listing |

Match the artefact to the audience. A developer document handed to the client
is almost always too dense.

---

## Where Deliverables Live

| Deliverable | Location |
|-------------|----------|
| Test Strategy Document | Shared with client at kickoff; copy in `docs/` |
| Feature Test Plans | Project tracker or Google Sheet |
| Sprint QA Reports | Project workspace (Notion, Confluence) |
| Release Test Reports | Project workspace + `docs/release-reports/` in repo |
| Regression Checklist | Project workspace (always shared with client) |
| UAT Sign-Off | Signed PDF, archived in project workspace |
| Release Notes | App store consoles + project workspace |
| Handoff Document | `HANDOFF.md` in repo |

---

## Rules

1. **Every client gets a Test Strategy Document at kickoff** — non-negotiable
2. **Release Test Report is the release gate** — no production release without one
3. **UAT Sign-Off is signed, not assumed** — verbal approval is not sufficient for a production release
4. **Sprint QA Reports keep the client informed** — surprises kill trust
5. **Release notes are written for the audience** — internal notes ≠ store notes
6. **Handoff document is mandatory at engagement end** — even if the same team continues
7. **Archive everything** — deliverables must outlive individual team members
