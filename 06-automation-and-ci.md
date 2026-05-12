# 06 - Automation and CI

## Overview

Automated tests are only valuable when they run reliably and automatically.
This document defines **where** Unotech Flutter projects run tests, **how**
the CI pipeline is wired, and **how** test runs hook into the Fastlane release
process described in [20 - CI/CD](../flutter_sop/20-cicd-and-release.md).

---

## Where Tests Run

| Stage | Trigger | Tests Run | Blocking? |
|-------|---------|-----------|-----------|
| Developer machine | `flutter test` before push | Unit + widget | Self-enforced |
| Pull request CI | PR opened or updated | Unit + widget + lint | Yes — PR cannot merge if red |
| Nightly CI | Cron (00:00 project timezone) | Unit + widget + integration | No — alerts team |
| Pre-release | Fastlane `beta` / `release` lane | Unit + widget | Yes — build aborts on failure |
| Manual | Developer or QA | Anything | No |

---

## CI Provider

| Project Type | Default CI |
|--------------|-----------|
| Client repo on GitHub | GitHub Actions |
| Client repo on GitLab | GitLab CI |
| Bitbucket | Bitbucket Pipelines |
| Self-hosted | Codemagic (preferred for Flutter) |

Codemagic and GitHub Actions are the two most common choices. The rest of
this document uses GitHub Actions for examples; equivalents exist on the
other platforms.

---

## Example GitHub Actions Workflow

`.github/workflows/test.yml`:

```yaml
name: Test

on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [develop]

jobs:
  analyze-and-test:
    runs-on: macos-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4

      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.24.0'
          channel: 'stable'

      - name: Install dependencies
        run: flutter pub get

      - name: Generate code (Freezed, FlutterGen)
        run: dart run build_runner build --delete-conflicting-outputs

      - name: Analyze
        run: flutter analyze

      - name: Format check
        run: dart format --set-exit-if-changed lib test

      - name: Run unit + widget tests
        run: flutter test --coverage

      - name: Upload coverage
        uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/lcov.info
```

### Notes

- **`macos-latest`** runners are required for iOS builds; Linux is fine for tests alone but macOS is consistent
- Pin **Flutter version** via FVM or the action input — drifting versions cause flaky tests
- Run **`flutter analyze`** and **`dart format`** in the same job — lint failures should block too
- **Generate code** before tests if the project uses Freezed or FlutterGen

---

## Nightly Integration Test Workflow

Integration tests need a real device or emulator and take longer, so they run
on a schedule:

```yaml
name: Nightly Integration

on:
  schedule:
    - cron: '0 14 * * *'   # 14:00 UTC = 00:00 AEST (next day)

jobs:
  integration:
    runs-on: macos-latest
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@v4

      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.24.0'

      - name: Boot iOS simulator
        run: |
          xcrun simctl boot "iPhone 15" || true
          xcrun simctl bootstatus "iPhone 15" -b

      - name: Run integration tests
        env:
          QA_EMAIL: ${{ secrets.QA_EMAIL }}
          QA_PASSWORD: ${{ secrets.QA_PASSWORD }}
        run: flutter test integration_test -d "iPhone 15"

      - name: Notify on failure
        if: failure()
        uses: slackapi/slack-github-action@v1
        with:
          payload: '{"text":"Nightly integration tests failed"}'
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

---

## Coverage Reporting

Coverage is collected but **not enforced as a gate** (see
[01 - Testing Philosophy](01-testing-philosophy.md)). It is published to:

| Tool | When |
|------|------|
| GitHub Actions artifact | Every PR |
| Codecov / Coveralls (optional) | If the client requests external coverage hosting |
| HTML report (local) | Developer-driven, via `genhtml` |

Locally:

```bash
flutter test --coverage
genhtml coverage/lcov.info -o coverage/html
open coverage/html/index.html
```

---

## Fastlane Integration

Tests are run as part of every Fastlane release lane. Add a `before_all` or
explicit step in the Fastfile:

```ruby
# ios/fastlane/Fastfile
lane :beta do
  # Run tests before building
  sh "cd ../.. && flutter test"

  # Then proceed with the iOS build
  build_app(...)
  upload_to_testflight(...)
end
```

If `flutter test` fails, the lane aborts and no build is uploaded. This is
the **last guardrail** before a build reaches testers or the App Store.

See [20 - CI/CD and Release](../flutter_sop/20-cicd-and-release.md) for the
full lane definitions.

---

## Test Secrets and Environment

| Secret | Storage |
|--------|---------|
| QA test account credentials | CI secrets (`QA_EMAIL`, `QA_PASSWORD`) |
| Mock API endpoint | `.env.test` or CI variable |
| Firebase test project config | Encrypted file or CI secret |
| Slack webhook for notifications | CI secret |

Never commit credentials. Use `flutter_dotenv` or compile-time `--dart-define`
to inject them.

---

## Pre-Commit Hooks (Optional)

Some projects use `lefthook` or a Git hook to run `flutter analyze` and
`flutter test --no-pub` before each push.

`lefthook.yml`:

```yaml
pre-push:
  parallel: true
  commands:
    analyze:
      run: flutter analyze
    test:
      run: flutter test --no-pub
```

This is **opt-in per project** — useful for projects with frequent test
breakage, optional otherwise.

---

## Flaky Test Policy

A test is **flaky** if it passes and fails inconsistently against the same
code.

| Action | When |
|--------|------|
| Mark as `@Skip('flaky - see TICKET-123')` | First time it flakes; ticket created same day |
| Fix or rewrite | Within 5 working days of being skipped |
| Delete | If the underlying behaviour is genuinely non-deterministic and not worth testing |

Flaky tests destroy trust in the suite. Never retry-loop a flaky test in CI
to mask the issue.

---

## Build Artefacts for QA

After every CI build, the following artefacts are produced:

| Artefact | Use |
|----------|-----|
| Staging APK / AAB | Firebase App Distribution for QA |
| Staging IPA | Firebase App Distribution for QA |
| Test coverage report (HTML) | Optional download |
| Test summary (JSON / JUnit XML) | Optional, parsed by CI dashboard |

Fastlane uploads QA builds automatically; see [20 - CI/CD](../flutter_sop/20-cicd-and-release.md).

---

## Rules

1. **Every PR runs `flutter analyze` + `flutter test`** — no exceptions
2. **Fastlane lanes run tests before building** — failing tests abort the release
3. **Integration tests run nightly** — not blocking on PRs (too slow / too flaky)
4. **Coverage is collected but not gated** — see philosophy document
5. **Flaky tests are skipped with a ticket within 24 hours** — never ignored
6. **Test credentials live in CI secrets** — never in the repo
7. **Pin the Flutter version in CI** — version drift causes silent breakage
