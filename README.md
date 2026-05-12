# Flutter Testing and Documentation Playbook

**Company:** Unotech — [https://unotechno.com/](https://unotechno.com/)

**Audience:** Flutter developers, QA, project managers, and clients.

**Purpose:** Define how every Flutter project at Unotech handles testing,
regression protection, and client-facing documentation under the **20% of
estimation time** that clients allow for QA and documentation.

This playbook sits alongside the [Flutter SOP](../flutter_sop/README.md) and
expands on [17 - Testing Strategy](../flutter_sop/17-testing-strategy.md). The
SOP defines the minimum bar for the codebase; this playbook defines the process
around it.

---

## Documents

| Document | Description |
|----------|-------------|
| [01 - Testing Philosophy and 20% Time](01-testing-philosophy.md) | Why we test, the testing pyramid, and how the 20% is divided across activities |
| [02 - Manual Testing](02-manual-testing.md) | Exploratory testing, smoke testing, UAT, device matrix, QA workflow |
| [03 - Unit Testing](03-unit-testing.md) | What to unit-test, mocking with `mocktail`, examples for models, validators, repositories |
| [04 - Widget and Integration Testing](04-widget-and-integration-testing.md) | Widget tests for critical components and end-to-end flows |
| [05 - Regression Testing](05-regression-testing.md) | Regression suites, release sign-off, hotfix verification |
| [06 - Automation and CI](06-automation-and-ci.md) | Running tests in CI, coverage, integration with Fastlane |
| [07 - Developer Handbook](07-developer-handbook.md) | How developers author, run, and maintain tests in a feature module |
| [08 - Client Deliverables](08-client-deliverables.md) | What the client receives at every milestone — reports, sign-off documents |
| [09 - Effort Allocation](09-effort-allocation.md) | Spending the 20%: per-feature breakdown and examples |
| [10 - Templates](10-templates.md) | Test case, bug report, regression checklist, release test report, feature test plan |
| [11 - Test Cases](11-test-cases.md) | Standard fields, ID convention, and a category-by-category library of sample test cases |
| [12 - Writing Test Cases](12-writing-test-cases.md) | The craft: techniques, anti-patterns, and a worked example from requirement to cases |
| [13 - Quick Testing](13-fast-testing.md) | Lean, time-efficient testing — one-liners, heuristics, and ready-to-use feature checklists |
| [14 - Metrics and Reporting](14-metrics-and-reporting.md) | The nine metrics we track, targets, sample release metric block, and trend reporting |

---

## How to Use This Playbook

| Role | Read First |
|------|-----------|
| **Developer** | 01 → 03 → 04 → 07 → 13 |
| **QA / Tester** | 01 → 02 → 13 → 11 → 12 → 05 |
| **Project Manager** | 01 → 08 → 09 → 14 |
| **Client** | 01 → 08 → 11 → 14 (focus on deliverables, sign-off, coverage, and metrics) |

---

## The 20% Standard Default at a Glance

A standard Unotech Flutter project reserves **20% of estimated time** for
testing and documentation. That time is split as:

| Activity | Share of the 20% |
|----------|------------------|
| Manual + exploratory QA per feature | 7% |
| Automated tests (unit + critical widget/integration) | 5% |
| Regression run before each release | 3% |
| Bug triage and re-verification | 2% |
| Test documentation (test cases, checklists, reports) | 2% |
| Client-facing documentation (release notes, handoff) | 1% |
| **Total** | **20%** |

> **20% is the standard default, not a hard cap.** The baseline is set once at
> kickoff based on project type — payment / fintech / healthcare 25–30%; CMS /
> admin tools 15–18%; MVP / prototype 10–15%; compliance / regulated 30%+. The
> split above is the canonical mix for a standard project; the mix flexes per
> feature within the agreed total.

See [09 - Effort Allocation](09-effort-allocation.md) for the project-type
adjustment table, rules, and worked examples.

---

*This playbook is derived from patterns across Unotech's Flutter projects and is
designed to be presented to clients as the testing component of every
engagement.*
