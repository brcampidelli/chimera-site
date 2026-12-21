---
title: "Chimera Agent 0.92.0: Cost receipts, planner control, and settings search"
date: 2026-12-21
category: update
summary: "Cost receipts now use OpenRouter's public price index for runs outside serve. The planner is configurable per lane, API run, or solve step. Settings search finds the routing table."
version: "0.92.0"
---

## What changes for cost tracking

Before 0.92.0, cost receipts for runs executed outside `serve` relied on a static catalogue that drifted from live provider pricing. The `gpt-oss-20b` entry was stale, and strict admission calls did not preserve the exact quote accepted when the run was admitted. If you audited costs after the fact, the numbers on the receipt did not always match the rate the provider actually charged.

This release switches those runs to OpenRouter's public price index. Exact model slugs now resolve to their own rates instead of falling back to a fuzzy match or a catalogue entry that had not been updated. Strict calls store the quote used at admission, so the receipt reflects the rate that was in effect when the call went through. The `gpt-oss-20b` catalogue entry has been refreshed to match current pricing.

The change matters when you run agents outside the served environment and need receipts that reconcile with provider invoices. It does not alter how costs are tracked inside `serve`.

## The planner is no longer always on

Until now, the planner ran unconditionally. You could not disable it for a specific Kanban lane, an API-submitted run, or a workflow solve step. That forced planning overhead onto every task, including deterministic pipelines where the steps are known in advance and a planner adds latency without improving the result.

Version 0.92.0 exposes `use_planner` as a configuration flag. Set it on a lane definition, pass it in an API run payload, or toggle it inside a solve step. The default remains `true`, so existing setups do not change behavior. If you have lanes that execute fixed sequences, you can now turn the planner off and cut the extra model call.

## Settings search covers the routing table

Two quality-of-life fixes land in Desktop. First, the settings search bar now indexes the model-by-role routing table. Previously, searching for a role like "summarizer" or a model name would return no results if the match lived inside the routing configuration. You had to expand the section and scan manually. Now the search finds those entries directly.

Second, routing labels and receipt copy read correctly in Brazilian Portuguese. The translations were broken in earlier builds, showing English fallback strings or garbled text. New conversation indicators and answer-only turn status messages are also clearer, removing ambiguity about whether the agent is still processing or has finished.

## Experimental features remain opt-in

Several experiments received updates, but none change defaults. The memory extraction benchmark was inconclusive; the 6,000-character cap and global model stay. An explicit extraction model and a deterministic pre-filter are available as opt-in flags for teams that want to test them. The cron model tiers experiment showed full correctness on seven of eight synthetic jobs, but the benchmark did not cover production workloads, so defaults are unchanged. The lean Design refinement and prompt proportionality experiments also remain off by default.

Desktop installers are still unsigned and may trigger a warning on first launch. The app verifies signatures on updater bundles, so subsequent updates are checked automatically.

## What to do now

Upgrade with `pip install chimera-agent==0.92.0`. If you run agents outside `serve`, review a recent receipt to confirm the pricing matches your provider dashboard. For deterministic lanes, add `use_planner: false` to the lane definition and compare latency. The full release notes are at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
