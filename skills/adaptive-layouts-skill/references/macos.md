# macOS layouts (only when the project has a Mac destination)

## Which kind of Mac app is it?

| Project setting | What runs on the Mac | Your job |
|---|---|---|
| `SUPPORTED_PLATFORMS` includes `macosx` (multiplatform target) or a separate target with `SDKROOT = macosx` | Native SwiftUI for macOS | Mac scenes, menus, window sizing; `#if os(macOS)` in shared files |
| `SUPPORTS_MACCATALYST = YES` | iOS code compiled for Mac (`#if targetEnvironment(macCatalyst)`) | iPad layout + commands; `os(iOS)` is still true |
| `SUPPORTS_MAC_DESIGNED_FOR_IPHONE_IPAD` missing/`YES` | The unchanged iOS binary ("Designed for iPad") | Nothing Mac-specific; layouts must resize and work with pointer + keyboard |

For new work prefer a native macOS destination on the same multiplatform target: SwiftUI shares nearly everything, and Mac-only scenes (`Settings`, `MenuBarExtra`, `Window`) are only available natively.

## App structure

```swift
@main
struct ClearFlowMacApp: App {
    @State private var model = TaskListModel()

    var body: some Scene {
        WindowGroup {
            MacRootView(model: model)
                .frame(minWidth: 640, minHeight: 420)
        }
        .defaultSize(width: 960, height: 640)
        .windowResizability(.contentMinSize)
        .windowToolbarStyle(.unified)
        .commands {
            SidebarCommands()
            CommandGroup(replacing: .newItem) {
                Button("New Task") { model.add(title: "New Task") }
                    .keyboardShortcut("n")
            }
        }

        Window("Focus Timer", id: "focus") {          // single-instance utility window
            FocusTimerView()
        }
        .windowResizability(.contentSize)
        .defaultPosition(.topTrailing)

        Settings {                                     // ⌘, — never a sheet or a tab in the main window
            SettingsView()
        }

        MenuBarExtra("ClearFlow", systemImage: "checklist") {
            MenuBarTasks(model: model)
        }
        .menuBarExtraStyle(.window)                    // .menu for a plain dropdown
    }
}
```

Sizing rules:
1. Give the root view a `minWidth`/`minHeight` and the scene `.windowResizability(.contentMinSize)`: users can enlarge freely, never shrink into a broken layout.
2. `.defaultSize` sets the first-launch size; macOS restores the user's size after that.
3. `.windowResizability(.contentSize)` for fixed utility windows (timer, about) whose content defines the size.
4. `Settings` content gets a fixed frame; use `TabView` with `Tab` for panes and `Form` with `.formStyle(.grouped)`.
5. On macOS 26+ `.windowResizeAnchor(_:)` controls which edge grows when content changes size (macOS only).

```swift
struct SettingsView: View {
    @AppStorage("showCompleted") private var showCompleted = true
    var body: some View {
        TabView {
            Tab("General", systemImage: "gearshape") {
                Form {
                    Toggle("Show completed tasks", isOn: $showCompleted)
                }
                .formStyle(.grouped)
            }
        }
        .frame(width: 420, height: 240)
    }
}

struct MenuBarTasks: View {
    let model: TaskListModel
    @Environment(\.openWindow) private var openWindow
    var body: some View {
        VStack(alignment: .leading) {
            Text("\(model.completedCount) of \(model.tasks.count) done").font(.headline)
            Divider()
            Button("Open Focus Timer") { openWindow(id: "focus") }
            SettingsLink()
        }
        .padding()
        .frame(width: 260)
    }
}
```

## Mac layout conventions

- `NavigationSplitView` sidebar + detail is the default window. Sidebar `List` uses `.listStyle(.sidebar)` (automatic in the split view sidebar).
- Toolbar items go in `.toolbar` with `.primaryAction`/`.navigation`/`.principal` placements; no floating action buttons, no bottom bars.
- Denser than iOS: system controls already use Mac metrics. Don't copy iOS paddings (44 pt rows) into Mac-only views; share leaf views and let the platform style them.
- Every action reachable by menu + shortcut (`.commands`); selection-driven commands read `@FocusedValue` (see ipad.md, the same code drives both).
- Right-click is `.contextMenu`; hover is free on buttons; `.pointerStyle(_:)` exists on macOS (and visionOS) only.
- Inactive windows: SwiftUI dims standard chrome; use `@Environment(\.appearsActive)` for custom accents.

## `#if os(macOS)` hygiene

1. A shared file compiles for every target it belongs to. Before adding a modifier to a shared view, check it exists on all of them (type-check per SDK). Example: `.pointerStyle` fails on iOS, `.onDeleteCommand` is unavailable on iOS, `.tabViewBottomAccessory` and `.sidebarAdaptable` are unavailable on watchOS, `.topBarPinnedTrailing` is unavailable on macOS.
2. **One or two lines differ** → postfix `#if` inside the modifier chain:

```swift
struct SharedRow: View {
    let task: TaskItem
    var body: some View {
        HStack {
            Text(task.title)
            Spacer()
            #if os(macOS)
            Text("⌘D").foregroundStyle(.tertiary)
            #endif
        }
        #if os(iOS)
        .padding(.vertical, 4)
        #endif
        #if os(macOS)
        .pointerStyle(.link)
        #endif
    }
}
```

3. **A whole screen differs** → separate files with target membership (`macOS/MacRootView.swift`, `iOS/AdaptiveRoot.swift`) and the same type name only if both are never in one target. Don't wrap 200-line bodies in `#if`.
4. **Platform types** (`UIImage`/`NSImage`, `UIColor`/`NSColor`): keep them at the edges behind a small typealias or extension in a `Platform/` file; models use `Data`, `Color`, `CGImage` or SwiftUI `Image`.
5. Prefer capability checks over platform checks when they exist (`@Environment(\.supportsMultipleWindows)`), but don't build Mac UI from size classes: the Mac window is its own structure (split view + toolbar + menus), chosen by `#if os(macOS)` or a Mac-only file.
6. Catalyst: `#if targetEnvironment(macCatalyst)` for Mac-only tweaks, because `#if os(iOS)` is also true there.

## Testing

- Run at the minimum window size and at full screen on a large display.
- Keyboard-only: Tab focus through controls, every menu item has a shortcut that works with the window key.
- Light/dark, increased contrast, and the "Show scroll bars: Always" setting (scroll bars take width).
