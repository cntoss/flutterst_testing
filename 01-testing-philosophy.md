# 01 - Testing Philosophy and the 20% Time Allocation

## Overview

Unotech delivers Flutter projects under a **rapid application development**
model. Testing is treated as a first-class deliverable, not an afterthought, but
it is **risk-prioritised** rather than coverage-driven. The objective is to
ship features the client can trust, and to catch regressions before they reach
production — not to chase a coverage number.

The client agrees to this work explicitly: **20% of every project's estimated
time is reserved for testing and documentation**.

This figure is **deliberate, not arbitrary**. Industry benchmarks for mobile
projects place QA-and-documentation effort at roughly **20–30% of total
delivery time**. Unotech sits at the bottom of that band — enough to protect
quality without overspending on a rapid-delivery model.

> **20% is the standard default, not a hard cap.** Payment / fintech /
> healthcare projects baseline at 25–30%; CMS / admin tools at 15–18%; MVPs at
> 10–15%; compliance / regulated work at 30%+. The percentage is set once at
> kickoff and documented in the signed Test Strategy. See
> [09 - Effort Allocation](09-effort-allocation.md#the-20-is-not-a-hard-cap--its-the-standard-default).

---

## Goals

| Goal | How We Achieve It |
|------|-------------------|
| Protect critical user flows | Manual + automated coverage of auth, payments, core business logic |
| Catch regressions early | Regression checklist run before every release |
| Make defects cheap to find | Automated unit tests for validators, models, repositories |
| Give the client confidence | Written test reports per milestone, sign-off documents |
| Keep velocity high | Spend testing time on the highest-value 20% of the code that prevents 80% of bugs |

---

## The Testing Pyramid (Flutter-Adapted)

```
              ┌─────────────────────────────┐
              │      Manual / Exploratory   │   ← UAT, device matrix, edge cases
              ├─────────────────────────────┤
              │       Integration Tests      │   ← Payment, auth, critical flows
              ├─────────────────────────────┤
              │         Widget Tests         │   ← Reusable / critical widgets
              ├─────────────────────────────┤
              │           Unit Tests          │   ← Validators, models, repositories
              └─────────────────────────────┘
                          base ↑ most numerous
```

| Layer | Effort | Frequency Run | Owner |
|-------|--------|--------------|-------|
| Unit Tests | Low | Every commit (CI) | Developer |
| Widget Tests | Medium | Every commit (CI) | Developer |
| Integration Tests | High | Pre-release + nightly | Developer + QA |
| Manual / Exploratory | High | Per feature + per release | QA |

### Target Ratio Within Automated Tests

When the project does invest in automation, the **automated suite itself** is
distributed roughly as:

| Layer | Target Share of Automated Tests |
|-------|---------------------------------|
| Unit | ~70% |
| Widget | ~20% |
| Integration / E2E | ~10% |

This is the industry-standard pyramid for mobile. The shape matters because
unit tests are cheap to run on every commit, widget tests catch most UI
regressions, and a small number of integration tests guard the user-trust
paths (auth, payment). A top-heavy suite (many slow integration tests) is a
red flag.

---

## What "Done" Means

A feature is considered **done** when **all** of the following are true:

1. Code is merged and reviewed (see [14 - Clean Code Practices](../flutter_sop/14-clean-code-practices.md))
2. Unit tests exist for any new validator, model parser, or repository
3. The feature has a **manual test case** entry (see [10 - Templates](10-templates.md))
4. Manual QA pass is recorded (pass / fail with notes)
5. Any bugs found have been logged, fixed, and re-verified
6. The feature is listed in the regression checklist for future releases

---

## The 20% Testing and Documentation Time

Clients agree to **20% of total estimated time** for testing and documentation.
For a project estimated at **100 hours of feature development**, this means an
additional **20 hours** dedicated to quality and handoff.

### How the 20% Is Spent

| Activity | Share | What It Covers |
|----------|-------|----------------|
| **Manual & exploratory QA** | 7% | Per-feature QA pass, device matrix testing, exploratory edge cases |
| **Automated tests** | 5% | Unit tests for validators / models / repositories, widget tests for critical components, integration tests for payment + auth |
| **Regression testing** | 3% | Full regression run before every release using the regression checklist |
| **Bug triage & re-verification** | 2% | Logging, prioritising, and verifying fixes |
| **Test documentation** | 2% | Test cases, regression checklists, release test reports |
| **Client documentation** | 1% | Release notes, user-facing handoff documents |
| **Total** | **20%** | |

> The split is a default. Per-feature variations are allowed — payment flows
> may consume more of the automated-test time, while a simple settings screen
> may use only manual QA. See [09 - Effort Allocation](09-effort-allocation.md)
> for worked examples.

---

## What We Test (Priority Order)

### Always Tested

- **Authentication flow** — login, logout, token refresh
- **Payment & subscription flows** — every state transition
- **Validators** — email, password, phone, currency
- **Critical model parsers** — user, auth, payment, order
- **Currency / date formatting utilities**

### Tested If Time Allows

- Repository layer for features with caching or multi-source data
- Controllers with complex state machines (multi-step flows)
- Reusable widgets used in 3+ screens

### Tested Only If Client Requires

- Full widget tests for every screen
- Full integration tests for every user flow
- Performance / load testing
- Accessibility automation (manual accessibility audit is always done)

---

## What We Do NOT Test

| Item | Reason |
|------|--------|
| Generated code (Freezed, FlutterGen) | Tested by the code generator |
| Third-party packages | Trusted at the version we pin |
| Trivial getters / setters | No logic to verify |
| UI styling values | Reviewed visually, not via assertions |
| Throwaway prototypes | Not promoted to production |

---

## Rules

1. **Testing time is reserved explicitly** — the 20% is non-negotiable and protects delivery quality
2. **Risk drives priority** — money flows, auth, and validators come before screen widgets
3. **A failing test must be fixed or removed** — stale failing tests are worse than no tests
4. **Manual QA is recorded** — a feature without a recorded QA pass is not done
5. **Bugs are triaged, not hidden** — every bug gets a ticket and a re-verification step
6. **Test documentation is a deliverable** — clients receive a test report at every milestone
7. **CMS apps follow a lighter testing burden** — see [15 - CMS App Standards](../flutter_sop/15-cms-app-standards.md); the 20% time still applies but skews toward manual + regression
