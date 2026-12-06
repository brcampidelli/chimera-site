---
title: "Chimera Agent 0.92.0: Cost receipts, planner control, and Desktop fixes"
date: 2026-12-06
category: update
summary: "Cost receipts now use OpenRouter's public price index for accurate per-model rates, the planner is configurable per run, and Desktop settings search finds the routing table."
version: "0.92.0"
---

## What actually changed for agent builders

Three things in this release directly affect how you run agents: cost reporting, planner control, and Desktop settings search.

Cost receipts were unreliable outside `serve`. The system had no consistent source for model pricing, so receipts could show stale or mismatched rates. That broke cost tracking for anyone running agents in scripts, CI, or custom loops. In 0.92.0, runs outside `serve` pull from OpenRouter's public price index. Exact model slugs get their own rates instead of falling back to a generic catalogue entry. Strict calls retain the quote used at admission, so the number you see is the number that was actually applied. The `gpt-oss-20b` catalogue entry was also refreshed. If you track cost per run, the receipts now match reality.

The planner was always on, with no way to disable it. That made sense for interactive use, but not for every context. A Kanban lane that processes known tasks doesn't need a planner. An API run with a fixed sequence of steps doesn't need one either. A workflow solve step where you already know the path wastes tokens running the planner. Now `use_planner` is a parameter you can set on Kanban lanes, API runs, and workflow solve steps. The default stays on, so existing behavior doesn't change. You opt out where it makes sense.

Desktop settings search was missing the model-by-role routing table. If you wanted to change which model handles which role, you had to click through the settings tree manually. Now search finds it. Brazilian Portuguese translations for routing and receipt copy were broken and now read correctly. New conversations and answer-only turns show clearer status, so you know what the agent is doing instead of staring at a blank pane.

## Why the experiments stayed experimental

Three experiments ran, and none changed defaults. That's worth explaining, because the results tell you what not to rely on yet.

Memory extraction was tested with a benchmark that turned out inconclusive. The 6,000-character cap and global model remain the defaults. You can opt into an explicit extraction model and a deterministic pre-filter, but the team isn't confident enough to flip those on for everyone. If memory extraction matters to your agent, test the opt-in flags, but don't assume they'll ship as-is.

Cron model tiers were tested on synthetic jobs. The cheaper tier got seven out of eight correct. That sounds promising, but synthetic jobs aren't production jobs. The benchmark didn't measure real workloads, so defaults are unchanged. If you run cron agents and want to experiment with lower-cost models, the tier exists, but validate against your actual tasks before switching.

Design refinement and prompt proportionality remain off by default. The experiments ran, the data didn't justify a change, and the flags stay opt-in.

## What to do now

If you run agents outside `serve`, check your cost receipts. They should reflect actual per-model rates from the public index. If you have Kanban lanes, API runs, or solve steps that don't need planning, add `use_planner: false` and measure the token savings. Desktop users on Brazilian Portuguese should see correct translations in routing and receipts.

Upgrade with `pip install chimera-agent==0.92.0`. Full notes at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
