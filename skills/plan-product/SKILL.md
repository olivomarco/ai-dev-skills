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
failed, however tidy it is. Big scope is **phased**, not cut. Every need gets one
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

Dispatch a fresh subagent as a **red team** hunting gaps. Give it the contract and
the matrix, not your reasoning. Each gap it reports names a concrete situation from
the target user's first month.

Send each gap to the decision agent and update the matrix. Repeat with a new red team
until one reports no gaps, for at most three audits. If the third still finds gaps,
finish with a **fix check**: a fresh red team gets those gaps and the updated matrix,
and confirms each one is closed without opening a new gap. Send anything it flags to
the decision agent once more. Done when an audit reports no gaps or the fix check
passes; otherwise carry what's left to the report.

## 6. Write the spec

Follow the `to-spec` skill. It's user-invoked, so the Skill tool won't load it: find
its `SKILL.md` wherever skills are installed and read it. Put its testing-seam check
to the decision agent instead of the user. Mark each `Later wave` item with its wave;
list only `Excluded` rows under out of scope, each with its conflict.

## 7. Cut the tickets

Follow the `to-tickets` skill, loading it the same way. The decision agent approves
the breakdown in place of the user's quiz.

Then run a **readiness audit**. A Core ticket is **ready** when an agent could build
it in one session without making a material product decision: its inputs, outputs, rules and
acceptance criteria are concrete enough to test, and every scale, threshold and
formula it names is written down.

**Scope.** If the plan puts a validation gate before most of the building (a kill
gate, a paid pilot), audit only the Core tickets needed to reach that gate. The other
Core tickets list their open questions under `Open questions`, to settle once the
gate passes.

**One home per rule.** Every rule lives in exactly one place: rules that touch more
than one ticket in the spec, the rest in their ticket. Tickets link to spec rules
instead of restating them. `Builder defaults` cover only the ticket's own layout,
copy and validation; they never restate or change a rule.

1. Dispatch one fresh subagent per audited ticket, in parallel, as a **builder**.
   Give it the ticket, the spec, the glossary and the ADRs, not your reasoning. It
   lists every choice it would have to make that those documents don't settle, and
   every **contradiction** between them (including links to tickets that no longer
   exist), or reports the ticket ready. Use the same builder prompt in every audit.
2. Sort the choices. A choice is **material** when it changes behaviour a user relies
   on, money, data rights, safety or legal wording; the rest are **minor** (layout,
   copy, rounding, validation messages, edge-case UX). For minor choices, the builder
   picks a sensible default and lists it in the ticket under `Builder defaults`.
   Group material choices and contradictions by **topic** (the domain concept they
   touch, such as a role, billing or data rights), never by ticket.
3. Send each topic to the decision agent as its own round. After each round, one
   writer, never several in parallel, writes the answers into each rule's home. It
   then searches every plan file (spec, tickets, glossary, coverage matrix, ADRs) for
   the old wording and for references to the changed rule. It's done when no file
   restates or contradicts the new rule. Split any ticket too big for one session,
   and update every reference to it.
4. Audit the changed tickets again with fresh builders, for at most three audits per
   ticket. A ticket is ready when it has no material choice and no contradiction.
   Carry any ticket still unready after the third to the report with what's open.

A later-wave ticket lists its open questions under `Open questions`, to settle
before its wave starts.

Done when every `Core` and `Later wave` row maps to at least one ticket, later-wave
tickets are blocked by the core, and a fresh builder finds no material choice or
contradiction in any audited Core ticket.

## 8. Report

Tell the user:

- Every file written: the spec, the coverage matrix, tickets, and any glossary or
  ADR changes.
- The assumptions worth overturning, most consequential first.
- Each ADR reviewed in step 4: kept or superseded, and the needs that rode on it.
- Each exclusion and its conflict.
- How the audits ended (clean, fix check passed, or gaps left open), and anything
  waiting on the user's authority.
- The Core tickets the readiness audit changed or split, the decisions it added, any
  ticket still unready after three audits, and the Core tickets left behind the
  validation gate.
