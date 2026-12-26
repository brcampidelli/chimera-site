---
title: "Chimera Agent 0.92.0: Accurate Costs, Configurable Planning, and Sharper Settings"
date: 2026-12-26
category: update
summary: "Cost receipts now use real-time OpenRouter pricing, the planner is configurable per run, and Desktop settings search finds the routing table."
version: "0.92.0"
---

## What you pay is what you see

Cost tracking before 0.92.0 had a blind spot. Runs outside `serve` relied on a static catalogue that drifted from actual provider rates. If you used an exact model slug that wasn't in the catalogue, or if OpenRouter adjusted pricing, the receipt showed a stale number. You couldn't trust the cost line item without cross-referencing the provider dashboard.

This release wires cost receipts directly to OpenRouter's public price index. When a run specifies an exact model slug, the framework fetches that model's live rate instead of falling back to a fuzzy match. Strict admission calls now retain the quote they received at admission time, so the receipt matches what the system actually committed to spend. The `gpt-oss-20b` catalogue entry also received a refresh to align with current pricing.

The change matters for anyone tracking per-run costs across multiple models. Before, you'd see a cost that was approximately right. Now it's the number the provider would bill. No configuration required—the lookup happens automatically for runs outside `serve`.

## The planner is no longer always-on

Previous versions treated the planner as a global switch. You turned it on or off for the entire agent, and every lane, API run, and workflow solve step inherited that setting. That forced a trade-off: enable planning and pay the token overhead on simple tasks that don't need it, or disable it and lose structured reasoning on complex ones.

Version 0.92.0 makes `use_planner` a per-invocation decision. You can set it on individual Kanban lanes, pass it as a parameter on API runs, or toggle it on specific workflow solve steps. The default remains on, so existing agents behave identically. But now you can disable planning on the lane that just formats output, while keeping it active on the lane that decomposes multi-step research tasks.

This is a direct response to usage patterns where agents mixed trivial and non-trivial work in the same pipeline. The overhead of planning on a formatting step was pure waste. Now you eliminate it without sacrificing structure where it counts.

## Desktop settings you can actually find

Settings search in the Desktop app previously missed the model-by-role routing table. If you wanted to change which model handles summarization or tool selection, you had to know exactly where that table lived and navigate to it manually. The search bar returned nothing for "routing" or "summarization model."

Search now indexes the routing table. Type a role name or "routing" and the result appears. The same update fixes two localization issues: routing labels and receipt copy now read correctly in Brazilian Portuguese instead of falling back to English fragments. New conversation indicators and answer-only turn statuses also display with clearer labels, removing ambiguity about whether a turn is still processing or waiting for input.

## What stays experimental

Several experiments received updates without changing defaults. Memory extraction now supports an explicit extraction model and a deterministic pre-filter, both opt-in. The benchmark on these was inconclusive, so the 6,000-character cap and global model remain standard. Cron model tiers tested a cheaper model on synthetic jobs—correct on seven of eight—but production workloads weren't measured, so defaults hold. The lean Design refinement and prompt proportionality experiments also remain off by default.

These are available for teams that want to run their own evaluations. Enable them, measure against your workloads, and decide. Nothing changed under the hood unless you opt in.

## Upgrading

Update with `pip install chimera-agent --upgrade` and restart any running agents. Desktop installers are unsigned and may prompt on first launch; the app verifies signatures on updater bundles automatically. Full release notes are at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
