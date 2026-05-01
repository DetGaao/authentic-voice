# Contributing to Authentic Voice

Contributions are welcome. The goal is to keep this skill sharp and current as AI writing patterns evolve.

## Ways to contribute

### Propose a banned word or phrase

Noticed a word that screams "AI wrote this"? Open an issue using the "Propose banned word/phrase" template. Include:

- The word or phrase
- Why it's an AI tell (frequency in AI output, rarity in human writing, etc.)
- A concrete alternative

Not every suggestion will be accepted. The bar: would a human editor flag this word in a professional context? If it's a normal word that AI just happens to use sometimes, it doesn't belong on the list.

### Propose a structural pattern

AI develops new writing habits as models change. If you spot a recurring structural pattern (sentence shapes, paragraph formulas, section layouts), open an issue describing it with 2-3 examples.

### Add a writing context

The skill currently covers email, doc, copy, marketing, and general. If you work in a context with distinct conventions (legal, academic, technical writing, social media), a PR adding context-specific tone rules is welcome.

### Fix something

Typos, unclear wording, bad examples — just open a PR.

## PR guidelines

- Keep changes focused. One pattern per PR is easier to review than a grab-bag.
- Include a before/after example for any new rule.
- Match the existing tone of the SKILL.md — direct, opinionated, concise.
- Don't add soft-ban words to the hard-ban list unless they're truly never appropriate outside their exception case.

## What doesn't belong

- Personal style preferences that aren't AI-specific tells
- Rules that would make the output worse (banning common words that humans use normally)
- Anything that requires external tooling or dependencies
