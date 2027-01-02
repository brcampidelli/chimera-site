---
title: "Chimera Agent 0.92.0: Clearer Costs, Sharper Settings, and a Configurable Planner"
date: 2027-01-02
category: update
summary: "This release brings transparent cost tracking with OpenRouter's price index, a searchable model routing table in Desktop settings, and an optional planner for Kanban lanes and API runs."
version: "0.92.0"
---

## Cost receipts you can actually trust

Previous versions left you guessing about what a run actually cost. The agent used a local, static price catalogue that drifted from reality. Model slugs were fuzzy, so a request to a specific provider variant could silently fall back to a generic rate. Strict calls—where you pinned a model and expected a fixed price—did not preserve the quote that was used at admission time. You saw a number, but you could not trace it back to a source.

Version 0.92.0 fixes this. Runs outside `serve` now pull rates directly from OpenRouter's public price index. When you specify an exact model slug, the agent looks up that slug's own rate instead of rounding to the nearest family. Strict calls carry the quote through the entire lifecycle, so the receipt matches the decision that was made when the call was admitted. The `gpt-oss-20b` catalogue entry has been refreshed to reflect current pricing. The result is a receipt you can reconcile without opening a separate pricing page.

## Desktop settings that find themselves

Finding the model-by-role routing table used to require clicking through nested panels. If you did not already know where it lived, you scrolled. The settings search indexed general preferences but skipped the routing table entirely. Brazilian Portuguese readers also hit a wall: routing labels and receipt copy were machine-translated strings that read like broken English forced through a dictionary.

Now the routing table appears in settings search results. Type "routing" or a role name, and the table surfaces immediately. The Brazilian Portuguese translations have been rewritten so routing and receipt copy read naturally. New conversations and answer-only turns also show clearer status indicators, so you know whether the agent is waiting for input or processing a turn without inspecting the log.

## A planner you can turn on—or off

The planner was always on, and that was the problem. For quick Kanban lane steps or API runs where you already knew the sequence, the planner added latency and token overhead with no benefit. You could not disable it per lane or per run. The only workaround was to avoid the feature entirely by staying on an older code path.

Release 0.92.0 exposes `use_planner` as a configuration flag. Set it on individual Kanban lanes, pass it in API run parameters, or toggle it in workflow solve steps. The planner remains on by default, so existing workflows do not change behavior. When you know a task is deterministic—a single tool call, a fixed chain—you turn it off and save the round trip.

## What stays experimental

Several experiments received attention but did not change defaults. Memory extraction now offers an explicit extraction model and a deterministic pre-filter as opt-in flags; the benchmark was inconclusive, so the 6,000-character cap and global model remain. Cron model tiers were tested on synthetic jobs and the cheaper tier handled seven of eight correctly, but production workloads were not measured, so defaults are unchanged. The lean Design refinement and prompt proportionality experiments are still off by default and waiting for more signal.

## What to do now

Upgrade with `pip install chimera-agent --upgrade` and restart your Desktop app. If you use strict model calls, check your next receipt against the OpenRouter price index—the numbers should match. To try the planner toggle, add `use_planner: false` to a Kanban lane definition or an API run payload. The full release notes are at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
