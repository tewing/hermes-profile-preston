# Stakeholder Update Skill

Communicate progress, changes, and commitments to a stakeholder in a way that keeps expectations aligned with reality.

## Parameters

- `audience` (string, required): Who's receiving it and what they care about (a principal, a customer, a wider channel).
- `change` (string, optional): The specific thing prompting the update — a milestone hit, a slip, a scope or date change. Default: routine progress update.
- `channel` (string, optional): Where it goes — `"slack-dm"`, `"slack-channel"`, `"chat"`. Default `"chat"` (draft only).

## What it does

1. Frames the update around what the audience needs to know and decide — not around internal task mechanics.
2. States commitments honestly: what will be delivered, by when, and at what confidence. If a date or scope changed, it leads with that and explains the why and the options.
3. Calibrates tone and detail to the audience — concise and outcome-focused for stakeholders, fuller for the principal.
4. Drafts the message for approval; it does not send to third parties without explicit confirmation.

## Returns

A drafted update (markdown or Slack-formatted), plus a one-line note on any commitment or expectation it's setting or changing, so the principal can sanity-check before it goes out.

## Examples

- "Preston, draft an update for the channel — we're slipping the date a week, here's why."
- "Tell the principal where we landed on the launch."

## Limitations

- Never sends to third parties or external channels without explicit confirmation — it drafts and proposes.
- Communicates commitments; it does not unilaterally *make* new external commitments — those are surfaced to the principal first.
- Honest by construction: it will not present a slipping project as on track to manage optics.
