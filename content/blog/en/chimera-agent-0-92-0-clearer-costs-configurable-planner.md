---
title: "Chimera Agent 0.92.0: clearer costs, configurable planner"
date: 2026-12-17
category: update
summary: "Release 0.92.0 makes run costs easier to audit, exposes the planner as a per-lane option, and improves Desktop settings search."
version: "0.92.0"
---

## Cost receipts you can actually reconcile

Runs outside `serve` previously pulled pricing from a source that could drift from what OpenRouter actually charged. That made receipts hard to trust. If a model slug was close but not exact, or if a strict call adjusted the quote at admission, the receipt could show a number that did not match the real cost.

0.92.0 changes that. Runs now use OpenRouter's public price index. Exact model slugs get their own rates instead of falling back to a fuzzy match. Strict calls retain the quote used at admission, so the receipt reflects the decision the system made at the time, not a later recalculation. The `gpt-oss-20b` catalogue entry was also refreshed to match current pricing.

The practical effect: when you audit a run, the numbers line up. You can trace a receipt back to the model, the rate, and the admission quote without guessing which price source was used. That matters for anyone billing clients, tracking experiment costs, or debugging why a run cost more than expected.

## Planner control where you need it

Until now, the planner was a global behavior. You could not disable it for one Kanban lane while keeping it for another, or turn it off for a specific API run without changing the whole deployment. That forced a trade-off: accept planner overhead everywhere, or lose planning where it actually helped.

`use_planner` is now configurable on Kanban lanes, API runs, and workflow solve steps. The default stays on, so existing behavior does not change unless you opt out. But you can now set the flag per lane or per run, which means a fast lane that executes known steps can skip planning while a research lane keeps it.

This is a control-plane change, not a model change. The planner itself is the same. What changed is where you can decide to use it.

## Desktop settings you can find

Settings search now finds the model-by-role routing table. Before, the table existed but search did not surface it, so users had to know where to look. That is fixed. Routing and receipt copy also reads correctly in Brazilian Portuguese, and new conversations and answer-only turns show clearer status.

## Experiments stay opt-in

The memory extraction benchmark was inconclusive, so the 6,000-character cap and global model remain defaults. An explicit extraction model and a deterministic pre-filter are available as opt-in flags. The cron model tier experiment showed the cheaper tier was fully correct on seven of eight synthetic jobs, but the benchmark did not measure production jobs, so defaults are unchanged. The lean Design refinement and prompt proportionality experiments remain off by default.

None of these experiments change what you get out of the box. They are flags you can enable if you want to test the behavior in your own workloads.

## What to do now

Upgrade to 0.92.0 and check your receipts on runs outside `serve`. If you have lanes that do not need planning, set `use_planner: false` on those lanes and compare latency. Desktop users should search settings for the routing table to confirm it appears. Full details are in the [release notes][Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
