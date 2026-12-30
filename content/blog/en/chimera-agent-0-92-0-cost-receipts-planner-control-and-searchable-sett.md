---
title: "Chimera Agent 0.92.0: Cost receipts, planner control, and searchable settings"
date: 2026-12-30
category: update
summary: "Runs outside serve now show accurate per-model costs, the planner can be disabled per lane or API call, and Desktop settings search finds the routing table."
version: "0.92.0"
---

## What you pay is what you see

Cost tracking for runs outside `serve` was guessing. The system pulled rates from a generic catalogue entry, which meant different model variants often showed identical, incorrect costs. A fine-tuned 20B model and its base version would report the same price, even when providers charged different rates. The receipt you saw after a run did not reflect what the provider actually billed.

Version 0.92.0 fixes this by switching to OpenRouter's public price index for all non-`serve` runs. When you use an exact model slug, the receipt now shows that specific model's rate. Strict calls go further: they retain the exact quote that was used at admission time, so the number on the receipt matches the number that authorized the call. The `gpt-oss-20b` catalogue entry has also been refreshed to reflect current pricing. If you were exporting receipts for billing or cost analysis, the data is now reliable.

## The planner is no longer mandatory

Before this release, every Kanban lane, every API run, and every workflow solve step ran with the planner enabled. There was no way to turn it off. For deterministic pipelines where you know exactly what the next step should be, the planner added latency and token overhead with no benefit. You paid for planning you did not need.

Now you can set `use_planner` on individual Kanban lanes, API run configurations, and workflow solve steps. The planner remains on by default, so existing setups continue to work unchanged. But when a lane runs a fixed sequence of tool calls, or a solve step has a single known action, you can disable planning and skip the extra reasoning pass. The change is per-scope: you can keep the planner on for exploratory lanes and turn it off for the repetitive ones, all within the same project.

## Desktop settings you can actually find

Settings search in the Desktop app previously ignored the model-by-role routing table. You could search for "router" or "routing" and get no results, even though the table existed in the settings panel. The only way to reach it was to scroll through every settings section manually. For anyone managing multiple roles with different model assignments, this turned a quick check into a hunt.

Search now indexes the routing table. Type a role name, a model slug, or "routing," and the settings panel takes you directly to the table. The same update fixes two localization issues: routing labels and receipt copy now read correctly in Brazilian Portuguese instead of falling back to English fragments. New conversation indicators and answer-only turn status messages are also clearer, so you can tell at a glance whether a turn is waiting, streaming, or complete.

## What stays experimental

Several experiments received updates but remain opt-in with unchanged defaults. The memory extraction benchmark was inconclusive, so the 6,000-character cap and global model stay. You can opt into an explicit extraction model and a deterministic pre-filter if you want to test them. The cron model tiers experiment showed full correctness on seven of eight synthetic jobs, but synthetic jobs are not production workloads, and the defaults do not change. The lean Design refinement and prompt proportionality experiments also remain off by default.

## Get the release

Upgrade with `pip install chimera-agent --upgrade` and set `use_planner` on the lanes or API runs where you want to skip planning. Desktop installers are unsigned and may prompt on first launch; the app verifies signatures on updater bundles. Full notes at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
