---
title: "Chimera Agent 0.92.0: Cost receipts, configurable planner, and settings search"
date: 2026-12-11
category: update
summary: "Cost receipts now use OpenRouter's public price index for runs outside serve, the planner is configurable per lane or API run, and Desktop settings search finds the routing table."
version: "0.92.0"
---

## What changes for cost tracking

Before 0.92.0, cost receipts for runs outside `serve` relied on a static catalogue that drifted from actual provider rates. A model slug that resolved correctly at admission could produce a receipt that did not match the price you saw on your provider dashboard. The mismatch was worse for exact model slugs: they inherited a generic rate instead of their own tier, so switching from a base model to a dated snapshot changed nothing on the receipt. The `gpt-oss-20b` entry was stale and returned numbers that were simply wrong.

Now the system pulls from OpenRouter's public price index. Exact model slugs get their own rates, so a run against a specific quantized variant shows the cost of that variant. Strict calls—those that lock the model at admission—retain the quote they were admitted with, even if the index updates mid-session. The receipt you see is the price the run was authorized against. The `gpt-oss-20b` catalogue entry has been refreshed to reflect current pricing.

This matters when you reconcile costs across multiple runs or bill downstream consumers. A receipt that drifts from the provider's actual charge creates a reconciliation gap. Closing that gap removes a source of billing surprises without changing how you launch runs.

## Planner control moves to where you configure work

The planner was always on. You could not disable it for a specific Kanban lane, an API-submitted run, or a workflow solve step. If the planner introduced latency you did not want, or if you were running a deterministic pipeline where planning was wasted work, you had no way to skip it except by avoiding those surfaces entirely.

The `use_planner` flag is now exposed on Kanban lanes, API runs, and workflow solve steps. Set it to `false` and the run proceeds directly to the assigned model. The default remains `true`, so existing configurations do not change behavior. The flag is per-lane and per-run, not global. You can keep planning on lanes that benefit from it and turn it off on lanes that execute a fixed sequence of tool calls.

## Desktop settings that are actually findable

The model-by-role routing table was present in Desktop settings but invisible to search. You had to know where it lived and scroll to it. Settings search now indexes it, so typing "routing" or a role name brings it up. The same search fix covers routing and receipt copy in Brazilian Portuguese, which previously rendered with broken placeholders. New conversations and answer-only turns now show a status line that tells you what is happening instead of leaving the UI blank while the first token arrives.

## What the experiments tell you

Several experiments landed without changing defaults. The memory extraction benchmark was inconclusive, so the 6,000-character cap and global model remain. You can opt into an explicit extraction model and a deterministic pre-filter if you want to test extraction quality on your own data. The cron model tiers experiment ran against synthetic jobs and was fully correct on seven of eight. That result does not generalize to production workloads, and the cheaper tier is not the default. The lean Design refinement and prompt proportionality experiments remain off.

These are flags you can flip if you are willing to trade stability for data. The release notes link to each pull request so you can read the benchmark methodology before you decide.

## What to do now

Upgrade with `pip install chimera-agent==0.92.0`. If you use Desktop, download the installer from the releases page—note that installers are unsigned and your operating system may prompt on first launch. The app verifies signatures on updater bundles after installation. Read the full notes at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
