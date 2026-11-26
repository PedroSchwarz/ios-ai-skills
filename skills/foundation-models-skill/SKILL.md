---
name: foundation-models-skill
description: Apple Foundation Models for production iOS 26+ apps. Covers availability and fallbacks, LanguageModelSession instructions vs prompts, exact structured output with @Generable/@Guide, streaming PartiallyGenerated snapshots into SwiftUI, Tool calling, error handling (guardrails, context window, unsupported language), token budgeting, prewarm, scaling (versioned prompt catalog, session per task, provider protocols with fakes), iOS 27 additions, and evaluations with Apple's Evaluations framework plus Swift Testing. Use when adding, reviewing or debugging an on-device AI feature, designing @Generable types, writing AI service code, handling model errors, or writing evaluations for model output. Trigger on FoundationModels, LanguageModelSession, @Generable, @Guide, streamResponse, PartiallyGenerated, Tool, GenerationOptions, guardrailViolation, Apple Intelligence, Private Cloud Compute, Evaluations.
---

# Foundation Models (on-device LLM)

Baseline: Swift 6 language mode, strict concurrency, **iOS 26 minimum**, built with Xcode 27 (iOS 27.2 SDK). Anything newer than 26.0 is marked and gated with `if #available`. Every snippet in this skill was type-checked against the iOS 27.2 SDK, targeting iOS 26.0 for app code and iOS 27.0 for evaluation code, in both default isolation and `MainActor` default isolation.

Before writing code, read the project's existing AI code (`*AIService.swift`, `*Provider.swift`, `@Generable` types) and **match its layering**. Fix the weak spots listed under **Review checklist** when you touch a feature.

## What the model is for

The on-device model is small (about 3B parameters). Its context window is a few thousand tokens: 4,096 on the iOS 26 model. Read `contextSize` and don't hardcode it. It runs offline, free and private.

- ✅ Summarize, extract, classify, tag, rewrite, short creative text, structured drafts from the user's own data, tool-driven lookups.
- ❌ World knowledge, facts, math, code, long documents, long multi-turn chat. Use your own data via tools/prompts, or route to Private Cloud Compute on iOS 27 (see `references/scaling.md`).

## API baseline (verified against the iOS 27.2 SDK)

| Since | API |
|---|---|
| iOS 26.0 | `SystemLanguageModel` (`.default`, `availability`, `supportsLocale`, `supportedLanguages`, `UseCase.contentTagging`, `Guardrails`), `LanguageModelSession`, `@Generable`, `@Guide`, `GenerationGuide`, `DynamicGenerationSchema`, `GenerationOptions(samplingMode:temperature:maximumResponseTokens:)`, `streamResponse`, `Tool`, `Transcript`, `prewarm(promptPrefix:)`, `LanguageModelSession.GenerationError`, `logFeedbackAttachment` |
| iOS 26.4 | `SystemLanguageModel.tokenCount(for:)` (prompt, instructions, tools, schema, transcript entries). Custom adapters deprecated |
| iOS 27.0 | `LanguageModelError` (replaces `GenerationError`, now deprecated), `PrivateCloudComputeLanguageModel`, `LanguageModel` protocol, `ContextOptions` (`reasoningLevel`, `includeSchemaInPrompt`), `Response.usage`, `GenerationOptions.toolCallingMode`, `Attachment` (images), `DynamicProfile`/`Profile`/`SessionProperty`, `TranscriptErrorHandlingPolicy`, `OCRTool`/`BarcodeReaderTool` (device SDK only), `SpotlightSearchTool`, the **Evaluations** framework. `SystemLanguageModel.Adapter` is obsolete: don't start adapter work |

`GenerationOptions(sampling:...)` is deprecated. Use `samplingMode:`.

## Rules

1. **Check availability before showing the feature**, and re-check when the scene becomes active (the model downloads in the background). Handle each `UnavailableReason`: `.deviceNotEligible` hides the feature, `.appleIntelligenceNotEnabled` explains where to turn it on, `.modelNotReady` says "getting ready". `.available` alone isn't enough: also check `supportsLocale()`.
2. **One task, one fresh session.** Make a new `LanguageModelSession` per request for single-shot tasks (suggestions, insights, quizzes). Keep a session alive only for real multi-turn chat. A long-lived session accumulates transcript until `exceededContextWindowSize`. A shared session also throws `concurrentRequests` when two requests overlap (check `isResponding`).
3. **Instructions are yours, prompts are the user's.** Put role, rules and output style in `instructions` (static, versioned, in English). Put user input and per-request data in the prompt. Never interpolate user text into instructions: the model follows instructions over prompts, so that is a prompt-injection path.
4. **Structured output = `@Generable`, never JSON parsing.** Constrain with `@Guide`: `.count(_:)`/`.minimumCount`/`.maximumCount` for arrays, `.range`/`.minimum`/`.maximum` for numbers, `.anyOf([...])` or a `@Generable enum` for closed sets, a `Regex` for formats like dates. Constraints are enforced while decoding. Descriptions are only hints. Don't anchor regex guides: `/\d{4}-\d{2}-\d{2}/` works, while `/^…$/` compiles but fails every request with `unsupportedGenerationGuide`. Unsupported guides only show up at runtime, so smoke-run every new `@Generable` type once against the real model.
5. **Don't repeat the schema in prose.** The schema and `@Guide` descriptions are already in the prompt (`includeSchemaInPrompt: true`, the default). Instructions describe *what good looks like*, not field lists. Set `includeSchemaInPrompt: false` only on follow-up requests in the same session for the same type, or when instructions include a full example of the output.
6. **Property order is generation order.** Fields are generated top to bottom. Put context or "reasoning" fields before the fields that depend on them, and the summary last. In streaming UI, order fields the way the user reads them.
7. **Model-generated values only.** Every stored property of a `@Generable` type is generated, so don't put `id = UUID()` or computed app state in it. Map the draft to a domain type in deterministic code (dedupe, clamp, validate). That mapper is what unit tests cover.
8. **Runtime-known closed sets use `DynamicGenerationSchema`** (`anyOf: names`), or a `Tool` that returns them. Don't paste a 200-item list into instructions and hope.
9. **Pick sampling per task.** Use `samplingMode: .greedy` for extraction, classification and anything evaluated. It's deterministic for a given model and OS version. Use `temperature` 0.6–0.9 for creative variety. Always set `maximumResponseTokens` as a runaway guard, sized generously: truncated structured output fails to decode.
10. **Map errors once, at the provider boundary.** Turn framework errors into a small app error enum. While the minimum is iOS 26, handle both `LanguageModelError` (iOS 27) and `GenerationError` (iOS 26). A guardrail violation or refusal is an expected outcome, not a crash. Show "can't help with that", never a raw error.
11. **Budget context.** Instructions + tool definitions + schema + transcript + prompt + answer must fit `contextSize`. On iOS 26.4+, measure with `tokenCount(for:)`. On 26.0–26.3, estimate 3–4 characters per token. Trim input to the newest/most relevant part *before* sending. On overflow in chat, condense (summary + last turn) into a new session.
12. **Prewarm only when a request is likely within seconds** (the screen with the generate button appeared, the user started typing): `session.prewarm(promptPrefix:)`. Not at app launch, not in a singleton `init`.
13. **Tools are fast, deterministic and read-mostly.** They take a `@Generable` `Arguments`, capture `Sendable` snapshots at creation, return short text or `GeneratedContent`, and throw for real failures (surfaced as `LanguageModelSession.ToolCallError`). Tool names and descriptions cost tokens on every request: keep them to one sentence. See `references/tools.md`.
14. **Stream for anything the user waits on.** `streamResponse` yields *snapshots* (the whole partial value so far), not deltas. Assign, don't append. Run it in a cancellable `Task` owned by an `@MainActor @Observable` model, and cancel on disappear.
15. **Features depend on a protocol, not on `LanguageModelSession`.** For example `protocol GoalSuggesting: Sendable { func suggestions(...) async throws -> [GoalSuggestion] }`. The app uses the on-device implementation, while tests and previews use a fake. No singletons (`.shared`) holding sessions.
16. **Version every prompt.** A `PromptCatalog` holds `PromptSpec(id:version:instructions:options:)`. Bump the version on any text change, log `spec.tag` with feedback and evaluation runs, and gate releases on the evaluation suite (`references/evaluations.md`).
17. **Language:** respond in the user's language by saying so in the prompt ("Write in Spanish."). Small models follow language requests in the prompt more reliably than in instructions. Check `supportedLanguages` before offering the feature for a locale.
18. **`MainActor` default isolation:** mark `@Generable` types, tools and provider structs `nonisolated` so they can cross into the model's executor. Exception: a type using `@SessionProperty` (iOS 27) can't be `nonisolated` (the compiler rejects the wrapper's storage), so declare the `SessionPropertyValues` extension `nonisolated` instead.

## Patterns

Availability mapped to UI state (verified):

```swift
enum AssistantAvailability: Equatable {
    case ready, unsupportedLanguage, turnOnAppleIntelligence, downloading, notSupported

    static func current(_ model: SystemLanguageModel = .default, locale: Locale = .current) -> Self {
        switch model.availability {
        case .available: model.supportsLocale(locale) ? .ready : .unsupportedLanguage
        case .unavailable(.appleIntelligenceNotEnabled): .turnOnAppleIntelligence
        case .unavailable(.modelNotReady): .downloading
        case .unavailable(.deviceNotEligible): .notSupported
        case .unavailable: .notSupported
        }
    }
}
// In the view: @State var availability = AssistantAvailability.current()
// .onChange(of: scenePhase) { _, phase in if phase == .active { availability = .current() } }
// .downloading / .turnOnAppleIntelligence → ContentUnavailableView; .notSupported → hide the entry point.
```

Exact structured output:

```swift
@Generable
nonisolated enum GoalCategory: String, Codable, CaseIterable {
    case travel, career, finance, purchase, skill
}

@Generable(description: "One concrete goal suggested from the user's text")
nonisolated struct GoalSuggestionDraft: Codable, Equatable {
    @Guide(description: "Short title, at most 6 words, no amounts or company names")
    var title: String
    var category: GoalCategory
    @Guide(description: "Target date as YYYY-MM-DD", /\d{4}-\d{2}-\d{2}/)   // no ^/$: anchors throw unsupportedGenerationGuide
    var targetDate: String
    @Guide(description: "Estimated cost in US dollars, only for finance or purchase goals", .range(0...10_000_000))
    var amount: Int?
    @Guide(description: "One or two sentences with details")
    var notes: String
}

@Generable
nonisolated struct GoalSuggestionsDraft: Codable, Equatable {
    @Guide(description: "Distinct goals found in the text", .count(1...5))
    var goals: [GoalSuggestionDraft]
}
```

Provider: fresh session, versioned spec, mapped errors, domain output:

```swift
nonisolated struct OnDeviceGoalSuggester: GoalSuggesting {
    var factory = SessionFactory()
    var spec = PromptCatalog.goalSuggestions

    func suggestions(for text: String, around date: Date) async throws -> [GoalSuggestion] {
        guard SystemLanguageModel.default.isAvailable else { throw AssistantError.unavailable }
        let session = factory.makeSession(for: spec)
        let prompt = Prompt {
            "Text: \(text)"
            "Target date: \(date.formatted(.iso8601.year().month().day()))"
            "Every goal date is within six months of the target date."
        }
        do {
            let draft = try await session.respond(
                to: prompt,
                generating: GoalSuggestionsDraft.self,
                includeSchemaInPrompt: spec.includeSchemaInPrompt,
                options: spec.options
            ).content
            return GoalSuggestionMapper.map(draft, around: date) // dedupe, clamp dates, drop stray amounts
        } catch {
            throw AssistantError.map(error)
        }
    }
}
```

Errors, both OS generations (verified):

```swift
static func map(_ error: any Error) -> AssistantError {
    if let error = error as? AssistantError { return error }
    if #available(iOS 27, *) {
        if let error = error as? LanguageModelError {
            switch error {
            case .guardrailViolation, .refusal: return .blocked
            case .unsupportedLanguageOrLocale: return .unsupportedLanguage
            case .contextSizeExceeded: return .contextFull
            case .rateLimited, .timeout: return .busy
            default: return .failed
            }
        }
        if error is SystemLanguageModel.Error { return .unavailable }          // assets unavailable
        if case LanguageModelSession.Error.concurrentRequests = error { return .busy }
    }
    if let error = error as? LanguageModelSession.GenerationError {            // iOS 26
        switch error {
        case .guardrailViolation, .refusal: return .blocked
        case .unsupportedLanguageOrLocale: return .unsupportedLanguage
        case .exceededContextWindowSize: return .contextFull
        case .rateLimited, .concurrentRequests: return .busy
        case .assetsUnavailable: return .unavailable
        default: return .failed
        }
    }
    return .failed
}
```

`rateLimited` on device mostly hits apps working **in the background**. Do generation while the app is in the foreground, or expect it and retry later. Building with an iOS 27 deployment target shows deprecation warnings for the `GenerationError` branch. Delete that branch when the minimum becomes iOS 27.

## ❌ / ✅ from real code

- ❌ `static let shared` service holding one `LanguageModelSession` reused for every request, with `prewarm()` in `init`. ✅ A session per request from a `SessionFactory`, and prewarm when the screen appears.
- ❌ 150 lines of instructions re-listing every field, ALL-CAPS rules, contradictory limits ("1–6 suggestions" … "maximum 5"). ✅ Short instructions plus `.count(1...5)` on the array and descriptions on fields.
- ❌ `var date: String` with "ISO 8601" in prose, then `ISO8601DateFormatter` falling back to `.now`. ✅ A regex guide, then parse and clamp in a tested mapper.
- ❌ `var id = UUID().uuidString` inside a `@Generable` struct (the model generates it). ✅ Assign ids in the mapper.
- ❌ Enum case typos (`skils`): the model emits exactly the case names. ✅ Clean, lowercase, self-explanatory case names (they *are* the prompt).
- ❌ "Use only these exercises: \(400 names)" in instructions. ✅ `DynamicGenerationSchema(anyOf:)` or a lookup tool.
- ❌ `reps: String` "e.g. 8-12". ✅ `minReps`/`maxReps: Int` with `.range`.
- ❌ `availability == .available` only, with no locale check and errors thrown raw to the UI. ✅ Availability state + `supportsLocale` + mapped `AssistantError`.

## Testing and evaluation (summary)

Two layers, both covered in `references/evaluations.md`:

1. **Swift Testing, deterministic, every CI run:** the mapper/validator on hand-built drafts, view models with a fake provider, prompt catalog invariants. No model calls.
2. **Evaluations framework (iOS 27 SDK, Xcode 27), on a machine with Apple Intelligence:** datasets split into golden / edge case / adversarial / known failure, code metrics for shape, `ModelJudgeEvaluator` for quality, guardrail-withheld outputs captured as values (not errors), floors asserted with `#expect(result.aggregateValue(.mean(of:)) >= …)`.

## References

- `references/generation.md`: `@Generable`/`@Guide` in depth, dynamic schemas, `GenerationOptions`, streaming into SwiftUI, context budgeting, transcript condensing, images (iOS 27), feedback attachments.
- `references/tools.md`: the `Tool` protocol, fast/deterministic tools, structured tool output, `ToolCallError`, `toolCallingMode`, system tools (iOS 27), dynamic profiles with mode-switch tools.
- `references/scaling.md`: prompt catalog, session factory, provider protocols and fakes, routing on-device vs Private Cloud Compute (iOS 27), `LanguageModel` abstraction, custom adapters status, observability.
- `references/evaluations.md`: the Evaluations framework on the real API, datasets by category, metrics, guardrail-blocked outputs, judges, thresholds, CI, and Swift Testing shape tests with fakes.

Related (optional) skills: **swift-concurrency-pro** (tasks, isolation, cancellation), **swift-testing-pro** (test structure, parameterized tests), **swiftui-pro** (view composition for streaming UI), **swift-architecture-skill** (where providers live in MVVM/Clean layers).

## Review checklist

- Availability checked with every reason handled, locale checked, re-checked on `scenePhase == .active`.
- One fresh session per single-shot task. No singleton sessions, no prewarm at launch.
- User text only in prompts, never in instructions.
- Output via `@Generable` with real constraints (`count`, `range`, `anyOf`, regex, enums), not prose rules or JSON parsing.
- No `id`/app state inside `@Generable` types. The draft is mapped and validated in tested code.
- `samplingMode: .greedy` where output is checked, and `maximumResponseTokens` set.
- Errors mapped once, handling both `LanguageModelError` (27) and `GenerationError` (26). Guardrail refusals shown as a friendly message.
- Input trimmed to a measured or estimated token budget. Chat condenses on overflow.
- Streaming assigns snapshots, runs in a cancellable task, and cancels on disappear.
- Features depend on a provider protocol with a fake. Prompts versioned. An evaluation suite exists with floors.
- iOS 27-only APIs (`PrivateCloudComputeLanguageModel`, `ContextOptions`, `usage`, `Attachment`, `DynamicProfile`, Evaluations) gated with `#available` / `@available(iOS 27, *)`.
