# watchOS layouts (only when a watchOS target exists)

The watch is not a small iPhone. Design for 2–5 second glances: one primary piece of information per screen, one or two actions, big tap targets, no dense forms.

## Sizes

Screens range from about 162 pt wide (40 mm) to a little over 200 pt wide (46 mm, Ultra). Don't hard-code either: use `List`, stacks, `ViewThatFits` and Dynamic Type, which watchOS users set high. Preview at the smallest and largest supported case sizes.

## Navigation structure

| Need | Use |
|---|---|
| 2–5 peer sections (Today, Projects, Progress) | `TabView` + `.tabViewStyle(.verticalPage)`, Digital Crown pages between them |
| List → detail | `NavigationStack` + `navigationDestination(for:)` |
| Both | Each vertical page owns a `NavigationStack` |
| A few views of one item | `TabView` + `.tabViewStyle(.verticalPage)` inside the detail |

```swift
struct WatchRoot: View {
    let model: TaskListModel
    var body: some View {
        TabView {
            NavigationStack {
                WatchTaskList(model: model)
            }
            NavigationStack {
                WatchProgressPage(model: model)
            }
        }
        .tabViewStyle(.verticalPage)
    }
}
```

ClearFlow's watch `RootTabView` uses `.tabViewStyle(.page)` (horizontal swipe pages, the pre-watchOS 10 style). Prefer `.verticalPage`: it pairs with the Digital Crown and the system's toolbar/background transitions.

## Lists and rows

```swift
struct WatchTaskList: View {
    let model: TaskListModel
    var body: some View {
        List(model.tasks) { task in
            NavigationLink(value: task.id) {
                Label(task.title, systemImage: task.isDone ? "checkmark.circle.fill" : "circle")
                    .lineLimit(2)
            }
            .swipeActions(edge: .leading) {
                Button("Done", systemImage: "checkmark") { model.toggle(task.id) }
                    .tint(.green)
            }
        }
        .navigationTitle("Today")
        .navigationDestination(for: TaskItem.ID.self) { id in
            WatchTaskDetail(model: model, id: id)
        }
        .containerBackground(.blue.gradient, for: .navigation)
    }
}
```

- `List` over `ScrollView` + `VStack` for anything tappable: rows get the right height, swipe actions and crown scrolling.
- Rows: one line of title (max 2), one line of secondary info. `ViewThatFits` between an `HStack` and a `VStack` when the trailing value (time, count) may not fit at large text sizes.
- `containerBackground(_:for: .navigation)` tints the navigation container; `for: .tabView` tints vertical pages (the color transitions as you scroll between pages).

## Toolbars and actions

```swift
.toolbar {
    ToolbarItem(placement: .topBarTrailing) {
        Button("Add", systemImage: "plus") { model.add(title: "New") }
    }
    ToolbarItem(placement: .bottomBar) {
        Button("Start Focus", systemImage: "timer") { }
    }
}
```

- Primary action in `.bottomBar` or `.topBarTrailing`; don't put buttons at the end of long scrolling content.
- Every button gets a title + SF Symbol, like on iOS.

## Digital Crown

```swift
struct FocusDurationPicker: View {
    @State private var minutes = 25.0
    var body: some View {
        Text("\(Int(minutes)) min")
            .font(.title.monospacedDigit())
            .focusable()
            .digitalCrownRotation(
                $minutes,
                from: 5, through: 90, by: 5,
                sensitivity: .medium,
                isContinuous: false,
                isHapticFeedbackEnabled: true
            )
    }
}
```

The view must be `.focusable()` to receive crown input. Don't attach crown rotation to a view inside a scrolling `List`: the list owns the crown.

## Glanceable data and complications

```swift
struct CircularProgressView: View {
    let done: Int
    let total: Int
    @Environment(\.widgetFamily) private var family
    var body: some View {
        switch family {
        case .accessoryCircular:
            Gauge(value: Double(done), in: 0...Double(max(total, 1))) {
                Image(systemName: "checklist")
            }
            .gaugeStyle(.accessoryCircularCapacity)
        default:
            Text("\(done)/\(total)")
        }
    }
}
```

- Complications are WidgetKit widgets with `.accessoryCircular`, `.accessoryRectangular`, `.accessoryInline`, `.accessoryCorner` families. Lay out per `widgetFamily`, not size classes, and give each widget `.containerBackground(_:for: .widget)` (ClearFlow's widgets already do).
- A watch complication needs a widget extension in the watchOS target (the iOS widget extension only serves the iPhone/Lock Screen). Share the widget views and `TimelineProvider` via target membership.
- Smart Stack relevance and widget configuration are out of scope here.

## Sharing code with the iPhone app

- Share **models and pure logic** (SwiftData `@Model`s, `ModelContainerProvider`, view models without UIKit), not iPhone screens. ClearFlow does this with `membershipExceptions` on the synchronized `ClearFlow/` folder (Models, `ModelContainerProvider`, `FocusTimerViewModel`, `Color+Extensions`, `NotificationService`).
- Every shared file must compile for watchOS: no UIKit, no `.tabViewBottomAccessory`, `.sidebarAdaptable`, `ToolbarOverflowMenu` or `.topBarPinnedTrailing` (all unavailable on watchOS). Wrap iOS-only extensions in `#if os(iOS)` or keep them in iOS-only files.
- Keep watch view models small and specific (`WatchTaskListViewModel`), fed by the shared model layer.
- The optional swiftdata-pro skill covers sharing a CloudKit-backed `ModelContainer` across app, widget and watch.

## Testing

Simulators for the smallest and largest case sizes you support, Dynamic Type at the largest sizes, Always On (reduced luminance: `@Environment(\.isLuminanceReduced)` to hide seconds and secondary detail), and left-wrist/crown-left orientation.
