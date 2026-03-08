# Humanizer Pro

**Stop publishing AI-sounding text.** This Claude skill detects and removes 30 AI writing patterns from any text, then runs a second-pass audit to catch what the first pass missed.

Based on [Wikipedia's "Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) guide, maintained by WikiProject AI Cleanup, plus additional patterns from real-world AI detection.

---

## Why this exists

AI writing has tells. Experienced readers spot them instantly: the em dashes, the "delve into", the rule-of-three lists, the "it's not just X, it's Y" constructions. Even if the content is good, these patterns scream "I didn't write this."

This skill teaches Claude to find and fix those patterns in your text. Works for blog posts, articles, research papers, documentation, proposals, emails, LinkedIn posts, or anything else you write.

---

## Quick start

### Option 1: Claude Code (recommended)

```bash
git clone https://github.com/DaudAhmad-AI/humanizer-pro.git ~/.claude/skills/humanizer-pro
```

Then in Claude Code:
```
/humanizer-pro

[paste your text]
```

### Option 2: Claude.ai Projects

1. Download `SKILL.md` from this repo
2. Go to any Claude.ai Project
3. Add `SKILL.md` as a Project Knowledge file
4. Start a conversation and say "humanize this: [your text]"

### Option 3: Manual install

```bash
mkdir -p ~/.claude/skills/humanizer-pro
curl -o ~/.claude/skills/humanizer-pro/SKILL.md https://raw.githubusercontent.com/DaudAhmad-AI/humanizer-pro/main/SKILL.md
```

---

## Usage examples

**Basic:**
```
Humanize this: [paste AI-sounding text]
```

**With context:**
```
Humanize this blog post: [text]
Humanize this for an academic paper: [text]
Humanize this LinkedIn post: [text]
Humanize this technical documentation: [text]
```

**Just check:**
```
What AI patterns do you see in this text? [text]
```

---

## What it detects: 30 patterns across 5 categories

### A. Content patterns (7)

| Code | Pattern | AI does this | Fix |
|------|---------|-------------|-----|
| A1 | Significance inflation | "marking a pivotal moment in the evolution of..." | State the fact. Skip the inflation. |
| A2 | Notability name-dropping | "cited in NYT, BBC, FT, and The Hindu" | One source, one specific claim |
| A3 | Superficial -ing analyses | "symbolizing... reflecting... showcasing..." | Remove or support with evidence |
| A4 | Promotional language | "nestled within the breathtaking region" | Plain description: "a town in the Gonder region" |
| A5 | Vague attributions | "Experts believe..." | Name the expert, cite the source |
| A6 | Formulaic challenges | "Despite challenges... continues to thrive" | Specific facts about actual problems |
| A7 | Broader implications padding | "speaks to a larger conversation about..." | State the specific point |

### B. Language patterns (7)

| Code | Pattern | AI does this | Fix |
|------|---------|-------------|-----|
| B1 | AI vocabulary | "delve", "landscape", "tapestry", "leverage" | Plain English: "look at", "field", "use" |
| B2 | Copula avoidance | "serves as", "stands as", "functions as" | "is", "has" |
| B3 | Negative parallelisms | "It's not just X; it's Y" | Just say Y |
| B4 | Rule of three | "innovation, inspiration, and insights" | Use the natural number of items |
| B5 | Synonym cycling | protagonist / main character / central figure / hero | Pick one, repeat it |
| B6 | False ranges | "from the Big Bang to dark matter" | List the topics |
| B7 | Transition overload | "Furthermore... Moreover... Consequently..." | Let sentences connect through content |

### C. Style patterns (7)

| Code | Pattern | AI does this | Fix |
|------|---------|-------------|-----|
| C1 | Em dash overuse | "this concept--born from--is changing--everything" | Commas, periods, parentheses |
| C2 | Boldface overuse | **Every** **term** **bolded** | Bold only when truly needed |
| C3 | Inline-header lists | "**Speed:** Generation is faster" | Write in prose |
| C4 | Title case headings | "Strategic Negotiations And Partnerships" | Sentence case |
| C5 | Emoji decoration | Rocket and lightbulb on every bullet | Remove in non-casual contexts |
| C6 | Curly quotes | Fancy quotation marks | Straight quotes |
| C7 | Mechanical parallelism | Every sentence the same length and shape | Vary structure |

### D. Communication patterns (3)

| Code | Pattern | AI does this | Fix |
|------|---------|-------------|-----|
| D1 | Chatbot artifacts | "I hope this helps! Let me know if..." | Remove entirely |
| D2 | Cutoff disclaimers | "While details are limited..." | Find the info or remove |
| D3 | Sycophantic tone | "Great question! Absolutely right!" | Respond directly |

### E. Filler and hedging (4)

| Code | Pattern | AI does this | Fix |
|------|---------|-------------|-----|
| E1 | Filler phrases | "In order to", "Due to the fact that" | "To", "Because" |
| E2 | Excessive hedging | "could potentially possibly be argued" | "may" |
| E3 | Generic conclusions | "The future looks bright" | Specific next steps |
| E4 | Rhetorical throat-clearing | "When we think about X, there's a lot to consider..." | Start with the point |

---

## How it works

Three-pass process:

**Pass 1 - Pattern scan:** Identifies and rewrites all 30 patterns.

**Pass 2 - AI audit:** Asks "What still sounds AI-generated?" and fixes remaining tells.

**Pass 3 - Voice check:** Reads the result and asks "Does this sound written or assembled?" Adds human texture where needed.

### Context-aware

The skill adapts to what you're writing:

- **Academic/technical:** Keeps appropriate hedging, removes AI vocab and vague citations
- **Blog/article:** Full voice treatment with personality and opinions
- **Business/professional:** Removes filler and sycophancy, keeps measured tone
- **Social media:** Maximum directness, zero fluff
- **Documentation:** Cuts promotional language, keeps structure and precision

---

## Before and after

**Before (AI-sounding):**
> Great question! Here is an essay on this topic. I hope this helps!
>
> AI-assisted coding serves as an enduring testament to the transformative potential of large language models, marking a pivotal moment in the evolution of software development. In today's rapidly evolving technological landscape, these groundbreaking tools--nestled at the intersection of research and practice--are reshaping how engineers ideate, iterate, and deliver, underscoring their vital role in modern workflows.

**After (human):**
> AI coding assistants can speed up the boring parts of the job. They're great at boilerplate: config files and the little glue code you don't want to write.
>
> The dangerous part is how confident the suggestions look. I've accepted code that compiled and passed lint, then discovered later it missed the point because I stopped paying attention.
>
> If you treat it like autocomplete and review every line, it's useful. If you use it to avoid thinking, it will help you ship bugs faster.

---

## Credits

Pattern catalog based on [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) by [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup).

Original humanizer concept by [blader](https://github.com/blader/humanizer). This is an extended rewrite with 30 patterns (up from 24), category organization, context-aware modes, and a three-pass process.

Built by **Daud Ahmad** - AI/Computer Vision Engineer. [LinkedIn](https://linkedin.com/in/YOUR_LINKEDIN) | [Fiverr](https://fiverr.com/YOUR_FIVERR)

---

## Version history

| Version | Changes |
|---------|---------|
| 3.0.0 | Major rewrite: 30 patterns, category codes (A-E), context modes, three-pass process, 6 new patterns |
| 2.2.0 | Added AI audit second pass |
| 2.1.0 | Added before/after for all 24 patterns |
| 2.0.0 | Complete rewrite from Wikipedia source |
| 1.0.0 | Initial release |

## License

MIT
