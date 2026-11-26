# Product presets

Starting points, not final brands. Each one gives the brand fill in four variants, its "on" color, type, density, radius and motion. Canvas and surfaces stay on the system grouped backgrounds unless the brand needs a tinted canvas. Status colors default to system `.red`/`.green`/`.orange`, which already ship HC variants. Use the custom hexes below only for text on surfaces.

Contrast was computed with the WCAG 2.x formula (sRGB). "On" is the onBrand-on-brand ratio. "Surface" is brand against `secondarySystemGroupedBackground` (#FFFFFF light, #1C1C1E dark), which is what matters for brand-colored icons and links. Re-run the contrast test after any tweak.

| Preset | Brand L / D | Brand HC L / HC D | onBrand L / D | On (L / D / HC L / HC D) | Surface (L / D) |
|---|---|---|---|---|---|
| Core (teal) | `#0F766E` / `#5EEAD4` | `#115E59` / `#99F6E4` | `#FFFFFF` / `#0B1220` | 5.47 / 12.66 / 7.58 / 14.85 | 5.47 / 11.50 |
| Wellness | `#2F6F5E` / `#8FD3BC` | `#1F5446` / `#B5E8D6` | `#FFFFFF` / `#0B2A22` | 5.91 / 8.92 / 8.70 / 11.31 | 5.91 / 9.89 |
| Productivity | `#3B5BDB` / `#91A7FF` | `#2B44B0` / `#BAC8FF` | `#FFFFFF` / `#0B1640` | 5.67 / 7.63 / 8.21 / 10.63 | 5.67 / 7.43 |
| Fintech | `#1D4ED8` / `#93B4FF` | `#1E3A8A` / `#BFD3FF` | `#FFFFFF` / `#0A1A3F` | 6.70 / 8.29 / 10.36 / 11.34 | 6.70 / 8.27 |
| Education | `#6D28D9` / `#C4B5FD` | `#5B21B6` / `#DDD6FE` | `#FFFFFF` / `#2A0F5C` | 7.10 / 8.61 / 8.98 / 11.45 | 7.10 / 9.22 |
| Social | `#C2255C` / `#FF8FB1` | `#9C1C4A` / `#FFB8CE` | `#FFFFFF` / `#3D0018` | 5.66 / 8.10 / 7.84 / 10.73 | 5.66 / 7.95 |
| Fitness | `#C2410C` / `#FB923C` | `#9A3412` / `#FDBA74` | `#FFFFFF` / `#2B0E00` | 5.18 / 7.96 / 7.31 / 10.68 | 5.18 / 7.52 |

Dark-mode brand fills are lighter and less saturated, with a **dark** onBrand. White text on a light-mode-saturated fill in dark mode usually fails, or vibrates.

## Wellness / health / meditation

- **Feel:** calm, safe, unhurried. Not clinical, not gamified.
- **Color:** sage/teal brand. A warm accent (soft amber `.orange`) only for streaks or reminders. Consider a lightly tinted canvas (e.g. `#F4F7F5` light / `#0E1412` dark) to soften system white. Retest contrast if you do.
- **Type:** `.fontDesign(.rounded)`, or a humanist sans (Nunito, Source Sans). Reading content uses `.body`, never smaller. Generous line spacing (`.lineSpacing(4)` on long text).
- **Density:** airy. Card padding `Spacing.lg` (24), stack `Spacing.md`, one primary action per screen.
- **Radius:** large. Cards 24–28, buttons capsule.
- **Motion:** slow and soft: `.smooth(duration: 0.5)`, breathing loops with `.easeInOut(duration: 4).repeatForever()`. No bounce. Under Reduce Motion, use static states (breathing becomes a number countdown).
- **Accessibility bar:** AA minimum, but plan for older users: test at AX3.
- **Health data:** never color alone for in/out of range. Pair it with an SF Symbol and text.

## Productivity / tasks / notes

- **Feel:** precise, quiet, fast. The content is the hero.
- **Color:** indigo/blue brand used **only** for interactive elements and selection. Priority flags use system colors plus symbol shape (`flag.fill` vs `exclamationmark.2`).
- **Type:** SF default. Rows use `.body`/`.subheadline`, metadata `.footnote` + `.secondary`. `.monospacedDigit()` for due-time columns.
- **Density:** compact. Rows have `Spacing.sm` vertical padding, `screenEdge` 16, stack `Spacing.xs`.
- **Radius:** small to medium (8–14). Rows aren't cards. Use `List` with `.insetGrouped`.
- **Motion:** snappy: `.snappy(duration: 0.2)` for check-off, `.smooth` for reordering. Completion can use `.sensoryFeedback(.success, trigger:)` instead of extra animation.
- **Glass:** heavy toolbar use. Exactly one `.glassProminent` (Add), everything else `.glass`.

## Fintech / banking / budgeting

- **Feel:** trustworthy, precise, premium. Never playful about money.
- **Color:** deep blue brand. Gains/losses as text: gain `#1B7F3B` / `#4ADE80` (5.07 / 9.76 on surface), loss `#C62828` / `#FF8A80` (5.62 / 7.45). **Always** pair them with ▲/▼ or +/−. In some regions (e.g. China), red means "up", so make the gain/loss colors a locale-aware token, not hardcoded semantics.
- **Type:** SF default, balances in `Typography.metric` (rounded, monospaced digits) or `.system(.largeTitle, design: .default).monospacedDigit()`. Format with `.currency(code:)`, and never build currency strings by hand.
- **Density:** medium. Generous around the balance, compact in transaction lists.
- **Radius:** medium (12–16). Crisp and restrained.
- **Motion:** minimal and fast (`.smooth(duration: 0.25)`). Use `.contentTransition(.numericText())` for changing amounts. No bounce.
- **Accessibility bar:** AA, AAA on balances and transaction amounts. Redact sensitive values (`.privacySensitive()`).

## Education / learning / language

- **Feel:** encouraging, curious, clear. Playful in rewards, calm in reading.
- **Color:** violet brand plus a warm accent (orange/amber) for progress and streaks. Correct/incorrect use system green/red **plus** a symbol and haptic.
- **Type:** UI in `.rounded`. Long-form lessons can use `.fontDesign(.serif)` (New York) at `.body` or `.title3` for reading comfort. Mark answers with weight, not only color.
- **Density:** airy in lessons (one idea per screen), medium in course lists.
- **Radius:** large (20–24) with chunky tap targets (min 44 pt, preferably 50+).
- **Motion:** `.bouncy` for correct answers, level-ups and streaks only. `.smooth` elsewhere. Under Reduce Motion, keep the haptic and the color change and drop the bounce.
- **Accessibility bar:** AA. Younger and ESL audiences benefit from larger defaults. Test at XXL and AX2.

## Social / community / messaging

- **Feel:** expressive, lively, personal. User content (photos, avatars) carries the color.
- **Color:** vivid pink/coral brand on interactive elements. The chrome stays neutral because user photos are already loud. Over media, use the system glass/material and monochrome labels, as the HIG asks for colorful backgrounds.
- **Type:** SF default (or the brand's display face for titles only). Usernames use `.headline`, timestamps `.caption` + `.secondary`.
- **Density:** medium. Feed cards run edge-to-edge or with `Spacing.xs` gutters.
- **Radius:** full circles for avatars, 16–20 for media, capsule for reactions.
- **Motion:** fast and springy (`.snappy`, `.bouncy` for likes and reactions), plus matched-geometry/zoom transitions for media. Respect Reduce Motion (no zoom; use a cross-fade).

## Fitness / sports / activity

- **Feel:** energetic, bold, focused mid-workout.
- **Color:** dark-first. Orange brand, high-contrast metrics, zone colors (system blue/green/yellow/orange/red) with text labels.
- **Type:** big numbers: `.system(.largeTitle, design: .rounded, weight: .bold).monospacedDigit()`, or `.width(.condensed)` for wide metrics. Labels in `.caption` uppercase with `.tracking(0.5)`.
- **Density:** glanceable during workouts (huge type, 2–3 metrics) and dense in history (charts, lists).
- **Radius:** medium (14–20).
- **Motion:** snappy and physical (`.snappy`, `.bouncy` on goal completion). Rings animate with `.smooth(duration: 0.8)`. Under Reduce Motion, jump straight to the final value.
- **Accessibility bar:** AA, with extra contrast outdoors: test the dark HC variant in sunlight conditions and make it the strongest.

## Adapting a preset to an existing brand color

1. Put the brand hex in as the **light** brand. If white on it is below 4.5:1, darken it (lower HSL lightness) until it passes. Keep the original for the logo and illustrations.
2. Dark variant: raise lightness to about 70–80% and lower saturation by 10–20%. Pair it with a near-black onBrand tinted toward the hue.
3. HC variants: about 15% darker (light) and 15% lighter (dark) than the normal variants.
4. Run the contrast test. Look at the gallery in all four contexts and on a real device outdoors.
