# ios-ai-skills

Private iOS/Swift skills for Claude Code, packaged as a plugin marketplace.

## Install (once, available in every project)

In Claude Code:

```
/plugin marketplace add PedroSchwarz/ios-ai-skills
/plugin install ios-skills@ios-ai-skills
```

The repo is private, so this uses your local git credentials (SSH key or `gh auth login`).

## Skills

| Skill | Covers |
|---|---|
| `foundation-models-skill` | On-device Foundation Models: `LanguageModelSession`, `@Generable`/`@Guide` structured output, streaming, tools, errors and guardrails, prompt catalog and provider protocol for scale, evaluations with the `Evaluations` framework |
| `swiftui-previews-skill` | `#Preview` variants, `@Previewable`, `PreviewModifier`, design options side by side, mock fixtures, reusable component APIs (styles, modifiers, slots) |
| `adaptive-layouts-skill` | iPhone layouts (sizes, orientation, foldable), plus iPad, macOS and watchOS layouts only for targets the project has |
| `design-system-skill` | Product-driven tokens: semantic colors, spacing, radii, Dynamic Type typography, motion, `Environment` theming, Liquid Glass, contrast tests, token gallery |

Targets iOS 26+, Swift 6 language mode, Xcode 27. Each skill works on its own; where another skill goes deeper (including `swiftui-pro`, `swift-testing-pro`, `swiftdata-pro`, `swift-concurrency-pro`), it's mentioned as optional.

## Update

```
/plugin marketplace update ios-ai-skills
```

Bump `version` in `.claude-plugin/plugin.json` when you change skills so installs pick up the new version.

## Adding a skill

Create `skills/<skill-name>/SKILL.md`:

```markdown
---
name: skill-name
description: What it does and when Claude should use it.
---

# Instructions
...
```

The frontmatter must start at column 0, and `name` should match the folder name.
