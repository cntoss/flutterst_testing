# 14 - Metrics and Reporting

## Overview

QA work is only credible if it can be **measured and shown**. This document
defines the small set of metrics Unotech tracks on every Flutter project, the
targets we aim for, and how those numbers appear in client-facing reports.

The goal is not a dashboard for its own sake — it is to answer four questions:

1. Is the code under test? (coverage, automation rate)
2. Are the tests healthy? (pass rate, flaky count)
3. Are bugs caught before users see them? (escape rate)
4. Is the feedback loop fast? (suite runtime, fix → re-verify time)

---

## The Core Metric Set

| Metric | What It Measures | Source |
|--------|------------------|--------|
| **Automated test coverage** | % of `lib/` code executed by `flutter test` | `flutter test --coverage` + `lcov` |
| **Test pass rate** | % of tests passing in the most recent CI run | CI provider (GitHub Actions / Codemagic) |
| **Flaky test count** | Tests that pass and fail inconsistently | CI history; manually triaged |
| **Manual case pass rate** | Manual test cases passed vs. run, per release | Regression checklist + Feature Test Plans |
| **Regression defects** | Bugs found by regression that were not found in feature QA | Bug tracker, filtered by `found-during: regression` |
| **Production escape rate** | Bugs reported by users that were not caught in QA | Bug tracker, filtered by `found-during: production` |
| **Bug close time** | Time from bug report to verified fix | Bug tracker timestamps |
| **CI suite runtime** | Wall-clock time for the full `flutter test` run | CI provider |
| **Cold-start time** | Time from app launch to first interactive screen | Performance test on Tier 1 device |

Nine metrics, not nine hundred. Anything not on this list either does not
reflect quality or is too noisy to act on.

---

## Targets

These are **defaults**. Adjust per project at kickoff, but document the
target so the client sees what "good" looks like.

| Metric | Default Target | Soft Floor | Action if Below Floor |
|--------|----------------|-----------|-----------------------|
| Automated coverage | ≥ 60% on `core/` + critical features | 40% | Add tests for the lowest-covered critical file |
| Test pass rate (CI) | 100% on `develop` | 95% | Fix or skip-with-ticket immediately |
| Flaky tests | 0 | 2 | Triage within 24 hours; skip with ticket if not fixed in 5 days |
| Manual case pass rate (release) | 100% | 95% | Failures are bugs — fix or accept with client sign-off |
| Regression defects per release | 0 critical / blocker | ≤ 1 major | Add regression case for the missed scenario |
| Production escape rate per release | 0 critical / blocker | ≤ 1 major | Root-cause analysis in next sprint |
| Bug close time (Blocker) | Same day | 1 working day | Escalate to PM |
| Bug close time (Critical) | 1 working day | 3 working days | Escalate to PM |
| CI suite runtime | < 5 min | < 10 min | Profile slowest tests; mark slow tests `@Tags(['slow'])` |
| Cold-start time | < 3s (Tier 1) | < 5s | Performance work in next sprint |

> **Coverage is not a gate.** See [01 - Testing Philosophy](01-testing-philosophy.md):
> we collect coverage to spot gaps in critical files, not to block PRs on a
> percentage. A 90% number on cosmetic code is worth less than one well-aimed
> test on the payment flow.

---

## How Metrics Are Collected

### Automated (per commit / per CI run)

| Metric | Tool |
|--------|------|
| Coverage | `flutter test --coverage` → `coverage/lcov.info` |
| Pass rate | CI provider summary (GitHub Actions check runs / Codemagic build summary) |
| Suite runtime | CI provider duration |
| Cold-start time | Optional — `integration_test` with stopwatch around `app.main()` |

All four are recorded on every push to `develop` and `main`. No manual work
once configured.

### Manual (per release)

| Metric | How |
|--------|-----|
| Manual case pass rate | Counted from the regression checklist sign-off |
| Regression defects | Counted from the bug tracker, filtered by sprint label + `found-during: regression` |
| Production escape rate | Counted weekly post-release from bug tracker + Crashlytics |
| Bug close time | Computed from bug tracker timestamps |
| Flaky tests | Counted from CI history (last 20 runs); a test that fails ≥ 1 time but passes overall is flaky |

A simple Google Sheet or Notion table is sufficient for projects without a
QA dashboard tool. One row per release, one column per metric.

---

## What Goes Into the Client Reports

Not all metrics are equally useful to the client. The split:

| Metric | In Sprint QA Report? | In Release Test Report? | In a Client-Facing Dashboard? |
|--------|----------------------|-------------------------|-------------------------------|
| Automated coverage | No | Yes (one number) | Optional |
| Test pass rate | No | Yes | Yes |
| Flaky test count | No | Only if non-zero | No |
| Manual case pass rate | Yes | Yes | Yes |
| Regression defects | Yes (count by severity) | Yes | Yes |
| Production escape rate | No | Yes (since last release) | Yes |
| Bug close time | Yes (averages by severity) | Yes | Optional |
| CI suite runtime | No | No | No |
| Cold-start time | Only if changed | Only if changed | No |

The principle: **clients care about outcomes, not infrastructure**. Suite
runtime and flaky counts are internal hygiene; production escape rate and
manual case pass rate are outcomes.

See [08 - Client Deliverables](08-client-deliverables.md) for the report
templates.

---

## Sample Release Metric Block

This block goes near the top of every Release Test Report:

```
Release 2.1.3 (build 145) — Metrics

  Automated tests:      142 / 142 passing   (coverage 67% on core/)
  Manual cases:          47 / 47 passing
  Regression defects:    0 blocker, 0 critical, 1 major (fixed)
  Production escapes:    0 since v2.1.2
  Bug close time:        Blocker — n/a (none), Critical — 1d avg, Major — 3d avg
  Cold start (Pixel 8):  2.4s (target < 3s)

  Verdict: Approved for production.
```

A client reading this paragraph knows everything material about the release
without opening the underlying tools.

---

## Trend Reporting

Single-release numbers are useful; **trends are more useful**. At the end of
each release, append the row to a simple trend table:

| Release | Coverage | Manual Pass Rate | Regression Defects | Prod Escapes |
|---------|----------|------------------|---------------------|--------------|
| 2.1.0 | 58% | 100% | 0 | 1 (BUG-380) |
| 2.1.1 | 60% | 100% | 1 (major) | 0 |
| 2.1.2 | 63% | 98% (1 minor) | 0 | 1 (minor) |
| 2.1.3 | 67% | 100% | 1 (major, fixed) | 0 |

Five releases of this table tell the client a clearer story than five
release reports ever could. Share it at every major milestone.

---

## When Metrics Drift

Drift means a metric trends in the wrong direction over 2+ consecutive
releases.

| Drift Pattern | Likely Cause | Action |
|---------------|--------------|--------|
| Coverage dropping | New features added without tests | Allocate the next sprint's automated-test time to back-fill |
| Flaky count rising | Test environment instability or non-deterministic code | Triage flaky tests; consider quarantine + ticket |
| Suite runtime rising | New slow tests; missing stubs | Profile; tag slow tests; consider sharding |
| Regression defects rising | Regression checklist out of date with the product | Update the checklist; add cases for missed areas |
| Production escapes rising | QA coverage gap or insufficient device matrix | Expand device matrix; add UAT time |
| Bug close time rising | Team capacity issue or growing tech debt | Surface to PM at next planning |

Drift is normal. **Ignored drift is the problem.** A monthly 10-minute
metric review keeps the team honest.

---

## Anti-Metrics to Avoid

| Anti-Metric | Why It Hurts |
|------------|--------------|
| Number of test cases written | Encourages padding the count, not finding bugs |
| Number of bugs found | Encourages logging trivia; trivialises severity |
| Time spent testing | Time worked ≠ value delivered |
| Number of commits to test files | Easily gamed; says nothing about coverage of critical code |
| Test execution speed alone (without scope) | Optimising for speed by deleting useful tests |

If a metric can be improved by writing more code rather than catching more
bugs, it is an anti-metric.

---

## Sharing Cadence

| Audience | Cadence | What They See |
|----------|---------|---------------|
| Developer | Per PR | CI pass / fail + coverage diff |
| QA | Per sprint | Manual case pass rate, bug counts |
| PM | Per sprint | Sprint QA report metrics block |
| Client | Per release | Release Test Report metrics block + trend table |
| Client (executive) | Quarterly | Trend table only |

The cadence prevents over-reporting. A developer does not need a release
trend table; a client does not need per-commit coverage diffs.

---

## Rules

1. **Track the nine core metrics, not more** — extra dashboards are vanity
2. **Coverage is collected, not gated** — see [01 - Testing Philosophy](01-testing-philosophy.md)
3. **Targets are agreed at kickoff** — defaults above are the starting point
4. **Trends matter more than single numbers** — share a trend table every release
5. **Drift triggers a conversation, not a panic** — a single bad release is normal; two is a signal
6. **Anti-metrics are banned** — do not measure what you cannot act on
7. **Clients see outcomes, not infrastructure** — pass rate and escape rate, not suite runtime
8. **A metric block goes in every Release Test Report** — see the sample above
