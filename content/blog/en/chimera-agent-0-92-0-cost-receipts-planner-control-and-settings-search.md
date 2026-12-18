---
title: "Chimera Agent 0.92.0: Cost receipts, planner control, and settings search"
date: 2026-12-18
category: update
summary: "Cost receipts now use OpenRouter's public price index for accurate rates. The planner can be toggled per lane or API run, and Desktop settings search finds the routing table."
version: "0.92.0"
---

## What you pay is what you see

Cost tracking was misleading. Runs outside `serve` relied on a static catalogue that drifted from actual provider rates. You could run a model, check the receipt, and get a number that did not match what the provider charged. The mismatch was worse for exact model slugs—they fell back to a generic rate or showed nothing at all. Strict calls had the same problem: the quote displayed at admission disappeared by the time the receipt appeared, so you could not verify whether the run stayed within the limit you approved.

Version 0.92.0 fixes this by pulling rates from OpenRouter's public price index. Exact model slugs now resolve to their own rates instead of inheriting a family default. Strict calls preserve the quote from admission through to the final receipt, so the number you approved is the number you can audit. The `gpt-oss-20b` catalogue entry was also refreshed to reflect current pricing. If you run models outside `serve`, your receipts now reflect what providers actually charge, not what the old catalogue guessed.

## Planner control where you need it

The planner was always on. Every Kanban lane, every API run, every workflow solve step used it, and there was no way to turn it off for cases where planning added latency without improving output. You could not skip planning for a lane that handled simple, deterministic tasks, nor could you disable it for an API call where you already supplied a detailed execution plan.

Now `use_planner` is a configurable flag. Set it on a Kanban lane to let that lane run without a planning phase. Pass it in an API run to skip planning when your prompt already specifies every step. Use it in a workflow solve step when the solver does not need to re-plan what the previous step already decided. The planner stays on by default, so existing configurations do not change behavior. You opt out only where it makes sense.

## Settings you can find

Desktop settings had a search box that ignored the model-by-role routing table. You could search for a model name, see no results, and assume the routing table did not exist—or dig through every settings panel to find it. The search index now includes routing entries, so typing a model name surfaces the table directly.

Two localization bugs are also fixed. Routing labels and receipt copy in Brazilian Portuguese were broken—they displayed garbled text or fell back to English. They now read correctly. New conversations and answer-only turns also show clearer status messages, so you know whether the agent is waiting for input, processing, or finished.

## Experiments that stayed experimental

Several experiments shipped with no change to defaults. Memory extraction was benchmarked and found inconclusive; the 6,000-character cap and global model remain. An explicit extraction model and a deterministic pre-filter are available as opt-in flags if you want to test them. A cheaper cron model tier scored seven out of eight on synthetic jobs, but the benchmark did not cover production workloads, so defaults are unchanged. Design refinement and prompt proportionality experiments also remain off by default.

## What to do now

Upgrade with `pip install chimera-agent==0.92.0`. If you run models outside `serve`, check your receipts—they now use live rates from OpenRouter. If you have lanes or API runs that do not need planning, add `use_planner: false` to their configuration. If you use Desktop, open settings and search for a model name to confirm the routing table appears. Full release notes are at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
