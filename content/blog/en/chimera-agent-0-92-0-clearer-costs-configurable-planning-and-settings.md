---
title: "Chimera Agent 0.92.0: Clearer Costs, Configurable Planning, and Settings You Can Find"
date: 2026-12-28
category: update
summary: "Version 0.92.0 brings transparent cost tracking with OpenRouter's price index, a configurable planner for runs and lanes, and a searchable settings panel for model routing."
version: "0.92.0"
---

Cost tracking in agent runs has been a source of friction. Before this release, runs outside the `serve` command used a static, internal price catalogue. That catalogue drifted from live provider rates, so the receipts you saw after a run were often wrong. If you used an exact model slug that wasn't in the catalogue, the system fell back to a generic rate or showed nothing at all. Strict admission calls—where the model is locked in before the run starts—did not preserve the quote they were admitted with, making it impossible to reconcile what you were charged against what you expected.

Version 0.92.0 fixes this by switching to OpenRouter's public price index for all runs outside `serve`. The agent now fetches live rates, so receipts reflect what the provider actually charges. Exact model slugs get their own rates instead of a fuzzy match. Strict calls carry the quote used at admission through to the receipt, giving you a clear, auditable line from request to cost. The `gpt-oss-20b` catalogue entry has also been refreshed to match current pricing. If you were avoiding non-`serve` runs because the numbers didn't add up, that reason is gone.

## Planning becomes a choice

Until now, the planner was always on. Every Kanban lane, every API run, every workflow solve step used the planner, with no way to turn it off. That forced a planning overhead onto tasks that didn't need it—simple, deterministic steps where the extra LLM call added latency and cost without improving the result.

The planner is now configurable. You can set `use_planner` on individual Kanban lanes, API runs, or workflow solve steps. The default remains `true`, so existing workflows don't change behaviour. But when you know a step doesn't benefit from planning, you can set it to `false` and skip the overhead. This is a direct response to builders who wanted finer control over agent execution without restructuring their workflows.

## Settings you can actually find

The Desktop app's settings panel had a search bar that didn't search the model-by-role routing table. That table is where you assign models to roles like `default`, `vision`, or `long-context`. If you couldn't remember which menu it was under, you had to click through every section. Now the search bar indexes the routing table, so typing a model name or role brings it up immediately.

Two other Desktop fixes ship in this release. The routing table and receipt copy now read correctly in Brazilian Portuguese—a locale-specific bug where labels were falling back to English. New conversations and answer-only turns also show clearer status indicators, so you know whether the agent is thinking, streaming, or waiting for input.

## What's in the lab

Several experiments landed in this release, all opt-in and off by default. Memory extraction got an explicit extraction model option and a deterministic pre-filter, but the benchmark was inconclusive, so the 6,000-character cap and global model remain the defaults. Cron model tiers were tested on synthetic jobs—the cheaper tier was fully correct on seven of eight—but production jobs weren't measured, so defaults are unchanged. The lean Design refinement and prompt proportionality experiments also remain off by default.

These experiments are available for you to test, but they don't change how Chimera Agent behaves out of the box.

## Getting the release

Upgrade with `pip install --upgrade chimera-agent==0.92.0`. Desktop installers are unsigned and may prompt on first launch; the app verifies signatures on updater bundles. Full release notes are at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
