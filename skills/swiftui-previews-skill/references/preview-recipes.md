# Preview recipes

Every snippet compiles with Xcode 27.2 / Swift 6 language mode against `arm64-apple-ios26.0`. They share these types: `WorkoutPlan` (a `Sendable` struct with `.mock(...)`), `Exercise` (a SwiftData `@Model`), `LoadState<Value>` and `PlanClient` (a protocol injected through `@Entry var planClient`).

## Project layout

```
Features/Plans/
  PlansScreen.swift            // environment + model + .task
  PlanListContent.swift        // pure: state in, view out (+ its #Previews)
  Components/PlanCard.swift    // + its #Previews
  Preview/WorkoutPlan+Preview.swift
Shared/Preview/
  PreviewSupport.swift         // PreviewModifiers, PreviewTrait extensions, VariantStack
  PreviewClients.swift         // PreviewPlanClient, ...
Preview Content/
  Preview Assets.xcassets      // images used only by previews (no Swift here)
```

## Preview clients

```swift
protocol PlanClient: Sendable {
    func plans() async throws -> [WorkoutPlan]
}

extension EnvironmentValues {
    // Live by default; previews and tests override it.
    @Entry var planClient: any PlanClient = LivePlanClient()
}

struct PreviewPlanClient: PlanClient {
    var result: Result<[WorkoutPlan], any Error> = .success(WorkoutPlan.previewList)
    var delay: Duration = .zero

    func plans() async throws -> [WorkoutPlan] {
        if delay > .zero { try await Task.sleep(for: delay) }
        return try result.get()
    }
}
```

`Task.sleep` inside an async client is fine because it doesn't block the canvas. A synchronous `Thread.sleep` or a blocking semaphore does.

## Screen + Content split with a model seam

```swift
@MainActor @Observable
final class PlansModel {
    private(set) var state: LoadState<[WorkoutPlan]> = .loading
    private let client: any PlanClient

    init(client: any PlanClient) { self.client = client }

    /// Preview/test seam: start in a given state without calling the client.
    init(state: LoadState<[WorkoutPlan]>, client: any PlanClient = PreviewPlanClient()) {
        self.state = state
        self.client = client
    }

    func load() async {
        state = .loading
        do {
            let plans = try await client.plans()
            state = plans.isEmpty ? .empty : .loaded(plans)
        } catch {
            state = .failed(error.localizedDescription)
        }
    }
}

struct PlansScreen: View {
    @Environment(\.planClient) private var client
    @State private var model: PlansModel?

    var body: some View {
        PlanListContent(state: model?.state ?? .loading) {
            Task { await model?.load() }
        }
        .navigationTitle("Plans")
        .task {
            let model = PlansModel(client: client)
            self.model = model
            await model.load()
        }
    }
}
```

Seeding an `@Observable` model in a preview:

```swift
#Preview("Model · failed state") {
    @Previewable @State var model = PlansModel(state: .failed("Server unavailable"))
    PlanListContent(state: model.state)
}

#Preview("Model · loads via client") {
    @Previewable @State var model = PlansModel(client: PreviewPlanClient(delay: .seconds(1)))
    PlanListContent(state: model.state)
        .task { await model.load() }
}
```

```swift
// ❌ Side-effect hacks in the preview body
#Preview {
    let vm = CreatePlanViewModel()
    let _ = vm.applySplit(WorkoutTemplates.gymStrengthPPL3Day)
    let _ = { vm.planName = "Strength 1 Month Plan" }()
    ConfigureDaysStep(viewModel: vm)
}

// ✅ A named factory on the model (it doubles as a test fixture). Sketch against an app type:
extension CreatePlanViewModel {
    @MainActor static func preview(name: String = "Strength 1 Month Plan") -> CreatePlanViewModel {
        let model = CreatePlanViewModel()
        model.applySplit(WorkoutTemplates.gymStrengthPPL3Day)
        model.planName = name
        return model
    }
}
#Preview("Configure days") { ConfigureDaysStep(viewModel: .preview()) }
```

## App-wide environment in one trait

```swift
// Shared context: expensive things built ONCE per modifier type and reused by every
// preview that uses it. Don't mutate it per preview: all `AppPreview` traits share it.
struct AppPreviewContext {
    let container: ModelContainer
    let profile: ProfileStore
}

struct AppPreview: PreviewModifier {
    // Per-preview variation lives in modifier properties, not in the shared context.
    var isPro = false

    static func makeSharedContext() async throws -> AppPreviewContext {
        let defaults = UserDefaults(suiteName: "preview.\(UUID().uuidString)")!
        let profile = ProfileStore(defaults: defaults)
        profile.completeOnboarding(name: "Pedro")
        return AppPreviewContext(
            container: try ModelContainer(for: Exercise.self,
                                          configurations: ModelConfiguration(isStoredInMemoryOnly: true)),
            profile: profile
        )
    }

    func body(content: Content, context: AppPreviewContext) -> some View {
        content
            .modelContainer(context.container)
            .environment(context.profile)
            .environment(SubscriptionStore(listen: false, isPro: isPro))
            .environment(\.planClient, PreviewPlanClient())
    }
}

extension PreviewTrait where T == Preview.ViewTraits {
    @MainActor static var app: Self { .modifier(AppPreview()) }
    @MainActor static var appPro: Self { .modifier(AppPreview(isPro: true)) }
}

#Preview("Greeting", traits: .app) { GreetingView() }
#Preview("Greeting · Pro", traits: .appPro) { GreetingView() }
```

- `makeSharedContext()` is `async throws` and `@MainActor`, so you can seed `@MainActor` stores and insert SwiftData models there. A thrown error shows up in the canvas diagnostics.
- Stores created in `body(content:context:)` are recreated whenever the modifier body re-evaluates. That's fine for cheap, stateless preview stores. Anything that must keep state belongs in the shared context.
- Use a throwaway `UserDefaults(suiteName:)`, never `.standard`. Previews otherwise read and write the real app's defaults on the simulator.
- **Xcode 27.0 beta known issue** (Apple forums thread 832001, FB23041713): in-memory SwiftData containers sometimes rendered without data. If seeded data doesn't show, check that you insert into `container.mainContext` inside `makeSharedContext()`, and verify in the Simulator before you start debugging the view.

## Combining traits

```swift
extension PreviewTrait where T == Preview.ViewTraits {
    /// Component canvas: hug content, app environment.
    @MainActor static var component: Self { .init(.sizeThatFitsLayout, .previewEnvironment) }
}

#Preview("Card", traits: .component) { PlanCard(plan: .preview) }
#Preview("Screen", traits: .landscapeLeft, .previewEnvironment) { NavigationStack { PlansScreen() } }
```

Built-in view traits: `.defaultLayout`, `.sizeThatFitsLayout`, `.fixedLayout(width:height:)`, `.portrait`, `.portraitUpsideDown`, `.landscapeLeft`, `.landscapeRight`, `.assistiveAccess` (iOS 26) and `.modifier(_:)`.

## Variants in code

There are no traits for color scheme, Dynamic Type, locale or RTL. The canvas Variants menu (Color Scheme, Orientation and Dynamic Type variants) is fine for a quick look. When a variant must stay visible in review, encode it:

```swift
struct PreviewVariant: Identifiable, Sendable {
    let id: String
    var colorScheme: ColorScheme = .light
    var dynamicType: DynamicTypeSize = .large
    var locale = Locale(identifier: "en_US")
    var layoutDirection: LayoutDirection = .leftToRight

    static let light = PreviewVariant(id: "Light")
    static let dark = PreviewVariant(id: "Dark", colorScheme: .dark)
    static let xxxLarge = PreviewVariant(id: "AX3", dynamicType: .accessibility3)
    static let german = PreviewVariant(id: "de", locale: Locale(identifier: "de_DE"))
    static let arabicRTL = PreviewVariant(id: "ar RTL", locale: Locale(identifier: "ar"),
                                          layoutDirection: .rightToLeft)

    static let all: [PreviewVariant] = [.light, .dark, .xxxLarge, .german, .arabicRTL]
}

extension View {
    func previewVariant(_ variant: PreviewVariant) -> some View {
        padding()
            .background(Color(.systemBackground)) // resolves per color scheme below
            .environment(\.colorScheme, variant.colorScheme)
            .environment(\.dynamicTypeSize, variant.dynamicType)
            .environment(\.locale, variant.locale)
            .environment(\.layoutDirection, variant.layoutDirection)
    }
}

/// Stacks labelled renderings of the same content, one per variant.
struct VariantStack<Content: View>: View {
    var variants: [PreviewVariant] = PreviewVariant.all
    @ViewBuilder var content: () -> Content

    var body: some View {
        ScrollView {
            VStack(alignment: .leading, spacing: 16) {
                ForEach(variants) { variant in
                    VStack(alignment: .leading, spacing: 4) {
                        Text(variant.id).font(.caption.monospaced()).foregroundStyle(.secondary)
                        content().previewVariant(variant)
                    }
                }
            }
            .padding()
        }
    }
}
```

Or give each variant its own tile with `#Preview("Card · variants", arguments: PreviewVariant.all) { PlanCard(plan: .preview).previewVariant($0) }`.

Notes:
- Translated text appears only if the String Catalog contains that language. Otherwise you test layout direction and formatting, not copy. For a length stress test without translations, use a long-text fixture or the scheme's pseudo-language options in the Simulator.
- `.preferredColorScheme(.dark)` changes the whole presentation, so it can't be used to put light and dark side by side.

## Single-tile state grid

```swift
#Preview("List · states (grid)") {
    ScrollView(.horizontal) {
        HStack(alignment: .top, spacing: 16) {
            ForEach(PlanListPreviewState.allCases, id: \.self) { item in
                PlanListContent(state: item.state)
                    .frame(width: 320, height: 480)
                    .border(.separator)
                    .overlay(alignment: .topLeading) {
                        Text(item.rawValue).font(.caption2.monospaced()).padding(4)
                    }
            }
        }
        .padding()
    }
}
```

## Sizes and devices

- Choose the device in the canvas device picker. `#Preview` has no device parameter. Don't reach for `.previewDevice`: it dates from the deprecated `PreviewProvider` era.
- In Xcode 27, drag the live preview's resize handles to check how the layout reflows. Do this for every screen that has to work on iPad split widths.
- Use `.fixedLayout(width:height:)` for widgets-in-app, cells and tiles with a known slot size. Use `.sizeThatFitsLayout` for components.
- Layout decisions themselves (size classes, `ViewThatFits`, split views) are covered in **adaptive-layouts-skill**.

## Design options: full example

```swift
// Design options live next to the component, behind one enum.
// Deleting a loser = delete its case + its switch branch; the compiler finds the rest.

struct PlanHeader: View {
    enum DesignOption: String, CaseIterable, Identifiable {
        case banner      // A: full-width tinted banner
        case ring        // B: progress ring left, text right
        case minimal     // C: title + thin bar
        var id: Self { self }
    }

    let plan: WorkoutPlan
    var option: DesignOption = .ring   // the chosen default once decided

    var body: some View {
        switch option {
        case .banner:
            VStack(alignment: .leading, spacing: 6) {
                Text(plan.name).font(.title2.bold())
                Text("\(plan.completedSessions) of \(plan.totalSessions) sessions")
                    .font(.subheadline)
            }
            .frame(maxWidth: .infinity, alignment: .leading)
            .padding()
            .foregroundStyle(.white)
            .background(.tint, in: .rect(cornerRadius: 20))
        case .ring:
            HStack(spacing: 16) {
                Gauge(value: plan.progress) {
                    EmptyView()
                } currentValueLabel: {
                    Text(plan.progress, format: .percent.precision(.fractionLength(0)))
                }
                .gaugeStyle(.accessoryCircularCapacity)
                Text(plan.name).font(.title3.bold())
                Spacer(minLength: 0)
            }
        case .minimal:
            VStack(alignment: .leading, spacing: 8) {
                Text(plan.name).font(.headline)
                ProgressView(value: plan.progress).tint(.secondary)
            }
        }
    }
}

// One canvas tile per option, each with real + stress data.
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

// Comparing in one tile (e.g. for a screenshot to share).
#Preview("PlanHeader · side by side") {
    ScrollView(.horizontal) {
        HStack(alignment: .top, spacing: 24) {
            ForEach(PlanHeader.DesignOption.allCases) { option in
                VStack(alignment: .leading) {
                    Text(option.rawValue).font(.caption.monospaced())
                    PlanHeader(plan: .preview, option: option)
                }
                .frame(width: 320)
            }
        }
        .padding()
    }
}

// Option B: options as separate private views, compared via named previews.
private struct PlanSummaryOptionA: View {
    let plan: WorkoutPlan
    var body: some View { Label(plan.name, systemImage: "figure.run").font(.headline) }
}

private struct PlanSummaryOptionB: View {
    let plan: WorkoutPlan
    var body: some View {
        LabeledContent(plan.name, value: plan.progress, format: .percent.precision(.fractionLength(0)))
    }
}

#Preview("Summary · A", traits: .sizeThatFitsLayout) { PlanSummaryOptionA(plan: .preview).padding() }
#Preview("Summary · B", traits: .sizeThatFitsLayout) { PlanSummaryOptionB(plan: .preview).padding() }
```

Once the user picks `ring`, the code collapses to: `struct PlanHeader: View { let plan: WorkoutPlan; var body: some View { HStack { ... } } }`. Delete the enum, the switch, the `option` parameter and both options previews in the same commit.

## Sheets and navigation context

```swift
#Preview("Sheet presentation") {
    Color.clear.sheet(isPresented: .constant(true)) {
        NavigationStack {
            PlanListContent(state: .loaded(WorkoutPlan.previewList)).navigationTitle("Pick a Plan")
        }
        .presentationDetents([.medium, .large])
    }
}
```

Wrap any view that sets `.navigationTitle` or `.toolbar` in a `NavigationStack` in its preview. Without one, those don't render.

## UIKit

```swift
#Preview("UIKit label", traits: .sizeThatFitsLayout) {
    let label = LegacyBadgeView()
    label.text = "PRO"
    return label
}

#Preview("UIKit VC") {
    UIHostingController(rootView: PlanCard(plan: .preview).padding())
}
```

UIKit also has `#Preview(_:traits:arguments:)` for `UIView` / `UIViewController` (iOS 26).

## Widgets and Live Activities

```swift
#Preview("Circular", as: .accessoryCircular) {
    ProgressWidget()
} timeline: {
    ProgressEntry(date: .now, done: 0, total: 5)
    ProgressEntry(date: .now, done: 3, total: 5)
    ProgressEntry(date: .now, done: 5, total: 5)
}

extension WorkoutAttributes {
    static let preview = WorkoutAttributes(planName: "Strength")
}

#Preview("Lock Screen", as: .content, using: WorkoutAttributes.preview) {
    WorkoutLiveActivity()
} contentStates: {
    WorkoutAttributes.ContentState(exercise: "Back Squat", setIndex: 1)
    WorkoutAttributes.ContentState(exercise: "Back Squat", setIndex: 5)
}

#Preview("Island compact", as: .dynamicIsland(.compact), using: WorkoutAttributes.preview) {
    WorkoutLiveActivity()
} contentStates: {
    WorkoutAttributes.ContentState(exercise: "Bench", setIndex: 2)
}
```

The canvas steps through the entries and content states, which animates the transitions between them. WidgetKit also has `#Preview(as:widget:timelineProvider:)` for running the real provider. Only use it if the provider reads nothing live.

## Runtime guard (last resort)

```swift
enum RuntimeEnvironment {
    static var isRunningForPreviews: Bool {
        ProcessInfo.processInfo.environment["XCODE_RUNNING_FOR_PREVIEWS"] == "1"
    }
}
```

Use it only at the app boundary for SDKs you can't inject (analytics or purchase SDK setup in a shared init). Never branch UI on it.

## Non-UI iteration: `#Playground` (Xcode 26+)

```swift
import Playgrounds

#Playground {
    let plan = WorkoutPlan.mock(completed: 3, total: 12)
    plan.progress
}
```

Use it for formatters, parsers and fixture factories. Each expression gets a result in the canvas. Like `#Preview`, it's compiled in all configurations.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| "Cannot preview in this file" after a model change | A stale build of the app target | Clean the build folder, then make sure the scheme builds for the selected simulator. |
| Crash: missing `Observable` object | `@Environment(Store.self)` not provided | Add it to the shared trait. |
| Crash in a SwiftData `@Query` | No container, or an on-disk container | Use the `.sampleExercises`-style trait with `isStoredInMemoryOnly: true`. |
| Preview shows real user data | `UserDefaults.standard` / app group / iCloud used | Use a throwaway suite and preview clients. |
| Slow updates (> 2 s) | Huge fixtures, synchronous decode, image downloads, big view files | Trim fixtures, split the file, and move components into a separate framework or package so they compile faster. |
| Blank tile for a `.navigationTitle` view | No navigation container | Wrap it in a `NavigationStack`. |
