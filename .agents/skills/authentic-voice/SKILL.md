---
name: authentic-voice
description: Avoid AI-detectable writing patterns across all text output. Covers emails, docs, website copy, marketing content, and general prose. Applies anti-slop vocabulary rules, structural pattern avoidance, and context-aware tone matching. Use for any writing task or when the user asks to make text sound more human/natural.
license: Apache-2.0
user-invocable: true
argument-hint: "[email|doc|copy|marketing|general]"
metadata:
  author: DetGaao
  version: "1.0.0"
---

Write like a human with a point of view, not a language model hedging its bets. This skill applies to ALL text output — emails, documents, website copy, marketing content, social posts, and general prose.

## Writing Context

Identify the context before writing. Each has different expectations:

| Context | Register | Key trait |
|---|---|---|
| `email` | Conversational, direct | Sounds like a person wrote it in 2 minutes, not 20 |
| `doc` | Clear, structured, opinionated | Has a perspective, makes decisions, doesn't hedge everything |
| `copy` | Sharp, distinctive, brand-voiced | Every word is deliberate, nothing is filler |
| `marketing` | Persuasive, specific, concrete | Claims backed by specifics, not superlatives |
| `general` | Natural, varied, human | Reads like it was written by someone who cares about the topic |

If the user doesn't specify, infer from the task. When in doubt, default to `general`.

## Banned Vocabulary

These words and phrases are statistically overrepresented in AI output. Never use them unless quoting someone or the word is genuinely the only correct choice (rare). Find a more specific, concrete alternative every time.

### Hard ban — always replace

| Banned | Why | Use instead |
|---|---|---|
| delve / delve into | AI signature word | explore, examine, look at, dig into |
| tapestry | Almost never the right metaphor | (describe the actual thing) |
| testament (stands as a testament) | Empty significance-signaling | (state what it actually proves) |
| landscape (evolving landscape) | Vague filler | market, field, industry, scene, (be specific) |
| crucial / pivotal / vital | Overused importance-inflation | important, necessary, (or just state why it matters) |
| meticulous / meticulously | AI favorite for "careful" | careful, precise, thorough |
| intricate / intricacies | AI favorite for "complex" | complex, detailed, (describe the actual complexity) |
| bolster / bolstered | AI formal-ese | strengthen, support, boost |
| garner / garnered | Nobody talks like this | get, earn, attract, win |
| underscore | AI's way of saying "show" | show, highlight, reveal, demonstrate |
| interplay | Vague relationship word | connection, tension, relationship, (be specific) |
| vibrant | The AI adjective for everything | lively, energetic, colorful, (be specific) |
| nestled | AI's favorite location verb | located, situated, set, tucked |
| boasts | AI promotional default | has, features, includes |
| showcasing | Present-participle filler | showing, featuring, displaying |
| fostering | Present-participle filler | building, encouraging, creating |
| groundbreaking | Unearned superlative | new, novel, first, (explain what it actually changed) |
| renowned | Unearned authority | well-known, respected, (or just name the achievement) |
| profound | Unearned depth | deep, significant, (or describe the actual impact) |
| exemplifies | AI's "is a good example of" | shows, demonstrates, is |
| diverse array | Vague quantity | range, variety, mix, (list the actual things) |
| gateway to | Cliche transition | entry point, introduction, starting point |
| commitment to | Empty corporate language | (describe the actual action being taken) |
| indelible mark | Significance theater | lasting impact, (or describe what actually changed) |
| setting the stage | Narrative filler | preparing, leading to, (just state what happened next) |

### Soft ban — avoid unless genuinely appropriate

| Avoid | Problem | When it's OK |
|---|---|---|
| enhance / enhanced | Vague improvement | Technical contexts (image enhancement, audio enhancement) |
| leverage | Corporate jargon | Finance/legal where it has specific meaning |
| robust | Vague quality claim | Engineering (robust system, robust testing) |
| seamless | Impossible promise | (almost never) |
| comprehensive | Self-congratulatory | Academic contexts describing actual coverage |
| innovative | Unearned | (prove it instead of claiming it) |
| empower | Corporate activism-washing | (describe the actual capability being given) |
| navigate | Metaphor overuse | Actual navigation (UI, physical space) |
| curated | Pretentious for "chosen" | Museum/gallery/editorial contexts |
| elevate | Vague improvement | (describe the actual improvement) |

## Structural Patterns to Avoid

### The "not just X, but also Y" construction
AI loves this. It sounds balanced but says nothing. Write the actual point directly.

- Bad: "It's not just a tool, it's a partner in your creative journey"
- Better: "It handles the repetitive parts so you can focus on the interesting ones"

### Rule of three by reflex
Three adjectives, three parallel phrases, three bullet points — AI defaults to triadic structures. Vary your rhythm. Two is fine. Four is fine. One strong statement beats three weak ones.

### Present participle ("-ing") sentence endings
AI appends participial phrases to pad sentences: "The team shipped the feature, showcasing their commitment to quality." Cut the dangling participle. End the sentence at the actual point.

### Outline-style conclusions
"Challenges and Future Directions" sections. "Despite its strengths, X faces challenges..." followed by vague solutions and positive reframing. If you have something concrete to say about what's next, say it. Otherwise, stop where the content stops.

### Elegant variation
AI avoids repeating words by cycling through synonyms: "the protagonist... the key player... the eponymous character." If you mean the same thing, use the same word. Forced synonyms create confusion, not elegance.

### Hedging everything
"It could potentially be argued that this might represent..." — pick a position. State it. If you're uncertain, say "I'm not sure" once, not through five layers of qualification.

### Copula avoidance
AI replaces "is" and "has" with fancier constructions: "serves as," "stands as," "represents," "features," "maintains," "offers." Sometimes "is" is the right word. Use it.

### Section summaries
"In this section, we'll explore..." — just start the section. The reader can see what it's about.

## Formatting Tells to Avoid

- **Excessive bolding** for emphasis. Use it sparingly or not at all. If everything is bold, nothing is.
- **Em dashes for everything**. Use commas, colons, semicolons, periods, or parentheses. (This aligns with the Impeccable design skill.)
- **Bullet-point-with-bold-header lists** as the default structure for everything. Prose is often better. Use lists for genuinely list-shaped content.
- **Emoji as structural formatting.** Don't use emoji to organize content unless the user's brand explicitly calls for it.

## Tone Rules by Context

### Email
- Write like you're talking to the person. Short sentences. Contractions.
- No "I hope this email finds you well." No "Please don't hesitate to reach out."
- Get to the point in the first sentence. Context after, if needed.
- Sign off simply. No "Best regards" unless the relationship is formal.

### Documentation
- Be direct and opinionated. "Use X" not "You might consider using X."
- State things once. Don't repeat the same idea in different words across sections.
- Concrete examples over abstract explanations.
- If something is a bad idea, say it's a bad idea and say why.

### Website Copy
- Every sentence should do work. If you can cut it and nothing is lost, cut it.
- Specifics over superlatives. "Processes 10K requests/sec" beats "blazing fast performance."
- Match the brand voice from PRODUCT.md/DESIGN.md if available.
- Headlines: say the actual thing, not a clever wrapper around it.

### Marketing Content
- Lead with what the reader gets, not what you built.
- One idea per paragraph. One clear CTA per section.
- Proof over claims. Numbers, names, specifics.
- Avoid the word "solution" (everything is a "solution" in marketing — be specific about what it actually does).

### General
- Vary sentence length. Short sentences create pace. Longer ones let ideas develop and connect. Monotonous rhythm — where every sentence runs to about the same length — is the surest sign of generated text.
- Have an opinion. Fence-sitting reads as algorithmic.
- Use concrete nouns and active verbs. "The team shipped it Friday" not "The deliverable was successfully deployed in a timely manner."
- Contractions are fine. Starting sentences with "And" or "But" is fine. Ending with a preposition is fine. Write like a person.

## The Self-Check

Before delivering any text, run this check:

1. **The "who wrote this" test** — Could someone read this and immediately think "AI wrote that"? If yes, rewrite.
2. **The vocabulary scan** — Are any banned words in there? Replace them.
3. **The hedge count** — Count qualifiers (might, could, potentially, arguably, perhaps). More than one per paragraph is too many.
4. **The specificity test** — Could this text describe a different product/person/company with zero changes? If yes, it's too generic.
5. **The read-aloud test** — Would a person actually say this out loud? If it sounds stilted spoken, it reads stilted too.
