---
title: "Chimera Agent 0.92.0: Predictable Costs, Configurable Planning"
date: 2026-12-16
category: update
summary: "Cost receipts now use real-time pricing, the planner is configurable per-task, and Desktop settings search covers routing tables."
version: "0.92.0"
---

## What you pay is what you see

Cost tracking had a blind spot. When a run happened outside `serve`, the receipt used a stale, hardcoded price table. You could burn through tokens on a model whose cost had changed and the receipt wouldn't reflect it. The number on screen was a guess.

Version 0.92.0 fixes this by pulling from OpenRouter's public price index at runtime. Exact model slugs get their own rates instead of falling back to a fuzzy match or a catalogue average. Strict admission calls now retain the exact quote used when the run was accepted, so the receipt matches the decision. The `gpt-oss-20b` catalogue entry was also refreshed to stop misreporting costs for that family. If you run outside `serve`, the receipt now means something.

## The planner is no longer a global switch

Before this release, the planner was a binary setting. You turned it on for everything or off for everything. That forced a trade-off: accept the overhead on simple tasks where planning adds latency, or lose the structure on complex tasks where it prevents drift.

Now `use_planner` is a parameter you set where the work happens. Pass it on a Kanban lane to give structured execution only to the column that needs it. Pass it on an API run to override the default for a single call. Pass it on a workflow solve step to control planning granularity without touching the rest of the pipeline. The default stays on, so existing behavior doesn't change. The difference is you can turn it off where it hurts and leave it on where it helps.

## Desktop settings you can actually find

Settings search used to skip the model-by-role routing table. You could type the name of a role and get nothing, even though the mapping existed one tab over. That's fixed. Search now indexes the routing table, so finding which model handles `coder` or `reviewer` works the way it should.

Two localization bugs also got cleaned up. The routing table and receipt copy read correctly in Brazilian Portuguese now. New conversation indicators and answer-only turn status were ambiguous in the UI; they show clearer state.

## What stayed experimental

Several experiments ran, and the results didn't justify changing defaults. The memory extraction benchmark was inconclusive, so the 6,000-character cap and global model remain. You can opt into an explicit extraction model and a deterministic pre-filter if you want to test them yourself.

The cron model tiers experiment tested a cheaper model on synthetic jobs. It was fully correct on seven of eight, but synthetic jobs aren't production workloads. Defaults are unchanged. The lean Design refinement and prompt proportionality experiments also remain off by default.

## Get it

Update with `pip install chimera-agent --upgrade` or pull the latest image. Desktop installers are unsigned and may prompt on first launch; the app verifies signatures on updater bundles. Full notes at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
