---
title: "Laravel Blade Components and View Layer Cheatsheet"
description: "Quick reference for the Blade view layer — class and anonymous components, slots, attribute bags, class merging, stacks, fragments, view composers, custom directives, and the artisan commands that manage compiled views."
category: "backend"
technology: "laravel"
difficulty: "advanced"
type: "cheatsheet"
locale: "en"
---

# Laravel Blade Components and View Layer Cheatsheet

## Quick Reference Table

| Action | Command / Code | Description |
|--------|----------------|-------------|
| Scaffold a component | `php artisan make:component Alert` | Creates the class in `app/View/Components` and the template in `resources/views/components` |
| Inline component | `php artisan make:component Badge --inline` | Markup lives in `render()`, no separate view file |
| Nested component | `<x-ui.button />` | Resolves `resources/views/components/ui/button.blade.php` |
| Dynamic component | `<x-dynamic-component :component="$name" />` | Chooses the component at runtime from a string |
| Declare props | `@props(['type' => 'info'])` | Takes attributes out of the bag and exposes them as variables with defaults |
| Inherit ancestor props | `@aware(['padding' => 'p-6'])` | Reads a prop declared on a parent component |
| Merge classes | `$attributes->merge(['class' => 'alert'])` | Combines your classes with the caller's without duplicates |
| Conditional classes | `@class(['p-4', 'font-bold' => $isActive])` | Emits the `class` attribute from an array |
| Default slot | `{{ $slot }}` | The component's body content, already rendered |
| Named slot | `<x-slot:title>Invoices</x-slot:title>` | Exposed inside the component as `$title` |
| Check an empty slot | `$slot->isEmpty()` | True when the caller supplied nothing for that slot |
| Push scripts | `@push('scripts') ... @endpush` | Appends to a named stack defined by the layout |
| Push once | `@pushOnce('scripts') ... @endPushOnce` | Renders the block only the first time it is reached |
| Render a stack | `@stack('scripts')` | Prints everything pushed to that stack |
| Fragment | `@fragment('user-list') ... @endfragment` | Marks a region a request can return on its own |
| View composer | `View::composer('layouts.partials.nav', NavComposer::class)` | Binds data every time a template renders |
| Global view data | `View::share('siteName', config('app.name'))` | Available in every view and component |
| Custom directive | `Blade::directive('datetime', fn ($expr) => ...)` | Registers new template syntax |
| Custom conditional | `Blade::if('admin', fn () => ...)` | Registers a paired `@admin` / `@endadmin` block |
| Import a class | `@use('App\Models\Order')` | Shortens a fully-qualified name inside the template |
| Compile templates | `php artisan view:cache` | Precompiles every Blade file for production |
| Drop compiled files | `php artisan view:clear` | Empties the compiled view directory |

## Common Commands

### Scaffolding Components

```bash
# Class-based component: PHP class plus one template
php artisan make:component Alert

# Inline component: the template lives in render()
php artisan make:component Badge --inline

# Reuse an existing template instead of the generated one
php artisan make:component Alert --view=components/alert

# Generate the class together with its test
php artisan make:component Alert --test

# Subdirectory component, rendered as <x-ui.button>
php artisan make:component Ui/Button
```

### Compiled View Lifecycle

```bash
# Precompile every template (deploy step, also included in optimize)
php artisan view:cache

# Remove compiled templates when a deploy served stale markup
php artisan view:clear

# See what the last deploy compiled
ls storage/framework/views | head

# Cache config, routes, views, and events in one pass
php artisan optimize

# Undo everything before a rolling restart
php artisan optimize:clear
```

### Rendering a Component From the CLI

```bash
# Render a component with sample data and inspect the HTML
php artisan tinker --execute="echo view('components.alert', ['type' => 'warning'])->render();"

# List the data keys a composed view receives
php artisan tinker --execute="dump(array_keys(view('dashboard')->getData()));"
```

## Code Snippets

### Class-Based Component With Props and Helper Methods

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

    // Public methods are callable from the template as $this->icon()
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
        <button type="button" aria-label="Close">&times;</button>
    @endif
</div>
```

### Anonymous Component With Props and @aware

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

### Slots, Named Slots and Empty Checks

```blade
<x-modal name="confirm-delete">
    <x-slot:title>Delete project</x-slot:title>
    <x-slot:footer>
        <button type="button">Cancel</button>
    </x-slot:footer>

    This action cannot be undone.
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
            <footer>No actions</footer>
        @else
            {{ $footer }}
        @endif
    </div>
</div>
```

### Attribute Bag Manipulation

```blade
{{-- $attributes is a ComponentAttributeBag --}}
<input
    {{-- add classes conditionally, then append defaults, then drop internals --}}
    {{
        $attributes
            ->class(['is-invalid' => $errors->has($name)])
            ->merge(['data-component' => 'field'])
            ->except(['name', 'wire:model'])
    }}
>
```

```blade
{{-- Only forward the attributes a wrapper should own --}}
<a {{ $attributes->only(['href', 'target', 'rel'])->class(['btn', 'btn-primary']) }}>
    {{ $slot }}
</a>
```

### Conditional Attribute Directives

```blade
<input type="checkbox" name="terms" value="1" @checked(old('terms')) @disabled($readonly)>

<select name="country">
    @foreach ($countries as $code => $label)
        <option value="{{ $code }}" @selected(old('country') === $code)>{{ $label }}</option>
    @endforeach
</select>

<textarea name="bio" @readonly($locked) @required>{{ old('bio', $user->bio) }}</textarea>
```

### Stacks, @once and @pushOnce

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
{{-- Pushed from a page, partial, or component --}}
@push('scripts')
    <script src="{{ asset('js/charts.js') }}" defer></script>
@endpush

{{-- Only rendered for the first component of this kind on the page --}}
@pushOnce('scripts')
    <script src="{{ asset('js/datepicker.js') }}" defer></script>
@endPushOnce
```

### Fragments for Partial Renders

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
// Return only that fragment so a polling request stays small
public function index(): \Illuminate\View\View
{
    return view('users.index', ['users' => User::latest()->paginate(20)])
        ->fragment(request('fragment', 'user-list'));
}
```

### View Composers and Shared Data

```php
// app/Providers/AppServiceProvider.php

use Illuminate\Support\Facades\View;

public function boot(): void
{
    // Class-based composer for one template
    View::composer('layouts.partials.nav', NavigationComposer::class);

    // Closure composer for every view in a directory
    View::composer('reports.*', function ($view) {
        $view->with('currency', config('app.currency'));
    });

    // Available in every view and component template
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

### Custom Directives and Conditionals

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

### Class Imports and Safe Output

```blade
{{-- @use shortens a fully-qualified class name for the whole template --}}
@use('App\Models\Order')

@foreach (Order::query()->latest()->take(5)->get() as $order)
    <li>{{ $order->number }}</li>
@endforeach
```

```blade
{{ $user->name }}       {{-- escaped with e(); the default for all output --}}
{!! $post->html !!}     {{-- raw output: only for HTML you sanitized yourself --}}
@js($payload)           {{-- JSON-encoded, safe to drop inside a script tag --}}
```

### Escaping Rules

- `{{ }}` runs through `e()`; never bypass it for user-controlled strings.
- `{!! !!}` is for trusted, sanitized markup only — treat it as the one place XSS enters.
- Component attributes printed through `{{ $attributes }}` are escaped too; pass rich HTML
  through slots or props, not through attributes.
