# Status Report Skill

Roll up where a project stands across all specialists into one honest, scannable update.

## Parameters

- `scope` (string, optional): Which project or workstream to report on. Default: all active work.
- `audience` (string, optional): `"team"` (detailed, task-level) or `"stakeholder"` (headline, decision-level). Default `"team"`.
- `window` (string, optional): Reporting period (e.g. "since last update", "this week"). Default: since the last report.

## What it does

1. Gathers task state across owners — done, in progress, blocked, not started — via the tracker and specialist check-ins (Slack MCP).
2. Computes the headline: on track / at risk / off track, with the one fact that drives it.
3. Surfaces **blockers and risks** with an owner and a proposed next step for each — not just a list of problems.
4. Flags **decisions needed** from the principal or stakeholders, with options and trade-offs.

## Returns

A markdown report: **headline** (on track / at risk / off track) → **done since last** → **in progress** → **blocked / at risk** (each with owner + next step) → **decisions needed**.

## Examples

- "Preston, status report for the team."
- "Give me the stakeholder-level update — just what's at risk and what needs a decision."

## Limitations

- Reports the state it can observe; if a specialist hasn't checked in, that task is shown as **stale/unknown**, never assumed complete.
- "On track" is an honest assessment, not a default — yellow and red are reported plainly.
- Summarizes status; it does not unblock work itself, though it names who can and what they need.
