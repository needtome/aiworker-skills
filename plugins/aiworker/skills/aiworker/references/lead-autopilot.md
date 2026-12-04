# Portable lead sequences

Use the existing `aiworker.bundle/1` format and MCP endpoint for both Claude Code and Codex. There is no separate export
protocol. `lead_sequence_export {task_id}` returns one task item containing only portable configuration.

The sequence carries:

- source types and stop topics;
- stage labels, instructions, non-personalized templates, channel labels, delays, conditions, stage modes and A/B settings;
- logical approver role labels, outcome vocabulary, metric labels and synthetic test examples;
- the task's schedule and action limits, without warm-up start state.

Channels are labels only. Email, Instantly and LinkedIn credentials, browser sessions, users and approver IDs are never
copied. An exported approver becomes `approver_role: "stage_approver"`; after import, assign an approver from the receiving
account. Review channel availability and reconnect each service in that account.

## Import and edit

1. Call `import` with `dry_run: true` and review validation errors and role/channel remapping.
2. Apply the import only after reviewing it. A bundle containing `lead_sequence` always creates a draft task with each
   stage set to `draft_only`, even if `activate: true`; no task run is scheduled by the import.
3. Map logical roles and channels to receiving-account values through `propose_changes` → `apply_changes`, after the owner
   approves the displayed change. A stage stays draft-only until its mode is explicitly changed by the owner.
4. For edits to an existing sequence, use `propose_changes` with `automation_update`, inspect the proposal, then call
   `apply_changes` only after the owner's explicit approval.

The owner separately enables any outbound stage. LinkedIn automation requires the account owner's explicit consent after
the warning that LinkedIn may restrict or block the account. Stop at CAPTCHA, identity checks, warnings or restrictions;
never bypass them, spoof browser fingerprints, or use proxy rotation to evade platform controls.

## Data excluded by design

The exported projection omits tenant/client/task IDs, contacts and contact details, real conversations or messages, meeting
recordings/transcripts, CRM IDs, enrollment and event state, audit fields, pending proposals, credentials, OAuth data, cookies
and browser sessions. Known forbidden field names and common email, phone and token patterns are rejected during export and
import. Keep test examples synthetic and anonymized.

## Portable fields

`lead_sequence.sources` is a list from `web_chat`, `audience`, `crm`. `stop_topics` is a list of owner-defined stop phrases.
`stages` maps a local stage key to `label`, `instruction`, `template_text`, `template_text_b`, `channel`, `delay_minutes`,
`condition`, `mode`, `approver_role`, `ab_enabled` and `ab_min_per_variant`. Channel values are `manual`, `email`,
`instantly`, `linkedin`, `call`, `other`; `mode` is `draft_only`, `approval_required`, `autonomous` or `paused`.

`outcomes` uses `replied`, `qualified`, `meeting_booked`, `won`, `lost`, `opt_out`, `complaint`. `metrics` contains stable
keys and display labels. `examples` contains only `{name, input, expected_outcome}` and is validated as synthetic test data.
Schedule and pacing values remain in the parent task's existing `every_minutes`, `hours_*` and allowlisted `params` fields.
