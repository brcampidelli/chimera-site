---
title: "Chimera Agent 0.92.0: Cost receipts, planner control, and searchable settings"
date: 2026-11-30
category: update
summary: "Cost receipts now use OpenRouter's public price index for runs outside serve, the planner can be disabled per lane or API run, and Desktop settings search finds the routing table."
version: "0.92.0"
---

## What changes for cost tracking

Before 0.92.0, cost receipts for runs outside `serve` relied on a static catalogue that drifted from actual provider pricing. A model slug that did not match the catalogue exactly fell back to a generic rate, so you could not trust the receipt for a run that used a less common variant. The receipt itself gave you no indication of which rate was applied or whether it was a fallback.

This release switches those runs to OpenRouter's public price index. When the model slug matches an entry in the index, the receipt uses that specific rate. When a run is admitted under strict mode, the receipt retains the exact quote that was used at admission time. You now see whether the cost reflects a precise match or a quoted rate, and the number on the receipt corresponds to what the provider actually charged. The `gpt-oss-20b` catalogue entry was also refreshed to align with current pricing, so runs that reference it no longer produce misleading totals.

The change matters because agent builders who run cost-sensitive workloads outside `serve` were making decisions on incorrect data. A receipt that under-reported cost by a few percent, multiplied across hundreds of runs, led to budget surprises. The new behaviour gives you a receipt you can reconcile against the provider dashboard without manual adjustment.

## Planner control moves to where you need it

The planner was always on, and there was no way to turn it off for a specific lane, an API call, or a workflow solve step. If you had a lane that executed a single deterministic tool call, the planner still ran, adding latency and token cost for no benefit. If you called the agent via the API for a task that needed a straight execution path, you paid for planning you did not want.

Version 0.92.0 exposes `use_planner` as a configuration flag on Kanban lanes, API runs, and workflow solve steps. The planner stays on by default, so existing behaviour does not change unless you opt out. Set the flag to false on a lane that runs a single retrieval step, and the agent skips the planning phase entirely. Set it on an API run that executes a known sequence, and you save the planning tokens. The flag is per-context: a lane with planning disabled does not affect other lanes or the global default.

This is not a planner rewrite. It is a control surface for cases where planning was pure overhead. If your agent benefits from the planner, leave the default alone. If you have a lane where you know exactly what the agent should do, you now have the switch.

## Desktop settings you can find

The Desktop app's settings search previously did not index the model-by-role routing table. You could search for a model name and get no result, even though the model was assigned to a role in the routing configuration. The routing table was invisible to search, so you had to scroll through the settings panel to find it.

Search now includes the routing table. Type a model name or a role, and the search returns the matching routing entry. The routing panel and receipt copy also read correctly in Brazilian Portuguese, where previous translations broke the layout or displayed placeholder keys. New conversations and answer-only turns show clearer status labels, so you can tell whether the agent is waiting for a tool result or composing a response without guessing from a spinner.

## What to do now

Upgrade with `pip install chimera-agent --upgrade`. If you have lanes or API runs that do not need planning, set `use_planner: false` in their configuration. Check a cost receipt from a run outside `serve` against your provider dashboard to confirm the new pricing alignment. The full list of changes is in the [release notes][Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
