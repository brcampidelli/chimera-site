---
title: "Chimera Agent 0.92.0: Cost receipts, planner control, and settings search"
date: 2026-12-07
category: update
summary: "Clearer cost receipts using OpenRouter's public price index, configurable planner per lane or run, and findable Desktop settings with fixed locale strings."
version: "0.92.0"
---

## What actually changed for agent builders

Three things in this release remove friction that was easy to overlook until it cost you time or money.

First, cost receipts are no longer a black box. Before 0.92.0, runs outside `serve` relied on a bundled rate table that drifted from real pricing. You could not easily reconcile a receipt against the provider’s current rates, and strict admission calls did not preserve the exact quote that was used at decision time. Now the framework pulls from OpenRouter’s public price index. Exact model slugs get their own rates instead of falling back to a fuzzy match. Strict calls keep the quote that was in effect when the call was admitted, so the receipt matches the decision. The `gpt-oss-20b` catalogue entry was also refreshed. If you were overriding cost logic to get accurate billing in multi-model pipelines, that override is unnecessary now.

Second, the planner is configurable where it matters. Previously, `use_planner` was a global toggle. If you wanted planning on a specific Kanban lane but not on another, or on one API run but not the next, you had to wrap calls with conditional logic outside the framework. That broke the declarative shape of lane and run definitions. Now `use_planner` is a property you set directly on a Kanban lane, an API run, or a workflow solve step. The default remains on, so existing pipelines do not change behavior. The difference is you can turn it off per lane for fast, deterministic steps without affecting lanes that need the planner’s reasoning overhead.

Third, Desktop settings are findable and readable. The model-by-role routing table was present before but invisible to settings search. If you remembered it existed, you could navigate to it. If you did not, you assumed the feature was missing. Settings search now surfaces it. Separately, routing labels and receipt copy rendered incorrectly in Brazilian Portuguese, and new-conversation and answer-only turn status strings were ambiguous. Those strings are fixed. The change is small, but incorrect locale strings in a routing UI cause misconfiguration that is hard to debug because it looks intentional.

## What the experiments tell us (and what they don’t)

Three experiments landed, and all three remain opt-in with unchanged defaults. That is the headline.

Memory extraction got an explicit extraction model and a deterministic pre-filter, both opt-in. The benchmark was inconclusive, so the 6,000-character cap and global model stay. If you run extraction on long contexts, you can now pin a separate model for that step and enable the pre-filter to reduce noise before extraction. Whether that helps your specific workload is unmeasured.

Cron model tiers were tested on synthetic jobs. The cheaper tier was fully correct on seven of eight. The benchmark did not touch production workloads, so defaults are unchanged. If you run cron pipelines where cost dominates and you can tolerate the error profile seen in synthetic tests, the cheaper tier is available. You have to opt in.

Design refinement and prompt proportionality experiments remain off by default. No new claims are made about them.

## What to do now

If you run outside `serve`, check your next receipt. The line items should match OpenRouter’s public rates for the exact model slug you called. If you use strict admission, the quote on the receipt is the one that was used.

If you have lanes that do not need planning, set `use_planner: false` on those lanes. The planner overhead disappears for those steps without touching the rest of the pipeline.

If you use Desktop in Brazilian Portuguese, the routing table and receipts read correctly now. Search for the model-by-role routing table from the settings search bar instead of navigating to it.

Release notes with the full list of changes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
