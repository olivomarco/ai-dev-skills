---
name: plan-product
description: Turn a one-line product goal into a complete, decided plan with a published spec and tickets, autonomously.
disable-model-invocation: true
---

Take the user's goal (e.g. "we need to create a super-cool todo-app") from one line
to a published spec and tickets. Run autonomously: the user hands over the decisions
along with the goal.

**Completeness** is the bar. A **gap** is a need the target user would reasonably
expect that the plan misses, or excludes without a valid reason. A plan with gaps has
failed, however tidy it is. Big scope is **phased**. Every need gets one
decision:

- **Core**: in the first delivery wave.
- **Later wave**: in the plan, delivered after the core. The default for anything
  big; "too much scope" and "adds complexity" land here.
- **Excluded**: out of the plan. Valid only for a concrete conflict with a principle
  the user stated, an ADR the decision agent chose to keep after weighing it against
  this need, or authority the user hasn't given. Every exclusion names its conflict.

## Stop only for authority

Ask the user only when continuing would spend money, create external accounts or
commitments, publish outside the configured tracker, or pick between goals that
contradict each other. Everything else gets decided, recorded as an assumption, and
reported at the end so the user can overturn it.

Agents spend money. The single gap audit (step 5) and readiness check (step 8) are
pre-approved; any extra audit round needs the user's go-ahead.

## 1. Read the setup

Read `docs/agents/` for the issue tracker, triage labels and domain docs. If the
tracker isn't configured, tell the user to run `/setup-matt-pocock-skills` and stop.
Load `domain-modeling` and read the glossary and ADRs. An ADR is an earlier decision,
open to review; it is not a user requirement. List every ADR that would block a
reasonable need, with the needs it blocks: step 4 reviews each one.

## 2. Write the completeness contract

Turn the goal into something checkable:

- **Target user**: who the product is for, and who it isn't for.
- **Situations**: the concrete moments that user lives through, such as first run,
  daily use, a busy week, returning after time away, a new device, data loss, taking
  their data out, using it with a disability, using it offline.
- **Baseline**: what at least three leading products in the category give users.
  Research them; a user switching from any of them shouldn't lose anything
  reasonable.
- **Quality bars**: accessibility, privacy, security, data portability,
  performance, reliability.
- **Differentiator**: what makes this product the "super-cool" one, beyond parity.

Label every inferred item as an assumption. Done when every section is filled and
the baseline names the products it came from.

## 3. Build the coverage matrix

Keep it in the tracker with the spec: `coverage.md` next to it on a local tracker, a
section of the spec on a hosted one. One row per user need:

| Area | User need | Decision | Reason | Omission risk |
| ---- | --------- | -------- | ------ | ------------- |

Done when every situation, baseline feature and quality bar in the contract has a
row with a decision.

## 4. Decide with `grill-for-goal`

Load `grill-for-goal` and run it with the contract and matrix as the mandate. Add to
the mandate: a gap counts as a failure, and "prefer a reversible choice" means choose
reversible designs, not fewer features. Put each blocking ADR from step 1 to the
decision agent as a question: keep it, so the needs it blocks become `Excluded` and
cite it, or supersede it with a new ADR and plan those needs. Update matrix rows as
decisions settle. If the decision agent stops responding, start a new one with the
decisions settled so far. Done when `grill-for-goal`'s alignment check passes and
every row's decision is settled.

## 5. Run a gap audit

Dispatch a fresh subagent as a **red team** hunting gaps. Give it only the contract
and the matrix. Each gap it reports names a concrete situation from
the target user's first month.

Send each gap to the decision agent and update the matrix. If the audit found gaps,
run one **fix check**: a fresh red team gets those gaps and the updated matrix, and
confirms each one is closed without opening a new gap. Send anything it flags to the
decision agent once more. Done when the audit reports no gaps or the fix check
passes; otherwise carry what's left to the report.

## 6. Write the spec

Follow the `to-spec` skill. It's user-invoked, so the Skill tool won't load it: find
its `SKILL.md` wherever skills are installed and read it. Put its testing-seam check
to the decision agent instead of the user. Mark each `Later wave` item with its wave;
list only `Excluded` rows under out of scope, each with its conflict.

Write the spec as one file per area plus a short index. Split Core into
**milestones**, the first being the smallest set a user can use end to end. Rules are
exact for the first milestone; later milestones get an outline and `Open questions`,
filled in when they start. Two shared sections hold what every ticket would otherwise
ask or restate:

- **Constants**: every limit, duration, threshold and price, defined once. Tickets
  cite a constant by name; a script flags a ticket that repeats a constant's value.
- **Conventions**: the defaults every builder would otherwise ask about (sort order,
  paging, rounding, time and duration display, empty states, error copy, who sees
  what). The decision agent settles it once, following the leading products.

## 7. Cut the tickets

Follow the `to-tickets` skill, loading it the same way. The decision agent approves
the breakdown in place of the user's quiz.

Label every ticket with a **tier**, set by its riskiest rule. **Tier 1** is money,
data rights, safety, legal wording, sync and data integrity, or security; its rules
are written exactly. The first four are **sensitive**. **Tier 2** is feature
behaviour. **Tier 3** is layout and copy, covered by Conventions.

**One home per rule.** Every rule lives in exactly one place: the spec when it
touches more than one ticket, the ticket otherwise. Tickets link to spec rules.
`Builder defaults` hold only the ticket's own layout, copy and validation.

A later-wave ticket lists its open questions under `Open questions`, to settle
before its wave starts.

Done when every `Core` and `Later wave` row maps to at least one ticket,
later-wave tickets are blocked by the core, and every ticket carries a tier.

## 8. Check readiness

Run once, with no re-probe. Asking a fresh reader for open questions always yields
about ten, so probe instead. Scope: the Tier 1 tickets needed to reach the first
milestone, or the validation gate if the plan has one. Other tickets keep their
`Open questions` and are checked when their milestone starts.

1. **Probe.** One fresh prober per ticket, in parallel.
2. **Answer.** Two fresh builders per ticket answer every probe, then one comparer
   per batch. A probe the builders disagree on is a **blocker**. Agreed answers that
   no document states go under the ticket's `Builder defaults`, unless they restate
   or change a rule; those are blockers too.
3. **Decide.** Send all blockers and contradictions, grouped by topic, to one fresh
   decision agent in one batch. It replies `SETTLED` with the heading when the spec
   already answers one.
4. **Write.** One writer per spec area records each decision as a given/when/then
   acceptance row (a table for a Tier 1 rule), fixes every plan file that restates
   or contradicts it, splits any ticket flagged too big, and lists the files it
   changed. Then run the mechanical check (links, blocker edges, cycles, coverage,
   constants).

Done when every blocker is written into the plan or carried to the report under
`Open questions`.

**Prompts.** `<ID>` is the ticket ID; `<scratch>` is a folder outside the plan
files. Each subagent reads the ticket `<ID>-*.md`, the spec, the glossary and the
ADRs, and other tickets only to check that a named ticket exists.

- **Prober.** Write at most 10 probes, one per applicable item: limits and
  validation; permissions and roles; empty, error and offline states; undo and
  history; sync and conflicts; entitlement and plan limits; export and deletion;
  accessibility and translation. Each is the hardest case for its item that a user
  would notice if wrong: starting state, action, and "what exactly happens?" (what
  the user sees, what is stored, which number or date results). No answers, layout,
  copy or rounding. Then list contradictions (quote file and heading, including links
  to missing tickets or headings; "none" if none) and whether the ticket is too big
  (and where to cut). Write only `<scratch>/<ID>.probes.md` with `## P1 <item>`...,
  `## CONTRADICTIONS`, `## TOO BIG`. Reply "saved".
- **Builder.** You must ship this ticket alone, in one session. Answer every probe in
  `<scratch>/<ID>.probes.md` in one to three sentences with the exact behaviour.
  Mark each **[stated: heading]** or **[assumed]** (what a user of the leading
  products expects). Write only `<scratch>/<ID>.b<K>.md`. Reply "saved".
- **Comparer.** For each ticket, read the probes and both answer files. Mark each
  probe **AGREE** when both give the same user-visible and stored behaviour, including
  numbers and dates, else **DISAGREE** with both options and a one-line `Suggest:`.
  Mark an AGREE probe assumed when no document states it. Write only
  `<scratch>/<ID>.result.md` with a counts line, `## Blockers`, `## Assumed`, and the
  prober's contradictions and too-big notes. Reply one line per ticket:
  `<ID>: probes N, blockers c, assumed b`.

## 9. Report

Tell the user:

- Every file written: the spec, the coverage matrix, tickets, and any glossary or
  ADR changes.
- The assumptions worth overturning, most consequential first.
- Each ADR reviewed in step 4: kept or superseded, and the needs that rode on it.
- Each exclusion and its conflict.
- How the gap audit ended (clean, fix check passed, or gaps left open), and anything
  waiting on the user's authority.
- The readiness check: blockers per ticket, the decisions added, the builder
  defaults recorded, the tickets changed or split, every ticket with open blockers,
  and the tickets left for later milestones.
