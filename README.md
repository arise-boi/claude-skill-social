# /social — Claude Code Social Post Generator

A Claude Code skill that generates one sharp LinkedIn or X post about AI — written in a builder's voice, not a marketer's. Avoids repeating topics/angles you've already posted.

## What it does

1. **Searches for fresh AI news** (last 3 days) from trusted sources — TechCrunch, VentureBeat, The Rundown, etc.
2. **Reads your post history** from `~/.claude/social_posted.md` to avoid repeating topics or angles
3. **Picks a topic + angle** from a curated rotation (explainer, implication, builder take, comparison, misconception, etc.)
4. **Writes the post** — all lowercase, no emojis, no hashtags, builder voice with at least one non-obvious insight
5. **Suggests a meme** to pair with it
6. **Logs to history** if you confirm you posted it

## Requirements

- [Claude Code](https://claude.ai/code)

## Installation

```bash
curl -o ~/.claude/commands/social.md \
  https://raw.githubusercontent.com/arise-boi/claude-skill-social/main/social.md
```

Or manually: copy `social.md` into `~/.claude/commands/social.md`.

The skill reads/writes post history to `~/.claude/social_posted.md`. This file is created automatically on first use.

## Usage

```
/social
```

With optional topic or angle locks:

```
/social news              ← force latest AI news topic
/social concept           ← force a mechanism explainer
/social hype              ← force hype vs reality take
/social explainer         ← force explainer angle
/social implication       ← force real-world consequence angle
/social news implication  ← combine topic + angle lock
```

**Topic locks:** `news` · `concept` · `term` · `hype` · `confusion` · `trending` · `viral`

**Angle locks:** `explainer` · `implication` · `builder` · `comparison` · `surprised` · `misconception`

## Post style

- All lowercase
- No emojis, no hashtags
- Builder voice — written like someone who builds with AI, not someone selling it
- At least one non-obvious insight per post
- Short paragraphs, not bullet lists
