---
name: swiftui-previews-skill
description: Preview-driven SwiftUI UI building (iOS 26+, Xcode 27). Covers named previews with traits, parameterized `#Preview(arguments:)` grids, `@Previewable` state, `PreviewModifier` with shared context, mock dependencies and in-memory SwiftData, loading/empty/error/content state matrices, comparing design options side by side and deleting the losers cleanly, fixture factories, keeping preview code out of release builds, reusable component APIs, widget and Live Activity previews, and fast, crash-free previews. Use when building or refactoring SwiftUI views, adding or fixing previews, exploring visual alternatives, creating mock data, designing a reusable component, or when a preview is slow, blank or crashes. Trigger on `#Preview`, previews, canvas, @Previewable, PreviewModifier, PreviewTrait, makeSharedContext, mock data, fixtures, design options, variants, ViewModifier, ViewBuilder, "preview crashes".
---

# SwiftUI previews and component workflow

Previews are the workbench, not an afterthought. Build every view so that it renders in the canvas with **fixture data, no network and no singletons**, then use the canvas to compare states, variants and design options before wiring the view into the app.

Before writing code, grep the target's existing previews and fixtures (`#Preview`, `static let preview`, `PreviewModifier`, `Preview Content`). **Match and extend what's there**: one shared preview-support file, one fixture style. Don't create a second set.

## Baseline (verified against the iOS 27.2 SDK, Xcode 27.2)

| API | Availability | Notes |
|---|---|---|
| `#Preview("Name", traits: ...) { }` | iOS 17 | Name is optional; without it the canvas shows the line number. |
| `@Previewable` | iOS 17 / 18 | `@Previewable @State var x = ...` at the top of a `#Preview` body. |
| `PreviewModifier`, `.modifier(_:)` trait, `PreviewTrait(_ traits...)` | iOS 18 | Shared environment and context, with combined traits. |
| `#Preview(_:traits:arguments:) { arg in }` | **iOS 26** (ships in the Xcode 27 SDK) | One canvas tile per argument. Needs Xcode 27 to build. |
| `.assistiveAccess` trait | iOS 26 | Previews the Assistive Access appearance. |
| `#Preview(as: .systemSmall) { Widget() } timeline: { }` | WidgetKit | Plus `as: .content` / `.dynamicIsland(...)` for Live Activities. |
| `#Playground { }` (`import Playgrounds`) | Xcode 26+ | Non-UI code iteration in the canvas. |

- `ContentBuilder` (used in the Xcode 27 preview signatures) is a typealias for `ViewBuilder`. Both spellings work, so keep `@ViewBuilder` in code that must build with Xcode 26.
- In Xcode 27, live previews can be resized interactively, and standalone `.swift` files outside a project can show previews. Use resizing to check layouts. For per-device layout rules, see **adaptive-layouts-skill** (optional).
- There is **no color-scheme, Dynamic Type, locale or device trait**. Use the canvas **Variants** control for quick looks. For a preview that's permanent and reviewable, set environment values in code (see [Variants](#variants)).

## Rules

1. **Name every preview** (`#Preview("Card · long name")`). Use the pattern `Component · case`, so the canvas tab bar reads like a spec.
2. **Views take explicit inputs.** A leaf view gets values and closures (`let plan: WorkoutPlan`, `var onStart: () -> Void = {}`), never a view model, a singleton or an `@Environment` service it doesn't render. Screens own models. Content views render state. Previews target the content view.
3. **Split screen into Screen + Content.** `PlansScreen` reads the environment, owns the `@Observable` model and runs `.task`. `PlanListContent(state:)` is a pure function of `LoadState`. Each state gets a preview, and the state matrix costs nothing.
4. **Fixtures live on the type:** `static func mock(...)` with defaults for every field, plus a few named `static let preview…` cases (default, long text, empty, extreme numbers). Value types can use `static let`. `@Model`/non-`Sendable` classes need `@MainActor static var` factories that return fresh instances (a `static let` fails Swift 6 strict concurrency).
5. **Dependencies come through the environment** (`@Entry var planClient: any PlanClient`). Previews override them with a `Preview…Client` that returns canned results, failures or delays. **Never hit the network, Keychain, CloudKit, StoreKit or `UserDefaults.standard` from a preview.**
6. **Shared preview setup is a `PreviewModifier` exposed as a named trait** (`traits: .previewEnvironment`, `.sampleExercises`). Don't copy-paste `.environment(...)` chains or `ModelContainer(...)` into each preview. Changing them then means editing one file.
7. **Expensive setup goes in `makeSharedContext()`** (SwiftData containers, seeded stores). It's built once and reused by every preview that uses that modifier type. Don't mutate it per preview. Put per-preview variation in the modifier's stored properties.
8. **Use `@Previewable` for bindings and local state**, never `.constant(...)` for a control you want to click in live mode. Keep `.constant` for static snapshots only.
9. **Cover states, not just the happy path:** loading, empty, error, content, long text, AX Dynamic Type, dark mode, RTL. Use one `arguments:` preview or one grid preview per component, not ten copy-pasted previews.
10. **Design options are an enum on the component**, shown with `#Preview(arguments: Option.allCases)`. Once the user picks one, delete the losing cases and their branches, then inline or keep the winner (see [Design options](#design-options-workflow)).
11. **Component API:** small views, a `XStyle` protocol + environment key for visual families, a `ViewModifier` + `View` extension for reusable decoration, `@ViewBuilder` slots for flexible content, and a `Configuration` struct when you'd otherwise need more than about 5 init parameters. Details are in [references/component-api.md](references/component-api.md).
12. **Keep previews fast:** no `sleep` in synchronous paths, no app-wide `@main` side effects, no huge fixture arrays (around 20 rows proves a list), and `LazyVStack`/`List` for long content. A preview that takes more than 2 s to update is a bug: find the slow dependency.
13. **Know what ships:** `#Preview` bodies compile into **Release builds** (the macro isn't `#if DEBUG`-gated; it expands to a small `PreviewRegistry` type). Fixtures referenced only from previews are cheap. See [Release builds](#keeping-preview-code-out-of-release) for when to gate.

## Core patterns

Named previews with traits, including a combined custom trait:

```swift
#Preview("Card · default", traits: .component) {
    PlanCard(plan: .preview)
}

#Preview("Card · long name", traits: .component) {
    PlanCard(plan: .previewLongName)
}

#Preview("Screen · landscape", traits: .landscapeLeft, .previewEnvironment) {
    NavigationStack { PlansScreen() }
}

#Preview("Tile · fixed", traits: .fixedLayout(width: 180, height: 110)) {
    StatTile(.init(title: "Sessions", value: "12", systemImage: "flame", trend: .up))
}
```

`@Previewable` for interactive bindings:

```swift
#Preview("Stepper", traits: .sizeThatFitsLayout) {
    @Previewable @State var reps = 8
    RepsStepper(reps: $reps).padding()
}
```

Shared environment as a `PreviewModifier` plus named traits (put these in one `PreviewSupport.swift`):

```swift
struct SampleExercises: PreviewModifier {
    static func makeSharedContext() async throws -> ModelContainer {
        let container = try ModelContainer(
            for: Exercise.self,
            configurations: ModelConfiguration(isStoredInMemoryOnly: true)
        )
        for exercise in Exercise.previewList {
            container.mainContext.insert(exercise)
        }
        return container
    }

    func body(content: Content, context: ModelContainer) -> some View {
        content.modelContainer(context)
    }
}

struct PreviewEnvironment: PreviewModifier {
    var client: any PlanClient = PreviewPlanClient()

    func body(content: Content, context: Void) -> some View {
        content
            .environment(\.planClient, client)
            .environment(\.locale, Locale(identifier: "en_US"))
    }
}

extension PreviewTrait where T == Preview.ViewTraits {
    @MainActor static var sampleExercises: Self { .modifier(SampleExercises()) }
    @MainActor static var previewEnvironment: Self { .modifier(PreviewEnvironment()) }
    @MainActor static func previewEnvironment(client: any PlanClient) -> Self {
        .modifier(PreviewEnvironment(client: client))
    }
    /// Component canvas: hug content, app environment.
    @MainActor static var component: Self { .init(.sizeThatFitsLayout, .previewEnvironment) }
}
```

```swift
// ❌ Repeated in 15 files, and drifts out of sync with the app
#Preview {
    HomeView()
        .environment(AIRouter(cloudAvailable: { false }))
        .environment(ProfileStore(defaults: UserDefaults(suiteName: "preview")!, cloud: nil))
        .modelContainer(for: AppSchema.models, inMemory: true)
}

// ✅ One trait, one place to change
#Preview("Home", traits: .app) { HomeView() }
```

Dependency states through the environment:

```swift
#Preview("Screen · slow network", traits: .previewEnvironment(client: PreviewPlanClient(delay: .seconds(2)))) {
    NavigationStack { PlansScreen() }
}

#Preview("Screen · error", traits: .previewEnvironment(client: PreviewPlanClient(result: .failure(URLError(.notConnectedToInternet))))) {
    NavigationStack { PlansScreen() }
}
```

## State matrix

Content views take a `LoadState`, and one preview enumerates every case:

```swift
enum PlanListPreviewState: String, CaseIterable {
    case loading, empty, failed, loaded

    var state: LoadState<[WorkoutPlan]> {
        switch self {
        case .loading: .loading
        case .empty: .empty
        case .failed: .failed("The Internet connection appears to be offline.")
        case .loaded: .loaded(WorkoutPlan.previewList)
        }
    }
}

#Preview("List · states", arguments: PlanListPreviewState.allCases) { item in
    NavigationStack {
        PlanListContent(state: item.state).navigationTitle(item.rawValue.capitalized)
    }
}
```

`arguments:` produces one canvas tile per element. To see everything in a single tile (a screenshot or a quick compare), render a horizontal `ScrollView` of fixed-size frames instead. See [references/preview-recipes.md](references/preview-recipes.md).

## Variants

```swift
#Preview("Card · variants") {
    VariantStack {           // light, dark, AX3 Dynamic Type, German, Arabic RTL
        PlanCard(plan: .preview)
    }
}
```

`VariantStack` and `previewVariant(_:)` (in preview-recipes.md) set `\.colorScheme`, `\.dynamicTypeSize`, `\.locale` and `\.layoutDirection` per copy. Use `.preferredColorScheme(.dark)` only when the whole preview should be dark, since it affects the entire presentation. Localized strings render in the preview locale only if the String Catalog has that language.

## Design options workflow

When the user asks for "a few options" or the design isn't decided:

1. Add `enum DesignOption: String, CaseIterable, Identifiable` **nested in the component**, with 2–4 cases named by what they look like (`banner`, `ring`, `minimal`), not `option1`.
2. Add `var option: DesignOption = .<current favourite>` and `switch option` in `body`. Share data formatting above the switch so the options differ only in layout and style.
3. Preview them with real **and** stress data:

```swift
#Preview("PlanHeader · options", traits: .sizeThatFitsLayout,
         arguments: PlanHeader.DesignOption.allCases) { option in
    VStack(alignment: .leading, spacing: 20) {
        Text(option.rawValue.uppercased()).font(.caption.monospaced()).foregroundStyle(.secondary)
        PlanHeader(plan: .preview, option: option)
        PlanHeader(plan: .previewLongName, option: option)
    }
    .padding()
    .frame(width: 390)
}
```

4. Ask the user to pick (show them the preview names). **Don't ship more than one option.**
5. Clean-up, in order:
   - Delete the losing cases. The compiler then flags each dead `switch` branch and each call site that passed them, so fix those.
   - With one case left, delete the enum, the `option` property, the `switch` and the options preview, and keep the winning branch as `body`.
   - Grep for `DesignOption` and `.option(` to confirm nothing is left.
6. For larger alternatives (different structure, not just styling), use `private struct XOptionA/XOptionB` views with one named `#Preview` each, and delete the loser's type and preview together.

If an option becomes a **permanent** visual variant used in several places (compact vs. regular card), promote it to a style protocol instead (component-api.md).

## Mock data and fixtures

```swift
extension WorkoutPlan {
    static func mock(
        name: String = "Strength · 4 weeks",
        goal: Goal = .strength,
        weeks: Int = 4,
        completed: Int = 5,
        total: Int = 12
    ) -> WorkoutPlan {
        WorkoutPlan(id: UUID(), name: name, goal: goal, weeks: weeks,
                    completedSessions: completed, totalSessions: total)
    }

    static let preview = WorkoutPlan.mock()
    static let previewLongName = WorkoutPlan.mock(
        name: "Hypertrophy Push/Pull/Legs with Deload Week and Mobility Finishers")
}

extension Exercise { // @Model class: not Sendable
    @MainActor static var previewList: [Exercise] {
        [Exercise(name: "Back Squat", sets: 5, reps: 5), Exercise(name: "Bench Press", sets: 5, reps: 5)]
    }
}
```

- Put fixtures in `<Feature>/Preview/<Type>+Preview.swift` (or one `PreviewData.swift` per module). Tests can reuse `.mock(...)`.
- Fixtures must be deterministic: no `Date()` math that changes the layout day to day. Use fixed dates (`Date(timeIntervalSince1970: ...)`) for anything that's displayed.
- Images: assets in a `Preview Content` asset catalog, referenced only from previews.

## Keeping preview code out of release

- `#Preview` code is compiled in Release. Unused `static let preview` fixtures cost a few bytes, so **don't wrap every fixture in `#if DEBUG` by default.**
- Use `#if DEBUG` around **fixtures + previews together** when fixtures are large, embed secrets or test accounts, or pull in debug-only modules. If you gate the fixtures, gate the `#Preview`s that use them too, or the Release build fails.
- The **Development Assets** folder (`Preview Content`, `DEVELOPMENT_ASSET_PATHS`) is dropped from archives. Swift files in it make the archive fail if anything compiled in Release, including a `#Preview` body, references them. Keep only assets there. Fixtures go in normal source, gated if needed.
- Live clients must never run in previews. For code you can't inject, guard on `ProcessInfo.processInfo.environment["XCODE_RUNNING_FOR_PREVIEWS"] == "1"`. This is a last resort; environment injection comes first.

## Widgets and Live Activities

```swift
#Preview("Circular", as: .accessoryCircular) {
    ProgressWidget()
} timeline: {
    ProgressEntry(date: .now, done: 0, total: 5)
    ProgressEntry(date: .now, done: 5, total: 5)
}

#Preview("Lock Screen", as: .content, using: WorkoutAttributes.preview) {
    WorkoutLiveActivity()
} contentStates: {
    WorkoutAttributes.ContentState(exercise: "Back Squat", setIndex: 1)
}
```

Provide at least the empty, partial and complete entries for widgets. For Live Activities, preview `.content`, `.dynamicIsland(.compact)`, `.dynamicIsland(.expanded)` and `.dynamicIsland(.minimal)`.

## When a preview crashes or is slow

Open the canvas **diagnostics** (the error banner), then check in this order:

1. A singleton or live client touched at init (`.shared`, `URLSession`, `CKContainer`, `Purchases.configure`).
2. A missing environment object (`@Environment(Store.self)` without `.environment(store)`). Use the shared trait.
3. A SwiftData `@Query` without a container, or a non-in-memory container.
4. `fatalError`/force unwraps on files that don't exist in the preview bundle.
5. `@main App` init side effects. Previews of a view don't run them, so code that relies on them breaks.
6. Too much work: thousands of fixture rows, synchronous decoding of big JSON, real image downloads.

More recipes (device and size checks, sheets, navigation, `@Observable` seeding, UIKit, `#Playground`): [references/preview-recipes.md](references/preview-recipes.md).

## Related skills (optional)

- **design-system-skill**: tokens and themes the components and styles should read from.
- **adaptive-layouts-skill**: iPhone, iPad, Mac and Watch layout rules (previews here only check them).
- **swiftui-pro**: general SwiftUI review. **swiftdata-pro**: containers, `@Query` and models. **swift-concurrency-pro**: `Sendable`/`@MainActor` questions around fixtures and clients. **swift-testing-pro**: reusing `.mock(...)` in tests.

## Review checklist

- Unnamed `#Preview { }` blocks, or a single happy-path preview for a view with several states.
- `.environment(...)` / `.modelContainer(...)` chains copy-pasted across previews instead of a trait.
- A view model, a `.shared` singleton or a live client constructed inside a leaf view or a preview.
- `let _ = ...` hacks in a preview body to seed state. Use a fixture factory or an `init(state:)` seam.
- `.constant(...)` bindings on controls that should be interactive.
- Leftover `DesignOption` enums or `OptionA/OptionB` views after a decision.
- `static let` fixtures on `@Model` / non-`Sendable` classes.
- Swift fixture files inside `Preview Content`, or `#if DEBUG` fixtures used by ungated previews.
- Components with more than ~6 init parameters, or hard-coded colors and fonts instead of a style or tokens.
