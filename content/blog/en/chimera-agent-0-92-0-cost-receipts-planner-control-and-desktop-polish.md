---
title: "Chimera Agent 0.92.0: Cost Receipts, Planner Control, and Desktop Polish"
date: 2026-12-13
category: update
summary: "Clearer cost receipts, configurable planner, and Desktop settings search arrive in 0.92.0, along with opt-in experiments for memory extraction and cron model tiers."
version: "0.92.0"
---

## What changes for agent builders

Cost tracking was noisy. Runs outside `serve` pulled rates from OpenRouter's public price index, but the mapping was loose. A model slug that differed slightly from the catalogue entry could fall back to a generic rate, leaving builders with receipts that did not match the actual compute used. Version 0.92.0 tightens this. Exact model slugs now get their own rates. When a run uses strict admission, the receipt retains the quote that was accepted at admission time—so the number you see is the number that governed the call. The `gpt-oss-20b` catalogue entry has also been refreshed to reflect current pricing. If you audit costs or pass them through to a downstream system, these receipts are now directly traceable to the model you requested.

Planner control was previously a global toggle. You turned it on or off for everything, which forced a trade-off: accept the overhead of planning on simple tasks, or lose its structure on complex ones. The `use_planner` flag is now available on Kanban lanes, API runs, and workflow solve steps. The planner remains on by default, so existing behaviour does not change. But you can now disable it on a lane that handles deterministic transforms, or enable it on a specific solve step where the default was off. This moves the decision from the framework level to the workflow level, where the person building the agent understands the task.

Desktop settings search was incomplete. The model-by-role routing table—where you assign different models to planner, coder, and reviewer roles—did not appear in search results. Builders had to scroll through the settings panel to find it. That table is now indexed, so typing a model name or a role in the search bar surfaces the routing configuration. The same release fixes two locale-specific bugs: routing labels and receipt copy now read correctly in Brazilian Portuguese, and new-conversation and answer-only turn status messages show the actual state instead of a generic label.

## Experiments that stay opt-in

Three experiments landed in this release, all off by default. Memory extraction got a benchmark that was inconclusive—the 6,000-character cap and global model remain the defaults. An explicit extraction model and a deterministic pre-filter are available as opt-in flags if you want to test them on your own workloads. Cron model tiers were benchmarked on synthetic jobs: the cheaper tier was fully correct on seven of eight. The benchmark did not measure production jobs, and defaults are unchanged, so you need to opt in to evaluate whether the cheaper tier holds up under your schedules. Design refinement and prompt proportionality experiments remain off by default, with no change in behaviour unless you enable them.

## What to do now

Update with `pip install chimera-agent==0.92.0`. If you run outside `serve`, check your cost receipts against the models you actually call—the tighter slug mapping may surface a different rate than you were seeing before. If you use the planner, review your Kanban lanes and solve steps for places where `use_planner: false` would remove unnecessary overhead. Desktop users on macOS or Windows should note that installers are unsigned and may prompt on first launch; the app verifies signatures on updater bundles, so subsequent updates are checked. Full release notes are at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
