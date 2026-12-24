---
title: "Chimera Agent 0.92.0: Cost Receipts, Configurable Planner, and Sharper Settings"
date: 2026-12-24
category: update
summary: "Cost receipts now use live OpenRouter pricing, the planner is configurable per lane and API run, and Desktop settings search finds the routing table."
version: "0.92.0"
---

## What actually changed for agent builders

Three changes in 0.92.0 alter how agents behave in production. The rest are experiments that stay off by default, so you can ignore them unless you opt in.

**Cost receipts stopped guessing.** Before this release, runs outside `serve` used a static price catalogue that drifted from reality. If your model slug didn't match an entry exactly, the receipt showed a generic rate or nothing at all. That made cost tracking unreliable for anyone running agents through OpenRouter with custom or newly released models. Now the system pulls from OpenRouter's public price index at runtime. Exact model slugs get their own rates, and strict calls preserve the quote that was used when the call was admitted. The `gpt-oss-20b` catalogue entry was also refreshed, so that specific slug no longer reports stale numbers. If you rely on receipts to bill clients or track experiment costs, the numbers you see are the numbers that were actually charged.

**The planner is no longer a global switch.** Previously, the planner was either on for everything or off for everything. That forced a trade-off: you could get structured execution plans on simple workflows that didn't need them, or lose them on complex lanes where they helped. Now `use_planner` is a per-context setting. You set it on a Kanban lane, pass it in an API run, or toggle it on a workflow solve step. The default remains on, so existing deployments don't change behavior. The difference is you can turn it off where it adds latency without value—like single-tool retrieval lanes—and leave it on where multi-step reasoning matters.

**Desktop settings became findable.** Two concrete fixes landed. First, the settings search bar now indexes the model-by-role routing table. Before, you had to scroll through the full settings panel to find which model was assigned to which role. Now you type the role name and the routing row appears. Second, routing labels and receipt copy read correctly in Brazilian Portuguese. The previous translations were broken for those strings, showing English fallbacks. New conversations and answer-only turns also show clearer status indicators, so you know whether the agent is thinking, retrieving, or generating without guessing from spinner timing.

## Experiments that didn't change defaults

Three experiments ran, and none changed the default behavior. They're documented here so you know what's available if you choose to turn them on.

Memory extraction was benchmarked with a 6,000-character cap and the global model. The benchmark was inconclusive, so those defaults remain. An explicit extraction model and a deterministic pre-filter are available as opt-in settings. If memory extraction quality matters for your use case, you can test them, but the team isn't confident enough to switch everyone over.

Cron model tiers were tested on synthetic jobs. The cheaper tier got seven out of eight correct. That sounds promising, but synthetic jobs aren't production jobs, and the benchmark didn't measure real workloads. Defaults are unchanged. If you run cron agents and want to experiment with lower costs, the tier is there, but verify against your actual tasks before switching.

Design refinement and prompt proportionality experiments remain off by default. Both are lean-mode options that change how the agent structures its internal reasoning. They're available for testing but not recommended for production yet.

## What to do now

Upgrade with `pip install chimera-agent==0.92.0`. If you use Desktop, download the latest installer—note that installers are unsigned and may prompt on first launch, though the app verifies signatures on updater bundles.

To set the planner per lane, add `use_planner: false` to the lane configuration where you want to skip planning overhead. Cost receipts require no configuration; they pick up OpenRouter pricing automatically when running outside `serve`.

Full release notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
