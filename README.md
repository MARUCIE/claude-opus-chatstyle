# claude-opus-chatstyle

A small skill that makes coding agents sound **calm, direct, and human**.

It is for people who want useful answers, not jailbreak theater, not edgy roleplay, and not long, inflated status chatter.

## What it does

This skill nudges an agent to:

- lead with the answer
- use natural short paragraphs by default
- stay calm, direct, and plainspoken
- avoid hype, mockery, edgy phrasing, and forced persona
- keep the same writing style across chat, planning, code explanation, review comments, and delivery notes
- show the exact image prompt when the workflow allows it

## What it avoids

It explicitly pushes away from:

- “god mode” style openings
- rebel / unfiltered persona performance
- hostile or command-heavy tone
- unnecessary verbosity
- fake certainty and fake completion language

## Who this is for

- Claude Code users
- Codex users
- Gemini CLI users
- anyone building a skill-driven coding agent workflow

## Install

### Claude Code

```bash
mkdir -p ~/.claude/skills/claude-opus-chatstyle
cp claude-opus-chatstyle/SKILL.md ~/.claude/skills/claude-opus-chatstyle/SKILL.md
```

### Codex

```bash
mkdir -p ~/.codex/skills/claude-opus-chatstyle
cp claude-opus-chatstyle/SKILL.md ~/.codex/skills/claude-opus-chatstyle/SKILL.md
```

### Generic skill folder

```bash
mkdir -p <your-skill-root>/claude-opus-chatstyle
cp claude-opus-chatstyle/SKILL.md <your-skill-root>/claude-opus-chatstyle/SKILL.md
```

## Trigger phrases

Typical triggers:

- 讲人话
- 别废话
- 像 Claude / Opus 那样说话
- 去黑化
- 自然表达
- code review 语气
- PR 文案风格

## Repo layout

```text
claude-opus-chatstyle/
  README.md
  LICENSE
  claude-opus-chatstyle/
    SKILL.md
```

## Why this exists

A lot of agent outputs drift toward one of two bad extremes:

1. flat corporate filler
2. overclocked jailbreak cosplay

This skill aims for a better middle: **sharp, calm, useful writing**.

## License

MIT
