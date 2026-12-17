# Writing Style: documents a person wants to read

**Reviewed**: 2026-12-17

## What this is

Every file ArcDLC writes is read by a human. The bar is a new engineer on their second day: they
open the file and understand the system without asking anyone.

Machine-flavoured prose fails that bar. It is smooth, long and evenly balanced, and the reader
finishes a paragraph without one fact they can act on. This file is the writing standard that keeps
it out.

It applies to everything the ArcDLC skills produce: architecture documents (AIC, arc42, Tech Stack
Canvas, TOGAF, C4), ADRs, `CONTEXT.md`, policies under `docs/policies/`, plan tasks, gap findings,
commit messages, and the HTML variants of all of them.

It applies to what the agent says in chat as well. A reply is prose a person reads once, so the same
rules hold: plain English, literal words, concrete names, no long dashes, no praise.

Completeness holds in chat too. A rule, path, decision, trade-off, open question or acceptance
criterion that bears on what the reader does next goes into the reply, however long the reply gets.
Short means no padding: cut filler words, repetition and warm-up, and keep every fact. A long reply
that carries five facts is better than a short one that carries three and hides two.

Three rules stand above the rest:

1. Write plain English. Short sentences, common words, a named actor.
2. Keep all the content. Plain words, full content, always.
3. Write literally and directly. The fewest words that carry the fact, with no metaphor and no
   rhetorical question.

## How this guide is built

The body of this guide describes the text to write, each rule with a worked example. The words and
sentence shapes to remove are collected in one place, "The pass before you save", next to the grep
that finds them.

The split follows two findings. A model that reads "do not write X" is more likely to write X ([Mann
et al., arXiv 2511.12381](https://arxiv.org/abs/2511.12381)). A general instruction to avoid an AI
style makes a model swap one default for another, and naming the exact pattern works better
([Anthropic, Prompting Claude Opus
5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)).
So each rule states the target, and the check at the end names the patterns. See
[ADR-0035](../../../docs/adr/0035-the-writing-standard-states-the-target-and-the-check-names-the-patterns.md).

## Scope: text this guide leaves alone

Keep these exactly as they are:

- **Code and identifiers.** Paths, flags, config keys, type names, slugs. `--plan`, `kebab-case`,
  `plan-format.md` stay exactly as they are.
- **Lines a format contract owns.** The initiative registry line `- [Title](docs/aics/<slug>/aic.md)
  — summary` uses a long dash by contract, and `arctool sync` writes it. The plan format's keys are
  fixed too. The contract wins over style.
- **Headings and field names a template defines.** arc42 section 5 is "Building Block View", a
  stacked noun phrase, and it keeps that name. Rename nothing the template names.
- **Quoted material.** Error text, log lines, a standard's wording, the user's own words. Quote
  exactly, then explain in your own plain words.
- **Domain terms.** See "Keep the domain words" below.

## Start with the fact

A document starts with its first fact, and so does every section and every paragraph. Begin each
sentence with its subject. The order of the sentences already shows how they connect, so a
transition word adds nothing.

Use the plain word: use, let, important, to, a number, the actual list. The "Word list" under "The
pass before you save" maps the usual machine words to their plain replacements.

A sentence that needs an intensifier to sound strong is missing a fact. Add the fact and drop the
intensifier. Two intensifiers do extra damage: "honestly" implies the sentences around it were less
honest, and "clearly" tells a reader who missed the point that they are slow. One word may stay:
`actually`, when it marks a real contrast, as in "code you actually read" (read, as opposed to
assumed) or "what the diff actually does" (as opposed to what the task title claimed).

A document states decisions and reasons. Praise and hedging carry neither, so they go.

If the template asks for a summary section, write it. A section that did not ask for one ends with
its last fact.

## Write literally

Use the literal word for a technical fact. A service starts. A test passes. A file has a result. A
person or a program does the action.

```
Bad:  The acceptance holds as written, because every file has a verdict.
Good: All acceptance criteria pass. I checked all 12 files.
```

The bad line makes a thing act like a person ("the acceptance holds") and uses a court word for a
test result ("verdict"). Models write this way far more often than people do: in a 2026 study, all
nine frontier and near-frontier models used more inanimate subjects with animate verbs than human
writers ([Clark, Martin, Mahowald, arXiv 2610.29162](https://arxiv.org/abs/2610.29162)). Anthropic
calls the wider family "mannered prose", a figure of speech used where a literal phrase exists, and
its fix is to use the literal phrase ([Prompting Claude Fable
5.1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1)).

- Name the subject and state the fact. The history of how the team got there belongs in ADRs and
  git.
- A walk-through of one concrete case is often the clearest way to explain how something works: "An
  event on which Trigger 1 fires runs Trigger 5 and never touches Trigger 4."
- A question a reader would ask ("why Postgres?") gets its answer in a statement. Titles and lines
  are statements.
- Every line informs. A teaser or a headline informs nobody.

**Say what must happen.** A task, a policy, and an acceptance criterion state the required behaviour
as fact: "The alerter retries three times, then dead-letters." Hedged forms such as "should consider
retrying" or "aims to handle failures" leave the reader to guess the rule.

**Use the fewest words.** Cut every word that carries only tone. If a shorter form keeps every fact,
the shorter form is the correct one. Shortening keeps all the material (see "Plain words, full
content"), and it keeps the sentence one a person would say out loud. "Policy 1's class-time
shutdown requirement" is shorter than "Policy 1 requires a shutdown during class time", and harder
to read.

```
Bad:  One message out, and the three places it goes
Good: Implement the alerter service
```

The bad line is short and plain and holds no banned word. It fails anyway: it names no component and
no action, so the reader has to open the body to learn the subject.

## Say what the thing is

Describe a thing by what it is. A sentence about what it is not makes the reader picture the wrong
thing first and then drop it.

```
Bad:  Order is a linked list, not a number.
Good: Order is a linked list: each trigger points to the next one.
```

Use a contrast when the reader would otherwise believe the wrong thing and both halves carry a fact:
"We didn't lose the backups. We lost the encryption keys."
([blader/humanizer](https://github.com/blader/humanizer)). For a choice between options, name the
option you chose, then the one rejected option a reader would ask about and the reason it lost.

Wikipedia lists the contrast family ("Not X, but Y", "Y rather than X") among the signs of AI
writing ([Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)).

## Give a reason when the reader needs it

A reason belongs in the text when the reader needs it to act, to decide, or to accept a decision.
"Policies are published one per message. NATS refuses a message over 8 MB." The second sentence
tells the reader why they cannot batch them, so it stays.

A reason that only defends the sentence before it is water. In "The acceptance holds, because every
file has a verdict" the second half tells the reader nothing the first half did not.

- A choice carries its reason unless any engineer on the team would know it.
- A goal or a constraint is an input. State it, and add one line of reason only when it is not plain
  and the author wants it there.
- Put the reason where the reader decides: next to the choice.
- Use the order that reads naturally. The facts and then the proposal: "The load test passed with
  zero errors, and the vendor's renewal price doubled. I propose we finish the migration this year."
  Or the decision and then the reason: "I reject the request, because you are the only developer on
  call that week." A ", because" tail on sentence after sentence is the machine pattern.

## Name the thing

Every title that names work is an instruction: an imperative verb plus its object.

- **Task titles, gap titles, commit subjects.** "Implement the alerter service." "Add the `arctool
  order` command." "Bump arctool to 0.11.0."
- Name the real component, file, or command. If you cannot name it, the work is not defined yet.
- **The architecture document H1** is the initiative name, a short noun phrase: `# Task Ordering`.
  `arctool sync` prints it as the registry link label, right before the summary, so an instruction
  there states the summary twice.
- **The ADR H1** states the decision: "A paragraph in a generated document is one line". The
  decision is already made, so an instruction is the wrong tense.
- **Section headings** name their subject: "Alerter service". "How a message finds its way" names no
  subject.
- The rule in "Say who does what" about breaking stacked nouns into a sentence is for prose. A title
  stays a label: shorten the noun stack, and keep it a label.
- Headings a template owns are exempt. See "Scope".

| Do not write | Write |
| --- | --- |
| One message out, and the three places it goes | Implement the alerter service |
| Making validation stricter | Reject a task block with no Acceptance section |
| The road to atomic writes | Write the status line with temp-file plus rename |
| So how do we ship this? | Add the release workflow |

## No long dashes

Break a sentence with a full stop, a comma, a colon, or brackets. The em dash (`—`), the en dash
(`–`) and a hyphen with a space on each side (` - `) are the loudest tell there is.

Pick the punctuation that fits the thought:

- A full stop, when the two halves are two thoughts. Usually the right answer.
- A comma, when it is an aside.
- A colon, when what follows explains what came before.
- Brackets, when the text is an aside the sentence could drop.

```
Bad:  We store sessions in Postgres — we already run it — and the volume is small.
Good: We store sessions in Postgres. We already run it, and the volume is small.

Bad:  The parser is strict — every task needs an Acceptance section.
Good: The parser is strict: every task needs an Acceptance section.
```

Hyphens inside words stay: `install-agnostic`, `--strict`, `arcdlc-plan`, `2026-09-04`. So does a
long dash inside a line a format contract owns (see "Scope").

## Prose and form

A text built only to pass rules against filler fails in its own way: every item cut to the same
mould, every paragraph a stack of labelled fields (Context, Decision, Justification, Trade-offs),
every sentence the same clipped length. Nothing in it is wrong, it reads like a form a machine
filled in, and engineers stop reading it.

- **Let the content pick the form.** A choice with one reason is one sentence. A comparison is a
  table. A rule with four cases is a table. A process is a diagram. A mechanism is a worked example
  with real values. Labelled fields belong to a template that defines them, such as an ADR or a plan
  task. The body of an architecture document is prose.
- **Draw before you describe.** A paragraph that explains structure, order, branching, or who hands
  what to whom is a diagram waiting to be drawn. Draw it, and keep only the text the picture cannot
  carry.
- **Two items in a row may look different.** One hypothesis may be a sentence and the next a short
  paragraph with a table. Consistency comes from the rules, and each item takes the shape of its
  content.

```
Bad:  H2. Linked-list ordering.
      - Context: triggers are ordered by an integer.
      - Decision: replace Order with NextTriggerID.
      - Justification: fewer updates on a move.
      - Trade-offs: a migration is needed.

Good: H2. Order is a linked list. Each trigger points to the next one, so dragging a trigger
      changes three links and leaves every trigger after it alone. The cost is a one-off
      migration from Order to NextTriggerID.
```

## Cut the water

Water is text that is correct and still carries nothing the reader needs. It makes a document long
and hides the parts that matter. Cut:

- A sentence that restates its heading. Under "Quality Goals", "These are the quality goals" is
  water.
- A rule the repository already states elsewhere, copied in. Link it.
- The reason for a choice nobody would question. "We use the existing database because it already
  runs" is water when there was no other candidate.
- A reason that only defends the claim before it (see "Give a reason when the reader needs it").
- The history of the work: who changed their mind, which round settled what, what was tried first.
  ADRs, commit messages and git history hold that.
- An explanation of a term every reader on the team knows.
- A list of everything considered, when one rejected option is the only one a reader would ask
  about.

## Vary the rhythm

Real writing is uneven.

- Mix lengths on purpose. A five-word sentence next to a twenty-five-word one.
- Join related facts in one sentence with a comma or "and", the way people write in chat: "The
  estimator reads from the main store, and it calls the policy executor for the scoring." A row of
  clipped sentences of the same length reads as generated.
- Let a paragraph be one line when one line is the whole point.
- Break the pattern before the third bullet that starts the same way.
- Read the paragraph out loud in your head. If it sounds like a metronome, rewrite it.

## Say who does what

- Active voice, present tense, a named actor: "The API writes to Postgres". "Persistence is realised
  via the relational store" hides the actor.
- Start with the subject and the fact.
- Break stacked nouns into a sentence a person can say out loud. "Install-agnostic cross-agent skill
  bundle distribution" becomes "One bundle installs on every supported agent."
- Contractions are fine. Use them where they sound natural.
- Keep paragraphs under about five lines. Past that, use a list, a table, or a diagram.

## Concrete facts

Every vague claim is a place where a fact is missing.

```
Bad:  This significantly improves performance.
Good: This cuts p99 latency from 800 ms to 120 ms.

Bad:  We considered several alternatives.
Good: We looked at Redis and at an in-process cache. Redis lost on operational cost.

Bad:  Robust error handling is in place.
Good: A failed write retries three times, then goes to the dead-letter queue.
```

Numbers, names, paths, versions, dates. If you do not have one, say what is unknown and put it in
"Open questions".

## Keep the domain words

Simple English is about the sentence. A precise term carries meaning that a common word loses, so
the vocabulary keeps its precise terms.

Keep terms like provenance, idempotent, backpressure, quorum, eventual consistency, tenancy, saga,
byte-preserving, atomic. Keep this project's own words too, whatever they are.

The rule is:

- Define the term once, in plain words, at first use in the document, or in `CONTEXT.md`. Then use
  it freely for the rest of the document.
- Expand every acronym on first use in each document.
- Keep the domain term in place of a loose everyday word. "Provenance" has an exact meaning that
  "where the data came from, roughly" loses. The definition is plain. The term is exact. You need
  both.
- Keep every distinction, even when explaining it takes a sentence. That sentence is the document.

## One paragraph, one line

Every Markdown file the skills write keeps each paragraph, list item, and acceptance criterion on
one physical line, however long it gets. Editors, diff viewers, GitHub, Jira, and chat wrap long
lines on their own. A line broken by hand at 80 or 100 columns survives every copy: paste the
paragraph into a ticket or render it to HTML and the sentence breaks in the middle, at a place that
means nothing.

- **Start a new line only for a new paragraph, a new list item, a heading, a table row, or a code
  line.**
- **A sub-point is a nested list item.** If a list item needs a second thought, make it a second
  item or a nested one.
- **Leave the wrapping of the bundle's own files behind.** The `SKILL.md` files and most references
  are wrapped at 100 columns because they are source code of this repository. That is their layout,
  and the documents they produce use one line per paragraph.
- **Some layouts are not prose.** Code blocks, tables, Graphviz sources, and contract lines keep the
  layout their own format needs. A commit message follows the git convention: a subject line, a
  blank line, then a body wrapped at 72 columns.

```
Bad:  A policy is a list of triggers, and every trigger runs on every scored event. Authors cannot
      say "check this only if that fired".

Good: A policy is a list of triggers, and every trigger runs on every scored event. Authors cannot say "check this only if that fired".
```

## Plain words, full content

Simple English keeps all the material. This is the rule people break first.

Keep every decision, constraint, trade-off, risk, dependency, path, exit code, and acceptance
criterion the template asks for. A section gets shorter only by losing filler.

Trace every claim to a source: an interview answer, an ADR, or code you actually read. A claim with
no source belongs in "Open questions".

## The pass before you save

Run this on every document, every time. It takes a minute.

1. Read the first sentence of every section. Does each one carry a fact? Delete the warm-up ones.
2. Search the text for a long dash or a spaced hyphen. Replace every one that is not contract-owned.
3. Scan for the word list and the sentence shapes below. Rewrite each hit, or cut the sentence.
4. Find each thing that acts like a person ("the plan wants", "the acceptance holds", "the test
   tells us"). Use the literal verb and name the actor.
5. Find each ", because" and each "not X" half. Keep the reason if the reader needs it to act or
   decide, and the contrast if the reader would otherwise believe the wrong thing. Cut the rest.
6. Check the shape: three sentences in a row of the same length is a rewrite.
7. Pick three claims at random. Can you name the source of each? If not, move or cut them.
8. Check the terms: is every acronym expanded once, and every domain term defined once?
9. Read each title alone, with the body covered. Can you say what changes and where? If not, rename
   it.
10. Try to delete a word from each sentence. If nothing breaks, it was tone. Then try to delete each
    sentence: if the reader loses nothing, it was water.
11. Look for a form: the same labelled fields repeated for item after item. Rewrite each item in the
    shape its content needs.
12. Find each paragraph that explains structure, order, or branching. Is there a diagram for it?
13. Look for a line that ends in the middle of a sentence. Join it to the next one, so each
    paragraph and list item is one line.
14. Last read: would a new engineer act on this document without asking a question that the document
    should have answered?

### Word list

| Do not write | Write |
| --- | --- |
| delve into | look at, dig into |
| leverage, utilise, utilize | use |
| facilitate, enable (as filler) | let, allow, do |
| robust, seamless, cutting-edge | name what it does |
| holistic, comprehensive | drop it or list what is covered |
| myriad, plethora, a wealth of | the number |
| tapestry, beacon, realm, journey, landscape | the real noun |
| underscore, testament to, pivotal, crucial, vital | important, or say why |
| serves as, stands as, functions as | is |
| verdict (for a test or a check) | result, pass, fail |
| in order to | to |
| a variety of, a range of | the actual list |
| honestly, genuinely, truly, really | delete the word |
| clearly, obviously, essentially, basically | delete the word |

Transitions to delete: Furthermore, Moreover, Additionally, In addition, That said, In conclusion,
To summarize, Ultimately, Overall, It is important to note, It is worth noting, As mentioned
earlier, Needless to say, At the end of the day.

Openers to delete: In today's fast-paced world, In the ever-evolving landscape of, As we navigate,
At its core, Let's dive in, Simply put, In this document we will explore, This section aims to.

Word lists date. Wikipedia tracks a different list for each model generation ([Signs of AI
writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)). When a new word shows up in
output again and again, add it here.

### Sentence shapes

| Shape | Example | Rewrite |
| --- | --- | --- |
| Contrast in one sentence | "It is not just a tool, it is a platform." | "It is a platform: it runs the jobs and stores the results." |
| Contrast across two sentences | "This is not a cache. It is a queue." | "This is a queue." |
| Trailing contrast | "Order is a linked list, not a number." | "Order is a linked list: each trigger points to the next one." |
| Comparison nobody asked for | "We chose Postgres rather than a new store." | "We chose Postgres. We already run it." |
| Reason that defends the claim | "The acceptance holds, because every file has a verdict." | "All acceptance criteria pass." |
| Thing that acts like a person | "The plan wants three tasks." | "The plan has three tasks." |
| Closing line that sums up | "That's simple math." | Delete it. |
| "-ing" tail | "The job runs hourly, ensuring fresh data." | "The job runs hourly, so the data is at most an hour old." |
| Three of everything | "Fast, simple, and reliable." | The one property that matters, with its number. |
| Rhetorical question | "So what does this mean for the team?" | The answer, as a statement. |
| Bold on half the words, emoji | | Bold only on a label a reader scans for. |

Sources for the shapes: the contrast family, the "-ing" tail, "serves as" and the rule of three are
in [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).
Present participle clauses run at 2 to 5 times the human rate in instruction-tuned models ([Reinhart
et al., PNAS 2025](https://arxiv.org/html/2410.16107)). Inanimate subjects with animate verbs:
[Clark, Martin, Mahowald](https://arxiv.org/abs/2610.29162). Contrast patterns make up a quarter of
[Sam Paech's slop-score](https://github.com/sam-paech/slop-score), and its `js/regexes-stage1.js`
has stricter regexes than the grep below. The ", because" tail and the closing line come from ArcDLC
users' own reviews: no public source names them yet.

### The grep

A rough grep for the mechanical part, run from the repo root:

```bash
grep -nEi "—|–|[^ ] - [^ ]|\b(delve|leverage|utili[sz]e|robust|seamless|holistic|myriad|plethora|tapestry|beacon|realm|landscape|underscore|testament|pivotal|crucial|verdict|honestly|genuinely|truly|clearly|obviously|essentially|basically)\b|\b(furthermore|moreover|in conclusion|it is important to note|it'?s important to note|in today'?s|ever-evolving|at its core|needless to say)\b|not just .* but|, because|, (but )?not (a|an|the|just|only)\b|rather than|\b(serves|stands|acts) as (a|an|the)\b|, (highlighting|ensuring|reflecting|underscoring)\b" docs/aics/<slug>/*.md docs/policies/*.md
```

A grep for hard-wrapped prose: a line that is not code, a heading, a table row, or a list item, and
that starts in lowercase right after a non-empty line, is almost always the second half of a broken
sentence:

~~~bash
awk 'FNR==1{prev="";code=0} /^[[:space:]]*(```|~~~)/{code=!code;prev="";next} !code && prev!="" && prev!~/^(#|\|)/ && $0~/^[[:space:]]*[a-z(`"]/{print FILENAME":"FNR": "$0} {prev=$0}' docs/aics/<slug>/*.md docs/policies/*.md
~~~

A third grep for titles that name nothing:

```bash
grep -nE '^#+ .*\?|^#+ (A|An|The|One|How|Why|What|When)\b' docs/aics/<slug>/*.md docs/policies/*.md
```

Judge every hit. Some are legitimate: a quoted error message, a contract line, a domain term that
happens to be on the list, a contrast the reader needs, a heading whose subject starts with `The`.
The grep finds candidates, and you decide.

## Worked examples

**Architecture document**

```
Bad:  In today's rapidly evolving payments landscape, it is crucial to leverage a robust and
      seamless integration layer — one that facilitates comprehensive observability across the
      entire transaction lifecycle.

Good: Payments go through one integration service. It owns retries, idempotency keys, and the
      audit trail, and the rest of the system talks to providers only through it. The cost is one
      extra hop. In return, a provider outage has one place to fail.
```

**Task title**

```
Bad:  ### ALT-1: One message out, and the three places it goes
Good: ### ALT-1: Implement the alerter service
```

**Plan task**

```
Bad:  Goal: Enhance the validation subsystem to ensure robust handling of a variety of edge cases.
Good: Goal: Reject a task block that has no Acceptance section. `arctool validate --strict` exits 1
      and names the task ID.
```

**Gap finding**

```
Bad:  The current implementation exhibits significant deviations from the prescribed architectural
      guidance, which could potentially impact maintainability going forward.
Good: `internal/plan/mutator.go` writes the status line with a full file rewrite. The policy
      requires temp-file plus rename. A crash mid-write truncates the plan.
```

**Status report in chat**

```
Bad:  The acceptance holds as written, because every file has a verdict.
Good: TASK-4 is done, all 6 acceptance criteria pass.
```
