# 09 - Effort Allocation: Spending the 20% of Time

## Overview

Clients allow **20% of project estimated time** for testing and documentation.
This document explains, with worked examples, exactly how that time is spent
and tracked.

> Rule of thumb: for every **5 hours of feature development**, **1 hour goes
> to testing + documentation**.

---

## The Default Split

For every 100 hours of feature estimation, the client agrees to 20 hours of
testing-and-documentation work:

| Activity | Share | Hours (per 100h feature work) |
|----------|-------|-------------------------------|
| Manual + exploratory QA per feature | 7% | 7h |
| Automated tests (unit + critical widget/integration) | 5% | 5h |
| Regression run before each release | 3% | 3h |
| Bug triage and re-verification | 2% | 2h |
| Test documentation (test cases, checklists, reports) | 2% | 2h |
| Client-facing documentation (release notes, handoff) | 1% | 1h |
| **Total** | **20%** | **20h** |

---

## The 20% Is Not a Hard Cap — It's the Standard Default

The 20% applies to a **standard Unotech Flutter project**. Some project
types warrant a different baseline, agreed at kickoff and documented in the
signed Test Strategy. The table below is the starting point — the actual
number is set once, per project, before development begins.

| Project Type | Adjust To |
|--------------|-----------|
| Payment / fintech / healthcare | 25–30% total QA; automated testing closer to 8% |
| CMS / admin tools | 15–18% total QA; lean on manual; automated ~3% |
| MVP / prototype | 10–15% total QA; automated ~2% (validators + critical models only) |
| Compliance / regulated | 30%+; automated 10%+, formal test cases required |

The **5% automated / 7% manual / 2% test cases** split is the right default
for a standard Unotech Flutter project. The adjustments above shift both the
**total** and the **mix**.

### Rules for Project-Level Adjustment

- **Adjust at kickoff, not mid-project** — re-baselining mid-flight breaks the SOW
- **Document the adjusted percentage in the Test Strategy** (see [08 - Client Deliverables](08-client-deliverables.md))
- **A project that grows into a higher-tier category mid-flight** (e.g., an MVP that adds payments) needs a re-baseline conversation, not a silent overrun
- **Anything below 10%** is not a tested project — flag the risk in writing before agreeing

---

## When to Deviate Within the 20% (Per Feature)

Once the project-level total is set, **per-feature variations within that
total are normal**:

| Feature Type | Skew Toward | Example |
|--------------|-------------|---------|
| Payment / subscription | More automated + integration tests | Stripe checkout → 8% automated, 5% manual |
| Auth flow | More integration + regression | Login + 2FA → 6% automated, 4% regression |
| Settings / profile editing | More manual | Profile picture upload → 10% manual, 3% automated |
| CMS / admin tools | More manual + regression | Bulk operations → 8% manual, 4% regression |
| Static / marketing screens | Mostly manual + visual | About screen → 2% total testing |
| Compliance / accessibility-critical | More manual + audit time | Government app → 12% manual including a11y audit |

The **total** stays at the agreed project-level percentage. The **mix** flexes
per feature.

---

## Worked Example: Payment Feature

**Feature:** Stripe checkout integration for an e-commerce app.

**Feature estimate:** 40 hours of development.

**Testing time:** 40h × 20% = **8 hours**.

| Activity | Hours | What Happens |
|----------|-------|--------------|
| Unit + repository tests | 2h | Tests for `PaymentRepository` (success, decline, network error, invalid card) |
| Integration tests | 2h | End-to-end: add to cart → checkout → Stripe test cards (success + decline) |
| Manual QA (Tier 1 devices) | 1.5h | Happy path, error paths, network drop mid-payment |
| Exploratory testing | 0.5h | Back-button mid-flow, double-tap on submit, locale switching |
| Regression checklist update | 0.5h | Add payment cases to the regression checklist |
| Bug triage + re-verification | 0.75h | Estimated based on past projects (1–2 bugs per non-trivial feature) |
| Test documentation | 0.5h | Feature Test Plan, updated regression cases |
| Release notes | 0.25h | One-line entry for the next release |
| **Total** | **8h** | |

Skewed toward automated + integration testing because payments must be
reliable and the bugs are expensive.

---

## Worked Example: Settings Screen

**Feature:** User can change notification preferences (toggles for email,
push, SMS).

**Feature estimate:** 10 hours of development.

**Testing time:** 10h × 20% = **2 hours**.

| Activity | Hours | What Happens |
|----------|-------|--------------|
| Unit tests | 0.25h | Repository test for save-preferences (success + error) |
| Manual QA | 0.75h | Toggle each preference, verify persistence, log out / log in |
| Exploratory testing | 0.25h | Rapid toggling, airplane mode mid-save |
| Regression checklist update | 0.1h | One regression case: "Notification preferences persist after logout" |
| Bug triage + re-verification | 0.3h | Buffer |
| Test documentation | 0.2h | Feature Test Plan |
| Release notes | 0.15h | One-line entry |
| **Total** | **2h** | |

Skewed toward manual testing because the feature is simple and the failure
modes are visual / UX.

---

## Worked Example: CMS Admin Tool

**Feature:** Admin can bulk-export users to CSV from a Flutter web CMS.

**Feature estimate:** 20 hours of development.

**Testing time:** 20h × 20% = **4 hours**.

| Activity | Hours | Notes |
|----------|-------|-------|
| Unit tests | 0.5h | Tests for the CSV formatter helper |
| Manual QA | 1.5h | Export with 10, 1k, 50k rows; verify CSV opens in Excel + Google Sheets |
| Exploratory testing | 0.5h | Special characters in names, long emails, empty result set |
| Regression checklist update | 0.25h | One case |
| Bug triage + re-verification | 0.5h | Buffer |
| Test documentation | 0.5h | Feature Test Plan, especially around CSV format |
| Release notes | 0.25h | Internal notes for the client's admin team |
| **Total** | **4h** | |

CMS apps follow [15 - CMS App Standards](../flutter_sop/15-cms-app-standards.md):
lighter automated testing, more manual + regression weight.

---

## How to Estimate for a New Engagement

When pitching a project, calculate the testing time alongside the feature
estimate:

1. **Estimate features in hours** (or story points → hours)
2. **Multiply by 1.2** for the total agreed time
3. **Show the client both numbers** — feature hours + QA/docs hours — to
   make the 20% explicit
4. **Note in the SOW**: "The 20% testing and documentation time covers
   manual QA, automated tests, regression testing, bug triage, and client
   deliverables as defined in our Test Strategy."

### Example Statement of Work Line Items

| Item | Hours |
|------|-------|
| Feature development | 200h |
| Testing & documentation (20%) | 40h |
| **Total** | **240h** |

Or, split the 40h:

| Item | Hours |
|------|-------|
| Feature development | 200h |
| Manual & exploratory QA | 14h |
| Automated test development | 10h |
| Regression testing across milestones | 6h |
| Bug triage & re-verification | 4h |
| Test & client documentation | 6h |
| **Total** | **240h** |

The detailed breakdown is more persuasive in proposals because it shows the
client exactly what they are funding.

---

## Tracking Effort

Time is logged against the same categories. At the end of each sprint and
each release, compare actual to planned:

| Activity | Planned | Actual | Variance |
|----------|---------|--------|----------|
| Manual QA | 7h | 8.5h | +1.5h (extra device coverage requested by client) |
| Automated tests | 5h | 4h | -1h |
| Regression | 3h | 3h | 0h |
| Bug triage | 2h | 4.5h | +2.5h (more bugs than estimated) |
| Test docs | 2h | 1.5h | -0.5h |
| Client docs | 1h | 1h | 0h |
| **Total** | **20h** | **22.5h** | **+2.5h** |

Overruns are flagged to the PM and surfaced to the client. The 20% is a
guideline, not a hard cap — but **persistent overruns indicate a process
problem** (e.g., the regression suite is too long, or bugs are slipping
through the developer self-test).

---

## What Falls Outside the 20%

The 20% does NOT cover:

| Item | Handled How |
|------|-------------|
| Production-only debugging from post-release incidents | Separate support engagement |
| New automated test suites beyond unit + critical integration | Quoted as a separate engagement |
| Performance / load testing | Optional add-on |
| Full accessibility audit by a third party | Optional add-on |
| Penetration testing | Separate security engagement |
| Translation / localisation QA | Per language, separately quoted |

These exclusions are listed in the Test Strategy Document signed at kickoff.

---

## Rules

1. **20% is the standard default, not a hard cap** — project type sets the actual percentage at kickoff
2. **The project-level percentage stays fixed** — do not spend more without client approval
3. **The internal split flexes per feature** — payment skews automated, settings skews manual
4. **Track time against categories** — vague time tracking hides process issues
5. **Surface overruns weekly** — never let them snowball
6. **Exclusions are listed at kickoff** — no surprises later
7. **MVPs may go below 20%; regulated projects may go above** — both are documented in the Test Strategy
8. **Trivial features round up, not down** — a 4h feature is still planned at the agreed percentage, not less
