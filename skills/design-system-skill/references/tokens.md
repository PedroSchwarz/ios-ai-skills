# Tokens: full reference implementation

All the code below type-checks as one module (Swift 6 language mode, iOS 26.0 deployment target, iOS 27.2 SDK). Split it into the files shown in each heading, under `App/DesignSystem/`.

## Asset Catalog color set with all four variants

`Assets.xcassets/Brand.colorset/Contents.json`. In Xcode: select the color, open the Attributes inspector, set **Appearances → Any, Dark**, and tick **High Contrast**. The JSON it writes looks like this (`actool` compiles it to the `Any`, `Dark`, `HighContrastAny` and `HighContrastDark` appearances):

```json
{
  "colors" : [
    { "idiom" : "universal",
      "color" : { "color-space" : "srgb", "components" : { "red" : "0x0F", "green" : "0x76", "blue" : "0x6E", "alpha" : "1.000" } } },
    { "idiom" : "universal",
      "appearances" : [ { "appearance" : "contrast", "value" : "high" } ],
      "color" : { "color-space" : "srgb", "components" : { "red" : "0x11", "green" : "0x5E", "blue" : "0x59", "alpha" : "1.000" } } },
    { "idiom" : "universal",
      "appearances" : [ { "appearance" : "luminosity", "value" : "dark" } ],
      "color" : { "color-space" : "srgb", "components" : { "red" : "0x5E", "green" : "0xEA", "blue" : "0xD4", "alpha" : "1.000" } } },
    { "idiom" : "universal",
      "appearances" : [ { "appearance" : "luminosity", "value" : "dark" }, { "appearance" : "contrast", "value" : "high" } ],
      "color" : { "color-space" : "srgb", "components" : { "red" : "0x99", "green" : "0xF6", "blue" : "0xE4", "alpha" : "1.000" } } }
  ],
  "info" : { "author" : "xcode", "version" : 1 }
}
```

Notes:
- Use **sRGB** for tokens unless the brand truly needs P3. The WCAG math assumes sRGB, and P3 values clamp when they're converted.
- Folder layout: `Colors/Brand`, `Colors/OnBrand`, `Colors/Status/Danger`, …. Tick **Provides Namespace** only for multi-brand catalogs (`Ocean/Brand`, `Forest/Brand`). Namespaced names generate nested symbols, so map them into the `Theme` struct and don't use them in feature code.
- Generated symbols strip a trailing `Color` from the name (`AppColor` becomes `.app`), so name sets by role, without the suffix.
- `AccentColor.colorset` is the app-wide tint. Make it the brand color, with the same four variants.

## Palette.swift + Colors.swift (primitives, the dynamic helper, code-only semantic colors)

Use this when colors must live in code (remote themes, Swift packages without asset catalogs, generated palettes). With an asset catalog, keep only `Palette` (as documentation of the raw values) and delete the `ShapeStyle` members that the assets generate.

```swift
import SwiftUI
import UIKit

// MARK: - Primitives (raw values; only DesignSystem files reference these)

/// Raw palette. Feature code never touches this — it uses semantic roles.
enum Palette {
    static let teal600 = UIColor(hex: 0x0F766E)
    static let teal300 = UIColor(hex: 0x5EEAD4)
    static let teal800 = UIColor(hex: 0x115E59)
    static let teal200 = UIColor(hex: 0x99F6E4)
    static let ink950 = UIColor(hex: 0x0B1220)
    static let white = UIColor(hex: 0xFFFFFF)
}

extension UIColor {
    convenience init(hex: UInt32, alpha: CGFloat = 1) {
        self.init(
            red: CGFloat((hex >> 16) & 0xFF) / 255,
            green: CGFloat((hex >> 8) & 0xFF) / 255,
            blue: CGFloat(hex & 0xFF) / 255,
            alpha: alpha
        )
    }

    /// Code-only dynamic color: light / dark, each with an optional Increase Contrast variant.
    /// SwiftUI has no `Color(light:dark:)`; this is the supported route.
    static func dynamic(
        light: UIColor, dark: UIColor,
        lightHighContrast: UIColor? = nil, darkHighContrast: UIColor? = nil
    ) -> UIColor {
        UIColor { traits in
            let high = traits.accessibilityContrast == .high
            switch traits.userInterfaceStyle {
            case .dark: return high ? (darkHighContrast ?? dark) : dark
            default: return high ? (lightHighContrast ?? light) : light
            }
        }
    }
}

// MARK: - Semantic colors (code-only fallback; prefer Asset Catalog colors)

extension ShapeStyle where Self == Color {
    /// Filled primary actions, selected states. Pair with `.onBrand`.
    static var brand: Color {
        Color(uiColor: .dynamic(
            light: Palette.teal600, dark: Palette.teal300,
            lightHighContrast: Palette.teal800, darkHighContrast: Palette.teal200))
    }
    /// Text/icons on a `.brand` fill.
    static var onBrand: Color {
        Color(uiColor: .dynamic(light: Palette.white, dark: Palette.ink950))
    }
    /// Screen background (grouped style). Wraps the system color so it keeps
    /// adapting to appearance, contrast and future OS changes.
    static var canvas: Color { Color(uiColor: .systemGroupedBackground) }
    /// Raised card on the canvas.
    static var surface: Color { Color(uiColor: .secondarySystemGroupedBackground) }
    /// Box inset in a card.
    static var surfaceInset: Color { Color(uiColor: .tertiarySystemGroupedBackground) }
}
```

## Spacing.swift, Typography.swift, Motion.swift

```swift
import SwiftUI
import UIKit

// MARK: - Spacing, radius

/// 4-pt grid. Name by step, not by use, so the scale stays small.
enum Spacing {
    static let xxs: CGFloat = 4
    static let xs: CGFloat = 8
    static let sm: CGFloat = 12
    static let md: CGFloat = 16
    static let lg: CGFloat = 24
    static let xl: CGFloat = 32
    static let xxl: CGFloat = 48

    /// Semantic aliases — what most call sites use.
    static let screenEdge = md
    static let cardPadding = md
    static let stack = sm
}

enum Radius {
    static let sm: CGFloat = 8
    static let md: CGFloat = 14
    static let lg: CGFloat = 22
    /// Cards. Nested shapes inside use `ConcentricRectangle()` instead of a smaller literal.
    static let card = lg
}

// MARK: - Typography

/// Type roles map 1:1 to Dynamic Type text styles so everything scales.
enum Typography {
    /// Bundled font family name (PostScript prefix), or nil for SF.
    static let family: String? = "Inter"

    static var largeTitle: Font { font(.largeTitle, size: 34, weight: "Bold") }
    static var title: Font { font(.title2, size: 22, weight: "SemiBold") }
    static var headline: Font { font(.headline, size: 17, weight: "SemiBold") }
    static var body: Font { font(.body, size: 17, weight: "Regular") }
    static var callout: Font { font(.callout, size: 16, weight: "Regular") }
    static var footnote: Font { font(.footnote, size: 13, weight: "Regular") }
    static var caption: Font { font(.caption, size: 12, weight: "Medium") }
    /// Numbers that change (timers, balances): SF with monospaced digits.
    static var metric: Font { .system(.title, design: .rounded, weight: .semibold).monospacedDigit() }

    private static func font(_ style: Font.TextStyle, size: CGFloat, weight: String) -> Font {
        guard let family, UIFont(name: "\(family)-\(weight)", size: size) != nil else {
            return .system(style)              // missing font → SF, never a crash or Times
        }
        return .custom("\(family)-\(weight)", size: size, relativeTo: style)
    }
}

// MARK: - Motion

enum Motion {
    /// Default for state changes inside a screen.
    static let standard: Animation = .smooth(duration: 0.35)
    /// Small toggles: selection, chips, a control appearing.
    static let quick: Animation = .snappy(duration: 0.2)
    /// Playful confirmation (completion, reward). Use rarely.
    static let celebrate: Animation = .bouncy(duration: 0.5, extraBounce: 0.1)

    /// Returns nil under Reduce Motion so `withAnimation(nil)` just cuts.
    static func respecting(_ reduceMotion: Bool, _ animation: Animation) -> Animation? {
        reduceMotion ? nil : animation
    }
}
```

Type scale reference: these are the Dynamic Type default sizes at the Large setting, and the base size you pass to `.custom(_:size:relativeTo:)`.

| Text style | Size | Typical role |
|---|---|---|
| `.largeTitle` | 34 | Screen title (large nav title) |
| `.title` / `.title2` / `.title3` | 28 / 22 / 20 | Section heroes, card titles |
| `.headline` | 17 semibold | Row titles, button labels |
| `.body` | 17 | Reading text |
| `.callout` | 16 | Secondary body |
| `.subheadline` | 15 | Dense row titles, metadata |
| `.footnote` | 13 | Supporting text |
| `.caption` / `.caption2` | 12 / 11 | Labels, badges |

Custom font checklist: add the files to the target, list them under `UIAppFonts` ("Fonts provided by application") in Info.plist, and use the **PostScript** name (`Inter-SemiBold`, not `Inter SemiBold`). Check it with `UIFont(name:size:)` in the gallery. The `Typography.font` fallback keeps the app on SF if a file is missing.

## Theme.swift (multi-brand, environment injection)

```swift
import SwiftUI

/// Multi-brand / white-label: one value type describing a brand, injected via the environment.
struct Theme: Sendable, Equatable {
    var name: String
    var brand: Color
    var onBrand: Color
    var accent: Color
    var fontDesign: Font.Design
    var cardRadius: CGFloat

    static let standard = Theme(
        name: "Standard", brand: .brand, onBrand: .onBrand, accent: .orange,
        fontDesign: .default, cardRadius: Radius.card)

    static let calm = Theme(
        name: "Calm", brand: Color(uiColor: .dynamic(light: UIColor(hex: 0x5B4BC4), dark: UIColor(hex: 0xB4A9FF))),
        onBrand: Color(uiColor: .dynamic(light: .white, dark: UIColor(hex: 0x1A1240))),
        accent: .mint, fontDesign: .rounded, cardRadius: 28)
}

extension EnvironmentValues {
    @Entry var theme: Theme = .standard
}

/// A ShapeStyle that reads the current theme at render time, so
/// `.foregroundStyle(.themeBrand)` follows whatever theme is injected above.
struct ThemeColor: ShapeStyle {
    enum Role: Sendable { case brand, onBrand, accent }
    let role: Role

    func resolve(in environment: EnvironmentValues) -> Color {
        let theme = environment.theme
        switch role {
        case .brand: return theme.brand
        case .onBrand: return theme.onBrand
        case .accent: return theme.accent
        }
    }
}

extension ShapeStyle where Self == ThemeColor {
    static var themeBrand: ThemeColor { ThemeColor(role: .brand) }
    static var themeOnBrand: ThemeColor { ThemeColor(role: .onBrand) }
    static var themeAccent: ThemeColor { ThemeColor(role: .accent) }
}

struct ThemedRoot: View {
    @AppStorage("themeName") private var themeName = Theme.standard.name
    var body: some View {
        let theme = themeName == Theme.calm.name ? Theme.calm : .standard
        ContentPlaceholder()
            .environment(\.theme, theme)
            .tint(theme.brand)                          // system controls + glassProminent pick this up
            .fontDesign(theme.fontDesign)
    }
}

private struct ContentPlaceholder: View {
    var body: some View { Text("Hello").foregroundStyle(.themeBrand) }
}
```

`ThemeColor` resolves when it's drawn, so a subtree re-themes just by changing `.environment(\.theme, …)`. Nothing has to be passed down by hand. Keep `Theme` `Sendable` and `Equatable` so `@Entry` comparisons stay cheap.

## Components (Card, BrandButtonStyle, glass controls)

```swift
import SwiftUI

/// Card: content-layer surface. Never glass — glass is for the control layer.
struct Card<Content: View>: View {
    @ScaledMetric(relativeTo: .body) private var padding = Spacing.cardPadding
    @Environment(\.theme) private var theme
    @ViewBuilder var content: Content

    var body: some View {
        VStack(alignment: .leading, spacing: Spacing.xs) { content }
            .padding(padding)
            .frame(maxWidth: .infinity, alignment: .leading)
            .background(.surface, in: .rect(cornerRadius: theme.cardRadius))
            .containerShape(.rect(cornerRadius: theme.cardRadius))
    }
}

/// A brand-filled button for content-layer CTAs (onboarding, empty states).
/// In toolbars and floating controls use `.buttonStyle(.glassProminent)` instead.
struct BrandButtonStyle: ButtonStyle {
    @Environment(\.isEnabled) private var isEnabled
    @Environment(\.accessibilityReduceMotion) private var reduceMotion
    @ScaledMetric(relativeTo: .headline) private var minHeight: CGFloat = 50

    func makeBody(configuration: Configuration) -> some View {
        configuration.label
            .font(Typography.headline)
            .foregroundStyle(.themeOnBrand)
            .frame(maxWidth: .infinity, minHeight: minHeight)
            .padding(.horizontal, Spacing.md)
            .background(.themeBrand, in: .capsule)
            .opacity(isEnabled ? 1 : 0.4)
            .scaleEffect(configuration.isPressed && !reduceMotion ? 0.97 : 1)
            .animation(Motion.quick, value: configuration.isPressed)
    }
}

extension ButtonStyle where Self == BrandButtonStyle {
    static var brand: BrandButtonStyle { BrandButtonStyle() }
}

/// Floating control layer: glass, tinted only for the single primary action.
struct FloatingActions: View {
    @Environment(\.theme) private var theme
    var body: some View {
        GlassEffectContainer(spacing: Spacing.sm) {
            HStack(spacing: Spacing.sm) {
                Button("Filter", systemImage: "line.3.horizontal.decrease") {}
                    .buttonStyle(.glass)
                Button("Add", systemImage: "plus") {}
                    .buttonStyle(.glassProminent)       // tinted by `.tint(theme.brand)`
            }
        }
    }
}

/// Custom glass element. Glass already adapts to Reduce Transparency / Increase Contrast.
struct StatusPill: View {
    let text: String
    @Environment(\.theme) private var theme

    var body: some View {
        Text(text)
            .font(Typography.caption)
            .padding(.horizontal, Spacing.sm)
            .padding(.vertical, Spacing.xxs)
            .glassEffect(.regular.tint(theme.brand.opacity(0.3)), in: .capsule)
    }
}

/// Nested shape following the card's corner automatically (iOS 26).
struct InsetThumbnail: View {
    var body: some View {
        ConcentricRectangle()
            .fill(.surfaceInset)
            .frame(height: 80)
    }
}

/// Hand-rolled translucency (scrims, opacity fills) does NOT adapt — branch on the setting.
struct HeroScrim: View {
    @Environment(\.accessibilityReduceTransparency) private var reduceTransparency
    var body: some View {
        LinearGradient(colors: [.clear, .black.opacity(reduceTransparency ? 0.85 : 0.45)],
                       startPoint: .center, endPoint: .bottom)
    }
}
```

Deeper component API design (style protocols, configuration, variants, preview matrices) is in `swiftui-previews-skill` (optional).

## Contrast.swift (in the app) + ContrastTests.swift (in the test target)

```swift
import UIKit

/// WCAG 2.x contrast math. Pure functions so tests can run anywhere.
enum WCAG {
    static func relativeLuminance(red: Double, green: Double, blue: Double) -> Double {
        func linear(_ c: Double) -> Double {
            let c = min(max(c, 0), 1)                     // clamp extended-sRGB / P3 overshoot
            return c <= 0.04045 ? c / 12.92 : pow((c + 0.055) / 1.055, 2.4)
        }
        return 0.2126 * linear(red) + 0.7152 * linear(green) + 0.0722 * linear(blue)
    }

    static func contrastRatio(_ a: UIColor, _ b: UIColor) -> Double {
        let la = luminance(a), lb = luminance(b)
        return (max(la, lb) + 0.05) / (min(la, lb) + 0.05)
    }

    static func luminance(_ color: UIColor) -> Double {
        var r: CGFloat = 0, g: CGFloat = 0, b: CGFloat = 0, a: CGFloat = 0
        color.getRed(&r, green: &g, blue: &b, alpha: &a)   // sRGB (extended) components
        return relativeLuminance(red: r, green: g, blue: b)
    }
}

/// The four appearance contexts every color token must pass in.
enum AppearanceContext: String, CaseIterable, Sendable {
    case light, dark, lightHighContrast, darkHighContrast

    @MainActor var traits: UITraitCollection {
        UITraitCollection {
            $0.userInterfaceStyle = (self == .dark || self == .darkHighContrast) ? .dark : .light
            $0.accessibilityContrast = rawValue.hasSuffix("HighContrast") ? .high : .normal
        }
    }
}
```

```swift
import Testing
import UIKit

@MainActor
struct ColorContrastTests {
    /// (foreground, background, minimum ratio). 4.5 body text, 3.0 large text / icons / UI parts.
    static let pairs: [(String, UIColor, UIColor, Double)] = [
        ("onBrand on brand", UIColor(.onBrand), UIColor(.brand), 4.5),
        ("label on canvas", .label, .systemGroupedBackground, 4.5),
        ("brand on surface (icons, links)", UIColor(.brand), .secondarySystemGroupedBackground, 3.0),
    ]

    @Test(arguments: AppearanceContext.allCases)
    func tokenPairsMeetContrast(context: AppearanceContext) {
        let traits = context.traits
        for (name, fg, bg, minimum) in Self.pairs {
            let ratio = WCAG.contrastRatio(fg.resolvedColor(with: traits), bg.resolvedColor(with: traits))
            #expect(ratio >= minimum, "\(name) in \(context): \(ratio) < \(minimum)")
        }
    }

    @Test func wcagMathMatchesReference() {
        #expect(abs(WCAG.contrastRatio(.black, .white) - 21) < 0.01)
        #expect(abs(WCAG.contrastRatio(UIColor(hex: 0x767676), .white) - 4.54) < 0.01)
    }
}
```

WCAG thresholds: **AA** is 4.5:1 for body text and 3:1 for large text (≥ 24 pt regular / 18.66 pt bold), icons and control boundaries. **AAA** is 7:1 and 4.5:1. HC variants should clearly exceed the normal ones. Aim for 7:1 on text pairs.

## DesignSystemGallery.swift

```swift
import SwiftUI

/// Every token on one screen. Keep it in the app target (DEBUG) and preview it.
struct DesignSystemGallery: View {
    private let colors: [(String, Color)] = [
        ("brand", .brand), ("onBrand", .onBrand), ("canvas", .canvas),
        ("surface", .surface), ("surfaceInset", .surfaceInset),
    ]
    private let spacing: [(String, CGFloat)] = [
        ("xxs", Spacing.xxs), ("xs", Spacing.xs), ("sm", Spacing.sm), ("md", Spacing.md),
        ("lg", Spacing.lg), ("xl", Spacing.xl), ("xxl", Spacing.xxl),
    ]
    private let type: [(String, Font)] = [
        ("largeTitle", Typography.largeTitle), ("title", Typography.title),
        ("headline", Typography.headline), ("body", Typography.body),
        ("callout", Typography.callout), ("footnote", Typography.footnote),
        ("caption", Typography.caption), ("metric 1,284", Typography.metric),
    ]

    var body: some View {
        List {
            Section("Color") {
                ForEach(colors, id: \.0) { name, color in
                    LabeledContent(name) {
                        RoundedRectangle(cornerRadius: Radius.sm)
                            .fill(color)
                            .strokeBorder(.separator)
                            .frame(width: 64, height: 32)
                    }
                }
            }
            Section("Type") {
                ForEach(type, id: \.0) { name, font in Text(name).font(font) }
            }
            Section("Spacing") {
                ForEach(spacing, id: \.0) { name, value in
                    LabeledContent("\(name) · \(Int(value))") {
                        Rectangle().fill(.brand).frame(width: value, height: 12)
                    }
                }
            }
            Section("Radius") {
                HStack(spacing: Spacing.md) {
                    ForEach([Radius.sm, Radius.md, Radius.lg], id: \.self) { r in
                        RoundedRectangle(cornerRadius: r).fill(.surfaceInset).frame(width: 56, height: 56)
                    }
                }
            }
            Section("Components") {
                Card {
                    Text("Card").font(Typography.headline)
                    Text("Surface, padding and radius tokens").font(Typography.footnote)
                        .foregroundStyle(.secondary)
                    InsetThumbnail()
                }
                .listRowInsets(EdgeInsets())
                .listRowBackground(Color.clear)
                Button("Brand button") {}.buttonStyle(.brand)
                FloatingActions()
                StatusPill(text: "Synced")
            }
        }
        .navigationTitle("Design System")
    }
}

#Preview("Light") { NavigationStack { DesignSystemGallery() } }
#Preview("Dark") { NavigationStack { DesignSystemGallery() }.preferredColorScheme(.dark) }
#Preview("Calm theme, XXL type") {
    NavigationStack { DesignSystemGallery() }
        .environment(\.theme, .calm)
        .tint(Theme.calm.brand)
        .dynamicTypeSize(.accessibility2)
}
```

## Migration helpers

```swift
import SwiftUI

/// Old names kept for one release so a large migration can land in slices.
enum AppSpacing {
    @available(*, deprecated, renamed: "Spacing.xxs") static let xxs: CGFloat = Spacing.xxs
    @available(*, deprecated, renamed: "Spacing.xs") static let xs: CGFloat = Spacing.xs
    @available(*, deprecated, renamed: "Spacing.md") static let s: CGFloat = Spacing.md
    @available(*, deprecated, renamed: "Spacing.lg") static let m: CGFloat = Spacing.lg
}

/// Reduce Motion: keep the state change, drop the movement.
struct RevealModifier: ViewModifier {
    let isVisible: Bool
    @Environment(\.accessibilityReduceMotion) private var reduceMotion
    func body(content: Content) -> some View {
        content
            .opacity(isVisible ? 1 : 0)
            .offset(y: isVisible || reduceMotion ? 0 : Spacing.lg)
            .animation(reduceMotion ? .easeInOut(duration: 0.2) : Motion.standard, value: isVisible)
    }
}
```
