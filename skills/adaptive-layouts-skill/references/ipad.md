# iPad layouts (only when TARGETED_DEVICE_FAMILY includes 2)

## What iPadOS 26 changed

- **Windows resize freely** (and Stage Manager-like tiling/overlapping is the default windowing model). Your app runs at any width from compact to full 13" landscape, often several windows at once. There are no "Split View 1/3, 1/2, 2/3" sizes to design for; design for compact width and regular width, then let content flow.
- `UIRequiresFullScreen` is deprecated on iPadOS 26; don't rely on it to avoid resizing.
- **The menu bar**: swipe down from the top (or keyboard) shows a Mac-style menu bar built from your `.commands`. iPadOS 27 shows only a minimal set of menu icons by default; add `.labelStyle(.titleAndIcon)` to an item's `Label` to force its icon.
- Window controls sit in the toolbar's leading edge. Let SwiftUI place toolbar items; don't add fixed leading padding.

## Structure: `NavigationSplitView` over a shared model

```swift
struct AdaptiveRoot: View {
    @Environment(\.horizontalSizeClass) private var horizontalSizeClass
    @State private var model = TaskListModel()

    var body: some View {
        Group {
            if horizontalSizeClass == .compact {
                CompactTaskStack(model: model)      // NavigationStack + navigationDestination
            } else {
                TaskSplitView(model: model)
            }
        }
        .focusedSceneValue(\.taskModel, model)      // for menu bar commands
        .task { await model.load() }
    }
}

struct TaskSplitView: View {
    @Bindable var model: TaskListModel
    @State private var columnVisibility: NavigationSplitViewVisibility = .automatic

    var body: some View {
        NavigationSplitView(columnVisibility: $columnVisibility) {
            List(model.tasks, selection: $model.selection) { task in
                Text(task.title).tag(task.id)
            }
            .navigationTitle("Tasks")
            .navigationSplitViewColumnWidth(min: 280, ideal: 340, max: 420)
        } detail: {
            if let id = model.selection {
                TaskDetail(model: model, id: id)
            } else {
                ContentUnavailableView("Select a Task", systemImage: "checklist")
            }
        }
        .navigationSplitViewStyle(.balanced)
    }
}
```

- `NavigationSplitView` already collapses to a stack in compact width. A separate `CompactTaskStack` is worth it only when the compact UI differs (ClearFlow's compact `HomeScreen` has a week calendar header and FAB the split view doesn't). Otherwise use one `NavigationSplitView` everywhere.
- Selection lives in the model (`model.selection`), so resizing a window from regular to compact keeps the selected task.
- Always provide a detail placeholder (`ContentUnavailableView`); an empty detail column looks broken.
- Three columns (`sidebar:content:detail:`) only for real three-level hierarchies (folders → items → item).
- `TabView` + `.tabViewStyle(.sidebarAdaptable)` is the alternative for flat sections: tab bar on top in compact/regular, sidebar the user can toggle. Use `TabSection` to group tabs in the sidebar and `.tabViewSidebarHeader { }` for a header. Don't nest a `NavigationSplitView` sidebar inside a sidebar-adaptable tab unless the tab really has its own list → detail.

## Menu bar commands and keyboard shortcuts

```swift
extension FocusedValues {
    @Entry var selectedTaskID: TaskItem.ID?
    @Entry var taskModel: TaskListModel?
}

struct TaskCommands: Commands {
    @FocusedValue(\.selectedTaskID) private var selectedTaskID
    @FocusedValue(\.taskModel) private var model

    var body: some Commands {
        CommandMenu("Task") {
            Button("New Task", systemImage: "plus") { model?.add(title: "New Task") }
                .keyboardShortcut("n", modifiers: [.command, .shift])
                .disabled(model == nil)
            Button("Toggle Done", systemImage: "checkmark") {
                if let selectedTaskID { model?.toggle(selectedTaskID) }
            }
            .keyboardShortcut("d")
            .disabled(selectedTaskID == nil)
        }
        CommandGroup(after: .sidebar) {
            Button("Refresh") { }
                .keyboardShortcut("r")
        }
    }
}

// In the App: WindowGroup { AdaptiveRoot() }.commands { TaskCommands() }
// In the detail view: .focusedSceneValue(\.selectedTaskID, id)
```

- Every primary action gets a menu item and a shortcut; the same `Commands` drive the Mac menu bar if you add a Mac target or Catalyst.
- `.keyboardShortcut(.return, modifiers: .command)` on a form's primary button, `.keyboardShortcut(.cancelAction)` / `.defaultAction` on dialogs.
- Read state with `@FocusedValue` so commands act on the key window, not on a global singleton.

## Multiple windows

Needs `UIApplicationSupportsMultipleScenes = YES` (Info.plist → Application Scene Manifest).

```swift
struct TaskWindowScene: Scene {
    var body: some Scene {
        WindowGroup {
            AdaptiveRoot()
        }
        .commands { TaskCommands() }

        WindowGroup("Task", id: "task-detail", for: TaskItem.ID.self) { $id in
            if let id { TaskWindow(id: id) }
        }
    }
}

struct OpenInNewWindowButton: View {
    @Environment(\.openWindow) private var openWindow
    @Environment(\.supportsMultipleWindows) private var supportsMultipleWindows
    let id: TaskItem.ID

    var body: some View {
        if supportsMultipleWindows {
            Button("Open in New Window", systemImage: "macwindow.badge.plus") {
                openWindow(id: "task-detail", value: id)
            }
        }
    }
}
```

- Each window has its own view state. Data shared across windows lives in a model owned by the `App` (or SwiftData's `ModelContainer`), not in `@State` of one window.
- Restore per-window state with `@SceneStorage` (selected tab, selection id).
- Offer "Open in New Window" (context menu, toolbar) only for content that makes sense standalone, such as a document or a task detail.
- Inactive windows dim automatically; use `@Environment(\.appearsActive)` to dim custom accents too.

## Pointer and trackpad

```swift
Text(title)
    .padding()
    .background(.fill.tertiary, in: .rect(cornerRadius: 12))
    .contentShape(.hoverEffect, .rect(cornerRadius: 12))
    .hoverEffect(.highlight)
    .contextMenu {
        Button("Duplicate", systemImage: "plus.square.on.square") {}
    }
```

- Standard buttons, lists and toolbars get hover effects for free; add `.hoverEffect` only to custom tappable views.
- Every long-press menu is also a secondary-click menu: use `.contextMenu`, not custom long-press gestures.
- Support `List` multi-selection (`selection: Set<ID>`) and `.onDelete` + `EditButton` where lists are editable. (`.onDeleteCommand` is macOS-only.)

## Layout details that matter on iPad

- Cap readable widths (`.frame(maxWidth: 600)`) in detail views; a 1366 pt wide text column is unreadable.
- Grids: `LazyVGrid(columns: [GridItem(.adaptive(minimum: 220))])` adapts to any window width without size-class logic.
- Sheets are form sheets on regular width: size them with `.presentationSizing(.form)` / `.page` instead of fixed frames.
- Inspectors (`.inspector(isPresented:)`) show as a trailing column on regular width and a sheet on compact; good for metadata panels.
- Test: smallest window, half screen on 11", full screen 13" landscape, external display, keyboard-only navigation (Tab/arrow keys move focus in lists).
