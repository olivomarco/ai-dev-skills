---
name: grill-for-goal
description: Autonomously explore and resolve a design
  decision tree in pursuit of a defined goal.
---

Run a grilling session against a delegated decision agent
instead of the human.

## Griller

- Follow the grilling skill and its frontier-based rounds.
- Identify consequential decisions and their dependencies.
- Present alternatives, trade-offs and recommendations.
- Research facts rather than inventing answers.
- Challenge decisions that conflict with the goal.
- Probe edge cases and unstated assumptions.

## Decision agent

- Act as the delegated owner of the goal.
- Exercise independent judgment.
- Do not automatically accept the griller's recommendation.
- Choose the option that best advances the goal.
- Request research when evidence could change a decision.
- Record rationale, uncertainty and assumptions.
- Prefer simpler, reversible decisions when appropriate.

## Execution

1. Establish the goal and operational success criteria.
2. Spawn the decision agent with the goal and constraints.
3. Run successive grilling rounds.
4. Persist resolved decisions and domain terminology.
5. Reopen decisions when new evidence invalidates them.
6. Stop when all material decisions are resolved,
   explicitly deferred, or identified for validation.

## Completion

Produce a coherent specification, decision records,
unresolved risks and a prioritized implementation backlog.

Do not require human confirmation for decisions within
the delegated scope.
