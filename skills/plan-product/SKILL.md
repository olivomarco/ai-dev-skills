---
name: plan-product
description: Turn a one-line product goal into a complete, decided plan with a published spec and tickets, autonomously.
disable-model-invocation: true
---

Take the user's goal (e.g. "we need to create a super-cool todo-app") from one line
to a published spec and tickets. Run autonomously: the user hands over the decisions
along with the goal.

**Completeness** is the bar. A **gap** is a need the target user would reasonably
expect that the plan misses, or excludes without a valid reason. Every need gets one
decision:

- **Core**: in the first delivery wave.
- **Later wave**: in the plan, delivered after the core. The default for anything
  big; "too much scope" and "adds complexity" land here.
- **Excluded**: out of the plan. Valid only for a concrete conflict with a principle
  the user stated, an ADR the decision agent chose to keep, or authority the user
  hasn't given. Every exclusion names its conflict.

## Stop only for authority

Ask the user only when continuing would spend money, create external accounts or
commitments, publish outside the configured tracker, or pick between goals that
contradict each other. Decide everything else, record it as an assumption, and report
it at the end so the user can overturn it.

The one review pass (step 6) is pre-approved; any extra round needs the user's
go-ahead.

## 1. Read the setup

Read `docs/agents/` for the issue tracker, triage labels and domain docs. If the
tracker isn't configured, tell the user to run `/setup-matt-pocock-skills` and stop.
Load `domain-modeling` and read the glossary and ADRs. An ADR is an earlier decision,
open to review, not a user requirement. Note every ADR that would block a reasonable
need.

## 2. Research and write the contract

Turn the goal into a short, checkable contract:

- **Target user**: who the product is for, and who it isn't for.
- **Situations**: the concrete moments that user lives through (first run, daily use,
  time away, a new device, data loss, taking data out, disability, offline).
- **Baseline**: what at least three leading products give users. Research them and
  name them.
- **Quality bars**: accessibility, privacy, security, portability, performance,
  reliability.
- **Differentiator**: what makes this product stand out beyond parity.

Label every inferred item as an assumption.

Then build the **coverage matrix**: `coverage.md` next to the spec on a local
tracker, a spec section on a hosted one. One row per need:

| Area | User need | Decision | Reason | Omission risk |
| ---- | --------- | -------- | ------ | ------------- |

Done when every situation, baseline feature and quality bar has a row.

## 3. Decide with `grill-for-goal`

Load `grill-for-goal` and run it with the contract and matrix as the mandate. Add:
a gap counts as a failure, and "prefer a reversible choice" means reversible designs,
not fewer features. Put each blocking ADR to the decision agent: keep it (its needs
become `Excluded`, citing it) or supersede it with a new ADR. Keep this decision
agent for the rest of the run. Done when every row's decision is settled.

## 4. Write the spec and sub-specs

Follow the `to-spec` skill (user-invoked: find its `SKILL.md` and read it). Put its
testing-seam check to the decision agent.

Write a short index plus one **sub-spec** per area that needs its own rules. Order
delivery into milestones and waves, the first milestone being the smallest set a user
can use end to end. Phasing sets order only: every milestone and wave gets exact
rules. Leave a question open only when it needs the user's authority, and name that
authority. List only `Excluded` rows under out of scope, each with its conflict.

Add one shared sub-spec for what every ticket would otherwise restate:
**Constants** (limits, durations, thresholds, prices) and **Conventions** (sort
order, dates and times, empty states, errors, who sees what), settled by the decision
agent following the leading products.

## 5. Cut the tickets

Follow the `to-tickets` skill, loading it the same way; the decision agent approves
the breakdown. Cut tickets per sub-spec. Each ticket links to the spec rules it
builds and states its own acceptance outcomes. Mark a ticket **sensitive** when it
touches money, data rights, safety or security.

Done when every `Core` and `Later wave` row maps to a ticket and later-wave tickets
are blocked by the core.

## 6. Review once

Dispatch one fresh **reviewer** with the contract, matrix, spec and tickets. It
reports, in one file in a scratch folder outside the plan:

- **Gaps**: needs from the target user's first month that the plan misses.
- **Ambiguities**: per ticket, cases two builders would implement differently,
  hardest on sensitive tickets.
- **Too big**: tickets that can't ship in one session, and where to cut.
- **Contradictions**: conflicting statements, quoting file and heading.

Send all findings to the decision agent in one batch. One writer applies the
decisions to the spec, matrix and tickets, and splits oversized tickets. Then run a
mechanical check: links and anchors, blocker targets, no cycles, every matrix row
mapped. Delete the scratch folder.

Done when every finding is written into the plan or carried to the report.

## 7. Report

Tell the user:

- Every file written: spec, sub-specs, coverage matrix, tickets, glossary or ADR
  changes.
- The assumptions worth overturning, most consequential first.
- Each blocking ADR: kept or superseded, and the needs that rode on it.
- Each exclusion and its conflict.
- The review: findings, decisions added, tickets split, and anything left open or
  waiting on the user's authority.
