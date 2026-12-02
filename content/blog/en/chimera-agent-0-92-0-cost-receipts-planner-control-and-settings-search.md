---
title: "Chimera Agent 0.92.0: Cost receipts, planner control, and settings search"
date: 2026-12-02
category: update
summary: "Runs outside serve now show accurate per-model costs, the planner is configurable on lanes and API runs, and Desktop settings search finds the routing table."
version: "0.92.0"
---

## What you pay is what you see

Cost tracking for runs outside `serve` was broken in a subtle way. The system used a generic pricing fallback that ignored the specific model you were actually calling. If you ran a workflow against a fixed model slug, the receipt often showed a blended or default rate instead of the real cost for that exact model. For anyone tracking per-task spend or comparing providers, the numbers were misleading.

Version 0.92.0 fixes this by pulling rates directly from OpenRouter's public price index. When your run targets an exact model slug, the receipt now reflects the rate for that slug. Strict calls—where the model is locked and cannot be remapped—preserve the quote that was in effect at admission time. You get a receipt that matches the actual cost of the call you made, not an approximation.

The `gpt-oss-20b` catalogue entry also received a refresh. If you were using that entry and noticed stale pricing, the updated index should align it with current rates.

## The planner is no longer always on

Before this release, the planner ran on every Kanban lane, every API-submitted run, and every workflow solve step. There was no way to turn it off. For deterministic pipelines or simple chains where planning adds latency without improving output, that forced overhead was frustrating. You could not opt out.

Now `use_planner` is an explicit configuration flag. Set it on a per-lane basis in Kanban boards, pass it in API run parameters, or toggle it on individual solve steps inside a workflow. The default remains `true`, so existing setups continue to behave as they did. But if you have a lane that executes a fixed sequence of tool calls, you can disable the planner and skip the reasoning pass entirely. The change gives you control over where reasoning time is spent, without breaking backward compatibility.

## Desktop settings that don't hide

Two quality-of-life improvements landed for Desktop users. First, the settings search now indexes the model-by-role routing table. Previously, searching for a model name or role would miss routing entries, forcing you to scroll through the full list to find the mapping you wanted to change. The search bar now returns routing matches, so you can jump directly to the entry.

Second, Brazilian Portuguese translations for routing labels and receipt copy were incorrect. The strings read as machine-translated fragments that confused the UI. They now read correctly in context. New conversation indicators and answer-only turn statuses also display with clearer labels, removing ambiguity about whether a turn is waiting, streaming, or complete.

## What to do now

Upgrade with `pip install chimera-agent==0.92.0`. If you run workflows outside `serve`, check your cost receipts—they should now reflect per-model rates from the OpenRouter index. If you have Kanban lanes or API runs that don't need planning, add `use_planner: false` to their configuration. Desktop users on macOS or Windows should note that installers remain unsigned and may trigger a warning on first launch; the app verifies signatures on updater bundles after installation.

Full release notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
