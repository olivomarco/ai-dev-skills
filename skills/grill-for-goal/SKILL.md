---
name: grill-for-goal
description: Resolve design decisions for a stated goal by grilling an independent decision agent. Use when the user delegates the choices rather than asking to be interviewed.
---

Load `grilling` and `domain-modeling` with the Skill tool.
You are the griller. One decision agent replaces the human interviewee
for all in-scope questions, ADR offers and final confirmation.

## Read the project context

Follow `domain-modeling` for file discovery, placement, formats and ADR
lifecycle. Check the root `GLOSSARY-MAP.md` if present. Read the relevant
contexts' `GLOSSARY.md` and `docs/adr/` entries, including system-wide
decisions that apply. Without a map, use the repository root as the context.

## Set the mandate

Restate the user's original goal, constraints, delegated choices and requested
output. Separate success from intermediate milestones. Label any criteria you
infer as assumptions, not user requirements.

Spawn one decision agent with that mandate and the relevant evidence, without
your recommendation. Tell it to return decisions only and leave all file edits
to you. Keep the same agent across rounds. Ask it to choose independently,
explain the trade-off and name what would change its mind.
The agent decides within the mandate; it cannot redefine success or authorize
implementation, spending or external commitments on the user's behalf.

## Run each round

1. Gather the facts needed for the frontier: all material decisions whose
   prerequisites are settled. Check the code and existing docs. Distinguish
   verified facts from assumptions.
2. Send the whole frontier to the agent as numbered, neutral questions. Wait
   for its initial choices **before** sharing your recommendations. This
   changes the order in `grilling` so the agent has a chance to disagree.
3. Challenge the choices with the strongest alternative, a concrete failure
   case and your recommendation. Get the agent's final choices and rationale.
   Investigate further only if the answer could change a decision.
4. Record settled terms and qualifying decisions immediately. Recompute the
   frontier. If evidence overturns a choice, reopen its dependents and
   reconcile affected documentation before proceeding.

Prefer a reversible choice under uncertainty. When a decision needs missing
authority or evidence, state what would unblock it and which branches depend
on it. Continue independent branches without seeking routine human approval.

## Record decisions as they settle

Update `GLOSSARY.md` inline for resolved domain terms only. Offer an ADR to
the decision agent only for a hard-to-reverse, non-obvious choice between
genuine alternatives. On acceptance, write the next numbered ADR in `docs/adr/`.
Create files lazily; a session may write none.
Keep working notes in the conversation. Write other artifacts only when the
user explicitly requests them.

## Check alignment

Have the agent check the combined decisions against the original goal and
each constraint. Resolve contradictions before closing. Every material branch
must have a decision or an explicit blocker and a way to resolve it.

Return the requested result, highlighting trade-offs, unresolved risks and
any files changed. If an essential choice is blocked, report the limit rather
than claiming the goal is met.
