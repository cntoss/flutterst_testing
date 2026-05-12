# 07 - Developer Handbook

## Overview

This document is the **practical, hands-on guide** for a Flutter developer
working on a Unotech project. It assumes you have read
[01 - Testing Philosophy](01-testing-philosophy.md) and the SOP entry
[17 - Testing Strategy](../flutter_sop/17-testing-strategy.md).

Use this handbook day-to-day when shipping features.

---

## Feature Workflow with Testing

```
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│  Plan    │──▶│  Build   │──▶│  Unit    │──▶│   PR     │──▶│   QA     │
│ feature  │   │ feature  │   │  tests   │   │  + CI    │   │ + bugs   │
└──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘
                                                                 │
                                                                 ▼
                                                          ┌────────────┐
                                                          │ Add cases  │
                                                          │ to         │
                                                          │ regression │
                                                          └────────────┘
```

Each box is described below.

---

## Step 1: Plan the Feature

Before coding, ask:

| Question | Why |
|----------|-----|
| What is the critical path? | These tests are mandatory |
| Are there validators or parsers? | Plan unit tests for them |
| Does this touch auth or payment? | Repository + integration tests required |
| What devices does the client care about? | Inform the QA device matrix |
| What is the QA story? | Write the feature test plan early |

Write the feature test plan **before** the code (or alongside it). It
clarifies the spec for both the developer and QA. Use the template in
[10 - Templates](10-templates.md).

---

## Step 2: Build the Feature

Follow the feature module pattern from
[01 - Project Structure](../flutter_sop/01-project-structure.md):

```
features/login/
├── data/
│   ├── model/login_response.dart
│   ├── source/login_remote_source.dart
│   └── repository/login_repository.dart
└── presentation/
    ├── controllers/
    │   ├── login_controller.dart
    │   └── login_bindings.dart
    ├── screens/login_screen.dart
    └── widgets/login_form_widget.dart
```

While coding, keep these test-friendly habits:

- **Inject dependencies via constructor** — do not call `Get.find()` inside repositories
- **Pure functions where possible** — easier to test, less mock setup
- **Add Keys** to interactive widgets that QA or integration tests need
- **Avoid `BuildContext` in controllers** — already a SOP rule, but it bites you in widget tests

---

## Step 3: Write Unit Tests

### What to Test

Following the priority order from [03 - Unit Testing](03-unit-testing.md):

| If You Added... | Write a Test For... |
|-----------------|---------------------|
| A validator | Each branch of validation logic |
| A model with `fromJson` (critical entities) | Happy path + missing fields + nullable fields |
| A repository method | Success path + at least one error path |
| A pure utility / extension | Each meaningful input case |
| A controller with branching state | Each state transition |

### Skip Tests For

- Trivial getters / setters
- Methods that only delegate to another (already-tested) layer
- Pure UI styling code

### Test Templates

Located in `test/helpers/`:

```
test/helpers/
├── fixtures/                  # JSON fixtures
├── mocks.dart                 # Reusable Mocktail mocks
└── test_data.dart             # Factory functions for sample models
```

A factory function in `test_data.dart` keeps test cases readable:

```dart
User testUser({String email = 'qa@unotechno.com'}) => User(
  id: '1',
  email: email,
  name: 'QA Tester',
  isVerified: true,
);
```

---

## Step 4: Self-Verify Before PR

Before opening a PR:

```bash
# Format
dart format lib test

# Static analysis
flutter analyze

# Run all tests
flutter test

# Manual sanity test on a real device or simulator
flutter run --flavor staging
```

If any of these fail, fix them before opening the PR. CI will block you
otherwise, and reviewers will lose patience.

---

## Step 5: Open the PR

PR description should include:

| Section | Content |
|---------|---------|
| What | One-line summary of the change |
| Why | Linked ticket / requirement |
| Tests added | Names of test files + brief description |
| Devices tested | At least one Android + one iOS |
| Screenshots | For any UI change |
| QA notes | What QA should focus on (edge cases the dev couldn't cover) |

CI runs unit + widget tests on every PR. Resolve all comments and failing
checks before requesting a merge.

---

## Step 6: Hand Off to QA

When the PR is merged to the staging branch and the next staging build is
out:

1. **Mark the feature as "Ready for QA"** in the tracker
2. **Share the Feature Test Plan** (or link to it) with QA
3. **Be available for clarification** — QA may ask about edge cases
4. **Take bug reports seriously** — every bug includes steps to reproduce

### Responding to Bugs

| Bug Severity | Response SLA |
|--------------|--------------|
| Blocker | Same day |
| Critical | Within 1 working day |
| Major | Within 3 working days |
| Minor | Within the current sprint |
| Cosmetic | Backlog |

When fixing a bug, add a **regression test** for the bug:

- Unit test if it's a logic bug
- Manual regression case (added to the checklist) if it's a UX or visual bug

This prevents the same bug from coming back.

---

## Step 7: Promote to the Regression Checklist

Once the feature passes QA and ships:

1. Pull the **top 3–5 test cases** from the Feature Test Plan
2. Add them to the **regression checklist** (see [05 - Regression Testing](05-regression-testing.md))
3. Record the build number where the cases last passed

---

## Common Patterns

### Pattern: Mocking the Network Layer

```dart
class _MockApiClient extends Mock implements ApiClient {}

void main() {
  late _MockApiClient api;

  setUp(() {
    api = _MockApiClient();
    when(() => api.post(any(), data: any(named: 'data')))
      .thenAnswer((_) async => Response(...));
  });
}
```

### Pattern: Testing GetX Controllers

```dart
setUp(() {
  Get.testMode = true;
  Get.put<MyRepository>(_MockRepository());
});

tearDown(() {
  Get.reset();
});
```

### Pattern: Testing Validation in Form Widgets

```dart
final formKey = GlobalKey<FormState>();
await tester.pumpWidget(_wrap(Form(key: formKey, child: LoginForm())));

formKey.currentState!.validate();
await tester.pump();

expect(find.text('Email is required'), findsOneWidget);
```

### Pattern: Testing Reactive State (`Rx`, `Obx`)

Avoid asserting on `Rx` values directly. Test through the public method that
mutates them:

```dart
controller.login('user@example.com', 'pw');
await tester.pumpAndSettle();
expect(controller.loginState.value, TheStates.success);
```

---

## Local Debugging Tips

| Need | Use |
|------|-----|
| See test output | `flutter test --reporter expanded` |
| Run one test by name | `flutter test --plain-name 'login flow'` |
| Debug a widget test | Add a `debugger()` call; run with `flutter test --start-paused` |
| Visualise widget tree in a test | `print(tester.allWidgets);` (temporary, remove before commit) |
| Capture a golden | `flutter test --update-goldens` |

---

## Anti-Patterns to Avoid

| Anti-Pattern | Why It Hurts |
|--------------|--------------|
| Testing implementation details | Tests break on refactors |
| Sleeping in tests (`Future.delayed`) | Flaky; use `pumpAndSettle` |
| Real network calls in unit tests | Slow + flaky |
| Hard-coded test credentials in the repo | Security risk |
| One huge `testWidgets` block per file | Hard to debug failures; split into multiple cases |
| Asserting via golden when text would do | High maintenance cost |
| Testing third-party libraries | Not your code, not your concern |

---

## Rules

1. **Write the Feature Test Plan before or alongside the code** — not after
2. **Add a regression test for every fixed bug** — same-bug-twice is unacceptable
3. **`flutter analyze` + `flutter test` must pass before opening a PR** — CI is not your scratch pad
4. **Inject dependencies via constructors** — `Get.find()` inside business logic kills testability
5. **Mock at boundaries (remote source, repository)** — never mock Dio or Firebase directly
6. **Respond to bug reports within SLA** — the QA cycle waits on the developer
7. **Promote top test cases to regression** — testing is cumulative, not per-sprint
