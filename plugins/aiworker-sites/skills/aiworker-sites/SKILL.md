---
name: aiworker-sites
description: Use the AI Worker Sites plugin to inspect a signed-in account's connected websites and content plan, prepare due materials, and apply requested site changes through the site's declared abilities.
---

# AI Worker — Сайты

Use this skill only with the `aiworker-sites` MCP connection. Its OAuth resource is `https://kra.name/app/api/mcp/sites`; it exposes connected-site and content-plan tools only.

## Site work

1. Call `connected_sites` and inspect each site's available AI Worker ability. Use `site_ability_call_status` to check a long-running action. Never guess a site identifier, endpoint, or ability.
2. Call a site ability only through `propose_changes` using `site_ability_call` or `site_ability_batch_call`. The server validates the action against the connected site's declared abilities and account access. Use the site's supported draft mode by default. Publish immediately only when the owner explicitly requests immediate publication for the named content.
3. Show the proposed change and its target/result. Apply only the selected site/content-plan change IDs. Never apply or discard an entire account queue. Site ability actions and content-plan actions are isolated from other AI Worker pending work.

## Content plan

- `content_plan_today` returns only rows due today in the account timezone and their current status/output. Read it first; reuse existing rows and submitted outputs. Never add a duplicate to get around an existing row.
- The existing `content_plan_manage` action handles adding a row, moving/updating a row, and cancelling/deleting a row. Confirm the exact row, date, content type, and whether the request means reschedule or cancel before proposing an ambiguous change.
- To prepare, collect today's non-cancelled rows, inspect their brief, type, target site/task and outputs. Prepare only missing material. Keep a prepared draft tied to its existing row; do not publish or send it unless the owner requested that action.
- When asked to submit a material, first identify its existing plan row and connected site. Use that site's declared publishing ability to create a draft by default; publish immediately only on the owner's explicit request. Report the returned site status and retain the content-plan row identity. This submits through the site, not through a separate content-plan status action.
- If no suitable site ability is available, return the prepared material with its row identity and status for the owner. Do not claim the content-plan service has a separate “submit material” action.

## Daily preparation task

Run this workflow each day: read `content_plan_today`; skip cancelled rows and material already present in outputs; prepare the missing text/assets from each row's brief and references; return the plan row, proposed material and next step. Do not add plan rows, change the schedule, publish, or message a customer as part of this preparation-only routine.

To schedule it in **Claude Desktop/Cowork**, open **Scheduled** in the sidebar (or `claude.ai/scheduled-task`), choose **New task → Create with Claude**, then give it the daily workflow above, select the time and review the proposed task before clicking **Schedule**. You can also enter `/schedule` from a Cowork task. In **Codex Automations**, create a daily automation, select the Sites skill/plugin, paste the workflow above into its instructions, choose the time and review queue. A schedule is not consent to publish: review and approve each publish separately.

## Privacy and boundaries

The server sees the OAuth-connected tenant only. This plugin cannot call general account, chat, automation, messaging, billing, key, image/video generation or generic browser tools. Use only necessary site and content-plan data. Never put credentials in tool arguments or returned material.
