# Readiness audit

Step 8 of `plan-product`. A fresh reader asked for open questions always finds about ten, whatever the document says, so that count never reaches zero. Probe instead.

- **Probe**: one concrete scenario ("a Viewer is removed while offline: what does their device show after sync?"). A prober writes at most 10 per ticket, one per applicable checklist item: limits and validation; permissions and roles; empty, error and offline states; undo and history; sync and conflicts; entitlement and plan limits; export and deletion; accessibility and translation.
- **Blocker**: a probe whose answers disagree.
- **Ready**: a Core ticket with no blocker and no contradiction.
- **Scope**: the Tier 1 tickets needed to reach the first milestone, or the validation gate if the plan has one (a kill gate, a paid pilot). The other tickets list their open questions under `Open questions`; audit each milestone when it starts.

## The pass

1. **Probe.** One fresh prober per ticket (prompt below), in parallel. It returns the probes, every contradiction it trips on (including links to tickets that no longer exist) and whether the ticket is too big.
2. **Answer.** Three fresh builders per ticket, in parallel, answer every probe from the plan files, each marking an answer stated or assumed. One comparer per batch marks each probe agree or disagree. A disagreement is a blocker. Agreed assumed answers go into the ticket under `Builder defaults` as written; one that restates or changes a rule becomes a blocker.
3. **Decide.** Group blockers and contradictions by **topic** (the domain concept they touch, such as a role, billing or data rights). **Accept by default**: apply each topic's suggested answer and record it as an assumption. Sensitive topics go to the decision agent, each as its own round. Use a fresh decision agent per batch; it compares each question with the live spec first and replies `SETTLED` with the heading when the spec already answers it.
4. **Write.** One writer per spec area at a time; areas run in parallel. A writer:
   - records each decided probe as an acceptance row in the ticket (given, when, then), and writes a Tier 1 rule as a table of such rows, so the next probe finds the answer stated;
   - records the decided rule only;
   - searches every plan file (spec, tickets, glossary, coverage matrix, ADRs) for the old wording and for references to the changed rule, and is done when no file restates or contradicts the new rule;
   - splits any ticket too big for one session and updates every reference to it;
   - lists every file it changed in its report.

   After each writer, run the mechanical check (links, blocker edges, cycles, coverage, constants) and note the spec's size; growth across passes means rules are piling up.

## Pilot

Run the pass on a pilot of 10 Tier 1 tickets, then probe the same 10 again. When blockers per ticket have fallen by at least 40%, run the pass once on the remaining in-scope Tier 1 tickets. Otherwise stop and carry every open blocker to the report under `Open questions`.

Done when every probed Core ticket has no blocker or sits in the report with its open blockers.

## Prompts

Same text every audit. `<ID>` is the ticket ID (`07`, `21b`); `<scratch>` is a folder outside the plan files. Each subagent reads the ticket file `<ID>-*.md` in the tracker's ticket folder, the spec (area files and index), the glossary and the ADRs, plus the other ticket files only to check that a named ticket exists and to see what it settles.

**Prober.** Write at most 10 probes about this ticket's behaviour, one per applicable checklist item, each the hardest case for that item and one a user would notice if it were wrong. Each probe is self-contained: the starting state, the action, and the question "what exactly happens?" (what the user sees, what is stored, which number or date results). Leave the answer out, and leave layout, copy and rounding out. Also list contradictions (two statements that disagree, quoting file and heading, or a link to a ticket or heading that does not exist; "none" if none) and whether the ticket is too big (yes or no, and where to cut). Write only `<scratch>/<ID>.probes.md`, shaped `# Probes for <ID>`, `## P1 <checklist item>` and the scenario, then `## CONTRADICTIONS` and `## TOO BIG`. Reply "saved".

**Builder.** You must ship this ticket alone, in one session. Answer every probe in `<scratch>/<ID>.probes.md` in one to three sentences with the exact behaviour: what the user sees, what is stored, the numbers and dates. Your only input from `<scratch>` is that file. Mark each answer **[stated]** (name the heading that says it) or **[assumed]** (no document says it; you picked what a user of the leading products expects). Answer every probe with a concrete behaviour. Write only `<scratch>/<ID>.b<K>.md` (K is your builder number), shaped `# Answers for <ID> (builder <K>)` and `## P1 [stated: <heading> | assumed]` with the answer. Reply "saved".

**Comparer.** For each ticket ID, read `<ID>.probes.md` and `<ID>.b1.md` to `<ID>.b3.md`. Mark each probe **AGREE** when all three answers give the same user-visible and stored behaviour, including numbers and dates (wording and detail differences do not count), and **DISAGREE** otherwise. Classify an AGREE probe as stated (at least two answers say [stated]) or assumed (the agreed behaviour is in no document). For a DISAGREE probe, list the options with the builder count per option and a one-line `Suggest:` that fits the spec's positioning. Write only `<scratch>/<ID>.result.md`, shaped `# Result for <ID>`, a counts line (`Probes: N | agree-stated: a | agree-assumed: b | blockers: c`), then `## Blockers`, `## Assumed (Builder defaults)`, `## Contradictions` and `## Too big` copied from the prober. Reply with one line per ticket: `<ID>: probes N, blockers c, assumed b`.
