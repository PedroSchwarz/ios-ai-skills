# Generation: structured output, options, streaming, context

All code type-checks against the iOS 27.2 SDK with an iOS 26.0 deployment target, unless marked `@available(iOS 27, *)`.

## `@Generable` in depth

`@Generable` turns a struct or enum into a schema. The model is **constrained while decoding** to produce exactly that shape, so you never parse JSON or see a malformed object. `@Guide` adds a natural-language hint (`description:`) and/or hard constraints.

| Guide | Applies to | Effect |
|---|---|---|
| `.count(n)`, `.count(a...b)` | arrays | exact or ranged length |
| `.minimumCount(n)`, `.maximumCount(n)` | arrays | one-sided length bound |
| `.element(guide)` | arrays | applies a guide to every element |
| `.range(a...b)`, `.minimum(x)`, `.maximum(x)` | `Int`, `Double`, `Float`, `Decimal` | numeric bounds |
| `.anyOf([...])` | `String` | closed set of strings |
| `.constant("v1")` | `String` | fixed value |
| `Regex` (`/\d{4}-\d{2}-\d{2}/`) | `String` | whole-value pattern; **don't anchor** with `^`/`$` (it compiles, then throws `unsupportedGenerationGuide` at runtime; verified) |

```swift
@Generable
nonisolated struct Scores {
    @Guide(description: "Score per answer, 1 to 5", .count(3), .element(.range(1...5)))
    var scores: [Int]
    @Guide(.constant("v1"))
    var schemaVersion: String
}
```

Rules that matter in practice:

1. **Enums over strings** for closed sets. Case names are the vocabulary the model sees, so name them clearly. Enums with associated values work too:
   ```swift
   @Generable
   nonisolated enum Reminder {
       case none
       case daysBefore(Int)
       case atTime(hour: Int, minute: Int)
   }
   ```
2. **Nest types** for structure (`Plan` → `[Day]` → `[Exercise]`). Each nested type is `@Generable`. Put a `.count`/`.maximumCount` on every array, or the model decides the length.
3. **Optionals** mean "may be omitted". Describe when to fill them ("only for finance goals"), then enforce that rule in the mapper anyway. On iOS 26.4+, `@Generable(representNilExplicitlyInGeneratedContent: true)` makes `nil` an explicit `null` in the generated content.
4. **Order = generation order.** The model writes properties top to bottom. Put a `reasoning`/`analysis` field before the label it justifies, and the summary after the details it summarizes:
   ```swift
   @Generable
   nonisolated struct Sentiment: Codable {
       @Guide(description: "Think step by step about the tone before choosing a label")
       var reasoning: String
       var label: Label

       @Generable
       nonisolated enum Label: String, Codable { case positive, neutral, negative }
   }
   ```
5. **Split fuzzy strings into typed fields.** `reps: "8-12"` becomes `minReps: Int` + `maxReps: Int`, each with `.range(1...30)`. `restSeconds: "90s"` becomes an `Int` with a range, or `.anyOf(["30","60","90"])`.
6. **No app state in drafts.** Ids, timestamps, flags and derived values are not generated. Keep `@Generable` types as *drafts* (`QuizDraft`, `PlanDraft`) and map them to domain models.
7. **Local types can't be `@Generable`** (the macro adds an extension). Declare them at file or type scope.
8. **Under `MainActor` default isolation**, mark them `nonisolated struct` / `nonisolated enum`. Add `Codable`/`Sendable`/`Equatable` as needed: they don't interfere with `@Generable`.

`includeSchemaInPrompt` (default `true`) inserts the schema, with your `@Guide` descriptions, into the prompt. That is why instructions shouldn't repeat field lists. Turn it off only:
- on the second and later requests for the same type in the same session (the schema is already in the transcript), or
- when the instructions contain a complete example of the output (e.g. an instance of the type, interpolated).

On iOS 27, the `respond(to:generating:options:contextOptions:metadata:)` overloads move this flag into `ContextOptions(includeSchemaInPrompt:)`. The iOS 26 overloads still work.

### Values known only at runtime: `DynamicGenerationSchema`

When the allowed values come from the app's data (an exercise library, the user's tags), build the schema at runtime:

```swift
func exercisePickSchema(names: [String]) throws -> GenerationSchema {
    let exercise = DynamicGenerationSchema(name: "ExerciseName", anyOf: names)
    let pick = DynamicGenerationSchema(
        name: "Pick",
        properties: [
            .init(name: "exercises", description: "3 to 6 exercises for the day",
                  schema: DynamicGenerationSchema(arrayOf: DynamicGenerationSchema(referenceTo: "ExerciseName"),
                                                  minimumElements: 3, maximumElements: 6)),
            .init(name: "reason", description: "One sentence", schema: DynamicGenerationSchema(type: String.self)),
        ]
    )
    return try GenerationSchema(root: pick, dependencies: [exercise])
}

func pickExercises(from names: [String], goal: String) async throws -> [String] {
    let session = LanguageModelSession(instructions: "You pick exercises for a workout day.")
    let response = try await session.respond(to: goal, schema: try exercisePickSchema(names: names))
    return try response.content.value([String].self, forProperty: "exercises")
}
```

A huge `anyOf` still costs tokens: the schema is in the prompt. Past a few dozen values, pre-filter (by muscle group, by search) or expose a lookup `Tool` instead.

## Instructions and prompts

- `Instructions` are set once per session: role, rules, tone, output policy. They are versioned constants. Write them in English, even for localized output.
- `Prompt` is per request: the user's input plus request-specific facts. Use the `Prompt { ... }` builder to compose lines without string soup:
  ```swift
  let prompt = Prompt {
      "Text: \(text)"
      "Target date: \(date.formatted(.iso8601.year().month().day()))"
      "Every goal date is within six months of the target date."
  }
  ```
- Short, positive, concrete rules beat long ALL-CAPS lists. One example in instructions helps tone and length. A schema example is redundant with `@Generable`.
- To get a language, say it in the prompt: "Write the tips in Portuguese." For per-locale wording, include the locale in the prompt ("The person's locale is pt_BR.").
- Never put user content in instructions.

## `GenerationOptions`

```swift
GenerationOptions(samplingMode: .greedy, maximumResponseTokens: 600)          // extraction, classification, evaluated output
GenerationOptions(temperature: 0.7, maximumResponseTokens: 300)               // creative text
GenerationOptions(samplingMode: .random(top: 40, seed: 7))                    // reproducible variety (tests, demos)
GenerationOptions(samplingMode: .random(probabilityThreshold: 0.9))           // nucleus sampling
```

- `.greedy` always picks the most likely token: the same input gives the same output on a given model/OS version. Use it for anything you evaluate or snapshot.
- `maximumResponseTokens` is a hard cap. For structured output, size it for the largest valid answer plus margin, since a cut-off answer fails to decode. For free text, cut-off output is returned truncated.
- `GenerationOptions(sampling:...)` is deprecated. Use `samplingMode:`.
- iOS 27: `toolCallingMode: .allowed / .required / .disallowed` (see `tools.md`).

## Use cases and guardrails

```swift
// Tagging and classification: a model variant tuned for tags.
let tagger = LanguageModelSession(model: SystemLanguageModel(useCase: .contentTagging))

// Rewriting user text that may contain sensitive topics (journals, health notes).
let rewriter = LanguageModelSession(
    model: SystemLanguageModel(guardrails: .permissiveContentTransformations),
    instructions: "Rewrite the user's note as a neutral summary."
)
```

`.permissiveContentTransformations` relaxes input checks for **transforming the user's own text** into `String` output. It doesn't turn guardrails off. Keep `.default` for generation from scratch and for guided generation.

## Streaming into SwiftUI

`streamResponse` yields `Snapshot`s. `snapshot.content` is `T.PartiallyGenerated`: the same shape with every property optional, filled in property order. Arrays of `@Generable` elements give `PartiallyGenerated` elements that are `Identifiable`, so `ForEach` works and rows animate in stably.

```swift
@Generable
nonisolated struct Itinerary: Codable {
    @Guide(description: "Catchy title, at most 6 words")
    var title: String
    @Guide(description: "One entry per day", .count(1...7))
    var days: [ItineraryDay]
}

@Generable
nonisolated struct ItineraryDay: Codable {
    var heading: String
    @Guide(.count(2...4))
    var activities: [String]
}

@MainActor @Observable
final class ItineraryModel {
    private(set) var partial: Itinerary.PartiallyGenerated?
    private(set) var errorMessage: String?
    private(set) var isGenerating = false
    private var task: Task<Void, Never>?

    func generate(destination: String, days: Int) {
        task?.cancel()
        partial = nil
        errorMessage = nil
        isGenerating = true
        task = Task {
            defer { isGenerating = false }
            let session = LanguageModelSession(instructions: "You plan short, realistic trips.")
            let stream = session.streamResponse(
                to: "Plan \(days) days in \(destination).",
                generating: Itinerary.self,
                options: GenerationOptions(maximumResponseTokens: 800)
            )
            do {
                for try await snapshot in stream {
                    partial = snapshot.content          // assign the snapshot, never append
                }
            } catch is CancellationError {
            } catch {
                errorMessage = AssistantError.map(error).errorDescription
            }
        }
    }

    func cancel() { task?.cancel() }
}

struct ItineraryView: View {
    @State private var model = ItineraryModel()

    var body: some View {
        List {
            if let title = model.partial?.title {
                Text(title).font(.title2.bold())
            }
            ForEach(model.partial?.days ?? []) { day in
                Section(day.heading ?? "") {
                    ForEach(day.activities ?? [], id: \.self) { Text($0) }
                }
            }
            if let message = model.errorMessage {
                Text(message).foregroundStyle(.secondary)
            }
        }
        .animation(.default, value: model.partial?.days?.count)
        .task { model.generate(destination: "Lisbon", days: 3) }
        .onDisappear { model.cancel() }
    }
}
```

- For plain text, `streamResponse(to:)` yields `String` snapshots: the whole text so far.
- When the stream ends, the last snapshot is the complete value. To get a `Response` with the full `content`, call `try await stream.collect()`.
- If the provider protocol must hide FoundationModels types, expose `AsyncThrowingStream<Value.PartiallyGenerated, Error>` or a domain "partial" type. Create it with `.bufferingNewest(1)` (only the latest snapshot matters), and cancel the producing task in `onTermination`.

## Context budget

Everything shares one window: instructions + tool definitions + schema + transcript + prompt + response. Read the size from `SystemLanguageModel.default.contextSize` (4,096 tokens for the iOS 26 on-device model). On iOS 26.4+, count:

```swift
func fitsInContext(_ input: String, instructions: Instructions, reserveForAnswer: Int = 800) async -> Bool {
    let model = SystemLanguageModel.default
    if #available(iOS 26.4, *) {
        guard let used = try? await model.tokenCount(for: instructions),
              let prompt = try? await model.tokenCount(for: input)
        else { return input.count / 3 + reserveForAnswer < model.contextSize }
        return used + prompt + reserveForAnswer <= model.contextSize
    }
    // iOS 26.0–26.3: ~3–4 characters per token for English, fewer for CJK. Be conservative.
    return input.count / 3 + reserveForAnswer < model.contextSize
}
```

`tokenCount(for:)` also accepts `[any Tool]`, a `GenerationSchema` (`T.generationSchema`) and transcript entries, so you can budget the fixed part of a feature once.

Strategies, cheapest first:
1. **Trim input** before sending. Keep the most relevant part: the end of a transcript, the matching sections of a document.
2. **Fresh session per task**, so there's no accumulated history.
3. **Chunk and merge:** summarize chunks in separate sessions, then summarize the summaries.
4. **Condense a chat** when it overflows: summarize the old transcript and start a new session with instructions + summary + the last exchange.

```swift
@MainActor
final class ChatEngine {
    private let instructions: String
    private(set) var session: LanguageModelSession

    init(instructions: String) {
        self.instructions = instructions
        session = LanguageModelSession(instructions: instructions)
    }

    func warmUp() { session.prewarm() }

    func send(_ text: String) async throws -> String {
        do {
            return try await session.respond(to: text).content
        } catch where Self.isContextFull(error) {
            session = try await condensed(session)
            return try await session.respond(to: text).content
        }
    }

    private func condensed(_ old: LanguageModelSession) async throws -> LanguageModelSession {
        let history = old.transcript.compactMap { entry -> String? in
            switch entry {
            case .prompt(let prompt): "User: " + Self.text(prompt.segments)
            case .response(let response): "Assistant: " + Self.text(response.segments)
            default: nil
            }
        }
        let summarizer = LanguageModelSession(instructions: "Summarize conversations in at most 120 words. Keep names, numbers and decisions.")
        let summary = try await summarizer.respond(
            to: history.suffix(12).joined(separator: "\n"),
            options: GenerationOptions(maximumResponseTokens: 200)
        ).content

        var entries: [Transcript.Entry] = [
            .instructions(Transcript.Instructions(
                segments: [.text(.init(content: "\(instructions)\n\nConversation so far: \(summary)"))],
                toolDefinitions: []
            ))
        ]
        if let lastPrompt = old.transcript.lastIndex(where: { if case .prompt = $0 { true } else { false } }) {
            entries += old.transcript[lastPrompt...].filter {
                switch $0 { case .prompt, .response: true; default: false }
            }
        }
        return LanguageModelSession(transcript: Transcript(entries: entries))
    }

    private static func text(_ segments: [Transcript.Segment]) -> String {
        segments.compactMap { if case .text(let text) = $0 { text.content } else { nil } }.joined(separator: " ")
    }

    static func isContextFull(_ error: any Error) -> Bool {
        if #available(iOS 27, *), case LanguageModelError.contextSizeExceeded = error { return true }
        if case LanguageModelSession.GenerationError.exceededContextWindowSize = error { return true }
        return false
    }
}
```

A session created from a transcript that holds tool calls needs the same tools passed again: `LanguageModelSession(tools:transcript:)`. `Transcript` is `Codable`, so a chat can be persisted and restored:

```swift
func persist(_ session: LanguageModelSession) throws -> Data { try JSONEncoder().encode(session.transcript) }
func restore(_ data: Data) throws -> LanguageModelSession {
    LanguageModelSession(transcript: try JSONDecoder().decode(Transcript.self, from: data))
}
```

iOS 27 adds `LanguageModelError.ContextSizeExceeded.tokenCount`/`.contextSize`, `Response.usage` (input/cached/output/reasoning token counts), and the `historyTransform` profile modifier for trimming automatically (see `tools.md`, dynamic profiles).

## Prewarm

`session.prewarm(promptPrefix:)` loads the model and caches the instructions (plus an optional prompt prefix) ahead of time. Call it when a request is likely within a few seconds, such as in `.task` of the screen with the generate button or when the text field gains focus. It's wasted work (and memory) at launch or in a service singleton.

```swift
func warm(_ session: LanguageModelSession) {
    session.prewarm(promptPrefix: Prompt("Summarize this workout:"))
}
```

## Images (iOS 27)

The iOS 27 models accept image attachments (`UIImage`, `CGImage`, `CIImage`, `CVPixelBuffer`, file URLs). Check the capability, because older models and other `LanguageModel`s may not have it:

```swift
@Generable
nonisolated struct MealEstimate {
    @Guide(description: "Foods visible in the photo", .maximumCount(6))
    var foods: [String]
    @Guide(.range(0...3000))
    var calories: Int
}

@available(iOS 27, *)
func estimateMeal(_ photo: UIImage) async throws -> MealEstimate {
    let model = SystemLanguageModel.default
    guard model.capabilities.contains(.vision) else { throw AssistantError.unavailable }
    let session = LanguageModelSession(model: model, instructions: "You estimate meals from photos. Be conservative.")
    return try await session.respond(generating: MealEstimate.self) {
        "Estimate this meal."
        Attachment(photo).label("meal")
    }.content
}
```

Larger images cost more tokens and latency, so downscale first. On iOS 26, extract text with Vision (`RecognizeTextRequest`) and send the text instead.

## Feedback to Apple

When output is wrong or a guardrail fires on benign input, attach a feedback file to a Feedback Assistant report. It includes the session transcript:

```swift
func feedback(session: LanguageModelSession) -> Data {
    session.logFeedbackAttachment(
        sentiment: .negative,
        issues: [LanguageModelFeedback.Issue(category: .triggeredGuardrailUnexpectedly, explanation: "Benign workout note was blocked")]
    )
}
```

Use it in debug and internal builds. Don't send user data without consent.
