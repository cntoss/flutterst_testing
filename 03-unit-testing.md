# 03 - Unit Testing

## Overview

Unit tests verify a single piece of logic in isolation — no widgets, no real
network, no real storage. They are the cheapest tests to write and run, and
they give the highest return on investment for the work they protect.

This document defines **what** to unit-test in a Unotech Flutter project,
**how** to structure those tests, and **which patterns** apply for mocking
dependencies.

> See also: [17 - Testing Strategy](../flutter_sop/17-testing-strategy.md) for
> the company-wide minimum bar.

---

## Scope of Unit Tests

| Layer | Test? | Why |
|-------|-------|-----|
| **Validators** (`core/utils/app_validators.dart`) | Yes — always | Reused everywhere; small surface area |
| **Extensions** (`core/extension/*.dart`) | Yes — if logic is non-trivial | Reused across the codebase |
| **Model parsing** (Freezed `fromJson`) | Yes — for critical models | Catches API contract changes |
| **Repository layer** | Yes — for auth, payment, anything with caching | Repositories combine sources; bugs here cost users |
| **Controllers** (GetX) | Optional | Test only complex state machines |
| **Remote source layer** | No (usually) | Thin wrappers over Dio; tested through repository tests |
| **Widgets** | Not in unit tests | See [04 - Widget and Integration Testing](04-widget-and-integration-testing.md) |

---

## Tooling

| Package | Use For | Where |
|---------|---------|-------|
| `flutter_test` | Test framework (built-in) | All test files |
| `mocktail` | Mocking classes and verifying calls | Repository / controller tests |
| `fake_async` | Testing timer-based code | Debounce, retry, polling tests |
| `bloc_test` | Not used (we use GetX, not Bloc) | — |

Add `mocktail` under `dev_dependencies` in `pubspec.yaml` and run
`flutter pub get`.

---

## Test File Layout

Mirror the `lib/` directory inside `test/`:

```
test/
├── core/
│   ├── utils/
│   │   └── app_validators_test.dart
│   └── extension/
│       └── string_extension_test.dart
├── features/
│   ├── login/
│   │   └── data/
│   │       ├── model/
│   │       │   └── login_response_test.dart
│   │       └── repository/
│   │           └── login_repository_test.dart
│   └── payment/
│       └── data/
│           └── repository/
│               └── payment_repository_test.dart
└── helpers/
    ├── fixtures/                 # JSON fixtures for model tests
    │   └── login_response.json
    └── mocks.dart                # Shared Mocktail mock classes
```

---

## Test Naming

Use descriptive names: `should [expected outcome] when [condition]`.

```dart
test('should return error when email is empty', () { ... });
test('should parse user model with nested profile object', () { ... });
test('should return cached value when network is offline', () { ... });
```

Group related tests with `group(...)`:

```dart
group('AppValidators.email', () {
  test('should return null for valid email', () { ... });
  test('should return error message when email is empty', () { ... });
  test('should return error message when email format is invalid', () { ... });
});
```

---

## Example: Validator Test

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:my_app/core/utils/app_validators.dart';

void main() {
  group('AppValidators.email', () {
    test('should return null for a valid email', () {
      expect(AppValidators.email('user@example.com'), isNull);
    });

    test('should return error message when email is empty', () {
      expect(AppValidators.email(''), 'Email is required');
    });

    test('should return error message for invalid format', () {
      expect(AppValidators.email('not-an-email'), 'Enter a valid email');
    });
  });
}
```

---

## Example: Model Parsing Test

For Freezed models, test only the **critical** ones (auth, payment, user).
Store sample JSON in `test/helpers/fixtures/`.

```dart
import 'dart:convert';
import 'package:flutter/services.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:my_app/features/login/data/model/login_response.dart';

Future<String> _fixture(String path) =>
    rootBundle.loadString('test/helpers/fixtures/$path');

void main() {
  TestWidgetsFlutterBinding.ensureInitialized();

  group('LoginResponse.fromJson', () {
    test('should parse a full login response', () async {
      final json = jsonDecode(await _fixture('login_response.json'));
      final result = LoginResponse.fromJson(json);

      expect(result.accessToken, 'abc123');
      expect(result.user.email, 'user@example.com');
    });

    test('should default isVerified to false when missing', () async {
      final json = jsonDecode(await _fixture('login_response.json'))
        ..remove('is_verified');
      final result = LoginResponse.fromJson(json);

      expect(result.isVerified, false);
    });
  });
}
```

---

## Example: Repository Test with Mocktail

Repositories typically depend on a remote source. Mock the remote source and
test the repository's behaviour around it (transformation, error mapping,
caching).

```dart
import 'package:dartz/dartz.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:my_app/features/login/data/repository/login_repository.dart';
import 'package:my_app/features/login/data/source/login_remote_source.dart';
import 'package:my_app/features/login/data/model/login_response.dart';
import 'package:my_app/core/network/errors/app_error.dart';

class _MockLoginRemoteSource extends Mock implements LoginRemoteSource {}

void main() {
  late _MockLoginRemoteSource remote;
  late LoginRepository repository;

  setUp(() {
    remote = _MockLoginRemoteSource();
    repository = LoginRepository(remote);
  });

  group('LoginRepository.login', () {
    test('should return user when remote source succeeds', () async {
      const response = LoginResponse(accessToken: 'abc', /* ... */);
      when(() => remote.login(any(), any())).thenAnswer((_) async => response);

      final result = await repository.login('user@example.com', 'pw');

      expect(result.isRight(), true);
      verify(() => remote.login('user@example.com', 'pw')).called(1);
    });

    test('should map network failure to AppError.network', () async {
      when(() => remote.login(any(), any()))
          .thenThrow(NetworkException('offline'));

      final result = await repository.login('user@example.com', 'pw');

      expect(result, isA<Left<AppError, dynamic>>());
    });
  });
}
```

---

## Example: Controller Test (Optional)

Use only when the controller has non-trivial state logic. Mock the repository.

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:get/get.dart';
import 'package:mocktail/mocktail.dart';
import 'package:my_app/features/login/presentation/controllers/login_controller.dart';
import 'package:my_app/features/login/data/repository/login_repository.dart';

class _MockLoginRepository extends Mock implements LoginRepository {}

void main() {
  late _MockLoginRepository repository;
  late LoginController controller;

  setUp(() {
    Get.testMode = true;
    repository = _MockLoginRepository();
    controller = LoginController(repository);
  });

  tearDown(() {
    Get.reset();
  });

  test('login() transitions state success → loading → success', () async {
    when(() => repository.login(any(), any()))
        .thenAnswer((_) async => Right(testUser));

    final states = <TheStates>[];
    controller.loginState.listen(states.add);

    await controller.login('user@example.com', 'pw');

    expect(states, [TheStates.loading, TheStates.success]);
  });
}
```

---

## Mocking Patterns

| Dependency | Mock With |
|-----------|-----------|
| Remote source (Dio-backed) | `mocktail` mock of the abstract source class |
| Repository | `mocktail` mock when testing a controller |
| SharedPreferences | `SharedPreferences.setMockInitialValues({...})` |
| Secure storage | Provide an in-memory test implementation behind an interface |
| Firebase | Inject a fake at the source layer; do not call real Firebase from unit tests |

### Mocktail Setup Notes

- Use `registerFallbackValue(...)` for custom types passed to `any()`
- Keep mocks short — if mock setup is longer than the production code, skip the test (see SOP rule)

---

## Coverage Goals

| Layer | Target | Enforced? |
|-------|--------|-----------|
| Validators | 100% | No, but expected in code review |
| Critical model parsers | 100% of nested branches | Code review |
| Auth + payment repositories | 80%+ | Code review |
| Other repositories | Best effort | No |
| Controllers | No target | No |
| Overall project | No threshold | No — quality > coverage |

> Coverage is a guide, not a gate. A 90% number on cosmetic code is worth less
> than a single well-aimed test on the payment flow.

---

## Running Tests

```bash
# Run all tests
flutter test

# Run a single test file
flutter test test/core/utils/app_validators_test.dart

# Run with coverage
flutter test --coverage
genhtml coverage/lcov.info -o coverage/html
open coverage/html/index.html
```

---

## Rules

1. **Write unit tests for any new validator, model parser, or critical repository** — without exception
2. **Mock the boundary, not the implementation** — mock the remote source, not Dio itself
3. **Fixtures live in `test/helpers/fixtures/`** — never paste large JSON into the test file
4. **Test failure messages must read like English** — `should [outcome] when [condition]`
5. **Do not test private methods directly** — test the public behaviour that exercises them
6. **A test that takes longer to maintain than the code is a liability** — remove it
7. **Run `flutter test` before pushing** — CI runs it, but failing tests in your push slow down everyone
