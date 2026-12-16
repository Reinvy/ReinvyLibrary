---
title: "Kotlin Android Testing and Quality Engineering Syllabus"
description: "A 12-week advanced curriculum on engineering confidence into Kotlin Android apps — test strategy and testability, unit testing with JUnit 5 and Kotest, Test Doubles and fakes, coroutine and Flow testing, ViewModel and data-layer tests, Jetpack Compose UI testing, Robolectric and Espresso, screenshot regression testing, performance and accessibility checks, static analysis with detekt and Konsist, and CI quality gates."
category: "mobile"
technology: "kotlin"
difficulty: "advanced"
type: "syllabus"
locale: "en"
---

# Kotlin Android Testing and Quality Engineering Syllabus

## Overview

This 12-week advanced syllabus treats testing as an engineering discipline for building confidence, not as a coverage number to chase. The Kotlin Testing and Mocking Cheatsheet supplies the syntax of individual tools; this curriculum supplies the judgment that decides which tool, which layer, and which test is worth writing at all. It moves from strategy and testability through the unit-testing foundations of the Kotlin ecosystem, then outward through ViewModels and data layers, Compose UI tests, Robolectric, instrumented Espresso tests, screenshot regression suites, benchmark-driven checks, static analysis, and finally the CI gates and production feedback loops that keep a suite trustworthy over years.

Every week pairs principles with a concrete lab on production tooling: JUnit 5, Kotest, MockK, Turbine, the Compose testing APIs, Robolectric, ActivityScenario, Espresso, Paparazzi and Roborazzi, Room's MigrationTestHelper, MockWebServer, Macrobenchmark, detekt, ktlint, Android Lint, Konsist, Kover, and Pitest. The throughline is anti-flakiness and behavior-driven design: a test is only valuable if it fails for the right reason, fails fast, and explains why. The course assumes learners already build Android apps in Kotlin with Compose, coroutines, and Hilt, and can read Gradle build scripts. It ends with a capstone quality-engineering engagement on a real application: strategy, implemented suites across every layer, CI gates, and a measurement story for whether the investment paid off.

## Curriculum

### Week 1: Quality Strategy, Risk, and Designing for Testability

- **What quality engineering means on Android**: the cost curve of defects, why "more tests" is not a strategy, and the difference between verification (does it meet the spec) and validation (is it the right thing)
- **A test pyramid for Android**: local JVM unit tests at the base, Robolectric and integration tests in the middle, instrumented UI and end-to-end tests at the top; the speed and fidelity trade-off that decides which layer a check belongs in
- **What to test and what not to**: behavior over implementation, tautological assertions, testing the framework instead of your code, and coverage as a map of gaps rather than a target to raise
- **Risk-based prioritization**: mapping critical user journeys (login, checkout, sync, notification taps) to failure impact, and spending the test budget where a bug would hurt most
- **Testability as architecture**: constructor injection seams through Hilt, state hoisting, pure state reducers, adapters around Android framework types, and injectable `Clock` and ID generators so time and randomness stay controllable
- **The test double taxonomy**: dummy, stub, spy, mock, and fake — what each one verifies, and why fakes are the default choice for owned code while mocks suit boundary interactions
- **Practice**: write a one-page test strategy for a sample app — risk ranking, layer assignment per feature, explicit non-goals, and the first five tests you would write

### Week 2: Unit Testing Kotlin with JUnit 5 and Kotest

- **JUnit 5 on the JVM and on Android**: enabling the JUnit Platform in Gradle (`useJUnitPlatform()`), lifecycle annotations, `@Nested` grouping, `@DisplayName`, assumptions, and how JUnit 4 remains the default for instrumented tests
- **Kotest assertions and spec styles**: matchers (`shouldBe`, `shouldContain`, `shouldThrow`), soft assertions, and when FunSpec, StringSpec, or BehaviorSpec expresses intent best
- **Naming and structure as documentation**: behavior sentences for test names, given-when-then arrangement, one reason to fail per test, and avoiding logic inside tests
- **Parameterized and table-driven tests**: `@ParameterizedTest` with `@ValueSource`, `@CsvSource`, and `@MethodSource`; data-driven boundaries and equivalence classes for pure functions
- **Test data design**: test data builders with sensible defaults versus Object Mother factories, seeded randomness, and why shared mutable fixtures cause order-dependent failures
- **Exception and contract assertions**: `assertFailsWith`, message and cause assertions, `assertEquals` with tolerance, and custom matchers that explain failure output
- **Practice**: build a reusable test support module with builders, custom matchers, and a parameterized suite for a pricing or validation function, then review which tests are redundant

### Week 3: Test Doubles, MockK, and Dependency Substitution

- **MockK in depth**: strict versus relaxed mocks, `spyk` partial mocks, `every` and `coEvery` stubbing, `answers`, argument `slot` capture, `verify` with counts and ordering, and `confirmVerified` for over-mocking detection
- **The static mocking trap**: `mockkStatic`, `mockkObject`, `mockkConstructor` and the required `unmockk` cleanup, why static mocks leak across tests, and why a thin wrapper interface is almost always the better seam
- **Fakes as first-class code**: hand-written fake repositories, in-memory data sources, fake clocks and ID generators, plus contract tests that run the same suite against both fake and real implementations
- **The `android.jar` stub problem**: the "Method not mocked" failure, why `returnDefaultValues = true` hides bugs, and how adapters keep framework calls out of JVM unit tests
- **Hilt test seams**: `@TestInstallIn` module replacement, `@UninstallModules`, `@BindValue`, `HiltAndroidRule`, and `HiltTestApplication` under Robolectric; keeping the production graph and the test graph structurally honest
- **Sharing fixtures across source sets**: the `testFixtures` source set for Android library modules, placing builders and fakes in one place consumed by both `src/test` and `src/androidTest`
- **Practice**: replace MockK mocks in an existing ViewModel test with hand-written fakes, measure the readability and runtime change, and add contract tests asserting fake and real repositories behave identically

### Week 4: Coroutines, Flow, and Time-Dependent Testing

- **Coroutine test building blocks**: `runTest`, `StandardTestDispatcher` versus `UnconfinedTestDispatcher`, `TestScope`, `backgroundScope`, the `TestCoroutineScheduler` behind them, and `advanceUntilIdle`, `advanceTimeBy`, and `runCurrent`
- **The Main dispatcher**: `Dispatchers.setMain` with a JUnit 5 extension or rule, resetting in teardown, and why production classes should accept dispatchers as constructor parameters instead of relying on `Dispatchers.IO`
- **Virtual time and timeouts**: skipping `delay` without sleeping, asserting `withTimeout` behaviour, and keeping real wall-clock time out of every test
- **Testing Flow with Turbine**: `awaitItem`, `awaitComplete`, `awaitError`, `expectNoEvents`, `cancelAndIgnoreRemainingEvents`, and collecting in `backgroundScope` for hot flows
- **StateFlow and SharedFlow semantics**: conflation, replay cache, `SharingStarted.WhileSubscribed` timeouts, and testing duplicate-suppression and state restoration logic
- **Callback APIs and operators**: `callbackFlow` with `awaitClose`, `callbackFlow` channel buffering, and deterministic tests for `debounce`, `retryWhen`, `flatMapLatest`, and `combine`
- **Time as a dependency**: `java.time.Clock` or `kotlinx-datetime` injection, testing cache expiry and token refresh schedules, and fake schedulers for periodic work
- **Practice**: write a deterministic test suite for a debounced search ViewModel covering loading, success, empty, error, and cancellation on a new query, with zero real delays

### Week 5: ViewModel, UI State, and Data-Layer Testing

- **Testing UI state as data**: StateFlow emission assertions, immutable state copies, pure reducer or state-holder tests, and keeping one-shot events separate from persistent state
- **SavedStateHandle and process death**: testing restoration through a `SavedStateHandle` fixture, verifying arguments are read defensively, and simulating process recreation
- **Repository and local data layers**: Room in-memory databases, fake remote sources, cache-first and offline-first logic, and verifying the order of local versus remote reads
- **Paging 3 under test**: testing a `PagingSource` with `TestPager` and `AsyncPagingDataDiffer`, covering load errors, refresh versus append, and remote-mediator invalidation
- **Error mapping across layers**: testing domain `Result` or sealed-error mapping, HTTP and IO failures to user-visible states, and Retry-After and backoff behaviour without real network calls
- **Contract tests for interfaces**: one shared suite that both the fake and the production implementation must pass, so test doubles cannot drift from reality
- **Practice**: build a full ViewModel test suite for a search-and-paginate feature — initial load, typing, page append, error retry, and saved-state restoration — wired entirely through fakes

### Week 6: Jetpack Compose UI Testing

- **Compose test setup**: `createComposeRule` versus `createAndroidComposeRule`, the test manifest dependency, and what belongs in a Compose test versus a ViewModel test
- **The semantics tree**: `onNodeWithText`, `onNodeWithTag`, `hasText`, `hasClickAction`, merging versus `useUnmergedTree`, and treating semantics as the public accessibility contract of a composable
- **Actions and assertions**: `performClick`, `performTextInput`, `performKeyInput`, `performScrollToNode` on lazy lists, `assertIsDisplayed`, `assertIsEnabled`, and gesture APIs
- **Synchronization and the test clock**: automatic idling, `mainClock.autoAdvance = false` with `advanceTimeBy`, `waitUntil` timeouts, and testing indefinite animations, shimmer placeholders, and progress indicators
- **Navigation and state injection**: testing navigation with a `TestNavHostController`, and designing composables that take plain state and lambdas so UI tests do not require Hilt or a live ViewModel
- **Test tags and stability**: when a test tag is justified over visible text, keeping tags stable across refactors, and avoiding assertions on the internal layout tree
- **Practice**: write Compose tests for a form screen — validation errors appear, submit disables while loading, success navigates, and a slow animation does not make the test hang

### Week 7: Robolectric, Instrumented Tests, and Espresso

- **How Robolectric works**: running the Android framework on the JVM, `@Config` for SDK level and manifest, looper modes, shadows such as `ShadowToast` and `Shadows.shadowOf`, and the native graphics mode
- **What Robolectric does well**: Activities and fragments, resources and theme resolution, `Context` behaviour, `SavedStateHandle`, Room in-memory databases, and Compose tests without an emulator
- **Instrumented test foundations**: `AndroidJUnit4`, `ActivityScenario` and `FragmentScenario`, the instrumentation context, `@Before` and `@After` cleanup, and Hilt instrumented tests with `HiltAndroidRule`
- **Espresso for View system UIs**: `onView` and `onData`, matchers, actions, assertions, idling resources for async work, and RecyclerView actions
- **The device matrix**: Gradle Managed Devices, selecting API levels and ABIs, sharding and test orchestrator for isolation, and handling emulator flakiness on CI
- **Choosing the right layer**: a decision matrix comparing JVM unit tests, Robolectric, and instrumented tests on speed, fidelity, and debuggability, and the habit of writing the smallest test that can catch the bug
- **Practice**: take one slow instrumented screen test, move its business assertions to JVM unit tests, convert the remaining UI assertion to Robolectric if faithful, and document what still needs a real device

### Week 8: Screenshot and Visual Regression Testing

- **Why semantics tests miss visual bugs**: clipping, overlap, theme contrast, font scale overflow, and layout regressions that still pass every assertion
- **The screenshot tool landscape**: Paparazzi on the JVM with layoutlib, Roborazzi on Robolectric native graphics, Android's experimental Compose Preview Screenshot Testing plugin, and instrumented screenshot libraries; rendering fidelity versus speed and setup cost
- **Making renders deterministic**: fixed fonts and density, locale and font scale, system bar insets, frozen animations, fixed time, and a fake image loader such as Coil's test engine so photos and avatars never change
- **The record-and-verify workflow**: recording baselines locally, verifying them in CI, committing reference images to version control, reviewing diffs in pull requests, and handling legitimate UI changes
- **Coverage matrices**: light and dark themes, RTL layouts, large font scales, multiple window sizes, and error and loading states captured as component-level snapshots
- **Cost control and maintenance**: snapshotting components instead of whole screens, excluding dynamic content, deleting stale snapshots, and scoping the suite to design-system and high-traffic screens
- **Practice**: add screenshot tests for a reusable card or screen in light and dark themes with two states, run the verify task in CI mode, and document the review rule for accepting a visual diff

### Week 9: Data, Network, and Persistence Testing

- **Room in tests**: in-memory database builders, DAO query and Flow tests, transaction rollback checks, exported schema JSON, and migration tests with `MigrationTestHelper`
- **DataStore and preferences**: building `PreferenceDataStore` or `ProtoDataStore` against temporary files and test scopes, testing corruption handling, and verifying migration from SharedPreferences
- **MockWebServer**: queued and dispatched responses, `RecordedRequest` assertions on path, headers, and body, and coverage of 4xx, 5xx, malformed bodies, timeouts, and cancelled calls
- **Serialization contracts**: golden JSON fixtures, unknown-field tolerance, default and nullable values, polymorphic payloads, and verifying that old fixtures still decode after a model change
- **Offline-first and sync logic**: a fake network on top of a real in-memory database, cache expiry with an injected clock, conflict resolution, idempotent retries, and queue draining on reconnect
- **Fixture hygiene**: versioned fixtures under test resources, no live endpoints in the suite, and contract tests that validate recorded server responses against the expected schema
- **Practice**: replace a MockWebServer test that asserts raw JSON strings with fixture-based serialization contract tests, then add a migration test for the newest Room schema version

### Week 10: Performance, Stability, Accessibility, and Security Checks

- **Macrobenchmark**: a dedicated benchmark module with `StartupTimingMetric` and `FrameTimingMetric`, compilation modes, baseline profile generation with `BaselineProfileRule`, and verifying with `BaselineProfileMode.Require`
- **Microbenchmark and JVM benchmarks**: `kotlinx-benchmark` or JMH for pure Kotlin hot paths, warm-up and measurement rounds, and keeping benchmark noise out of assertions in normal tests
- **Stability checks in the suite**: LeakCanary's instrumentation listener for failing tests on leaks, StrictMode during debug tests, and crash and ANR targets modeled on Play Vitals thresholds
- **Accessibility testing**: semantics assertions for content descriptions and touch targets, Espresso accessibility checks, Android's Accessibility Scanner, and the manual TalkBack pass that no automation replaces
- **Background work and system surfaces**: `WorkManagerTestInitHelper` with `TestDriver` for constraints and delays, notification and deep-link handling tests, and permission flows driven through AndroidX test APIs
- **Security invariants as tests**: asserting cleartext traffic is disabled, exported components are absent, and secrets are not baked into `BuildConfig`, plus dependency verification as a build-level gate
- **Practice**: add a benchmark module producing a baseline profile, write a startup regression check, and implement two accessibility assertions plus one security invariant test

### Week 11: Static Analysis, Architecture Tests, and CI Gates

- **detekt**: configuration and rulesets, type resolution, baseline files committed and burned down over time, custom rules such as forbidding `runBlocking` in production code, and SARIF output for code scanning
- **Formatting with ktlint and Spotless**: EditorConfig rules, `ktlintCheck` versus `ktlintFormat`, pre-commit or pre-push hooks, and keeping formatting debates out of review
- **Android Lint**: running `lintDebug` in CI, deciding what goes in a baseline, understanding issue explanations, and writing custom lint detectors with an `IssueRegistry` plus tests in `lintTests`
- **Architecture tests with Konsist**: package layering, dependency direction, naming conventions, forbidden imports, and running them as ordinary JUnit tests that fail fast in review
- **Compiler-level guards**: `allWarningsAsErrors`, explicit API mode for libraries, `binary-compatibility-validator` with API dumps checked in CI, and Kotlin power-assert for readable assertion failures
- **CI pipeline design**: Gradle and Android build caching, parallel test shards, JUnit XML result publishing and PR annotations, flaky-test detection through reruns, and explicit quarantine and deletion rules
- **Practice**: wire a pull-request quality gate that blocks on lint, detekt, Konsist, unit tests, and a coverage threshold, then measure wall-clock time and trim the slowest redundant check

### Week 12: Coverage, Advanced Techniques, and Quality in Production

- **Coverage that means something**: Kover or JaCoCo line and branch metrics, merged reports across variants, changed-lines coverage on pull requests, and why generated code and trivial getters inflate the number
- **Mutation testing**: Pitest on pure JVM modules, reading a mutation score against coverage, cost control through scope selection, and using mutants to audit assertion strength
- **Property-based testing**: Kotest property tests with `Arb` generators, jqwik, shrinking, and invariants for parsers, money arithmetic, validators, and serialization round trips
- **Flaky tests as a defect**: root causes in time, ordering, shared state, network, animations, and emulators; detecting flakes via reruns, fixing or quarantining with an owner and expiry date, and never ignoring a red build
- **Pre-release and production feedback**: the Play pre-launch report, internal testing track, crash-free sessions and ANR rates, staged rollouts and kill switches, and triaging escaped defects back into tests
- **Quality metrics and retrospectives**: suite duration, flake rate, change failure rate, escaped defects, and coverage trend reviewed alongside crash and ANR dashboards rather than in isolation
- **Practice**: define a quality dashboard for the capstone app, calculate the cost of the existing suite, and write a release-readiness checklist that states which signals block a release

## Final Project

Learners select a real Android application — their own, an open-source project, or a provided reference app — and perform a complete quality-engineering engagement. The deliverable is a quality package containing: a test strategy that ranks features by risk and assigns each check to a specific layer; implemented tests across at least four layers (JVM unit, coroutine and Flow, ViewModel or repository, Compose or Robolectric UI, and screenshot or instrumented coverage where justified); the design changes required to make the code testable, such as injected clocks, adapters, or introduced interfaces; a CI pipeline with lint, detekt, Konsist, and coverage gates whose failures are actionable; a benchmark module with a generated baseline profile and a documented startup or frame regression check; and a quality dashboard definition with the metrics and thresholds the team will watch after release.

The engagement must be behavior-driven rather than tool-driven: every suite justifies why it belongs at its layer, every fake is verified against the real implementation, and every assertion explains what regression it would catch. The report must also account for what was deliberately not tested — expensive device-only checks, third-party SDKs, and low-risk screens — and why. Learners present the package as they would to an engineering lead, showing measured suite runtime before and after optimization, a triage of any flaky tests found, and at least one bug the new tests actually caught during development.

## Assessment Criteria

- **Assignments**: Weekly labs are graded on whether the test fails for the intended reason, whether it is deterministic across repeated runs, whether it asserts behavior rather than implementation detail, and whether the chosen layer is the cheapest one that gives confidence. Quizzes cover JUnit 5 and Kotest semantics, MockK versus fake trade-offs, coroutine test dispatchers and virtual time, Compose semantics matchers, Robolectric shadows, and the difference between coverage and mutation score.
- **Final Project**: Evaluated on the soundness of the risk ranking and layer assignment, the breadth and reliability of the implemented suites, the clarity of the CI gates and their failure messages, the rigor of the benchmark and baseline-profile evidence, and the realism of the quality dashboard and release-readiness checklist. Suites that pass by mocking everything, sleep-based waits, or assertions on private internals are penalized, as are benchmarks without controlled conditions.
- **Professional judgment**: Credit is given for recognizing when a test is not worth its maintenance cost, for deleting or rewriting brittle tests rather than papering over them with retries, for treating flaky tests as real defects, and for documenting deliberate gaps instead of claiming blanket coverage.

## References

- [Android testing documentation](https://developer.android.com/training/testing)
- [Android local unit tests](https://developer.android.com/training/testing/local-tests)
- [Android instrumented tests](https://developer.android.com/training/testing/instrumented-tests)
- [Test your Compose layout](https://developer.android.com/develop/ui/compose/testing)
- [JUnit 5 user guide](https://junit.org/junit5/docs/current/user-guide/)
- [Kotest documentation](https://kotest.io/docs/framework/framework.html)
- [MockK guide](https://mockk.io/)
- [Turbine for Kotlin Flow testing](https://github.com/cashapp/turbine)
- [Robolectric documentation](http://robolectric.org/)
- [Espresso documentation](https://developer.android.com/training/testing/espresso)
- [Paparazzi screenshot testing](https://cashapp.github.io/paparazzi/)
- [Roborazzi screenshot testing](https://github.com/takahirom/roborazzi)
- [Compose Preview Screenshot Testing](https://developer.android.com/studio/preview/compose-screenshot-testing)
- [Room migration testing](https://developer.android.com/training/data-storage/room/migrating-db-versions)
- [MockWebServer](https://square.github.io/okhttp/)
- [WorkManager testing](https://developer.android.com/training/testing/other-components/workmanager)
- [Macrobenchmark and baseline profiles](https://developer.android.com/topic/performance/baselineprofiles/overview)
- [Gradle Managed Devices](https://developer.android.com/studio/test/gradle-managed-devices)
- [detekt static analysis](https://detekt.dev/)
- [Konsist architecture tests](https://github.com/LemonAppDev/konsist)
- [ktlint](https://ktlint.github.io/)
- [Android Lint](https://developer.android.com/studio/write/lint)
- [Kover coverage plugin](https://github.com/Kotlin/kotlinx-kover)
- [Kotest property-based testing](https://kotest.io/docs/proptest/property-based-testing.html)
- [Pitest mutation testing](https://pitest.org/)
- [Play pre-launch report](https://support.google.com/googleplay/android-developer/answer/9844483)
