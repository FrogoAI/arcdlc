---
name: arcdlc-policy
description: Write a governance policy the whole company can be held to, following the Policy of Policies framework: a grilled interview first, then the document, then registration in the policy index. Use when someone says write our X policy, we need a standard for X, document the rules for X, draft an SOP, or set the governance for X, or runs /arcdlc:policy <name>, or invokes arcdlc-policy.
argument-hint: "<name> [POL-GOV|POL-HR|POL-TECH|POL-ENG|POL-SEC|POL-DOC]"
---

# ArcDLC Policy (/arcdlc:policy)

Author a governance policy. This is the entry point of the governance track, and it produces a
document `/arcdlc:examinate` can audit code or process against:

`/arcdlc:policy <name>` → `/arcdlc:examinate <slug> docs/policies/<name>.md` → `/arcdlc:execute <slug>`

The audit and execution steps run against an initiative folder, so the slug is their first argument
and the policy path is the **second** argument of `/arcdlc:examinate`, never the first.

There is no plan step: the policy is the rules, and `/arcdlc:examinate` files each violation straight
into `docs/aics/<slug>/plan.md`. A clean audit, or a policy with no code impact, ends at the document.

Read `references/Policy of Policies.md` next to this file before writing. It is the contract for how
every policy is created, structured, and managed.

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

## Argument

- `name` (**required**, first positional) — the policy topic/slug; the output file is
  `docs/policies/<name>.md` (e.g. `/arcdlc:policy log-retention` → `docs/policies/log-retention.md`).
  If no name is given, **stop and report the error**, highlighting that the policy name is missing, and
  list the existing policies under `docs/policies/` so the user can pick a name or reuse one. Do not
  guess a name.
- optional `POL-*` class — the Unique ID class (see the classification table below). If omitted,
  choose it during the interview.

If the project keeps governance docs elsewhere, follow the project convention but keep the same
file structure and the central index.

## In a workspace

The working directory is a workspace when it is not a git work tree and `git -C docs rev-parse
--show-toplevel` resolves to `<cwd>/docs` (see the `Workspace` and `Hub` terms in `CONTEXT.md`). In a
workspace, `docs/` is a repository of its own. Every write this skill makes there, `docs/policies/<name>.md`
and its index, is committed in the hub with `git -C docs commit -- <hub-relative paths>` under the
message `docs(<slug>): <what changed>` plus `#AI-assisted`, and pushed to the hub's default branch at
once. A rejected push is retried once after `git -C docs pull --ff-only`. Nothing is written into a
product repository by these skills. `arctool sync` runs from the workspace root and writes through the
root links. In a hub, `docs/policies/<name>.md` is `policies/<name>.md` and its index is
`policies/README.md`, the paths `git -C docs commit` takes.

## Step 0 — Gather context (before asking anything)

Read what already exists so the interview builds on it instead of repeating it:

- `references/Policy of Policies.md` next to this file. Also read `references/Policy of Initiatives.md`
  and `references/Engineering Principles.md` when relevant.
- The target project's `README.md` and `AGENTS.md` (you will register the policy in both).
- Existing `docs/policies/` — its index and the highest Unique ID number in each class, so the new
  policy continues the sequence instead of colliding.

## Step 1 — MANDATORY: grill the policy

Never write the policy straight from the request. A policy encodes real decisions (scope, owner,
approver, the actual rules), so interview first — this mirrors `/arcdlc:aic`.

Prefer this bundle's own `arcdlc-grilling` skill (`/arcdlc:grilling`). If it cannot be invoked here,
read `../grilling/SKILL.md` (flat installs: `../arcdlc-grilling/SKILL.md`) and run its protocol
inline. What is mandatory is the grilled interview, never the invocation: never stop to report a
helper skill as missing, and never look for a grilling skill outside this bundle. **One question per
turn**: ask, wait for the answer, then ask the next, each carrying your recommended answer and one
line of why. Never a numbered round. Facts are yours to find: if the code, config, or an existing doc
answers it, look it up instead of asking. Write each decision down the moment it settles, glossary
terms into `CONTEXT.md` and hard trade-offs into `docs/adr/NNNN-<slug>.md`, never only in the chat.

Cover at minimum, mapping each answer to a template section:

- **Purpose & trigger** — what problem or risk this policy addresses.
- **Policy Statement** — the single binding rule in one or two sentences.
- **Scope** — personnel covered, documents/systems covered, and explicit exclusions.
- **Unique ID class** — `POL-GOV | POL-HR | POL-TECH | POL-ENG | POL-SEC | POL-DOC`.
- **Roles** — Policy Owner (accountable senior leader), Policy Approver (a C-level), reviewers.
- **Concrete rules** — the Allowed and Prohibited conduct, specific enough to audit against.
- **Lifecycle** — effective date, review cadence (default: semi-annual / every 6 months),
  consequences of non-compliance.

The interview ends only when the user confirms shared understanding or says to proceed.

## Step 2 — Assign the Unique ID

Pick the class from the classification table, then the next sequential number by scanning existing
`docs/policies/` entries in that class (e.g. `POL-ENG-003`).

| Identifier | Covers |
| --- | --- |
| `POL-GOV` | Overall corporate or organizational governance. |
| `POL-HR` | Managing the workforce. |
| `POL-TECH` | Using, developing, and managing technology systems. |
| `POL-ENG` | Engineering-specific practices, standards, and procedures. |
| `POL-SEC` | Protecting information, infrastructure, and systems. |
| `POL-DOC` | Documentation / records management. |
| `POL-INT` | Onboarding partners and connecting external systems. |

## Step 3 — Write `docs/policies/<name>.md`

Use the mandatory structure from `Policy of Policies.md`. The `## Talk simple, write like a human` rules above
cover every line of the policy: plain English, active voice, no filler, no long dashes, and domain
terms kept and defined once. Full rules and the pre-save check live in
`../grilling/references/Writing Style.md` (flat installs: `../arcdlc-grilling/references/Writing Style.md`).
Include every section:

- **Title line**: `# <Policy Name> (<Unique ID>)`.
- **Header table**: Policy Name, Unique ID, `Status: Draft`, Policy Owner, Policy Approver (a C-level
  role), Author, Creation Date, Effective Date, `Approval Date: TBD`, Next Review Date (Creation Date
  + 6 months), and Related documents. A Pending changes row appears only while a rule change waits
  for its reviewer window.
- **Stakeholders**: a table of Role, Person, Review Status, Review Date, listing every reviewer and
  the approver.
- **Purpose** — why the policy exists.
- **Policy Statement** — the binding rule; note it supersedes informal prior practice.
- **Scope** — personnel covered, documents/systems covered, exclusions.
- **Definitions** — key terms (reuse the framework's role definitions where they apply).
- **Procedures** — the step-by-step lifecycle or process the policy governs.
- **Roles & Responsibilities** — including a RACI matrix (Accountable / Responsible / Consulted /
  Informed) for the policy's key steps.
- **Allowed & Prohibited Conduct** — the concrete rules gathered in the interview.
- **Consequences of Non-Compliance**.
- **Open questions**: only when something is undecided: question, owner, needed by.
- **Revision History**: a table of Version, Date, Author, Summary of changes, starting with v1.0
  (this creation).

Sections are not numbered. Dates are `YYYY-MM-DD`. Rule text, RACI tables and the header name roles,
never people; names appear only in Stakeholders and Revision History. A cross-reference names the
policy ID and the sub-section title, for example "POL-ENG-005, Procedures: Lifecycle".

Every rule must trace to an interview answer or an existing source; do not invent scope, owners, or
consequences — if something is undecided, ask, or record it in an explicit "Open questions" note
rather than stating it as settled.

## Step 4 — Register the policy (required)

A policy is not effective until it is discoverable. Register it in three places:

1. **`docs/policies/README.md`** — the central table of contents (create if missing). One row per
   policy:

   ```md
   | ID | Policy | Status | Owner | Approver | Next Review | Pending changes |
   | --- | --- | --- | --- | --- | --- | --- |
   | POL-ENG-003 | [Log Retention](log-retention.md) | Draft | <owner role> | <approver role> | 2027-01-03 | None |
   ```

   When the organization keeps its official copy in a knowledge base (Policy of Policies, Stage 4),
   publish the policy and its index row there the same day.

2. **The project `README.md`** — add or extend a `## Policies` section linking to the new policy and
   the index (`docs/policies/README.md`). Do not duplicate the policy body; link to it.

3. **`AGENTS.md`** — add or extend a `## Policies` note stating the policy is binding on agents
   working in this repo and can be audited with `/arcdlc:examinate <slug> docs/policies/<name>.md`. List
   the policy with its Unique ID and path.

Keep all three in sync: the index row, the README link, and the AGENTS entry must reference the same
ID and path.

## Step 5 — Review and hand off

- Walk the user through the draft; iterate until approved. Remind them the policy is `Draft` until a
  Policy Approver signs off (per the framework, it may auto-activate two weeks after approval if
  reviewers do not respond).
- Suggest the next step: `/arcdlc:examinate <slug> docs/policies/<name>.md` to audit the codebase or
  process against the new policy, feeding any gaps into `docs/aics/<slug>/plan.md` for `/arcdlc:execute`.
