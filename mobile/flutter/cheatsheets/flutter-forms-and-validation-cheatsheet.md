---
title: "Flutter Forms and Validation Cheatsheet"
description: "A quick reference for building production-grade Flutter forms — Form and FormState APIs, field-level and cross-field validators, async validation with stale-response guards, input formatters and masking, focus traversal, server error mapping, and widget tests."
category: "mobile"
technology: "flutter"
difficulty: "advanced"
type: "cheatsheet"
locale: "en"
---

# Flutter Forms and Validation Cheatsheet

## Quick Reference Table

| Task | Code / API | Description |
|------|------------|-------------|
| Create a form controller | `final _formKey = GlobalKey<FormState>();` | Owns the `FormState` used to validate, save, and reset every descendant field |
| Wrap fields in a form | `Form(key: _formKey, child: ...)` | Groups fields so one call validates the whole subtree |
| Validate everything | `_formKey.currentState!.validate()` | Runs every `validator` and returns `true` only when all pass |
| Validate one field early | `_formKey.currentState!.validateGranularly()` | Flutter 3.22+ — validates a single field without touching siblings |
| Save values | `_formKey.currentState!.save()` | Calls each field's `onSaved` callback |
| Reset to initial values | `_formKey.currentState!.reset()` | Clears errors and restores each controller's `initialValue` |
| Control when errors appear | `autovalidateMode: AutovalidateMode.onUserInteraction` | Default is `disabled`; `onUnfocus` is the least noisy option |
| Reach the enclosing form | `Form.of(context).validate()` | Validates from a deeply nested widget without passing the key |
| Field validator | `validator: (value) { ... }` | Return `null` when valid, a `String` message when invalid |
| Group a label and field | `TextFormField(decoration: InputDecoration(labelText: 'Email'))` | `TextFormField` wires `errorText` into the decoration automatically |
| Restrict characters | `inputFormatters: [FilteringTextInputFormatter.digitsOnly]` | Blocks input as it is typed; runs before the validator |
| Cap length | `LengthLimitingTextInputFormatter(9)` | Truncates paste and keystrokes at the formatter layer |
| Mask structured input | `MaskTextInputFormatter(mask: '###-###')` | Package-provided masking for phone, document, and card numbers |
| Set keyboard and action | `keyboardType: TextInputType.number`, `textInputAction: TextInputAction.next` | Drives the soft keyboard hint and the enter key label |
| Grab the next focus node | `FocusScope.of(context).nextFocus()` | Moves focus without hard-coding node order |
| Read the focused field | `FocusManager.instance.primaryFocus` | Useful for scroll-to-error and analytics hooks |
| Show a submit error | `TextFormField(forceErrorText: 'Taken')` | Renders a server-side error without a validator run |
| Announce an error | `SemanticsService.announce(message, TextDirection.ltr)` | Screen readers hear validation failures on submit |

## Common Commands

### Dependencies for Validation and Masking

```bash
# Masked input such as phone numbers, tax IDs, and card numbers.
dart pub add mask_text_input_formatter

# Reusable rule builders instead of long inline closures.
dart pub add reactive_forms

# Locale-aware number, date, and currency formatting for messages.
dart pub add intl

# Persist partially filled forms across process death.
dart pub add shared_preferences
```

### Analyzer and Test Commands

```bash
# Catch missing const, dead code, and unused controllers before review.
dart analyze lib

# Run only the form tests while iterating on validation rules.
flutter test test/forms/

# Fail CI on golden drift in form layouts.
flutter test --update-goldens test/forms/form_golden_test.dart

# Run on a small screen to verify error text does not clip.
flutter run -d "Pixel 4"
```

### Measuring Form Frame Cost

```bash
# Rebuild storms on keystrokes show up here first.
flutter run --profile

# Trace rebuild counts per field in DevTools.
flutter run --profile --verbose
```

## Code Snippets

### Form Skeleton with a Typed Controller

```dart
class SignupForm extends StatefulWidget {
  const SignupForm({super.key});

  @override
  State<SignupForm> createState() => _SignupFormState();
}

class _SignupFormState extends State<SignupForm> {
  final _formKey = GlobalKey<FormState>();
  final _email = TextEditingController();
  final _password = TextEditingController();
  final _emailFocus = FocusNode();
  bool _submitting = false;

  @override
  void dispose() {
    _email.dispose();
    _password.dispose();
    _emailFocus.dispose();
    super.dispose();
  }

  Future<void> _submit() async {
    if (!_formKey.currentState!.validate()) return;
    setState(() => _submitting = true);
    try {
      await authService.signup(_email.text, _password.text);
    } finally {
      if (mounted) setState(() => _submitting = false);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Form(
      key: _formKey,
      autovalidateMode: AutovalidateMode.onUnfocus,
      child: Column(
        children: [
          TextFormField(
            controller: _email,
            focusNode: _emailFocus,
            keyboardType: TextInputType.emailAddress,
            textInputAction: TextInputAction.next,
            decoration: const InputDecoration(labelText: 'Email'),
            validator: Validators.email,
          ),
          TextFormField(
            controller: _password,
            obscureText: true,
            textInputAction: TextInputAction.done,
            onFieldSubmitted: (_) => _submit(),
            decoration: const InputDecoration(labelText: 'Password'),
            validator: Validators.password,
          ),
          FilledButton(
            onPressed: _submitting ? null : _submit,
            child: Text(_submitting ? 'Creating account...' : 'Create account'),
          ),
        ],
      ),
    );
  }
}
```

### Composable Validator Helpers

```dart
typedef FieldValidator = String? Function(String? value);

class Validators {
  static String? Function(String?) required(String label) {
    return (value) => (value == null || value.trim().isEmpty)
        ? '$label is required'
        : null;
  }

  static final email = (String? value) {
    final v = value?.trim() ?? '';
    if (v.isEmpty) return 'Email is required';
    if (!RegExp(r'^[^@\s]+@[^@\s]+\.[^@\s]+$').hasMatch(v)) {
      return 'Enter a valid email address';
    }
    return null;
  };

  static final password = (String? value) {
    final v = value ?? '';
    if (v.length < 12) return 'Use at least 12 characters';
    if (!RegExp(r'[0-9]').hasMatch(v)) return 'Include a digit';
    if (!RegExp(r'[A-Z]').hasMatch(v)) return 'Include an uppercase letter';
    return null;
  };

  /// Runs rules in order and stops at the first failure.
  static FieldValidator all(List<FieldValidator> rules) {
    return (value) {
      for (final rule in rules) {
        final error = rule(value);
        if (error != null) return error;
      }
      return null;
    };
  }
}
```

### Cross-Field Validation

```dart
// A confirmation field validates against another controller, not a constant.
TextFormField(
  controller: _confirm,
  obscureText: true,
  decoration: const InputDecoration(labelText: 'Repeat password'),
  validator: (value) {
    if (value != _password.text) return 'Passwords do not match';
    return null;
  },
);

// Re-run the dependent field when the source changes.
_password.addListener(() {
  if (_confirm.text.isNotEmpty) _formKey.currentState!.validate();
});

// Date ranges: compare against a sibling field's value.
String? validateEndDate(DateTime? start, DateTime? end) {
  if (end == null) return 'Pick an end date';
  if (start != null && end.isBefore(start)) return 'Must be after the start date';
  return null;
}
```

### Async Validation with a Stale-Response Guard

```dart
class _UsernameField extends StatefulWidget {
  const _UsernameField({super.key});

  @override
  State<_UsernameField> createState() => _UsernameFieldState();
}

class _UsernameFieldState extends State<_UsernameField> {
  Timer? _debounce;
  int _requestId = 0;
  String? _serverError;
  String _lastChecked = '';

  Future<String?> _checkAvailability(String? value) async {
    final v = value?.trim() ?? '';
    if (v.length < 3) return 'Minimum 3 characters';
    if (v == _lastChecked) return _serverError;
    return null; // slow path is handled by _probe, not the validator
  }

  void _probe(String value) {
    _debounce?.cancel();
    _debounce = Timer(const Duration(milliseconds: 400), () async {
      final id = ++_requestId;
      final taken = await api.isUsernameTaken(value);
      if (!mounted || id != _requestId) return; // stale response, drop it
      setState(() {
        _lastChecked = value;
        _serverError = taken ? 'That username is taken' : null;
      });
      _formKey.currentState!.validate();
    });
  }
}
```

Rules for async validation: never `await` inside `validator` (it must return synchronously), keep the debounce outside the field rebuild, and guard every response with a monotonic request id so out-of-order replies cannot overwrite fresh state.

### Choosing an AutovalidateMode

```text
| Mode                       | Errors appear                        | Best for                          |
|----------------------------|--------------------------------------|-----------------------------------|
| disabled                   | Only after validate() is called      | Long forms, low-friction signup   |
| onUserInteraction          | As soon as the field is edited       | Search, filters, inline settings  |
| onUnfocus                  | After the field loses focus          | Most data entry and checkout      |
| always                     | Immediately and on every rebuild     | Rare, debugging only              |
```

### Input Formatters and Masking

```dart
// Digits only, capped at six characters: OTP style.
TextFormField(
  keyboardType: TextInputType.number,
  inputFormatters: [
    FilteringTextInputFormatter.digitsOnly,
    LengthLimitingTextInputFormatter(6),
  ],
);

// Uppercase everything as it is typed.
TextFormField(
  inputFormatters: [
    FilteringTextInputFormatter.singleLineFormatter,
    TextInputFormatter.withFunction(
      (oldValue, newValue) => newValue.copyWith(text: newValue.text.toUpperCase()),
    ),
  ],
);

// Structured masks for phone numbers and card numbers.
TextFormField(
  keyboardType: TextInputType.phone,
  inputFormatters: [
    FilteringTextInputFormatter.digitsOnly,
    MaskTextInputFormatter(mask: '+62 ###-####-####', filter: {'#': RegExp(r'[0-9]')}),
  ],
);
```

Formatter order matters: filtering first, then length limits, then masks. A mask applied before the filter will accept letters that the filter later strips.

### Focus Traversal and Submit-on-Enter

```dart
// Explicit order beats widget-tree order when a layout is two-column.
FocusTraversalGroup(
  policy: OrderedTraversalPolicy(),
  child: Column(
    children: [
      FocusTraversalOrder(
        order: const NumericFocusOrder(1),
        child: TextFormField(decoration: const InputDecoration(labelText: 'Street')),
      ),
      FocusTraversalOrder(
        order: const NumericFocusOrder(2),
        child: TextFormField(decoration: const InputDecoration(labelText: 'City')),
      ),
    ],
  ),
);

// Dismiss the keyboard when the user taps outside the form.
GestureDetector(
  onTap: () => FocusManager.instance.primaryFocus?.unfocus(),
  child: const SignupForm(),
);

// Keep the focused field visible inside a scroll view.
TextFormField(
  scrollPadding: const EdgeInsets.only(bottom: 120),
  decoration: const InputDecoration(labelText: 'Notes'),
);
```

### Mapping Server Errors Back to Fields

```dart
// Shape returned by the API: {"email": "Already registered"}
Future<void> _submit() async {
  if (!_formKey.currentState!.validate()) return;
  try {
    await authService.signup(_email.text, _password.text);
  } on ValidationException catch (e) {
    setState(() {
      _serverErrors = e.fields; // Map<String, String>
    });
    _formKey.currentState!.validate();
  }
}

// Feed each mapped message back through the validator.
TextFormField(
  validator: (value) {
    final error = Validators.email(value);
    return error ?? _serverErrors['email'];
  },
);
```

Always clear `_serverErrors` on the next edit, otherwise a stale message survives a corrected value and blocks submission.

### Error Accessibility and Announcements

```dart
TextFormField(
  decoration: InputDecoration(
    labelText: 'Email',
    errorText: _errors['email'],
  ),
  validator: Validators.email,
);

// Announce once per failed submit, not per keystroke.
if (!_formKey.currentState!.validate()) {
  SemanticsService.announce(
    'Form has ${_errorCount} errors. First error: email is required.',
    Directionality.of(context),
  );
}
```

Wrap the submit button in `Semantics(hint: 'Validates all fields')` so screen-reader users know what pressing it does.

### Restoring a Partially Filled Form

```dart
class _DraftState extends State<DraftForm> with RestorationMixin {
  @override
  String? get restorationId => 'checkout_draft';

  late final _city = TextEditingController();
  final _restorableCity = RestorableStringN(null);

  @override
  void restoreState(RestorationBucket? oldBucket, bool initialRestore) {
    registerForRestoration(_restorableCity, 'city');
    _city.text = _restorableCity.value ?? '';
  }

  @override
  void dispose() {
    _restorableCity.dispose();
    _city.dispose();
    super.dispose();
  }
}
```

Restoration covers process death; it does not cover form drafts across app launches — persist those explicitly and rehydrate the controllers in `initState`.

### Testing a Validated Form

```dart
testWidgets('rejects a mismatched password confirmation', (tester) async {
  await tester.pumpWidget(const MaterialApp(home: SignupForm()));

  await tester.enterText(find.byType(TextFormField).at(0), 'dev@example.com');
  await tester.enterText(find.byType(TextFormField).at(1), 'Sup3rSecretPass');
  await tester.enterText(find.byType(TextFormField).at(2), 'Sup3rSecretPas');
  await tester.tap(find.text('Create account'));
  await tester.pumpAndSettle();

  expect(find.text('Passwords do not match'), findsOneWidget);
});

testWidgets('blocks submit while async validation is pending', (tester) async {
  await tester.pumpWidget(const MaterialApp(home: SignupForm()));
  await tester.enterText(find.byType(TextFormField).first, 'taken_name');
  await tester.pump(const Duration(milliseconds: 450));
  await tester.pumpAndSettle();

  expect(find.text('That username is taken'), findsOneWidget);
});
```

`pumpAndSettle` alone will not advance a pending `Timer`; pump past the debounce window explicitly, then settle.

### Localized Validation Messages

```dart
// lib/l10n/app_en.arb
// { "fieldRequired": "{field} is required", "invalidEmail": "Enter a valid email" }

String? localizedEmail(BuildContext context, String? value) {
  final l10n = AppLocalizations.of(context)!;
  if (value == null || value.trim().isEmpty) {
    return l10n.fieldRequired(l10n.emailLabel);
  }
  return Validators.email(value) == null ? null : l10n.invalidEmail;
}
```

Validators run outside `build`, so pass the `AppLocalizations` instance in rather than calling `of(context)` from inside the closure.
