---
title: "Cheat Sheet Komponen Blade dan Lapisan View Laravel"
description: "Referensi cepat untuk lapisan view Blade — komponen berbasis kelas dan anonim, slot, attribute bag, penggabungan class, stack, fragment, view composer, directive kustom, dan perintah artisan yang mengelola view terkompilasi."
category: "backend"
technology: "laravel"
difficulty: "advanced"
type: "cheatsheet"
locale: "id"
---

# Cheat Sheet Komponen Blade dan Lapisan View Laravel

## Tabel Referensi Cepat

| Aksi | Perintah / Kode | Deskripsi |
|------|-----------------|-----------|
| Membuat komponen | `php artisan make:component Alert` | Membuat kelas di `app/View/Components` dan template di `resources/views/components` |
| Komponen inline | `php artisan make:component Badge --inline` | Markup ditulis di `render()`, tanpa file view terpisah |
| Komponen bersarang | `<x-ui.button />` | Mengarah ke `resources/views/components/ui/button.blade.php` |
| Komponen dinamis | `<x-dynamic-component :component="$name" />` | Memilih komponen saat runtime dari sebuah string |
| Mendeklarasikan prop | `@props(['type' => 'info'])` | Mengeluarkan atribut dari bag dan menjadikannya variabel dengan nilai default |
| Mewarisi prop induk | `@aware(['padding' => 'p-6'])` | Membaca prop yang dideklarasikan komponen induk |
| Menggabung class | `$attributes->merge(['class' => 'alert'])` | Menyatukan class Anda dengan class pemanggil tanpa duplikasi |
| Class bersyarat | `@class(['p-4', 'font-bold' => $isActive])` | Menghasilkan atribut `class` dari array |
| Slot default | `{{ $slot }}` | Isi komponen yang sudah dirender |
| Slot bernama | `<x-slot:title>Invoice</x-slot:title>` | Tersedia di dalam komponen sebagai `$title` |
| Memeriksa slot kosong | `$slot->isEmpty()` | Bernilai benar bila pemanggil tidak mengisi slot tersebut |
| Push skrip | `@push('scripts') ... @endpush` | Menambahkan ke stack bernama yang didefinisikan layout |
| Push sekali | `@pushOnce('scripts') ... @endPushOnce` | Merender blok hanya saat pertama kali ditemui |
| Merender stack | `@stack('scripts')` | Mencetak semua yang di-push ke stack tersebut |
| Fragment | `@fragment('user-list') ... @endfragment` | Menandai area yang bisa dikembalikan sendiri oleh request |
| View composer | `View::composer('layouts.partials.nav', NavComposer::class)` | Mengikat data setiap kali template dirender |
| Data view global | `View::share('siteName', config('app.name'))` | Tersedia di semua view dan komponen |
| Directive kustom | `Blade::directive('datetime', fn ($expr) => ...)` | Mendaftarkan sintaks template baru |
| Kondisional kustom | `Blade::if('admin', fn () => ...)` | Mendaftarkan blok berpasangan `@admin` / `@endadmin` |
| Impor kelas | `@use('App\Models\Order')` | Memendekkan nama kelas lengkap di dalam template |
| Kompilasi template | `php artisan view:cache` | Mengompilasi semua file Blade untuk produksi |
| Hapus hasil kompilasi | `php artisan view:clear` | Mengosongkan direktori view terkompilasi |

## Perintah Umum

### Membuat Komponen

```bash
# Komponen berbasis kelas: satu kelas PHP plus satu template
php artisan make:component Alert

# Komponen inline: template berada di render()
php artisan make:component Badge --inline

# Memakai ulang template yang sudah ada
php artisan make:component Alert --view=components/alert

# Membuat kelas beserta test-nya sekaligus
php artisan make:component Alert --test

# Komponen di subdirektori, dirender sebagai <x-ui.button>
php artisan make:component Ui/Button
```

### Siklus Hidup View Terkompilasi

```bash
# Kompilasi semua template (langkah deploy, juga bagian dari optimize)
php artisan view:cache

# Hapus template terkompilasi saat deploy menyajikan markup lama
php artisan view:clear

# Lihat hasil kompilasi deploy terakhir
ls storage/framework/views | head

# Cache config, route, view, dan event dalam satu langkah
php artisan optimize

# Batalkan semuanya sebelum rolling restart
php artisan optimize:clear
```

### Merender Komponen dari CLI

```bash
# Render komponen dengan data contoh lalu periksa HTML-nya
php artisan tinker --execute="echo view('components.alert', ['type' => 'warning'])->render();"

# Daftar key data yang diterima view hasil composer
php artisan tinker --execute="dump(array_keys(view('dashboard')->getData()));"
```

## Potongan Kode

### Komponen Berbasis Kelas dengan Prop dan Method Pembantu

```php
<?php

namespace App\View\Components;

use Illuminate\View\Component;
use Illuminate\View\View;

class Alert extends Component
{
    public function __construct(
        public string $type = 'info',
        public bool $dismissible = false,
    ) {}

    // Method publik bisa dipanggil dari template sebagai $this->icon()
    public function icon(): string
    {
        return match ($this->type) {
            'warning' => 'exclamation-triangle',
            'danger' => 'x-circle',
            default => 'information-circle',
        };
    }

    public function render(): View
    {
        return view('components.alert');
    }
}
```

```blade
{{-- resources/views/components/alert.blade.php --}}

<div {{ $attributes->merge(['class' => 'alert alert-'.$type]) }} role="alert">
    <span class="icon">{{ $this->icon() }}</span>

    {{ $slot }}

    @if ($dismissible)
        <button type="button" aria-label="Tutup">&times;</button>
    @endif
</div>
```

### Komponen Anonim dengan Prop dan @aware

```blade
{{-- resources/views/components/ui/card.blade.php --}}
@props(['title' => null, 'padding' => 'p-6'])

<div {{ $attributes->merge(['class' => 'rounded-lg bg-white shadow']) }}>
    @if ($title)
        <h2 class="border-b px-6 py-4 font-semibold">{{ $title }}</h2>
    @endif

    <div class="{{ $padding }}">
        {{ $slot }}
    </div>
</div>
```

```blade
{{-- resources/views/components/ui/card-body.blade.php --}}
@aware(['padding' => 'p-6'])

<div class="{{ $padding }}">{{ $slot }}</div>
```

### Slot, Slot Bernama, dan Pemeriksaan Slot Kosong

```blade
<x-modal name="confirm-delete">
    <x-slot:title>Hapus proyek</x-slot:title>
    <x-slot:footer>
        <button type="button">Batal</button>
    </x-slot:footer>

    Tindakan ini tidak dapat dibatalkan.
</x-modal>
```

```blade
{{-- resources/views/components/modal.blade.php --}}
@props(['name'])

<div {{ $attributes->merge(['class' => 'fixed inset-0 bg-black/50']) }}>
    <div class="panel">
        <h2>{{ $title ?? $name }}</h2>

        {{ $slot }}

        @if ($footer->isEmpty())
            <footer>Tidak ada aksi</footer>
        @else
            {{ $footer }}
        @endif
    </div>
</div>
```

### Manipulasi Attribute Bag

```blade
{{-- $attributes adalah sebuah ComponentAttributeBag --}}
<input
    {{-- tambahkan class secara bersyarat, lalu default, lalu buang atribut internal --}}
    {{
        $attributes
            ->class(['is-invalid' => $errors->has($name)])
            ->merge(['data-component' => 'field'])
            ->except(['name', 'wire:model'])
    }}
>
```

```blade
{{-- Hanya teruskan atribut yang memang dimiliki wrapper --}}
<a {{ $attributes->only(['href', 'target', 'rel'])->class(['btn', 'btn-primary']) }}>
    {{ $slot }}
</a>
```

### Directive Atribut Bersyarat

```blade
<input type="checkbox" name="terms" value="1" @checked(old('terms')) @disabled($readonly)>

<select name="country">
    @foreach ($countries as $code => $label)
        <option value="{{ $code }}" @selected(old('country') === $code)>{{ $label }}</option>
    @endforeach
</select>

<textarea name="bio" @readonly($locked) @required>{{ old('bio', $user->bio) }}</textarea>
```

### Stack, @once, dan @pushOnce

```blade
{{-- resources/views/layouts/app.blade.php --}}
<head>
    @stack('head')
</head>
<body>
    @yield('content')
    @stack('scripts')
</body>
```

```blade
{{-- Di-push dari halaman, partial, atau komponen --}}
@push('scripts')
    <script src="{{ asset('js/charts.js') }}" defer></script>
@endpush

{{-- Hanya dirender untuk komponen pertama jenis ini di halaman --}}
@pushOnce('scripts')
    <script src="{{ asset('js/datepicker.js') }}" defer></script>
@endPushOnce
```

### Fragment untuk Render Sebagian

```blade
{{-- resources/views/users/index.blade.php --}}
@fragment('user-list')
    <ul id="user-list">
        @foreach ($users as $user)
            <li>{{ $user->name }}</li>
        @endforeach
    </ul>
@endfragment
```

```php
// Kembalikan hanya fragment tersebut agar request polling tetap ringan
public function index(): \Illuminate\View\View
{
    return view('users.index', ['users' => User::latest()->paginate(20)])
        ->fragment(request('fragment', 'user-list'));
}
```

### View Composer dan Data Bersama

```php
// app/Providers/AppServiceProvider.php

use Illuminate\Support\Facades\View;

public function boot(): void
{
    // Composer berbasis kelas untuk satu template
    View::composer('layouts.partials.nav', NavigationComposer::class);

    // Composer closure untuk semua view di satu direktori
    View::composer('reports.*', function ($view) {
        $view->with('currency', config('app.currency'));
    });

    // Tersedia di semua view dan template komponen
    View::share('siteName', config('app.name'));
}
```

```php
// app/View/Composers/NavigationComposer.php

namespace App\View\Composers;

use App\Models\Notification;
use Illuminate\View\View;

class NavigationComposer
{
    public function compose(View $view): void
    {
        $view->with('unread', Notification::whereNull('read_at')->count());
    }
}
```

### Directive dan Kondisional Kustom

```php
// app/Providers/AppServiceProvider.php

use Illuminate\Support\Facades\Blade;

Blade::directive('datetime', function (string $expression) {
    return "<?php echo ($expression)->format('M j, Y g:i a'); ?>";
});

Blade::if('admin', fn () => auth()->user()?->isAdmin() ?? false);
```

```blade
@datetime($invoice->issued_at)

@admin
    <a href="{{ route('admin.dashboard') }}">Admin</a>
@endadmin
```

### Impor Kelas dan Output Aman

```blade
{{-- @use memendekkan nama kelas lengkap untuk seluruh template --}}
@use('App\Models\Order')

@foreach (Order::query()->latest()->take(5)->get() as $order)
    <li>{{ $order->number }}</li>
@endforeach
```

```blade
{{ $user->name }}       {{-- di-escape dengan e(); default untuk semua output --}}
{!! $post->html !!}     {{-- output mentah: hanya untuk HTML yang Anda sanitasi sendiri --}}
@js($payload)           {{-- di-encode JSON, aman di dalam tag script --}}
```

### Aturan Escaping

- `{{ }}` melewati `e()`; jangan pernah melewatinya untuk string dari pengguna.
- `{!! !!}` hanya untuk markup tepercaya yang sudah disanitasi — di sinilah XSS bisa masuk.
- Atribut komponen yang dicetak lewat `{{ $attributes }}` juga di-escape; kirim HTML kaya
  lewat slot atau prop, bukan lewat atribut.
