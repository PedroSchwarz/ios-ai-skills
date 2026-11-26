# iPhone layouts in depth

## Sizes to test

| Device class (iOS 26+) | Portrait points | Notes |
|---|---|---|
| iPhone SE 2nd/3rd gen | 375 × 667 | Home button, no Dynamic Island, shortest screen. Hardest case in landscape at AX sizes. |
| iPhone 13 mini | 375 × 812 | Narrowest notch device. |
| iPhone 16e / 16 / 17 | ~390–402 wide | The "default" width most designs are drawn at. |
| Plus / Pro Max | ~428–440 wide | Regular width in landscape. |
| iPhone Duo outer / inner | 5.4" / 7.6" displays | Point sizes not published in the docs read for this skill; test in the Xcode 27.1 simulator. |
| Resizable scene (iOS 27) | any | iPhone Mirroring on macOS 27, iPhone apps on iPad. |

Don't encode any of these numbers in code. They are for picking simulators and preview sizes.

## Landscape (compact height)

- Treat `verticalSizeClass == .compact` as "very little height": collapse large headers, show charts and lists side by side, avoid `.presentationDetents([.medium])` sheets that leave a sliver.
- Fixed-height elements (hero images, calendars, progress rings) get a height relative to the container (`containerRelativeFrame(.vertical) { h, _ in h * 0.4 }`) or are hidden in compact height.
- Keyboard + landscape + accessibility text leaves almost nothing: forms must scroll (`Form`/`ScrollView`), and primary buttons belong in the toolbar or a `.safeAreaInset`, not pinned below a fixed stack.
- Don't lock to portrait to avoid the work. iPhone Duo's inner display ignores supported orientations, and resizable environments ignore them too.

## Dynamic Type

```swift
struct TaskBadge: View {
    @ScaledMetric(relativeTo: .body) private var iconSize: CGFloat = 20
    let title: String

    var body: some View {
        Label {
            Text(title)
        } icon: {
            Image(systemName: "flag.fill")
                .resizable()
                .scaledToFit()
                .frame(width: iconSize, height: iconSize)
        }
    }
}
```

- `dynamicTypeSize.isAccessibilitySize` → switch rows to vertical (`AnyLayout`), drop secondary decoration, let text wrap.
- Don't clamp with `.dynamicTypeSize(...DynamicTypeSize.large)` on content; it's acceptable only on tiny fixed chrome such as a badge count.
- ❌ `.frame(height: 44)` around text. ✅ `.frame(minHeight: 44)`.

## The `Layout` protocol

Equal-width buttons, falling back to a menu when they don't fit:

```swift
struct EqualWidthHStack: Layout {
    var spacing: CGFloat = 8

    func sizeThatFits(proposal: ProposedViewSize, subviews: Subviews, cache: inout ()) -> CGSize {
        guard !subviews.isEmpty else { return .zero }
        let maxSize = maxSubviewSize(subviews)
        let totalSpacing = spacing * CGFloat(subviews.count - 1)
        return CGSize(width: maxSize.width * CGFloat(subviews.count) + totalSpacing, height: maxSize.height)
    }

    func placeSubviews(in bounds: CGRect, proposal: ProposedViewSize, subviews: Subviews, cache: inout ()) {
        guard !subviews.isEmpty else { return }
        let maxSize = maxSubviewSize(subviews)
        let itemProposal = ProposedViewSize(width: maxSize.width, height: maxSize.height)
        var x = bounds.minX + maxSize.width / 2
        for subview in subviews {
            subview.place(at: CGPoint(x: x, y: bounds.midY), anchor: .center, proposal: itemProposal)
            x += maxSize.width + spacing
        }
    }

    private func maxSubviewSize(_ subviews: Subviews) -> CGSize {
        subviews.map { $0.sizeThatFits(.unspecified) }.reduce(.zero) {
            CGSize(width: max($0.width, $1.width), height: max($0.height, $1.height))
        }
    }
}

struct FilterBar: View {
    @Binding var filter: Int
    var body: some View {
        ViewThatFits(in: .horizontal) {
            EqualWidthHStack {
                Button("All") { filter = 0 }
                Button("Today") { filter = 1 }
                Button("Upcoming") { filter = 2 }
            }
            .buttonStyle(.bordered)
            Picker("Filter", selection: $filter) {
                Text("All").tag(0)
                Text("Today").tag(1)
                Text("Upcoming").tag(2)
            }
            .pickerStyle(.menu)
        }
    }
}
```

A custom `Layout` reports its ideal size honestly, so `ViewThatFits` can reject it. Use `cache` only when measuring is expensive, and implement `explicitAlignment` only if parents align on it.

## Safe areas and Liquid Glass

```swift
ScrollView {
    Text(note.body)
        .frame(maxWidth: 600)          // readable column on wide canvases
        .frame(maxWidth: .infinity)
        .padding()
}
.background { Color.indigo.opacity(0.2).ignoresSafeArea() }   // background only
.safeAreaInset(edge: .bottom) {
    Button("Start Focus") { start() }
        .buttonStyle(.glassProminent)
        .padding()
}
```

- Hero images under bars: `.backgroundExtensionEffect()` (iOS 26) mirrors/blurs the image into the safe area and under vertical bars.
- `ConcentricRectangle()` matches the display/container corner radius (iOS 26).
- `.scrollEdgeEffectStyle(_:for:)` adjusts the blur under bars; leave `.automatic` unless design says otherwise (iOS 27 changed its look).
- `.searchToolbarBehavior(.minimize)` collapses the search field into a button on compact width.

## Toolbars on iOS 27 (gate with `@available(iOS 27, *)`)

```swift
@available(iOS 27, *)
struct EditorToolbar: View {
    var body: some View {
        EditorCanvas()
            .toolbar {
                ToolbarItemGroup {
                    Button("Undo", systemImage: "arrow.uturn.backward") {}
                    Button("Redo", systemImage: "arrow.uturn.forward") {}
                }
                .visibilityPriority(.high)          // last to move into overflow

                ToolbarOverflowMenu {               // always in the "…" menu
                    Button("Export", systemImage: "square.and.arrow.up") {}
                    Button("Clear All", systemImage: "trash", role: .destructive) {}
                }

                ToolbarItem(placement: .topBarPinnedTrailing) {   // never hidden: Done, Save
                    Button("Done", systemImage: "checkmark") {}
                }
            }
            .toolbarMinimizationBehavior(.onScrollDown, for: .navigationBar)
    }
}
```

- Verified in the iOS 27.2 SDK: `visibilityPriority(_:)` (`.automatic/.low/.high`), `ToolbarOverflowMenu`, `.topBarPinnedTrailing`, `toolbarMinimizationBehavior(_:for:)` (the WWDC26 talk said "toolbarMinimizeBehavior"; the SDK name is `toolbarMinimizationBehavior`), `Tab(..., role: .prominent)` (a tab pinned at the trailing edge), `.defaultTabBarPlacement(.sidebar)`, `.presentationPlacement(_:)`.
- On iOS 26 fall back to plain `ToolbarItem`s; keep the iOS 26 path short so it still fits on a 375 pt screen.

## iPhone Duo (foldable)

**What's verified (Nov 2026):** iPhone Duo was announced Sep 9, 2026 and released Oct 23, 2026 with iOS 27.1 (MacRumors roundup). Apple's docs: "Preparing your app for iPhone Duo" (developer.apple.com/documentation/technologyoverviews), "Three steps to make your app shine on iPhone Duo" (developer.apple.com/iphone-duo/prepare), Tech Talk 111461, WWDC26 session 278. Every API below exists in the local iOS 27.2 SDK with `@available(anyAppleOS 27.1, *)`, i.e. gate with `if #available(iOS 27.1, *)`.

**Not available / not documented:** no hinge-angle or posture API (fold state appears only as reserved regions being active or inactive), no published per-pose size class table, no published point sizes. Don't invent them.

How the system behaves:
- **Outer display** behaves like other iPhones: compact × regular in portrait, compact × compact in landscape. It honors supported orientations, but support landscape: people prop it up like a tent.
- **Inner display** is regular × regular and **ignores supported orientations**. Show your iPad-style (split/sidebar) layout here; an iPhone-only app gets it too.
- Folding/unfolding moves the scene between displays and changes size classes. Keep state in models/`@SceneStorage` so the swap from compact to regular screen loses nothing.
- Bars can be drawn **vertically on the side** of the display (outer display; detail column of a split view; trailing sheets on the inner display). Navigation bars, toolbars and tab bars from `NavigationStack`/`NavigationSplitView`/`TabView` adapt automatically; custom bars don't.
- **SDK matters:** built with the iOS 26 SDK the app is letterboxed; iOS 27 SDK fills most of the inner display; iOS 27.1 SDK or later is edge-to-edge on both with vertical bars.

Primary/secondary content that splits around the fold:

```swift
@available(iOS 27.1, *)
struct NoteReader: View {
    var body: some View {
        ArrangementView {
            NoteBody()
        } secondary: {
            NoteOutline()
        }
        .arrangementViewStyle(.split.axes(.horizontal))   // side by side only when wider than tall
    }
}
```

`.split`: side by side when wide, stacked when tall, adjusted around the fold. `.overlay`: primary over secondary when flat; when half-folded the primary goes to the trailing/bottom half and the secondary to the leading/top half. Don't put an `ArrangementView` inside a `NavigationSplitView`, `List` or `ScrollView`.

Custom views that must avoid the fold or the camera:

```swift
@available(iOS 27.1, *)
struct FoldAwareCanvas: View {
    var body: some View {
        GeometryReader { proxy in
            let folds = proxy.reservedRegions(kind: .division)   // .occlusion for cameras
            ZStack(alignment: .topLeading) {
                Color.clear
                ForEach(folds) { region in
                    Color.red.opacity(0.2)                        // debug overlay; real code lays out around region.frame
                        .frame(width: region.frame.width, height: region.frame.height)
                        .offset(x: region.frame.minX, y: region.frame.minY)
                }
            }
        }
    }
}
```

`ReservedRegion` has `kind`, `frame`, `margins`, `isActive`; pass `options: .includeInactive` to also get the fold when the device is fully open.

Vertical bars:

```swift
@available(iOS 27.1, *)
struct DuoToolbar: View {
    @Environment(\.toolbarVerticalEdge) private var verticalEdge   // HorizontalEdge? — nil when bars are horizontal
    @State private var showSheet = false

    var body: some View {
        DetailContent(trailingBarSpace: verticalEdge == .trailing)
            .toolbar {
                ToolbarItem {
                    Button("Favorite", systemImage: "star") {}
                }
                .axisBehavior(.horizontalOnly)          // or .verticalPreferred
            }
            .sheet(isPresented: $showSheet) {
                ShareSheet()
                    .toolbarVerticalBehavior(.disabled) // keep this sheet's bar horizontal
                    .presentationPlacement(.center)     // iOS 27: .leading / .center / .trailing
            }
    }
}
```

Order bar items: navigation (Back/Close, `.cancellationAction`) first, then prominent actions (`.topBarPinnedTrailing` for Done). Items with a title but no icon, or with a custom view, are never shown vertically.

Testing: Xcode 27.1 → Device Hub → iPhone Duo simulator; open, close, half-fold, rotate, and drag the app into Split View on both sides. Xcode's "App Resizability" agent skill (`xcrun agent skills export`) finds `UIScreen.main`/orientation/idiom patterns.

## UIKit interop in SwiftUI apps

If a SwiftUI app still has UIKit pieces: scene lifecycle is required with the latest SDKs; replace `UIScreen.main` with `view.window?.windowScene?.screen`, screen scale with `traitCollection.displayScale` (`@Environment(\.displayScale)` in SwiftUI), and screen bounds with `view.bounds` or `windowScene.effectiveGeometry`.
