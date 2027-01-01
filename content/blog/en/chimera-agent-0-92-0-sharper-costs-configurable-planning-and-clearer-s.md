---
title: "Chimera Agent 0.92.0: Sharper Costs, Configurable Planning, and Clearer Settings"
date: 2027-01-01
category: update
summary: "Cost receipts now use precise model pricing, the planner can be toggled per run, and Desktop settings search finds the routing table."
version: "0.92.0"
---

Cost tracking in Chimera Agent runs outside of `serve` was unreliable. The system used a generic lookup that often returned approximate or stale rates, especially for exact model slugs. When a strict call was admitted with a specific quote, that quote was discarded after admission, making it impossible to audit what you were actually charged. The `gpt-oss-20b` catalogue entry was also outdated, so any run referencing it carried a wrong price from the start.

Version 0.92.0 fixes this by pulling rates directly from OpenRouter's public price index. Exact model slugs now resolve to their own published rates instead of falling back to a family average. Strict calls preserve the quote used at admission, so the receipt matches the decision the system made when it accepted the job. The `gpt-oss-20b` entry has been refreshed to reflect current pricing. If you run agents outside `serve` and need to track costs per invocation, the numbers you see are now the numbers that matter.

## Planner control moves to where you need it

Before this release, the planner was a global switch. You turned it on or off for everything, and that was the only option. This forced a trade-off: keep the planner on and pay for its overhead on simple, deterministic tasks, or turn it off and lose its structure on complex multi-step work. There was no way to match the tool to the job.

Now `use_planner` is a per-run setting. You can set it on a Kanban lane, pass it to an API run, or include it in a workflow solve step. The default remains on, so existing setups don't change behavior. But when you have a lane that runs a straightforward extraction or a solve step that doesn't need decomposition, you can disable the planner for that specific context and save the overhead. The setting travels with the run configuration, not with a global flag you have to remember to flip back.

## Desktop settings that find themselves

Searching Desktop settings for the model-by-role routing table returned nothing. The table existed, but the search index didn't know about it. You had to scroll through the full settings panel to find it, which broke the workflow for anyone who configures routing per role and needs to adjust it quickly.

Settings search now indexes the routing table. Type a model name or a role, and the table appears in the results. The same update fixes two display issues: routing and receipt copy now reads correctly in Brazilian Portuguese, and new conversations and answer-only turns show a clearer status indicator. If you use the Desktop app in Portuguese or rely on status cues to track turn progress, these changes remove ambiguity that was there before.

## What to do now

Update to 0.92.0 with `pip install chimera-agent --upgrade` or pull the latest Desktop build. If you run agents outside `serve`, check your cost receipts for exact model slugs—they now carry precise rates. If you use the planner, review your Kanban lanes and workflow solve steps to decide where you want it on and where you don't. The full release notes are at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
