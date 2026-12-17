# ADR-0035 — The writing standard states the target, and the check names the patterns

- Status: Accepted
- Date: 2026-12-17
- Initiative: none (bundle-wide, changes the shared writing-style block and `Writing Style.md`)
- Amends: [ADR-0032](0032-one-paragraph-is-one-line.md) (the shared block keeps its "One paragraph, one line" bullet, reworded)

## Context

Agents that followed the bundle's writing rules still wrote sentences like "The acceptance holds as written, because every file has a verdict." The ban lists caught words and long dashes, and three sentence shapes went through: a ", because" tail that defends the claim before it, an "X, not Y" contrast, and a thing that acts like a person ("the acceptance holds").

The bundle taught two of those shapes itself. `Writing Style.md` gave "Say the thing first, the reason second" with a because-example, its good examples were contrasts ("Order is a linked list, not a number", "A service does not wake up. It starts."), and most of its rules were written as "not X" pairs. An agent copies the style of the text it reads (the same cause as ADR-0032).

Public sources agree on the mechanism. A model that reads "do not write X" becomes more likely to write X ([arXiv 2511.12381](https://arxiv.org/abs/2511.12381)). Anthropic's Opus 5.5 guide says a general "avoid a generic AI look" instruction swaps one default for another, and naming the exact patterns works ([Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)). All nine models in a 2026 study used more inanimate subjects with animate verbs than people do ([arXiv 2610.29162](https://arxiv.org/abs/2610.29162)).

## Decision

The body of `Writing Style.md` and the shared `## Talk simple, write like a human` block state the text to write, each rule with a worked example. The words and sentence shapes to remove sit in one place, the pass before saving, as a word list, a table of sentence shapes with a rewrite for each, sources, and a grep.

- New sections: "Write literally" (the literal verb, a named actor), "Say what the thing is" (use a contrast only when the reader would otherwise believe the wrong thing), and "Give a reason when the reader needs it" (in the order that reads naturally, with no defensive ", because" tail).
- Every good example in the guide is rewritten without the contrast and because shapes.
- The pre-save grep gains ", because", the trailing ", not" form, "rather than", "serves as", "-ing" tails, "verdict" and the spaced hyphen.
- The shared block in all fourteen `SKILL.md` files is rewritten the same way and keeps its wrapping at 100 columns.

## Consequences

Easier: the agent reads a target and a worked example for each rule, and fewer named bad patterns sit in its context. The shapes that still slip through have one list, a rewrite, and a grep.

Harder: a contrast or a reason the reader needs now matches the grep too, so a person judges each hit. The pattern list ages as models change, so a maintainer adds a new shape when it shows up in output again and again. The ", because" tail and the closing line have no public source yet, only user reviews.
