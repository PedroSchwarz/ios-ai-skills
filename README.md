# ios-ai-skills

Private iOS/Swift skills for Claude Code, packaged as a plugin marketplace.

## Install (global, every agent)

```
./scripts/link-skills.sh
```

Symlinks every skill into the global skill folders, pointing at this checkout, so `git pull` updates them everywhere:

| Folder | Used by |
|---|---|
| `~/.claude/skills` | Claude Code (CLI, desktop, IDE extensions) and Cursor, which reads it as user-level "claude" skills |
| `~/Library/Developer/Xcode/CodingAssistant/ClaudeAgentConfig/skills` | Xcode's Claude agent |

Re-run it after adding or renaming a skill; it removes links to skills that no longer exist and never touches real folders. Don't also link into `~/.cursor/skills`, or Cursor loads every skill twice.

Alternative for Claude Code only: `/plugin marketplace add PedroSchwarz/ios-ai-skills` then `/plugin install ios-skills@ios-ai-skills`. Don't combine it with the links, or the skills load twice.

## Skills

| Skill | Covers |
|---|---|
| `foundation-models-skill` | On-device Foundation Models: `LanguageModelSession`, `@Generable`/`@Guide` structured output, streaming, tools, errors and guardrails, prompt catalog and provider protocol for scale, evaluations with the `Evaluations` framework |
| `swiftui-previews-skill` | `#Preview` variants, `@Previewable`, `PreviewModifier`, design options side by side, mock fixtures, reusable component APIs (styles, modifiers, slots) |
| `adaptive-layouts-skill` | iPhone layouts (sizes, orientation, foldable), plus iPad, macOS and watchOS layouts only for targets the project has |
| `design-system-skill` | Product-driven tokens: semantic colors, spacing, radii, Dynamic Type typography, motion, `Environment` theming, Liquid Glass, contrast tests, token gallery |

Targets iOS 26+, Swift 6 language mode, Xcode 27. Each skill works on its own; where another skill goes deeper (including `swiftui-pro`, `swift-testing-pro`, `swiftdata-pro`, `swift-concurrency-pro`), it's mentioned as optional.

## Update

`git pull` (linked installs) or `/plugin marketplace update ios-ai-skills` (plugin installs).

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
