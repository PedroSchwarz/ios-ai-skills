# Scaling AI features: catalog, factory, providers, routing

The goal is that adding the tenth AI feature costs the same as the second. Each feature is **a versioned prompt spec + a `@Generable` draft + a deterministic mapper + a provider behind a protocol + an evaluation**. Code type-checks against the iOS 27.2 SDK with an iOS 26.0 target, in default and `MainActor` default isolation. For where these types live in MVVM/Clean layering, see **swift-architecture-skill** (optional).

```
Feature/
  GoalSuggestions/
    GoalSuggestionDraft.swift        @Generable draft (model-facing)
    GoalSuggestion.swift             domain model (app-facing)
    GoalSuggestionMapper.swift       draft → domain: dedupe, clamp, validate (unit-tested)
    GoalSuggesting.swift             protocol + OnDevice implementation + Fake
AI/
  PromptCatalog.swift                every PromptSpec, versioned
  SessionFactory.swift               builds sessions from specs
  AssistantError.swift               one error enum + mapping
  AssistantAvailability.swift
EvaluationsTarget/
  GoalSuggestionEvaluation.swift + Datasets/GoalCases.swift
```

## Prompt catalog with versions

```swift
nonisolated struct PromptSpec: Sendable {
    let id: String
    let version: Int
    let instructions: String
    let options: GenerationOptions
    /// Leave on, unless instructions already show a full example of the output.
    var includeSchemaInPrompt = true

    var tag: String { "\(id)@v\(version)" }
}

nonisolated enum PromptCatalog {
    static let goalSuggestions = PromptSpec(
        id: "goal-suggestions",
        version: 3,
        instructions: """
            You turn a person's free-text wishes into concrete, realistic goals.
            Create one goal per distinct wish. Never invent companies, prices or places \
            the person didn't mention or clearly imply.
            Write in the same language as the person's text.
            """,
        options: GenerationOptions(samplingMode: .greedy, maximumResponseTokens: 600)
    )

    static let workoutInsight = PromptSpec(
        id: "workout-insight",
        version: 2,
        instructions: """
            You are a strength coach. You get today's session, earlier sessions of the same \
            day, and recommendations already computed by the app. Interpret the trend in two \
            or three sentences and give one tip for next time. Don't repeat the recommendations.
            """,
        options: GenerationOptions(temperature: 0.7, maximumResponseTokens: 300)
    )
}
```

- Bump `version` on every wording change, so evaluation results and user feedback are tied to the exact prompt (`info: ["prompt": spec.tag]`).
- To A/B a prompt, keep `v3` and `v4` side by side, run the same evaluation on both (`GoalSuggestionEvaluation(spec: .goalSuggestionsV4)`), and ship the winner. Delete the loser afterwards.
- Instructions are code: review diffs, keep them short, and don't build them from user data.
- Keep wording that must vary per request (dates, the user's language, selected categories) in the **prompt**, built by the provider.

## Session factory

```swift
nonisolated struct SessionFactory: Sendable {
    var model: SystemLanguageModel = .default

    func makeSession(for spec: PromptSpec, tools: [any Tool] = []) -> LanguageModelSession {
        LanguageModelSession(model: model, tools: tools, instructions: spec.instructions)
    }
}
```

One place decides model, guardrails and use case. Tests and evaluations reuse it, so evaluations measure exactly what ships. On iOS 27, a routing variant picks the model per task without touching call sites:

```swift
@available(iOS 27, *)
nonisolated enum ModelChoice {
    /// Prefer the larger server model for heavy tasks when it's available and in quota.
    static func model(heavy: Bool) -> any LanguageModel {
        let cloud = PrivateCloudComputeLanguageModel()
        if heavy, cloud.isAvailable, !cloud.quotaUsage.isLimitReached {
            return cloud
        }
        return SystemLanguageModel.default
    }
}

@available(iOS 27, *)
nonisolated struct RoutingSessionFactory: Sendable {
    func makeSession(for spec: PromptSpec, heavy: Bool, tools: [any Tool] = []) -> LanguageModelSession {
        LanguageModelSession(model: ModelChoice.model(heavy: heavy), tools: tools, instructions: Instructions(spec.instructions))
    }
}
```

## Provider protocols and fakes

Features and view models depend on a small protocol with **domain** inputs and outputs. FoundationModels types stay inside the implementation.

```swift
protocol GoalSuggesting: Sendable {
    func suggestions(for text: String, around date: Date) async throws -> [GoalSuggestion]
}

nonisolated struct FakeGoalSuggester: GoalSuggesting {
    var result: Result<[GoalSuggestion], AssistantError>

    func suggestions(for text: String, around date: Date) async throws -> [GoalSuggestion] {
        try result.get()
    }
}
```

The on-device implementation is in SKILL.md (**Patterns**). The mapper it calls is where correctness lives:

```swift
nonisolated enum GoalSuggestionMapper {
    static func map(_ draft: GoalSuggestionsDraft, around date: Date, calendar: Calendar = .init(identifier: .gregorian)) -> [GoalSuggestion] {
        let window = calendar.date(byAdding: .month, value: -6, to: date)!...calendar.date(byAdding: .month, value: 6, to: date)!
        var seen = Set<String>()
        return draft.goals.compactMap { goal in
            let title = goal.title.trimmingCharacters(in: .whitespacesAndNewlines)
            guard !title.isEmpty, seen.insert(title.lowercased()).inserted else { return nil }
            let parsed = (try? Date(goal.targetDate, strategy: .iso8601.year().month().day())) ?? date
            let clamped = min(max(parsed, window.lowerBound), window.upperBound)
            let amount = [.finance, .purchase].contains(goal.category) ? goal.amount.map { Decimal($0) } : nil
            return GoalSuggestion(id: UUID(), title: title, category: goal.category, targetDate: clamped, amount: amount, notes: goal.notes)
        }
    }
}
```

Streaming features expose an `AsyncThrowingStream` of snapshots, so the fake can replay chunks:

```swift
protocol InsightWriting: Sendable {
    /// Yields the whole insight so far each time it grows.
    func insight(for stats: String) -> AsyncThrowingStream<String, any Error>
}

nonisolated struct OnDeviceInsightWriter: InsightWriting {
    var factory = SessionFactory()
    var spec = PromptCatalog.workoutInsight

    func insight(for stats: String) -> AsyncThrowingStream<String, any Error> {
        let (stream, continuation) = AsyncThrowingStream.makeStream(of: String.self, bufferingPolicy: .bufferingNewest(1))
        let session = factory.makeSession(for: spec)
        let options = spec.options
        let task = Task {
            do {
                for try await snapshot in session.streamResponse(to: stats, options: options) {
                    continuation.yield(snapshot.content)
                }
                continuation.finish()
            } catch {
                continuation.finish(throwing: AssistantError.map(error))
            }
        }
        continuation.onTermination = { _ in task.cancel() }
        return stream
    }
}

nonisolated struct FakeInsightWriter: InsightWriting {
    var chunks = ["Solid", "Solid session.", "Solid session. Add 2.5 kg next time."]
    func insight(for stats: String) -> AsyncThrowingStream<String, any Error> {
        AsyncThrowingStream { continuation in
            for chunk in chunks { continuation.yield(chunk) }
            continuation.finish()
        }
    }
}
```

Inject providers through the initializer or the SwiftUI environment. Previews use the fake. Don't use `static let shared`. For task ownership, cancellation and isolation details, see **swift-concurrency-pro** (optional).

## Several providers (on-device, Private Cloud Compute, your server)

When a feature can run on more than one backend, keep **one protocol** and add a router that chooses per request:

1. On-device if `AssistantAvailability.current() == .ready` and the input fits the budget.
2. Else Private Cloud Compute (iOS 27, `isAvailable`, `quotaUsage` below limit, user consented to cloud processing).
3. Else your own server provider, or hide the feature.

Make each fallback explicit in the UI ("Answered in the cloud") and in analytics. The prompts may differ per backend (a bigger model takes richer instructions), so give each backend its own `PromptSpec` version and evaluate each.

### Private Cloud Compute (iOS 27)

- `PrivateCloudComputeLanguageModel()` is Apple's larger server model. It has a larger context (32k tokens per WWDC26), reasoning, and image input, with a per-user quota. `availability` reasons are `.deviceNotEligible` and `.systemNotReady`. `quotaUsage.status` is `.belowLimit(isApproachingLimit:)` or `.limitReached`. `quotaUsage.limitIncreaseSuggestion?.show()` presents the system upsell.
- Errors: `PrivateCloudComputeLanguageModel.Error` with `.networkFailure`, `.quotaLimitReached` (`resetDate`), `.serviceUnavailable`. Map them alongside `LanguageModelError`:
  ```swift
  @available(iOS 27, *)
  func mapCloudError(_ error: any Error) -> AssistantError? {
      guard let error = error as? PrivateCloudComputeLanguageModel.Error else { return nil }
      switch error {
      case .quotaLimitReached: return .busy
      case .networkFailure, .serviceUnavailable: return .unavailable
      @unknown default: return .failed
      }
  }
  ```
- `ContextOptions(reasoningLevel: .light | .moderate | .deep)` trades latency for quality. `response.usage` reports input/cached/output/reasoning tokens. Log them per `spec.tag`.
- `isAvailable` can be `true` while requests still fail if the app lacks the Private Cloud Compute entitlement (observed when calling it from an unsigned test runner). Treat the first failure as "unavailable", and test the routing on a signed build.

```swift
@available(iOS 27, *)
func summarize(_ text: String) async throws -> String {
    let session = LanguageModelSession(
        model: ModelChoice.model(heavy: text.count > 8_000),
        instructions: "Summarize in five bullet points."
    )
    let response = try await session.respond(
        to: text,
        contextOptions: ContextOptions(reasoningLevel: .light)
    )
    print("tokens in:", response.usage.input.totalTokenCount, "out:", response.usage.output.totalTokenCount)
    return response.content
}
```

### The `LanguageModel` protocol (iOS 27)

`LanguageModelSession(model:)` accepts any `some LanguageModel`. `SystemLanguageModel` and `PrivateCloudComputeLanguageModel` conform. Third-party conformances (Apple's open-source `CoreAILanguageModel`/`MLXLanguageModel`, partner packages, Chat Completions servers via the Foundation Models utilities package) plug into the same sessions, tools and `@Generable` types. Check `model.capabilities.contains(.guidedGeneration | .toolCalling | .vision | .reasoning)` before relying on a feature. Keep API keys out of the binary: fetch short-lived tokens and store them in the Keychain.

## Custom adapters: don't start new adapter work

`SystemLanguageModel.Adapter` (custom LoRA adapters trained with Apple's toolkit) is **deprecated in iOS 26.4 and obsoleted in iOS 27** in the 27.2 SDK. Adapters were tied to one base-model version, so every OS model update needed a retrained adapter delivered via Background Assets. For domain behavior, use better instructions + `@Generable` constraints + tools + evaluations first. Then use a larger model (Private Cloud Compute) or a bundled model through `LanguageModel` on iOS 27. If an app already ships an adapter for iOS 26.0–26.3, gate it with `if #unavailable(iOS 26.4)` and plan its removal.

## Observability

- Log per request: `spec.tag`, model (on-device/PCC), latency, outcome (`ok`/`blocked`/`contextFull`/…), and on iOS 27 `usage` tokens. Never log user prompts or outputs in production analytics.
- Count guardrail blocks per spec. A spike after a prompt change means the prompt itself trips the guardrails.
- Offer "Report a problem" in debug/TestFlight builds that attaches `session.logFeedbackAttachment(...)` (see `generation.md`).
- Turn real failures (with consent) into `knownFailure` evaluation samples.

## Tools for prompt iteration (macOS 27)

- The `fm` command-line tool (`/usr/bin/fm`, run `sudo fm license` once) chats with the on-device model and Private Cloud Compute from Terminal. Use it to try instruction wording before editing code.
- Xcode Playgrounds (`#Playground`) run prompts inline in Xcode.
- The Evaluations framework is the decision-maker: a prompt change ships only if the suite stays above its floors (`evaluations.md`).

## Concurrency notes

- `LanguageModelSession` is a reference type that serializes requests: a second concurrent `respond` throws `concurrentRequests`. One session per task avoids that entirely.
- Provider structs are `Sendable` value types. View models are `@MainActor @Observable`. Generation runs in a `Task` the view model owns and cancels.
- Under `MainActor` default isolation, mark drafts, tools, mappers and providers `nonisolated`. Exceptions are noted in `tools.md` (`@SessionProperty`).
