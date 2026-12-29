---
title: "Kotlin Android Adaptive Layouts and Multi-Form-Factor Guide"
description: "A production guide to adaptive Android layouts in Kotlin and Jetpack Compose — window size classes, canonical layouts, NavigationSuiteScaffold, list-detail panes, foldable posture, inset handling, and breakpoint testing."
category: "mobile"
technology: "kotlin"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# Kotlin Android Adaptive Layouts and Multi-Form-Factor Guide

## Introduction

A layout that looks perfect on a 6.1-inch phone is a stretched phone layout on a tablet, a letterboxed strip on a foldable's inner screen, and a one-column list with 2000dp of empty whitespace in a desktop window. Android stopped being a phone-only platform years ago: the same APK runs on phones, book-style foldables, clamshell foldables, tablets, Chromebooks, Samsung DeX desktops, Android Automotive displays, and in freeform multi-window mode where the user drags your app window to any width they like.

This is not a cosmetic problem. A layout that assumes a single wide column makes content unreadable at 1000dp, a hardcoded `bottomBar` puts navigation on the opposite edge from where a tablet user's thumb expects it, and a screen that stores state in a composable instead of a ViewModel loses everything the moment a foldable is unfolded. The system will also letterbox your app (a pleasant-sounding word for "draw black bars around a phone UI") if it refuses to resize.

The mental model that fixes all of this is to stop thinking in device categories and start thinking in **window size**. Your app does not know whether it is running on a "tablet"; it knows how wide and tall its window currently is, and that window changes during the session — rotation, unfolding, entering split-screen, dragging a desktop window edge. Adaptive design is the practice of writing layout decisions as a function of that measured window.

```text
┌────────────────────────────────────────────────────────────────┐
│  Window width class        Layout consequences                 │
├────────────────────────────────────────────────────────────────┤
│  compact   (< 600dp)   →  bottom NavigationBar, 1 pane         │
│  medium    (600–839dp) →  NavigationRail, optional 2nd pane    │
│  expanded  (≥ 840dp)   →  NavigationDrawer, list + detail      │
└────────────────────────────────────────────────────────────────┘
```

Jetpack Compose makes adaptive layouts tractable because layout is already a pure function of state: when the window resizes, the composition re-measures and you only have to decide what to render for the new size. This guide covers the decisions that matter in production — where to read the window size from, which canonical layouts to adopt instead of inventing, how to swap navigation shells without rebuilding screens, how to observe foldable hinge posture, how to keep state across configuration changes, and how to test every breakpoint in CI rather than trusting a single emulator.

## Best Practices

### 1. Design Against Window Size Classes, Not Device Categories

Device-type checks (`isTablet()`, `smallestWidthDp >= 600`, "if it's a foldable") age badly and break the moment a new form factor appears. Window size classes — `compact`, `medium`, `expanded` on width, and the same three on height — are the stable vocabulary. They are derived from the window's measured dp, not from the hardware, so a phone in split-screen correctly reports `compact` and a tablet in landscape correctly reports `expanded`.

Use the width class for navigation and pane decisions, the height class for how much vertical content is visible (a landscape phone has an `expanded` width and a `compact` height — a case that breaks any layout that assumed "wide means lots of room"). Two APIs are in active use: `androidx.compose.material3.windowsizeclass.calculateWindowSizeClass(activity)` (stable, Material 3) and `currentWindowAdaptiveInfo().windowSizeClass` from `androidx.compose.material3.adaptive:adaptive`, which returns the newer `androidx.window.core.layout.WindowSizeClass` with helpers like `isWidthAtLeastBreakpoint(840)`. Pick one for the whole app; do not mix both idioms in the same screen graph.

Avoid magic numbers scattered across composables. Centralize breakpoints behind a small mapping (`WidthSizeClass → layout policy`) so a future `extraLarge` class or a product-specific 1200dp breakpoint is a one-file change.

### 2. Treat Every Configuration Change as a Resize, Not a Rotation

Rotation is one cause of a configuration change; unfolding a foldable, resizing a desktop window, entering split-screen, changing font scale, switching dark mode, and moving the window to an external monitor are others. Code written as "if orientation == landscape" is wrong on foldables that unfold into an undisputed landscape while the activity never rotates, and wrong in freeform windows where orientation never changes at all.

The correct framing: the configuration changed, therefore the window changed shape, therefore recompute the measurement-derived decisions and re-render. In Compose that means reading the size class from a state holder that the system updates, and letting layout be a pure function of it. Never cache a size decision in a `remember {}` block that survives recomposition without a key, and never store a size class or pixel measurement in a ViewModel — it belongs to the configuration, not to the business state.

### 3. Reach for Canonical Layouts Before Custom Ones

Android's canonical layouts — **list-detail**, **supporting pane**, and **feed** — cover the vast majority of screens. List-detail is a list next to the selected item's content; supporting pane keeps a primary task visible while a secondary context panel (comments, details, filters) sits beside it; feed is a grid or column of cards that can be rearranged. Users already expect these patterns, and the Material 3 adaptive libraries implement them with correct pane sizing, back handling, and pane expansion.

A custom "two columns when wide" layout is easy to write and expensive to live with: it usually misses predictive back from the detail pane, animation between pane states, and accessibility focus order. Start with `ListDetailPaneScaffold` or `SupportingPaneScaffold` and only write a bespoke layout when the canonical one provably cannot express the screen.

### 4. Keep UI State in ViewModels So Resizing Is Free

The cheapest adaptive-layout bug to hit is state loss. A foldable is unfolded → the activity is recreated → the scroll position, the selected tab, and half-typed form input vanish. The fix is not `android:configChanges`; it is the standard state model: user-visible state in a `ViewModel` (survives configuration change), transient view state in `rememberSaveable` (survives recreation), and only genuinely disposable animation state in plain `remember`.

`rememberSaveable` matters for things like the scroll index or a partially filled input, and `SavedStateHandle` in the ViewModel covers process death. Compose's `LazyListState` ships with a `Saver`, so `rememberSaveable { LazyListState() }` keeps the scroll position across rotation for free. If a screen explodes when the user unfolds the device, this is almost always the missing piece.

### 5. Swap the Navigation Shell with NavigationSuiteScaffold

`NavigationSuiteScaffold` is the single highest-value composable in an adaptive migration. It reads the window size class and renders a bottom `NavigationBar` on compact, a `NavigationRail` on medium, and a permanent `NavigationDrawer` on expanded — from one list of destination items, with no branching in your screen code and no per-size layout duplication.

The critical requirement is that the *destination* list is defined once, from a sealed class or enum with icons and label resources, and that the shell above it does not recreate the NavHost when the shell type changes. Destination state lives in the `NavController` (or your navigation state holder), which is remembered above the shell, so resizing while navigating keeps the user exactly where they were.

### 6. Use Adaptive Grids Instead of Hardcoded Column Counts

`LazyVerticalGrid(columns = GridCells.Fixed(2))` is a phone-only decision baked into the feed. On an expanded window two 400dp cards look absurd; in a 320dp split-screen window they are clipped. `GridCells.Adaptive(minSize = 180.dp)` expresses the intent instead — "cards are at least 180dp wide, fit as many as the window allows" — and the grid recomputes columns on every resize without a single branch in your code.

The same idea applies to spacing and margins: derive horizontal padding from the size class (16dp compact, 24dp medium, 24dp plus a centered content column on expanded) rather than hardcoding, and let the content area stay bounded so line lengths remain readable.

### 7. Observe Folding Posture and Hinge Geometry Explicitly

A foldable's inner display is not just a bigger rectangle. When half-opened, the device exposes a `FoldingFeature` with a `state` (`FLAT` or `HALF_OPENED`), an `orientation` (`VERTICAL` for a book fold, `HORIZONTAL` for a tabletop clamshell), an `isSeparating` flag, and an `occlusionType` (`NONE` or `FULL`). Ignoring it puts buttons under the hinge and splits a paragraph across the fold.

Two postures matter most. **Tabletop** (horizontal, half-opened) means the top half can hold content and the bottom half a control surface — a video player above, scrub controls below. **Book** (vertical, half-opened) means two logical panes that respect the fold. When `isSeparating` is true, treat the hinge as a hard boundary with a margin (typically 16dp) rather than laying content across it; when `occlusionType == FULL`, the hinge physically hides pixels, so nothing may be placed there at all.

Equally important: do not design a separate "foldable UI". Folded and unfolded are just compact and expanded windows. Posture handling is an *addition* to the size-class layout, applied only where the fold's geometry changes what a human can perceive — that is the distinction between a foldable-aware app and an app that merely resizes.

### 8. Cap Reading Width and Handle Insets on Large Windows

On an expanded window, full-width body text at 32sp is unreadable — the eye loses the line return. Constrain the primary content column with `Modifier.widthIn(max = 840.dp)` and center it, letting backgrounds and the navigation shell stay edge-to-edge. Lists can use a multi-column grid here; long-form text, forms, and dialogs should not exceed roughly 640-840dp of measure.

Insets stop being trivial in multi-window and desktop mode. The status bar, gesture bar, and taskbar position change with the window, and a hardcoded `statusBarsPadding()` is wrong the moment the app is letterboxed or placed in a desktop window with a taskbar at the bottom. Use `WindowInsets.safeDrawing` through `Scaffold(contentWindowInsets = ...)` or `Modifier.windowInsetsPadding(WindowInsets.safeDrawing)`, and consume insets explicitly for edge-to-edge content so the same code is correct on a phone, a tablet with a taskbar, and a resizable desktop window.

### 9. Declare Resizability and Drop Orientation Locks

The manifest is where adaptive layouts are won or lost. `android:resizeableActivity="true"` (the default for `targetSdkVersion` 24+, but explicitly stating it is clearer) allows multi-window and desktop resizing; `android:screenOrientation="portrait"` on the activity silently opts out of adaptive behavior and invites letterboxing on large screens and ChromeOS. Remove the locks and remove `android:configChanges` entries for size and orientation unless you genuinely handle the new configuration yourself — in Compose you almost never need them, because recomposition is the handler.

For camera, media, and games where a fixed orientation really is a product requirement, apply it to the specific activity and document why; a global portrait lock is a statement that the app is phone-only.

### 10. Verify Every Breakpoint in Tests, Not in the Emulator Only

Adaptive code fails at the *boundaries* — 599dp, 600dp, 839dp, 840dp — and nobody drags a resizable emulator window to exactly 839dp by hand. Compose previews (`@Preview(device = Devices.TABLET)`, `Devices.FOLDABLE`, `Devices.DESKTOP`, plus explicit `widthDp`/`heightDp`) let you see every canonical size while editing, and Gradle Managed Devices let CI run instrumentation tests on a phone, a foldable, and a tablet image per pull request.

Assert behavior, not pixels: the bottom bar exists on compact and the rail exists on medium, the detail pane is visible on expanded, the state survives a size change. Screenshot tests are worth adding for the three canonical widths once the layout is stable, but breakpoint assertions catch the regressions that actually ship.

## Implementation Steps

### Step 1: Remove the Phone-Only Manifest Locks

Open every `<activity>` in `AndroidManifest.xml`. Delete `android:screenOrientation`, delete `android:resizeableActivity="false"` if present, and delete the size/orientation entries from `android:configChanges`. If a screen previously relied on `configChanges` to avoid losing state, fix that with a ViewModel in Step 9 rather than keeping the lock.

```xml
<!-- Before: opt-out of everything adaptive -->
<activity
    android:name=".MainActivity"
    android:exported="true"
    android:screenOrientation="portrait"
    android:configChanges="orientation|screenSize|screenLayout" />

<!-- After: resizable, state handled by the ViewModel/rememberSaveable -->
<activity
    android:name=".MainActivity"
    android:exported="true"
    android:resizeableActivity="true" />
```

### Step 2: Add the Adaptive Dependencies

Add the window size class artifact plus the Material 3 adaptive set. Keep versions aligned through the Compose BOM where you already use it, and avoid pulling in both the legacy `material3-window-size-class` and the newer `adaptive` artifacts in new code — pick `adaptive` for new screens.

```kotlin
// app/build.gradle.kts
dependencies {
    implementation("androidx.window:window:1.3.0")
    implementation("androidx.compose.material3.adaptive:adaptive:1.0.0")
    implementation("androidx.compose.material3.adaptive:adaptive-layout:1.0.0")
    implementation("androidx.compose.material3.adaptive:adaptive-navigation:1.0.0")
}
```

### Step 3: Compute the Window Size Class Once at the Root

Read the size class once per activity and pass it down, instead of calling the calculation inside every leaf composable. This makes the layout decisions testable: a preview or a test can inject a `WindowAdaptiveInfo` directly.

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            val adaptiveInfo = currentWindowAdaptiveInfo()
            ReinvyTheme {
                ReinvyApp(adaptiveInfo = adaptiveInfo)
            }
        }
    }
}

@Composable
fun ReinvyApp(adaptiveInfo: WindowAdaptiveInfo) {
    val widthClass = adaptiveInfo.windowSizeClass.windowWidthSizeClass
    val isExpanded = adaptiveInfo.windowSizeClass.isWidthAtLeastBreakpoint(840)
    // ... layout driven by widthClass / isExpanded
}
```

`currentWindowAdaptiveInfo()` is experimental in 1.0; annotate the call site with `@OptIn(ExperimentalMaterial3AdaptiveApi::class)` and let the annotation sit in one root file rather than in every screen.

### Step 4: Drive the Navigation Shell from the Size Class

Replace a hand-rolled `Scaffold(bottomBar = { ... })` with `NavigationSuiteScaffold`. Define destinations once, then let the suite pick bar, rail, or drawer for the current window.

```kotlin
enum class TopLevelDestination(
    val route: String,
    val icon: ImageVector,
    val labelRes: Int,
) {
    Dashboard("dashboard", Icons.Outlined.Home, R.string.nav_dashboard),
    Library("library", Icons.Outlined.Bookmarks, R.string.nav_library),
    Settings("settings", Icons.Outlined.Settings, R.string.nav_settings),
}

@Composable
fun ReinvyShell(navController: NavHostController) {
    val backStackEntry by navController.currentBackStackEntryAsState()
    val currentRoute = backStackEntry?.destination?.route

    NavigationSuiteScaffold(
        navigationSuiteItems = {
            TopLevelDestination.entries.forEach { dest ->
                item(
                    selected = currentRoute == dest.route,
                    onClick = {
                        navController.navigate(dest.route) {
                            popUpTo(navController.graph.findStartDestination().id) {
                                saveState = true
                            }
                            launchSingleTop = true
                            restoreState = true
                        }
                    },
                    icon = { Icon(dest.icon, contentDescription = null) },
                    label = { Text(stringResource(dest.labelRes)) },
                )
            }
        },
    ) {
        NavHost(navController, startDestination = TopLevelDestination.Dashboard.route) {
            composable(TopLevelDestination.Dashboard.route) { DashboardScreen() }
            composable(TopLevelDestination.Library.route) { LibraryScreen() }
            composable(TopLevelDestination.Settings.route) { SettingsScreen() }
        }
    }
}
```

Decorate the suite with `LayoutType.BottomBar` on compact, `LayoutType.NavigationRail` on medium, and `LayoutType.NavigationDrawer` on expanded only if you need to override the default mapping — the default already follows the Material guidance.

### Step 5: Build a List-Detail Canonical Layout

For any "list plus detail" feature, use `ListDetailPaneScaffold` with its navigator, which owns pane visibility, back handling, and the transition between single-pane and two-pane.

```kotlin
@OptIn(ExperimentalMaterial3AdaptiveApi::class)
@Composable
fun InboxScreen(messages: List<Message>, onOpenMessage: (Message) -> Unit) {
    val navigator = rememberListDetailPaneScaffoldNavigator<Long>()
    val scope = rememberCoroutineScope()

    ListDetailPaneScaffold(
        directive = navigator.scaffoldDirective,
        value = navigator.scaffoldValue,
        listPane = {
            AnimatedPane {
                MessageList(
                    messages = messages,
                    onMessageClick = { message ->
                        onOpenMessage(message)
                        scope.launch { navigator.navigateToDetail(message.id) }
                    },
                )
            }
        },
        detailPane = {
            AnimatedPane {
                val selectedId = navigator.currentDestination?.contentKey
                if (selectedId != null) {
                    MessageDetail(id = selectedId)
                } else {
                    EmptyDetailPlaceholder()
                }
            }
        },
    )
}
```

On compact windows the scaffold shows one pane at a time and the system back gesture returns to the list; on expanded windows both panes are visible and the list selection updates the detail in place. That behavior is the reason to use the scaffold instead of a manual `if (isExpanded) Row(...) else List(...)`.

### Step 6: Make Grids and Feeds Adaptive

Convert every fixed-column grid to `GridCells.Adaptive`, and derive page padding from the width class so cards breathe on large windows.

```kotlin
@Composable
fun LibraryGrid(items: List<LibraryItem>, widthClass: WindowWidthSizeClass) {
    val horizontalPadding = when (widthClass) {
        WindowWidthSizeClass.Expanded -> 24.dp
        WindowWidthSizeClass.Medium -> 24.dp
        else -> 16.dp
    }

    LazyVerticalGrid(
        columns = GridCells.Adaptive(minSize = 180.dp),
        contentPadding = PaddingValues(horizontal = horizontalPadding, vertical = 16.dp),
        horizontalArrangement = Arrangement.spacedBy(12.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp),
    ) {
        items(items, key = { it.id }) { item ->
            LibraryCard(item)
        }
    }
}
```

If a feed must expose a maximum card width on very large windows, cap it with a centered `widthIn(max = ...)` container rather than switching back to a fixed column count.

### Step 7: Constrain Content Width for Long-Form Screens

Wrap reading surfaces — detail pages, forms, settings — in a centered, width-bounded container so text measure stays readable while the shell stays edge-to-edge.

```kotlin
@Composable
fun DetailContent(message: Message) {
    Box(
        modifier = Modifier
            .fillMaxSize()
            .windowInsetsPadding(WindowInsets.safeDrawing),
        contentAlignment = Alignment.TopCenter,
    ) {
        Column(
            modifier = Modifier
                .widthIn(max = 840.dp)
                .fillMaxWidth()
                .padding(horizontal = 24.dp, vertical = 16.dp),
        ) {
            Text(text = message.title, style = MaterialTheme.typography.headlineMedium)
            Spacer(Modifier.height(12.dp))
            Text(text = message.body, style = MaterialTheme.typography.bodyLarge)
        }
    }
}
```

### Step 8: Read Folding Features for Posture-Aware UI

Collect the window layout info and branch only where the fold's geometry changes what is usable: tabletop playback controls, book-mode two-pane layouts, and any content that would cross a separating hinge.

```kotlin
class PlayerActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val tracker = WindowInfoTracker.getOrCreate(this)
        setContent {
            val layoutInfo by tracker.windowLayoutInfo(this)
                .collectAsStateWithLifecycle(initialValue = WindowLayoutInfo(emptyList()))
            val foldingFeature = layoutInfo.displayFeatures
                .filterIsInstance<FoldingFeature>()
                .firstOrNull { it.isSeparating }

            val isTabletop = foldingFeature?.state == FoldingFeature.State.HALF_OPENED &&
                foldingFeature.orientation == FoldingFeature.Orientation.HORIZONTAL

            if (isTabletop) {
                // video above the fold, scrubber and queue below it
                Column(Modifier.fillMaxSize()) {
                    VideoSurface(Modifier.weight(1f).fillMaxWidth())
                    PlayerControls(Modifier.fillMaxWidth().padding(16.dp))
                }
            } else {
                PlayerContent()
            }
        }
    }
}
```

Guard the branch with `isSeparating` so a flat foldable with a non-separating hinge (a crease the eye reads through) keeps the normal layout instead of splitting it for no reason.

### Step 9: Preserve State Across Resizes

Audit each screen for state that must survive a configuration change. Hoist it into a ViewModel or a `Saver`-backed `rememberSaveable`; anything tied to the geometry (a `dp` value, a size class) should be recomputed rather than saved.

```kotlin
@Composable
fun InboxScreen(viewModel: InboxViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    // Survives rotation and unfolding; the list position is restored by its Saver.
    val listState = rememberSaveable(saver = LazyListState.Saver) { LazyListState() }

    MessageList(
        messages = uiState.messages,
        listState = listState,
        onMessageClick = viewModel::openMessage,
    )
}
```

Test this deliberately: open a list, scroll halfway, unfold the device (or resize the emulator) and confirm the scroll offset, the selected tab, and any typed input survive.

### Step 10: Test Breakpoints with Previews and Managed Devices

Add previews for the canonical widths so layout work is visible at design time, then let CI run the same assertions on real form factors.

```kotlin
@Preview(name = "Compact", widthDp = 360, heightDp = 800, showBackground = true)
@Preview(name = "Medium", device = Devices.TABLET, showBackground = true)
@Preview(name = "Expanded", device = Devices.DESKTOP, showBackground = true)
@Preview(name = "Foldable unfolded", device = Devices.FOLDABLE, showBackground = true)
@Composable
fun InboxScreenPreview() {
    ReinvyTheme { InboxScreen(messages = sampleMessages) }
}
```

```kotlin
// app/build.gradle.kts
android {
    testOptions {
        managedDevices {
            devices {
                create("pixelTabletApi34") {
                    device = "Pixel Tablet"
                    apiLevel = 34
                    systemImageSource = "aosp-atd"
                }
            }
        }
    }
}
```

```bash
./gradlew pixelTabletApi34DebugAndroidTest
```

Assertions worth writing: the navigation suite renders a bar on compact, a rail on medium, and a drawer on expanded; the detail pane appears when the size class crosses into expanded; state survives an `ActivityScenario.recreate()`.

## Conclusion

Adaptive layout work is mostly a matter of removing hardcoded assumptions: locks in the manifest, fixed column counts, phone-sized padding, state in the wrong holder, and "if orientation" branches. Once those are gone, the layout becomes what Compose wants it to be anyway — a function of measured state — and the same screen serves a phone, an unfolded foldable, a tablet, and a resizable desktop window without a single device check.

Work through the steps in order; the manifest and the root size-class read unlock everything else, and the canonical layouts (navigation suite, list-detail, adaptive grid) cover the overwhelming majority of production screens. Then keep it honest with previews at the three canonical widths and a managed-device test run per pull request, so a breakpoint regression fails CI instead of the next foldable owner.
