---
title: "Swift Macros and Compiler Tooling Syllabus"
description: "An 11-week advanced curriculum for mastering Swift metaprogramming — SwiftSyntax, attached and freestanding macros, macro testing and distribution, result builders, property wrappers, build tool plugins, custom lint rules, and the compiler internals behind them."
category: "mobile"
technology: "swift"
difficulty: "advanced"
type: "syllabus"
locale: "en"
---

# Swift Macros and Compiler Tooling Syllabus

## Overview

This 11-week advanced syllabus is for iOS and Swift engineers who want to work one level below the language surface: writing the macros, builders, wrappers, plugins, and lint rules that other developers import. Modern Apple frameworks are already macro-driven — `@Observable` in Observation, `@Model` in SwiftData, `#expect` in Swift Testing, `#Predicate` in Foundation — so teams that understand expansion can read framework diagnostics, design their own ergonomic APIs, and remove entire categories of boilerplate without a runtime cost.

The curriculum moves from foundations to production. It starts with the Swift compiler pipeline and SwiftSyntax so every later tool is grounded in the same tree model; then covers attached and freestanding macros, macro testing and distribution, result builders, property wrappers and key paths, SwiftPM build tool plugins, custom SwiftLint and swift-format rules, and finally SIL-level compiler internals and build-performance measurement. Each week pairs conceptual material with a hands-on lab in a SwiftPM workspace, and the capstone is a released macro package with documentation, tests, a CI matrix, and measured compile-time overhead.

Prerequisites: solid Swift and SwiftUI experience, comfort with generics, protocols, and key paths, working knowledge of Swift Package Manager, and an Apple Silicon Mac with a recent Xcode toolchain. Prior experience writing compiler extensions is not required — but expect to read compiler source, Swift Evolution proposals, and SwiftSyntax API documentation closely.

## Curriculum

### Module 1: Metaprogramming Foundations and the Compiler Pipeline (Week 1)

- **Why Metaprogramming**
  - Eliminating boilerplate without runtime reflection or code-generation steps
  - The trade-off ladder: generics → protocols → result builders → macros → build plugins → external generators
  - Where compile-time expansion beats `Codable` synthesis and where it is overkill
- **What Macros Actually Are**
  - Macro expansion as syntax transformation, not text substitution
  - The difference between macros, property wrappers, and runtime dynamic features
- **The Swift Compiler Pipeline**
  - Lexing and parsing into SwiftSyntax trees, the AST, type checking, SIL generation, SIL optimization, LLVM IR
  - Where attached and freestanding macros are expanded, and where SwiftPM plugins run
  - Inspecting phases with `swiftc -dump-ast`, `-emit-sil`, and `-Xfrontend -dump-macro-expansions`
- **Toolchain and Dependency Setup**
  - `swift-syntax` branch pinning per Swift release, and why it must match the toolchain
  - The Xcode/Swift version compatibility matrix for a published macro package
  - Getting expansion diagnostics in Xcode and from the command line
- **Hands-on Lab**: Create a SwiftPM workspace with a library target, a macro target, and a test target; pin `swift-syntax` to the installed toolchain, print the expansion of a trivial macro, and record which compiler phase each output flag reveals

### Module 2: SwiftSyntax Fundamentals (Week 2)

- **Parsing and Node Types**
  - `SwiftParser` and `Parser.parse(source:)`; syntax node hierarchy from `SyntaxProtocol`
  - Typed nodes (`DeclSyntax`, `ExprSyntax`, `StmtSyntax`, …) and when to fall back to untyped `Syntax`
  - `SyntaxCollection` and iteration over members, statements, and parameters
- **Navigating and Reading Trees**
  - Child nodes and `children(viewMode:)`, tokens via `tokens(viewMode:)`
  - `TokenSyntax`, identifiers, keywords, and literal token accessors
  - Trivia: preserving leading and trailing whitespace and comments during rewriting
- **Positions and Source Mapping**
  - `AbsolutePosition`, `SourceLocation`, and `SyntaxLocationConverter`
  - Mapping a syntax node back to a file offset for diagnostics and refactors
- **Visitors and Rewriters**
  - `SyntaxVisitor` for read-only analysis and lint-style inspection
  - `SyntaxRewriter` for transformations, and the cost of rebuilding subtrees
- **API Stability Discipline**
  - SwiftSyntax is versioned with the compiler: conditional compilation and branch pinning
  - Avoiding deprecated node shapes and keeping a compatibility shim layer
- **Hands-on Lab**: Build a small CLI target that parses a Swift file and prints every type declaration with its member count, kind, and source location, implemented once with a `SyntaxVisitor` and once with manual child traversal

### Module 3: Attached Macros — Members, Peers, Accessors, and Conformances (Week 3)

- **Attached Roles**
  - `@attached(member)`, `peer`, `accessor`, `memberAttribute`, `extension`, and `conformance`
  - What each role is allowed to emit, and where the expansion is inserted
  - Role combinations (a macro that both adds conformance and synthesizes members)
- **The Macro Implementation Type**
  - `MemberMacro`, `PeerMacro`, `AccessorMacro`, and `ExtensionMacro` protocol conformances
  - The expansion signature: attributes, `DeclGroupSyntax`, and `MacroExpansionContext`
  - Eligibility checks: classes, structs, enums, actors, and rejecting unsupported declarations
- **Building Syntax Safely**
  - String interpolation into `DeclSyntax(stringLiteral:)` and the injection risks it carries
  - Composing nodes programmatically when interpolated source could be malformed
  - Formatting generated code so expanded output still lints cleanly
- **Emitting Diagnostics**
  - `context.diagnose` with `Diagnostic`, `Message`, and node anchors
  - Fix-its that rewrite the offending declaration
  - Designing error messages that explain the macro's contract
- **Hands-on Lab**: Implement an attached member macro that synthesizes an initializer and `CodingKeys` for a struct, adds a conformance via the `extension` role, and emits a diagnostic with a fix-it when applied to a non-conforming declaration

### Module 4: Freestanding Macros (Week 4)

- **Freestanding Roles**
  - Expression, declaration, and `codeItem` macros (`#` form)
  - `ExpressionMacro`, `DeclarationMacro`, `CodeItemMacro`, `FreestandingMacroExpansion`
  - How `#expect`-style assertion macros and compile-time validation macros are shaped
- **Parsing and Validating Arguments**
  - Reading `LabeledExprListSyntax`: labels, literals, closures, and trailing closures
  - Extracting literal values at compile time and rejecting dynamic expressions
  - Handling multiple overloads and argument-count diagnostics
- **Compile-Time Behavior**
  - Choosing between throwing expansion errors and emitting diagnostics
  - Avoiding hidden runtime cost: expansion should be pure, deterministic, and side-effect free
  - Capturing source location and file context for better error messages
- **Macro Declaration Plumbing**
  - `#externalMacro(module:type:)` and the public macro declaration surface
  - `@freestanding(expression)` attributes, generic parameters, and availability
- **Hands-on Lab**: Write a `#URL` macro that validates a string literal at compile time and fails with a precise diagnostic on malformed input, plus a `#fence` code-item macro that wraps a block in start/end logging, then test both for invalid arguments

### Module 5: Testing, Packaging, and Distributing Macro Packages (Week 5)

- **Testing Expansions**
  - `SwiftSyntaxMacrosTestSupport` and `assertMacroExpansion` in XCTest and Swift Testing
  - Asserting diagnostics and fix-its, not just expanded source
  - Snapshot testing large expansions and normalizing formatting with `SwiftBasicFormat`
  - `swift-macro-testing`-style convenience wrappers and when they help
- **Package Layout for Macro Libraries**
  - Separate library and `macro` targets; `CompilerPlugin` entry points and `.macro` plugin products
  - The `swiftCompilerPlugin` target type and restricting plugin dependencies
  - Why expansion runs in a sandboxed plugin host with no file system or network access
- **Expansion Cost and Build Behavior**
  - How expansion caching works and why macro-heavy modules rebuild more
  - Measuring build time and expansion count before and after a macro rewrite
  - Keeping expansions minimal and avoiding exponential source growth
- **Versioning and Compatibility**
  - Semantic versioning with `swift-syntax` pinned per toolchain; release branches
  - CI matrices across Xcode versions and Swift language modes
  - Documenting supported platforms with availability checks inside expansion
- **Hands-on Lab**: Package the macro library with a plugin entry point, convert hand-written expansion checks into snapshot tests, and add a CI workflow that builds and tests against two Swift toolchains

### Module 6: Result Builders and DSL Design (Week 6)

- **The Result Builder Protocol**
  - `buildBlock`, `buildExpression`, `buildOptional`, `buildEither`, `buildArray`, `buildPartialBlock`, and `buildLimitedAvailability`
  - Statement-by-statement transformation and how control flow becomes method calls
  - `buildFinalResult` for a shaped output type
- **Designing a DSL**
  - Modeling a declarative API as nested builders: views, validation rules, request builders, test plans
  - Expressing constraints that the type system cannot: ordering, required fields, uniqueness
  - Supporting conditional and looped content without breaking the transform
- **Type Inference and Diagnostics**
  - Why oversized builder expressions slow type checking
  - Using `buildExpression` overloads and specific parameter types to sharpen error messages
  - `@resultBuilder` generic parameters and availability-limited APIs
- **Interaction with Macros**
  - When a macro is the better tool and when a builder is enough
  - Generating builder-shaped APIs from declarations
- **Hands-on Lab**: Build two DSLs — a validation rule builder producing a schema plus human-readable failures, and a declarative request builder — then compare a macro-based alternative for the same API and document the trade-offs

### Module 7: Property Wrappers, Dynamic Member Lookup, and Key Paths (Week 7)

- **Property Wrapper Design**
  - `wrappedValue`, projected values, `init(wrappedValue:)`, and generic constraints
  - Wrapper attribute forms and the limits of composition and inheritance
  - Wrappers that need enclosing-instance context and why they are awkward
- **Dynamic Member Lookup**
  - `@dynamicMemberLookup` with key-path subscripts for typed forwarding
  - Building environment, dependency, and configuration containers
  - Cost, discoverability, and when a plain protocol is clearer
- **Key Paths as First-Class Values**
  - `KeyPath`, `WritableKeyPath`, `PartialKeyPath`, `AnyKeyPath`, and key path expressions
  - Key paths in hashing, bindings, and dependency graphs
  - How `@Observable` tracks reads through `access(keyPath:)` and `withMutation(keyPath:)`
- **Bridging Wrappers, Macros, and Observation**
  - An accessor macro that instruments property access
  - Interaction with `Codable`, `Sendable`, actors, and enum associated values
- **Hands-on Lab**: Implement a `@Validated` property wrapper that reports failures, a dynamic-member-lookup container for dependencies, and an accessor macro that counts property reads during a test run

### Module 8: Build Tool Plugins and Code Generation (Week 8)

- **SwiftPM Plugin Fundamentals**
  - `Plugin` conformance, `BuildToolPlugin` versus `CommandPlugin`, and the plugin API surface
  - `context.pluginWorkDirectory` and why outputs belong there instead of the source tree
  - How a plugin target is declared and how consumers enable it
- **Prebuild Commands and Incremental Builds**
  - `buildCommand` with executable tools, input files, and declared outputs
  - Writing outputs that are declared to the build system so rebuilds stay incremental
  - Caching strategies and deterministic output ordering
- **Diagnostics and Sandboxing**
  - `context.diagnose` for build-time warnings and errors
  - Network and file system restrictions in the plugin sandbox
  - Reproducibility and hermetic builds on CI
- **Generating from Specifications**
  - Emitting Swift from OpenAPI, protobuf, GraphQL, or JSON specs
  - Generating from internal manifests: endpoints, feature flags, localization keys
  - Comparing plugin generation with macro expansion and with command-line generators
- **Hands-on Lab**: Write a build tool plugin that reads a JSON endpoint manifest and emits a typed Swift client file into the plugin work directory, emits diagnostics for missing fields, and verifies that incremental rebuilds are skipped when the manifest is unchanged

### Module 9: Diagnostics, Linting, and Editor Tooling (Week 9)

- **Diagnostic Surfaces**
  - Compiler diagnostics from macros and plugins versus diagnostics from separate tools
  - Severity, anchors, and fix-its — making tooling feel native
- **Custom SwiftLint Rules**
  - Regex-based rules and their limits
  - SwiftSyntax-based correctness rules using the SwiftLint rule APIs
  - Correctable rules that emit source edits and how they surface as fix-its
  - Testing rules against fixtures and gating them in CI
- **Formatting with swift-format**
  - Rule configuration, suppression comments, and CI enforcement
  - Writing a formatter rule for a house style that the built-in rules miss
- **Editor Integration**
  - How SourceKit-LSP consumes compiler diagnostics and fix-its
  - Exposing tool diagnostics to editors and reviewing the developer experience
  - Running analysis once in CI rather than in every editor session
- **Hands-on Lab**: Author a custom SwiftLint rule that flags force-unwrapped web URL construction in view code and provides a correcting fix-it, add fixture tests, and wire it into a lint job plus a pre-commit hook

### Module 10: Compiler Internals, SIL, and Build Performance (Week 10)

- **Compiler Internals Overview**
  - Frontend phases, the type checker, SILGen, SIL optimization passes, and LLVM IR emission
  - Reading `-print-ast` and `-emit-sil` output for a small file
  - Diagnostic flags and internal frontend options useful for debugging macros
- **SIL and Optimization**
  - SIL types, ownership and borrow conventions, and function specialization
  - Attributes with cross-module consequences: `@inlinable`, `@usableFromInline`, `@frozen`
  - Library evolution mode, `.swiftinterface` stability, and generated code that must remain ABI-safe
- **Build Performance Engineering**
  - Measuring expression type-check cost and macro expansion cost
  - Diagnosing rebuild amplification and module size growth in macro-heavy code
  - Build timelines, module caching, and whole-module optimization trade-offs
- **Package and Binary Hygiene**
  - Splitting a heavy macro module out of the app target
  - Inspecting binary size contributions of generated code
  - Prebuilt binary distribution considerations for closed-source macro packages
- **Hands-on Lab**: Profile compile time for a macro-heavy module, inspect SIL for a macro-synthesized initializer, then reduce build time by splitting targets and shrinking expansions — documenting before-and-after numbers

### Module 11: Capstone — Production Macro Package and Toolchain Integration (Week 11)

- **Capstone Scope**
  - A reusable macro package plus build tool plugin, intended for public or internal distribution
  - A sample iOS application that adopts the package as its primary API surface
- **Required Deliverables**
  - Attached and freestanding macros with full diagnostics and fix-its
  - Snapshot and diagnostic test suites, DocC documentation, and an example catalog
  - A build tool plugin integrated into the sample app's pipeline
  - A custom lint rule enforcing the package's usage guidelines
  - A CI matrix building and testing against multiple Swift toolchains, with measured expansion cost
- **Release and Adoption**
  - Semantic versioning policy for a package pinned to a compiler
  - API review, deprecation strategy, and migration guide for macro changes
  - Issue triage for expansion regressions reported by consumers
- **Hands-on Lab**: Package, document, tag, and present the macro library end to end, including a short design review of the API surface

## Final Project

Learners must deliver a released Swift macro package plus build tool plugin. The submission includes: library and macro targets with a plugin entry point; at least one attached member macro and one freestanding macro, each with diagnostics and fix-its; snapshot and diagnostic tests covering valid, invalid, and boundary inputs; DocC documentation with usage examples; a build tool plugin that generates typed Swift from a manifest; a custom SwiftLint rule enforcing the package's usage conventions; a sample iOS app whose primary API surface is the package; and a CI matrix that builds and tests against at least two Swift toolchains while reporting measured expansion and build-time cost. Packages must build from a clean checkout with no uncommitted generated sources.

## Assessment Criteria

- **Assignments**: Each weekly lab is assessed on correctness of the syntax handling, quality of diagnostics, test coverage of failure paths, and whether generated code is clean enough to pass the repository's own lint rules. Expansion code must be deterministic, sandbox-safe, and free of string-injection shortcuts where node construction is appropriate.
- **Final Project**: Evaluated on API ergonomics (does the macro remove boilerplate without hiding behavior), robustness of diagnostics and fix-its, documentation quality, breadth of the CI matrix, measured build-time overhead stayed within an agreed budget, and whether the sample app reads naturally without the reader needing to know the macro internals.

## References

- Apple Developer Documentation: Macros, Observation, SwiftData, and Swift Testing
- The Swift Programming Language and Swift compiler architecture documentation
- Swift Evolution proposals: SE-0382 (Expression macros), SE-0389 (Attached macros), SE-0397 (Freestanding declaration macros), SE-0415 (Function body macros), SE-0289 (Result builders), SE-0258 (Property wrappers), SE-0195 (Dynamic member lookup)
- `swift-syntax` repository documentation and SwiftSyntaxMacrosTestSupport guides
- Swift Package Manager documentation: plugins, build tool plugins, and command plugins
- SwiftLint and swift-format documentation for custom rule authoring
- Point-Free: Swift macro testing and metaprogramming series
- Swift compiler development documentation: SIL and the frontend diagnostic flags
