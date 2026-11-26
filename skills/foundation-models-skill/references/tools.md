# Tool calling

Tools let the model fetch facts it doesn't have: the user's data, the app's catalog, the current weather. The model decides whether to call a tool, generates the `Arguments` under the same constrained decoding as `@Generable` output, the framework runs `call(arguments:)`, and the output goes back into the transcript before the model answers. Code type-checks against the iOS 27.2 SDK with an iOS 26.0 target unless marked.

```swift
public protocol Tool<Arguments, Output>: Sendable {
    associatedtype Output: PromptRepresentable          // String, GeneratedContent, a @Generable type…
    associatedtype Arguments: ConvertibleFromGeneratedContent   // a @Generable struct
    var name: String { get }                            // defaults to the type name
    var description: String { get }
    var parameters: GenerationSchema { get }            // derived from Arguments
    var includesSchemaInInstructions: Bool { get }      // default true
    @concurrent func call(arguments: Arguments) async throws -> Output
}
```

## Rules

1. **Fast.** A tool call sits inside the user's wait. Read from memory, SwiftData, or a local index. Avoid network calls. If one is unavoidable, time-box it and return a short "unavailable" text instead of hanging.
2. **Deterministic and read-mostly.** The same arguments give the same output. A tool that mutates app state (creates a task, switches a mode) must be idempotent and confirmable, because the model may call it twice or unexpectedly.
3. **`Sendable` snapshots.** Tools are `Sendable` and run off the main actor (`@concurrent`). Capture immutable snapshots or `Sendable` services at session creation, not `@MainActor` view models. Hop with `await MainActor.run` only when you must touch UI state.
4. **Typed, constrained arguments.** `@Generable struct Arguments` with enums and `@Guide` ranges. `String`/`Int` as the whole argument type is unavailable by design.
5. **Short output.** Tool output is added to the context window. Return the few lines the model needs (names, numbers), capped with `prefix(n)`, not whole records.
6. **Few tools, crisp descriptions.** Every tool's name, description and schema is in the prompt for every request. Two or three tools per session is plenty for the on-device model. Name them as verbs (`findExercises`), and describe them in one sentence including limits ("Returns at most 10 names").
7. **Instructions say when to use them** ("Only use exercises returned by findExercises."). The model may answer without calling a tool unless told, or on iOS 27 forced with `toolCallingMode: .required`.
8. **Throw for real failures.** Errors thrown from `call` reach the caller as `LanguageModelSession.ToolCallError` (`tool`, `underlyingError`). For "no results", return text saying so, so the model can recover.
9. **Re-pass tools** when rebuilding a session from a transcript that contains tool calls: `LanguageModelSession(tools: tools, transcript: transcript)`.

## Text output

```swift
nonisolated struct ExerciseLookupTool: Tool {
    let name = "findExercises"
    let description = "Finds exercises in the app's library by muscle group. Returns at most 10 names."

    @Generable
    struct Arguments {
        @Guide(description: "Muscle group to search for")
        var muscle: MuscleGroup
        @Guide(description: "How many results to return", .range(1...10))
        var limit: Int
    }

    @Generable
    enum MuscleGroup: String, CaseIterable {
        case chest, back, legs, shoulders, arms, core
    }

    /// Snapshot captured when the session is created: Sendable and fast.
    let library: [String: [String]]

    func call(arguments: Arguments) async throws -> String {
        let names = library[arguments.muscle.rawValue, default: []].prefix(arguments.limit)
        return names.isEmpty ? "No exercises found for \(arguments.muscle.rawValue)." : names.joined(separator: ", ")
    }
}

func planWithTools(library: [String: [String]]) async throws -> PlanDraft {
    let session = LanguageModelSession(
        tools: [ExerciseLookupTool(library: library)],
        instructions: "You are a strength coach. Only use exercises returned by findExercises."
    )
    do {
        return try await session.respond(to: "A 3-day beginner plan.", generating: PlanDraft.self).content
    } catch let error as LanguageModelSession.ToolCallError {
        print("Tool \(error.tool.name) failed: \(error.underlyingError)")
        throw AssistantError.failed
    }
}
```

A tool doesn't *guarantee* that the final output only uses its results. When membership matters (only exercises from the library), also validate in the mapper, or constrain the output with `DynamicGenerationSchema(anyOf:)` (`generation.md`).

## Structured output

Return `GeneratedContent` (or a `@Generable` value) when the model needs several fields:

```swift
nonisolated struct WeatherSnapshotTool: Tool {
    let description = "Returns today's forecast for the user's saved city."

    @Generable
    struct Arguments {}

    let forecast: @Sendable () async throws -> (city: String, highCelsius: Int, summary: String)

    func call(arguments: Arguments) async throws -> GeneratedContent {
        let today = try await forecast()
        return GeneratedContent(properties: [
            "city": today.city,
            "highCelsius": today.highCelsius,
            "summary": today.summary,
        ])
    }
}
```

## Inspecting calls

After a response, `session.transcript` holds `.toolCalls` (name + `arguments` as `GeneratedContent`) and `.toolOutput` entries. Log them in debug builds and evaluate them with `ToolCallEvaluator` (`evaluations.md`):

```swift
for entry in session.transcript {
    if case .toolCalls(let calls) = entry {
        for call in calls { print(call.toolName, call.arguments.jsonString) }
    }
}
```

## Unit-testing a tool

`call(arguments:)` is a plain async function, and `Arguments` can be built from `GeneratedContent`, so test it without a model:

```swift
@Test func lookupCapsResults() async throws {
    let tool = ExerciseLookupTool(library: ["chest": (1...20).map { "Press \($0)" }])
    let arguments = try ExerciseLookupTool.Arguments(GeneratedContent(properties: ["muscle": "chest", "limit": 3]))
    #expect(try await tool.call(arguments: arguments) == "Press 1, Press 2, Press 3")
}
```

## iOS 27 additions

### Tool calling mode

```swift
@available(iOS 27, *)
func forcedLookup(library: [String: [String]]) async throws -> String {
    let session = LanguageModelSession(tools: [ExerciseLookupTool(library: library)],
                                       instructions: "Answer using the app's exercise library.")
    return try await session.respond(
        to: "Which chest exercises do I have?",
        options: GenerationOptions(maximumResponseTokens: 200, toolCallingMode: .required)
    ).content
}
```

`.required` forces at least one call, `.disallowed` answers from context only (useful for a final "write it up" turn), and `.allowed` is the default.

### System tools

- `OCRTool()` and `BarcodeReaderTool()` (Vision-backed, `import Vision`) read text and codes from attached images. They're in the **device SDK only**, so wrap them in `#if !targetEnvironment(simulator)`.
- `SpotlightSearchTool()` (`import CoreSpotlight`) searches the app's Core Spotlight index: fully local retrieval-augmented generation over content you already index with `CSSearchableItem`.

```swift
@available(iOS 27, *)
func searchNotes(_ question: String) async throws -> String {
    let session = LanguageModelSession(tools: [SpotlightSearchTool()],
                                       instructions: "Answer only from the user's indexed notes. Say when nothing matches.")
    return try await session.respond(to: question).content
}
```

### Dynamic profiles: modes without rebuilding sessions

Before iOS 27, switching an assistant between modes meant creating a new session with new instructions/tools and copying the transcript. A `DynamicProfile` declares the modes. The session resolves the active `Profile` whenever `SessionProperty` values change, and keeps the history.

```swift
@Generable
nonisolated enum CoachMode: String, Sendable {
    case review, plan
}

@available(iOS 27, *)
nonisolated extension SessionPropertyValues {
    /// Shared by the profile, its tools, and the app (`session.properties.coachMode`).
    @SessionPropertyEntry var coachMode: CoachMode = .review
}

@available(iOS 27, *)
struct SwitchModeTool: Tool {
    let description = "Switch between reviewing the last workout and planning the next one."
    @SessionProperty(\.coachMode) var mode: CoachMode

    @Generable
    struct Arguments {
        var mode: CoachMode
    }

    func call(arguments: Arguments) async throws -> String {
        mode = arguments.mode
        return "Switched to \(arguments.mode.rawValue)."
    }
}

@available(iOS 27, *)
struct CoachProfile: LanguageModelSession.DynamicProfile {
    @SessionProperty(\.coachMode) var mode: CoachMode
    let library: [String: [String]]

    var body: some DynamicProfile {
        switch mode {
        case .review:
            Profile {
                Instructions("You review the user's last workout in two or three sentences.")
                SwitchModeTool()
            }
            .temperature(0.5)
        case .plan:
            Profile {
                Instructions("You plan the next workout. Only use exercises returned by findExercises.")
                ExerciseLookupTool(library: library)
                SwitchModeTool()
            }
            .model(PrivateCloudComputeLanguageModel())
            .reasoningLevel(.moderate)
        }
    }
}

@available(iOS 27, *)
func makeCoachSession(library: [String: [String]]) -> LanguageModelSession {
    let session = LanguageModelSession(profile: CoachProfile(library: library))
    session.properties.coachMode = .review       // the app can switch modes too
    return session
}
```

Notes, all verified by compiling:
- With `MainActor` default isolation, declare the `SessionPropertyValues` extension `nonisolated`. Types using `@SessionProperty` can't be `nonisolated struct` (the wrapper's storage is mutable). Leave them unannotated.
- `SessionPropertyValues` is `Observable`, so SwiftUI can read `session.properties.coachMode` directly.
- Profile modifiers: `.model(_:)`, `.temperature(_:)`, `.samplingMode(_:)`, `.maximumResponseTokens(_:)`, `.reasoningLevel(_:)`, `.toolCallingMode(_:)`, `.historyTransform(_:)`, `.transcriptErrorHandlingPolicy(_:)`, and hooks `.onPrompt`, `.onResponse`, `.onToolCall`, `.onToolOutput`, `.onActivate`, `.onDeactivate`.
- Choosing a model per profile is a privacy and cost decision. Profiles that send user data to Private Cloud Compute need the same disclosure as any cloud feature.

Automatic history trimming with a profile:

```swift
@available(iOS 27, *)
struct TrimmedChatProfile: LanguageModelSession.DynamicProfile {
    var body: some DynamicProfile {
        Profile {
            Instructions("You are a concise fitness assistant.")
        }
        .historyTransform { entries in
            // Keep the last 4 turns, cutting at a prompt so tool calls stay paired with outputs.
            let prompts = entries.indices.filter { if case .prompt = entries[$0] { true } else { false } }
            guard prompts.count > 4 else { return entries }
            return Array(entries[prompts[prompts.count - 4]...])
        }
        .onToolCall { call in
            print("tool:", call.toolName)
        }
    }
}
```
