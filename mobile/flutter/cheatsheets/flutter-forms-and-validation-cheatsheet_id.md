---
title: "Cheatsheet Form dan Validasi Flutter"
description: "Referensi cepat untuk membangun form Flutter tingkat produksi — API Form dan FormState, validator per field dan antar-field, validasi async dengan penjaga respons basi, input formatter dan masking, traversal fokus, pemetaan error server, serta widget test."
category: "mobile"
technology: "flutter"
difficulty: "advanced"
type: "cheatsheet"
locale: "id"
---

# Cheatsheet Form dan Validasi Flutter

## Tabel Referensi Cepat

| Tugas | Kode / API | Deskripsi |
|-------|------------|-----------|
| Membuat pengendali form | `final _formKey = GlobalKey<FormState>();` | Memegang `FormState` yang dipakai untuk memvalidasi, menyimpan, dan mereset seluruh field |
| Membungkus field dalam form | `Form(key: _formKey, child: ...)` | Mengelompokkan field agar satu pemanggilan memvalidasi seluruh subtree |
| Memvalidasi semua field | `_formKey.currentState!.validate()` | Menjalankan setiap `validator` dan mengembalikan `true` hanya jika semua lolos |
| Memvalidasi satu field lebih awal | `_formKey.currentState!.validateGranularly()` | Flutter 3.22+ — memvalidasi satu field tanpa menyentuh field lain |
| Menyimpan nilai | `_formKey.currentState!.save()` | Memanggil callback `onSaved` pada setiap field |
| Mereset ke nilai awal | `_formKey.currentState!.reset()` | Menghapus error dan mengembalikan `initialValue` setiap controller |
| Mengatur kapan error muncul | `autovalidateMode: AutovalidateMode.onUserInteraction` | Default `disabled`; `onUnfocus` adalah opsi paling tidak berisik |
| Menjangkau form induk | `Form.of(context).validate()` | Memvalidasi dari widget bersarang tanpa mengoper key |
| Validator field | `validator: (value) { ... }` | Kembalikan `null` saat valid, `String` pesan saat tidak valid |
| Mengelompokkan label dan field | `TextFormField(decoration: InputDecoration(labelText: 'Email'))` | `TextFormField` meneruskan `errorText` ke decoration secara otomatis |
| Membatasi karakter | `inputFormatters: [FilteringTextInputFormatter.digitsOnly]` | Memblokir input saat diketik; berjalan sebelum validator |
| Membatasi panjang | `LengthLimitingTextInputFormatter(9)` | Memotong paste dan ketikan di lapisan formatter |
| Memberi mask input terstruktur | `MaskTextInputFormatter(mask: '###-###')` | Masking dari package untuk nomor telepon, dokumen, dan kartu |
| Mengatur keyboard dan aksi | `keyboardType: TextInputType.number`, `textInputAction: TextInputAction.next` | Menentukan petunjuk keyboard dan label tombol enter |
| Mengambil focus node berikutnya | `FocusScope.of(context).nextFocus()` | Memindahkan fokus tanpa mengunci urutan node |
| Membaca field yang fokus | `FocusManager.instance.primaryFocus` | Berguna untuk scroll-ke-error dan hook analitik |
| Menampilkan error dari server | `TextFormField(forceErrorText: 'Taken')` | Menampilkan error sisi server tanpa menjalankan validator |
| Mengumumkan error | `SemanticsService.announce(message, TextDirection.ltr)` | Pembaca layar mendengar kegagalan validasi saat submit |

## Perintah Umum

### Dependensi untuk Validasi dan Masking

```bash
# Input termask seperti nomor telepon, NPWP, dan nomor kartu.
dart pub add mask_text_input_formatter

# Pembangun aturan yang bisa dipakai ulang alih-alih closure panjang.
dart pub add reactive_forms

# Format angka, tanggal, dan mata uang sesuai locale untuk pesan.
dart pub add intl

# Menyimpan form yang terisi sebagian saat proses aplikasi mati.
dart pub add shared_preferences
```

### Perintah Analyzer dan Test

```bash
# Menangkap const yang hilang, kode mati, dan controller tak terpakai sebelum review.
dart analyze lib

# Menjalankan hanya test form selama iterasi aturan validasi.
flutter test test/forms/

# Menggagalkan CI saat layout form bergeser di golden test.
flutter test --update-goldens test/forms/form_golden_test.dart

# Menjalankan di layar kecil untuk memastikan teks error tidak terpotong.
flutter run -d "Pixel 4"
```

### Mengukur Biaya Frame pada Form

```bash
# Badai rebuild saat mengetik paling dulu terlihat di sini.
flutter run --profile

# Melacak jumlah rebuild per field di DevTools.
flutter run --profile --verbose
```

## Potongan Kode

### Kerangka Form dengan Controller Bertipe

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
            child: Text(_submitting ? 'Membuat akun...' : 'Buat akun'),
          ),
        ],
      ),
    );
  }
}
```

### Helper Validator yang Bisa Dikomposisi

```dart
typedef FieldValidator = String? Function(String? value);

class Validators {
  static String? Function(String?) required(String label) {
    return (value) => (value == null || value.trim().isEmpty)
        ? '$label wajib diisi'
        : null;
  }

  static final email = (String? value) {
    final v = value?.trim() ?? '';
    if (v.isEmpty) return 'Email wajib diisi';
    if (!RegExp(r'^[^@\s]+@[^@\s]+\.[^@\s]+$').hasMatch(v)) {
      return 'Masukkan alamat email yang valid';
    }
    return null;
  };

  static final password = (String? value) {
    final v = value ?? '';
    if (v.length < 12) return 'Gunakan minimal 12 karakter';
    if (!RegExp(r'[0-9]').hasMatch(v)) return 'Sertakan satu angka';
    if (!RegExp(r'[A-Z]').hasMatch(v)) return 'Sertakan satu huruf besar';
    return null;
  };

  /// Menjalankan aturan berurutan dan berhenti pada kegagalan pertama.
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

### Validasi Antar-Field

```dart
// Field konfirmasi divalidasi terhadap controller lain, bukan konstanta.
TextFormField(
  controller: _confirm,
  obscureText: true,
  decoration: const InputDecoration(labelText: 'Ulangi password'),
  validator: (value) {
    if (value != _password.text) return 'Password tidak sama';
    return null;
  },
);

// Jalankan ulang field terkait ketika sumbernya berubah.
_password.addListener(() {
  if (_confirm.text.isNotEmpty) _formKey.currentState!.validate();
});

// Rentang tanggal: bandingkan dengan nilai field sebelah.
String? validateEndDate(DateTime? start, DateTime? end) {
  if (end == null) return 'Pilih tanggal selesai';
  if (start != null && end.isBefore(start)) return 'Harus setelah tanggal mulai';
  return null;
}
```

### Validasi Async dengan Penjaga Respons Basi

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
    if (v.length < 3) return 'Minimal 3 karakter';
    if (v == _lastChecked) return _serverError;
    return null; // jalur lambat ditangani _probe, bukan validator
  }

  void _probe(String value) {
    _debounce?.cancel();
    _debounce = Timer(const Duration(milliseconds: 400), () async {
      final id = ++_requestId;
      final taken = await api.isUsernameTaken(value);
      if (!mounted || id != _requestId) return; // respons basi, dibuang
      setState(() {
        _lastChecked = value;
        _serverError = taken ? 'Username sudah dipakai' : null;
      });
      _formKey.currentState!.validate();
    });
  }
}
```

Aturan validasi async: jangan pernah `await` di dalam `validator` (harus kembali secara sinkron), letakkan debounce di luar rebuild field, dan lindungi setiap respons dengan id permintaan monoton agar balasan yang datang tidak berurutan tidak menimpa state terbaru.

### Memilih AutovalidateMode

```text
| Mode                       | Error muncul                         | Cocok untuk                       |
|----------------------------|--------------------------------------|-----------------------------------|
| disabled                   | Hanya setelah validate() dipanggil   | Form panjang, signup minim gesekan |
| onUserInteraction          | Begitu field diedit                  | Pencarian, filter, pengaturan     |
| onUnfocus                  | Setelah field kehilangan fokus       | Sebagian besar input data dan checkout |
| always                     | Langsung dan pada setiap rebuild     | Jarang, hanya untuk debugging     |
```

### Input Formatter dan Masking

```dart
// Hanya angka, maksimal enam karakter: gaya OTP.
TextFormField(
  keyboardType: TextInputType.number,
  inputFormatters: [
    FilteringTextInputFormatter.digitsOnly,
    LengthLimitingTextInputFormatter(6),
  ],
);

// Huruf besar otomatis saat diketik.
TextFormField(
  inputFormatters: [
    FilteringTextInputFormatter.singleLineFormatter,
    TextInputFormatter.withFunction(
      (oldValue, newValue) => newValue.copyWith(text: newValue.text.toUpperCase()),
    ),
  ],
);

// Mask terstruktur untuk nomor telepon dan nomor kartu.
TextFormField(
  keyboardType: TextInputType.phone,
  inputFormatters: [
    FilteringTextInputFormatter.digitsOnly,
    MaskTextInputFormatter(mask: '+62 ###-####-####', filter: {'#': RegExp(r'[0-9]')}),
  ],
);
```

Urutan formatter penting: filter dulu, lalu batas panjang, baru mask. Mask yang dipasang sebelum filter akan menerima huruf yang kemudian dibuang filter.

### Traversal Fokus dan Submit via Enter

```dart
// Urutan eksplisit mengalahkan urutan pohon widget pada layout dua kolom.
FocusTraversalGroup(
  policy: OrderedTraversalPolicy(),
  child: Column(
    children: [
      FocusTraversalOrder(
        order: const NumericFocusOrder(1),
        child: TextFormField(decoration: const InputDecoration(labelText: 'Jalan')),
      ),
      FocusTraversalOrder(
        order: const NumericFocusOrder(2),
        child: TextFormField(decoration: const InputDecoration(labelText: 'Kota')),
      ),
    ],
  ),
);

// Sembunyikan keyboard saat pengguna mengetuk di luar form.
GestureDetector(
  onTap: () => FocusManager.instance.primaryFocus?.unfocus(),
  child: const SignupForm(),
);

// Jaga field yang fokus tetap terlihat di dalam scroll view.
TextFormField(
  scrollPadding: const EdgeInsets.only(bottom: 120),
  decoration: const InputDecoration(labelText: 'Catatan'),
);
```

### Memetakan Error Server Kembali ke Field

```dart
// Bentuk respons API: {"email": "Sudah terdaftar"}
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

// Teruskan setiap pesan yang dipetakan lewat validator.
TextFormField(
  validator: (value) {
    final error = Validators.email(value);
    return error ?? _serverErrors['email'];
  },
);
```

Selalu bersihkan `_serverErrors` pada edit berikutnya, jika tidak pesan basi bertahan pada nilai yang sudah diperbaiki dan memblokir submit.

### Aksesibilitas Error dan Pengumuman

```dart
TextFormField(
  decoration: InputDecoration(
    labelText: 'Email',
    errorText: _errors['email'],
  ),
  validator: Validators.email,
);

// Umumkan sekali per submit gagal, bukan per ketikan.
if (!_formKey.currentState!.validate()) {
  SemanticsService.announce(
    'Form memiliki ${_errorCount} error. Error pertama: email wajib diisi.',
    Directionality.of(context),
  );
}
```

Bungkus tombol submit dengan `Semantics(hint: 'Memvalidasi semua field')` agar pengguna pembaca layar tahu efek tombol tersebut.

### Memulihkan Form yang Terisi Sebagian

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

Restorasi menangani proses mati; ia tidak menangani draf form antar peluncuran aplikasi — simpan draf itu secara eksplisit dan isi ulang controller di `initState`.

### Menguji Form yang Divalidasi

```dart
testWidgets('menolak konfirmasi password yang berbeda', (tester) async {
  await tester.pumpWidget(const MaterialApp(home: SignupForm()));

  await tester.enterText(find.byType(TextFormField).at(0), 'dev@example.com');
  await tester.enterText(find.byType(TextFormField).at(1), 'Sup3rSecretPass');
  await tester.enterText(find.byType(TextFormField).at(2), 'Sup3rSecretPas');
  await tester.tap(find.text('Buat akun'));
  await tester.pumpAndSettle();

  expect(find.text('Password tidak sama'), findsOneWidget);
});

testWidgets('memblokir submit selama validasi async berjalan', (tester) async {
  await tester.pumpWidget(const MaterialApp(home: SignupForm()));
  await tester.enterText(find.byType(TextFormField).first, 'nama_terpakai');
  await tester.pump(const Duration(milliseconds: 450));
  await tester.pumpAndSettle();

  expect(find.text('Username sudah dipakai'), findsOneWidget);
});
```

`pumpAndSettle` saja tidak akan memajukan `Timer` yang tertunda; pump melewati jendela debounce secara eksplisit, lalu settle.

### Pesan Validasi Terlokalisasi

```dart
// lib/l10n/app_id.arb
// { "fieldRequired": "{field} wajib diisi", "invalidEmail": "Masukkan email yang valid" }

String? localizedEmail(BuildContext context, String? value) {
  final l10n = AppLocalizations.of(context)!;
  if (value == null || value.trim().isEmpty) {
    return l10n.fieldRequired(l10n.emailLabel);
  }
  return Validators.email(value) == null ? null : l10n.invalidEmail;
}
```

Validator berjalan di luar `build`, jadi oper instance `AppLocalizations` ke dalamnya alih-alih memanggil `of(context)` dari dalam closure.
