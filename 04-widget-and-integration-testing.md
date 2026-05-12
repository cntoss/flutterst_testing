# 04 - Widget and Integration Testing

## Overview

Widget tests verify a single widget (or small widget tree) renders and reacts
correctly. Integration tests run the full app on a device or emulator and
exercise an end-to-end user flow.

Both are higher-effort than unit tests, so they are reserved for **critical
reusable widgets** and **client-mandated user flows** (typically auth and
payment).

---

## Widget Tests

### When to Write a Widget Test

| Widget | Test? |
|--------|-------|
| `CommonButton` and other shared widgets in `features/common/presentation/widgets/` | Yes — used in 5+ screens |
| `CustomTextField` with validation | Yes — drives form behaviour everywhere |
| One-off screen widgets | No — covered by manual QA |
| Pure layout widgets (just composes other widgets) | No |
| Complex stateful widgets (forms, multi-step UIs) | Yes |

### Widget Test Structure

A widget test should:

1. **Pump** the widget under test wrapped in `MaterialApp` or `GetMaterialApp`
2. **Find** widgets via `find.text`, `find.byType`, `find.byKey`
3. **Interact** via `tester.tap`, `tester.enterText`, `tester.drag`
4. **Settle** with `await tester.pumpAndSettle()`
5. **Assert** the expected widget state

### Example: CustomTextField Widget Test

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:my_app/features/common/presentation/widgets/custom_text_field.dart';

void main() {
  Widget _wrap(Widget child) => MaterialApp(home: Scaffold(body: child));

  testWidgets('shows validator error when empty and submitted', (tester) async {
    final formKey = GlobalKey<FormState>();
    final controller = TextEditingController();

    await tester.pumpWidget(_wrap(Form(
      key: formKey,
      child: CustomTextField(
        controller: controller,
        label: 'Email',
        validator: (v) => (v ?? '').isEmpty ? 'Email is required' : null,
      ),
    )));

    formKey.currentState!.validate();
    await tester.pump();

    expect(find.text('Email is required'), findsOneWidget);
  });
}
```

### Working with GetX in Widget Tests

When the widget depends on a controller registered via Bindings:

```dart
import 'package:get/get.dart';

setUp(() {
  Get.testMode = true;
  Get.put<LoginController>(LoginController(_FakeRepository()));
});

tearDown(() {
  Get.reset();
});
```

Wrap your widget in `GetMaterialApp` rather than `MaterialApp` when routes are
needed.

### Keys for Testability

Add `Key('login_submit_button')` to widgets that QA or integration tests need
to find reliably. Keys should be:

- Stable (not based on text that may change with localisation)
- Descriptive (`forgot_password_link`, not `btn_1`)
- Limited to widgets actually under test

---

## Integration Tests

### When to Write an Integration Test

| Flow | Test? |
|------|-------|
| Login + token refresh | Yes — required for every project |
| Payment / checkout | Yes — required when feature exists |
| Signup → email verify → home | Yes if signup is a primary flow |
| Settings / profile edit | Optional |
| Marketing screens | No |
| Animated splash | No |

### Setup

Add `integration_test` to `dev_dependencies`:

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  integration_test:
    sdk: flutter
```

Create `integration_test/` at the project root (sibling of `lib/`):

```
integration_test/
├── app_test.dart                        # Entry point
├── flows/
│   ├── login_flow_test.dart
│   └── payment_flow_test.dart
└── helpers/
    ├── test_data.dart
    └── pump_app.dart
```

### Example: Login Integration Test

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';
import 'package:my_app/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  testWidgets('user can log in with valid credentials', (tester) async {
    app.main();
    await tester.pumpAndSettle();

    await tester.enterText(find.byKey(const Key('login_email')), 'qa@unotechno.com');
    await tester.enterText(find.byKey(const Key('login_password')), 'TestPass123!');
    await tester.tap(find.byKey(const Key('login_submit_button')));
    await tester.pumpAndSettle(const Duration(seconds: 5));

    expect(find.byKey(const Key('home_screen')), findsOneWidget);
  });
}
```

### Running Integration Tests

```bash
# Run on a connected device or emulator
flutter test integration_test/flows/login_flow_test.dart

# Run all integration tests
flutter test integration_test

# Run on a specific device
flutter test integration_test -d <device_id>
```

### Test Environment

Integration tests should run against the **staging** flavor with a dedicated
test account.

| Environment | Purpose |
|-------------|---------|
| Staging | Default for integration tests |
| Production | Never used for tests |
| Dedicated QA account | Required for login / payment tests |

Test credentials are stored in:

- A `.env.test` file (gitignored), or
- CI secrets (preferred for CI runs)

Never commit real credentials.

---

## Golden Tests (Optional)

Golden tests compare a widget's rendered output to a saved image. Useful for
**theming and design-system widgets** but high maintenance.

| When | Reason |
|------|--------|
| Reusable design-system widgets | Catch unintended visual changes |
| Highly themed screens (light + dark + branded) | Verify theme variants |
| Animated transitions | No — too fragile |

```bash
# Run golden tests and update goldens
flutter test --update-goldens
```

Golden tests must be run on a consistent platform (macOS in CI) or they
produce noisy diffs.

---

## Performance and Stability Tips

| Tip | Why |
|-----|-----|
| Always `await tester.pumpAndSettle()` after navigation | Prevents flaky assertions |
| Avoid hard-coded `Duration` waits if you can pump until a widget appears | `pumpAndSettle` is more reliable |
| Stub network calls with mock interceptors in integration tests | Real network = flaky tests |
| Reset Get bindings between tests | Prevents controller leaks |
| Use keys instead of text for finders | Text changes when localisation changes |

---

## Where Tests Live

| Test Type | Folder |
|-----------|--------|
| Unit tests | `test/` |
| Widget tests | `test/` (alongside the unit tests, mirror `lib/`) |
| Integration tests | `integration_test/` (NOT inside `test/`) |
| Fixtures | `test/helpers/fixtures/` |
| Shared test helpers | `test/helpers/` and `integration_test/helpers/` |

---

## Rules

1. **Widget tests are required for `features/common/` widgets** — they have the highest reuse
2. **Integration tests are required for auth and payment** — these are user-facing trust points
3. **Stub network calls** in integration tests — no real API hits in CI
4. **Use keys, not text** to find widgets — text changes; keys don't
5. **Run integration tests on at least one real device** before each release — emulator passes are not enough
6. **A flaky test is broken** — fix it or remove it; do not retry it in CI
7. **Goldens are opt-in** — only enable when the client requires design fidelity verification
