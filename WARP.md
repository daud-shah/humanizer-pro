# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## What this repo is

A **Claude Code skill** implemented entirely as Markdown. No runtime dependencies, no build step.

The skill artifact is `SKILL.md`: Claude reads the YAML frontmatter (metadata + allowed tools) and follows the instructions that follow.

`README.md` is for humans: installation, usage, pattern reference table.

## Key files

- `SKILL.md`
  - The skill definition. Source of truth for all pattern rules.
  - YAML frontmatter: `name`, `version`, `description`, `allowed-tools`
  - Body: 30 AI writing patterns organized in 5 categories (A-E), process instructions, context-specific guidelines
- `README.md`
  - Installation and usage docs
  - Compact pattern summary table
  - Version history

When changing behavior, treat `SKILL.md` as source of truth. Update `README.md` to stay consistent.

## Common commands

### Install into Claude Code
```bash
mkdir -p ~/.claude/skills
git clone https://github.com/YOUR_USERNAME/humanizer-pro.git ~/.claude/skills/humanizer-pro
```

### Manual install
```bash
mkdir -p ~/.claude/skills/humanizer-pro
cp SKILL.md ~/.claude/skills/humanizer-pro/
```

## Making changes

### Versioning
- `SKILL.md` has a `version:` field in YAML frontmatter
- `README.md` has a "Version history" section
- Bump both when releasing changes

### Editing SKILL.md
- Preserve valid YAML frontmatter formatting
- Pattern numbering uses category codes (A1-A7, B1-B7, C1-C7, D1-D3, E1-E4)
- README tables reference these codes; keep them in sync

### Adding patterns
- Add to the appropriate category in SKILL.md
- Add a row to the matching table in README.md
- Bump the pattern count in both the SKILL.md description and README overview
