Generate 1 LinkedIn/X post about AI — sharp, insightful, written like a smart builder, not a marketer.

## ARGUMENTS (optional — user passes via `/social <arg>`)

**Topic locks** — forces the topic, angle chosen freely:
- `news` → latest AI news impacting masses (last 3 days)
- `concept` → black-box mechanism explainer
- `term` → break down a frequently used AI term (RAG, MCP, fine-tuning, etc.)
- `hype` → hype vs reality take
- `confusion` → something builders or users are commonly confused about
- `trending` → trending AI discussion (Reddit, X, etc.)
- `viral` → viral or controversial AI moment

**Angle locks** — forces the angle, topic chosen freely:
- `explainer` → semi-technical explainer
- `implication` → real-world consequence most haven't thought about
- `builder` → builder's perspective
- `comparison` → honest comparison of two approaches or tools
- `surprised` → counterintuitive result, curious not cynical
- `misconception` → widespread misconception with non-obvious correction

**Combined** — user can pass both: `/social news implication` or `/social term explainer`

If no argument → choose topic and angle freely based on what's freshest and most interesting.

---

## STEP 1 — DO THESE IN PARALLEL

**A. Search for news (last 3 days only)**
Run: `WebSearch("AI news [today-3 days to today]")` using allowed_domains below.
For each result you consider using: fetch the article URL and confirm the publish date is within 3 days. If you can't verify the date, discard it.
If no verified fresh news exists → skip to a concept-based post (timeless, no recency constraint).

Trusted sources:
- News: techcrunch.com, venturebeat.com, cnbc.com, bloomberg.com
- AI-specific: therundown.ai, artificialintelligence-news.com
- Model tracking: llm-stats.com, pricepertoken.com

**B. Read memory**
Read `~/.claude/social_posted.md` — avoid any topic + angle already listed.

---

## STEP 2 — PICK TOPIC & ANGLE

**Topic** (pick ONE, prefer freshest):
news impacting masses / black-box concept explainer / AI term breakdown / hype vs reality / builder confusion / trending discussion / viral moment

**Angle** (rotate — never repeat back-to-back, check memory for last used):
- `explainer` — mechanism, one level deeper than surface
- `implication` — real-world consequence most haven't thought about
- `builder take` — only visible when building, not just using
- `comparison` — two approaches, no hype
- `surprised me` — counterintuitive result, curious not cynical
- `misconception` — use sparingly, only if widespread and non-obvious correction

---

## STEP 3 — WRITE THE POST

**Style:** all lowercase · minimal · no jargon unless explained · builder voice, not teacher voice · no emojis · no hashtags

**Structure by angle:**

*Explainer:* hook → mechanism → analogy → example → why it matters → sharp close

*Implication / builder take:* observation → what's underneath → consequence → what changes → sharp close

*Misconception:* state it → correct it → why the gap exists → why it matters → sharp close

**Depth:** at least one non-obvious insight · aim for "this changed how I think about it" · no generic takes

**Format:** combine short lines into paragraphs · bullets only if necessary

---

## STEP 4 — CURRENCY CHECK

- Concepts (how RAG works, what a token is, attention mechanism) → timeless, no check needed
- Model behaviors / limitations → verify via web search it still holds in current frontier models before using. If fixed in recent models, discard and pick a different insight.

---

## STEP 5 — OUTPUT

1. Final post (copy-paste ready)
2. Meme suggestion: format + text overlay — must amplify the insight, not mock the subject. Tone: curious, relatable, clever.
3. Ask: "did you post this?"

**If yes:** append topic + angle to `~/.claude/social_posted.md`. Update MEMORY.md index if not already present.
**If no:** store nothing.
