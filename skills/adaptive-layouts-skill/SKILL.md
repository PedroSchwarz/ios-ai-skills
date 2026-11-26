---
name: adaptive-layouts-skill
description: Adaptive SwiftUI layouts, iPhone first, plus iPad, Mac and Apple Watch layouts only for targets the project has. Covers detecting platforms from project.pbxproj, size classes, ViewThatFits, AnyLayout, the Layout protocol, onGeometryChange, safe areas, Dynamic Type sizes, Liquid Glass tab bars and toolbars, iPhone Duo APIs (ArrangementView, reservedRegions), NavigationSplitView, iPad windows and commands, macOS Settings/MenuBarExtra/window sizing, watchOS vertical pages, and one shared model across platform views. Use when a screen must work on several iPhone sizes or orientations, when adding iPad/Mac/Watch support, or when a layout breaks in landscape, at large text sizes or on iPhone Duo. Trigger on size class, landscape, iPhone SE, Pro Max, iPhone Duo, foldable, ViewThatFits, AnyLayout, GeometryReader, onGeometryChange, NavigationSplitView, sidebarAdaptable, iPad, commands, MenuBarExtra, watchOS, verticalPage, `#if os`.
---

# Adaptive layouts (iPhone first, then iPad, Mac, Watch)

Baseline: Swift 6 language mode, strict concurrency, **iOS 26 / iPadOS 26 / macOS 26 / watchOS 26 minimum**, built with Xcode 27 (iOS 27 SDK). APIs newer than the deployment target are marked and must be gated with `if #available` / `@available`. Every snippet here was type-checked against the iOS 27.2, macOS 27 and watchOS 27 SDKs.

**Layout responds to the space you're given, never to the device you think you're on.** iOS 27 made every iPhone app resizable (iPhone Mirroring, iPhone apps on iPad), and iPhone Duo puts compact and regular size classes on one phone. An `idiom == .phone` or `UIScreen.main.bounds` check is now a bug.

## Step 0: detect the platforms, then build only those

Read the project before writing any layout code. Add iPad/Mac/Watch layouts **only** for targets that exist.

```sh
P=$(ls -d *.xcodeproj | head -1)/project.pbxproj
grep -hE "SUPPORTED_PLATFORMS|SDKROOT|TARGETED_DEVICE_FAMILY|SUPPORTS_MACCATALYST|SUPPORTS_MAC_DESIGNED_FOR_IPHONE_IPAD|_DEPLOYMENT_TARGET" "$P" | sort -u
grep -h "productType" "$P" | sort -u
```

| Setting | Means |
|---|---|
| `TARGETED_DEVICE_FAMILY = 1` | iPhone only. Still handle landscape, all iPhone widths, resizing (iOS 27) and iPhone Duo. |
| `TARGETED_DEVICE_FAMILY = "1,2"` | iPhone + iPad. Regular-width layouts are required (see [ipad.md](references/ipad.md)). |
| `TARGETED_DEVICE_FAMILY = 4` / `SDKROOT = watchos` | Watch app target (see [watchos.md](references/watchos.md)). |
| `SUPPORTED_PLATFORMS` contains `macosx`, or a target with `SDKROOT = macosx` | Native Mac (multiplatform target or separate Mac target), see [macos.md](references/macos.md). |
| `SUPPORTS_MACCATALYST = YES` | Mac Catalyst: the iOS code runs as a Mac app with `#if targetEnvironment(macCatalyst)`. Treat it as iPad layout plus Mac menu/commands. |
| `SUPPORTS_MAC_DESIGNED_FOR_IPHONE_IPAD` missing or `YES` | "Designed for iPad/iPhone" on Apple silicon Macs: the unmodified iOS binary in a resizable Mac window. No Mac-specific code, but layouts must resize. |
| `com.apple.product-type.app-extension` with WidgetKit | Widgets/complications: sizes come from `widgetFamily`, not size classes. |

Also check `Info.plist` for `UIApplicationSupportsMultipleScenes` (iPad multiple windows) and `UIRequiresFullScreen` (deprecated on iPadOS 26; on iOS 27 it gives discrete resizing that honors supported orientations, it no longer opts out). Tuist/XcodeGen projects: read `Project.swift` / `project.yml` instead. Example: ClearFlow has an iOS target (`"1,2"`), a widget extension and a watchOS target, and no Mac target, so it needs iPhone + iPad + Watch layouts and nothing Mac-specific beyond Designed-for-iPad resizing.

## Rules

1. **Size classes pick the structure; available space picks the details.**
   - `horizontalSizeClass == .compact` → single-column stack navigation. `.regular` → sidebar/split/multi-column.
   - `verticalSizeClass == .compact` → iPhone landscape (and iPhone Duo outer display in landscape): put side-by-side what was stacked, shrink headers, avoid tall fixed elements.
   - Within a structure, size by the container: `ViewThatFits`, `containerRelativeFrame`, `onGeometryChange`, flexible frames.
   - ❌ `horizontalSizeClass == .regular` means iPad. On iOS 27 an iPhone app can be regular-width (iPhone Duo inner display, iPhone app on iPad).
2. **Never lay out from the device:** no `UIDevice.current.userInterfaceIdiom`, `UIScreen.main`, `UIDevice.current.orientation`, `interfaceOrientation`, or hard-coded heights like `bounds.height == 844`. Orientation is a preference that resizable environments ignore. Compare width and height of your container when you need its shape.
3. **Prefer system containers.** `NavigationSplitView`, `TabView` (`.sidebarAdaptable`), `NavigationStack`, `List`, `Form`, sheets and the toolbar adapt to every size, to iPhone Duo's fold and camera, and to vertical bars. Custom chrome loses all of that.
4. **Switch layouts without losing state:** `AnyLayout(HStackLayout())` ↔ `AnyLayout(VStackLayout())` keeps child identity (scroll position, focus, `@State`). An `if/else` that swaps `HStack` for `VStack` rebuilds the subtree.
5. **`ViewThatFits` for "pick the first variant that fits"** (button row → stacked buttons → menu). Give it a constrained axis (`in: .horizontal`). It measures every child's ideal size, so keep children cheap and never put a lazy list inside.
6. **Measure with `onGeometryChange`, not `GeometryReader`.** `GeometryReader` is greedy (takes all proposed space) and re-runs the whole closure. `onGeometryChange(for:of:action:)` reads one value into `@State` without affecting layout. Keep `GeometryReader` for iPhone Duo reserved regions (API lives on `GeometryProxy`) and for drawing.
7. **Proportional sizing with `containerRelativeFrame`** (carousels, "half the width" cards, grid columns per size class) instead of measuring the screen.
8. **Write a custom `Layout`** when no stack/grid expresses it (equal-width buttons, flow/tag layout, radial). It works with `AnyLayout` and `ViewThatFits`.
9. **Safe areas:** foreground content (text, controls) stays inside; backgrounds extend with `.ignoresSafeArea()` / `.backgroundExtensionEffect()`. Insets can be asymmetric (iPhone Duo camera, vertical bars, landscape Dynamic Island): never assume leading == trailing. Use `.safeAreaInset(edge:)` / `.safeAreaBar(edge:)` for bars you add.
10. **Dynamic Type up to AX5 on every screen.** Switch horizontal rows to vertical when `dynamicTypeSize.isAccessibilitySize`, allow multiline text (no fixed heights, no `lineLimit(1)` on primary text), scale custom sizes with `@ScaledMetric`. Test the smallest iPhone in landscape at AX5: it is the hardest combination.
11. **Readable width on big canvases:** cap text columns (`.frame(maxWidth: 600)` inside a full-width frame) on iPad, iPhone Duo inner display and Mac instead of stretching lines across 1000 pt.
12. **Liquid Glass bars (iOS 26):** let the system draw bars. Use `TabView` with `Tab`, `Tab(role: .search)`, `.tabViewStyle(.sidebarAdaptable)`, `.tabBarMinimizeBehavior(.onScrollDown)`, `.tabViewBottomAccessory`, `ToolbarSpacer`, `.buttonStyle(.glass/.glassProminent)`. Don't add opaque backgrounds behind bars or hand-rolled tab bars.
13. **Give every toolbar item a title and an SF Symbol** (`Button("Add", systemImage: "plus")`). Icon-only items look the same today, but on iPhone Duo vertical bars and overflow menus the system needs both, and items without an icon are never shown vertically.
14. **One model, platform-specific views.** Share `@Observable` models, view models and small leaf views; write separate screens per form factor where the structure differs (see **Architecture**). Use `#if os(...)` for small differences inside shared files, separate files when a whole view differs.
15. **Preview every form factor you ship:** smallest iPhone, Pro Max landscape, AX5, iPad split, iPhone Duo (Xcode 27.1 simulator) and Watch 41 mm. Xcode 27 previews have resize handles. The optional swiftui-previews-skill covers preview setup.

## Core patterns

Structure from size classes, arrangement from `AnyLayout` (keeps identity across rotation):

```swift
struct StatsRow: View {
    @Environment(\.horizontalSizeClass) private var horizontalSizeClass
    @Environment(\.verticalSizeClass) private var verticalSizeClass
    @Environment(\.dynamicTypeSize) private var dynamicTypeSize

    let done: Int
    let total: Int

    private var layout: AnyLayout {
        if dynamicTypeSize.isAccessibilitySize {
            AnyLayout(VStackLayout(alignment: .leading, spacing: 12))
        } else if verticalSizeClass == .compact || horizontalSizeClass == .regular {
            AnyLayout(HStackLayout(spacing: 16))
        } else {
            AnyLayout(VStackLayout(alignment: .leading, spacing: 12))
        }
    }

    var body: some View {
        layout {
            StatTile(title: "Done", value: done)
            StatTile(title: "Open", value: total - done)
        }
        .animation(.default, value: verticalSizeClass)
    }
}
```

Fallback chain with `ViewThatFits`:

```swift
ViewThatFits(in: .horizontal) {
    HStack {
        Button("Complete", systemImage: "checkmark", action: onComplete)
        Button("Snooze", systemImage: "clock", action: onSnooze)
    }
    VStack(alignment: .leading) {
        Button("Complete", systemImage: "checkmark", action: onComplete)
        Button("Snooze", systemImage: "clock", action: onSnooze)
    }
    Menu("Actions", systemImage: "ellipsis.circle") {
        Button("Complete", systemImage: "checkmark", action: onComplete)
        Button("Snooze", systemImage: "clock", action: onSnooze)
    }
}
```

Measure one value instead of wrapping in `GeometryReader`:

```swift
// ❌ GeometryReader { proxy in LazyVGrid(columns: columns(for: proxy.size.width)) { ... } }
// ✅
@State private var width: CGFloat = 0
private var columnCount: Int { max(1, Int(width / 170)) }

var body: some View {
    LazyVGrid(columns: Array(repeating: GridItem(.flexible(), spacing: 12), count: columnCount), spacing: 12) {
        ForEach(items) { cell($0) }
    }
    .onGeometryChange(for: CGFloat.self) { proxy in
        proxy.size.width
    } action: { newWidth in
        width = newWidth
    }
}
```

Proportional cards that page:

```swift
ScrollView(.horizontal) {
    LazyHStack(spacing: 12) {
        ForEach(projects, id: \.self) { name in
            ProjectCard(name: name)
                .containerRelativeFrame(.horizontal, count: horizontalSizeClass == .regular ? 3 : 1, spacing: 12)
        }
    }
    .scrollTargetLayout()
}
.scrollTargetBehavior(.viewAligned)
.contentMargins(.horizontal, 16, for: .scrollContent)
```

Liquid Glass tab bar that becomes a sidebar on regular width:

```swift
TabView(selection: $tab) {
    Tab("Tasks", systemImage: "checklist", value: AppTab.tasks) { TasksScreen() }
    Tab("Projects", systemImage: "folder", value: AppTab.projects) { ProjectsScreen() }
    Tab(value: AppTab.search, role: .search) { SearchScreen() }
}
.tabViewStyle(.sidebarAdaptable)
.tabBarMinimizeBehavior(.onScrollDown)
.tabViewBottomAccessory { NowPlayingBar() } // read \.tabViewBottomAccessoryPlacement for .inline vs .expanded
```

The `Layout` protocol (equal-width buttons, Dynamic-Type safe with `ViewThatFits`) and the iOS 27 toolbar APIs are in [iphone.md](references/iphone.md).

## iPhone: the shapes every app must handle

| Shape | Size classes (w × h) | Watch out for |
|---|---|---|
| Portrait, any iPhone | compact × regular | 375 pt wide (SE, mini) up to 440 pt (Pro Max) |
| Landscape, standard iPhone | compact × compact | ~320–400 pt tall: headers, sheets, keyboards eat it all |
| Landscape, Plus/Pro Max | regular × compact | `NavigationSplitView` can show columns |
| iPhone Duo outer display (5.4") | compact × regular, landscape compact × compact | camera occlusion, vertical bars on the side |
| iPhone Duo inner display (7.6") | regular × regular | iPad-like layout, the fold, orientation lock ignored |
| Resizable window (iOS 27: iPhone Mirroring, iPhone app on iPad) | any | arbitrary widths, always portrait in iPhone Mirroring |

iOS 26 runs on iPhone SE (2nd/3rd gen, 375 × 667 pt) and the 13 mini, so 375 pt is the narrowest real portrait width; with resizable windows test narrower too. Full iPhone Duo guidance (API availability, `ArrangementView`, reserved regions, vertical bars, what's verified) is in [iphone.md](references/iphone.md).

**iPhone Duo in one paragraph (verified Nov 2026):** Apple shipped iPhone Duo (foldable, 5.4" outer + 7.6" inner display) on Oct 23, 2026 with iOS 27.1. There is **no posture or hinge-angle API**. Adapt with size classes and container size; standard containers handle the fold, camera and vertical bars. New in iOS 27.1 SDK (`@available(iOS 27.1, *)`): `ArrangementView` + `.arrangementViewStyle(.split / .overlay)` for primary/secondary content that splits around the fold, `GeometryProxy.reservedRegions(kind: .division / .occlusion)` for custom views, `\.toolbarVerticalEdge`, `.toolbarVerticalBehavior(.disabled)`, and `ToolbarContent.axisBehavior(_:)`. Build with the iOS 27.1 SDK or later to get edge-to-edge on both displays.

## iPad, Mac, Watch (only if Step 0 found them)

- **iPad** ([ipad.md](references/ipad.md)): `NavigationSplitView` with selection-driven detail, `.sidebarAdaptable` tabs, freely resizable windows on iPadOS 26 (test narrow, compact-width windows), the iPadOS 26 menu bar fed by `.commands`, keyboard shortcuts, `FocusedValue`, multiple windows with `WindowGroup(for:)` + `openWindow`, pointer hover effects.
- **Mac** ([macos.md](references/macos.md)): one multiplatform target or a Mac target sharing files, `Settings` scene, `MenuBarExtra`, `Window`, `defaultSize` + `windowResizability`, `#if os(macOS)` hygiene (e.g. `pointerStyle` doesn't exist on iOS), Catalyst vs Designed for iPad.
- **Watch** ([watchos.md](references/watchos.md)): glanceable `List`s, `NavigationStack` inside vertical-page `TabView`, `containerBackground(_:for:)`, toolbar placements, Digital Crown, WidgetKit accessory families, sharing models through target membership.

## Architecture

```
Shared/                 # target membership: all app targets (+ widget/watch where needed)
  Models/               # SwiftData @Model / structs, Sendable
  Stores/               # @MainActor @Observable models and services
  Components/           # leaf views that work everywhere (rows, tiles, badges)
iOS/
  Screens/Compact/      # NavigationStack screens (iPhone, iPhone Duo outer)
  Screens/Regular/      # NavigationSplitView screens (iPad, iPhone Duo inner)
  AdaptiveRoot.swift    # picks Compact vs Regular by horizontalSizeClass
macOS/                  # only if a Mac target exists: App, Settings, MenuBarExtra, commands
Watch/                  # only if a watchOS target exists: own screens, same Shared/
Widgets/
```

1. **One `@Observable` model per feature, owned at the root** (`@State private var model = TaskListModel()`) and passed down. The compact and regular screens are two views over the same model, so a size-class change (rotation, iPad resize, iPhone Duo unfolding) keeps the user's selection and data. Store navigation selection in the model or `@SceneStorage`, never only in a view that gets swapped out.
2. **Switch structure at the root, not in every leaf.** ClearFlow's `AdaptiveHomeScreen` does exactly this: each `Tab` shows `SplitHomeScreen` for `.regular`, `HomeScreen` for `.compact`. Leaves (`TaskListContent`, rows) are shared.
3. **Keep platform code out of shared files.** Shared files compile for every target that includes them; a single iOS-only modifier breaks the Watch build. Use `#if os(iOS)` for a line or two, a separate file per platform for a whole screen.
4. **Share files by target membership** (or a local Swift package for larger apps). ClearFlow shares `Models/`, `ModelContainerProvider` and `FocusTimerViewModel` with the Watch target through folder `membershipExceptions`; Watch screens are separate.
5. **Concurrency:** models that drive UI are `@MainActor @Observable`; values that cross to widgets/watch connectivity are `Sendable` structs. The optional swift-concurrency-pro and swift-architecture-skill skills go deeper; swiftdata-pro covers sharing a `ModelContainer` across targets.

## Review checklist

- [ ] Step 0 done: layouts exist only for targets the project has.
- [ ] No `userInterfaceIdiom`, `UIScreen.main`, orientation checks or hard-coded device sizes in layout code.
- [ ] Every screen works at 375 pt portrait, iPhone landscape (compact height) and AX5; nothing truncates, overlaps or needs horizontal scrolling.
- [ ] Size-class switches use `AnyLayout` or root-level screen swaps over a shared model; selection survives rotation and resizing.
- [ ] `GeometryReader` only where needed (drawing, reserved regions); measurements use `onGeometryChange`.
- [ ] Bars are system bars; toolbar items have title + icon; iOS 27+ APIs are gated.
- [ ] iPad: `NavigationSplitView` detail placeholder, commands + shortcuts for main actions, works in a narrow window.
- [ ] Previews/simulators for each shipped form factor, including iPhone Duo when building with Xcode 27.1+.

Optional deeper skills: swiftui-pro (general SwiftUI review), swiftui-previews-skill (previews per device and design options), design-system-skill (spacing/typography tokens used by these layouts), swift-architecture-skill, swiftdata-pro, swift-testing-pro.
