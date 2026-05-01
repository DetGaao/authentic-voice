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

## What's inside

| Section | What it covers |
|---|---|
| Writing contexts | Context-specific register and tone (email, doc, copy, marketing, general) |
| Banned vocabulary | ~30 hard-banned words/phrases, ~10 soft-banned with exceptions |
| Structural patterns | 8 AI writing patterns to avoid (hedging, elegant variation, copula avoidance, etc.) |
| Formatting tells | Excessive bolding, em dash overuse, bullet-with-bold-header defaults |
| Tone rules | Per-context guidance (how email differs from docs differs from marketing) |
| Self-check | 5-point checklist before delivering any text |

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

Found a pattern that should be banned? A context that needs its own rules? Open an issue or PR.

## License

Apache-2.0. See [LICENSE](LICENSE) for details.
