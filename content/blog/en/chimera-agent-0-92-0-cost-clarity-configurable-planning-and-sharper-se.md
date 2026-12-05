---
title: "Chimera Agent 0.92.0: Cost Clarity, Configurable Planning, and Sharper Settings"
date: 2026-12-05
category: update
summary: "Runs outside serve now use OpenRouter's public price index for clearer cost receipts, the planner is configurable per lane or run, and Desktop settings search finds the routing table."
version: "0.92.0"
---

## What changes for cost tracking

Before 0.92.0, runs executed outside the `serve` environment had opaque cost reporting. The system relied on a static catalogue that did not reflect live pricing, and exact model slugs were not matched to their own rates. When a strict call was admitted, the quote used at admission was discarded after the run, so the receipt showed a generic cost that often did not match what was actually reserved. The `gpt-oss-20b` entry in the catalogue was also stale, leading to incorrect estimates for anyone using that model.

This release switches those runs to OpenRouter's public price index. The index is queried at runtime, so the cost on the receipt reflects the rate that was in effect when the call was made. Exact model slugs now get their own rates instead of falling back to a family average. Strict calls retain the quote used at admission and print it on the receipt. The `gpt-oss-20b` catalogue entry has been refreshed to match current pricing. The result is a receipt you can reconcile without cross-checking a separate pricing page.

## The planner is no longer always on

Until now, the planner ran on every turn and could not be turned off. That was fine for exploratory work, but it added latency and token cost to lanes, API runs, and workflow solve steps where a plan was unnecessary or even counterproductive. A lane that executes a single deterministic step does not benefit from a planning phase, and an API run that calls a known endpoint gains nothing from generating a plan first.

Version 0.92.0 adds a `use_planner` flag. It is accepted on Kanban lanes, API runs, and workflow solve steps. The planner stays on by default, so existing configurations do not change behavior. When you set `use_planner: false`, the agent skips the planning phase entirely and proceeds to execution. This removes the latency and token overhead of plan generation for runs that do not need it. The change is opt-in and scoped per lane or run, so you can keep the planner active where it helps and disable it where it does not.

## Desktop settings that are easier to reach

Settings search in the Desktop app previously missed the model-by-role routing table. You could search for a model name and get no result, even though the routing table contained an entry for that model. This made it hard to verify or change which model was assigned to a role without manually navigating through the settings hierarchy.

Search now indexes the routing table. Typing a model name or a role name returns the matching routing entry. The routing table and receipt copy also read correctly in Brazilian Portuguese, fixing a localization gap that produced garbled text in that locale. New conversations and answer-only turns show clearer status indicators, so you can tell at a glance whether a turn is still generating or has completed.

## What to do now

Update with the package manager you used to install Chimera Agent. If you are on Desktop, download the new installer from the releases page. Desktop installers are unsigned and may prompt on first launch; the app verifies signatures on updater bundles after installation. The full release notes are at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
