---
name: design-system-skill
description: Base design system for SwiftUI apps (iOS 26+). Starts with a short discovery questionnaire and maps the answers to tokens using product presets (wellness, productivity, fintech, education, social, fitness). Covers primitive/semantic/component tokens, Asset Catalog colors with Dark and High Contrast variants, spacing and radius scales, `@ScaledMetric`, Dynamic Type typography with custom fonts, motion tokens, theme injection with `@Entry`, Liquid Glass alignment, WCAG contrast tests, a token gallery preview, and migrating hardcoded styles. Use when starting an app's visual foundation, defining or refactoring a theme, adding brand colors, dark mode or high contrast, white-labeling, or cleaning up inconsistent styling. Trigger on design system, design tokens, theme, Theme.swift, brand color, palette, spacing scale, corner radius, typography, custom font, Dynamic Type, ScaledMetric, dark mode, high contrast, WCAG, contrast ratio.
---

# Design System

A design system here is a **small token layer plus a few components**, built on top of the system, not around it. Read what the project already has first (`Theme.swift`, `AppSpacing`, `*.colorset`, `Color+Extensions`). **Extend and consolidate it; don't replace it.**

## Step 1: Discovery (ask before writing tokens)

Ask these in one message. Accept short answers, and offer the preset that seems to fit as the default.

1. **Product area and core job**: what does someone open the app to do? (Map it to a preset in [references/product-presets.md](references/product-presets.md).)
2. **Audience**: age range, expertise, and context of use (on the go, at a desk, in the gym, at night).
3. **Three brand adjectives** (calm / bold / playful / precise / premium / warm …) and one thing the brand is *not*.
4. **Density**: airy and focused, or information-dense (lists, numbers, dashboards)?
5. **Appearance priority**: light-first, dark-first, or equal? Is there any reason to lock one (there almost never is)?
6. **Existing brand assets**: hex colors, a logo, a licensed font (with files), and any guidelines.
7. **Accessibility bar**: WCAG AA (the default) or AAA for body text? Any known audience needs (low vision, older users, color blindness)?
8. **Brands/themes**: one brand, user-selectable themes, or white-label for several clients?

Map the answers to decisions:

| Answer | Token decision |
|---|---|
| Product area | Preset: brand hue, type design, density, radius, motion personality |
| Adjectives calm/premium | Lower saturation, `.default` or `.serif` display type, `.smooth` motion, no bounce |
| Adjectives playful/warm | `.rounded` design, larger radii, `.bouncy` only for rewards |
| Dense | `Spacing.sm`/`md` rhythm, `.subheadline` rows, radius 10–14 |
| Airy | `md`/`lg` rhythm, `.body`/`.title3` rows, radius 20–28 |
| Dark-first | Tune the dark brand variant first, then derive light. Still ship both |
| AAA requested | 7:1 for body text pairs in the contrast test; HC variants must be stronger still |
| Existing brand hex | Becomes the **light** primitive. Derive dark/HC variants, then check contrast (a brand color often fails 4.5:1 with white, so darken the fill, not the logo) |
| White-label / themes | `Theme` struct in the environment (see "Themes and brands") |

Summarize the decisions back in a short table and get a yes before generating files.

## Rules

1. **Three layers.** *Primitives* (raw hex, `Palette.teal600`) live only in `DesignSystem/`. *Semantic* tokens (`brand`, `onBrand`, `canvas`, `surface`, `Spacing.md`, `Typography.body`) are what features use. *Component* tokens (`Card`'s padding, `BrandButtonStyle`'s height) stay inside the component. Features never reference a primitive.
2. **Name by role, not by look.** `.brand`, `.surface`, `.danger`, not `.teal`, `.lightGray`, `.red2`. A role stays put when the hue changes.
3. **Use the system first.** Text is `.primary`/`.secondary`/`.tertiary`. Backgrounds wrap the `systemGroupedBackground` family. Separators are `.separator`, fills are `.fill`. Add a custom semantic color only for brand and status. System colors already adapt to dark mode, Increase Contrast, vibrancy and future OS changes.
4. **Every custom color ships four variants**: Any, Dark, Any + High Contrast, Dark + High Contrast. The HIG asks for light and dark even in single-appearance apps so Liquid Glass can adapt. Put them in the Asset Catalog. Use the code-only `UIColor.dynamic(…)` helper only for computed or remote colors.
5. **Every fill has an "on" color** (`brand`/`onBrand`), and a test checks the pair: **4.5:1** for text and **3:1** for large text, icons and control boundaries, in all four contexts.
6. **Type is Dynamic Type.** Every font maps to a `Font.TextStyle`. Custom fonts use `.custom(_:size:relativeTo:)`, and `.system(size:)` is banned in features. Never cap Dynamic Type to rescue a layout.
7. **Spacing and radius are enums of `CGFloat`** on a 4-pt grid, with a handful of semantic aliases. Use `@ScaledMetric(relativeTo:)` for values that sit next to text (padding inside a chip or button, icon sizes).
8. **Nested corners are concentric.** Inside a rounded container, use `ConcentricRectangle()` (iOS 26), not a smaller hand-picked radius. Use `.containerShape(_:)` on the parent.
9. **Motion is tokens too.** Use `Motion.standard`/`.quick`/`.celebrate`. Under Reduce Motion, swap movement for opacity or nothing.
10. **Glass is the control layer; brand fills are the content layer.** See the Liquid Glass section.
11. **One file per concern in `App/DesignSystem/`**: `Palette.swift`, `Colors.swift`, `Spacing.swift`, `Typography.swift`, `Motion.swift`, `Theme.swift`, `Components/`, and `DesignSystemGallery.swift`.

## Colors

**Asset Catalog (preferred).** Create one color set per semantic role (`Brand`, `OnBrand`, `Danger`, …). Set *Appearances: Any, Dark* and tick *High Contrast*. Xcode's generated asset symbols (on by default: `ASSETCATALOG_COMPILER_GENERATE_SWIFT_ASSET_SYMBOL_EXTENSIONS = YES`) then add both `ColorResource.brand` and `extension ShapeStyle where Self == Color { static var brand }`, so this works with no hand-written code:

```swift
Text("Start").foregroundStyle(.onBrand).background(.brand, in: .capsule)
```

- ❌ Asset named `BrandColor`: Xcode strips the `Color` suffix and you get `.brand` anyway, which is confusing. Name it `Brand`.
- ❌ Hand-writing `static var brand` when an asset `Brand` exists: the declarations collide ("invalid redeclaration").
- ❌ `Color("Brand")`: stringly typed and unchecked. Use `.brand` or `Color(.brand)`.
- ❌ A color set whose Any and Dark values are identical. That isn't a dark variant.

See [references/tokens.md](references/tokens.md) for the Contents.json with all four variants.

**Code-only fallback.** SwiftUI has **no** `Color(light:dark:)` initializer. Wrap a dynamic `UIColor` instead:

```swift
extension UIColor {
    /// Light / dark, each with an optional Increase Contrast variant.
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

extension ShapeStyle where Self == Color {
    static var brand: Color {
        Color(uiColor: .dynamic(
            light: Palette.teal600, dark: Palette.teal300,
            lightHighContrast: Palette.teal800, darkHighContrast: Palette.teal200))
    }
    /// Wrap system colors so they keep adapting.
    static var canvas: Color { Color(uiColor: .systemGroupedBackground) }
    static var surface: Color { Color(uiColor: .secondarySystemGroupedBackground) }
    static var surfaceInset: Color { Color(uiColor: .tertiarySystemGroupedBackground) }
}
```

`Palette` (primitives) and `UIColor(hex:)` are in [references/tokens.md](references/tokens.md).

## Spacing, radius, typography, motion

```swift
enum Spacing {
    static let xxs: CGFloat = 4, xs: CGFloat = 8, sm: CGFloat = 12, md: CGFloat = 16
    static let lg: CGFloat = 24, xl: CGFloat = 32, xxl: CGFloat = 48
    static let screenEdge = md, cardPadding = md, stack = sm   // semantic aliases
}

enum Radius {
    static let sm: CGFloat = 8, md: CGFloat = 14, lg: CGFloat = 22
    static let card = lg
}

enum Typography {
    static let family: String? = "Inter"     // nil → SF
    static var title: Font { font(.title2, size: 22, weight: "SemiBold") }
    static var headline: Font { font(.headline, size: 17, weight: "SemiBold") }
    static var body: Font { font(.body, size: 17, weight: "Regular") }
    static var caption: Font { font(.caption, size: 12, weight: "Medium") }
    /// Changing numbers: SF Rounded with monospaced digits, so they don't jitter.
    static var metric: Font { .system(.title, design: .rounded, weight: .semibold).monospacedDigit() }

    private static func font(_ style: Font.TextStyle, size: CGFloat, weight: String) -> Font {
        guard let family, UIFont(name: "\(family)-\(weight)", size: size) != nil else {
            return .system(style)          // missing font file → SF, never Times
        }
        return .custom("\(family)-\(weight)", size: size, relativeTo: style)
    }
}

enum Motion {
    static let standard: Animation = .smooth(duration: 0.35)
    static let quick: Animation = .snappy(duration: 0.2)
    static let celebrate: Animation = .bouncy(duration: 0.5, extraBounce: 0.1)
}
```

- Use the base size from the text style's default at Large (body 17, headline 17, title2 22, caption 12). `relativeTo:` scales it from there.
- With no custom font, prefer `.fontDesign(.rounded)` (or `.serif`) at the root. Every system style picks it up.
- Spacing that sits next to text scales with it: `@ScaledMetric(relativeTo: .body) private var padding = Spacing.cardPadding`.
- The user's `AppSpacing` (13 steps, `s`/`m`/`xm`/`xxm` names) and MindFlow's `Theme.Spacing.page` show both failure modes: too many unnamed steps, or only use-named values. Keep about 7 steps plus 3–5 aliases.

## Themes and brands

For one brand, use asset colors and generated symbols, and stop there. For user-selectable themes or white-label builds, inject a value type and read it through a `ShapeStyle` that resolves at render time:

```swift
struct Theme: Sendable, Equatable {
    var name: String
    var brand: Color
    var onBrand: Color
    var accent: Color
    var fontDesign: Font.Design
    var cardRadius: CGFloat
    static let standard = Theme(name: "Standard", brand: .brand, onBrand: .onBrand,
                                accent: .orange, fontDesign: .default, cardRadius: Radius.card)
}

extension EnvironmentValues {
    @Entry var theme: Theme = .standard
}

struct ThemeColor: ShapeStyle {
    enum Role: Sendable { case brand, onBrand, accent }
    let role: Role
    func resolve(in environment: EnvironmentValues) -> Color {
        switch role {
        case .brand: environment.theme.brand
        case .onBrand: environment.theme.onBrand
        case .accent: environment.theme.accent
        }
    }
}

extension ShapeStyle where Self == ThemeColor {
    static var themeBrand: ThemeColor { ThemeColor(role: .brand) }
    static var themeOnBrand: ThemeColor { ThemeColor(role: .onBrand) }
}

// Root
ContentView()
    .environment(\.theme, theme)
    .tint(theme.brand)               // system controls, .glassProminent, toggles, links
    .fontDesign(theme.fontDesign)
```

- Each brand's colors are still asset color sets (with a "Provides Namespace" folder per brand) so they keep their dark and HC variants.
- Persist the selection with `@AppStorage` (a theme *name*, not the struct).
- Set the asset catalog **AccentColor** to the brand as well, so alerts, share sheets and widgets match before any view runs.

## Liquid Glass alignment

- **Glass is for the floating control layer** (toolbars, tab bars, floating buttons, sheets). Standard SwiftUI bars and sheets get it automatically, so don't put backgrounds on them.
- **Content (cards, rows, hero areas) uses opaque semantic surfaces**, not glass. Glass on glass, or glass on every card, is wrong.
- **Brand color goes in the content layer and the single primary action.** Use `.buttonStyle(.glassProminent)` for the one primary control, tinted by `.tint(...)`, and `.buttonStyle(.glass)` for the rest. The HIG asks you to apply color sparingly to glass: don't tint several controls in one bar.
- Custom glass: `.glassEffect(.regular.tint(theme.brand.opacity(0.3)).interactive(), in: .capsule)`. Group neighbors in `GlassEffectContainer(spacing:)` so they blend and morph. `GlassButtonStyle(_ glass:)` needs iOS 26.1, so guard it with `if #available(iOS 26.1, *)`.
- For a content-layer CTA (onboarding, empty states), a brand-filled `BrandButtonStyle` is right. See [references/tokens.md](references/tokens.md).
- **Accessibility comes free with system glass and materials.** They adapt to Reduce Transparency and Increase Contrast. Hand-rolled translucency doesn't: branch on `@Environment(\.accessibilityReduceTransparency)` for scrims and `opacity` fills, and on `\.colorSchemeContrast == .increased` only where an asset HC variant can't express it.
- **iOS 27** adds a system-wide Liquid Glass slider (clear ↔ tinted), darker glass edges and stronger specular highlights. Apps pick these up without code. So never depend on glass opacity for legibility, and keep labels on glass monochrome (`.primary`), or brand-tinted only on the prominent action. There's no new token API to adopt, and none of this skill's code needs iOS 27.

## Components (minimal)

Components consume tokens and own their component tokens. `Card` uses `.surface` and `Radius.card`. `BrandButtonStyle` uses `.themeBrand`/`.themeOnBrand` with a `@ScaledMetric` min height of 50. `FloatingActions` uses `GlassEffectContainer` with `.glass` and `.glassProminent`. Full code is in [references/tokens.md](references/tokens.md). For component API design (configuration, styles, variants) and preview matrices, see `swiftui-previews-skill` (optional, if installed).

## Contrast test (Swift Testing)

```swift
import Testing
import UIKit

enum WCAG {
    static func relativeLuminance(red: Double, green: Double, blue: Double) -> Double {
        func linear(_ c: Double) -> Double {
            let c = min(max(c, 0), 1)                    // clamp extended-sRGB / P3
            return c <= 0.04045 ? c / 12.92 : pow((c + 0.055) / 1.055, 2.4)
        }
        return 0.2126 * linear(red) + 0.7152 * linear(green) + 0.0722 * linear(blue)
    }
    static func luminance(_ color: UIColor) -> Double {
        var r: CGFloat = 0, g: CGFloat = 0, b: CGFloat = 0, a: CGFloat = 0
        color.getRed(&r, green: &g, blue: &b, alpha: &a)
        return relativeLuminance(red: r, green: g, blue: b)
    }
    static func contrastRatio(_ a: UIColor, _ b: UIColor) -> Double {
        let la = luminance(a), lb = luminance(b)
        return (max(la, lb) + 0.05) / (min(la, lb) + 0.05)
    }
}

enum AppearanceContext: String, CaseIterable, Sendable {
    case light, dark, lightHighContrast, darkHighContrast
    @MainActor var traits: UITraitCollection {
        UITraitCollection {
            $0.userInterfaceStyle = (self == .dark || self == .darkHighContrast) ? .dark : .light
            $0.accessibilityContrast = rawValue.hasSuffix("HighContrast") ? .high : .normal
        }
    }
}

@MainActor
struct ColorContrastTests {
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
        #expect(abs(WCAG.contrastRatio(UIColor(red: 0x76 / 255, green: 0x76 / 255, blue: 0x76 / 255, alpha: 1), .white) - 4.54) < 0.01)
    }
}
```

Put `WCAG`/`AppearanceContext` in the app (the gallery can show live ratios) and the test in the unit-test target. Add every new fill/on pair to `pairs`. Test asset colors from a test target hosted by the app, so `UIColor(.brand)` finds the bundle.

## Design System Gallery

Ship a `DesignSystemGallery` view (DEBUG, or behind a hidden settings row) that lists every color swatch, type role, spacing bar, radius and component. Preview it in light, dark, the alternate theme and `.dynamicTypeSize(.accessibility2)`. Full code is in [references/tokens.md](references/tokens.md). It's the review surface for designers and the first screen to check after any token change. Add Increase Contrast with the preview canvas's variants.

## Migrating a codebase

Work through one pattern at a time, building after each:

```bash
rg -n 'Color\((red|hex|white|"|\.sRGB)|UIColor\(red' --type swift      # literal colors
rg -n '\.font\(\.system\(size' --type swift                            # fixed-size fonts
rg -n '\.padding\((\.[a-z]+, )?[0-9]+|spacing: [0-9]+' --type swift      # magic spacing
rg -n 'cornerRadius: [0-9]+' --type swift                              # magic radii
rg -n 'withAnimation\(\.(easeInOut|spring|linear)' --type swift        # ad-hoc motion
```

| Found | Replace with |
|---|---|
| `Color(hex: "#…")`, `Color("AppColor")` | A semantic asset color, `.brand` |
| `.white`/`.black` as background or text | `.canvas`/`.surface`, `.primary` |
| `.gray` secondary text | `.secondary` |
| `.font(.system(size: 22, weight: .semibold))` | `Typography.title` (or `.title2.weight(.semibold)`) |
| `.padding(16)`, `.padding(.horizontal, 20)` | `.padding(Spacing.md)`, `.padding(.horizontal, Spacing.screenEdge)` |
| Odd values (13, 18, 20) | Round to the nearest step. Add an alias only if three or more call sites agree |
| `cornerRadius: 20` on a nested shape | `ConcentricRectangle()` |
| `.background(.ultraThinMaterial)` on a toolbar button | `.buttonStyle(.glass)` |

Keep old names as `@available(*, deprecated, renamed: "Spacing.md")` aliases for one release in big codebases, then delete them. For a broad review afterwards, `swiftui-pro` (optional) catches the remaining style issues. Layout-level spacing across size classes belongs to `adaptive-layouts-skill` (optional).

## Checklist

- [ ] Discovery answered and decisions confirmed
- [ ] Primitives private to `DesignSystem/`. Features use only semantic tokens
- [ ] Every custom color has Any/Dark/HC/Dark-HC variants and an "on" pair
- [ ] The contrast test passes in all four contexts
- [ ] Fonts scale (try the gallery at AX5). No `.system(size:)` outside `DesignSystem/`
- [ ] Glass only on controls, with one tinted primary action per bar
- [ ] Reduce Motion / Reduce Transparency honored in custom effects
- [ ] AccentColor asset = brand. The gallery previews in light, dark and the alternate theme
