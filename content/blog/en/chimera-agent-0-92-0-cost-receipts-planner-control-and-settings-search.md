---
title: "Chimera Agent 0.92.0: Cost receipts, planner control, and settings search"
date: 2026-12-29
category: update
summary: "Clearer OpenRouter cost receipts, a configurable planner, searchable Desktop settings, and several opt-in experiments land in 0.92.0."
version: "0.92.0"
---

## What you pay is now what you see

Before 0.92.0, cost tracking outside `serve` relied on a static, internal price map that drifted from reality. If you used a specific model slug—especially a fine-tune or a less common variant—the receipt often showed a generic or stale rate. That made cost attribution unreliable. You couldn't trust the numbers without cross-referencing the provider's current pricing page.

This release switches runs outside `serve` to OpenRouter's public price index. When your agent calls a model, the system resolves the exact slug against that index. Strict calls now retain the quote captured at admission time, so the receipt matches what the provider actually charged for that request. The `gpt-oss-20b` catalogue entry was also refreshed to reflect current pricing.

The change is automatic. No configuration flag controls it. If you run agents outside `serve` and check receipts, the numbers now reflect real-time provider rates instead of a stale lookup table. The difference is most visible when you mix models or use slugs that previously fell back to a default rate.

## The planner is no longer always on

Until now, the planner ran unconditionally. Every Kanban lane, every API-triggered run, every workflow solve step activated it. There was no way to disable it for tasks where planning added latency without improving output. You paid the token and time cost regardless of whether the task benefited from explicit decomposition.

Version 0.92.0 exposes `use_planner` as a configuration toggle. Set it on Kanban lanes, API runs, or workflow solve steps. The default remains `true`, so existing behavior doesn't change unless you opt out. The toggle matters most in two scenarios: simple, single-step tasks where planning produces a verbose but useless outline, and latency-sensitive pipelines where the extra round-trip hurts throughput. Flip it off in those cases and the agent proceeds directly to execution.

## Desktop settings are now searchable

Finding the model-by-role routing table in Desktop previously required clicking through nested panels. The settings search bar ignored it. If you didn't know the exact path, you scrolled. This release indexes the routing table so it appears in search results. The fix also corrects routing and receipt copy in Brazilian Portuguese, where truncated labels made the interface misleading. New conversations and answer-only turns now display clearer status text, removing ambiguity about whether the agent is thinking or stalled.

## Experiments that stay opt-in

Several experiments landed with defaults unchanged. Memory extraction got an explicit extraction model option and a deterministic pre-filter, both opt-in. The benchmark was inconclusive, so the 6,000-character cap and global model remain. Cron model tiers were tested on synthetic jobs—the cheaper tier was fully correct on seven of eight—but production workloads weren't measured, so defaults stay put. Lean Design refinement and prompt proportionality experiments also remain off by default.

These are available if you want to test them, but nothing shifts under you automatically.

## What to do now

Upgrade with `pip install chimera-agent==0.92.0`. If you run agents outside `serve`, check your next receipt—the numbers now come from OpenRouter's live index. If you have latency-sensitive pipelines, audit where the planner adds no value and set `use_planner: false` on those steps. Desktop users on macOS or Windows should note that installers remain unsigned and may trigger a warning on first launch; the app verifies signatures on updater bundles after that.

Full release notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
