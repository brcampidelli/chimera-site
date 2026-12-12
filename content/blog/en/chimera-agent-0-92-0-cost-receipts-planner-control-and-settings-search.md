---
title: "Chimera Agent 0.92.0: Cost receipts, planner control, and settings search"
date: 2026-12-12
category: update
summary: "Cost receipts now use OpenRouter's live price index for exact model rates. The planner is configurable per lane, API run, or solve step. Desktop settings search finds the routing table."
version: "0.92.0"
---

## What changes for cost tracking

Before 0.92.0, cost receipts outside `serve` relied on a static catalogue that drifted from live pricing. If you ran a model with an exact slug—say, a specific quant or provider variant—the receipt often showed the generic family rate or, worse, a zero-cost line that made spend tracking useless. Strict admission calls recorded whatever the router guessed, not what was actually quoted at the time the call was admitted.

This release switches to OpenRouter's public price index for runs outside `serve`. Exact model slugs now resolve to their own rates instead of falling back to a family default. Strict calls capture the quote used at admission, so the receipt matches the decision the router made. The `gpt-oss-20b` catalogue entry has also been refreshed to reflect current pricing. If you audit costs per run or bill internal users, the numbers now line up with what OpenRouter actually charged.

The change matters because cost receipts are the only paper trail for non-serve runs. When receipts were wrong, debugging a budget overrun meant cross-referencing OpenRouter's dashboard by hand. Now the receipt is the source of truth.

## Planner control moves out of the global flag

The planner was a binary global switch: on for everything, or off for everything. That worked for early experiments but broke down once teams ran heterogeneous workloads. A Kanban lane that processes structured JSON doesn't need a planner; a solve step that handles ambiguous natural language does. Forcing the same setting on both meant either wasting tokens on trivial tasks or failing to plan for complex ones.

Version 0.92.0 makes `use_planner` configurable per Kanban lane, per API run, and per workflow solve step. The planner stays on by default, so existing workflows don't change behavior. You opt out where it gets in the way. The setting lives alongside the other per-lane and per-step configuration, not in a separate toggle buried in a different screen.

This is a narrow change with a broad effect. Teams that run mixed workloads can now silence the planner on deterministic lanes without losing it on reasoning-heavy steps. The API surface accepts the flag directly, so automated runs don't need a separate configuration profile just to disable planning.

## Desktop settings that are actually findable

The model-by-role routing table existed before 0.92.0, but settings search didn't index it. You had to know where it lived and click through three levels of nested panels. New users assumed the feature didn't exist; experienced users bookmarked the panel. The search index now includes the routing table, so typing "routing" or a role name brings it up directly.

Two localization fixes ship in the same update. Routing and receipt copy now reads correctly in Brazilian Portuguese, where truncated strings previously broke the layout. New conversation indicators and answer-only turn status are also clearer—the UI no longer reuses the same spinner for states that mean different things.

## Experimental features: what's opt-in and what's unchanged

Several experiments landed behind feature flags, and none change defaults. Memory extraction now accepts an explicit extraction model and a deterministic pre-filter, both opt-in. The benchmark was inconclusive, so the 6,000-character cap and global model remain the defaults. A cheaper cron model tier was fully correct on seven of eight synthetic jobs, but the benchmark didn't measure production workloads; defaults are unchanged. The lean Design refinement and prompt proportionality experiments also remain off by default.

These are available if you want to test them, but nothing shifts under existing workflows.

## What to do now

Upgrade with `pip install chimera-agent==0.92.0`. If you track costs outside `serve`, spot-check a few receipts against OpenRouter's dashboard to confirm the new price index matches your model slugs. To disable the planner on a specific lane, add `use_planner: false` to that lane's configuration. Desktop users on macOS or Windows should expect an unsigned installer prompt on first launch; the app verifies signatures on updater bundles after that.

Full release notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
