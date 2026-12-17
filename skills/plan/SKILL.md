---
name: arcdlc-plan
description: Break an approved architecture document into an executable task queue that /arcdlc:execute works off, one task per block with testable acceptance criteria. Use when someone says break this down into tasks, make an implementation plan, decompose the design, turn the architecture into work, or what are the steps to build this, or runs /arcdlc:plan <slug>, or invokes arcdlc-plan.
argument-hint: "<slug> [aic|arc42|tsc|togaf|path]"
---

# ArcDLC Plan (/arcdlc:plan)

Turn an approved architecture document into `docs/aics/<slug>/plan.md` — the executable task queue of the ArcDLC
delivery pipeline:

`/arcdlc:aic` → `/arcdlc:plan` → `/arcdlc:execute` → `/arcdlc:archive`

The plan format is defined in `references/plan-format.md` next to this file. Read it before writing the plan — it is
the contract `/arcdlc:execute` parses mechanically.

## Talk simple, write like a human

Every rule here governs everything you emit, chat messages exactly as much as the files you write.
Plain English: short sentences, common words, one idea each, active voice, a named actor.

- **Start with the fact.** The first sentence of a reply, a section, or a file carries a fact. Skip
  the warm-up, the praise, the restated request, and the summary nobody asked for. Use concrete
  names, numbers, and paths: "p99 fell from 800 ms to 120 ms".
- **Write literally.** A person or a program does the action, with the literal verb: "I checked all
  12 files, and the tests pass". Use the fewest words that carry the fact, and answer a question in
  a statement. Every title that names work is a verb plus its object: "Implement the alerter
  service".
- **Say what a thing is.** Mention what it is not only when the reader would otherwise believe
  exactly that. Give a reason when the reader needs it to act or to decide, in the order that reads
  naturally: the facts and then the proposal, or the decision and then the reason.
- **Punctuation.** Break a sentence with a full stop, a comma, a colon, or brackets. Long dashes
  (`—`, `–`) and a hyphen with spaces around it never do that job. Hyphens inside words, flags, and
  slugs stay. A format contract that requires `—` wins.
- **Domain terms stay.** Provenance, idempotent, backpressure, this project's own words: define each
  once in plain words, then use it. Simple English is about the sentence. The term stays exact.
- **Shape.** In chat, bullets for what you did, what you found, and what comes next. In files, vary
  sentence length and form, and draw what a picture shows better, so a document reads as prose.
- **One paragraph, one line.** In every file and reply you write, a paragraph, a list item, or an
  acceptance criterion is one physical line, however long. Start a new line only for a new
  paragraph, item, heading, table row, or code line: viewers wrap on their own, and a hard break
  shows up as a broken sentence in a ticket, a chat, or a rendered page. This bundle's own
  instruction files are wrapped at 100 columns, and that layout stays in this repository. Code
  blocks, tables, and contract lines keep their own layout.

Nothing is dropped to save space, in a reply as much as in a file. Every rule, path, decision,
trade-off, open question, or acceptance criterion that bears on what the reader does next goes in,
however long the answer gets. Short means no padding: cut filler words, repetition, and warm-up, and
keep every fact. The full standard, with worked examples, the word list, the sentence shapes to
remove, and a pre-save check, is `../grilling/references/Writing Style.md` (flat installs:
`../arcdlc-grilling/references/Writing Style.md`).

## Judge by the four virtues

- **Wisdom.** Unclear is a question, not a guess. A contradiction, a missing decision, code that looks
  dead, a change that is risky or hard to reverse: grill it, never pick for the engineer.
- **Courage.** Say the hard thing. A task that is not mechanical is a plan defect, not a reason to
  raise the tier. Never stop to report a helper skill as missing.
- **Justice.** Write every answer where the next session reads it, never only in the chat. Name the
  tier you actually used. Never report a same-tier spawn as a cheaper run.
- **Temperance.** Touch only what you were pointed at. Cutting a comment out of the code is asked for,
  not assumed. No invented summary, no scope you were not given.

## Initiative selection

The initiative slug is the **required first positional argument**: `/arcdlc:plan <slug> [format]`.
If it is missing, stop and report the error, listing the existing initiatives under `docs/aics/` —
never guess. All inputs and outputs below live inside `docs/aics/<slug>/`, and the slug is passed to
`arctool` as `--aic <slug>`. A legacy flat `docs/aics/plan.md` has no slug; tell the user to migrate
it into a `docs/aics/<slug>/` folder.

**A closed initiative is final.** If `docs/aics/<slug>/CLOSED.md` exists, stop and change nothing: say
that `<slug>` was closed on the date in its `- Closed:` line, and that follow-up work is a new
initiative with its own slug whose design links `docs/aics/<slug>/` as its starting point. No skill
edits or deletes a closed initiative's files. The one exception is the `## Superseded` line that
`/arcdlc:aic` appends to its `CLOSED.md` when another initiative's design reverses it.

## In a workspace

The working directory is a workspace when it is not a git work tree and `git -C docs rev-parse
--show-toplevel` resolves to `<cwd>/docs` (see the `Workspace` and `Hub` terms in `CONTEXT.md`). In a
workspace, `docs/` is a repository of its own. Every write this skill makes there, an architecture
document, an ADR, a `CONTEXT.md` term, `gap.md`, `comments.md`, `plan.md`, is committed in the hub with
`git -C docs commit -- <hub-relative paths>` under the message `docs(<slug>): <what changed>` plus
`#AI-assisted`, and pushed to the hub's default branch at once. A rejected push is retried once after
`git -C docs pull --ff-only`. Nothing is written into a product repository by these skills. `arctool
sync` runs from the workspace root and writes through the root links.

## Step 1 — Locate the inputs

- Architecture document: `docs/aics/<slug>/aic.md` by default; accept an explicit path or format argument
  (e.g. `/arcdlc:plan <slug> arc42` reads `docs/aics/<slug>/arc42.md`; `arc42:html` reads
  `docs/aics/<slug>/arc42.html`).
- If no architecture document exists, stop and tell the user to run `/arcdlc:aic` first. Do not plan from a verbal
  description — the pipeline requires the grilled, written document as the source of truth. The one exception is a
  folder holding `docs/aics/<slug>/review.md` (written by `/arcdlc:review`): its open findings are the source of
  truth, the plan is built from them alone, and Step 2.5 is a no-op.
- Also read `docs/aics/<slug>/gap.md` if present (evidence register, possibly produced by `/arcdlc:examinate`),
  `docs/aics/<slug>/review.md` if present (review findings from `/arcdlc:review`), `CONTEXT.md`, and `docs/adr/`
  for constraints.
- **Review findings become tasks here, and only here.** `/arcdlc:review` never writes `plan.md`. Mirror every
  `### REV-NN` block of `review.md` that carries neither `- Accepted:` nor `- Resolved:` and whose ID is not in
  `plan.md` yet, per the Register Sync rules in `references/plan-format.md`. Put `BLOCKER` findings first, then
  `MAJOR`, then `MINOR`, unless a dependency needs another order. A finding that is not mechanical goes through the
  Step 2.4 gate like any other task, never into the plan half-sharpened.

## Step 1.5 — Act on reviewed findings

Runs only when `docs/aics/<slug>/plan.md` already exists: a first run has no plan yet, so there is
nothing to act on. A finding is a `BLOCKED` task block an `/arcdlc:execute` run filed at the end of the
plan (`references/plan-format.md` § Findings). The engineer reviews it in that skill's findings-review
step and writes a verdict into the block's reason. This step is where `/arcdlc:plan` carries out that
verdict, because it is the only skill that owns plan text.

Find every finding: `arctool list --status BLOCKED --aic <slug>`, then `arctool show <id> --json` for
each ID to read its `- Status:` reason. Only a reason starting with `found during` is a finding; any
other `BLOCKED` block is an ordinary blocked task and this step leaves it alone. Act on the verdict word
that follows the source task ID in the reason:

- **`found during <X>: sharpen: <answer>`.** Write `<answer>` into the block's `HOW` key as the
  engineer's decision, then rework the rest of the block, `WHAT`, `WHERE`, `Acceptance`, the same way
  Step 2 requires of any task, until it passes the mechanical check of Step 3. Keep the task's ID and
  its place at the end of the plan. Set its status to `TODO` with `arctool todo <id>`; the next
  `/arcdlc:execute` run picks it up like any other queued task.
- **`found during <X>: dismiss: <answer>`.** Delete the whole block from `plan.md`. The commit that
  carries the deletion states `Dismissed <id>: <answer>` in its body, so the reason survives in history
  even though the block does not.
- **`found during <X>: redesign: <answer>`.** Leave the block exactly as it is. Turning this into a task
  is not this skill's call: it waits for `/arcdlc:aic <slug>`, which is where a decision that moves the
  design belongs.
- **A finding with no verdict yet**, a reason of `found during <X>: <reason>` carrying none of the three
  words above. Leave it exactly as it is: it is still waiting for the review step in `/arcdlc:execute`,
  not for this skill.

A `sharpen` answer is not always enough on its own to make its block mechanical. When acting on it still
leaves a decision open, that is a design-readiness gap like any other, and Step 2.4 handles it the same
way: never force a half-sharpened block through.

Run `arctool validate --strict --aic <slug>` once, after acting on every finding and before moving to
Step 2, so a block this step touched is checked the same way a newly written one is.

## Step 2 — Decompose into tasks

**Every task must be mechanical.** Write for an executor that has no context but the block and the
files it names: not your reasoning, not this conversation, not the architecture document unless the
block points at a section of it. Every decision that matters goes into the block.

Mechanical does not mean small. It means nothing is left to judgement. A task that you cannot make
mechanical is telling you one of two things, and neither is "use a stronger model":

- **It is too big.** Split it until each piece carries one coherent change.
- **A decision is still open.** That belongs in the architecture document, not in the plan. Stop and
  grill it, then record the answer where `/arcdlc:aic` put the rest of the design.

- One task per `###` block, exactly in the format from `references/plan-format.md`
  (keys `WHAT`, `HOW`, `WHERE`, `WHY`, `Acceptance`, `References`, `Status` — exact casing; `HOW` is optional).
- Task IDs: unique, prefixed by the initiative (e.g. `AIC-1`, `AIC-2`, or a project code like `WA240-VER-03`).
  These IDs are what `/arcdlc:execute <TASK-ID>` targets — keep them short and stable. Headings of
  AIC-derived tasks take **no** parenthetical tag — `(MISSING|PARTIAL|DRIFT)` is only for gap-derived tasks.
- The title is an instruction that names the thing: an imperative verb plus its object, with the real
  component, file, or command named. `Implement the alerter service`, never `One message out, and the
  three places it goes`. A title the executor has to decode is a title that costs a guess. If you
  cannot name the thing, the task is not decomposed far enough yet.
- Size each task so a single agent session can implement, test, and commit it: one coherent slice,
  roughly ≤5–6 files in `WHERE`. If it spans unrelated modules, split it.
- Order blocks by dependency: the runner executes top-to-bottom, so a task may only depend on tasks above it.
- `references/plan-format.md` defines what each key means and which are multi-line. Read it; do not
  re-derive it here. Two judgements are yours, not the contract's: `HOW` must resolve every decision
  the architecture document settles, so the executor never re-derives one, and `References` must name
  the architecture document plus every ADR the task relies on.
- **`HOW` records decisions, never code.** Signatures, naming, data shapes, algorithm choice, edge
  cases, error handling: yes. The implementation line by line: no. If you are writing the code in
  prose, the task is too big or a decision is still open. Writing it twice, once as prose and once as
  code, costs more than it saves and is the failure this format exists to prevent.
- **`Executor` is written only when the engineer asked for it.** The optional `- Executor:` line pins
  the tier for one task (`- Executor: opus, high effort.`, `- Executor: sonnet`), above the
  `Executor tier:` pin in `CONTEXT.md`. Write it when the engineer named the task and the tier, in the
  interview or in the request, and never because a block looks hard: a task that needs a stronger model
  to come out right is not mechanical, and the fix is a sharper block. A tier you find written in a
  task's `HOW` moves onto an `Executor` line; the dispatcher reads only that line.
- A task with no `Acceptance` criteria is not plannable, and a criterion the executor cannot check is
  no better. Name a command, a path, a test, an exit code, or write `GIVEN … WHEN … THEN`. "Works
  correctly" is not a criterion: the executor has no context to judge it and will decide it passed.
  `arctool validate --strict` reports this as `unverifiable-acceptance`.
- Word every field the way `## Talk simple, write like a human` says. Vague text costs the executor a
  guess.
- Every block ends with `- Status: TODO.`
- **Detect a workspace before writing `Repo`.** The working directory is a workspace when
  `git rev-parse --is-inside-work-tree` fails there and `git -C docs rev-parse --show-toplevel`
  resolves to `<cwd>/docs` (see the `Workspace` term in `CONTEXT.md`). In a workspace, every task
  gets `- Repo: <name>` directly after `WHAT`, naming the one repository its `WHERE` files live in,
  and every `WHERE` path carries that repository's prefix (`fdb-server/internal/migration/...`). A
  task that would change two repositories is two tasks. A task that changes only the hub uses
  `Repo: docs`.
- If `docs/aics/<slug>/gap.md`, `docs/aics/<slug>/comments.md` or `docs/aics/<slug>/review.md` exists, keep it in
  sync per the Register Sync
  rules in the format guide.

## Step 2.4 — Design readiness gate (mandatory)

A task that refuses to become mechanical is nearly always a design problem wearing a planning
problem's clothes. Decomposition is where a thin architecture document first becomes visible, and the
wrong move is to write a soft task and let the executor discover it.

Before the risk gate, count what you could not settle:

1. **Name each blocker as a missing decision, not as a difficult task.** Not "AIC-4 is hard to
   specify" but "the document does not say whether the retry budget is per request or per batch".
2. **Group blockers by the decision they need.** Five tasks stuck on one unanswered question are
   **one** design gap, not five planning gaps. Report the count so the size of the hole is visible.
3. **Then choose by where the answer lives:**
   - **A decision the engineer can give you now** (a preference, a constraint, a name): grill for it,
     one question at a time, record the answer in the architecture document, and carry on. This is the
     common case and it does not need a new `/arcdlc:aic` run.
   - **A decision that changes the design** (an ownership boundary, the data model, a communication
     pattern, anything that would move several sections): stop. Do not write the plan around it. Report
     which sections of the document are thin, say plainly that this is a design gap rather than a
     planning one, and hand back to `/arcdlc:aic <slug>`. Say what you would have asked, so the next
     interview starts there instead of from scratch.
4. **Never lower the bar to get past this.** Not a vaguer `HOW`, not an `Acceptance` criterion the
   executor cannot check, and never a note telling the executor to decide. Raising the executor tier
   is not an option either: a task that is not mechanical stays a defect at any tier.

A plan handed off with this gate skipped costs more than one that was never written, because the
defect surfaces mid-execution, after commits exist.

## Step 2.5 — Risk coverage gate (mandatory)

Risks named in the architecture document must not evaporate during decomposition. After decomposing,
before handing off, reconcile the plan against the document's **Technical Challenges & Risks** and
**Open questions** sections:

- For each risk (and open question), decide whether it is **covered** — addressed by at least one plan
  task, or by an explicit process mitigation you record — or consciously **accepted/deferred** with a
  short rationale. Nothing may be silently dropped.
- If any risk is neither covered nor accepted, **run a grilling session with the engineer** focused on
  the uncovered risks: invoke this bundle's `arcdlc-grilling` skill, or, if it is not invocable here,
  run the same protocol inline (one question at a time — ask, wait for the answer, then ask the next —
  each with your recommended answer). Turn each outcome into the plan — a new task block when it needs
  implementation, or an accepted-risk note when it does not.
- Record the result as a `## Risk Coverage` mapping in the plan preamble: one line per risk → the task
  IDs that cover it, or "accepted" with the reason. This makes the check demonstrable, not asserted.

This is a **hard gate**: do not hand off until every risk is covered by a task or explicitly accepted.
When the architecture document has no risks section (e.g. a gap-only plan with no AIC), the gate is a
no-op — note that and continue.

## Step 3 — Write and validate

- Write `docs/aics/<slug>/plan.md`, starting with a one-line link back to the format guide, then the `## Risk Coverage`
  mapping from Step 2.5, then the task blocks. No runner instructions inside the plan. In a
  workspace, the written `plan.md`, with every task's `- Repo:` key already in place, is committed
  on the hub's default branch and pushed at once, message `docs(<slug>): write the plan`; a rejected
  push is retried once after `git -C docs pull --ff-only`.
- **Stamp the source.** Record which architecture document you decomposed, so a later `/arcdlc:aic`
  round cannot move the design underneath this plan unnoticed: `arctool stamp docs/aics/<slug>/<doc>
  --aic <slug>`, once per document you used. *Fallback without `arctool`: add
  `<!-- arcdlc:source <path> sha256:<hash> -->` under the plan's H1, with the hash from
  `sha256sum <path>`.* `arctool validate` then warns when that document changes.
- Validate against the runner's parsing rules before finishing. Prefer the `arctool` CLI, which enforces the format
  contract mechanically (source at the arcdlc repo root; flat installs may ship it on `PATH`):
  - Probe once with `command -v arctool` (or install it from the arcdlc repo root: `make install`). If found, run `arctool validate --strict --aic <slug>` (or `--plan <path>`) and fix
    every finding before handoff — exit `0` means clean.
  - Without `arctool`, say so once and hand-check the "Authoring Rules" section of `plan-format.md`.
    The one that bites silently: a `###` block with no `- Status:` line is skipped by the runner.
- Fix the order when it is wrong. The dependency order from Step 2 is the run order.
  - With `arctool`: `arctool order <ID> <ID> … --aic <slug>` re-orders the blocks; `--dry-run` shows
    the result without writing. It permutes slots, so the named tasks swap among the positions they
    already hold and an unnamed task never moves. Name the whole span to hoist one and keep the rest
    in relative order.
  - Without `arctool`: move the `###` blocks by hand, then re-check every block still carries its
    `- Status:` line.
  - Reorder between `/arcdlc:execute` runs, not during one. Nothing stops a reorder while a task is
    `TAKEN`, and the agent holding that task keeps working from the block it already read.
- Mechanical check (the litmus test): reread each block as if you were a model that has
  read **only** the block and its `References`. If implementing it would require asking a question,
  guessing a design decision, or hunting for an unnamed file, fix the block now — put the decision in
  `HOW`, the file in `WHERE` — do not defer it to the executor.
- Report the task count and order to the user, and confirm the decomposition before handing off. Do not hand off until
  the Step 2.4 design-readiness gate and the Step 2.5 risk-coverage gate have both passed.
- Next step: `/arcdlc:execute <slug>` to implement the queue.
