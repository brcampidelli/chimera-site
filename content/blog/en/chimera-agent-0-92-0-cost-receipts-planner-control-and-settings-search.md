---
title: "Chimera Agent 0.92.0: Cost receipts, planner control, and settings search"
date: 2026-12-19
category: update
summary: "Runs outside serve now show accurate OpenRouter costs, the planner is configurable per lane or API call, and Desktop settings search finds the routing table."
version: "0.92.0"
---

## What changes for agent builders

Three friction points got addressed in this release: opaque cost reporting outside the server, a planner that could not be turned off where it got in the way, and settings that were visible but not findable.

### Cost receipts now match the model you actually called

Before 0.92.0, runs executed outside `serve` had no access to real-time pricing. The framework fell back to whatever was cached or guessed, which meant receipts were often wrong. If you ran a workflow step against a specific OpenRouter model slug, the cost line on your receipt might reflect a different variant, or no rate at all. That broke budgeting for anyone who audits per-run spend.

Now Chimera pulls from OpenRouter’s public price index. When you use an exact model slug, the receipt carries that model’s own rate. Strict calls preserve the quote that was accepted at admission time, so the number you approved is the number you see. The `gpt-oss-20b` catalogue entry was also refreshed to match current upstream pricing. The result is a receipt you can actually reconcile against your OpenRouter invoice, without manual correction.

### The planner is no longer mandatory

Until this release, the planner ran on every interaction. That default made sense for open-ended tasks, but it added latency and token cost to deterministic pipelines where the steps were already known. Kanban lanes, API-driven runs, and workflow solve steps all paid the planning overhead with no way to skip it.

Version 0.92.0 introduces `use_planner` as a configuration flag. Set it on a Kanban lane, pass it in an API run, or toggle it on a workflow solve step. The planner stays on by default, so existing behavior does not change. When you know the sequence of actions ahead of time, you can now turn it off and save the round trip.

### Desktop settings are searchable

Settings search previously missed the model-by-role routing table. If you remembered the table existed but could not recall its exact location, typing "routing" into the search field returned nothing. That forced a manual scroll through every settings panel.

Search now indexes the routing table. The same update fixes two localization issues: routing labels and receipt copy read correctly in Brazilian Portuguese, where they previously showed garbled or English text. New conversation indicators and answer-only turn status are also clearer, removing ambiguity about whether a turn is still in progress.

## Experimental features under evaluation

Several experiments shipped behind feature flags, all off by default. Memory extraction was benchmarked with a 6,000-character cap and the global model; results were inconclusive, so the defaults remain. An explicit extraction model and a deterministic pre-filter are available as opt-in for teams that want to test them on their own workloads.

A cron model tier experiment ran against synthetic jobs and achieved full correctness on seven of eight. That benchmark did not include production workloads, so the cheaper tier is not yet the default. The lean Design refinement and prompt proportionality experiments also remain opt-in. None of these change behavior unless you explicitly enable them.

## What to do now

Upgrade with `pip install chimera-agent --upgrade`. If you use Desktop, the installers are unsigned and your operating system may prompt on first launch; the app verifies signatures on updater bundles after that. Review the full notes at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0) for the complete list of merged pull requests and configuration details.
