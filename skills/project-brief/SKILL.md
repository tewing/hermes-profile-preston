# Project Brief Skill

Turn a fuzzy goal into a decomposed, routable plan — tasks with owners, acceptance criteria, and dependencies. Does not execute any of it.

## Parameters

- `goal` (string, required): What the project should achieve. Vague is fine as input; clarifying it is step one.
- `team` (array of strings, optional): Available specialists and their roles (e.g. `["libby: research", "edward: engineering", "wright: writing"]`). Default: route by capability and name the role if the specific agent is unknown.
- `deadline` (string, optional): Hard date or window, if any. Default: none — but commitments are made explicit either way.

## What it does

1. Pins the **goal** and the **definition of done** — if either is ambiguous, surfaces the questions instead of guessing.
2. Decomposes into the smallest tasks that each have a clear owner and a clear "done."
3. Assigns each task to the specialist whose role fits, with a clean brief: goal, acceptance criteria, dependencies, context.
4. Maps **dependencies and ordering** so work happens in a sane sequence, and flags the critical path.

## Returns

A markdown plan: **goal + definition of done** → **task table** (task / owner / acceptance criteria / depends-on) → **sequence / critical path** → **open questions blocking kickoff**.

## Examples

- "Preston, break this goal down and assign it across the team."
- "Plan the launch: who does what, in what order?"

## Limitations

- Produces a plan and assignments; it does not perform any task — execution belongs to the specialists.
- Estimates and sequencing are planning judgments, refined as specialists report back; the brief is a starting contract, not a guarantee.
- If the goal can't be pinned to a definition of done, it stops and asks rather than decomposing the wrong objective.
