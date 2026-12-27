---
title: "Chimera Agent 0.92.0: Cost Receipts, Planner Control, and Sharper Settings"
date: 2026-12-27
category: update
summary: "Clearer cost receipts using live price data, a configurable planner for Kanban and API runs, and a searchable model routing table in Desktop settings."
version: "0.92.0"
---

## What actually changed for agent builders

Three changes in 0.92.0 alter how you control cost, planning, and configuration. The rest of the release tightens defaults that were already there.

**Cost receipts now reflect real-world pricing.** Before this release, runs outside `serve` used a static catalogue that drifted from actual provider rates. You could not trust the receipt to match what OpenRouter charged. The agent now pulls OpenRouter’s public price index at runtime. Exact model slugs get their own rates instead of falling back to a fuzzy match or a family average. Strict calls—where you pin a specific model version—retain the exact quote that was used at admission, so the receipt is a record of the decision the agent made, not a post-hoc estimate. The `gpt-oss-20b` entry was also refreshed because its old pricing no longer reflected any available endpoint. If you track cost per run or bill back usage, these receipts are now usable without manual correction.

**The planner is no longer always-on.** The planner was previously a global, invisible default. You could not turn it off for a Kanban lane without affecting the whole workspace, and API runs always planned regardless of the task. That forced planning steps onto simple, deterministic workflows where they added latency and token cost with no benefit. Now `use_planner` is a per-context flag. Set it on a Kanban lane, pass it in an API run, or toggle it in a workflow solve step. The default remains on, so existing behavior does not change unless you opt out. If you have lanes that move cards through a fixed sequence, you can disable planning there and keep it on for open-ended research lanes.

**Desktop settings are searchable.** The model-by-role routing table was buried in a panel that did not respond to the settings search bar. You had to know where it lived and click through to it. Now it appears in search results. The same settings area also received fixes for Brazilian Portuguese readers: routing labels and receipt copy were incorrectly translated or truncated, and they now read correctly. New conversations and answer-only turns show clearer status text, so you are not left staring at an ambiguous spinner.

## What stayed the same—and why

Several experiments landed without changing defaults. Memory extraction was benchmarked with a 6,000-character cap and the global model, and the results were inconclusive. You can opt into an explicit extraction model and a deterministic pre-filter, but the team is not confident enough to switch everyone yet. The cron model tiers experiment tested a cheaper model on synthetic jobs. It was fully correct on seven of eight, but synthetic jobs are not production workloads, so the default model tier remains unchanged. Design refinement and prompt proportionality experiments are still off by default because their interaction with other subsystems has not been measured across enough configurations.

This is the pattern: the release gives you knobs for things that are still under evaluation, but it does not turn them for you. If you run a high-volume cron pipeline and want to test the cheaper tier, the flag is there. If you want to experiment with memory extraction on a specific agent, you can. Nothing breaks if you ignore them.

## What to do now

Update with `pip install chimera-agent --upgrade` and restart your Desktop app. The installer is unsigned and may prompt on first launch; the app verifies signatures on updater bundles after that. Check your Kanban lanes and API runs for places where planning adds no value and set `use_planner: false`. Open settings, search for a model role, and confirm the routing table appears. Full release notes are at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
