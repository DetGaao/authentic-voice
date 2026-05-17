# Authentic Voice

Stop your AI from writing like an AI.

One skill. No dependencies. Install in 5 seconds.

## What it does

Authentic Voice is an [agent skill](https://agentskills.io) that rewrites how your AI assistant produces text. It targets the patterns that make AI output immediately recognizable: the banned vocabulary ("delve," "tapestry," "stands as a testament"), the structural tells (rule of three, hedging everything, participial padding), and the formatting habits (bold everything, em dashes everywhere).

It works across five writing contexts — email, documentation, website copy, marketing, and general prose — with tone rules specific to each.

## Install

```bash
npx skills add DetGaao/authentic-voice --global
```

Or project-level:

```bash
npx skills add DetGaao/authentic-voice
```

## Before and after

**Vocabulary cleanup:**

| Before (default AI) | After (with authentic-voice) |
|---|---|
| "Let's delve into the intricacies of the authentication system." | "Here's how the auth system works." |
| "The platform boasts a vibrant ecosystem, showcasing innovative solutions." | "The platform has 200+ plugins and an active developer community." |
| "This release unlocks a symphony of possibilities and stands as a beacon for the industry." | "This release adds bulk export, SSO, and an audit log." |
| "This stands as a testament to the team's meticulous commitment to quality." | "The team caught it because they test every release against production data." |

**Openers and transitions (new in v1.1.0):**

v1.1.0 targets the opener and transition moves that read as generated — and treats them as *patterns*, not a word blocklist.

| Before (default AI) | After (with authentic-voice) |
|---|---|
| "Great question! Let's dive right in." | (cut it — just answer) |
| "Ever wondered why your test suite keeps failing?" | "Your test suite fails one run in five. Here's the cause." |
| "What this means for you: the build is now faster." | "The build dropped from 94s to 11s." |
| "Buckle up — this one's a big release." | "This release replaces the cache layer." |

**Kept on purpose:** "Remember the flaky e2e suite that failed one run in five? Fixed." A *specific* rhetorical opener is a real hook, not slop. v1.1.0 separates the earned hook from the content-free curiosity gap instead of banning every question.

**Structural pattern fixes:**

| Before (default AI) | After (with authentic-voice) |
|---|---|
| "It's not just a tool — it's a partner in your creative journey." | "It handles the repetitive parts so you can focus on the interesting ones." |
| "The system is fast, reliable, and scalable." | "The system handles 50K concurrent users without breaking a sweat." |
| "The team shipped the feature, showcasing their dedication to user satisfaction." | "The team shipped the feature on Thursday." |
| "It could potentially be argued that this approach might represent a viable solution." | "This approach works. Here's why." |

**Doesn't over-correct (new in v1.1.0):**

Anti-AI rules, applied bluntly, strip the calibrated uncertainty that technical and analytical writing needs. v1.1.0 guards against that.

| Naive "de-AI" (wrong) | With authentic-voice |
|---|---|
| "Conversion is up. Ship it." (confidence faked, real caveats deleted) | "Conversion is up 4%, but the sample is small and ran six days. We don't know yet whether it holds. Don't ship on this." |

**Email tone:**

| Before (default AI) | After (with authentic-voice) |
|---|---|
| "I hope this email finds you well. I wanted to reach out regarding the upcoming deadline. Please don't hesitate to reach out if you have any questions." | "The deadline is Friday. Let me know if that's a problem." |

## What's inside

| Section | What it covers |
|---|---|
| Writing contexts | Context-specific register and tone (email, doc, copy, marketing, general) |
| Banned vocabulary | ~32 hard-banned words/phrases, ~13 soft-banned with exceptions |
| Structural patterns | AI patterns to avoid: performative openers and transitions (filler, generic hooks, pre-chewed takeaways, clever wrappers), rule of three, hedging, copula avoidance, and more |
| Formatting tells | Excessive bolding, em dash overuse, bullet-with-bold-header defaults |
| Tone rules | Per-context guidance (how email differs from docs differs from marketing) |
| Write like this | 4 generative moves: specificity, one defended claim per paragraph, deliberate cadence variance, a point of view |
| Voice and wit | When humor is earned vs. bolted on; dry as the default lean |
| Worked example | One full before/after rewrite, annotated |
| Self-check | Mechanical pass + 4-point judgment pass before delivering any text |

## Usage

The skill activates automatically for any writing task. You can also invoke it directly:

```
/authentic-voice          # general context
/authentic-voice email    # email-specific rules
/authentic-voice copy     # website copy rules
/authentic-voice marketing
/authentic-voice doc
```

## Why this exists

Every LLM draws from the same training distribution. Without intervention, they all produce the same tells: "delve into the intricacies," "not just X, but also Y," three bullet points with bold headers, hedged conclusions. People notice. Search engines notice.

This skill was built from [documented AI writing patterns](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI-generated_content) and refined through daily use. It's opinionated by design — the point is to break the defaults, not offer suggestions.

## Compatibility

Works with any agent that supports the [Agent Skills](https://agentskills.io) format:

- Claude Code
- Cursor
- Windsurf
- Copilot CLI
- Any skills-compatible agent

## Contributing

Found a pattern that should be banned? A context that needs its own rules? Open an issue or PR. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines and issue templates.

## License

Apache-2.0. See [LICENSE](LICENSE) for details.
