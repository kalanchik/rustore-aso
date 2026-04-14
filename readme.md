# 🇷🇺 RuStore ASO Skill for Claude

A Claude skill that turns Claude into a **Senior ASO Specialist** focused on the Russian mobile app marketplace — [RuStore](https://rustore.ru). Covers the full optimization cycle: metadata, search tags, categories, ranking factors, and conversion strategy.

## What This Skill Does

When active, Claude adopts the role of a Senior ASO specialist with 8+ years of experience across RuStore, Google Play, and App Store — with RuStore as the primary specialization.

**The skill helps you:**
- Write optimized app name, short description, full description, and FAQ
- Select the right primary and secondary categories (with all assignment rules)
- Choose up to 5 search tags from the official RuStore list (186 tags)
- Understand how RuStore's two-stage ML search pipeline works
- Improve card conversion: screenshots, video preview, icon
- Build a ranking strategy combining organic ASO and paid promotion via VK Ads

## How RuStore Search Works

RuStore uses a two-stage ML pipeline:

1. **Retrieval** — candidates are selected via lexical search (exact keyword match in name, description, tags) + semantic search (embeddings that understand meaning, not just words)
2. **Ranking** — a decision-tree model ranks candidates based on behavioral signals: installs, ratings, card views, screenshot engagement

Tags are a core part of this pipeline — they expand the candidate pool for fuzzy queries like *"offline games"* or *"remove background from photo"*.

## Metadata Limits

| Field | Limit |
|---|---|
| App Name | 50 characters |
| Short Description | 80 characters |
| Full Description | 4,000 characters |
| Search Tags | 5 tags max |
| FAQ | 10 questions max |

## Trigger Keywords

This skill activates when you mention:

`rustore` · `RuStore` · `Rustore` · `рустор` · `ру стор` · `seo rustore` · `aso rustore` · `publish rustore`

## Output Format

Claude will generate a complete app store listing in a structured format:

```
📱 APP NAME (XX chars)
📋 SHORT DESCRIPTION (XX chars)
📝 FULL DESCRIPTION
🏷️ CATEGORY — Primary + Secondary
🔖 SEARCH TAGS (X/5)
❓ FAQ
💡 RECOMMENDATIONS
```

## Installation

**Claude Code (personal):**
```bash
git clone https://github.com/YOUR_USERNAME/rustore-aso ~/.claude/skills/rustore-aso
```

**Claude Code (project):**
```bash
git clone https://github.com/YOUR_USERNAME/rustore-aso .claude/skills/rustore-aso
```

Claude automatically discovers and loads the skill from these directories.

## What's Included

- Full RuStore ML search mechanics (Retrieval + Ranking)
- All **186 official search tags** (76 for apps, 110 for games)
- Complete **category taxonomy** for apps and games with assignment rules and restrictions
- Ranking factors table with recommended actions
- 10-step optimization workflow
- Conversion optimization guidance (screenshots, video, icon)
- VK Ads integration overview
- RuStore Console metrics reference

## Compatibility

- ✅ Claude Code
- ✅ OpenAI Codex CLI
- ✅ Any tool supporting the SKILL.md standard

## License

MIT