# Reusable component API

Goal: each visual decision lives in **one** place, components are cheap to preview in isolation, and call sites stay short. Every snippet compiles with Swift 6 language mode on iOS 26. Colors, spacing and fonts should come from your tokens (see **design-system-skill**, optional). Literals are used here to keep the snippets self-contained.

## Pick the right tool

| Need | Use |
|---|---|
| Show some data, with a couple of actions | A small `View` struct with `let` inputs + closure callbacks |
| Same decoration on many different views (card background, badge, shimmer) | `ViewModifier` + `View` extension |
| Caller supplies arbitrary content in fixed positions | Generic `@ViewBuilder` slots |
| Several visual families of the same component, chosen by context | `XStyle` protocol + environment key + `.xStyle(_:)` |
| More than ~5 parameters, or a group of options that travel together | A `Configuration` struct |
| One-off exploration of alternatives | A nested `DesignOption` enum (temporary; see SKILL.md) |

## 1. Small views, explicit inputs

```swift
struct PlanCard: View {
    let plan: WorkoutPlan
    var onStart: () -> Void = {}

    @Environment(\.planCardStyle) private var style

    var body: some View { /* see style section */ }
}
```

- `let` for data, `var` with a default for optional behavior (`onStart: () -> Void = {}`). This keeps previews down to one line: `PlanCard(plan: .preview)`.
- Pass the **model value** (`WorkoutPlan`), not five of its fields, once the component is about that model. Pass **primitives** (`title: String`, `value: Double`) for generic components that live in a shared design-system module.
- Pass closures for actions, never the view model. The parent decides what "start" means.
- Extract a subview struct, not a computed `some View` property, once a piece has its own inputs or state. It gets its own preview and its own invalidation.

```swift
// ❌ Leaf view reaches into app state; it can't be previewed without the whole app
struct PlanCard: View {
    @Environment(PlansModel.self) private var model
    let planID: UUID
    var body: some View { /* looks up plan in model, calls model.start(...) */ }
}

// ✅ Data in, events out
PlanCard(plan: plan) { router.startSession(for: plan) }
```

## 2. `ViewModifier` + `View` extension

```swift
struct CardBackground: ViewModifier {
    var cornerRadius: CGFloat = 16

    func body(content: Content) -> some View {
        content
            .padding()
            .background(.fill.tertiary, in: .rect(cornerRadius: cornerRadius))
    }
}

extension View {
    func cardBackground(cornerRadius: CGFloat = 16) -> some View {
        modifier(CardBackground(cornerRadius: cornerRadius))
    }
}
```

- Always expose a `View` extension, so call sites read `.cardBackground()` rather than `.modifier(CardBackground())`.
- Use a `ViewModifier` struct (rather than just an extension) only when it needs `@State`, `@Environment` or `@Namespace`. If it doesn't, a plain extension method that chains modifiers is enough.
- Preview modifiers on a stand-in: `#Preview(traits: .sizeThatFitsLayout) { Text("Hello").cardBackground() }`.

## 3. Slot APIs with `@ViewBuilder`

```swift
struct SectionCard<Header: View, Content: View, Footer: View>: View {
    @ViewBuilder var header: Header
    @ViewBuilder var content: Content
    @ViewBuilder var footer: Footer

    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            header.font(.headline)
            content
            footer.font(.footnote).foregroundStyle(.secondary)
        }
        .frame(maxWidth: .infinity, alignment: .leading)
        .cardBackground()
    }
}

extension SectionCard where Header == Text, Footer == EmptyView {
    init(_ title: LocalizedStringKey, @ViewBuilder content: () -> Content) {
        self.init(header: { Text(title) }, content: content, footer: { EmptyView() })
    }
}

// Call sites
SectionCard("This Week") {
    StatTile(.init(title: "Sessions", value: "4", systemImage: "flame"))
}
```

- Store builders as `@ViewBuilder var header: Header` (resolved once), not as closures, unless the content depends on a parameter (`(Item) -> Row`).
- Add **constrained convenience inits** for the common cases (`Header == Text`, `Footer == EmptyView`) instead of optional slots. That avoids `AnyView` and `Optional<some View>` juggling.
- `ContentBuilder` (Xcode 27) is the same type as `ViewBuilder`. Keep `@ViewBuilder` while the project still builds with Xcode 26.

## 4. Style protocol + environment (ButtonStyle-like)

Use this when a component has **several permanent looks** chosen by context (a list uses compact cards, the dashboard uses ring cards). It's how `ButtonStyle`, `LabelStyle` and `GaugeStyle` work.

```swift
struct PlanCardStyleConfiguration {
    let title: Text
    let subtitle: Text
    let progress: Double
    let action: () -> Void
}

@MainActor
protocol PlanCardStyle: Sendable {
    associatedtype Body: View
    @ViewBuilder func makeBody(configuration: Configuration) -> Body
    typealias Configuration = PlanCardStyleConfiguration
}

struct ProgressRingCardStyle: PlanCardStyle {
    func makeBody(configuration: Configuration) -> some View {
        Button(action: configuration.action) {
            HStack(spacing: 12) {
                Gauge(value: configuration.progress) { EmptyView() }
                    .gaugeStyle(.accessoryCircularCapacity)
                VStack(alignment: .leading, spacing: 2) {
                    configuration.title.font(.headline)
                    configuration.subtitle.font(.subheadline).foregroundStyle(.secondary)
                }
                Spacer(minLength: 0)
            }
            .padding()
            .background(.fill.tertiary, in: .rect(cornerRadius: 16))
        }
        .buttonStyle(.plain)
    }
}

struct CompactCardStyle: PlanCardStyle {
    func makeBody(configuration: Configuration) -> some View {
        Button(action: configuration.action) {
            VStack(alignment: .leading, spacing: 8) {
                configuration.title.font(.headline).lineLimit(2)
                ProgressView(value: configuration.progress)
                configuration.subtitle.font(.caption).foregroundStyle(.secondary)
            }
            .padding()
            .frame(maxWidth: .infinity, alignment: .leading)
            .glassEffect(.regular, in: .rect(cornerRadius: 16))
        }
        .buttonStyle(.plain)
    }
}

extension PlanCardStyle where Self == ProgressRingCardStyle {
    static var progressRing: Self { .init() }
}

extension PlanCardStyle where Self == CompactCardStyle {
    static var compact: Self { .init() }
}

extension EnvironmentValues {
    @Entry var planCardStyle: any PlanCardStyle = ProgressRingCardStyle()
}

extension View {
    func planCardStyle(_ style: some PlanCardStyle) -> some View {
        environment(\.planCardStyle, style)
    }
}

struct PlanCard: View {
    let plan: WorkoutPlan
    var onStart: () -> Void = {}

    @Environment(\.planCardStyle) private var style

    var body: some View {
        // The style is an existential from the environment: erase once, here.
        AnyView(style.makeBody(configuration: .init(
            title: Text(plan.name),
            subtitle: Text("\(plan.weeks) weeks · \(plan.goal.rawValue.capitalized)"),
            progress: plan.progress,
            action: onStart
        )))
    }
}
```

Usage and preview:

```swift
List(plans) { PlanCard(plan: $0) }
    .planCardStyle(.compact)          // whole subtree

#Preview("PlanCard · styles", traits: .sizeThatFitsLayout) {
    VStack(spacing: 16) {
        PlanCard(plan: .preview).planCardStyle(.progressRing)
        PlanCard(plan: .preview).planCardStyle(.compact)
    }
    .padding()
}
```

Design notes:
- The **configuration** holds what the component *means* (title, progress, action). The **style** decides how it *looks*. Adding a style never touches `PlanCard` or its call sites.
- Pass `Text` (not `String`) in the configuration, so callers keep localization and inline formatting.
- `@MainActor` on the protocol + `Sendable` lets the existential live in `EnvironmentValues` under Swift 6 strict concurrency.
- The single `AnyView` at the component boundary is the price of an environment-selected style. It's fine for leaf components. For hot paths with thousands of rows, use a generic `planCardStyle<S: PlanCardStyle>` on a container that's concrete at compile time instead.
- Promote a winning `DesignOption` to a style **only** when more than one look must survive.

## 5. Configuration structs instead of giant inits

```swift
struct StatTile: View {
    struct Configuration: Equatable, Sendable {
        var title: LocalizedStringResource  // Sendable, unlike LocalizedStringKey
        var value: String
        var systemImage: String
        var tint: Color = .accentColor
        var trend: Trend? = nil

        enum Trend: Equatable, Sendable { case up, down }
    }

    let configuration: Configuration

    init(_ configuration: Configuration) { self.configuration = configuration }

    var body: some View {
        VStack(alignment: .leading, spacing: 4) {
            Label(configuration.title, systemImage: configuration.systemImage)
                .font(.caption)
                .foregroundStyle(configuration.tint)
            HStack(alignment: .firstTextBaseline) {
                Text(configuration.value).font(.title2.bold()).monospacedDigit()
                if let trend = configuration.trend {
                    Image(systemName: trend == .up ? "arrow.up.right" : "arrow.down.right")
                        .foregroundStyle(trend == .up ? .green : .red)
                        .accessibilityLabel(trend == .up ? "Up" : "Down")
                }
            }
        }
        .frame(maxWidth: .infinity, alignment: .leading)
        .cardBackground()
    }
}
```

```swift
// ❌ 9 positional-ish parameters, every new option breaks every call site
StatTile(title: "Sessions", value: "12", icon: "flame", tint: .orange, trend: .up,
         showsBorder: true, compact: false, cornerRadius: 12, onTap: nil)

// ✅ Defaults in one place; fixtures can be stored and reused
StatTile(.init(title: "Sessions", value: "12", systemImage: "flame", trend: .up))
```

- `Equatable` configurations make diffing cheap and let you store fixtures: `extension StatTile.Configuration { static let preview = ... }`.
- Styling knobs that are really about the *look* (corner radius, border, compactness) belong in a style or in tokens, not in the configuration.
- In a `Sendable` configuration, use `LocalizedStringResource` for strings. `LocalizedStringKey` explicitly isn't `Sendable` in the iOS 27 SDK.

## 6. Making components easy to edit

1. **One file per component**: the component, its style protocol and its built-in styles, then its previews at the bottom. The canvas opens right next to the only code that changes.
2. **Tokens, not literals**: spacing, radii, colors and fonts come from the design system, so restyling the app touches one file (**design-system-skill**).
3. **Named stress fixtures** (`.previewLongName`, `.previewZero`, `.previewHuge`) on the model, reused by every component that shows it.
4. **A component catalog preview** for a module: one `#Preview("Catalog")` that stacks every public component in its default state. Scan it after any token change.
5. **Accessibility is part of the API**: decorative images get `.accessibilityHidden(true)`, and composite rows use `.accessibilityElement(children: .combine)` where the parts read as one unit. Preview at `.accessibility3` (VariantStack) to catch truncation.
6. **No AnyView beyond style boundaries**, no `GeometryReader` in leaf components unless the layout really depends on size (**adaptive-layouts-skill**), and no `onAppear` network calls in components.

## Review checklist

- Leaf views reading `@Environment(SomeModel.self)` or singletons instead of taking values.
- More than ~5 init parameters with no configuration struct, or `Bool` flags that select a look (use a style).
- `.modifier(X())` at call sites with no `View` extension.
- Optional slots (`header: (() -> AnyView)?`) instead of generic slots + constrained inits.
- Style protocols without `@MainActor`/`Sendable`, which fail when stored in `EnvironmentValues` under Swift 6.
- A component without a preview that shows its long-text and AX-size behavior.
